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

When a task file has or may have subtasks, do not infer the active
subtask from the folder path. Before identifying the current subtask,
claiming lifecycle status, moving a task or subtask status, seeking
execution approval, or presenting completion, search the file for
subtask heading and status lines:

`rg -n '^## Subtask:|^- \*\*Status:\*\*' <task-file>`

Use the folder path as task-level status only. Use subtask
`- **Status:**` lines as subtask-level status. If a task in `review`
has an `in-progress` subtask, state both statuses explicitly and base
readiness, approval, and completion claims on the active subtask plus
needed task-level context.

Initial backlog tasks and subtasks created by
[spec-loop-plan-work-breakdown/SKILL.md](../spec-loop-plan-work-breakdown/SKILL.md)
may contain only title, required identifier/status metadata, Scope,
Motivation, and already known relevant Constraints until they become
current. Subtasks keep the normal status line.

In tasks with subtasks, the shared readiness rules apply to the active
subtask and any task-level context it depends on, not to future
subtasks that are not yet current.

During clarification on the task-file path, the active task file is
the governing artifact. Follow
[spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md) for clarification batching and
recording rules.

Keep the task file aligned with the current final clarification
state, including the `Analysis` section and every affected canonical
section. Record each confirmed decision soon after the User confirms
it, in the same turn, as
[spec-loop-clarify-task/SKILL.md](../spec-loop-clarify-task/SKILL.md#where-to-store-the-result)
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

Move task files between folders to reflect lifecycle state.

Backlog subfolder moves: organizational only. Adjust backlog prefixes
to fit target. For lifecycle-folder moves, remove any existing
task-order prefix, then apply the target folder's naming rule.
Numbering is never preserved across backlog, `review`, and `done`.

Later implementation follow-up from a task or subtask already in
`review` or `done` returns to PLAN and follows the shared follow-up
rule in [common-task-guidance.md](common-task-guidance.md) before
more implementation work.

If that shared rule keeps the same task or subtask from `review`, it
stays in place by default during that planning and renewed-approval
work and keeps its `review` prefix. Do not require a move back to
`in-progress` or separate tracking solely because the earlier
implementation created an intermediate state. Briefly mention that the
User may instead request a new task or subtask, a task move, or a
subtask status change.

Tasks in `done` stay in place. If the User has not already specified
whether to reuse the same task or subtask or use separate tracking,
ask. Do not substantially rework `done` sections or subtasks unless
the User asks.

#### Tracked moves

Use `git mv` for tracked task files, stage move immediately before
editing. Preserves rename tracking. Don't unstage until ready to
review and commit. For new untracked files: move in filesystem, then
`git add -A`.

#### Commit checks

Update subtask status on lifecycle state change. Before each
task-scoped commit: check relevant task files. If relevant task files
are modified, those modifications must be staged and included in the
same commit. Do not invent synthetic task-file edits solely to satisfy
this coupling. Propose needed status or folder changes. Apply only
after explicit User confirmation, except LLM applies `in-progress` ->
`review` directly when implementation and required automated
verification are complete under `spec-loop-implementation-flow`.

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

Keep done tasks under `done` with global three-digit prefix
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
- Task state = top-level folder.
- Tasks in `review` or `done` stay there by default.
- Later implementation follow-up from `review` or `done` returns to PLAN.
  During that planning and renewed-approval work, a `review` item may
  stay in place without a new subtask. A `done` item is reused only
  when the User chooses that.
- Only subtasks have status fields. The task status itself is
  indicated only by its folder.
- Subtask lifecycle: `- **Status:** <status>`.

Lifecycle definitions:
- **backlog** — planned or deferred. New tasks default here.
- **in-progress** — active research, design, implementation, or
  verification.
- **review** — in the User review cycle. By default, a task or
  subtask stays in `review` once that cycle is reached, including
  same-task implementation follow-up that planning keeps on that task
  or subtask, unless the User explicitly asks for more formal
  tracking.
- **done** — User-verified completion.

Lifecycle and transition rules:
- Same transition guards as [SKILL.md](SKILL.md) and the shared readiness rules.
- Allowed task-file moves: `backlog` <-> `in-progress` -> `review` ->
  `done`, plus explicit User-requested `review` -> `in-progress`.
- If `in-progress` is empty and only one new task is being created,
  place it in `in-progress`, otherwise in `backlog`.
- LLM moves `in-progress` -> `review` when implementation and
  required automated verification are complete under
  `spec-loop-implementation-flow`.
- LLM moves `in-progress` -> `review` for investigation-only work when
  approved investigation work is complete, `Findings` records the
  final output, and any `Test specification` checks are satisfied.
- For investigation-only subtasks, the LLM changes the current subtask
  `Status` from `in-progress` to `review` under the same guard.
- Later implementation follow-up from `review` or `done` returns to
  PLAN before more implementation work.
- During that planning and renewed-approval work, a `review` item
  stays in `review` by default. The LLM must not move a task back to
  `in-progress` or change a subtask from `review` to `in-progress`
  unless the User explicitly asks.
- For follow-up from `done`, if the User has not already chosen
  whether to reuse the same task or subtask or use separate tracking,
  ask before revising the artifact.
- When the User explicitly changes a subtask from `review` to
  `in-progress` during that follow-up, the overall task may stay in
  `review` unless the User also requests a task-level move.
- Subtask status changes apply only to that subtask unless the User
  explicitly says otherwise.
- Task with subtasks: move task to `review` when no unfinished
  task-level or subtask-level work remains and at least one subtask is
  in `review`.
- Task with subtasks: move task to `done` only when every subtask is
  `done` and the User explicitly requests moving the task to `done`.
- The LLM may propose a task-level move when its guard becomes true,
  but must not assume an unrequested task-level `done` move.
- Moving into `done` is user-only, always. The LLM must never move a
  task or subtask to `done` without explicit User request.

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
- Place `Living project documents` after all **Design** diagrams and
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
  removals under [Planned changes in Design class diagrams](#planned-changes-in-design-class-diagrams).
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

### Planned changes in Design class diagrams

In task-file **Design** class diagrams, prefix every displayed type and
member with one literal text symbol for its planned change relative to
the task's starting state. Use the renderer-specific formatting below:

- **+** — add the element.
- **=** — reuse the existing element unchanged.
- **±** — modify the existing element.
- **-** — remove the existing element.

Include classes, interfaces, enums, type aliases, module boxes used to
show functions, database tables and columns, and every displayed method,
constructor, field, constant, and enum member. Classify types and members
independently: an existing type that gains, modifies, or loses members is
**±**, its new members are **+**, its unchanged members remain **=**, and
its removed members are **-**. A removed type is **-**, and every displayed
member of that removed type is also **-**. Newly added declarations are
not modified declarations; existing framework types reused unchanged are
**=**, not **+**. Establish the starting state from Research, not merely
from an element's presence in Design.

Keep review-relevant removed elements visible in Design class diagrams
with **-**; do not require reviewers to infer removal from absence. Use
their exact starting-state names, signatures, field types, and column
definitions.
They are removal annotations, not retained target APIs or schema columns.
Do not attach target relationships to removed types. A changed signature
or field type of the same element remains **±**; replacement by a distinct
element shows the old element as **-** and the new element as **+**.

Markers are display annotations, not parts of canonical names or source
identifiers, and do not indicate implementation progress or test
results. Decorate display labels and retain stable aliases for connector
endpoints. Preserve signatures, packages, and relationships.

In diagrams, use this notation only in **Design** class diagrams, not
Research, component, sequence, or glossary diagrams. Do not add notes,
legends, or worded status labels inside task diagrams.

For PlantUML:

- Wrap every marker, including type-label and non-static member markers,
  in `<plain>` while keeping the symbol bold: `<plain>**+**</plain>`,
  `<plain>**=**</plain>`, `<plain>**±**</plain>`, or `<plain>**-**</plain>`.
- Wrap only the marker, not the declaration. Keep `{static}` and actual
  visibility modifiers in their syntactic positions before the marker,
  for example `{static} + <plain>**+**</plain> create(): AddedType`.
- At the start of a member, bare `+` means public visibility and `~`
  means package visibility; `~+` is not a literal-plus escape there.
  Bare `**+**` is bold, but `{static}` also underlines it, which can
  make it look like **±**. `<plain>` keeps the marker un-underlined
  while preserving the static member's underline. Do not remove
  `{static}` to avoid underlining the marker.

For Mermaid:

- Use plain literal `+`, `=`, `±`, and `-` indicators without HTML or Markdown
  wrappers. Do not use `<b>`, `<plain>`, or `**...**` around them;
  HTML tags can appear literally in member rows.
- Prefix quoted type display labels, keeping simple ASCII class IDs
  unchanged, for example `class AddedType["+ AddedType"]`.
- Prefix each member with its indicator, for example `+ boolean addedMember`,
  `= read() string`, `± number modifiedMember`, or `- string removedMember`.
  Member indicators do not need to be bold; class headings follow the
  renderer's styling.
- Keep Mermaid's `$` suffix for static fields and methods, for example
  `+ String DEFAULT_PATH$` or `+ create() AddedType$`. Static underlining
  may extend through the indicator; unlike PlantUML, this notation does
  not isolate it from the underline. Do not remove `$` to avoid this.
- Leading `+` and `-` also have Mermaid visibility syntax. In this
  notation they mark planned additions and removals; do not infer source
  visibility from either planned-change indicator.

### PlantUML-specific rules

- Prefer separate diagrams over `allowmixing`; keep file or folder
  tree, component, class, and sequence diagrams separate unless one
  mixed diagram is genuinely required.
- Do not apply normal prose line wrapping inside PlantUML fences.
- Keep each line-oriented PlantUML statement, including member
  declarations, on one physical source line.
- Use multiple physical lines only for syntax that is explicitly
  block-based, such as `package { ... }` and `class { ... }`.
- `note ... end note` and `legend ... endlegend` are not allowed in
  task diagrams.
- If inline text on a line-oriented statement becomes too long,
  shorten it or use `\n` inside the same statement, except for method
  and constructor signatures, which follow the class-diagram rules below.
- In sequence diagrams, each `A -> B : message` line is one
  statement and must stay on one physical line.
- In class diagrams:
  - keep method and constructor signatures on one rendered line when
    they are at most 60 characters, counting the name, parameters,
    and return type, but excluding visibility and change-marker markup;
  - for longer signatures, insert literal `\n` after `(`, between
    parameters, and before `)`. Put any return type on its own rendered
    line;
  - preserve names, types, visibility, `{static}`, and change markers; and
  - check rendered diagrams when rendering is available. If a diagram
    remains too wide for readable review, split it into focused diagrams;
    do not shorten signatures or shrink text to fit.
- Before writing or revising any PlantUML class diagram:
  - add `set separator none`;
  - use exactly one top-level `package` block;
  - put every other `package` block inside that outer package;
  - for package blocks that represent hierarchical identifiers, such as
    Java packages, namespaces, or path-like package names, collapse
    repeated prefixes at every nesting level as a compressed prefix
    tree: factor out a prefix only when at least two displayed
    identifiers under the same parent package block share that prefix,
    apply the same rule recursively to remaining suffixes, keep
    non-branching suffixes joined with their original separator in child
    package names, and never repeat a prefix already represented by an
    ancestor package block; do not infer hierarchy from ordinary
    descriptive package labels;
  - declare every connector endpoint inside that package tree before
    using it in a relationship;
  - if an endpoint is not in scope for the diagram, omit the connector
    rather than letting PlantUML create an implicit class; and
  - treat the task as not approval-ready if any class diagram violates
    these rules.

  Example: `example.feature.chat.ui`,
  `example.feature.chat.profile`, and `example.feature.prompt.ui` must
  be written as `example.feature` with nested `chat` containing `ui`
  and `profile`, plus `prompt.ui`. If only
  `example.feature.chat.ui` appears, keep it as one package block; do
  not split it into single-child package wrappers. Descriptive labels
  such as `Freeplane AI` remain unchanged.
- Use escape character `~` for text matching creole markup like `--`.

### Mermaid-specific rules

- Task `Glossary` Mermaid diagrams must follow
  [scenario-and-glossary-guidance.md](scenario-and-glossary-guidance.md).
- Use simple ASCII node IDs. Put display text in labels.
- Do not put raw code-like syntax in unquoted Mermaid labels, including
  method calls, brackets, parentheses, pipes, arrows, backticks, or
  dotted API chains. If an exact technical label is required, use a
  quoted Mermaid label and avoid `|` in the label text.
- Class diagrams: use `classDiagram`.
- Only single-level `namespace` blocks; no nesting.
- Hierarchical boundaries: flatten namespace names instead of
  nesting.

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
- Apply the shared [execution and review-readiness requirements](../spec-loop-write-readable-tests/spec-loop-task-verification.md#task-requirements)
  to each implementation subtask before moving it or its task to `review`.
