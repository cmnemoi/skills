---
name: test-design
description: Proactively apply when designing test scenarios for business rules, use cases, or stateful workflows, auditing behavioral coverage, or asking what to test next. Use equivalence partitioning, boundary value analysis, ZOMBIES, decision tables, state transitions, invariant and property discovery, and risk-based concurrency testing to find missing behaviors and actionable test cases.
---

# Test Design

> Design tests from the expected behavior, not from the branches of the implementation. Find a small set of scenarios that attacks the important assumptions.

## When to Use / Skip

| Use when | Skip or keep lightweight when |
|---|---|
| Designing tests before implementing a feature | Trivial behavior already has an obvious test |
| Auditing a use case or reviewing acceptance criteria | Pure refactoring with adequate behavioral protection |
| Business rules interact or depend on prior actions | The question is only how to structure a test |
| Reverse-engineering a poorly specified legacy system | The analysis would cost more than the regression risk |

Complement [spec-driven-development](../spec-driven-development/SKILL.md) for deciding expected behavior, [write-unit-tests](../write-unit-tests/SKILL.md) for implementing maintainable tests, and [dsl-driven-testing](../dsl-driven-testing/SKILL.md) for expressing them. Reuse their conclusions rather than repeating analysis.

## Quick Decision Trees

### Which technique should I use?

```text
What makes the behavior vary?
├─ Number of elements or initial complexity → ZOMBIES
├─ Input or state values                    → Equivalence partitions + boundaries
├─ Interacting conditions                   → Decision table / constrained combinations
├─ History or lifecycle                     → State transition table
├─ Relationships between results            → Properties / metamorphic tests
├─ Interleavings or partial failures        → Concurrency / failure scenarios
└─ Uncertain strength of existing tests     → Counterexamples / targeted mutation
```

### How should I test the behavior?

```text
Is the expected result independently known?
├─ No                               → Raise a spec question; do not invent an assertion
└─ Yes
   ├─ Small, finite set of cases     → Explicit examples / parameterized tests
   ├─ Large domain with a property   → Property-based tests
   ├─ Sequences with an oracle       → Stateful / model-based tests
   └─ Real infrastructure guarantee  → Integration tests with actual infrastructure
```

## Workflow

### 1. Establish the contract and scope

- Identify the command, actor, target, initial state, observable results, side effects, and relevant adjacent operations.
- Read the specification, examples, public interfaces, relevant validation, implementation, configuration, and existing tests. Follow only transitive dependencies that affect observable behavior (including event handlers, persistence and derived state).
- Distinguish **specified** (authoritative rule or confirmed business intent), **observed** (implementation or existing characterization tests), and **proposed** (plausible but unconfirmed property). Record the source of every important rule and flag contradictions.
- Treat tests already in the repository as evidence, not proof that the behavior is intended. Never turn a potential bug into an authoritative requirement. A characterization test can document an observation explicitly when that is the goal.
- State the boundaries of the analysis and any inaccessible files. Do not claim exhaustiveness from implementation alone.

### 2. Inventory the state and its transformations

For each relevant state dimension (identity, ownership, quantities, permissions, statuses, resources, history, external effects, projections), classify what should happen on success and rejection.

| Transformation | Question |
|---|---|
| Preserve (frame condition) | What must remain unchanged, and for whom? |
| Set / reset / remove | What must become a specific value or disappear? |
| Transfer / swap | What moves, what stays, and which identity does it follow? |
| Increment / decrement | By exactly how much? Within what bounds? |
| Create / emit | What new entity, event, notification or record appears, and how many? |
| Derive / synchronize | Which representations must become consistent, and when? |
| Conditional / unspecified | Under which conditions? What still needs a decision? |

For each dimension, specify ownership and scope, the before/after relation, conditions, and how to observe it through the public contract. Use business projections, not raw object snapshots that freeze implementation details.

### 3. Discover properties systematically

Not every property is an invariant. An invariant holds in every relevant valid state; a postcondition constrains a transition; a frame condition says what does not change. State the quantification, assumptions, and observation point.

| Family | Ask |
|---|---|
| Preconditions | Which inputs, authorizations and initial states permit or forbid the operation? |
| Postconditions | What exact observable effects must follow success? |
| Frame conditions | What cannot change, including resources unrelated to the operation? |
| Conservation | Are counts, sums, identities, multisets, ownership or quantities preserved? Is preservation individual or aggregate? |
| Uniqueness / consistency | Can there be duplicates, dangling references or inconsistent representations? |
| Algebraic / metamorphic | Does changing irrelevant input, permuting the order, reversing, repeating or scaling an operation imply a known result? |
| Temporal / composition | What changes after previous commands, repeated commands, time boundaries or subsequent operations? |
| Rejection / atomicity | What effects are forbidden on refusal or partial failure? |
| Concurrency | Are conflicting commands serializable at the business level, or is another outcome explicitly permitted? |

Only assert properties that the domain warrants. Commutativity, monotonicity, idempotence, reversibility, exactly-once delivery and strong consistency are not default requirements. Check whether eventual consistency changes the observation point. Consider both safety (nothing forbidden occurs) and liveness (a required outcome eventually occurs) where meaningful.

### 4. Partition inputs and pre-state, then combine selectively

