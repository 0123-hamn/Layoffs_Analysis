# **Layoffs Dataset – Data Cleaning & Exploratory Data Analysis (EDA)**

This project contains SQL-based data cleaning and exploratory data analysis performed on a global layoffs dataset. The goal is to clean, standardize, prepare, and analyze workforce layoff data to derive meaningful insights.

---

## **📂 Project Files**

* **layoffs.csv** – Raw dataset containing global layoffs
* **Data_Cleaning.sql** – Full SQL script for cleaning, formatting, and transforming the dataset 
* **EDA.sql** – SQL script containing exploratory data analysis queries to extract insights from the cleaned data 

---

## **🧹 1. Data Cleaning Steps**

The **Data_Cleaning.sql** script performs the full pipeline of cleaning:

### **✔ Duplicate Removal**

* Created a staging table and identified duplicates using `ROW_NUMBER()`
* Removed duplicate rows safely using CTE-based deletion

### **✔ Standardization**

* Fixed inconsistent values (industry, country, crypto naming issues)
* Trimmed trailing symbols from country names
* Converted blank industries to NULL and auto-filled missing values using self-join
* Fixed date formats using `STR_TO_DATE()` and converted column to `DATE` type

### **✔ Handling Nulls**

* Kept meaningful NULLs (e.g., `total_laid_off`, `percentage_laid_off`)
* Removed rows that had **no useful information** (both metrics NULL)

### **✔ Final Clean Table**

After cleaning:

* All duplicates removed
* Industry and country standardized
* Date type converted
* Dataset ready for EDA

---

## **📊 2. Exploratory Data Analysis (EDA)**

The **EDA.sql** script answers major analytical questions.

### **🔹 Maximum Layoffs**

Finds the highest single-layoff event.

### **🔹 Full Layoffs (100%)**

Identifies companies that completely shut down (percentage_laid_off = 1).

### **🔹 Top Companies by Layoffs**

* Largest single layoffs
* Companies with the most total layoffs

### **🔹 Layoffs by Geography**

* Top countries
* Top locations (cities)

### **🔹 Industry Insights**

Which industries were hit hardest?

### **🔹 Company Rankings by Year**

Uses window functions:

* `DENSE_RANK()`
* Finds top 3 companies with most layoffs each year

### **🔹 Rolling Monthly Layoffs**

Produced using:

```sql
SUM(total_laid_off) OVER (ORDER BY dates)
```

Shows trend of layoffs increasing month-by-month.

---

## **📈 Key Insights Identified**

Some findings based on queries:

* Certain industries like **Tech, Retail, and Crypto** were hit hardest.
* Some companies experienced **100% layoffs**, indicating shutdown.
* Layoffs peaked in certain years/months (trend visible in rolling totals).
* Countries like **United States** had the largest cumulative layoffs.

---

## **🔧 Technologies Used**

* **MySQL**
* SQL Window Functions
* Common Table Expressions (CTEs)
* Data Cleaning & EDA using pure SQL

---

## **🚀 How to Use This Project**

1. Import `layoffs.csv` into your SQL database
2. Run `Data_Cleaning.sql` to prepare the dataset
3. Run `EDA.sql` to generate insights and analytics
4. Use results for dashboards in Power BI/Tableau if needed

---

## **📜 Author**

**Hemanta Ghosh**
SQL | Data Analytics | Machine Learning

---

