# Small Retail POS Backend (Laravel 10)

A **Laravel 10** REST API backend for small retail Point of Sale (POS) operations, inventory tracking, and reporting. Paired with the Vue.js frontend in [`fe-vuejs-aplikasi-supermarket`](https://github.com/Hansooyoung/fe-vuejs-aplikasi-supermarket).

## Key Features

- **Role-Based Authentication:** JWT authentication with separate route groups for `super`, `admin`, `operator`, `user` (cashier), and `member` roles.
- **Store Master Data:** Endpoints for products (`barang`), categories, units, vendors, discounts, vouchers, and members.
- **Sales, Purchasing & Requests:** Transaction recording for sales (`penjualan`), stock purchases (`pembelian`), item requests (`pengajuan`), and activity logs.
- **Attendance, Exports & Receipts:** Staff attendance tracking, sales/purchase report exports (Excel/PDF), and thermal receipt printing hooks (`mike42/escpos-php`).

## Quick Start

```bash
# 1. Install PHP dependencies
composer install

# 2. Configure environment and app key
cp .env.example .env
php artisan key:generate

# 3. Update database settings in .env, then run migrations
php artisan migrate

# 4. Start the local server
php artisan serve
```

<details>
<summary>Ringkasan Bahasa Indonesia</summary>

Backend API Laravel 10 untuk aplikasi kasir (POS) toko kecil—mencakup autentikasi multi-peran, master data toko, transaksi penjualan/pembelian, absensi, ekspor laporan Excel/PDF, dan cetak struk. Pasangan dari frontend [`fe-vuejs-aplikasi-supermarket`](https://github.com/Hansooyoung/fe-vuejs-aplikasi-supermarket).

</details>
