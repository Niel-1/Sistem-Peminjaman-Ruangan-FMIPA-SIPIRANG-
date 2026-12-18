# SIPIRANG FMIPA

**SIPIRANG (Sistem Peminjaman Ruangan)** adalah aplikasi web untuk mengelola peminjaman ruangan di lingkungan Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA). Aplikasi ini dibuat sebagai project kelas untuk mempermudah pencarian ruangan, pengecekan jadwal, pengajuan peminjaman, hingga proses persetujuan oleh admin.

## Fitur Utama

### Pengunjung (Guest)
- Beranda dengan tampilan slider daftar ruangan.
- Katalog ruangan lengkap dengan kapasitas, fasilitas, lokasi, dan jadwal ketersediaan.
- Halaman FAQ.
- Registrasi dan login akun.

### Pengguna (User)
- Dashboard ringkasan peminjaman.
- Cek jadwal ketersediaan ruangan berdasarkan tanggal dan slot jam.
- Pengajuan peminjaman ruangan dengan validasi bentrok jadwal dan status maintenance.
- Daftar peminjaman saya beserta fitur pembatalan.
- Kirim pesan melalui halaman kontak.

### Admin
- Dashboard admin.
- Manajemen data ruangan (tambah, ubah, hapus, unggah foto, dan atur status tersedia/maintenance).
- Verifikasi pengajuan peminjaman (setujui atau tolak dengan alasan penolakan).
- Manajemen FAQ.
- Pengelolaan pesan masuk dari halaman kontak.
- Log aktivitas sistem (activity logs).

## Teknologi yang Digunakan

- PHP >= 8.2
- Laravel 12
- Blade Template & Tailwind CSS 4
- Vite 7
- SQLite / MySQL

## Cara Menjalankan Project

1. Clone repository ini dan masuk ke direktori project:
   ```bash
   git clone https://github.com/Niel-1/Sistem-Peminjaman-Ruangan-FMIPA-SIPIRANG-.git
   cd Sistem-Peminjaman-Ruangan-FMIPA-SIPIRANG-
   ```

2. Install dependency PHP dan JavaScript:
   ```bash
   composer install
   npm install
   ```

3. Salin file `.env.example` menjadi `.env`, lalu sesuaikan konfigurasi database (default menggunakan SQLite, bisa diubah ke MySQL bila perlu):
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Buat symlink storage untuk foto ruangan, jalankan migrasi, dan isi akun awal:
   ```bash
   php artisan storage:link
   php artisan migrate
   php artisan db:seed --class=UserSeeder
   ```

5. Build asset frontend dan jalankan server lokal:
   ```bash
   npm run build
   php artisan serve
   ```

Aplikasi dapat diakses melalui `http://127.0.0.1:8000` (atau melalui virtual host Laragon).

## Akun Default (UserSeeder)

| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@mail.com` | `password` |
| User | `user@mail.com` | `password` |
