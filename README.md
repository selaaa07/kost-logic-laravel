# Kost Logic — Sistem Informasi Manajemen Kost (Laravel)

Tugas Akhir Mata Kuliah **Pemrograman Web**  
**Dosen Pengampu:** Yulian Ansori, S.Kom., M.Kom.

## Anggota Kelompok
1. **Sela Enjelika Lumban Gaol** (3337250073) — Fondasi, Database, Migration, Seeder, Auth & Middleware
2. **Devyanti Nuraini** (3337250129) — Layout Admin, Dashboard Admin & CRUD Kamar
3. **Puji Ramadani** (3337250031) — Layout User, Landing Page, Kwitansi & Ubah Password
4. **Allysa Belinda Ly** (3337250173) — CRUD Penghuni & Modul Komplain
5. **Tera Gustalova** (3337250005) — Modul Pembayaran Admin & User

## Link Video Presentasi YouTube
- **YouTube:** https://youtu.be/LwT-5wPQ1B8

## Akun Login Default (Hasil Seeder)
- **Admin:** `admin@kostlogic.com` | Password: `admin123`
- **Penghuni:** `budi@kostlogic.com` | Password: `kost123`

## Petunjuk Instalasi & Menjalankan Aplikasi
1. Clone repository atau ekstrak file `.zip` ke folder `laragon/www`:
   ```bash
   git clone [https://github.com/selaaa07/kost-logic-laravel.git](https://github.com/selaaa07/kost-logic-laravel.git)
   cd kost-logic-laravel
   ```
2. Instal dependensi Laravel:
   ```bash
   composer install
   ```
3. Salin file `.env.example` menjadi `.env`, lalu sesuaikan konfigurasi database MySQL (`DB_DATABASE=kost_logic_laravel`):
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Buat database `kost_logic_laravel` di MySQL, lalu jalankan migrasi, seeder, dan storage link:
   ```bash
   php artisan migrate:fresh --seed
   php artisan storage:link
   ```
5. Jalankan server lokal:
   ```bash
   php artisan serve
   ```
   Akses aplikasi melalui browser di `http://127.0.0.1:8000`.