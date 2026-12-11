# DATA

# Data card — Group 4 Endterm

## Source and version

| Dataset | Java function-level vulnerability dataset (Shestov et al., IEEE Access, 2025) |
| --- | --- |
| URL | [https://github.com/rmusab/vul-llm-finetune](https://github.com/rmusab/vul-llm-finetune) |
| Repository commit | `862ed17bd935aa86e1e1e95966fa84ecdaa88888` |
| File | `Datasets/with_p3/java_k_1_strict_2023_06_30.tar.gz` |
| SHA-256 | `76e1bc8dd360d122b8939569bf57919df4f388d37d3f1762b0088732ba919e58` |
| License | The repository has no LICENSE file. The data is used only for academic work, with a citation of the paper. |

## Data dictionary

| Column | Type | Description | Used as |
| --- | --- | --- | --- |
| `code` | str | Java function source code | model input |
| `target` | int 0/1 | 1 = vulnerable, 0 = safe | label |
| `status` | str | Text form of the label | never used (derived from the target) |
| `cwe` | str | CWE category of the fixing commit | analysis only |
| `commit` | str | Commit hash | leakage check only |
| `function_name` | str | Method name | analysis only |
| `idx`, `body_hash`, `code_tokens` | — | Technical fields | not used |

## Splits (official, unchanged)

| Split | Functions | Vulnerable |
| --- | --- | --- |
| train | 13,247 | 3.0 % |
| valid | 5,131 | 2.5 % |
| test | 4,576 | 2.6 % |

## Preprocessing and quality checks

- Exact duplicates are removed by the SHA-256 hash of the code (none were found).
- Leakage check: no train/test overlap in code or commit (both 0).
- Code is truncated to 256 UniXcoder tokens.
- The StandardScaler is fitted on train only. Positive examples are oversampled in train only, for the MLP.
- The k-NN index contains training functions only. Validation is used for all tuning, and test labels are used only for the final evaluation.

## Governance

- Data steward: Suleimenova Amina · Model owner: Tsoy Yuliya · Evaluation and reporting: Bazargaliyeva Fatima
- Raw code is not redistributed, because it may contain e-mails and hard-coded secrets (Midterm I security scan). Only metrics, hashes and figures are published.