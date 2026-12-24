# Pemeriksaan mutu sebelum distribusi

[Kontrak paket](../AGENTS.md) · [Perintah pemeriksaan](../WORKFLOW.md#6-pengujian) · [Laporan QA](../templates/QA-REPORT.md)

Gunakan file distribusi yang sudah dikompresi. Periksa sumber untuk mencari sebab kegagalan. Catat hasil sebagai **Lulus**, **Gagal**, atau **Belum diuji**. Gunakan **Tidak berlaku** hanya untuk tes yang memang tidak relevan, misalnya sambungan loop untuk Countdown. Sertakan nama file, hash, frame, metode, dan bukti. Jangan menyatakan sebuah pemeriksaan lulus hanya karena perintahnya tertulis.

## 1. Integritas ketujuh file

- Cocokkan satu file per ID dan mode terhadap tabel di AGENTS.md. Periksa semua stream, codec, resolusi, SAR, fps, timebase, format piksel, progresif, metadata warna, durasi dan jumlah frame hasil decode. Tolak audio, watermark, kontrol, teks uji atau bar kosong.
- Decode seluruh file tanpa error. Bandingkan timestamp presentasi terhadap urutan `i / fps` relatif ke frame pertama, toleransi satu tick timebase. Periksa frame yang hilang, berulang tanpa alasan, macet, atau muncul hitam sesaat. Rata-rata 30 fps saja belum membuktikan cadence.
- Pada profil awal, harapkan 9000 frame untuk 00 dan 720 frame untuk masing-masing 01–06. Tujuh file harus berjumlah 13.320 frame.

## 2. Sambungan enam loop

1. Uji kesamaan keadaan sumber pada frame virtual N dan 0, termasuk arah dan kecepatan. Bandingkan urutan acak 350 → 1 → 350 dalam lingkungan sama. Selidiki perbedaan hasil sebelum melanjutkan.
2. Pada MP4, hitung rata-rata selisih absolut luminans untuk tiap pasangan berturutan. Hitung juga 719→0. Tandai sambungan di atas 1,5 kali persentil ke-95 pasangan normal. Jika nilai normal mendekati nol, tinjau secara visual. Periksa juga wilayah gerak kecil agar masalah tidak hilang dalam rata-rata layar.
3. Periksa 12 frame di tiap sisi sambungan satu per satu. Cari jejak hilang, jeda, pergeseran mendadak, kedipan, atau pembalikan aliran. Nilai rendah pada sambungan bisa menandakan duplikasi frame. Tolak artefak yang terlihat meski metrik lolos.
4. Putar setiap MP4 tiga siklus minimal tanpa transisi otomatis di batas loop. Uji di pemutar kedua bila muncul jeda. Khusus Ending, lanjutkan hingga dua menit, lalu lakukan pengujian masuk dan keluar di [aturan gerak](MOTION.md#ending-harus-bisa-diperpanjang).

## 3. Teks, timer dan kenyamanan

- Coba teks buatan sendiri dua baris, empat baris, dan bilingual pada zona yang dinyatakan dalam brief. Uji ukuran 128 dan 168 px pada UHD bila belum ada ukuran operator. Ukur batas huruf dan pemenggalan baris. Simulasi harus berada di luar file jualan.
- Untuk lirik putih penuh, targetkan rasio kontras internal minimal 4,5:1 terhadap piksel latar paling terang di bawah huruf pada setiap frame. Konversikan hasil decode ke sRGB dengan benar sebelum menghitung luminans relatif sesuai [metode workflow](../WORKFLOW.md#uji-lirik-dan-panggung). Laporkan nilai terburuk, lokasi, dan frame. Periksa peta area lain dalam zona teks untuk pergantian lirik.
- Untuk jam, cek kontras digit solid terhadap latar sebelum angka digambar lalu tinjau tepi angka setelah kompresi. Validasi semua indeks timer, format MM:SS, lebar digit tetap, 300 interval satu detik, perubahan menit, serta perpindahan ke Intro. Tonton lima menit penuh pada pemutar sasaran.
- Periksa banding, halo, macroblocking, clipping, moiré, sorot bergerak di belakang huruf, kilatan, garis tipis merayap, strobe dan gerak kamera yang mengganggu. Hentikan pengujian penonton jika ada kilatan bermasalah. Perbaiki penyebab dan uji ulang. Target kontras adalah panduan desain internal, bukan sertifikasi keselamatan.

## 4. Pergantian dan ruang ibadah

| Jalur | Pemeriksaan |
|---|---|
| 00 → 01 | Intro siap, jam hilang tepat saat waktu habis, tidak ada frame kosong |
| 01 → 02, 02 ↔ 03 | Lirik tetap dominan saat energi berubah |
| 03 → 04 → 05 → 03 | Arah dan lebar gerak bisa dibedakan tanpa lompatan kamera |
| 03 → 06, 05 → 06 | Ending langsung terasa tenang dan bisa ditahan |
| 06 → 06, 06 → 02, 06 → 03 | Sambungan tidak terlihat dan operator dapat kembali ke lagu kapan saja |

Uji potong langsung dan dissolve antarbagian lagu dari fase berbeda. Coba satu sesi 30 menit di perangkat sasaran dari penyimpanan lokal. Catat software, versi, GPU, dropped frames, resolusi keluaran, pencahayaan, dan pengamatan dari baris belakang. Uji LED melalui kamera jika menawarkan penggunaan siaran. Jika perangkat atau lokasi belum tersedia, catat keterbatasan dan batasi klaim.

## 5. Keputusan akhir

Minta operator menemukan Verse, masuk Chorus, memperpanjang Ending lalu kembali ke Chorus tanpa petunjuk lisan. Catat kesulitan. Perbaiki navigasi file jika operator salah mengenali mode. Tahan rilis untuk kegagalan teknis, visual, hak pakai, pengiriman, atau pemeriksaan wajib yang belum dilakukan. Jangan menutup cacat kritis dengan nilai rata-rata. Sesudah perbaikan, perbarui hash dan ulangi tes yang terdampak.
