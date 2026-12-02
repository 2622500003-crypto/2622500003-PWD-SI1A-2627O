# Pertemuan 10 - Pemrograman Web Dasar (IS205)

=== Fitur dan Pengembangan ===
[Baseline_P9] : Seluruh berkas hasil pertemuan-09 diduplikasi ke direktori pertemuan-10 untuk dijadikan titik awal, tanpa ada kode P9 yang diubah.

[Lingkungan_Laragon] : Server lokal disiapkan melalui Laragon dengan layanan Apache dan MySQL aktif, sehingga proyek bisa dibuka lewat localhost.

[phpMyAdmin] : phpMyAdmin dipakai sebagai alat bantu untuk mengelola database MySQL dari browser.

[Data_Atribut_Jenis] : Formulir Kontak dari P9 dibedah untuk mendata seluruh input beserta atribut name dan tipe inputnya.

[Data_Disimpan] : Ditetapkan data formulir yang masuk ke database. Data profil seperti NIM dan program studi mahasiswa di halaman profil tidak ikut disimpan.

[Data_Minat] : Pilihan checkbox minat[] yang bisa lebih dari satu digabung menjadi satu nilai teks dengan pemisah koma, misalnya "HTML, CSS".

[Nama_Database_Tabel] : Penamaan memakai pola db_pwd_NIM untuk database dan tbl_kontak_NIM untuk tabel, dengan NIM diganti 2622500003 (db_pwd_2622500003 dan tbl_kontak_2622500003).

[Atribut_Tipe_Data] : Tiap kolom diberi tipe data sesuai isinya: VARCHAR untuk teks, TINYINT untuk semester, dan DATE untuk tanggal kunjungan.

[Primary_Key] : Kolom id ditambahkan sebagai kunci utama dengan tipe INT dan AUTO_INCREMENT agar nomor urut terisi otomatis.

[Struktur_Tabel] : Rancangan akhir tabel terdiri dari sembilan kolom: id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, dan pesan.

[Buat_Database] : Database db_pwd_2622500003 dibuat lewat menu Databases di phpMyAdmin.

[Buat_Tabel] : Tabel tbl_kontak_2622500003 dibuat dengan sembilan kolom melalui fitur Create new table.

[Struktur_Sembilan_Kolom] : Nama, tipe, panjang, serta indeks PRIMARY dan A_I diisi pada tiap kolom sesuai rancangan, lalu disimpan dengan tombol Save.

[DDL_SQL] : Dipelajari bahwa database dan tabel bisa dibuat lewat perintah CREATE DATABASE, USE, dan CREATE TABLE sebagai alternatif dari antarmuka grafis.

[Verifikasi_Struktur] : Struktur tabel dicek lewat tab Structure dan perintah DESCRIBE untuk memastikan kecocokan dengan rancangan.

[Insert_Data] : Data awal dimasukkan lewat tab Insert di phpMyAdmin, dengan kolom id dikosongkan karena terisi otomatis.

[SQL_Insert] : Dipelajari cara memasukkan data lewat perintah INSERT INTO beserta daftar kolom dan nilainya.

[Browse_Data] : Data yang sudah tersimpan ditampilkan melalui tab Browse untuk dicek ulang.

[Validasi_Data] : Isi setiap kolom dicocokkan dengan aturan formulir P9, dan data yang keliru diperbaiki lewat fitur Edit.

[Pengaturan_Ekspor] : Ditentukan bahwa ekspor memakai metode Quick dengan format SQL.

[Ekspor_SQL] : Database diekspor menjadi berkas db_pwd_2622500003.sql lalu dipindahkan ke direktori pertemuan-10.

[Cek_Berkas_SQL] : Berkas hasil ekspor dibuka di VS Code untuk memeriksa perintah CREATE TABLE dan INSERT INTO di dalamnya.

=== Langkah Pengujian dan Hasil Aktual ===
[Baseline_P9] : [LANGKAH PENGUJIAN : Buka folder pertemuan-09, pastikan berkas aplikasi ada dan halaman bisa dijalankan. Lalu salin semuanya ke pertemuan-10 dan jalankan ulang.] [HASIL AKTUAL : Berhasil. Isi pertemuan-10 sama dengan pertemuan-09 dan halaman formulir berjalan normal.]

