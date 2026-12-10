# Example Skills

A private collection of example [agent skills](https://agentskills.io/) for GitHub Copilot and other compatible agents. Each skill lives in `skills/<skill-name>/SKILL.md` and starts with YAML frontmatter containing a `name` and `description`.

## Included examples

- **Code review** (`skills/code-review/SKILL.md`): produce focused, actionable findings from a change set.
- **Test writing** (`skills/test-writing/SKILL.md`): add targeted tests for behavior and edge cases.
- **Documentation updates** (`skills/docs-update/SKILL.md`): keep user-facing docs aligned with code changes.

Use these as starting points: adapt each skill's description and instructions to your project, then commit it under `skills/`.

## Custom agent examples

The `.github/agents/` directory contains repository-level [GitHub Copilot custom agents](https://docs.github.com/en/copilot/reference/custom-agents-configuration):

- **Code reviewer** (`code-reviewer.agent.md`): review changes without modifying files.
- **Test author** (`test-author.agent.md`): add focused tests for requested behavior.
- **Documentation editor** (`docs-editor.agent.md`): update documentation to match implemented behavior.

Select an agent when assigning a task to Copilot, or copy and adapt its profile in another repository's `.github/agents/` directory. Agent profiles define a role and available tools; skills provide reusable instructions that an agent can apply to a task.

## Plugin examples

The `plugins/` directory contains complete [Agent Plugins 1.0](https://agent-plugins.org/) examples:

- **Review toolkit** (`plugins/review-toolkit/`): a portable plugin containing a code-review skill.
- **Testing toolkit** (`plugins/testing-toolkit/`): a portable test-writing skill plus a Copilot-specific custom agent.
- **Basic plugin** (`plugins/basic-plugin/`): a minimal plugin manifest without extensions.

Each plugin has a root `plugin.json` manifest. Plugins that include Copilot-specific content register it under `extensions.com.github.copilot`; skills live in `skills/<skill-name>/SKILL.md`, and Copilot-specific agents live in `com.github.copilot/agents/`.

To try a plugin with GitHub Copilot CLI, install it from the repository root, for example:

```sh
copilot plugin install ./plugins/review-toolkit
```
