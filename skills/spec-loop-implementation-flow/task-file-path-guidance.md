# Task-file Path Guidance for `spec-loop-implementation-flow`

This file applies only on the Task-file path during
implementation.

Use it with the shared core in
[implementation-flow-guidance.md](implementation-flow-guidance.md).
For task-file identification, lifecycle changes, and task-scoped
commits, read the applicable sections of the planning companion:
“Task-file path readiness” in [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#task-file-path-readiness),
“Task Artifacts and Administration” in [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#task-artifacts-and-administration),
and “Task States” in [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#task-states).
Apply the heading/status search rule even without subtasks. Read the
task-level status before relying on the folder for lifecycle changes.

Apply [Task States](../spec-loop-plan-task/task-file-path-guidance.md#task-states)
at implementation start if the approved task or current subtask is
still in `backlog`. Do not ask for separate permission to change status.

Do not treat the active subtask as self-sufficient. Before
implementation or implementation-time clarification from a subtask,
read the relevant task-level sections and diagrams needed to
understand it correctly.

## 0. Authorized task-file updates

On the task-file path during implementation flow, the active task file
is an approved, reviewer-facing artifact plus a controlled
post-implementation record. Do not treat it as a general scratchpad or
silently normalize it to the code.

Only these task-file edits are allowed:

- add or update `Implementation notes` at the mandatory checkpoint;
- update canonical task sections only when the shared core gives
  explicit authority for that change;
- apply the lifecycle rules above, making only the required status
  or folder changes; and
- perform minimal mechanical cleanup strictly incidental to one of the
  allowed edits above, such as wrapping, indentation, spacing, or
  nearby list-formatting cleanup required to keep the file readable
  and well-formed.

Any other task-file edit during implementation flow requires explicit
User approval.

If the agent discovers that it has already made an unauthorized
Task-file edit during implementation flow, it must stop and disclose
in chat the exact unauthorized edit. It must make no further
Task-file edits except those explicitly approved by the User or
otherwise authorized by this guidance, and must then follow the
applicable shared route before continuing.

## 1. Task-file actions for the shared routes

Use the shared route semantics from
[implementation-flow-guidance.md](implementation-flow-guidance.md).
This file gives the task-file actions for those routes.

For shared route **B. Pause the affected implementation and ask
 targeted User questions**:

- during route-B clarification, update only the minimal affected
  canonical sections in the active task file soon after the User
  confirms each clarification, in the same turn;
- do not ask the User to review those sync edits separately during
  clarification; and
- if unresolved questions remain after a sync and the clarification
  still fits inside the approved design, continue clarification from
  the updated task file.

For shared route **C. Return to PLAN and seek renewed approval**:

- revise the task file as needed;
- use [spec-loop-prepare-execution-approval/SKILL.md](../spec-loop-prepare-execution-approval/SKILL.md) again
  before resuming implementation.

For shared route **D. Seek post-implementation User approval of an
 implemented deviation**:

- if the User approves keeping the deviation, update only the minimal
  affected canonical sections in the active task file before
  continuing the shared completion checkpoint.

## 2. Task-file `Implementation notes` expression

When the shared core requires recording `Implementation notes` on the
Task-file path, use this placement:

- without subtasks: task level;
- with subtasks: the active implementation subtask, unless a genuine
  task-level note is needed.

Example task-file content when notes are relevant:

- **Implementation notes:**
  - **Interpretations:**
    - Treated repeated invite submission as idempotent because the
      approved task required retry-safe behavior but did not define
      duplicate handling precisely.
  - **Tradeoffs:**
    - Kept duplicate detection in the service layer instead of the
      repository so duplicate handling stays testable without
      persistence-coupled error mapping.
  - **Open questions:**
    - Bulk invite behavior is out of scope for the current increment,
      so one deferred decision remains: should bulk invite flow use
      the same idempotency rule as single invite submission?

## 3. Task-file expression of `review`

When the shared completion checklist passes, apply the following
status changes automatically, without asking for confirmation.
Follow [Task States](../spec-loop-plan-task/task-file-path-guidance.md#task-states)
to update or remove the task-level field in place for reopened tasks.
Move the file to `review` only from the `in-progress` folder:

- Without subtasks: move the task from `in-progress` to `review`.
- With subtasks: move the current subtask from `in-progress` to
  `review`.
- If the parent task's status is `in-progress`, set it to `review`
  only when the task-level completion conditions in Task States are
  met. Do not infer the parent task's status from a subtask change.
