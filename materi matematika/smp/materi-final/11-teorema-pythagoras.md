# SMP 3.2 — Teorema Pythagoras

> **Status: LULUS AUDIT DESAIN — revisi 2.0, 31 Desember 2026.** Seluruh soal adalah simulasi Les Cadas: pada pemeriksaan portal resmi 31 Desember 2026 (seluruh bagian halaman), tidak ditemukan contoh soal publik khusus Teorema Pythagoras — cakupan tercantum pada matriks, contoh belum tersedia. Ini desk audit matematis, bukan pilot siswa; efektivitas empiris BELUM DIUJI.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA SMP (elemen Geometri dan Pengukuran — Objek Geometri):** “Teorema Pythagoras,” diukur pada level pengetahuan/pemahaman, aplikasi, dan penalaran.

| Lapisan | Sumber | Fungsi | Status pemeriksaan |
|---|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP | Baris matriks cakupan; bentuk soal; level kognitif | **Ditelusuri ulang 31 Desember 2026** (seluruh bagian halaman): baris “Teorema Pythagoras” terkonfirmasi; bentuk respons PG/PGK Kategori/PGK MCMA terkonfirmasi; **tidak ada contoh soal publik khusus Pythagoras** — contoh geometri terdekat (No. 18 rangka jembatan: sudut; No. 19 segitiga: kesebangunan) menguji kompetensi lain dan bergantung pada gambar yang tidak terurai dalam teks, sehingga tidak direproduksi |
| Regulasi | Perka BSKAP 047/H/AN/2025 | Norma bentuk soal dan level | Unduhan langsung PDF gagal (waktu tunggu server); dirujuk melalui bacaan terdokumentasi induk §29 |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Konteks penalaran geometri dan pemecahan masalah; **bukan** batas maksimum TKA | Akses langsung PDF gagal (timeout) pada 31 Des 2026; dipakai sebagai konteks via catatan induk §30.37 |
| Pedagogi | IES/WWC, *Improving Mathematical Problem Solving Grades 4–8* (2012, rev. 2018) | Representasi visual, pemantauan proses | Tautan hidup, diperiksa 31 Des 2026 |
| Bahan awal | HTML `rangkuman materi tka matematika SMP.html` bagian 3.2 (rumus, tripel, tangga, tiga contoh 6-8-10; 5-12-13; tangga 5-3-4) | Bahan awal internal; tidak diubah | Dibaca sebagai konteks; seluruh unsur telah terserap pada contoh 1–3 dan bagian tripel |
| Desain internal | Analisis mandiri naskah ini | Progresi, diagnostik, latihan, PASS | Seluruh hitungan diverifikasi independen (§Audit) |

## 2. Tujuan belajar dan kriteria penguasaan

Siswa dapat:
1. mengenali segitiga siku-siku dan menandai sudut 90° sebelum menghitung;
2. menentukan hipotenusa sebagai sisi di depan sudut 90° dan sisi terpanjang;
3. menggunakan a²+b²=c² untuk mencari hipotenusa;
4. mencari salah satu kaki dengan a²=c²−b² setelah memastikan c adalah hipotenusa;
5. mengenali tripel Pythagoras dan kelipatannya sebagai strategi bantu yang diverifikasi;
6. memodelkan diagonal persegi panjang, tangga, dan jarak sederhana sebagai segitiga siku-siku;
7. membedakan bentuk akar eksak dari desimal pendekatan;
8. memeriksa hasil dengan substitusi kuadrat dan kewajaran panjang, dengan satuan konsisten.

Kriteria terukur: ≥ 90% latihan fondasi benar; menandai sudut siku dan menulis “c = hipotenusa” sebelum substitusi pada setiap soal; mengambil akar pada setiap hasil kuadrat; menuliskan satuan pada jawaban antara dan akhir.

## 3. Prasyarat dan diagnostik adaptif

| Prasyarat | Mengapa diperlukan | Diagnostik | Bukti siap | Miskonsepsi umum | Jalur remediasi |
|---|---|---|---|---|---|
| Kuadrat | Setiap sisi dikuadratkan | 7² | 49 | 7² dibaca 7×2 | Tabel kuadrat 1–15 |
| Akar kuadrat | Panjang diperoleh dari akar | √81 | 9 | Lupa akar setelah c² | Pasangan kuadrat–akar |
| Selisih kuadrat | Mencari kaki | 169−25 | 144 | 13−5=8 (mengurangi panjang, bukan kuadrat) | Susun bersusun; bandingkan 169−25 dengan 13−5 |
| Sudut siku-siku | Syarat teorema | Tandai sudut 90° pada gambar | Menunjuk sisi di depannya | Menganggap semua segitiga berlaku | Penanda kotak pada sudut |
| Satuan | Substitusi hanya valid jika sejenis | 120 cm = … m | 1,2 m | Mencampur m dengan cm | Tabel konversi; samakan dahulu |

