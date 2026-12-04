---
name: spec-loop-implementation-flow
description: >-
  Use this skill after execution approval for implementation work in
  an approved chat-only or task-file task. It governs
  implementation-time routing, canonical task updates, and the final
  review checkpoint.
---

If no approved task governs a clear current increment, stop and return to
[spec-loop-plan-task/SKILL.md](../spec-loop-plan-task/SKILL.md).

## Core rules

- Keep the approved active task as the source of truth.
- Do not create a second implementation artifact or silently rewrite
  the task to match the code.
- If important open decisions appear and they could materially change
  scope, constraints, design, or test specification, use
  [spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md) before continuing.
- Chat-only implementation is allowed only while confirmed task state
  can safely remain in chat. If resolved decisions kept only in chat
  would risk loss through compaction or context loss, promote to the
  task-file path before continuing.
- This skill governs only the approved current increment until it
  reaches `review`.
- Return additional implementation work outside that increment to
  [spec-loop-plan-task/SKILL.md](../spec-loop-plan-task/SKILL.md) for
  planning-form selection and any required execution approval.
- Before presenting work as ready, perform the `Implementation notes`
  check.
- If another implementation-related skill conflicts with this skill or
  the governing `spec-loop-plan-task` bundle, stop and ask the User
  which rules should govern.

## Read and path selection

- Choose the active path:
  - task-file path = an approved task file controls the current
    increment
  - chat-only path = an approved canonical chat-only task in chat
    controls the current increment
- Then read:
  - [implementation-flow-guidance.md](implementation-flow-guidance.md)
  - the matching path companion for the active path:
    - [chat-only-path-guidance.md](chat-only-path-guidance.md)
    - [task-file-path-guidance.md](task-file-path-guidance.md)

Read the approved Scope, Constraints, Design, Test specification, and
any other sections or diagrams needed to implement the current increment.
Implement from `Design` and write tests from `Test specification`. Do not
repeat the readiness comparison at implementation start. Read `Analysis`
if you need to understand the decisions and their reasons. If you find a
gap in `Design` or `Test specification`, pause the affected work and follow
the applicable implementation route. Do not fill the gap from `Analysis`.

Do not load the planning bundle at implementation start. Read or use these
references only when the action applies:

- On the task-file path, use the planning companion rules for the
  applicable task-file actions: “Task-file path readiness” in
  [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#task-file-path-readiness),
  “Task Artifacts and Administration” in
  [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#task-artifacts-and-administration),
  and “Task States” in
  [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#task-states).
  For an authorized diagram edit, follow the requirements in the
  “Diagrams” section of
  [spec-loop-plan-task/task-file-path-guidance.md](../spec-loop-plan-task/task-file-path-guidance.md#diagrams)
  and read [spec-loop-plan-task/diagram-syntax-guidance.md](../spec-loop-plan-task/diagram-syntax-guidance.md)
  before revising or checking syntax or planned-change markers. Apply the
  “Diagram Rules” in [spec-loop-write-glossary/glossary-format.md](../spec-loop-write-glossary/glossary-format.md#diagram-rules)
  if the authorized edit affects a task visual glossary.
- On the chat-only path, use
  “Chat-only task revisions” in [spec-loop-plan-task/chat-only-path-guidance.md](../spec-loop-plan-task/chat-only-path-guidance.md#chat-only-task-revisions)
  when recording authorized changes to the task.
- Use [spec-loop-write-readable-tests/SKILL.md](../spec-loop-write-readable-tests/SKILL.md)
  before writing or changing automated tests. Apply the
  [spec-loop-write-readable-tests/spec-loop-task-verification.md](../spec-loop-write-readable-tests/spec-loop-task-verification.md)
  when checking verification or aligning Test specification anchors.
- For approved document actions, use the
  “Living documents” in [spec-loop-plan-task/common-task-guidance.md](../spec-loop-plan-task/common-task-guidance.md#living-documents),
  [spec-loop-write-adr/SKILL.md](../spec-loop-write-adr/SKILL.md) for ADRs,
  and [spec-loop-write-glossary/SKILL.md](../spec-loop-write-glossary/SKILL.md)
  for an AsciiDoc project glossary.
- At the completion checkpoint, apply
  “Keep each explanation in one place” in [spec-loop-plan-task/common-task-guidance.md](../spec-loop-plan-task/common-task-guidance.md#keep-each-explanation-in-one-place).

If a route returns to PLAN, read
[spec-loop-plan-task/SKILL.md](../spec-loop-plan-task/SKILL.md) and the
required guidance for that planning path before changing the plan. For
task-file work that requires renewed approval, use
[spec-loop-prepare-execution-approval/SKILL.md](../spec-loop-prepare-execution-approval/SKILL.md)
and wait for the User's approval before resuming implementation.
