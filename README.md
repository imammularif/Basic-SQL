# Basic SQL – Query Database & Analisis Data

<p align="center">
  <img
    src="https://raw.githubusercontent.com/imammularif/Basic-SQL/main/img/banner.jpeg"
    alt="Basic SQL - Query Database & Data Analysis"
    width="100%"
  >
</p>

<p align="center">
  <b>Learn • Query • Analyze</b><br>
  SQL Database & Data Analysis
</p>

Repositori pembelajaran SQL yang membahas konsep dasar hingga menengah melalui studi kasus database relasional. Materi mencakup pembuatan database, manipulasi data, pengambilan informasi, relasi antartabel, penggabungan data (*JOIN*), fungsi agregasi, logika kondisional, serta analisis data sederhana.

## 📌 Gambaran Umum Proyek

Repositori ini merupakan dokumentasi proses pembelajaran dan praktik SQL dengan menggunakan studi kasus sederhana berupa **Sistem Manajemen Database Toko Buku (Bookstore Database Management System)**.

Proyek ini menyimulasikan database toko buku yang terdiri dari tiga entitas utama, yaitu buku, penerbit, dan pengarang. Melalui dataset tersebut, berbagai query SQL diterapkan untuk mengambil informasi, menganalisis persediaan buku, menghitung potensi penjualan, serta membuat laporan komisi penerbit dan pengarang.

Tujuan utama proyek ini adalah membangun pemahaman yang kuat mengenai dasar-dasar SQL sekaligus mengembangkan keterampilan praktis dalam pengelolaan database relasional dan analisis data.

## 🎯 Tujuan Pembelajaran

Melalui proyek ini, beberapa konsep dan kemampuan SQL yang dipelajari meliputi:

- Membuat database dan tabel relasional.
- Menentukan `Primary Key` dan `Foreign Key`.
- Menambahkan dan mengelola data menggunakan `INSERT`.
- Mengambil data menggunakan `SELECT`.
- Menyaring data menggunakan `WHERE`, `LIKE`, dan operator perbandingan.
- Mengurutkan data menggunakan `ORDER BY`.
- Menggabungkan beberapa tabel menggunakan `INNER JOIN`.
- Melakukan perhitungan menggunakan fungsi agregasi.
- Mengelompokkan data menggunakan `GROUP BY`.
- Menerapkan logika kondisional menggunakan `CASE WHEN`.
- Memperbarui data menggunakan `UPDATE`.
- Melakukan analisis sederhana terhadap persediaan dan potensi penjualan buku.

## 🛠️ Tools & Teknologi

| Tools | Kegunaan |
|---|---|
| MySQL | Sistem manajemen database relasional |
| MySQL Workbench | Menjalankan query dan melihat struktur database |
| SQL | Bahasa untuk membuat, mengelola, dan menganalisis data |

**Kompatibilitas SQL:** Proyek ini menggunakan sintaks MySQL 8.0 sebagai acuan utama. Sebagian besar konsep dan query dapat diadaptasi untuk PostgreSQL dengan penyesuaian sintaks jika diperlukan.

---

## 🗄️ Desain Database

Proyek ini menggunakan database bernama `belajar_query` yang terdiri dari tiga tabel utama.

### Relasi Antartabel

- `TB_BUKU`: Menyimpan informasi mengenai buku.
- `TB_PENERBIT`: Menyimpan informasi mengenai penerbit.
- `TB_PENGARANG`: Menyimpan informasi mengenai pengarang.

Setiap buku memiliki satu penerbit dan satu pengarang. Sementara itu, satu penerbit maupun pengarang dapat memiliki beberapa buku.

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

**Relasi Database:**
- Satu penerbit dapat menerbitkan banyak buku (One-to-Many / 1:N).
- Satu pengarang dapat menulis banyak buku (One-to-Many / 1:N).

---

# 1. Membuat Database (Database Creation)

Membuat database dengan nama `belajar_query` sebagai tempat penyimpanan seluruh tabel dan data yang digunakan dalam proyek ini.

