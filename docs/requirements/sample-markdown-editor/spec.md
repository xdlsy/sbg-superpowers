# SAMPLE — Markdown Editor (format reference)

> **这是一个格式样例**，不是真实需求。用于演示 IR 目录布局与 progress YAML，
> 并作为 `sbg-superpowers:resuming-work` 的测试靶子。可随时删除。

## IR: Markdown Editor

一个小的多 FuR 需求：做一个带编辑引擎和实时预览的 Markdown 编辑器。

### FuR 清单（一次性分解）
- **FuR-A / editing-engine**: 解析并编辑 Markdown 文本。
- **FuR-B / preview-pane**: 渲染 HTML 预览，编辑时实时刷新。

## 项目进度

```yaml
status: in_progress
phase: execute
overall:
  fur_done: 1/2
  layer: { design: 2/2, plan: 2/2, execute: 1/2 }
updated:
  sha: a1b2c3d
  note: editing-engine 执行中，AR-2 完成，进入 AR-3
next:
  phase: execute
  fur: editing-engine
  artifact: editing-engine/plan.md
  ar: AR-3
furs:
  - id: FuR-A
    name: editing-engine
    status: executing
    design: editing-engine/design.md
    plan: editing-engine/plan.md
    ar: 2/4
  - id: FuR-B
    name: preview-pane
    status: planned
    design: preview-pane/design.md
    plan: preview-pane/plan.md
    ar: 0/3
```

## 修订记录
- a1b2c3d (2026-07-20)：初始化为格式样例。
