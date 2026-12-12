ZENN CUBE OFFLINE - ANDROID PROJECT

Project ini membungkus file web Zenn Cube asli ke Android WebView lokal.
HTML/CSS/JS disimpan di app/src/main/assets sehingga aplikasi tidak perlu internet saat dipakai.
Tidak ada permission INTERNET di AndroidManifest.

BUILD APK DARI HP MELALUI GITHUB:
1. Buat repository GitHub baru, misalnya zenn-cube-android.
2. Upload SEMUA isi folder project ini (termasuk folder .github) ke branch main.
3. Buka tab Actions. Jika diminta, izinkan Actions.
4. Pilih workflow "Build Zenn Cube APK" lalu tekan Run workflow.
5. Setelah selesai, buka hasil run dan unduh Artifact "Zenn-Cube-APK".
6. Ekstrak artifact, lalu instal app-debug.apk.

Persyaratan build: JDK 17, Android SDK, Gradle 8.7+; workflow GitHub Actions menyiapkan toolchain otomatis.

Catatan: Aplikasi memakai WebViewAssetLoader agar file lokal berjalan pada origin HTTPS lokal yang konsisten, termasuk dukungan Worker untuk solver. Uji pada perangkat sasaran tetap disarankan.
