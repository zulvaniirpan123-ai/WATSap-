# ObrolanKu Android APK

Project ini membungkus file HTML ObrolanKu menjadi aplikasi Android menggunakan Capacitor dan GitHub Actions.

## Cara build lewat HP Android
1. Buat repository baru di GitHub.
2. Upload semua isi folder project ini (termasuk folder `.github` dan file tersembunyi jika ada).
3. Buka tab **Actions** di repository.
4. Pilih workflow **Build ObrolanKu APK**.
5. Tekan **Run workflow** jika belum berjalan otomatis.
6. Tunggu sampai selesai dengan status hijau.
7. Buka hasil workflow, lalu bagian **Artifacts**.
8. Unduh `ObrolanKu-debug-APK`, ekstrak ZIP, lalu pasang `app-debug.apk`.

## Catatan
- Ini adalah APK debug untuk pengujian/pemasangan langsung, belum APK release bertanda tangan untuk distribusi Play Store.
- Aplikasi memakai Supabase dan membutuhkan internet.
- Pastikan kebijakan Row Level Security (RLS) Supabase dan akses Storage sudah benar.
- Fitur kamera/mikrofon untuk panggilan WebRTC perlu diuji di APK. Jika izin kamera/mikrofon tidak muncul atau panggilan gagal, perlu penyesuaian native Android permission handling.
