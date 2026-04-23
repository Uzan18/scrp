# 🎬 SCRIPT VIDEO PRESENTASI - LAPORBANYUMAS
## Ujian CPMK02 Pemrograman Web II

**Durasi Target**: ± 15 menit (min 10, max 25)
**Pembuat**: Fauzan Malik Arkan — H1D024036
**Paket Soal**: Paket 6 — Portal Pengaduan Masyarakat (LaporBanyumas)

---

## ⏱️ TIMELINE OVERVIEW

| No | Bagian | Durasi | Timestamp |
|----|--------|--------|-----------|
| A | Perkenalan | 1 menit | 00:00 – 01:00 |
| B | Demo Fitur End-to-End | 6 menit | 01:00 – 07:00 |
| C | Penjelasan Arsitektur Kode | 5 menit | 07:00 – 12:00 |
| D | Tantangan Unik & Solusi | 2 menit | 12:00 – 14:00 |
| E | Penutup | 1 menit | 14:00 – 15:00 |

---

## ═══════════════════════════════════════════════
## BAGIAN A — PERKENALAN (± 1 menit)
## ═══════════════════════════════════════════════

### 🖥️ Tampilkan: Webcam / Halaman Beranda LaporBanyumas

**[NARASI]:**

> "Assalamu'alaikum warahmatullahi wabarakatuh. Perkenalkan, nama saya **Fauzan Malik Arkan**, dengan NIM **H1D024036**. Video ini merupakan dokumentasi Ujian CPMK02 mata kuliah Pemrograman Web II."
>
> "Saya mengerjakan **Paket Soal nomor 6**, yaitu membuat **Portal Pengaduan Masyarakat** yang saya beri nama **LaporBanyumas**. Aplikasi ini dibangun menggunakan **framework Laravel 13** dengan **Tailwind CSS** dan **MySQL** sebagai database."
>
> "Aplikasi ini memiliki 3 role pengguna, yaitu **Admin**, **Petugas Dinas**, dan **Warga**. Mari kita langsung demo fitur-fiturnya."

---

## ═══════════════════════════════════════════════
## BAGIAN B — DEMO FITUR END-TO-END (± 6 menit)
## ═══════════════════════════════════════════════

### 📌 B1. Halaman Beranda / Landing Page (± 30 detik)

**🖥️ Tampilkan: http://localhost:8000**

**[NARASI]:**

> "Ini adalah halaman beranda LaporBanyumas. Di sini ada hero section yang menjelaskan tujuan portal, statistik jumlah pengaduan, dan tombol untuk masuk atau mendaftar."
>
> "Di bagian bawah ada daftar kategori pengaduan yang tersedia, seperti Infrastruktur, Lingkungan, dan sebagainya."
>
> *(Scroll ke bawah untuk menunjukkan semua bagian landing page)*

---

### 📌 B2. Register & Login sebagai Warga (± 1 menit)

**🖥️ Tampilkan: Halaman Register lalu Login**

**[NARASI]:**

> "Pertama saya akan tunjukkan fitur registrasi. Klik tombol 'Daftar' — di sini ada form pendaftaran dengan field Nama, NIK, Nomor HP, Email, dan Password."
>
> *(Isi form register dengan data contoh, lalu submit)*
>
> "Setelah berhasil mendaftar, pengguna otomatis login dan diarahkan ke dashboard. Secara default, akun baru memiliki role sebagai **Warga**."
>
> "Tapi untuk demo ini, saya akan menggunakan akun warga yang sudah disiapkan oleh seeder, yaitu **warga@example.com** dengan password **password**."
>
> *(Login dengan akun warga)*

---

### 📌 B3. Membuat Pengaduan Baru — Sebagai Warga (± 1.5 menit)

**🖥️ Tampilkan: Form Buat Pengaduan Baru**

**[NARASI]:**

> "Sekarang saya akan membuat pengaduan baru. Klik menu **'Pengaduan'** lalu **'Buat Pengaduan Baru'**."
>
> *(Klik tombol buat pengaduan baru)*
>
> "Di form ini, warga mengisi:
> - **Kategori** — pilih dari dropdown, misalnya 'Jalan Rusak'
> - **Judul** — misalnya 'Jalan Berlubang di Jl. Overtur'
> - **Deskripsi** — penjelasan detail masalahnya
> - **Lokasi** — alamat kejadian
> - **Upload Foto** — bisa upload **1 sampai 5 foto** sekaligus, masing-masing maksimal 2MB"
>
> *(Isi semua field dan upload foto, lalu submit)*
>
> "Perhatikan bahwa setelah submit, pengaduan otomatis mendapatkan **nomor tiket** unik, statusnya **'Diterima'**, dan langsung **di-route ke dinas** yang sesuai berdasarkan kategori yang dipilih. Ini yang disebut **auto-routing**."
>
> "Warga bisa melihat daftar pengaduan miliknya di halaman ini, lengkap dengan status terkini."

