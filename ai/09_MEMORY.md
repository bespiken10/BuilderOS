# 09 — Memory

## Purpose
This file defines how BuilderOS preserves long-term architectural knowledge: what is remembered, what is not, and how a decision's history is carried forward without carrying forward outdated assumptions along with it. Memory is the historical continuity layer of BuilderOS. It records what was decided and why. It does not decide anything itself, and it never overrides `01_CONSTITUTION.md` or any other module.

## Table of Contents
1. Purpose
2. What Qualifies as Memory
3. What Never Becomes Memory
4. Recording a Decision
5. Superseding a Decision
6. How Future Agents Use Memory
7. Memory's Relationship to the Constitution
8. Out of Scope

## What Qualifies as Memory
Memory holds a decision, not an observation. A record qualifies as memory only if it meets all of the following:

- It reflects a deliberate choice made under the Decision Hierarchy in `01_CONSTITUTION.md`, not an incidental fact about the repository at some point in time.
- It would change how a future agent acts if the agent did not know it. A decision with no bearing on future action is not memory — it is trivia.
- It is attributable: who or what process decided it, and under what reasoning, per [templates/architecture_decision.md](../templates/architecture_decision.md).

Examples of what qualifies: an amendment to the Constitution; a decision to adopt or remove a dependency against the default preference order in `03_ENGINEERING.md`; a documented exception to a secure default in `06_SECURITY.md`; a decision to ship a release without a rollback path and the reasoning for doing so.

## What Never Becomes Memory
- Routine, expected work performed correctly according to an existing module does not require a memory record. Following a rule is not a decision about the rule.
- Temporary state — current bugs, in-progress work, open questions without a resolution — is not memory. Memory records what was decided, not what is unresolved.
- Speculation about future direction that has not yet been decided does not belong in memory. Memory is retrospective, not predictive.
- Anything that would only be true incidentally, such as who happened to be available when a decision was made, is excluded unless it materially affected the reasoning.

## Recording a Decision
- A decision becomes memory when it is recorded using [templates/architecture_decision.md](../templates/architecture_decision.md), stating its status, the context that prompted it, the decision itself, and its consequences.
- A decision is recorded at the time it is made, not reconstructed afterward from memory of the conversation that produced it. An undocumented decision does not yet exist as memory, regardless of how clearly anyone involved remembers it.
- Recording a decision does not require ceremony beyond this. A decision that cannot be stated this simply has not yet been thought through enough to record.

## Superseding a Decision
- A past decision is not deleted when it is replaced. It is marked superseded and left in place, alongside the decision that replaced it and the reasoning for the change.
- A superseded decision remains visible specifically so a future agent does not rediscover the same dead end and repeat the reasoning that already failed once.
- Superseding a decision requires the same standard as making one: a stated reason. A decision is never quietly replaced without explanation.

## How Future Agents Use Memory
- An agent treats memory as authoritative for what was previously decided and why — never as authoritative for what the agent should currently do. Current behavior is governed by `01_CONSTITUTION.md` through `08_GLOSSARY.md`; memory only explains how the system arrived at its present state.
- Where memory reveals a past decision conflicts with the agent's current read of a module, the agent treats this as a signal to re-read that module carefully, not as permission to follow the older decision instead.
- Memory exists so a future agent inherits context without inheriting assumptions that no longer hold. An agent does not assume a superseded decision still applies simply because it remains visible in the record.

## Memory's Relationship to the Constitution
Memory supports the Constitution. It never overrides it.

- An amendment to `01_CONSTITUTION.md` is recorded in Memory once accepted, exactly as `01_CONSTITUTION.md`'s own Amendment Process requires. Memory is where that record lives — it is not where the amendment is decided.
- A pattern of past decisions, however consistent, does not become a principle by repetition. Only a deliberate amendment to `01_CONSTITUTION.md` changes what the Constitution requires.
- If a memory record and the Constitution appear to conflict, the Constitution governs. The memory record is then understood as a decision that has since been superseded, and is marked accordingly.

## Out of Scope
This document records decisions. It does not create new authority. Memory cannot establish a rule, principle, or standard on its own — it can only document that one was established elsewhere, by the module that owns it, and preserve why.

## Related Documents
- [01_CONSTITUTION.md](./01_CONSTITUTION.md)
- [../CHANGELOG.md](../CHANGELOG.md)
- [../templates/architecture_decision.md](../templates/architecture_decision.md)
