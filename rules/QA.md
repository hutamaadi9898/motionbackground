# Pemeriksaan mutu sebelum distribusi

[Kontrak paket](../AGENTS.md) · [Perintah pemeriksaan](../WORKFLOW.md#6-pengujian) · [Laporan QA](../templates/QA-REPORT.md)

Gunakan file distribusi yang sudah dikompresi. Periksa sumber untuk mencari sebab kegagalan. Catat hasil sebagai **Lulus**, **Gagal**, atau **Belum diuji**. Gunakan **Tidak berlaku** hanya untuk tes yang memang tidak relevan, misalnya sambungan loop untuk Countdown. Sertakan nama file, hash, frame, metode, dan bukti. Jangan menyatakan sebuah pemeriksaan lulus hanya karena perintahnya tertulis.

## 1. Integritas ketujuh file

- Cocokkan satu file per ID dan mode terhadap tabel di AGENTS.md. Periksa semua stream, codec, resolusi, SAR, fps, timebase, format piksel, progresif, metadata warna, durasi dan jumlah frame hasil decode. Tolak audio, watermark, kontrol, teks uji atau bar kosong.
- Decode seluruh file tanpa error. Bandingkan timestamp presentasi terhadap urutan `i / fps` relatif ke frame pertama, toleransi satu tick timebase. Periksa frame yang hilang, berulang tanpa alasan, macet, atau muncul hitam sesaat. Rata-rata 30 fps saja belum membuktikan cadence.
- Pada profil awal, harapkan 9000 frame untuk 00 dan 720 frame untuk masing-masing 01–06. Total profil awal 13.320 frame. Jika uji Ending memilih 48 detik, hanya target 06 berubah menjadi 1440 frame dan total 14.040 frame.

## 2. Sambungan enam loop

1. Uji kesamaan keadaan sumber pada frame virtual N dan 0, termasuk arah dan kecepatan. Bandingkan urutan acak 350 → 1 → 350 dalam lingkungan sama. Selidiki perbedaan hasil sebelum melanjutkan.
2. Hitung rata-rata selisih absolut luminans D untuk tiap pasangan berurutan termasuk N−1→0, di seluruh layar dan area gerak kecil. Lakukan terpisah untuk sumber lossless dan hasil decode. Bila memakai pipe, simpan metrik sumber saat capture dan simpan sampel sekitar batas. Di sumber, bandingkan sambungan dengan persentil ke-95 pasangan internal.
3. Untuk MP4, gunakan [data frame ffprobe](../WORKFLOW.md#pemeriksaan-file-dan-loop) dalam urutan presentasi. Periksa apakah frame 0 adalah keyframe dan dapat didekode mandiri. Untuk setiap indeks internal j dengan `key_frame=1`, kelompokkan D(j−1,j) sebagai pembanding sambungan. Gunakan indeks aktual. Contoh 59→60 hanya berlaku jika frame 60 benar-benar keyframe. Simpan jumlah sampel, median, P95 dan D sambungan. Periksa apakah muncul denyut tekstur pada tiap keyframe. Bandingkan juga pasangan biasa untuk membedakan pola kompresi dari masalah sumber.
4. Tandai D sambungan di atas 1,5 × P95 kelompok pembanding untuk ditinjau. Jika tidak ada keyframe internal, sampel sedikit atau P95 mendekati nol, laporkan keterbatasan dan periksa sumber serta sambungan secara manual. Jangan meloloskan atau menolak file otomatis dari rasio ini.
5. Periksa 12 frame di tiap sisi sambungan satu per satu. Cari jejak hilang, jeda, pergeseran mendadak, kedipan, atau pembalikan aliran. Nilai rendah pada sambungan bisa menandakan duplikasi frame. Tolak artefak yang terlihat meski metrik lolos.
6. Putar setiap MP4 minimal tiga siklus tanpa transisi otomatis di batas loop. Uji di pemutar kedua bila muncul jeda. Khusus Ending, lakukan sesi tambahan untuk [uji keluar detik 127](MOTION.md#ending-harus-bisa-diperpanjang) agar pengujian mencakup perpindahan di tengah siklus.

## 3. Teks, timer dan kenyamanan

- Coba teks buatan sendiri dua baris, empat baris, dan bilingual pada zona yang dinyatakan dalam brief. Uji ukuran 128 dan 168 px pada UHD bila belum ada ukuran operator. Ukur batas huruf dan pemenggalan baris. Simulasi harus berada di luar file jualan.
- Untuk lirik putih penuh, targetkan rasio kontras internal minimal 4,5:1 terhadap piksel latar paling terang di bawah huruf pada setiap frame. Konversikan hasil decode ke sRGB dengan benar sebelum menghitung luminans relatif sesuai [metode workflow](../WORKFLOW.md#uji-lirik-dan-panggung). Laporkan nilai terburuk, lokasi, dan frame. Periksa peta area lain dalam zona teks untuk pergantian lirik.
- Untuk jam, cek kontras digit solid terhadap latar sebelum angka digambar lalu tinjau tepi angka setelah kompresi. Validasi semua indeks timer, format MM:SS, lebar digit tetap, 300 interval satu detik, perubahan menit, serta perpindahan ke Intro. Tonton lima menit penuh pada pemutar sasaran. Verifikasi fase 717–719 → 0–2 sesuai [aturan Countdown](MOTION.md#countdown-dan-masuk-ke-intro).
- Periksa banding, halo, macroblocking, clipping, moiré, sorot bergerak di belakang huruf, kilatan, garis tipis merayap, strobe dan gerak kamera yang mengganggu. Hentikan pengujian penonton jika ada kilatan bermasalah. Perbaiki penyebab dan uji ulang. Target kontras adalah panduan desain internal, bukan sertifikasi keselamatan.
- Catat hasil [A/B warna](LIGHTING.md), lonjakan luminans saat cut dan dissolve, dua [simulasi kontras ruang](STAGE-SIMULATION.md) serta pengujian tanpa warna dan efek. Bandingkan Verse dan Chorus pada crop 4:3 dengan 30% bawah tertutup, lalu periksa ciri kelima video lainnya.

## 4. Pergantian dan ruang ibadah

| Jalur | Pemeriksaan |
|---|---|
| 00 → 01 | Intro siap, jam hilang tepat saat waktu habis, tidak ada frame kosong |
| 01 → 02, 02 ↔ 03 | Lirik tetap dominan saat energi berubah |
| 03 → 04 → 05 → 03 | Arah dan lebar gerak bisa dibedakan tanpa lompatan kamera |
| 03 → 06, 05 → 06 | Ending langsung terasa tenang dan bisa ditahan |
| 06 → 06, 06 → 02, 06 → 03 | Sambungan tidak terlihat dan operator dapat kembali ke lagu kapan saja |

Uji potong langsung dan dissolve antarbagian lagu pada detik 7, 19 dan satu waktu acak. Catat waktu aktual agar kegagalan bisa diulang. Coba satu sesi 30 menit di perangkat sasaran dari penyimpanan lokal. Catat software, versi, GPU, dropped frames, resolusi keluaran, pencahayaan, dan pengamatan dari baris belakang. Uji LED melalui kamera jika menawarkan penggunaan siaran. Jika perangkat atau lokasi belum tersedia, catat keterbatasan dan batasi klaim.

## 5. Keputusan akhir

| Jenis | Bukti yang diperlukan | Dampak |
|---|---|---|
| Wajib | Integritas tujuh file, enam sambungan, timer dan perpindahan, warna terpilih, keterbacaan, kenyamanan, simulasi panggung, sesi pemutar utama, operator, izin, ZIP dan pengiriman | Status gagal atau belum diuji menahan rilis |
| Syarat klaim | Kondisi ruang nyata, layar 4:3 atau ultrawide, perangkat tambahan, LED, kamera, livestream dan software yang disebut | Tahan klaim hingga lulus. Jika dijanjikan dalam brief, perlakukan sebagai wajib |
| Eksperimen | Ending 48 detik atau pembandingan kreatif tambahan | Tidak menghalangi profil awal. Jika dipilih, kandidat melewati seluruh tes wajib terkait |

Gunakan [laporan QA](../templates/QA-REPORT.md) sebagai daftar tes. Setiap baris wajib harus lulus. Untuk hasil simulasi, wajib catat kedua skenario dan selesaikan masalah pada kondisi sasaran. Kegagalan pada skenario tambahan membatasi cakupan klaim. Untuk lokasi dengan akses terbatas, jangan mencatat tes fisik sebagai lulus atas dasar simulasi.

Minta setidaknya satu operator menemukan Verse, masuk Chorus, memperpanjang Ending lalu kembali ke Chorus tanpa petunjuk lisan. Catat waktu serta kesulitan. Pisahkan hasil operator, sesi playback, dropped frames dan pengamatan baris belakang. Catat gangguan berulang atau frame terlewat pada perangkat utama sebagai temuan yang perlu diperbaiki dan diuji ulang.

Lampirkan [penilaian visual](../templates/QUALITY-SCORECARD.md). Tinjau bukti per kriteria. Setelah perbaikan, perbarui hash dan ulangi tes terdampak. Tandai pemeriksaan khusus yang tidak dijanjikan sebagai “Tidak berlaku” dengan alasan. Pisahkan kesiapan teknis dari keputusan menerbitkan toko.