- Group values expected to behave equivalently under the contract, including invalid classes. Make partitions disjoint and complete within the modeled domain; split them again if another rule interacts with them. Select representative values.
- For ordered classes test both sides of each boundary, the boundary itself where valid, and suitable extremes. For dates and decimals use the actual granularity, not an arbitrary epsilon.
- Use ZOMBIES to grow scenarios: start with a simple case with zero elements where meaningful, then one, then many; examine boundaries, interface, and exceptions at each stage. It is a discovery heuristic, not a coverage criterion.
- Use a decision table when several conditions jointly determine the outcome. Enumerate feasible combinations, mark genuinely irrelevant conditions, identify contradictions, and merge rows only if the same behavior is required. Cover mandatory interactions in full. Use constrained pairwise or higher-strength combinations for large independent dimensions; do not assume pairwise is sufficient.
- For history-dependent behavior, model states, events, guards and resulting observable effects. Cover valid and relevant invalid transitions; expand to transition pairs or longer risky sequences when history matters. Generate only reachable states unless explicitly testing invalid-input handling.
- Prefer a small, explicit counterexample for every important property. Add generated cases when the input/state space makes them worthwhile; avoid a Cartesian product of irrelevant dimensions.

### 5. Choose an oracle that can fail independently

- Use a concrete expected result, explicit relation between before and after, a trusted reference implementation with different failure modes, or an independently specified model.
- In property-based testing, generate valid inputs deliberately and separately exercise relevant invalid cases. Assert strong properties, not just absence of exceptions or broad bounds. Avoid filtering away the hardest inputs; preserve failing seeds and shrink counterexamples when supported.
- With metamorphic testing, use a transformation with a known semantic relation between outputs even when exact results are expensive to compute.
- With stateful testing, generate action sequences with modeled preconditions and check invariants after each relevant observation point.
- Observe effects through the same public interface or business DSL used by the client. Test persistence and transaction guarantees against the actual database, and concurrency using controlled interleavings or deterministic scheduling where possible. Use barriers rather than arbitrary sleeps. Test recovery or retry outcomes only when specified or justified by a real failure risk.

```python
# ❌ A no-op or a transfer of the wrong amount can evade a weak conservation-only test.
assert source.balance + target.balance == initial_total

# ✅ In addition to conservation, pin the movement and forbid unrelated changes.
assert source.balance == source_before - amount
assert target.balance == target_before + amount
assert unrelated.balance == unrelated_before
assert source.balance + target.balance == initial_total
```

### 6. Audit coverage and attack the oracle

Match properties and selected partition/transition/interaction cases to existing test **assertions**, not just titles or executed lines. Record coverage as covered, partial, missing or blocked by a missing spec. Mark tests that have not been executed as unverified.

For each important property, propose a plausible wrong implementation that should fail: no-op, wrong recipient, off-by-one, wrong order, duplicated/lost effect, reset instead of transfer, unrelated mutation, stale projection. If the suite would accept it, strengthen the assertion or add a discriminating case. Use targeted mutation testing where it adds value; neither mutation score nor code coverage proves correctness.

Prioritize uncovered cases by impact, likelihood, implementation fragility and cost. Stop when the defined risk and coverage goals are met; document remaining blind spots, not a claim of total coverage.

## Deliverable

Produce a concise, actionable test-design audit before writing tests, scaled to the task. For a complex use case use these sections:

1. **Contract and scope**: actors, state, operations, observable outcomes and sources.
2. **Property inventory**: use the table below; include both allowed effects and forbidden effects.
3. **Case selection**: relevant equivalence classes, boundaries, decision/transition tables or generated domains.
4. **Coverage gaps and priorities**: existing tests/assertions, what they miss, and the smallest new scenarios.
5. **Open questions**: ambiguous requirements, unreachable combinations, missing evidence, and explicitly deferred risks.

| ID | Property (condition → expected behavior) | Evidence / confidence | Existing coverage | Proposed case / priority |
|---|---|---|---|---|
| P1 | Given enough funds, transfer exactly the requested amount | Spec §2 | Partial: only total checked | Distinct initial balances; assert both balances — high |

Reuse stable spec IDs when available. Keep the report in the user's language. Do not implement tests, silently change specifications, or add testing frameworks during an analysis-only request. When implementation is requested, use repository conventions and write discriminating, behavior-oriented tests.

## Anti-Patterns

| Avoid | Instead |
|---|---|
| Treating the code as the spec | Label observations separately from approved rules |
| One nominal test per method | Design around observable properties and meaningful classes |
| Exhaustive Cartesian products regardless of risk | Model feasible interactions, then enumerate or sample with rationale |
| Hard-coded examples only | Add generated inputs or sequences when strong properties justify them |
| Weak invariant as the only oracle | Combine conservation with exact transition and frame conditions |
| Snapshot of entire internal state | Assert the relevant business state and effects |
| Testing arbitrary unreachable states | Generate reachable states and test validation failures separately |
| Sleep-based concurrency tests or in-memory-only transaction tests | Control interleavings and test the real persistence mechanism |
| Inventing retry/rollback/consistency rules | Clarify desired business outcomes before imposing technical mechanisms |

## References

- [Worked example: body exchange and property discovery](references/WORKED-EXAMPLE.md) — applying the workflow to a stateful use case.
- [ISTQB CTFL syllabus v4.0.1, chapter 4](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=38) — equivalence partitioning, boundaries, decision tables and state transitions.
- [TDD Guided by ZOMBIES — James Grenning](https://blog.wingman-sw.com/tdd-guided-by-zombies) — incremental TDD scenario discovery.
- [NIST ACTS testing guidance](https://csrc.nist.gov/Projects/automated-combinatorial-testing-for-software/software-testing-methodology/dos-and-don-ts-of-testing) — combinatorial testing and limits of pairwise coverage.
- [Hypothesis: stateful tests](https://hypothesis.readthedocs.io/en/latest/stateful.html) — generated sequences and invariants.
- [Microsoft Coyote: concurrency unit testing](https://microsoft.github.io/coyote/concepts/concurrency-unit-testing/) — systematic exploration of concurrent schedules.