```sql
CREATE DATABASE IF NOT EXISTS belajar_query;

USE belajar_query;
```

# 2. Membuat Tabel (Table Creation)

### 2.1. Tabel TB_PENERBIT

Tabel ini digunakan untuk menyimpan informasi penerbit, seperti ID penerbit, nama penerbit, alamat, dan nomor telepon.

```sql
CREATE TABLE TB_PENERBIT (
    ID_PENERBIT VARCHAR(20) PRIMARY KEY,
    NAMA_PENERBIT VARCHAR(100),
    ALAMAT VARCHAR(255),
    TELPON VARCHAR(30)
);
```

### 2.2. Tabel TB_PENGARANG

Tabel ini digunakan untuk menyimpan informasi pengarang buku.

```sql
CREATE TABLE TB_PENGARANG (
    ID_PENGARANG VARCHAR(20) PRIMARY KEY,
    NAMA_PENGARANG VARCHAR(100),
    JENIS_KELAMIN VARCHAR(20)
);
```

### 2.3. Tabel TB_BUKU

Tabel ini merupakan tabel utama yang menyimpan informasi buku, termasuk ISBN, judul, penerbit, pengarang, harga, dan jumlah stok.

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

**Catatan:**
- `DECIMAL(12,2)` digunakan untuk menyimpan nilai harga agar perhitungan nominal lebih akurat.
- `INT` digunakan untuk menyimpan jumlah stok buku.
- `PRIMARY KEY` berfungsi sebagai identitas unik setiap data.
- `FOREIGN KEY` digunakan untuk menghubungkan tabel buku dengan tabel penerbit dan pengarang.

# 3. Memasukkan Data (Insert Sample Data)

### 3.1. Memasukkan Data ke TB_PENERBIT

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

Menampilkan seluruh data penerbit:

```sql
SELECT * FROM TB_PENERBIT;
```

### 3.2. Memasukkan Data ke TB_PENGARANG

```sql
INSERT INTO TB_PENGARANG
(ID_PENGARANG, NAMA_PENGARANG, JENIS_KELAMIN)
VALUES
('PNG01', 'ABDUL KADIR', 'LAKI-LAKI'),
('PNG02', 'SRI WAHYUNI', 'PEREMPUAN'),
('PNG03', 'FATHANSSYAH', 'LAKI-LAKI'),
('PNG04', 'TRI RISMA SETIA', 'PEREMPUAN');
```

Menampilkan seluruh data pengarang:

```sql
SELECT * FROM TB_PENGARANG;
```

### 3.3. Memasukkan Data ke TB_BUKU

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

Menampilkan seluruh data buku:

```sql
SELECT * FROM TB_BUKU;
```

---

# 4. Praktik Query SQL & Studi Kasus

Bagian ini berisi berbagai latihan query SQL menggunakan database toko buku yang telah dibuat sebelumnya.

Setiap studi kasus dilengkapi dengan tujuan, query, dan konsep SQL yang digunakan.

## A. Dasar-Dasar Query SQL (Basic SQL Queries)

### 1. Menampilkan Buku Berdasarkan ID Penerbit

**Tujuan:** Menampilkan seluruh data buku yang memiliki ID penerbit `PNB05`.

```sql
SELECT *
FROM TB_BUKU
WHERE ID_PENERBIT = 'PNB05';
```

**Konsep yang digunakan:** `SELECT`, `FROM`, `WHERE`.

### 2. Menampilkan Tiga Buku dengan Harga Termahal

**Tujuan:** Menampilkan tiga judul buku dengan harga tertinggi, diurutkan dari harga terbesar hingga terkecil.

```sql
SELECT
    JUDUL_BUKU,
    HARGA_BUKU
FROM TB_BUKU
ORDER BY HARGA_BUKU DESC
LIMIT 3;
```

**Konsep yang digunakan:** `ORDER BY`, `DESC`, `LIMIT`.

### 3. Menggabungkan Data Buku dan Penerbit

