# Pertemuan 11 - Analisis Kebutuhan Data dan Dasar MySQL Satu Tabel

=== Fitur dan Pengembangan ===
[Baseline_P10] : Hasil kerja pertemuan-10 digandakan ke folder pertemuan-11 sebagai fondasi, dan isi kodenya dibiarkan apa adanya pada tahap ini.

[Lingkungan_Laragon] : Laragon dijalankan dengan Apache dan MySQL aktif, supaya aplikasi P11 bisa diakses lewat alamat localhost.

[Kesiapan_Database] : Database db_pwd_2622500003 dan tabel tbl_kontak_2622500003 dicek ulang di phpMyAdmin agar siap dipakai oleh PHP.

[Konsep_Integrasi] : Dipelajari pembagian peran PHP (memproses data) dan MySQL (menyimpan data), fungsi mysqli_connect(), mysqli_query(), dan mysqli_fetch_assoc(), serta urutan tujuh tahap dari permintaan browser sampai data tampil.

[Berkas_Koneksi] : Dibuat berkas baru koneksi.php di folder pertemuan-11 untuk menampung seluruh urusan koneksi ke MySQL.

[Parameter_Koneksi] : Empat parameter koneksi ditulis di koneksi.php: host localhost, user root, password kosong, dan database db_pwd_2622500003.

[Pelaporan_Kesalahan] : Pelaporan error bawaan MySQLi dimatikan dengan mysqli_report(MYSQLI_REPORT_OFF) agar kegagalan bisa ditangani lewat kode sendiri.

[Koneksi_MySQLi] : Koneksi dibuat dengan mysqli_connect() dan hasilnya disimpan di variabel $koneksi, disertai pengecekan if (!$koneksi) yang menghentikan program dengan die() bila koneksi gagal.

[Uji_Koneksi_Berhasil] : Dibuat berkas sementara uji_koneksi.php hanya untuk melihat pesan keberhasilan koneksi, lalu dihapus setelah pengujian selesai.

[Uji_Koneksi_Gagal] : Nama database sengaja diganti dengan nama yang tidak ada untuk melihat reaksi aplikasi saat koneksi gagal, kemudian dikembalikan ke nama yang benar.

[Require_Once] : Dipelajari require_once() untuk memuat koneksi.php sekali saja sehingga variabel $koneksi bisa dipakai di halaman lain.

[Integrasi_Index] : Pada awal index.php ditambahkan pemuatan fungsi.php dan koneksi.php dengan require_once().

[Alur_Ketersediaan_Koneksi] : Dipastikan index.php memuat koneksi.php sebelum kode lain yang butuh $koneksi, dan pengecekan gagal-tidaknya koneksi cukup berada di koneksi.php.

[Uji_Integrasi] : Halaman utama dibuka lewat browser untuk memastikan integrasi koneksi berjalan dan pesan gagal muncul bila koneksi bermasalah.

[Kueri_Select] : Variabel $sql diisi kueri SELECT * FROM tbl_kontak_2622500003 untuk mengambil seluruh data kontak.

[Mysqli_Query] : Kueri dijalankan memakai mysqli_query($koneksi, $sql) dan hasilnya ditampung di $hasil.

[Kegagalan_Kueri] : Ditambahkan pengecekan if (!$hasil) agar program berhenti dengan pesan yang jelas ketika kueri gagal dijalankan.

[Fetch_Assoc] : Setiap baris hasil kueri diambil dengan perulangan while dan mysqli_fetch_assoc(), lalu dikumpulkan ke larik $dataKontak.

[Cek_Hasil_Data] : var_dump($dataKontak) dipakai sementara untuk melihat isi larik, lalu dihapus atau dikomentari setelah dicek.

[Tampil_Foreach] : Data session pada hasilKontak diganti dengan data dari database yang ditampilkan lewat perulangan foreach terhadap $dataKontak.

