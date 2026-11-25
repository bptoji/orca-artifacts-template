---
name: project-slug
kind: [code]                    # code | doc | other（複数可）
created_by: YYYYMMDD-HHMM_slug  # このプロジェクトを作った依頼 ID
extract: planned                # none | planned | done（別リポジトリへの切り出し）
---

# <プロジェクト名>

## 概要

<!-- 何のための成果物か -->

## 現状

<!-- 今どういう状態か。依頼で変わったら更新する -->

## 構成

<!-- 主要なファイル・ディレクトリ -->

## 依頼履歴の調べ方

```bash
grep -rl "targets:.*project-slug" reqs/
```
