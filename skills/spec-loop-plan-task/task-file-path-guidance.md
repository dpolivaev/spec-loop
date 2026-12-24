# Task-file Path Guidance

This file applies only on the task-file path of
`spec-loop-plan-task`.

Read [common-task-guidance.md](common-task-guidance.md) first.
It defines the full format for task files without subtasks, what each
section means, checks required before work starts (including checks for
the current subtask), how to keep task context, formatting rules, and
Test specification requirements for both forms.

This file adds only task-file-specific mechanics: task files,
lifecycle, tracked moves, subtasks, task-file-only testing additions,
and diagram rules.

After execution approval for implementation work on the task-file
path, follow
[spec-loop-implementation-flow/SKILL.md](../spec-loop-implementation-flow/SKILL.md) and its task-file path
companion for implementation-time handling, task-file updates,
`Implementation notes`, and the move into `review`.

## Task-file path readiness

On the task-file path, the task file is the source of truth for the
current task. If the task uses subtasks, it is also the source of
truth for the current subtask plus the task-level context it depends
on.

For every task file, including one without subtasks, search for status
lines and subtask headings before identifying the current subtask,
claiming or changing lifecycle status, seeking execution approval, or
presenting completion:

`rg -n '^## Subtask:|^- \*\*Status:\*\*' <task-file>`

