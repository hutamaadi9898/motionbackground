# Pencahayaan dan keputusan warna

[Ekspor](RENDER.md) · [Pengujian panggung](STAGE-SIMULATION.md) · [Laporan QA](../templates/QA-REPORT.md)

## Cahaya di dalam adegan

Tetapkan sumber utama, benda yang menutupinya dan permukaan penerima. Hubungkan pancaran, pantulan serta bayangan pada parameter yang sama. Letakkan aksen di luar masker huruf dan kepala pemain. Uji bloom dalam keadaan mati dan menyala. Jika batas objek hilang, bayangan terangkat merata atau sorot menyapu lirik, kurangi radius atau energi halo di sumber.

## Kalibrasi A/B sebelum produksi massal

Gunakan dua salinan sumber sRGB opak yang identik, termasuk petak `#0B1627`, `#164149`, hitam, putih, tangga abu-abu, gradasi gelap, dan potongan Verse–Chorus. Pertahankan encoder, bitrate, layar, pemutar dan cahaya ruang yang sama. Gunakan [parameter zscale](https://ffmpeg.org/ffmpeg-filters.html#zscale) dalam [contoh ekspor](../WORKFLOW.md#contoh-perintah-untuk-tahap-produksi).

| Kandidat | Transfer masuk → keluar | Tujuan |
|---|---|---|
| A | `iec61966-2-1` → `bt709` | Acuan konversi transfer dari sRGB ke BT.709 |
| B | `bt709` → `bt709` | Uji kompatibilitas dengan mempertahankan kurva nilai kode saat mengubah matriks dan rentang |

B sengaja memperlakukan nilai sRGB seolah sudah dikodekan BT.709. Ini eksperimen untuk jalur pemutar tertentu. Jangan menganggap keduanya setara atau memilih B otomatis. Untuk sumber yang sudah BT.709, deklarasikan kondisi sumber sesungguhnya dan hindari konversi ganda.

1. Periksa metadata, tangga gelap dan pergeseran warna pada hasil decode. Gunakan transformasi tampilan yang sama untuk keduanya. Jangan membalik masing-masing transformasi secara terpisah lalu menyimpulkan tampilan sama.
2. Periksa keluaran nyata di pemutar sasaran. Bandingkan petak dengan acuan di tampilan yang sama. Catat langkah abu-abu yang menyatu, perubahan warna, clipping, banding dan kontras lirik. Gunakan pengukuran bila tersedia, tandai observasi visual secara jelas.
3. Pilih A jika hasil setara. Jika B mengatasi masalah nyata, verifikasi setelan full/limited pemutar dahulu, uji pada perangkat lain dan dokumentasikan kompromi. Kunci satu profil untuk ketujuh video dan uji ulang jika jalur berubah. Pisahkan eksperimen bitrate dari eksperimen transfer.

## Pergantian energi

Hitung luminans relatif rata-rata seluruh frame dan zona lirik pada hasil decode dalam ruang linear yang sama. Untuk potong langsung, catat selisih bertanda antara frame masuk dan keluar serta nilai absolutnya. Untuk dissolve, catat perubahan absolut terbesar antarframe selama transisi. Bandingkan dengan variasi normal sekitar satu detik di kedua sisi. Periksa titik yang menonjol secara visual, termasuk Verse ↔ Chorus. Kurangi luas atau intensitas sorot bila layar terasa berkedip. Ukuran rata-rata dapat menyembunyikan kilatan lokal, jadi tinjau juga area sorot tersendiri.
