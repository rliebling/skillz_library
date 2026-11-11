---
name: source-control
description: >-
  Choose and use the repo's source control tool. If the repo has a .jj/
  directory, use jj (jujutsu) and never use git directly. Use when inspecting
  history, diffs, or status, or when committing, bookmarking, pushing, or
  otherwise touching source control, including any git or jj command.
---

# Source control

If the repo has a `.jj/` directory, then use jj (jujutsu) and never use git directly.

Walk from the working directory up to the filesystem root. A `.jj` directory at any level means the repo is a Jujutsu repo, even when `.git` is also present (colocated repos). Do not run `git`, `git status`, `git log`, `git show`, `git diff`, or any other `git` subcommand there. `jj git fetch` and `jj git push` are jj commands; raw `git` is not.

If there is no `.jj` directory, use git.

## Read history without a shell pipeline

Do not assemble `jj` with `&&`, `;`, `echo`, or `| head`. Those combinations are what get held for approval. Run one of these, with no extra shell syntax:

```bash
~/.agents/skills/source-control/scripts/jj-read log [N]
~/.agents/skills/source-control/scripts/jj-read show REV [-- paths]
~/.agents/skills/source-control/scripts/jj-read diff REV [-- paths]
~/.agents/skills/source-control/scripts/jj-read stat REV [-- paths]
```

`jj-read` is read-only: it passes `--ignore-working-copy`, turns off the pager, and truncates output itself (`JJ_READ_MAX`, default 20000 bytes). It refuses to run outside a `.jj` repo.

This is a script, not a jj alias. An alias cannot cap output or replace the `echo` / `head` glue, and the agent must not edit `~/.config/jj/config.toml` to add one. Existing aliases such as `log-5` are for the user; do not depend on them.

## Working copy

These stay single `jj` commands, also with no pipes or `echo` banners:

- `jj status`
- `jj diff` and `jj diff --stat` for the working copy
- `jj commit -m "..." path...` when the user asked to commit
- `jj describe`, `jj new`, `jj bookmark`, `jj git fetch`, `jj git push` when the user asked for that operation

`jj status` and a working-copy `jj diff` snapshot the working copy. History inspection does not; use `jj-read` for that.

Do not commit, push, or rewrite history unless the user asked.
