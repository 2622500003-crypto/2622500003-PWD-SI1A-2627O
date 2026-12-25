# PWD – Pertemuan 14 (UPDATE II)

## Identitas Pengembangan
- Nama: Saqila Bahari Rizky
- NIM: 2622500003
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD – UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `Pertemuan-14/`
- Baseline: Kode final P13

## Ruang Lingkup P14
Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan perubahan data melalui operasi UPDATE pada tabel `tbl_kontak_2622500003`.

1. Pemrosesan formulir edit menggunakan metode POST.
2. Validasi primary key dan data masukan di sisi peladen.
3. Normalisasi masukan sebelum penyimpanan.
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
5. Penerapan PRG dan flash message berbasis session.
6. Pemertahanan nilai masukan ketika validasi atau UPDATE tidak berhasil.
7. Pengujian UPDATE dan verifikasi hasil melalui READ.
8. Dokumentasi dan pengelolaan kode menggunakan Git/GitHub.

Operasi CREATE dan READ dari P13 tetap dipertahankan. Operasi DELETE tidak termasuk dalam pembahasan P14.

## Catatan Tahapan Pengembangan
**Tahap A – Pendahuluan**
- Posisi P14: Melanjutkan proses UPDATE dari pemilihan data dan formulir edit pada P13.
- Fokus pengembangan: Validasi dan penyimpanan perubahan data.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P13
- Direktori sumber: `Pertemuan-13/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil

**Catatan hasil pemeriksaan:**
Aplikasi P13 dapat dijalankan. Daftar data kontak tampil, formulir edit menampilkan data sesuai record yang dipilih, dan formulir tambah masih dapat menyimpan data baru.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C:\laragon\www\2622500003-pwd-si1a-2627o\Pertemuan-14\`

**Hasil pemeriksaan struktur direktori:**
- `index.php`: Tersedia
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `database p13.sql`: Tidak tersedia (tidak disalin)
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia

**Hasil pemeriksaan layanan:**
- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P14:**
`http://localhost/2622500003-pwd-si1a-2627o/Pertemuan-14/`

**Hasil pengujian aplikasi:**
- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**
Berkas P13 berhasil disalin ke Pertemuan-14. Apache dan MySQL berjalan, dan aplikasi P14 dapat diakses melalui peramban.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_2622500003`
- Nama tabel: `tbl_kontak_2622500003`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: Ya
- Jumlah record saat pemeriksaan: [isi jumlah]
- Record yang tersedia untuk pengujian: [isi ID, contoh: 9, 10]

**Hasil pemeriksaan:**
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Struktur atribut sesuai: Ya
- Primary key dan `AUTO_INCREMENT` sesuai: Ya
- Record kontak tersedia: Ya

**Catatan hasil pemeriksaan:**
Basis data dan tabel kontak tersedia dengan struktur yang sesuai dengan praktikum P13. Atribut id berfungsi sebagai primary key dan data kontak dapat digunakan untuk pengujian.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data

Materi yang telah dipelajari:
1. Alur UPDATE tahap kedua.
2. Pengiriman data formulir edit menggunakan POST.
3. Pemeriksaan metode permintaan dan aksi formulir.
4. Validasi primary key sebelum UPDATE.
5. Normalisasi dan validasi data masukan.
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
7. Pola Post-Redirect-Get (PRG) dan flash message.
8. Pemertahanan nilai masukan menggunakan session.
9. Verifikasi perubahan melalui operasi READ.

**Hasil pemahaman:**
Data dari formulir edit dikirim dengan metode POST, lalu aplikasi memeriksa aksi formulir dan primary key. Data masukan dinormalisasi dan divalidasi, kemudian keberadaan record diperiksa sebelum perubahan disimpan dengan prepared statement. Setelah itu halaman diarahkan ulang (PRG) dan menampilkan flash message. Jika gagal, masukan pengguna dipertahankan lewat session. Jika berhasil, hasilnya diperiksa melalui daftar data kontak.

**Status pembelajaran:** Selesai

**Perubahan kode:** Belum ada. Pembahasan bagian C berfokus pada pemahaman konsep dan alur pengembangan P14.

## D.1 Pemeriksaan Struktur Formulir Edit
- Berkas yang diperiksa: `index.php`
- Elemen formulir: `#contactForm`
- Metode formulir: `POST`
- Tujuan pengiriman: `index.php`
- Pencegahan pengiriman pada mode edit: Ditemukan
- Data lama pada formulir edit: Ditampilkan
- Tombol formulir tambah: Tersedia

