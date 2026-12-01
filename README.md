# Sistem Informasi Perpustakaan Mini (PHP + MySQL + Bootstrap)

Project tugas kuliah semester 5, sesuai laporan Word (use case, ERD, kamus data).

## Cara menjalankan (XAMPP)
1. Install XAMPP, lalu start **Apache** dan **MySQL**.
2. Salin folder `perpustakaan` ke `C:\xampp\htdocs\`.
3. Buka `http://localhost/phpmyadmin` → tab **Import** → pilih `database.sql` → **Go**.
4. Jika MySQL punya password, ubah `config.php`.
5. Buka `http://localhost/perpustakaan/`.

## Akun contoh
| Peran   | Email            | Password   |
|---------|------------------|------------|
| Admin   | admin@perpus.com | admin123   |
| Anggota | budi@mail.com    | anggota123 |

## Fitur ↔ Kebutuhan fungsional di laporan
| Kode | Fitur | File |
|------|-------|------|
| F-01 | Login admin/anggota | `login.php`, `logout.php` |
| F-02 | CRUD buku | `books.php` |
| F-03 | CRUD anggota (sekaligus membuat akun) | `members.php` |
| F-04 | Peminjaman (stok berkurang) | `loans.php` |
| F-05 | Pengembalian (stok bertambah) | `loans.php` |
| F-06 | Denda otomatis Rp1.000/hari | `config.php` → `hitung_telat()`, `loans.php` |
| F-07 | Laporan filter tanggal + cetak | `report.php` |
| F-08 | Cari buku & riwayat anggota | `catalog.php`, `my_loans.php` |

## Struktur file
- `config.php` koneksi DB, konstanta denda, fungsi bantu (escape, CSRF, hitung telat)
- `header.php` / `footer.php` layout dan navbar
- `database.sql` skema + data contoh (1 transaksi terlambat untuk uji denda)

## Keamanan yang diterapkan
Password di-hash (`password_hash`), query memakai prepared statement (anti SQL injection),
output di-escape (anti XSS), form POST memakai token CSRF, transaksi database untuk peminjaman/pengembalian.

## Ide pengembangan
Notifikasi jatuh tempo, reservasi buku, pembayaran denda online, versi mobile.