Read task and subtask statuses separately under [Task States](#task-states).
No matches means the task uses the folder status and has no subtasks.
Do not infer the active subtask from the folder or task status. If a
task in `review` or `done` has an `in-progress` subtask, state both
statuses explicitly and base readiness, approval, and completion claims
on the active subtask plus needed task-level context.

Initial backlog tasks and subtasks created by
[spec-loop-plan-work-breakdown/SKILL.md](../spec-loop-plan-work-breakdown/SKILL.md)
may contain only title, required identifier/status metadata, Scope,
Motivation, and already known relevant Constraints until they become
current. Subtasks keep the normal status line.

In tasks with subtasks, the shared readiness rules apply to the active
subtask and any task-level context it depends on. Check affected open
subtasks for consistency, not for full readiness; see
[Task and subtask snapshots](common-task-guidance.md#task-and-subtask-snapshots).

During clarification on the task-file path, the active task file is
the governing artifact. Follow
[spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md) for clarification batching and
recording rules.

Keep the task file aligned with the current final clarification
state, including the `Analysis` section and every affected canonical
section. Record each confirmed decision soon after the User confirms
it, in the same turn, as
“Where to store the result” in [spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md#where-to-store-the-result)
requires, and always sync before clarification returns control to
another workflow.

These sync edits preserve state. Do not ask the User to review them
separately during clarification. If unresolved questions remain after
a sync, continue clarification from the updated task file.

## Task Artifacts and Administration

### 1. Task files

Task files live under the project task directory.

Top-level folders: `backlog`, `in-progress`, `review`, `done`.

- Only `backlog` may have subfolders.
- Backlog subfolder names are organizational only.
- Backlog numbering optional except for task files created by
  [spec-loop-plan-work-breakdown/SKILL.md](../spec-loop-plan-work-breakdown/SKILL.md);
  those use readable three-digit prefixes local to containing folder.
- `review` uses required three-digit review-order prefix, one sequence
  local to the `review` folder.
- `done` uses required three-digit completion-order prefix, one
  global sequence independent of backlog and `review` prefixes.

Task base names: no ticket IDs, abbreviations; use readable
descriptive words.

Refer to tasks by their title as plain text. Do not use task filenames,
paths, or links to task files as references: filenames and paths change
when tasks move between lifecycle folders.

Backlog, review, and done numbering are independent. Same number may
appear in multiple backlog folders, once in `review`, and once in
`done`.

### 2. Task administration

#### Status moves

Apply [Task States](#task-states) to determine whether a task status
change requires a folder move or an edit in place. Apply the naming
and tracked move rules only when the file actually changes folders.

Backlog subfolder moves: organizational only. Adjust backlog prefixes
to fit target. For lifecycle-folder moves, remove any existing
task-order prefix, then apply the target folder's naming rule.
Numbering is never preserved across backlog, `review`, and `done`.

Later implementation follow-up from a task or subtask already in
`review` or `done` returns to PLAN and follows the shared follow-up
rule in [common-task-guidance.md](common-task-guidance.md) before
more implementation work.

Reopen the affected `review` item before revising its implemented
requirements. A change to another open subtask does not by itself
reopen an implemented subtask.

For `done`, ask whether to reuse the same task or subtask or use
separate tracking unless the User has already specified that choice.
Do not substantially rework `done` sections or subtasks unless the
User asks.

#### Tracked moves

Use `git mv` for tracked task files, stage move immediately before
editing. Preserves rename tracking. Don't unstage until ready to
review and commit. For new untracked files: move in filesystem, then
`git add -A`.

#### Commit checks

Before each task-scoped commit, check relevant task files against
[Task States](#task-states). Include modified task files in the same
commit and stage their changes. Do not invent synthetic task-file edits
solely to satisfy this coupling. A commit request does not authorize
a move to `done`.

No generated or local-only artifacts in commits. If accidentally
tracked: untrack, add or update ignore rule before continuing, unless
intentionally versioned.

Before writing commit message: review full change set and purpose.
Message must accurately describe purpose unless User says otherwise.
No misleading commit messages. Task commits: start with **Primary
Identifier** (Ticket ID if present, else full Task Identifier).
Non-task updates may omit identifiers if `AGENTS.md` allows. If User
asks to skip identifiers, honor it.

After code or config changes: run relevant module tests before
reporting.

#### Done cleanup

Keep tasks with status `done` under `done` with global three-digit prefix
(independent of backlog and review prefixes). When moving a task file
into `done`, rename it to the next `done` prefix. Never keep the old
backlog, `in-progress`, or `review` prefix. Delete from working tree
after release tag created.

## Task States

Tasks and subtasks share one lifecycle: `backlog`, `in-progress`,
`review`, `done`.
These status values are an exact enum. No other task or subtask status
values are allowed.

Phases = what work may happen now. Lifecycle states = where tracked
work sits.

Representation:
- The task-level `- **Status:** <status>` immediately after the
  identifier takes precedence over the top-level lifecycle folder.
  If absent, the folder determines task status. Include the field
  only while task status differs from the folder.
- Each `## Subtask:` heading has its own required `- **Status:** <status>`
  line. It never sets the task status.

Lifecycle definitions:
- **backlog** — planned or deferred. New tasks default here.
- **in-progress** — active research, design, implementation, or
  verification.
- **review** — in the User review cycle. Implemented subtasks remain
  snapshots until reopened.
- **done** — User-verified completion.

Task files in `review` or `done` stay there by default. Reopening a task
or subtask does not move or rename the file. Preserve its numeric
prefix to avoid renumbering and unnecessary moves in version control.

- For a reopened task, set the task-level `Status` to `in-progress`.
  Record subsequent status changes in place until the status matches
  the folder again, then remove the field.
- On return to `review`, remove the field in the `review` folder or
  set it to `review` in the `done` folder. On an explicitly requested
  return to `done` in the `done` folder, remove the field.
- For other task transitions, move the file to the target folder.
  In particular, completing a task in the `review` folder still
  requires the normal move to `done` on explicit User request.
- For a subtask transition, update its own status line. Reopening
  only a subtask leaves the task status and other subtasks unchanged.

Only the transitions below are allowed for tasks and subtasks.
A transition does not authorize EXECUTION. The readiness and explicit
execution approval requirements in [SKILL.md](SKILL.md) still apply.

- **Initial placement:** If `in-progress` is empty and only one new task
  is being created, place it in `in-progress`, otherwise in `backlog`.
- **`backlog` → `in-progress`:** Change status automatically when active
  work starts. When starting a subtask, also set its parent task to
  `in-progress` if its status is `backlog`. Leave other subtasks unchanged.
- **`in-progress` → `review`:** Change status automatically when the
  applicable completion conditions are met:
  - Implementation: the completion checkpoint in
    [spec-loop-implementation-flow](../spec-loop-implementation-flow/SKILL.md)
    passes, including required automated verification.
  - Investigation: the approved investigation is complete, `Findings`
    records the final output and any `Test specification` checks are
    satisfied.
  - For a task with subtasks, change task status only when no unfinished
    task-level work remains and every subtask is in `review` or `done`.
    For the first move into the `review` folder, at least one subtask
    must be in `review`.
- **`in-progress` → `backlog`:** Change status on an explicit or implicit
  User request to defer the work.
- **`review` or `done` → `in-progress`:** Reopen the affected task or
  subtask under the follow-up rules below.
- **`review` → `done`:** Change status only on an explicit User request
  to mark that task or subtask `done`. A task with subtasks requires every
  subtask to be `done`.

An explicit or implicit User request can reopen a task or subtask.
For example, asking for a correction to the same task reopens it;
asking a question about it does not. Return to PLAN and follow
[Status moves](#status-moves), including the reuse decision for `done`.

For deferral or reopening, the User need not name the status. Act
without separate confirmation when the requested work and affected
item are clear. Otherwise ask before acting. Deferring a subtask does
not by itself move its parent or siblings.

## Task Structure on the task-file path

For a task without subtasks, use the full format in
[common-task-guidance.md](common-task-guidance.md).

When a task uses subtasks:

- keep subtasks after all global task sections;
- main-task Research, Analysis, Design, Test specification, Findings,
  and empty Implementation notes may be omitted;
- when a conditional or optional section is omitted, omit it entirely
  and keep the remaining sections in the shared order.
- For later implementation follow-up from `review` or `done`, first
  apply the shared follow-up rule in
  [common-task-guidance.md](common-task-guidance.md).
- Do not create a new subtask by default when that shared rule keeps
  the same task or subtask.
- An implementation-created intermediate state alone does not force a
  new subtask.
- If the shared rule keeps the same overall task but the User wants
  separate tracking or a separate governed starting state is actually
  required, recommend a new subtask and wait for explicit User
  confirmation before creating it.
- When a new subtask is created to preserve a separate governed
  starting state or history-preserving intermediate state, that state
  may appear only in the new subtask's Research as its starting
  state.
- If a task without subtasks needs its first separately tracked
  follow-up within the same overall task, convert it to subtask form
  by default.
- If planning or design reveals standalone refactoring under
  [planning-form-selection-guidance.md](planning-form-selection-guidance.md)
  plus later behavior change, re-run planning-form selection and then
  [spec-loop-plan-work-breakdown/SKILL.md](../spec-loop-plan-work-breakdown/SKILL.md).
- If the change remains one overall task, use subtask form for that
  split.
- Use separate task files/backlog items for that split only when
  separate release decisions are advisable.
- During that conversion, keep only shared context at task level and
  move subtask-specific Research, Analysis, Design, and Test
  specification into the relevant subtask.
- If the original no-subtask task already describes one concrete
  reviewable result, promote that result into its own subtask.
- Do not create a synthetic "original task" subtask when the former
  top-level content was only broad shared context and not a distinct
  reviewable result.

### Every Subtask

- must start with `## Subtask: <title>` followed by
  `- **Status:** <status>`,
- initial backlog subtasks created by
  [spec-loop-plan-work-breakdown/SKILL.md](../spec-loop-plan-work-breakdown/SKILL.md)
  may contain only Scope, Motivation, and already known relevant
  Constraints after the required status line,
- every subtask beyond initial work breakdown form must use the same
  bold-label list-item labels and ordering as the shared main task
  form, including conditional Scenario, conditional Glossary, optional
  Constraints, conditional Analysis, conditional Findings, and
  conditional Implementation notes,
- must not convert those section labels into Markdown headings,
- must represent a separately tracked work unit within the same
  overall task; for implementation work, this is usually one
  reviewable result, often one vertical slice or standalone
  refactoring, but a history-preserving review follow-up may also
  justify a subtask,
- for feature implementation, choose implementation subtasks as
  releasable vertical slices: each one must cover the cross-layer work
  needed for one reviewable behavior and its own automated tests,
- do not split a feature into scaffolding-only or layer-only
  implementation subtasks such as separate `scaffolding`, `model`,
  `logic`, or `UI` subtasks unless the User explicitly requests that
  structure or a governed history-preserving follow-up truly requires
  it,
- is not assumed to be self-sufficient; before working from a
  subtask, read the relevant task-level sections and diagrams needed
  to understand it correctly;
- implementation subtasks must satisfy the testing policy from
  [spec-loop-write-readable-tests/SKILL.md](../spec-loop-write-readable-tests/SKILL.md).
- No planning-only subtasks.
- Ordinary planning research stays in the current task's `Research`.
- Research, spike, prototype, catalog, or proof subtasks are tasks,
  not planning placeholders; use the same task structure and
  [SKILL.md](SKILL.md).

`Implementation notes` placement:
- without subtasks: task level;
- with subtasks: active implementation subtask, unless a genuine
  task-level note is needed.

### Task Context Hygiene

- No redundant duplication across main task and subtasks. Reused
  context: reference briefly, state only local adaptation, risk, or
  decision.
- The Research and Design diagram rules do not justify repeating the
  same content at both task and subtask level; keep shared context at
  task level and local context at subtask level.
- Future subtasks may keep Research, Design, and Test specification
  lightweight until current. Findings stays omitted until approved
  investigation work produces reviewed output. Analysis may stay
  omitted or minimal until final clarification decisions exist.
  Placeholders like `To be done` or `See main task` are allowed for
  Research, Design, and Test specification.
- Current implementation subtask must have detail needed for review
  and execution.
- Once a decision is made, remove obsolete or superseded
  alternatives.
- Repeat diagrams, types, payloads, or prose only when it adds local
  reasoning value or shows genuinely different
  behavior, ownership, or contract.

### Task Compaction

Use [spec-loop-compact-task-file/SKILL.md](../spec-loop-compact-task-file/SKILL.md) when:
- converting a task from no-subtask form to subtask form;
- adding a new subtask after earlier subtasks already contain full
  section content; or
- the active task file has become too large to use safely.

## Diagrams

Diagrams are task-file-only planning artifacts. If diagrams would
materially help because research, glossary grounding, or design is no
longer simple, promote chat-only work to the task-file path before
using them.

Read [diagram-syntax-guidance.md](diagram-syntax-guidance.md) before
writing, revising, or checking diagram syntax or planned-change markers.
Do not load it just to read approved diagrams or update lifecycle state.

- Governs diagrams in task **Research** and **Design**, plus Mermaid
  visual glossaries in task **Glossary**.
- Use **PlantUML** by default for **Research** and **Design**.
- Use **Mermaid** only when User or governing instruction explicitly
  prefers it, except for task **Glossary** visual glossaries required
  by [scenario-and-glossary-guidance.md](scenario-and-glossary-guidance.md).
- **Research** = current state. **Design** = target state.
  **Glossary** Mermaid diagrams = domain-language grounding.
- **Research** must include diagram when analyzing current behavior,
  message flow, context selection, component interaction, or current
  class design.
- **Design** must include diagram when change affects structure,
  component interaction, or target class design.
- When Scenario or Glossary exists, Design diagrams must show the
  relevant units and names in the diagram itself, not only in
  non-diagram text.
- `Non-diagram text` means text outside diagram blocks.
- These rules apply only within task-file **Research** and
  **Design**. They do not change **Analysis**, **Test
  specification**, or other sections.
- They apply to both main-task and subtask **Research** and
  **Design** sections and do not override the task context hygiene
  rules against duplication across task and subtask levels.
- In **Research** and **Design**, diagrams are primary because they
  are compact. No notes or legends inside diagrams.
- When writing or revising **Research** or **Design**, do not narrate
  what a diagram already shows. Keep the diagram and all its detail
  intact when shortening prose.
- Put what can be expressed clearly without notes or legends in the
  diagram. Use non-diagram text, lists, and tables for rules, exact
  contracts, exceptions, and other details the diagram cannot express
  clearly.
- If non-diagram text explains a specific diagram or diagram group,
  use this local order:
  - relevant diagram or diagram group;
  - immediately following related non-diagram text, if any; and
  - next relevant diagram or diagram group.
- Do not place explanatory non-diagram text before the diagram or
  diagram group it explains.
- If any non-diagram points in **Research** or **Design** are not tied
  to a specific diagram or diagram group, place them at the end of
  that section, after the last diagram-related block.
- Place `Living documents` after all **Design** diagrams and
  related text.
- Omit diagrams only when the task is confined to a single method or
  a trivially local change with no meaningful flow or interaction.
- No test classes, fixtures, or test-only helpers in diagrams.
- Each diagram in its own paragraph under the owning section.
- Structure and behavior both matter: use separate diagrams.
- Declare component and sequence diagrams with explicit language
  keywords.
- Use class diagrams whenever current or target class design is
  materially relevant.
- In **Research**, show the current classes, interfaces, enums,
  relationships, and review-relevant members needed for review.
- In **Design**, show the target classes, interfaces, enums,
  relationships, and review-relevant members needed for review; annotate
  removals under the
  [planned-change rules](diagram-syntax-guidance.md#planned-changes-in-design-class-diagrams).
- Treat the class diagram as the primary structural inventory for those
  types, relationships, and review-relevant members.
- Put review-relevant operations in interface and class boxes.
- Put review-relevant fields in DTO, request, response, result,
  value-object, and similar data-type boxes.
- When the User explicitly requests lower-level design, relevant private
  members may also appear in class boxes; mark their actual
  visibility, and do not treat them as part of the supported
  interface merely because they appear in the diagram.
- In PlantUML class diagrams, mark static fields and methods with
  `{static}` inside the class box. Do not rely on renderer underlining
  alone, and do not replace `{static}` with prose outside the diagram.
- Do not restate those members in non-diagram text, lists, or tables
  unless the diagram would become unreadable or the information is not
  naturally owned by a class box.
- Do not add a companion table or list just to compensate for content
  that should be in the diagram.
- Add a companion compact list or table only when the diagram is
  already complete and some exact facts still need a precise
  inventory.
- Class diagrams: show only elements needed for change or structural
  interaction, meaningful dependency labels, and at most one
  connector per class pair.

## Testing Policy on tasks with subtasks

Use the shared Testing Policy from
[spec-loop-write-readable-tests/SKILL.md](../spec-loop-write-readable-tests/SKILL.md)
for all no-subtask tasks.

For task-file subtasks:

- Implementation subtasks must include their applicable verification
  in the same subtask. Don't split implementation and verification
  across separate subtasks for the same implementation change.
- Each implementation subtask: follow the shared Test specification
  structure and verification-anchor rules from
  [spec-loop-write-readable-tests/SKILL.md](../spec-loop-write-readable-tests/SKILL.md).
- Apply the shared execution and review-readiness requirements under
  “Task requirements” in
  [spec-loop-write-readable-tests/spec-loop-task-verification.md](../spec-loop-write-readable-tests/spec-loop-task-verification.md#task-requirements)
  to each implementation subtask before moving it or its task to `review`.
