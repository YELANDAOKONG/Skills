# The Document System

The core files are not independent essays. They are a layered contract. Each
layer answers one question, and each later layer depends on the earlier ones.

```text
BUSINESS.md      why and what                          when scope needs a home
    ↓
ARCHITECTURE.md  who owns what and how it behaves      when a real boundary exists
    ↓
STANDARDS.md     how code is written and verified      when conventions differ
    ↓
AGENTS.md        what an agent reads and must not break    always
    ↓
README.md        how a human enters the project            always
```

`AGENTS.md` and `README.md` exist in every repository. The three files above
them exist only when they carry content no other file can hold. A repository
that skips one names the gap in `AGENTS.md` only when the missing answer changes
how a change should be made.

If the user insists on a single file, write the file they asked for and list the
missing documents as explicit gaps with the question each one would answer. A
standalone `AGENTS.md` that pretends to be the whole system either duplicates
everything or omits the boundaries that prevent bad changes.

## Contents

- `AGENTS.md`
- `BUSINESS.md`
- `ARCHITECTURE.md`
- `STANDARDS.md`
- `README.md`
- Optional documents: `REQUIREMENTS.md`, `COMPATIBILITY.md`, `SECURITY.md`
- `docs/<topic>.md` and `docs/decisions/`
- Other document types
- Placement rules
- Length and splitting
- Maintenance

## AGENTS.md

**Question:** What must an agent do before touching this repository?

**Audience:** A coding agent with no conversation history and limited context.

**Purpose:** Route the agent to the authoritative files and restate only the
rules that are too dangerous to bury.

### Required sections

1. **Scope statement.** One sentence: "These instructions apply to the entire
   repository." Add subdirectory exceptions only if they are real.
2. **Required reading.** An ordered list. Each item says which file defines
   what. Example: "`ARCHITECTURE.md` defines component ownership and runtime
   semantics." Do not list optional deep dives unless the task requires them.
3. **Product boundary.** One short paragraph. What the product is, what it is
   not, who the operator is, and any sibling or external dependency that must
   not be modified. This is a summary, not a second `BUSINESS.md`.
4. **Non-negotiable invariants.** Bullets. Each invariant must state the rule
   and, where it is not obvious, the consequence or the test that catches a
   violation.
5. **Change rules.** What requires asking first, where extension points live,
   what must not be bypassed, and what must never be written to source, logs,
   or commits.
6. **Verification.** The commands that must pass before handoff, and any
   narrower check the project defines for iteration. Include platform
   constraints that affect the commands.

### Rules

- Keep it short enough to read in one pass. A repository with only two documents
  may need fewer lines.
- Do not copy the architecture or the full feature list. Link to it.
- Put the most dangerous constraints first, before routine process.
- Every invariant must have teeth: a reviewer or a test can tell whether it was
  broken.

### Hosts and nested scopes

- The root `AGENTS.md` is canonical. Every other host-specific instruction file
  defaults to a pointer and adds nothing that belongs in the root file.
- Claude Code reads `CLAUDE.md`, not `AGENTS.md`. Give `CLAUDE.md` the canonical
  content through an import (`@AGENTS.md`) or a symlink. Do not maintain a
  second copy.
- Other hosts discover their own files (`.github/copilot-instructions.md`,
  `.cursor/rules/`, `GEMINI.md`, and similar). Where the host supports imports
  or links, point the file at `AGENTS.md`. Where it does not, keep the file to
  the minimum that host must see before it can read anything else, and accept
  that it will drift; review it with the canonical file.
- A repository may contain nested `AGENTS.md` files. The file nearest the
  changed path wins, and the root file still applies. Add a nested file only
  for a subtree whose rules genuinely differ, and state the precedence in the
  root file.
- When two instruction files disagree, the more specific file wins. A rule that
  must never be overridden belongs in the root file.

### What not to put here

- Tutorials, install steps, or feature tours.
- A class-by-class architecture description.
- Generic advice such as "write clean code" or "be careful".
- A roadmap. That belongs in `BUSINESS.md` under an explicit status.

## BUSINESS.md

**Question:** Why does this product exist, for whom, and what is in or out of
scope?

**Audience:** Agents deciding whether a requested change belongs, and humans
aligning on the product.

**Purpose:** Define the product boundary and the vocabulary. Architecture that
contradicts this file is wrong even if it is elegant.

