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
