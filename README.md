# Ramu AI — aplikasi chat Android

Template siap dikembangkan untuk aplikasi AI Android dengan backend proxy yang aman.

## Struktur

- `android/` — proyek Android Kotlin + Jetpack Compose.
- `backend/` — proxy Node.js Express. Token AI Router hanya berada di server.
- `index.html` — pratinjau tampilan chat di browser.

## Jalankan backend lokal

1. Salin `backend/.env.example` menjadi `backend/.env`.
2. Isi `AI_ROUTER_API_KEY` dan `AI_ROUTER_BASE_URL` sesuai endpoint AI Router pada akunmu.
3. Jalankan:

```bash
cd backend
npm install
npm run dev
```

Default server: `http://localhost:8787`.

> Jangan commit `.env`. File itu sudah masuk `.gitignore`. Gunakan dokumentasi resmi AI Router untuk URL dan nama model yang tersedia di akunmu.

## Jalankan Android

1. Buka folder `android/` menggunakan Android Studio terbaru.
2. Tunggu Gradle selesai mengunduh dependensi.
3. Pada emulator Android, alamat backend lokal adalah `http://10.0.2.2:8787`.
4. Untuk HP fisik, gunakan URL HTTPS backend yang dapat diakses HP, lalu ubah `API_BASE_URL` di `android/app/build.gradle.kts`.
5. Tekan **Run** untuk memasang debug APK.
6. APK debug dapat ditemukan di `android/app/build/outputs/apk/debug/app-debug.apk`.

Untuk GitHub Actions, workflow di `.github/workflows/build.yml` akan membangun APK debug setelah repository diunggah.

## Catatan keamanan

APK hanya menerima URL backend dan tidak menyimpan token AI. Tambahkan autentikasi pengguna, rate limit, logging aman, dan HTTPS sebelum aplikasi dibagikan publik. Jangan menaruh token pada `index.html`, Kotlin, atau file yang diunggah ke GitHub.

## Upload ke GitHub & build APK

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

Setelah push, buka tab **Actions → Build Android APK**. Setelah selesai, unduh APK dari bagian **Artifacts** (`ramu-ai-debug-apk`).

> Catatan: `API_BASE_URL` default (`10.0.2.2`) hanya berfungsi di emulator. Ganti dengan URL HTTPS backend-mu sebelum dipakai di HP fisik.
