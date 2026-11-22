# Basic SQL – Database Query & Data Analysis

A practical SQL learning repository covering fundamental to intermediate SQL concepts through a relational database case study. This project focuses on database creation, data manipulation, data retrieval, table relationships, joins, aggregations, conditional logic, and basic data analysis.

## 📌 Project Overview

This repository documents my journey in learning and practicing SQL, using a simple **Bookstore Database Management System** as a practical case study.

The project simulates a bookstore database consisting of books, publishers, and authors. Through this dataset, various SQL queries are implemented to retrieve information, analyze inventory, calculate sales, and generate commission reports.

The primary objective is to develop a solid understanding of SQL fundamentals and build practical skills for database management and data analysis.

## 🎯 Learning Objectives

By completing this project, you can practice:

- Creating databases and relational tables.
- Defining Primary Keys and Foreign Keys.
- Inserting and managing records.
- Retrieving data using `SELECT`.
- Filtering records using `WHERE`, `LIKE`, and comparison operators.
- Sorting data using `ORDER BY`.
- Combining tables using `INNER JOIN`.
- Performing calculations using aggregate functions.
- Grouping data using `GROUP BY`.
- Applying conditional logic using `CASE WHEN`.
- Updating existing records using `UPDATE`.
- Analyzing bookstore inventory and sales performance.

## 🛠️ Tools & Technologies

| Tools | Purpose |
|---|---|
| MySQL | Relational database management |
| MySQL Workbench | SQL query execution and database visualization |
| SQL | Database creation, manipulation, and analysis |

**SQL Compatibility:** This project primarily uses MySQL 8.0 syntax. Most queries can also be adapted for PostgreSQL.

---

## 🗄️ Database Design

The project uses a relational database named `belajar_query` with three main tables.

### Database Relationship

- `TB_BUKU`: Stores book information.
- `TB_PENERBIT`: Stores publisher information.
- `TB_PENGARANG`: Stores author information.

Each book is associated with one publisher and one author.

### Entity Relationship Diagram (ERD)

```text
+------------------+
|   TB_PENERBIT    |
+------------------+
| PK ID_PENERBIT   |
|    NAMA_PENERBIT |
|    ALAMAT        |
|    TELPON        |
+------------------+
         |
         | 1
         |
         | N
+------------------+
|     TB_BUKU      |
+------------------+
| PK ID_BUKU       |
|    ISBN          |
|    JUDUL_BUKU    |
| FK ID_PENERBIT   |
| FK ID_PENGARANG  |
|    HARGA_BUKU    |
|    STOK          |
+------------------+
         |
         | N
         |
         | 1
+------------------+
|   TB_PENGARANG   |
+------------------+
| PK ID_PENGARANG  |
|    NAMA_PENGARANG|
|    JENIS_KELAMIN |
+------------------+
```

**Relationship:**
- One publisher can publish multiple books (1:N).
- One author can write multiple books (1:N).

---

# 1. Database Creation

Create a database named `belajar_query`.

```sql
CREATE DATABASE IF NOT EXISTS belajar_query;

USE belajar_query;
```

# 2. Table Creation

### 2.1. Table: TB_PENERBIT

```sql
CREATE TABLE TB_PENERBIT (
    ID_PENERBIT VARCHAR(20) PRIMARY KEY,
    NAMA_PENERBIT VARCHAR(100),
    ALAMAT VARCHAR(255),
    TELPON VARCHAR(30)
);
```

### 2.2. Table: TB_PENGARANG

```sql
CREATE TABLE TB_PENGARANG (
    ID_PENGARANG VARCHAR(20) PRIMARY KEY,
    NAMA_PENGARANG VARCHAR(100),
    JENIS_KELAMIN VARCHAR(20)
);
```

### 2.3. Table: TB_BUKU

