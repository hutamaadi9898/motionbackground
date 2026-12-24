# Panduan agen untuk motion background gereja

Berlaku untuk seluruh repositori. Tujuannya membantu jemaat membaca lirik dan memungkinkan operator mengikuti pemimpin ibadah secara spontan. Pilih visual yang tetap nyaman saat satu bagian lagu diulang berkali-kali.

## Mulai di sini

1. Baca instruksi pengguna terbaru, cek perubahan lokal dan cari brief paket yang sedang dikerjakan. Pertahankan pekerjaan pengguna. Catat asumsi yang belum diuji.
2. Identifikasi lingkup permintaan. Untuk riset, dokumentasi, atau perencanaan, kerjakan teks dan pemeriksaan statis saja. Selama instruksi “jangan render” masih berlaku, jangan memanggil imagegen, membuat preview, menangkap frame, atau menjalankan encode. Jika pengguna kemudian meminta produksi, kerjakan tahap yang diminta tanpa meminta izin berulang.
3. Gunakan aturan di bawah sesuai pekerjaan. [WORKFLOW.md](WORKFLOW.md) memuat referensi, resep teknis, dan contoh *Sesudah Hujan*. Tema, prompt, warna, durasi, dan harga contoh dapat berubah per paket. Jangan membawa identitas serambi ke setiap koleksi baru.
4. Gunakan Bahasa Indonesia untuk dokumen kerja dan panduan operator kecuali diminta lain. Pertahankan nama bagian lagu dalam bahasa Inggris untuk konsistensi file.

## Kontrak produk

**Tepat tujuh video 4K UHD 3840×2160 per paket.** Keenam bagian lagu wajib seamless loop, termasuk Ending. Hanya Countdown diputar sekali. Semua video tanpa audio, logo, watermark, dan lirik permanen. Hanya Countdown memuat angka.

| ID | Bagian | Mode | Durasi awal | Frame pada 30 fps |
|---|---|---|---|---|
| 00 | Countdown | Once | 05:00 | 9000 |
| 01 | Intro | Loop | 00:24 | 720 |
| 02 | Verse | Loop | 00:24 | 720 |
| 03 | Chorus | Loop | 00:24 | 720 |
| 04 | Interlude | Loop | 00:24 | 720 |
| 05 | Bridge | Loop | 00:24 | 720 |
| 06 | Ending | Loop | 00:24 | 720 |

**Ending harus bisa bertahan selama doa dan kembali ke Chorus.** Jangan tanam fade ke hitam, tahan frame akhir, atau animasi keluar di file. Operator mengatur penutupan pada pemutar.

Profil awal distribusi memakai MP4 H.264, 30 fps konstan, progresif, SAR 1:1, yuv420p, BT.709 limited. Total satu putaran semua video 444 detik atau 13.320 frame. Jika brief mengubah durasi atau fps, hitung ulang jumlah frame, timer, ukuran, pengujian, label dan panduan. Dokumentasikan keputusan tanpa mengubah paket lain.

### Profil alternatif Ending

Pertahankan 24 detik sebagai profil awal. [Eksperimen 48 detik](rules/MOTION.md#uji-ending-24-dan-48-detik) hanya mengganti 06 jika manfaatnya terbukti. Kandidat panjang memiliki 1.440 frame, total paket 468 detik atau 14.040 frame. Pilih tepat satu Ending dan simpan kandidat lain secara privat.

## Aturan berdasarkan pekerjaan

| Tugas | Baca terlebih dahulu | Bukti yang harus dihasilkan |
|---|---|---|
| Konsep dan kebutuhan gereja | [Arah seni](rules/ART-DIRECTION.md) | [Brief paket](templates/PACK-BRIEF.md) dengan tujuh fungsi dan batas lirik |
| Ilustrasi, material, dan aset AI | [Aset](rules/ASSETS.md) | Daftar layer, sumber, izin, dan hasil pemeriksaan aset |
| HTML, GSAP, Canvas, WebGL | [Gerak](rules/MOTION.md) | Konfigurasi fase, seed, sambungan dan perpindahan |
| Capture dan FFmpeg | [Ekspor](rules/RENDER.md) | Konfigurasi build, file bernomor, metadata dan hash |
| Review dan perbaikan | [Pengujian](rules/QA.md) | [Laporan QA](templates/QA-REPORT.md) dengan bukti per video |
| Paket dan Mayar | [Distribusi](rules/DELIVERY.md) | Arsip terverifikasi, panduan operator dan draf toko |

### Panduan peninjauan

Mulai dari [standar mutu](rules/PREMIUM-STANDARDS.md). Isi [panduan gaya](templates/STYLE-BIBLE.md) berdasarkan [uji identitas](rules/ANTI-GENERIC.md). Gunakan [koreografi](rules/MOTION-DESIGN.md), [pencahayaan](rules/LIGHTING.md) dan [simulasi panggung](rules/STAGE-SIMULATION.md) untuk membandingkan rancangan. Lampirkan [lembar penilaian](templates/QUALITY-SCORECARD.md) ke laporan QA.

## Urutan keputusan

- **Konsep** — Rumuskan satu gagasan visual yang khas. Tentukan pusat perhatian, ruang lirik, gerak pembeda, serta tiga hal yang sengaja ditiadakan.
- **Produksi** — Setelah masuk lingkup produksi, uji profil warna A/B di pemutar sasaran dan bandingkan Verse dengan Chorus sebelum produksi massal. Perbaiki masalah keterbacaan dan perpindahan sebelum memperbanyak pekerjaan. Uji Ending sejak awal bila struktur loop bersama berubah.
- **Revisi** — Ulangi pengujian untuk setiap video dan transisi yang terpengaruh. Perubahan jam, shader bersama, manajemen warna atau encoder memerlukan pemeriksaan ulang seluruh keluaran terkait.
- **Serah terima** — Laporkan file yang berubah, hasil pemeriksaan, asumsi dan bagian yang belum diuji. Bedakan tes wajib, tes yang menjadi syarat klaim tertentu, dan eksperimen opsional sesuai [aturan rilis](rules/QA.md#5-keputusan-akhir). Pisahkan status rancangan, sudah dibuat, lolos QA, dan diterbitkan. Jangan menyebut kompatibilitas atau kualitas panggung tanpa bukti.

## Menjaga repositori

Repositori ini publik. Masukkan hanya materi yang ditujukan untuk publik. Simpan aset asli, build, arsip jualan, lisensi privat, kredensial, data gereja dan laporan berisi identitas di luar repositori. Gunakan staging berdasarkan nama file dan tinjau diff sebelum push. Jangan menerbitkan produk atau mengirim berkas kepada pihak lain tanpa instruksi yang mencakup tindakan itu.

Saat mengubah kontrak, sinkronkan tabel ini, [workflow](WORKFLOW.md), file aturan, template, kode dan contoh nama file terkait. Periksa semua tautan relatif, hitung ulang tabel, dan pastikan tidak ada panduan lama yang bertentangan. Untuk perubahan Markdown, validasi tanpa menjalankan blok produksi.
