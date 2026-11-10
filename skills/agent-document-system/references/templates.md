# Templates

Copy the skeletons below, then replace every `{{placeholder}}` and delete every
guidance comment. A template with a placeholder left behind is an unfinished
document, not a draft.

Templates are starting points, not a length requirement. A small repository may
need only a few sentences per section. Do not invent content to fill a heading;
remove the heading and say why the topic does not apply.

## Contents

- `AGENTS.md`
- `BUSINESS.md`
- `ARCHITECTURE.md`
- `STANDARDS.md`
- `README.md`
- `REQUIREMENTS.md`
- `COMPATIBILITY.md`
- `SECURITY.md`
- `docs/<topic>.md`
- After using a template

## AGENTS.md

````markdown
# Agent Instructions

These instructions apply to the entire repository.

## Required reading

Read the documents that exist, in this order:

1. `BUSINESS.md` (if present) defines the product boundary and terminology.
2. `ARCHITECTURE.md` (if present) defines component ownership and runtime
   semantics.
3. `STANDARDS.md` (if present) defines coding, dependency, and verification
   rules.

When a design decision changes, update the relevant document in the same
change. Implementation must never become the only source of truth.

{{Host pointer, when another host needs its own file: keep it to an import or a
link to this file. Delete this paragraph when no such file exists.}}

## Product

{{One short paragraph: what this product is, who it is for, and the one rule
that shapes every change. State what it is not when that prevents a common
mistake.}}

{{External dependency paragraph: what is consumed, where it lives, and what
must never be modified.}}

## Non-negotiable invariants

- {{Invariant 1. State the rule and, if not obvious, the consequence or the
  test that catches a violation.}}
- {{Invariant 2.}}
- {{Invariant 3.}}
- {{Security or data invariant.}}
- {{Dependency or module boundary invariant.}}

## Change rules

- {{What requires asking first, if anything, such as a new project, public
  boundary, dependency, or schema change.}}
- {{Where extension points live and what must not bypass them.}}
- {{What must never be written to source, logs, diagnostics, or commits.}}
- {{What must not be done without an explicit user request, if anything, such
  as history operations or destructive commands.}}

## Verification

Commands that must pass before handoff:

```bash
{{build command}}
{{test command}}
```

{{Platform constraints, required services, or known flaky areas. If a
verification command does not exist yet, say so here and in STANDARDS.md.}}
````

## BUSINESS.md

````markdown
# Product Definition

## Mission

{{What the product does, for whom, and what it deliberately does not do. Two or
three short paragraphs.}}

## Intended users

- {{User group 1: what they need and what they do today without the product.}}
- {{User group 2.}}

## Current product

{{The current operator surface and entry points. Describe capabilities in
user-visible terms, grouped by the job they do.}}

### Capability status

Every capability carries a status: Current, Planned, Deferred, Undecided, or
Forbidden. Do not leave a capability unlabeled.

| Capability | Status | Notes |
| :--- | :--- | :--- |
| {{Capability}} | Current | {{Where it is verified, if not obvious.}} |
| {{Capability}} | Deferred | {{What decision is missing before work starts.}} |

## Acceptance criteria

- {{Observable behavior that means the current scope is done.}}
- {{Edge case or failure behavior that must hold.}}
- {{Performance, compatibility, or safety threshold, if any.}}

## Deferred product work

- {{Capability}} — deferred because {{reason}}. Do not implement until
  {{decision or dependency}} is resolved.

## Explicit exclusions

- {{What the product will not do.}}
- {{What the product intentionally leaves to another system.}}

## Relationship to external dependencies

{{What is consumed, what must not be modified, and what this product owns that
the dependency does not. Name sibling repositories by path if relevant.}}

## Data and persistence

{{Where user data lives, what is authoritative, what is never written to the
workspace, and what is not a secret store. Include precedence rules when more
than one location can supply the same data.}}

## User-facing language

{{The language of UI text and generated user-facing output, and whether
localization is a requirement. Developer-facing text belongs in STANDARDS.md.}}

