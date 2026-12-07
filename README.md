# 🛒 Ngasir V1 — Aplikasi Kasir (POS) & Analitik Penjualan UMKM

**Ngasir V1** adalah versi awal aplikasi *Point of Sale* (POS) full-stack yang dirancang khusus untuk UMKM agar dapat mencatat transaksi kasir dengan cepat, memantau stok barang, dan melihat grafik penjualan secara visual.

> [!NOTE]
> Versi penyempurnaan dengan pemindaian barcode/QR kamera (`html5-qrcode`) dan fitur lanjutan tersedia di repository [`ngasir`](https://github.com/rayyanbabab/ngasir).

---

## 🚀 Fitur Utama

- **Dashboard Analitik (`/dashboard`)**: Ringkasan performa penjualan harian, tren bulanan, dan status stok barang menipis menggunakan **Recharts**.
- **Modul Kasir POS (`/pos`)**: Antarmuka kasir berbasis klik cepat, keranjang belanja, perhitungan total & kembalian otomatis, serta dukungan cetak struk thermal via browser.
- **Manajemen Inventaris (`/inventory`)**: Tambah, ubah, dan pantau ketersediaan stok produk.
- **Riwayat Transaksi (`/transactions`)**: Pencatatan seluruh transaksi penjualan untuk kebutuhan audit kas.
- **Autentikasi & Pengaturan (`/login`, `/settings`)**: Akses aman pengguna serta konfigurasi toko.

---

## 🛠️ Tech Stack

- **Framework**: Next.js (App Router), React, TypeScript
- **Styling & UI**: Tailwind CSS, shadcn/ui, Lucide React
- **Database & ORM**: Neon PostgreSQL (`@neondatabase/serverless`), Drizzle ORM (`drizzle.config.ts`)
- **Visualisasi Data**: Recharts

---

## ⚙️ Instalasi & Menjalankan Secara Lokal

1. **Clone repository**
   ```bash
   git clone https://github.com/rayyanbabab/NgasirV1.git
   cd NgasirV1
   ```

2. **Install dependensi**
   ```bash
   npm install
   ```

3. **Konfigurasi database & jalankan migrasi**
   Siapkan `DATABASE_URL` (Neon PostgreSQL) pada file `.env.local`, lalu jalankan:
   ```bash
   npm run db:push
   npm run db:seed
   ```

4. **Jalankan mode development**
   ```bash
   npm run dev
   ```
