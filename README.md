# Elysium Unbound

Elysium Unbound is a Minecraft Fabric RPG mod. This repository is the shared working home for the mod, its documentation, and its future website.

## Repository status

The repository is being prepared as the collaboration and staging repository. The existing 0.9.11 source project has not yet been imported. Until that happens, this repository contains project scaffolding and collaboration rules only; it is not a buildable mod release.

## Repository layout

- `mod/` — Minecraft mod source and build files.
- `website/` — public-facing website for the mod.
- `docs/` — design specifications, architecture notes, testing records, and release documentation.
- `agent-instructions/` — role-specific instructions for Freebuff, Manus, and the NVIDIA agent.
- `.github/` — issue templates and automation.
- `AGENTS.md` — shared rules for every coding agent working in this repository.

## Working rules

1. Treat `main` as the stable integration branch.
2. Agents should work on task branches and open pull requests; do not push directly to `main`.
3. Keep mod code, website code, and documentation in their designated areas.
4. Do not claim a feature works based only on compilation. Record automated tests and in-game verification separately.
5. Never overwrite or remove existing project files without inspecting them first.
6. Do not add secrets, credentials, private keys, local machine files, or generated build output.
7. Every change must include a concise summary, files changed, checks run, and known limitations.

## Getting started

The mod source will be imported into `mod/` from the maintained local 0.9.11 project. See `AGENTS.md` and `agent-instructions/` before making changes.
