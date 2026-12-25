# Teknik — resep efek yang sudah teruji

Semua resep dinyatakan generik; angka adalah titik awal yang terbukti enak,
bukan hukum. Font, warna, dan konten selalu milik brand user. Kode dan menu
lengkap ada di file detail di akhir dokumen ini; di sini aturan dan angkanya.

## 1. Tipografi hidup — resep yang berhasil vs yang gagal

Kaku: KAPITAL SEMUA, font lebar 800, selalu tengah, stagger sama, tanpa
penekanan/variasi ukuran. Hidup: sentence case 500, SATU kata kunci
ditekankan, tanda baca terpisah menyusul, ukuran/arah bergantian, teks
dekat objeknya, gelap–terang bergantian.

> Pill biru mengembang + sparkle adalah TANDA TANGAN satu proyek, bukan
> aturan; aturannya hanya kalimat punya penekanan. Sorotan OPSIONAL (bisa
> redup → penuh, ukuran, jeda, ikon di samping kata); bila dipakai bentuknya
> dari style brief, konsisten, tak wajib tiap kalimat, ornamen opsional dari
> bentuk brand. Pill + bintang sama di dua proyek = menyalin kulit.

Menu penekanan (pilih satu per video; `tanpa` sah): `tanpa` (redup → penuh,
ukuran, jeda, ikon di samping kata), `pill` (blok mengembang dari kiri),
`under` (garis bawah menggambar), `marker` (coretan stabilo miring),
`box` (kotak garis tipis keliling), `color` (hanya warna kata), `strike`
(coret lalu kata pengganti). Rasa, kecocokan, CSS, markup, dan JS
(`inUp`/`inLeft`/`outUp`/`outLeft`/`mark`/`popDot`) ada di detail tipografi.

Urutan satu kalimat bersorotan: `inUp(ch)` → 0,4–0,6 dtk kemudian
`mark(hl)` → `popDot(txt2)` 0,25 dtk setelahnya, HANYA bila kalimatnya
memang bertanda baca. Tanpa sorotan: pintu teks saja; hapus span `.hl`, dan
hapus `.txt2` bila kalimat tidak bertanda baca (default judul dan klaim).

**Aturan keras tipografi:**
1. Sentence case, bobot 500–600. KAPITAL SEMUA + bobot 800 + font lebar
   hanya untuk SATU adegan penekanan, bukan semua.
2. Sorotan kata OPSIONAL, diputuskan di style brief, bukan bawaan. Bila
   dipakai: satu bentuk per video, tidak wajib di setiap kalimat, berbeda
   dari proyek sebelumnya; ornamen tidak default. Bila tidak: penekanan dari
   urutan kata, ukuran/bobot, redup → penuh, jeda, atau objek di samping
   kata. Yang ditolak tetap kalimat datar tanpa penekanan apa pun.
3. Dua adegan berturut-turut tidak boleh sama dalam ukuran (sm/md/lg/xl),
   arah masuk (inUp/inLeft), dan posisi (tengah / dekat objek / kiri-atas).
4. Kalimat panjang dipecah dua baris dengan bobot berbeda (500 lalu 600),
   atau baris kedua jadi `.txt2` yang pop menyusul.
5. Judul, klaim, dan frase pendek DEFAULT TANPA TITIK (terutama ≤ 4 kata
   atau satu baris). Tanda baca hanya bila mengubah arti atau irama: `?`
   untuk pertanyaan sungguhan, titik untuk gaya dua kalimat pendek
   berturut-turut yang disengaja, `!` sangat jarang. Diputuskan sekali di
   style brief dan konsisten; bila dipakai, tanda baca elemen terpisah yang
   muncul terakhir (`.txt2` + `popDot`) — jangan menambah titik hanya
   karena resepnya punya `popDot`.
6. Teks yang menempel pada objek (mockup, kartu) diposisikan di sisinya
   (`.pos` + left/top), bukan dipaksa ke tengah di atas objek.

## 1b. Kontras: latar tunduk pada teks

Kegagalan contoh: 96 batang cahaya putih dengan bloom aditif lebih terang
daripada judulnya → huruf putih kehilangan tepi, latar ramai tanpa kontras.

