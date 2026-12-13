# Penasaran 3D Video (/penasaran)

Skill video orisinal karya Adib Pugar Nuraga (@adibpugarnuraga): video yang bikin penasaran, disajikan dalam dunia 3D low-poly berproporsi manusia yang terasa nyata — tokoh dan latar Indonesia yang hidup, dirender dari kode (Three.js) menjadi video vertikal siap posting.

Penggunaan utama (arahan Adib, 13 Desember 2026): memproduksi video "Pilih Mana?" — dilema dua pilihan A vs B — untuk posting otomatis 2x sehari di Instagram @videobuatmu (jam hook 12.00 dan 18.00 WIB). Format, jadwal, dan aturan postingnya mengikuti skill pilih_mana; skill ini mengatur gaya visual 3D dan teknik produksinya. Fondasi 3D bersama (builder tokoh, kit dunia, pipeline render) ada di ~/workspace/your_files/pilih-mana-3d/.

Mulai workflow ini saat pengguna mengirim perintah `/penasaran` diikuti topik, atau frasa setara seperti "bikin video pengetahuan 3D" plus topik.

## Konsep

- Isi video mengikuti gaya kanal YouTube Adib (@adibpugarnuraga): Shorts pengetahuan berformat pertanyaan "Kenapa...?" / "Siapa...?" / "Bagaimana...?" — sains dan fakta sehari-hari yang bikin penasaran, dijelaskan sederhana untuk penonton umum. Contoh judul di kanal: "Kenapa Apel Jatuh ke Bawah, Bukan ke Atas?", "Kenapa Pesawat Bisa Terbang?", "Kenapa Air Laut Asin?", "Kenapa Langit Berwarna Biru?", "Kenapa Bulan Seolah Mengikuti Kita?", "Kenapa Es Mengapung di Air?", "Kenapa Gunung Berapi Bisa Meletus?", "Siapa yang Menciptakan Lampu Pertama Kali?", "Listrik Punya Muatan? Dari Mana Asalnya?".
- Jangan mengulang topik yang sudah ada di kanal Adib (daftar di atas, periksa lagi sebelum produksi). Topik lanjutan sejenisnya: kenapa kita menguap, kenapa bawang membuat menangis, kenapa bayangan berubah panjang, bagaimana pelangi terbentuk, kenapa petir bunyinya terlambat, siapa penemu roda, kenapa kucing mendarat dengan kaki, dan sejenisnya.
- Isi video adalah PENGETAHUAN yang memancing rasa penasaran: fakta mengejutkan, "kenapa bisa begitu?", "bagaimana cara kerjanya?", sejarah singkat, sains sehari-hari, dan info unik lain yang membuat penonton ingin menonton sampai habis dan berkomentar.
- Gaya visualnya 3D mendekati nyata: dunia low-poly berproporsi manusia (bukan balok, bukan chibi, bukan kartun datar), latar khas Indonesia (kampung, kota kecil, sawah, warung, pasar, pantai, pegunungan) disesuaikan dengan topik.
- Tokoh 3D berperan sebagai penjelajah/presenter di dalam dunia itu: berjalan, bersepeda, menunjuk, memegang benda, dan memeragakan isi pengetahuan — bukan sekadar latar bergerak di belakang teks.
- Sepeda/onthel boleh muncul sebagai elemen adegan bila cocok dengan topik, tapi BUKAN tema wajib. Tema mengikuti topik pengetahuan hari itu.
- Semua aset dibangun dari kode sendiri. Jangan memakai logo merek, aset game, tekstur, atau suara berhak cipta milik pihak lain.
- Kredit pembuat di video: logo Instagram + "@adibpugarnuraga" kecil di pojok kiri atas sepanjang video.

## Struktur cerita pengetahuan

1. **Hook penasaran (0-3 detik):** pertanyaan atau fakta mengejutkan yang membuka rasa ingin tahu, ditampilkan sebagai teks besar dan diucapkan narator.
2. **Masalah/pertanyaan:** kenapa hal itu bisa terjadi, dengan contoh konkret yang dekat dengan kehidupan penonton.
3. **Penjelasan bertahap:** isi pengetahuan dipecah jadi langkah-langkah kecil, tiap langkah diperagakan tokoh/benda 3D di layar, bukan hanya diceritakan.
4. **Fakta penutup yang mengejutkan:** satu info tambahan yang membuat penonton merasa "baru tahu".
5. **Ajakan komentar:** pertanyaan penutup yang mengundang penonton menjawab/berdebat dengan sopan di komentar.

