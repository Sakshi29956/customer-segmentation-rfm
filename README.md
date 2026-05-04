# 👥 RFM Customer Segmentation & CLV Analysis

> End-to-end customer segmentation of 4,000+ customers across ~398K transactions using RFM scoring, 6-tier classification, and Customer Lifetime Value modelling — built with Python, MySQL, and Power BI.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Data Cleaning](#-data-cleaning)
- [SQL Architecture & RFM Modelling](#-sql-architecture--rfm-modelling)
- [CLV Modelling](#-clv-modelling)
- [Key Findings](#-key-findings)
- [Power BI Dashboard](#-power-bi-dashboard)
- [How to Run This Project](#-how-to-run-this-project)
- [Repository Structure](#-repository-structure)
- [About the Author](#-about-the-author)

---

## 📌 Project Overview

Treating all customers the same wastes marketing budget and drives churn. This project builds a complete **customer intelligence pipeline** that segments 4,000+ retail customers into 6 actionable groups using the RFM framework (Recency, Frequency, Monetary), then models 12-month Customer Lifetime Value (CLV) for each segment.

The pipeline moves from raw transactional data → Python cleaning → MySQL RFM scoring → CLV modelling → Power BI dashboard, mirroring the end-to-end workflow a BI or Data Analyst would follow in a real retail or e-commerce business.

---

## ❓ Business Questions

1. Who are our most valuable customers, and what share of revenue do they drive?
2. Which customers are at risk of churning and need immediate re-engagement?
3. How does Customer Lifetime Value differ across segments?
4. Which segment should receive retention offers vs. win-back campaigns vs. VIP rewards?
5. How frequently do customers in each segment purchase per month?

---

## 📂 Dataset

| Detail | Info |
|--------|------|
| **Source** | Kaggle — Retail Insights: A Comprehensive Sales Dataset |
| **Link** | [kaggle.com/datasets/rajneesh231/retail-insights-a-comprehensive-sales-dataset](https://www.kaggle.com/datasets/rajneesh231/retail-insights-a-comprehensive-sales-dataset) |
| **Raw rows** | 541,909 transactions |
| **After cleaning** | 397,884 valid transactions |
| **Customers analysed** | 4,000+ unique customers |
| **Period** | Dec 2010 – Dec 2011 |

> ⚠️ **Note:** The raw dataset (`data.csv`) is not included in this repo. Download it from the Kaggle link above.

### Data Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `InvoiceNo` | VARCHAR | Unique transaction identifier |
| `StockCode` | VARCHAR | Product code |
| `Description` | TEXT | Product name |
| `Quantity` | INT | Units purchased per line item |
| `InvoiceDate` | DATETIME | Date and time of transaction |
| `UnitPrice` | DECIMAL | Price per unit (£) |
| `CustomerID` | VARCHAR | Unique customer identifier |
| `Country` | VARCHAR | Customer country |
| `TotalPrice` | FLOAT | Engineered: `Quantity × UnitPrice` |

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3.x** | Data cleaning, CLV modelling |
| **Pandas** | Data wrangling and transformation |
| **SQLAlchemy** | Python–MySQL connector |
| **MySQL** | RFM scoring with window functions |
| **Power BI** | Interactive dashboard and visualisation |
| **Jupyter Notebook** | Development environment |

---

## 🔄 Project Workflow

```
Raw CSV (541,909 rows × 8 columns)
        │
        ▼
1. Data Cleaning (Python)         ← Remove nulls, filter invalid rows, engineer TotalPrice
        │
        ▼
2. Load to MySQL                  ← orders_raw → orders_clean via SQLAlchemy
        │
        ▼
3. RFM Calculation (SQL)          ← rfm_table: Recency, Frequency, Monetary per customer
        │
        ▼
4. RFM Scoring (SQL)              ← rfm_scores: NTILE(5) window functions → R/F/M scores 1–5
        │
        ▼
5. Segmentation (SQL)             ← rfm_final: 6 business segments via CASE logic
        │
        ▼
6. CLV Modelling (Python)         ← AvgOrderValue × PurchasesPerMonth × 12
        │
        ▼
7. Export & Dashboard (Power BI)  ← final_rfm_output.csv → interactive dashboard
```

---

## 🧹 Data Cleaning

Performed in [`notebook/data_cleaning_imported.ipynb`](notebook/data_cleaning_imported.ipynb).

| Step | Action | Result |
|------|--------|--------|
| Load raw data | `read_csv` with `encoding='ISO-8859-1'` | 541,909 rows |
| Remove null CustomerIDs | `dropna(subset=['CustomerID'])` | −135,080 rows removed |
| Fix CustomerID type | Cast from float to int | Clean integer IDs |
| Fill missing descriptions | `fillna('Unknown')` | 0 nulls remaining |
| Engineer TotalPrice | `Quantity × UnitPrice` | New revenue column |
| Filter invalid Quantity | Remove rows where `Quantity ≤ 0` | Returns/cancellations excluded |
| Filter invalid UnitPrice | Remove rows where `UnitPrice ≤ 0` | Free items excluded |
| **Final clean dataset** | | **397,884 rows, 9 columns** |

Cleaned data exported to MySQL `orders_clean` table via SQLAlchemy.

---

## 🗄 SQL Architecture & RFM Modelling

Schema in [`sql/rfm_database_and_table_creation.sql`](sql/rfm_database_and_table_creation.sql) and scoring in [`sql/rfm_modeling.sql`](sql/rfm_modeling.sql).

The RFM pipeline uses a clean **3-table modular architecture**:

```
orders_clean  →  rfm_table  →  rfm_scores  →  rfm_final
```

### Table 1 — rfm_table: Calculate Raw RFM Metrics

```sql
SET @analysis_date = '2011-12-10';

CREATE TABLE rfm_table AS
SELECT
    CustomerID,
    DATEDIFF(@analysis_date, MAX(InvoiceDate)) AS Recency,
    COUNT(DISTINCT InvoiceNo)                  AS Frequency,
    SUM(TotalPrice)                            AS Monetary
FROM orders_clean
GROUP BY CustomerID;
```

> 📌 **Recency** = days since last purchase. **Frequency** = number of distinct orders. **Monetary** = total spend.

---

### Table 2 — rfm_scores: Score with NTILE Window Functions

```sql
CREATE TABLE rfm_scores AS
SELECT *,
    NTILE(5) OVER (ORDER BY Recency ASC)    AS R_Score,
    NTILE(5) OVER (ORDER BY Frequency DESC) AS F_Score,
    NTILE(5) OVER (ORDER BY Monetary DESC)  AS M_Score
FROM rfm_table;
```

> 📌 `NTILE(5)` distributes customers into 5 equal quantiles (1 = worst, 5 = best). Recency is ordered `ASC` because lower days-since-purchase = more recent = better.

---

### Table 3 — rfm_final: Classify into 6 Business Segments

```sql
CREATE TABLE rfm_final AS
SELECT *,
    CONCAT(R_Score, F_Score, M_Score) AS RFM_Score,
    CASE
        WHEN R_Score = 5 AND F_Score >= 4 THEN 'Champions'
        WHEN F_Score >= 4                 THEN 'Loyal Customers'
        WHEN R_Score >= 4 AND M_Score <= 2 THEN 'Potential'
        WHEN R_Score <= 2 AND F_Score >= 3 THEN 'At Risk'
        WHEN R_Score <= 2                 THEN 'Lost'
        ELSE                                   'Needs Attention'
    END AS Segment
FROM rfm_scores;
```

### Customer Segment Definitions

| Segment | Count | Strategy |
|---------|-------|----------|
| **Champions** | 780 (17.98%) | Reward & upsell |
| **Loyal Customers** | 954 (21.99%) | Loyalty programme |
| **Potential** | 253 | Nurture to convert |
| **At Risk** | 278 (6.41%) | Re-engagement campaign |
| **Lost** | 1,224 (28.22%) | Win-back offer or deprioritise |
| **Needs Attention** | 849 (19.57%) | Personalised nudges |

---

## 📈 CLV Modelling

Performed in [`notebook/rfm_clv.ipynb`](notebook/rfm_clv.ipynb).

**CLV Formula:**
```
CLV_12M = AvgOrderValue × PurchasesPerMonth × 12
```

Where:
- `AvgOrderValue = Monetary / Frequency`
- `ActiveMonths = (LastPurchaseDate − FirstPurchaseDate) / 30` (clipped to minimum 1)
- `PurchasesPerMonth = Frequency / ActiveMonths`

---

## 💡 Key Findings

- 🏆 **Champions (780 customers, 17.98%)** generate the highest revenue concentration despite being less than 1 in 5 customers — a classic Pareto pattern
- 💀 **Lost customers are the largest segment** — 1,224 customers (28.22%) have not purchased recently, representing a major churn problem
- 💰 **Potential segment has the highest avg CLV (£8,405)** — recent but infrequent buyers with the most room to grow
- 📉 **At Risk customers (278)** were once frequent buyers — targeted win-back campaigns could recover significant revenue
- 🛒 **Purchase frequency is similar across all segments** (0.9–1.2/month) — recency and monetary value are the true differentiators
- 📊 **Total revenue: £8.91M** across 4K customers with avg monetary value of £2.05K per customer

---

## 📊 Power BI Dashboard

![Customer Segmentation Dashboard](reports/customer-segmentation-analysis_dashboard.jpg)

The interactive dashboard ([`reports/customer-segmentation-analysis_dashboard.pbix`](reports/customer-segmentation-analysis_dashboard.pbix)) shows:

| Visual | Description |
|--------|-------------|
| KPI Cards | Total Customers (4K), Revenue (£8.91M), Avg Recency, Frequency, Monetary |
| Donut Chart | Customer Distribution by Segment |
| Bar Chart | Total Revenue by Segment |
| Bar Chart | Average CLV by Segment |
| Scatter Plot | Recency vs Frequency Segment Classification |
| Heatmap | RFM Score distribution matrix |
| Bar Chart | Average Purchases Per Month by Segment |

> 📂 Open the `.pbix` file in Power BI Desktop to explore the interactive version.

---

## ▶️ How to Run This Project

### Prerequisites
- Python 3.x + Jupyter Notebook
- MySQL Server running locally
- Power BI Desktop (for dashboard)

### Step 1 — Set up MySQL database
```bash
# Run in MySQL Workbench
sql/rfm_database_and_table_creation.sql
```

### Step 2 — Install Python dependencies
```bash
pip install -r requirements.txt
```

### Step 3 — Download the dataset
Download `data.csv` from [Kaggle](https://www.kaggle.com/datasets/rajneesh231/retail-insights-a-comprehensive-sales-dataset) and place it in the project root folder.

### Step 4 — Run data cleaning notebook
```bash
jupyter notebook notebook/data_cleaning_imported.ipynb
```
> Update the MySQL connection string with your own credentials before running.

### Step 5 — Run RFM SQL modelling
Run [`sql/rfm_modeling.sql`](sql/rfm_modeling.sql) in MySQL Workbench — creates `rfm_table`, `rfm_scores`, and `rfm_final`.

### Step 6 — Run CLV modelling notebook
```bash
jupyter notebook notebook/rfm_clv.ipynb
```
Reads from `rfm_final`, calculates CLV, exports `data/final_rfm_output.csv`.

### Step 7 — Explore the dashboard
Open [`reports/customer-segmentation-analysis_dashboard.pbix`](reports/customer-segmentation-analysis_dashboard.pbix) in Power BI Desktop.

---

## 📁 Repository Structure

```
customer-segmentation-rfm/
│
├── README.md                                         ← Project documentation (you are here)
├── requirements.txt                                  ← Python dependencies
│
├── notebook/
│   ├── data_cleaning_imported.ipynb                  ← Step 1: Clean raw data, load to MySQL
│   └── rfm_clv.ipynb                                 ← Step 2: CLV modelling, export final CSV
│
├── sql/
│   ├── rfm_database_and_table_creation.sql           ← MySQL schema setup
│   └── rfm_modeling.sql                              ← RFM scoring & segmentation queries
│
├── data/
│   └── final_rfm_output.csv                          ← Final output: RFM scores + CLV per customer
│
└── reports/
    ├── customer-segmentation-analysis_dashboard.jpg  ← Dashboard screenshot
    ├── customer-segmentation-analysis_dashboard.pbix ← Power BI interactive dashboard
    └── customer-segmentation-analysis.pdf            ← Project report (PDF)
```

---

## 👩‍💻 About the Author

**Sakshi Tiwari** — Data & BI Analyst
📍 Essen, Germany | 🎓 MSc Web & Data Science, Koblenz University

Detail-oriented analyst with 3+ years of experience in global business development, banking, and IT. Skilled in building end-to-end data pipelines, Power BI dashboards, and SQL analytics.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/sakshi-tiwari-362652188)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
Data sourced from [Kaggle](https://www.kaggle.com/datasets/rajneesh231/retail-insights-a-comprehensive-sales-dataset).

---

*If you found this project useful or have suggestions, feel free to open an issue or connect on LinkedIn!*
