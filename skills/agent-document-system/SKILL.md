---
name: agent-document-system
description: >
  Use this skill to build the documentation layer that keeps coding agents
  consistent and lets them maintain a large repository, monorepo, or other
  large body of work without re-deriving its rules each time. The layer is
  AGENTS.md, README.md, and the product, architecture, and engineering-standards
  documents behind them; it fixes scope, ownership, dependency direction, and
  verification so every agent works from the same contract instead of guessing.
  Trigger when starting a repository, setting up AGENTS.md or CLAUDE.md, writing
  product, requirements, architecture, or standards documents, retrofitting
  documentation onto an existing codebase, or when the user says "set up the
  repo", "write AGENTS.md", "document the architecture", "define the
  constraints", or "create project docs". For a single-document request, write
  that document and point at the missing links.
---

# Agent Document System

A repository is legible when a new coding agent can open it, read a small set of
files, and know five things without asking:

1. What the product is and who it is for.
2. What is in scope now, what is deferred, and what is forbidden.
3. Who owns each part and which dependency directions are legal.
4. What must never happen, even if a change looks convenient.
5. How to verify a change.

That is the bar. The files are contracts: they constrain future changes, resolve
ambiguity, and prevent an agent from inventing scope or architecture.

## Constraints come from the owner

This system records decisions; it does not make them. A document may state a
rule only when the owner stated it or the repository already enforces it.
Silence is not a decision.

- Do not add product, UI/UX, visual, interaction, naming, structure, dependency,
  logging, localization, or process constraints the user did not state.
- Do not infer a decision from the kind of project it is. "A software project
  usually has X" is not an owner decision.
- Do not turn a documentation preference of this skill (file names, section
  order, status labels) into a constraint on the product.
- When a missing rule would change the work and the owner is available, ask.
  When the owner is not available, mark it as an open question and state the
  current behavior.
- A document that invents a rule is a defect, not caution: it forbids work the
  owner never forbade, and every later change has to fight it.

What this skill may itself require is narrow: documents stay synchronized with
behavior, verification commands are recorded, status labels are used, document
format stays consistent, and secrets or marketing copy stay out. These are
requirements on the documents, not on the product. A general-purpose skill or
convention does not extend that list; its defaults are not the owner's
decisions.

The document system is the repository's core contract. A false constraint there
propagates to every agent that reads it, so this rule outranks every style
preference in this skill.

## Which files exist

Two files are required. The other three exist only when the repository has
something real to put in them. A file with nothing to say is a ghost document
that teaches the next reader something false.

| File | Role | Exists when |
| :--- | :--- | :--- |
| `AGENTS.md` | Agent entry point: reading order and non-negotiables | Always |
| `README.md` | Human entry point: install, run, overview | Always |
| `BUSINESS.md` | Product boundary and vocabulary | Scope is not obvious from the code, or deferred work and exclusions need an authoritative home |
| `ARCHITECTURE.md` | Ownership, dependency direction, runtime semantics | More than one component, or a dependency direction that must not be crossed |
| `STANDARDS.md` | Coding, dependency, and verification rules | The repository has conventions or verification commands that differ from language defaults |
| `REQUIREMENTS.md`, `COMPATIBILITY.md`, `SECURITY.md`, `docs/<topic>.md`, `docs/decisions/` | Optional deep dives | The core files cannot hold the material without losing focus |

Do not create a file to complete the set. A small library may need only
`AGENTS.md` and `README.md`; the architecture of a single-module tool can fit in
one paragraph of `AGENTS.md`. Mention an absent document only when its missing
answer changes how a change should be made.

In a monorepo, keep the three conditional documents at the root, once. A
package gets its own `AGENTS.md` only when its rules genuinely differ, and its
detail goes in `docs/<package>.md`. Do not build a second full set per package
unless the packages are separate products.

Keep one authoritative definition per fact. Link short entry-point summaries to that definition. When a fact seems to belong in two places, choose the
authoritative home and link from the other. `references/document-system.md` has
the section-by-section contract and the placement table.

The table is the default set, not a closed list. When the user asks for a
document that is not listed (`CONTRIBUTING`, `CHANGELOG`, an API reference, a
runbook, a tutorial, an RFC), keep the name they asked for, write only what the
request needs, and link it from the core document that owns the fact it carries.
Never rename their request into a core file or split it across the set. If the
fact itself belongs in a core document, keep the rule there and let the new file
point to it.

