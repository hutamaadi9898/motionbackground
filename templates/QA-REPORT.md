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
| Perangkat atau kondisi yang belum diuji | […] |

## Hasil per video

Profil awal 3840×2160, 30 fps CFR. Tulis hasil aktual, bukan hanya target. Sertakan path privat ke keluaran ffprobe, log decode, data kontras dan hasil tes sambungan.

| Cue | Target frame | File dan hash | Frame aktual, waktu, format | Kontras minimum dan frame | Sambungan atau timer | Status dan bukti |
|---|---:|---|---|---|---|---|
| 00 Countdown Once | 9000 | — | — | — | — | Belum diuji |
| 01 Intro Loop | 720 | — | — | — | — | Belum diuji |
| 02 Verse Loop | 720 | — | — | — | — | Belum diuji |
| 03 Chorus Loop | 720 | — | — | — | — | Belum diuji |
| 04 Interlude Loop | 720 | — | — | — | — | Belum diuji |
| 05 Bridge Loop | 720 | — | — | — | — | Belum diuji |
| 06 Ending Loop | 720 | — | — | — | — | Belum diuji |

## Hasil pemutaran

| Uji | Kondisi, waktu atau frame | Temuan dan bukti | Status |
|---|---|---|---|
| Determinisme, sambungan sumber, 3 siklus MP4 per loop | — | — | Belum diuji |
| Timer penuh dan 00 → 01 | — | — | Belum diuji |
| 01 → 02, 02 ↔ 03, 03 → 04 → 05 → 03 | — | — | Belum diuji |
| 03 → 06, 05 → 06, 06 selama 2 menit, 06 → 02 dan 03 | — | — | Belum diuji |
| Lirik 2 dan 4 baris, bilingual, tampilan tanpa teks | — | — | Belum diuji |
| Kilatan, warna, halo, banding, detail dan kenyamanan | — | — | Belum diuji |
| Sesi 30 menit, dropped frames, baris belakang dan operator | — | — | Belum diuji |
| Layar, kamera atau aplikasi tambahan yang dijanjikan | — | — | Belum diuji |
| Izin, ZIP, hash, jumlah file, ekstraksi, panduan dan toko | — | — | Belum diuji |

## Perbaikan dan keputusan

| ID temuan | Cue dan frame | Dampak | Perbaikan dan revisi | Tes ulang dan bukti |
|---|---|---|---|---|
| […] | […] | […] | […] | […] |

- Keputusan awal — **Tahan rilis sampai pemeriksaan wajib selesai.**
- Masalah tersisa dan batas klaim kompatibilitas — […]
- Nama ZIP, ukuran, SHA-256, revisi panduan — […]
- Pemeriksa, tanggal dan keputusan akhir — […]
