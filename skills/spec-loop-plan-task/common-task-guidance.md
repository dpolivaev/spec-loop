# Common Task Guidance

This file applies to task planning on both planning paths of
`spec-loop-plan-task`.

It defines the full format for task files without subtasks, what each
section means, the checks required before work starts, how to keep task
context, formatting rules, and Test specification requirements for:

- the chat-only planning path kept in chat; and
- the task-file path.

Task-file-only lifecycle, folders, tracked moves, subtasks, diagrams,
and other task-file administration stay in
[task-file-path-guidance.md](task-file-path-guidance.md).

## Task and subtask snapshots

A task without subtasks is checked as one unit. In a task with subtasks,
`backlog` and `in-progress` subtasks form one plan with the applicable
task-level sections. Use each subtask's status, not the task's folder or
its position in the file. A subtask may make an exception to a task-level
rule only if that rule permits it.

When a decision changes, check the task-level sections and every open
(`backlog` or `in-progress`) subtask it affects. Update conflicting
requirements, diagrams and test expectations together. Do not repeat the
decision in sections it does not affect or fully design a backlog subtask
just to check consistency. If either implementation order is allowed, both
must lead to the same specified behavior. If one subtask requires another
to be implemented first, state the dependency and why it is necessary.
File order alone is not a dependency.

Implemented subtasks in `review` or `done` are snapshots. Check a snapshot
against the rules that applied when it was implemented. Do not rewrite it
when an open subtask changes the target behavior or a task-level rule
changes later. A reopened subtask belongs to the open plan again.
Consistency checks alone do not reopen subtasks.

A contradiction exists when two requirements governing the same case
prescribe incompatible behavior or permissions. Research describing the
starting state and Design changing it are not a contradiction.

## Readiness for the current task

The active task artifact is the source of truth for the current task.
If the task uses subtasks, these readiness rules apply to the current
subtask plus the task-level context it depends on. Design-first allows
learning during execution while the approved Design stays
authoritative. Findings that change the intended target lead to
updates to the active task artifact and renewed approval before
execution continues.

- On the chat-only path, that artifact is the current canonical
  chat-only task in chat.
- On the task-file path, that artifact is the active task file.

Before EXECUTION, implementation work needs:
- task file: Scope, Motivation, Briefing, Design ready for implementation,
  Test specification, and any required Research, Scenario, Glossary,
  Analysis, or Constraints;
- chat-only task: exactly Scope (including constraints, relevant context,
  and final decisions), Design ready for implementation, and Test
  specification.

Both forms must include all required information. For work with subtasks,
the current subtask and the task-level context it needs must meet the
full task-file requirements, even if the User allows planning and
execution together.

When checking readiness before evaluation or approval, read and apply
[readiness-guidance.md](readiness-guidance.md). Do not load the checklist
when starting to draft the task.

For investigation-only work, use the chosen form's format. Scope states
what will be investigated and the expected output. Record what the
investigation blocks or makes possible, its starting evidence and known
facts, and the constraint against shipping product, test, build, config,
or runtime changes or their coupled documentation. Use their separate
sections in a task file, or Scope in a chat-only task. Design states the
approach. Test specification is `N/A` unless specific review checks are
needed. Findings is absent before execution. After execution, record the
reviewed output in Findings for a task file or Scope for a chat-only task,
keeping it distinct from the starting evidence.

At any point while drafting or revising the active task artifact, if
any content would depend on an unresolved material branch about scope,
behavior, policy, conceptual model,
conceptual contract boundaries, constraints, migration, acceptance
logic, or verification expectations, it must return to clarification
instead of guessing.

If drafting or reviewing Design exposes a new material boundary
decision, return to clarification before continuing.

If asking the User to review a draft instead, say so explicitly and
list the known gaps, open questions, and unresolved decisions.

## Planning completion process

Use this process when completing or revising an established task plan,
including approval preparation and resuming after context compaction.
For new work, first establish the current work item and approach under
this file and the applicable planning and clarification rules.

