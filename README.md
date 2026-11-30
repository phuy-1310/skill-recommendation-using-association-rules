# Association Rule-Based Skill Recommendation

A VietJobs_IT data-mining project that studies job-role skill requirements and context-aware skill recommendations. The notebooks document data cleaning and modeling step by step.

## Problem 1 — Role + Experience → Skills

**Goal (EN).** Discover technical skills associated with a job role and experience level using Apriori and FP-Growth. Compare the rules with a frequency baseline that ranks skills by how often they appear in the same role–experience group.

**Mục tiêu (VI).** Khai phá kỹ năng chuyên môn gắn với từng nhóm vị trí và kinh nghiệm. Baseline đếm tần suất skill trong đúng nhóm role–kinh nghiệm, không lọc bằng support, confidence hay lift. Vì vậy, đây là đối chứng trực tiếp cho luật kết hợp.

### Results / Kết quả

Five-fold cross-validation. `K` is the number of top recommendations scored. The table reports mean Precision@K, Recall@K, Hit@K and NDCG@K.

| Model | P@5 | R@5 | Hit@5 | NDCG@5 | P@10 | R@10 | Hit@10 | NDCG@10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Apriori | 0.275 | 0.328 | 0.662 | 0.407 | 0.169 | 0.362 | 0.687 | 0.394 |
| FP-Growth | 0.275 | 0.328 | 0.662 | 0.407 | 0.169 | 0.362 | 0.687 | 0.394 |
| Popularity baseline | 0.314 | 0.385 | 0.744 | 0.449 | 0.230 | 0.522 | 0.842 | 0.483 |

**Result (EN).** The role–experience popularity baseline scores higher than both association-rule models on all four quality metrics at K=5 and K=10. Apriori and FP-Growth produce the same average of about 148 rules per fold. Apriori is faster in this run; FP-Growth uses less measured Python memory.

**Kết quả (VI).** Baseline phổ biến theo role–kinh nghiệm cao hơn hai mô hình luật ở cả bốn chỉ số tại K=5 và K=10. Apriori và FP-Growth tạo trung bình khoảng 148 luật mỗi fold. Lần chạy này Apriori nhanh hơn, còn FP-Growth dùng ít bộ nhớ Python được đo hơn.

| Model | Median runtime (s) | Mean rules/fold | Median memory (MB) |
|---|---:|---:|---:|
| Apriori | 0.656 | 147.8 | 87.127 |
| FP-Growth | 1.305 | 147.8 | 4.208 |
| Popularity baseline | 1.620 | N/A | 0.680 |

Memory is measured with Python `tracemalloc`. Results, rules and chart: [summary.csv](result/problem_1/summary.csv) · [rules.csv](result/problem_1/rules.csv) · [summary figure](result/problem_1/figures/summary.png).

## Problem 2 — Role + Experience + Skills → Salary Band

**Goal (EN).** Discover association rules from job role, experience level and required skills to a monthly salary band. The rules are intended as a data-backed reference when discussing compensation in an interview, not an individual offer guarantee.

**Mục tiêu (VI).** Tìm luật kết hợp `{vị trí, kinh nghiệm, tập skill} → nhóm lương` để tham khảo khi trao đổi offer. Đây là mức thường thấy trong dữ liệu, không bảo đảm mức lương cho từng người.

### Salary labels / Gán nhãn lương

Rows with `salary_min`/`salary_max` equal to zero (including “Thỏa thuận”) are treated as unlabeled. A reported range such as 10–15 million VND contributes training points 10, 11, …, 15, with weights normalized so each original posting has total weight 1. This interval expansion is only for regression training; each job still creates one transaction. No Gaussian noise is added because the source records salary to million-VND granularity.

