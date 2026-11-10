# Interview and Evidence

The goal is to write documents that are true, not documents that sound
plausible. Gather evidence first. Ask only the questions that evidence cannot
answer, and only when the answer changes a document.

## Evidence first

For an existing repository, inspect before asking:

### Repository shape

- Top-level files: `README`, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, license,
  editor configuration, CI configuration.
- Manifests: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`,
  `pom.xml`, `build.gradle`, `Gemfile`, `composer.json`, `*.sln`, `*.csproj`.
- Lock files: they reveal the actual dependency set and versions.
- Build scripts: `Makefile`, `build.sh`, `justfile`, `Taskfile`, `scripts/`.
- CI workflows: they reveal the real build, test, lint, and platform matrix.
- Container and deployment files: `Dockerfile`, compose files, infrastructure
  directories, if they are part of the product.

### Runtime and ownership

- Entry points: the executable entry point, CLI commands, HTTP routes, workers,
  scheduled jobs, UI shells.
- Folder structure: which directories are production, tests, tools, docs, and
  generated output.
- Project references and imports: this is the most reliable dependency
  direction evidence.
- Namespaces and module names: they usually encode ownership.
- Test projects and their references: they reveal intended boundaries.
- Assembly or package names: they reveal the public surface.
- Configuration schemas and environment variables: they reveal operator-facing
  contracts.
- Persistence paths and file formats: they reveal data ownership and migration
  constraints.

### Behavior

- Tests: names, fixtures, and assertions describe intended behavior and edge
  cases.
- Error messages and exit codes: they are part of the operator contract.
- Approval, permission, and trust code: they reveal safety boundaries.
- Retry, timeout, cancellation, and concurrency code: they reveal runtime
  semantics that are hard to infer from prose alone.
- Comments that explain constraints rather than syntax: they are evidence of
  past decisions.

### Existing documentation

Treat existing docs as claims. Verify each material claim against code, tests,
or configuration. Mark anything you cannot verify as an open question rather
than repeating it as fact. If an existing document is the only source for a
product decision, ask the owner to confirm it.

## New repository interview

Ask these in one batch, grouped, with a recommended default for each. Skip any
question the user has already answered. Do not ask all fifteen if the product is
small; five to eight high-value answers are usually enough.

### Product

1. **What is the one job of this product, in one sentence?** If the answer
   contains "and", ask which job is primary.
2. **Who is the primary user or operator, and what do they do today without
   this product?** This defines the vocabulary and the success condition.
3. **What is explicitly out of scope for the first release?** Push for at least
   three exclusions. Exclusions prevent more bad changes than feature lists.
4. **What must be true for the first release to be considered done?** Prefer
   observable acceptance criteria over internal milestones.

### Architecture

5. **What are the main components, and what is the one thing each owns?** If the
   user cannot answer, propose a decomposition from the product flow and ask
   them to correct it.
6. **Which dependency directions are forbidden?** For example: core must not
   depend on UI, domain must not depend on infrastructure, adapters must not
   own policy.
7. **What external systems, libraries, or sibling repositories are consumed,
   and which must never be modified?** Record the exact paths.
8. **What is the core runtime flow?** The main request, job, turn, or lifecycle,
   including failure and cancellation behavior.

### Engineering

9. **What language, runtime, and platform matrix must be supported, and what
   language must logs and exceptions use?** This determines the standards and
   the verification commands.
10. **What are the real build, test, and lint commands?** Ask for the narrowest
    useful command and the pre-handoff command.
11. **What dependencies are already authorized, and who approves a new one?**
    If the user has no list, start with the current manifest and mark additions
    as undecided rather than inventing an approval rule.
12. **What safety rules are non-negotiable?** Secrets, destructive commands,
    protected paths, approval boundaries, and anything that must never be
    logged or committed.

### Documentation preferences

13. **What language should the documents be written in?** Follow the
    repository's existing documentation language. If there is none, propose one
    and confirm it; agent-facing and user-facing documents need not share a
    language.
14. **Which hosts read the agent instructions?** `AGENTS.md` is the default
    convention; confirm whether `CLAUDE.md`, `.github/copilot-instructions.md`,
    or another file is also required. See "Hosts and nested scopes" in
    `document-system.md` for how those files relate to the canonical one.
15. **Are there decisions that are already settled and must not be
    relitigated?** Record them as decision records or as explicit invariants.

## Existing repository gap questions

After the evidence sweep, ask only what remains ambiguous. Good gap questions:

- "The code has two ownership candidates for X: A and B. Which one is
  authoritative?"
- "This path is treated as a compatibility boundary, but there is no test for
  it. Is it a contract we must preserve?"
- "The README says Y, but the code does Z. Which is current?"
- "This feature is present but undocumented. Is it current, experimental, or
  deferred?"
- "The build works locally but CI does not run tests on platform P. Is P
  supported?"

Bad gap questions:

- Anything already answered by the manifest, entry point, or test suite.
- "What is the architecture?" when the code and project references already show
  it. Ask about intent where the code is ambiguous instead.
- "What should we document?" Prefer proposing a document set and asking for
  corrections.

## Deriving dependency direction

Use project references and imports, not folder names alone.

1. List production projects or modules.
2. Record which projects reference which.
3. Record which external packages each project uses.
4. Mark the direction that must hold: lower-level contracts must not reference
   higher-level hosts or UI.
5. Check for existing guards: boundary or import tests, linter rules, module
   and package rules.
6. If a boundary is not enforced, say so in `ARCHITECTURE.md` and consider
   recommending a guard test.

Do not assume a clean layering because the folders look layered. A single
project reference can invalidate the diagram.

## Deriving ownership

For each component, answer:

- What decisions does it make?
- What state does it own?
- What external effects may it perform?
- What must it never know about?
- Which tests prove its behavior?

If two components both own the same decision, the architecture is ambiguous.
Resolve it before writing. If a component owns no decisions, it is probably a
utility library or a folder, not an architectural component.

## Deriving verification commands

Prefer commands that already exist in CI or scripts. Record:

- the narrowest useful build or type check;
- the relevant test command for the changed area;
- the full test command before handoff;
- any lint, format, or generation check;
- platform restrictions and required services;
- expected time or flakiness constraints, if they affect how an agent should
  run them.

If the repository has no tests, say so. Do not invent a test command or imply
coverage that does not exist. Write the missing verification as an explicit gap.

## Recording evidence quality

When writing, distinguish three sources:

- **Verified** — observed in code, configuration, tests, or CI. These statements
  may be written as current fact.
- **User-supplied** — stated by the owner but not yet verifiable. Mark it as the
  current decision and note that it is not enforced by a test, if that matters.
- **Inferred** — a reasonable conclusion from naming or structure. Do not write
  inferred behavior as fact without confirming it. Either ask or mark it as an
  open question.

In the handoff, state which documents contain user-supplied or inferred claims
that still need verification.

## Resolving conflicts

When evidence conflicts, resolve in this order:

1. **Running behavior and tests** — what the system actually does.
2. **Explicit user decision** — what the owner says should happen.
3. **Current configuration and manifests** — what is actually wired.
4. **Existing documentation** — a claim that may be stale.
5. **Names and comments** — weak evidence, often stale.

If the conflict is a real product decision rather than a stale doc, ask. Do not
silently pick the more convenient answer.

## Fast path

The fast path lives in `../SKILL.md` so it has one home. The evidence rules
above still apply: a short sweep, five answers, and every unresolved claim
marked as an open question.
