# RuangPinjam — Sistem Peminjaman Laptop Sekolah

Aplikasi Laravel untuk mengelola akun, inventaris, pengajuan peminjaman berdasarkan jadwal pelajaran, persetujuan petugas, serah-terima, pengembalian, dan perawatan perangkat.

## Kebutuhan

- PHP 8.3 atau lebih baru dengan ekstensi PDO MySQL, OpenSSL, Mbstring, XML, Ctype, Fileinfo, dan Tokenizer.
- Composer.
- MySQL atau MariaDB yang sedang berjalan.

## Menjalankan di Laragon (Windows)

1. Buka Laragon dan nyalakan **MySQL**.
2. Buat database bernama `laptop_sekolah` (collation `utf8mb4_unicode_ci`).
3. Buka terminal pada folder proyek ini, lalu salin `.env.example` menjadi `.env`:

   ```powershell
   Copy-Item .env.example .env
   ```

4. Periksa `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di `.env`; sesuaikan dengan MySQL lokal.
5. Jalankan:

   ```powershell
   composer install
   php artisan key:generate
   php artisan migrate --seed
   php artisan serve
   ```

5. Buka `http://127.0.0.1:8000`.

## Akun awal untuk mencoba

| Peran | Username | Kata sandi awal |
| --- | --- | --- |
| Admin | `admin` | `password` |
| Petugas | `petugas` | `password` |
| Siswa | `nadia` | `password` |
| Guru | `guru` | `password` |

Ganti kata sandi awal sebelum aplikasi dipakai sungguhan. Admin dapat membuat akun lain melalui menu **Pengaturan → Kelola akun & kelas**. Akun siswa dapat dihubungkan ke kelas saat dibuat.

## Fitur

- Login dengan username dan pembatasan halaman berdasarkan peran `siswa`, `guru`, `petugas`, dan `admin`.
- Inventaris laptop, kondisi perangkat, dan status ketersediaan.
- Pengajuan satu laptop dengan alasan, tanggal, mata pelajaran, dan ruang.
- Validasi tanggal pengajuan, batas satu pengajuan per hari, dan status laptop tersedia.
- Persetujuan/penolakan petugas dengan catatan keputusan.
- Catatan kondisi awal saat pengambilan dan kondisi akhir saat pengembalian.
- Pelaporan kondisi laptop oleh peminjam selama status peminjaman masih `Dipinjam`.
- Status terlambat berdasarkan waktu selesai mata pelajaran.
- Catatan perawatan, ekspor laporan perawatan ke PDF dengan area tanda tangan Kepala Sekolah dan Kepala Laboratorium, serta pengembalian perangkat ke inventaris setelah perbaikan.
- Pengelolaan akun dan kelas oleh admin.

## Struktur tabel

`users`, `kelas`, `laptops`, `peminjaman`, `detail_peminjaman`, `persetujuan`, `pengambilan`, `pengembalian`, `perawatan`, dan `laporan_laptops`.

Alasan pada pengajuan baru wajib diisi. Laporan kondisi laptop disimpan terpisah dan terkait dengan detail laptop yang sedang dipinjam.
