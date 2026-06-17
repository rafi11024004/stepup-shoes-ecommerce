# Entity Relationship Diagram (ERD)
## Aplikasi E-Commerce Penjualan Sepatu "StepUp Shoes"

---

## 1. Daftar Tabel

### Tabel: `users`
Menyimpan data pengguna (customer dan admin).

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key auto increment |
| name | VARCHAR(100) | Nama lengkap |
| email | VARCHAR(100) UNIQUE | Email untuk login |
| password | VARCHAR(255) | Password terenkripsi (bcrypt) |
| phone | VARCHAR(20) | Nomor telepon |
| address | TEXT | Alamat lengkap |
| role | ENUM('admin','customer') | Role pengguna |
| remember_token | VARCHAR(100) | Token remember me |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

### Tabel: `categories`
Menyimpan kategori produk sepatu.

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key |
| name | VARCHAR(50) | Nama kategori |
| slug | VARCHAR(50) UNIQUE | URL friendly |
| description | TEXT | Deskripsi kategori |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

### Tabel: `products`
Menyimpan data produk sepatu.

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key |
| category_id | BIGINT UNSIGNED (FK) | Foreign key ke categories |
| name | VARCHAR(100) | Nama produk sepatu |
| brand | VARCHAR(50) | Brand sepatu |
| description | TEXT | Deskripsi detail sepatu |
| price | DECIMAL(15,2) | Harga dalam Rupiah |
| stock | INT | Jumlah stok tersedia |
| sizes | JSON | Ukuran tersedia [36,37,38,39,40] |
| colors | JSON | Warna tersedia ["Putih","Hitam","Merah"] |
| image_url | VARCHAR(255) | URL gambar utama |
| slug | VARCHAR(100) UNIQUE | URL friendly |
| is_active | BOOLEAN | Status aktif/nonaktif |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

### Tabel: `cart_items`
Menyimpan item keranjang belanja sementara.

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key |
| user_id | BIGINT UNSIGNED (FK) | Foreign key ke users |
| product_id | BIGINT UNSIGNED (FK) | Foreign key ke products |
| quantity | INT | Jumlah item |
| size | VARCHAR(5) | Ukuran yang dipilih |
| color | VARCHAR(20) | Warna yang dipilih |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

### Tabel: `orders`
Menyimpan data pesanan.

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key |
| user_id | BIGINT UNSIGNED (FK) | Foreign key ke users |
| order_number | VARCHAR(20) UNIQUE | Nomor order unik |
| total_price | DECIMAL(15,2) | Total harga semua item |
| shipping_cost | DECIMAL(15,2) | Biaya pengiriman |
| grand_total | DECIMAL(15,2) | Total keseluruhan |
| status | ENUM | pending/processing/shipping/delivered/cancelled |
| address | TEXT | Alamat pengiriman |
| payment_method | ENUM | bank_transfer/credit_card/e_wallet |
| payment_status | ENUM | unpaid/paid/failed |
| notes | TEXT | Catatan tambahan |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

### Tabel: `order_items`
Menyimpan detail item dalam setiap pesanan.

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key |
| order_id | BIGINT UNSIGNED (FK) | Foreign key ke orders |
| product_id | BIGINT UNSIGNED (FK) | Foreign key ke products |
| quantity | INT | Jumlah item |
| price | DECIMAL(15,2) | Harga saat checkout |
| size | VARCHAR(5) | Ukuran yang dipilih |
| color | VARCHAR(20) | Warna yang dipilih |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

### Tabel: `payments`
Menyimpan data pembayaran.

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT UNSIGNED (PK) | Primary key |
| order_id | BIGINT UNSIGNED (FK) | Foreign key ke orders |
| amount | DECIMAL(15,2) | Jumlah pembayaran |
| method | ENUM | bank_transfer/credit_card/e_wallet |
| status | ENUM | pending/success/failed |
| transaction_id | VARCHAR(100) | ID transaksi dari payment gateway |
| snapshot_url | VARCHAR(255) | URL snapshot |
| paid_at | TIMESTAMP | Waktu pembayaran berhasil |
| created_at | TIMESTAMP | Waktu dibuat |
| updated_at | TIMESTAMP | Waktu diperbarui |

---

## 2. Relasi Antar Tabel

---

## 3. Visual ERD (Text-based)

---

**Dokumen ini dibuat oleh:** Rafi - NIM: 11024004
**Tanggal:** 17 Juni 2026