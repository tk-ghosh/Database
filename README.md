# Organ Bank Management System

A relational database project developed for the **Introduction to Database** course (Summer 2022-2023, Section G) at **American International University Bangladesh (AIUB)**.

## 📋 Overview

The Organ Bank Management System is designed to manage organ donation operations for **Life Angel Organ Bank**. It provides a structured Oracle 10g database solution for storing and managing information about donors, organs, hospitals, patients, payments, workers, and managers. The system follows a normalized relational model to ensure data integrity and efficient querying.

## 🧱 Database Schema

The database consists of **13 tables** after full normalization to **3NF (Third Normal Form)**:

| Table | Description | Primary Key |
|-------|-------------|-------------|
| `ADDRESS` | City and country references | `CITY` |
| `BLOOD` | Blood type catalog | `BLOOD_ID` |
| `ORGAN_BANK` | Organ bank branches | `OB_ID` |
| `STORES` | Organs stored at each bank | `O_ID` |
| `DONATES` | Records of organ donations | `O_ID` |
| `DONAR` | Donor personal information | `D_ID` |
| `ORDERS` | Hospital order records | `H_ORDER_ID` |
| `WORKERS` | Receptionist/worker details | `R_ID` |
| `RECIVES` | Donor registration by workers | `R_ID` |
| `DELIVERS` | Organ delivery to patients | `H_ORDER_ID` |
| `PATIENT` | Patient information | `P_ID` |
| `HAS` | Payment records | Composite |
| `MANAGED` | Manager assignment per bank | Composite |

## 🔗 Entity Relationships

- **ORGAN_BANK** → **STORES**: One bank stores many organs
- **ORGAN_BANK** → **ORDERS**: One bank receives many hospital orders
- **ORGAN_BANK** → **WORKERS**: One bank employs many workers
- **ORGAN_BANK** → **MANAGED**: Each bank is managed by a manager
- **DONAR** → **DONATES**: One donor can donate many organs
- **DONAR** → **RECIVES**: Donors register through receptionists
- **HOSPITAL/ORDERS** → **DELIVERS**: Hospitals deliver organs to patients
- **PATIENT** → **HAS**: Patients have payment records

## 🗃️ Normalization Process

All entities were normalized from **UNF (Unnormalized Form)** through **1NF**, **2NF**, and finally to **3NF** to eliminate redundancy and ensure data integrity:

- **UNF → 1NF**: Removed repeating groups
- **1NF → 2NF**: Removed partial dependencies
- **2NF → 3NF**: Removed transitive dependencies

## 💻 SQL Implementation

### Tables Created

```sql
-- Address reference table
CREATE TABLE ADDRESS (CITY VARCHAR(15) PRIMARY KEY, COUNTRY VARCHAR(80));

-- Blood type catalog
CREATE TABLE BLOOD (BLOOD_ID NUMBER(5), BLOOD_TYPE VARCHAR(5));

-- Organ bank branches
CREATE TABLE ORGAN_BANK (OB_ID NUMBER(5) PRIMARY KEY, OB_NAME VARCHAR(90), CITY VARCHAR(15));

-- Organs stored
CREATE TABLE STORES (O_ID NUMBER(5) PRIMARY KEY, O_DATE DATE, O_TYPE VARCHAR(80), BLOOD_ID NUMBER(5), OB_ID NUMBER(5));

-- Donation records
CREATE TABLE DONATES (O_ID NUMBER(5) PRIMARY KEY, O_DATE DATE, O_TYPE VARCHAR(80), BLOOD_ID NUMBER(5), D_ID NUMBER(5));

-- Donor details
CREATE TABLE DONAR (D_ID NUMBER(5) PRIMARY KEY, D_NAME VARCHAR(80), D_AGE VARCHAR(5), BLOOD_ID NUMBER(5), D_PHONE VARCHAR(11), D_GENDER VARCHAR(6), CITY VARCHAR(10));

-- Hospital orders
CREATE TABLE ORDERS (H_ORDER_ID NUMBER(5) PRIMARY KEY, H_ORDER_TYPE VARCHAR(80), H_NAME VARCHAR(80), H_PHONE VARCHAR(11), OB_ID NUMBER(5), CITY VARCHAR(5));

-- Workers / Receptionists
CREATE TABLE WORKERS (R_ID NUMBER(5) PRIMARY KEY, R_NAME VARCHAR(80), R_PHONE VARCHAR(11), CITY VARCHAR(15), OB_ID NUMBER(5));

-- Donor registration records
CREATE TABLE RECIVES (R_ID NUMBER(5) PRIMARY KEY, R_NAME VARCHAR(80), R_PHONE VARCHAR(11), CITY VARCHAR(15), D_ID NUMBER(5));

-- Organ delivery records
CREATE TABLE DELIVERS (H_ORDER_ID NUMBER(5) PRIMARY KEY, H_NAME VARCHAR(80), H_PHONE VARCHAR(11), H_ORDER_TYPE VARCHAR(80), CITY VARCHAR(15), P_ID NUMBER(5));

-- Patient details
CREATE TABLE PATIENT (P_ID NUMBER(5) PRIMARY KEY, P_NAME VARCHAR(90), P_PHONE VARCHAR(20));

-- Payment records
CREATE TABLE HAS (PAYMENT_ID NUMBER(5), PYMENT_AMMOUNT NUMBER(7), P_ID NUMBER(5));

-- Manager assignments
CREATE TABLE MANAGED (M_ID NUMBER(5), M_NAME VARCHAR(80), M_PHONE VARCHAR(11), M_EMAIL VARCHAR(89), CITY VARCHAR(15), OB_ID NUMBER(5));
```

