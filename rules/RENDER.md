# Capture dan ekspor UHD

[Kontrak paket](../AGENTS.md) · [Prosedur capture](../WORKFLOW.md#prosedur-penangkapan-offline) · [Perintah FFmpeg](../WORKFLOW.md#5-ekspor) · [Pengujian](QA.md)

Terapkan saat produksi diminta. Perintah di workflow adalah contoh untuk input dan profil warna tertentu. Catat konfigurasi aktual sebelum memproses satu paket.

## Sebelum capture

- Kunci versi Node, browser, GSAP, encoder, GPU atau renderer perangkat lunak, konfigurasi setiap cue, seed, hash sumber dan revisi proyek. Muat aset lokal. Pisahkan folder kerja per paket, revisi, dan cue.
- Periksa ketersediaan encoder dan filter setiap mesin. Pastikan profil yang dipilih mampu menangani 3840×2160 pada 30 fps. Jika gagal, gunakan build yang sesuai atau encoder lain yang sudah diuji. Pertahankan 4K dan kualitas target.
- Cek batas tekstur, ukuran framebuffer, ruang penyimpanan dan memori. Satu frame UHD RGBA8 sekitar 33,18 MB. Dahulukan uji frame paling kompleks. Untuk Countdown panjang, alirkan frame berurutan dengan backpressure atau gunakan urutan PNG yang bisa dilanjutkan.
- Kunci ukuran area gambar serta backing buffer pada 3840×2160 dan skala perangkat 1. Pisahkan panel HTML, lirik simulasi, garis bantu, indikator fps, dan kontrol dari kanvas distribusi. Angka hanya hadir dalam komposit Countdown.

## Capture yang bisa dipulihkan

1. Tunggu decoding gambar, font, shader, dan upload tekstur selesai. Gagalkan pekerjaan bila font pengganti muncul, WebGL kehilangan konteks, layer hilang, atau ukuran berubah.
2. Periksa delapan fase merata serta batas loop. Bandingkan frame yang sama dari urutan maju dan acak. Uji dua ekstrem pencahayaan sebelum memproses seluruh paket.
3. Gambar berdasarkan indeks dan tunggu pembacaan piksel selesai. Untuk WebGL, periksa orientasi Y. Jangan merekam layar real-time, mengandalkan FPS monitor, atau membiarkan penulis file tertinggal tanpa batas.
4. Validasi indeks, dimensi, nama, dan jumlah frame sumber sebelum encode. Untuk pipe, hitung frame yang benar-benar diterima dan periksa exit code kedua proses. Jangan menyamarkan sumber kurang dengan duplikasi frame.
5. Tulis hasil ke lokasi sementara. Jika terputus, lanjutkan dari frame valid hanya saat hash konfigurasi dan aset sama. Encode ulang dari awal untuk pipe yang terputus. Pertahankan versi baik sebelumnya sampai hasil baru lulus.

## Warna dan kompresi

- Lakukan [uji transfer A/B](LIGHTING.md#kalibrasi-ab-sebelum-produksi-massal) pada pemutar sasaran sebelum mengunci profil. Simpan kandidat di folder berbeda.
- Nyatakan ruang warna sumber. Kompositkan cahaya dalam ruang linear bila sesuai, gunakan presisi yang memadai untuk gradasi, kemudian terapkan transfer output sekali. Kandidat A di workflow mengasumsikan input sRGB opak full range. Kandidat B hanya untuk pembandingan kompatibilitas yang terdokumentasi. Konversi nilai dan tulis tag yang sesuai.
- Untuk distribusi awal, periksa MP4 H.264, 3840×2160, 30/1 CFR, SAR 1:1, progresif, yuv420p, primaries/transfer/matrix BT.709, rentang tv, tanpa audio. Pastikan frame pertama bisa didekode mandiri. Buat setiap MP4 dari sumber bersih.
- Bandingkan dua setelan encode pada gradasi gelap, hujan atau detail terpadat, serta angka timer. Periksa puncak bitrate dan playback di mesin sasaran. Kurangi gangguan tekstur sebelum menambah bitrate tanpa batas. Jangan mengorbankan resolusi.
- Simpan perintah aktual, log, ukuran, metadata, checksum dan catatan perbedaan warna. Hanya tandai file selesai setelah decode penuh dan pemeriksaan [QA](QA.md).
