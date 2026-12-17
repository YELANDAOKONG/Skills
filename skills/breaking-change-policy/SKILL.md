---
name: breaking-change-policy
description: Decide when to make a direct breaking change and when to preserve an existing compatibility baseline before implementing a feature, fix, or refactor. Use for changes to APIs, schemas, stored data, configuration, CLI interfaces, or other consumer-facing behavior, especially when considering version splits, compatibility layers, or migrations.
---

# Breaking Change Policy

Use one design by default when the affected surface has no compatibility baseline. Preserve established contracts by default. Follow the user's instructions and applicable project policy in either case.

## Choose a path

| Evidence | Next action |
| --- | --- |
| Explicit policy or authorization covers this exact change | Apply it and verify affected consumers. |
| Only local callers and disposable fixtures, no commitments | Update them together in place. |
| Existing clients, retained data or published behavior | Preserve the contract unless a break is authorized. |
| Unknown consumers | Check exports, release notes, readers and integration fixtures. A local search cannot rule out external users. |

Verify the observable result. For a preserved contract run an old request or
saved fixture against the new implementation. For an authorized replacement
check the new behavior and search for stale callers. Include defaults and errors.

## Check the affected contract

Before changing the design, check the user's instructions and the applicable project documentation for compatibility, versioning, and migration rules. Follow clear instructions and do not ask for permission already granted. If applicable instructions conflict and the intended outcome is unclear, ask about the specific conflict.

Look for evidence that the affected contract is in use or promised. Relevant evidence includes released interfaces, deployed clients, downstream integrations, saved data, and published guarantees. Check behavior as well as signatures and formats. A change to defaults, validation, or error handling can break a caller without changing the interface. An early version number or a small codebase does not establish that a contract is disposable.

## Change the design directly when there is no baseline

When the requested work calls for a change to an interface with no established consumers, retained data, or compatibility commitments, change it in place. Make the required breaking change to the provisional interface and update internal callers, tests, and fixtures together. This is a routine implementation decision when the baseline is clearly absent. Introduce versioning, compatibility shims, or migrations only when the user or project policy calls for them.

Premature compatibility turns a provisional design into a maintenance obligation. Parallel API versions and shims keep old behavior alive, add code paths and regression tests, and create future deprecation work. Migration code adds upgrade paths that must be maintained and verified. With no consumers or data to carry forward, those costs become technical debt before the project has a compatibility need.

## Protect established contracts

When the requested feature fits within an established contract, implement it within that contract. Require authorization from the user or applicable project policy before breaking the contract or introducing a version split, compatibility layer, or migration. Stay within the authorized scope and use the project's existing transition mechanism when the task calls for one.

In a large or widely deployed project, check the affected downstream consumers, stored data, and mixed-version deployments where applicable. A change that is easy to make in one repository can still break an independently deployed caller or invalidate data that must be retained.

If a proposed change may break an existing contract and permission remains unclear after checking the available evidence, ask before implementing that part. Name the affected contract and the concrete impact. For example, “Does this project allow a breaking change to the existing API? Clients that read `name` would need to switch to `displayName`.” Continue with any independent work that does not depend on the answer.

## Examples

- An unreleased prototype has only local fixtures and no compatibility commitment. Replace the old response shape on the existing route and update its callers and fixtures in the same change. Keep a single implementation.
- A deployed `/v1` API has existing clients. If a feature requires removing a response field and the project has no rule covering the removal, ask before removing it or introducing `/v2` to carry the change.
- The user requests a field rename and project policy explicitly permits breaking changes to the unreleased interface. Apply the rename directly. Ask about any separate migration only if existing data requires one and its handling remains unclear.
