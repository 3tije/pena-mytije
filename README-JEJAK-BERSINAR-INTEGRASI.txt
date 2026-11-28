JEJAK BERSINAR — INTEGRASI REPOSITORY PENA

Repository target:
- GitHub: 3tije/pena-mytije
- Website: https://pena.mytije.com
- Halaman publik: https://pena.mytije.com/jejak-bersinar.html

Perubahan pada paket ini:
1. Mempertahankan seluruh file PENA dari snapshot repository yang menjadi dasar.
2. Menambahkan jejak-bersinar.html sebagai dashboard publik.
3. Menambahkan kartu Jejak Bersinar pada bagian Jejak di index.html.
4. Menambahkan tautan Jejak Bersinar pada footer.
5. Tidak mengubah Worker Cloudflare, database D1, ADMIN_API_KEY, maupun konfigurasi backend.

Sumber data:
Dashboard mengambil data dari Worker yang sudah ada:
https://jejak-bersinar-api.b177tri.workers.dev

Endpoint publik yang dipakai:
- GET /api/activities
- GET /api/activities/{id}
- GET /api/stats

PENTING TENTANG HASIL CRAWLING:
Crawler telah menghasilkan temuan yang masuk antrean pemeriksaan. Pada pemeriksaan terakhir, terdapat 47 temuan berstatus pending_review.
Dashboard publik hanya menampilkan kegiatan yang sudah menjadi data kegiatan terverifikasi melalui endpoint /api/activities.
Karena itu, 47 temuan pending tidak otomatis ditampilkan sebagai kegiatan publik. Ini disengaja agar berita/hasil pencarian yang belum diperiksa tidak dianggap sebagai kegiatan yang sudah terkonfirmasi.
Tidak ada data contoh atau data rekaan yang ditambahkan.

Cara memasukkan ke GitHub:
1. Unduh dan ekstrak ZIP ini.
2. Buka repository 3tije/pena-mytije.
3. Unggah isi folder pena-mytije-main ke root repository (bukan folder pembungkusnya).
4. Izinkan GitHub mengganti index.html dengan versi paket ini; file lain dipertahankan.
5. Commit perubahan.
6. Setelah GitHub Pages selesai deploy, buka:
   https://pena.mytije.com/jejak-bersinar.html

Catatan keamanan:
- ADMIN_API_KEY tidak disimpan di HTML publik atau repository.
- Jangan menaruh token Cloudflare atau secret admin ke file frontend.
- Halaman dashboard publik hanya melakukan GET ke endpoint publik.
