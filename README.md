<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Validasi</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; }
        input { width: 100%; padding: 8px; box-sizing: border-box; }
        .error { color: red; font-size: 0.9em; display: none; }
        button { padding: 10px 20px; background: #007bff; color: white; border: none; cursor: pointer; }
        button:hover { background: #0056b3; }
    </style>
</head>
<body>
    <h2>Form Registrasi</h2>
    <form id="registrationForm">
        <div class="form-group">
            <label for="name">Nama:</label>
            <input type="text" id="name" name="name">
            <div class="error" id="nameError">Nama harus diisi dan minimal 2 karakter.</div>
        </div>
        
        <div class="form-group">
            <label for="email">Email:</label>
            <input type="email" id="email" name="email">
            <div class="error" id="emailError">Masukkan email yang valid.</div>
        </div>
        
        <div class="form-group">
            <label for="password">Password:</label>
            <input type="password" id="password" name="password">
            <div class="error" id="passwordError">Password minimal 8 karakter, harus mengandung huruf besar, kecil, angka, dan simbol.</div>
        </div>
        
        <div class="form-group">
            <label for="confirmPassword">Konfirmasi Password:</label>
            <input type="password" id="confirmPassword" name="confirmPassword">
            <div class="error" id="confirmError">Konfirmasi password harus sama dengan password.</div>
        </div>
        
        <button type="submit">Daftar</button>
    </form>

    <script>
        document.getElementById('registrationForm').addEventListener('submit', function(event) {
            event.preventDefault(); // Mencegah submit default
            
            // Reset error messages
            const errors = document.querySelectorAll('.error');
            errors.forEach(error => error.style.display = 'none');
            
            let isValid = true;
            
            // Validasi Nama
            const name = document.getElementById('name').value.trim();
            if (name === '' || name.length < 2) {
                document.getElementById('nameError').style.display = 'block';
                isValid = false;
            }
            
            // Validasi Email
            const email = document.getElementById('email').value.trim();
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(email)) {
                document.getElementById('emailError').style.display = 'block';
                isValid = false;
            }
            
            // Validasi Password
            const password = document.getElementById('password').value;
            const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
            if (!passwordRegex.test(password)) {
                document.getElementById('passwordError').style.display = 'block';
                isValid = false;
            }
            
            // Validasi Konfirmasi Password
            const confirmPassword = document.getElementById('confirmPassword').value;
            if (password !== confirmPassword) {
                document.getElementById('confirmError').style.display = 'block';
                isValid = false;
            }
            
            // Jika valid, submit form (atau lakukan aksi lain)
            if (isValid) {
                alert('Form berhasil divalidasi! Data siap dikirim.');
                // Di sini Anda bisa menambahkan kode untuk mengirim data ke server, misalnya dengan fetch()
            }
        });
    </script>
</body>
</html>


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/407f4eaf-eaa1-4338-9a2c-95cfd471ac7f" />

Kode ini menggunakan HTML, CSS, dan JavaScript vanilla untuk validasi formulir input sederhana.

1. Pendahuluan dan Tujuan Kode
Tujuan Utama : Kode ini mendemonstrasikan formulir input validasi di sisi klien (validasi sisi klien) menggunakan JavaScript. Validasi ini memastikan data yang dimasukkan pengguna kriteria tertentu sebelum formulir dikirim ke server, meningkatkan pengalaman pengguna (UX) dan mengurangi beban server.
Konsep Dasar :
Validasi Sisi Klien : Dilakukan di browser pengguna. Cepat, tetapi tidak aman karena bisa dimanipulasi (misalnya, melalui developer tools). Selalu kombinasikan dengan validasi sisi server untuk keamanan penuh.
Penanganan Formulir : Menggunakan event listening untuk mencegah submit default dan memeriksa input secara real-time atau saat submit.
Regex (Ekspresi Reguler) : Digunakan untuk pola validasi kompleks, seperti email dan kata sandi.
Keuntungan : Mencegah error umum, memberikan feedback instan, dan meningkatkan aksesibilitas.
Batasan : Tidak melindungi dari serangan seperti SQL injection atau XSS; validasi server diperlukan.
2. Struktur Kode
Kode terdiri dari tiga bagian utama: HTML (struktur), CSS (styling), dan JavaScript (validasi logika).

HTML (Struktur Form) :

Elemen <form>dengan ID registrationFormberisi kolom input: nama, email, kata sandi, dan konfirmasi kata sandi.
Setiap field memiliki <label>, <input>, dan elemen <div class="error">untuk pesan error (tersembunyi secara default).
Tombol submit mencegah pengiriman otomatis melalui JavaScript.
Mengapa penting? HTML menyediakan struktur semantik yang mudah diakses oleh pembaca layar dan mesin pencari.
CSS (Gaya) :

Styling dasar untuk layout responsif: margin, padding, dan warna.
Kelas .errordengan display: nonemenyembunyikan pesan error hingga diperlukan.
Mengapa penting? Meningkatkan UX dengan visual yang jelas (misalnya, warna merah untuk error) dan tanggung jawab di berbagai perangkat.
JavaScript (Validasi Logika) :

Pendengar acara pada submitacara: event.preventDefault()mencegah pengiriman default.
Loop untuk menyembunyikan semua error sebelum validasi ulang.
Validasi per field menggunakan kondisi if-else dan regex.
Jika valid, tampilkan alert (bisa diganti dengan AJAX untuk submit ke server).
Mengapa penting? JavaScript menangani interaktivitas dinamis, seperti manipulasi DOM (Document Object Model) untuk menampilkan/menyembunyikan elemen.
3. Penjelasan Validasi per Bidang
Setiap field divalidasi dengan aturan spesifik, menggunakan kombinasi metode string dan regex.

Validasi Nama :

Kode:if (name === '' || name.length < 2)
Penjelasan: Memeriksa apakah input kosong atau kurang dari 2 karakter. Menggunakan .trim()untuk menghilangkan spasi ekstra.
Alasan: Karena input kosong atau terlalu pendek, yang umum di form registrasi.
Validasi Email :

Kode:const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/; if (!emailRegex.test(email))
Penjelasan: Regex memeriksa format email standar (misalnya, pengguna@domain.com). Tidak memvalidasi keberadaan email nyata.
Alasan: Email harus mengikuti pola RFC 5322 dasar. Regex ini sederhana dan efisien, tapi tidak sempurna (misalnya, tidak mendukung subdomain kompleks).
Validasi Password :

Kode:const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
Penjelasan: Regex memastikan minimal 8 karakter, dengan setidaknya satu huruf kecil, besar, angka, dan simbol khusus.
Alasan: Meningkatkan keamanan kata sandi. Menggunakan pandangan ke depan yang positif ( (?=.*...)) untuk efisiensi.
Validasi Konfirmasi Password :

Kode:if (password !== confirmPassword)
Penjelasan: Membandingkan nilai kedua field.
Alasan: konsistensi input, umum di form registrasi.
4. Konsep Teknis Utama
Event Handling : addEventListener('submit', ...)mendeteksi klik submit dan menjalankan fungsi validasi.
Manipulasi DOM : document.getElementById()dan style.displayuntuk mengakses dan mengubah elemen HTML.
Regex : Alat untuk pencocokan pola. Contoh: test()metode mengembalikan true/false.
Penanganan Kesalahan : Pesan kesalahan ditampilkan hanya jika validasi gagal, menggunakan display: block.
Praktik Terbaik : Kode modular (fungsi terpisah untuk validasi), tidak menggunakan variabel global, dan responsif.
5. Keamanan dan Rekomendasi
Sisi Klien vs. Sisi Server : Kode ini hanya sisi klien; tambahkan validasi di backend (misalnya, dengan Node.js atau PHP) untuk mencegah bypass.
Potensi Risiko : Pengguna dapat menonaktifkan JavaScript atau memanipulasi kode. Gunakan HTTPS dan masukan sanitasi.
Pengembangan Lanjutan : Integrasikan dengan perpustakaan seperti jQuery untuk validasi real-time, atau React untuk komponen yang dapat digunakan kembali. Tambahkan validasi untuk field lain (misalnya, nomor telepon dengan regex internasional).
Pengujian : Uji dengan berbagai input (valid/invalid) di browser berbeda. Gunakan alat seperti ESLint untuk kode bersih.
