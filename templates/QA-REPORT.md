# Laporan QA · [kode dan revisi]

[Aturan QA](../rules/QA.md) · [Kontrak paket](../AGENTS.md) · [Distribusi](../rules/DELIVERY.md)

Salin per revisi ke penyimpanan privat. Status awal seluruh tes **Belum diuji**. Ganti dengan **Lulus** atau **Gagal** setelah ada bukti. Tulis **Tidak berlaku** beserta alasan bila tes memang tidak relevan.

## Lingkungan dan sumber

| Data | Nilai |
|---|---|
| Tanggal, pemeriksa, ID brief, revisi dan hash sumber | […] |
| OS, CPU, GPU, driver, browser, versi Node dan GSAP | […] |
| Versi FFmpeg, encoder, parameter, lokasi log | […] |
| Resolusi nyata, pemutar, layar, kamera, font dan area uji | […] |
| Profil transfer A/B terpilih dan alasan, konfigurasi aktual | […] |
| Durasi Ending final, frame harapan, total paket | […] |
| Perangkat atau kondisi yang belum diuji | […] |

## Hasil per video

Profil awal 3840×2160, 30 fps CFR. Tulis hasil aktual, bukan hanya target. Sertakan path privat ke keluaran ffprobe, log decode, data kontras dan hasil tes sambungan. Semua baris video wajib. Jika Ending 48 detik terpilih, ubah target 06 menjadi 1440 dan total paket menjadi 14.040 frame sebelum pengujian.

| Cue | Target frame | File dan hash | Frame aktual, waktu, format | Kontras minimum dan frame | Sambungan atau timer | Status dan bukti |
|---|---:|---|---|---|---|---|
| 00 Countdown Once | 9000 | — | — | — | — | Belum diuji |
| 01 Intro Loop | 720 | — | — | — | — | Belum diuji |
| 02 Verse Loop | 720 | — | — | — | — | Belum diuji |
| 03 Chorus Loop | 720 | — | — | — | — | Belum diuji |
| 04 Interlude Loop | 720 | — | — | — | — | Belum diuji |
| 05 Bridge Loop | 720 | — | — | — | — | Belum diuji |
| 06 Ending Loop | 720 | — | — | — | — | Belum diuji |

## Bukti pengujian

Ulangi baris sesuai jumlah cue, perangkat dan transisi. Untuk durasi opsional tulis pilihan 24 atau 48 detik secara eksplisit agar label A/B tetap merujuk pada uji warna. Gunakan [metode sambungan](../rules/QA.md#2-sambungan-enam-loop), [uji warna](../rules/LIGHTING.md), [simulasi ruang](../rules/STAGE-SIMULATION.md) dan [penilaian visual](QUALITY-SCORECARD.md).

| Cue, area | D sambungan dan P95 sumber | D sambungan MP4 | Jumlah, median, P95 pasangan menuju keyframe | Denyut, hasil tinjauan ±12 frame |
|---|---|---|---|---|
| […] | […] | […] | […] | […] |

| Pemutar dan profil warna | Tangga abu-abu, hitam, putih | Biru dan teal | Kontras lirik dan gejala banding | Bukti |
|---|---|---|---|---|
| A · konversi sRGB | […] | […] | […] | […] |
| B · nilai kode dipertahankan | […] | […] | […] | […] |

| Kondisi | B, W, unit, posisi | a | L terburuk, cue dan frame | Kontras dan batas klaim |
|---|---|---|---|---|
| Simulasi redup | — | 0,05 | […] | […] |
| Simulasi terang | — | 0,20 | […] | […] |
| Lokasi terukur bila ada | […] | […] | […] | […] |

| Cue asal dan tujuan | Waktu keluar dan masuk | ΔL cut layar dan zona teks | Puncak absolut ΔL saat dissolve | Efek lokal dan temuan |
|---|---|---|---|---|
| 02 ↔ 03, buat baris per arah | […] | […] | […] | […] |

## Keputusan per tes

Setiap klaim yang menjadi persyaratan brief harus dinaikkan ke Wajib. Pisahkan hasil per kondisi. “Tidak berlaku” memerlukan alasan.

| Jenis | Uji | Hasil, waktu, frame atau bukti | Status |
|---|---|---|---|
| Wajib | Identitas, siluet, perbedaan fungsi dan penilaian visual | — | Belum diuji |
| Wajib | Determinisme dan sambungan sumber | — | Belum diuji |
| Wajib | Keyframe aktual dan 3 siklus MP4 per loop | — | Belum diuji |
| Wajib | Timer penuh dan 00 → 01 | — | Belum diuji |
| Wajib | 01 → 02, 02 ↔ 03, 03 → 04 → 05 → 03 | — | Belum diuji |
| Wajib | 03 → 06, 05 → 06, 06 → 02 dan 03 pada detik 127 dan waktu acak | — | Belum diuji |
| Wajib | Lirik 2 dan 4 baris, bilingual, tampilan tanpa teks | — | Belum diuji |
| Wajib | A/B transfer dan lonjakan luminans saat cut dan dissolve | — | Belum diuji |
| Wajib | Kilatan, warna, halo, banding, detail dan kenyamanan | — | Belum diuji |
| Wajib | Simulasi redup dan terang, crop 4:3 dan masker bawah | — | Belum diuji |
| Wajib | Sesi 30 menit pada pemutar utama | — | Belum diuji |
| Wajib | Dropped frames, jumlah dan waktu | — | Belum diuji |
| Wajib | Operator tanpa arahan lisan | — | Belum diuji |
| Wajib | Izin, ZIP, hash, jumlah file, ekstraksi, panduan dan akses | — | Belum diuji |
| Syarat klaim | Baris belakang dan lampu ruang aktual | — | Belum diuji |
| Syarat klaim | Layar 4:3 atau LED ultrawide aktual | — | Belum diuji |
| Syarat klaim | Kamera dan feed livestream | — | Belum diuji |
| Syarat klaim | Perangkat atau aplikasi tambahan | — | Belum diuji |
| Eksperimen | Ending 24 dan 48 detik, lima menit per kandidat, waktu pengulangan disadari dan pilihan | — | Belum diuji |

## Perbaikan dan keputusan

| ID temuan | Cue dan frame | Dampak | Perbaikan dan revisi | Tes ulang dan bukti |
|---|---|---|---|---|
| […] | […] | […] | […] | […] |

- Keputusan awal — **Tahan rilis sampai pemeriksaan wajib selesai.**
- Masalah tersisa dan batas klaim kompatibilitas — […]
- Nama ZIP, ukuran, SHA-256, revisi panduan — […]
- Pemeriksa, tanggal dan keputusan akhir — […]