### A micro-example

Given the brief "a CLI that syncs notes between a local folder and a server",
the system might resolve as:

- `BUSINESS.md`: two-way sync, plain-text-notes developer, first-release
  exclusions, and "offline edits reconcile without data loss".
- `ARCHITECTURE.md`: CLI host owns commands and output; sync engine owns
  reconciliation and must not reference the CLI; adapters own storage and the
  server protocol.
- `STANDARDS.md`: language, file-writing rules, retry, error text, dependency
  policy, verification commands.
- `AGENTS.md`: reading order, "engine must not reference the CLI", "no secrets
  in logs", approval for destructive sync operations, the test command.
- `README.md`: install and the shortest sync example.

Every file answers a different question; none repeats another.

A single-file formatter would earn only `AGENTS.md` and `README.md`, and keep
its one ownership rule to a line in `AGENTS.md`. That is a complete system for
that repository, not a partial one.

## Core principle: write contracts, not descriptions

A sentence earns its place when it constrains a future change, resolves a real
ambiguity, or tells the reader how a claim will be checked. "The code should be
clean" does none of those; "the engine must not import the UI, and the boundary
test fails when it does" does all three.

Write ownership as "owns" and "does not own", rules as a direction plus a
consequence, capabilities as a status plus a permission, and verification as a
copyable command. Avoid aspirational prose, unfalsifiable adjectives, and
implementation narration that will rot. `references/writing-rules.md` shows
weak and strong versions of the same rule.

## Workflow

### Step 1: Choose the scope

- **Whole system:** a new repository, a retrofit, or an explicit request to
  document the project. Survey the evidence, decide which documents the
  repository earns, and write them in dependency order.
- **Single document:** the user names one file or one question. Write only that
  document, at the smallest correct size, then report which documents are still
  missing and what question each would answer. Do not scaffold the others
  unasked; an unrequested file is a guess about scope.

A repository with little production code still uses whole-system mode when the
user wants the project defined. The documents define the intended product, the
first vertical slice, and the constraints before the code exists.

### Step 2: Collect evidence before writing

For a new repository, run a short product interview. For an existing
repository, inspect manifests, entry points, tests, CI, configuration, and
existing docs, then ask only the gap questions. Read
`references/interview-and-evidence.md` for the question bank and evidence
checklist.

Ask only questions whose answers change a document. If the repository already
answers a question, do not ask it. If a question is genuinely undecided, record
it as an open question instead of guessing.

### Step 3: Write in dependency order

Write the documents in this order; each one constrains the next. Skip a
conditional document when neither evidence nor the user can fill it.

1. **`BUSINESS.md`** — decide the product boundary and the vocabulary.
   Architecture written before this invents scope.
2. **`ARCHITECTURE.md`** — decide ownership and dependency direction.
   Standards written before this invent boundaries.
3. **`STANDARDS.md`** — decide how code is written and verified inside those
   boundaries.
4. **`AGENTS.md`** — route an agent to the documents that exist and restate
   only the non-negotiables. It is the entry point, not a second copy of
   everything.
5. **`README.md`** — the human entry point. It may link to the core documents
   but does not replace them.
6. **Optional documents** — add them only when the repository has a real need
   that the core files cannot hold without becoming unfocused.

If an existing file already owns a fact (`docs/architecture.md`,
`CONTRIBUTING`, an existing `AGENTS.md`), reuse it unless a migration was requested. Never create a parallel document
that states the same facts.

### Step 4: Make status explicit

Agents over-implement when intended and current behavior are mixed. Use the
same status vocabulary throughout:

- **Current** — implemented and verifiable now.
- **Planned** — committed for a specific release or milestone, with acceptance
  criteria.
- **Deferred** — intended eventually, not scheduled. Do not implement without a
  new decision.
- **Undecided** — under consideration. The current behavior stands; do not
  change it speculatively.
- **Forbidden** — must not be done, regardless of convenience.
- **Open question** — needs an owner and a decision.

Never describe a deferred or planned capability as if it exists. Never mark a
guess as current.

### Step 5: Run the contradiction pass