**Hasil pemeriksaan aktual:**
Formulir menggunakan metode POST ke index.php. Pada mode edit, data lama ditampilkan dan pengiriman masih dicegah dengan `onsubmit="return false;"`. Pada mode tambah, tombol Kirim dan Batal tersedia.

**Status pemeriksaan:** Selesai

## D.2 Mengaktifkan Pengiriman Formulir Edit
- Berkas: `index.php`
- Lokasi perubahan: Elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: Sudah dihapus

**Hasil pemeriksaan aktual:**
Atribut pencegah pengiriman sudah tidak ada pada elemen pembuka formulir. Pemisahan kelas formulir tambah dan edit tetap dipertahankan.

**Status:** Selesai

**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key akan ditambahkan pada tahap berikutnya.

## D.3 Menambahkan Aksi Formulir dan Primary Key
- Berkas: `index.php`
- Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form-feedback`.
- Input tersembunyi `aksi`: Sudah ditambahkan
- Input tersembunyi `id` pada mode edit: Sudah ditambahkan

**Hasil pemeriksaan formulir edit:**
- Nilai `aksi`: update
- Nilai `id`: [isi ID]

**Hasil pemeriksaan formulir tambah:**
- Nilai `aksi`: tambah

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## D.4 Pemisahan Tombol Formulir Tambah dan Edit

**Hasil pemeriksaan formulir tambah:**
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Hasil pemeriksaan formulir edit:**
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan
- Tujuan tautan Batal: Sesuai

**Hasil pemeriksaan record tidak ditemukan:**
- Tombol pengiriman formulir: Tidak ditampilkan

**Catatan hasil pengujian:**
Mode tambah menampilkan tombol Kirim dan Batal. Mode edit menampilkan tombol Simpan Perubahan dan tautan Batal yang mengarah ke index.php#contact. Jika record tidak ditemukan, tombol pengiriman tidak ditampilkan.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## E.1 Pemeriksaan Metode Permintaan
- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: Tetap tersedia
- Posisi pemeriksaan: Sebelum pemrosesan data formulir.

**Hasil pemeriksaan aktual:**
Blok pemrosesan formulir diawali dengan pemeriksaan metode POST, sehingga hanya dijalankan ketika peladen menerima permintaan POST.

**Status:** Selesai

## E.2 Pemeriksaan Aksi Formulir
- Berkas: `index.php`
- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan: `in_array()`
- Penanganan aksi tidak valid: Session, redirect, dan `exit`.

**Hasil pemeriksaan aktual:**
Pemeriksaan aksi berada di dalam blok POST sebelum pengambilan data formulir. Nilai yang diizinkan sesuai dengan input tersembunyi pada formulir, yaitu tambah dan update.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## E.3 Validasi Primary Key
- Berkas: `index.php`
- Variabel masukan: `$idInput`
- Variabel hasil validasi: `$idUpdate`
- Sumber nilai: `$_POST["id"]`
- Fungsi validasi: `FILTER_VALIDATE_INT`
- Batas minimum: `1`
- Penanganan primary key tidak valid: Session, redirect, dan `exit`.

**Hasil pemeriksaan aktual:**
Validasi primary key berada setelah pemeriksaan aksi dan sebelum pemrosesan data formulir, serta hanya dijalankan untuk aksi update.

**Status:** Selesai

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid

**Hasil pemeriksaan kode:**
- Aksi formulir tidak valid: Ditangani
- Primary key tidak valid: Ditangani
- Pesan kesalahan disimpan melalui session: Ya
- Redirect dilakukan: Ya
- Pemrosesan dihentikan menggunakan `exit`: Ya
- Urutan pemeriksaan: Sesuai

**Catatan hasil pemeriksaan:**
Blok POST memeriksa aksi formulir terlebih dahulu, kemudian primary key untuk aksi update. Setiap kondisi tidak valid menyimpan pesan ke session, melakukan redirect, dan menghentikan pemrosesan.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## F.1 Pengambilan Data Masukan Formulir
- Berkas: `index.php`
- Sumber data: `$_POST`
- Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan.
- Data checkbox: `minat`
- Pemeriksaan tipe data: `is_string()` dan `is_array()`
- Pembatasan pilihan checkbox: `HTML` dan `CSS`
- Penghapusan pilihan ganda: `array_unique()`

**Hasil pemeriksaan aktual:**
Seluruh data formulir diambil melalui $_POST. Data teks diperiksa dengan is_string() dan trim(), sedangkan data checkbox diperiksa sebagai larik dan dibatasi pada nilai yang diizinkan.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## F.2 Normalisasi Data Masukan
- Normalisasi teks: `trim()`
- Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS`
- Penghapusan duplikasi: `array_unique()`
- Penyusunan ulang indeks: `array_values()`

