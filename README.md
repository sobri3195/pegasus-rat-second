# Pegasus RAT-Second

Pegasus RAT-Second adalah aplikasi remote administration tool dengan antarmuka GUI yang dibangun menggunakan Python. Aplikasi ini terdiri dari komponen client dan server yang memungkinkan pengguna untuk mengelola sistem jarak jauh dengan aman.

## Fitur Utama

1. **Remote Desktop Viewing** - Melihat dan mengontrol desktop jarak jauh
2. **File Manager** - Mengelola file dan direktori pada sistem jarak jauh
3. **Process Manager** - Melihat dan mengelola proses yang berjalan pada sistem jarak jauh
4. **Keylogger** - Mencatat aktivitas keyboard pada sistem jarak jauh
5. **Screenshot Capture** - Mengambil tangkapan layar dari sistem jarak jauh
6. **Webcam Capture** - Mengakses webcam pada sistem jarak jauh
7. **Remote Shell** - Menjalankan perintah shell pada sistem jarak jauh
8. **System Information** - Melihat informasi sistem pada perangkat jarak jauh
9. **Registry Editor** - Mengedit registry pada sistem Windows jarak jauh
10. **Network Monitor** - Memantau aktivitas jaringan pada sistem jarak jauh

## Fitur Ekspor

Pegasus RAT mendukung ekspor tools dalam format berikut:
- APK (Android Package)
- DOC (Microsoft Word Document)
- XLS (Microsoft Excel Spreadsheet)
- PNG (Portable Network Graphics)

## Struktur Proyek

```
Pegasus-RAT/
├── server/
│   ├── server.py
│   ├── gui/
│   │   └── server_gui.py
│   ├── modules/
│   │   ├── remote_desktop.py
│   │   ├── file_manager.py
│   │   ├── process_manager.py
│   │   ├── keylogger.py
│   │   ├── screenshot.py
│   │   ├── webcam.py
│   │   ├── remote_shell.py
│   │   ├── system_info.py
│   │   ├── registry_editor.py
│   │   └── network_monitor.py
│   └── utils/
│       ├── encryption.py
│       ├── logging.py
│       └── export.py
└── client/
    ├── client.py
    ├── modules/
    │   ├── remote_desktop.py
    │   ├── file_manager.py
    │   ├── process_manager.py
    │   ├── keylogger.py
    │   ├── screenshot.py
    │   ├── webcam.py
    │   ├── remote_shell.py
    │   ├── system_info.py
    │   ├── registry_editor.py
    │   └── network_monitor.py
    └── utils/
        └── encryption.py
```

## Persyaratan

- Python 3.8+
- Tkinter/PyQt untuk GUI
- Socket untuk komunikasi jaringan
- OpenCV untuk akses webcam
- Pillow untuk manipulasi gambar
- Cryptography untuk enkripsi
- PyInstaller untuk pembuatan executable
- Kivy untuk ekspor APK
- python-docx untuk ekspor DOC
- openpyxl untuk ekspor XLS

## Penggunaan

### Server

```bash
python server/server.py
```

### Client

```bash
python client/client.py
```

## Keamanan

Komunikasi antara client dan server dienkripsi menggunakan AES-256 untuk memastikan keamanan data yang ditransfer.

## Disclaimer

Pegasus RAT dibuat untuk tujuan pendidikan dan administrasi sistem yang sah. Penggunaan alat ini untuk aktivitas ilegal atau tanpa izin dari pemilik sistem target adalah dilarang dan dapat dikenakan sanksi hukum.

## Author

Letda Kes dr. Muhammad Sobri Maulana, S.Kom, CEH, OSCP, OSCE

## Kontak

- Email: muhammadsobrimaulana31@gmail.com
- GitHub: [github.com/sobri3195](https://github.com/sobri3195)
- YouTube: [Muhammad Sobri Maulana](https://www.youtube.com/@muhammadsobrimaulana6013)
- Telegram: [winlin_exploit](https://t.me/winlin_exploit)
- TikTok: [dr.sobri](https://www.tiktok.com/@dr.sobri)

## Donasi

Jika Anda ingin mendukung pengembangan proyek ini, silakan kunjungi:
[https://lynk.id/muhsobrimaulana](https://lynk.id/muhsobrimaulana)