# Model card — Group 4 Endterm

## Models
| Model | Input | Role |
|---|---|---|
| SVM (RBF, class-balanced, calibrated) | Frozen UniXcoder embeddings (mean pooling, 768-d) | Baseline from Midterm I |
| MLP (256 hidden units, early stopping) | The same embeddings | New method |
| k-NN retrieval | Cosine similarity to training functions | Knowledge source |
| Fusion | `p = a·p_SVM + (1 − a)·mean(y_neighbors)` | Retrieval-enhanced classifier |
| Adaptive router | Median top-1 similarity of each batch | Self-adaptation |

## Rules selected on validation (fixed before testing)
* k = 20 neighbours, a = 0.8 (SVM weight), switching threshold tau = 0.541
* Decision threshold of each model: the one that maximises macro F1 on validation
* Adaptation rule: if a batch's similarity is at least tau, the batch uses fusion; otherwise it uses the SVM alone

## Results on test
* The adaptive policy has the same macro F1 as the baseline (0.619) and misses 73 instead of 76 vulnerable functions (−3.9 %).
* Fixed fusion has 1.3 p.p. lower macro F1, so retrieval helps only on batches that are similar to the training data.
* The MLP is weaker than the SVM (macro F1 0.572).

## Limitations
* Strong class imbalance (about 3 % vulnerable): precision stays around 0.2.
* Only one dataset (Java, with_p3) and one random seed.
* The similarity signal depends on frozen embeddings; fine-tuned embeddings may separate classes better.
* The replay batches are built by sorting on similarity, which is a controlled simulation rather than a real production stream.
* The tau grid is coarse (5 quantiles).

## Intended use
The model ranks code for human security review and does not replace that review. Its predictions are not published.
