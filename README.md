# 📊 SQL Practice – WHERE Clause

This repository contains my SQL practice exercises focused on the **WHERE clause**, an essential part of filtering data in SQL queries.

---

## 📌 What This Covers

In this project, I practiced:

* Filtering rows using the `WHERE` clause
* Comparison operators:

  * `=`, `!=`, `>`, `<`, `>=`, `<=`
* Logical operators:

  * `AND`, `OR`, `NOT`
* Pattern matching using:

  * `LIKE`
  * `%` (wildcard for multiple characters)
  * `_` (wildcard for a single character)
* Filtering dates

---

## 📂 File Included

* `where-clause-practice.sql` → Contains all SQL queries for this topic

---

## 🧠 Example Queries

### Filter by exact match

```sql
SELECT *
FROM employee_salary
WHERE first_name = 'Leslie';
```
<img width="1374" height="530" alt="image" src="https://github.com/user-attachments/assets/9908ec4b-aa2b-43a3-a18d-c5420b85fd9f" />

### Filter using comparison operators

```sql
SELECT *
FROM employee_salary
WHERE salary >= 50000;
```
<img width="1314" height="567" alt="image" src="https://github.com/user-attachments/assets/f21c2d6c-e8ac-47b5-b7a8-84c8d5cdb6e9" />

### Using logical operators

```sql
SELECT *
FROM employee_demographics
WHERE birth_date > '1985-01-01'
AND gender = 'male';
```
<img width="1138" height="561" alt="image" src="https://github.com/user-attachments/assets/c43ceda0-8dce-4ddb-b22b-423887adcb90" />

### Using LIKE for pattern matching

```sql
SELECT *
FROM employee_demographics
WHERE first_name LIKE 'A%';
```
<img width="1199" height="548" alt="image" src="https://github.com/user-attachments/assets/f5c6feb4-edcd-47fb-922e-268bb0377442" />

---

## 🎯 Learning Goal

The goal of this project is to build a strong foundation in SQL by understanding how to filter and retrieve specific data efficiently.

---


## 🛠️ Tools Used

* MySQL
* Git & GitHub

---

## 📎 Author

WINNIE NGAMAU
---

## ⭐ Notes

This is part of my journey to becoming proficient in SQL and data analysis. 
