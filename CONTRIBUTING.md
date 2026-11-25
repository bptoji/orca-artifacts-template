# コントリビューション

Issue・PR を歓迎します。個人で保守しているので、大きな変更は先に Issue で相談してもらえると助かります。

## 変更の流れ

1. `master` からブランチを切って変更し、PR を出します(`master` へは直接 push できません)。
2. CI(`leak check`)が通ることを確認してマージします。
3. リリースするときは、`CHANGELOG.md` の「未リリース」をバージョンの節に移し、`vX.Y.Z` のタグを付けて GitHub Release を作ります。

バージョンの上げ方(パッチ / マイナー / メジャー)は [CHANGELOG.md](./CHANGELOG.md) の冒頭にあります。

## PR を出す前に

- 運用ルールを変える変更では、ルートの `adr/` に ADR を追加してください(`templates/ADR.md` を使用)。
  既存の ADR は書き換えず、判断を変える場合は新しい ADR の `supersedes` に古い ADR を書きます。
- `reqs/` と `projects/` には何も追加しないでください(テンプレートでは空のままにします)。
- 会社名・個人のメールアドレス・手元の環境のパスや ID など、公開すべきでない情報を含めないでください。
  コミットのアドレスには GitHub の noreply アドレスを使うことを勧めます
  (`git config user.email <id>+<user>@users.noreply.github.com`)。
- リポジトリの文章は日本語で書きます。

## ライセンス

コントリビューションは [MIT License](./LICENSE) で提供されるものとします。
