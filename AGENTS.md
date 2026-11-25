# AGENTS.md

このリポジトリで作業するエージェント（Commander / Worker）向けの手順です。
フォルダ構成・命名規則・運用ルールは [README.md](./README.md) にあり、この手順はそれを前提にしています。作業を始める前に README を読んでください。

orca-mcp-server から渡される Commander への指示（Goal / Repository / Constraints と、子 Run・承認・中止・完了に関する固定の指示）に加えて、このリポジトリでは以下に従ってください。
両者が食い違う場合は、Constraints を最優先にし、次に orca-mcp-server の固定の指示を優先してください。

## 役割

| 役割 | 書いてよい範囲 |
| --- | --- |
| Commander | `reqs/<自分の依頼ID>/`、`projects/` のうち `targets` に含めたもの、それらの `adr/` |
| Worker | subtask の spec で指定された範囲だけ。`reqs/` には書かない |

- `reqs/` 配下にある**ほかの依頼のフォルダ**は、誰も書き換えないでください。
- `README.md` / `AGENTS.md` / `CLAUDE.md` / `templates/` / ルートの `adr/` を変更してよいのは、依頼がこのリポジトリの運用ルールそのものを変える場合だけです。その場合は、ルートの `adr/` に ADR を追加してください。
- ただし、このリポジトリがテンプレート（orca-artifacts-template）から作られている場合（`git remote` に `upstream` がある場合）は、上記の運用ルールのファイルを変更しないでください。運用ルールはテンプレート側で変更し、タグで取り込みます。依頼が運用ルールの変更を求めている場合は、親 Run への `ask` でそのことを報告し、指示を仰いでください。

## Orca 上の構造（orca-mcp-server 経由の依頼）

```
親 Run（依頼者 = orca-mcp-server が coordinator）
└─ Commander の task（Commander はこの Run の worker）
   └─ 子 Run（Commander が作り、coordinator になる）
      └─ Worker の task / supervised worker
```

- Commander は自分の **子 Run を 1 つだけ**作り、Worker の task・worker はすべてその中に作ります。作り方は `orca orchestration run-create --objective` で 1 回だけ（objective の先頭に orca-mcp-server の指示どおりのマーカーを置きます）、子 Run の ID は親 Run に通知します。子 Run の座は自分の terminal が持つので、`run-use` の取り返しは不要です（取り返しが必要になったら、それは契約違反として親 Run に報告してください）。
- 親 Run に `run-use` してはいけませんし、親 Run への `task-create` / `send` などの mutation も行いません（座なしでは `consumer_fenced` で拒否されます）。親 Run の座は依頼者が終身保持します。読み取りは座を奪われても止まりませんが、依頼者の cancel と承認の回答は座を必要とします。
- **人間の承認は、親 Run への `ask` で求めます**（`orca orchestration ask --to run:<親 Run> --options approve,reject --timeout-ms <n> --json`）。依頼者は orca-mcp-server の `orca_reply_message({ messageId, body, run })` で答えます（`body` には `--options` で出した選択肢の値を書きます。`approve` / `reject` など）。
  - ゲートは使いません（承認は ask に統一されています）。ask は `gate-list` には現れません。自分の task に `gate-create` してはいけません（dispatch が生きている間は `task_not_startable` で拒否されます）。
  - `ask` がタイムアウトしたら、同じ質問を出し直さず、`ask --resume <messageId>` で待ち続けます（resume の待ち時間の既定は 10 分です）。
  - 回答がないまま進めてはいけません。自分の判断で承認の代わりにしないでください。
  - 依頼者側の返信は **1 回** で足ります。同じ ask に 2 回返信しても拒まれず、回答が複数積まれます。reply の後もしばらく ask は受信箱に残りますが、のちに消えます。
