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

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT

```sql
SELECT * FROM tbl_kontak_2622500003 WHERE id = ?
```

### 2. Penggunaan MySQLi Prepared Statement

- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID dengan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record sebagai larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.

### 3. Penanganan Kondisi

| Kondisi | Pesan aplikasi |
|---|---|
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |

### 4. Hasil Pengujian

| ID yang diuji | Kondisi record | Pesan aktual | Hasil |
|---|---|---|---|
| ID dari tautan Edit | Tersedia | Data berhasil ditemukan. | Sesuai |
| 122 | Tidak tersedia | Data dengan ID tersebut tidak ditemukan. | Sesuai |

### 5. Catatan Hasil Pengujian

Aplikasi berhasil mengambil record berdasarkan ID menggunakan prepared statement, dan menampilkan pesan yang sesuai ketika record tidak ditemukan.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada

## G.1 Penentuan Sumber Nilai Formulir

| Variabel | Fungsi |
|---|---|
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |

**Hasil pemeriksaan**

- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai

**Catatan hasil:** Sumber nilai formulir sudah dibedakan. Data record hasil SELECT digunakan jika record ditemukan, sedangkan old input digunakan untuk mempertahankan masukan pada formulir tambah.

**Status:** Sesuai

**Catatan kendala:** Tidak ada

## G.2 Pengolahan Data Minat untuk Checkbox

**Kode:**

```php
$minatForm = $recordDitemukan
    ? array_map("trim", explode(",", $dataEdit["minat"]))
    : ($oldInput["minat"] ?? []);
```

**Hasil pemeriksaan**

- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `trim()` melalui `array_map()`
- Sumber data mode tambah: `$oldInput["minat"]`

**Contoh perubahan data:**

- Data teks: `"HTML, CSS"`
- Hasil larik: `["HTML", "CSS"]`

**Catatan hasil:** Data minat yang tersimpan sebagai teks diubah menjadi larik agar dapat digunakan untuk menentukan checkbox yang terpilih pada formulir edit.

**Status:** Sesuai

**Catatan kendala:** Tidak ada

## G.3 Nilai Awal pada Input Teks dan Textarea

| No | Yang diperiksa | Hasil |
|---|---|---|
| 1 | Input teks menampilkan data sesuai record | Sesuai |
| 2 | Textarea menampilkan data sesuai record | Sesuai |
| 3 | Nilai diamankan dengan bersihkan() sebelum ditampilkan | Sesuai |
| 4 | Formulir tambah tetap dapat menggunakan old input | Sesuai |

**Catatan hasil:** Saat tautan Edit dipilih, input teks dan textarea terisi dengan data record yang sesuai. Nilai ditampilkan melalui fungsi bersihkan(), dan formulir tambah tetap menggunakan old input.

**Status:** Sesuai

**Catatan kendala:** Tidak ada

## G.4 Pilihan Jenis Pesan, Minat, dan Program Studi

| No | Yang diperiksa | Hasil |
|---|---|---|
| 1 | Radio jenis pesan terpilih sesuai record | Sesuai |
| 2 | Checkbox topik yang diminati tercentang sesuai record | Sesuai |
| 3 | Dropdown program studi terpilih sesuai record | Sesuai |
| 4 | Formulir tambah tetap dapat menggunakan old input | Sesuai |

**Catatan hasil:** Formulir edit menampilkan kembali pilihan jenis pesan, minat, dan program studi sesuai data record. Pada formulir tambah, ketiga elemen tersebut tetap dapat menggunakan old input.

**Status:** Sesuai

**Catatan kendala:** Tidak ada

## G.5 Pengujian Mode Formulir Tambah dan Edit

### 1. Mode Tambah
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
- Validasi JavaScript: Berfungsi

### 2. Mode Edit
- Data awal formulir: Sesuai
- Tombol Kirim: Tidak ditampilkan
- Tombol Batal: Tidak ditampilkan
- Keterangan penyimpanan perubahan P14: Ditampilkan
- Pengiriman formulir edit: Dicegah

**Catatan hasil pengujian:** Formulir tambah tetap berfungsi seperti pada P12, sedangkan formulir edit hanya digunakan untuk menampilkan data awal.

**Batas implementasi P13:** Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan pada P14.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada

tbl_kontak_2622500003