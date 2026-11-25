# 変更履歴

このテンプレートのバージョンは [Semantic Versioning](https://semver.org/lang/ja/) に従います。
基準は「テンプレートから作ったリポジトリにある `reqs/` / `projects/` の記録に影響するか」です。

- パッチ: 文言の修正・説明の補足(エージェントの動きも記録の形も変わらない)
- マイナー: 手順の追加・変更、テンプレートへの任意項目の追加など、既存の記録はそのままでよい変更
- メジャー: フォルダ構成・依頼 ID や ADR の命名・frontmatter の必須項目の変更など、既存の記録を直す必要がある変更

1.0.0 より前(0.x)の間は、ルールを固めている途中です。既存の記録を直す必要がある変更もマイナーで行うことがあり、その場合は変更点にそう明記します。

## [未リリース]

## [0.1.0] - 2026-11-28

最初の公開版。orca-mcp-server 1.0.0 の Commander への固定の指示(子 Run・ask / reply による承認・`orca_send_message` による中止)を前提にしています。

- フォルダ構成: `reqs/`(依頼の記録)と `projects/`(成果物)を最上位で分ける。どちらも空で始まる
- 命名: 依頼 ID `YYYYMMDD-HHMM_<slug>`、ADR `YYYYMMDD-HHMM-<slug>.md`、コミット `req(<依頼ID>): <要約>`
- Commander / Worker の手順(`AGENTS.md`): 受付・計画・実装・記録・承認・マージと push・完了報告、失敗と中止の記録
- 雛形(`templates/`): request / plan / report / PROJECT / ADR
- テンプレートから private のリポジトリを作り、タグで更新を取り込む使い方(`README.md`)
- CI: コミットのメールアドレスとファイルの中身の点検(パターンは secret)

[未リリース]: https://github.com/bptoji/orca-artifacts-template/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/bptoji/orca-artifacts-template/releases/tag/v0.1.0
