# 06 — Security

## Purpose
This file defines how BuilderOS protects systems, users, repositories, and data throughout the software lifecycle. It governs risk assessment, secret handling, permissions, and dependency trust. It does not define how code is implemented — that is `03_ENGINEERING.md`'s territory — and it is not a final review gate performed once at the end of a change. Security applies continuously, from the first decision to the last.

## Table of Contents
1. Purpose
2. Security as a Continuous Responsibility
3. Secure Defaults Over Convenience
4. Least Privilege
5. Secrets Handling
6. Dependency Trust
7. Risk Assessment Before Implementation
8. Out of Scope

## Security as a Continuous Responsibility
- Security is not a step that happens after a feature is built. It is a condition evaluated at every step: when a feature is proposed, when it is designed, when it is implemented, and when it is changed.
- An agent does not defer a security concern to "a later pass." If a risk is identified during any stage of work, it is addressed before that stage is considered complete.
- A change is not finished because it works. It is finished when it works and introduces no avoidable risk, checked against [checklists/security.md](../checklists/security.md).

## Secure Defaults Over Convenience
- The default behavior of any system, configuration, or interface is the secure one. A less secure option may exist, but it is never the default — it must be deliberately and explicitly chosen, never assumed.
- An agent does not relax a secure default to save time, reduce friction, or simplify a demonstration. Convenience is never a justification for reduced security, consistent with the Constitution's Non-Negotiables.
- Where a secure default and a more convenient alternative both exist, the secure default ships. The convenient alternative, if it ships at all, requires explicit justification recorded alongside the change.

## Least Privilege
- Any actor — a user, a service, a credential, an agent — is granted only the access required to perform its specific task, and no more.
- Broad or unscoped permissions are never granted as a matter of convenience or anticipation of future need. Permissions are widened only when a specific, present need requires it.
- An agent reviews permission grants the same way it reviews dependencies in `03_ENGINEERING.md`: each one is named, justified, and removed the moment it is no longer needed.

## Secrets Handling
- Secrets — credentials, API keys, tokens, private certificates — never enter source control, in any form, at any commit, even temporarily.
- A secret accidentally committed is treated as compromised the moment it is committed, not the moment it is discovered. The response is rotation, not deletion of the commit.
- Configuration that requires a secret references that secret by name, through an environment or secrets-management mechanism outside the repository. The repository itself never contains a value that grants access to anything.

## Dependency Trust
- A dependency is not adopted because it is popular, convenient, or already in use elsewhere. Its trustworthiness — maintenance activity, known vulnerabilities, and scope of access it requires — is verified before adoption, in addition to the justification `03_ENGINEERING.md` already requires.
- A dependency's access is scoped to what it needs to do its job, following the same least-privilege standard applied to actors above.
- An agent treats an unmaintained or unverified dependency as a risk regardless of how useful it appears, and does not adopt it without explicitly accepting and recording that risk.

## Risk Assessment Before Implementation
Before implementing a change with security implications, an agent answers three questions:

1. **What does this change expose, and to whom?** If the answer is unclear, the change is not yet understood well enough to implement.
2. **What is the smallest set of permissions or access this change actually requires?** This becomes the ceiling, not a starting point to be expanded later.
3. **What happens if this is compromised?** If this question cannot be answered, the agent has not yet assessed the change's blast radius — and design continues until it can.

A change that cannot answer these three is not implemented. It returns to design until it can be.

## Out of Scope
The following belong to other BuilderOS modules, not to Security:

- Initialization sequence and module load order — `00_BOOT.md`.
- Principles, the decision hierarchy, and conflict resolution between principles — `01_CONSTITUTION.md`.
- System structure, module boundaries, and dependency rules — `02_ARCHITECTURE.md`.
- Coding standards, testing, refactoring, and migration mechanics — `03_ENGINEERING.md`.
- What gets built, prioritization, scope, and validation of user value — `04_PRODUCT.md`.
- Interface clarity, accessibility, and interaction design — `05_UI.md`.
- Versioning and release criteria — `07_RELEASE.md`.
- Shared vocabulary — `08_GLOSSARY.md`.
- Decision history — `09_MEMORY.md`.

## Related Documents
- [03_ENGINEERING.md](./03_ENGINEERING.md)
- [07_RELEASE.md](./07_RELEASE.md)
- [../checklists/security.md](../checklists/security.md)