```sql
CREATE TABLE TB_BUKU (
    ID_BUKU VARCHAR(20) PRIMARY KEY,
    ISBN VARCHAR(30),
    JUDUL_BUKU VARCHAR(255),
    ID_PENERBIT VARCHAR(20),
    ID_PENGARANG VARCHAR(20),
    HARGA_BUKU DECIMAL(12,2),
    STOK INT DEFAULT 0,

    FOREIGN KEY (ID_PENERBIT)
        REFERENCES TB_PENERBIT(ID_PENERBIT),

    FOREIGN KEY (ID_PENGARANG)
        REFERENCES TB_PENGARANG(ID_PENGARANG)
);
```

**Important:** `DECIMAL` is used for book prices to support accurate monetary calculations, while `INT` is used for inventory quantities.

# 3. Insert Sample Data

### 3.1. Insert Data into TB_PENERBIT

```sql
INSERT INTO TB_PENERBIT
(ID_PENERBIT, NAMA_PENERBIT, ALAMAT, TELPON)
VALUES
('PNB01', 'LENTERA ILMU', 'JAKARTA', '(021)212987'),
('PNB02', 'PUSTAKA INDONESIA', 'BANDUNG', '(022)127576'),
('PNB03', 'ANDRA PUBLISHER', 'YOGYAKARTA', '(0274)123123'),
('PNB04', 'WAHANA', 'JAKARTA', '(021)222333'),
('PNB05', 'YUDHISTIRA', NULL, '(021)8080880');
```

Verify the data:

```sql
SELECT * FROM TB_PENERBIT;
```

### 3.2. Insert Data into TB_PENGARANG

```sql
INSERT INTO TB_PENGARANG
(ID_PENGARANG, NAMA_PENGARANG, JENIS_KELAMIN)
VALUES
('PNG01', 'ABDUL KADIR', 'LAKI-LAKI'),
('PNG02', 'SRI WAHYUNI', 'PEREMPUAN'),
('PNG03', 'FATHANSSYAH', 'LAKI-LAKI'),
('PNG04', 'TRI RISMA SETIA', 'PEREMPUAN');
```

Verify the data:

```sql
SELECT * FROM TB_PENGARANG;
```

### 3.3. Insert Data into TB_BUKU

```sql
INSERT INTO TB_BUKU
(ID_BUKU, ISBN, JUDUL_BUKU, ID_PENERBIT,
 ID_PENGARANG, HARGA_BUKU, STOK)
VALUES
('BK001', '978-979-29-1234-1', 'PENGANTAR BASIS DATA', 'PNB01', 'PNG03', 75000, 3),
('BK002', '978-979-29-4444-1', 'MAHIR MENGGAMBAR ANIME', 'PNB01', 'PNG01', 45500, 2),
('BK003', '978-979-29-4567-1', 'DATA WAREHOUSE', 'PNB05', 'PNG02', 60000, 1),
('BK004', '978-979-29-1212-1', 'SHORTCOURSE: EXCEL 2016', 'PNB02', 'PNG02', 35000, 5),
('BK005', '978-979-29-3232-1', 'LASKAR PEMIMPI', 'PNB02', 'PNG03', 80000, 4),
('BK006', '978-979-29-1010-1', 'PERANCANGAN BASIS DATA', 'PNB02', 'PNG04', 99000, 0),
('BK007', '978-979-29-1111-1', 'ALGORITMA PEMROGRAMAN', 'PNB03', 'PNG04', 125000, 5),
('BK008', '978-979-29-9898-1', 'CATATAN SI UJANG', 'PNB04', 'PNG03', 85000, 2),
('BK009', '978-979-29-9899-1', 'INDONESIA KAYA', 'PNB04', 'PNG03', 30000, 7),
('BK010', '978-979-29-1011-1', 'MAHIR MENGGUNAKAN DATABASE ORACLE', 'PNB02', 'PNG04', 225000, 9);
```

Verify the data:

```sql
SELECT * FROM TB_BUKU;
```

---

# 4. SQL Query Practice & Case Studies

The following exercises demonstrate practical SQL queries using the bookstore database.

## Basic SQL Queries

### 1. Filter Books by Publisher

**Objective:** Display all books published by publisher `PNB05`.

```sql
SELECT *
FROM TB_BUKU
WHERE ID_PENERBIT = 'PNB05';
```

