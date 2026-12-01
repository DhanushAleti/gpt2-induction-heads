# Finding induction heads in GPT-2 small

Which attention heads in GPT-2 small copy a repeated pattern, and does removing the strongest one
change what the model predicts?

**Result.** Layer 5, head 5 (L5H5) has the highest induction score of all 144 heads: 0.942.
Ablating it lowered the logit of the correct next token on all five test sequences, from a mean of
15.664 to 14.228. That shows L5H5 *contributes* to induction in this model. It doesn't show that
L5H5 implements the mechanism on its own.

> This repository holds the results, figures and write-up. The analysis code isn't included yet.

## Setup

- **Model:** GPT-2 small through TransformerLens: 12 layers × 12 heads, 163,049,041 parameters.
- **Input:** 20 random tokens, repeated once. On the second copy, the next token can only be
  predicted by looking back at the first copy, which is the behaviour an induction head implements.
- **Steps:** cache attention patterns; compute an induction score for each of the 144 heads; rank
  them; ablate the top head; compare the clean and ablated runs on five independent sequences
  (seeds 100–104).

## Results

### Strongest induction heads

| Rank | Head | Induction score |
| --: | --- | --: |
| 1 | L5H5 | 0.942 |
| 2 | L5H1 | 0.919 |
| 3 | L6H9 | 0.888 |
| 4 | L7H10 | 0.886 |
| 5 | L7H2 | 0.763 |

The top 10 are in [`induction_scores.txt`](induction_scores.txt).

![Induction score for every head in GPT-2 small](induction_scores.png)

### Ablating L5H5

| Seed | Clean target logit | Ablated target logit | Drop | Clean accuracy | Ablated accuracy |
| --: | --: | --: | --: | --: | --: |
| 100 | 15.041 | 13.678 | 1.363 | 0.947 | 0.895 |
| 101 | 16.235 | 14.398 | 1.837 | 0.947 | 0.895 |
| 102 | 15.034 | 14.343 | 0.691 | 0.947 | 0.947 |
| 103 | 15.628 | 13.767 | 1.861 | 0.895 | 0.789 |
| 104 | 16.382 | 14.955 | 1.427 | 0.947 | 0.947 |
| **Mean** | **15.664** | **14.228** | **1.436** | **0.937** | **0.895** |

The logit dropped on 5 of 5 sequences. Accuracy dropped on 3 of 5 and was unchanged on the other 2.
Full numbers are in [`RESULTS.md`](RESULTS.md) and [`ablation_robustness.txt`](ablation_robustness.txt).

![Attention patterns for all heads on the repeated sequence](attention_all_heads.png)

## What this shows, and what it doesn't

- **Shows:** by this score, L5H5 is the strongest induction head, and removing it consistently
  weakens next-token prediction on repeated random tokens.
- **Doesn't show:** that L5H5 is the whole mechanism. Three other heads score above 0.88, and
  accuracy fell only from 0.937 to 0.895, which fits other heads carrying part of the behaviour.
- **Small sample:** five sequences of 20 tokens. More seeds, longer sequences and ablating heads in
  combination would make the claim stronger.

## Environment

Python 3.13.6, PyTorch 2.13.0, TransformerLens 3.7.2, Matplotlib 3.11.1, run on Apple MPS.
Pinned versions are in [`requirements.txt`](requirements.txt).
