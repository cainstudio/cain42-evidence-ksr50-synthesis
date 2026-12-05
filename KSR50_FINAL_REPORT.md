# KSR-50 — primitive invention (partial)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

## Result

| arm | g1 | g2 | g3 | g4 | g5 | g6 | mean | cost |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CHAIN | 0.750 | 0.875 | 0.875 | 0.750 | 0.375 | 0.500 | 0.688 | 282.0 |
| RESET | 0.750 | 0.250 | 0.250 | 0.125 | 0.000 | 0.250 | 0.271 | 194.0 |
| FIXED_FIVE | 0.000 | 0.000 | 0.125 | 0.000 | 0.000 | 0.250 | 0.062 | 22.7 |
| ORACLE | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.0 |

## Contrasts

| contrast | mean | 95% CI | deterministic |
|---|---:|---|---|
| mean_score_CHAIN_vs_RESET | +0.4167 | [0.219615, 0.613719] | False |
| mean_score_CHAIN_vs_FIXED_FIVE | +0.6250 | [0.380805, 0.869195] | False |
| mean_cost_CHAIN_vs_RESET | +87.9792 | [23.098314, 152.860019] | False |

## Gates

- **G0_DECLARED_FIVE**: PASS
- **G1_INVENTION_SPACE**: PASS
- **G2_MATCHED_BUDGET**: PASS
- **G3_PRIMITIVE_INVENTED**: PASS
- **G4_BEATS_RESET**: PASS
- **G5_MONOTONE_COMPOUNDING**: FAIL
- **G6_SAMPLE_EFFICIENCY**: FAIL
- **G7_INDEPENDENT_REPRODUCTION**: BLOCKED

## The preserved negative

Primitive invention plus retention beats reset and the five-operator fixed library on average, but the per-generation curve is **non-monotone** (peak at g2–3, decline to 0.375/0.5) and costs more than reset. Under a fixed per-generation budget the invention search does not scale with the growing library. That failure is recorded, not smoothed away.
