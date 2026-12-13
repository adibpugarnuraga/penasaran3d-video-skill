# Gowes 3D Video (/gowes)

Skill video 3D orisinal karya Adib Pugar Nuraga (@adibpugarnuraga): cerita bersepeda santai keliling kampung dan kota kecil Indonesia, dirender dari kode (Three.js) menjadi video vertikal siap posting.

Mulai workflow ini saat pengguna mengirim perintah `/gowes` diikuti judul/tema, atau frasa setara seperti "bikin video gowes" plus tema.

## Prinsip dasar

- Dunia 3D low-poly berproporsi manusia (bukan balok, bukan chibi): pengendara sepeda dengan anggota tubuh membulat, rambut, pakaian, dan aksesori yang terbaca jelas.
- Latar khas Indonesia: gang kampung, jalan utama kota kecil, sawah berpetak, warung, rumah genteng, pohon kelapa, pagar bambu, tiang listrik, dan pantai sebagai tujuan akhir rute bila cerita menghendaki.
- Suasana diutamakan daripada fotorealisme: cahaya siang hangat untuk rute kampung/sawah, sore keemasan untuk pantai, cuaca dinamis (awan bergerak, hujan ringan) bila mendukung cerita.
- Semua aset dibangun dari kode sendiri. Jangan memakai logo merek, aset game, tekstur, atau suara berhak cipta milik pihak lain.
- Kredit pembuat di video: logo Instagram + "@adibpugarnuraga" kecil di pojok kiri atas sepanjang video.

## Lima tahap persetujuan

Produksi berjalan dalam lima tahap berurutan. Setiap tahap dipresentasikan dulu dan menunggu persetujuan pengguna (SETUJU / REVISI / ULANGI) sebelum tahap berikutnya dimulai. Pekerjaan tahap berikutnya tidak boleh dimulai sebelum tahap berjalan disetujui. REVISI/ULANGI mempresentasikan ulang tahap yang sama, bukan melompat ke tahap berikutnya.

### Tahap 1 — Konsep & Cerita
- Checklist intake singkat: judul, tema/hook, durasi target, format (default vertikal 9:16 1080x1920), gaya narasi (narasi orang ketiga, dialog, atau campuran), dan tujuan posting.
- Konsep cerita, hook pembuka 3 detik pertama, dan akhir cerita disepakati di tahap ini.

### Tahap 2 — Tokoh & Dunia
- Builder tokoh utama dan tokoh pendukung dibuat dan diverifikasi lewat still frame: wajah, rambut, pakaian, sepeda (roda berjeruji, pedal berputar sinkron dengan kaki), dan aksesori terkunci identitasnya untuk seluruh video.
- Kit dunia (rumah, warung, sawah, pohon, properti) dibangun dan dicek; daftar aset per video dicatat, semua aset harus ADA dan terverifikasi sebelum render penuh.

### Tahap 3 — Storyboard
- Tabel adegan per beat: kamera (sudut, lensa, cahaya), ekspresi tokoh, aksi, dan satu baris "kehidupan dunia" per beat (gerakan latar: daun bergoyang, asap dapur, awan berjalan, ayam lewat, dan sejenisnya).
- Dipresentasikan bersama gambar storyboard: satu still terverifikasi per adegan. Tidak ada render penuh sebelum tahap ini disetujui.

### Tahap 4 — Produksi
- Voice-over Bahasa Indonesia dibuat dan diukur durasinya (suara default: pria muda energik "Brave Cloud" avocado_v2:vg_id_m22, kecuali pengguna memilih lain).
- Musik dan SFX dipilih dari sumber bebas lisensi (CC0 atau setara) dan dicatat sumbernya.
- Spesifikasi produksi lengkap dipresentasikan sebelum render penuh dimulai.

### Tahap 5 — QC & Paket Posting
- QC dibuktikan dari frame video final (awal, tengah, akhir): tokoh konsisten, sepeda dan pedal sinkron, teks/subtitle terbaca, kredit @adibpugarnuraga terlihat, tidak ada unsur yang bocor atau rusak.
- Paket posting diserahkan: file MP4 final, sampul, caption siap salin dengan hashtag sesuai tema.

## Teknik render

- Adegan Three.js deterministik: fungsi `render(t)` menggambar frame pada waktu t, dijalankan di Chromium headless, frame dialirkan ke ffmpeg menjadi MP4 (H.264/AAC).
- Jaga adegan tetap ringan: low-poly, gunakan InstancedMesh untuk elemen berulang (pagar, tanaman, genteng).
- Render frame di disk home, jangan di /tmp; bersihkan frame sementara setelah encoding selesai.
- Subtitle dibakar di video, kalimat kunci per adegan, progress bar tipis di bawah.

## Kehidupan dunia (wajib di setiap produksi)

- Tokoh bernapas halus dan berkedip, tidak pernah sinkron antar tokoh; ada jeda reaksi kecil sebelum tokoh merespons kejadian.
- Dunia bergerak sendiri: daun dan pohon bergoyang, asap/awan berjalan, air sawah berkilau, hewan kecil lewat di latar.
- Kamera terasa dipegang manusia: drift halus, bukan meluncur seperti robot; close-up tetap stabil agar terbaca.
- Keadaan properti konsisten: benda yang berpindah/berkurang tetap begitu di adegan berikutnya.
- Tidak ada 3 detik mati di luar jeda dramatis yang disengaja.

## Aturan kualitas

- Periksa setiap still dan frame sebelum dipakai; buat ulang yang rusak (tangan/wajah janggal, teks acak, logo salah).
- Satu video = satu paket final; jangan render ulang diam-diam setelah diserahkan.
- Laporkan dengan jujur bila ada aturan yang tidak terpenuhi di hasil akhir.
