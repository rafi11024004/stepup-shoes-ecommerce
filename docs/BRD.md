# Business Requirement Document (BRD)
## Aplikasi E-Commerce Penjualan Sepatu "StepUp Shoes"

---

## 1. Latar Belakang

Industri fashion khususnya sepatu di Indonesia terus berkembang pesat. Masyarakat semakin sadar akan pentingnya penampilan dan kenyamanan dalam memilih alas kaki. Namun, masih banyak konsumen yang kesulitan menemukan sepatu dengan ukuran, model, dan harga yang sesuai.

Aplikasi **StepUp Shoes** hadir sebagai solusi untuk memudahkan masyarakat dalam membeli sepatu secara online dengan pengalaman yang nyaman, aman, dan terpercaya.

---

## 2. Tujuan Proyek

### Tujuan Bisnis
- Menyediakan platform jual-beli sepatu online yang terpercaya
- Meningkatkan penjualan produk sepatu secara digital
- Memperluas jangkauan pasar hingga ke seluruh Indonesia

### Tujuan Pengguna
- Memudahkan pelanggan mencari dan membeli sepatu
- Memberikan informasi produk yang lengkap dan akurat
- Menyediakan proses checkout yang cepat dan aman

### Tujuan Teknis
- Membangun aplikasi e-commerce dengan arsitektur yang scalable
- Mengimplementasikan sistem keamanan data pengguna
- Mengintegrasikan payment gateway untuk transaksi online

---

## 3. Fitur Utama

| No | Fitur | Prioritas | Keterangan |
|----|-------|-----------|------------|
| 1 | **Autentikasi** | High | Register, Login, Logout dengan JWT |
| 2 | **Manajemen Produk (Admin)** | High | CRUD sepatu (nama, brand, kategori, ukuran, warna, harga, stok, gambar) |
| 3 | **Katalog Produk (User)** | High | Lihat semua sepatu, filter, search, sortir |
| 4 | **Detail Produk** | High | Informasi lengkap sepatu + review/rating |
| 5 | **Keranjang Belanja** | High | Tambah, ubah kuantitas, hapus item |
| 6 | **Checkout & Order** | High | Buat pesanan, alamat pengiriman, kalkulasi total |
| 7 | **Payment Gateway** | Medium | Integrasi Midtrans (sandbox) |
| 8 | **Riwayat Pesanan** | Medium | Lihat status pesanan |
| 9 | **Profil User** | Low | Edit profil, ubah password |
| 10 | **Dashboard Admin** | Medium | Kelola produk, lihat pesanan masuk |

---

## 4. User Persona

### A. Pembeli (Customer) - "Rina"

| Atribut | Detail |
|---------|--------|
| **Nama** | Rina Sari |
| **Usia** | 24 tahun |
| **Pekerjaan** | Karyawan Swasta |
| **Lokasi** | Jakarta Selatan |
| **Karakteristik** | Fashionable, aktif di media sosial, suka berbelanja online |
| **Kebutuhan** | Mencari sepatu trendy dengan harga terjangkau, pengiriman cepat |
| **Pain Points** | Sering kesulitan menemukan ukuran yang tersedia, takut barang palsu |
| **Tujuan** | Mendapatkan sepatu berkualitas dengan harga terbaik dan proses checkout cepat |

### B. Admin - "Budi"

| Atribut | Detail |
|---------|--------|
| **Nama** | Budi Santoso |
| **Usia** | 32 tahun |
| **Pekerjaan** | Owner toko sepatu "StepUp" |
| **Lokasi** | Bandung |
| **Karakteristik** | Teliti, berorientasi pada kepuasan pelanggan |
| **Kebutuhan** | Mengelola katalog produk, memantau stok, dan memproses pesanan |
| **Pain Points** | Stok sering habis tanpa diketahui, pengelolaan manual menyulitkan |
| **Tujuan** | Memudahkan pengelolaan produk dan meningkatkan penjualan |

---

## 5. User Story

| Role | User Story |
|------|------------|
| **Customer** | Sebagai customer, saya ingin dapat mendaftar dan masuk agar bisa berbelanja |
| **Customer** | Sebagai customer, saya ingin melihat daftar sepatu beserta filter agar mudah mencari yang saya inginkan |
| **Customer** | Sebagai customer, saya ingin melihat detail sepatu (gambar, ukuran, warna, harga, deskripsi) |
| **Customer** | Sebagai customer, saya ingin menambahkan sepatu ke keranjang dan mengubah kuantitas |
| **Customer** | Sebagai customer, saya ingin melakukan checkout dan memilih metode pembayaran |
| **Customer** | Sebagai customer, saya ingin melihat riwayat pesanan dan status pengiriman |
| **Admin** | Sebagai admin, saya ingin menambah, mengubah, dan menghapus produk sepatu |
| **Admin** | Sebagai admin, saya ingin melihat daftar pesanan masuk dan mengubah statusnya |
| **Admin** | Sebagai admin, saya ingin mengelola stok produk agar tetap akurat |

---

## 6. Analisis SWOT

| Kekuatan (Strengths) | Kelemahan (Weaknesses) |
|----------------------|------------------------|
| Fokus khusus pada produk sepatu | Masih baru di pasar e-commerce |
| Sistem pembayaran yang aman | Terbatasnya jumlah produk awal |
| Desain UI yang modern dan user-friendly | Belum memiliki brand awareness |

| Peluang (Opportunities) | Ancaman (Threats) |
|------------------------|-------------------|
| Pertumbuhan e-commerce di Indonesia | Persaingan dengan marketplace besar |
| Tren fashion sepatu yang terus meningkat | Perubahan perilaku konsumen |
| Kolaborasi dengan brand lokal | Keamanan data dan transaksi |

---

## 7. Teknologi yang Digunakan

| Komponen | Teknologi |
|----------|-----------|
| Backend | Laravel 11 (PHP) |
| Frontend | Blade Template / React |
| Database | MySQL (XAMPP) |
| Version Control | Git & GitHub |
| Desain UI | Figma |
| Payment Gateway | Midtrans (Sandbox) |
| Testing API | Postman |

---

**Dokumen ini dibuat oleh:** Rafi - NIM: 11024004
**Tanggal:** 17 Juni 2026