### Sample Data Insertion

Each table is populated with sample records including:
- **5 cities** (Rajshahi, Dhaka, Khulna, Sylhet, Jassore)
- **5 blood types** (O+, B+, AB+, A+, etc.)
- **5 organ banks** with associated organs (Eye, Kidney, Heart)
- **5 donors** with personal details
- **5 patients** with payment records
- Hospital orders and delivery records

## 🔍 Query Examples

### Basic Queries
```sql
-- Filter by city
SELECT * FROM ADDRESS WHERE CITY = 'Dhaka';

-- Exclusion filter
SELECT O_ID, O_TYPE, O_DATE FROM STORES WHERE O_TYPE NOT IN ('Heart');
```

### Aggregate Functions
```sql
-- Min & Max payment amounts
SELECT MIN(PYMENT_AMMOUNT), MAX(PYMENT_AMMOUNT) FROM HAS;

-- Average payment
SELECT AVG(PYMENT_AMMOUNT) AS AVAREGE FROM HAS;
```

### Subqueries (Single & Multiple Row)
```sql
-- Find donors older than a specific donor
SELECT D_ID "DONAR ID", D_AGE "AGE", BLOOD_ID, D_GENDER "GENDER"
FROM DONAR
WHERE D_AGE > (SELECT D_AGE FROM DONAR WHERE D_ID = 2156);

-- Multiple row comparison
SELECT P_NAME, P_PHONE, P_ID
FROM PATIENT
WHERE P_ID < ANY (SELECT P_ID FROM PATIENT WHERE P_NAME = 'Asnir')
  AND P_NAME <> 'Asnir';
```

### Joins
```sql
-- Inner join between ORGAN_BANK and WORKERS
SELECT OB.OB_ID, OB.CITY, R.R_ID, R.R_NAME
FROM ORGAN_BANK OB, WORKERS R
WHERE OB.OB_ID = R.OB_ID;

-- Outer join
SELECT OB.OB_ID, OB.CITY, R.R_ID, R.R_NAME
FROM ORGAN_BANK OB, WORKERS R
WHERE OB.OB_ID (+) = R.OB_ID;
```

### Views
```sql
CREATE VIEW AREA AS
SELECT H_ORDER_ID, H_NAME, CITY
FROM DELIVERS
WHERE CITY = 'Dhaka';
```

## 🛠️ Technologies Used

- **Oracle 10g Database** — Relational database management system
- **SQL (DDL, DML, DQL)** — Data definition, manipulation, and querying

## 👥 Contributors

| Name | ID |
|------|----|
| Md. Emran Nazir Efty | 22-47802-2 |
| Tutul Kumar Gosh | 22-47813-2 |
| Sayfullah Al Mansur Sayem | 21-45431-3 |

**Supervised by:** Md. Sajid Bin Faisal

## 📁 Project Structure

```
├── Organ-Bank-Management-System.pdf   -- Full project report
├── README.md                          -- This file
```

## 🎓 Course Information

- **Course:** Introduction to Database
- **Semester:** Summer 2022-2023
- **Section:** G
- **University:** American International University Bangladesh (AIUB)
- **Faculty:** Faculty of Science & Technology