1. **Resume from established state.**
   Read the current task, required shared context, and applicable
   guidance. Retain confirmed decisions and completed research. Do not
   repeat completed work unless relevant evidence or requirements have
   changed.
2. **Identify the remaining work.**
   Keep a finite working checklist of missing required content,
   unresolved questions, and required checks for the current increment.
   Do not create a task section, status, or separate artifact for it.
   Preserve enough working state across compaction to resume rather
   than restart.
3. **Complete missing content.**
   Add the Design and Test specification detail needed for implementation
   and review, not detail merely because it could be specified. Write
   task-file content into the active task while drafting, as required.
4. **Investigate concrete gaps only.**
   Each investigation must answer a specific question needed to complete
   the current increment. Use existing evidence first. Once answered,
   update the affected content and return to the remaining work. Use
   the clarification skill for important open decisions as required.
5. **Perform the required readiness checks.**
   Apply [readiness-guidance.md](readiness-guidance.md) to the plan. Use
   mechanical checks for mechanical rules where practical. Render and
   inspect diagrams as required. Identify actual failures rather than
   starting another unrestricted planning pass.
6. **Repair actual failures.**
   Make the smallest complete correction and recheck affected content
   and dependencies. Repeat broader checks when the change affects
   them or governing instructions require them. A local formatting
   defect does not reopen settled Design.
7. **Produce the outcome.**
   When required content and checks are complete, present the plan and
   request approval through the applicable workflow. If blocked, invoke
   required clarification or report the exact non-question blocker.
   Do not keep expanding the plan instead of producing that outcome.

Each step should reduce the remaining work. Add work or reopen settled
content only for an unmet requirement, a concrete defect or
contradiction, relevant new evidence, or an explicit User change.
An imagined alternative or an opportunity for more detail is not
sufficient.

This process controls repetition; it does not waive required content,
verification, clarification, or approval. It does not authorize
implementation.

## Later implementation follow-up from `review` or `done`

On the chat-only path, the equivalent starting point is a task
already presented as ready for User review.

When a task or subtask already in `review` or `done`, or a chat-only
task already presented as ready for User review, receives a later
implementation change request, return to PLAN before more
implementation work.

From `review`, or from a chat-only task already presented as ready
for User review, keep the same task or subtask by default when the
User's message or later clarification shows that the follow-up is
still the same overall task and the work is not a distinct work item.

From `done`, ask whether to reuse the same task or subtask or use
separate tracking unless the User already specified that choice.

Otherwise ask only when that relation is unclear.

Significant scope change or widening is evidence that the work may be
a distinct work item. If that boundary is unclear, clarify in PLAN
before choosing whether to keep the same task or use separate
tracking.

Discard implementation-created intermediate states from canonical
planning artifacts by default. An implementation-created intermediate
state alone is not a reason to force separate tracking.

Preserve such a state only when the User explicitly wants
history-preserving separate tracking or when a separate governed
starting state is actually required.

If separate tracking is needed while the work is still part of the
same overall task, recommend a new subtask and wait for explicit User
confirmation before creating it. If the work is a distinct work item,
recommend a new task and wait for explicit User confirmation before
creating it.

