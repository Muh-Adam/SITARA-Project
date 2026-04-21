A. Perencanaan Produk
a. Deskripsi Produk
Nama Produk/Layanan: SITARA (Sistem Informasi Tata Jalan Raya)
Bidang yang Dipilih: Infrastruktur (Nomor 5)
Deskripsi Singkat: SITARA adalah sebuah platform web inovatif yang dirancang untuk menjembatani komunikasi antara masyarakat dan pemerintah daerah. Tujuannya adalah untuk memfasilitasi pelaporan, pelacakan, dan penyelesaian masalah kerusakan infrastruktur jalan secara transparan, efisien, dan berbasis data geospasial yang akurat.
b. System Architecture
Arsitektur sistem SITARA dirancang dengan pendekatan modern yang memisahkan antara antarmuka pengguna (Frontend) dan logika bisnis (Backend).

Frontend (Next.js): Bertanggung jawab untuk menyajikan seluruh antarmuka yang dilihat dan diinteraksikan oleh pengguna. Ini termasuk halaman utama, formulir pelaporan, dan visualisasi data. Frontend berjalan di localhost:3000.
Backend (Golang): Bertanggung jawab untuk menerima data dari frontend, melakukan validasi, memproses logika bisnis (seperti menyimpan data ke database), dan mengirimkan kembali respons. Backend berjalan di localhost:8080.
Database (MySQL): Digunakan untuk menyimpan semua data laporan yang dikirim oleh pengguna.
Alur Komunikasi: Komunikasi antara Frontend dan Backend terjadi melalui REST API menggunakan protokol HTTP. Frontend mengirimkan request ke endpoint yang disediakan oleh Backend, dan Backend memberikan response dalam format JSON.

Diagram Alur Request & Response (Contoh: Pengiriman Laporan):


Pengguna di Browser (Frontend - Next.js)
       │
       │ 1. Mengisi form laporan & klik "Kirim"
       ↓
Frontend (Next.js App)
       │
       │ 2. Validasi input di sisi klien (client-side)
       │ 3. Mengirim HTTP POST Request ke Backend
       │    (Payload: data form dalam format JSON & foto)
       │    Endpoint: http://localhost:8080/api/v1/reports
       ↓
Backend (Go - Gin API)
       │
       │ 4. Menerima request
       │ 5. Validasi data di sisi server (server-side)
       │ 6. Menyimpan file foto ke direktori 'uploads'
       │ 7. Menyimpan data laporan ke Database MySQL
       │ 8. Mengirim HTTP Response (Status: 201 Created)
       │    (Payload: { "success": true, "data": { "id": ... } })
       ↓
Frontend (Next.js App)
       │
       │ 9. Menerima response sukses dari Backend
       ↓
Pengguna di Browser (Frontend - Next.js)
       │
       │ 10. Menampilkan notifikasi "Laporan berhasil dikirim!"

c. Use Case Diagram
Actor:

User (Masyarakat umum / Pelapor)
Use Cases:

Mengakses Halaman Utama: Pengguna dapat membuka dan melihat informasi di halaman utama SITARA.
Melihat Informasi: Pengguna dapat melihat detail tentang produk, fitur, keunggulan, dan berita.
Mengakses Form Laporan: Pengguna menavigasi ke halaman atau bagian untuk membuat laporan baru.
Mengisi Form Laporan: Pengguna memasukkan data seperti nama, kontak, detail lokasi, deskripsi kerusakan, dan mengunggah foto.
Mengirim Laporan: Pengguna mengirimkan data formulir yang telah diisi ke sistem.
Menerima Konfirmasi: Sistem memberikan umpan balik visual kepada pengguna bahwa laporan telah berhasil diterima.

d. Sequence Diagram (Alur Pengiriman Laporan)
Diagram ini menjelaskan interaksi antara komponen saat pengguna mengirimkan laporan kerusakan jalan.