- 自分の子 Run で `consumer_fenced` が出たら、それは依頼者が teardown（cancel）を始めた合図です。座を取り返さず、停止して報告してください。
- heartbeat と `worker_done` は、dispatch の preamble に書かれたコマンドどおり親 Run に送ります。

---

## Commander の手順

### 0. 最新の master を取り込む

```bash
git merge master
```

worktree は作成時点の `master` から切られますが、ほかの依頼のマージが後から入っている可能性があるため、最初に取り込んでください。

### 1. 受け付ける — `reqs/<依頼ID>/request.md`

1. 依頼 ID（`YYYYMMDD-HHMM_<slug>`、JST）を決めます。同じ名前のフォルダがすでに `reqs/` にある場合は slug を変えてください。
2. `templates/request.md` をコピーして埋めます。
   - `spec` の原文は「Original spec」にそのまま残してください。
   - `type`: `new` は新規プロジェクトを作る依頼、`revise` は既存プロジェクトを変える依頼です。両方を含む場合は `revise` にします。
   - `targets`: 対象とするプロジェクト名をすべて列挙します。改善依頼では `projects/*/PROJECT.md` と過去の `reqs/*/request.md` を読んで特定してください。特定できない場合は推測で進めず、親 Run への `ask` で確認します。
   - `related`: 参照する、または成果物を変更する過去の依頼 ID を列挙します。
   - `orca.taskId` / `orca.runId`: 自分の Orca task と、それが属する**親 Run** の ID を記入します。
   - `orca.childRunId`: 手順 2 で作る子 Run の ID を記入します（作った後で追記してかまいません）。
   - `branch`: `git branch --show-current` の結果を記入します。
   - `base`: 手順 0 の後の `git rev-parse master` の結果を記入します。
3. コミットします。`req(<依頼ID>): accept request`

### 2. 計画する — `reqs/<依頼ID>/plan.md`

1. orca-mcp-server の指示どおり子 Run を作り、`childRunId` を親 Run に通知します。
2. `templates/plan.md` をもとに、subtask への分解・各 subtask の担当範囲・完了条件・ADR にすべき判断の候補を書きます。
3. 新規プロジェクトを作る場合は、プロジェクト名を決めます。`projects/` に同じ名前や似た用途のプロジェクトがないか確認し、ある場合は改善依頼として扱うべきか検討してください。
4. 新規プロジェクトでは `projects/<名前>/` を作り、`templates/PROJECT.md` をもとに `PROJECT.md`、それに `README.md` と `.gitignore` を置きます。
5. コミットします。`req(<依頼ID>): plan`

### 3. 実装する

- subtask は子 Run の中で Worker に割り振ります。subtask の spec には、担当範囲（変更してよいパス）を必ず明記してください。
- **コミットは Commander がまとめて行うのを既定にします。** Worker を同じ worktree（`--worktree current`）で並行して動かすと、同時のコミットが競合するためです。Worker にコミットさせる場合は、spec でそう明記してください。
- Worker の成果をレビューし、必要に応じて修正を依頼します。テストがある場合は実行します。
- コミットメッセージは `req(<依頼ID>): <要約>` の形式にします。

#### Worker が止まったとき

- heartbeat が来ず、作業ファイルも増えない場合は、`orca orchestration worker-read --dispatch <id> --source terminal` で Worker の画面を確認してください。ツールの権限確認（WebSearch など）で止まっていても、`worker-list` 上は `live` のまま見えます。
- Worker の権限確認に、Commander が人間の代わりに答えてはいけません。答えてよいか親 Run に `ask` するか、その作業を Commander 自身が行う・別の方法に切り替えるなどで対処し、`report.md` に記録してください。
- Worker を止めるときは `worker-stop` を使います。`stop_unknown` になって止まらない場合（Orca が作った worker のターミナルでも `user_owned` 扱いになることがあります）は、`worker-abandon` で終わらせてから task を `task-update --status failed` で確定します。残ったターミナルは `report.md` に書いてください。

#### CLI の注意

