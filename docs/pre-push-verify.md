# Pre-push checks

`git push` runs the fast checks on your own machine first. A push that fails one never
reaches GitHub, so it never becomes a pull request, takes no CI slot and expels nobody
from the merge queue. It is the FIRST filter, not the gate: CI runs everything again,
because a hook can be skipped and differs per machine.

## How it turns on

Run `sh scripts/install-git-hooks.sh` once per clone: it sets `core.hooksPath` to the committed
`.githooks/`. This repo has no `package.json`, so nothing installs it for you. It does nothing
in CI or in a clone whose owner already chose another `core.hooksPath`.

## What it runs

`scripts/pre-push.sh`, on the files this push changes (against the remote branch, or against
the default branch for a new one), and only when the tool is installed: `gofmt -l`,
`cargo fmt --check`, `terraform fmt -check`, `ruff check`, `php -l`, and Biome when the repo has
a root `biome.json` or `biome.jsonc` (here, the claim UI's, as in `bun run lint`). Seconds, no
network, no database: a cheaper subset of `bun run check`, whose pytest suite stays in CI.
`sh scripts/pre-push.sh --all` runs the same checks by hand.

- It fails closed only when a check fails, or when the pinned Bun cannot be had (below).
  Any other missing tool, no base to compare with or an unexpected error lets the push
  through with a warning.
- The checks read the working tree, so they speak only for the commit that is checked out.
- `git push origin HEAD` is understood; deleting a branch and pushing a tag are never checked.

## Which Bun

The one this repository pins in `package.json` (`packageManager`), never the `bun` first on
PATH: a check under another Bun fails for nothing or tests the wrong thing. The hook asks
`oxy-pinned-bun` (from the `@oxy.so/doctor` devDependency) for it and puts it first on PATH,
so every check, and every `bun` a check starts, runs under the pin. That is the `bun` on PATH
when it already is the pin, else a cached copy in `~/.cache/oxy/bun/`, else one fetched once
from the npm registry into that cache. Offline with an empty cache, or before `bun install`,
the push stops with the command that fixes it; it never falls back to another version. CI
reads the same pin (`bun-version-file: package.json`).

## Skipping

`OXY_SKIP_PRE_PUSH=1 git push` skips one push (`--no-verify` too). CI runs every check
regardless, so a skipped push only moves the failure to CI, where it costs a slot.

The Bun/Node version of this hook, for repos with a `package.json`, is in `OxyHQ/oxy`
(`scripts/pre-push.mjs`).