[Lingkungan_Laragon] : [LANGKAH PENGUJIAN : Buka Laragon, klik Start All, pastikan Apache dan MySQL berstatus berjalan, lalu akses proyek P10 lewat localhost.] [HASIL AKTUAL : Berhasil. Apache dan MySQL berjalan dan proyek P10 terbuka di browser.]

[phpMyAdmin] : [LANGKAH PENGUJIAN : Buka phpMyAdmin lewat tombol Database di Laragon atau alamat http://localhost/phpmyadmin/, login dengan username root dan password kosong.] [HASIL AKTUAL : Berhasil. phpMyAdmin terbuka dan menampilkan antarmuka pengelolaan database MySQL.]

[Data_Atribut_Jenis] : [LANGKAH PENGUJIAN : Buka pertemuan-10/index.php, periksa tiap input pada formulir Kontak. ~~Data~~ = nama, email, semester, tanggal kunjungan, jenis pesan, topik yang diminati, program studi, pesan. ~~Atribut~~ = nama, email, semester, tanggal, jenis_pesan, minat[], prodi, pesan. ~~Jenis~~ = Text, Email, Number, Date, Radio, Checkbox, Select, Textarea.] [HASIL AKTUAL : Kedelapan data beserta atribut dan jenisnya terdata lengkap dan sesuai kode.]

[Data_Disimpan] : [LANGKAH PENGUJIAN : Bandingkan elemen formulir dengan data profil di halaman, lalu pisahkan mana yang dikirim lewat formulir.] [HASIL AKTUAL : Hanya delapan data formulir yang ditetapkan untuk disimpan; data profil tidak masuk.]

[Data_Minat] : [LANGKAH PENGUJIAN : Periksa dua checkbox name="minat[]" dan bayangkan tiga kondisi pilihan: HTML saja, CSS saja, dan keduanya.] [HASIL AKTUAL : Nilai yang akan disimpan adalah "HTML", "CSS", dan "HTML, CSS" dalam satu kolom.]

[Nama_Database_Tabel] : [LANGKAH PENGUJIAN : Cek penulisan nama database dan tabel dengan pola yang ditentukan, pastikan NIM 2622500003 sudah terpasang.] [HASIL AKTUAL : Nama database db_pwd_2622500003 dan tabel tbl_kontak_2622500003 sesuai pola.]

[Atribut_Tipe_Data] : [LANGKAH PENGUJIAN : Cocokkan delapan atribut dan tipe datanya dengan batasan input di formulir P9.] [HASIL AKTUAL : Tipe data dan panjang karakter sudah sesuai karakter masing-masing input.]

[Primary_Key] : [LANGKAH PENGUJIAN : Pastikan atribut id bertipe INT, ditetapkan PRIMARY KEY, dan memakai AUTO_INCREMENT.] [HASIL AKTUAL : Atribut id sudah memenuhi ketiga ketentuan tersebut.]

[Struktur_Tabel] : [LANGKAH PENGUJIAN : Periksa ulang sembilan atribut, pastikan hanya id yang menjadi PRIMARY KEY.] [HASIL AKTUAL : Rancangan final berisi sembilan atribut dan sesuai data formulir Kontak.]

[Buat_Database] : [LANGKAH PENGUJIAN : Di menu Databases isi nama db_pwd_2622500003, klik Create, lalu lihat daftar database.] [HASIL AKTUAL : Berhasil. Database db_pwd_2622500003 muncul di daftar dan panel navigasi.]

[Buat_Tabel] : [LANGKAH PENGUJIAN : Pilih db_pwd_2622500003, isi nama tbl_kontak_2622500003 dengan jumlah kolom 9, lalu klik Create.] [HASIL AKTUAL : Berhasil. Formulir struktur tabel tampil dengan nama yang benar dan sembilan baris kolom.]

[Struktur_Sembilan_Kolom] : [LANGKAH PENGUJIAN : Isi seluruh kolom sesuai rancangan, atur id ke indeks PRIMARY dan centang A_I, lalu klik Save.] [HASIL AKTUAL : Berhasil. Tabel tersimpan dengan sembilan kolom, id sebagai PRIMARY dan AUTO_INCREMENT.]

[DDL_SQL] : [LANGKAH PENGUJIAN : Bandingkan perintah CREATE DATABASE, USE, dan CREATE TABLE dengan hasil pengerjaan lewat antarmuka.] [HASIL AKTUAL : Nama database, nama tabel, dan sembilan atribut pada perintah SQL sama dengan hasil di phpMyAdmin.]

[Verifikasi_Struktur] : [LANGKAH PENGUJIAN : Buka tab Structure, cek nama, tipe, panjang, serta indeks PRIMARY dan AUTO_INCREMENT pada id. Jalankan juga DESCRIBE tbl_kontak_2622500003;] [HASIL AKTUAL : Structure dan DESCRIBE menampilkan sembilan atribut sesuai rancangan, tanpa ketidaksesuaian.]

[Insert_Data] : [LANGKAH PENGUJIAN : Pada tab Insert isi semua kolom kecuali id, lalu klik Go. Untuk minat yang dipilih dua-duanya, isi "HTML, CSS".] [HASIL AKTUAL : Berhasil. Data tersimpan dan id terisi otomatis.]

[SQL_Insert] : [LANGKAH PENGUJIAN : Jalankan perintah INSERT INTO tbl_kontak_2622500003 (...) VALUES (...); di tab SQL tanpa menyertakan id.] [HASIL AKTUAL : Berhasil. Satu baris baru bertambah dan id terisi oleh AUTO_INCREMENT.]

[Browse_Data] : [LANGKAH PENGUJIAN : Buka tab Browse, periksa tiap baris, nilai id, dan tampilan kolom minat sebagai teks.] [HASIL AKTUAL : Data tampil sesuai input, id berurutan otomatis, dan minat tampil sebagai teks.]

[Validasi_Data] : [LANGKAH PENGUJIAN : Cek isi tiap kolom terhadap aturan formulir P9. Jika ada yang salah, perbaiki dengan Edit lalu periksa lagi di Browse.] [HASIL AKTUAL : Seluruh data sudah sesuai ketentuan dan tidak ada yang perlu diperbaiki.]

[Pengaturan_Ekspor] : [LANGKAH PENGUJIAN : Pastikan pengaturan ekspor yang dicatat adalah metode Quick dan format SQL.] [HASIL AKTUAL : Pengaturan ekspor sudah tepat: Quick dan SQL.]

[Ekspor_SQL] : [LANGKAH PENGUJIAN : Pilih db_pwd_2622500003, buka tab Export, pilih Quick dan format SQL, klik Export, simpan sebagai db_pwd_2622500003.sql, lalu pindahkan ke pertemuan-10.] [HASIL AKTUAL : Berhasil. Berkas db_pwd_2622500003.sql ada di direktori pertemuan-10.]

[Cek_Berkas_SQL] : [LANGKAH PENGUJIAN : Buka db_pwd_2622500003.sql di VS Code, cari CREATE TABLE dan INSERT INTO, lalu cocokkan dengan struktur tabel dan data di Browse.] [HASIL AKTUAL : Berkas memuat struktur tbl_kontak_2622500003 dan data awal, dan semuanya cocok.]

=== Riwayat Pengembangan (COMMIT) ===
Pada akhir materi keseluruhan, saya melakukan commit secara total sesuai modul pada akhir.
[Pertemuan-10] : menyalin artefak pertemuan-07 ke pertemuan-10 sebagai baseline
[Pertemuan-10] : menyiapkan direktori dan lingkungan Pengembangan Pertemuan-10
[Pertemuan-10] : memeriksa kesiapan phpMyAdmin dan repositori Pertemuan-10
[Pertemuan-10] : mengidentifikasi kebutuhan data formulir kontak p10
[pertemuan-10] : menentukan data formulir yang akan disimpan ke basis data
[pertemuan-10] : menentukan representasi data pilihan minat
[pertemuan-10] : menentukan nama basis data dan tabel p10
[pertemuan-10] : merancang atribut dan tipe data tabel kontak
[pertemuan-10] : menentukan primary key dan auto increment tabel kontak
[pertemuan-10] : memeriksa rancangan akhir struktur tabel kontak
[pertemuan-10] : db_pwd_2622500003 & tbl_kontak_2622500003
[pertemuan-10] : memasukkan data awal ke tabel kontak
[pertemuan-10] : mempelajari perintah sql insert
[pertemuan-10] : memeriksa data awal pada tabel kontak
[pertemuan-10] : memeriksa dan memperbaiki data awal tabel kontak
[pertemuan-10] : menentukan pengaturan ekspor basis data
[pertemuan-10] : mengekspor basis data ke berkas SQL
[pertemuan-10] : memeriksa kelengkapan berkas ekspor SQL