**Hasil pemeriksaan aktual:**
Data teks dinormalisasi menggunakan trim(). Nilai checkbox dibatasi pada HTML dan CSS, duplikasinya dihilangkan dengan array_unique(), dan indeksnya disusun ulang dengan array_values().

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## F.3 Validasi Data Masukan

Validasi sisi peladen telah disesuaikan untuk memeriksa nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.

**Hasil pemeriksaan aktual:**
- Nama: Sesuai
- Email: Sesuai
- Semester: Sesuai
- Tanggal: Sesuai
- Jenis pesan: Sesuai
- Minat: Sesuai
- Program studi: Sesuai
- Pesan: Sesuai

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## F.4 Penyusunan Nilai Masukan
- Nama larik: `$oldInput`
- Jumlah elemen: 8
- Data yang disimpan: nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.

**Hasil pemeriksaan aktual:**
Larik $oldInput memuat delapan elemen formulir yang sudah dinormalisasi, dan nama setiap kunci sesuai dengan nama elemen formulir.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## F.5 Penanganan Kesalahan Validasi
- Pemeriksaan kesalahan: `count($errors) > 0`
- Session pesan kesalahan: `$_SESSION["form_errors"]`
- Session nilai masukan: `$_SESSION["old_input"]`
- Penghapusan pesan keberhasilan sebelumnya: `unset($_SESSION["status_validasi"])`
- Proses penyimpanan hanya dilanjutkan jika tidak terdapat kesalahan.

**Hasil pemeriksaan aktual:**
Jika terdapat kesalahan validasi, pesan kesalahan dan nilai masukan disimpan ke session dan pesan keberhasilan sebelumnya dihapus. Proses UPDATE dan CREATE berada pada cabang elseif dan else, sehingga hanya berjalan jika tidak ada kesalahan.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## G.1 Pemeriksaan Keberadaan Record
- Berkas: `index.php`
- Variabel kueri: `$sqlCek`
- Tabel: `tbl_kontak_2622500003`
- Kondisi pencarian: `WHERE id = ?`
- Variabel statement: `$stmtCek`
- Variabel hasil pemeriksaan: `$recordAda`
- Parameter: `$idUpdate`
- Tipe parameter: `i`