**Jalur adaptif (§30.32):** SIAP langsung belajar; HAMPIR SIAP micro-lesson pada celah lokal; PERLU PEMATANGAN remediasi hanya prasyarat yang gagal, lalu retest paralel. Retest: 9²=81; √121=11; 100−36=64; identifikasi sudut 90° dan sisi di depannya; 250 cm=2,5 m.

## 4. Konsep dasar

Teorema Pythagoras berlaku **hanya pada segitiga siku-siku**. Sisi yang berhadapan dengan sudut 90° disebut **hipotenusa** (sisi miring) dan selalu merupakan sisi terpanjang.

Jika panjang kaki (sisi pengapit sudut siku) a dan b, dan hipotenusa c:

a² + b² = c²

- mencari hipotenusa: c = √(a²+b²);
- mencari kaki: a = √(c²−b²) — pastikan c benar hipotenusa (terpanjang) sebelum mengurangkan.

Panjang sisi adalah bilangan positif. **c² adalah kuadrat panjang, bukan panjang** — setelah memperoleh c², ambil akar positif. Satuan semua sisi harus sama sebelum disubstitusi (kuadrat dari 3 m adalah 9 m², bukan 300 cm — samakan satuan di awal).

### 4.1 Tripel Pythagoras
Tripel: 3–4–5; 5–12–13; 8–15–17; 7–24–25. Kelipatannya juga tripel: 6–8–10, 9–12–15, 10–24–26. Tripel mempercepat pengenalan hasil, tetapi: (i) tetap periksa sisi mana yang hipotenusa; (ii) tidak semua soal berbentuk tripel — jika tidak cocok, gunakan akar; (iii) verifikasi tetap dengan jumlah kuadrat.

### 4.2 Cek kewajaran panjang
Pada segitiga siku-siku: hipotenusa lebih panjang dari setiap kaki, tetapi lebih pendek daripada jumlah kedua kaki (a < c, b < c, dan c < a+b). Contoh: kaki 5 dan 7 → 7 < c < 12; hasil √74 ≈ 8,60 masuk rentang. Hasil di luar rentang pasti salah tanpa perlu substitusi.

### 4.3 Spesifikasi visual dan representasi
- **V1 — Segitiga siku-siku berlabel:** segitiga dengan sudut 90° bertanda kotak di titik B; label kaki a (BC) dan b (AB); hipotenusa c (AC) diberi tebal dan keterangan “di depan sudut 90°, sisi terpanjang”. Anti-ambigu: huruf titik sudut tercantum; tanda siku bukan sekadar “terlihat siku”.
- **V2 — Skema tangga:** dinding vertikal, lantai horizontal, tangga miring; tanda siku di kaki dinding; label “5 m” pada tangga (hipotenusa), “3 m” pada jarak kaki tangga, “h = ?” pada tinggi yang dicapai. Anti-ambigu: tinggi yang ditanyai diberi tanda tanya; dinding dianggap tegak lurus lantai (asumsi dinyatakan).
- **V3 — Diagonal persegi panjang:** persegi panjang 9×12 dengan diagonal putus-putus dan dua segitiga siku-siku yang terbentuk diberi warna berbeda (bukan hanya warna — beri label pula). Anti-ambigu: label sisi dan diagonal tercantum.
Spesifikasi tersedia pada naskah; aset gambar terpisah belum diproduksi (bukan blocker — seluruh soal dapat dikerjakan dari teks karena deskripsi sisi eksplisit).

## 5. Naskah guru dan pertanyaan pemandu

**5.1 Identifikasi sebelum substitusi.** “Sebelum menghitung, apa yang kita cari dulu?” Respons diharapkan: sudut 90°. “Sisi mana yang di depan sudut itu?” Respons diharapkan: hipotenusa. Bila siswa langsung menulis angka ke rumus, tahan: minta menunjuk sudut siku dan menamai hipotenusa dengan huruf sebelum substitusi.

**5.2 Kuadrat vs panjang.** “Kalau c²=144, berapa panjang c?” Respons diharapkan: 12 cm, karena 144 adalah kuadrat panjang; akarnya 12. Bila siswa menjawab 144 cm, gunakan kewajaran: “Kakinya 5 dan 12—masih masuk akal kah sisi miring 144 cm, lebih panjang dari jumlah kedua kaki (17 cm)?” (Tidak; melanggar c < a+b.)

**5.3 Menjumlahkan atau mengurangkan?** “Yang dicari hipotenusa atau kaki?” Respons diharapkan: hipotenusa dicari → jumlahkan kuadrat; kaki dicari → kurangkan kuadrat kaki dari kuadrat hipotenusa. Kontra-kesalahan: siswa menjumlahkan 13²+5² ketika mencari kaki (menganggap semua soal = penjumlahan). Tunjukkan dengan gambar: yang dicari sisi miring atau bukan.

**5.4 Satuan.** “Tangga 5 m, jarak kaki 50 cm. Bisa langsung?” Respons diharapkan: tidak; 50 cm = 0,5 m dulu. Kuadrat tidak mengubah satuan secara konsisten bila satuan berbeda (5² m² − 0,5² m² benar; 5² − 50² salah).

