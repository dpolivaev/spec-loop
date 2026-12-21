# Task-file diagram syntax guidance

Read this reference before writing, revising, or checking the syntax or
planned-change markers of a task-file diagram. Use the
[task-file diagram requirements](task-file-path-guidance.md#diagrams)
for when diagrams are required, what they must show, and how they relate
to prose. Reading a diagram to understand an approved task or updating
only the task's lifecycle does not require this reference.

## PlantUML-specific rules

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
  - keep PlantUML's default visibility icons in both Research and
    Design. Keep visibility modifiers (`+`, `-`, `#`, `~`) in the source.
    Do not use `skinparam classAttributeIconSize 0` or otherwise render
    visibility as literal symbols. Keep planned-change markers separate;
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
- In displayed text, escape literal sequences that would match Creole
  markup with `~`, for example `~--` for a literal `--`. Do not apply
  displayed-text escaping to PlantUML syntax.

## Mermaid-specific rules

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

## Planned changes in Design class diagrams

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