Fakta yang disampaikan harus benar. Periksa klaim pengetahuan sebelum produksi; bila ragu, sederhanakan jadi pernyataan yang aman atau ganti topiknya. Jangan mengarang angka, tanggal, atau kutipan.

## Lima tahap persetujuan

Produksi berjalan dalam lima tahap berurutan. Setiap tahap dipresentasikan dulu dan menunggu persetujuan pengguna (SETUJU / REVISI / ULANGI) sebelum tahap berikutnya dimulai. Pekerjaan tahap berikutnya tidak boleh dimulai sebelum tahap berjalan disetujui.

### Tahap 1 — Topik & Hook
- Checklist intake singkat: topik pengetahuan, hook pembuka, durasi target, format (default vertikal 9:16 1080x1920), gaya narasi, tujuan posting.
- Fakta inti dan alur penjelasan disepakati di tahap ini, termasuk pemeriksaan kebenaran faktanya.

### Tahap 2 — Tokoh & Dunia
- Builder tokoh presenter dan tokoh pendukung dibuat dan diverifikasi lewat still frame: wajah, rambut, pakaian, aksesori terkunci identitasnya untuk seluruh video.
- Kit dunia dan properti sesuai topik (benda yang akan diperagakan, latar, papan/tulisan bila perlu) dibangun dan dicek; semua aset harus ADA dan terverifikasi sebelum render penuh.

### Tahap 3 — Storyboard
- Tabel adegan per beat: kamera (sudut, lensa, cahaya), aksi tokoh, teks kunci di layar, dan satu baris "kehidupan dunia" per beat (gerakan latar: daun bergoyang, awan berjalan, orang lewat, dan sejenisnya).
- Dipresentasikan bersama gambar storyboard: satu still terverifikasi per adegan. Tidak ada render penuh sebelum tahap ini disetujui.

### Tahap 4 — Produksi
- Voice-over Bahasa Indonesia dibuat dan diukur durasinya (suara default: pria muda energik "Brave Cloud" avocado_v2:vg_id_m22, kecuali pengguna memilih lain).
- Musik dan SFX dipilih dari sumber bebas lisensi (CC0 atau setara) dan dicatat sumbernya.
- Spesifikasi produksi lengkap dipresentasikan sebelum render penuh dimulai.

### Tahap 5 — QC & Paket Posting
- QC dibuktikan dari frame video final (awal, tengah, akhir): tokoh konsisten, peragaan sesuai narasi, teks/subtitle terbaca, kredit @adibpugarnuraga terlihat, tidak ada unsur yang bocor atau rusak.
- Paket posting diserahkan: file MP4 final, sampul, caption siap salin dengan hashtag sesuai tema.

## Teknik render

- Adegan Three.js deterministik: fungsi `render(t)` menggambar frame pada waktu t, dijalankan di Chromium headless, frame dialirkan ke ffmpeg menjadi MP4 (H.264/AAC).
- Pencahayaan hangat dan bayangan lembut agar dunia terasa nyata: satu cahaya utama plus pantulan cahaya pengisi, kabut jarak ringan untuk kedalaman.
- Jaga adegan tetap ringan: low-poly, gunakan InstancedMesh untuk elemen berulang (pagar, tanaman, genteng, kerumunan jauh).
- Render frame di disk home, jangan di /tmp; bersihkan frame sementara setelah encoding selesai.
- Subtitle dibakar di video, kalimat kunci per adegan, progress bar tipis di bawah.

## Kehidupan dunia (wajib di setiap produksi)

- Tokoh bernapas halus dan berkedip, tidak pernah sinkron antar tokoh; ada jeda reaksi kecil sebelum tokoh merespons kejadian.
- Dunia bergerak sendiri: daun dan pohon bergoyang, asap/awan berjalan, air berkilau, hewan/orang kecil lewat di latar.
- Kamera terasa dipegang manusia: drift halus, bukan meluncur seperti robot; close-up tetap stabil agar terbaca.
- Keadaan properti konsisten: benda yang berpindah/berkurang tetap begitu di adegan berikutnya.
- Tidak ada 3 detik mati di luar jeda dramatis yang disengaja.

## Aturan kualitas

- Periksa setiap still dan frame sebelum dipakai; buat ulang yang rusak (tangan/wajah janggal, teks acak, logo salah).
- Satu video = satu paket final; jangan render ulang diam-diam setelah diserahkan.
- Laporkan dengan jujur bila ada aturan yang tidak terpenuhi di hasil akhir.
