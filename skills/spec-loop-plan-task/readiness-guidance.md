# Task readiness guidance

Read this checklist when checking task readiness on either planning path,
not when starting to draft the task. Apply it alongside the required
sections and planning path rules in
[common task guidance](common-task-guidance.md#readiness-for-the-current-task).

Before presenting a task for evaluation or asking the User to approve
EXECUTION, check the current increment and its required shared context:

- The active task, increment, work kind, planning form, and any work
  breakdown fit the work. Do not require later subtasks to be ready.
- The required sections are complete, agree with one another and the
  User's decisions, and satisfy `AGENTS.md` and the selected path.
  Implementation additions have a researched need. Design has exact
  names and boundaries, not placeholders or unresolved material decisions.
- For non-trivial implementation work, the
  [Code and test structure check](common-task-guidance.md#code-and-test-structure-check)
  was performed on the touched production code and tests, and any
  material structural finding has either been planned as a standalone
  preparatory refactoring or explicitly declined by the User for this
  increment.
- Apply the [snapshot consistency check](#snapshot-consistency-check) below.
- Apply the rules for [living documents](common-task-guidance.md#living-documents),
  including Research and Design requirements. Any `Implementation notes`
  describe the current implementation, not the target state.
- Check every new term needed to review Design, diagrams, or Test
  specification using the
  [Scenario and Glossary guidance](scenario-and-glossary-guidance.md),
  even if neither Scenario nor Glossary is present. Check whether those
  sections are required and that any required visual glossary matches
  its text. Check that every visual glossary node label exactly matches
  a term defined in the applicable task or project glossary.
- Follow the [spec-loop-write-readable-tests/spec-loop-task-verification.md](../spec-loop-write-readable-tests/spec-loop-task-verification.md)
  and the applicable [formatting rules](common-task-guidance.md#formatting), including fenced
  blocks nested under task sections. On the task-file path also check the
  applicable [Research and Design diagram requirements](task-file-path-guidance.md#diagrams).

Approval preparation on the task-file path governs how to handle a failed
check and how to ask for approval.

## Snapshot consistency check

Use the boundary in [Task and subtask snapshots](common-task-guidance.md#task-and-subtask-snapshots).
For each material rule, look for a concrete case in which following one
statement would violate another:

1. Identify the actor, starting state and trigger. Start from any section,
   not just Analysis. Compare every statement governing that case, including
   applicable task-level rules, diagrams, and test expectations across
   the affected `backlog` and `in-progress` subtasks.
2. Compare what is required, permitted or forbidden, in what order, and
   what must change or remain unchanged. For a contradiction, cite both
   statements and the case that gives incompatible outcomes. If swapping
   implementation order would change the specified result, resolve the
   conflict or identify the required dependency and its reason.
3. Check that each final decision affecting implementation is reflected in
   Design and each outcome requiring verification in Test specification. A
   missing required outcome is an omission, not a contradictory statement.
   Sections need not repeat rules they do not govern.

Do not seek approval with an unresolved contradiction or required omission.
Use a confirmed decision to align the affected sections; if the intended
rule is unclear, clarify it. Neither section order nor the deployed behavior
decides which rule is intended.

- **Pass:** An implemented `review` subtask discarded edits on reload.
  An open subtask will restore them. Leave the snapshot unchanged.
- **Block:** An `in-progress` subtask requires restoring edits on reload,
  but a `backlog` subtask requires discarding the same edits on the same
  reload. Update both to agree with the confirmed rule; which is
  implemented last must not decide the result.
- **Block:** Scope forbids deployment; Design in the same subtask requires
  replacing the serving app. Following Design would violate Scope.
