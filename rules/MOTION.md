# Gerak, waktu, dan perpindahan

[Kontrak paket](../AGENTS.md) · [Contoh GSAP dan timer](../WORKFLOW.md#4-mesin-gerak)

## Satu jam untuk semua layer

- Tentukan keadaan visual dari konfigurasi, seed, dan indeks frame. Gunakan fungsi yang bisa diminta ulang dalam urutan sembarang. Kunci seed per objek agar menambah satu partikel tidak mengacak seluruh adegan.
- Gunakan timeline GSAP dalam keadaan paused. Panggil `seek(i / fps, true)` lalu gambar eksplisit. Hindari perubahan penting di callback yang dapat dilewati saat seek. Animasi CSS otomatis, jam sistem, dan delta waktu pemutar tidak boleh menentukan hasil ekspor.
- Untuk loop, tetapkan `N = durasi × fps` bulat, `p = i / N`, `θ = 2πp`. Ekspor indeks 0 sampai N−1. Pakai N hanya untuk tes. Hindari pembagian dengan N−1 pada loop karena itu menggandakan titik awal.
- Posisi, arah, kecepatan, opacity, intensitas, tekstur, dan kamera harus berlanjut melewati batas. Jangan menyembunyikan sambungan dengan fade hitam, freeze, atau dissolve internal. Crossfade antarvideo dikendalikan operator.

## Pilih mekanisme yang sesuai

| Elemen | Teknik periodik | Gejala yang dicari |
|---|---|---|
| Kabut atau gradasi | Noise kontinu dengan masukan waktu melingkar dari sin dan cos | Pola berbalik tiba-tiba atau tekstur mendidih |
| Hujan, debu, atau bintang | Umur `fract(k × p + offset)` dengan k bulat. Sembunyikan kelahiran dan reset di luar bidang atau pada alfa nol | Seluruh partikel lahir serentak atau berpindah posisi saat terang |
| Pantulan atau kaca | Petakan cahaya sumber ke bidang penerima dan ubah normal sesuai material | Pantulan bergerak berlawanan tanpa alasan atau dinding ikut lentur |
| Berkas arsitektural | Fase bergeser antarbidang, occlusion mengikuti geometri, sorot tetap di tepi | Semua lampu memuncak serentak atau menembus benda padat |
| Ornamen gantung | Rotasi pada titik ikat, ayun kecil, bayangan mengikuti posisi | Poros melayang atau benang terputus |
| Jejak dan motion blur | Hitung beberapa sampel waktu di sekitar frame dengan modulo positif | Ekor hilang saat melewati frame nol |

Mulai dengan satu gerak utama dan satu pendukung. Pilih jumlah siklus yang berbeda agar motif pendek tidak mendominasi. Hindari memantulkan waktu seluruh adegan maju-mundur, terutama untuk hujan atau asap. Jika memerlukan simulasi, simpan keadaan periodik yang dapat disampel ulang.

## Ending harus bisa diperpanjang

Buat ketenangan melalui berkurangnya kepadatan gerak dan ruang yang lebih terbuka. Tetapkan keadaan tenang sejak frame pertama. Pertahankan satu gerak kecil yang terus hidup. Hindari penurunan energi satu arah selama 24 detik yang membuat setiap pengulangan terasa mulai lagi. Jika perlu penurunan dari Chorus, manfaatkan dissolve pemutar menuju keadaan Ending.

Uji Chorus → Ending, Bridge → Ending, tiga pengulangan Ending tanpa dissolve, lalu Ending → Chorus dan Ending → Verse. Pada uji operator, biarkan Ending berjalan dua menit dan coba keluar di tengah siklus. Fade ke hitam hanya di pemutar saat operator memilihnya.

## Countdown dan masuk ke Intro

Hitung sisa detik dari indeks absolut `ceil((totalFrames - i) / fps)` untuk 0 ≤ i < totalFrames. Tampilkan MM:SS. Pada profil awal, 05:00 menempati frame 0–29, 01:00 menempati 7200–7229, 00:59 menempati 7230–7259, dan 00:01 menempati 8970–8999. Jangan menambahkan detik 00:00.

Loop latar boleh memakai 600 frame × 15 putaran. Angka harus maju terus. Cocokkan warna, bentuk, arah dan laju di batas virtual dengan Intro. Periode 20 dan 24 detik dapat menghasilkan kecepatan berbeda walau posisinya sama. Periksa pergerakan beberapa frame sebelum dan sesudah transisi. Muat Intro lebih dahulu dan pindah pada detik 300.

## Antisipasi operator live

Jangan mensyaratkan lagu dimulai tepat pada beat tertentu. Uji perpindahan saat klip berikutnya mulai dari nol dan, bila didukung, saat fase dipertahankan. Uji potong langsung serta dissolve 1,2 detik pada detik 7 dan 19. Perbaiki pergeseran kamera, horizon ganda, atau lonjakan luminans dengan menyamakan tata ruang dan sumber cahaya.
