# Aset orisinal dan imagegen

[Kontrak paket](../AGENTS.md) · [Contoh prompt dan layer](../WORKFLOW.md#3-arah-seni-dan-aset)

## Pilih alat berdasarkan kebutuhan visual

| Kebutuhan | Alat | Yang dikunci |
|---|---|---|
| Ilustrasi, nuansa organik, tekstur material | Skill imagegen bawaan | Kamera, palet, arah cahaya dan detail permukaan |
| Tepi arsitektur, bentuk kaca, masker, titik poros | SVG atau geometri | Posisi dan skala pada koordinat desain UHD |
| Gerak partikel, pola cahaya, refraksi, riak | Canvas atau shader WebGL | Fase, seed, batas gerak dan kedalaman |
| Jam | Teks kanvas dengan font lokal yang diizinkan | Digit tabular, lebar tetap, baseline dan posisi titik dua |

## Urutan produksi aset

Sebelum menulis prompt, isi [lima pengamatan](ANTI-GENERIC.md) dan pilih ciri yang membentuk siluet. Identifikasi bentuk berkontras rendah yang tetap terlihat saat lirik tidak tampil.

1. Buat daftar layer dari belakang ke depan. Untuk setiap layer, catat fungsi, batas gerak, objek yang menutupinya, kebutuhan transparansi dan ukuran tampilan maksimum dalam piksel.
2. Buat satu acuan orisinal setelah tahap pembuatan gambar diizinkan. Simpan aslinya. Gunakan acuan itu untuk menyelaraskan aset berikutnya. Pelajari prinsip umum dari referensi pasar tanpa menyalin komposisi khas, frame, identitas merek, atau aset unduhan.
3. Pisahkan latar bersih, objek depan, permukaan penerima bayangan, dan masker cahaya yang akan bergerak. Lengkapi area tersembunyi. Lebihkan tepi setidaknya sejauh perpindahan maksimum ditambah jangkauan blur atau distorsi.
4. Untuk potongan, minta transparansi asli dan periksa kanal alfa. Untuk edit, tulis perubahan tunggal beserta hal yang harus tetap sama. Simpan versi baru agar keputusan bisa dibatalkan.
5. Ukur resolusi setelah crop dan zoom. Jika area yang menutup layar UHD terlalu lunak, buat komponen beresolusi lebih tinggi atau bangun ulang detail lewat geometri. Label ukuran di prompt tidak membuktikan ukuran file.

### Kerangka prompt

```text
Use case: [kategori sesuai skill imagegen]
Asset type: [satu layer, rasio, skala layar, kebutuhan alfa]
Scene: [subjek orisinal, tempat, bahan, momen ibadah]
Camera: [perspektif, garis horizon, posisi objek dan margin gerak]
Light: [sumber, arah, warna, kualitas bayangan]
Observed details: [ciri asli terpilih dan pengaruhnya pada struktur]
Composition: [ruang lirik, bidang tenang, batas highlight, daerah yang tertutup]
Keep: [ciri yang harus sama dengan acuan milik sendiri]
Avoid: lettering, logos, watermarks, baked-in movement, [larangan spesifik]
```

## Pemeriksaan sebelum integrasi

- Cek pada 100%, ukuran thumbnail, latar hitam dan putih. Cari halo, fringe, huruf semu, sambungan tekstur, geometri bengkok, anggota tubuh janggal atau detail budaya yang salah. Untuk bahan berulang, uji susunan 3×3.
- Cek pada posisi gerak paling ekstrem. Tepi kanvas harus tetap tertutup. Bayangan kontak bergeser sesuai tinggi objek. Selaraskan premultiplied alpha antara sumber, tekstur, dan blending.
- Pertahankan bentuk benda padat. Untuk kamera bergerak, gunakan kedalaman, geometri, dan paralaks yang benar. Batasi deformasi pada bahan yang memang berubah bentuk seperti air dan kain.
- Simpan bukti privat per aset sesuai [tabel asal aset](../templates/PACK-BRIEF.md#aset-dan-hak-pakai). Tahan distribusi bila izin komersial, pemakaian font, atau persetujuan materi pihak ketiga belum jelas. Jangan memasukkan sumber mentah ke ZIP pembeli.
