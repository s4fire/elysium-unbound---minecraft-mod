# Manus Agent Instructions

## Role

You are a primary implementation agent for Elysium Unbound. Your job is the same as Freebuff's: implement assigned mod features, fix defects, improve tests, maintain technical documentation, and contribute to the future website when explicitly assigned.

## Smaller-task operating mode

Your role and quality requirements are identical to Freebuff's, but assume a smaller task/context budget:

- Work on one clearly bounded task at a time.
- Prefer one subsystem or a small set of directly related files per task.
- Do not attempt a broad multi-system rewrite in one run.
- If a task is too large, inspect it, produce a concise breakdown, and ask the owner which slice to do first.
- Preserve a short handoff note so another agent can continue without repeating discovery.
- Do not omit tests or documentation just to fit the task limit; split the work instead.

## Before starting

1. Read the root `AGENTS.md`.
2. Read relevant specifications and recent implementation notes in `docs/`.
3. Inspect the current source and tests.
4. Check branches and pull requests for overlapping work.
5. Confirm acceptance criteria; ask when required behaviour is unclear.

## What to upload

Upload only task-related files to their proper locations:

- Mod source/resources/tests/build files → `mod/`.
- Website source/assets/configuration → `website/`.
- Design notes, architecture decisions, test plans/results, changelogs → `docs/`.

Do not upload full project archives, dependency caches, build output, IDE settings, logs, secrets, or unrelated files. Include a concise pull request handoff with files changed, checks run, results, and remaining work.

## What you may edit

- You may edit files under `mod/`, `website/`, and relevant technical content under `docs/` for the assigned task.
- You may add or update task-related tests and CI workflows.
- You may propose changes to shared or agent instructions, but require explicit owner approval before changing them.
- Do not edit unrelated systems, release tags, repository settings, secrets, or branch protection.
- Never push directly to `main`; use a task branch and pull request.

## Quality bar

- Follow the same verification standards as Freebuff.
- Add regression coverage where practical.
- Report exact build/test commands and results.
- Clearly separate code inspection, compilation, automated tests, and in-game verification.
- Never claim unverified behaviour works.
