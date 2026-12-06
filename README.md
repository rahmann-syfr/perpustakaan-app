# Sistem Informasi Perpustakaan (`perpus_app`)

Aplikasi web berbasis **Laravel** yang dikembangkan untuk mengelola operasional perpustakaan secara digital, mencakup manajemen kategori, data buku, data anggota, serta transaksi peminjaman dan pengembalian buku yang dilengkapi validasi stok otomatis dan pembagian hak akses berbasis peran (*role*).

---

## Deskripsi Proyek

Sistem Informasi Perpustakaan (`perpus_app`) bertujuan untuk mempermudah proses pencatatan sirkulasi buku dan inventaris perpustakaan. Aplikasi ini memastikan setiap transaksi peminjaman mematuhi batas ketersediaan stok buku, mencatat riwayat pengembalian secara akurat, serta membatasi akses pengelolaan pengguna berdasarkan otorisasi peran pengguna.

---

## Fitur Utama Aplikasi

- **Autentikasi Pengguna:** Login dan logout berbasis sesi Laravel.
- **Dashboard:** Menampilkan ringkasan statistik jumlah buku, kategori, anggota, dan transaksi peminjaman aktif.
- **Pengelolaan Kategori:** Tambah, lihat, ubah, dan hapus data kategori buku.
- **Pengelolaan Buku:** Manajemen katalog buku lengkap dengan kategori dan jumlah stok.
- **Pengelolaan Anggota:** Manajemen data anggota perpustakaan yang berhak melakukan peminjaman.
- **Transaksi Peminjaman & Pengembalian:**
  - Pencatatan peminjaman buku dengan validasi stok tersedia.
  - Pengurangan stok buku secara otomatis saat transaksi peminjaman disimpan.
  - Pencatatan tanggal pengembalian (`return_date`), perubahan status transaksi menjadi `returned`, dan penambahan stok buku kembali secara otomatis.
  - Perlindungan sistem agar transaksi yang sudah berstatus `returned` tidak dapat diproses ulang.
- **Manajemen Hak Akses (Authorization):**
  - **Admin:** Akses penuh ke seluruh modul operasional perpustakaan serta pengelolaan akun pengguna (`users`).
  - **Petugas:** Akses operasional perpustakaan (kategori, buku, anggota, peminjaman, dan pengembalian) tanpa akses ke pengelolaan akun pengguna.

---

## Teknologi yang Digunakan

- **Bahasa Pemrograman:** PHP 8.4
- **Framework:** Laravel 13
- **Database:** MySQL / SQLite
- **Dependency Manager:** Composer 2.10
- **Frontend:** HTML, CSS, dan Laravel Blade
- **Testing:** Pest / PHPUnit

---

## Persyaratan Sistem

Sebelum menjalankan proyek ini secara lokal, pastikan perangkat lunak berikut telah terinstal:

- PHP >= 8.3 (disarankan PHP 8.4)
- Composer >= 2.10
- Web Server & Database (MySQL / MariaDB / SQLite via Laragon atau XAMPP)
- Git

---

## Struktur Database & Relasi

Aplikasi menggunakan basis data relasional yang terdiri dari tabel-tabel utama berikut:

- `users`: Menyimpan data akun pengelola sistem beserta perannya (`admin` atau `petugas`).
- `categories`: Menyimpan data kategori buku.
- `books`: Menyimpan data buku dan jumlah stok, berelasi *belongsTo* dengan `categories`.
- `members`: Menyimpan data anggota perpustakaan.
- `borrowings`: Menyimpan data transaksi peminjaman dan pengembalian, berelasi dengan `members` (`member_id`), `books` (`book_id`), serta mencatat status (`borrowed` / `returned`) dan `return_date`.

---

## Langkah Instalasi dan Konfigurasi

Ikuti tahapan berikut untuk menjalankan aplikasi di lingkungan lokal:

1. **Clone repository**

       git clone https://github.com/rahmann-syfr/perpustakaan-app
       cd perpustakaan-app

2. **Instal seluruh dependensi Composer**

       composer install

3. **Salin file konfigurasi `.env` dan buat application key**

       cp .env.example .env
       php artisan key:generate

4. **Sesuaikan konfigurasi database pada file `.env`**

       DB_CONNECTION=mysql
       DB_HOST=127.0.0.1
       DB_PORT=3306
       DB_DATABASE=perpus_app
       DB_USERNAME=root
       DB_PASSWORD=

5. **Jalankan migrasi dan seeder database**

       php artisan migrate --seed

6. **Jalankan server pengembangan lokal**

       php artisan serve

   Buka browser dan akses alamat `http://127.0.0.1:8000`.

---

## Akun Demo Pengujian

Gunakan akun berikut untuk masuk ke dalam sistem sesuai dengan hak akses masing-masing:

| Role | Email | Password | Hak Akses |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@example.com` | `password` | Seluruh fitur + Kelola Pengguna |
| **Petugas** | `petugas@example.com` | `password` | Operasional Perpustakaan |

*(Catatan: Kredensial di atas hanya digunakan untuk keperluan demonstrasi dan pengujian lokal).*

---

## Tim Pengembang

Proyek ini disusun untuk memenuhi tugas UAS mata kuliah **Pemrograman Web Framework (SYS61645)** — Program Studi S1 Sistem Informasi, Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang:

- **Nurul Annissa Azzahra**
- **Muhammad Syifaaur Rahman**
- **Muhammad Luthfi Ramadhan**