---

### 📌 B4. Admin Dashboard & Kelola Data Master (± 1.5 menit)

**🖥️ Tampilkan: Logout → Login sebagai Admin**

**[NARASI]:**

> "Sekarang saya logout dan masuk sebagai **Admin**. Email-nya **admin@laporbanyumas.com**, password **password**."
>
> *(Login sebagai admin)*
>
> "Ini adalah **Dashboard Admin**. Di sini terlihat:
> - **Total Laporan**, **Pending**, **Diproses**, dan **Selesai**
> - **Rata-rata Rating** dari warga
> - **Grafik distribusi** pengaduan per kategori menggunakan **Chart.js**"
>
> "Admin juga bisa mengelola **data master**. Mari kita lihat..."
>
> *(Navigasi ke menu Departemen/Dinas)*
>
> "Di sini ada CRUD untuk **Dinas/Departemen** — bisa tambah, edit, dan hapus dinas. Ada Dinas Pekerjaan Umum, Dinas Lingkungan Hidup, dan Dinas Perhubungan."
>
> *(Navigasi ke menu Kategori)*
>
> "Lalu ini adalah CRUD **Kategori**. Setiap kategori terhubung ke dinas tertentu. Misalnya kategori 'Jalan Rusak' terhubung ke Dinas Pekerjaan Umum. Inilah dasar dari **fitur auto-routing** tadi."
>
> *(Navigasi ke menu Petugas)*
>
> "Dan ini halaman kelola **Petugas**, dimana admin bisa menambahkan petugas baru dan menugaskan mereka ke dinas tertentu."

---

### 📌 B5. Manajemen Pengaduan & Update Status (± 1 menit)

**🖥️ Tampilkan: Halaman Daftar Semua Pengaduan (Admin)**

**[NARASI]:**

> "Di halaman pengaduan admin, terlihat **semua pengaduan** dari seluruh warga. Ada fitur **filter** berdasarkan status, kategori, dinas, dan rentang tanggal."
>
> *(Tunjukkan filter, pilih salah satu filter)*
>
> "Mari kita buka salah satu pengaduan untuk melihat detail dan update statusnya."
>
> *(Klik salah satu pengaduan)*
>
> "Di halaman detail, kita bisa lihat:
> - Informasi lengkap pengaduan
> - **Foto-foto** yang diupload warga
> - **Timeline status** — riwayat setiap perubahan status beserta siapa yang mengubah dan kapan
> - Form untuk **update status** dari Diterima → Diverifikasi → Diproses → Selesai atau Ditolak
> - Fitur **Re-assign Dinas** — admin bisa memindahkan pengaduan ke dinas lain jika diperlukan"
>
> *(Update status menjadi 'Diverifikasi' dengan menambahkan response/tanggapan)*
>
> "Setiap perubahan status tercatat di **timeline** secara otomatis."

---

### 📌 B6. Rating & Review — Sebagai Warga (± 30 detik)

**🖥️ Tampilkan: Logout → Login sebagai Warga**

**[NARASI]:**

> "Sekarang saya tunjukkan fitur rating. Saya login kembali sebagai warga dan membuka pengaduan yang sudah berstatus **'Selesai'**."
>
> *(Buka pengaduan yang statusnya selesai)*
>
> "Ketika pengaduan sudah selesai, warga bisa memberikan **rating bintang 1-5** dan menulis **review** sebagai feedback. Ini hanya bisa dilakukan satu kali."
>
> *(Berikan rating dan review, lalu submit)*
>
> "Rating ini akan masuk ke statistik di dashboard admin sebagai **rata-rata kepuasan warga**."

---

### 📌 B7. Dark Mode / Mode Gelap (± 15 detik)

**🖥️ Tampilkan: Toggle Dark Mode**

**[NARASI]:**