- **Kantong teks**: di area teks, luminance latar ≤ 25 % (gelap) untuk teks
  putih, atau ≥ 80 % (terang) untuk teks ink. Bila latar ramai, letakkan
  `.pocket` (radial-gradient gelap 55 % → transparan) di bawah teks dan
  nyalakan bersama teksnya.
- **Elemen latar apa pun** (partikel, bentuk, tekstur, garis): warna dari
  palet sisi GELAP (bukan putih), opacity ≤ .35 di dalam kantong teks,
  elemen terang yang terlihat ≤ 40, ukuran kecil. Bloom threshold tinggi
  (resep §7: .52) dan hanya untuk objek, bukan lapisan latar.
- **Uji cepat**: potret frame saat judul penuh, ubah ke grayscale; kalau ada
  bagian latar seterang huruf, latar terlalu ramai. Kalau semua teks
  disembunyikan latar harus terasa TENANG, bukan "menarik".
- **Irama gelap–terang**: selang-seling adegan gelap dan terang (mis. kartu
  "kertas" terang dengan teks ink) — kontras antar adegan lebih kuat
  daripada efek apa pun di dalam adegan.

## 2. Motion blur berarah — `feGaussianBlur` SVG

`filter: blur()` CSS mengabur ke segala arah → terlihat "tidak fokus".
Motion blur mengabur SEARAH gerak: `feGaussianBlur` menerima
`stdDeviation="x y"` terpisah (horizontal: `${v} ${v*0.08}`). Tween 30→0
saat masuk, 0→50 saat keluar, sumbu ikut arah gerak; kotaknya dilebarkan
(x/y -70 %, width/height 240 %) supaya ekor tidak terpotong. Pasang filter
saat tween mulai, LEPAS saat selesai (`filter:'none'`) — elemen yang terus
memakai filter SVG dirasterisasi ulang tiap frame, mahal. Kode di detail kamera.

## 3. Kamera: push-through (opsional, termotivasi)

Satu transisi dari menu §4c, jatah ±1 per video, hanya bila ada alasan
(§4b), bukan transisi antar semua segmen. Tiga langkah pada rig `#world`
(kode `camThrough` di detail kamera): dorong MASUK ke teks yang pergi
(`power2.in` = makin cepat), cut, tarik MUNDUR dari teks baru yang lahir
oversized (`power3.out`). Lompatan scale di titik cut tidak terlihat karena
terjadi saat frame kosong / tertutup light leak — sengaja, ini teknik
filmnya. `transformOrigin` menunjuk POSISI TEKS (tengah untuk hero;
~'50% 22%' untuk teks di atas) — zoom harus menuju subjek. Sinkron dengan
kamera WebGL (`camZ`) menambah kedalaman, tapi rig DOM yang membawa
perasaan "kamera".

## 3b. Ukuran shot — kamera ke elemen (supaya tidak statis)

"Zoom in-out" berarti **pergantian ukuran shot**: mendekat ke elemen yang
sedang bercerita, lalu mundur. Napas beberapa persen (§4b) lapisan dasar,
bukan jawaban bila video statis. Skala dari ukuran elemen, bukan angka tetap:
**wide** (seluruh komposisi), **medium close-up** (elemen + sedikit konteks,
target 1/3–1/2 frame), **close-up** (elemen/detail mengisi sebagian besar
frame; penekanan, aksi, detail kecil).

Fokus = pusat elemen yang *sedang* bercerita (teks baru, benda tiba, tombol
diklik, detail disebut kalimat) — kamera menyambut, bukan mengejar. Pola:
dekat A → wide saat komposisi butuh seluruh frame → dekat B; dua shot
seukuran berturut-turut datar. Dua tempo: perpindahan shot ringkas ease
in-out, push pelan sine saat menahan (termasuk penutup logo/CTA). Di cut
boleh langsung close-up; video boleh dibuka close-up. Jangan bolak-balik
lebih cepat dari pembaca sempat membaca; teks muncul setelah kamera tiba.

