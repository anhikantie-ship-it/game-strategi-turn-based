# Barisan Fajar — Game Strategi Turn-Based

Game strategi turn-based offline untuk HP dan komputer, terinspirasi genre
Advance Wars. Semua nama faksi, unit, misi, dan gambar dibuat sendiri
(emoji + canvas), tanpa aset pihak lain.

## Cara main

- Ketuk unit biru, lalu ketuk tile kuning untuk berjalan.
- Setelah jalan, pilih **Serang**, **Rebut**, atau **Tunggu**.
- Infanteri dan Mech bisa merebut kota, pabrik, dan markas (perlu 20 poin,
  unit HP penuh memberi 10 poin per giliran).
- Kota, pabrik, dan markas milikmu memberi dana 1.000 per giliran.
- Ketuk pabrik milikmu yang kosong untuk membangun unit baru.
- Menang dengan merebut markas musuh atau menghabiskan semua unit musuh.
- Terrain berpengaruh: hutan ★2, kota/pabrik ★3, gunung/markas ★4
  mengurangi kerusakan yang diterima. Artileri menyerang dari jarak 2–3
  dan tidak bisa menembak setelah bergerak. Anti-Air kuat melawan udara,
  pesawat tempur hanya bisa menyerang unit udara.

Unit: Infanteri, Mech, Recon, Tank, Tank Berat, Artileri, Anti-Air,
Helikopter, Pesawat Tempur. Ada 5 misi kampanye berjenjang (misi berikutnya
terbuka setelah menang) plus mode Skirmish.

## Tingkat kesulitan

Kekuatan AI naik **150% bertumpuk** tiap tingkat — dana awal, pemasukan,
unit awal, dan kerusakan AI dikalikan pengali ini, dan skor menang juga:

| Tingkat | Pengali AI |
| --- | --- |
| Mudah | x1 |
| Normal | x2,5 |
| Sulit | x6,25 |
| Sangat Sulit | x15,6 |
| Legendaris | x39 |

## Cara buka offline

Game ini satu file `index.html` mandiri: tanpa CDN, font, atau gambar luar.

- **Di HP/komputer:** unduh `index.html`, lalu buka dengan browser.
- **Dari repo ini:** kloning repo, lalu buka `index.html` langsung dari file.
- **Sebagai APK:** file yang sama dibungkus WebView Android; tetap offline.

Progres kampanye, skor, dan permainan yang sedang jalan tersimpan otomatis
di `localStorage` perangkat.
