---
request: YYYYMMDD-HHMM_slug
outcome: done                   # done | partial | failed | cancelled
merged: true                    # 成果物の変更まで master に入れたか（failed / cancelled は false）
changed: []                     # 変更したファイル・ディレクトリ
adrs: []                        # この依頼で作成した ADR のパス
completed: YYYY-MM-DDTHH:MM:SS+09:00
---

# Report: <依頼タイトル>

## 要約

<!-- 依頼者にそのまま返せる数行。orca_get_task_result の最終報告にも使う -->

## 実施内容

-

## Acceptance criteria の結果

- [x]

## テスト・検証

<!-- 実行したコマンドと結果。実施していないものはその旨を書く -->

## 未解決事項・リスク

-

## 失敗・中止の理由（outcome が failed / cancelled の場合）

<!-- 理由、どこまで進んだか、作業途中の成果が残っているブランチ名 -->

## マージ時の競合（あれば）

<!-- 競合したファイルと解消内容 -->