### Required sections

1. **Mission.** What the product does, for whom, and what it deliberately does
   not do. Two or three short paragraphs at most.
2. **Intended users.** Concrete user groups and what they need. Avoid "everyone".
3. **Current product.** What exists now, described in user-visible terms. Group
   capabilities by job rather than by class. State the operator surface and the
   main entry points.
4. **Acceptance criteria.** The checks that tell the team the current scope is
   done. Prefer observable behavior over internal structure.
5. **Deferred product work.** Capabilities that are intended but not scheduled.
   For each, say why it is deferred and what must be decided before work starts.
6. **Explicit exclusions.** What the product will not do. If the owner ruled
   something out, record it; do not leave the boundary implicit, and do not
   invent one.
7. **Relationship to external dependencies.** What is consumed, what must not be
   modified, and what the product owns that the dependency does not.
8. **Data and persistence.** Where user data lives, what is authoritative, what
   is never written to the workspace, and what is not a secret store.
9. **User-facing language.** The language of UI text and generated user-facing
   output, and whether localization is a requirement. Developer-facing text
   (logs, exceptions, diagnostics) is a standards concern and belongs in
   `STANDARDS.md`.
10. **Open questions.** Decisions under consideration. State the current
    behavior and whether it may change.

### Rules

- Describe capabilities in terms a user or operator can observe. Class names and
  namespaces belong in `ARCHITECTURE.md`.
- Mark every capability with a status from `../SKILL.md`. Do not mix statuses
  in one undifferentiated list.
- A deferred item must say what decision is missing. "Later" without a reason
  invites an agent to implement it now.
- Keep the vocabulary stable. If the product calls something a "workspace", do
  not call it a "project" in one section and a "directory" in another unless
  the distinction is defined.
- Do not include marketing claims, competitor comparisons, or release dates
  that are not commitments.

### Requirements placement

Product-level requirements and acceptance criteria live here. Add
`REQUIREMENTS.md` when requirements need stable ids, priority, and traceability
rather than product narrative. Do not split requirements across both files
without a clear rule for what belongs where.

## ARCHITECTURE.md

**Question:** Who owns what, how do parts depend on each other, and what runtime
semantics must hold?

**Audience:** Agents changing code, reviewers checking boundaries, and new
maintainers building a mental model.

**Purpose:** Make ownership and dependency direction unambiguous, then describe
the runtime behavior that crosses component boundaries.

### Required sections

1. **Status.** Whether this document describes the current build, a target
   architecture, or both. If public names may change, say so.
2. **Dependency direction.** A diagram or table showing which component may
   reference which. State the reverse direction as a prohibition, not an
   implication.
3. **Component ownership.** For each production component: what it owns, what
   it explicitly does not own, and which external libraries it may reference.
   Use a table or one subsection per component.
4. **Namespace and folder ownership.** Map folders and namespaces to
   responsibilities. This is not a file tree; it is an ownership map.
5. **Core runtime flow.** The main request, turn, job, or lifecycle in order.
   Include cancellation, retry, persistence, and failure behavior where they
   cross boundaries.
6. **Boundary contracts.** The interfaces, events, data shapes, or protocols
   that cross an internal boundary. State what each side may assume and what it
   must not reach around. External provider or protocol compatibility belongs in
   `COMPATIBILITY.md` when that document exists.
7. **Data layout.** Where state lives, what is authoritative, and what is
   derived. Include on-disk layouts and precedence rules when they are part of
   the contract.
8. **Enforced invariants.** Rules that a test, build check, or dependency guard
   enforces. Name the guard where one exists.
9. **Deferred architecture.** Components or boundaries that are planned but not
   built. State what must not be reserved or implemented in advance.

### Rules

- Dependency rules are directional. "Keep layers separate" is not a rule.
  "`app/engine` must not import `app/cli`, the terminal UI library, or the
  executable entry point" is a rule.
- Ownership is expressed as "owns" and "does not own". A folder listing alone
  does not say who decides behavior.
- Describe runtime semantics, not class-by-class implementation. An agent can
  read the code for a method body; it cannot infer the intended order of
  persistence, approval, and retry from the code alone.
- If a rule is enforced by a test, name the test. If it is not enforced, say so
  and explain why the rule still matters.
