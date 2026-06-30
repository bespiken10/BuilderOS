# 02 — Architecture

## Purpose
This file defines the architectural model of BuilderOS: how the operating system is organized, what each module is responsible for, and how modules depend on one another. It describes structure, not behavior — what a module owns belongs here; how a module acts belongs to that module.

## Table of Contents
1. Purpose
2. Architectural Layers
3. Module Responsibility and Boundary
4. Dependency Rules
5. Why Boot Order Matters
6. Kernel vs. Supporting Assets
7. Architectural Properties

## Architectural Layers
BuilderOS has three layers:

1. **Kernel** — `ai/00_BOOT.md` through `ai/09_MEMORY.md`. The kernel is the operating system itself. It defines how an agent thinks, decides, and acts. Nothing in BuilderOS functions without the kernel.
2. **Repository Surface** — `README.md`, `LICENSE.md`, `CHANGELOG.md`, `VERSION`, `AGENTS.md`. These files describe the repository to humans and serve as the entry point for agents, but they do not contain operating system logic. They point inward to the kernel.
3. **Supporting Assets** — `templates/`, `checklists/`, `examples/`, `.github/`. These are tools the kernel modules reference when doing work. They contain no decision-making authority of their own.

A change to the kernel can change how the operating system behaves. A change to a supporting asset cannot.

## Module Responsibility and Boundary
Each kernel module owns exactly one concern. No module may define a rule that belongs to another module's concern, and no module may be read as a substitute for another.

| Module | Responsibility | Boundary |
|---|---|---|
| `00_BOOT.md` | Initialization sequence and module load order | Does not define principles, structure, or standards — only how and when they are loaded |
| `01_CONSTITUTION.md` | Non-negotiable principles and the decision hierarchy | Does not define system structure, coding standards, or any domain-specific rule |
| `02_ARCHITECTURE.md` | System structure, module boundaries, dependency rules | Does not define coding standards, product requirements, or how modules behave internally |
| `03_ENGINEERING.md` | Coding and review standards | Does not define system structure or product requirements |
| `04_PRODUCT.md` | User value and requirements process | Does not define implementation or interface standards |
| `05_UI.md` | Interface and accessibility standards | Does not define product requirements or engineering standards |
| `06_SECURITY.md` | Threat handling and secure defaults | Does not define release process or engineering standards generally |
| `07_RELEASE.md` | Versioning and release criteria | Does not define security rules, only how release depends on them |
| `08_GLOSSARY.md` | Shared vocabulary | Defines no rules; only meaning |
| `09_MEMORY.md` | Decision history | Defines no rules; only what was previously decided and why |

This table is structural, not procedural. It states what each module owns — it does not restate the content of any module.

## Dependency Rules
Dependencies in BuilderOS flow in one direction only: downward, from `01_CONSTITUTION.md` toward `09_MEMORY.md`.

- Every module depends on `01_CONSTITUTION.md`. None may contradict it.
- A module may depend on a module above it in load order, never below.
- `02_ARCHITECTURE.md` depends on `01_CONSTITUTION.md` and is depended upon by every module from `03_ENGINEERING.md` onward, since none of them can define their standards without first knowing the structure they operate inside.
- `09_MEMORY.md` depends on everything above it and is the only module permitted to reference a past decision about any other module.
- Supporting assets (`templates/`, `checklists/`, `examples/`) depend on the kernel module that references them. They have no dependents — nothing in the kernel depends on a template, checklist, or example existing.

This one-directional dependency graph is what keeps BuilderOS deterministic. An agent never has to resolve a circular reference between modules.

## Why Boot Order Matters
The boot sequence in `00_BOOT.md` is not arbitrary — it is a direct consequence of the dependency rules in this file. A module cannot be loaded safely before the modules it depends on. `01_CONSTITUTION.md` loads first because every later module depends on it. `02_ARCHITECTURE.md` loads second because every domain-specific module (`03` through `07`) depends on knowing the system's structure before it can define standards within it. `08_GLOSSARY.md` and `09_MEMORY.md` load last because they are reference layers consulted by everything above them, not authorities that anything depends on.

Module order is therefore not a reading convenience. It is the dependency graph made sequential.

## Kernel vs. Supporting Assets
The kernel (`ai/00`–`09`) is the only part of BuilderOS with decision-making authority. Supporting assets exist solely to be used by the kernel when it acts:

- `templates/` provides structure for recurring artifacts (decisions, releases, requests) that kernel modules produce.
- `checklists/` provides verification steps that kernel modules apply during review.
- `examples/` provides reference implementations for specific platforms, scoped under the standards defined in the kernel.
- `.github/` provides repository-level mechanics (pull requests, issue intake, automation) that operate under the standards the kernel defines.

None of these directories may introduce a rule, principle, or standard. If a template, checklist, or example appears to require a new rule, the rule belongs in the relevant kernel module — not in the supporting asset.

## Architectural Properties
BuilderOS's architecture is:

- **Minimal** — three layers, ten kernel files, no module with more than one responsibility.
- **Deterministic** — one-directional dependencies mean any two agents loading the kernel reach the same understanding of structure.
- **Modular** — each module can be revised independently as long as it does not violate `01_CONSTITUTION.md` or the dependency rules in this file.
- **Extensible** — a new concern can be added only as a new kernel module at the end of the sequence, never by overloading an existing module's responsibility.
- **Easy to reason about** — the responsibility table above is the entire architecture. Nothing about BuilderOS's structure requires inference beyond it.

## Related Documents
- [01_CONSTITUTION.md](./01_CONSTITUTION.md)
- [03_ENGINEERING.md](./03_ENGINEERING.md)
- [../templates/architecture_decision.md](../templates/architecture_decision.md)
