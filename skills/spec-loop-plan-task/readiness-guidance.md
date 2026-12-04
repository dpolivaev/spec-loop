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
- For implementation work, compare `Analysis`, when present, with `Design`
  and `Test specification`. Check that `Design` states what to implement
  for each final decision that affects implementation, and that `Test
  specification` states what to check where verification is needed. Check
  for omissions as well as contradictions. If a decision changes, recheck
  the affected sections.
- Apply the rules for [living documents](common-task-guidance.md#living-documents),
  including Research and Design requirements. Any `Implementation notes`
  describe the current implementation, not the target state.
- Check every new term needed to review Design, diagrams, or Test
  specification using the
  [Scenario and Glossary guidance](scenario-and-glossary-guidance.md),
  even if neither Scenario nor Glossary is present. Check whether those
  sections are required and that any required visual glossary matches
  its text.
- Follow the [spec-loop-write-readable-tests/spec-loop-task-verification.md](../spec-loop-write-readable-tests/spec-loop-task-verification.md)
  and the applicable [formatting rules](common-task-guidance.md#formatting), including fenced
  blocks nested under task sections. On the task-file path also check the
  applicable [Research and Design diagram requirements](task-file-path-guidance.md#diagrams).

These checks apply to the current subtask plus its needed task-level
context if the task uses subtasks. Approval preparation on the task-file
path governs how to handle a failed check and how to ask for approval.
