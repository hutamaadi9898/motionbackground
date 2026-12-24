# Koreografi gerak untuk panggung

[Waktu dan loop](MOTION.md) · [Simulasi panggung](STAGE-SIMULATION.md)

## Bedakan ukuran gerak dan detail

Ukur amplitudo dari posisi netral sebagai bagian dari lebar tampilan. Pada UHD, 0,5% setara 19,2 px dan 1% setara 38,4 px. Pada layar selebar empat meter, gerak dua piksel hanya berpindah sekitar 2,1 mm. Pertahankan detail sekecil itu untuk tekstur dekat. Beri penonton jauh penanda kedua yang lebih luas.

Untuk Verse, uji perpindahan pusat pantulan lunak pada 0,5% dan 1% lebar layar. Pilih amplitudo terkecil yang masih terbaca dan tidak mengganggu lirik. Sesuaikan dengan lebar bentuk, kecepatan dan jarak penonton. Jangan menerapkan angka itu sebagai distorsi global atau batas wajib semua bahan.

| Bagian | Gerak yang membedakan | Isyarat yang bertahan bila lantai tertutup |
|---|---|---|
| Countdown | Fase latar Intro berlanjut di balik angka | Kilau lembut di bawah lis atap |
| Intro | Menyebar dari tepi ke bukaan | Garis cahaya berganti pada kisi atas |
| Verse | Satu pantulan menyusuri serat | Satu pita pendek di bawah balok |
| Chorus | Dua bidang melebar ke samping | Cahaya mengisi bentang atap tanpa menerangi seluruh layar |
| Interlude | Jejak berurutan mengikuti kemiringan | Perjalanan tetes sepanjang bibir genting |
| Bridge | Lapisan naik bergiliran | Bayangan bergerak naik di sambungan balok |
| Ending | Lebar pantulan berubah perlahan di tempat | Satu bidang tembaga lebar yang stabil |

## Gelombang berjalan

Untuk permukaan air gunakan `sin(k × x − 2π × n × p + φ)`. Ambil x dari koordinat material pada bidang perspektif, p dari fase loop, k dari panjang gelombang, n bilangan bulat positif dan φ dari seed. Tahan geometri bangunan tetap diam. Modulasikan normal air atau pantulan di dalam masker. Gerak perambatan muncul karena fase berbeda di setiap lokasi.

Beri salah satu isyarat di y 5–24% dan di dalam lebar crop sasaran. Uji dengan bagian bawah tertutup sebelum menambah kecepatan atau kecerahan. Tinjau 10 detik dari baris belakang saat memungkinkan. Catat gerak yang terlihat dan yang mencuri perhatian.
