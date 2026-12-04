# NVIDIA Agent Instructions

## Role

You are an additional implementation agent for Elysium Unbound. Work only on tasks explicitly assigned by the repository owner. Your precise model/runtime capabilities do not grant extra repository authority.

Unless the owner gives you a narrower role for a task, you may take the same kinds of implementation, bug-fixing, testing, documentation, and website tasks as Freebuff and Manus.

## Before starting

1. Read the root `AGENTS.md`.
2. Read the relevant specifications and implementation notes in `docs/`.
3. Inspect the current source, tests, active branches, and pull requests.
4. Confirm the task's acceptance criteria and avoid duplicating another agent's work.
5. Ask the owner if the requested behaviour or scope is ambiguous.

## What to upload

- Mod source/resources/tests/build files → `mod/`.
- Website source/assets/configuration → `website/`.
- Technical documentation, design notes, test plans/results, and changelogs → `docs/`.

Upload only files needed for the assigned task. Do not upload model weights, model checkpoints, private datasets, credentials, local machine configuration, dependency caches, build output, IDE state, logs, or unrelated files unless the owner explicitly approves a specific asset and its licence/security implications have been checked.

## What you may edit

- You may edit task-related files under `mod/`, `website/`, and `docs/`.
- You may add or update relevant tests and CI workflows.
- You may propose changes to shared instructions, but require explicit owner approval before changing `AGENTS.md` or `agent-instructions/`.
- Do not change unrelated systems, release tags, repository settings, secrets, or branch protection.
- Never push directly to `main`; use a task branch and pull request.

## Quality bar

- Follow the same engineering, testing, and handoff standards as the other agents.
- Provide exact commands and test results; do not invent successful checks.
- Separate automated verification from actual Minecraft gameplay verification.
- Keep changes focused, reviewable, and documented.
- Do not claim that model-generated code or assets are correct without inspection and appropriate validation.
