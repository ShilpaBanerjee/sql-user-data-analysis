# SQL User Data Analysis Project

## 📌 Project Overview

This project demonstrates practical **SQL data analysis** skills using a real-world style user dataset. The goal is to clean, analyze, and extract insights from CSV data using **PostgreSQL**, applying both fundamental and intermediate SQL concepts commonly used in data analyst roles.

The dataset contains mock user information such as names, email addresses, gender, and IP addresses.

---

## 📂 Dataset Information

**File:** `MOCK_DATA.csv`
**Records:** User-level data

**Columns:**

* `id`
* `first_name`
* `last_name`
* `email`
* `gender`
* `ip_address`

---

## 🛠 Tools & Technologies

* **Database:** PostgreSQL
* **Language:** SQL
* **Environment:** pgAdmin, macOS Terminal

---

## 🎯 Key Objectives

* Import CSV data into PostgreSQL
* Perform data validation and cleaning
* Analyze user information using SQL queries
* Apply string functions and aggregations
* Use window functions and views for reporting

---

## 🧠 SQL Concepts Used

* `SELECT`, `WHERE`, `ORDER BY`
* `COUNT(*)`, `GROUP BY`, `HAVING`
* String functions: `LOWER()`, `SUBSTRING()`, `POSITION()`
* Pattern matching using `LIKE`
* Window functions: `ROW_NUMBER()`
* Views using `CREATE VIEW`
* CSV import using `\copy`

---

## 📊 Business Questions Answered

### 1. Total number of users

```sql
SELECT COUNT(*) FROM mock_data;
```

### 2. Count users by email domain

```sql
SELECT
  SUBSTRING(email FROM POSITION('@' IN email) + 1) AS domain,
  COUNT(*) AS total_users
FROM mock_data
GROUP BY domain
ORDER BY total_users DESC;
```

### 3. Users whose email contains their first name

```sql
SELECT first_name, email
FROM mock_data
WHERE LOWER(email) LIKE '%' || LOWER(first_name) || '%';
```

### 4. Users with the same first and last name

```sql
SELECT id, first_name, last_name, email
FROM mock_data
WHERE LOWER(first_name) = LOWER(last_name);
```

### 5. Assign row numbers using a window function

```sql
SELECT
  id,
  first_name,
  last_name,
  ROW_NUMBER() OVER (ORDER BY id) AS row_num
FROM mock_data;
```

### 6. Create a reusable view for reporting

```sql
CREATE VIEW user_full_names AS
SELECT
  id,
  first_name || ' ' || last_name AS full_name,
  email
FROM mock_data;
```

---

## 📈 Key Learnings

* Handling real-world CSV import issues
* Writing readable and optimized SQL queries
* Using string manipulation for data quality checks
* Applying window functions without losing row-level detail
* Creating reusable SQL components using views

---

## 🚀 How to Run This Project

1. Create a PostgreSQL database
2. Create the `mock_data` table
3. Import the CSV file using `\copy`
4. Execute the SQL queries provided above

---

## 📬 Contact

Feel free to connect with me on **LinkedIn** or explore my other projects on **GitHub**.

---

⭐ *This project is part of my SQL learning and portfolio development journey.*
