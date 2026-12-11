# Group 4 — Endterm: Knowledge-enhanced vulnerability classification

**Course:** Management of Organizational Data (Master's programme, SITE, Almaty) · Instructor: Seralina N.

**Team:** Tsoy Yuliya (25MD0328), Suleimenova Amina (25MD0324), Bazargaliyeva Fatima (25MD0330)

## Idea
Java functions are classified as vulnerable or safe. The model's probability is combined with the labels of the
k most similar **training** functions:

```
p(x) = a · p_model(x) + (1 − a) · mean(y_neighbors)
```

* **Baseline (Midterm I):** SVM on frozen UniXcoder embeddings
* **New method:** MLP on the same frozen embeddings
* **Self-adaptation (MAPE-K):** the controller monitors the median top-1 cosine similarity of each batch to the training data. If it is at least `tau`, the batch uses the fused prediction; otherwise it uses the SVM alone. Each switch is logged.
* `k`, `a`, `tau` and every decision threshold are chosen on the **validation** split only. Test labels are never used for tuning.

## Data
| | |
|---|---|
| Source | https://github.com/rmusab/vul-llm-finetune (Shestov et al., IEEE Access, 2025) |
| Version | `Datasets/with_p3/java_k_1_strict_2023_06_30.tar.gz`, SHA-256 `76e1bc8dd360d122…` |
| License | The repository has no LICENSE file, so the data is used only for academic work, citing the paper |
| Splits | Official train / valid / test: 13,247 / 5,131 / 4,576 functions (3.0 / 2.5 / 2.6 % vulnerable) |
| Preprocessing | Exact duplicates removed (SHA-256 of the code). Leakage check: no train/test overlap in code or commit. Code truncated to 256 tokens. Scaler fitted on train only. Minority class oversampled in train only (MLP). |

Data dictionary: `code` is the input, `target` is the label (1 = vulnerable). `commit` is used only for the leakage check.
`status` is derived from the label, so it is never used as a predictor.

## Results (held-out test, replay batches high → low → high similarity)
| Method | Accuracy | Precision | Recall | Macro F1 | Missed (FN) |
|---|---|---|---|---|---|
| SVM (baseline) | 0.948 | 0.209 | 0.361 | 0.619 | 76 |
| MLP (new) | 0.962 | 0.191 | 0.143 | 0.572 | 102 |
| Fixed fusion | 0.938 | 0.179 | 0.387 | 0.606 | 73 |
| **Adaptive** | 0.944 | 0.203 | **0.387** | **0.619** | **73** |

The adaptive policy keeps the baseline macro F1 and misses 3.9 % fewer vulnerable functions. Fixed fusion
without adaptation loses 1.3 p.p. of macro F1. The controller switched state three times (`outputs_endterm/adaptation_events.csv`).

![results](outputs_endterm/results.png)

## How to run
1. Open `Group4_Endterm.ipynb` in Google Colab and set Runtime → Change runtime type → **T4 GPU**.
2. Run all cells (about 10 minutes). The dataset is cloned automatically.

## Files
| File | Content |
|---|---|
| `Group4_Endterm.ipynb` | Code with all outputs |
| `requirements.txt` | Environment (Colab default) |
| `outputs_endterm/config.json` | Experiment configuration (seed 42) |
| `outputs_endterm/selected_rules.json` | k, a and tau selected on validation |
| `outputs_endterm/results.csv`, `results.png` | Test metrics and plot |
| `outputs_endterm/model_tests.csv` | Functional validity, inference performance, reproducibility |
| `outputs_endterm/adaptation_events.csv` | Adaptation log: trigger → previous state → action → new state → outcome |
