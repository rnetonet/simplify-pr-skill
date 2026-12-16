# Simplify PR

An Agent Skill that cleans up a branch's changes before you open a pull request. The [skill](skills/simplify-pr/SKILL.md) looks only at the branch's diff and removes duplication, unused code, comments that restate the code, and needlessly complex constructs, without changing behavior. It then runs the project's formatter, linter, type checker and tests, and reports what it changed and what it only suggests.

It works with any language. [Language notes](skills/simplify-pr/references/stacks.md) cover the config files, check commands, hidden usages and idioms for Python, TypeScript/JavaScript, Go, Java/Kotlin, PHP/Laravel, Ruby/Rails, Rust, C#/.NET, SQL, shell and infrastructure files.

It builds on the [code-health](https://github.com/rnetonet/code-health-skill) skill and, if installed, uses it as the quality bar. The approach is inspired by Taylor Otwell's [laravel-simplifier](https://github.com/laravel/claude-code) agent.

## Install globally for Codex and Claude Code

```sh
npx skills add rnetonet/simplify-pr-skill --skill simplify-pr --agent codex claude-code --global
npx skills add rnetonet/code-health-skill --skill code-health --agent codex claude-code --global
npx skills list --global --agent codex claude-code
```

The second command is optional but recommended. From a local checkout, run the first command from the repository root with `.` in place of `rnetonet/simplify-pr-skill`.

CLI installs from a public GitHub repository can list the skill automatically on skills.sh through anonymous installation telemetry. [skills.sh FAQ](https://www.skills.sh/docs/faq)

## Usage

In your feature branch, before opening the PR:

> /simplify-pr

Or name the base branch:

> Use `simplify-pr` against `main`.

The skill doesn't commit or push. Review its changes and report, then commit as usual.
