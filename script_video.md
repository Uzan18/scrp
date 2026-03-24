# 🎬 Script Video Demo - Sistem Manajemen Restoran CPMK-01
> Fauzan Malik Arkan — H1D024036 | Pemrograman Web

---

## ⏱️ Total Durasi Target: ~8-10 Menit

---

## 🎬 BAGIAN 1 — PEMBUKAAN (0:00 - 0:45)

**[Tampilkan: Halaman GitHub Repo / README]**

> "Halo! Perkenalkan, saya Fauzan Malik Arkan, NIM H1D024036, mahasiswa Informatika.
> Pada video ini saya akan mendemonstrasikan proyek CPMK-01: Sistem Manajemen Restoran dan Menu,
> yang dibangun menggunakan PHP 8 dengan paradigma Object-Oriented Programming secara murni,
> serta PDO sebagai satu-satunya lapisan akses ke database — tanpa framework, tanpa library eksternal."

---

## 🎬 BAGIAN 2 — PENJELASAN ARSITEKTUR KODE (0:45 - 2:30)

**[Tampilkan: folder `classes/` di VS Code / file explorer]**

> "Sebelum demo, mari kita lihat sekilas arsitektur kode. Seluruh logika bisnis
> diorganisir dalam folder `classes`. Ada 11 class utama."

**[Buka `classes/Database.php`]**

> "Pertama, class `Database`. Ini menggunakan pola Singleton. Perhatikan properti statis
> `$instance` dan konstruktor yang bersifat `private`. Ini memastikan koneksi PDO hanya dibuat
> satu kali sepanjang aplikasi berjalan — efisien dan konsisten."

**[Buka `classes/BaseModel.php`]**

> "Kedua, class `BaseModel` yang dideklarasikan sebagai abstract class. Ini adalah parent
> dari semua model. Di sini tersedia method `all()`, `find()`, `delete()`, dan `countAll()`
> yang bisa diwarisi semua child class — ini adalah implementasi Inheritance."

**[Buka `classes/User.php`]**

> "Ketiga, contoh child class `User` yang meng-extend BaseModel. Perhatikan semua properti
> seperti `$id`, `$username`, `$password` semuanya bersifat `private` — ini adalah Enkapsulasi.
> Akses hanya bisa dilakukan melalui getter dan setter. Bahkan `setPassword()` secara internal
> langsung menjalankan `password_hash` — logika keamanan tersembunyi dari luar class."

**[Buka `classes/Session.php`]**

> "Terakhir, class `Session` yang mengelola CSRF token. Ada tiga method:
> `generateCsrfToken()` menghasilkan token 64 karakter berbasis `random_bytes`,
> `csrfField()` menyisipkan token ini ke setiap form sebagai input hidden,
> dan `verifyCsrfToken()` memvalidasi token menggunakan `hash_equals` yang timing-safe
> untuk mencegah serangan timing attack."

---

## 🎬 BAGIAN 3 — DEMO FITUR 1: DIGITAL MENU (2:30 - 3:30)

