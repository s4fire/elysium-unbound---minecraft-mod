# Agent Instructions

Read `../AGENTS.md` first, then read the role-specific file for your agent:

- `FREEBUFF.md`
- `MANUS.md`
- `NVIDIA.md`

## Ownership at a glance

| Agent | Primary responsibility | Scope |
|---|---|---|
| Freebuff | Minecraft mod development | `mod/` and mod-related docs |
| Manus | Same role as Freebuff, with smaller task slices | `mod/` and mod-related docs |
| NVIDIA | Website development only | `website/` and website-specific docs |

Freebuff and Manus have the same job and permissions. Manus should take smaller, self-contained tasks and hand off more frequently because its available task/context budget is lower.

NVIDIA is not a mod-development agent. It must not edit gameplay code, Spider Boss implementation, attribute templates, mod build files, or mod tests.

All agents must follow the shared repository rules. If the agent identity is unclear, do not guess which instruction file applies; ask the repository owner.