[Keamanan_Keluaran] : Setiap nilai dicetak dengan fungsi bersihkan() (htmlspecialchars), dan kolom pesan memakai nl2br() supaya pergantian baris tampil sebagai baris baru.

[Data_Kosong] : Ditambahkan kondisi if (count($dataKontak) > 0) else, sehingga bila tabel kosong halaman menampilkan keterangan bahwa belum ada data kontak.

[Ekspor_Ulang] : Database diekspor lagi (Quick, SQL) menjadi db_pwd_2622500003.sql dan ditempatkan di folder pertemuan-11.

=== Langkah Pengujian dan Hasil Aktual ===
[Baseline_P10] : [LANGKAH PENGUJIAN : Pastikan semua berkas P10 ada di pertemuan-11 dan halaman aplikasi bisa dibuka seperti sebelumnya.] [HASIL AKTUAL : Berhasil. Seluruh berkas P10 berhasil disalin ke pertemuan-11 dan halaman aplikasi dapat dijalankan seperti pada P10.]

[Lingkungan_Laragon] : [LANGKAH PENGUJIAN : Buka Laragon, klik Start All, pastikan Apache dan MySQL menyala, lalu buka folder pertemuan-11 lewat localhost.] [HASIL AKTUAL : Berhasil. Apache dan MySQL berjalan, dan aplikasi P11 dapat diakses melalui localhost.]

[Kesiapan_Database] : [LANGKAH PENGUJIAN : Buka phpMyAdmin, pilih db_pwd_2622500003, cek tabel tbl_kontak_2622500003, lalu lihat tab Structure dan Browse.] [HASIL AKTUAL : Berhasil. Basis data db_pwd_2622500003 dan tabel tbl_kontak_2622500003 tersedia, sembilan atribut terlihat pada tab Structure, dan data kontak tampil pada tab Browse.]

[Konsep_Integrasi] : [LANGKAH PENGUJIAN : Baca bagian C dan cocokkan alur tujuh tahap dengan peran Apache, PHP, dan MySQL.] [HASIL AKTUAL : Berhasil. Peran PHP dan MySQL serta alur integrasi tujuh tahap sudah dipahami.]

[Berkas_Koneksi] : [LANGKAH PENGUJIAN : Pastikan koneksi.php ada di folder pertemuan-11 dan sejajar dengan index.php.] [HASIL AKTUAL : Berhasil. Berkas koneksi.php tersedia di direktori pertemuan-11 dan berada sejajar dengan index.php.]

[Parameter_Koneksi] : [LANGKAH PENGUJIAN : Periksa keempat variabel ($host, $user, $password, $database) dan pastikan nama database sama dengan di phpMyAdmin.] [HASIL AKTUAL : Berhasil. Parameter host, user, password, dan database tertulis sesuai konfigurasi MySQL lokal, dengan nama basis data db_pwd_2622500003.]

[Pelaporan_Kesalahan] : [LANGKAH PENGUJIAN : Pastikan mysqli_report(MYSQLI_REPORT_OFF); ada setelah deklarasi parameter koneksi dan penulisannya tepat.] [HASIL AKTUAL : Berhasil. Pemanggilan mysqli_report(MYSQLI_REPORT_OFF) tertulis setelah deklarasi parameter koneksi, dengan nama fungsi dan konstanta yang benar.]

[Koneksi_MySQLi] : [LANGKAH PENGUJIAN : Periksa pemanggilan mysqli_connect() beserta urutan parameternya, lalu cek if (!$koneksi) dan die().] [HASIL AKTUAL : Berhasil. Urutan parameter mysqli_connect() sesuai, dan pemeriksaan if (!$koneksi) dengan die() tertulis dengan benar.]

[Uji_Koneksi_Berhasil] : [LANGKAH PENGUJIAN : Buat uji_koneksi.php dengan require_once("koneksi.php") dan echo pesan, buka lewat browser, lalu hapus filenya.] [HASIL AKTUAL : Berhasil. Halaman uji_koneksi.php menampilkan pesan "Koneksi ke basis data berhasil." dan berkas sementara tersebut sudah dihapus.]

