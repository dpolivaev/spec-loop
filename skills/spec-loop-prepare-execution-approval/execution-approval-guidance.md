# Execution-approval guidance for task-file work

This file defines the task-file readiness loop and the user-facing
review and implementation or investigation approval gate. Shared task
requirements stay in the planning guidance.

Optional compact examples:
- [examples/example-task-session-state-boundary.md](examples/example-task-session-state-boundary.md)
- [examples/example-task-serialized-payload-change.md](examples/example-task-serialized-payload-change.md)

Use the examples as pattern collections, not as required task size.

## 1. Source of truth

Use the active task or active subtask and its required shared context.
Update the same task file; do not create another task artifact or a
pre-execution status. Check other open subtasks for the work breakdown
and for consistency on decisions that affect them. Do not fully design
them or require them to be ready.

Use the required guidance listed in [SKILL.md](SKILL.md). Record new
readiness-check decisions in the active task so it stays consistent.

## 2. Allowed user-facing outcomes

Only these outcomes are allowed.

### A. Task review may proceed

Polish the task for human design review before showing it to the user.

If the next action is the internal execution-approval gate, ask the
User to approve the planned implementation or investigation.
`Execution approval` is an internal workflow term; do not use that
phrase in user-facing approval requests.

Use approval language such as:
- for implementation work:
  `The task is ready to implement after your approval.`
  `Please review it and tell me whether to implement it.`
- for investigation work:
  `The investigation plan is ready to run after your approval.`
  `Please review it and tell me whether to run the investigation.`

Do not say only `ready for review`, because `review` is overloaded
between design review and post-execution review state.

### B. Review is blocked

Do not show the task as reviewable and do not ask for execution
approval.

State clearly that the task is not yet review ready, and list the exact
missing items.

### C. Clarification is required

If any important open decision remains during approval
preparation, the task is not review ready.

Keep the work in PLAN, invoke [spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md) in
the same turn, and ask only the exact questions still needed to resolve
those open decisions through that workflow.

Approval preparation and any clarification it invokes both stay in
PLAN. They do not freeze the active task.

## 3. Readiness loop

Before seeking execution approval, follow the
“Planning completion process” in [spec-loop-plan-task/common-task-guidance.md](../spec-loop-plan-task/common-task-guidance.md#planning-completion-process)
and repair the active task in place for the current work item.
Recheck affected content and dependencies after each correction;
repeat broader checks when affected or required by governing instructions.

If readiness checks fail, use this branch order:
1. If the failure is directly fixable in the active task, fix it and
   recheck under that process.
2. If the failure can be resolved from existing evidence, update the
   active task and recheck under that process.
3. If compaction is needed, use
   [spec-loop-compact-task-file/SKILL.md](../spec-loop-compact-task-file/SKILL.md), then resume this skill.
4. If any important open decision remains, use outcome C
   immediately.
5. Use outcome B only for non-question blockers that remain after the
   applicable direct fixes and evidence-based updates, or when the
   user explicitly asked for status-only feedback.

Do not silently restructure task files. For a no-subtask
implementation task, check this before approval: is it clearly safe to
review, implement, test, and accept this as one piece — including
whether any structural finding from the
[Code and test structure check](../spec-loop-plan-task/common-task-guidance.md#code-and-test-structure-check)
should become a standalone preparatory refactoring subtask first?

If not, the task is not approval-ready. Do not seek execution
approval. List the visible slices or the uncertainty. If one rewrite is
obvious, recommend it. Ask whether to apply it now, unless the User
already rejected that rewrite for the same work item. Continue without
asking only when the no-subtask structure is clearly right.

Use the same ask-first rule when splitting the active subtask may make
the work clearer, safer, or easier to review and test.

If the User agrees, restructure in place, keep only genuinely shared
context at task level, move subtask-specific Research, Analysis,
Design, Test specification, and Findings into the relevant subtask,
avoid parallel task-level and subtask-level restatements of the same
material, then use [spec-loop-compact-task-file/SKILL.md](../spec-loop-compact-task-file/SKILL.md) and
resume this skill.

After restructuring and compaction and before re-running readiness
checks, verify that no needed content was lost or moved incorrectly,
that no meaning changed unintentionally, that shared and
subtask-specific content now have one authoritative location at the
correct level, and that no contradictory duplicate statements remain.

Then re-run readiness checks and continue approval preparation. If the
User declines, continue approval preparation on the current
structure.

Check that the task records the User's decisions correctly and agrees with
relevant project documents. Apply
“Keep each explanation in one place” in [spec-loop-plan-task/common-task-guidance.md](../spec-loop-plan-task/common-task-guidance.md#keep-each-explanation-in-one-place).

## 4. Research and Design review preparation

Check the current increment and its required task-level diagrams against
both the requirements in the “Diagrams” section of
[spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#diagrams)
and the syntax guidance in
[spec-loop-plan-task/diagram-syntax-guidance.md](../spec-loop-plan-task/diagram-syntax-guidance.md).
Check required diagram content, planned-change markers, packages,
displayed-text escaping, and the ordering of related prose. Any
applicable violation blocks approval; fix it through the readiness loop.
Keep every diagram and its detail when removing duplicated prose.

## 5. Readiness checks

Before showing task-file work for evaluation or requesting approval,
read and apply the [spec-loop-plan-task/readiness-guidance.md](../spec-loop-plan-task/readiness-guidance.md)
and the diagram checks above. An unresolved material decision blocks
approval; use the readiness loop to resolve it or report the blocker.
For task decomposition, apply the ask-first rule in the readiness loop:
seek approval only when the current structure is clearly suitable or
when the User has declined the relevant rewrite and the other checks
pass.

## 6. Diagram choice

Use the smallest diagram set that makes the increment reviewable.
Typical choices:
- class diagram when current or target class design, structural
  ownership, or review-relevant members matter;
- component diagram for subsystem or plugin boundaries; and
- sequence diagram when runtime flow or control handoff matters.

Do not add diagrams for decoration. Use them only when they make the
review faster and clearer.

When a compact identifier list is enough, do not turn it into a second
structural artifact.
