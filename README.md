# Game Kartu 104 (Android)

Proyek Android offline berbasis WebView. GitHub Actions akan membangun APK debug saat workflow dijalankan.

## Cara build lewat GitHub dari Android
1. Upload seluruh isi folder proyek ini ke repository GitHub (jangan upload folder ZIP sebagai satu file).
2. Pastikan file `.github/workflows/build-apk.yml` ikut ter-upload.
3. Buka tab **Actions** pada repository.
4. Pilih **Build Android APK** lalu tekan **Run workflow** (atau tunggu build otomatis setelah push).
5. Setelah selesai, buka hasil run dan unduh artifact **Game-Kartu-104-debug**.
6. Ekstrak ZIP artifact, lalu instal `app-debug.apk` di Android.

Catatan: ini adalah kerangka APK offline/prototipe awal. Validasi seluruh aturan permainan (run, CAM, POH, Nutup Kartu, giliran dan AI) belum lengkap.
