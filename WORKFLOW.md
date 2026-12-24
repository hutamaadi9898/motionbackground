# Motion background ibadah dari konsep hingga toko Mayar

**Panduan produksi v1.2 · Bahasa Indonesia · 24 Desember 2026**

[Panduan agen dan aturan produksi](AGENTS.md) · [Brief paket](templates/PACK-BRIEF.md) · [Laporan pengujian](templates/QA-REPORT.md)

Bayangkan operator menerima aba-aba untuk mengulang chorus, lalu mendadak masuk ke doa. Ia harus bisa menahan visual selama apa pun, menaikkan energi tanpa memindahkan lirik, lalu kembali tenang tanpa layar berkedip. Itulah tes utama koleksi ini.

**Satu paket berisi tepat 7 video 4K UHD (3840×2160)** untuk Intro, Verse, Chorus, Interlude, Bridge, Ending, dan Countdown sebelum ibadah. Keenam bagian lagu memakai satu dunia visual agar operator dapat berpindah sesuai aransemen. Countdown mengambil suasana yang sama dan menyisakan ruang untuk jam.

**Keenam bagian lagu, termasuk Ending, wajib seamless loop.** Hanya Countdown diputar sekali. Profil awal memakai loop 24 detik, Countdown 5 menit, 30 fps, tanpa audio. Judul, durasi, codec, dan harga uji dapat disesuaikan dalam brief.

