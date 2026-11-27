# Recommender System A/B Testing & Revenue Impact Analysis

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-SASRec-EE4C2C?logo=pytorch&logoColor=white)
![implicit](https://img.shields.io/badge/implicit-ALS-4B8BBE)
![SciPy](https://img.shields.io/badge/SciPy-Wilcoxon-8CAAE6?logo=scipy&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)

An offline A/B testing framework for a grocery-reorder recommender. It compares three recommenders head to head on the same held-out users: a **popularity baseline**, **ALS matrix factorization** and a **SASRec transformer**. Every difference is checked with a **paired Wilcoxon signed-rank test**.

<p align="center">
  <img src="assets/lift_vs_baseline.png" width="780" alt="Relative lift of ALS and SASRec over the popularity baseline">
</p>

## Results at a glance

| | |
|---|---|
| **Users / products** | 203,026 users × 25,620 reordered products |
| **Winner** | **ALS**: **+31% Hits@10** and **+35% basket coverage** over Popularity |
| **Statistical power** | 63k–91k paired users per test, all p < 10⁻⁶ |
| **Surprise** | SASRec scored **89% lower** than the popularity baseline (see [why](#why-sasrec-underperformed)) |

<p align="center">
  <img src="assets/ab_scorecard.png" width="900" alt="Scorecard of all three paired A/B tests">
</p>

| Comparison | Metric | Model A | Model B | Paired users | Result |
|---|---|---:|---:|---:|---|
| **ALS** vs Popularity | Hits@10 | **1.02** | 0.78 | 91,327 | ALS wins, p < 1e-6 |
| | Basket coverage | **22.0%** | 16.4% | 91,327 | ALS wins, p < 1e-6 |
| SASRec vs **Popularity** | Hits@10 | 0.13 | **1.12** | 63,361 | Popularity wins, p < 1e-6 |
| | Basket coverage | 6.6% | **23.6%** | 63,361 | Popularity wins, p < 1e-6 |
| **ALS** vs SASRec | Hits@10 | **1.25** | 0.10 | 74,705 | ALS wins, p < 1e-6 |
| | Basket coverage | **27%** | 6% | 74,705 | ALS wins, p < 1e-6 |

> **Reading the means:** the paired test drops users where *both* models score 0, as Wilcoxon requires. Each comparison therefore averages over a different set of users. That is why Popularity shows 0.78 in one test and 1.12 in another. Compare numbers within a row, not across rows.

## How it works

```mermaid
flowchart LR
    A[(User × product<br/>reorder matrix<br/>203k × 25.6k)] --> B[Per-user 80/20<br/>train / test split]
    B --> C1[Popularity<br/>top-10 by train reorders]
    B --> C2[ALS<br/>implicit, 64 factors]
    B --> C3[SASRec<br/>PyTorch transformer]
    C1 & C2 & C3 --> D[Top-10 recs per user<br/>seen items filtered]
    D --> E[Per-user metrics<br/>vs held-out reorders]
    E --> F[Paired Wilcoxon<br/>signed-rank test]
    F --> G[JSON results →<br/>Streamlit dashboard]
```

### Models

| Model | Details |
|---|---|
| **Popularity** (control) | The 10 most-reordered products in the training split. Every user gets the same list. |
| **ALS** | `implicit.AlternatingLeastSquares`: 64 factors, λ = 0.05, 30 iterations, confidence = 1 + 40·r. Already-purchased training items are filtered out. |
| **SASRec** | 2 transformer blocks, 2 heads, d_model = 64, max sequence length 50, dropout 0.2. Adam (lr 1e-3), 10 epochs on 5.05M next-item training sequences. |

### Metrics (computed per user on the held-out 20%)

- **Hits@10**: how many of the 10 recommended products the user actually reordered.
- **Basket coverage**: the share of the user's held-out reorders that the top-10 list captured.
- **Revenue from hits**: values each hit at one unit, so it currently equals Hits@10. The hook is in place to plug in real prices or margins.

### Why a paired test?

Every user receives recommendations from *both* models, so the comparison is **within-user**. This removes user-to-user variance, such as heavy versus light shoppers, which would swamp a two-sample test. Wilcoxon signed-rank is used because per-user hit counts are small integers and far from normally distributed (see the distribution plots below).

## Visualizations

| Mean Hits@10 (all models) | Hits@10 distribution |
|---|---|
| ![](fig_10_all_models_hits_mean_Combined_Metrics.png) | ![](fig_11_all_models_hits_dist_Combined_Metrics.png) |

<details>
<summary><b>Per-test plots (means and distributions for all 9 metric × comparison pairs)</b></summary>

| Test | Hits@10 | Revenue | Coverage |
|---|---|---|---|
| ALS vs Popularity | ![](fig_1_ALS_vs_Baseline_Hits@10.png) | ![](fig_2_ALS_vs_Baseline_Revenue.png) | ![](fig_3_ALS_vs_Baseline_Coverage.png) |
| | ![](fig_1_Dist_ALS_vs_Baseline_Hits@10_Dist.png) | ![](fig_2_Dist_ALS_vs_Baseline_Revenue_Dist.png) | ![](fig_3_Dist_ALS_vs_Baseline_Coverage_Dist.png) |
| SASRec vs Popularity | ![](fig_4_SASRec_vs_Baseline_Hits@10.png) | ![](fig_5_SASRec_vs_Baseline_Revenue.png) | ![](fig_6_SASRec_vs_Baseline_Coverage.png) |
| | ![](fig_4_Dist_SASRec_vs_Baseline_Hits@10_Dist.png) | ![](fig_5_Dist_SASRec_vs_Baseline_Revenue_Dist.png) | ![](fig_6_Dist_SASRec_vs_Baseline_Coverage_Dist.png) |
| ALS vs SASRec | ![](fig_7_ALS_vs_SASRec_Hits@10.png) | ![](fig_8_ALS_vs_SASRec_Revenue.png) | ![](fig_9_ALS_vs_SASRec_Coverage.png) |
| | ![](fig_7_Dist_ALS_vs_SASRec_Hits@10_Dist.png) | ![](fig_8_Dist_ALS_vs_SASRec_Revenue_Dist.png) | ![](fig_9_Dist_ALS_vs_SASRec_Coverage_Dist.png) |

</details>

## Why SASRec underperformed

<p align="center">
  <img src="assets/sasrec_training.png" width="820" alt="SASRec training loss and validation accuracy">
</p>

SASRec trained without problems: loss fell from 6.47 to 5.24 and next-item validation accuracy rose to 10.4%. It still lost badly on the A/B test. The likely cause is the **input data, not the architecture**:

1. **No timestamps.** The "sequences" are read from the CSR row, so items appear in **product-ID order**, not purchase order. The model learns to predict the next-higher product ID, which has no shopping meaning.
2. **Validation leakage hides this.** Prefixes from the same user land in both the train and validation splits, so the 10.4% accuracy overstates how well it generalizes.
3. **Short training.** 10 epochs with a small model (d = 64) is light for a 25k-item catalog.

**Next step:** rebuild the sequences from order history (`order_number` / timestamps), split by user or by time, and run the A/B test again.

## Business metrics (simulated)

The notebook also wires **churn rate** and **customer lifetime value (CLTV)** into the results JSON and the dashboard. The reorder matrix has no timestamps or prices, so these values are **randomly simulated placeholders** that show the reporting pipeline, not measured effects. Measuring real impact on churn or CLTV would need a live, long-running A/B test.

## Repo structure

```
.
├── rec_sys_ab_testing.ipynb   # full pipeline: data → models → A/B tests → dashboard
├── rec_sys_ab_testing.py      # script export of the notebook
├── assets/                    # README summary charts
└── fig_*.png                  # per-test mean and distribution plots
```

## Running it

1. Open `rec_sys_ab_testing.ipynb` in Colab (a GPU is recommended for SASRec).
2. Place `reorder_csr.npz`, `reorder_user_index.npy` and `reorder_product_index.npy` in `/content/`.
3. Run all cells. The results are written to `recommendation_ab_test_results.json`, and `streamlit run app.py` opens the dashboard.

**Stack:** Python · NumPy / SciPy / pandas · `implicit` · PyTorch · Matplotlib / Seaborn · Streamlit
