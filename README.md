# Healthcare Database Analysis — SQL

## 📌 Project Overview

This project is a **relational healthcare database** built using **MySQL** to practice SQL queries and perform healthcare-related data analysis.

The database contains information about **departments, doctors, patients, and appointments**. It demonstrates SQL concepts from basic data retrieval to advanced analytical queries using **JOINs, GROUP BY, HAVING, subqueries, and window functions**.

---

## 🎯 Project Objectives

* Design a relational healthcare database
* Create tables with Primary Keys and Foreign Keys
* Insert and manage healthcare-related data
* Retrieve and filter data using SQL
* Perform aggregation and grouping
* Combine data using different JOIN operations
* Use subqueries for analytical questions
* Apply window functions for ranking and analysis
* Generate useful healthcare reports

---

## 🗂️ Database Structure

The project contains four main tables:

### 1. Departments

Stores information about hospital departments.

| Column         | Description          |
| -------------- | -------------------- |
| DepartmentID   | Unique department ID |
| DepartmentName | Name of department   |
| FloorNo        | Department floor     |

### 2. Doctors

Stores information about doctors.

| Column       | Description                   |
| ------------ | ----------------------------- |
| DoctorID     | Unique doctor ID              |
| DoctorName   | Doctor name                   |
| DepartmentID | Department assigned to doctor |
| Experience   | Years of experience           |
| Salary       | Doctor salary                 |

### 3. Patients

Stores patient information.

| Column      | Description          |
| ----------- | -------------------- |
| PatientID   | Unique patient ID    |
| PatientName | Patient name         |
| Gender      | Patient gender       |
| Age         | Patient age          |
| City        | Patient city         |
| Phone       | Patient phone number |

### 4. Appointments

Stores appointment information.

| Column          | Description           |
| --------------- | --------------------- |
| AppointmentID   | Unique appointment ID |
| PatientID       | Related patient       |
| DoctorID        | Related doctor        |
| AppointmentDate | Appointment date      |
| Status          | Appointment status    |

---

## 🔗 Database Relationships

```text
Departments
     |
     | 1
     |
     | Many
Doctors
     |
     | 1
     |
     | Many
Appointments
     |
     | Many
     |
Patients
```

* `Doctors.DepartmentID` → `Departments.DepartmentID`
* `Appointments.DoctorID` → `Doctors.DoctorID`
* `Appointments.PatientID` → `Patients.PatientID`

---

## 🛠️ SQL Concepts Covered

### Basic SQL

* `CREATE DATABASE`
* `CREATE TABLE`
* `INSERT INTO`
* `SELECT`
* `WHERE`
* `ORDER BY`

### Aggregate Functions

* `COUNT()`
* `SUM()`
* `AVG()`
* `MAX()`
* `MIN()`

### Grouping

* `GROUP BY`
* `HAVING`

### JOINs

* `INNER JOIN`
* `LEFT JOIN`
* `RIGHT JOIN`
* Full Outer Join simulation using `UNION`

### Subqueries

* Highest salary
* Salary above average
* Average appointments per doctor

### Window Functions

* `RANK()`
* `DENSE_RANK()`
* `ROW_NUMBER()`

---

## 📊 Analysis Examples

The project includes queries to answer questions such as:

* Which doctors earn more than ₹100,000?
* Which doctors have more than 10 years of experience?
* What is the average doctor salary?
* How many patients live in each city?
* What is the average patient age by city?
* How many doctors work in each department?
* Which departments have an average salary above ₹120,000?
* What is the highest-paid doctor?
* Which doctors earn above the overall average salary?
* How are doctors ranked according to salary?
* How many appointments are completed, pending, or cancelled?

---

## 📁 Project Structure

```text
Healthcare-SQL-Analysis/
│
├── HealthcareDB.sql
└── README.md
```

---

## 🚀 How to Run the Project

### Step 1: Install MySQL

Install MySQL Server and MySQL Workbench.

### Step 2: Open the SQL file

Open:

```text
HealthcareDB.sql
```

in MySQL Workbench.

### Step 3: Execute the script

Run the complete SQL script.

The script will:

1. Create `HealthcareDB`
2. Create the four tables
3. Add Primary Keys and Foreign Keys
4. Insert departments
5. Insert doctors
6. Insert patients
7. Insert appointments
8. Execute analytical SQL queries

### Step 4: Select the database

```sql
USE HealthcareDB;
```

---

## 💡 Key Learning Outcomes

Through this project, I practiced:

* Relational database design
* Primary and Foreign Keys
* Data filtering
* Data aggregation
* Group-based analysis
* Multi-table JOINs
* Nested queries
* Ranking using window functions
* Healthcare data reporting

---

## 👨‍💻 Author

**Balvant Singh**

B.Tech CSE — Artificial Intelligence

Skills: **SQL | MySQL | Python | Pandas | Excel | Power BI | Data Analytics**

---

## ⭐ Project Highlights

This project demonstrates my ability to work with **relational databases and SQL-based data analysis**, progressing from basic queries to advanced SQL techniques such as **subqueries and window functions**.