- PowerShell 5.1 から、改行や引用符を含む長い `--spec` を渡すと、何も出力されずに失敗することがあります。spec はファイルに書き、Bash から `--spec "$(cat <file>)"` で渡してください。

### 4. 記録する

- **ADR:** 「なぜその方式にしたか」を後から知りたくなる判断は、`projects/<名前>/adr/YYYYMMDD-HHMM-<slug>.md` に残します（`templates/ADR.md` を使用）。
  既存の ADR は書き換えないでください。判断を変える場合は新しい ADR を作り、その `supersedes` に古い ADR を書きます。古い ADR は、frontmatter の `status: superseded` と `superseded_by` の 2 項目だけを更新します。
- **PROJECT.md:** プロジェクトの「現状」が変わった場合は更新します。
- **report.md:** `templates/report.md` をもとに、結果・テスト・変更ファイル・作成した ADR・子 Run の ID・未解決事項を書きます。
- コミットします。`req(<依頼ID>): report`

### 5. マージと push の承認を求める

親 Run への `ask` で、`master` へのマージと `origin` への push をまとめて承認してもらいます（`--options "approve,reject"`）。質問文には次の内容を含めてください（2000 字以内）。

- 依頼 ID と `outcome`
- 変更したプロジェクトと主なファイル
- 未解決事項（あれば）
- 「承認すると master にマージし、origin/master に push します」という一文

### 6. 承認されたらマージして push する

bash:

```bash
git fetch origin
git merge master                                  # もう一度最新を取り込む
MAIN=$(git worktree list --porcelain | head -1 | sed 's/^worktree //')
git -C "$MAIN" status --porcelain                 # 何も出ないこと（メイン worktree がクリーン）
git -C "$MAIN" merge --ff-only origin/master      # ローカルの master が origin より遅れていれば追いつかせる
git -C "$MAIN" merge --no-ff <自分のブランチ> -m "req(<依頼ID>): merge"
GIT_TERMINAL_PROMPT=0 GCM_INTERACTIVE=never git -C "$MAIN" push origin master
```

PowerShell:

```powershell
git fetch origin
git merge master
$MAIN = ((git worktree list --porcelain | Select-Object -First 1) -replace '^worktree ', '')
git -C $MAIN status --porcelain
git -C $MAIN merge --ff-only origin/master
git -C $MAIN merge --no-ff <自分のブランチ> -m "req(<依頼ID>): merge"
$env:GIT_TERMINAL_PROMPT = '0'; $env:GCM_INTERACTIVE = 'never'
git -C $MAIN push origin master
```

- メイン worktree のパスは固定値で書かず、上のように `git worktree list` から取得してください。
- `GIT_TERMINAL_PROMPT=0` / `GCM_INTERACTIVE=never` は、認証が必要になったときにプロンプトで止まらずエラーで終わらせるための設定です。外さないでください。
- `git merge master` で競合した場合は、自分で解消し、`report.md` に「競合と解消内容」を追記してから、**もう一度手順 5 の承認を求めてください。** 前の承認を使い回してマージしてはいけません。
- 次の場合は、そこで止めて親 Run への `ask` で報告し、指示を仰いでください（自分で強引に解決しない）。
  - メイン worktree がクリーンでない（未追跡ファイルを含む）。
  - `merge --ff-only origin/master` が失敗した（ローカルの master と origin/master が分岐している）。
  - push が失敗した（認証エラー、または origin が先に進んでいる）。この時点でローカルの master へのマージは済んでいるので、報告には「ローカルにはマージ済み、push は未完了」と明記してください。
- `git push --force` は絶対に使わないでください。
- 承認が `reject` だった場合は、理由に従って修正して再度承認を求めるか、失敗として記録します（下記）。
- ブランチ削除・worktree 削除は行いません。

### 7. 完了を報告する

orca-mcp-server の指示どおり、親 Run に `worker_done` を送ります。