After drafting, reread the set as one document system: scope, ownership,
dependency, and verification conflicts, duplicated facts, and placeholder
residue. `references/writing-rules.md` lists the specific checks and how to
resolve each one.

### Step 6: Hand off with the open questions

Report:

- Which files were created or changed, and which were deliberately omitted.
- Which facts were verified from the repository and which were supplied by the
  user.
- Which decisions are still open, and what would change once they are decided.
- Which verification commands the user should run.

Do not claim the documentation is complete if a core section is still an open
question. Completeness means every statement is either verified,
user-supplied, or explicitly marked as open.

## Fast path

When the user wants a usable whole-system draft quickly, do not turn the
interview into a requirements workshop. Use this sequence:

1. Spend one short pass on manifests, entry points, tests, and existing docs.
2. Ask five questions: the product's one job, the primary user, first-release
   exclusions, forbidden dependency directions, and the real verification
   commands.
3. Write the documents the repository earns, in dependency order, with explicit
   status labels.
4. Mark every unresolved claim as an open question instead of guessing.
5. Hand off with a short list of what to confirm and revise.

A complete draft with honest open questions is more useful than a polished draft
that invents scope. The first review pass is where the user corrects product and
architecture decisions; the documents should make those corrections cheap.

## Make the entry cheap to follow

Put global requirements first. For larger systems add a table mapping a concrete
change to the smallest relevant sections, affected consumers and checks.
Preserve mandatory reading unless changing it is part of the assignment.
Use real paths and commands from the repository. Example for a multi-client app:

| When changing | Read and trace | Verify |
| --- | --- | --- |
| A session event | Event definition, HTTP writer and editor adapter | Both adapter coverage suites and a payload test |
| Terminal cursor movement | Input handler and display layout | Cursor tests including wrapped input |

Trace the changed value from producer to consumers. Include persisted readers,
configuration and public docs when affected. For each important constraint name
the existing test, compiler check or manual observation that detects a violation.
Label suggested checks as proposals. Keep required final checks visible.

## Check before handing off

Walk one local task and one cross-component task when applicable. Can a fresh
agent find the owner, forbidden direction, affected files and verification
without guessing? Resolve links, confirm commands and compare repeated summaries
against their definitions. Remove stale instructions supported by contrary
evidence, preserving explicit owner decisions. Report unverified claims.

## Quality gate

### Every mode

- Every statement is true: verified in the repository, supplied by the user and
  marked as unenforced where that matters, or labeled as an open question.
- Every non-obvious rule has a reason, a consequence, or a test.
- Every forbidden or deferred action the owner stated is explicit. Do not
  soften a stated rule into a suggestion, and do not invent one to fill silence.
- Dependency rules are directional: the document says who may reference whom,
  not just "keep layers separate".
- Ownership is expressed as "owns" and "does not own", not as a folder listing.
- The verification commands are real, copyable, and match the repository.
- One fact has one home, and every cross-reference resolves.
- A new agent can tell where each answer lives: product to `BUSINESS.md`,
  ownership to `ARCHITECTURE.md`, style to `STANDARDS.md`, process to
  `AGENTS.md`, or that the answer is deliberately absent.
- No sentence is marketing copy, no secret or credential appears anywhere, and
  every rule traces to the owner or the repository rather than to this skill.
- Every open question is labeled as open rather than silently resolved.

### Whole-system mode

- `AGENTS.md` and `README.md` exist.
- `AGENTS.md` lists the agent-facing documents that exist, in reading order, and
  says when each must be updated.
- Every conditional document that exists carries content the other files cannot
  hold.
- The contradiction pass found no unresolved conflict.
- Every absent document is either unnecessary for this repository or named in
  the handoff when its absence could mislead a change.

### Single-document mode

- Only the requested document was written or changed.
- The missing documents are reported as gaps, not created.
- The requested file does not claim facts that belong in a document that does
  not exist yet.

## References

- `references/document-system.md` — what belongs in each file, section by
  section, the rules for multiple hosts and nested instruction files, and the
  placement rules that prevent duplication.
- `references/interview-and-evidence.md` — question bank for new repositories
  and evidence checklist for existing ones.
- `references/writing-rules.md` — normative language, examples of weak versus
  strong rules, and common failure modes.
- `references/templates.md` — copyable skeletons for the core and optional
  documents. Replace every placeholder and delete every guidance comment.
