# AI Research Center

Desktop app riset internet marketing berbasis Python + PyWebView.

# Cara menjalankan

```powershell
pip install -r requirements.txt
python app.py
```

Atau double-click `run_app.bat`.

## Cara membuat aplikasi terinstal di Windows

1. Double-click `build_app.bat` untuk membuat file `.exe` dengan icon aplikasi.
2. Setelah build selesai, double-click `install_app.bat`.
3. Aplikasi akan dipasang ke `%LOCALAPPDATA%\Programs\AI Research Center`.
4. Shortcut akan dibuat di Desktop dan Start Menu.

Untuk menghapus instalasi, jalankan `uninstall_app.bat`.

Logo aplikasi memakai file `icon.ico` di folder aplikasi.

## Paket untuk member

Folder `AI Research Center Member Package` atau file `AI_Research_Center_Member_Package.zip` adalah paket yang bisa dibagikan ke member.

Cara member menginstal:

1. Download dan extract ZIP.
2. Double-click `install_app.bat`.
3. Buka aplikasi dari Desktop atau Start Menu.

## Sumber data real

- Google Suggest untuk ide keyword dari autocomplete pencarian.
- YouTube Suggest untuk ide konten video.
- Bing Suggest sebagai cadangan autocomplete.
- Google Trends RSS Indonesia dicoba jika endpoint publiknya tersedia.
- Shopee public search jika endpoint publiknya sedang bisa diakses.

## Integrasi akun platform

Aplikasi menyediakan panel `Official API Connections` untuk Instagram, TikTok, dan Shopee. Panel ini menerima:

- Account/Shop ID
- Client/App/Partner ID
- Access Token
- API Key
- API Secret / Partner Key

Aplikasi sengaja tidak menerima username dan password akun. Login otomatis dengan password pribadi rawan membocorkan kredensial, memicu challenge/2FA, dan bisa melanggar aturan platform. Gunakan OAuth/token resmi dari developer platform masing-masing.

Konfigurasi integrasi saat ini disimpan sementara di memori aplikasi. Saat aplikasi ditutup, token tidak dipersistenkan ke file lokal.

## Catatan penting

Aplikasi ini tidak lagi membuat volume, sales, atau reach palsu. Jika sumber publik tidak menyediakan angka presisi, aplikasi menampilkan "Tidak tersedia" dan memakai skor peluang internal berbasis sinyal nyata seperti intent, long-tail query, dan kemunculan dari sumber publik.

Untuk volume keyword, sales marketplace, revenue, dan iklan kompetitor yang presisi, sambungkan API resmi/berbayar seperti SerpAPI, DataForSEO, YouTube Data API, Meta Ads Library, TikTok Creative Center/API partner, atau marketplace partner API.
