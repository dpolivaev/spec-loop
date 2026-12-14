# Scenario and Glossary Guidance

Use this file to check new terms needed to review `Design`, diagrams,
or `Test specification`, even if the task has no `Scenario` or `Glossary`.
Use the drafting rules only for sections required by
[common-task-guidance.md](common-task-guidance.md).

For chat-only tasks, put Scenario, Glossary, and Research content in
Scope. Follow the content rules below without adding task sections or
subsections. Rules for separate sections and their order apply only to
task files.

This file covers the term check and extra drafting guidance. It does not repeat:
- when these sections are required;
- task section order; or
- project glossary action timing.

## Working method

1. If `Scenario` is required, draft it first.
2. If `Glossary` is present or becomes required, draft or update it
   using the `Glossary drafting` rules below.
3. Before seeking approval, check new terms using the `Glossary drafting`
   rules below, even if neither section is present. Add or update `Scenario`
   and `Glossary` only when the rules require them.
4. Re-read the applicable `Scenario`, `Glossary`, `Research`, `Design`, and
   `Test specification` content together and remove term drift.

## Scenario drafting

- Write behavior, boundaries, and outcomes.
- Keep it succinct and implementation-free.
- Make terms understandable through usage in the scenario.
- Do not describe review workflow, document workflow, or code
  structure there.
- Reuse unchanged current domain terms instead of inventing local
  synonyms.
- If no project glossary exists, use `Research` plus the existing
  codebase as the source of current domain terms.

## Glossary drafting

- Place `Glossary` immediately after `Scenario`.
- Keep it delta-only relative to the current shared domain-language
  source:
  - the project glossary, when one exists; otherwise
  - `Research` plus the existing codebase.
- Do not redefine unchanged terms from that source.
- Apply the semantic-identity and explicit-refactoring-proposal rule
  from [common-task-guidance.md](common-task-guidance.md) before keeping
  a new term. A spelling difference does not establish a new concept.
- Reuse existing canonical terms from the shared domain-language
  source whenever they fit. If none fits, use ordinary prose unless
  the design introduces a new review-relevant design element that
  needs a stable exact name. If a new term is still needed, add it to
  task `Glossary` when it qualifies under the glossary rules.
- Build glossary candidates from:
  - `Scenario`;
  - `Design` and `Test specification` when they introduce shared
    domain terms needed to understand or verify behavior; and
  - `Research` and `Design` when they reference exact external types
    or APIs that are part of the reviewed contract.
- For this guidance, review-relevant excludes local variables, private
  members contained within one class, and other implementation-local
  details already excluded from `Design` review.
- Term reduction decides whether a coined term should remain.
  Classification answers what a kept term is.
- Before approval seeking, explicitly classify every new
  review-relevant term kept in `Design`, diagrams, or `Test
  specification` as exactly one of:
  - shared domain term = stable behavior or contract concept shared
    across `Scenario`, `Design`, or `Test specification`;
  - exact external technical term = exact external type or API; or
  - internal implementation term.
- Record that classification by repairing the canonical sections,
  rather than by adding a separate classification table, unless the
  User asks for one:
  - shared domain term = ensure `Scenario` uses the term; when the
    current task introduces or changes it relative to the shared
    source, include it in task `Glossary`; if the task uses subtasks,
    apply this to the current subtask plus needed task-level context;
  - exact external technical term = include it in task `Glossary` only
    when the exact external type or API is part of the reviewed
    contract;
  - internal implementation term = keep it only in
    implementation-level design such as class-level structure. Do not
    use it in `Scenario`, task `Glossary`, or behavior-level diagrams
    and prose.
- Task `Glossary` may also include task-specific usage constraints not
  yet canonicalized project-wide.
- If a new review-relevant term in `Design`, diagrams, or `Test
  specification` is missing this classification or the classification
  is ambiguous after that pre-approval pass, the task is not
  approval-ready.
- For each entry, write:
  - the term;
  - a short meaning; and
  - usage bullets grounded in the reviewed behavior or contract.
- For an exact external technical term added to task `Glossary`, keep
  the term text unchanged. In the short meaning, use the words
  `shared term from <source>`, where `<source>` names the external
  library, API, or contract. Do not put the source in the term label
  itself.

## Task-file visual glossary

- On the task-file path, when `Glossary` is present, include at least
  one focused Mermaid visual glossary directly under it.
- Apply the Mermaid diagram rules from
  [spec-loop-write-glossary/glossary-format.md](../spec-loop-write-glossary/glossary-format.md) to task visual
  glossaries too.
- In particular:
  - use only glossary terms as nodes. Each node label must match a
    term defined in the applicable task or project glossary exactly;
  - keep the diagram consistent with the glossary text;
  - update the diagram in the same change when glossary
    relationships, boundaries, actors, or flows change;
  - use the diagram as focused visual context, not as the source of
    truth;
  - prefer several small diagrams over one crowded graph;
  - if the diagram has nodes outside the main area, group them into
    semantically correct subgraphs;
  - label every Mermaid connection;
  - keep Mermaid node labels as ordinary plain words, with exact code
    or API names kept in the glossary text; and
  - do not rely on Mermaid click or href links for navigation.

## Quality checks

Consistent reuse of approved terms across the shared glossary source,
`Scenario`, `Design`, and `Test specification` keeps meaning,
behavior, design contracts, and verification aligned.

- `Scenario` and `Glossary` use one vocabulary, not parallel synonyms.
- No glossary term competes with an existing abstraction name without
  the required explicit refactoring proposal.
- `Glossary` terms are grounded in the reviewed behavior or contract.
- `Design` and `Test specification` reuse approved terms.
- `Design` does not redefine `Glossary` terms.
- Task visual glossaries follow the Mermaid rules above.
