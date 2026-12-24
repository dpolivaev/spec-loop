# How Spec Loop Works

Spec Loop describes a workflow for non-trivial implementation changes
and for investigations that need explicit planning, separate tracking,
or a reviewable output:
- **clarify** - [spec-loop-clarify-task](../skills/spec-loop-clarify-task/) resolves material unresolved
  questions before or during planning.
- **plan** - the [spec-loop-plan-task](../skills/spec-loop-plan-task/) bundle governs plan-first
  work, including planning-form selection, the fileless planning path
  in chat, the task-file path when needed, ADR and other documentation
  routing, Scenario and task Glossary triggers, and the gate before
  execution.
- **break down work** - after planning-form selection chooses subtasks
  or multiple task files / backlog items,
  [spec-loop-plan-work-breakdown](../skills/spec-loop-plan-work-breakdown/) governs
  file-based decomposition and requires implementation tasks and
  subtasks to be releasable by default.
- **approve** - you approve either a fileless task in chat or a
  task-file plan; on the task-file path,
  [spec-loop-prepare-execution-approval](../skills/spec-loop-prepare-execution-approval/) prepares the task for
  that approval step.
- **execute implementation** - after execution approval for
  implementation work on either planning path,
  [spec-loop-implementation-flow](../skills/spec-loop-implementation-flow/) governs
  code, tests, and approved actions for affected living documents.
- **execute investigation** - after execution approval for
  investigation work, the active task records reviewed output in
  `Findings` for task-file work or `Scope` for chat-only work, then is
  presented or moved to `review`.
- **review/ready** - [spec-loop-implementation-flow](../skills/spec-loop-implementation-flow/) governs
  implementation work's move to `review` on the task-file path and
  readiness reporting on the fileless path.

The planning and approval rules for that workflow live in the
[spec-loop-plan-task](../skills/spec-loop-plan-task/) bundle and its
companion files. File-based work breakdown rules live in
[spec-loop-plan-work-breakdown](../skills/spec-loop-plan-work-breakdown/).

A task file is the default. If a lighter form meets the rules, the model
explains why and asks your permission to use it. The rules for scope,
complexity, a lasting task record, and splitting work stay the same.
When the lighter form no longer meets them, the model changes form
and follows the new form's rules. Permission to use a form is not
permission to start execution.

Chat-only tasks have exactly Scope, Design, and Test specification.
Motivation, constraints, orientation, research, final decisions, and any
required behavior or glossary content go in Scope. Keep clear which
statements are facts, limits, term meanings, or final decisions. Follow
the same rules for each kind of information. Add no other task sections.
Only task files use the full format.

The planning bundle starts with
**[SKILL.md](../skills/spec-loop-plan-task/SKILL.md)**,
**[planning-form-selection-guidance.md](../skills/spec-loop-plan-task/planning-form-selection-guidance.md)**,
and **[common-task-guidance.md](../skills/spec-loop-plan-task/common-task-guidance.md)**.
When Scenario or task Glossary work is needed, it also uses
**[scenario-and-glossary-guidance.md](../skills/spec-loop-plan-task/scenario-and-glossary-guidance.md)**,
plus **[chat-only-path-guidance.md](../skills/spec-loop-plan-task/chat-only-path-guidance.md)**
on the chat-only path and
**[task-file-path-guidance.md](../skills/spec-loop-plan-task/task-file-path-guidance.md)**
on the task-file path. The separate
[diagram syntax guidance](../skills/spec-loop-plan-task/diagram-syntax-guidance.md)
is required for writing, revising, or checking diagram syntax or
planned-change markers, not for lifecycle-only updates.

The [spec-loop-write-glossary](../skills/spec-loop-write-glossary/) skill defines the Spec Loop AsciiDoc project glossary
format in
**[glossary-format.md](../skills/spec-loop-write-glossary/glossary-format.md)**.

The [spec-loop-setup-doc-rendering](../skills/spec-loop-setup-doc-rendering/) skill helps users prepare and
troubleshoot rendering for task files and glossary files. If a user
does not want to use the skill directly, see
**[vscode-setup.md](../skills/spec-loop-setup-doc-rendering/vscode-setup.md)**
and
**[jetbrains-setup.md](../skills/spec-loop-setup-doc-rendering/jetbrains-setup.md)**
for manual editor-specific setup references.

The [spec-loop-review-change](../skills/spec-loop-review-change/) skill is optional. It reviews existing
changes from local or trusted sources. It can produce a high-level
assessment, a file-wise walk-through, or both.