**Concept:** `SELECT`, `FROM`, `WHERE`.

### 2. Find the Three Most Expensive Books

**Objective:** Display the three books with the highest prices.

```sql
SELECT
    JUDUL_BUKU,
    HARGA_BUKU
FROM TB_BUKU
ORDER BY HARGA_BUKU DESC
LIMIT 3;
```

**Concept:** `ORDER BY`, `DESC`, `LIMIT`.

### 3. Retrieve Book and Publisher Information

**Objective:** Combine book and publisher information for publisher `PNB03`.

Required fields:
- ID_BUKU
- ISBN
- JUDUL_BUKU
- NAMA_PENERBIT
- ALAMAT
- TELPON

```sql
SELECT
    B.ID_BUKU,
    B.ISBN,
    B.JUDUL_BUKU,
    P.NAMA_PENERBIT,
    P.ALAMAT,
    P.TELPON
FROM TB_BUKU B
INNER JOIN TB_PENERBIT P
    ON B.ID_PENERBIT = P.ID_PENERBIT
WHERE P.ID_PENERBIT = 'PNB03';
```

**Concept:** `INNER JOIN`, table aliases, `WHERE`.

### 4. Update Author Information

**Objective:** Change the names of two authors.

Update author `PNG03`:

```sql
UPDATE TB_PENGARANG
SET NAMA_PENGARANG = 'PLNICONPLUS'
WHERE ID_PENGARANG = 'PNG03';
```

Update author `PNG04`:

```sql
UPDATE TB_PENGARANG
SET NAMA_PENGARANG = 'JAYAJAYAJAYA'
WHERE ID_PENGARANG = 'PNG04';
```

Verify the changes:

```sql
SELECT * FROM TB_PENGARANG;
```

**Concept:** `UPDATE`, `SET`, `WHERE`.

### 5. Find Books Published Outside Jakarta

**Objective:** Display book titles and publisher addresses for publishers located outside Jakarta.

```sql
SELECT
    B.JUDUL_BUKU,
    P.ALAMAT
FROM TB_BUKU B
INNER JOIN TB_PENERBIT P
    ON B.ID_PENERBIT = P.ID_PENERBIT
WHERE P.ALAMAT <> 'JAKARTA';
```

**Concept:** `INNER JOIN`, comparison operators.

### 6. Sort Books by Inventory Quantity

**Objective:** Display book titles and stock quantities from highest to lowest.

```sql
SELECT
    JUDUL_BUKU,
    STOK
FROM TB_BUKU
ORDER BY STOK DESC;
```

**Concept:** `ORDER BY`, `DESC`.

## Intermediate SQL Queries

### 7. Calculate Total Potential Sales for Books Containing "BASIS DATA"

**Objective:** Calculate the total potential sales value of books whose titles contain the phrase `BASIS DATA`, assuming all available stock is sold.

```sql
SELECT
    SUM(HARGA_BUKU * STOK) AS TOTAL_PENJUALAN
FROM TB_BUKU
WHERE JUDUL_BUKU LIKE '%BASIS DATA%';
```

**Concept:** `SUM()`, `LIKE`, wildcard `%`, arithmetic operations.

### 8. Classify Book Inventory Status

**Objective:** Display book titles, author names, prices, stock quantities, and inventory status.

Business rules:
- Aman: Stock is greater than 5.
- Warning: Stock is 5 or less.

```sql
SELECT
    B.JUDUL_BUKU,
    P.NAMA_PENGARANG,
    B.HARGA_BUKU,
    B.STOK,
    CASE
        WHEN B.STOK > 5 THEN 'AMAN'
        ELSE 'WARNING'
    END AS KONDISI_STOK
FROM TB_BUKU B
INNER JOIN TB_PENGARANG P
    ON B.ID_PENGARANG = P.ID_PENGARANG;
```

**Concept:** `CASE WHEN`, `INNER JOIN`, conditional logic.

### 9. Calculate Publisher Commission

**Objective:** Calculate the total number of book titles, inventory quantity, and publisher commission.

