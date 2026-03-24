# Script Video YouTube - CPMK-01 Pemrograman Web

## Proyek: Todays. Coffee & Resto (Sistem Manajemen Restoran & Menu) - Paket 6

---

## BAGIAN 1: OPENING (Durasi: ~30 detik)

**[TAMPILKAN: Browser - Halaman Digital Menu / Home Aplikasi]**

Assalamualaikum warahmatullahi wabarakatuh.

Halo Pak Irham, perkenalkan saya Fauzan Malik Arkan, NIM H1D024036. Di video ini saya akan menjelaskan proyek Sistem Manajemen Restoran dan Menu yang sudah saya buat untuk ujian CPMK-01 Pemrograman Web, Paket 6.

Sistem ini bernama Todays. Coffee & Resto — sebuah aplikasi manajemen restoran berbasis web yang dibangun menggunakan PHP 8 dengan paradigma Object-Oriented Programming secara murni, dan PDO sebagai satu-satunya lapisan akses database. Tidak ada framework, tidak ada library eksternal untuk fitur-fitur utamanya.

Sistemnya mendukung tiga role: Admin, Kasir, dan Pelayan, masing-masing dengan akses yang berbeda-beda.

Langsung aja kita masuk ke penjelasan teknisnya.

---

## BAGIAN 2: SINGLETON PATTERN - Koneksi Database (Durasi: ~1.5 menit)

**[TAMPILKAN: VS Code - Buka file `classes/Database.php`]**

Oke, yang pertama saya mau tunjukkan adalah Singleton Pattern di koneksi database. Buka file `classes/Database.php`.

**[TAMPILKAN: VS Code - Highlight line 5]**

Di line 5 ada deklarasi property static:

```php
private static $instance = null;
```

Property ini awalnya diset `null` karena belum ada koneksi yang dibuat. Karena static, dia shared di seluruh class tanpa perlu membuat objek baru.

**[TAMPILKAN: VS Code - Highlight line 8-20]**

Sekarang lihat constructornya di line 8-20:

```php
private function __construct() {
    try {
        $dsn = "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8mb4";
        $options = [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ];
        $this->conn = new PDO($dsn, DB_USER, DB_PASS, $options);
    } catch (PDOException $e) {
        die("Connection failed: " . $e->getMessage());
    }
}
```

Perhatikan, constructornya **private**. Ini kunci dari Singleton — tidak ada kode lain yang bisa menulis `new Database()` langsung dari luar class. Kalau tidak private, bisa ada 10 koneksi dibuat sekaligus, itu boros resource.

Ada tiga opsi PDO penting di sini:
- `ERRMODE_EXCEPTION` — kalau ada error SQL, PHP langsung throw exception, tidak diam saja.
- `FETCH_ASSOC` — hasil query langsung jadi array asosiatif, akses data pakai nama kolom, bukan indeks angka.
- `EMULATE_PREPARES => false` — prepared statement-nya BENAR-BENAR dikirim ke MySQL, bukan hanya diemulasi di PHP. Ini yang bikin aplikasi jauh lebih aman dari SQL Injection.

**[TAMPILKAN: VS Code - Highlight line 22-27]**

Inti Singleton-nya ada di line 22-27, yaitu method `getInstance()`:

```php
public static function getInstance() {
    if (self::$instance == null) {
        self::$instance = new Database();
    }
    return self::$instance;
}
```

Alurnya: pertama kali `getInstance()` dipanggil, `$instance` masih `null`, maka `new Database()` dijalankan — ini yang memanggil constructor private tadi. Setelah itu, setiap kali dipanggil lagi dari class manapun, dia langsung return objek yang sama. Satu aplikasi, satu koneksi database. Itulah Singleton.

---

## BAGIAN 3: INHERITANCE (Durasi: ~1.5 menit)

**[TAMPILKAN: VS Code - Buka file `classes/BaseModel.php`]**

Sekarang masuk ke konsep Inheritance. Buka file `classes/BaseModel.php`.

**[TAMPILKAN: VS Code - Highlight line 4-10]**

Di line 4:

```php
abstract class BaseModel {
    protected $db;
    protected $table;

    public function __construct() {
        $this->db = Database::getInstance()->getConnection();
    }
```

