<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blog Ala Gemini - GitHub Pages</title>
    
    <style>
        /* 1. PENGATURAN DASAR (RESET & FONT) */
        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 0;
            display: flex; /* Membagi layar menjadi kolom kiri dan kanan */
            height: 100vh; /* Tinggi layar 100% penuh */
            background-color: #ffffff;
            color: #1f1f1f;
        }

        /* 2. SIDEBAR ALA GEMINI (KOLOM KIRI) */
        .sidebar {
            width: 280px; /* Lebar menu samping */
            background-color: #f0f4f9; /* Warna abu-abu kebiruan lembut ala Google */
            padding: 20px 15px;
            display: flex;
            flex-direction: column;
            border-right: 1px solid #e3e3e3;
            overflow-y: auto; /* Bisa digeser jika menu sangat panjang */
        }

        .logo-area {
            font-size: 1.2em;
            font-weight: bold;
            color: #0b57d0; /* Warna biru khas Google/Gemini */
            padding: 10px 15px;
            margin-bottom: 20px;
        }

        /* Label kategori di sidebar */
        .menu-label {
            font-size: 0.75em;
            font-weight: 600;
            color: #444746;
            margin: 15px 0 5px 15px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        /* Daftar link artikel di sidebar */
        .sidebar-menu {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .sidebar-menu li a {
            display: block;
            padding: 10px 15px;
            color: #1f1f1f;
            text-decoration: none;
            font-size: 0.9em;
            border-radius: 50px; /* Sudut sangat bulat (Pill shape) ala Gemini */
            transition: background-color 0.2s;
            margin-bottom: 4px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis; /* Jika judul kepanjangan, jadi "..." */
        }

        /* Efek hover saat kursor di atas menu sidebar */
        .sidebar-menu li a:hover {
            background-color: #e1e6ed;
        }

        /* 3. AREA KONTEN UTAMA (KOLOM KANAN) */
        .main-content {
            flex: 1; /* Mengisi seluruh sisa ruang layar di sebelah kanan */
            padding: 40px;
            overflow-y: auto; /* Agar area artikel bisa digeser naik-turun */
            scroll-behavior: smooth; /* Efek meluncur halus saat klik menu */
        }

        /* Pembungkus artikel agar posisinya di tengah dan lebarnya pas untuk membaca */
        .content-wrapper {
            max-width: 760px;
            margin: 0 auto;
        }

        /* Sapaan Header ala Gemini */
        .greeting {
            font-size: 2.2em;
            font-weight: 600;
            color: #c2e7ff;
            background: linear-gradient(90deg, #4285f4, #9b72cb, #d96570);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent; /* Membuat teks berwarna gradasi indah */
            margin-bottom: 30px;
        }

        /* 4. KARTU ARTIKEL (ARTICLE CARD) */
        .artikel-card {
            background-color: #f8fafd;
            border: 1px solid #e3e3e3;
            border-radius: 16px; /* Sudut melengkung modern */
            padding: 25px 30px;
            margin-bottom: 30px;
            transition: box-shadow 0.3s;
        }

        .artikel-card:hover {
            box-shadow: 0 4px 12px rgba(0,0,0,0.05); /* Bayangan lembut saat di-hover */
        }

        .artikel-card h2 {
            margin-top: 0;
            color: #1f1f1f;
            font-size: 1.5em;
        }

        .meta-data {
            font-size: 0.8em;
            color: #747775;
            margin-bottom: 15px;
        }

        .artikel-card p {
            line-height: 1.6;
            color: #333333;
        }
    </style>
</head>
<body>

    <!-- SIDEBAR (KIRI) -->
    <div class="sidebar">
        <div class="logo-area">✦ My Gemini Blog</div>
        
        <div class="menu-label">Artikel Terkini</div>
        <ul class="sidebar-menu">
            <li><a href="#artikel-1">🚀 Hari Pertama Belajar Coding</a></li>
            <li><a href="#artikel-2">💡 Mengenal GitHub Pages</a></li>
            <li><a href="#artikel-3">✨ Mengapa Desain Itu Penting?</a></li>
        </ul>
    </div>

    <!-- KONTEN UTAMA (KANAN) -->
    <div class="main-content">
        <div class="content-wrapper">
            
            <!-- Sapaan Gradasi -->
            <div class="greeting">Halo, apa yang ingin kamu baca hari ini?</div>

            <!-- Artikel 1 -->
            <div id="artikel-1" class="artikel-card">
                <h2>🚀 Hari Pertama Belajar Coding</h2>
                <div class="meta-data">Diposting pada 8 Juli 2026 • 2 menit baca</div>
                <p>Hari ini aku bereksperimen membuat blog dengan tampilan mirip Google Gemini. Ternyata rahasia desain modern ada pada penggunaan sudut yang melengkung (*border-radius*), warna latar abu-abu lembut, dan font yang bersih.</p>
            </div>

            <!-- Artikel 2 -->
            <div id="artikel-2" class="artikel-card">
                <h2>💡 Mengenal GitHub Pages</h2>
                <div class="meta-data">Diposting pada 7 Juli 2026 • 3 menit baca</div>
                <p>GitHub Pages adalah cara terbaik untuk menampilkan website HTML dan CSS kita ke seluruh dunia secara gratis. Kita hanya perlu mengupload file kode kita ke repositori GitHub, lalu mengaktifkan fiturnya di menu pengaturan.</p>
            </div>

            <!-- Artikel 3 -->
            <div id="artikel-3" class="artikel-card">
                <h2>✨ Mengapa Desain Itu Penting?</h2>
                <div class="meta-data">Diposting pada 6 Juli 2026 • 2 menit baca</div>
                <p>Desain antarmuka yang sederhana membuat pembaca merasa nyaman dan tidak kelelahan saat membaca artikel panjang. Tampilan bergaya chat/AI ini sangat cocok untuk catatan atau blog teknis!</p>
            </div>

        </div>
    </div>

</body>
</html>