Business rules:
- Publisher commission is 25% of potential sales.
- Potential sales = Book price × Available stock.

```sql
SELECT
    P.NAMA_PENERBIT,
    COUNT(B.ID_BUKU) AS JUMLAH_JUDUL_BUKU,
    SUM(B.STOK) AS TOTAL_STOK,
    SUM(B.HARGA_BUKU * B.STOK) AS TOTAL_PENJUALAN,
    SUM(B.HARGA_BUKU * B.STOK) * 0.25 AS KOMISI_PENERBIT
FROM TB_BUKU B
INNER JOIN TB_PENERBIT P
    ON B.ID_PENERBIT = P.ID_PENERBIT
GROUP BY
    P.ID_PENERBIT,
    P.NAMA_PENERBIT;
```

**Concept:** `COUNT()`, `SUM()`, `GROUP BY`, aggregate calculations.

### 10. Calculate Author Commission

**Objective:** Calculate the total potential sales and commission earned by each author if all available book stock is sold.

Business rules:
- Author commission is 5% of total potential sales.
- Potential sales = Book price × Available stock.

```sql
SELECT
    P.NAMA_PENGARANG,
    SUM(B.HARGA_BUKU * B.STOK) AS TOTAL_PENJUALAN,
    SUM(B.HARGA_BUKU * B.STOK) * 0.05 AS KOMISI_PENGARANG
FROM TB_BUKU B
INNER JOIN TB_PENGARANG P
    ON B.ID_PENGARANG = P.ID_PENGARANG
GROUP BY
    P.ID_PENGARANG,
    P.NAMA_PENGARANG;
```

**Concept:** `INNER JOIN`, `SUM()`, `GROUP BY`, aggregate calculations.

### 11. Classify Books by Price Category

**Objective:** Display book titles, prices, and price categories.

Business rules:
- Murah: Book price is below Rp100,000.
- Mahal: Book price is Rp100,000 or higher.

```sql
SELECT
    JUDUL_BUKU,
    HARGA_BUKU,
    CASE
        WHEN HARGA_BUKU < 100000 THEN 'MURAH'
        ELSE 'MAHAL'
    END AS KATEGORI_HARGA
FROM TB_BUKU;
```

**Concept:** `CASE WHEN`, comparison operators.

---

# 5. SQL Concepts Covered

| SQL Concept | Description |
|---|---|
| CREATE DATABASE | Create a database |
| CREATE TABLE | Create relational tables |
| PRIMARY KEY | Define unique record identifiers |
| FOREIGN KEY | Establish table relationships |
| INSERT INTO | Insert records |
| SELECT | Retrieve data |
| WHERE | Filter records |
| LIKE | Search for matching patterns |
| ORDER BY | Sort query results |
| LIMIT | Restrict the number of returned rows |
| INNER JOIN | Combine related tables |
| UPDATE | Modify existing records |
| SUM() | Calculate numerical totals |
| COUNT() | Count records |
| GROUP BY | Group records for aggregation |
| CASE WHEN | Apply conditional logic |

# 6. Key Takeaways

Through this project, I practiced working with relational databases and writing SQL queries for different data management and analytical scenarios.

The exercises demonstrate how SQL can be used to:

- Retrieve and filter structured data.
- Establish relationships between multiple tables.
- Analyze book inventory and pricing.
- Calculate potential sales revenue.
- Generate publisher and author commission reports.
- Classify inventory and pricing using business rules.

These skills provide a foundation for more advanced SQL applications, particularly in Data Analytics, Data Operations, Product Operations, and Database Management.

## 📚 Learning Resources

For additional learning and SQL references:

- [W3Schools – SQL Tutorial](https://www.w3schools.com/sql/)
- [MySQL Official Documentation](https://dev.mysql.com/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

## 👨‍💻 Author

**Imammul Arif**

Product Operations | Data Analyst | SQL Specialist

This repository is part of my continuous learning journey in SQL, database management, and data analytics.

**Learning by practicing. Improving through data.** 🚀