Rig `CAM`/`shot()`/`cutTo()`/`frameOn()`/`applyCam()` di detail kamera.
Satu sistem skala per pembungkus: dengan `shot()` jangan men-tween `scale`
`#world` dari `breathe()`/push-through, tumpuk napas di `applyCam` (starter
explainer: `look()` = shot, `home()` = wide). Latar overscan lebih luas dari
frame. Label/caption/UI layar di HUD luar rig; kamera lokal per babak dan
getaran impact di pembungkus terpisah boleh. Periksa puncak shot: teks tak
terpotong, tepi dunia tak tersingkap, raster ≥ skala × ukuran tampil.

## 4. Pan 3D menyusur kalimat

Untuk 1 (maks 2) segmen istimewa: satu kalimat LEBIH LEBAR dari frame,
kamera menyusurinya, tiap kata bangun saat dilewati (kode di detail kamera:
`xPercent` -6 → -94 dan `rotateY` 10° → -10° selama 2,9 dtk, parent
`perspective`). Kata di DEPAN kamera redup (~20 %) menunggu, kata yang
sudah dilewati tetap terang; `rotateY` berayun (bukan statis) supaya
terasa dolly melengkung; kamera WebGL ikut geser `camX` searah untuk
paralaks latar.

## 4b. Transisi antar adegan — hierarki yang benar

Murahan: whip translasi (gap hitam, "pindah halaman") dan spin/yaw/roll
kejut (bahasa preset editor, bukan motion design). Urutan yang benar:

1. **Kamera bernapas** (selalu): drift zoom `sine.inOut` ±4–5 % per adegan,
   arah bergantian, dirantai tanpa lompatan, tak pernah diam/menyentak.
   Lapisan dasar saja, bukan "zoom in-out" (§3b).
2. **Koreografi beririsan**: elemen lama keluar cepat (`power2.in`, blur
   berarah) SAMBIL elemen baru masuk — irisan waktunya yang menghidupkan.
3. **Object wipe**: ornamen brand menyapu DEKAT lensa menutup frame di cut,
   adegan berganti di baliknya. z ≈ (camZ - 3), scale ~2× tinggi frame pada
   jarak itu, diagonal `power1.inOut` ~1 dtk, puncak skala di cut, arah
   bergantian. Tween lama menulis properti yang sama membunuh wipe — cek
   overlap. Hanya objek bermakna berkedalaman (§4c), maks dua kali.
4. **Zoom termotivasi**: push-through transisi ±1/video hanya beralasan
   (menyelam ke layar mockup, lubang logo). Zoom ke area UI yang diklik
   bahasa demo, tidak dihitung jatah (§8).

Element-driven exit juga bagus: elemen lama terbang MELEWATI lensa (scale
~2.2 + blur + stagger), kamera menyusul halus tanpa lompatan.

### 4c. Menu transisi — bukan balok persegi yang menyapu

Balok datar raksasa melintas miring terasa aneh, murah, mudah terulang;
yang berhasil memakai kedalaman. Menu (tabel di detail transisi):
1 push-through 3D (lapisan `translateZ`, perspective 1400px), 2 kartu/objek
berputar masuk (`rotateY` −35° → 0), 3 objek berKETEBALAN melewati lensa
(1 → 2,5×, blur berarah), 4 sapuan cahaya menutup 40–60 % frame di cut,
5 mask reveal bentuk brand, 6 whip blur berarah (120–200 px, blur 18 px,
0,3 dtk, arah berganti), 7 rack focus, 8 koreografi beririsan tanpa cut,
9 ganti latar di balik #1–#5. Minimal DUA jenis per video, SATU
berkedalaman, wipe maks dua kali. Ditolak default: balok datar penuh frame,
garis tipis menyapu, satu jenis di semua cut. Transisi tanpa cut dibawa
objek (benda adegan baru menjadi wipe, keluar dari layar, match cut bentuk
+ ganti gaya render, tarik mundur menyingkap tujuan, tangan penjemput,
menembus simbol, parade mendorong, putar tipis → kartu warna membuka,
halaman naik bertumpuk, titik tumbuh, wadah mekar/menyusut, hasil menjauh
jadi kalimat, zoom ke potongan UI, meredup lalu berganti, hapus-ketik) di
`opener-konsep.md` → "Menu transisi yang dibawa benda". Medan warna palet yang MENJADI latar babak berikutnya (logo
tetap, berbalik warna di garis medan) bukan balok dekoratif: boleh, maks
dua kali.

