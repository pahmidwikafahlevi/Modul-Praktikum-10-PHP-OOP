# Lab10Web — Praktikum 11: Autentikasi dan Manajemen Sesi PHP

Lanjutan Praktikum 10 (PHP OOP dan Framework Modular): registrasi, login, logout, session, halaman terproteksi, dan hak akses berdasarkan role.

| Identitas | Keterangan |
|---|---|
| Nama | _(PAHMI DWIKA FAHLEVI)_ |
| NIM | _(312510389)_ |
| Kelas | _(1.25.3C)_ |
| Mata Kuliah | Pemrograman Web |

## Fitur
- Registrasi dengan validasi server, email unik, dan password di-hash (`password_hash`)
- Login dengan `password_verify`, `session_regenerate_id(true)`, dan pesan gagal yang umum
- Logout yang menghapus data session, cookie, dan session di server
- Route terproteksi dan role `admin` yang diperiksa di sisi server
- CRUD artikel: daftar bersifat publik; tambah, ubah, hapus wajib login
- Halaman profil dan kelola pengguna
- Prepared statement, `htmlspecialchars`, dan token CSRF pada form artikel

## Struktur Direktori
```
Lab10Web/
├── .htaccess
├── config.php
├── index.php               # front controller + routing whitelist
├── assets/style.css
├── class/
│   ├── Auth.php            [BARU]
│   ├── Database.php        (+ findUserByEmail, registerUser)
│   └── Form.php
├── module/
│   ├── admin/kelola.php    [BARU]
│   ├── artikel/            index, tambah, ubah, hapus
│   ├── auth/               [BARU] register, login, logout
│   ├── dashboard/index.php [BARU]
│   └── profil/index.php    [BARU]
├── template/               header, sidebar, footer
├── database/               lab10web.sql, migrasi_praktikum11.sql
└── screenshots/
```

## Cara Menjalankan
1. Salin folder `Lab10Web` ke `htdocs` (XAMPP) atau `www` (Laragon).
2. Jalankan Apache dan MySQL. Pastikan `mod_rewrite` aktif dan `AllowOverride All`.
3. Siapkan database (pilih salah satu) lewat phpMyAdmin:
   - **Instalasi baru:** import `database/lab10web.sql`.
   - **Sudah punya database Praktikum 10:** jalankan `database/migrasi_praktikum11.sql` bertahap. Jika tabel `artikel` belum ada atau kolomnya berbeda, sesuaikan dengan skema di bawah.
4. Buka `http://localhost/Lab10Web/`.

## Konfigurasi Database (`config.php`)
| Kunci | Default |
|---|---|
| host | `localhost` |
| username | `root` |
| password | _(kosong)_ |
| db_name | `latihan_oop` |

Jika nama folder bukan `Lab10Web`, ubah `BASE_URL` di `config.php` **dan** `RewriteBase` di `.htaccess`.

## Skema Database
### `users`
Praktikum 10 memiliki `id`, `nama`, `email`. Praktikum 11 menambahkan `password_hash` dan `role`.

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary key |
| nama | VARCHAR(100) | |
| email | VARCHAR(150) | UNIQUE |
| password_hash | VARCHAR(255) | Hash, bukan password asli |
| role | VARCHAR(20) | Default `user` |

### `artikel`
| Kolom | Tipe |
|---|---|
| id | INT, AUTO_INCREMENT, primary key |
| judul | VARCHAR(200) |
| isi | TEXT |
| tanggal | TIMESTAMP |

## Daftar Route
| Route | Akses | Keterangan |
|---|---|---|
| `/artikel/index` | Publik | Daftar artikel (halaman awal) |
| `/artikel/tambah` | Login | Tambah artikel |
| `/artikel/ubah?id=` | Login | Ubah artikel |
| `/artikel/hapus` | Login, POST | Hapus artikel |
| `/auth/register` | Publik | Registrasi |
| `/auth/login` | Publik | Login |
| `/auth/logout` | Publik | Logout |
| `/dashboard/index` | Login | Dashboard |
| `/profil/index` | Login | Nama, email, role dari session |
| `/admin/kelola` | Admin | Daftar pengguna |

Route lain menghasilkan **404**.

## Akun Uji
Buat lewat halaman registrasi dengan password pilihan sendiri (minimal 8 karakter).

| Email | Role |
|---|---|
| `budi@example.com` | user |
| `admin@example.com` | admin |

Role admin hanya bisa diberikan lewat database, lalu **logout dan login ulang** agar session diperbarui:
```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
```

## Alur Autentikasi
Browser mengirim email dan password → `index.php` memanggil `session_start()` → `findUserByEmail()` → `password_verify()` → `session_regenerate_id(true)` → data `id, nama, email, role` disimpan di `$_SESSION["user"]` → redirect ke dashboard → router memeriksa `Auth::requireLogin()` di setiap route terproteksi.

