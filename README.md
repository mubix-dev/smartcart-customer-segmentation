# 🛒 SmartCart – Customer Segmentation with Unsupervised Learning

Segmenting 2,240 e-commerce customers into actionable groups using **K-Means** and **Agglomerative Clustering**, so marketing can stop treating every customer the same.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

---

## 📌 Problem Statement

SmartCart is a growing e-commerce platform that currently runs **generic marketing campaigns for all customers**. This leads to wasted marketing spend, missed chances to retain high-value customers, and late detection of customers at risk of churning.

**Goal:** build a customer segmentation system that groups customers by purchasing behaviour, engagement and demographics, to support personalised marketing and retention strategies.

---

## 📊 Dataset

- **2,240 customers × 22 attributes**
- **Demographics:** Year_Birth, Education, Marital_Status, Income, Kidhome, Teenhome, Dt_Customer
- **Spending (per category):** Wines, Fruits, Meat, Fish, Sweets, Gold
- **Purchase channels:** Deals, Web, Catalog, Store purchases, Web visits per month
- **Engagement:** Recency, Complain, Response

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[("📂 smartcart_customers.csv<br/>2,240 customers × 22 attributes")] --> B

    subgraph PREP["🧹 Data Preparation"]
        B["Data Cleaning<br/>Median-fill 24 missing Income values"]
        C["Feature Engineering<br/>Age · Customer_Tenure_Days · Total_spending · Total_Children · Education groups"]
        D["Drop Columns<br/>ID, Year_Birth, Marital_Status, Kidhome, Teenhome, Dt_Customer, 6 Mnt* columns"]
        E["Outlier Removal<br/>Age < 90 · Income < 600k → 2,236 customers"]
        B --> C --> D --> E
    end

    subgraph PRE["⚙️ Preprocessing"]
        F["One-Hot Encoding<br/>Education"]
        G["StandardScaler"]
        H["PCA<br/>3 components"]
        F --> G --> H
    end

    subgraph K["🔢 Choosing K"]
        I["Elbow Method<br/>WCSS + KneeLocator"]
        J["Silhouette Score<br/>K = 2 … 10"]
        I --> KK{{"K = 4"}}
        J --> KK
    end

    subgraph CL["🤖 Clustering"]
        L["K-Means"]
        M["Agglomerative Clustering<br/>Ward linkage"]
    end

    subgraph OUT["📊 Insights"]
        N["Cluster Profiling<br/>Income · Spending · Children · Channels"]
        O1["💎 Premium Customers"]
        O2["🏷️ Deal-Seeking Families"]
        O3["👀 Engaged Browsers"]
        O4["🌱 Budget Customers"]
        P["🎯 Targeted Marketing & Retention Strategy"]
        N --> O1 & O2 & O3 & O4 --> P
    end

    E --> F
    G --> I
    H --> J
    H --> L & M
    KK --> L & M
    L & M --> N
```

<p align="center">
  🔗 <b>GitHub:</b> <a href="https://github.com/mubix-dev">github.com/mubix-dev</a>
</p>

### 1. Data Cleaning
- Filled 24 missing `Income` values with the median

### 2. Feature Engineering
| New Feature | Logic |
|---|---|
| `Age` | Current year − Year_Birth |
| `Customer_Tenure_Days` | Days since the customer joined (relative to the latest join date) |
| `Total_spending` | Sum of all 6 product-category spends |
| `Total_Children` | Kidhome + Teenhome |
| `Education` (grouped) | Basic / 2n Cycle → Undergraduate, Graduation → Graduate, Master / PhD → Postgraduate |

### 3. Outlier Removal
- Removed unrealistic ages (≥ 90) and an extreme income outlier (≥ 600k), leaving **2,236 customers**

### 4. Preprocessing
- One-hot encoding for `Education`
- `StandardScaler` for feature scaling
- **PCA (3 components)** for visualisation and clustering

### 5. Choosing the Number of Clusters
- **Elbow Method** (automated with `KneeLocator`): suggested **K = 4**
- **Silhouette Score**: checked for K = 2 to 10
- Picked **K = 4** as the best balance between cluster quality and business usefulness

### 6. Clustering
- **K-Means** (K = 4)
- **Agglomerative Clustering** (Ward linkage, K = 4)
- Clusters visualised in 3D PCA space

---

## 🎯 Results – Customer Segments

| Cluster | Customers | Avg Income | Avg Spending | Avg Children | Web Visits / Month | Deal Purchases | Segment |
|---|---|---|---|---|---|---|---|
| 0 | 633 | ~74.7k | ~1,272 | 0.3 | 3.0 | 1.4 | 💎 **Premium Customers** |
| 2 | 534 | ~55.2k | ~687 | 1.1 | 5.8 | 3.5 | 🏷️ **Deal-Seeking Families** |
| 1 | 527 | ~43.6k | ~282 | 1.3 | 6.4 | 2.8 | 👀 **Engaged Browsers** |
| 3 | 542 | ~30.3k | ~62 | 1.2 | 6.6 | 1.8 | 🌱 **Budget / Low-Value Customers** |

### 💡 Business Recommendations
- **Premium Customers:** high income, high spend, few children. Offer loyalty programs, early access and premium products to **retain** them.
- **Deal-Seeking Families:** mid income, the heaviest discount users. Send **targeted promotions** and family bundles.
- **Engaged Browsers:** visit the website often but spend relatively little. Use **conversion** tactics such as cart reminders and personalised recommendations.
- **Budget / Low-Value Customers:** lowest income and spend. Use **low-cost reactivation** campaigns and entry-level offers.

---

## 🛠️ Tech Stack

- **Python**
- **Pandas**: data manipulation
- **Matplotlib & Seaborn**: visualisation
- **Scikit-learn**: StandardScaler, OneHotEncoder, PCA, KMeans, AgglomerativeClustering, silhouette_score
- **Kneed**: automatic elbow detection

---

## 📁 Project Structure

```
smartcart-customer-segmentation/
├── solution.ipynb             # Full analysis notebook
├── smartcart_customers.csv    # Dataset
├── requirements.txt           # Dependencies
└── README.md
```

---

## 🚀 How to Run

```bash
git clone https://github.com/mubix-dev/smartcart-customer-segmentation.git
cd smartcart-customer-segmentation
pip install -r requirements.txt
jupyter notebook solution.ipynb
```

---

## 🔮 Future Improvements
- Cluster on more PCA components (to explain 80–90% of the variance) instead of 3
- Try DBSCAN and Gaussian Mixture Models
- Build RFM (Recency, Frequency, Monetary) features
- Deploy as a Streamlit app that assigns new customers to a segment

---

## 👤 Author

**Mubeen Khan**
🔗 [LinkedIn](https://www.linkedin.com/in/mubix-dev/) · [GitHub](https://github.com/mubix-dev)

⭐ If you found this project useful, consider giving it a star!