[Uji_Koneksi_Gagal] : [LANGKAH PENGUJIAN : Ubah $database ke db_tidak_tersedia, simpan, buka koneksi.php di browser, lalu kembalikan nilainya ke db_pwd_2622500003.] [HASIL AKTUAL : Berhasil. Dengan nama basis data yang salah muncul peringatan Unknown database dan pesan "Koneksi ke basis data gagal." Setelah nilai dikembalikan ke db_pwd_2622500003, pesan kegagalan tidak muncul lagi.]

[Require_Once] : [LANGKAH PENGUJIAN : Periksa nama berkas dan penulisan require_once("koneksi.php"), pastikan koneksi.php satu folder dengan index.php.] [HASIL AKTUAL : Berhasil. Nama berkas dan penulisan require_once("koneksi.php") benar, dan koneksi.php berada di direktori yang sama dengan index.php.]

[Integrasi_Index] : [LANGKAH PENGUJIAN : Lihat bagian atas index.php, pastikan fungsi.php dan koneksi.php dimuat dengan require_once() dan tidak ada salah ketik.] [HASIL AKTUAL : Berhasil. fungsi.php dan koneksi.php dimuat dengan require_once() pada awal index.php tanpa kesalahan penulisan.]

[Alur_Ketersediaan_Koneksi] : [LANGKAH PENGUJIAN : Pastikan koneksi.php dimuat sebelum kode yang memakai $koneksi dan pengecekan kegagalan hanya ada di koneksi.php.] [HASIL AKTUAL : Berhasil. index.php memuat koneksi.php sebelum kode yang memakai $koneksi, dan pemeriksaan koneksi tidak ditulis ulang di index.php.]

[Uji_Integrasi] : [LANGKAH PENGUJIAN : Buka halaman utama lewat localhost dan lihat apakah tampil normal. Jika gagal, cek lagi parameter di koneksi.php dan database.] [HASIL AKTUAL : Berhasil. Halaman utama dapat diakses dan tampil normal tanpa pesan "Koneksi ke basis data gagal."]

[Kueri_Select] : [LANGKAH PENGUJIAN : Cek nama tabel di $sql dan pastikan NIM sudah diganti dengan 2622500003.] [HASIL AKTUAL : Berhasil. Variabel $sql berisi SELECT * FROM tbl_kontak_2622500003 dan nama tabel sesuai dengan phpMyAdmin.]

[Mysqli_Query] : [LANGKAH PENGUJIAN : Pastikan mysqli_query() memakai $koneksi dan $sql, dan hasilnya disimpan di $hasil.] [HASIL AKTUAL : Berhasil. mysqli_query() memakai variabel $koneksi dari koneksi.php dan kueri pada $sql, dan hasilnya tersimpan di $hasil.]

[Kegagalan_Kueri] : [LANGKAH PENGUJIAN : Ubah nama tabel di $sql menjadi tbl_tabel_tidak_tersedia, buka halaman, lalu kembalikan nama tabel.] [HASIL AKTUAL : Berhasil. Dengan nama tabel yang salah muncul pesan "Kueri SELECT gagal dijalankan." Setelah nama tabel dikembalikan menjadi tbl_kontak_2622500003, pesan tersebut tidak muncul lagi.]

[Fetch_Assoc] : [LANGKAH PENGUJIAN : Pastikan while dengan mysqli_fetch_assoc($hasil) mengisi $dataKontak[] tiap baris.] [HASIL AKTUAL : Berhasil. Perulangan while dengan mysqli_fetch_assoc() mengisi $dataKontak dengan seluruh baris hasil kueri.]

