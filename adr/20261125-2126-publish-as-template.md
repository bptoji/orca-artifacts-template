---
status: accepted
date: 2026-11-25
request: null                   # orca-mcp-server 経由ではなく、リポジトリの運用として決定
supersedes: []
superseded_by: []
---

# 運用ルールを public のテンプレートとして切り出し、バージョンで配る

## Context

- このリポジトリの運用ルール(README / AGENTS.md / templates / ADR)は、orca-mcp-server を使う人がそのまま使える形になっていたので、公開したい。
- 一方で、依頼の記録(`reqs/`)と成果物(`projects/`)は公開に向かない。また、元のリポジトリの履歴には公開できない情報(コミットのアドレスなど)が含まれていた。
- GitHub の Fork は、public のリポジトリからは public にしかならず、自分のリポジトリを同じアカウントにフォークすることもできない。
- 運用ルールは今後も orca-mcp-server の変更に合わせて変わる。テンプレートを使う側が、どの版のルールで運用しているかを分かるようにしたい。

## Decision

1. **新しいリポジトリ `orca-artifacts-template` を、最初のコミットから作る。** 元のリポジトリの履歴は持ち込まない。運用ルールのファイルだけを持ち込み、`reqs/` と `projects/` は空(`.gitkeep` のみ)にする。
2. **持ち込んだ ADR は、公開向けに最小限だけ直す。** 「既存の ADR は書き換えない」原則の例外として、このリポジトリの最初のコミットの時点で次だけを直した。判断の内容は変えていない。
   - `20261012-1510-commander-pushes-master.md`: private のリポジトリの URL を外した。
   - `20261018-1741-follow-orca-mcp-child-run-and-ask.md`: 公開前の orca-mcp-server の開発時のコミットハッシュと、テンプレートに含まれない依頼 ID への参照を外した。`request` には注記を付けた。
   - `20261022-1350-follow-orca-mcp-seat-separation-and-reply.md` / `20261022-1552-follow-orca-mcp-ask-e2e.md`: 公開されていない PR 番号・コミットハッシュを外し、公開されている orca-mcp-server の設計文書へのリンクに置き換えた。`request` には注記を付けた。
3. **Semantic Versioning でタグを付ける。** 基準は「テンプレートから作ったリポジトリの記録に影響するか」(詳細は `CHANGELOG.md`)。最初の公開版を `v0.1.0` とし、ルールが固まるまでは 0.x で運用する(0.x の間は、既存の記録に影響する変更もマイナーで行うことがある)。
4. **テンプレートから作るリポジトリは private で運用し、`upstream` リモート経由でタグを merge して更新を取り込む。** GitHub の Fork や「Template repository」機能は使わない(前者は private にできず、後者は更新を取り込めないため)。
5. **運用ルールはテンプレート側だけで変更する。** テンプレートから作ったリポジトリ(`upstream` がある)では、Commander は運用ルールのファイルを変更せず、`ask` で報告する(AGENTS.md に追記)。
6. **テンプレートの `master` は保護し、PR と CI を通して変更する。** テンプレートから作ったリポジトリでは、これまでどおり Commander が承認後に `master` に直接 push する(保護しない)。
7. **CI で漏えいを点検する。** コミットのアドレスとファイルの中身を、secret `FORBIDDEN_EMAIL_PATTERN` のパターンで点検する。パターンはワークフローにもログにも出さない。

## Alternatives

- **元のリポジトリの履歴を書き換えて公開する(`git filter-repo` など):** すべてのコミットのアドレスを書き換え、`reqs/` / `projects/` も履歴から消す必要があり、漏れの確認が難しい。公開したいのはルールの最新の状態だけなので、採らなかった。
- **テンプレートから作ったリポジトリでも PR を必須にする:** 承認はすでに親 Run への `ask` で行っており、AGENTS.md の手順 5〜6 と push の ADR を作り直す必要がある。今回の目的とは独立した変更なので、採らなかった(必要になったら新しい ADR で決める)。

## Consequences

- テンプレートには、元のリポジトリでの経緯(依頼の記録や公開前の orca-mcp-server の開発時の履歴)は残らない。ADR の Context から辿れない参照には注記を付けた。
- テンプレートから作ったリポジトリは、`git describe --tags` で取り込んでいるルールの版が分かる。
- テンプレートから作ったリポジトリで運用ルールを直したくなったら、テンプレートに PR を出してリリースし、タグを取り込む、という手間がかかる。
