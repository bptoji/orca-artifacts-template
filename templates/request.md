---
id: YYYYMMDD-HHMM_slug          # 依頼 ID（JST）。フォルダ名と同じ
type: new                       # new | revise
targets: []                     # 対象プロジェクト名（複数可）。依頼⇔プロジェクト対応の唯一の正
related: []                     # 参照・変更する過去の依頼 ID
orca:
  taskId: task_xxx
  runId: run_xxx                # Commander の task が属する親 Run
  childRunId: run_xxx           # Commander が作った子 Run（Worker の task はここ）
branch: <git branch --show-current>
base: <取り込み後の master のコミット>
created: YYYY-MM-DDTHH:MM:SS+09:00
---

# <依頼タイトル>

## Goal

<!-- 何を達成するか。spec を Commander が整理したもの -->

## Constraints

<!-- orca_delegate_task の constraints と、spec 内の制約 -->
-

## Acceptance criteria

<!-- 完了と判断できる観測可能な条件 -->
- [ ]

## Original spec

<!-- orca-mcp-server から渡された spec の原文。手を加えない -->

```text
```