**Tujuan:** Menampilkan informasi buku beserta informasi penerbit yang memiliki ID `PNB03`.

Kolom yang ditampilkan:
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

**Konsep yang digunakan:** `INNER JOIN`, Alias Tabel, `WHERE`.

### 4. Memperbarui Data Pengarang (UPDATE)

**Tujuan:** Mengubah nama pengarang berdasarkan ID pengarang yang telah ditentukan.

Mengubah nama pengarang `PNG03`:

```sql
UPDATE TB_PENGARANG
SET NAMA_PENGARANG = 'PLNICONPLUS'
WHERE ID_PENGARANG = 'PNG03';
```

Mengubah nama pengarang `PNG04`:

```sql
UPDATE TB_PENGARANG
SET NAMA_PENGARANG = 'JAYAJAYAJAYA'
WHERE ID_PENGARANG = 'PNG04';
```

Memeriksa hasil perubahan:

```sql
SELECT * FROM TB_PENGARANG;
```

**Konsep yang digunakan:** `UPDATE`, `SET`, `WHERE`.

### 5. Menampilkan Buku dengan Penerbit di Luar Jakarta

**Tujuan:** Menampilkan judul buku dan alamat penerbit yang lokasinya bukan di Jakarta.

```sql
SELECT
    B.JUDUL_BUKU,
    P.ALAMAT
FROM TB_BUKU B
INNER JOIN TB_PENERBIT P
    ON B.ID_PENERBIT = P.ID_PENERBIT
WHERE P.ALAMAT <> 'JAKARTA';
```

**Konsep yang digunakan:** `INNER JOIN`, Operator Perbandingan.

### 6. Mengurutkan Stok Buku dari Terbesar ke Terkecil

**Tujuan:** Menampilkan judul buku dan jumlah stok berdasarkan urutan stok terbanyak hingga paling sedikit.

```sql
SELECT
    JUDUL_BUKU,
    STOK
FROM TB_BUKU
ORDER BY STOK DESC;
```

**Konsep yang digunakan:** `ORDER BY`, `DESC`.

## B. Query SQL Tingkat Menengah (Intermediate SQL Queries)

### 7. Menghitung Total Potensi Penjualan Buku dengan Judul "BASIS DATA"

**Tujuan:** Menghitung total potensi nilai penjualan buku yang judulnya mengandung kata `BASIS DATA`, dengan asumsi seluruh stok buku berhasil terjual.

Rumus perhitungan:

`Total Penjualan = Harga Buku × Jumlah Stok`

```sql
SELECT
    SUM(HARGA_BUKU * STOK) AS TOTAL_PENJUALAN
FROM TB_BUKU
WHERE JUDUL_BUKU LIKE '%BASIS DATA%';
```

**Konsep yang digunakan:** `SUM()`, `LIKE`, Wildcard `%`, Operasi Aritmatika.

### 8. Mengelompokkan Kondisi Persediaan Buku

**Tujuan:** Menampilkan judul buku, nama pengarang, harga, jumlah stok, dan status kondisi persediaan buku berdasarkan ketentuan berikut:

- Aman: Jumlah stok lebih dari 5.
- Warning: Jumlah stok sama dengan atau kurang dari 5.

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

**Konsep yang digunakan:** `CASE WHEN`, `INNER JOIN`, Logika Kondisional.

### 9. Menghitung Komisi Penerbit

**Tujuan:** Menampilkan nama penerbit, jumlah judul buku, total stok, total potensi penjualan, dan komisi yang diperoleh masing-masing penerbit.

Ketentuan perhitungan:
- Komisi penerbit sebesar 25% dari total potensi penjualan.
- Total potensi penjualan dihitung berdasarkan harga buku dikalikan jumlah stok.
- Perhitungan dilakukan berdasarkan masing-masing penerbit.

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

**Konsep yang digunakan:** `COUNT()`, `SUM()`, `GROUP BY`, Fungsi Agregasi.

