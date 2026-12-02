# Backend Aplikasi Kasir Toko Kecil (Laravel 10)

Backend API berbasis **Laravel 10** untuk aplikasi kasir (*Point of Sale*) dan pencatatan operasional toko skala kecil. Repositori ini merupakan pasangan backend dari antarmuka web [`fe-vuejs-aplikasi-supermarket`](https://github.com/Hansooyoung/fe-vuejs-aplikasi-supermarket).

## Fitur Utama

- **Autentikasi & Hak Akses Peran:** Mendukung pembagian peran (*super, admin, operator, kasir/user,* dan *member*).
- **Master Data Toko:** Pengelolaan data barang, kategori, satuan, vendor, diskon, voucher, dan member.
- **Transaksi & Pengajuan:** Pencatatan penjualan, pembelian stok, pengajuan barang, riwayat transaksi, dan riwayat aktivitas.
- **Absensi & Laporan:** Pencatatan absensi karyawan, laporan penjualan/pembelian, ekspor data ke Excel/PDF, serta fitur cetak struk.

## Cara Menjalankan

```bash
# 1. Pasang dependensi PHP
composer install

# 2. Salin konfigurasi lingkungan & buat key aplikasi
cp .env.example .env
php artisan key:generate

# 3. Sesuaikan koneksi database di .env, lalu jalankan migrasi
php artisan migrate

# 4. Jalankan server lokal
php artisan serve
```
