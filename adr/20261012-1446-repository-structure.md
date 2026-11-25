---
status: accepted
date: 2026-10-12
request: null                   # orca-mcp 経由ではなく、リポジトリ立ち上げ時の設計として決定
supersedes: []
superseded_by: []
---

# orca-mcp の成果物リポジトリの構成と運用

## Context

- orca-mcp の `orca_delegate_task` で受けた依頼を、Commander エージェントが処理し、成果物をこのリポジトリに保存する。
- 依頼ごとに Orca が個別の worktree とブランチを作り（作成時点のローカル `master` から分岐。`baseRef: "master"` を実測で確認）、依頼は並行して処理される。
- 成果物に対する改善依頼も来る。1 つの依頼が複数のプロジェクトにまたがることや、ほかの依頼の成果物を変更することもある。
- 成果物の種類はドキュメント・コード・その他。コードは将来、別のリポジトリに切り出す想定で、`master` 上で動かすことは想定しない。
- orca-mcp が Commander に渡すのは汎用の固定指示と Goal / Repository / Constraints だけで、このリポジトリのルールは知らない。また、承認ゲートなしでは merge しないよう指示されている。
- `orca_cancel_task` は Commander のプロセスごと止めるため、止められた Commander は記録を残せない。

## Decision

1. **最上位で `reqs/`（依頼）と `projects/`（成果物）を分ける。** 依頼が複数のプロジェクトにまたがるため、依頼をプロジェクトの下には置かない。成果物は種別（docs / code / etc）ではなくプロジェクトで分け、種別は `PROJECT.md` の `kind` に書く。
2. **依頼とプロジェクトの対応は `request.md` の `targets` だけで管理する。** プロジェクト側に依頼履歴の共有ファイルは作らない（並行マージで競合するため）。
3. **ID には連番を使わず、日時 + slug にする。** 依頼は `YYYYMMDD-HHMM_<slug>`、ADR は `YYYYMMDD-HHMM-<slug>.md`（JST）。並行する worktree での採番の衝突を避け、同じ日の複数の依頼にも対応するため。
4. **依頼ごとに `request.md` / `plan.md` / `report.md` を作る。** 進捗はブランチ上にしかないため、frontmatter に途中経過の状態は持たず、最終的な `outcome`（done / partial / failed / cancelled）だけを残す。orca の `taskId` / `runId` と実際のブランチ名を記録する。
5. **ADR はプロジェクトごとに `projects/<name>/adr/` に置く。** このリポジトリ自体の運用に関する ADR はルートの `adr/` に置く。ADR は書き換えず、判断を変えるときは新しい ADR で置き換える（supersede）。
6. **マージは、Commander が承認ゲートを出し、`orca_resolve_gate` で承認された後に Commander が行う。** メイン worktree に対して `git -C <main> merge --no-ff` を実行する。競合を解消した場合は再度ゲートを出す。メイン worktree では直接作業しない。
7. **失敗・中止した依頼も、`reqs/<id>/` だけを `master` に記録する。** 中止は `orca_send_message` で伝え、Commander は明示的な指示がなくても、中止の記録を作ってからマージのゲートを出す。`orca_cancel_task` は最終手段にする。
8. **ルールの置き場所:** 人間・依頼者向けは `README.md`、エージェント向けの手順は `AGENTS.md`（`CLAUDE.md` は `@AGENTS.md` を読み込むだけ）。
9. **orca-mcp サーバーは、このリポジトリの Orca ターミナルから起動する。** orchestration コマンドが依頼元のターミナルのハンドルを必要とするため。

## Alternatives

- **種別を最上位にする（`docs/` / `code/` / `etc/`）:** 1 つのプロジェクトが複数の種別を持つと分断され、種別が変わるとフォルダの移動が必要になるため、採用しない。
- **依頼をプロジェクトの下に置く:** 複数のプロジェクトにまたがる依頼を表現できないため、採用しない。
- **連番の依頼 ID:** 並行する worktree で衝突するため、採用しない。
- **ADR を依頼ごとに置く:** プロジェクトの判断が依頼ごとに散らばり、置き換え関係を追えないため、採用しない。
- **中止を `orca_cancel_task` で直接行う:** 中止の記録が残らないため、通常の手段にはしない。

## Consequences

- 依頼の履歴は `grep` / `git log --grep` で導き出す必要がある（一覧ファイルはない）。
- 同じプロジェクトへの並行した依頼は、後からマージする側が競合を解消し、再承認を受ける。
- 2 つの新規依頼が同じプロジェクト名を選んだ場合、マージ時の競合で検出し、ゲートで改名または統合を判断する。
- プロジェクトは自己完結させる必要がある（ルートに依存関係を置かない）。
- 将来リモートを追加すると Orca の既定ベースが変わる可能性がある。その場合は `orca repo set-base-ref master` で固定する。
