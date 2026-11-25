---
status: accepted
date: 2026-10-12
request: null                   # orca-mcp 経由ではなく、リポジトリの運用として決定
supersedes: []
superseded_by: []
---

# 承認後のマージに続けて Commander が origin/master に push する

## Context

- GitHub のリポジトリを `origin` として追加した。
- [20261012-1446-repository-structure.md](./20261012-1446-repository-structure.md) では、Commander はローカルの `master` へのマージまでしか行わず、GitHub への反映は誰がするか決まっていなかった。
- orca-mcp の Commander への固定指示は「承認ゲートなしで merge / push しない」であり、ゲートを経れば push してよい。
- 別のワークツリーから、対話プロンプトを無効にした状態（`GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`）で `git push --dry-run origin master` を実行し、Git Credential Manager の認証が通ることを確認した。
- リモートを追加すると、Orca がワークツリーを作るときの既定の分岐元が `origin/master` に変わる可能性がある。Commander がローカルにマージしてから push するまでの間は `origin/master` が遅れているため、そこから分岐すると古い状態から作業が始まる。

## Decision

1. マージの承認ゲートで、push までまとめて承認を取る。承認後、Commander が `master` にマージし、続けて `origin master` に push する。
2. push の前に `git fetch origin` と `git merge --ff-only origin/master` を行い、ローカルの `master` が origin より遅れていないことを確かめる。
3. 対話プロンプトは無効にする（`GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`）。認証が必要になってもプロンプトで止まらず、エラーで終わるようにするため。
4. `--force` は使わない。fast-forward できない、または push に失敗した場合は、その時点で止めてゲートで報告する。
5. Orca の既定の分岐元を、ローカルの `master` に固定する（`orca repo set-base-ref --ref master`）。
6. 改行コードは `.gitattributes` で LF に統一する（`.bat` / `.cmd` のみ CRLF）。

## Alternatives

- **人間が適宜 push する:** 押し忘れで GitHub の内容が古くなり、別の PC から状況を確認できなくなるため、採用しない。
- **push 用に別のゲートを出す:** 承認の手間が倍になり、マージと push の間に止まった状態が生まれやすいため、採用しない。

## Consequences

- 承認 1 回で、GitHub まで反映される。
- 認証の期限切れなどで push が失敗すると、「ローカルにはマージ済み、push は未完了」という状態が生まれる。この場合はゲートで報告されるので、人間が対処する。
- 別の場所から `origin/master` に直接 push すると、次のマージの fast-forward 確認で止まる。`origin/master` に変更を入れるのは、原則として Commander だけにする。
