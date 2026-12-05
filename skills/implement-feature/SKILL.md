---
name: implement-feature
description: End-to-end workflow for implementing a feature one spec rule at a time - plan the batch (lot) of rules, write each rule with its ZOMBIES matrix and attacks, turn every matrix line into a DSL test run in memory and end to end, make it pass in TDD, run mutation testing, fix the spec when the code reveals a gap, and stop for the user's approval with a fixed progress report. Use when the user asks to implement, build, deliver or continue a feature, a lot, an epic or a set of spec rules, in any repository, even if they do not mention ZOMBIES, mutation or DSL. Orchestrates spec-driven-development, dsl-driven-testing, write-unit-tests and micro-design; does not replace them.
---

# Implement a feature, one rule at a time

A feature ships as a **lot**: a series of spec rules. Each rule goes through the same cycle, and the user sees the same progress block after each one. The cycle is what makes the work precise; the progress block is what makes it followable.

```
lot plan ─► rule ─► ZOMBIES matrix + attacks ─► DSL tests (red) ─► code (green, fast tests first)
   ▲                                                                        │
   │                 user approval ◄─ progress report ◄─ spec fixed ◄─ mutation testing
   └────────────────────────── next rule ◄──────────────────────────────────┘
```

## 0. Before the first rule: the lot plan

Write `docs/plans/lot-NN-<name>.md` and get it approved before any code. It holds:
- scope and user-facing commands;
- the list of rules with a **state table** (`à faire` / `en cours` / `faite`, or todo / doing / done);
- each rule's ZOMBIES matrix and attacks, **copied** from the spec (the spec stays the reference: if they diverge, the spec wins and the plan is fixed);
- domain objects, ordered commits, and how the lot is delivered (the real-data check with the user).

Template: [references/templates.md](references/templates.md).

## 1. The rule, in the spec

One rule = one testable sentence with an anchor (`{#area::rule-name}`), an **origin** (measured, read in a source, user decision, literature) and a ZOMBIES matrix:

| | Question to answer |
|---|---|
| **Z**ero | Nothing at all: empty input, no account, missing value. What is shown, and is it *unknown* rather than 0? |
| **O**ne | The simplest real case, with concrete numbers. |
| **M**any | Several items: do they stay distinct, do they add up? |
| **B**oundaries | Equal, just below, just above, zero price, extreme sizes, precision limits. |
| **I**nterface | What the user sees: report, command output, wording of refusals. |
| **E**xceptions | What is refused, and how the refusal names the culprit. |
| **S**imple | The happy path, often "as O". |

Then **attacks**: what an angry user or a hostile file would try (whitespace in names, case, duplicates, NaN, negative values, shuffled order). Properties (Hypothesis, fast-check…) belong here.

Ambiguity found while writing the matrix is a question for the user, asked once, with a recommendation. Their answer goes into the decision log.

## 2. Tests first, in the DSL

Load `dsl-driven-testing` and `write-unit-tests`. Every matrix line and every attack becomes a test named after it (`test_z_…`, `test_b_…`, `test_attaque_…`), traced to the rule (`@spec area::rule-name` or the repo's convention).
- Scenarios speak the domain language and run with **two drivers**: in memory (fast) and end to end (the real CLI or API, real files). End to end stays end to end: do not fake the process boundary to save seconds.
- A rule that spans many values (all asset classes, all envelopes) gets a **parametrized matrix** of every value and every pair, plus a property test over random combinations.
- Domain invariants that the DSL cannot reach (a validator, a value object) get direct unit tests.
- Watch the tests fail for the right reason before writing code.

## 3. Code until green

Load `micro-design`. Small steps, fast tests first: run the in-memory suite on every step, the end-to-end suite once it passes, the whole suite plus lint and type check before committing. One rule = one atomic commit, with the plan's state table updated in the same commit.

## 4. Mutation testing, after each rule

Run the mutation tool (mutmut, Stryker, PIT, cargo-mutants…) on a clean tree. For each survivor:
- **a missing test** → add it; this regularly reveals real gaps (a sign flipped twice that no test saw);
- **an equivalent mutant or free text** → mark it on its line with the tool's pragma *and the reason*;
- **belongs to a later rule** → list it in the plan, it will die with that rule.

Record the outcome under the rule in the plan.

## 5. Feed back into the spec

When code or mutation reveals a case the matrix did not cover, add the line to the spec **and** to the plan, then the test. The spec never lags behind the code.

## 6. Report and stop

Stop after each rule for the user's approval. End **every** report with the same block, so the user never has to ask where things stand:

```
**Fait** : <rule> — <one line on what it does>, <n> tests, mutation : <result>.
**Lot** : <k>/<n> règles (<command that prints the state table>).
**Suite** : <next rule> — <one line>.
**En attente de toi** : <decision or approval needed, or "rien">.
```

If the repository has no progress command, add one that reads the plan's state table (e.g. `mise run progress`).

## Delivering the lot

When every rule is `faite`: golden test of each adapter on a real anonymized sample, run on the user's real data (outside the repository if personal), and review the output together. Only then is the lot done.
