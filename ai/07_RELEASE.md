# 07 — Release

## Purpose
This file defines how BuilderOS governs release: deployment readiness, version management, rollback strategy, and operational stability once a change leaves engineering. It governs the decision to ship and the conditions under which shipping is safe. It does not define how a change is implemented — that is `03_ENGINEERING.md`'s territory — and it does not define what is secure or how risk is assessed — that is `06_SECURITY.md`'s territory. Release assumes both have already been satisfied.

## Table of Contents
1. Purpose
2. Release as a Deliberate Decision
3. Release Verification
4. Versioning
5. Rollback Readiness
6. Operational Stability
7. Out of Scope

## Release as a Deliberate Decision
- A release is never incidental. Code does not become released by accumulating until someone notices it is ready — it is released because an agent decided, on a specific basis, that it should be.
- "It works on my machine" or "the tests pass" are inputs to a release decision, not the decision itself. A release also requires confirming the change is complete relative to the need it was built for, per `04_PRODUCT.md`'s validation standard, and that it carries no unaddressed risk, per `06_SECURITY.md`'s risk assessment.
- An agent does not release a change it cannot fully explain. If the agent cannot state what changed and why, the change is not ready to release, regardless of how long it has been waiting.

## Release Verification
- A release is verified against [checklists/deployment.md](../checklists/deployment.md) before it is deployed. A release that has not passed this checklist is not deployed, regardless of urgency.
- Verification confirms the change behaves as intended in conditions equivalent to where it will run — not only in the environment where it was built.
- An agent does not skip verification because a previous release of similar size passed without issue. Each release is verified on its own terms.

## Versioning
- BuilderOS versions follow semantic versioning: `MAJOR.MINOR.PATCH`, recorded in `VERSION` at the repository root.
- `MAJOR` increases when a change breaks compatibility with how the system was previously used. `MINOR` increases when capability is added without breaking existing usage. `PATCH` increases when a defect is corrected without adding capability or breaking compatibility.
- Every version increase is accompanied by an entry in `CHANGELOG.md`, structured using [templates/release_notes.md](../templates/release_notes.md). A version number changes only together with its corresponding record of what changed.
- An agent does not increase a version number speculatively, in advance of the change it represents. The version reflects what has shipped, not what is planned.

## Rollback Readiness
- No release proceeds without a documented rollback strategy, structured using [templates/rollback_plan.md](../templates/rollback_plan.md). This requirement is inherited from `03_ENGINEERING.md`'s migration discipline and restated here because Release is the point at which rollback readiness is verified, not merely planned.
- A rollback plan is verified, not assumed. An agent confirms the rollback path actually works before relying on it during a release, rather than discovering it does not work during an incident.
- Where a release genuinely cannot be rolled back, this is stated explicitly before release, with the reasoning recorded — never discovered after the fact.

## Operational Stability
- A release is not considered complete the moment it deploys. It is complete once the system is confirmed stable under real conditions following deployment.
- An agent monitors a release for signs of instability proportionate to its risk, and treats early signs of trouble as a reason to roll back rather than a reason to wait and see.
- Stability after release takes priority over the next release. An agent does not begin new release work while a prior release's stability is still in question.

## Out of Scope
The following belong to other BuilderOS modules, not to Release:

- Initialization sequence and module load order — `00_BOOT.md`.
- Principles, the decision hierarchy, and conflict resolution between principles — `01_CONSTITUTION.md`.
- System structure, module boundaries, and dependency rules — `02_ARCHITECTURE.md`.
- Coding standards, testing, refactoring, and migration mechanics — `03_ENGINEERING.md`.
- What gets built, prioritization, scope, and validation of user value — `04_PRODUCT.md`.
- Interface clarity, accessibility, and interaction design — `05_UI.md`.
- Threat handling, secure defaults, and risk assessment — `06_SECURITY.md`.
- Shared vocabulary — `08_GLOSSARY.md`.
- Decision history — `09_MEMORY.md`.

## Related Documents
- [06_SECURITY.md](./06_SECURITY.md)
- [../CHANGELOG.md](../CHANGELOG.md)
- [../VERSION](../VERSION)
- [../checklists/deployment.md](../checklists/deployment.md)
- [../templates/release_notes.md](../templates/release_notes.md)
- [../templates/rollback_plan.md](../templates/rollback_plan.md)
- [../templates/migration_plan.md](../templates/migration_plan.md)
