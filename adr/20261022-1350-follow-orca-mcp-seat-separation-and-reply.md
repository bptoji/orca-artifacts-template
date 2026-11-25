---
status: accepted
date: 2026-10-22
supersedes: ["20261018-1741-follow-orca-mcp-child-run-and-ask"]
superseded_by: []
---

# 座は親 Run に留め、承認は ask / reply に統一する（orca-mcp の座分離契約に合わせる）

## Context

- orca-mcp が 2026-10-22 に更新された。設計と実装記録は orca-mcp の [`docs/design/run-seat-ownership.md`](https://github.com/bptoji/orca-mcp-server/blob/master/docs/design/run-seat-ownership.md)（§3・§7・§12）にあり、2026-10-21 の実機測定（`run_a1ce91163bcf`、runtime 1.4.222）で次が確定した。
  - 1 つの Run の座(coordinator binding)は 1 つだけで、`run-use` は**奪取型**。座を奪われた側からの mutation は `consumer_fenced` で拒否される。
  - dispatch 中の worker でも、座なしでは coordinator レベル mutation(`task-create` / `send` など)が一切不可。共有の親 Run で座を取り合う構造は、指示のミスではなく構造の必然で競合する。
  - ask は dispatch 限定のメッセージ経路で、`gate-list` に現れない。回答は `reply` で返り、タイムアウト後も `ask --resume <messageId>` で回収できる(resume の待ち時間の既定は 10 分)。
- orca-mcp 側の対応(実装済み):
  - COMMANDER_PROMPT に座分離契約を固定で書き込んだ。親 Run は 1 つで座は依頼者のまま(親 Run への `run-use` / mutation は禁止)、作業は Commander が自分で作る子 Run に限定(objective に `orca-mcp-parent: run=<親 Run> task=<taskId>` マーカー)、承認は ask で統一、ゲートは作らない。
  - poll は親 Run の受信箱から pending の ask を読み、`asks[]` と `blockedReasons[]`(`kind: "ask"`)に出す。
  - 依頼者の回答は新ツール `orca_reply_message({ messageId, body, run })` で行う(`body` は ask の `--options` の選択肢の値)。`orca_resolve_gate` は ask には使えない(gate 専用、旧契約ジョブ互換)。
  - `orca_cancel_task` には中止依頼モードがない(`mode` 既定 `stop`、`cascade` 既定 `true`、`graceful` パラメータは存在しない)。中止依頼は `orca_send_message` で行う。
- 前回 ADR([20261018-1741-follow-orca-mcp-child-run-and-ask.md](./20261018-1741-follow-orca-mcp-child-run-and-ask.md))のうち次の決定は、実測と実装で誤りと確定した。
  - 「依頼者は `orca_resolve_gate({ messageId, resolution, run })` で答える」→ ask はゲートではなく、`orca_reply_message` が正。
  - 「`ask` の待ち時間の上限は 30 分」→ 実測は resume 時の既定 10 分のみ。
  - 「依頼者は `orca_cancel_task({ graceful: true })` で中止を依頼する」→ `graceful` パラメータは存在しない。`orca_send_message` による送信に統一する。
  - 「件名 `cancel requested` を受けたら…」のメッセージは orca-mcp 側が自動送信しない。依頼者が `orca_send_message` で送る形に統一する。

## Decision

1. **承認:** マージと push の承認、メイン worktree が汚れている・push 失敗などの報告は、親 Run への `ask` で行う。ゲートは作らない。タイムアウトしたら `ask --resume` で同じ質問を待ち続ける(resume の待ち時間の既定は 10 分)。回答の API は `orca_reply_message({ messageId, body, run })`(`run` は必須、`body` は `--options` の選択肢の値。却下は `body: "reject"`、理由は `orca_send_message` で伝える)。
2. **子 Run の作り方:** `orca orchestration run-create --objective` で 1 回だけ作る(objective の先頭に orca-mcp の指示どおりのマーカーを置く)。子 Run の座は自分の terminal が持つので `run-use` の取り返しは不要。取り返しが必要になったら契約違反として親 Run に報告する。
3. **親 Run の座:** 親 Run に `run-use` しないし、親 Run への `task-create` / `send` などの mutation も行わない(座なしでは `consumer_fenced` で拒否される)。読み取りは座を奪われても止まらないが、依頼者の cancel と承認の回答は座を必要とする。
4. **fenced の意味:** 自分の子 Run で `consumer_fenced` が出たら、それは依頼者が teardown(cancel)を始めた合図。座を取り返さず、停止して報告する。
5. **中止:** 依頼者は `orca_send_message`(件名 `cancel requested`、本文に中止の意図)で中止を依頼する。Commander は承認を待たずに Worker を止め、記録用のブランチに記録をコミットする。マージの承認は `ask` で 1 回だけ(2 分)求め、承認されなければ記録はブランチに残す。最後に `worker_done --outcome failed` を送る。`orca_cancel_task` は cascade 強制停止の最終手段とする(記録は残らない)。
6. **Worker のコミット**と**運用上の注意**(前回 ADR の決定 5・6)は変更なし。ただし「`ask` の待ち時間の上限は 30 分」は「resume の待ち時間の既定は 10 分」に読み替える。

## Alternatives

- **artifacts 側だけ直して README を残す:** README の手順(`questions[]` / `orca_resolve_gate({ messageId, … })` / `graceful: true`)が誤った API を依頼者に教えるため、AGENTS.md だけでは再発する。README も同じ PR で直した。
- **gate 承認方式を残す:** orca-mcp は ask に統一したので、依頼者側に回答 API が存在しない(gate は旧契約ジョブ互換)。残すと承認が永遠に返らない。採らなかった。
- **cancel の graceful 相当を orca-mcp 側に要望する:** `mode: "stop"` でも cascade は既定 `true` で、中止依頼の口は `orca_send_message` で足りる。orca-mcp 側の API 変更は依頼が来てから(未依頼)。

## Consequences

- 依頼者は、マージの承認も中止も orca-mcp の実在する API(`orca_reply_message`、`orca_send_message`)で行える。存在しない API(`graceful`)を書かなくなる。
- Commander は、親 Run の座を取り返す必要が生じたときに契約違反を報告する。座の取り合いは指示ではなく構造で排除される。
- ask のタイムアウト上限(30 分という根拠の有無)と、fenced-on-peek の正確な意味は orca-mcp 側の残項目(`run-seat-ownership.md` §10)。再び変わった場合は、この ADR を置き換える新しい ADR が必要になる。
