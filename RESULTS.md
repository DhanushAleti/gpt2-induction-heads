# Experimental Results

## Induction ranking

1. Layer 5, Head 5 — 0.941695
2. Layer 5, Head 1 — 0.919003
3. Layer 6, Head 9 — 0.887577
4. Layer 7, Head 10 — 0.885909
5. Layer 7, Head 2 — 0.762601
6. Layer 10, Head 7 — 0.613444
7. Layer 11, Head 10 — 0.580588
8. Layer 10, Head 1 — 0.509103
9. Layer 9, Head 6 — 0.505985
10. Layer 5, Head 0 — 0.481818

## Ablation robustness

Ablated head: L5H5

Number of sequences: 5

Sequence length per half: 20

| Seed | Clean target logit | Ablated target logit | Logit drop | Clean accuracy | Ablated accuracy |
|---:|---:|---:|---:|---:|---:|
| 100 | 15.041125 | 13.678345 | 1.362781 | 0.947 | 0.895 |
| 101 | 16.235357 | 14.398414 | 1.836944 | 0.947 | 0.895 |
| 102 | 15.034147 | 14.342867 | 0.691280 | 0.947 | 0.947 |
| 103 | 15.628474 | 13.767299 | 1.861176 | 0.895 | 0.789 |
| 104 | 16.382330 | 14.954883 | 1.427447 | 0.947 | 0.947 |

## Aggregate

- Mean clean target logit: 15.664287
- Mean ablated target logit: 14.228361
- Mean logit drop: 1.435925
- Positive logit drops: 5/5
- Mean clean accuracy: 0.937
- Mean ablated accuracy: 0.895

## Project Progress — 2026-08-17

### Current Status

The project has completed the initial GPT-2 small induction-head analysis and robustness evaluation.

Current tracked artifacts include:

- Induction scores across attention heads
- Attention visualization
- Induction-score visualization
- Ablation robustness results
- Experimental tracking and progress documentation

### Next Step

Consolidate the experimental findings into a reproducible final analysis and document the interpretation of the strongest induction-head candidates.

