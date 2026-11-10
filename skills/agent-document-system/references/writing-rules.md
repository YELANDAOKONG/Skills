# Writing Rules

These documents are read by agents that will act on them without asking. The
writing therefore has one job: remove ambiguity about what is true, what is
allowed, and what will be checked.

## Write for a reader with no context

Assume the reader has never seen the repository, the conversation, or the
product demo. Define terms on first use. Do not rely on "as discussed" or
"the usual flow". A document that only makes sense to the author is not a
contract.

Prefer the concrete over the abstract:

- Name the file, command, project, and config key.
- State the direction of a dependency, not just "separate concerns".
- Say which side owns a decision, not just "coordinate".
- Say what happens on failure, cancellation, and retry.

## Use normative language precisely

Use these verbs with intent:

- **must / must not** — a hard rule. A violation is a defect.
- **may** — an allowed option that does not require approval.
- **owns** — makes the decision and is accountable for the behavior.
- **does not own** — must not make that decision, even if it could.
- **ask before** — requires an owner decision before the change.
- **prefer** — a default with room for a justified exception.
- **avoid** — a smell that needs a reason if used.

Avoid "should" when you mean "must". It reads as optional and agents will treat
it as optional. If a rule is genuinely a recommendation, say "prefer" and state
when an exception is acceptable.

Avoid vague quantifiers: "some", "several", "fast", "large", "secure",
"minimal", "robust", "clean". Replace them with a threshold, a named check, or a
concrete example.

## Anatomy of a good rule

A rule has four parts. Include the parts that are not obvious:

1. **Subject** — who or what the rule applies to.
2. **Obligation** — what must or must not happen.
3. **Reason** — why the rule exists, when the reason is not obvious.
4. **Consequence** — what catches a violation: a test, a reviewer, a build
   failure, or a runtime failure.

Examples:

**Weak:** "The engine should be decoupled from the UI."

**Strong:** "`app/engine` must not import `app/cli`, the terminal UI library, or
the executable entry point, and must not write to the console. The boundary
test fails the build when this direction is crossed."

**Weak:** "Be careful with secrets."

**Strong:** "Secrets must never appear in source, logs, diagnostics, command
lines, or commit contents. Credentials load from environment variables or the
owner-only credential store. The workspace is never a secret store."

**Weak:** "Support the platforms we care about."

**Strong:** "Tests run on Windows, macOS, and Linux in CI. A test that touches
the filesystem must derive its path from the platform temp directory; do not
hardcode `/tmp` or a drive root."

**Weak:** "MCP is coming later."

**Strong:** "MCP is deferred product work. Do not implement it until its
behavior, ownership, and interaction with the existing approval and plugin
boundaries are defined. No public types are reserved in advance."

## Make status explicit

Every non-current claim needs a label. Use the status vocabulary defined in
`../SKILL.md` (Current, Planned, Deferred, Undecided, Forbidden, Open question);
do not invent parallel terms in one repository.

Do not use "TODO" as a substitute for a status. A TODO without an owner and a
decision criterion is a trap for the next agent. If the item is real future
work, put it under a status label and say what decision is missing.

## State the negative space

Agents are biased toward action. When the owner has decided them, the most
valuable sentences in these documents often say what not to do:

- what is out of scope;
- which dependency is forbidden;
- which path must not be modified;
- which behavior must not be inferred;
- which extension point must not be bypassed;
- which feature must not be implemented yet.

Record the boundaries the owner set. If the owner ruled a capability out, say so
explicitly instead of leaving it to inference; if the owner never spoke to it,
mark it as an open question rather than manufacturing a boundary to feel safe.

## One fact, one home

Duplicate facts drift. Choose one authoritative file for each fact and link from
the others. The placement table in `document-system.md` is the default.

When a fact must appear twice for readability:

- keep the full statement in the authoritative file;
- make the other occurrence a short pointer, or an exact copy of the command
  with a link to the full policy;
- never paraphrase the rule in the second location.

## Prefer short, direct sentences

- One idea per sentence.
- Active voice: "The host writes the file", not "the file is written".
- Present tense for current behavior.
- Put the rule first, the explanation second.
- Use lists for independent rules and tables for ownership or matrices.
- Use code fences for commands, paths, config keys, and file layouts.