> **Tahap sekarang hanya dokumentasi.** Belum ada aset, kode produksi, frame, video, atau penawaran yang diterbitkan. Contoh prompt, kode, dan perintah di bawah untuk tahap produksi setelah disetujui. Alamat toko contoh memakai subdomain `myr.id` dari [Mayar](https://mayar.id/produk-digital).

[Pelajaran dari 16 referensi](#1-riset-produk) · [Rancangan koleksi](#2-rancangan-koleksi) · [Aset](#3-arah-seni-dan-aset) · [Gerak](#4-mesin-gerak) · [Ekspor](#5-ekspor) · [Pengujian](#6-pengujian) · [Paket](#7-paket-pembeli) · [Mayar](#8-penjualan-di-mayar)

## 1. Riset produk

Bahan riset terdiri dari deskripsi, spesifikasi, gambar pratinjau, daftar klip, dan tampilan toko publik. Formulir [Christmas Gift](https://corneliusvisual.myr.id/pl/gift26/) meminta email, nama, nomor WhatsApp, dan gereja. [Sunday Screens](https://sundayscreens.com/free-worship-backgrounds) juga meminta data kontak. Tidak ada formulir yang dikirim atau berkas asli yang diunduh. Durasi dan jumlah di bawah mengikuti katalog. Kualitas kompresi, kehalusan sambungan, dan proses internal pembuat belum diukur. Kolom terakhir adalah usulan teknik untuk karya baru.

### Cornelius Visual · cara menawarkan paket di Indonesia

| Produk dalam [etalase](https://corneliusvisual.myr.id/) | Yang ditawarkan saat ditinjau | Keputusan untuk produk kita |
|---|---|---|
| [Christmas Gift 2026](https://corneliusvisual.myr.id/catalog/gift26) | 50 klip gratis dengan batas waktu 31 Januari 2027 | Tawarkan sampel uji 4K terpisah dari tujuh file jualan agar operator bisa menguji laptopnya. |
| [Mosaic Christmas](https://corneliusvisual.myr.id/catalog/mosaic-christmas) | Rp150.000, 15 loop MP4 HD dan 4K, ornamen dan salju | Satukan banyak subjek lewat material, arah cahaya, dan palet konsisten. |
| [Gilded Beams](https://corneliusvisual.myr.id/catalog/gilded) | Rp250.000, 10 desain × 4 warna, 40 loop MP4 HD dan 4K | Tampilkan satu baris per desain dengan kolom variasi. Pada paket kita, tempatkan ornamen paling sedikit saat Verse. |
| [The Savior Has Come](https://corneliusvisual.myr.id/catalog/savior) | Rp350.000, 40 loop MP4 HD dan 4K, kolaborasi ilustrator | Buat urutan cerita yang dapat dipakai terpisah. Cantumkan kredit kreator sesuai kesepakatan. |
| [Harmony](https://corneliusvisual.myr.id/catalog/harmony) | Rp450.000, 3 gaya, 16 video ProRes MOV, 26,9 GB, mencakup In, Loop, FX, Out | Pisahkan klip sekali putar dan loop. Tulis dimensi piksel, kebutuhan ruang, serta panduan pemutaran sebelum checkout. |

Harga di etalase tidak menunjukkan penjualan atau profit per paket. Bandingkan juga jumlah komposisi, fungsi musik, dan isi paket. Gunakan harga ini sebagai konteks lokal saja.

### Story Loop · bagaimana sebuah dunia visual dibangun

| Referensi | Bukti dari katalog atau pratinjau | Cara mengembangkan konsep sendiri |
|---|---|---|
| [Let Us Adore](https://storyloop.com/downloads/let-us-adore-worship-backgrounds/) | 21 latar kaca patri dengan urutan Low, Mid, Full sekitar 55 detik. Pusat gelap dapat berubah menjadi sumber terang. | Kunci struktur kaca. Buat peta pancaran per bidang dan tingkatkan bidang aktif dari tepi. Lindungi pusat pada semua versi lirik. |
| [Kids Felt Christmas](https://storyloop.com/downloads/kids-felt-christmas-backgrounds/) | 10 klip 8 detik. Kancing, jahitan, kereta, dan dekorasi gantung menegaskan bahan flanel. | Susun panggung mini dengan tebal kain dan bayangan kontak yang seragam. Gantung satu bintang pada benang, buat versi statis untuk saat guru berbicara. Uji sambungan sendiri sebelum menyebutnya loop. |
| [Nativity Brush](https://storyloop.com/downloads/nativity-brush/) | Film pendek 1:33 dan 12 latar. Kota serta bintang disatukan oleh sapuan kuas dan palet malam. | Pisahkan langit, siluet, dan tekstur kuas. Tampilkan cahaya melalui masker bertekstur. Pertahankan siluet bangunan saat cahaya berubah. |
| [Christmas Villages](https://storyloop.com/downloads/christmas-villages/) | 12 latar 30 detik, 3 hitung mundur, 10 slide judul dan 24 gambar diam. Cahaya jendela hangat mengimbangi malam dingin. | Gunakan satu lokasi dalam beberapa jarak pandang. Bentuk paket lanjutan dari latar bersih, sambutan, dan hitung mundur yang sesuai. |
| [Father’s House](https://storyloop.com/downloads/fathers-house-worship-backgrounds/) | 10 latar dan 10 gambar diam, motif awan, takhta, dan sinar. | Buat kedalaman lewat siluet pembingkai, kabut tengah, dan bukaan jauh. Pindahkan pusat cahaya ke atas untuk versi lirik. |
| [Hark!](https://storyloop.com/downloads/hark-worship-backgrounds/) | 12 latar berpasangan A/B sekitar 55–56 detik. Garis cahaya halus bertemu awan seperti lukisan. | Gunakan masker awan untuk menutupi berkas secara parsial. Pasangkan komposisi lapang dengan versi yang memiliki aksen tepi. |

### Sunday Screens · variasi yang bisa dimainkan operator

| Referensi | Yang terlihat atau tercantum | Resep gerak orisinal |
|---|---|---|
| [Starfall](https://sundayscreens.com/worship-backgrounds/starfall) | 24 loop, 6 kombinasi warna, garis cahaya vertikal dengan panjang beragam | Gunakan jalur tetap dengan fase per garis. Bedakan tiga kedalaman lewat panjang ekor, lebar, dan kecepatan. Sisakan lorong tengah. |
| [Starfall II](https://sundayscreens.com/worship-backgrounds/starfall2) | 24 loop, 6 warna. Berkas membelok mengikuti lantai lengkung. | Tempatkan jalur pada permukaan melengkung 3D. Parametrisasi menurut panjang lintasan agar laju mulus saat melewati lengkung. |
| [Horizon Gradients](https://sundayscreens.com/worship-backgrounds/horizongradients) | 21 loop, 7 kombinasi warna. Garis terang rendah dengan gradasi luas. | Interpolasi warna dalam ruang linear, ubah lebar pita horizon perlahan, uji banding pada hasil MP4. |
| [Open Heaven](https://sundayscreens.com/worship-backgrounds/openheaven) | 4 gaya × 7 variasi untuk crossfade. Bukaan awan berpendar di tengah. Tersedia pilihan ultrawide 3840×1280. | Pertahankan titik hilang, skala, dan arah aliran. Uji crossfade pada fase berbeda. Untuk lirik putih, pindahkan bukaan dari tengah. |
| [Dancefloor](https://sundayscreens.com/worship-backgrounds/dancefloor) | 4 palet × 11 variasi musikal. Panel persegi menyala dalam kelompok. | Buat gelombang warna antarpanel dengan serangan dan peluruhan lembut. Untuk versi tempo tetap, tulis BPM dan jumlah birama. Hindari kilatan serentak. |
| [Alpha & Omega](https://sundayscreens.com/worship-backgrounds/alphaandomega) | 9 loop tematik. Teks membentuk lengkungan berulang dengan ruang hitam di tengah. | Susun huruf sebagai path SVG dengan font berlisensi. Periksa ejaan dan isi bersama tim gereja. Sediakan versi ornamen tanpa kata. |
| [Mosaic](https://sundayscreens.com/worship-backgrounds/mosaic) | 3 kombinasi warna, dengan atau tanpa salib. Bidang kecil bertekstur dibatasi garis gelap. | Buat geometri sel dari seed tetap. Animasikan transmisi cahaya beberapa sel bertetangga. Simbol opsional berada pada layer terpisah. |
| [Star Trails](https://sundayscreens.com/worship-backgrounds/startrails) | 10 loop, 5 gaya. Partikel emas menyusun jejak diagonal di atas latar gelap. | Sampel posisi partikel pada beberapa waktu sebelumnya untuk membentuk ekor yang menipis. Hindari ketergantungan pada buffer frame lalu. |
| [Beams](https://sundayscreens.com/worship-backgrounds/beams) | 32 loop, 3 gaya. Deret cahaya arsitektural untuk lagu lambat dan cepat. | Kunci struktur lampu. Geser intensitas antarkelompok memakai beda fase, sesuaikan pusat cahaya dengan pencahayaan fisik panggung. |

**Kesimpulan untuk desain.** Warna memberi pilihan, sedangkan perubahan intensitas memberi operator cara mengikuti dinamika lagu. Gunakan variasi intensitas untuk membedakan bagian lagu tanpa menggandakan SKU berdasarkan warna. Pertahankan 4K untuk seluruh isi paket.

## 2. Rancangan koleksi

### Brief yang wajib terisi sebelum produksi

Catat momen ibadah, jarak penonton, resolusi keluaran aktual, perangkat pemutar, jenis layar, warna lampu, posisi penyanyi, jumlah baris lirik, bahasa, dan kebutuhan siaran. Minta ukuran kanvas LED dalam piksel dari operator. Rasio 3:1 dan 32:9 perlu penataan tersendiri.

Lampirkan [panduan gaya](templates/STYLE-BIBLE.md) dengan lima ciri dari pengamatan atau foto sendiri. Lakukan [uji siluet](rules/ANTI-GENERIC.md) dan [simulasi panggung](rules/STAGE-SIMULATION.md). Gunakan [standar mutu](rules/PREMIUM-STANDARDS.md) saat menyeleksi rancangan.

### Peta tujuh video

Contoh koleksi **Sesudah Hujan** memakai satu lokasi, *Pelita di Serambi*. Pilih biru tinta `#0B1627`, hijau gelap `#164149`, tembaga `#BF7346`, dan gading `#FFE3B0`. Batasi gading pada sumber cahaya kecil. Kunci kamera, garis lantai pada 74% dari atas, tiang di kiri, kisi kayu tipis di kedua tepi luar, lampu sekunder kecil di kiri, serta jendela kecil di x=82%, y=20%. Sisakan pantulan pada lis atap di y=5–24% agar gerak tetap terbaca saat lantai tertutup. Pantulan kedua di lantai berada di bawah jendela, makin menyebar dekat kamera. Semua ukuran piksel berikut untuk 4K.

| File | Fungsi dan energi (1–5) | Gerak dan komposisi | Putar | Frame pada 30 fps |
|---|---|---|---|---|
| 00 Countdown | Menunggu ibadah · 2 | Jam besar di tengah. Pantulan pelan dan kabut tipis di luar angka. Tanpa logo atau musik. | Sekali 05:00 | 9.000 |
| 01 Intro | Mengundang masuk · 2 | Garis keemasan merambat di kisi sisi luar bergiliran, memberi kesan membuka. Kembali ke keadaan awal tanpa layar gelap. | Loop 00:24 | 720 |
| 02 Verse | Mendukung cerita · 1 | Satu pantulan pendek menyusuri balok. Uji amplitudo 0,5% dan 1% lebar. Riak kecil pada lantai memberi tekstur. Pusat paling tenang untuk lirik panjang. | Loop 00:24 | 720 |
| 03 Chorus | Membuka ruang · 5 | Dua bidang tembaga melebar ke sisi atap dengan tiga kelompok riak yang merambat. Pertahankan kontras pusat. | Loop 00:24 | 720 |
| 04 Interlude | Memberi jeda instrumental · 3 | Tetes menyusuri bibir genting lalu menyapu lantai secara diagonal sesuai perspektif. Beri ruang bila pemimpin mulai berbicara. | Loop 00:24 | 720 |
| 05 Bridge | Membangun ketegangan · 4 | Sinar sempit bertingkat bergerak naik di sisi luar, lalu larut bergiliran. Bedakan arah vertikal dari lebar Chorus. | Loop 00:24 | 720 |
| 06 Ending | Menutup lagu · 1 | Cahaya tembaga menetap di ambang pintu dan bawah balok. Pantulan lebar mengalun perlahan, tanpa hujan depan, klimaks berulang, atau fade ke hitam. | Loop 00:24 | 720 |

Total **7 file, 444 detik, 13.320 frame** bila masing-masing diputar sekali. Keenam loop dapat diulang selama diperlukan. Biarkan Ending berjalan selama doa atau pengulangan bagian penutup. Operator bisa kembali ke Chorus atau melakukan fade manual saat mendapat aba-aba. Nomor file menunjukkan urutan pada panel operator, bukan urutan lagu yang wajib diikuti.

**Opsi Ending panjang** — Ikuti [uji 24 dan 48 detik](rules/MOTION.md#uji-ending-24-dan-48-detik). Bila versi 48 detik terpilih, ubah hanya 06 menjadi 1.440 frame, total 468 detik dan 14.040 frame. Gunakan satu Ending dalam paket. Tabel dan teks toko berikut memakai profil awal.

**Contoh pemakaian** — Countdown → Intro → Verse → Chorus → Verse → Chorus → Interlude → Bridge dua kali → Chorus → Ending. Mulai dengan dissolve 1,2 detik antarbagian lagu. Untuk Countdown, pindah tepat pada detik ke-300 ke Intro yang sudah dimuat. Hindari mengurangi waktu hitung karena transisi otomatis terlalu dini.

**Uji sebelum memperbanyak pekerjaan** — Dahulukan Verse dan Chorus pada bagian paling gelap dan paling terang. Uji warna A/B, crop tengah 4:3, dan penutupan 30% bagian bawah. Uji silang dari detik 7 dan 19 ke detik 0 karena operator dapat memicu klip kapan saja. Jika lirik sulit dibaca, ubah sumber cahaya dan masker lebih dahulu. Setelah dua ekstrem ini lulus, lanjutkan lima video lain. Semua bagian memakai kamera, geometri, dan seed dasar sama. Beri masing-masing satu ciri gerak yang bisa dikenali tanpa melihat nama file.

## 3. Arah seni dan aset

### Bedakan pekerjaan gambar dan pekerjaan kode

- **Imagegen** untuk lukisan dasar, serat kain, permukaan kayu, awan, dan ornamen unik. Pilih satu gambar acuan buatan sendiri untuk mempertahankan perspektif, arah cahaya, dan bahasa material antaraset.
- **HTML dan SVG** untuk kanvas, panduan posisi lirik, bentuk presisi, dan huruf yang bisa diperiksa. Pisahkan panel kontrol dari kanvas produksi.
- **Canvas 2D** untuk komposisi potongan ilustrasi, bayangan, dan sejumlah kecil partikel. **WebGL** untuk refraksi, kabut volumetrik, bidang lengkung, dan efek cahaya yang dihitung per piksel. **GSAP** mengendalikan waktu dan parameter bersama.
- **FFmpeg** untuk mengubah urutan frame menjadi video distribusi. Simpan sumber bersih agar setiap ukuran dapat diekspor langsung dari sumber.

### Daftar layer untuk adegan Serambi

| Urutan belakang ke depan | Sumber | Perlakuan |
|---|---|---|
| 00 Langit dan halaman | Gambar dasar tanpa objek depan | Bentangkan 8% melewati setiap sisi bila ada gerak kamera. Lengkapi area di balik objek. |
| 10 Serambi | Ilustrasi perspektif tetap | Kunci garis lurus dan titik hilang. Pisahkan masker jendela, lantai dan pantulan di bawah lis atap. |
| 20 Lampu | Masker SVG mengikuti kaca | Hubungkan jendela, pantulan, dan cahaya pada tiang. Aktifkan lampu kiri secara terpisah saat Chorus. |
| 30 Lantai | Shader pada bidang perspektif | Proyeksikan pantulan ke bidang lantai. Geser koordinat sampel dengan normal riak, kurangi distorsi ke arah jauh. |
| 40 Udara | Partikel prosedural | Gambar hanya di area luar atap. Redupkan di depan zona lirik. |
| 50 Bingkai dekat | Potongan transparan atau geometri | Tambahkan bayangan kontak tepat pada permukaan penerima. Hindari halo putih di tepi. |
| 60 Penyesuaian akhir | Kode | Batasi highlight, lembutkan tepi zona teks, tambahkan dither secukupnya sebelum kuantisasi. |
| 90 Simulasi lirik | HTML khusus pemeriksaan | Matikan saat ekspor. Pastikan video jualan tanpa teks contoh. Angka Countdown digambar pada kanvas terpisah dari simulasi lirik. |

### Prompt siap adaptasi untuk tahap produksi

Gunakan skill **imagegen** bawaan setelah produksi dimulai. Buat satu aset per permintaan. Cek dimensi sesungguhnya, profil warna, dan kanal alfa sebelum menerima hasil. Untuk edit, lampirkan hanya acuan milik sendiri yang sudah dipilih. Minta latar transparan asli untuk potongan. Salin versi terpilih ke penyimpanan proyek privat.

**A. Ilustrasi dasar**

Rincian bahan di bawah adalah ilustrasi penulisan prompt. Sesuaikan dengan pengamatan yang tercatat di panduan gaya.

```text
Use case: illustration-story
Asset type: wide clean background plate for a church projection loop, landscape 16:9 for a 3840 by 2160 composition.
An empty Indonesian veranda after tropical rain at blue hour, quiet painted realism.
View from under a roof, fixed eye-level camera, one clear vanishing point.
A straight timber post at left with a pegged joint, overlapping clay tile ends,
a shallow return under the eaves visible across the upper fifth of the image.
An unlit wall lantern on the left, a small unlit window near x 82%, y 20%.
A worn sill above wet stone slabs with narrow drainage grooves below.
Broad low-contrast garden silhouettes connect the shaded teal and ink blue center.
Keep the central lyric zone quiet and legible. Leave room for reflected light under the eaves.
Subtle dry brush edges, believable scale, restrained contrast. Extend the architecture
beyond the crop. Keep the floor free of bright reflections for later lighting.
No people, lettering, logos, rain streaks, glow, lens flare or watermark.
```

**B. Bahan untuk pantulan**

```text
Use case: stylized-concept
Asset type: seamless material reference, square, straight overhead view.
Fine roughness of rain-dark volcanic stone, subtle fine pits and shallow water film.
Neutral diffuse light, even edge-to-edge scale, low contrast, grayscale.
No perspective, cast shadows, objects, reflections, borders or text.
```

Periksa pengulangan tekstur pada susunan 3×3. Jika sambungan terlihat, gunakan potongan tengah sebagai bahan acuan dan bangun noise periodik lewat kode. Jangan menganggap keluaran otomatis bisa diulang atau berfungsi sebagai normal map fisik.

**C. Jalur khusus sekolah minggu**

```text
Use case: illustration-story
Asset type: single transparent cutout for an original felt puppet set.
One small handmade eight-point amber felt star, front view, soft visible wool fibers,
slightly uneven cream blanket stitches, tiny brass eyelet at the top for a thread.
Soft light from upper left. Show the entire shape with padding. Transparent background.
No thread, lettering, floor shadow, sticker outline, checkerboard or other objects.
```

Untuk seri anak, susun panggung dari kain, pasang poros di lubang bintang, lalu animasikan rotasi kecil seperti bandul. Hitung gerak bayangannya sesuai jarak ke papan. Buat benang dengan SVG. Pertahankan bentuk jahitan. Untuk seri Natal naratif, pilih adegan dan simbol bersama penanggung jawab pelayanan sebelum membuat aset. Hindari penggunaan motif budaya yang maknanya belum dipahami.

**Pemeriksaan seni** — Bandingkan pada ukuran kecil dan 100%. Tolak perspektif bengkok, arah bayangan ganda, teks semu, jahitan kabur, objek saling menembus, tangga warna, dan potongan tepi. Cek alfa di atas hitam dan putih. Gunakan geometri atau layer kedalaman untuk gerakan kamera. Jangan melenturkan seluruh lukisan untuk menyimulasikan perubahan perspektif.

**Catatan asal aset** — Simpan ID, sumber, versi prompt, tanggal, referensi milik sendiri, izin, suntingan manusia, dimensi, profil warna, dan hash file. Simpan gambar mentah serta bukti izin secara privat. Jangan memasukkan aset kompetitor, kunci API, atau data pembeli ke repositori publik.

## 4. Mesin gerak

### Struktur kerja yang disarankan

```text
studio/                         lingkungan produksi privat
  scenes/serambi/            scene.json, komposisi, shader, masker
  assets/serambi/            originals/, selected/, provenance.csv
  shared/                       jam, kamera, preset, seed, simulasi lirik
  tools/                        capture, encode, inspect, package
  builds/<versi>/<id>/<cue>/   frames/, qc/, master/, delivery/
  storefront/                   pratinjau, katalog, teks penawaran
```

Gunakan Node.js, GSAP, dan Chromium yang versinya dikunci di proyek. Simpan lockfile, versi browser, GPU atau renderer perangkat lunak, versi FFmpeg, dan hash sumber bersama catatan build. Muat aset secara lokal. Hindari dependensi CDN saat menangkap frame.

Contoh kontrak satu pekerjaan dalam `scene.json` untuk Verse. Koordinat kotak berbentuk `[kiri, atas, kanan, bawah]` dengan titik nol di kiri atas.

```json
{
  "id": "serambi",
  "revision": "v01",
  "cue": "02_Verse",
  "mode": "loop",
  "seed": 2711,
  "width": 3840,
  "height": 2160,
  "fps": 30,
  "seconds": 24,
  "lyricsBox": [0.15, 0.26, 0.85, 0.70],
  "lampCycles": 1,
  "rippleGroups": 1,
  "reflectionAmplitudeWidth": 0.005,
  "waveCycles": 2,
  "showGuides": false,
  "showLyrics": false
}
```

### Waktu yang bisa diulang persis

Untuk 24 detik pada 30 fps, `N = 720`. Simpan tepat frame **0 sampai 719**. Frame 720 adalah posisi awal periode berikutnya dan hanya dipakai untuk pemeriksaan. Jika memakai 29,97 fps, gunakan rasio 30000/1001, pilih jumlah frame bulat, lalu hitung durasi aktual dari jumlah tersebut.

Contoh logika waktu berikut mengasumsikan fungsi `drawScene` dan objek `scene` dari JSON sudah tersedia. Parameternya memakai profil loop aktif. GSAP menggerakkan fase secara linear. Adegan mengubah fase menjadi gerak melingkar. [Dokumentasi Timeline.seek](https://gsap.com/docs/v3/GSAP/Timeline/seek%28%29/) menjelaskan posisi waktu dan penekanan callback.

```js
const T = scene.seconds, fps = scene.fps, N = T * fps
const clock = { phase: 0 }
const timeline = gsap.timeline({ paused: true })
timeline.to(clock, { phase: 1, duration: T, ease: "none" }, 0)

function renderFrame(i) {
  if (!Number.isInteger(i) || i < 0 || i > N) throw new RangeError("frame")
  timeline.seek(i / fps, true)
  const angle = 2 * Math.PI * clock.phase
  drawScene({
    lamp: 1 + 0.03 * Math.sin(scene.lampCycles * angle),
    mistSample: [Math.cos(angle), Math.sin(angle)],
    reflectionOffsetPx: scene.width * scene.reflectionAmplitudeWidth * Math.sin(angle),
    rippleAt: x => Math.sin(2 * Math.PI * 4 * x - scene.waveCycles * angle + 0.7),
    phase: clock.phase
  })
}
```

- `rippleAt(x)` memakai x ternormalisasi pada material lantai. Gunakan untuk normal air di dalam masker. Terapkan `reflectionOffsetPx` hanya pada pantulan lunak di lis atap. Lihat [koreografi](rules/MOTION-DESIGN.md).
- Bangun daftar partikel sekali dari seed dan indeks stabil. Hindari `Math.random()`, `Date.now()`, akumulasi delta waktu, tween bebas, dan simulasi yang membutuhkan seluruh riwayat.
- Untuk hujan, hitung umur normal `u = fract(k × phase + offset)` dengan `k` bulat positif. Gunakan lintasan turun dengan percepatan wajar. Sembunyikan reset di balik batas gambar atau alpha nol dengan kurva lembut pada kedua ujung. Gunakan pergeseran fase per tetes.
- Untuk kabut, sampel noise 4D pada `(x, y, r cos θ, r sin θ)`. Untuk jejak cahaya, evaluasi posisi pada fase sebelumnya secara analitis dengan modulo positif. Jangan menggambar jejak menggunakan sisa piksel frame sebelumnya.
- Variasikan frekuensi 1, 2, dan 3 siklus per periode dengan fase awal berbeda. Hindari semua layer mencapai puncak bersamaan. Pada versi musikal 120 BPM, 12 birama 4/4 berdurasi 24 detik. Jangan menjanjikan sinkronisasi live tanpa sistem pemicu.
- Gunakan rumus fase periodik yang sama untuk Intro hingga Ending dengan panjang masing-masing. Pada Ending, pertahankan cahaya dan gerak halus melintasi sambungan N−1→0 (719→0 atau 1439→0). Serahkan fade terakhir kepada operator di aplikasi pemutar.

### Countdown yang mengikuti waktu video

Hitung waktu dari indeks frame master. Jam dibuat lewat teks kanvas, menggunakan font lokal berlisensi dengan angka tabular atau monospace. Kunci pusat dan lebar tanda titik dua agar jam tidak bergeser. Gunakan tinggi angka awal sekitar 340 px pada UHD. Uji pasangan angka terlebar. Semua klip lagu bersih dari teks. Hanya Countdown memuat angka permanen.

```js
function introFrameForCountdown(i, total = 9000, period = 720) {
  return ((i - total) % period + period) % period
}

function countdownLabel(i) {
  if (!Number.isInteger(i) || i < 0 || i >= 9000) throw new RangeError("frame")
  const left = 300 - Math.floor(i / 30)
  const pad = n => String(n).padStart(2, "0")
  return pad(Math.floor(left / 60)) + ":" + pad(left % 60)
}
```

| Frame | Label yang diharapkan |
|---|---|
| 0–29 | 05:00 |
| 30–59 | 04:59 |
| 7.200–7.229 | 01:00 |
| 7.230–7.259 | 00:59 |
| 8.970–8.999 | 00:01 |

Pada waktu 05:00 berlalu, klip selesai. Tidak ada satu detik ekstra untuk 00:00. Atur pemutar ke lanjut Intro atau siapkan operator untuk memicunya. Jalankan satu kali penuh sebelum ibadah untuk memastikan tidak tertahan di 00:01. Panggil `renderFrame(introFrameForCountdown(i))` dengan konfigurasi Intro sebelum menggambar jam dari `i` absolut. Fase latar setara `((i + 360) % 720) / 720`. Countdown mulai pada frame Intro 360. Tiga frame terakhir memakai 717–719 dan berlanjut ke Intro 0–2. Samakan posisi, arah gerak, laju, dan warna latar pada batas virtual frame 9.000 dengan frame 0 Intro. Redam layer yang berbeda menjelang perpindahan. Jangan mengulang komposit yang sudah berisi angka.

### Prosedur penangkapan offline

1. Buka halaman lokal di Chromium dengan dimensi target, skala perangkat 1, dan profil sRGB. Setel backing buffer kanvas sesuai dimensi output. Komposit akhir harus opak.
2. Tunggu font, decoding gambar, upload tekstur dan kompilasi shader. Hentikan pekerjaan bila ada aset gagal atau konteks WebGL hilang. Pastikan kontrol dan simulasi lirik berada di luar kanvas ekspor.
3. Gunakan pengendali Node seperti Playwright untuk memanggil fungsi per frame. Tunggu gambar selesai, baca kanvas segera dalam siklus gambar yang sama atau baca framebuffer khusus. Balik sumbu Y satu kali bila memakai pembacaan piksel WebGL mentah.
4. Simpan PNG sRGB tanpa kehilangan kualitas, berurutan `000000.png` hingga `000719.png` untuk loop 24 detik, `001439.png` untuk Ending 48 detik bila dipilih, atau `008999.png` untuk Countdown. Tunggu penulisan selesai sebelum maju. Rekam hash konfigurasi dan versi aset. Lanjutkan pekerjaan terputus hanya bila hash cocok.
5. Periksa urutan acak, misalnya 350 → 1 → 350. Hasil 350 harus sama di lingkungan yang sama. Khusus loop, periksa juga fase 0 dan 1 tanpa memasukkan frame tes ke folder ekspor. Kerjakan satu video per folder bersih.
6. Setelah produksi disetujui, mulai dengan delapan posisi merata dari Verse dan Chorus, kemudian uji kedua loop penuh di 4K. Satu urutan 720 frame UHD setara 23,89 GB RGBA mentah. Countdown sendiri mencapai 298,60 GB sebelum kompresi. Ukuran PNG aktual berbeda. Untuk ruang terbatas, proses per cue atau alirkan frame berurutan ke FFmpeg melalui pipe dengan backpressure. Jangan menyimpan semua frame di RAM.

## 5. Ekspor

**Target untuk ketujuh video** — MP4 H.264, 3840×2160 progresif, piksel persegi, 30 fps konstan, YUV 4:2:0 8-bit, BT.709 rentang terbatas, tanpa audio. Pertahankan ukuran buffer UHD asli dari komposisi sampai encode. Cek ukuran efektif setiap potongan foto atau ilustrasi pada pembesaran maksimum. Buat ulang bagian yang lunak, gunakan detail prosedural atau pecah menjadi beberapa aset bila gambar tunggal terlalu kecil.

### Periksa kemampuan mesin

```bash
ffmpeg -version
ffmpeg -hide_banner -encoders | grep -E 'libx264|libopenh264|prores_ks'
ffmpeg -hide_banner -filters | grep zscale
ffmpeg -hide_banner -h filter=zscale
ffprobe -version
```

Pada pemeriksaan awal, FFmpeg 9.0.2 di mesin kerja mencantumkan `libopenh264` dan `zscale`. Encoder `libx264` tidak tercantum. Contoh berikut memprioritaskan x264 bila tersedia dan menyediakan pengaturan terpisah untuk OpenH264. Daftar encoder belum membuktikan kemampuan menjalankan encode. Lakukan uji singkat sebelum antrean produksi. Jika kedua encoder gagal, gunakan build FFmpeg tepercaya yang memuat encoder yang dituju dan catat versinya.

### Contoh perintah untuk tahap produksi

Jalankan kelak di Bash dari folder satu cue dengan subfolder `frames/`. Gunakan folder berbeda untuk setiap kandidat uji. Tetapkan `ending_seconds` dan `profile` dari keputusan di [laporan QA](templates/QA-REPORT.md). Isi `cue` sesuai nama di tabel berkas. Pastikan jumlah dan urutan PNG cocok sebelum encode. Contoh hanya untuk input PNG **RGB sRGB opak, full range, 3840×2160**. Verifikasi profil sebelum memakai transformasi ini. Jika sumber sudah BT.709, sesuaikan transformasi agar tidak mengubah gamma dua kali.

```bash
set -euo pipefail
cue="02_Verse"
ending_seconds=24
profile=A
case "$ending_seconds" in
  24|48) ;;
  *) exit 2 ;;
esac
case "$cue" in
  00_Countdown) frames=9000; mode=Once ;;
  01_Intro|02_Verse|03_Chorus|04_Interlude|05_Bridge) frames=720; mode=Loop ;;
  06_Ending) frames=$((ending_seconds * 30)); mode=Loop ;;
  *) exit 2 ;;
esac
out="SH_${cue}_${mode}_4K30_v01.mp4"
encoders="$(ffmpeg -hide_banner -encoders 2>/dev/null)"
if grep -qw libx264 <<<"$encoders"; then
  enc=(-c:v libx264 -preset slow -crf 16 -maxrate 55M -bufsize 110M -g 60 -pix_fmt yuv420p)
elif grep -qw libopenh264 <<<"$encoders"; then
  enc=(-c:v libopenh264 -rc_mode bitrate -b:v 45M -g 60 -allow_skip_frames 0 -pix_fmt yuv420p)
else
  echo "Encoder H.264 belum tersedia" >&2
  exit 1
fi
case "$profile" in
  A) input_trc=iec61966-2-1 ;;
  B) input_trc=bt709 ;;
  *) exit 2 ;;
esac
vf="format=gbrp,zscale=matrixin=gbr:primariesin=bt709:transferin=${input_trc}:rangein=full:matrix=bt709:primaries=bt709:transfer=bt709:range=limited:dither=error_diffusion,format=yuv420p,setsar=1"
ffmpeg -n -v warning -xerror -framerate 30 -start_number 0 -i 'frames/%06d.png' \
  -map 0:v:0 -frames:v "$frames" -vf "$vf" "${enc[@]}" -fps_mode cfr \
  -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv \
  -an -movflags +faststart "$out"
```

Sebelum menerapkan profil ke seluruh paket, lakukan [perbandingan transfer A/B](rules/LIGHTING.md#kalibrasi-ab-sebelum-produksi-massal). Kandidat A mengonversi transfer sRGB ke BT.709. Kandidat B mempertahankan nilai kode sebagai eksperimen kompatibilitas. Pilih berdasarkan keluaran pemutar sasaran, dokumentasikan hasil lalu kunci satu profil.

CRF 16 dan 45 Mbit/s adalah titik awal dua metode berbeda. Untuk x264, batas VBV awal 55 Mbit/s dengan buffer 110 Mbit perlu diuji pada laptop sasaran. Ukur puncak bitrate kedua encoder pada bagian dengan hujan terpadat. Pilih berdasarkan kualitas gradasi, detail, laju baca laptop dan ukuran hasil. Filter melakukan konversi warna, sedangkan tag memberi informasi ke pemutar. Uji tangga abu-abu dan biru `#0B1627` pada pemutar sasaran. Jika bayangan berubah, cek interpretasi transfer, rentang, dan pengaturan keluaran aplikasi sebelum mengubah grading. Dither di tahap akhir tidak dapat memulihkan detail yang sudah hilang di kanvas 8-bit.

Periksa ketajaman komposisi UHD pada 100%. Untuk LED ultrawide, ubah kamera dan posisi elemen mengikuti peta layar. Hindari meregangkan HD atau menjual upscale sebagai detail 4K asli. Jika diminta ProRes 422, ekspor dari sumber bersih dengan format piksel 10-bit yang sesuai. Konversi dari gambar 8-bit tetap membawa keterbatasan sumber.

**Resolume** — Sediakan petunjuk [konversi memakai Alley](https://resolume.com/support/conversion-with-alley). Masukkan klip, pilih Convert, gunakan DXV tanpa alfa untuk latar opak, pertahankan resolusi dan frame rate, tentukan folder hasil, lalu antrekan dan periksa playback. Mengganti ekstensi file saja tidak mengubah codec. Pastikan ruang simpan mencukupi.

Rujukan teknis untuk implementasi — [image2 dan MP4](https://ffmpeg.org/ffmpeg-formats.html#image2-1), [filter zscale](https://ffmpeg.org/ffmpeg-filters.html#zscale), [encoder FFmpeg](https://ffmpeg.org/ffmpeg-codecs.html), dan [ffprobe](https://ffmpeg.org/ffprobe.html).

## 6. Pengujian

### Pemeriksaan file dan loop

```bash
ffprobe -v error -count_frames \
  -show_entries stream=index,time_base,codec_type,codec_name,width,height,pix_fmt,sample_aspect_ratio,field_order,avg_frame_rate,r_frame_rate,nb_read_frames,duration,color_space,color_transfer,color_primaries,color_range:format=duration,size \
  -of json "$out"
ffprobe -v error -select_streams v:0 -show_frames \
  -show_entries frame=best_effort_timestamp_time,key_frame,pict_type -of json "$out" > frames-qa.json
ffmpeg -v error -xerror -i "$out" -map 0:v:0 -f null -
```

| Pemeriksaan | Syarat lulus internal | Jika gagal |
|---|---|---|
| Struktur | Satu stream H.264, tanpa audio, dimensi target, SAR 1:1, progresif, yuv420p, tag BT.709 dan rentang tv, tanpa error decode | Perbaiki profil dan ekspor ulang dari sumber |
| Waktu | 30/1 untuk semua video. Cocokkan 720, 1.440 jika Ending panjang dipilih, atau 9.000 frame dengan tabel bagian 2. Periksa timestamp tiap frame berurutan naik sekitar 0,033333 detik dengan toleransi satu tick timebase | Cari frame hilang atau ganda di sumber. Jangan menutupi kesalahan dengan interpolasi |
| Periodisitas enam loop | Keadaan analitis t=0 dan t=T sama dalam toleransi numerik. Arah dan laju gerak juga berlanjut | Periksa fase, seed, satuan waktu, dan reset partikel |
| Sambungan enam loop MP4 | Bandingkan sambungan N−1→0 di sumber dan MP4 secara terpisah. Kelompokkan pasangan MP4 sesuai keyframe aktual menurut [aturan QA](rules/QA.md#2-sambungan-enam-loop). Cek per area bergerak | Putar tiga kali dan langkah per frame melewati batas. Selidiki jeda saat nilai mendekati nol padahal tetangganya bergerak |
| Mutu visual | Tidak ada pita warna mencolok, blok, halo, tepi kosong, moiré, tekstur merayap, gambar membeku, atau lonjakan cahaya | Perbaiki sumber atau kurangi detail yang terlalu halus. Bandingkan dua setelan kompresi pada lokasi sama |

**Pemeriksaan Countdown dan Ending** — Putar Countdown tanpa seek dari awal hingga masuk Intro. Bandingkan setiap pergantian detik dengan rumus di bagian 4 dan periksa apakah angka terpotong, bergeser, atau tertinggal ketika diputar pada perangkat sasaran. Masuk ke Ending dari Bridge dan Chorus. Putar Ending minimal tiga siklus tanpa dissolve di sambungan. Uji juga keluar pada detik 127 ke Chorus dalam sesi terpisah. Pastikan tidak ada redup mendadak, hentakan, atau jeda.

Ambang 1,5× P95 per kelompok adalah peringatan untuk ditinjau. Bila semua selisih amat kecil, gunakan penilaian visual dan periksa gerak lokal. Kesamaan piksel antara frame terakhir yang dikirim dan frame pertama dapat menunjukkan duplikasi. Loop juga bisa tersendat karena pemutar berhenti saat membuka file ulang. Bandingkan di dua pemutar untuk mengisolasi penyebabnya.

### Uji lirik dan panggung

1. Tempatkan dua dan empat baris teks putih, termasuk contoh bilingual, dalam zona x=15–85%, y=26–70% dari atas. Coba tinggi font 128 dan 168 px pada UHD. Untuk versi lower third, buat tata letak kedua di y=68–88% dan uji ulang sebelum menjanjikannya.
2. Gunakan teks simulasi buatan sendiri, misalnya “Di tengah hujan kami berkumpul” dan “Together we sing in the rain”. Ukur posisi huruf sebenarnya dengan font yang dipakai operator. Periksa baris terpanjang, jarak baris, dan area tertutup kepala pemain.
3. Ambil frame hasil decode dengan konversi BT.709 limited ke sRGB yang benar. Hitung luminans relatif dari RGB sRGB yang dilinearkan, `L = 0.2126R + 0.7152G + 0.0722B`. Untuk teks putih penuh, target internal `1.05 / (L_latar + 0.05) ≥ 4.5` berarti `L_latar ≤ 0.1833`. Uji piksel paling terang di bawah masker huruf pada **setiap frame**. Catat juga peta titik terang di seluruh zona agar aman ketika kata berganti.
4. Jika gagal, pindahkan sumber cahaya atau kurangi intensitas setempat dengan masker luas yang tepinya lembut. Periksa kembali MP4 termasuk Verse↔Chorus, Interlude→Bridge, Bridge→Chorus dan Chorus→Ending. Hindari strobe, kilatan merah jenuh dan pulsa terang satu layar. Tolak versi yang menimbulkan kedipan mengganggu.
5. Uji [kontras ruang](rules/STAGE-SIMULATION.md#perkiraan-kontras-ruang) untuk a=0,05 dan 0,20 secara terpisah dari target digital. Ukur [perubahan luminans](rules/LIGHTING.md#pergantian-energi) pada cut dan dissolve.
6. Gunakan [pedoman kontras W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) dan [pedoman kilatan](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) sebagai acuan desain. Angka digital tidak menjamin keterbacaan proyektor di ruangan terang. Untuk klaim ruang nyata, duduk di baris belakang dan baca saat musik berjalan. Perhatikan Verse selama 10 detik tanpa teks. Jika gerak tidak terlihat setelah proyeksi, perluas bidang pantulan dan naikkan amplitudo sedikit demi sedikit lalu ulangi uji kontras.

### Uji bersama operator

Uji satu sesi 30 menit pada laptop kelas sasaran. Putar dari penyimpanan lokal, aktifkan pengulangan hanya pada enam loop, acak pergantian termasuk Ending, lalu uji Countdown sekali putar. Coba aplikasi yang akan disebut di toko, misalnya ProPresenter, EasyWorship, OBS, atau Resolume. Catat aplikasi dan versi, sistem operasi, GPU, resolusi keluaran, dropped frames, warna hitam, kelancaran cue, dan gangguan. Untuk klaim terkait, uji proyektor dengan lampu ruangan atau LED melalui kamera siaran. Batasi klaim kompatibilitas pada kombinasi yang sudah lulus.

Lakukan [tes wajib dan tes bersyarat](rules/QA.md#5-keputusan-akhir). Untuk pilot yang lebih luas, ajak tiga operator mencoba tanpa arahan lisan. Minta mereka menemukan Verse, beralih ke Chorus, mengulang Bridge, lalu menutup dengan Ending. Target awal setiap orang dapat memulai dalam dua menit tanpa salah memilih klip. Catat lokasi mereka berhenti, kemudian perbaiki nama file, panduan, atau visual. Simpan tabel hasil per versi.

| ID / hash | Perangkat dan aplikasi | Frame dan warna | Sambungan | Kontras terburuk dan frame | Pergantian | Keputusan |
|---|---|---|---|---|---|---|
| 02 Verse v01 | Belum diuji | — | — | — | — | Menunggu produksi |

## 7. Paket pembeli

### Isi ZIP

```text
Sesudah-Hujan_4K_v01/
  BACA-DULU.txt
  LISENSI.txt
  SHA256SUMS.txt
  Video/
    SH_00_Countdown_Once_4K30_v01.mp4
    SH_01_Intro_Loop_4K30_v01.mp4
    SH_02_Verse_Loop_4K30_v01.mp4
    SH_03_Chorus_Loop_4K30_v01.mp4
    SH_04_Interlude_Loop_4K30_v01.mp4
    SH_05_Bridge_Loop_4K30_v01.mp4
    SH_06_Ending_Loop_4K30_v01.mp4
```

Ketujuh MP4 adalah isi video lengkap. Tiga berkas teks mendampingi operator. Simpan trailer, sampel toko, materi promosi, prompt, source code, gambar mentah, dan hasil pemeriksaan di luar ZIP pembeli. Sebelum mengemas, cocokkan daftar nama dengan tujuh baris di atas. Buat checksum untuk video dan kedua panduan, kemas ZIP tanpa kompresi tambahan untuk MP4, lalu ekstrak ke folder kosong dan jalankan `sha256sum -c SHA256SUMS.txt` dari akar hasil ekstraksi. Uji nama dan jalur di Windows serta macOS.

**Contoh isi BACA-DULU**

> Ekstrak semua file ke penyimpanan lokal. Impor tujuh video dalam urutan nomor. Aktifkan Loop untuk 01–06. Matikan Loop hanya pada 00. Siapkan 01 sebelum memulai 00 lima menit menjelang ibadah. Pindah langsung ke 01 tanpa fade pada detik ke-300. Untuk perpindahan antarbagian lagu, coba dissolve 1,2 detik. Pasang lirik di atas video 01–06. Tahan 02 saat pemimpin berbicara. Biarkan 06 berulang selama penutup. Saat ada aba-aba, pindah ke visual berikutnya atau lakukan fade manual. Uji playback UHD dan perpindahan di komputer yang akan dipakai. Jika macet, periksa dukungan dekode H.264 4K, ruang disk, dan kebutuhan transkode aplikasi. Hubungi [kontak dukungan] dengan nama file, versi aplikasi, dan gejala.

### Ukuran dan distribusi

Perkiraan ukuran desimal dalam MB = durasi detik × bitrate rata-rata Mbit/s ÷ 8. Pada **rata-rata** 45 Mbit/s, satu loop sekitar 135 MB, enam loop 810 MB, Countdown 1.687,5 MB, dan total sekitar **2,50 GB**. Untuk Ending 48 detik, estimasi file 06 menjadi 270 MB dan total sekitar 2,63 GB. Angka ini hanya untuk perencanaan kapasitas. CRF menghasilkan bitrate variabel. Ukur ZIP sesungguhnya dan cantumkan ruang untuk arsip serta hasil ekstraksi.

Periksa batas per file, total file, penyimpanan, masa berlaku, serta jumlah unduhan di akun Mayar. Bila satu arsip terlalu besar, gunakan dua arsip mandiri dalam pembelian yang sama jika didukung, satu untuk lagu dan satu untuk Countdown. Jika Countdown sendiri melampaui batas, uji bitrate lebih rendah yang tetap lulus QA atau gunakan pengiriman privat yang didukung platform. Pertahankan resolusi dan jumlah video. Jangan membuka tautan berbayar ke publik.

### Ketentuan penggunaan yang diusulkan

Tentukan kebijakan tertulis sebelum menerbitkan. Contoh ruang lingkup untuk dibahas dengan pemilik produk dan ditinjau sesuai kebutuhan hukum setempat.

- Satu lisensi untuk satu lokasi gereja. Izinkan tim internal menyalin ke perangkat pelayanan, mengubah format untuk playback, menayangkan di tempat, dan menyertakan visual dalam rekaman atau siaran ibadah gereja.
- Jelaskan cakupan cabang lain, acara lintas gereja, masa berlaku, akses ulang, dukungan, serta aturan pembaruan dan pengembalian dana. Larang distribusi file mandiri, penjualan ulang, dan unggahan stok. Pisahkan hak lagu, lirik, dan musik promosi.
- Periksa ketentuan yang berlaku untuk akun pembuat, termasuk [ketentuan OpenAI](https://openai.com/policies/terms-of-use/), [lisensi GSAP](https://gsap.com/community/standard-license/), font, dan setiap aset luar. Catat bagian yang dibantu AI dan kontribusi kreatif manusia. Hindari janji eksklusivitas. Produk yang dikirim adalah media jadi. Evaluasi lisensi lagi bila kelak menjual alat editor atau source code.

## 8. Penjualan di Mayar

[Halaman produk digital Mayar](https://mayar.id/produk-digital) menjelaskan dukungan ZIP dan video, pengiriman akses otomatis setelah pembayaran terkonfirmasi, serta pengaturan masa berlaku dan batas unduh. Verifikasi opsi, biaya, dan limit yang berlaku di dashboard ketika siap menjual.

### Siapkan materi penjualan terpisah

1. Buat sampul dari frame Chorus dengan judul dan label “7 video · 4K UHD · Countdown 5 menit”. Tampilkan tujuh thumbnail berurutan beserta label Loop atau Sekali Putar. Jangan memasukkan watermark ke file pembeli.
2. Susun trailer 40 detik. Detik 0–5 memperlihatkan jam berjalan, 5–11 Intro, 11–18 Verse dengan contoh lirik, 18–25 Chorus dengan lirik tetap di posisi sama, 25–30 Interlude, 30–35 Bridge, dan 35–40 Ending. Sebutkan bahwa trailer berisi potongan. Gunakan suara hanya jika memiliki izin yang sesuai.
3. Untuk uji perangkat, tawarkan cuplikan gratis 4K terpisah dari produk berbayar. Pertahankan codec dan fps, sertakan area gelap dan terang. Jika hanya cuplikan pendek, jangan melabelinya sebagai loop mulus. Untuk membuktikan sambungan, tampilkan dua putaran Verse berturut-turut tanpa potongan pada pratinjau.
4. Bila ada bukti penggunaan di ruangan nyata, minta izin sebelum menampilkan dokumentasi gereja atau wajah jemaat. Jangan menyebut gereja sebagai pelanggan tanpa persetujuan.

### Draf penawaran untuk digunakan sesudah lulus uji

Jika Ending 48 detik terpilih, sesuaikan jumlah per durasi mengikuti [panduan distribusi](rules/DELIVERY.md).

> **Sesudah Hujan — 7 video ibadah 4K UHD**
>
> Dari lima menit sebelum ibadah hingga nada terakhir, cahaya hangat di serambi membantu tim multimedia mengikuti alur lagu. Ulangi Intro, Verse, Chorus, Interlude, Bridge, dan Ending sesuai arahan pemimpin. Ending tetap bergerak lembut selama doa penutup.
>
> Termasuk 6 seamless loop masing-masing 24 detik dan 1 Countdown 05:00. Semua MP4 H.264 3840×2160, 30 fps, tanpa audio. Enam video lagu bersih dari lirik dan watermark. Countdown memuat angka. Ilustrasi dibuat dengan bantuan AI, dengan komposisi dan animasi yang dirancang untuk paket ini.
>
> Unduhan [ukuran aktual]. Lisensi [cakupan final]. Teruji di [perangkat, aplikasi dan kondisi ruang yang lulus]. Coba sampel UHD sebelum membeli. Panduan Bahasa Indonesia disertakan. Bantuan melalui [kontak resmi].

**Hipotesis harga awal** — Uji Rp149.000 untuk satu lokasi setelah pilot berhasil. Nilai jual yang perlu dibuktikan ialah kesiapan tujuh bagian dalam satu ibadah. Tanyakan kepada operator apakah Countdown, pergantian antarbagian, dan waktu penyiapan cukup bernilai pada harga tersebut. Hitung pendapatan bersih per transaksi setelah biaya aktual dan biaya dukungan. Bagi biaya produksi dengan margin kontribusi positif, lalu bulatkan ke atas untuk mengetahui jumlah pembelian menuju impas. Jangan menganggap harga pesaing sebagai bukti permintaan.

### Urutan rilis dan pemeliharaan

- [ ] Buat draf Produk Digital, masukkan nama, harga, sampul, trailer, spesifikasi, isi, lisensi, kontak, dan berkas final. Hapus semua placeholder. Pisahkan sampel gratis dari akses berbayar.
- [ ] Pastikan halaman mudah dibaca dari ponsel. Sebutkan ukuran nyata, kebutuhan perangkat UHD, durasi, mode putar dan cara menerima file sebelum pembeli checkout.
- [ ] Uji jalur pembeli dengan fasilitas tes yang tersedia dan data yang diizinkan. Periksa checkout, konfirmasi, akses unduh, portal, ekstraksi, checksum, playback, dan cara meminta bantuan. Jangan menganggap tes gratis sudah membuktikan transaksi berbayar.
- [ ] Blokir rilis jika ada jumlah atau resolusi salah, file rusak, teks sulit dibaca, timer meleset, sambungan terlihat, hak penggunaan belum jelas, atau tautan gagal. Terbitkan hanya setelah penanggung jawab menyetujui produk final.
- [ ] Pantau 7 dan 30 hari setelah rilis. Catat kunjungan, unduhan sampel, pembelian, masalah playback per aplikasi, dan keluhan berulang. Gunakan data agregat dan catat sumber angka. Prioritaskan perbaikan yang menghambat ibadah.
- [ ] Untuk revisi, naikkan versi, ulangi pengujian pada file yang berubah dan transisi terkait, buat ulang checksum, simpan catatan perubahan, lalu cek akses pembeli lama sebelum mengganti distribusi. Simpan salinan versi sebelumnya secara privat untuk pemulihan.

**Langkah pertama setelah produksi disetujui** — Finalkan brief, buat satu ilustrasi dasar serambi, dan uji pasangan Verse–Chorus di layar target. Simpan hasil uji sebelum memperluas ke lima video lainnya.
