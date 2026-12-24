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

Gunakan [panduan koreografi](MOTION-DESIGN.md) untuk memisahkan gerak besar yang terlihat dari detail tekstur. Mulai dengan satu gerak utama dan satu pendukung. Pilih jumlah siklus yang berbeda agar motif pendek tidak mendominasi. Hindari memantulkan waktu seluruh adegan maju-mundur, terutama untuk hujan atau asap. Jika memerlukan simulasi, simpan keadaan periodik yang dapat disampel ulang.

## Ending harus bisa diperpanjang

Buat ketenangan melalui berkurangnya kepadatan gerak dan ruang yang lebih terbuka. Tetapkan keadaan tenang sejak frame pertama. Pertahankan satu gerak kecil yang terus hidup. Hindari penurunan energi satu arah sepanjang satu periode yang membuat setiap pengulangan terasa mulai lagi. Jika perlu penurunan dari Chorus, manfaatkan dissolve pemutar menuju keadaan Ending.

Uji Chorus → Ending, Bridge → Ending, tiga pengulangan Ending tanpa dissolve, lalu Ending → Chorus dan Ending → Verse. Uji keluar sesudah minimal dua menit. Gunakan detik 127 untuk profil awal atau panjang, yaitu detik 7 dalam loop 24 detik dan detik 31 dalam loop 48 detik. Uji juga satu waktu acak di luar batas loop. Fade ke hitam hanya di pemutar saat operator memilihnya.

## Uji Ending 24 dan 48 detik

Eksperimen opsional jika motif penutup terasa terlalu sering berulang. Buat kandidat privat A (24 detik, 720 frame) dan B (48 detik, 1.440 frame) dengan warna, kamera, intensitas dan laju gerak lokal sebanding. Untuk B, variasikan hubungan fase sekunder sepanjang 48 detik. Hindari menggandakan loop pendek atau sekadar memperlambatnya. Pastikan keadaan pada detik 24 di B berbeda dari awal, dan batas virtual 48 detik tersambung sempurna.

Putar masing-masing lima menit tanpa label durasi, acak urutan antarpengamat. Catat kapan motif pertama terasa berulang, bagian penyebabnya, kenyamanan saat doa, dan keberhasilan keluar pada detik 127. Jika pengulangan tidak disadari, tulis “tidak teramati dalam 300 detik”. Pilih B hanya bila pengulangan lebih sulit dikenali, operator tetap nyaman dan seluruh QA lulus. Jika hasil meragukan, gunakan A. Masukkan hanya pilihan final ke ZIP.

## Countdown dan masuk ke Intro

Hitung sisa detik dari indeks absolut `ceil((totalFrames - i) / fps)` untuk 0 ≤ i < totalFrames. Tampilkan MM:SS. Pada profil awal, 05:00 menempati frame 0–29, 01:00 menempati 7200–7229, 00:59 menempati 7230–7259, dan 00:01 menempati 8970–8999. Jangan menambahkan detik 00:00.

Gunakan jam latar yang sama dengan Intro. Untuk panjang Countdown C dan panjang Intro N dalam frame, hitung indeks latar `((i - C) % N + N) % N`. Pada profil 9000 dan 720, fase setara `((i + 360) % 720) / 720`. Jam teks tetap memakai i absolut. Countdown boleh mulai di tengah siklus karena hanya diputar sekali.

Samakan kamera, seed, material, fungsi gerak, fase dan intensitas layer bersama menjelang batas. Bandingkan latar tanpa angka pada indeks 8997–8999 dan Intro 0–2 dengan urutan referensi Intro 717, 718, 719, 0, 1, 2. Periksa selisih per frame termasuk 8999→0, lalu uji keluaran final dengan jam. Muat Intro lebih dahulu dan pindah pada detik 300.

## Antisipasi operator live

Jangan mensyaratkan lagu dimulai tepat pada beat tertentu. Uji perpindahan saat klip berikutnya mulai dari nol dan, bila didukung, saat fase dipertahankan. Uji potong langsung serta dissolve 1,2 detik pada detik 7 dan 19. Perbaiki pergeseran kamera, horizon ganda, atau lonjakan luminans dengan menyamakan tata ruang dan sumber cahaya.
