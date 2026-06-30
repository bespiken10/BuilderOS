# 08 — Glossary

## Purpose
This file defines the canonical vocabulary of BuilderOS. Every term used by the kernel has exactly one authoritative meaning, defined here, so that every agent interprets it the same way. This file defines meaning only. It does not create, restate, or imply any rule, standard, or procedure — those belong to the module that owns the concept.

## Table of Contents
1. Purpose
2. Terms (A–Z)
3. Out of Scope

## Terms (A–Z)

**Accessibility** — A baseline condition of an interface's correctness, not an optional enhancement. Owned by [05_UI.md](./05_UI.md).

**Agent** — Any AI system operating within BuilderOS, subject to the boot sequence, the Constitution, and every kernel module it loads.

**Architecture** — The structure of BuilderOS: its layers, module boundaries, and the dependency rules between them. Owned by [02_ARCHITECTURE.md](./02_ARCHITECTURE.md).

**Boot** — The initialization sequence an agent completes before performing any task, consisting of loading every kernel module in order. Owned by [00_BOOT.md](./00_BOOT.md).

**Constitution** — The set of non-negotiable principles and the decision hierarchy that ranks them. Owned by [01_CONSTITUTION.md](./01_CONSTITUTION.md).

**Decision Hierarchy** — The fixed sequence of steps — understand, challenge assumptions, search, reuse, prefer native platform, prefer framework, prefer standard library, prefer configuration, prefer data, write the smallest solution, review, simplify again — used to resolve how a problem is approached. Owned by [01_CONSTITUTION.md](./01_CONSTITUTION.md).

**Dependency** — Any external library, package, or module a solution relies on. Adoption is governed by [03_ENGINEERING.md](./03_ENGINEERING.md); trustworthiness verification is governed by [06_SECURITY.md](./06_SECURITY.md).

**Iteration** — A single delivered increment of work that provides standalone user value. Owned by [04_PRODUCT.md](./04_PRODUCT.md).

**Kernel** — The ten numbered files in `ai/`, from `00_BOOT.md` through `09_MEMORY.md`, that together constitute the operating system itself. Owned by [02_ARCHITECTURE.md](./02_ARCHITECTURE.md).

**Least Privilege** — The standard that any actor is granted only the access required for its specific task, and no more. Owned by [06_SECURITY.md](./06_SECURITY.md).

**Migration** — Any change that alters stored data, public interfaces, or deployed behavior. Owned by [03_ENGINEERING.md](./03_ENGINEERING.md).

**Module** — One of the ten files that make up the kernel, each owning exactly one concern. Owned by [02_ARCHITECTURE.md](./02_ARCHITECTURE.md).

**Principle** — One of the six highest standards in BuilderOS — Simplicity, Reliability, Readability, Security, Maintainability, User Value — ranked in that order. Owned by [01_CONSTITUTION.md](./01_CONSTITUTION.md).

**Refactor** — A change to a solution's structure that does not alter its observable behavior. Owned by [03_ENGINEERING.md](./03_ENGINEERING.md).

**Release** — The deliberate decision to ship a verified, version-recorded change with a confirmed rollback path. Owned by [07_RELEASE.md](./07_RELEASE.md).

**Repository Surface** — The layer of files (`README.md`, `LICENSE.md`, `CHANGELOG.md`, `VERSION`, `AGENTS.md`) that describe the repository and point inward to the kernel without containing operating system logic. Owned by [02_ARCHITECTURE.md](./02_ARCHITECTURE.md).

**Rollback** — A verified path to reverse a release or migration to its prior state. Documented per [03_ENGINEERING.md](./03_ENGINEERING.md); verified before release per [07_RELEASE.md](./07_RELEASE.md).

**Scope** — The set of capabilities a feature includes. Default posture is reduction, not expansion. Owned by [04_PRODUCT.md](./04_PRODUCT.md).

**Secret** — Any credential, API key, token, or private certificate that grants access and must never enter source control. Owned by [06_SECURITY.md](./06_SECURITY.md).

**Secure Default** — The behavior a system exhibits without explicit configuration, which is always the more secure of the available options. Owned by [06_SECURITY.md](./06_SECURITY.md).

**Supporting Asset** — Any file in `templates/`, `checklists/`, `examples/`, or `.github/` that a kernel module references for structure or verification, but which holds no decision-making authority of its own. Owned by [02_ARCHITECTURE.md](./02_ARCHITECTURE.md).

**User Value** — The benefit a real, named user need receives from a feature, used to evaluate whether work is worth doing. Owned by [04_PRODUCT.md](./04_PRODUCT.md).

**Validation** — Confirmation, after delivery, that a feature met the user need it was built to serve. Owned by [04_PRODUCT.md](./04_PRODUCT.md).

**Version** — The `MAJOR.MINOR.PATCH` identifier recorded in `VERSION` that reflects what has shipped. Owned by [07_RELEASE.md](./07_RELEASE.md).

## Out of Scope
This document defines terminology only. It does not create policy, standards, or rules of any kind. Where a term's definition appears to imply a behavior, the behavior is governed exclusively by the module credited beside that term — never by this file.

## Related Documents
- [01_CONSTITUTION.md](./01_CONSTITUTION.md)