## 5. Light leak transisi

Bukan garis cahaya menyapu (murahan), tapi bola cahaya lembut yang
merembes dari tepi, bergantian kiri/kanan: div bulat ±2400px,
radial-gradient inti terang → transparan, `blur(64px)`,
`mix-blend-mode:screen`, **di lapisan PALING ATAS** (di atas vignette; ia
cahaya di depan lensa, bukan properti dunia). Masuk `sine.in` 40 % durasi
→ keluar `sine.out` 60 %; drift diagonal pelan; warnai sesuai aksen brand.

## 6. Glow yang benar

**Glow di semua judul = teks kusam dan norak.** Judul: putih penuh +
`text-shadow: 0 4px 28px rgba(0,0,0,.5)` saja (drop shadow keterbacaan,
bukan glow). Glow disimpan untuk OBJEK produk yang memang ada di konsep:
tile/kartu (rim border terang + inner glow naik dari bawah), mockup,
ornamen, bar spektrum. Elemen realistis (baris app store, tombol) TANPA
glow sama sekali — makin realistis elemennya, makin salah glow-nya. Bloom
WebGL threshold ≥ 0.5 (resep §7: .52); threshold rendah membuat latar ikut
mekar dan seluruh frame putih (sudah pernah terjadi).

## 7. Latar Three.js

Lapisan belakang ke depan diikat `state` (resep di detail latar): **nebula**
fbm `NormalBlending` (additive menumpuk lewat bloom → putih), horizon
menyala atas redup ~70 %; **debu** 1000–1500 `Points` kelip sinus;
**grid lantai** fade JAUH sebelum horizon, opasitas 0.2–0.6; **ornamen 3D**
ekstrusi bevel material berlampu (Basic = flat = PPT), goyang Y sinus
±0.55 rad jangan putar penuh, satu hero melintas saat transisi;
**tunnel/rush** partikel pendek len 0.8–2.5 gelap-sedang ≤300 opasitas ≤0.6;
**bloom** `UnrealBloomPass(.75–.95, .7, threshold .52)` + denyut beat;
**kamera** dolly `camZ` + sway sinus + shake beat.

## 7b. Latar terang & pergantian latar antar adegan

Latar gelap §7 satu bahasa. Contoh diterima: gelap masalah → terang solusi
→ gelap penekanan → blok warna CTA — CONTOH, bukan templat. Terang bisa
gradien lembut dua warna, pastel flat + blob, blok solid, kertas bertekstur,
foto bergradasi (resep `.paper`/blob/JS di detail latar). Berganti kapan
pun dibutuhkan, direncanakan di style brief: mood/topik berubah, brand
warna-warni menuntut ritme, aksi layar mengubahnya (toggle, benda menutup
lensa, ikon memenuhi frame). Satu mood boleh satu warna asal tetap BERGERAK
(§7c). Tidak sah: gelap otomatis karena starter, pergantian tanpa pemicu.
Berganti di cut/ketukan, di balik wipe/benda, atau akibat aksi — tak pernah
cross-fade tanpa sebab. Di adegan terang: teks `.ink`, `.pocket` mati,
vignette 0,3–0,4, bloom WebGL mati.

## 7c. Menu gerak latar — "gerak tiap detik" bukan benda melintas

Kegagalan umum: produk berbeda sama-sama batang cahaya melesat ke samping
karena aturan gerak dibaca sempit. Pilih di style brief, beda dari proyek
sebelumnya (tabel di detail latar): 1 tekstur + bernapas + gerak halus,
2 gradien berpindah/berputar 8–15 dtk, 3 blob mengambang drift ±60 px
4–6 dtk, 4 grain/kertas hidup offset dari `t`, 5 sapuan cahaya SEKALI per
segmen, 6 bentuk geometris berputar 20–40 dtk/putaran dua lapis parallax,
7 partikel NAIK (opacity ≤ .35 di kantong teks), 8 grid bernapas
1.0↔1.04 6–10 dtk tanpa scroll, 9 teks hantu raksasa lambat, 10 foto/
ilustrasi Ken Burns + parallax (gradasi gelap sisi teks), 11 aliran
horizontal HANYA tema kecepatan/aliran (dua proyek berturut → hindari
kecuali jelas baru), 12 medan warna palet bergantian snap 0,15–0,3 dtk
dipicu benda/aksi/ketukan, diisi bentuk/objek bergerak.

