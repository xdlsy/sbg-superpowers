# Requirements Format (RR → IR → FuR → AR)

Authoritative schema for long-horizon requirement assets under `docs/requirements/`.
Referenced by `sbg-superpowers:brainstorming` (produces them) and `sbg-superpowers:resuming-work`
(reads them to resume).

## Hierarchy

- **RR** — raw user input (the terminal prompt).
- **IR** — clarified requirement (after brainstorming). One directory per IR.
- **FuR** — a functional phase; an IR decomposes into N FuRs **up front** (all at once).
- **AR** — allocated requirement = a task in a FuR's `plan.md` (produced by `writing-plans`,
  executed by `subagent-driven-development`).

## Directory layout

Multi-FuR IR:

```
docs/requirements/<IR-slug>/              # slug = kebab-case
  spec.md                                  # IR + full FuR list + progress YAML + revision log
  <FuR-A-slug>/design.md                   # FuR design (brainstorming output)
  <FuR-A-slug>/plan.md                     # FuR AR/task list (writing-plans output)
  <FuR-B-slug>/{design.md, plan.md}
```

Single-FuR IR (no decomposition):

```
docs/requirements/<IR-slug>/
  spec.md                                  # IR + design merged + progress + revision log
  plan.md                                  # AR/task list
```

`docs/requirements/INDEX.md` holds the global dashboard — one row per IR.

## Progress YAML (bottom of spec.md)

Single source of truth for cross-session navigation. Updated after every layer
and every FuR. Skills locate it by the ` ## 项目进度` heading + the ```yaml fence
and replace the block whole.

```yaml
status: in_progress          # draft | in_progress | blocked | done
phase: execute               # design | plan | execute | done — current global layer
overall:
  fur_done: 1/3              # FuRs fully complete
  layer: { design: 3/3, plan: 3/3, execute: 1/3 }
updated:
  sha: <git-sha>             # last commit that touched progress
  note: <one-line summary>
next:                        # (phase, FuR) hint; resuming-work recomputes from phase+furs
  phase: execute
  fur: FuR-B
  artifact: FuR-B/plan.md    # design layer → design.md; plan/execute layer → plan.md
  ar: AR-3                   # execute layer only
furs:                        # ordered; written once at decomposition, only status changes after
  - id: FuR-A
    name: <human-readable name>
    status: done             # not_started | designed | planned | executing | done | blocked
    design: FuR-A/design.md
    plan: FuR-A/plan.md
    ar: 3/3                  # execute layer; best-effort — authoritative AR state in plan.md checkboxes
```

**Layered state machine.** IR `phase`: `design → plan → execute → done`. Each FuR
`status`: `not_started → designed → planned → executing → done`. A layer advances
only when **every** FuR has cleared it (breadth-first: design all → plan all → execute all).

**Where AR detail lives.** The YAML tracks layer + FuR state. Per-AR (task) status
lives in each `<FuR>/plan.md` checkbox (`- [ ]` / `- [x]`) plus
`subagent-driven-development`'s `.superpowers/sdd/progress.md` scratch ledger.

## INDEX.md

```markdown
# 需求看板

| IR | 状态 | FuR 进度 | 路径 |
|---|---|---|---|
| <slug>: <title> | 进行中 | 2/3 | docs/requirements/<slug>/ |
```

## Revision log

Append-only, at the end of `spec.md` (or a FuR's `design.md`). One entry per edit
to the original content — core reason + what changed:

```markdown
## 修订记录
- <sha> (<date>)：<核心修改原因>。<修改内容>。
```

Adding a FuR later = new `<FuR>/` dir + append to the `furs` list + one revision
entry. The revision log is **history**; the progress YAML is **current state** —
keep them separate.
