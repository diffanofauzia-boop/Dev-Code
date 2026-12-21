# Dev>Code

Aplikasi Android editor HTML, CSS, dan JavaScript dengan autocomplete tag HTML, RUN, dan preview di dalam aplikasi.

## Build lewat GitHub
1. Upload seluruh isi folder proyek ini ke repository GitHub (jangan upload folder pembungkus `Dev-Code` sebagai satu folder).
2. Pastikan workflow berada di `.github/workflows/build.yml`.
3. Buka tab Actions dan jalankan `Build Dev-Code APK` (atau tunggu workflow berjalan setelah push).
4. Buka run yang berhasil, lalu unduh artifact `Dev-Code-debug-APK`.
5. Ekstrak ZIP artifact untuk mendapatkan `app-debug.apk`.

Build pertama memakai Gradle di runner GitHub. APK debug cocok untuk uji coba pribadi; sebelum distribusi luas, buat signing release sendiri.

## Fitur
- Editor HTML, CSS, dan JavaScript.
- Saran autocomplete tag HTML berdasarkan awalan yang diketik.
- RUN menjalankan dan membuka preview.
- Lihat Hasil membuka preview dari kode terbaru tanpa perlu menekan RUN.
- Panduan singkat di dalam aplikasi.

## Catatan
Ini versi awal. Autocomplete saat ini untuk tag HTML; syntax highlighting penuh dan penyimpanan proyek belum disertakan.