- Every component in this file must be consistent with `BUSINESS.md`. A
  deferred product capability does not get a current architecture section.

### What not to put here

- Product rationale and user stories.
- Coding style, naming, or async conventions.
- A copy of the folder tree with no responsibilities attached.
- Aspirational components that no one has decided to build.

## STANDARDS.md

**Question:** How is code written, reviewed, and verified here?

**Audience:** Agents writing or reviewing code, and humans enforcing the same
bar.

**Purpose:** Turn engineering expectations into checkable rules.

### Required sections

1. **General rules.** Cross-cutting rules: documentation synchronization,
   developer-facing text language, secrets, comments, dependency authorization.
2. **Source organization.** File layout, one-type-per-file rules where the
   language has types, module and namespace conventions, project and test
   placement.
3. **Language conventions.** Naming, immutability, nullability, error handling,
   pattern usage, and anything else a reviewer would flag.
4. **Async and concurrency.** What must be asynchronous, cancellation
   propagation, await or continuation policy, background work, and blocking
   bans.
5. **Safety and security.** Path boundaries, approval rules, credential paths,
   destructive commands, logging restrictions, and secret handling.
6. **Dependencies.** The authorized dependency list, the approval rule for
   additions, and any supply-chain constraints.
7. **Verification.** Build, test, lint, and platform commands. State which test
   project covers which behavior. Do not claim coverage that does not exist.
8. **Domain-specific standards.** Rules for the parts of the system that have
   unusual semantics: persistence, approvals, protocol adapters, UI rendering,
   schema evolution, and so on.

### Rules

- Each rule should be checkable by reading code or running a command. If it
  cannot be checked, either rewrite it as a concrete rule or move it to
  `BUSINESS.md` as a product value.
- State the reason for rules that are not obvious. A rule without a reason is
  the first one an agent will "improve" away.
- List authorized dependencies explicitly. "Do not add dependencies" without a
  list is ambiguous; "these are authorized, ask before adding another" is
  actionable.
- Verification must match the repository. Do not copy a command from another
  project or claim a platform is tested when CI does not run it.
- Do not repeat architecture ownership. Link to `ARCHITECTURE.md` and state only
  the coding consequence.

## README.md

**Question:** How does a human install, run, and understand this project?

**Audience:** New users, contributors, and operators.

**Purpose:** A human entry point, not an agent contract.

### Required sections

1. **Name and one-sentence description.**
2. **Release status.** Current, beta, experimental, or archived. This is the
   release state, not the capability status used in `BUSINESS.md`.
3. **Install or build.** Copyable commands.
4. **Quick start.** The shortest path to a working example.
5. **What it does.** A short capability summary, linked to `BUSINESS.md` for the
   authoritative boundary.
6. **Documentation links.** The agent-facing documents that exist, and any deep
   dives.
7. **License and contribution path**, if applicable.

Do not put agent-only invariants, ownership tables, or internal change rules in
the README. Link to them.

## Optional documents

Add an optional document only when the core files cannot hold the material
without losing focus.

### REQUIREMENTS.md

Use when requirements need stable ids, priority, and traceability that would
turn `BUSINESS.md` into a specification. Each requirement should have:

- a stable id (`REQ-001`);
- a testable statement;
- priority;
- status;
- acceptance evidence.

Dropped is specific to this document: the requirement was considered and
rejected. It is not a general document status.

Link it from `BUSINESS.md` and list it in `AGENTS.md` required reading only if
agents must consult it for normal work.

### COMPATIBILITY.md

Use when the product implements an external protocol, provider contract, or
file format. Include capability matrices, required behavior, tolerance for
unknown fields, rejection rules, and version policy. Keep internal product
scope in `BUSINESS.md`.

### SECURITY.md

Use when the product has a meaningful threat model: untrusted input, secrets,
privileged actions, multi-tenant data, or network exposure. Include the assets,
trust boundaries, forbidden actions, and a reporting path. Secret handling and
logging restrictions stay in `STANDARDS.md`; this file states the boundaries
they protect. Generic security advice is not useful; name the assets and the
boundaries.

### docs/<topic>.md

Use for operator guides, subsystem deep dives, and migration notes. Each file
should start with a short "When to read this" paragraph and link back to the
core document that owns the rule. Deep dives may repeat examples, but must not
become the only home of a normative rule.