Satu bahasa per opener (dua bila latar berganti), baris "gerak latar" di
brief, terpisah dari "tanda tangan gerak" objek/teks. Berlaku juga §7:
nebula drift + bernapas = #1, debu naik = #7, tunnel = #11. Latar tak
pernah diam; pergantian warna §7b boleh di atas bahasa mana pun.

## 7d. Menu permukaan latar — gradien, cahaya, tekstur (jangan flat)

Aturan kantong teks §1b bukan perintah membuat seluruh latar flat satu
warna. Menu permukaan (CSS di detail latar): a glow horizon gelap,
b duotone diagonal, c mesh terang blob 800–1200 px, d spotlight + tint,
e langit berlapis, f tekstur + tint (multiply/overlay, opacity .1–.3),
g grainy gradient. Flat satu warna hanya untuk arah "poster color-block"
(diberi grain/tekstur halus) dan "flat pop berfoto" (medan flat sah karena
berganti cepat dan selalu diisi bentuk flat/objek bergerak). Setiap latar
punya ≥ 2 lapis (dasar + cahaya/tekstur/blob); warna latar dari palet tema,
bukan hitam/putih murni.

**Grainy gradient** (*noisy gradient*): gradien jenuh lembut di BENTUK dan
latar + butiran monokrom halus di seluruh frame — terasa cetak/analog dan
menjadi dither anti-banding saat video dikompres. Palet 2–3 warna berjauhan
di atas dasar gelap/dalam, tepi bentuk tajam isinya lembut, gerak tenang.
Resep, intensitas per latar, dan jaga-jaga encode (`-crf 10–12 -tune
grain`, periksa MP4 bukan hanya browser) ada di detail latar. Ia kulit,
bukan kerangka: konsep dan transisi tetap dari `opener-konsep.md`.

## 7e. Menu gaya render objek — satu keluarga per video

Pilih satu keluarga per video, atau dua bila pergantiannya dijadikan momen
(bentuk flat berputar dan ternyata benda 3D); mencampur tanpa alasan terasa
kumpulan aset stok. Menu (ciri, cara di web, kecocokan di detail latar):
flat solid, flat + titik warna elastis, soft 3D/clay, glossy 3D, kaca/bola
bercahaya, isometrik, logam/marmer realistis, garis neon di gelap,
ilustrasi karakter flat. Objek realistis (logam, marmer, perangkat) paling
efisien dibuat sebagai gambar/video generator atau render 3D lalu
dianimasikan sebagai lapisan (parallax, masuk/keluar, DOF palsu) — jangan
memaksa Three.js bila hasilnya jauh di bawah. Gaya render ditulis di style
brief dan berbeda dari proyek sebelumnya.

## 8. Tile ikon & mockup UI

**Tile ikon** (satu opsi, bukan default; menu di `opener-konsep.md`, jumlah
mengikuti fitur): rounded-square ±210px, rim aksen 2px, inner glow dari
bawah (radial 50% 115%), ikon stroke putih 3.5–4.5 + `drop-shadow`, label
1–2 kata, masuk `back.out(1.9)` stagger 0.15. **Mockup UI**: bezel radius
besar, layar `overflow:hidden`, isi FONT & WARNA PRODUK ASLI, elemen hidup
dari sumber data yang sama dengan latar 3D, masuk sebagai OBJEK dari bawah
rotateY ±10–24° (`perspective`), bukan kolom layout. Animasi UI app/SaaS di
`opener-konsep.md` "Animasi UI untuk app & SaaS".