**Hasil pemeriksaan aktual:**
Keberadaan record diperiksa dengan kueri SELECT terparameterisasi sebelum UPDATE. Primary key diikat sebagai integer dan tidak digabungkan langsung ke dalam teks SQL.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## G.2 Penyusunan Kueri UPDATE
- Nama tabel: `tbl_kontak_2622500003`
- Variabel kueri: `$sqlUpdate`
- Jumlah atribut yang diperbarui: 8
- Kondisi record: `WHERE id = ?`
- Penggabungan pilihan minat: `implode(", ", $minatValid)`

**Hasil pemeriksaan aktual:**
Kueri UPDATE memperbarui atribut nama, email, semester, tanggal, jenis_pesan, minat, prodi, dan pesan pada satu tabel, dengan primary key sebagai kondisi record. Atribut tersebut sesuai dengan struktur tabel.

**Status:** Selesai

## G.3 Persiapan Kueri UPDATE
- Fungsi: `mysqli_prepare()`
- Koneksi: `$koneksi`
- Kueri: `$sqlUpdate`
- Variabel statement: `$stmtUpdate`

**Hasil pemeriksaan aktual:**
Kueri UPDATE disiapkan menggunakan mysqli_prepare() dengan koneksi $koneksi, dan hasilnya disimpan pada $stmtUpdate.

**Status:** Selesai

## G.4 Pengikatan Parameter UPDATE
- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`

**Hasil pemeriksaan aktual:**
Jumlah placeholder pada kueri UPDATE sesuai dengan sembilan parameter yang diikat. Urutan variabel mengikuti urutan placeholder, dan tipe parameternya sesuai.

**Status:** Selesai

## G.5 Eksekusi Kueri UPDATE
- Fungsi eksekusi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan keberhasilan: `$_SESSION["status_validasi"]`
- Pesan kegagalan: `$_SESSION["form_errors"]`
- Pemertahanan nilai masukan: `$_SESSION["old_input"]`
- Penutupan statement: `mysqli_stmt_close()`

**Hasil pemeriksaan aktual:**
Kueri dijalankan setelah parameter diikat. Keberhasilan dan kegagalan eksekusi ditangani dengan pesan session yang sesuai, nilai masukan dipertahankan saat gagal, dan statement ditutup setelah digunakan.

**Status:** Selesai

## G.6 Penanganan Hasil dan Kegagalan UPDATE

**Hasil pemeriksaan kode:**
- Record tidak ditemukan atau tidak dapat diperiksa: Ditangani
- Kueri UPDATE gagal disiapkan: Ditangani
- Eksekusi UPDATE gagal: Ditangani
- Eksekusi UPDATE berhasil: Ditangani
- Nilai masukan dipertahankan ketika gagal: Ya
- Statement ditutup: Ya
- Kode CREATE P13 tetap dipertahankan: Ya

**Catatan hasil pemeriksaan:**
Cabang UPDATE memeriksa keberadaan record sebelum menjalankan kueri dan menangani setiap kondisi berhasil maupun gagal. Kode CREATE tetap tersedia pada cabang else.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## H.1 Memahami Pola PRG
- Metode pengiriman formulir: POST
- Metode setelah redirect: GET
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
- Penyimpanan pesan sementara: Session

**Hasil pemeriksaan aktual:**
Formulir tambah dan edit menggunakan method="post", dan pemrosesan POST dilakukan sebelum HTML ditampilkan. Setelah diproses, peramban diarahkan ke halaman GET.

**Status:** Selesai

## H.2 Penentuan Tujuan Redirect
- Variabel pemeriksaan: `$updateGagal`
- Kondisi: Aksi `update` dan terdapat pesan kesalahan.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`
- Tujuan ketika UPDATE berhasil: `index.php#contact`
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`

**Hasil pemeriksaan aktual:**
Tujuan redirect ditentukan berdasarkan $updateGagal. UPDATE yang gagal kembali ke formulir edit record yang sama, sedangkan UPDATE yang berhasil dan proses CREATE kembali ke index.php#contact. Redirect hanya ditulis satu kali di akhir blok POST.

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## H.3 Pemertahanan Konteks Edit

**Hasil pemeriksaan kode:**
- Kondisi kegagalan UPDATE: Sesuai
- Primary key disertakan pada tujuan redirect ketika gagal: Ya
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`
- Tujuan redirect ketika berhasil: `index.php#contact`