User → Frontend (Next.js): Pengguna mengisi semua field pada form laporan (nama, lokasi, pesan, tingkat kerusakan) dan mengunggah sebuah foto.
User → Frontend (Next.js): Pengguna menekan tombol "Laporkan Sekarang".
Frontend (Next.js) → Frontend (Next.js): Melakukan validasi awal pada input pengguna (misalnya, memastikan field yang wajib diisi tidak kosong).
Frontend (Next.js) → Backend (Go): Jika validasi sisi klien berhasil, frontend mengirimkan POST request ke endpoint /api/v1/reports. Request ini berjenis multipart/form-data yang berisi data teks (JSON) dan file gambar.
Backend (Go) → Backend (Go): Menerima request, mem-parsing data form dan file.
Backend (Go) → Backend (Go): Melakukan validasi data yang diterima (misalnya, memastikan tingkat kerusakan adalah salah satu dari 'ringan', 'sedang', atau 'berat').
Backend (Go) → Database (MySQL): Jika data valid, backend menyimpan informasi laporan ke dalam tabel reports di database. URL dari foto yang disimpan juga disertakan.
Backend (Go) → Frontend (Next.js): Setelah berhasil menyimpan, backend mengirimkan response JSON dengan status 201 Created yang berisi pesan sukses dan ID laporan yang baru dibuat.
Frontend (Next.js) → User: Menerima response sukses dari backend dan menampilkan notifikasi atau pesan keberhasilan kepada pengguna (misalnya, "Laporan berhasil terkirim!").
B. Implementasi Produk
Proyek SITARA yang ada telah memenuhi semua kriteria implementasi yang diwajibkan.

Ketentuan Teknis
Frontend (Next.js):

✅ Framework: Proyek ini dibangun menggunakan Next.js dengan App Router.
✅ Minimal 3 Halaman: Proyek ini mengadopsi pendekatan Single Page Application untuk halaman utamanya, di mana beberapa seksi (Tentang, Fitur, Keunggulan, Berita) digabungkan. Selain itu, terdapat halaman/rute lain seperti /lapor dan /leaderboard yang memenuhi syarat.
✅ Routing: Menggunakan routing bawaan Next.js, baik untuk halaman (/lapor) maupun untuk navigasi antar seksi pada halaman utama (/#fitur).
✅ Struktur Kode: Kode diorganisir dengan baik ke dalam direktori seperti src/app, src/components, dan src/assets, membuatnya mudah dipahami.
✅ Tampilan Responsif: Penggunaan Tailwind CSS dengan breakpoint seperti md: dan sm: memastikan tampilan dapat beradaptasi dengan baik di perangkat desktop maupun mobile.
Backend (Golang):

✅ Bahasa: Backend dibangun sepenuhnya menggunakan Go dengan framework Gin.
✅ Penanganan Form: Backend memiliki fungsi CreateReport di handlers/report.go yang secara spesifik dirancang untuk menangani multipart/form-data dari formulir laporan, termasuk validasi data dan pemrosesan file upload.
✅ Minimal 1 Endpoint: Backend menyediakan beberapa endpoint API, termasuk POST /api/v1/reports, GET /api/v1/reports, GET /api/v1/stats, dan lainnya.
✅ Pemrosesan Data Sederhana: Backend melakukan validasi input, menggabungkan string lokasi, menyimpan data ke database MySQL, dan memberikan response JSON terstruktur.
✅ Server Lokal: Dokumentasi di README.md dan XAMPP_SETUP.md memberikan panduan lengkap untuk menjalankan backend di server lokal (localhost:8080).
Struktur Website (Wajib Ada)
Komponen Navbar.tsx dan struktur halaman page.tsx telah mencakup semua navigasi yang dibutuhkan:

✅ Landing Page / Home: Diimplementasikan dalam HeroSection.tsx dengan id="beranda".
✅ Tentang Perusahaan: Diimplementasikan dalam AboutSection.tsx dengan id="tentang".
✅ Layanan / Produk: Dijelaskan dalam FeaturesSection.tsx dengan id="fitur".
✅ Kenapa Memilih Produk Ini: Dijelaskan dalam WhyUsSection.tsx dengan id="keunggulan".
✅ Berita & Edukasi: Diimplementasikan dalam NewsSection.tsx dengan id="berita".
✅ Halaman dengan Form: Terdapat tautan "Laporkan Sekarang" yang mengarah ke halaman /lapor, yang berisi formulir dan terhubung ke backend.
Form
✅ Minimal 1 Form: Aplikasi memiliki form pelaporan kerusakan jalan.
✅ Penempatan Bebas: Form ini ditempatkan pada rute /lapor dan dapat diakses dari berbagai bagian situs melalui tombol ajakan bertindak (CTA).
✅ Terhubung ke Backend Golang: Seperti yang ditunjukkan pada backend-go/handlers/report.go dan contoh integrasi di README.md, form ini dirancang untuk mengirim data langsung ke backend Go yang berjalan secara lokal.