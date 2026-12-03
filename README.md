# Scanner Absensi QR — SD Negeri 2 Kepatihan (APK Android)

Aplikasi pembungkus (WebView) untuk Scanner.html. Kamera, PIN, dan URL Web App disimpan di HP.

## Cara paling mudah: bangun APK lewat GitHub (tanpa Android Studio)
1. Buat repositori baru di GitHub, unggah SEMUA isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** → pilih **Build APK** → **Run workflow** (atau otomatis berjalan saat unggah).
3. Tunggu ±3–5 menit sampai hijau, klik run tersebut, lalu unduh **Scanner-Kepatihan-APK** di bagian *Artifacts*.
4. Ekstrak zip-nya, kirim `app-debug.apk` ke HP, buka, izinkan "Instal dari sumber tidak dikenal".

## Lewat Android Studio
Buka folder ini → tunggu sinkronisasi → **Build > Build APK(s)**. Hasil: `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan
- Android Studio akan meminta/menyiapkan Gradle sendiri (tidak perlu wrapper).
- Pertama dibuka, izinkan akses **Kamera**. Lalu isi URL Web App dan PIN (sama seperti Scanner.html).
- Perlu internet untuk mengirim data absensi.
- Mengubah tampilan scanner: edit `app/src/main/assets/scanner.html`.