`BaseModel` ini adalah **abstract class**, artinya dia tidak bisa di-instantiate langsung, tapi harus di-extend oleh class lain. Di constructornya, dia memanggil Singleton `Database::getInstance()->getConnection()` yang tadi kita bahas — ini yang menghubungkan semua model ke koneksi database yang sama.

Ada dua property protected: `$db` untuk koneksi PDO, `$table` untuk nama tabel. Kenapa protected bukan private? Supaya child class-nya bisa mengaksesnya, tapi dari luar class tidak bisa.

**[TAMPILKAN: VS Code - Highlight line 12-42]**

`BaseModel` juga menyediakan empat method CRUD universal:

```php
public function all($limit = null, $offset = null) { ... }   // SELECT semua data
public function find($id) { ... }                             // SELECT berdasarkan ID
public function delete($id) { ... }                           // DELETE berdasarkan ID
public function countAll() { ... }                            // COUNT total data (untuk pagination)
```

Semua method ini general-purpose. Jadi setiap child class yang extend BaseModel langsung punya kemampuan CRUD tanpa menulis ulang.

**[TAMPILKAN: VS Code - Buka file `classes/User.php` line 4-5]**

Sekarang buka `classes/User.php` di line 4:

```php
class User extends BaseModel {
    protected $table = 'users';
```

`User` extend `BaseModel` dan men-set `$table = 'users'`. Penting — method-method BaseModel seperti `find()` atau `delete()` menggunakan `$this->table` di dalam query-nya. Jadi begitu `$table` di-set, semua method CRUD langsung tahu harus query ke tabel `users`.

**[TAMPILKAN: VS Code - Tampilkan daftar file di folder classes/]**

Hal yang sama berlaku untuk semua model lain: `Category`, `MenuItem`, `Table`, `Order`, `OrderDetail` — semuanya extend `BaseModel`. Ini Inheritance yang sesungguhnya: satu parent class, enam child class yang mewarisi seluruh fungsionalitas CRUD.

---

## BAGIAN 4: ENCAPSULATION (Durasi: ~1 menit)

**[TAMPILKAN: VS Code - Buka file `classes/User.php` line 7-12]**

Konsep ketiga adalah Encapsulation. Perhatikan class `User` di line 7-12:

```php
private $id;
private $username;
private $password;
private $email;
private $role;
private $created_at;
```

Semua property ini **private**. Artinya dari luar class `User`, tidak ada yang bisa langsung mengakses atau mengubah `$password` atau `$role`.

**[TAMPILKAN: VS Code - Highlight line 15-20]**

Untuk membaca data, disediakan getter di line 15-20:

```php
public function getId() { return $this->id; }
public function getUsername() { return $this->username; }
public function getPassword() { return $this->password; }
public function getEmail() { return $this->email; }
public function getRole() { return $this->role; }
public function getCreatedAt() { return $this->created_at; }
```

**[TAMPILKAN: VS Code - Highlight line 23-29]**

Dan setter di line 23-29:

```php
public function setUsername($username) { $this->username = $username; }
public function setPassword($password) { $this->password = password_hash($password, PASSWORD_BCRYPT); }
public function setEmail($email) { $this->email = $email; }
public function setRole($role) { $this->role = $role; }
```

Perhatikan `setPassword()` di line 25 — method ini secara internal langsung menjalankan `password_hash()`. Artinya dari manapun `setPassword()` dipanggil, password yang tersimpan sudah pasti dalam bentuk hash BCRYPT. Logika keamanan tersembunyi rapi di dalam class, tidak bisa di-bypass dari luar.

Pola yang sama — private property plus getter/setter — diterapkan di class `MenuItem`, `Order`, `Category`, `Table`, dan `OrderDetail`.

---

## BAGIAN 5: PDO PREPARED STATEMENTS (Durasi: ~1.5 menit)

**[TAMPILKAN: VS Code - Buka file `classes/BaseModel.php` line 26-29]**

Sekarang kita buktikan bahwa semua interaksi database memakai PDO Prepared Statements. Mulai dari `BaseModel.php`, method `find()` di line 26-29:

```php
public function find($id) {
    $stmt = $this->db->prepare("SELECT * FROM {$this->table} WHERE id = :id");
    $stmt->execute(['id' => $id]);
    return $stmt->fetch();
}
```