[Cek_Hasil_Data] : [LANGKAH PENGUJIAN : Simpan index.php, buka lewat browser, baca keluaran var_dump, cek indeks id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan, lalu nonaktifkan var_dump.] [HASIL AKTUAL : Berhasil. var_dump menampilkan larik berisi data hasil kueri dengan indeks id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, dan pesan. Kode var_dump kemudian dikomentari.]

[Tampil_Foreach] : [LANGKAH PENGUJIAN : Buka halaman, lihat bagian Data Kontak dari Basis Data, dan cocokkan tiap baris dengan tab Browse di phpMyAdmin.] [HASIL AKTUAL : Berhasil. Data pada bagian Data Kontak dari Basis Data tampil di halaman dan sesuai dengan data pada tab Browse di phpMyAdmin.]

[Keamanan_Keluaran] : [LANGKAH PENGUJIAN : Periksa tiap nilai dicetak dengan bersihkan(), dan pastikan pesan yang berbaris banyak tampil dengan pergantian baris.] [HASIL AKTUAL : Berhasil. Setiap nilai tampil melalui bersihkan(), dan pesan yang memiliki pergantian baris tampil sebagai baris terpisah.]

[Data_Kosong] : [LANGKAH PENGUJIAN : Kosongkan isi tabel lewat phpMyAdmin tanpa menghapus struktur, refresh halaman, lalu masukkan lagi data awal dan refresh kembali.] [HASIL AKTUAL : Berhasil. Saat tabel kosong muncul pesan "Belum ada data kontak yang tersimpan." Setelah data awal dimasukkan kembali, data kontak tampil lagi.]

[Ekspor_Ulang] : [LANGKAH PENGUJIAN : Pilih db_pwd_2622500003, buka tab Export, pilih Quick dan SQL, simpan db_pwd_2622500003.sql ke pertemuan-11, buka di VS Code, cari CREATE TABLE dan INSERT INTO.] [HASIL AKTUAL : Berhasil. Berkas db_pwd_2622500003.sql tersimpan di pertemuan-11 dan memuat perintah CREATE TABLE tbl_kontak_2622500003 serta INSERT INTO data kontak.]

=== Riwayat Pengembangan (COMMIT) ===
Pada akhir materi keseluruhan, saya melakukan commit secara total sesuai modul pada akhir.
[pertemuan-11] : menyalin artefak pertemuan-10 ke pertemuan-11 sebagai baseline
[pertemuan-11] : menyiapkan direktori dan lingkungan pengembangan pertemuan-11
[pertemuan-11] : memeriksa kesiapan basis data dan tabel kontak P11
[pertemuan-11] : membuat berkas koneksi PHP-MySQL P11
[pertemuan-11] : menentukan parameter koneksi basis data P11
[pertemuan-11] : mengatur pelaporan kesalahan MySQLi P11
[pertemuan-11] : mengimplementasikan koneksi PHP-MySQL menggunakan MySQLi
[pertemuan-11] : menguji koneksi dari PHP ke MySQL dengan file sementara Bernama uji_koneksi.php
[pertemuan-11] : menguji penanganan kegagalan koneksi PHP-MySQL
[pertemuan-11] : menyiapkan pemuatan berkas koneksi pada P11
[pertemuan-11] : mengintegrasikan berkas koneksi pada index P11
[pertemuan-11] : memeriksa alur ketersediaan koneksi pada index P11
[pertemuan-11] : menguji integrasi koneksi PHP-MySQL pada index P11
[pertemuan-11] : menentukan kueri SELECT data kontak
[pertemuan-11] : menjalankan kueri SELECT menggunakan MySQLi
[pertemuan-11] : menambahkan pemeriksaan kegagalan kueri SELECT
[pertemuan-11] : mengambil hasil SELECT menggunakan mysqli_fetch_assoc
[pertemuan-11] : memeriksa hasil pengambilan data kontak
[pertemuan-11] : menampilkan data kontak dari basis data
[pertemuan-11] : menambahkan ekspor basis data praktikum