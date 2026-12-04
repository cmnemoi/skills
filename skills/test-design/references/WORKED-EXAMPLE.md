# Worked Example: Exchange Bodies

This example illustrates the workflow with a simplified body-exchange use case inspired by [eMush's ExchangeBody](https://gitlab.com/eternaltwin/mush/mush/-/blob/main/Api/src/Action/Actions/ExchangeBody.php). Treat the rules below as a teaching contract, not a complete or current specification of that game.

## Contract

Consider user A controlling character X (infected), and user B controlling character Y (human).

Assume a transfer is permitted when the target is an eligible human in the same room, has at least one spore, the actor can afford the action, and has not already transferred.

On success, users exchange characters, the infection follows the infected user, certain skill-use statuses are exchanged, both characters lose their spores, and the infected user cannot repeat the transfer. The triumph score remains attached to each character. Record one notification for each affected user.

## Inventory before writing tests

| Field / relation | Source before → after | Target before → after |
|---|---|---|
| User | A → B | B → A |
| Character ID | X → X | Y → Y |
| Faction | Infected → human | Human → infected |
| Triumph | x → x | y → y |
| Spores | s → 0 | t → 0 |
| Transferable statuses (presence) | S → T | T → S |
| Nontransferable status (when guaranteed) | unchanged | unchanged |
| Skill-use history | as specified | as specified |
| Transfer-used flag | per contract | cannot transfer again |
| Notifications | human outcome | infected outcome |

Global properties: the set of users and characters is unchanged; user-character assignment remains one-to-one; the infection count does not increase; any unrelated characters remain unchanged except for explicitly specified global effects. Faction-related representations and access to restricted channels must agree at the defined observation point.

Discover rather than assume rules for inventory, health, skill points, active modifiers, transferred status metadata, statistics, notification durability, costs and concurrent actions.

## Partition and combine

### Validation decision table (partial, illustrative)

Assume the actor has the necessary skill and all unspecified guards pass. A dash means a condition is irrelevant to the expected **accept/reject** result, not necessarily to the error reason.

| Target human | Same room | Target spores | Already transferred | Result |
|---|---|---|---|---|
| No | — | — | — | Reject |
| Yes | No | — | — | Reject |
| Yes | Yes | 0 | — | Reject |
| Yes | Yes | ≥1 | Yes | Reject |
| Yes | Yes | ≥1 | No | Accept |

Add independent cases for other guards, including action cost at the exact threshold. If the API distinguishes hidden from disabled actions or defines rejection priority, refine the table to cover those outcomes. Verify rejection through the execution boundary, not only a visibility predicate.

Choose unequal user identities and unequal triumph scores to make accidental swaps or no-ops observable. Vary spore counts across zero, one, and several. Vary status membership for each explicitly transferable status:

| Source before | Target before | Source after | Target after |
|---|---|---|---|
| No | No | No | No |
| Yes | No | No | Yes |
| No | Yes | Yes | No |
| Yes | Yes | Yes | Yes |

For three independent boolean statuses per character, there are 64 combinations; enumerate if feasible and worthwhile. Otherwise preserve high-risk interactions and use constrained sampling. Determine which combinations are actually reachable; do not invent impossible player states for success tests.

Confirm whether status **payloads** (charges, expiry, provenance) follow names or reset. Presence assertions alone cannot answer that.

## Strong properties and counterexamples

```python
# Pseudocode: the DSL exposes business observations, not storage details.
before = game.observe_characters()
game.exchange_bodies(actor="X", target="Y")
after = game.observe_characters()

# Exact transition (detects a no-op or reassignment to the wrong user).
assert after["X"].user == before["Y"].user
assert after["Y"].user == before["X"].user

# Per-character conservation (detects a wrong swap that preserves the sum).
assert after["X"].triumph == before["X"].triumph
assert after["Y"].triumph == before["Y"].triumph

# Conservation and relation to user identities.
assert infected_count(after) == infected_count(before)
assert faction_by_user(after) == faction_by_user(before)

# Status exchange means both directions; preservation alone is insufficient.
assert after["X"].transferable_statuses == before["Y"].transferable_statuses
assert after["Y"].transferable_statuses == before["X"].transferable_statuses
```

Use readable individual examples for established rules and a generated test for larger domains. The properties should not reproduce the implementation of the transfer service. Observe actual persisted outcomes where relevant.

## History and concurrency

- Successful transfer followed by new cycle/day: does the transfer-used flag persist? Are daily skill counters correct?
- Two consecutive transfer attempts: the second is rejected, with no additional transfer effects.
- Cure followed by reinfection: does eligibility follow user, character, infection lineage, or another identity? Resolve the spec before asserting.
- Two concurrent transfer attempts with the same source or target: under the stated uniqueness and one-use rules, check the persisted final state against permitted serial outcomes.
- If a failure occurs between user reassignment and faction change, what state must be visible after rollback or recovery? Clarify the atomicity requirement and test with real persistence and controlled fault injection.

## Example audit

These rows illustrate how to classify coverage, not findings from a freshly executed test suite.

| Property | Evidence | Coverage assessment | Next case |
|---|---|---|---|
| User identities exchange in both directions | Teaching contract | A test asserting only the source user is partial | Assert source and target against distinct pre-state users |
| Triumph stays with each character | Teaching contract | A total-only assertion is partial | Use unequal scores and assert per-character preservation |
| Transferable statuses swap | Teaching contract | Source-only test is partial | Exercise reverse-direction and both-present cases if reachable |
| Transfer eligibility after cure/reinfection | Unspecified | Blocked by missing rule | Ask which identity owns the used flag |
| Atomicity and concurrent claims | Proposed / risk | Unverified | Confirm outcome guarantees; run real DB tests |

Stop at the level justified by the use case. Do not treat every candidate property as an approved requirement.
