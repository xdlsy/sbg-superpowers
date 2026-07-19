---
name: resuming-work
description: Use when resuming a long-horizon requirement across a new session — an IR with persisted progress under docs/requirements/ that still has pending FuR design, planning, or execution
---

# Resuming Long-Horizon Work

Pick up an in-flight multi-FuR requirement where the last session left off, using the
persisted progress under `docs/requirements/`. **Single responsibility: locate the next
pending action and hand off — never execute the work yourself.**

## When to Use

- A new session, continuing a requirement that has a `docs/requirements/<IR-slug>/spec.md`
  with a progress YAML block.
- The user says "继续" / "resume" / names an IR already in flight.

**Do NOT use** for a brand-new requirement (that's `sbg-superpowers:brainstorming`) or for
single-session work with no persisted progress.

## Process

1. **Find the IR.** Read `docs/requirements/INDEX.md` (or `ls docs/requirements/*/spec.md`).
   If multiple IRs are in flight, list them and let the user pick.
2. **Read the progress YAML** at the bottom of the chosen IR's `spec.md`. Schema:
   `docs/requirements-format.md`.
3. **Recompute the next action from `phase` + `furs`** — do NOT trust the `next` anchor
   blindly (it can drift after compaction). Then drive **one** action, layer-by-layer:
   - `phase: design` → first FuR with no `design` (or `status: not_started`) → hand to
     **brainstorming** scoped to that FuR → `<FuR>/design.md`.
   - `phase: plan` → first FuR with `design` but no `plan` → hand to **writing-plans** →
     `<FuR>/plan.md`.
   - `phase: execute` → first FuR `planned`/`executing` → read its `plan.md` checkboxes,
     find the first unchecked AR → hand to **subagent-driven-development** on that `plan.md`.
4. **After the handed-off action completes**, update the progress YAML (`phase`, the FuR's
   `status`, `layer.*`) and `INDEX.md`, then return to step 3 for the next action — or hand
   back to the user.

## Rules

- **One action per handoff.** Locate, delegate, update progress, then decide whether another
  action follows. Do not run a whole layer yourself.
- **Layer order is fixed:** design all → plan all → execute. Never plan before all designs
  are done; never execute before all plans are done.
- **You do not execute.** Design / plan / implement live in the skills you hand off to. You
  are the navigator, not the driver.
- **Trust the file over memory.** After compaction, the YAML + `git log` are truth; your
  recollection is not.
