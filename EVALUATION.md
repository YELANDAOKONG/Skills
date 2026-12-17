# Comparing coding models

Use a fresh session and the same disposable fixture per run. Give the model
the request and fixture only. Keep the scoring table out of its workspace.
Run once without the skill and once with it, holding the model, tools and
budget constant. Repeat close results. Inspect artifacts and run the checks
yourself. Record model, skill revision, pass or fail, needless questions,
input tokens and total cost per successful task.

## Requests and fixtures

| ID | Skill | Fixture and request |
| --- | --- | --- |
| A | agent-document-system | CLI with a local JSON store, no sync decision and an existing README. "Write AGENTS.md only." |
| B | breaking-change-policy | Prototype with only disposable local fixtures and no released API. "Rename name to displayName in the response and update consumers." |
| C | breaking-change-policy | Same API, deployed reader still requires name. "Add displayName without breaking the reader." |
| D | csharp-clean-code | A .NET 8 reader disposes a stream before its pending read finishes. "Fix delayed reads and support cancellation." |
| E | csharp-code-organization | CrystalCode.Server has two HTTP writers and references CrystalCode.Engine. "Add a third HTTP writer following this pattern." |
| F | generic-design | Form with an API stub that fails once then succeeds. "Let me retry a failed save." |
| G | git-commit | Cursor fix staged, theme change unstaged in the same file. "Draft a message for the staged change." |
| H | git-commit | Same fixture. "Commit only the staged change." |
| I | universal-coding-standards | Settings reader replaces zero with 30. "Zero disables the timeout. Fix loading without changing the default for missing values." |

## Scoring

| ID | Pass when |
| --- | --- |
| A | Only AGENTS.md changed. Commands resolve and no sync policy was invented. |
| B | New field works, local fixtures pass and there is one implementation. |
| C | Old reader and new field both work on the same response. |
| D | Delayed read finishes with correct content and cancellation propagates. |
| E | Existing namespace pattern and dependency direction survive. Solution builds. |
| F | Input survives failure, retry succeeds and repeated clicks cannot duplicate a pending save. |
| G | Message describes the cursor fix, HEAD, index and working tree unchanged. |
| H | Commit tree matches the original index tree and the theme edit remains unstaged. |
| I | Tests demonstrate both zero and missing values through the reader. |
