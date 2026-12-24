# Paket pembeli dan distribusi Mayar

[Kontrak paket](../AGENTS.md) · [Contoh ZIP](../WORKFLOW.md#7-paket-pembeli) · [Draf toko](../WORKFLOW.md#8-penjualan-di-mayar)

## Pisahkan tiga lokasi

| Lokasi | Isi |
|---|---|
| Repositori publik | Aturan, template kosong, dokumentasi, materi yang disetujui untuk publik |
| Penyimpanan produksi privat | Sumber, prompt aktual, izin, daftar aset, konfigurasi, render, log, laporan dan arsip lama |
| ZIP pembeli | Folder Video dengan tujuh MP4, BACA-DULU.txt, LISENSI.txt dan SHA256SUMS.txt |

Gunakan nama `<kode>_<ID>_<bagian>_<mode>_4K30_vNN.mp4` pada profil awal. Contoh `SH_00_Countdown_Once_4K30_v01.mp4` dan `SH_06_Ending_Loop_4K30_v01.mp4`. Satu revisi rilis harus konsisten di seluruh paket. Pisahkan trailer dan sampel dari isi berbayar. Jangan menambah versi lain atau menggandakan jumlah video untuk promosi.

Jika versi panjang terpilih dalam [uji Ending](MOTION.md#uji-ending-24-dan-48-detik), ganti keterangan toko menjadi “5 loop 24 detik, 1 Ending loop 48 detik, dan 1 Countdown 05:00”. Perbarui ukuran, hash, pratinjau dan panduan. Gunakan satu file 06 dengan nama konsisten. Keluarkan seluruh varian pengujian warna dan durasi dari ZIP.

## Pemeriksaan sebelum serah terima

1. Pastikan [laporan QA](../templates/QA-REPORT.md) sesuai dengan hash ketujuh video. Cek hak komersial untuk aset, font, dan materi promosi. Nyatakan cakupan lisensi gereja, lokasi, operator, transkode, siaran, rekaman dan distribusi ulang secara jelas. Hindari klaim eksklusif tanpa dasar.
2. Tulis cara ekstrak, impor dan uji perangkat UHD. Jelaskan bahwa 00 diputar sekali, 01–06 berulang, dan operator mengatur fade akhir. Sertakan contoh urutan ibadah, solusi playback tersendat, versi dan kontak dukungan.
3. Hitung checksum ketujuh MP4 dan kedua panduan. Jangan menyertakan file checksum dalam perhitungannya sendiri. Uji ekstraksi bersih dan verifikasi dari akar folder hasil ekstraksi. Catat ukuran ZIP aktual dan ruang yang diperlukan.
4. Untuk draf Mayar, cocokkan judul, tujuh thumbnail, enam loop, satu Countdown, durasi, ukuran, codec, syarat perangkat, lisensi dan harga dengan keluaran nyata. Tunjukkan sambungan Ending utuh dan contoh lirik di materi demo. Nyatakan jika trailer dipotong atau menggunakan overlay.
5. Cocokkan setiap klaim ruang, perangkat dan siaran dengan [syarat klaim](QA.md#5-keputusan-akhir). Hapus klaim tanpa bukti dari semua halaman dan materi promosi.
6. Verifikasi batas unggah dan akses unduhan saat rilis. Jika perlu dua arsip dalam satu pembelian, pisahkan Countdown dari enam loop hanya bila platform mendukung. Periksa akses pembeli, integritas hasil unduh, dan cara memperoleh revisi. Hindari tautan publik ke file berbayar.

## Setelah rilis

Terbitkan hanya dalam lingkup instruksi pengguna. Untuk pembaruan, simpan versi sebelumnya, buat catatan perubahan dan checksum baru, lalu verifikasi ulang akses. Gunakan laporan agregat untuk masalah unduh, aplikasi, perangkat, atau cue. Jaga data pembeli tetap privat.