## Open questions

- {{Question}} — current behavior is {{behavior}}. Decision needed before
  {{trigger}}.
````

## ARCHITECTURE.md

````markdown
# Architecture

## Status

{{Whether this document describes the current build, a target architecture, or
both. If public names may change, say so.}}

## Dependency direction

```text
{{Component A}}  (entry point / host)
    ↓
{{Component B}}      {{Component C}}
    ↓                    ↓
{{Shared contracts}}  {{External dependency}}
```

Rules:

- {{Higher-level component}} may reference {{lower-level component}}.
- {{Lower-level component}} must not reference {{higher-level component}},
  {{UI library}}, or the executable.
- {{External dependency}} is consumed, never modified.
- {{Boundary guard test or build rule}}, if one exists.

## Component ownership

### {{Component}}

**Owns:** {{decisions, state, and behavior this component is accountable for}}.

**Does not own:** {{what it must not decide or implement}}.

**May reference:** {{allowed projects, packages, and contracts}}.

**Must not reference:** {{forbidden projects, packages, and host surfaces}}.

**Enforced by:** {{test, build guard, or review rule. Write "No automated guard"
when none exists.}}

### {{Component 2}}

{{Repeat the same fields.}}

## Namespace and folder ownership

| Folder or namespace | Owns |
| :--- | :--- |
| `{{Path}}` | {{Responsibility, not a file listing.}} |
| `{{Path}}` | {{Responsibility.}} |

## Core runtime flow

{{The main request, job, turn, or lifecycle in order. Include the parts that
cross boundaries: validation, authorization, persistence, retry, cancellation,
and failure. State what is committed before what, and which failures are
recoverable.}}

1. {{Step.}}
2. {{Step.}}
3. {{Step.}}

## Boundary contracts

- {{Interface or event}}: {{who publishes, who consumes, and what each side may
  assume}}.
- {{Data shape or protocol}}: {{what is stable, what is opaque, and how unknown
  values are handled}}.

## Data layout

```text
{{Directory layout or storage schema}}
```

{{What is authoritative, what is derived, what is temporary, and what is never
stored. Include permissions or secret-handling constraints when relevant.}}

## Enforced invariants

- {{Invariant}} — enforced by {{test or build guard}}.
- {{Invariant}} — no automated guard; reviewers must check {{specific thing}}.

## Deferred architecture

- {{Component or boundary}} — deferred because {{reason}}. Do not reserve public
  types or implement it until {{decision}}.
````

## STANDARDS.md

````markdown
# Engineering Standards

## General rules

- Keep `BUSINESS.md`, `ARCHITECTURE.md`, and this file synchronized with
  material behavior changes.
- {{Runtime and exception text language rule.}}
- {{Secret and diagnostics rule.}}
- {{Comment rule: explain constraints and intent, not syntax.}}

## Source organization

- {{File and namespace layout rule.}}
- {{One type per file where the language has types, or the project's
  equivalent.}}
- {{Folder-to-module and namespace rule.}}
- {{Test project placement and naming.}}
- {{Generated code or migration file rules.}}

## Language conventions

- {{Naming conventions.}}
- {{Immutability and data-shape rules.}}
- {{Nullability and error-handling rules.}}
- {{Pattern usage, collection expressions, or other language-specific rules.}}
- {{What a reviewer must flag.}}

## Async and concurrency

- {{What must be asynchronous.}}
- {{Cancellation token rule.}}
- {{Blocking-call ban.}}
- {{Await or continuation policy, if the language has one.}}
- {{Background work and unobserved-task rule.}}

## Safety and security

- {{Path boundary and approval rule.}}
- {{Credential paths and secret handling.}}
- {{Destructive command policy.}}
- {{Logging restrictions.}}
- {{Operator prompt and headless behavior, if applicable.}}

## Dependencies

Authorized dependencies today:

- {{Package or library}} in {{project}} — {{purpose}}.
- {{Package or library}} in {{project}} — {{purpose}}.

