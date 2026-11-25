---
status: accepted
date: 2026-10-22
request: 20261022-1552_follow-orca-mcp-ask-e2e  # テンプレート公開前の元のリポジトリでの依頼（記録はテンプレートに含めない）
supersedes: []
superseded_by: []
---

# 同じ ask への返信は 1 回に絞る（orca-mcp の実機 E2E での是正を取り込む）

## Context

- orca-mcp が 2026-10-22 に実機 E2E(ask → reply → 完了 → result → cancel)を通した(orca-mcp の [`docs/design/run-seat-ownership.md`](https://github.com/bptoji/orca-mcp-server/blob/master/docs/design/run-seat-ownership.md) §13):
  - 実機で 1 回完走した(成功例 `run_5d8a736c0196`、Commander = codex、子 Run `run_093f793a0c47` で所有判定 verified)。子 Run の座から親 Run 宛の ask が届き、`orca_reply_message({ messageId, body: "approve", run })` での回答で Commander が完了した。結果の `provenance: worker_report` には「ask は 1 回のみ、`msg_a4abd33034ab` に approve 回答を受領して完了」と明記されており、前の ADR(20261022-1350)の承認経路が実機で機能したことが確認された。
  - **reply の後も ask 行はしばらく受信箱に残る**(実測: 完了直後の poll で `asks[]` に同じ ask が残る。のちに(≈15 分後)peek / `--all` ともに行は消える)。
  - **同じ ask への返信には冪等性がない**(実測: 同じ ask に 2 回返信しても、2 回目は拒まれず `duplicate: false` / `answer_message_id: null` で通り、回答は複数積まれる。旧記述の「`duplicate: true` で冪等に返る」は誤りと確定)。
  - orca-mcp 側の修正: poll は asker task がすでに終端(`completed` / `failed` / `cancelled`)の ask を `asks[]` と `kind: ask` から外し、warnings に記録する。呼び出し Run の task-list に現れない sub-run 由来の ask は判定不能なので残す。
- 前の ADR の決定(承認は ask / reply、タイムアウトは `ask --resume` で待つ、中止は `orca_send_message`)はこの実測で変わらない。

## Decision

- 依頼者・Commander とも、**同じ ask への返信は 1 回に絞る**。reply の直後に ask 行が再掲されても(asker task が終端になる前の僅かな期間)、同じ `asks[].messageId` には返信しない。orca-mcp の poll は asker task が終端の ask を `asks[]` から外すので、通常は再掲に届かない。手動での返信は特に 1 回に限る。
- 「ask のタイムアウト上限(30 分)の根拠」と「fenced-on-peek の正確な意味」は引き続き orca-mcp 側の残項目(`run-seat-ownership.md` §10)で、この E2E では検証していない。

## Alternatives

- **orca-mcp 側に reply を冪等にする修正を依頼する:** reply コマンド自体は同じ ask への 2 回目を区別しない構造で、MCP 側の poll による asker-task 終端除外で実用上は防げる。CLI / API 変更は依頼が来てから(未依頼、前の ADR と同じ方針)。採らなかった。
- **ask 行の残存を orca-mcp 側だけの問題とする:** 残存は依頼者側の poll にも見える(2 回目の poll に `asks[]` が出る)ため、返信規則は artifacts 側の AGENTS.md / README にも書く。採用。

## Consequences

- 同じ ask への返信が複数回行われた場合の回答の重複は、orca-mcp 側の poll 除外と依頼者側の「1 回に絞る」規則の 2 段構えで防がれる。
- reply 後も ask 行がしばらく残ることは契約の一部として受け入れる(orca-mcp 側が warnings に外した旨を記録するので、依頼者は `asks[]` が空になった poll を根拠に判断できる)。
- 前の ADR(20261022-1350)は引き続き accepted(置き換えない。本 ADR は実測の補足と規則の明文化)。
