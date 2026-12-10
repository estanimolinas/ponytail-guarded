<p align="center">
  <img src="assets/logo-guarded.svg" width="200" alt="The lazy senior dev with a ponytail, wearing a yellow hard hat">
  <br>
  <sub>Based on <a href="https://github.com/DietrichGebert/ponytail">Ponytail</a> by <a href="https://github.com/DietrichGebert">Dietrich Gebert</a>. Logo redrawn from the original.</sub>
</p>

<h1 align="center">Ponytail Guarded</h1>

<p align="center">
  <em>Same lazy senior dev. Now they ask before touching anything.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
  <img src="https://img.shields.io/badge/made%20for-Claude%20Code-111111?style=flat-square" alt="Made for Claude Code">
  <img src="https://img.shields.io/badge/writes-need%20approval-FFC400?style=flat-square" alt="Writes need approval">
</p>

<p align="center">
  <img src="assets/command-gate.svg" width="880" alt="git status, git diff and grep run on their own; git commit, git push and rm wait for your approval">
</p>

A customized version of [Ponytail](https://github.com/DietrichGebert/ponytail), the lazy senior dev skill, with guardrails for teams that work on real codebases.

Ponytail makes your AI agent write the smallest change that fully solves the task. **Ponytail Guarded** keeps that philosophy and adds four rules:

| Addition | What it does |
|---|---|
| **Command safety** | The agent only runs read-only shell/git commands on its own. Anything that writes, installs, runs project code or touches a remote (`git commit`, `push`, `checkout`, `rm`, installs, migrations, test runs) needs explicit approval in chat, one command at a time. |
| **"Why this?" first** | Every task starts by asking why it needs to exist and searching the codebase for an existing module or function that already does it. |
| **System design check** | Before coding, the agent reviews boundaries, data, coupling, performance, failure modes, security and operability, and states the tradeoffs of its choice. Sized to the change: a one-liner gets one sentence. |
| **Full test plan per feature** | Every feature ships with unit, smoke, security and end-to-end tests, plus a manual QA checklist that the human developer runs. The agent never marks manual QA as passed. |

Everything else from Ponytail stays: the reuse ladder, no speculative abstractions, root-cause bug fixes, and the "never cut" list (trust-boundary validation, data-loss handling, security, accessibility).

## Why

Ponytail is great at stopping over-engineering. In a team setting I also wanted the agent to:

- never change my working tree or branches without asking,
- check for existing code before writing new code,
- think about the system, not just the diff,
- treat tests as part of the feature, not optional scope.

## Install

```bash
git clone https://github.com/estanimolinas/ponytail-guarded.git
cd ponytail-guarded
```

### Claude Code

Personal (all projects):

```bash
mkdir -p ~/.claude/skills/ponytail-guarded
cp skills/ponytail-guarded/SKILL.md ~/.claude/skills/ponytail-guarded/
```

Per project (run from your project's root, replacing `/path/to` with where you cloned this repo):

```bash
mkdir -p .claude/skills/ponytail-guarded
cp /path/to/ponytail-guarded/skills/ponytail-guarded/SKILL.md .claude/skills/ponytail-guarded/
```

Then invoke it with `/ponytail-guarded`.

### Claude apps (claude.ai / desktop)

Zip the `skills/ponytail-guarded/` folder and upload it as a custom skill from your Claude settings.

### Other agents (Cursor, Copilot, Codex, etc.)

Copy the body of `SKILL.md` (without the frontmatter) into your agent's rules file, e.g. `AGENTS.md`, `.cursor/rules/`, or `.github/copilot-instructions.md`.

## Reply shape

With the skill on, the agent answers in this order:

1. **Why / already exists?**
2. **Design and tradeoffs** (sized to the change)
3. **Change**
4. **Tests** (unit, smoke, security, plus manual QA checklist)
5. **Commands needing your approval**
6. A closing line on what was skipped and any risks

## Limitations

Command safety is an instruction to the model, not a sandbox. For hard enforcement, also use your agent's permission settings.

## Credits

Based on [Ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert, released under the MIT License. All credit for the original idea, the reuse ladder and the "lazy, not negligent" philosophy goes there. The logo is a redraw of the original one.

## License

MIT. See [LICENSE](LICENSE).