**5.5 Estimasi sebelum akar.** “Kaki 5 dan 7. Sebelum menghitung, kira-kira c berada di antara berapa?” Respons diharapkan: antara 7 dan 12. Lalu hitung c²=74 dan bandingkan: 8²=64, 9²=81 → c antara 8 dan 9; √74 ≈ 8,60. Ini melatih rasa angka dan menolak jawaban di luar rentang.

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Mencari hipotenusa (dari HTML Soal 1)
**Ditanyakan:** sisi miring segitiga siku-siku dengan kaki 6 cm dan 8 cm.
**Diketahui:** segitiga siku-siku; kaki 6 cm, 8 cm; satuan sama.

1. **Siapkan:** tandai sudut 90°; sisi yang dicari di depannya → c = √(a²+b²).
2. **Kerjakan:** c² = 6²+8² = 36+64 = 100 → c = √100 = 10.
3. **Selesaikan:** **10 cm.** Cek: 6–8–10 adalah tripel (3–4–5 dikali 2); kewajaran: 8 < 10 < 14.

### Contoh 2 — Mencari kaki (dari HTML Soal 2)
**Ditanyakan:** kaki yang belum diketahui.
**Diketahui:** hipotenusa 13 cm; satu kaki 5 cm (13 adalah sisi terpanjang → sah sebagai c).

1. **Siapkan:** yang dicari kaki → a² = c²−b².
2. **Kerjakan:** a² = 13²−5² = 169−25 = 144 → a = 12.
3. **Selesaikan:** **12 cm.** Cek: 5²+12² = 25+144 = 169 = 13²; kewajaran 12 < 13.

### Contoh 3 — Tangga (dari HTML Soal 3)
**Ditanyakan:** tinggi dinding yang dicapai tangga 5 m dengan kaki tangga 3 m dari dinding.
**Diketahui:** dinding tegak lurus lantai; tangga = hipotenusa 5 m; jarak kaki = 3 m.

1. **Siapkan:** segitiga siku-siku di kaki dinding; yang dicari kaki vertikal → h² = 5²−3².
2. **Kerjakan:** h² = 25−9 = 16 → h = 4.
3. **Selesaikan:** **4 m.** Cek: 3²+4² = 5²; tinggi (4) lebih pendek dari tangga (5) — wajar.

### Contoh 4 — Diagonal persegi panjang
**Ditanyakan:** diagonal persegi panjang 9 cm × 12 cm.
**Diketahui:** diagonal membelah persegi panjang menjadi dua segitiga siku-siku dengan kaki 9 dan 12.

1. **Siapkan:** diagonal = hipotenusa segitiga siku-siku → d² = 9²+12².
2. **Kerjakan:** d² = 81+144 = 225 → d = 15.
3. **Selesaikan:** **15 cm.** Cek: 9–12–15 adalah 3–4–5 dikali 3; diagonal harus lebih panjang dari 12 (sisi terpanjang persegi panjang).

### Contoh 5 — Kelipatan tripel
**Ditanyakan:** hipotenusa segitiga siku-siku dengan kaki 9 cm dan 12 cm.
**Diketahui:** 9:12 = 3:4 → kandidat tripel 3–4–5 dikali 3.

1. **Siapkan:** kenali pola 3–4–5; tetap siapkan verifikasi kuadrat.
2. **Kerjakan:** faktor 3 → hipotenusa 5×3 = 15; verifikasi 81+144 = 225 = 15².
3. **Selesaikan:** **15 cm.** Tanpa verifikasi, tripel hanya dugaan; dengan verifikasi, sah.

### Contoh 6 — Hasil akar bukan bilangan bulat
**Ditanyakan:** hipotenusa segitiga siku-siku dengan kaki 5 cm dan 7 cm.
**Diketahui:** 25+49 = 74 bukan kuadrat sempurna.

1. **Siapkan:** c² = 74; siapkan estimasi rentang (7 < c < 12; 8²=64, 9²=81).
2. **Kerjakan:** c = √74 ≈ 8,60.
3. **Selesaikan:** eksak **√74 cm**; desimal 8,60 cm adalah pendekatan dua desimal. Jangan mengganti bentuk akar dengan desimal kecuali diminta; jangan memaksakan tripel (5-7-9 bukan tripel: 25+49=74≠81).

## 7. Tiga langkah dasar (ringkas)
1. **DITANYAKAN:** sisi mana yang dicari (hipotenusa/kaki) dan satuan jawabannya.
2. **DIKETAHUI:** segitiga siku-siku (di mana 90°-nya?), sisi mana hipotenusa, panjang sisi lain, satuan.
3. **TIGA LANGKAH DASAR:** identifikasi sisi → pilih penjumlahan/pengurangan kuadrat → hitung akar, tulis satuan, cek substitusi dan kewajaran (a < c, b < c, dan c < a+b).

## 8. Strategi cepat setelah PASS — skor desk review §27.3

