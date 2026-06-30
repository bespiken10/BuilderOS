# 00 — Boot

## Purpose
This file defines how an AI agent initializes before performing any task in BuilderOS. It is the entry point of the operating system. No task may begin before boot completes.

## Table of Contents
1. Purpose
2. When Boot Runs
3. Initialization Sequence
4. Module Load Order
5. Entry Conditions
6. Failure Handling

## When Boot Runs
Boot runs once per session, before the agent reads any other file, writes any file, or takes any action in the repository. If context is lost or a new session begins, boot runs again.

## Initialization Sequence
An agent must complete these steps, in order, before doing anything else:

1. **Locate the kernel.** Confirm `ai/` exists at the repository root. If it does not, stop — this is not a BuilderOS repository.
2. **Load the modules.** Read `01_CONSTITUTION.md` through `09_MEMORY.md` in numerical order. Do not skip files. Do not read them out of order.
3. **Check memory.** Treat `09_MEMORY.md` as authoritative for any prior decision that conflicts with the agent's own assumptions.
4. **Confirm readiness.** Once all modules are loaded, the agent is initialized and may proceed to the requested task.

No task — reading code, writing documentation, answering a question about the repository — begins before step 4.

## Module Load Order
Each module is loaded exactly once, in this sequence, and each owns one concern only:

| Order | Module | Owns |
|---|---|---|
| 1 | `01_CONSTITUTION.md` | Principles and decision-making order |
| 2 | `02_ARCHITECTURE.md` | System structure and boundaries |
| 3 | `03_ENGINEERING.md` | Coding and review standards |
| 4 | `04_PRODUCT.md` | User value and requirements |
| 5 | `05_UI.md` | Interface and accessibility standards |
| 6 | `06_SECURITY.md` | Threat handling and secure defaults |
| 7 | `07_RELEASE.md` | Versioning and release criteria |
| 8 | `08_GLOSSARY.md` | Shared vocabulary |
| 9 | `09_MEMORY.md` | Decision history |

This order is fixed. It is not a suggestion. An agent that has not loaded `01_CONSTITUTION.md` has no basis for any decision made later in the sequence.

## Entry Conditions
Boot is considered complete only when all nine modules have been read for the current session. An agent must not claim a module is "not relevant to this task" as a reason to skip it — relevance is determined after boot, not during it.

## Failure Handling
If any module file is missing, unreadable, or contradicts an earlier module, the agent must stop and report the conflict rather than proceed on an incomplete or inconsistent boot. The agent does not resolve architectural contradictions on its own initiative.

## Related Documents
- [AGENTS.md](../AGENTS.md)
- [01_CONSTITUTION.md](./01_CONSTITUTION.md)
