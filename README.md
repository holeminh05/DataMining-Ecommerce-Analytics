# DataMining-Ecommerce-Analytics

Data mining pipeline for customer segmentation (RFM) and churn prediction on the **Global E-Commerce Dataset (2024–2026)**.

## Project Structure

```text
data_minning/
├── data/                                   # Raw dataset (ignored via .gitignore)
│   └── global_ecommerce_2024_2026.csv
├── outputs/                                # Generated CSV outputs (ignored via .gitignore; shared via Google Drive)
│   ├── rfm_features_2024_2026.csv
│   └── churn_features_2024_2026.csv
├── 01_midterm_preprocessing_rfm.ipynb      # Data cleaning, RFM calculation, log1p & scaling
├── 02_final_churn_features_smote.ipynb     # Churn labeling, extended features, train/test split & SMOTE
└── .gitignore