Skor per dimensi rubrik §27.3 (0–2 per dimensi; maksimum 16). Ini desk review desain; waktu, akurasi siswa, retensi, dan transfer empiris **BELUM DIUJI**.

| Strategi | Ketepatan | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Rumus langsung | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **16/16** | Layak desain |
| Tripel/kelipatan | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **16/16** | Layak desain |
| Selisih kuadrat (mencari kaki) | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **16/16** | Layak desain |
| Estimasi akar | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | **15/16** | Layak dengan batas aproksimasi |

Justifikasi singkat: **rumus langsung** — sah pada segitiga siku-siku dengan syarat dinyatakan; cek substitusi kuadrat tersedia. **Tripel** — mempercepat pengenalan; batas: jangan dipaksakan (kontra-contoh 5-6-8: 25+36=61≠64; dan 9-12-16: 81+144=225≠256); cek jumlah kuadrat wajib. **Selisih kuadrat** — syarat c terverifikasi sebagai hipotenusa; kontra-contoh: mengurangkan kaki dari kaki (13−5=8 salah; yang sah 169−25=144); cek: kaki hasil selalu < c. **Estimasi akar** — alat cek kewajaran (kuadratkan batas), bukan jawaban eksak; prasyarat 1: menuntut hafalan kuadrat sempurna di sekitar nilai.

| Strategi | Cocok untuk | Batas | Pemeriksaan |
|---|---|---|---|
| Rumus langsung | Panjang sisi diketahui | Hanya segitiga siku-siku | Substitusi kuadrat |
| Tripel | Angka cocok tripel/kelipatan | Jangan dipaksakan; verifikasi | Jumlah kuadrat |
| Selisih kuadrat | Mencari kaki | c harus hipotenusa terverifikasi | Kaki < c; substitusi |
| Estimasi akar | Menilai kewajaran rentang | Bukan jawaban eksak | Kuadratkan batas perkiraan |

Kontra-contoh umum: segitiga bersisi 5, 6, 8 tidak boleh dianggap siku-siku — 5²+6²=61, sedangkan 8²=64; tidak memenuhi Pythagoras. Begitu pula 6, 7, 10 (36+49=85≠100).

## 9. Latihan bertingkat

### A. Fondasi
1. Kaki 3 cm dan 4 cm. Cari hipotenusa.
2. Hipotenusa 10 cm dan satu kaki 6 cm. Cari kaki lain.
3. Apakah 5, 12, 13 merupakan tripel?
4. Kaki 8 cm dan 15 cm. Cari hipotenusa.
5. Hipotenusa 17 cm dan satu kaki 8 cm. Cari kaki lain.
6. Teorema Pythagoras berlaku untuk segitiga jenis apa?

### B. Aplikasi
7. Persegi panjang berukuran 5 cm × 12 cm. Cari diagonal.
8. Tangga 10 m, jarak kaki ke dinding 6 m. Cari tinggi yang dicapai.
9. Kaki segitiga 7 cm dan 24 cm. Cari hipotenusa.
10. Hipotenusa 25 cm, satu kaki 7 cm. Cari kaki lain.
11. Diagonal persegi 10 cm. Tentukan panjang sisi dalam bentuk akar.
12. Dua titik membentuk segitiga siku-siku dengan selisih koordinat mendatar 6 satuan dan tegak 8 satuan. Cari jaraknya.

### C. Penalaran
13. Siswa memakai Pythagoras pada segitiga yang tidak diketahui siku-siku. Apa yang salah?
14. Sisi-sisi 6, 7, 10. Uji apakah segitiga siku-siku dengan sisi terpanjang 10.
15. Sebuah papan panjang 13 m mencapai tinggi 12 m pada dinding. Berapa jarak kaki papan dari dinding?
16. Kaki segitiga 4 cm dan 9 cm. Nyatakan hipotenusa secara eksak dan pendekatan dua desimal.
17. Siswa memperoleh c²=144 lalu menulis panjang c=144 cm. Jelaskan dan perbaiki.
18. Sebuah persegi panjang 8 m × 15 m. Seseorang menyatakan diagonalnya 23 m. Evaluasi klaim tersebut.

### D. Simulasi format TKA (PG/PGK)
19. (PG) Pada segitiga ABC siku-siku di B, sisi yang merupakan hipotenusa adalah… A. AB B. BC C. AC D. tidak dapat ditentukan.
20. (PG) Kaki segitiga siku-siku 9 cm dan 12 cm. Panjang hipotenusanya… A. 13 cm B. 15 cm C. 21 cm D. 225 cm.
21. (PGK Kategori) Nilai setiap pernyataan: Benar/Salah. (1) Teorema Pythagoras hanya berlaku pada segitiga siku-siku. (2) Hipotenusa selalu merupakan sisi terpanjang. (3) Segitiga bersisi 6, 8, 11 adalah segitiga siku-siku dengan hipotenusa 11.
22. (PGK MCMA — pilih semua yang benar) Segitiga dengan sisi-sisi berikut yang merupakan segitiga siku-siku: A. 3, 4, 5; B. 5, 6, 7; C. 8, 15, 17; D. 9, 12, 16.

