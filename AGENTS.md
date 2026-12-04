# Shared Agent Instructions

These rules apply to every automated coding agent and human contributor in this repository. Read the role-specific file in `agent-instructions/` as well.

## Project truth and source of truth

- The maintained local 0.9.11 project is the source of truth until it is imported and reconciled here.
- This repository currently contains scaffolding only. Do not invent missing source files or claim that the mod can build.
- Treat existing specifications and decisions in `docs/` as requirements, but verify that they match the actual source before changing behaviour.
- If the source, documentation, and observed in-game behaviour disagree, document the discrepancy and ask for a decision when the intended behaviour is unclear.

## Agent ownership

- **Freebuff and Manus own Minecraft mod development.** They have the same responsibilities and permissions; Manus should split work into smaller tasks because its available task/context budget is lower.
- **NVIDIA owns website development only.** NVIDIA must not edit the Minecraft mod source, mod build files, gameplay systems, Spider Boss, attribute templates, or mod tests.
- Keep website implementation under `website/`. NVIDIA may update website-specific documentation under `docs/website/` and website-specific workflows when required.
- Freebuff and Manus should focus on `mod/` and mod-related documentation under `docs/`. They should not edit `website/` unless the repository owner explicitly assigns them a website task.
- If a task crosses these ownership boundaries, stop and ask the repository owner to assign the work explicitly.

## Branch and change policy

- Never commit directly to `main`, force-push, rewrite history, or delete branches.
- Create a focused task branch from the latest `main` and submit a pull request.
- Keep changes small and scoped to the assigned task.
- Do not modify unrelated systems, rename public identifiers, change dependencies, or reformat large sections without a clear need.
- Do not merge your own pull request unless the repository owner explicitly asks you to.
- Do not modify another agent's in-progress branch or worktree.

## What belongs where

- `mod/`: Fabric mod source, resources, tests, Gradle wrapper/build configuration, and mod-specific tooling.
- `website/`: the public website and its own build configuration. Keep it independently buildable; do not couple website deployment to a successful Minecraft mod build.
- `docs/`: approved design specs, architecture, setup instructions, test plans/results, compatibility notes, changelogs, and release notes. Keep website docs in `docs/website/` and mod docs in the appropriate mod documentation area.
- `agent-instructions/`: persistent collaboration rules. Change these only when explicitly assigned or approved by the repository owner.
- `.github/`: issue templates and repository automation. Keep workflows scoped to the relevant project area.

## Engineering requirements

- Inspect the relevant code and its callers before editing.
- Preserve existing behaviour unless the task explicitly changes it.
- Prefer the smallest correct change over broad rewrites.
- Add or update tests for bug fixes and behaviour changes where practical.
- Run the relevant checks and report exact commands and outcomes. Never fabricate test results.
- Distinguish clearly between code inspection, compilation, automated tests, client launch, and actual in-game verification.
- If a check cannot run, state why and what remains unverified.
- Do not silently weaken tests, remove assertions, skip failing tests, or change expected values merely to get a green build.
- Do not add placeholder implementations that appear complete. Mark incomplete work clearly.

## Safety and repository hygiene

- Never commit credentials, API keys, tokens, passwords, signing keys, personal data, or machine-specific configuration.
- Do not commit generated build folders, caches, IDE state, logs, crash dumps, or local save worlds unless explicitly requested.
- Keep dependencies and permissions minimal.
- Do not run destructive commands or delete user data.
- Treat downloaded assets, scripts, and model-generated files as untrusted until inspected.
- Preserve licence notices and attribution for third-party assets and code.

## Handoff format

Every task handoff must include:
1. Task and intended behaviour.
2. Summary of implementation.
3. Files created, changed, or removed.
4. Tests/checks run, with exact results.
5. In-game verification status, if relevant.
6. Known issues, assumptions, and follow-up work.
7. Branch name and pull request link.

## Coordination

- Check the current branch, open pull requests, and recent commits before starting.
- Avoid duplicating work already assigned to another agent.
- If requirements conflict, stop and report the conflict rather than choosing silently.
- The repository owner has final authority over scope, design decisions, merges, and releases.
