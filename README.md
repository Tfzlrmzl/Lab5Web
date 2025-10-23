<html>
<head>
    <title>alert box</title>
</head>
<body>
    <script language = "javascrript">
        <!-- window.alert("ini merupakan pesan untuk anda");
            -->
    </script>
    </body>
    </html>
    <html>
<head>
    <title>skrip javascript</title>
</head>
<body>
    percobaan memakai javascript:<br>
    <script language = "javascript">
        <!--
            document.write("selamat mencoba javascript<br>");
            document.write("semoga sukses!");
            //-->
            </script>
            </body>
            </html>
<html>
<head>
    <title>pemasukan data</title>
</head>
<body>
    <script language = "javascript">
        <!--
            var ma,a =prompt("siapa nama anda?","masukan nama anda");
            document.write("hai, " + nama);
            //-->
             </script>
             </body>
             </html>
<html>
<head>
    <title>contoh program javascript</title>
    <script language="javascript">
        function pesan() {
            alert ("memanggil javascript lewat body onload")
        }
         </script>
         </head>
         <body onload="pesan()">
         </body>
         </html>
<html>
<head>
    <title>contoh program javascript</title>

    <script language="javascript">
        function test(val1, val2)
        {
            document.write("<br>" + "perkalian : val1*val2" + "<br>")
            document.write(val1 * val2 + "<br>")
            
            document.write("<br>" + "pembagian : val1/val2" + "<br>")
            document.write(val1 / val2 + "<br>")
            
            document.write("<br>" + "penjumlahan : val1+val2" + "<br>")
            document.write(val1 + val2 + "<br>")
            
            document.write("<br>" + "pengurangan : val1-val2" + "<br>")
            document.write(val1 - val2 + "<br>")
            
            document.write("<br>" + "modulus : val1%val2" + "<br>")
            document.write(val1 % val2)
        }
        </script>
        </head>
        <body>
            <input type="button" name="button1" value="arithmetic" onclick="test(9,4)">
        </body>
        </html>
<html>
<head>
    <title>contoh if-else</title>
</head>
<body>
    <script language = "javascript">
        <!--
            var nilai = prompt("nilai (0-100); ", 0);
            var hasil = "";
            if (nilai >= 60)
            hasil = "lulus";
        else 
        hasil = "tidak lulus";
    document.write("hasil: "+ hasil);
    //-->
    </script>
</body>
</html>
<html>
<head>
    <title>contoh program javascript</title>
    <script language="javascript">
        function test ()
        {
            val1 = window.prompt("input nilai (1-5):")
            switch (val1)
            {
                case "1" :
                    document.write("bilangan satu")
                    break
                case "2" :
                    document.write("bilangan dua")
                    break
                case "3" :
                    document.write("bilangan tiga")
                    break
                case "4" :
                    document.write("bilangan empat")
                    break
                case "5" :
                    document.write("bilangan lima")
                    break
                default :
                    document.write("bilangan lainnya")
            }
        }
        </script>
        </head>
        <body>
            <input type="button" name="button" value="switch" onclick=test()>
        </body>
        </html>
<html>
<head>
    <script language="javascript">
        function test () {
            var val1 = document.kirim.T1.value
            
            // Peringatan: Input dari form (val1) adalah string. 
            // Untuk operasi aritmatika, sebaiknya dikonversi ke integer.
            // Contoh: if (parseInt(val1) % 2 == 0)
            
            if (val1 % 2 == 0)
                document.kirim.T2.value = "bilangan genap"
            else
                document.kirim.T2.value = "bilangan ganjil"
        }
    </script>
</head>
<body>
    <form method="POST" name="kirim">
        <p>BIL <input type="text" name="T1" size="20"></p>
        <p>MERUPAKAN BIL <input type="text" name="T2" size="20"></p>
        <p><input type="button" value="TEBAK" name="B1" onclick="test()"></p>
    </form>
</body>
</html>
<html>
<head>
    <title>objek document</title>
</head>
<body>

<script language = "javascript">
</script>

<h1>tes</h1>
<form>
    <input type="button" value="Latar Belakang Hijau" onclick="ubahWarnaLB('GREEN')">
    <input type="button" value="Latar Belakang Putih" onclick="ubahWarnaLB('WHITE')">
    <input type="button" value="Teks Kuning" onclick="ubahWarnaLD('YELLOW')">
    <input type="button" value="Teks Biru" onclick="ubahWarnaLD('BLUE')">
</form>

<script language = "javascript">
</script>

</body>
</html>
<!--
File: daftar_menu.html
//-->
<html>
<head>
    <title>Daftar Menu</title>
    <script>
        function hitung(ele) {
            var total = document.getElementById('total').value;
            // Jika total kosong, set ke 0; jika tidak, parse nilainya.
            total = (total ? parseInt(total) : 0);
            
            var harga = 0;

            if (ele.checked) {
                // Jika checkbox dicentang, tambahkan harga
                harga = ele.value;
                total += parseInt(harga); 
            } else {
                // Jika checkbox dihilangkan centangnya, kurangi harga
                harga = ele.value;
                if (total > 0) {
                    total -= parseInt(harga);
                }
            }

            // Tampilkan total baru
            document.getElementById('total').value = total;
        }
    </script>
</head>
<body>
    <h1>Daftar Menu Makanan</h1>
    
    <label><input type="checkbox" value="5000" id="menu1" onclick="hitung(this);"> Ayam Goreng Rp. 5.000</label><br>
    <label><input type="checkbox" value="500" id="menu2" onclick="hitung(this);"> Tempe Goreng Rp. 500</label><br>
    <label><input type="checkbox" value="2500" id="menu3" onclick="hitung(this);"> Telur Dadar Rp. 2.500</label><br>

    <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/552eec42-6fa5-4f70-a751-9919eae1ce89" />
    <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/c81cb749-2c02-47db-9269-464ea84c124f" />
    <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/2c82adb3-fddc-4595-aa4f-6612880ba90f" />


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
    <strong>Total Bayar: Rp. <input id="total" type="text"></strong>
</body>
</html>