## 10. Kunci dan pembahasan
1. 5 cm; c²=9+16=25.
2. 8 cm; c²−b²=100−36=64 → √64=8. Cek: 6²+8²=10².
3. Ya; 5²+12²=25+144=169=13².
4. 17 cm; 64+225=289.
5. 15 cm; 289−64=225 → 15. Cek: 8²+15²=64+225=289=17².
6. Segitiga siku-siku; tanpa sudut 90° rumus tidak sah.
7. 13 cm; 25+144=169.
8. 8 m; 100−36=64.
9. 25 cm; 49+576=625 (tripel 7–24–25).
10. 24 cm; 625−49=576 → 24.
11. Sisi = 10/√2 = 5√2 cm ≈ 7,07 cm; d = sisi√2 berasal dari s²+s²=d².
12. 10 satuan; 36+64=100.
13. Rumus mensyaratkan sudut 90°; pada segitiga sembarang hubungan a²+b²=c² tidak berlaku, sehingga hasil apa pun tidak bermakna.
14. 6²+7²=36+49=85, sedangkan 10²=100; 85≠100 → bukan segitiga siku-siku.
15. 5 m; 13²−12²=169−144=25 → 5.
16. c²=16+81=97 → c=√97 cm ≈ 9,85 cm (bentuk akar eksak; 9,85 pendekatan).
17. 144 adalah kuadrat panjang; panjang = √144 = 12 cm. Kewajaran: 144 cm akan melampaui jumlah kaki.
18. Salah; diagonal = √(64+225) = √289 = 17 m, bukan 23 m (23 = 8+15 — menjumlahkan sisi, bukan menghitung diagonal).
19. **C.** Hipotenusa di depan sudut 90° (di B), yaitu sisi AC; AB dan BC adalah kaki.
20. **B.** c²=81+144=225 → c=15. Pengecoh: 225 (c² dianggap panjang), 21 (9+12 menjumlah kaki), 13 (tripel keliru).
21. **(1) Benar** (syarat teorema). **(2) Benar** (sisi terpanjang karena berhadapan sudut terbesar). **(3) Salah** — 6²+8²=100, sedangkan 11²=121; bukan segitiga siku-siku.
22. **A dan C.** A: 9+16=25 ✓; C: 64+225=289 ✓; B: 25+36=61≠49; D: 81+144=225≠256.

## 11. Miskonsepsi dan remediasi

| Miskonsepsi | Sumber kesalahan | Diagnosis | Respons guru | Latihan pemulihan |
|---|---|---|---|---|
| Pythagoras berlaku pada semua segitiga | Syarat tidak dipahami | Beri segitiga sembarang; tanya boleh tidak | Tandai sudut 90° dahulu; uji 6-7-10 | Butir 13–14, 21, 22 |
| Hipotenusa dianggap sisi “paling bawah” | Posisi gambar dihafal | Putar gambar; tanya mana hipotenusa | Cari sisi di depan sudut 90°, bukan posisinya | Butir 19; V1 |
| c² dianggap panjang sisi | Kuadrat vs panjang tertukar | c²=144 → tanya berapa c | Ambil akar; uji kewajaran c < a+b | Butir 17, 20 |
| Mencari kaki dengan menjumlahkan kuadrat | Semua soal dianggap mencari c | “Yang dicari sisi miring atau bukan?” | Susun ulang: kaki → c²−b² | Butir 2, 5, 8, 15 |
| Mengurangkan panjang, bukan kuadrat (13−5=8) | Kuadrat dilewati | Minta tulis 13²−5² dengan nilainya | Bandingkan 169−25=144 dengan 13−5=8 | Butir 2; diagnostik selisih kuadrat |
| Memaksakan tripel | Pengenalan pola berlebihan | Beri 5-7-9; tanya tripel? | Verifikasi jumlah kuadrat selalu | Butir 22 (opsi D); Contoh 6 |
| Satuan campur (5 m dengan 50 cm) | Konversi terlewat | Minta satuan sebelum substitusi | Samakan satuan di awal | Diagnostik satuan; naskah §5.4 |
| Hasil kaki lebih panjang dari hipotenusa | Identifikasi sisi salah | Cek kewajaran otomatis | Kaki < c; jika terbalik, ulang identifikasi | PASS gate |

## 12. Batas kompleksitas

| Dimensi | TKA resmi | CP/kurikulum (pendukung) | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Cakupan | “Teorema Pythagoras” eksplisit pada matriks | Penalaran geometri dan pemecahan masalah Fase D | Teorema, hipotenusa/kaki, tripel, tangga, diagonal, jarak koordinat sederhana | Pembuktian formal, jarak tiga dimensi, trigonometri |
| Bilangan | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | — | Bilangan bulat; tripel umum dan kelipatannya; akar non-sempurna eksak (√74, √97, 5√2) | Desimal berulang; pangkat pecahan tidak dipakai |
| Konteks | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | — | Satu segitiga atau satu konteks satu-langkah (tangga, diagonal, jarak) | Konteks berlapis/kombinasi dua segitiga |
| Bentuk respons | PG, PGK Kategori, PGK MCMA (Perka 047 bagian II) | — | Isian + PG + PGK Kategori + PGK MCMA (butir 19–22) | — |
| Stimulus visual | Contoh geometri publik portal bergambar (No. 18–19) menguji kompetensi lain | — | Semua soal naskah ini dapat dikerjakan dari teks; spesifikasi visual tersedia (§4.3) | Aset gambar bila diproduksi |