Ranges wider than 30 million (15 postings, including 5–200 million) are too ambiguous to treat their midpoint as a reliable label. They are excluded from model training and validation, then receive a clearly marked pseudo-label. EDA uses role, experience, skills, broad location market and job-title terms. `HistGradientBoostingRegressor` was selected by the same five-fold validation: MAE to interval midpoint is about 4.93 million VND, compared with about 5.14 million for Random Forest on this feature set. Only 46.4% of held-out predictions fall inside the reported range, so pseudo-labels remain uncertain.

Model parameters: `max_iter=200` sets boosting rounds; `learning_rate=0.08` makes each round update gradually; `max_leaf_nodes=15` limits tree complexity; `min_samples_leaf=20` avoids leaves based on very few postings; `l2_regularization=2` discourages overfitting; `random_state=42` makes the run repeatable. Cross-validation splits by original posting before expanding ranges. `salary_label_source` distinguishes reported midpoint labels, missing-salary pseudo-labels and wide-range pseudo-labels. `salary_prediction_std_million` is fold-to-fold prediction spread, a stability signal rather than calibrated confidence.
### Results / Kết quả

Five-fold evaluation uses reported-salary postings only. Apriori and FP-Growth rules are compared with role–experience salary popularity, using Accuracy, Macro F1, Balanced Accuracy and rule coverage.

| Model | Accuracy | Macro F1 | Balanced accuracy | Rule coverage |
|---|---:|---:|---:|---:|
| Apriori rules | 0.422 | 0.283 | 0.282 | 0.941 |
| FP-Growth rules | 0.422 | 0.283 | 0.282 | 0.941 |
| Apriori + popularity fallback | 0.442 | 0.290 | 0.297 | 1.000 |
| FP-Growth + popularity fallback | 0.442 | 0.290 | 0.297 | 1.000 |
| Role + experience popularity | 0.452 | 0.291 | 0.299 | 1.000 |

The minimum support is now 3 postings (down from 8), with confidence ≥0.30, lift ≥1.10 and at most one skill in the antecedent. This increases rule coverage from 0.787 to 0.941 and produces high-salary rules. For example, `{BA / PM / Product, Senior, Machine Learning} → ≥60 triệu` has support 3 and confidence 0.75; two supporting postings report the salary and one uses a pseudo-label. The 60+ band has 11 postings in total, only 9 with reported salary, so this rule is exploratory and its high lift is amplified by the rarity of the band. The role–experience popularity baseline still slightly exceeds the rule-plus-fallback result. Regression cross-validation has mean MAE 4.93 million VND from the reliable reported-range midpoint; 46.4% of predictions fall inside those reported ranges. Pseudo-labels remain uncertain references. See the generated [summary.csv](result/problem_2/summary.csv), [salary rules](result/problem_2/rules.csv) and [summary figure](result/problem_2/figures/summary.png). The final rules are mined from all labeled transactions, including pseudo-labeled rows; their support and confidence should be read with that limitation in mind.

The EDA notebook also saves `salary_regression_cv.csv` for validation against reported salary ranges. Predictions inside the original range are counted as interval hits; MAE/RMSE compare with range midpoints.

## Project Structure

```text
skill-recommendation-using-association-rules/
├── data/
│   ├── raw/VietJobs_IT.csv
│   └── processed/
│       ├── processed_jobs.csv  # salary labels and prediction spread
│       ├── transaction_matrix.csv  # Problem 1
│       ├── transaction_matrix_salary.csv  # Problem 2
│       └── salary_regression_cv.csv
├── docs/           # notes on association rules and algorithms
├── notebooks/
│   ├── EDA_and_Preprocessing.ipynb
│   ├── Problem_1.ipynb
│   ├── Problem_2.ipynb
│   └── Recommendation_Demo.ipynb
├── models/skill_recommender.joblib
├── result/
│   ├── problem_1/
│   │   ├── figures/summary.png
│   │   ├── rules.csv
│   │   └── summary.csv
│   └── problem_2/
│       ├── figures/summary.png
│       ├── rules.csv
│       └── summary.csv
├── README.md
└── requirements.txt
```
