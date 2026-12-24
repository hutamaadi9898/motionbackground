# Simulasi panggung dan keterbacaan

[Aturan QA](QA.md) · [Keputusan warna](LIGHTING.md) · [Laporan](../templates/QA-REPORT.md)

Semua simulasi memakai tujuh master UHD yang sama. Simpan masker dan tampilan uji di luar ZIP. Pengujian perangkat khusus mengikuti klaim yang akan dibuat.

## Komposisi dalam kondisi sulit

1. Periksa komposisi asli 16:9 dengan dua dan empat baris lirik, bilingual, tanpa lirik, serta dengan angka untuk Countdown.
2. Tutup 30% terbawah, mulai dari y=1512 pada UHD. Periksa apakah setiap bagian masih memiliki ciri gerak yang terlihat. Periksa posisi kepala pemain yang sebenarnya bila tersedia.
3. Simulasikan layar 4:3 yang diisi penuh dengan crop tengah 2880×2160. Sisakan x=[480,3360), yaitu 12,5–87,5% lebar. Ulangi dengan masker bawah aktif. Tandai lirik yang terpotong atau motif yang hilang. Perbaiki isyarat visual yang seluruhnya hilang. Bedakan simulasi ini dari mode fit yang menjaga seluruh lebar.
4. Untuk LED ultrawide, gunakan peta piksel aktual dan skala seragam. Contoh crop tengah 3840×1280 menyisakan y=[440,1720). Tinjau ulang isyarat atas dan jam. Hindari meregangkan gambar. Klaim dukungan ukuran tertentu memerlukan uji pada susunan yang dinyatakan.

## Ruangan dan media

| Kondisi | Pemeriksaan | Tindakan ketika hasil buruk |
|---|---|---|
| Auditorium redup | Detail hitam, gradasi, sorot yang menyilaukan, lirik dari belakang | Buka detail bayangan secara lokal dan batasi puncak |
| Proyektor dengan lampu ruangan | Ukur hitam dan putih di layar, cek huruf saat Chorus dan transisi | Pindahkan sorot dari lirik dan uji ulang pada lampu yang sama |
| LED wall | Kecerahan operasional, pola rapat, sudut pandang, seam panel dan framing | Lebarkan detail tipis dan uji ulang mapping |
| Kamera livestream | Hasil feed dan rekaman, exposure wajah, moiré, kedipan dan framing | Sesuaikan pola, uji ulang dengan konfigurasi siaran yang dicatat |

## Perkiraan kontras ruang

Pisahkan [target digital W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) dari perkiraan berikut. [AVIXA](https://www.avixa.org/resources/standards/image-system-contrast-ratio) menekankan pengukuran pada kondisi pemakaian nyata. Rumus di sini merupakan model internal sederhana untuk penyaringan awal, bukan prosedur sertifikasi.

Pada titik layar, sudut, satuan dan cahaya ruangan yang sama, ukur luminans pola hitam B dan putih W. Syarat W > B ≥ 0. Catat `a = B / (W − B)`. Jika data tidak ada, tandai nilai a sebagai simulasi. Jangan menulis angka simulasi sebagai hasil ukur.

Untuk huruf putih dan keluaran yang diasumsikan linear terhadap luminans relatif latar L, perkiraan kontras `C = (1 + a) / (L + a)`. Dengan sasaran internal 4,5, batas L adalah `(1 + a) / 4,5 − a`. Jangan menambahkan konstanta 0,05 dari rumus digital lagi. Jika memungkinkan, gunakan juga rasio terukur luminans huruf putih terhadap latar aktual pada posisi yang sama.

| Skenario simulasi | a | Batas L untuk C ≥ 4,5 | C jika L = 0,1833 |
|---|---:|---:|---:|
| Redup | 0,05 | 0,1833 | 4,50 |
| Terang | 0,20 | 0,0667 | 3,13 |

Hitung dengan presisi penuh sebelum membulatkan. Uji kedua skenario pada Verse, puncak Chorus, transisi dan latar jam. Jika ambang L negatif, bahkan latar hitam tidak mencapai target dalam model tersebut. Periksa pencahayaan atau perangkat. Bila skenario terang gagal, perbaiki untuk ruang sasaran atau batasi klaim pada kondisi yang teruji. Simulasi yang lolos tetap memerlukan bukti nyata sebelum menjanjikan hasil di lokasi.