## 13. Kisi-kisi

| Indikator | Stimulus | Level kognitif | Bentuk | Butir |
|---|---|---|---|---|
| Mengenali syarat segitiga siku-siku | Pernyataan/daftar sisi | Pemahaman | Isian, PGK | 6, 21, 22 |
| Menentukan hipotenusa | Segitiga berlabel | Pemahaman | PG | 19 |
| Menghitung hipotenusa | Dua kaki diketahui | Aplikasi | Isian, PG | 1, 4, 9, 16, 20 |
| Menghitung kaki | Hipotenusa + satu kaki | Aplikasi | Isian | 2, 5, 8, 15 |
| Memodelkan diagonal/tangga/jarak | Konteks geometri | Aplikasi | Isian | 7, 11, 12 |
| Memeriksa klaim segitiga siku-siku | Daftar sisi/klaim siswa | Penalaran | PGK, uraian | 13, 14, 18, 22 |
| Mengevaluasi kesalahan prosedur | Pekerjaan siswa | Penalaran | Uraian | 17, 18 |

## 14. Gerbang PASS
Siswa dapat: mengidentifikasi sudut siku-siku dan hipotenusa; memilih penjumlahan atau pengurangan kuadrat sesuai sisi yang dicari; mengambil akar; menyamakan satuan; memeriksa hasil dengan substitusi kuadrat dan kewajaran a < c, b < c, dan c < a+b. Salah memilih hipotenusa atau memakai rumus pada segitiga sembarang memerlukan remediasi meskipun skor total tinggi. Kriteria ini desain internal, bukan standar resmi TKA.

## 15. Transfer dan panduan jawaban
1. **Tangga pemadam:** panjang tangga 15 m, jarak kaki dari dinding 9 m. Tinggi dicapai = √(15²−9²) = √(225−81) = √144 = **12 m**. Panduan: tangga = hipotenusa; tinggi = kaki.
2. **Lapangan:** panjang 20 m dan lebar 21 m. Diagonal = √(400+441) = √841 = **29 m** (20–21–29 tripel). Panduan: diagonal membentuk segitiga siku-siku.
3. **Peta koordinat:** selisih horizontal 5 km dan vertikal 12 km. Jarak lurus = √(25+144) = **13 km**. Panduan: selisih koordinat menjadi kaki segitiga.
4. **Rangka atap:** dua kaki siku-siku 8 m dan 15 m. Penyangga diagonal = √(64+225) = √289 = **17 m**. Panduan: siswa harus menandai sudut siku-siku pada model rangka sebelum menghitung.

## 16. Riset pedagogi dan keputusan desain
Urutan materi dimulai dari identifikasi sudut siku-siku dan makna hipotenusa, kemudian hubungan kuadrat, rumus, dan aplikasi — mengurangi risiko siswa menghafal a²+b²=c² tanpa mengenali kapan rumus berlaku. IES/WWC *Improving Mathematical Problem Solving Grades 4–8* (2012, rev. 2018; tautan hidup 31 Des 2026) mendukung penggunaan representasi visual dan pemantauan proses pada pemecahan masalah geometri; prinsip ini diterapkan melalui spesifikasi visual V1–V3, urutan identifikasi-sebelum-substitusi, dan cek kewajaran a < c, b < c, dan c < a+b. Tripel disajikan sebagai strategi efisien yang wajib diverifikasi. Referensi mendukung alasan desain; tidak ada klaim empiris pada siswa Les Cadas.

## 17. Audit desain

### Strategi (desk review §27.3)
Skor per delapan dimensi pada §8: rumus langsung 16/16; tripel/kelipatan 16/16; selisih kuadrat 16/16; estimasi akar 15/16 (prasyarat kelancaran kuadrat sempurna). Skor 14–16 = layak secara desain untuk masuk tahap uji — bukan bukti efektivitas empiris. Waktu, akurasi siswa, retensi, dan transfer empiris BELUM DIUJI.

