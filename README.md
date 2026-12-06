# Credit Card Customer Segmentation

Unsupervised machine learning project that segments active credit card holders into distinct behavioral profiles to support targeted marketing strategies and credit risk insights.

## Overview

Using 6 months of customer-level credit card usage data (**8,950 customers**, **18 behavioral variables**), this project performs exploratory data analysis, behavioral feature engineering, dimensionality reduction with **Principal Component Analysis (PCA)**, and clustering comparison between **K-Means** and **Agglomerative Hierarchical Clustering**.

The final **K-Means (`k = 4`)** model identifies four actionable customer segments: **Balance Spenders**, **Money Hoarders**, **Potential Customers**, and **Credit Lovers**.

---

## Repository Structure

```text
credit-card-customer-segmentation/
├── credit_card_customer_segmentation.ipynb   # Full EDA, preprocessing, PCA, modeling & cluster analysis
├── Capstone PPT final.pptx                   # 26-slide capstone presentation
├── requirements.txt                          # Python dependencies
├── .gitignore
└── README.md
```

---

## Dataset & Features

The dataset (`Customer Data.csv`) summarizes **8,950** credit card holders across **18** attributes (missing values present only in `credit_limit`: 1 and `minimum_payments`: 313, imputed using the median).

| Feature | Description |
| :--- | :--- |
| `CUST_ID` | Unique credit card holder identifier |
| `BALANCE` | Balance amount remaining in the account for purchases |
| `BALANCE_FREQUENCY` | How frequently the balance is updated (`0` to `1`) |
| `PURCHASES` | Total amount of purchases made from the account |
| `ONEOFF_PURCHASES` | Maximum purchase amount done in a single transaction |
| `INSTALLMENTS_PURCHASES` | Total amount of purchases made in installments |
| `CASH_ADVANCE` | Cash in advance taken by the user |
| `PURCHASES_FREQUENCY` | How frequently purchases are made (`0` to `1`) |
| `ONEOFF_PURCHASES_FREQUENCY` | Frequency of one-off purchases (`0` to `1`) |
| `PURCHASES_INSTALLMENTS_FREQUENCY` | Frequency of installment purchases (`0` to `1`) |
| `CASH_ADVANCE_FREQUENCY` | Frequency of cash in advance transactions |
| `CASH_ADVANCE_TRX` | Number of transactions made with cash in advance |
| `PURCHASES_TRX` | Number of purchase transactions made |
| `CREDIT_LIMIT` | Credit limit assigned to the user |
| `PAYMENTS` | Total payment amount made by the user |
| `MINIMUM_PAYMENTS` | Minimum payment amount made by the user |
| `PRC_FULL_PAYMENT` | Percentage of full payment paid by the user |
| `TENURE` | Tenure of credit card service for the user |

---

## Methodology

1. **Data Preprocessing & EDA**
   - Standardized column names to lowercase and dropped `cust_id` for modeling.
   - Imputed missing values with column medians and retained natural extreme values (high spenders / high limits) rather than dropping outliers.
   - Conducted univariate distribution checks, bivariate scatter/KDE plots, and correlation heatmap analysis.

2. **Behavioral Feature Engineering**
   - Selected and derived **8** behavioral features focused on spending & payment habits:
     `balance_frequency`, `oneoff_proportion`, `installments_proportion`, `purchases_frequency`, `oneoff_frequency`, `installments_frequency`, `cash_advance_frequency`, and `payments_proportion` (renamed from `prc_full_payment`).
   - Handled division anomalies (`0/0` → `0`, `inf` / out-of-range values sanitized before dimensionality reduction).

3. **Dimensionality Reduction (PCA)**
   - Reduced the 8 behavioral features to **2 principal components (`P1`, `P2`)**, retaining **74.32%** of total variance.

4. **Clustering & Model Selection**
   - Evaluated **K-Means** (`k = 2..10`) using the elbow method, cluster stability across 8 data splits (at `k = 4`), and internal validation metrics.
   - Evaluated **Agglomerative Clustering** across `ward`, `average`, and `complete` linkages (`k = 2..10`).
   - Selected **K-Means (`k = 4`)** for higher cluster cohesion/separation and clearer segment interpretability.

---

## Model Evaluation Results

### Selected Comparison (`k = 4`)

| Model | Clusters | Silhouette Score ↑ | Davies–Bouldin Score ↓ | Calinski–Harabasz Score ↑ |
| :--- | :---: | :---: | :---: | :---: |
| **K-Means (Selected)** | **4** | **0.5948** | 0.6053 | **15,769.97** |
| Agglomerative (Average Linkage) | 4 | 0.5192 | **0.5709** | 7,227.45 |

*Other Agglomerative linkage configurations evaluated:*
- **Ward (`k = 7`)**: Silhouette `0.5812`, Davies–Bouldin `0.6926`, Calinski–Harabasz `17,729.28`
- **Complete (`k = 7`)**: Silhouette `0.5640`, Davies–Bouldin `0.7314`, Calinski–Harabasz `13,769.23`

---

## Customer Segments & Business Strategies

| Cluster | Segment Name | Customers | Mean Balance | Mean Purchases | Mean Cash Advance | Mean Credit Limit | Key Behavior & Recommended Strategy |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | **Balance Spenders** | 2,926 | 1,054.88 | 861.49 | 516.66 | 3,817.93 | Primarily uses one-off payments (~72% of purchase volume) for routine expenses. Offer auto-debit cashback/points, utility-bill partnerships, and fee-free 0% installment conversion for lump-sum bills. |
| **1** | **Money Hoarders** | 2,019 | 1,520.69 | 731.69 | 939.45 | 4,377.90 | Maintains relatively high balances with restrained card spending. Survey demographic/saving motivations and partner with investment platforms for card top-up rewards. |
| **2** | **Potential Customers** | 2,325 | 2,036.47 | 24.23 | 1,827.25 | 4,024.78 | Very low purchase activity and higher cash advance usage; avoids installment interest. Introduce fee-free full-to-installment conversion and investigate interest-aversion barriers. |
| **3** | **Credit Lovers** | 1,680 | 1,851.44 | 2,931.16 | 657.17 | 6,462.49 | Highest overall spenders (~80% via installments) with rare cash advances. Partner with e-commerce/retail brands on 0% installment promos and consider credit limit increases for reliable payers. |

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/pavansai93/credit-card-customer-segmentation.git
   cd credit-card-customer-segmentation
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook credit_card_customer_segmentation.ipynb
   ```
   > **Note:** The notebook was originally authored in Google Colab using `google.colab.files.upload()` to load `Customer Data.csv`. When running locally, place `Customer Data.csv` in the project root and skip the Colab upload cell.
