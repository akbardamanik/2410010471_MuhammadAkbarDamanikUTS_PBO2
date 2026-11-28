# Aplikasi CRUD Data Siswa - TK Nurmala Hati (`UTS_2410010471`)

Aplikasi desktop berbasis Java Swing & MySQL untuk mengelola data siswa (Tambah, Tampil, Ubah, dan Hapus data).

## Alur Penggunaan & Tangkapan Layar

1. **Halaman Login**
   Pengguna memasukkan `Username` (`admin`) dan `Password` (`admin123`), lalu menekan tombol **LOGIN**.
   ![Halaman Login](Screenshot%202026-11-28%20224000.png)

2. **Notifikasi Login Berhasil**
   Sistem memvalidasi akun ke database MySQL dan menampilkan pesan selamat datang.
   ![Notifikasi Login Berhasil](Screenshot%202026-11-28%20224013.png)

3. **Menu Utama**
   Setelah login berhasil, pengguna diarahkan ke dashboard utama dan menekan tombol **DATA SISWA**.
   ![Menu Utama](Screenshot%202026-11-28%20224023.png)

4. **Form Data Siswa & Proses CRUD**
   - **Tampil Data (Read):** Seluruh data dari tabel `tbl_siswa` otomatis dimuat ke dalam tabel.
   - **Klik Tabel:** Memilih salah satu baris data akan mengisi form secara otomatis untuk diubah atau dihapus.
   - **Simpan / Ubah / Hapus / Batal:** Tombol aksi untuk mengelola data langsung ke database.
   ![Form Data Siswa](Screenshot%202026-11-28%20224034.png)

5. **Verifikasi Database (phpMyAdmin)**
   Data yang disimpan atau diubah melalui aplikasi tersinkronisasi langsung dengan tabel `tbl_siswa` pada database `pendidikan_2410010471`.
   ![Database phpMyAdmin](Screenshot%202026-11-28%20224051.png)
