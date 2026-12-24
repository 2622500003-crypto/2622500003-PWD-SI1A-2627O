## Pertemuan-13 (P13) CRUD - UPDATE I: Pemilihan Data dan Formulir Edit

## B.1 Verifikasi Artefak Baseline P12

| No | Yang diperiksa | Hasil |
|---|---|---|
| 1 | Aplikasi P12 dapat dijalankan | Berhasil |
| 2 | Profil tampil | Sesuai |
| 3 | Navigasi berfungsi | Sesuai |
| 4 | Form Kontak tampil | Sesuai |
| 5 | Data kontak tampil | Sesuai |
| 6 | Tambah data kontak | Berhasil |

**Catatan hasil:** Aplikasi P12 dapat dijalankan melalui Laragon. Profil, navigasi, formulir Kontak, dan data kontak tampil dengan baik, serta data baru dapat ditambahkan. Artefak P12 tidak diubah dan digunakan sebagai baseline P13.

**Status:** Berhasil

**Kendala:** Tidak ada

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

| No | Yang diperiksa | Hasil |
|---|---|---|
| 1 | phpMyAdmin terhubung ke MySQL | Berhasil |
| 2 | Basis data db_pwd_2622500003 tersedia | Sesuai |
| 3 | Tabel tbl_kontak_2622500003 tersedia | Sesuai |
| 4 | Atribut id bertipe INT, primary key, AUTO_INCREMENT | Sesuai |
| 5 | Atribut lain sesuai praktikum P12 | Sesuai |
| 6 | Tersedia minimal satu record untuk data uji | Sesuai |

**Catatan hasil:** Basis data dan tabel kontak dapat diakses melalui phpMyAdmin. Atribut id digunakan sebagai primary key untuk mengidentifikasi setiap record, dan data kontak tersedia untuk pengujian P13.

**Status:** Berhasil

**Kendala:** Tidak ada

## D.3 Pengujian Pengiriman Primary Key melalui Tautan Edit

| No | Yang diperiksa | Hasil |
|---|---|---|
| 1 | Setiap record memiliki tautan Edit | Sesuai |
| 2 | Parameter id pada URL sama dengan primary key record yang dipilih | Sesuai |
| 3 | Record berbeda menghasilkan nilai id berbeda | Sesuai |
| 4 | URL diakhiri #contact dan tampilan menuju formulir Kontak | Sesuai |

**Format URL:** `index.php?id=<id record>#contact`

**Catatan hasil:** Setiap data kontak sudah memiliki tautan Edit. Saat tautan dipilih, primary key record dikirim melalui parameter id pada URL, nilainya sesuai dengan record yang dipilih, dan halaman diarahkan ke bagian formulir Kontak.

**Status:** Berhasil

**Kendala:** Tidak ada

## E.4 Pengujian Penerimaan dan Validasi ID

| No | Nilai id yang diuji | Kondisi | Pesan aplikasi | Hasil |
|---|---|---|---|---|
| 1 | ID dari tautan Edit | Bilangan bulat positif | Tidak ada pesan "ID data tidak valid." | Sesuai |
| 2 | abc | Bukan bilangan bulat | ID data tidak valid. | Sesuai |
| 3 | 0 | Di bawah batas minimal 1 | ID data tidak valid. | Sesuai |

**Catatan hasil:** Parameter id diterima melalui `$_GET` dan divalidasi menggunakan `FILTER_VALIDATE_INT` dengan nilai minimal 1. ID yang valid dapat diproses, sedangkan nilai `abc` dan `0` ditolak dengan pesan "ID data tidak valid."

**Status:** Berhasil

**Kendala:** Tidak ada