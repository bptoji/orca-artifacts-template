# セキュリティポリシー

## 報告

このテンプレートの手順に、秘密情報の漏えいや意図しない push・マージにつながる問題を見つけたら、
**公開の Issue / PR には書かず**、GitHub の [Private vulnerability reporting](https://github.com/bptoji/orca-artifacts-template/security/advisories/new) で知らせてください。

orca-mcp-server の問題は[そちらの SECURITY.md](https://github.com/bptoji/orca-mcp-server/blob/master/SECURITY.md) へ、
Orca 本体や各エージェント(Codex / Claude Code など)の問題は、それぞれのプロジェクトへ報告してください。

## 運用上の注意

- 依頼の記録(`reqs/`)と成果物(`projects/`)には、依頼の原文や作業の詳細がそのまま残ります。
  テンプレートから作ったリポジトリは、原則として **private** で運用してください。
- Commander は承認を得たうえで `origin/master` に push します。`origin` が公開リポジトリを指していないことを確認してください。
