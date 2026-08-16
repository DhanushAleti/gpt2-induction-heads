# Finding Induction Heads in GPT-2-small

A small mechanistic interpretability experiment investigating induction heads in GPT-2-small using Python, PyTorch, and TransformerLens.

## Research question

Can repeated random-token sequences reveal attention heads with strong induction scores, and does ablating the strongest candidate change the model's behavior?

## Model

- Model: GPT-2-small
- Parameters: 163,049,041
- Layers: 12
- Attention heads per layer: 12
- Total heads tested: 144
- Sequence: 20 unique random tokens repeated twice

## Experimental pipeline

1. Load GPT-2-small.
2. Create a repeated random-token sequence.
3. Cache attention patterns.
4. Visualize second-copy queries against first-copy keys.
5. Compute induction scores for all 144 attention heads.
6. Rank the heads.
7. Ablate the top-ranked candidate.
8. Compare clean and ablated behavior across five independent sequences.

## Main result

The highest-scoring head was **Layer 5, Head 5 (L5H5)**.

Induction score: **0.941695**

## Ablation result

Five independent repeated random-token sequences were tested.

| Metric | Clean | Ablated |
|---|---:|---:|
| Mean target logit | 15.664287 | 14.228361 |
| Mean accuracy | 0.937 | 0.895 |

Mean target-logit drop: **1.435925**

Positive target-logit drops: **5/5**

## Interpretation

L5H5 was the highest-scoring head among the 144 tested heads.

Ablating L5H5 reduced the target-token logit on all five tested sequences. Mean target-token logit decreased from 15.664287 to 14.228361, while mean accuracy decreased from 0.937 to 0.895.

These results support the hypothesis that L5H5 contributes to the observed induction behavior.

They do not by themselves establish that L5H5 implements the entire induction mechanism.

## Visualizations

### Attention patterns

![Attention patterns](attention_all_heads.png)

### Induction scores

![Induction scores](induction_scores.png)

## Environment

- Python: 3.13.6
- PyTorch: 2.13.0
- TransformerLens: 3.7.2
- Matplotlib: 3.11.1
- Apple MPS: available

## Repository contents

- README.md
- RESULTS.md
- requirements.txt
- .gitignore
- attention_all_heads.png
- induction_scores.png
- induction_scores.txt
- ablation_robustness.txt