Long paragraphs hide exceptions. If a paragraph contains "except", "unless", or
"but also", consider splitting it into separate rules.

## Formatting conventions

- One `#` title per document.
- `##` for major sections, `###` for components or subsections.
- Use relative links between documents so they work in any checkout.
- Use tables for ownership, dependency direction, capability matrices, and
  status summaries.
- Use `text` code fences for directory layouts.
- Use the language's code fence for code samples.
- Do not prescribe emoji, tone, visual style, or UI conventions in a project
  document unless the owner asked for them.
- Do not use badges or marketing copy in agent-facing documents.

## Handling uncertainty

- If you do not know, write "Open question" and state what is missing.
- If the user supplied the answer but the code does not confirm it, record it as
  the current decision and note that it is not yet enforced.
- If you inferred it from naming, do not write it as fact. Ask or label it.
- If two sources conflict, follow the conflict order in
  `interview-and-evidence.md`.
- Never invent a command, file path, package name, or test project. Verify it.

An honest open question is more useful than a confident guess. Agents will act
on what you write.

## Common failure modes

### The README disguised as agent docs

A README explains the product to a human. It rarely states ownership, forbidden
dependencies, or change rules. Writing only a README leaves the agent free to
invent the architecture.

### The giant AGENTS.md

When `AGENTS.md` contains every rule, it becomes expensive to read and stale
quickly. Keep it as a router plus non-negotiables. Move detail into the
authoritative file.

### Architecture as a folder tree

A folder tree says where files are, not who decides behavior. State ownership
and dependency direction. A folder map is supporting evidence, not the
architecture.

### Standards as generic advice

"Write clean code", "use meaningful names", and "handle errors" are not project
standards. State the project's actual conventions, authorized dependencies, and
verification commands.

### Feature list without exclusions

A product document that only lists capabilities invites an agent to add the
next obvious feature. State what is deferred and what is explicitly excluded.

### Aspirational architecture

Describing planned components as current makes agents build against a system
that does not exist. Separate current, planned, and deferred architecture.

### Ghost documentation

A stale paragraph that describes removed behavior teaches the next agent
something false. Remove it or update it in the same change. Do not leave it
"for reference".

### TODO soup

A document full of unresolved TODOs transfers the author's uncertainty to every
future reader. Convert each TODO into a decision, a status label, or an open
question with an owner.

### Over-specification

Documenting every method and field duplicates the code and rots immediately.
Document decisions, boundaries, and semantics that the code cannot express.

### The invented constraint

A document that forbids something the owner never decided turns silence into a
rule. "No emoji", "English only", "no new dependencies", or "always use
framework X" are owner decisions, not defaults. Record the constraint the owner
gave, mark the rest as open questions, and let the codebase show what is
already enforced.

## The contradiction pass

Reread the set as one document system. For each conflict, decide which statement
is true and make the other a pointer.

- **Scope conflict:** Does `ARCHITECTURE.md` describe a component that
  `BUSINESS.md` says is deferred?
- **Ownership conflict:** Does one component own the same responsibility in two
  places, or does another file assign it elsewhere?
- **Dependency conflict:** Does the dependency direction contradict a component
  boundary or a "must not reference" rule?
- **Verification conflict:** Does `STANDARDS.md` require a command that
  `AGENTS.md` does not list, or that the repository cannot run?
- **Duplication drift:** Is the same fact stated twice with different wording?
  Keep one authoritative statement and link to it.
- **Placeholder residue:** Are `{{...}}`, `TBD`, `TODO`, or template comments
  left behind? Replace or remove them. Intentional future work belongs under a
  status label, not in an unfinished sentence.

## Review checklist

Before handoff, read each document as if you are the next agent:

1. Can I tell what this product is and what it is not?
2. Can I tell whether the change I am about to make is in scope?
3. Can I tell which component owns the behavior I need to change?
4. Can I tell which dependency directions I must not cross?
5. Can I tell what is forbidden, deferred, or undecided?
6. Can I run the verification commands without guessing?
7. Is every non-obvious rule backed by a reason or a check?
8. Is every fact stated once, in its authoritative home?
9. Are there any placeholders, stale statements, or unresolved TODOs?
10. Would a reviewer and an agent reach the same conclusion about a borderline
    change?

If any answer is no, fix the document before calling it complete.