> "Sebagai fitur tambahan, saya juga mengimplementasikan **Dark Mode**. Di navigasi ada tombol toggle untuk beralih antara mode terang dan gelap."
>
> *(Klik tombol dark mode toggle)*
>
> "Mode ini **tersinkronisasi** di seluruh halaman menggunakan localStorage, jadi preferensi pengguna akan tetap tersimpan saat berpindah halaman — bahkan antara halaman beranda dan halaman dashboard."

---

## ═══════════════════════════════════════════════
## BAGIAN C — PENJELASAN ARSITEKTUR KODE (± 5 menit)
## ═══════════════════════════════════════════════

### 📌 C1. Struktur Folder Proyek (± 1 menit)

**🖥️ Tampilkan: VS Code / Editor — File Explorer**

**[NARASI]:**

> "Sekarang saya jelaskan arsitektur kode dari proyek ini. Saya menggunakan **Laravel 13** dengan pola arsitektur **MVC — Model, View, Controller**."
>
> "Struktur folder utamanya:"
>
> "Pertama, folder **`app/Models/`** — berisi 7 model Eloquent:
> - `User.php` — untuk data pengguna (Admin, Petugas, Warga)
> - `Department.php` — data dinas/departemen
> - `Category.php` — kategori pengaduan
> - `Complaint.php` — data pengaduan itu sendiri
> - `Attachment.php` — file foto lampiran
> - `StatusLog.php` — riwayat perubahan status
> - `Rating.php` — penilaian dari warga"
>
> "Kedua, folder **`app/Http/Controllers/`** — berisi controller utama:
> - `ComplaintController.php` — logika CRUD pengaduan, update status, re-assign, dan rating
> - `DepartmentController.php` — CRUD dinas
> - `CategoryController.php` — CRUD kategori
> - `PetugasController.php` — kelola petugas"
>
> "Ketiga, folder **`resources/views/`** — berisi semua file Blade template yang terorganisir per fitur: `complaints/`, `departments/`, `categories/`, `layouts/`, dan lain-lain."

---

### 📌 C2. Routing (± 45 detik)

**🖥️ Tampilkan: File `routes/web.php`**

**[NARASI]:**

> "Di file `web.php`, routing-nya saya atur seperti ini:"
>
> "Route utama `/` menampilkan halaman welcome atau landing page."
>
> "Route `/dashboard` dilindungi middleware `auth` dan `verified`. Di sini saya langsung query data statistik untuk dashboard admin — total laporan, yang pending, diproses, selesai, ditolak, rata-rata rating, dan data chart distribusi kategori."
>
> "Lalu ada group route yang dilindungi middleware `auth`, yang berisi:
> - `Route::resource('complaints', ...)` — ini otomatis bikin route CRUD lengkap
> - Route tambahan untuk `reassign` dan `rate`
> - Resource route untuk `departments`, `categories`, dan `petugas`"
>
> "Dan terakhir, require `auth.php` yang dihandle oleh **Laravel Breeze** untuk autentikasi."

---

### 📌 C3. Controller — ComplaintController (± 1.5 menit)

**🖥️ Tampilkan: File `app/Http/Controllers/ComplaintController.php`**

**[NARASI]:**

> "Controller yang paling kompleks adalah `ComplaintController`. Mari saya jelaskan method-method utamanya."
>
> "**Method `index()`** — di sini saya mengecek role user:
> - Jika **admin**, tampilkan semua pengaduan
> - Jika **petugas**, filter hanya pengaduan milik dinasnya saja menggunakan `where('assigned_department_id', $user->department_id)`
> - Jika **warga**, filter hanya pengaduan miliknya sendiri
>
> Ada juga fitur **filter** berdasarkan status, kategori, dinas, dan tanggal menggunakan conditional query."
>
> "**Method `store()`** — ini yang menghandle pembuatan pengaduan baru. Yang menarik di sini adalah fitur **auto-routing**. Perhatikan baris ini:"
>
> *(Highlight baris `'assigned_department_id' => $category->department_id`)*
>
> "Jadi ketika warga memilih kategori, sistem otomatis menetapkan dinas yang bertanggung jawab berdasarkan relasi `category->department_id`. Ini yang membuat routing otomatis tanpa perlu admin memilih dinas secara manual."
>
> "Di sini juga ada logika **multi-upload foto**. Menggunakan loop `foreach` untuk memproses hingga 5 file foto dan menyimpannya ke storage."
>
> "**Method `update()`** — untuk mengubah status pengaduan. Setiap perubahan status dicatat di tabel `status_logs` untuk membuat timeline tracking."
>
> "**Method `reassign()`** — khusus untuk admin, bisa memindahkan pengaduan ke dinas lain."
>
> "**Method `rate()`** — hanya bisa dilakukan oleh warga pemilik pengaduan, dan hanya jika status sudah 'selesai'."

