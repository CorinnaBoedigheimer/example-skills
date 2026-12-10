# Example Skills

A private collection of example [agent skills](https://agentskills.io/) for GitHub Copilot and other compatible agents. Each skill lives in `skills/<skill-name>/SKILL.md` and starts with YAML frontmatter containing a `name` and `description`.

## Included examples

- **Code review** (`skills/code-review/SKILL.md`): produce focused, actionable findings from a change set.
- **Test writing** (`skills/test-writing/SKILL.md`): add targeted tests for behavior and edge cases.
- **Documentation updates** (`skills/docs-update/SKILL.md`): keep user-facing docs aligned with code changes.

Use these as starting points: adapt each skill's description and instructions to your project, then commit it under `skills/`.

## Plugin examples

The `plugins/` directory contains complete [Agent Plugins 1.0](https://agent-plugins.org/) examples:

- **Review toolkit** (`plugins/review-toolkit/`): a portable plugin containing a code-review skill.
- **Testing toolkit** (`plugins/testing-toolkit/`): a portable test-writing skill plus a Copilot-specific custom agent.

Each plugin has a root `plugin.json` manifest. Skills live in `skills/<skill-name>/SKILL.md`; Copilot-specific agents live in `com.github.copilot/agents/`.

To try a plugin with GitHub Copilot CLI, install it from the repository root, for example:

```sh
copilot plugin install ./plugins/review-toolkit
```