Polanya selalu: `prepare()` dulu dengan placeholder `:id`, lalu `execute()` dengan array berisi nilai aslinya. Parameter tidak pernah ditempel langsung ke string SQL — ini yang mencegah SQL Injection.

**[TAMPILKAN: VS Code - Buka file `classes/BaseModel.php` line 12-23]**

Method `all()` di line 12-23 — lebih kompleks karena ada pagination:

```php
$stmt->bindValue(':limit',  (int)$limit,  PDO::PARAM_INT);
$stmt->bindValue(':offset', (int)$offset, PDO::PARAM_INT);
```

Pakai `bindValue()` dengan tipe `PDO::PARAM_INT` untuk memaksa nilai harus integer — double protection dari injection.

**[TAMPILKAN: VS Code - Buka file `classes/User.php` line 51-55]**

Method `findByUsername()` di `User.php` line 51-55:

```php
public function findByUsername($username) {
    $stmt = $this->db->prepare("SELECT * FROM {$this->table} WHERE username = :username");
    $stmt->execute(['username' => $username]);
    return $stmt->fetch();
}
```

Bahkan untuk field teks seperti username, tetap pakai binding. Tidak ada satupun raw query yang menempel input user langsung ke string SQL di seluruh proyek ini.

**[TAMPILKAN: VS Code - Buka file `classes/MenuItem.php` line 77-89]**

Untuk query yang kompleks seperti `getBestSellers()`:

```php
$sql = "SELECT m.id, m.name, m.image, SUM(od.quantity) as total_sold
        FROM order_details od
        JOIN orders o ON od.order_id = o.id
        JOIN menu_items m ON od.menu_id = m.id
        WHERE $dateFilter AND o.status IN ('paid', 'served')
        GROUP BY m.id, m.name, m.image
        ORDER BY total_sold DESC
        LIMIT :limit";

$stmt = $this->db->prepare($sql);
$stmt->bindValue(':limit', (int)$limit, PDO::PARAM_INT);
$stmt->execute();
```

Query JOIN tiga tabel pun tetap memakai prepare dan binding. Konsisten 100% di seluruh codebase.

---

## BAGIAN 6: KEAMANAN - CSRF TOKEN DAN PASSWORD HASH (Durasi: ~1.5 menit)

**[TAMPILKAN: VS Code - Buka file `classes/Session.php`]**

Sekarang aspek keamanan. Buka `classes/Session.php`. CSRF token dikelola oleh class `Session`.

**[TAMPILKAN: VS Code - Highlight line 19-25]**

Di line 19-25, method `generateCsrfToken()`:

```php
public static function generateCsrfToken() {
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}
```

`random_bytes(32)` menghasilkan 32 byte acak kriptografis, lalu dikonversi ke hex menjadi string 64 karakter. `random_bytes()` ini cryptographically secure — tidak bisa ditebak.

**[TAMPILKAN: VS Code - Highlight line 27-33]**

Di line 27-33, method `verifyCsrfToken()`:

```php
public static function verifyCsrfToken($token) {
    if (isset($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token)) {
        return true;
    }
    return false;
}
```

Poin penting: dipakai `hash_equals()` bukan operator `===`. Kenapa? Karena `hash_equals()` itu **constant-time comparison** — waktu eksekusinya tidak berubah meskipun token tidak cocok di byte pertama. Ini mencegah timing attack di mana penyerang bisa menebak token karakter per karakter berdasarkan perbedaan waktu respons.

**[TAMPILKAN: VS Code - Buka salah satu view form, tunjukkan baris csrfField]**

Di setiap form POST di folder `views/`, ada pemanggilan `Session::csrfField()` yang menyisipkan hidden input berisi token. Dan di controller-nya, token divalidasi dengan `Session::verifyCsrfToken()` sebelum memproses apapun.

**[TAMPILKAN: VS Code - Buka file `classes/Auth.php` line 6-17]**

Untuk password, lihat method `login()` di `classes/Auth.php` line 6-17:

```php
public static function login($username, $password) {
    $userModel = new User();
    $user = $userModel->findByUsername($username);
    
    if ($user && password_verify($password, $user['password'])) {
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['role'] = $user['role'];
        $_SESSION['username'] = $user['username'];
        return true;
    }
    return false;
}
```