### Delapan pertanyaan audit
| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | Baris “Teorema Pythagoras” terkonfirmasi pada matriks portal 31 Des 2026; trigonometri/3D/pembuktian formal berlabel pengayaan; CP Fase D konteks, bukan batas. |
| 2. Definisi/rumus | PASS | Syarat siku-siku, hipotenusa di depan 90° dan terpanjang, a²+b²=c², kaki a²=c²−b², akar positif, satuan konsisten. |
| 3. Verifikasi | PASS | 6 contoh, 22 latihan/kunci, 4 transfer dihitung ulang independen — tanpa ketidakcocokan (lihat Daftar hitung ulang). |
| 4. Prasyarat adaptif | PASS | Lima prasyarat dengan diagnostik, miskonsepsi, remediasi, retest; jalur SIAP/HAMPIR SIAP/PERLU PEMATANGAN. |
| 5. Diagram/identifikasi sisi | PASS | V1–V3 dengan anti-ambigu; seluruh soal dapat dikerjakan dari teks; identifikasi sisi sebelum substitusi diwajibkan pada setiap contoh. |
| 6. Batas inti/pengayaan | PASS | Matriks berlapis; frasa resmi untuk dimensi tanpa limit eksplisit; trigonometri/3D/pembuktian di pengayaan. |
| 7. Strategi cepat | PASS | Skor per dimensi dengan justifikasi; kontra-contoh 5-6-8, 9-12-16, 6-7-10; cek substitusi dan kewajaran. |
| 8. Riset proporsional | PASS | IES/WWC PG16 sebagai dukungan urutan representasi; tanpa klaim lokal/empiris. |

### Kartu audit 12 komponen
| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | Teorema Pythagoras, elemen Geometri dan Pengukuran. |
| Peta sumber | PASS | TKA/Perka/CP/pedagogi/HTML dipisah dengan status pemeriksaan per tanggal (§1). |
| Kelengkapan | PASS | Diagnostik, konsep, tripel, 6 contoh, 22 latihan+kunci, 4 transfer, strategi, PASS, audit. |
| Definisi/notasi/domain | PASS | Siku-siku, hipotenusa, kuadrat vs panjang, akar positif, satuan. |
| Prosedur | PASS | Semua contoh memakai DITANYAKAN–DIKETAHUI–tiga langkah dengan cek. |
| Prasyarat/diagnostik | PASS | §3 dengan jalur adaptif dan retest. |
| Naskah guru | PASS | Lima urutan dengan respons diharapkan dan koreksi (§5). |
| Batas kompleksitas | PASS | Matriks berlapis §12. |
| Strategi/alternatif | PASS | Skor §27.3 + tabel syarat/cek §8. |
| Variasi soal | PASS | Fondasi 6, aplikasi 6, penalaran 6, simulasi format resmi 4, transfer 4. |
| Keputusan revisi | PASS | Perubahan v1.0→v2.0 dicatat pada Riwayat. |
| Status/gap | PASS | Tidak ada gap kritis. Pengecualian nonkritis: (a) tidak ada contoh resmi publik Pythagoras pada portal (dicatat §1) — seluruh soal simulasi berlabel; (b) unduhan langsung PDF Perka/CP/Panduan gagal (waktu tunggu server) — klaim normatif bersandar pada portal yang ditelusuri dan bacaan terdokumentasi induk; (c) aset gambar V1–V3 belum diproduksi — spesifikasi tersedia, seluruh soal berbasis teks. |

### Daftar hitung ulang (independen)
| Butir | Perhitungan ulang | Hasil |
|---|---|---|
| Contoh 1 | 36+64=100 → 10 | ✔ |
| Contoh 2 | 169−25=144 → 12; 25+144=169 | ✔ |
| Contoh 3 | 25−9=16 → 4; 9+16=25 | ✔ |
| Contoh 4 | 81+144=225 → 15 | ✔ |
| Contoh 5 | 81+144=225=15² (3–4–5 ×3) | ✔ |
| Contoh 6 | 25+49=74; 8²=64<74<81=9² → √74≈8,60 | ✔ |
| Latihan 1–12 | 25; 100−36=64→8; 25+144=169; 64+225=289→17; 289−64=225→15; (jenis); 169→13; 64→8; 49+576=625→25; 625−49=576→24; 100/√2=5√2≈7,07; 36+64=100→10 | ✔ |
| Latihan 13–18 | 85≠100; 169−144=25→5; 16+81=97→≈9,85; √144=12; 64+225=289→17≠23 | ✔ |
| Latihan 19–22 | AC di depan B; 81+144=225→15 (≠225 panjang; ≠21=9+12; ≠13); 36+64=100≠121; 9+16=25 ✓, 25+36=61≠49, 64+225=289 ✓, 81+144=225≠256 | ✔ |
| Transfer 1–4 | 225−81=144→12; 400+441=841→29; 25+144=169→13; 64+225=289→17 | ✔ |
| Kontra-contoh | 5²+6²=61≠64=8²; 6²+7²=85≠100; 9²+12²=225≠256=16² | ✔ |

## 18. Referensi
1. Pusmendik, Kerangka TKA Matematika SMP (matriks Geometri dan Pengukuran; bentuk soal; pemeriksaan menyeluruh contoh publik), diperiksa 31 Desember 2026: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. Kepka BSKAP 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, *Improving Mathematical Problem Solving Grades 4–8* (2012, rev. 2018): https://ies.ed.gov/ncee/wwc/PracticeGuide/16
6. Bahan awal internal: `rangkuman materi tka matematika SMP.html` bagian 3.2 (tidak diubah).