For task-file work, follow [Task States](task-file-path-guidance.md#task-states)
to reopen the affected task or subtask before editing its requirements
when the same item is reused.
Update the governing artifact in PLAN,
discard implementation-created intermediate states from canonical planning
sections, and seek renewed execution approval before more implementation.

## Task artifact structure and sections

For tasks without subtasks, task files use the full form below.
Chat-only tasks use only the compact form in
[chat-only-path-guidance.md](chat-only-path-guidance.md), keeping the
same title, identifier, section labels, and section order.

Chat-only tasks have exactly Scope, Design, and Test specification.
Motivation, Constraints, Briefing, Research, Analysis, and any required
Scenario or Glossary content are folded into Scope. Keep clear which
statements are facts, constraints, behavior, term meanings, or final
decisions. Each kind of information still follows its own rules. Do not
add task sections or copy the full template into subsections inside Scope.

Do not add extra metadata fields or custom readiness markers unless
the User explicitly requests them. Use the exact bold-label section
labels below.

- Title line: `# Task: <title>`.
- One identifier (mutually exclusive):
  - `- **Ticket:**` Ticket ID, preferred.
  - `- **Task Identifier:**` if no Ticket;
    `YYYY-MM-DD-<slug>` where `<slug>` is 1-2 keywords from the
    task title or intended filename.
  - Value present = **Primary Identifier** for commit messages.
- Task files only: `- **Status:** <status>` immediately after the
  identifier only when task status differs from the folder; see
  [Task States](task-file-path-guidance.md#task-states).
- Full-form main task sections as bold-label list items in this order:
  - `- **Scope:**`
  - `- **Motivation:**`
  - `- **Scenario:**` (conditional; use when behavior, flow,
    boundaries, or user-visible outcomes need grounding)
  - `- **Glossary:**` (conditional; use with Scenario when shared
    domain terms are introduced, changed, or redefined)
  - `- **Constraints:**` (optional; important limits Design and
    implementation must obey)
  - `- **Briefing:**`
  - `- **Research:**`
  - `- **Analysis:**` (conditional; include it when final
    clarification decisions exist for the current task; if the task
    uses subtasks, apply this to the current subtask plus needed
    task-level context)
  - `- **Design:**`
  - `- **Test specification:**`
  - `- **Findings:**` (conditional; investigation-only tasks/subtasks
    only, after approved investigation work produces reviewed output)
  - `- **Implementation notes:**` (conditional; include it when the
    post-implementation checkpoint finds meaningful notes content)
  When a conditional or optional section is omitted, omit it entirely
  and keep the remaining sections in the order listed above.

### Keep each explanation in one place

Use each task section for its purpose; link to unchanged rules instead of
copying them. Record each decision and reason once, then show its consequences
in diagrams and tests. Keep required detail and sections; code/test links do
not replace Design or Test specification.

The `###` headings below are guidance-document headings only. In task
artifacts, these sections must be bold-label list items such as
`- **Design:**`, not Markdown headings. This keeps task files with
subtasks from creating extra heading levels under each subtask.

Task-file-only subtask rules stay in
[task-file-path-guidance.md](task-file-path-guidance.md).

Task-section descriptions below follow this order. Extra cross-section
guidance appears near the sections it affects. This is not drafting
order. Draft sections in whatever order gives accurate content. For
example, finalize `Briefing` after research when research identifies
relevant modules, conventions, or risks.

### Scope

Defines the boundaries of the current task: what is included, what is
excluded, and which user-visible or system behavior is in scope. If
the task uses subtasks, apply this to the current subtask plus needed
task-level context.

### Motivation

Explains why the change is needed. Use confirmed user intent,
observed defects, project goals, or clearly marked inference.

### Scenario

`Scenario` explains what happens and grounds domain language before
implementation. Keep it succinct, implementation-free, and
behavior-first.

Use `Scenario` when behavior, flow, boundaries, or user-visible
outcomes are introduced, changed, or clarified.

If behavior changes but shared vocabulary does not, keep `Scenario`
only. If neither behavior nor shared vocabulary changes, omit both
`Scenario` and `Glossary`. Prefer `Scenario` over `Glossary` when
only one section is needed. Do not use `Glossary` without `Scenario`
by default.

On the chat-only path, record required Scenario and Glossary content in
Scope. The separate-section rules below apply only to task files.

Across the whole task artifact, use domain-related words for planned
behavior and structure. When referring to planned or changed
production types, use exact intended class, interface, and enum
names, not stand-ins or generic role placeholders.

Research may mention legacy terms. Analysis and Design use only
canonical Scenario and Glossary terms except explicit
legacy-to-target mapping tables. If code uses different names, align
incrementally and document intentional mismatch in the active task
artifact.

### Glossary

Use task `Glossary` when the current task introduces or changes
review-relevant shared domain terms, or exact external technical
terms whose precise type or API is part of the reviewed contract,
relative to the current shared domain-language source. If the task
uses subtasks, apply this to the current subtask plus needed
task-level context.

Before approval seeking, if the term-reduction and classification
pass finds such a qualifying term delta and task `Glossary` is
absent, add `Scenario` and task `Glossary` before continuing.

When used:
- include `Scenario` too;
- write or update both together;
- place `Glossary` immediately after `Scenario`; and
- follow
  [scenario-and-glossary-guidance.md](scenario-and-glossary-guidance.md).

Task `Glossary` is delta-only relative to the current shared
domain-language source. Do not redefine unchanged terms from that
source.

Test semantic identity, not spelling, before adding a term. If an
existing abstraction represents the same concept, either use its
current name or include an explicit refactoring proposal in Design.
The proposal must name the current abstraction, the target term, and
the intended rename or restructuring. Do not add competing glossary
language while leaving the same abstraction unchanged.

For glossary sources, extension points, and candidate-term selection
rules, follow
[scenario-and-glossary-guidance.md](scenario-and-glossary-guidance.md).

#### Project glossary policy

Follow [SKILL.md](SKILL.md) for project document choices and glossary rules.

An existing project glossary is shared task language above individual
tasks and code. Without one, use `Research` plus the existing codebase.
Do not add helper names, implementation details, framework terms, or
terms not needed to explain project rules, behavior, or subsystem
boundaries.

If this task creates, updates, or supersedes the project glossary:
- list that action under `Living documents` in Design; and
- complete it during EXECUTION.

If a project glossary action would change approved meaning rather than
record it, return to PLAN first.

### Constraints

Use for important limits Design and implementation must obey.
Typical content: semantic invariants, non-goals, compatibility
limits, performance limits, identity rules, forbidden
simplifications.

### Briefing

Short orientation for someone unfamiliar with the codebase: relevant
modules, important classes, framework context, repo conventions, risk
areas.

Finalize Briefing late in PLAN, shortly before seeking execution
approval, after Research, Design, and Test specification are coherent.
Keep target-state plans in Design, not Briefing.

### Research

Research and clarification are iterative. Do enough clarification to
know the research scope, then research the current system and return
to clarification whenever findings expose material choices about
intent, scope, constraints, design, acceptance logic, or verification.

For implementation work, record observations, constraints, verified
facts, and findings about the original pre-implementation state only.
For investigation-only work, record starting evidence and known facts.
Plans go in **Design**. Approved investigation output goes in **Findings**
for task files and **Scope** for chat-only tasks.

For implementation work, do not record repository states created
while implementing the current task in canonical Research. If the
task uses subtasks, apply this to the current subtask. If later
clarification, implementation, or review reveals new relevant facts
about the original pre-implementation state, extend Research with
those facts only.

Do not repeat `Analysis` points here in decision-and-rationale form.

#### Code and test structure check

For non-trivial implementation work, before drafting feature `Design`
or `Test specification`, inspect the production code and tests the task
will touch for concrete structural or test-design problems:

- production code mixing unrelated responsibilities or layers in one
  class or method that this task would widen further;
- missing seams or boundaries forcing one conceptual change to edit
  many callers;
- duplicated logic across sibling flows that is already diverging; or
- test-design problems defined in
  [spec-loop-write-readable-tests/test-design-and-writing.md](../spec-loop-write-readable-tests/test-design-and-writing.md):
  an inverted test pyramid (slow integration tests carrying pure logic
  or validation matrices), low-level wire-format or raw-SQL assertions
  repeated across many tests, or repetitive test boilerplate that this
  task would duplicate.

Record structural findings in `Research` only when concrete problems
exist, naming the affected types or test containers and the specific
friction they create. If no structural or test-design problem
materially affects the task, record nothing extra.

When a structural finding materially increases change cost, edit
spread, review risk, or test fragility for the current task, propose a
standalone preparatory refactoring subtask (or separate refactoring
task when separate release decisions are advisable) before drafting
feature `Design` and `Test specification`. If a real structural or
test-design problem sits outside the current task's blast radius,
propose a separate backlog item instead of blocking the current task.
Wait for explicit User agreement before restructuring the task or
adding refactoring scope. Once the User declines a proposed preparatory
refactoring for the current increment, do not re-propose it at
approval preparation unless new evidence appears.

### Analysis

Authoritative ledger of final clarification decisions and succinct
rationale.

Use one short bullet per final decision. Use the connector that matches
the relation:
- `because` for a reason, constraint, or accepted fact;
- `so that` for a purpose or intended effect.

Do not use process history as rationale, such as `because the user
confirmed`, `because the user asked`, or `because the user chose it`.
Record the substantive reason or purpose instead. If none is useful,
record only the decision.

Keep each final clarification decision in `Analysis`, even after `Design`
or another section reflects it. If a decision changes, update its entry
rather than keeping a history of the discussion. Specify its structural,
behavioral, contract, and verification consequences in the affected
canonical sections and diagrams.

Do not repeat the reason for a decision in `Design` or `Test
specification` unless it is needed to understand what to implement or
what a test must check. Restate the decision itself where necessary for
those sections to be complete. Do not put open questions, options,
confidence values, tentative assumptions, or transient working notes
in `Analysis`.

When a final clarification decision changes another section or
diagram, update that section or diagram to reflect the resulting
state. Diagrams should reflect any relevant textual decisions they
own. Clarification workflow and recording procedure belong to
`spec-loop-clarify-task`.

### Design

Documents target system: architecture, data structures, data flow,
interactions, implementation boundaries. Draft from starting facts in
`Research`, final decisions in `Analysis`, and `Scenario` behavior,
using `Glossary` when present. If drafting exposes an important open
decision, return to clarification before writing dependent content.

For investigation-only work, Design describes the investigation
approach instead of a target system change.

For implementation work, `Design` states what to implement, and `Test
specification` states what the tests must check. Neither may leave the
implementer to infer a missing rule or expected result from `Analysis`.
Both must be ready before execution approval.

Before proposing APIs, components, dependencies, or configuration,
check existing capabilities. Use relevant callers, writers, readers,
invariants, and supported contracts to establish the need. A code path
or a constructible fixture alone does not establish a requirement.
Record consequential findings in Research and the missing capability
or responsibility in Design. Do not invent future requirements or
remove required compatibility. Explain review-relevant choices, not
every local implementation detail.

#### Living documents

Follow [SKILL.md](SKILL.md#living-documents) and the project's
choice of documents.

For an implementation task without subtasks, or for the current
implementation subtask:
- Research identifies relevant documents/sections read, any project glossary,
  and the document list if the project uses one; and
- Design uses one of the exact nested forms below.

When no living document is affected:

```md
- **Design:**
  - **Living documents:** None affected
```

When document actions are required:

```md
- **Design:**
  - **Living documents:**
    - `<path or paths>` — `<readers and purpose>`; `<action>`:
      `<what explanation or instruction needs to change and how>`.
```

`<action>` is `update`, `create`, `supersede`, `consolidate` (combine), or
`remove`. Plan changes for readers' needs. Use `None affected` when Research
confirms that no living document needs changes. Complete planned actions in
the same increment.

Combining or removing named documents needs explicit User approval. Record
where needed explanations will remain; preserve meaning and required history,
including requirements and reasons not fully explained by code/tests. Discard
only what evidence or the User confirms is unnecessary. Follow document rules.
Verify preservation and update links and any document list before removal;
include these checks in Test specification. Ask if anything remains unclear.

Follow each document's format and lifecycle rules. Use
[spec-loop-write-adr/SKILL.md](../spec-loop-write-adr/SKILL.md) for ADRs and
[spec-loop-write-glossary/SKILL.md](../spec-loop-write-glossary/SKILL.md) for
Spec Loop AsciiDoc project glossaries.

On the task-file path, place `Living documents` after Design
diagrams and related text.

If required living document work is missing from the plan,
return to PLAN, update the task, get approval, and continue.

For externally observable or supported-contract behavior, including UI
behavior, Design must specify the task-relevant boundary contract:
accepted input representation, trigger or protocol, observable
output/state, side-effect payload when relevant, update or consistency
timing when relevant, and acceptance-relevant absence expectations. Do
not specify such behavior only through internal services, handlers, or
helpers.

Design must follow Constraints and Analysis when they are present. If
Design conflicts with either, fix Design or return to clarification.

Design must describe the current intended end state. Explicitly marked
removed elements document planned removals from the task's starting
state; they are not retained target elements or intermediate states.
Do not describe repository states created while implementing the current
task, or the current subtask when subtasks are in use, including staged
refactor states or transformations such as `S1 -> S2`. If such an
intermediate state must be preserved, use a new task or subtask where
that state can appear as **Research**. Implementation detours that do not belong in
canonical sections may go in **Implementation notes** when relevant.

Use only final intended names for target design-owned terms, units,
config keys, tool/API names, request/response fields, enum values, etc.
Explicitly marked removed elements retain their exact starting-state
names and declarations. Prefer domain-related words and exact intended
class names. No placeholders, temp names, candidate names, example names,
or generic stand-ins such as `Controller`, `Collaborator`, `Helper`,
`Manager`, or `Processor` unless they are established domain or framework
terms that the design explicitly depends on. Undecided name/unit/boundary =
not ready for implementation.

When requirements name fixed members of a set, Design must state
whether those members are data identities or distinct behaviors. If
they share behavior, model them as data identities selected through
parameters, collections, or lookup structures, not as duplicated
methods or classes named after each member, unless an external contract
requires those names. If member-specific methods or classes are used,
Design must state what behavior or contract differs.

If finding an exact name is hard, treat that as a design defect.
Change the design until responsibilities and boundaries admit precise
names, and immediately plan the required refactoring in the active
artifact. On the task-file path, if that refactoring is a standalone
refactoring under
[planning-form-selection-guidance.md](planning-form-selection-guidance.md),
re-run planning-form selection and then work breakdown. If the change
remains one overall task, put the refactoring in its own subtask.
Resolving precise domain language and exact structural names is the
highest priority during design work.

When production structure changes, Design must make the structural
inventory explicit for every planned new, changed, or removed top-level
production class, interface, enum, and every new, changed, or removed
externally meaningful identifier in scope. In class diagrams, put
review-relevant methods, fields, and database columns in the diagram
itself.
On the task-file path, follow
[task-file-path-guidance.md](task-file-path-guidance.md) for the
rules that govern diagrams, allowed non-diagram text, and local
ordering between a diagram and its related text in **Research** and
**Design**.
Examples of externally meaningful identifiers include persisted file
names, serialized field names, config keys, action keys, menu
placeholder names, and shared session/state flags.

Local variables, private methods, private fields contained within one
class, and other purely internal implementation details are not part
of this inventory. Add private methods and private fields to Design
only when the User explicitly requests lower-level review.

Test-only elements go in **Test specification**, not Design, unless
task changes test infrastructure.

Design must specify the complete target contract, including request and
response structures and enums for changed tools, APIs, and serialized
payloads. A contract specification the project keeps current as the
contract changes is a [living document](SKILL.md#living-documents).

For unchanged details already defined exactly in an existing specification,
link directly to the relevant section or entry. If a direct link is
unavailable, link to the file and give the exact heading or other identifier
for the relevant part. State which details the reference covers; a file link
alone is enough only if the whole file defines those details.

State all proposed contract changes and required behavior, exceptions, and
failure rules not covered by the reference in Design. If no existing
specification defines the details exactly, state them in Design. Do not
assume a project has a separate specification or require a particular
format. Examples supplement the contract; they do not replace it. These
references do not replace required diagrams or their required content.

When Scenario or Glossary exists, Design uses their canonical terms.
Do not redefine Glossary terms in Design.

Every new review-relevant term introduced in Design must remain
classifiable under
[scenario-and-glossary-guidance.md](scenario-and-glossary-guidance.md).
Before approval seeking, the active task must complete the
term-reduction and classification pass required there. If any such
term cannot be classified, treat it as a design defect.

Internal implementation terms may appear only in implementation-level
design such as class-level structure. Do not use them as if they were
domain language in `Scenario`, task `Glossary`, or behavior-level
diagrams and prose.

### Test specification

Specifies how the current task's requirements and task-relevant
modified code paths are verified.

For investigation-only work, set Test specification to `N/A` unless
explicit checks are needed to review the result.

Before drafting or revising `Test specification`, you must read and
follow [spec-loop-write-readable-tests/SKILL.md](../spec-loop-write-readable-tests/SKILL.md).

### Findings

The final output of an investigation task or subtask. Record it during
EXECUTION, after the approved investigation produces reviewed output:
in Findings for task files or Scope for chat-only tasks.

Findings is not a scratchpad, transcript, or worklog. Record only the
final findings, relevant evidence references, and limits needed for
review. Follow-up tasks or ADRs copy only the accepted findings they
depend on into their own `Research`, `Context`, or `Analysis`.

### Implementation notes

Record these notes only after implementation, under
`spec-loop-implementation-flow`, and only when there is useful content.
Put them in the task file's Implementation notes section or in the
chat-only review message outside the task. They describe what was
implemented, not the plan or its target state. They can help later tasks
or subtasks understand the implementation. That skill defines the
remaining rules; they are not repeated here.

### Iterative discovery

Iterate across Research, Scenario (if used), Glossary (if used),
Analysis (if used), Design, and Test specification until coherent.
For established plans, complete remaining work under the
[Planning completion process](#planning-completion-process) rather than
restarting planning.
Record intermediate alternatives only when they aid reasoning or
review. No implementation during this loop.

Design and Test specification are drafted by the agent. On the
task-file path, write them into the task file while drafting them, in
small updates; do not collect their content to write it at the end.
Saved parts may be revised later as understanding improves; the first
draft need not be final. Saving does not return control to the User;
continue drafting. A partly drafted Design or Test specification is a
draft and is not ready for approval.

## Context Preservation

- Re-read relevant task sections before implementation or when
  requirements are unclear.
- When a task uses subtasks, re-read the relevant main-task sections
  and diagrams before working from the active subtask. Do not assume
  the subtask repeats all required context.
- Active task artifact = working source of truth for the current
  item.
- Treat superseded chat-only task states as historical records. For earlier
  task files and subtasks, follow [Task and subtask snapshots](#task-and-subtask-snapshots).
- Keep only relevant task content in active context.

## Formatting

- Use plain language in tasks, documentation, and User messages. Explain
  necessary technical terms. Keep required labels and names exact.
- Task-file artifacts must wrap prose to roughly 72-80 characters and
  avoid horizontal scrolling. Chat-only work in chat does not need a
  fixed wrap width unless the User asks for it, but it must remain
  readable and structurally clear.
- Preserve semantic line breaks and consistent list indentation.
- Fenced code blocks: start/end with backticks. For top-level content,
  use flush-left fenced code blocks. When a fenced code block belongs
  to a list item, indent the opening fence, block content, and
  closing fence to that list item's content indentation so the block
  remains inside the list item.
- Standalone paragraphs unindented. List continuation lines may
  indent to align. After a fenced code block inside a list item,
  resume either the same list-content indentation or true top-level
  indentation.
- Render correctly in chat markdown and in GitHub and GitLab task
  views.

Intent: readable in plain text editors (vim, less, nano), chat views,
and rendered markdown views.


