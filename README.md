# orca-artifacts-template

[![CI](https://github.com/bptoji/orca-artifacts-template/actions/workflows/ci.yml/badge.svg)](https://github.com/bptoji/orca-artifacts-template/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/bptoji/orca-artifacts-template)](https://github.com/bptoji/orca-artifacts-template/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

[orca-mcp-server](https://github.com/bptoji/orca-mcp-server) 経由でエージェントに頼んだ仕事の**成果物と、その依頼・判断の記録**を残すリポジトリの**テンプレート**です。
このテンプレートから自分の private リポジトリを作って使います。`reqs/`（依頼の記録）と `projects/`（成果物）は空の状態で始まります。

> [!NOTE]
> これは個人が作った非公式のプロジェクトです。[Orca](https://github.com/stablyai/orca) や各エージェント（Codex / Claude Code など）の開発元とは関係ありません。

## 何ができるか

orca-mcp-server に「作ってほしいもの」を渡すと、このリポジトリの手順（[AGENTS.md](./AGENTS.md)）に従って Commander エージェントが仕事を進め、結果をこのリポジトリに残します。

```
あなた ── orca_delegate_task ──▶ Commander（依頼ごとに専用のブランチ・worktree）
                                   ├─ reqs/<依頼ID>/request.md   依頼を受け付けて記録
                                   ├─ reqs/<依頼ID>/plan.md      分解して Worker に割り振る
                                   ├─ projects/<名前>/           成果物を作る・直す
                                   └─ reqs/<依頼ID>/report.md    結果をまとめる
あなた ◀── ask「master にマージして push してよいか」── Commander
あなた ── orca_reply_message("approve") ──▶ Commander が master にマージして push
```

- **依頼と判断の記録が残る:** 依頼の原文・計画・結果（`reqs/`）と、成果物ごとの設計判断（`projects/<名前>/adr/`）が Git に残ります。
- **人間の承認なしに master は変わらない:** マージと push は、あなたの承認（orca-mcp-server の `ask` への回答）を受けてから Commander が行います。
- **改善依頼もできる:** 「前に作った `projects/<名前>` を直して」という依頼も、新しい依頼として同じ流れで記録されます。
- **失敗・中止も記録する:** 成果物の変更は捨て、依頼の記録だけを残します。

## 目次

1. [必要なもの](#必要なもの)
2. [はじめかた](#はじめかた)
3. [依頼の流れ](#依頼の流れ)
4. [リポジトリのルール](#リポジトリのルール)
5. [テンプレートの更新を取り込む](#テンプレートの更新を取り込む)
6. [バージョン・コントリビューション・ライセンス](#バージョンコントリビューションライセンス)

## 必要なもの

- [Orca](https://github.com/stablyai/orca)（アプリと `orca` CLI）
- [orca-mcp-server](https://github.com/bptoji/orca-mcp-server) 1.0.0 以上と、それを使う MCP クライアント（Claude Code / Claude Desktop など）。Orca CLI と Node.js の必要バージョンは orca-mcp-server の README を参照してください。
- Commander / Worker として動かすエージェント（Codex / Claude Code など）
- Git と、成果物を置く **private** の GitHub リポジトリ（Commander が承認後に push します）

## はじめかた

### 1. テンプレートから private リポジトリを作る

GitHub の Fork は public のリポジトリからは public にしかならないため、clone してリモートを付け替えます。
テンプレートは `upstream` として残しておくと、後から更新を取り込めます（[テンプレートの更新を取り込む](#テンプレートの更新を取り込む)）。

```bash
git clone https://github.com/bptoji/orca-artifacts-template.git orca-artifacts
cd orca-artifacts
git remote rename origin upstream
git reset --hard v0.1.0        # 使うバージョンのタグ（最新は CHANGELOG.md を参照）

# GitHub 上に空の private リポジトリを先に作っておく
git remote add origin https://github.com/<you>/orca-artifacts.git
git push -u origin master
```

### 2. Orca に登録し、分岐元を master に固定する

```bash
orca repo add --path <orca-artifacts のパス>
orca repo set-base-ref --repo path:<orca-artifacts のパス> --ref master
```

Commander はローカルの `master` にマージしてから push するので、その間は `origin/master` が遅れています。
Orca の分岐元が `origin/master` だと古い状態から作業が始まるため、ローカルの `master` に固定します。

### 3. orca-mcp-server を、このリポジトリのターミナルから起動する

Orca で**このリポジトリのターミナルを 1 つ開き**、そこで orca-mcp-server を起動します。

```bash
node <orca-mcp-server のパス>/dist/index.js
```

orca CLI のオーケストレーション系のコマンド（`run-create` など）は、依頼元のターミナル（`ORCA_TERMINAL_HANDLE`）を必要とします。
Orca のターミナルから起動すると、そのペインのハンドルが orca-mcp-server に引き継がれます。

- このターミナルは **orca-mcp-server 専用**にし、ほかの作業には使わないでください。閉じるとハンドルが失効するので、起動し直してください。
- MCP クライアント側から stdio で起動する構成では、専用ターミナルのハンドルを環境変数 `ORCA_TERMINAL_HANDLE` で渡してください。ほかのペインのハンドルを使うと、そのペインの受信箱を操作してしまいます。
- 別の PC から使う場合（HTTP トランスポート）は、[orca-mcp-server の README](https://github.com/bptoji/orca-mcp-server#別-pc-から使うhttp-トランスポート) を参照してください。

### 4. 最初の依頼を出す

MCP クライアントから次のように頼みます。`repo` には、このリポジトリの repoId を必ず指定してください。
repoId は、このリポジトリのターミナルで `orca worktree current --json` を実行したときの `result.worktree.repoId` です。

```
orca_readiness({ commanderAgent: "codex" })   # 前提条件を確認する

orca_delegate_task({
  spec: "<作ってほしいもの>",
  repo: "id:<このリポジトリの repoId>",
  constraints: ["<守ってほしい制約>", "..."]
})
```

## 依頼の流れ

### 進捗と結果を見る

進捗は `orca_get_task_status`、結果は `orca_get_task_result` で確認します。
Commander は自分専用の子 Run を作って Worker を動かします。子 Run の様子も `orca_get_task_status` の sub-run の情報に出ます。

改善依頼では、対象を `spec` に書いてください（例: 「`projects/user-auth-api` のログイン画面を…」「依頼 `20261012-1530_user-auth` の成果物に対して…」）。

### マージと push を承認する

完了すると、Commander が「master へのマージと origin への push」を承認するか質問します（`ask`）。
`orca_get_task_status` が `state: "blocked"` / `phase: "decision_gate"` になり、`asks[]` と `blockedReasons[]`（`kind: "ask"`）に質問が出ます。
質問文と `report.md` の要約を確認し、問題がなければ承認します。

```
orca_reply_message({ messageId: "<asks[].messageId>", body: "approve", run: "<runId>" })
```

- `run` には `orca_delegate_task` が返した `runId` を渡します。
- 却下するときは `body: "reject"` で回答し、理由を `orca_send_message` で伝えてください。
- **返信は 1 回だけにしてください。** 同じ質問に 2 回返信すると、回答が重複して積まれます。返信の後もしばらく `asks[]` に同じ質問が見えることがありますが、返信し直す必要はありません。
- マージで競合した場合は、Commander が解消したうえで、もう一度承認を求めます。
- メイン worktree が汚れている、push に失敗したなど、Commander が止まった場合も質問（`ask`）として届きます。
- Worker がツールの権限確認で止まっている場合は、`blockedReasons` に出ないことがあります。進捗が止まって見えるときは、Orca で Worker のペインを確認してください。

### 中止する

`orca_send_message` で中止を依頼します（件名 `cancel requested`、本文に中止の理由）。

```
orca_send_message({ subject: "cancel requested", body: "<中止の理由>", run: "<runId>", taskId: "<taskId>" })
```

Commander は次の順に処理します。

1. Worker を止める。
2. 中止の記録（`outcome: cancelled`）を記録用のブランチに作る。
3. 記録をマージするかを 1 回だけ質問する（2 分で打ち切り）。承認すればマージと push まで行い、そうでなければ記録はブランチに残る。
4. 完了を報告する（`outcome: failed`）。

Commander が応答しない、または終わらない場合に限って、`orca_cancel_task` で強制的に止めてください。この場合、中止の記録は残りません。

## リポジトリのルール

エージェント向けの作業手順は [AGENTS.md](./AGENTS.md) に、設計判断の経緯は [adr/](./adr/) にあります。ここには、人間・依頼者が知っておくルールを書きます。

### フォルダ構成

```
orca-artifacts/
├─ README.md                 # このファイル（人間・依頼者向けのルール）
├─ AGENTS.md                 # Commander / Worker 向けの作業手順
├─ CLAUDE.md                 # @AGENTS.md を読み込むだけ
├─ CHANGELOG.md / CONTRIBUTING.md / SECURITY.md / LICENSE
├─ adr/                      # このリポジトリ自体の運用に関する ADR
├─ templates/                # request / plan / report / PROJECT / ADR の雛形
├─ reqs/                     # 依頼の記録（1 依頼 = 1 フォルダ）
│  └─ <依頼ID>/
│     ├─ request.md          # 依頼内容（Goal / Constraints / Acceptance）と対象プロジェクト
│     ├─ plan.md             # Commander による分解・作業計画
│     └─ report.md           # 結果・変更点・未解決事項・作成した ADR
└─ projects/                 # 成果物（1 プロジェクト = 1 フォルダ）
   └─ <プロジェクト名>/
      ├─ PROJECT.md          # 概要・種別・現状
      ├─ adr/                # このプロジェクトに関する ADR
      ├─ README.md           # 切り出し後も通用する説明
      ├─ .gitignore          # プロジェクト固有の除外設定
      └─ ...                 # 成果物本体
```

### 原則

- **依頼と成果物は分けて置く。** 1 つの依頼が複数のプロジェクトにまたがることがあるため、`reqs/` と `projects/` はどちらも最上位に置きます。
- **依頼とプロジェクトの対応は `request.md` の `targets` だけで管理する。** プロジェクト側に「依頼履歴」のような共有ファイルは作りません。並行する依頼がマージするたびに競合するためです。履歴は次の方法で調べます。
  ```bash
  grep -rl "targets:.*<プロジェクト名>" reqs/
  git log --grep="req(<依頼ID>)"
  ```
- **`reqs/<依頼ID>/` はマージ後に書き換えない。** 改善依頼は、過去の依頼を `related` で参照する新しい依頼として追加します。
- **`projects/` には常に最新版だけを置く。** 過去の版は Git の履歴で追います。
- **プロジェクトは自己完結させる。** 依存関係・`.gitignore`・README はプロジェクトの中に置き、ルートには置きません。これにより、`git subtree split` や `git filter-repo` でそのまま別のリポジトリに切り出せます。コードを `master` 上で動かすことは想定していません。

### 命名規則

| 対象 | 形式 | 例 |
| --- | --- | --- |
| 依頼 ID・依頼フォルダ | `YYYYMMDD-HHMM_<slug>`（JST） | `20261012-1530_user-auth` |
| プロジェクト | `<slug>` | `user-auth-api` |
| ADR | `YYYYMMDD-HHMM-<slug>.md`（JST） | `20261012-1530-use-sqlite.md` |
| コミットメッセージ | `req(<依頼ID>): <要約>` | `req(20261012-1530_user-auth): add login API` |

- `slug` は英小文字・数字・ハイフンの kebab-case です。
- 依頼 ID には連番を使いません。worktree ごとに並行して採番すると衝突するためです。
- ブランチ名は Orca が自動で付けます（`<git user>/<worktree 名>`）。そのため実際のブランチ名を `request.md` の `branch` に記録し、追跡はコミットメッセージの依頼 ID で行います。
- 新規プロジェクトの名前は Commander が依頼内容から決めます。

### 運用ルール

- **メインの worktree（`master` をチェックアウトしている場所）では直接作業しない。** 未追跡ファイルも含めて何も置かず、常にクリーンに保ちます。Commander がここに対して `git -C <main> merge` を実行するため、クリーンでないとマージの手前で止まります。
- `master` へのマージと `origin/master` への push は、承認を受けてから Commander が行います。人間が push する必要はありません。
- `git push --force` は使いません。push に失敗した場合（認証エラー、origin が先に進んでいるなど）、Commander は止まって質問（`ask`）で報告します。
- Orca の分岐元はローカルの `master` に固定したままにしてください（[はじめかた 2.](#2-orca-に登録し分岐元を-master-に固定する)）。
- 改行コードは `.gitattributes` でリポジトリ内を LF に統一しています（`.bat` / `.cmd` のみ CRLF）。
- 失敗・中止した依頼も記録します。成果物の変更は捨て、`reqs/<依頼ID>/` だけを `master` にマージします（`report.md` の `outcome: failed | cancelled`）。

## テンプレートの更新を取り込む

運用ルール（`README.md` / `AGENTS.md` / `CLAUDE.md` / `templates/` / ルートの `adr/`）は**テンプレート側で変更**し、自分のリポジトリにはタグ単位で取り込みます。
自分のリポジトリで直接変えると、次の取り込みで競合します。そのため、`upstream` があるリポジトリでは Commander も運用ルールを変えず、変更が必要なら質問で知らせます。

```bash
git fetch upstream --tags
git merge v0.2.0               # 取り込むバージョンのタグ
git describe --tags --abbrev=0 # いま取り込んでいるバージョン
```

取り込む前に [CHANGELOG.md](./CHANGELOG.md) で変更点を確認してください。

`.github/workflows/ci.yml` は、コミットのメールアドレスとファイルの中身に公開すべきでない情報がないかを点検します。
照合パターンを secret `FORBIDDEN_EMAIL_PATTERN` に置いたときだけ動き、無ければ点検を飛ばすので、自分のリポジトリにもそのまま置いておけます。

## バージョン・コントリビューション・ライセンス

- バージョンは [Semantic Versioning](https://semver.org/lang/ja/) に従います。変更点と、バージョンの上げ方は [CHANGELOG.md](./CHANGELOG.md) にあります。
- Issue・PR の出し方は [CONTRIBUTING.md](./CONTRIBUTING.md)、問題の報告先は [SECURITY.md](./SECURITY.md) にあります。
- ライセンスは [MIT License](./LICENSE) です。