## Hasil Pengujian
| No | Skenario | Hasil | Status |
|---|---|---|---|
| 1 | Akses `/auth/register` | Form tampil | Lulus |
| 2 | Data kosong / email tidak valid | Ditolak server | Lulus |
| 3 | Password < 8 karakter | Ditolak | Lulus |
| 4 | Email sudah digunakan | "Email sudah terdaftar." | Lulus |
| 5 | Registrasi valid | Tersimpan sebagai hash `$2y$...` | Lulus |
| 6 | Password salah | "Email atau password tidak sesuai." | Lulus |
| 7 | Login benar | Session ID berganti, masuk dashboard | Lulus |
| 8 | Dashboard tanpa login | 302 ke login | Lulus |
| 9 | Refresh dashboard | Tetap login | Lulus |
| 10 | Logout lalu akses dashboard | 302 ke login | Lulus |
| 11 | Route tak terdaftar | 404 | Lulus |
| 12 | Role user membuka route admin | 403 | Lulus |

Tambahan: mengirim `role=admin` pada registrasi tetap menghasilkan `user`; hapus artikel tanpa token CSRF ditolak (403).

## Screenshot
### Registrasi
![Registrasi](screenshots/01-registrasi.png)
![Registrasi berhasil](screenshots/02-registrasi-berhasil.png)

### Hash password di database
Ambil screenshot tabel `users` di phpMyAdmin dan simpan sebagai `screenshots/11-hash-database.png`.

![Hash password](screenshots/11-hash-database.png)

### Login, Dashboard, Logout
![Login gagal](screenshots/03-login-gagal.png)
![Dashboard](screenshots/05-dashboard.png)
![Setelah logout](screenshots/09-logout.png)

### Akses tanpa login (dialihkan ke login)
![Akses tanpa login](screenshots/04-akses-tanpa-login.png)

### Artikel
![Artikel](screenshots/06-artikel.png)

### Pengujian role dan 404
![403](screenshots/07-role-user-403.png)
![Admin](screenshots/10-admin-kelola.png)
![404](screenshots/08-404.png)

### Struktur direktori
Ambil screenshot Explorer VS Code dan simpan sebagai `screenshots/12-struktur.png`.

![Struktur direktori](screenshots/12-struktur.png)

## Kendala dan Solusi
1. **Risiko "Headers already sent".** Jika `header.php` disertakan sebelum module (seperti contoh dasar), redirect login/logout dan kode 403 dijalankan setelah HTML mulai dicetak. **Solusi:** `index.php` menjalankan module lebih dulu dalam output buffer (`ob_start()`), baru mencetak template.
2. **Tabel `users` lama sudah berisi data.** Menambah `password_hash NOT NULL` langsung membuat akun lama berisi string kosong. **Solusi:** migrasi bertahap: kolom `NULL`, isi hash, baru ubah ke `NOT NULL`.
3. **URL bersih tanpa `index.php`.** Router membaca `PATH_INFO`. **Solusi:** `.htaccess` dengan `mod_rewrite` meneruskan URL ke `index.php/...`.

## Jawaban Pertanyaan Pemahaman
1. **Autentikasi vs otorisasi:** autentikasi memastikan siapa pengguna; otorisasi menentukan apa yang boleh ia akses.
2. **Mengapa password tidak disimpan sebagai teks:** jika database bocor, semua password langsung terbaca dan bisa dipakai di layanan lain.
3. **`password_hash()` vs `password_verify()`:** yang pertama membuat hash satu arah ber-salt; yang kedua mencocokkan password dengan hash tersebut.
4. **`session_start()`:** memulai atau melanjutkan session. Dipanggil sebelum output karena cookie session dikirim lewat header HTTP.
5. **`session_regenerate_id(true)`:** mengganti session ID setelah login dan menghapus yang lama untuk mencegah session fixation.
6. **Data di session:** seperlunya saja (id, nama, email, role). Jangan menyimpan password atau hash.
7. **Pemeriksaan di server:** pengguna bisa mengetik URL atau mengirim request langsung tanpa melalui tampilan.
8. **Menyembunyikan menu vs membatasi route:** menyembunyikan menu hanya soal tampilan; pembatasan route benar-benar menolak akses.
9. **Role tidak dipilih saat registrasi:** siapa pun bisa mendaftar sebagai admin.
10. **Alur login:** lihat bagian _Alur Autentikasi_.

## Catatan Pengembangan
Logout memakai GET sesuai modul. Untuk produksi sebaiknya memakai POST + CSRF (termasuk pada login dan registrasi), HTTPS, dan pembatasan percobaan login.
