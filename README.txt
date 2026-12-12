EOS ROUTE PLANNER KALSEL — PWA

Isi paket:
- index.html: aplikasi
- manifest.webmanifest: identitas aplikasi PWA
- sw.js: cache shell dasar
- icons/: ikon Android

CARA DEPLOY (wajib HTTPS):
1. Buat repository GitHub baru, misalnya eos-route-planner-kalsel.
2. Upload seluruh isi folder ini (bukan folder pembungkusnya) ke root repository.
3. GitHub: Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Tunggu GitHub Pages menerbitkan URL HTTPS.
5. Buka URL tersebut di Chrome Android.
6. Menu Chrome (⋮) > Install app / Tambahkan ke layar utama.

API KEY:
- Masukkan MapTiler API key di kolom aplikasi setelah aplikasi dibuka.
- Key disimpan di localStorage browser pada perangkat tersebut.
- Jangan memasukkan key rahasia/administratif. Batasi key MapTiler untuk domain situs setelah URL hosting diketahui.
- Jangan bagikan file yang berisi key tertanam.

BATASAN:
- PWA shell dapat dicache, tetapi peta MapTiler, Leaflet CDN, dan routing tetap membutuhkan internet.
- Untuk versi tim/operasional multi-user, diperlukan backend dan database bersama; versi ini masih prototype sisi browser.
