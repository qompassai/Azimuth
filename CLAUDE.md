# CLAUDE.md — Qompass/Azimuth

Read `AGENTS.md` in this repo first — it is the primary instruction file.
This file only adds Claude Code notes specific to this repository.

## What this repo is

Azimuth is billed in its README as "Your AI navigator" and is listed under
the South (AI Deployment) group on the Qompass AI org page. As checked out,
the repo is thin: apart from org metadata (`CITATION.cff`, `.zenodo.json`,
`LICENSE`) the only content subtree is `discord/`. The README carries a Go
badge, but there is no Go module, build file, or source tree at the root —
do not assume a buildable Go project lives here yet.

## Claude Code notes

- If a task expects Azimuth source code, confirm what is actually present
  (start with `discord/`) before planning build or test steps; the README's
  quick start points at the dotfiles repo, not at anything in this tree.
- `.ai/memory/current.md` records this as a hygiene-programme mirror repo:
  not actively developed, synced periodically. Do not push code changes
  without the Owner's explicit direction.
- Licence is Apache-2.0 (SPDX); keep `LICENSE` byte-identical to the
  canonical text except the filled copyright line.