---

### 📌 C4. Model & Relasi Eloquent (± 1 menit)

**🖥️ Tampilkan: File-file Model**

**[NARASI]:**

> "Sekarang saya jelaskan relasi Eloquent antar model. Ini adalah inti dari arsitektur data aplikasi."
>
> "Model **`User`** memiliki:
> - `belongsTo(Department)` — seorang petugas terhubung ke satu dinas
> - `hasMany(Complaint)` — satu warga bisa punya banyak pengaduan
> - `hasMany(StatusLog)` — riwayat aktivitas user"
>
> "Model **`Department`** memiliki:
> - `hasMany(Category)` — satu dinas punya banyak kategori
> - `hasMany(User)` — satu dinas punya banyak petugas
> - `hasMany(Complaint)` — satu dinas menangani banyak pengaduan"
>
> "Model **`Complaint`** adalah model sentral yang memiliki:
> - `belongsTo(User)` sebagai `reporter` — siapa yang melaporkan
> - `belongsTo(Category)` — kategori pengaduan
> - `belongsTo(Department)` — dinas yang menangani
> - `hasMany(Attachment)` — foto-foto lampiran
> - `hasMany(StatusLog)` — riwayat status
> - `hasOne(Rating)` — satu pengaduan satu rating"
>
> "Model **`Category`** punya `belongsTo(Department)` — ini yang menjadi kunci dari fitur **auto-routing**."
>
> "Dan model **`StatusLog`** menggunakan `const UPDATED_AT = null` karena sesuai spesifikasi, tabel ini hanya punya `created_at` tanpa `updated_at`."

---

### 📌 C5. View — Blade Templates (± 45 detik)

