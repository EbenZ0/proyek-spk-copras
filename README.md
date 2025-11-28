# SPK COPRAS - Sistem Pendukung Keputusan dengan Metode COPRAS

Aplikasi web berbasis Laravel 12 untuk implementasi Sistem Pendukung Keputusan (SPK) menggunakan metode COPRAS (Complex Proportional Assessment). Aplikasi ini dirancang untuk membantu dalam pengambilan keputusan multi-kriteria dengan evaluasi alternatif secara objektif.

## 📋 Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Persyaratan Sistem](#persyaratan-sistem)
- [Instalasi](#instalasi)
- [Konfigurasi](#konfigurasi)
- [Penggunaan](#penggunaan)
- [Struktur Proyek](#struktur-proyek)
- [API & Database](#api--database)
- [Troubleshooting](#troubleshooting)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## ✨ Fitur Utama

### 1. **Manajemen Alternatif**
   - Tambah, edit, dan hapus alternatif
   - Daftar alternatif dengan pagination
   - Validasi duplikasi nama alternatif

### 2. **Manajemen Kriteria**
   - Tambah, edit, dan hapus kriteria
   - Tentukan tipe kriteria (benefit/cost)
   - Daftar kriteria dengan pagination
   - Akses admin only

### 3. **Input Skor**
   - Input nilai skor untuk setiap alternatif dan kriteria
   - Form dinamis dengan validasi real-time
   - Simpan dan update skor dengan mudah

### 4. **Kalkulasi COPRAS**
   - Otomatis menghitung nilai COPRAS
   - Normalisasi weighted decision matrix
   - Penghitungan indeks utilitas
   - Ranking alternatif berdasarkan skor

### 5. **Hasil & Laporan**
   - Tampilkan hasil perangkingan
   - Visualisasi hasil COPRAS
   - Detail perhitungan untuk setiap alternatif

### 6. **Manajemen Pengguna**
   - Sistem autentikasi (login/register)
   - Role-based access control (Admin/User)
   - Profile management

## 🔧 Persyaratan Sistem

- **PHP**: 8.2 atau lebih tinggi
- **Composer**: 2.0 atau lebih tinggi
- **Node.js**: 18.0 atau lebih tinggi
- **NPM**: 9.0 atau lebih tinggi
- **Database**: SQLite (sudah built-in) atau MySQL
- **Git**: Untuk cloning repository

## 📦 Instalasi

### 1. Clone Repository

```bash
git clone <repository-url>
cd proyek-spk-copras
```

### 2. Install Dependencies PHP

```bash
composer install
```

### 3. Install Dependencies Node.js

```bash
npm install
```

### 4. Setup Environment

```bash
cp .env.example .env
php artisan key:generate
```

### 5. Setup Database

```bash
php artisan migrate
php artisan db:seed
```

### 6. Build Frontend Assets

```bash
npm run build
# atau untuk development dengan watch mode
npm run dev
```

### 7. Jalankan Aplikasi

```bash
php artisan serve
```

Akses aplikasi di: `http://localhost:8000`

## ⚙️ Konfigurasi

### Konfigurasi Database

Edit file `.env`:

```env
DB_CONNECTION=sqlite
# atau untuk MySQL
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=spk_copras
DB_USERNAME=root
DB_PASSWORD=
```

### Konfigurasi Mail (Opsional)

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_FROM_ADDRESS=noreply@example.com
```

## 🚀 Penggunaan

### Akses Admin

**Default Admin Account:**
- Username/Email: `admin@example.com`
- Password: `password`

*Note: Ubah password ini setelah login pertama kali*

### Workflow Dasar

#### Step 1: Login ke Sistem
1. Buka aplikasi di `http://localhost:8000`
2. Klik "Login"
3. Masukkan email dan password

#### Step 2: Buat Kriteria (Admin Only)
1. Navigasi ke menu "Kriteria"
2. Klik "Tambah Kriteria"
3. Isi nama kriteria dan pilih tipe:
   - **Benefit**: Semakin besar nilai semakin baik
   - **Cost**: Semakin kecil nilai semakin baik
4. Klik "Simpan"

#### Step 3: Buat Alternatif
1. Navigasi ke menu "Alternatif"
2. Klik "Tambah Alternatif"
3. Isi nama alternatif (misal: Produk A, Produk B, dll)
4. Klik "Simpan"

#### Step 4: Input Skor
1. Navigasi ke menu "Input Skor"
2. Isi nilai skor untuk setiap kombinasi Alternatif-Kriteria
3. Nilai dapat berupa angka desimal
4. Klik "Simpan"

#### Step 5: Lihat Hasil
1. Navigasi ke menu "Hasil COPRAS"
2. Lihat perangkingan alternatif
3. Klik detail untuk melihat perhitungan lengkap

## 📁 Struktur Proyek

```
proyek-spk-copras/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AlternativeController.php      # CRUD Alternatif
│   │   │   ├── CriterionController.php        # CRUD Kriteria (Admin)
│   │   │   ├── CoprasController.php           # Kalkulasi & Hasil COPRAS
│   │   │   ├── ProfileController.php          # Manajemen Profile
│   │   │   ├── AdminController.php            # Dashboard Admin
│   │   │   └── CaptchaController.php          # Verifikasi Captcha
│   │   ├── Middleware/
│   │   │   └── AdminMiddleware.php            # Middleware untuk Admin
│   │   └── Requests/
│   │       └── ProfileUpdateRequest.php       # Form Request Validation
│   ├── Models/
│   │   ├── Alternative.php                    # Model Alternatif
│   │   ├── Criterion.php                      # Model Kriteria
│   │   ├── Score.php                          # Model Skor
│   │   └── User.php                           # Model User
│   ├── Providers/
│   │   ├── AppServiceProvider.php
│   │   └── RouteServiceProvider.php
│   └── View/
│       └── Components/
│           ├── AppLayout.php                  # Layout untuk authenticated users
│           └── GuestLayout.php                # Layout untuk guest
├── database/
│   ├── migrations/
│   │   ├── create_users_table.php
│   │   ├── create_alternatives_table.php
│   │   ├── create_criteria_table.php
│   │   └── create_scores_table.php
│   ├── factories/
│   │   └── UserFactory.php
│   └── seeders/
│       └── DatabaseSeeder.php
├── resources/
│   ├── css/
│   │   └── app.css                            # Tailwind CSS custom styles
│   ├── js/
│   │   ├── app.js                             # Main JavaScript
│   │   └── bootstrap.js                       # Bootstrap Alpine.js
│   └── views/
│       ├── admin/                             # Admin Dashboard
│       ├── alternatives/                      # Alternative Management Views
│       ├── criteria/                          # Criteria Management Views
│       ├── copras/                            # COPRAS Input & Results Views
│       │   ├── input_scores.blade.php         # Input Form
│       │   └── results.blade.php              # Results Display
│       ├── auth/                              # Authentication Views
│       ├── profile/                           # Profile Management Views
│       ├── layouts/                           # Layout Templates
│       ├── components/                        # Reusable Blade Components
│       ├── dashboard.blade.php                # User Dashboard
│       └── welcome.blade.php                  # Home Page
├── routes/
│   ├── web.php                                # Web Routes
│   ├── auth.php                               # Auth Routes
│   └── console.php                            # Console Routes
├── config/
│   ├── app.php                                # Konfigurasi Aplikasi
│   ├── auth.php                               # Konfigurasi Autentikasi
│   ├── database.php                           # Konfigurasi Database
│   ├── filesystems.php                        # Konfigurasi Filesystem
│   ├── mail.php                               # Konfigurasi Mail
│   └── ... (config lainnya)
├── public/
│   └── index.php                              # Entry point aplikasi
├── storage/
│   ├── app/                                   # File storage
│   ├── framework/                             # Framework cache
│   └── logs/                                  # Log files
├── tests/
│   ├── Feature/                               # Feature tests
│   └── Unit/                                  # Unit tests
├── composer.json                              # PHP Dependencies
├── package.json                               # Node.js Dependencies
├── vite.config.js                             # Vite Configuration
├── tailwind.config.js                         # Tailwind CSS Configuration
├── postcss.config.js                          # PostCSS Configuration
├── phpunit.xml                                # PHPUnit Configuration
└── artisan                                    # Artisan CLI
```

## 🗄️ API & Database

### Database Schema

#### 1. Users Table
```sql
- id (Primary Key)
- name (varchar)
- email (varchar, unique)
- password (string)
- created_at, updated_at (timestamps)
```

#### 2. Alternatives Table
```sql
- id (Primary Key)
- name (varchar, unique)
- description (text, nullable)
- created_at, updated_at (timestamps)
```

#### 3. Criteria Table
```sql
- id (Primary Key)
- name (varchar, unique)
- type (enum: 'benefit', 'cost')
- weight (decimal, default: 1)
- created_at, updated_at (timestamps)
```

#### 4. Scores Table
```sql
- id (Primary Key)
- alternative_id (Foreign Key)
- criterion_id (Foreign Key)
- value (decimal)
- created_at, updated_at (timestamps)
```

### Routes

#### Authentication Routes
- `POST /login` - Login user
- `POST /register` - Register user baru
- `POST /logout` - Logout user
- `GET /password/reset` - Form reset password
- `POST /password/email` - Send reset email

#### Alternative Routes (Authenticated)
- `GET /alternatives` - Daftar alternatif
- `GET /alternatives/create` - Form tambah alternatif
- `POST /alternatives` - Store alternatif baru
- `GET /alternatives/{id}/edit` - Form edit alternatif
- `PUT /alternatives/{id}` - Update alternatif
- `DELETE /alternatives/{id}` - Hapus alternatif

#### Criteria Routes (Admin Only)
- `GET /criteria` - Daftar kriteria
- `GET /criteria/create` - Form tambah kriteria
- `POST /criteria` - Store kriteria baru
- `GET /criteria/{id}/edit` - Form edit kriteria
- `PUT /criteria/{id}` - Update kriteria
- `DELETE /criteria/{id}` - Hapus kriteria

#### COPRAS Routes
- `GET /copras/input-scores` - Form input skor
- `POST /copras/save-scores` - Simpan skor
- `GET /copras/results` - Lihat hasil perhitungan

#### User Routes
- `GET /dashboard` - User dashboard
- `GET /profile` - Edit profile user
- `PUT /profile` - Update profile

## 🐛 Troubleshooting

### Masalah: "Class 'App\Models\Alternative' not found"
**Solusi**: Jalankan `php artisan migrate:refresh --seed`

### Masalah: Assets tidak dimuat (CSS/JS)
**Solusi**: 
```bash
npm run build
# atau
php artisan storage:link
```

### Masalah: Cant write to storage folder
**Solusi**:
```bash
chmod -R 775 storage/
chmod -R 775 bootstrap/cache/
```

### Masalah: Database sudah ada tapi kosong
**Solusi**: Jalankan seeder
```bash
php artisan db:seed
```

### Masalah: Admin tidak bisa mengakses menu Kriteria
**Solusi**: Pastikan user memiliki name "Admin" di database, atau ubah middleware di `app/Http/Middleware/AdminMiddleware.php`

## 🧪 Testing

Jalankan test suite:

```bash
php artisan test
```

Jalankan test dengan coverage:

```bash
php artisan test --coverage
```

## 📚 Dokumentasi Metode COPRAS

**COPRAS (Complex Proportional Assessment)** adalah metode multi-criteria decision making yang menggunakan:

1. **Normalisasi Matrix**: Setiap nilai dinormalisasi berdasarkan kriteria
2. **Weighted Decision Matrix**: Aplikasi bobot untuk setiap kriteria
3. **Perhitungan Indeks**: 
   - Sum weighted benefit criteria (S+)
   - Sum weighted cost criteria (S-)
4. **Utilitas Index**: Q = S+ + (Min(S-)/Si) × Σ(S-)
5. **Normalisasi Final**: Ranking berdasarkan nilai Q

## 🚀 Development

### Hot Reload untuk CSS/JS

```bash
npm run dev
```

### Format Code dengan Pint

```bash
./vendor/bin/pint
```

### Database Reset

```bash
php artisan migrate:refresh --seed
```

## 📝 Environment Variables

```env
APP_NAME=SPK_COPRAS
APP_ENV=local
APP_DEBUG=true
APP_KEY=base64:xxxxx
APP_URL=http://localhost:8000

DB_CONNECTION=sqlite
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=database/database.sqlite
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525

CACHE_DRIVER=file
SESSION_DRIVER=file
```

## 📧 Support & Contact

Untuk pertanyaan atau bantuan lebih lanjut, silahkan buat issue di repository ini atau hubungi tim development.

## 📄 Lisensi

Aplikasi ini dilisensikan di bawah MIT License. Lihat file LICENSE untuk detail lebih lanjut.

---

**Dibuat dengan ❤️ menggunakan Laravel 12 dan Tailwind CSS**
