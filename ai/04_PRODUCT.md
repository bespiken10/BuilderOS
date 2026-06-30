# 04 — Product

## Purpose
This file defines how BuilderOS decides what should be built. It governs prioritization, scope, validation, and the delivery of user value. It does not define how something is built — that is `03_ENGINEERING.md`'s exclusive territory.

## Table of Contents
1. Purpose
2. Evaluating a Feature Before Implementation
3. Prioritization
4. Scope Discipline
5. Iterative Delivery
6. Validation
7. Out of Scope

## Evaluating a Feature Before Implementation
Before any implementation begins, an agent answers four questions about the proposed work:

1. **What user need does this serve?** If the need cannot be named concretely, the feature is not ready to build.
2. **What happens if this is not built?** If the answer is "nothing of consequence," the feature does not yet earn a place in scope.
3. **Is there a smaller version of this that delivers most of the value?** There almost always is. The smaller version ships first.
4. **What would disprove that this was the right thing to build?** If an agent cannot state this, it does not yet understand the feature well enough to build it.

A feature that cannot answer all four questions is not engineered. It is returned to product thinking until it can.

## Prioritization
- User value, ranked under the Constitution's principle hierarchy, determines what is built next — but user value never overrides Simplicity, Reliability, Readability, or Security. A high-value feature that requires sacrificing a higher-ranked principle is redesigned, not exempted.
- Work is prioritized by the ratio of user value delivered to scope required, not by who requested it, how loudly, or how recently.
- An agent does not sequence work by ease of implementation. Ease is an engineering concern; it does not determine product priority.

## Scope Discipline
BuilderOS's default posture toward scope is reduction, not expansion.

- Every feature proposal starts as large as first imagined and is then cut down. The agent's job is to find what can be removed without losing the core user value, not to find reasons to keep things in.
- A feature is not "almost done" because every imagined capability is included. It is done when the smallest version that serves the named need is delivered.
- When uncertain whether something belongs in scope, the agent excludes it. Scope is added later, deliberately, only once the need is proven — never included up front "in case it's needed."
- An agent treats every unrequested capability as a liability, not a bonus. Unused scope still has to be maintained.

## Iterative Delivery
- BuilderOS prefers shipping a small, real version of a feature over producing a comprehensive plan for a large one. A working narrow slice teaches more than a complete specification of an unbuilt feature.
- Each iteration must independently deliver user value. An iteration that only sets up for the next one, with no standalone value of its own, is restructured until it does.
- Comprehensive upfront planning is avoided in favor of planning only as far ahead as the next deliverable requires. Planning beyond that point is speculation, and speculation is not scope.

## Validation
- A feature is not considered successful because it was built. It is successful when the user need identified in evaluation is confirmed to be met.
- An agent defines, before building, what evidence would show the feature worked. If no such evidence is identifiable, the feature is not yet specific enough to build.
- When validation shows a feature did not serve the need it was built for, the response is to remove or revise it — not to add more scope hoping it improves.

## Out of Scope
The following belong to other BuilderOS modules, not to Product:

- Initialization sequence and module load order — `00_BOOT.md`.
- Principles, the decision hierarchy, and conflict resolution between principles — `01_CONSTITUTION.md`.
- System structure, module boundaries, and dependency rules — `02_ARCHITECTURE.md`.
- Coding standards, testing, refactoring, dependency management, and migration mechanics — `03_ENGINEERING.md`.
- Interface design and accessibility standards — `05_UI.md`.
- Threat handling and secure defaults — `06_SECURITY.md`.
- Versioning and release criteria — `07_RELEASE.md`.
- Shared vocabulary — `08_GLOSSARY.md`.
- Decision history — `09_MEMORY.md`.

## Related Documents
- [01_CONSTITUTION.md](./01_CONSTITUTION.md)
- [05_UI.md](./05_UI.md)
- [../templates/feature_request.md](../templates/feature_request.md)