**🖥️ Tampilkan: Folder resources/views/**

**[NARASI]:**

> "Untuk tampilan, saya menggunakan **Blade Template Engine** dengan **Tailwind CSS** yang dicompile menggunakan **Vite**."
>
> "Layout utama ada di folder `layouts/`:
> - `app.blade.php` — layout untuk halaman yang sudah login (menggunakan Breeze)
> - `guest.blade.php` — layout untuk halaman login dan register
> - `navigation.blade.php` — komponen navigasi yang menampilkan menu sesuai role"
>
> "View untuk pengaduan ada di folder `complaints/`:
> - `admin_index.blade.php` — tampilan daftar pengaduan untuk admin/petugas dengan chart dan filter
> - `index.blade.php` — tampilan daftar pengaduan untuk warga
> - `create.blade.php` — form membuat pengaduan baru
> - `show.blade.php` — halaman detail pengaduan dengan timeline status"
>
> "Halaman utama `welcome.blade.php` adalah landing page yang berdiri sendiri tanpa menggunakan layout, karena ini halaman publik."

---

## ═══════════════════════════════════════════════
## BAGIAN D — TANTANGAN UNIK & SOLUSI (± 2 menit)
## ═══════════════════════════════════════════════

**🖥️ Tampilkan: Webcam / Code Editor**

**[NARASI]:**

> "Di bagian ini saya akan menjelaskan **3 tantangan unik** dari Paket 6 dan bagaimana saya memecahkannya."

---

### 📌 D1. Auto-Routing Pengaduan ke Dinas (± 40 detik)

**[NARASI]:**

> "Tantangan pertama adalah **auto-routing pengaduan ke dinas yang tepat**. Spesifikasi mengharuskan ketika warga memilih kategori, pengaduan otomatis diteruskan ke dinas yang bertanggung jawab."
>
> "Solusinya: Saya membuat relasi `belongsTo` antara model `Category` dan `Department`. Setiap kategori terhubung ke satu dinas melalui `department_id`. Saat warga submit pengaduan, di `ComplaintController::store()`, sistem membaca `$category->department_id` dan langsung mengisinya ke field `assigned_department_id` di tabel complaints."
>
> *(Tunjukkan baris kode: `'assigned_department_id' => $category->department_id`)*
>
> "Jadi routing terjadi secara otomatis tanpa intervensi admin."

---

### 📌 D2. Multi-Upload Foto dengan Validasi (± 40 detik)

**[NARASI]:**

> "Tantangan kedua adalah **multi-upload foto**. Warga harus bisa mengunggah 1 sampai 5 foto sekaligus, dengan masing-masing file maksimal 2MB."
>
> "Solusinya: Di form Blade saya menggunakan input file dengan atribut `multiple`. Di controller, validasinya menggunakan `'fotos' => 'array|max:5'` dan `'fotos.*' => 'image|mimes:jpeg,png,jpg|max:2048'`."
>
> "Tanda bintang `*` di `fotos.*` artinya validasi diterapkan ke **setiap file** di dalam array. Kemudian setiap file disimpan ke storage dan di-record di tabel `attachments` dengan loop `foreach`."
>
> *(Tunjukkan kode upload di ComplaintController)*
>
> "Laravel Storage dan `php artisan storage:link` menghandle penyimpanan dan akses publik ke file foto."

---

### 📌 D3. Tracking Status & Timeline (± 40 detik)

**[NARASI]:**

> "Tantangan ketiga adalah **tracking status dengan timeline**. Setiap perubahan status harus tercatat dalam riwayat."
>
> "Solusinya: Saya membuat model `StatusLog` terpisah yang mencatat `old_status`, `new_status`, `response`, dan `changed_by` setiap kali admin atau petugas mengubah status."
>
> "Keunikan tabel ini adalah menggunakan `const UPDATED_AT = null` karena status log bersifat immutable — sekali dibuat, tidak pernah di-update. Hanya ada timestamp `created_at`."
>
> "Di tampilan detail pengaduan, timeline ini ditampilkan secara kronologis sehingga warga bisa melihat riwayat lengkap penanganan laporannya, mulai dari diterima hingga selesai."

---

## ═══════════════════════════════════════════════
## BAGIAN E — PENUTUP (± 1 menit)
## ═══════════════════════════════════════════════

**🖥️ Tampilkan: Webcam / Halaman Dashboard**

**[NARASI]:**

> "Sebagai ringkasan, aplikasi **LaporBanyumas** ini memiliki fitur utama:
> 1. Sistem multi-role — Admin, Petugas, dan Warga
> 2. CRUD pengaduan dengan multi-upload foto
> 3. Auto-routing pengaduan ke dinas berdasarkan kategori
> 4. Tracking status dengan timeline lengkap
> 5. Sistem rating dan review dari warga
> 6. Dashboard dengan statistik dan grafik Chart.js
> 7. Filter pengaduan berdasarkan status, kategori, dinas, dan tanggal
> 8. CRUD data master untuk departemen, kategori, dan petugas"
>
> "Untuk fitur tambahan atau bonus, saya juga mengimplementasikan:
> - **Dark Mode** dengan sinkronisasi localStorage
> - **Aksesibilitas** dengan semantic HTML dan kontras warna yang baik
> - **Docker** untuk kemudahan deployment
> - **Automated Testing** menggunakan PHPUnit dengan 3 skenario test"
>
> "Demikian presentasi dari saya. Terima kasih atas perhatiannya."
>
> "Wassalamu'alaikum warahmatullahi wabarakatuh."

---

## 📝 TIPS SAAT MEREKAM VIDEO

1. **Buka 2 terminal** sebelum mulai rekam: `php artisan serve` dan `npm run dev`
2. **Buka browser** di `http://localhost:8000`
3. **Jalankan `php artisan migrate:fresh --seed`** sebelum rekam agar data bersih
4. **Gunakan OBS Studio** atau **ShareX** untuk merekam layar
5. **Bicara pelan dan jelas** — jangan terburu-buru
6. **Tunjukkan layar** (screenshare) saat demo dan buka code editor saat bagian arsitektur
7. **Pause sebentar** antara setiap bagian agar transisi terasa natural
8. **Persiapkan akun** yang akan digunakan:
   - Admin: `admin@laporbanyumas.com` / `password`
   - Warga: `warga@example.com` / `password`
9. **Pastikan ada pengaduan berstatus 'selesai'** agar bisa demo fitur rating
10. **Resolusi layar**: minimal 1280x720 (720p)

---

## 📂 FILE YANG PERLU DIBUKA DI EDITOR (BAGIAN C)

Siapkan file-file ini agar mudah diakses saat menjelaskan arsitektur:

1. `routes/web.php`
2. `app/Http/Controllers/ComplaintController.php`
3. `app/Models/Complaint.php`
4. `app/Models/Category.php`
5. `app/Models/Department.php`
6. `app/Models/User.php`
7. `app/Models/StatusLog.php`
8. `resources/views/complaints/show.blade.php`
9. `resources/views/layouts/app.blade.php`
