---
status: accepted
date: 2026-10-18
request: 20261018-1741_sync-rules-with-orca-mcp  # テンプレート公開前の元のリポジトリでの依頼（記録はテンプレートに含めない）
supersedes: []
superseded_by: []
---

# 承認は親 Run への ask、中止は graceful cancel にする（orca-mcp の子 Run 方式に合わせる）

## Context

- orca-mcp が 2026-10-17 に更新された。Commander への固定の指示は次のように変わった。
  - Commander は自分専用の子 Run を作り、その coordinator になる。親 Run には `run-use` しない。
  - 人間の承認は、親 Run への `ask` で求める。依頼者は `orca_resolve_gate({ messageId, resolution, run })` で答える。
  - 自分の task に `gate-create` してはいけない（`task_not_startable` で拒否される）。
  - 件名 `cancel requested` を受けたら、承認を待たずに Worker を止め、`worker_done --outcome failed` を送る。依頼者は `orca_cancel_task({ graceful: true })` でこのメッセージを送る。
  - 最終報告は `worker_done` の 3 文の本文と `--report-path`。
- このリポジトリの AGENTS.md / README は、更新前の「自分の task に承認ゲートを出す」「中止は `orca_send_message` で伝え、`orca_cancel_task` は最終手段」のままだった。そのため、ある依頼ではCommander が orca-mcp の指示を優先して進めた。
- 同じ依頼で、次の運用上の問題も起きた。
  - Worker が WebSearch の権限確認で止まっても、Orca 上は `live` のまま見えた。
  - `worker-stop` が `stop_unknown` になり、`worker-abandon` が必要だった。
  - 同じ worktree で並行する Worker のコミットが競合するおそれがあった。
  - PowerShell 5.1 から長い `--spec` を渡すと失敗した。
  - メイン worktree の未追跡ファイルでマージが止まった。
- この ADR は、[20261012-1446-repository-structure.md](./20261012-1446-repository-structure.md) の決定 6・7 と、[20261012-1510-commander-pushes-master.md](./20261012-1510-commander-pushes-master.md) の「ゲート」に関する部分を置き換える。どちらの ADR もほかの決定は有効なので、`superseded` にはしない。

## Decision

1. **承認:** マージと push の承認、メイン worktree が汚れている・push 失敗などの報告は、親 Run への `ask` で行う。ゲートは作らない。タイムアウトしたら `ask --resume` で同じ質問を待ち続ける。
2. **記録:** `request.md` の `orca` に `childRunId` を追加する。`runId` は親 Run の ID とする。
3. **完了報告:** `worker_done` の本文は 3 文にし、子 Run の ID を含め、`--report-path` で `report.md` を指す。
4. **中止:** 依頼者は `orca_cancel_task({ graceful: true })` で中止を依頼する。Commander は承認を待たずに Worker を止め、記録用のブランチに記録をコミットする。マージの承認は `ask` で 1 回だけ（2 分）求め、承認されなければ記録はブランチに残す。最後に `worker_done --outcome failed` を送る。`graceful` なしの cancel は強制停止の最終手段とする。
5. **Worker のコミット:** 既定では Commander がまとめてコミットする。Worker には spec で指示したときだけコミットさせる。
6. **運用上の注意**を AGENTS.md に追記する。
   - Worker の停止を画面で確認する。
   - Worker の権限確認に代わりに答えない。
   - `stop_unknown` のときは `worker-abandon` を使う。
   - spec はファイルから Bash で渡す。
   - `ask` の待ち時間の上限は 30 分。
   - メイン worktree に未追跡ファイルを置かない。

## Alternatives

- **AGENTS.md のゲート方式を残し、Commander が子 Run にゲートを作る:** orca-mcp の poll は子 Run のゲートも拾えるが、orca-mcp の指示が `ask` を標準にしているため、2 通りの承認方法が混在して依頼者が迷う。採らなかった。
- **中止時も記録のマージ承認を resume して待ち続ける:** 依頼者は中止を求めているので、長く待たせると `worker_done` が遅れる。`graceful` なしの強制停止を招き、かえって記録が残らない。採らなかった。
- **中止時は記録をマージしない:** 「失敗・中止した依頼も記録する」という原則に反する。1 回だけ承認を求める形にした。

## Consequences

- 依頼者は、マージの承認も中止も orca-mcp の現在の API（`orca_resolve_gate` の `messageId`、`orca_cancel_task` の `graceful`）で行える。
- 中止の記録は、依頼者が 2 分以内に承認しないと `master` に入らず、記録用のブランチに残る。後で改善依頼として取り込む必要がある。
- orca-mcp の固定の指示が再び変わった場合は、この ADR を置き換える新しい ADR が必要になる。