**Kamera mengikuti interaksi UI** (kode `camTo`/`camWide` di detail kamera;
kursor di DALAM `ui` ikut membesar): UI penuh + kursor saja terasa rekaman
diam, klik kecil tak terbaca. 1) Dekati 0,3–0,5 dtk sebelum kursor tiba,
scale 1,4–2,2 `power2.inOut` 0,6–0,9 dtk, target sedikit di atas tengah.
2) Klik terbaca: kursor berhenti ±0,2 dtk, tombol .92 → 1, sorot tipis,
kamera nyaris diam. 3) Ikuti hasil: mundur/geser ke panel berubah 0,7–1
dtk, tak melompat. 4) Pilih 1–3 klik penting per babak; adegan dasbor tenang
boleh tanpa zoom; jangan bolak-balik lebih cepat ±1,5 dtk. 5) Halus, tanpa
blur radial.

## 9. Ketikan & angka hidup (deterministik)

Ketikan hanya untuk teks yang memang diketik di dunia konsep (pesan,
perintah, pencarian yang jadi inti produk) — bukan kotak input di setiap
opener. Ketikan: tween objek `i` 0→n `ease:'none'`, `onUpdate` mengisi
`str.slice(0, Math.round(o.i))` — BUKAN setInterval. Uptime/counter:
`f(t) = base + (t - tStart)`, format di render loop. Sparkline/spektrum:
jumlah sinus berbeda frekuensi atas `t` — murah, organik, reproducible.

## 9b. Video sebagai layer footage

Klip jadi layer seperti footage AE (potong, mask, grade, animasi bersama
elemen); starter membawa `clip()` terikat jam timeline. Untuk gerak nyata
sebagai bukti (rekaman layar, orang memakai produk, proses, suasana), satu
momen 3–8 dtk, bukan pengganti motion design; gambar diam bila cukup.
Sumber ditanyakan seperti foto: file user prioritas, Higgsfield bila
disetujui (cek biaya; gambar gaya proyek → image-to-video), stok
berlisensi. Klip generate faktual dilabeli "ilustrasi/rekonstruksi", wajah
orang nyata tidak di-generate. Animasikan PEMBUNGKUS bukan `<video>`-nya,
sembunyikan di luar rentang, jangan `autoplay`/`loop`/`play()` sendiri.
Format, pola, API, jaga-jaga ekspor di detail video footage.

## 10. Jebakan

Bug yang pernah terjadi — frame putih menyala, elemen/flash mendahului
animasi, edit JS tak berefek, ornamen jadi garis, ekor blur terpotong, teks
kusam, pita terang horizon, scrub beda-beda, split sebelum font termuat,
lebar bergetar angka berjalan, screenshot scrub tertinggal — sebab dan
obatnya di detail jebakan.

## Detail Files

- `~/workspace/custom-skills/bang-motion/references/techniques-typography-code.md` — menu penekanan lengkap (rasa & kecocokan tiap varian) dan kode CSS/markup/JS tipografi §1; buka dengan `muse.read` saat membangun judul bersorotan atau pintu teks.
- `~/workspace/custom-skills/bang-motion/references/techniques-camera-code.md` — kode motion blur §2, `camThrough` §3, rig ukuran shot §3b, pan 3D §4, dan `camTo`/`camWide` §8; buka dengan `muse.read` saat menulis kamera atau blur berarah.
- `~/workspace/custom-skills/bang-motion/references/techniques-transitions-menu.md` — tabel menu transisi §4c lengkap (cara dan rasa tiap jenis); buka dengan `muse.read` saat memilih transisi di style brief.
- `~/workspace/custom-skills/bang-motion/references/techniques-backgrounds.md` — resep latar Three.js §7, CSS/JS latar terang §7b, menu gerak latar §7c, menu permukaan dan grainy gradient §7d, menu gaya render objek §7e; buka dengan `muse.read` saat memilih atau membangun latar dan gaya render.
- `~/workspace/custom-skills/bang-motion/references/techniques-video-footage.md` — video sebagai layer footage §9b lengkap: sumber, format, pola pemakaian, API `clip()`, jaga-jaga ekspor; buka dengan `muse.read` saat memakai klip video.
- `~/workspace/custom-skills/bang-motion/references/techniques-traps.md` — tabel jebakan §10 lengkap (gejala, sebab, obat); buka dengan `muse.read` saat men-debug frame putih, flash, scrub, atau blur terpotong.