### docs/decisions/

Use for irreversible or expensive-to-reverse decisions. A short record should
state the decision, the alternatives considered, the reason, and the date. This
prevents future agents from relitigating a settled choice. Use the repository's
existing file naming convention; this skill does not impose one. Do not use
decision records for routine changes.

## Other document types

For a document that is not named above, place it by the fact it carries, not by
its title.

- **Contribution process.** `CONTRIBUTING.md` may describe how to propose,
  review, and land a change. The rules it depends on stay in `STANDARDS.md`, and
  the change rules stay in `AGENTS.md`; the file links to them instead of
  restating them.
- **Change history.** `CHANGELOG.md` records releases. It is never the source of
  capability status: an entry says what shipped, while `BUSINESS.md` says what is
  current, planned, or deferred.
- **Generated reference.** API, schema, and CLI reference should be generated
  from the code. When it must be hand-written, put it in `docs/<area>.md` and
  link it from `ARCHITECTURE.md`.

## Placement rules

One fact has one authoritative home. Use this table when a fact seems to belong
in more than one file.

| Fact | Authoritative home | Other files may |
| :--- | :--- | :--- |
| Product mission, users, scope | `BUSINESS.md` | Link |
| Current vs deferred capability | `BUSINESS.md` | Link, never restate as current |
| Product acceptance criteria | `BUSINESS.md` | Link |
| User-facing language and localization | `BUSINESS.md` | Link |
| Data the product owns, and its authority | `BUSINESS.md` | Link |
| Component ownership | `ARCHITECTURE.md` | Link |
| Dependency direction | `ARCHITECTURE.md` | Link |
| Runtime order, retries, persistence | `ARCHITECTURE.md` | Link |
| On-disk layout, precedence, and derived data | `ARCHITECTURE.md` | Link |
| Internal boundary contracts | `ARCHITECTURE.md` | Link |
| Naming, file layout, async rules | `STANDARDS.md` | Link |
| Authorized dependencies | `STANDARDS.md` | Link |
| Secret handling and logging restrictions | `STANDARDS.md` | Link |
| Developer-facing text language | `STANDARDS.md` | Link |
| Threat model, trust boundaries, reporting path | `SECURITY.md` | Link |
| Build and test commands | `STANDARDS.md` | `AGENTS.md` may repeat the command for convenience |
| Required reading and change process | `AGENTS.md` | README may link |
| Install and quick start | `README.md` | Docs may link |
| External provider or protocol contract | `COMPATIBILITY.md` | Link |
| Change history | `CHANGELOG.md` | Link; never restate status |
| Contribution process | `CONTRIBUTING.md` | Rules stay in `STANDARDS.md` |
| Generated API, schema, or CLI reference | The generator, or `docs/<area>.md` | Link |

When a fact must appear twice for usability, make one statement authoritative
and the other a pointer. If two files state the same rule with different
wording, assume they will drift and fix it before handoff.

## Length and splitting

- `AGENTS.md`: short enough to read in one pass. When it grows, move detail into
  the document that owns it and leave a pointer.
- `BUSINESS.md`: cover mission, users, scope, acceptance, deferrals, and
  exclusions. Split formal requirements into `REQUIREMENTS.md` when they need
  ids and traceability.
- `ARCHITECTURE.md`: as long as the ownership and runtime semantics require.
  Use one subsection per component and a table for namespace ownership. Split
  a subsystem into `docs/` when its detail is only needed for that subsystem.
- `STANDARDS.md`: split domain-specific rules into a linked document only when
  they are large and apply to a narrow area.
- `README.md`: short. It is an entry point, not a manual.

Length is not a goal. Coverage of the five questions is the goal. A short
`BUSINESS.md` that states a real boundary is better than a long feature list
that never says what is out of scope.

## Maintenance

- Update the relevant document in the same change as the behavior. A code
  change that invalidates a document is incomplete.
- When code and documentation disagree, treat it as a defect. Decide which one
  is wrong and fix it; do not leave both.
- Remove stale statements. A "ghost document" that describes removed behavior
  is worse than no document because it teaches the next agent something false.
- Keep status labels current. Move an item from Deferred to Current only when
  the implementation and its verification exist.
- Re-read `AGENTS.md` after every architecture or standards change. It is the
  file most likely to become stale because it summarizes the others.
