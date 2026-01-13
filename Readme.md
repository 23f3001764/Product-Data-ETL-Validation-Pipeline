# Product Data ETL & Validation Pipeline

This project implements an end‑to‑end **ETL (Extract, Transform, Load) and Data Validation pipeline** for product sales data, along with **Exploratory Data Analysis (EDA) using Pandas in Jupyter Notebook**.

The pipeline is designed to:
- Extract raw sales data (CSV / Kaggle dataset)
- Perform cleaning and validation
- Transform data into analytics‑ready format
- Load the data into a MySQL database
- Perform SQL analytics
- Conduct EDA using Pandas

---

## 📌 Project Architecture

```
Data Source (CSV / Kaggle)
        ↓
Data Cleaning & Validation (Pandas)
        ↓
Data Transformation
        ↓
MySQL Database (df_orders table)
        ↓
SQL Analytics Queries
        ↓
EDA in Jupyter Notebook
```

---

## 📂 Project Structure

```
Product-Data-ETL-Pipeline/
│
├── data/
│   └── orders.csv
│
├── notebooks/
│   └── orders_data_analysis.ipynb
│
├── sql/
│   └── create_tables.sql
│
├── etl_pipeline.py
├── db_connection.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Tech Stack

- **Python 3**
- **Pandas** – Data cleaning & EDA
- **SQLAlchemy** – Database connectivity
- **MySQL** – Data warehouse
- **Jupyter Notebook** – Analysis & visualization
- **Kaggle API** – Dataset extraction

---

## 🧪 ETL Pipeline Steps

### 1️⃣ Extract
- Dataset downloaded from Kaggle
- CSV file loaded into Pandas

```python
import pandas as pd
df = pd.read_csv("orders.csv")
```

---

### 2️⃣ Transform & Validate

Performed using Pandas:
- Null value handling
- Data type conversions
- Date parsing
- Duplicate removal
- Column standardization

Example:

```python
df['order_date'] = pd.to_datetime(df['order_date'])
df = df.drop_duplicates()
df = df.dropna()
```

---

### 3️⃣ Load (MySQL)

```python
from sqlalchemy import create_engine

engine = create_engine("mysql+pymysql://root:password@localhost:3306/retail_db")
df.to_sql("df_orders", engine, if_exists="replace", index=False)
```

---

## 🗄️ Database Schema

```sql
CREATE TABLE df_orders (
    order_id INT PRIMARY KEY,
    order_date DATE,
    ship_mode VARCHAR(20),
    segment VARCHAR(20),
    country VARCHAR(20),
    city VARCHAR(20),
    state VARCHAR(20),
    postal_code VARCHAR(20),
    region VARCHAR(20),
    category VARCHAR(20),
    sub_category VARCHAR(20),
    product_id VARCHAR(50),
    quantity INT,
    discount DECIMAL(7,2),
    sale_price DECIMAL(7,2),
    profit DECIMAL(7,2)
);
```

---

## 📊 Exploratory Data Analysis (EDA)

EDA is performed inside `orders_data_analysis.ipynb` using Pandas.

### ✔ Data Overview

```python
df.head()
df.info()
df.describe()
```

---

### ✔ Missing Value Analysis

```python
df.isnull().sum()
```

---

### ✔ Sales Distribution

```python
df['sale_price'].hist(bins=30)
```

---

### ✔ Top Products

```python
df.groupby('product_id')['sale_price'].sum().sort_values(ascending=False).head(10)
```

---

### ✔ Region-wise Sales

```python
df.groupby('region')['sale_price'].sum().sort_values(ascending=False)
```

---

### ✔ Monthly Sales Trend

```python
df['month'] = df['order_date'].dt.month
df.groupby('month')['sale_price'].sum()
```

---

## 📈 SQL Analytics

Examples:

### Top 5 Products per Region

```sql
WITH cte AS (
    SELECT region, product_id, SUM(sale_price) AS sales
    FROM df_orders
    GROUP BY region, product_id
)
SELECT *
FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY region ORDER BY sales DESC) AS rn
    FROM cte
) A
WHERE rn <= 5;
```

---

### Month-over-Month Growth (2022 vs 2023)

```sql
WITH cte AS (
    SELECT YEAR(order_date) AS year, MONTH(order_date) AS month, SUM(sale_price) AS sales
    FROM df_orders
    GROUP BY YEAR(order_date), MONTH(order_date)
)
SELECT month,
       SUM(CASE WHEN year = 2022 THEN sales ELSE 0 END) AS sales_2022,
       SUM(CASE WHEN year = 2023 THEN sales ELSE 0 END) AS sales_2023
FROM cte
GROUP BY month;
```

---

## ▶️ How to Run

1. Clone repository
2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run ETL pipeline

```bash
python etl_pipeline.py
```

4. Open Jupyter Notebook

```bash
jupyter lab
```

---

## 🚀 Future Enhancements

- Add Airflow orchestration
- Add logging & monitoring
- Add unit tests
- Build Power BI / Tableau dashboard

---

## 👨‍💻 Author

Developed by **Sahil Raj**  
Data Engineer | Analytics Engineer | Python & SQL

---

## ⭐ If you like this project, give it a star on GitHub!

