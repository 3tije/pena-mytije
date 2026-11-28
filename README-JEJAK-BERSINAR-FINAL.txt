JEJAK BERSINAR — INTEGRASI PENA (PAKET FINAL)

Isi paket:
- Repository PENA dari snapshot sumber yang tersedia.
- jejak-bersinar.html: dashboard publik terhubung ke Worker produksi.
- jejak-bersinar-admin.html: ruang admin untuk menjalankan crawling, memeriksa temuan, dan menerbitkan kegiatan.
- index.html: menu langsung Jejak Bersinar dan kartu akses pada bagian JEJAK.

Worker/API yang digunakan:
https://jejak-bersinar-api.b177tri.workers.dev

Alur data yang disediakan:
1. Admin membuka jejak-bersinar-admin.html dan memasukkan ADMIN_API_KEY.
2. Admin menjalankan crawling (POST /api/crawler/run) atau menunggu jadwal Worker.
3. Temuan tampil dalam antrean (GET /api/discoveries?status=pending).
4. Admin menerima publikasi (POST /api/discoveries/{id}/review, status=accepted).
5. Admin mengisi tanggal kegiatan, jenis, lokasi, uraian dan jumlah peserta hanya jika didukung sumber.
6. Setelah konfirmasi pemeriksaan, halaman mengirim POST /api/activities dengan verification_status=verified.
7. Kegiatan terverifikasi tampil pada dashboard publik melalui GET /api/activities dan /api/stats.

PENTING:
- Status accepted pada publikasi hanya menyimpan publikasi sumber; tidak otomatis membuat kegiatan.
- Penerbitan kegiatan dilakukan terpisah oleh admin setelah pemeriksaan manusia.
- Data yang tidak tersedia pada sumber jangan dikarang. Tanggal publikasi tidak otomatis dianggap tanggal kegiatan.
- Endpoint POST /api/activities mendukung data organisasi melalui organization_id, tetapi paket ini tidak mengarang organisasi baru. Karena itu kolom penyelenggara pada dashboard dapat tetap "Belum teridentifikasi" sampai organisasi ditautkan melalui alur data yang sesuai.
- Dashboard hanya menampilkan verification_status=verified.
- API key tidak disimpan dalam file HTML, tidak ditulis ke repository, dan hanya disimpan dalam memori JavaScript halaman admin selama halaman/tab aktif.
- Tidak ada perubahan Worker atau migrasi D1 dalam paket ini. API Worker yang sudah berjalan tetap dipakai.

Unggah:
Unggah isi folder pena-mytije-main ke root repository 3tije/pena-mytije dan commit. Jangan unggah folder pembungkus pena-mytije-main sebagai subfolder.
