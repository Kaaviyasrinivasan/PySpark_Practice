# ⚡ PySpark Learning Journey - Day 1: DataFrame Transformations

---

## 🗂️ Project Overview

This notebook contains my **Day 1 hands-on practice of PySpark** using **Databricks Community Edition**. It covers core DataFrame transformations and operations using a custom Employee dataset built from scratch with a defined schema.

The goal is to build a strong foundation in PySpark by practicing real transformation techniques used in Data Engineering roles.

---

## 🎯 Objectives

- Create a PySpark DataFrame manually with a defined schema
- Practice core transformations: `select`, `filter`, `withColumn`, `groupBy`
- Apply single and multiple filter conditions
- Use `when()` and `col()` for conditional column creation
- Perform aggregations using `groupBy` with `avg()` and `count()`

---

## 📋 Dataset Details

A custom **Employee Dataset** was created with **10 records** and **8 attributes**:

| Column | Data Type | Description |
|---|---|---|
| emp_id | Integer | Unique Employee ID |
| name | String | Employee Name |
| department | String | Department (IT, HR, Finance, Sales) |
| designation | String | Job Title |
| salary | Double | Annual Salary |
| age | Integer | Employee Age |
| joining_date | String | Date of Joining |
| is_active | Boolean | Employment Status |

---

## 🔧 Concepts Practiced

### 1️⃣ SparkSession & Schema Definition
- Created `SparkSession` using `SparkSession.builder`
- Defined schema using `StructType` and `StructField` with typed columns

### 2️⃣ select() — Column Selection
- Selected specific columns: `name`, `department`, `salary`

### 3️⃣ filter() — Row Filtering
- **Single condition** → Filter IT department employees
- **Single condition** → Filter employees with salary > 70,000
- **Multiple conditions** → IT department AND salary > 70,000 combined with `&`
- **Boolean filter** → Active employees using `is_active == True`
- **Numeric filter** → Employees aged above 35

### 4️⃣ withColumn() + when() — Conditional Column
- Added new column `experience_level` using salary-based conditions:
  - Salary > 90,000 → **Senior**
  - Salary > 70,000 → **Mid**
  - Otherwise → **Junior**

### 5️⃣ groupBy() + agg() — Aggregations
- **Average salary** per department → ordered by highest avg salary
- **Employee count** per department

---

## 🛠️ Tools & Technologies

- **Platform:** Databricks Community Edition
- **Language:** Python (PySpark)
- **Library:** `pyspark.sql`, `pyspark.sql.functions`, `pyspark.sql.types`

---

## 📁 File Structure
---

## 🚀 How to Run

1. Sign up at [Databricks Community Edition](https://community.cloud.databricks.com/)
2. Create a new cluster
3. Import the `.ipynb` notebook
4. Attach to cluster and click **Run All**

---

## 📌 Key Learnings

- Schema must be defined with correct data types to avoid runtime errors
- Multiple filter conditions require **parentheses** around each condition with `&` or `|`
- `withColumn()` does not modify the original DataFrame — it returns a new one
- `groupBy()` must always be followed by an aggregation function like `agg()`, `count()`, `avg()`

---

*📅 Practice Date: June 2026 | Platform: Databricks Community Edition*
