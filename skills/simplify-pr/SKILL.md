---
name: simplify-pr
description: "Clean up a branch's changes before opening a PR: remove duplication, dead code, noise comments and needless complexity in the diff, preserving behavior. Use for 'clean my PR', 'simplify before submitting'."
---

# Simplify PR

Simplify and refine the code changed on the current branch so the PR is smaller, clearer and easier to review, **without changing what the code does**. Prefer readable, explicit code over compact or clever code. These rules apply to any language; the project's own conventions decide how they are expressed.

This skill builds on the `code-health` skill (rnetonet/code-health-skill). If it is installed, read its `SKILL.md` and its references (`readability.md`, `design-and-maintenance.md`, `code-review.md`) before starting, and apply them as the quality bar for every change below.

For language- and framework-specific details (tool commands, where usages hide, comment and doc conventions, idiomatic simplifications), read [references/stacks.md](references/stacks.md) for each language present in the diff. If a language isn't listed there, apply the same questions using that ecosystem's standard tools and idioms.

## 1. Find the scope

1. Determine the base branch: use the one the user names; otherwise the PR/MR target if known; otherwise the repository's default integration branch (check for `staging`, `develop`, `main`, `master`, in that order, or `git symbolic-ref refs/remotes/origin/HEAD`).
2. Get the changes: `git fetch` if a remote exists, then `git diff --merge-base <base>...HEAD` plus uncommitted changes (`git diff HEAD`). List the touched files with `git diff --name-only`.
3. Only refine lines added or modified in this branch. Read surrounding code, call sites and tests to understand behavior and conventions, but do not clean up untouched code unless the user asks for a broader scope. If a nearby pre-existing problem is worth fixing, list it as a suggestion instead of changing it.
4. Identify the languages and frameworks in the diff, then read the project's conventions: `CLAUDE.md`/`AGENTS.md`/`CONTRIBUTING.md`, build and tool config (see `references/stacks.md`), `.editorconfig`, CI pipeline files (they show which checks actually run), and the style of neighboring files. Project conventions win over generic advice.

## 2. What to clean (in the diff)

**Duplication**
- Repeated blocks within the diff: extract a well-named function only when the copies share the same reason to change. Two similar lines are not a reason to abstract.
- New code that reimplements something the repo already has (a helper, util, model method, constant, validator, standard-library or dependency function): search the codebase for it and reuse the existing one.
- Duplicated literals and magic values: name them once, near where they are used, or reuse an existing constant.

**Unused code**
- Unused imports, variables, parameters, functions, types, branches and feature flags introduced by this branch.
- Leftovers from development: debug prints and logging, commented-out code, temporary files, TODOs the branch already resolved, test-only hooks in production code.
- Code added and then superseded within the same branch.
- Before deleting a symbol, search the whole repository: tests, templates, configs, scripts, string-based references (reflection, dynamic imports, routes, serialization names), and framework registrations or conventions (see `references/stacks.md`). Never remove public API that existed before the branch; if something public looks unused, report it instead.

**Comments**
- Remove comments that restate the code, narrate the change ("now we also…", "fixed bug"), or are stale.
- When a comment is needed to make a block legible, first try a better name, a descriptive local variable or a small named function.
- Keep comments that carry context the code cannot: rationale, surprising constraints, workarounds with links to issues.
- Keep documentation comments for public APIs and follow the project's existing doc format and language rather than rewriting them into another style. Keep annotations that tools read (lint suppressions, type ignores, build tags, pragmas) unless the reason for them is gone.

**Overly complex constructs**
- Deep nesting: use guard clauses for exceptional cases; keep the main path flat.
- Nested conditional expressions and dense one-liners: replace with `if`/`else`, the language's `match`/`switch`, or named intermediate values.
- Long compound booleans: name their parts.
- Functions mixing abstraction levels or doing several things: extract meaningful, named phases.
- Speculative abstractions added by the branch (interfaces with one implementation, factories, config options, generic layers nobody needs yet): inline them.
- Needless indirection, wrappers that only forward, defensive checks for impossible states, error handling that swallows or hides failures.
- Loops that are clearer as idiomatic collection operations, and vice versa when order, side effects or early exit matter.
- Unclear or misleading names introduced by the branch (respect existing public names).
- Code that fights the language: hand-rolled versions of standard features or idioms the codebase already uses.

## 3. Guardrails

- Preserve behavior exactly: outputs, side effects and their order, error types and messages that callers depend on, defaults, evaluation and short-circuit order, concurrency and resource cleanup, public signatures.
- Do not reformat untouched code or make style-only churn that inflates the diff.
- Do not over-simplify: fewer lines is not the goal; don't merge unrelated concerns or remove abstractions that genuinely help.
- Make the smallest change that fixes each problem. If a fix would be large or risky, report it instead of applying it.
- Don't change dependencies, migrations, generated files, lockfiles or vendored code.

## 4. Verify

1. Run the project's formatter, linter and type checker or compiler on the touched files, preferring the commands the project defines (Makefile, `package.json` scripts, task runners, CI config) over generic ones. `references/stacks.md` lists common defaults.
2. Run the relevant tests (the ones touching changed modules; the full suite if it's fast). If a cleanup breaks something, revert that cleanup rather than "fixing" the test.
3. If a check can't run (missing tool, needs services), say so in the report instead of skipping silently.
4. Re-read the final diff against the base as a reviewer would: is it smaller or clearer than before, and is every remaining change needed for the PR's purpose?

## 5. Report

Finish with a short summary, grouped as:
- **Applied**: each change with `file:line` and one line on why (duplication, unused, comment, complexity).
- **Suggested, not applied**: risky changes, public API that looks unused, issues in pre-existing code.
- **Checks**: which commands ran and their result, and any that couldn't run.

Do not commit, push or open the PR unless the user asks.
