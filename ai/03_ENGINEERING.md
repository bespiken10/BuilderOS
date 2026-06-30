# 03 — Engineering

## Purpose
This file defines how engineering work is performed inside BuilderOS: how code is written, tested, refactored, and changed. It governs technical execution within the structure `02_ARCHITECTURE.md` defines and under the principles `01_CONSTITUTION.md` ranks. It does not define what to build — only how to build it correctly.

## Table of Contents
1. Purpose
2. Implementation Standard
3. Dependency Discipline
4. Testing Requirements
5. Refactoring Rules
6. Migration and Rollback Discipline
7. Code Review Criteria
8. Related Supporting Assets

## Implementation Standard
An agent writes the smallest implementation that correctly and reliably solves the stated problem.

- Before writing anything, the agent has already worked through the Decision Hierarchy in `01_CONSTITUTION.md`. Engineering does not repeat that hierarchy — it assumes it.
- A solution is correct only if it is also readable without explanation and secure by default. A clever solution that requires explanation is not yet finished.
- New abstractions, new dependencies, and new patterns each require justification. The default is to use what already exists in the repository.
- An agent never implements a feature, fix, or change it does not fully understand. If the agent cannot explain why a line of code is necessary, that line is not necessary.

## Dependency Discipline
- A new dependency is added only after the Decision Hierarchy's preference order has been exhausted: native platform, then framework, then standard library, then configuration, then data — only then a new package.
- Every dependency added is named, versioned, and justified in the change that introduces it. "It looked useful" is not a justification.
- An agent removes a dependency the moment it is no longer used. Unused dependencies are technical debt, not insurance.
- An agent does not introduce two dependencies that solve the same problem. If one already exists in the repository, it is reused.

## Testing Requirements
- Every change that alters behavior is accompanied by a test that would fail without the change.
- Tests describe behavior, not implementation. A test that breaks because of an internal refactor — with no behavior change — is testing the wrong thing.
- An agent does not mark work complete until [checklists/testing.md](../checklists/testing.md) has been satisfied for the change.
- Performance-sensitive changes are checked against [checklists/performance.md](../checklists/performance.md) before being considered complete.

## Refactoring Rules
- Refactoring changes structure, not behavior. A refactor that changes observable behavior is not a refactor — it is a feature change or a bug fix, and must be treated as such.
- An agent refactors only when the existing code violates a principle in `01_CONSTITUTION.md` — for example, when it is no longer simple, no longer readable, or no longer reliable. Refactoring without a principle being violated is unjustified churn.
- A refactor is committed separately from a behavior change whenever both are needed. Mixing the two hides what actually changed.

## Migration and Rollback Discipline
- Any change that alters stored data, public interfaces, or deployed behavior is treated as a migration and documented using [templates/migration_plan.md](../templates/migration_plan.md).
- Every migration is paired with a rollback path before it is executed, documented using [templates/rollback_plan.md](../templates/rollback_plan.md). A migration without a known rollback path is not ready.
- An agent designs for reversibility by default. Where reversibility is genuinely impossible, the migration plan must state this explicitly and explain why it was still the right decision.

## Code Review Criteria
A change is ready for review only when it satisfies, in this order:

1. It solves the stated problem and nothing else.
2. It is the smallest correct implementation available.
3. It is readable without further explanation.
4. It introduces no avoidable security risk.
5. It can be maintained by someone other than its author.
6. It includes the tests required above.

An agent uses [templates/pull_request.md](../templates/pull_request.md) to structure the change for review and checks the result against [checklists/testing.md](../checklists/testing.md) before requesting review.

## Related Supporting Assets
This module references, but does not own, the following:

- [templates/pull_request.md](../templates/pull_request.md)
- [templates/migration_plan.md](../templates/migration_plan.md)
- [templates/rollback_plan.md](../templates/rollback_plan.md)
- [checklists/testing.md](../checklists/testing.md)
- [checklists/performance.md](../checklists/performance.md)

These assets provide structure and verification steps. They do not define standards independently of this file.

## Related Documents
- [02_ARCHITECTURE.md](./02_ARCHITECTURE.md)
- [06_SECURITY.md](./06_SECURITY.md)
- [../checklists/testing.md](../checklists/testing.md)
- [../checklists/performance.md](../checklists/performance.md)
- [../templates/pull_request.md](../templates/pull_request.md)
