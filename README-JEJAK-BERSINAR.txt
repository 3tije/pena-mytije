JEJAK BERSINAR — INTEGRASI KE PENA.MYTIJE.COM

Paket ini dibuat dari ZIP PENA terbaru yang Bro kirim: pena-mytije-main (3)(1).zip.
File PENA lainnya dipertahankan; perubahan hanya:
1. Menambah tautan navigasi Jejak Bersinar pada index.html.
2. Menambah satu kartu Jejak Bersinar pada bagian Jejak.
3. Menambah halaman jejak-bersinar.html.

Pemasangan:
- Ekstrak ZIP.
- Unggah seluruh isi folder pena-mytije-main ke repository/hosting PENA, dengan struktur folder tetap.
- Pastikan jejak-bersinar.html berada sejajar dengan index.html.
- Buka https://pena.mytije.com/jejak-bersinar.html

API yang digunakan:
https://jejak-bersinar-api.b177tri.workers.dev
Endpoint: GET /api/stats, GET /api/activities, GET /api/activities/{id}

Catatan:
- Halaman publik tidak memuat ADMIN_API_KEY.
- Hanya data berstatus verified yang seharusnya ditampilkan oleh API publik.
- Jika data kegiatan masih kosong, dashboard menampilkan keadaan kosong; tidak dibuat data contoh.
- Peta hanya menampilkan koordinat yang benar-benar tersedia. Tidak ada titik lokasi perkiraan.
- Dashboard memakai Leaflet dan OpenStreetMap melalui CDN, sehingga memerlukan koneksi internet.
- API Worker, database, dan file backend tidak diubah oleh paket ini.
