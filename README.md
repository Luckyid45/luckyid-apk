# LuckyID - Paket Build APK Android (Capacitor + GitHub Actions)

Paket ini berisi seluruh kode aplikasi **LuckyID** (Cetak Bukti Transfer, Token Listrik PLN, Cetak Tagihan, Riwayat Struk, Vision AI Scanner, dan Cetak Thermal Bluetooth) yang siap di-compile menjadi file `.apk` Android secara otomatis lewat **GitHub Actions**.

## Cara Menjadikan File `.apk` di GitHub (Gratis Tanpa Android Studio)

1. Buat repository baru di **GitHub** (misalnya bernama `luckyid-apk`).
2. Ekstrak file `.zip` ini, lalu unggah **seluruh isi foldernya** (termasuk folder `.github` dan `www`, serta file `package.json` dan `capacitor.config.json`) ke repository GitHub tersebut.
3. Buka tab **Actions** di repository GitHub kamu.
4. Workflow **Build LuckyID Android APK** akan berjalan otomatis (atau klik **Run workflow** jika belum berjalan).
5. Tunggu sekitar 3–5 menit hingga centang hijau muncul.
6. Klik hasil *build* tersebut, gulir ke bagian **Artifacts**, lalu unduh **LuckyID-Android-APK** yang berisi file `app-debug.apk`.
7. Pindahkan `app-debug.apk` ke HP Android dan instal!