**Catatan hasil pemeriksaan:**
Kondisi kegagalan membaca pesan pada $_SESSION["form_errors"], sehingga kegagalan validasi, record tidak ditemukan, maupun kegagalan query mengarahkan kembali ke formulir edit dengan ID yang sama.

**Status:** Selesai

## H.4 Penampilan Flash Message
- Variabel pesan kesalahan: `$errors`
- Variabel pesan keberhasilan: `$statusValidasi`
- Tampilan pesan kesalahan: `form-feedback-error`
- Tampilan pesan keberhasilan: `form-feedback-success`
- Fungsi penanganan keluaran: `bersihkan()`

**Hasil pemeriksaan aktual:**
- Pesan kesalahan: Tersedia
- Pesan keberhasilan: Tersedia
- Posisi pesan: Sebelum formulir

**Status:** Selesai

## H.5 Pengelolaan Flash Message dan Session

**Hasil pemeriksaan aktual:**
- Pengambilan `form_errors`: Sesuai
- Pengambilan `status_validasi`: Sesuai
- Pengambilan `old_input`: Sesuai
- Pemeriksaan `hasOldInput`: Sesuai
- Pengambilan `blokir_form`: Sesuai
- Penghapusan session setelah diambil: Sesuai

**Status:** Selesai

**Catatan kendala:**
Tidak ada

## I.1 Penyimpanan Nilai Masukan ke Session

**Hasil pemeriksaan kode:**
- Validasi gagal: Tersedia
- Record tidak ditemukan: Tersedia
- Kueri UPDATE gagal disiapkan: Tersedia
- Eksekusi UPDATE gagal: Tersedia

**Catatan hasil pemeriksaan:**
Nilai $oldInput disimpan ke $_SESSION["old_input"] pada keempat kondisi kegagalan, tanpa penyimpanan berulang di luar kondisi tersebut.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**
Tidak ada

## I.2 Pengambilan Nilai Masukan dari Session

**Hasil pemeriksaan kode:**
- Pengambilan `$oldInput`: Sesuai
- Deklarasi `$hasOldInput`: Sesuai
- Penghapusan `$_SESSION["old_input"]`: Sesuai
- Urutan penempatan kode: Sesuai

**Catatan hasil pemeriksaan:**
$oldInput diambil dari session, $hasOldInput dideklarasikan setelahnya, lalu session old_input dihapus. Semuanya berada sebelum penentuan sumber nilai formulir.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**
Tidak ada

## I.3 Penentuan Sumber Nilai Formulir

**Hasil pemeriksaan kode:**
- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat old input: Sesuai
- `$nilaiForm` menggunakan `$oldInput` ketika old input tersedia: Sesuai
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai

**Catatan hasil pemeriksaan:**
$nilaiForm dan $minatForm sudah menggunakan $hasOldInput, sehingga masukan terakhir pengguna diprioritaskan. Jika tidak ada, data record dari basis data yang digunakan.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**
Tidak ada

## I.4 Pengujian Pemertahanan Nilai Formulir

**Data record yang diuji:**
- ID record: 1
- Nama: kila

**Hasil pengujian:**

| Elemen formulir | Hasil tampilan |
| --- | --- |
| Nama | Sesuai |
| Email | Sesuai |
| Semester | Sesuai |
| Tanggal | Sesuai |
| Radio jenis pesan | Sesuai |
| Checkbox minat | Sesuai |
| Select program studi | Sesuai |
| Pesan | Sesuai |

