# MyDataSiswa (`QuestAPI_0122`)

Aplikasi Android berbasis **Jetpack Compose** untuk mengelola data siswa (Full CRUD) yang terhubung dengan REST API lokal (`http://10.0.2.2/umyTI/`) menggunakan **Retrofit**, **Kotlinx Serialization**, dan arsitektur **MVVM + Repository**.

---

## Fitur Aplikasi (CRUD)

- **Read All (Home):** Menampilkan seluruh daftar data siswa dari server (`bacaTeman.php`).
- **Create (Entry):** Menambahkan data siswa baru (`nama`, `alamat`, `telpon`) ke server (`insertTM.php`).
- **Read Detail (Detail):** Menampilkan detail satu data siswa saat kartu siswa diklik (`baca1Teman.php`).
- **Update (Edit):** Mengubah data siswa yang dipilih melalui form edit (`editTM.php`).
- **Delete (Hapus):** Menghapus data siswa dengan dialog konfirmasi (`deleteTM.php`).

---

## Endpoint API

| Operasi | Method | Endpoint |
| --- | --- | --- |
| Ambil semua siswa | `GET` | `bacaTeman.php` |
| Tambah siswa | `POST` | `insertTM.php` |
| Ambil detail 1 siswa | `GET` | `baca1Teman.php/{id}` |
| Edit data siswa | `PUT` | `editTM.php/{id}` |
| Hapus data siswa | `DELETE` | `deleteTM.php/{id}` |

---

## Screenshot Semua Operasi

### Screenshot Sebelumnya (Home & Tambah Siswa)
<img width="1857" height="1078" alt="image" src="https://github.com/user-attachments/assets/0e80e5ca-9a2b-405d-8c43-6a9bf0fb2f71" />
<img width="1857" height="1078" alt="image" src="https://github.com/user-attachments/assets/6f907af9-0bc7-498a-baeb-42583aef623b" />
<img width="1858" height="1078" alt="image" src="https://github.com/user-attachments/assets/796e1fb6-89c6-4b2d-b61b-2e6d52914073" />
<img width="1860" height="1078" alt="image" src="https://github.com/user-attachments/assets/4507bf7a-64f4-42a6-b1bf-be41d5909601" />

---

### 1. Halaman Home — Menampilkan Daftar Siswa (`GET`)
<!-- Tempel screenshot halaman Home yang menampilkan daftar siswa di sini -->

### 2. Halaman Tambah Siswa — Form & Hasil Tambah (`POST`)
<!-- Tempel screenshot form Tambah Siswa dan hasil data baru di halaman Home di sini -->

### 3. Halaman Detail Siswa (`GET` Detail)
<!-- Tempel screenshot halaman Detail Siswa setelah kartu siswa diklik di sini -->

### 4. Halaman Edit Siswa — Form Edit & Hasil Update (`PUT`)
<!-- Tempel screenshot halaman Edit Siswa saat diubah dan hasil data terbaru di Home/Detail di sini -->

### 5. Hapus Siswa — Dialog Konfirmasi & Hasil Hapus (`DELETE`)
<!-- Tempel screenshot dialog konfirmasi "Perhatian ! / Apakah yakin akan menghapus ini ?" dan hasil di Home setelah data terhapus di sini -->

### 6. Database (`phpMyAdmin`) *(Opsional)*
<!-- Tempel screenshot tabel teman di phpMyAdmin setelah operasi CRUD di sini -->
