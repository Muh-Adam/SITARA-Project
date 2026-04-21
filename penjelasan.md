# Penjelasan Konsep dan Implementasi pada Proyek SITARA

Dokumen ini berisi penjelasan mengenai beberapa pertanyaan teknis terkait pengembangan proyek SITARA, beserta aplikasinya di dalam kode sumber.

## 1. INVALID DATA TYPE KAPAN TERJADI?

**Jawaban:**
*Invalid data type* (tipe data tidak valid) terjadi ketika sistem (backend) mencoba membaca data yang dikirimkan oleh pengguna (frontend), namun format atau tipe data tersebut tidak sesuai dengan cetakan (struct) yang sudah didefinisikan di backend. 

**Pengaplikasian dalam kode:**
Di file `backend-go/handlers/report.go`, terdapat struct `CreateReportInput` yang mendefinisikan tipe data.
Dalam fungsi `validateAndBind`, backend melakukan *unmarshal* (mengonversi JSON teks menjadi struct Go). Error ini akan terpicu, misalnya, jika dari frontend mengirimkan data form di mana `isAnonymous` diisi dengan teks string `"iya"` (bukan tipe boolean `true` atau `false`). Fungsi `json.Unmarshal` akan gagal dan menghasilkan error ketidakcocokan tipe data.

## 2. APA ITU GORM DAN DIMANA GORM DIAPLIKASIKAN DALAM KODE?

**Jawaban:**
GORM adalah sebuah pustaka ORM (*Object-Relational Mapping*) untuk bahasa pemrograman Go. Mudahnya, GORM bertugas sebagai "penerjemah" antara kode Go dan Database MySQL. Dengan GORM, tidak perlu menuliskan sintaks SQL mentah yang panjang. Cukup memanipulasi *struct* atau objek Go, dan GORM yang akan menuliskan SQL-nya ke database.

**Pengaplikasian dalam kode:**
GORM sangat banyak digunakan di dalam file `handlers/report.go`. Beberapa contohnya:
*   **Menyimpan data (INSERT):** `database.GetDB().Create(&report)`
*   **Mengambil banyak data (SELECT):** `query.Offset(offset).Limit(pageSize).Order("created_at DESC").Find(&reports)`
*   **Menghitung data (COUNT):** `query.Count(&total)`

## 3. JIKA ADA 100000000000000000000000 DATA, BAGAIMANA MENAMPILKAN RESPON AGAR TIDAK LAMA DAN DIMANA DI KODE BERJALAN?

**Jawaban:**
Solusinya adalah menggunakan teknik **Pagination (Paginasi)**. Alih-alih mengambil triliunan data tersebut sekaligus (yang akan membuat server *crash*, RAM penuh, dan *loading* sangat lama), backend hanya akan mengambil dan mengirimkan segelintir data saja per halamannya (misalnya 10 data pertama).

**Pengaplikasian dalam kode:**
Fitur ini diterapkan di `handlers/report.go` di dalam fungsi `GetReports`.
1. Backend menerima parameter `page` dan `pageSize` dari URL.
2. Backend membatasi maksimal data yang boleh diambil per request (contoh: 100).
3. Menghitung rumus Offset (data mana yang mau dilewati): `offset := (page - 1) * pageSize`.
4. Eksekusi paginasi ke Database berjalan menggunakan sintaks GORM: `Limit(pageSize)` dan `Offset(offset)`.

## 4. BAGAIMANA DAN KENAPA GAMBAR YANG ADA DI FORM BISA SAMPAI KE DATABASE?

**Jawaban:**
**File gambar aslinya (berupa file binary berukuran MB) TIDAK disimpan langsung ke dalam database**. Menyimpan *file binary* di database akan membuat database sangat berat. 

Yang terjadi adalah:
1. Frontend mengirim gambar menggunakan format `multipart/form-data`.
2. Backend Go menerima file tersebut dan **menyimpannya di dalam folder lokal server** (folder `uploads/`).
3. Backend kemudian hanya mengambil **path/URL** dari file tersebut (contoh: `/uploads/1700000000-foto-jalan.jpg`) dan **menyimpan URL berupa teks ini ke dalam Database MySQL**.

**Pengaplikasian dalam kode:**
Di `handlers/report.go` pada fungsi `saveUploadedFile`, backend menerima file "photo", membuat nama file unik, lalu mengkopinya ke folder `uploads` di server, dan mengembalikan teks URL. Kemudian di fungsi `CreateReport`, URL/Path inilah (`PhotoURL`) yang dimasukkan ke Struct untuk dikirim dan disimpan ke Database.

## 5. APA ITU REST API?

**Jawaban:**
REST API (*Representational State Transfer Application Programming Interface*) adalah sebuah jembatan atau metode komunikasi yang memungkinkan dua aplikasi berbeda (Frontend Next.js dan Backend Go) untuk saling bertukar data secara *real-time* dan terstandarisasi melalui jaringan HTTP. 

**Pengaplikasian dalam kode:**
Backend Go Gin dibangun sebagai "penyedia REST API". Contoh *endpoint* REST API di proyek ini:
*   `POST /api/v1/reports` -> Untuk membuat laporan baru.
*   `GET  /api/v1/reports` -> Untuk mengambil data laporan (menerima respons JSON).

Di sisi Frontend Next.js (file `src/lib/api.ts`), aplikasi bertindak sebagai "pengonsumsi REST API" menggunakan `fetch` untuk memanggil endpoint metode HTTP tersebut dan mengolah respons dalam format JSON.