## Riwayat revisi
- 1.0 (31 Desember 2026): materi HTML diperdalam; diagnostik, contoh, 18 latihan, transfer, dan audit ditambahkan (batch §30.37).
- 2.0 (31 Desember 2026, audit substantif): seluruh contoh ditulis ulang ke format DITANYAKAN–DIKETAHUI–tiga langkah dengan cek kewajaran a < c, b < c, dan c < a+b; ditambah cek kewajaran (§4.2), spesifikasi visual V1–V3 (§4.3), naskah guru lima urutan dengan respons diharapkan, lapisan D simulasi format resmi (PG/PGK Kategori/PGK MCMA; 4 butir → total 22 latihan berkunci), skor strategi per delapan dimensi §27.3 dengan justifikasi, miskonsepsi dengan diagnosis dan latihan pemulihan, matriks batas dengan frasa resmi, kisi-kisi dengan stimulus dan pemetaan butir, peta sumber dengan status pemeriksaan dan temuan tidak adanya contoh resmi publik Pythagoras pada portal, daftar hitung ulang, dan verifikasi independen seluruh butir. Status: **LULUS AUDIT DESAIN** dengan tiga pengecualian nonkritis dinyatakan pada Kartu audit komponen 12.

### Cross-audit CA-007 — Pemeriksaan kewajaran hipotenusa (31 Desember 2026)
- **Status:** DIREVISI — klarifikasi notasi pemeriksaan.
- **Risiko:** P1 (cek kewajaran sebelumnya hanya menuliskan satu kaki, meskipun a dan b sama-sama didefinisikan sebagai kaki).
- **Materi pembanding:** SMP 3.1 Sudut; SMP 3.3 Kekongruenan dan Kesebangunan; SMP 3.6 Luas dan Volume Bangun Ruang (pemakaian Pythagoras untuk memperoleh panjang miring bila diperlukan).
- **Lokasi yang diperiksa:** §4.2, §5.3, contoh kerja, GERBANG PASS, strategi, dan catatan audit yang memakai cek kewajaran.
- **Bukti dan analisis:** naskah mendefinisikan a dan b sebagai kedua kaki segitiga siku-siku, sedangkan c adalah hipotenusa. Syarat kewajaran panjang harus mencakup kedua kaki: a < c dan b < c; ketaksamaan segitiga memberi c < a+b. Bentuk lama b < c < a+b tidak salah jika b adalah kaki yang dipilih, tetapi tidak menyebut eksplisit bahwa a juga harus lebih pendek dari c.
- **Keputusan:** perjelas cek kewajaran agar tidak bergantung pada penamaan atau urutan kedua kaki.
- **Tindakan/revisi:** seluruh kemunculan b < c < a+b diganti menjadi a < c, b < c, dan c < a+b.
- **Verifikasi:** rumus dan contoh 5–7 menghasilkan c=√74≈8,60; kedua kaki 5 dan 7 lebih pendek dari c, dan c<12. Verifikasi simbolik juga berlaku untuk semua segitiga siku-siku nondegenerat.
- **Commit:** dicatat pada log cross-audit.


### Cross-audit CA-006 — Konsistensi jalur konsep lintas materi (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik substansi pada sambungan yang diperiksa).
- **Materi pembanding:** SMP 3.1 Sudut; SMP 3.3 Kekongruenan dan Kesebangunan; SMP 3.6 Luas dan Volume Bangun Ruang.
- **Lokasi yang diperiksa:** §4.1–4.2; definisi hipotenusa, syarat siku-siku, satuan.
- **Bukti dan analisis:** Teorema Pythagoras dibatasi pada segitiga siku-siku; hipotenusa adalah sisi di depan sudut 90° dan merupakan sisi terpanjang. Syarat satuan sejenis ditegaskan. CA-007 terpisah memperjelas pemeriksaan kewajaran kedua kaki.
- **Keputusan:** Pertahankan syarat penerapan; tidak boleh dipakai pada segitiga sembarang.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan agar sambungan konsep dan batas cakupan dapat ditelusuri.
- **Verifikasi:** pembacaan silang definisi, syarat, notasi, dan contoh representatif pada dokumen materi final di branch `main`; tidak mengklaim menjalankan ulang seluruh skrip hitung eksternal.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — catatan ini tidak menggantikan audit ulang seluruh butir.
- Pemeriksaan representatif: Contoh 1–6 (10, 12, 4, 15, 15, √74≈8,60), latihan 7–18 dan PG/PGK 19–22; syarat segitiga siku-siku, hipotenusa, dan ketaksamaan segitiga juga ditinjau. Hasil yang diperiksa konsisten; belum merupakan penghitungan ulang menyeluruh setiap butir.
- **Batas:** contoh, latihan, transfer, opsi, dan kunci yang tidak disebut eksplisit belum boleh dianggap sudah dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 6 contoh kerja; 22 latihan dengan 22 entri kunci; 2 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–22; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