**Catatan hasil pengujian:**
Pengujian dilakukan dengan mengisi semester 0 pada record ID 1. Validasi menolak perubahan, dan nilai yang dikirim sebelumnya ditampilkan kembali pada formulir edit.

**Status pengujian:** Berhasil

**Catatan kendala:**
Tidak ada

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan

**Hasil pengujian primary key tidak valid:**
- ID yang diuji: abc
- Pesan kesalahan: Ditampilkan
- Formulir: Diblokir

**Hasil pengujian record tidak ditemukan:**
- ID yang diuji: 122
- Pesan kesalahan: Ditampilkan
- Formulir edit: Ditampilkan
- Tombol Simpan Perubahan: Tidak ditampilkan

**Catatan hasil pengujian:**
Primary key tidak valid ditolak dengan pesan kesalahan dan formulir diblokir. Untuk ID yang tidak memiliki record, aplikasi menampilkan pesan data tidak ditemukan tanpa tombol Simpan Perubahan.

**Status pengujian:** Berhasil

**Catatan kendala:**
Tidak ada

## J.1 Memastikan Pemisahan Aksi Formulir

**Hasil pemeriksaan formulir tambah:**
- Nilai `aksi`: tambah
- Primary key: Tidak dikirimkan

**Hasil pemeriksaan formulir edit:**
- Nilai `aksi`: update
- Primary key: 1

**Hasil pemeriksaan record tidak ditemukan:**
- Aksi UPDATE: Tidak dikirimkan
- Primary key UPDATE: Tidak dikirimkan

**Catatan hasil pemeriksaan:**
Formulir tambah mengirimkan aksi tambah tanpa primary key. Formulir edit mengirimkan aksi update beserta ID record. Jika record tidak ditemukan, keduanya tidak dikirimkan.

**Status:** Selesai

## J.2 Memastikan Formulir Edit Berdasarkan Record

**Hasil pemeriksaan record ditemukan:**
- Data awal formulir: Ditampilkan
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan

**Hasil pemeriksaan record tidak ditemukan:**
- Pesan data tidak ditemukan: Ditampilkan
- Tombol pengiriman formulir: Tidak ditampilkan

**Hasil pemeriksaan mode tambah:**
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Catatan hasil pengujian:**
Record yang ditemukan menampilkan data awal beserta tombol Simpan Perubahan dan tautan Batal. Record yang tidak ditemukan hanya menampilkan pesan tanpa tombol pengiriman. Mode tambah tetap menampilkan tombol Kirim dan Batal.

**Status:** Selesai

## J.3 Menerapkan dan Menguji Kondisi Penampilan Formulir
- Kondisi penampilan: `if (!$blokirForm)`
- Pengujian kondisi normal: Formulir ditampilkan
- Pengujian sementara `$blokirForm = true`: Formulir disembunyikan
- Setelah perintah sementara dihapus: Formulir ditampilkan
- Perintah pengujian sementara: Sudah dihapus

**Catatan hasil pengujian:**
Formulir tampil pada kondisi normal, tersembunyi saat $blokirForm diatur true untuk sementara, dan tampil kembali setelah perintah tersebut dihapus.

**Status:** Selesai

## J.4 Memverifikasi Hasil UPDATE melalui READ

**Data record yang diuji:**
- ID record: 1
- Nama sebelum UPDATE: kila
- Nama setelah UPDATE: bahari

**Hasil pengujian:**
- Proses UPDATE: Berhasil
- Pesan keberhasilan: Ditampilkan
- Data terbaru pada READ: Ditampilkan
- Kesesuaian data hasil READ: Sesuai

**Catatan hasil pengujian:**
Nama pada record ID 1 berhasil diperbarui dari kila menjadi bahari. Pesan keberhasilan ditampilkan, dan daftar data kontak menampilkan nama terbaru.

**Status:** Berhasil

**Catatan kendala:**
Tidak ada

tbl_kontak_2622500003