**[Buka browser: http://localhost/CPMK_Pemweb/public/digital-menu]**

> "Fitur pertama adalah Digital Menu — halaman publik yang bisa diakses tanpa login,
> mensimulasikan pelanggan yang scan QR code di meja. Menu ditampilkan berdasarkan kategori,
> lengkap dengan foto, harga, deskripsi, dan indikator apakah menu pedas atau tidak."

**[Klik menu, tunjukkan rekomendasi]**

> "Perhatikan, di setiap detail menu terdapat rekomendasi 'Sering Dipesan Bersama'.
> Ini adalah fitur bonus Smart Recommendation yang menggunakan self-join pada tabel
> `order_details` untuk menemukan item yang paling sering muncul dalam transaksi yang sama."

---

## 🎬 BAGIAN 4 — DEMO LOGIN & ROLE (3:30 - 4:15)

**[Buka halaman login]**

> "Sekarang kita masuk ke sistem. Login menggunakan `password_verify()` — password
> tidak pernah disimpan dalam bentuk teks biasa, hanya hash BCRYPT."

**[Login sebagai admin1]**

> "Saya login sebagai admin. Admin memiliki akses penuh: manajemen user, menu, kategori,
> meja, dan laporan. Coba saya buka halaman User Management — role lain seperti kasir
> dan pelayan tidak bisa mengakses ini. Ini dijaga oleh class `Middleware`."

---

## 🎬 BAGIAN 5 — DEMO CRUD & ORDER (4:15 - 5:30)

**[Tampilkan CRUD menu]**

> "Admin bisa menambah, mengubah, dan menghapus menu. Semua operasi menggunakan
> PDO Prepared Statements — tidak ada query yang menerima input langsung dari pengguna."

**[Login sebagai pelayan1, buat order baru]**

> "Sekarang saya login sebagai pelayan. Pelayan bisa membuat pesanan baru.
> Pilih meja, tambahkan menu, kemudian submit. Pesanan masuk dengan status `pending`."

**[Tampilkan update status dapur]**

> "Dapur bisa mengubah status menjadi `cooking`, kemudian `ready`, lalu `served`.
> Setiap status memiliki indikator warna yang berbeda sebagai visual feedback."

---

## 🎬 BAGIAN 6 — DEMO SPLIT BILL & STRUK (5:30 - 6:45)

**[Login sebagai kasir, buka order aktif]**

> "Fitur unggulan pertama: Split Bill. Kasir bisa memisahkan tagihan satu meja
> menjadi beberapa bagian. Pilih item untuk masing-masing pelanggan,
> sistem menghitung total per bagian secara otomatis — murni PHP native, tanpa library."

**[Klik Cetak Struk]**

> "Setelah split, kasir bisa mencetak struk masing-masing pelanggan. Struk didesain
> dengan lebar 80mm, font monospace, dan CSS `@media print` agar kompatibel dengan
> printer thermal standar restoran — tidak menggunakan library PDF sama sekali."

---

## 🎬 BAGIAN 7 — DEMO BEST SELLER & HAPPY HOUR (6:45 - 7:45)

**[Buka halaman laporan Best Seller]**

> "Fitur laporan Best Seller menggunakan query JOIN antara tabel `order_details` dan
> `menu_items` dengan `GROUP BY` dan `ORDER BY SUM(quantity) DESC` untuk menampilkan
> 5 menu terlaris hari ini dan bulan ini."

**[Buka halaman digital menu, tunjukkan badge diskon]**

> "Fitur bonus Happy Hour: admin mendefinisikan rentang waktu diskon per kategori di database.
> Sistem secara otomatis mendeteksi diskon aktif menggunakan `CURTIME() BETWEEN start_time AND end_time`,
> dan menerapkannya ke harga menu — tanpa perlu intervensi manual."

---

## 🎬 BAGIAN 8 — PENUTUP (7:45 - 8:30)

**[Tampilkan README / GitHub repo]**

> "Sebagai penutup, proyek ini mengimplementasikan semua persyaratan CPMK-01:
> 11 class dengan OOP penuh, Singleton pattern, Inheritance, Enkapsulasi,
> PDO Prepared Statements 100%, autentikasi aman, CSRF protection, dan 5 fitur utama
> beserta 2 fitur bonus. Source code tersedia di repository GitHub yang sudah di-set private
> dengan collaborator dosen."

> "Terima kasih sudah menonton! Jika ada pertanyaan, silakan hubungi melalui kolom komentar
> atau melalui platform perkuliahan. Semoga bermanfaat!"

---

## 📋 CHECKLIST SEBELUM REKAM

- [ ] XAMPP sudah berjalan (Apache + MySQL)
- [ ] Database `cpmk_restoran` sudah di-import dari `database.sql`
- [ ] Browser sudah dibuka di tab yang bersih
- [ ] Resolusi layar 1920x1080 atau minimal 1280x720
- [ ] Mikrofon sudah ditest, tidak ada noise
- [ ] Buka VS Code di samping browser untuk tampilkan kode
- [ ] Set YouTube visibility ke **Unlisted** setelah upload
- [ ] Copy link YouTube dan cantumkan di laporan PDF

---

## 🎯 URUTAN TAB BROWSER SEBELUM REKAM

1. `http://localhost/CPMK_Pemweb/public/digital-menu` — untuk demo Fitur 1
2. `http://localhost/CPMK_Pemweb/public/` — untuk demo login
3. GitHub repository (untuk pembuka dan penutup)

---

*Script ini dibuat untuk membantu narasi demo video YouTube Tugas CPMK-01.*
*Durasi estimasi per segmen adalah panduan, sesuaikan dengan kenyamanan berbicara.*