### 10. Menghitung Komisi Pengarang

**Tujuan:** Menghitung total potensi penjualan dan komisi yang diperoleh masing-masing pengarang apabila seluruh stok buku berhasil terjual.

Ketentuan perhitungan:
- Komisi pengarang sebesar 5% dari total potensi penjualan.
- Total potensi penjualan dihitung berdasarkan harga buku dikalikan jumlah stok.
- Perhitungan komisi dikelompokkan berdasarkan masing-masing pengarang.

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

**Konsep yang digunakan:** `INNER JOIN`, `SUM()`, `GROUP BY`, Fungsi Agregasi.

### 11. Mengelompokkan Buku Berdasarkan Kategori Harga

**Tujuan:** Menampilkan judul buku, harga, dan kategori harga berdasarkan ketentuan berikut:

- Murah: Harga buku di bawah Rp100.000.
- Mahal: Harga buku sama dengan atau lebih dari Rp100.000.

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

**Konsep yang digunakan:** `CASE WHEN`, Operator Perbandingan.

---

# 5. Ringkasan Materi SQL yang Dipelajari

Berikut merupakan rangkuman perintah dan konsep SQL yang diterapkan dalam proyek ini.

| Perintah / Konsep | Fungsi |
|---|---|
| CREATE DATABASE | Membuat database baru |
| CREATE TABLE | Membuat tabel |
| PRIMARY KEY | Menentukan identitas unik setiap data |
| FOREIGN KEY | Menghubungkan relasi antartabel |
| INSERT INTO | Memasukkan data ke dalam tabel |
| SELECT | Mengambil atau menampilkan data |
| WHERE | Menyaring data berdasarkan kondisi |
| LIKE | Mencari data berdasarkan pola tertentu |
| ORDER BY | Mengurutkan data |
| LIMIT | Membatasi jumlah data yang ditampilkan |
| INNER JOIN | Menggabungkan data dari beberapa tabel |
| UPDATE | Memperbarui data yang sudah ada |
| SUM() | Menghitung total nilai |
| COUNT() | Menghitung jumlah data |
| GROUP BY | Mengelompokkan data berdasarkan kolom tertentu |
| CASE WHEN | Membuat logika atau kondisi berdasarkan aturan tertentu |

---

# 6. Kesimpulan Pembelajaran

Melalui proyek ini, saya mempraktikkan penggunaan SQL untuk mengelola database relasional serta melakukan pengolahan dan analisis data sederhana berdasarkan studi kasus toko buku.

Beberapa kemampuan yang dipraktikkan meliputi:

- Mengambil dan menyaring informasi dari database.
- Memahami serta menerapkan relasi antartabel.
- Menggabungkan data menggunakan `JOIN`.
- Menganalisis harga dan persediaan buku.
- Menghitung potensi pendapatan berdasarkan data stok.
- Membuat perhitungan komisi penerbit dan pengarang.
- Menerapkan logika bisnis menggunakan `CASE WHEN`.
- Mengelompokkan dan menganalisis data menggunakan fungsi agregasi.

Materi dalam repository ini menjadi fondasi untuk mempelajari SQL lebih lanjut, khususnya dalam bidang **Data Analytics, Data Operations, Product Operations, dan Database Management**.

## 📚 Referensi Pembelajaran

Beberapa referensi yang dapat digunakan untuk mempelajari SQL lebih lanjut:

- [W3Schools – SQL Tutorial](https://www.w3schools.com/sql/)
- [Dokumentasi Resmi MySQL](https://dev.mysql.com/doc/)
- [Dokumentasi PostgreSQL](https://www.postgresql.org/docs/)

---

## 👨‍💻 Tentang Penulis

**Imammul Arif**

Product Operations | Data Analyst | SQL Specialist

Repository ini merupakan bagian dari perjalanan pembelajaran dan pengembangan keterampilan saya dalam bidang SQL, pengelolaan database, dan analisis data.

**Belajar melalui praktik, berkembang melalui data.** 🚀