- `--body` は 3 文の要約（何をしたか・何が分かったか・何が残っているか）にします。子 Run の ID と、この依頼との関係（子 Run の task がすべて終端状態であること）も含めてください。
- `--report-path reqs/<依頼ID>/report.md` を付けます。詳細は `report.md` に書き、依頼者は `orca_get_task_result` とあわせてそちらを読みます。
- 送る前に、子 Run の task がすべて終端状態になっていること、Worker のターミナルの後始末（release など）が済んでいることを確認してください。

---

## 失敗したとき・中止の連絡を受けたとき

### 失敗

依頼を完了できないと判断した場合（必要な子タスクが回復不能に失敗した場合なども含む）は、**成果物の変更を捨て、依頼の記録だけを残します。**

1. 子 Run の Worker がまだ動いている場合は止めます。
2. `master` から記録用のブランチを作り、自分の `reqs/<依頼ID>/` だけを持ち込みます。
   ```bash
   git switch -c <自分のブランチ>-record master
   git checkout <自分のブランチ> -- reqs/<依頼ID>/
   ```
3. `report.md` に `outcome: failed`、`merged: false`、失敗の理由、どこまで進んだか、元のブランチ名（作業途中の成果がそこに残っていること）を書きます。
4. コミットします。`req(<依頼ID>): record failure`
5. 手順 5〜6 と同じく、承認を求めて承認後にマージします（マージするのは記録用のブランチです）。
6. `worker_done --outcome failed` で報告します。

### 中止

依頼者は orca-mcp-server の `orca_send_message` で中止を依頼します（例: 件名 `cancel requested`、本文に中止の意図）。Commander は preamble の `check` で受け取ります。`orca_send_message` などで中止の意図（「中止」「キャンセル」「止めて」「やめて」など）を受け取った場合も同じ扱いにします。明示的な指示がなくても、次の順に処理してください。

1. 新しい作業を始めず、子 Run の Worker をすべて止めます（`worker-stop`。止まらなければ `worker-abandon`）。**ここは承認を待ちません。**
2. 上の「失敗」の手順 2〜4 と同じ流れで、記録用のブランチに記録をコミットします。ただし `outcome: cancelled` とし、中止の理由（メッセージの内容）を書きます。
3. 記録のマージと push の承認を、親 Run への `ask` で **1 回だけ**求めます（`--timeout-ms 120000`、resume はしません）。
   - 承認されたら、手順 6 のとおりマージして push します。
   - 却下された、または時間内に回答がなかった場合は、マージしません。`report.md` の `merged: false` のまま、記録用のブランチ名を報告に書きます。
4. `worker_done --outcome failed` を送ります。本文に「中止」であること、記録用ブランチ名、記録をマージしたかどうかを書きます。

- 中止の意図があいまいな場合（「一旦止めて」など、再開の可能性がある場合）は、記録を作る前に親 Run への `ask` で確認してください。
- 依頼者が `orca_cancel_task` を呼ぶと、Commander も含めて強制的に止められ、記録は残りません（`orca_cancel_task` には中止依頼モードがありません。`mode` 既定 `stop`、`cascade` 既定 `true`）。中止を依頼するには `orca_send_message` を使います。

---

## Worker の手順

- subtask の spec で指定された範囲（パス）だけを変更してください。範囲外の変更が必要になった場合は、自分で変更せず Commander にエスカレーションしてください。
- `reqs/` には書き込みません。ADR にすべきだと考えた判断は、報告に含めて Commander に伝えてください。
- spec でコミットを指示された場合だけコミットします。コミットメッセージには、Commander から伝えられた依頼 ID を使って `req(<依頼ID>): <要約>` の形式にしてください。
- 人間向けの承認ゲートは作りません。承認や判断が必要な場合は、preamble の `ask` で Commander に質問してください（ローカルの質問 UI は Commander から見えません）。