The model uses these skills while drafting and updating plans, task,
or review artifacts; you review and approve either a fileless chat
task or a task-file plan before execution. Approved implementation
then continues under [spec-loop-implementation-flow](../skills/spec-loop-implementation-flow/),
which uses the approved task and the guidance for the applicable
implementation actions rather than loading the full planning bundle.
On task-file implementation work, it governs implementation-time
routing, `Implementation notes`, and the move to `review`. On the
chat-only path, it keeps the current task up to date, repeats it when
needed, moves it to a file when chat-only no longer fits, and reports
when work is ready for review. Useful implementation notes go in the
review message, outside the three-section task. File-only preparation
steps apply only when the work uses a task file. When the code already
exists, you inspect a walk-through or assessment of that change instead.

Spec Loop also defines explicit work phases: PLAN, EXECUTION, and
DONE. Transitions to EXECUTION and DONE require explicit user approval.

During planning, task files use required `Scenario` and task `Glossary`
sections to ground behavior and record task-local terms. Chat-only tasks
keep that content in Scope.

When a project maintains a glossary described by the shared task
semantics
[project glossary section](../skills/spec-loop-plan-task/common-task-guidance.md#project-glossary-policy),
that project glossary defines the shared domain language above
individual tasks and the code. It keeps design documents, tests, code
symbols, and commit text aligned on the same terms across the whole
project.

If no project glossary exists yet, current domain language comes from
`Research` plus the existing codebase until one is created.

Consistent reuse of approved terms across the shared glossary source,
`Scenario`, `Design`, and `Test specification` keeps meaning,
behavior, design contracts, and verification aligned. When a proposed
term means the same thing as an existing abstraction, Spec Loop reuses
the current name or requires an explicit proposal to rename or
restructure that abstraction.

Spec Loop is designed to work with existing codebases at scale.
Before detailed design or implementation, the model captures relevant
knowledge in Research (or Scope for chat-only work) for the
current task, or for the current subtask plus needed task-level context
when subtasks are in use: existing behavior, constraints, APIs,
interfaces, and established code practices.

It follows the classic research–plan–implement approach, broken down
into small, reviewable tasks and subtasks.

The research is explicitly scoped to the current task, or to the
current subtask plus needed task-level context when subtasks are in
use. It captures only what is required to implement that scope
correctly, and is intentionally partial. The result is a bounded,
reviewable understanding whose size remains manageable.

For large codebases, task `Glossary` sections and the project glossary
are especially useful because they keep domain terms stable across
many tasks, subtasks, files, and subsystems.

Because the scope can be kept reasonably small and the research is
written down, you can verify that the model examined the right parts of
the codebase, identified the correct interfaces, and aligned with
existing practices before any code is written. This is especially
valuable in legacy systems: it prevents clean-room redesigns and makes
incremental change safer.

## Document Types and Lifetimes

Spec Loop uses more than one document type on purpose. They do not have
the same job or the same lifetime.

- Chat-only tasks keep the current plan for simple work in chat rather
  than a file. They still require research, design, implementation, and
  verification. If the current plan becomes unclear, repeat the complete
  task. If chat-only no longer meets the rules, move the task to a file
  and follow all task-file requirements.
- Task files are short-lived working artifacts for the next concrete
  task on the task-file path, or for the current subtask plus needed
  task-level context when a task uses subtasks. They exist to drive
  research, review, implementation, and testing for that scope. When
  needed, they may also include `Scenario` and task `Glossary`
  sections.
- Living documents capture current truth that should remain
  useful after the task is accepted. They include specifications, API
  contracts, architecture and operations documents, current ADRs, and
  project glossaries. ADRs preserve durable decisions and their
  reasons. A project glossary preserves shared language across tasks,
  design, tests, code symbols, and commits.
- Documentation-only work may stand on its own when no implementation
  change is involved and no project rule requires a task file.
- Review files reconstruct and assess already-implemented work from
  trusted pull requests, merge requests, or commit ranges. When needed,
  they may also produce GitHub-friendly Mermaid variants for sharing
  the review.

Spec Loop does not require a project to have living documents.
When none are otherwise needed, the project does not need to create
documents or a list for workflow compliance.

The project decides which living documents it needs. README can list them
with links and a short purpose. Use an existing glossary for shared language,
whether or not the project keeps a document list.

Task-specific detail stays in the task. Explanations needed later belong in
living documents. Refer to tasks by their title as plain text, as required
by the [task-file guidance](../skills/spec-loop-plan-task/task-file-path-guidance.md#1-task-files).
Combining or removing documents requires explicit approval, preservation of
needed explanations and required history, and checked links. Follow the
[document rules](../skills/spec-loop-plan-task/common-task-guidance.md#living-documents), including ADR lifecycle rules.

Historical task files do not need to be kept mutually consistent
across time. The active task artifact, however, should stay aligned
with applicable living documents and implemented code for its
scope.

If a project maintains a technical design document, its purpose is to
describe the current technical shape, stable boundaries, and important
flows. It should not become a second glossary or a catalog of transient
implementation detail.
