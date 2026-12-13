# Business Analysis & Strategy Summary (Member 3 - Ngô Thượng Tông)

## 1. RFM Customer Segmentation (K-Means, K = 4)
- **Model Validation:** Optimal cluster count set to **K = 4** (Silhouette = **0.4228**, Davies-Bouldin = **0.6595**, stability ARI = **0.9948–0.9978** across seeds).
- **Cluster 2 — High-Value Dormant Buyers (47.81% customers, 72.43% revenue):** High average spend ($615.46) with single purchase and high recency (~429.3 days). *Action:* Priority win-back campaigns with tailored bundles/vouchers.
- **Cluster 0 — Low-Value Churned Buyers (35.44% customers, 10.47% revenue):** Low average spend ($120.01) and long inactivity (~417.9 days). *Action:* Low-cost automated remarketing; cap acquisition/retention ad spend.
- **Cluster 1 — Recent Active Buyers (16.04% customers, 15.69% revenue):** Recent purchase (~62.1 days, within 90-day window) and solid spend ($397.28). *Action:* Drive second-order conversion via post-purchase incentives and cross-selling.
- **Cluster 3 — Repeat Loyalists (0.70% customers, 1.41% revenue):** Highest order value ($817.27) and repeat purchases (~2.01 orders). *Action:* VIP loyalty perks, early access, and dedicated retention care.

## 2. Churn Prediction Insights & Business Trade-offs
- **Churn Definition & Class Imbalance:** Defined by inactivity (`Recency > 90` days at reference date `2026-02-01`), resulting in ~87.56% churned and ~12.44% active customers; `Recency` is excluded from features `X` to prevent target leakage.
- **Model Performance:** Without `Recency`, ROC-AUC sits around **0.4994–0.5051** across models (Random Forest reaches **0.5051** after tuning; XGBoost baseline reaches F1 = **0.8347**, Recall = **79.77%**; tuned Logistic Regression reaches F1 = **0.7337**, Sensitivity = **63.12%**).
- **Operational Takeaway:** Because missing a churning customer (False Negative) costs more than sending a gentle retention offer (False Positive), threshold/recall tuning and behavioral features (clickstream, session recency, category-specific churn windows) are recommended for future iterations.