`password_verify()` membandingkan password plain text yang diketik user dengan hash BCRYPT yang tersimpan di database. Password aslinya tidak pernah bisa diketahui — hanya bisa diverifikasi. Ini pasangannya `password_hash()` yang tadi ada di `User::setPassword()`.

---

## BAGIAN 7: DEMO FITUR 1 - DIGITAL MENU (Durasi: ~1.5 menit)

**[TAMPILKAN: Browser - Buka `http://localhost/CPMK_Pemweb/public/digital-menu`]**

Fitur pertama adalah Digital Menu — halaman publik yang bisa diakses tanpa login sama sekali, mensimulasikan pelanggan yang scan QR code di meja.

**[SCROLL halaman digital menu]**

Menu ditampilkan berdasarkan kategori. Ada nama menu, harga, deskripsi, foto, dan indikator apakah menu pedas atau tidak menggunakan emoji.

**[Klik salah satu menu item]**

Di halaman detail menu, ada bagian "Sering Dipesan Bersama" — ini adalah fitur bonus **Smart Recommendation**. Diimplementasikan di method `getFrequentlyBoughtTogether()` di `classes/MenuItem.php` menggunakan self-join pada tabel `order_details`:

```sql
SELECT m.id, m.name, COUNT(od2.menu_id) as freq
FROM order_details od1
JOIN order_details od2 ON od1.order_id = od2.order_id AND od1.menu_id != od2.menu_id
JOIN menu_items m ON od2.menu_id = m.id
WHERE od1.menu_id = :menu_id
GROUP BY od2.menu_id
ORDER BY freq DESC
LIMIT 3
```

Query ini mencari menu lain yang paling sering muncul di transaksi yang sama dengan menu yang sedang dilihat.

---

## BAGIAN 8: DEMO LOGIN DAN ROLE-BASED ACCESS (Durasi: ~1 menit)

**[TAMPILKAN: Browser - Buka halaman login]**

Sekarang kita masuk ke sistem. Tampilan login standar.

**[Ketik username: admin1, password: password123, lalu login]**

Login berhasil. Saya masuk sebagai admin. Admin punya akses ke menu User Management.

**[Buka halaman User Management]**

Admin bisa membuat, mengedit, dan menghapus akun pengguna, termasuk mengatur role: admin, kasir, atau pelayan.

**[Logout, login sebagai kasir1]**

Sekarang saya login sebagai kasir. Perhatikan — sidebar tidak menampilkan menu User Management lagi. Akses dibatasi oleh class `Middleware` yang dipanggil di awal setiap halaman yang dilindungi:

```php
Middleware::requireRole(['admin']);
```

Kalau role tidak sesuai, user otomatis di-redirect ke beranda dengan pesan error.

---

## BAGIAN 9: DEMO CRUD MENU DAN STATUS DAPUR (Durasi: ~1.5 menit)

**[TAMPILKAN: Browser - Halaman manajemen menu, login sebagai admin]**

Admin bisa mengelola seluruh menu. Di sini ada daftar menu dengan fitur pagination.

**[Klik tombol Tambah Menu, isi form, submit]**

Form menggunakan server-side validation — inputan yang kosong atau tidak valid langsung ditolak sebelum masuk ke database.

**[TAMPILKAN: Browser - Login sebagai pelayan1, buat order baru]**

Pelayan login dan membuat pesanan baru. Pilih nomor meja, tambahkan item menu berikut jumlahnya, lalu submit. Order masuk dengan status **pending**.

**[TAMPILKAN: halaman daftar order, tunjukkan status badge]**

Status order mengikuti alur dapur:

```
pending → cooking → ready → served
```

Setiap status ditampilkan dengan warna berbeda sebagai visual feedback. Pelayan atau kasir bisa mengklik tombol untuk memperbarui status menggunakan form POST berproteksi CSRF.

---

## BAGIAN 10: DEMO SPLIT BILL DAN CETAK STRUK (Durasi: ~2 menit)

**[TAMPILKAN: Browser - Login sebagai kasir, buka salah satu order yang aktif]**

Fitur unggulan pertama: **Split Bill**. Fitur ini memungkinkan kasir memisahkan tagihan satu meja menjadi beberapa struk pembayaran terpisah.

