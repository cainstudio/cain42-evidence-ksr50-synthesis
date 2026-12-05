# KSR-50 — Open-ended synthesis and sample efficiency

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

## Design

Program DSL: ordered decision lists of (condition, action) rules.
Conditions: always / ambiguous / low / b_high. Actions: breadth / depth / two_stage /
restart / ensemble. Recurring-regime world; held-out blocks.

- **BEST_FIXED**: exhaustive search over all depth-2 programs (400 evaluations).
- **CHAIN (greedy)**: depth-1 search, extend the single best prefix (41 evaluations).
- **CHAIN (beam k)**: keep the top-k depth-1 prefixes, extend each (20 + 20k evaluations).
- **RESET**: random depth-2 programs at the same budget as greedy.

## Result

| Arm | Evaluations | Held-out regret | Ratio to best fixed |
|---|---:|---:|---:|
| BEST_FIXED (exhaustive depth 2) | 400 | 0.1925 | 1.000 |
| CHAIN greedy | 41 | 0.3415 | 1.774 |
| RESET (same budget as greedy) | 41 | 0.3414 | 1.774 |
| **CHAIN beam k=2** | **62** | **0.1942** | **1.009** |
| **CHAIN beam k=5** | **125** | **0.1929** | **1.002** |
| CHAIN beam k=10 | 230 | 0.1924 | 1.000 |

## Verdict

- **Greedy inheritance fails**: 75% worse than exhaustive, and no better than random
  at the same budget. Committing to a single prefix is myopic.
- **Beam inheritance succeeds at sample efficiency**: width 5 matches the exhaustive
  best within 0.0004 regret using **3.2× fewer evaluations**. Width 10 ties the best.
- **No synthesis advantage**: the chain matches the best fixed program but does not
  beat it. The DSL contains the winning program; the chain finds it more cheaply.

## Criterion status

| Criterion | Status |
|---|---|
| 1. Open-ended generative space | **Partial** — synthesis within a declared DSL matches, does not exceed, the best fixed program at equal depth |
| 2. Non-stationary deterministic recurrence | **Met** (decision-grade adaptation-speed compounding) |
| 2. Stochastic recurrence | **Partial** — level advantage only |
| 3. Sample efficiency at matched quality | **Met** — 3.2× fewer evaluations for equal quality (beam 5) |

## What this does and does not mean

**Does mean:** inheritance-guided beam search is a genuine sample-efficiency mechanism;
it identifies the right program from fewer evaluations than exhaustive search at the
same depth, and it recovers adaptation speed across recurring shifts.

**Does not mean:** the system invents a program outside the declared DSL, or beats the
best fixed program at equal depth, or establishes AGI/RSI/Level E. The DSL is declared,
the world is constructed, and external reproduction is 0.

## Next frontier (the honest one)

The only remaining move beyond this result is a DSL whose programs can be **extended by
new primitives invented at runtime**, with the best fixed program re-synthesized at the
same expanded depth. Until a synthesized primitive beats the best fixed program at equal
depth, criterion 1 is not met.

## Artifacts

- `artifacts/ksr50/KSR50_PROGRAM_SYNTHESIS.json`
- `artifacts/ksr50/KSR50_BEAM.json`
- `scripts/ksr50/program_synthesis.py`
