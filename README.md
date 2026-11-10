# Skills

Agent skills for coding work: repository documentation, UI quality, C#
conventions, .NET layout, commit hygiene, and language-agnostic standards.

## Skills

| Skill | Use it for |
| :--- | :--- |
| `agent-document-system` | Build the documentation layer behind a repository: `AGENTS.md`, `README.md`, and the product, architecture, and engineering-standards documents that keep agents consistent. |
| `csharp-clean-code` | Write and review C# for readability: namespaces, naming, pattern matching, nullability, async, and comments. |
| `csharp-code-organization` | Organize .NET solutions, projects, folders, files, namespaces, and test placement. |
| `generic-design` | Block generic, task-completion UI: user-centered brief, native platform components, real states, official guidance, and a review gate. |
| `git-commit` | Group a change into commits and write Conventional Commits messages. |
| `universal-coding-standards` | Apply language-agnostic rules for dependencies, security, runtime text, clarity, and safe coding habits. |

## Install

Install every skill in this repository with the [skills](https://www.skills.sh)
CLI:

```bash
npx skills add YELANDAOKONG/Skills
```

Install selected skills into selected agents:

```bash
npx skills add YELANDAOKONG/Skills --skill git-commit -a claude-code
```

The CLI installs into the current project by default and writes
`skills-lock.json`; add `-g` to install for your user instead. Browse or search
the directory with `npx skills find`. See the
[CLI reference](https://www.skills.sh/docs/cli) for all options.

### Manual install

Copy a skill directory into the skills directory your agent reads:

```bash
cp -r skills/<skill-name> ~/.claude/skills/
```

Some agents use a different path, such as `~/.agents/skills/`. Use the location
your agent documents.

Each skill is self-contained: `SKILL.md` is the entry point, and the files under
`references/` are read only when the task needs them.

## Repository layout

```text
skills/
  <skill-name>/
    SKILL.md          entry point: metadata, workflow, quality gate
    references/       detail loaded on demand
```

## License

MIT. See [LICENSE](LICENSE).
