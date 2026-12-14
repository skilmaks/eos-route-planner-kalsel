EOS ROUTE PLANNER KALSEL — PWA v2

Fitur baru:
- Rute bercabang: aktifkan checkbox dan tentukan jumlah maksimum SPBU per cabang.
- Rute alternatif: OSRM dapat mengembalikan hingga 3 pilihan jalur per cabang; tekan tombol alternatif untuk mengganti garis pada peta.
- Cabang dimulai ulang dari homebase. Pembagian dilakukan berurutan dari urutan nearest-neighbor, bukan optimasi VRP global.

Deploy:
1. Ekstrak ZIP.
2. Upload isi folder ke root repository GitHub (replace index.html, manifest, sw.js, dan folder icons).
3. GitHub Pages tetap menggunakan main / (root).
4. Setelah deploy, refresh aplikasi. Jika PWA masih menampilkan versi lama, tutup aplikasi lalu buka kembali atau hapus cache situs.

MapTiler:
- Masukkan API key MapTiler di kolom aplikasi.
- Key disimpan pada localStorage browser.
- Batasi key pada domain GitHub Pages setelah URL tersedia.

Catatan:
- Jalur alternatif bergantung pada OSRM publik dan mungkin hanya satu jalur yang tersedia.
- Rute peta memerlukan internet. Estimasi EOS tetap Haversine × 1,333.
- Cabang belum memperhitungkan jadwal, kapasitas personel, jam SPBU, atau kondisi jalan aktual.