**[Klik tombol Split Bill]**

Di halaman split bill, kasir memilih item mana yang menjadi bagian dari pelanggan pertama, kedua, dan seterusnya. Sistem menghitung total per bagian secara otomatis.

**[Submit split, tunjukkan hasil]**

Hasilnya adalah tampilan ringkasan per pelanggan dengan total masing-masing. Seluruh logika pemisahan ini dikerjakan murni menggunakan PHP native — tidak ada library pihak ketiga sama sekali, sesuai ketentuan ujian.

**[Klik tombol Cetak Struk]**

Struk pesanan dirender sebagai halaman HTML dengan lebar tetap 80mm, font monospace, dan CSS `@media print` agar kompatibel dengan printer thermal standar restoran.

**[Tekan Ctrl+P di browser, tunjukkan print preview]**

Tampilan print preview sudah siap cetak — tidak menggunakan TCPDF, DomPDF, FPDF, atau library PDF manapun. Semua murni HTML dan CSS native.

---

## BAGIAN 11: DEMO BEST SELLER DAN HAPPY HOUR (Durasi: ~1.5 menit)

**[TAMPILKAN: Browser - Buka halaman laporan Best Seller]**

Fitur keempat: **Best Seller Dashboard**. Menggunakan method `getBestSellers()` di `classes/MenuItem.php` yang menjalankan query JOIN tiga tabel:

```sql
SELECT m.id, m.name, SUM(od.quantity) as total_sold
FROM order_details od
JOIN orders o ON od.order_id = o.id
JOIN menu_items m ON od.menu_id = m.id
WHERE DATE(o.created_at) = CURDATE() AND o.status IN ('paid', 'served')
GROUP BY m.id, m.name
ORDER BY total_sold DESC
LIMIT 5
```

Laporan tersedia dalam dua periode: hari ini dan bulan berjalan.

**[TAMPILKAN: Browser - Kembali ke Digital Menu, tunjukkan badge Happy Hour jika aktif]**

Fitur bonus kedua: **Happy Hour**. Admin mendefinisikan rentang waktu diskon per kategori di tabel `happy_hours`. Sistem mendeteksi diskon aktif menggunakan query:

```sql
SELECT discount_percent FROM happy_hours
WHERE category_id = :category_id
AND CURTIME() BETWEEN start_time AND end_time
```

Diskon diterapkan otomatis ke harga item saat proses pembuatan order — tanpa intervensi manual dari kasir.

---

## BAGIAN 12: CLOSING (Durasi: ~30 detik)

**[TAMPILKAN: Browser - Halaman Home atau README GitHub]**

Oke, itu tadi penjelasan lengkap proyek Todays. Coffee & Resto saya. Untuk merangkum:

- **OOP Concepts**: Singleton Pattern di koneksi database, Inheritance dari `BaseModel` ke 6 child class, dan Encapsulation dengan private property plus getter/setter di seluruh model.
- **Keamanan**: CSRF Token di semua form POST dengan `hash_equals()`, password hashing dengan BCRYPT, dan seluruh query memakai PDO Prepared Statements 100%.
- **Fitur Utama**: Digital Menu publik, status dapur real-time, Split Bill native PHP, Best Seller dashboard, dan Cetak Struk thermal 80mm.
- **Fitur Bonus**: Smart Recommendation "Sering Dipesan Bersama" berbasis self-join, dan Happy Hour diskon otomatis berbasis waktu.

Source code tersedia di repository GitHub private yang sudah ditambahkan collaborator Pak Irham.

Terima kasih Pak Irham, Wassalamualaikum warahmatullahi wabarakatuh.

---

## 📋 CHECKLIST SEBELUM REKAM

- [ ] XAMPP berjalan (Apache + MySQL aktif)
- [ ] Database `cpmk_restoran` sudah di-import dari `database.sql`
- [ ] Browser bersih (tidak ada tab error)
- [ ] VS Code sudah buka folder `CPMK_Pemweb/classes/`
- [ ] Resolusi layar minimal 1280x720
- [ ] Mikrofon sudah ditest
- [ ] Upload ke YouTube dengan visibility **Unlisted**
- [ ] Copy link dan cantumkan di laporan PDF
