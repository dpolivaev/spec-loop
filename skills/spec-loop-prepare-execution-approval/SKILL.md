---
name: spec-loop-prepare-execution-approval
description: >-
  Mandatory only on the task-file path of `spec-loop-plan-task`. Use
  when an active task file already exists and the next user-facing
  action would otherwise present task-file work for evaluation,
  feedback, review, or execution approval.
---

If no task file is active, the current increment is unclear, or the task
is chat-only, continue under [spec-loop-plan-task/SKILL.md](../spec-loop-plan-task/SKILL.md)
instead.

## Required guidance

Read [execution-approval-guidance.md](execution-approval-guidance.md),
[spec-loop-plan-task/common-task-guidance.md](../spec-loop-plan-task/common-task-guidance.md), and
[spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md).
Use the [spec-loop-plan-task/readiness-guidance.md](../spec-loop-plan-task/readiness-guidance.md)
at the readiness check. Read the following only as applicable:

- [spec-loop-plan-task/scenario-and-glossary-guidance.md](../spec-loop-plan-task/scenario-and-glossary-guidance.md)
  when checking Scenario, Glossary, or new terms needed to review Design,
  diagrams, or Test specification. Use the
  “Diagram Rules” in [spec-loop-write-glossary/glossary-format.md](../spec-loop-write-glossary/glossary-format.md#diagram-rules)
  when checking a task visual glossary.
- [spec-loop-plan-task/diagram-syntax-guidance.md](../spec-loop-plan-task/diagram-syntax-guidance.md)
  when writing, revising, or checking diagram syntax or planned-change markers.
- [spec-loop-write-readable-tests/SKILL.md](../spec-loop-write-readable-tests/SKILL.md)
  and its [spec-loop-write-readable-tests/spec-loop-task-verification.md](../spec-loop-write-readable-tests/spec-loop-task-verification.md)
  when checking or revising the Test specification.
- [spec-loop-plan-work-breakdown/SKILL.md](../spec-loop-plan-work-breakdown/SKILL.md)
  when checking a file-based work breakdown.

If the work returns to planning-form selection or drafting beyond
readiness repairs, follow [spec-loop-plan-task/SKILL.md](../spec-loop-plan-task/SKILL.md).
Use [spec-loop-plan-task/planning-form-selection-guidance.md](../spec-loop-plan-task/planning-form-selection-guidance.md)
if the finding reopens the planning form; do not rerun selection simply
because the task has reached approval preparation.

## Readiness loop

Follow the [readiness loop](execution-approval-guidance.md#3-readiness-loop)
for repairs and the [allowed outcomes](execution-approval-guidance.md#2-allowed-user-facing-outcomes)
for the review gate. Its branches use
[spec-loop-compact-task-file/SKILL.md](../spec-loop-compact-task-file/SKILL.md)
when compaction is needed and
[spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md)
when an important open decision remains.

## After approval

After task-file execution approval:
- implementation work is governed by
  [spec-loop-implementation-flow/SKILL.md](../spec-loop-implementation-flow/SKILL.md);
- investigation work stays under the `spec-loop-plan-task` task-file
  path: perform only the approved investigation, record final output in
  `Findings`, satisfy any `Test specification`, and move the task or
  subtask to `review`.