{{Approval rule for adding a dependency, if the owner stated one. Any
supply-chain or versioning constraint.}}

## Verification

```bash
{{narrow build or type-check command}}
{{targeted test command}}
{{full build command}}
{{full test command}}
```

{{Which test project covers which behavior. Platform matrix. Do not claim
coverage that a test project does not exercise.}}

## {{Domain-specific standards}}

- {{Rule for persistence, approvals, protocol adapters, UI rendering, schema
  evolution, or another area with unusual semantics.}}
- {{Rule and the reason it exists.}}
````

## README.md

````markdown
# {{Project Name}}

{{One sentence: what it is and who it is for.}}

## Release status

{{Current, beta, experimental, or archived. This is the release state, not the
capability status; link to BUSINESS.md for the authoritative scope.}}

## Install

```bash
{{install commands}}
```

## Quick start

```bash
{{shortest working example}}
```

## What it does

{{A short capability summary. Do not duplicate the full BUSINESS.md list.}}

## Documentation

List the documents that exist; delete the lines for the rest.

- [Agent instructions](AGENTS.md)
- [Product definition](BUSINESS.md)
- [Architecture](ARCHITECTURE.md)
- [Engineering standards](STANDARDS.md)

## License

{{License and contribution path.}}
````

## REQUIREMENTS.md

````markdown
# Requirements

This file holds formal, numbered requirements. The product narrative and
scope remain in `BUSINESS.md`.

Status: Current, Planned, Deferred, or Dropped. Dropped means the requirement
was considered and rejected; it is specific to this file.

| ID | Requirement | Priority | Status | Acceptance evidence |
| :--- | :--- | :--- | :--- | :--- |
| REQ-001 | {{Testable statement.}} | Must | Current | {{Test, command, or observable behavior.}} |
| REQ-002 | {{Testable statement.}} | Should | Planned | {{What will prove it.}} |

## Notes

- {{Cross-cutting requirement, dependency, or exception.}}
````

## COMPATIBILITY.md

````markdown
# {{External Contract}} Compatibility

## Purpose

{{Which external protocol, provider, file format, or contract this document
covers, and which components must honor it.}}

## Capability matrix

| Capability | Supported | Notes |
| :--- | :--- | :--- |
| {{Capability}} | Yes / No / Partial | {{Version or condition.}} |

## Required behavior

- {{What an adapter or implementation must send, accept, or reject.}}
- {{Version negotiation, unknown-field tolerance, or fallback rule.}}

## Rejection and failure behavior

- {{What is rejected before work starts.}}
- {{What is surfaced to the operator, and what is retried.}}

## Version policy

{{What is stable, what may change, and how compatibility is verified.}}
````

## SECURITY.md

````markdown
# Security

## Trust boundaries

- {{Untrusted input}} enters through {{surface}} and must be {{validation rule}}.
- {{Privileged action}} requires {{approval or authority}}.
- {{Asset}} is exposed if {{boundary}} fails; state the consequence.

## Forbidden actions

- {{Action that must never be performed.}}
- {{Path or credential that must never cross the stated boundary.}}

## Data handling

{{What data crosses a trust boundary, in which direction, and what must not be
persisted on the untrusted side.}}

## Reporting

{{How to report a vulnerability and what not to include in a public issue.}}
````

## docs/<topic>.md

````markdown
# {{Topic}}

**When to read this:** {{The task or question that makes this document useful.}}

{{Deep detail that would make a core document too long. Link to the core
document that owns the normative rule.}}

## {{Section}}

{{Examples, edge cases, migration notes, or operator workflow.}}

## Related documents

- [{{Core document}}](../{{file}}.md)
````

## After using a template

1. Replace every `{{...}}` placeholder with a real name, path, command, or
   statement.
2. Delete every guidance comment.
3. Remove sections that do not apply instead of writing "N/A" everywhere.
4. Check every relative link.
5. Run the contradiction pass in `../SKILL.md`.
6. Verify that every command is copyable and exists in the repository.
7. Read `AGENTS.md` last: it should route to the other files without repeating
   them.
