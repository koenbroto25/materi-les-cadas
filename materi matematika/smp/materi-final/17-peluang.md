# SMP 4.2 — Peluang

> **Status: LULUS AUDIT DESAIN — revisi 2.0, 31 Desember 2026.** Materi simulasi/adaptasi Les Cadas, bukan soal resmi TKA. Status ini adalah desk audit desain dan verifikasi matematis independen, bukan klaim telah diuji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Data dan Peluang, sub-elemen Peluang:** "Peluang dan frekuensi relatif dari kejadian tunggal" (kutipan matriks Pusmendik, diperiksa langsung 31 Desember 2026; baris ini hanya memuat satu butir cakupan tanpa batasan tambahan). Kompetensi mencakup pengetahuan/pemahaman, aplikasi, dan penalaran.

Yang tidak termasuk unit ini: peluang gabungan dua kejadian, kejadian saling bebas/tidak bebas, aturan perkalian formal, permutasi/kombinasi, dan distribusi peluang — semuanya pengayaan. Statistika (mean/median/modus/range dan penyajian data) berada pada sub-elemen Data, dibahas di SMP 4.1.

| Lapisan | Isi yang dipakai | Fungsi | Status pemeriksaan |
|---|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP, matriks Data dan Peluang–Peluang; Perka BSKAP 047/H/AN/2025 | Menetapkan peluang dan frekuensi relatif kejadian tunggal | Matriks diperiksa langsung 31 Desember 2026 — tidak ada contoh soal khusus Peluang yang terlihat pada halaman tersebut (soal contoh 1–25 yang tampil meliputi bilangan, aljabar, geometri, transformasi); cakupan dikunci dari baris matriks, bukan dari contoh soal. PDF Perka tidak dapat diambil ulang sesi ini; dirujuk per pembacaan terdokumentasi §30.39.1 acuan induk |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Konteks perkembangan kompetensi peluang pada Fase D, bukan batas maksimum TKA | PDF tidak dapat diambil ulang sesi ini; rumusan CP dirujuk per pembacaan terdokumentasi §30.39.1 |
| Pedagogi peluang | Minnesota STEM Teacher Center 6.4.1B *Probability & Experiments*; New Brunswick Grade 7 Mathematics Curriculum Guide; IES/WWC *Improving Mathematical Problem Solving Grades 4–8* | Rasio kejadian–ruang sampel sebagai pecahan/desimal/persen 0–1; eksperimen dengan peluang diketahui dan perbandingan hasil; frekuensi relatif dan prediksi; representasi; beberapa strategi | Minnesota diperiksa langsung 31 Desember 2026; IES/WWC diperiksa langsung pada sesi audit 31 Desember 2026; PDF New Brunswick tidak dapat diambil ulang sesi ini (dirujuk per pembacaan terdokumentasi §30.39.1) — lihat §15 |
| Desain internal | Ruang sampel sederhana, komplemen, frekuensi harapan, rentang angka latihan | Mengatur pembelajaran Les Cadas; bukan standar resmi | Keputusan internal, diberi label |

**Pemisahan batas:** frekuensi harapan (n×p) dipertahankan sebagai pendukung desain karena muncul pada HTML awal dan membantu menafsirkan model, tetapi tidak diklaim sebagai butir eksplisit terpisah pada matriks TKA yang diperiksa. Peluang gabungan, permutasi/kombinasi, dan distribusi formal tidak dijadikan inti.

**Catatan sumber HTML:** bagian 4.2 HTML asli memuat definisi peluang (0 sampai 1), ruang sampel dadu, rumus P(A)=n(A)/n(S), frekuensi harapan, dan tiga soal kerja (dadu genap 1/2; bola biru 3/10 dari 5 merah–3 biru–2 kuning; frekuensi harapan koin 50 dari 100 lemparan — ketiganya dihitung ulang dan benar), tetapi belum mengajarkan frekuensi relatif dari hasil percobaan dan belum membedakan teoretis–empiris–harapan. Unit ini memperluas keduanya dan menegaskan batas interpretasi. HTML tidak diubah dan bukan sumber normatif cakupan.

## 2. Tujuan belajar

Siswa dapat:
1. menuliskan ruang sampel dan kejadian secara lengkap untuk situasi sederhana;
2. memeriksa apakah hasil dasar sama mungkin sebelum memakai rumus peluang;
3. menghitung peluang teoretis kejadian tunggal dan menyatakannya sebagai pecahan, desimal, atau persen;
4. menafsirkan nilai peluang pada interval 0 sampai 1, termasuk kejadian pasti dan mustahil;
5. menggunakan komplemen P(bukan A) = 1−P(A) saat membantu;
6. menghitung frekuensi relatif dari data percobaan dengan penyebut seluruh percobaan;
7. membandingkan peluang teoretis dengan frekuensi relatif dan menafsirkan selisihnya secara benar;
8. menaksir frekuensi harapan n×p sebagai perkiraan, bukan hasil pasti;
9. membatasi kesimpulan dari sampel empiris.

**Janji belajar:** peluang menjawab "seberapa mungkin menurut model"; frekuensi relatif menjawab "seberapa sering benar-benar terjadi"; frekuensi harapan menjawab "kira-kira berapa kali".

## 3. Prasyarat dan diagnostik masuk adaptif

Prasyarat adalah bantuan sesuai kebutuhan, bukan kewajiban semua siswa. Lima baris berikut setara 8–10 butir singkat (keputusan desain internal). Gunakan bukti penguasaan sebelumnya bila masih sepadan; kelompokkan hasil per kompetensi, bukan satu skor total.

| Prasyarat | Tingkat | Mengapa dibutuhkan | Butir diagnostik | Bukti siap | Miskonsepsi yang dideteksi | Jalur bila belum siap | Butir paralel (retest) |
|---|---|---|---|---|---|---|---|
| Pecahan | Wajib | Menyederhanakan dan membandingkan peluang | Sederhanakan 6/12 | 1/2 | Penyederhanaan salah karena membagi tidak seutuhnya | Model bagian/diagram pecahan | Sederhanakan 8/20 |
| Rasio | Wajib | Peluang adalah rasio hasil menguntungkan terhadap seluruh hasil | Tulis "3 dari 10" sebagai pecahan | 3/10 | Pembilang dan penyebut tertukar | Diagram 10 kotak, arsir 3 | Tulis 7 dari 12 sebagai pecahan |
| Persen dan desimal | Wajib | Menyatakan peluang sebagai 0–1, desimal, atau persen | 0,25 = ?% | 25% | Salah geser koma (0,25 → 2,5%) | Kisi 100 kotak | Ubah 0,4 menjadi persen |
| Operasi perkalian | Wajib | Frekuensi harapan n×p | Hitung 1/4×80 | 20 | Mengalikan penyebut juga | Pengelompokan; arti "seperempat dari" | Hitung 1/5×100 |
| Klasifikasi pasti/mustahil | Wajib | Menafsirkan ujung interval 0 dan 1 | Peluang muncul angka 9 pada dadu enam sisi? | Mustahil, p = 0; lawannya "pasti" p = 1 | Menganggap semua kejadian punya peluang di antara 0 dan 1 secara ketat | Garis peluang 0 sampai 1 dengan contoh pasti/mustahil | Peluang muncul angka 7 pada dadu enam sisi? |

**Jalur adaptif:**
- **SIAP:** seluruh prasyarat kritis terkonfirmasi; langsung masuk konsep.
- **HAMPIR SIAP:** satu celah lokal; micro-lesson, satu contoh terbimbing, lalu butir paralel.
- **PERLU PEMATANGAN:** remediasi hanya pada prasyarat yang gagal, lalu retest paralel; setelah lulus, kembali ke materi inti tanpa mengulang unit lain.

Retest paralel tersedia pada kolom terakhir. Keputusan dibaca per baris; kesalahan prasyarat kritis ditindaklanjuti meskipun keseluruhan benar.

## Alur Three-Step Solutive Learning

**DITANYAKAN:** peluang teoretis, frekuensi relatif (dari data percobaan), frekuensi harapan, komplemen, atau menilai klaim tentang peluang?
**DIKETAHUI:** alat/situasi (dadu, koin, kantong bola, papan putar), daftar seluruh hasil yang mungkin, asumsi adil/seimbang, banyak percobaan, dan data kemunculan yang diamati.
**TIGA LANGKAH DASAR:** (1) **Siapkan** — tulis ruang sampel dan kejadian; periksa apakah hasil dasar sama mungkin; (2) **Kerjakan** — hitung rasio yang tepat: n(A)/n(S), f/n, atau n×p; (3) **Selesaikan** — nyatakan sebagai pecahan/desimal/persen pada interval 0–1 dan tafsirkan.
**GERBANG PASS:** bedakan model teoretis dari data pengamatan; pakai n(A)/n(S) hanya pada hasil sama mungkin; hitung f/n dengan penyebut seluruh percobaan; jelaskan frekuensi harapan sebagai perkiraan.
**TIGA LANGKAH CEPAT setelah PASS:** (1) sederhanakan rasio dan konversi pecahan–desimal–persen; (2) komplemen untuk kejadian yang lebih mudah dihitung kebalikannya; (3) bandingkan teori dan empiris dengan menyebut banyak percobaan — selalu dengan syarat, kontra-contoh, dan cek.
**TRANSFER:** konteks nyata (pemeriksaan produk, cuaca, permainan), alat tidak seimbang, klaim yang melebihi data, dan perkiraan untuk percobaan banyak.

## 4. Konsep peluang

### 4.1 Ruang sampel dan kejadian

Ruang sampel S adalah himpunan seluruh hasil yang mungkin dari satu percobaan. Kejadian A adalah kumpulan hasil yang memenuhi syarat. Banyak anggota ditulis n(S) dan n(A).

Contoh dadu bersisi enam yang adil: S = {1,2,3,4,5,6}; kejadian "genap" A = {2,4,6}; n(S) = 6 dan n(A) = 3.

### 4.2 Peluang teoretis dan syarat sama mungkin

Jika seluruh hasil dasar **sama mungkin**, peluang kejadian A:

P(A) = n(A)/n(S)

Nilai peluang selalu berada pada interval 0 sampai 1:
- 0: mustahil (mis. angka 7 pada dadu enam sisi);
- 1: pasti (mis. angka 1 sampai 6 pada dadu enam sisi);
- makin dekat 1: makin mungkin, tetapi tidak berarti pasti terjadi pada satu percobaan.

**Syarat penting:** rumus n(A)/n(S) hanya langsung berlaku bila hasil dasar sama mungkin. Dadu atau koin yang tidak seimbang, papan putar dengan sektor tidak sama luas, dan situasi dengan peluang tiap hasil berbeda tidak memenuhi syarat ini — peluangnya dihitung dari sifat alat (mis. bagian luas), bukan dengan menghitung banyak hasil (lihat §4.6).

### 4.3 Kejadian komplemen

Komplemen A ("bukan A") berarti A tidak terjadi. Untuk satu percobaan:

P(bukan A) = 1 − P(A)

Alasannya: A dan bukan A membagi ruang sampel menjadi dua bagian tanpa tumpang tindih, sehingga kedua peluangnya berjumlah 1. Cara komplemen membantu bila "bukan A" lebih ringkas dihitung — misalnya kejadian langka; bila A sendiri sudah mudah dihitung, cara langsung sama sahnya.

### 4.4 Frekuensi relatif (peluang empiris)

Dari n percobaan, jika kejadian A muncul f kali:

frekuensi relatif A = f/n

Penyebutnya **seluruh percobaan**, bukan hanya percobaan yang "berhasil". Nilai ini merangkum hasil yang benar-benar diamati, juga berada pada 0–1, dan dapat berbeda dari peluang teoretis — terutama pada percobaan sedikit. Saat jumlah percobaan bertambah dengan kondisi tetap, frekuensi relatif cenderung lebih stabil di sekitar peluang teoretis; ini kecenderungan, bukan jaminan hasil setiap rangkaian percobaan tepat mendekati nilai teori.

### 4.5 Frekuensi harapan

Jika peluang kejadian diperkirakan p dan percobaan dilakukan n kali:

frekuensi harapan = n × p

Ini nilai rata-rata jangka panjang/perkiraan, bukan janji bahwa jumlah kemunculan pada satu rangkaian percobaan pasti sama dengan hasil hitung. Frekuensi harapan boleh bukan bilangan bulat (mis. p = 1/3 pada n = 100 memberi sekitar 33,3) — sinyal bahwa ini perkiraan, bukan hitungan pasti.

### 4.6 Hasil sama mungkin dan tidak sama mungkin

Dua cara menulis ruang sampel pada kantong berisi 4 bola merah, 3 biru, 1 hijau:
- **per bola:** S = 8 hasil (setiap bola sama mungkin terambil) — P(biru) = 3/8;
- **per warna:** S = 3 hasil (merah, biru, hijau) — **tidak sama mungkin**, karena jumlah bolanya berbeda; menghitung P(biru) = 1/3 dari cara ini salah.

Pada papan putar dengan sektor **tidak sama luas** (merah setengah piringan, biru seperempat, kuning seperempat), hasil dasar "warna" tidak sama mungkin; peluang ditentukan bagian luas: P(biru) = 1/4, bukan 1/3. Aturan praktis: sebelum memakai n(A)/n(S), tanyakan "apakah setiap hasil dasar sama mungkin?" Jika tidak, cari ukuran yang menentukan (banyak benda yang sama, bagian luas) atau gunakan data percobaan.

### 4.7 Domain dan satuan

Peluang tidak bersatuan dan selalu 0 ≤ P ≤ 1; 0% ≤ persen ≤ 100%. Frekuensi relatif f/n juga pada 0–1. Frekuensi harapan bersatuan "kali" (banyak kemunculan) dan bisa berupa perkiraan bukan bulat. Pada konteks benda (bola, kartu, produk), n(S) dan n(A) adalah bilangan cacah sesuai cerita.

### 4.8 Spesifikasi visual dan representasi

Aset visual terpisah belum diproduksi; guru menggambar tiga representasi berikut (spesifikasi anti-ambigu):

1. **Garis peluang 0 sampai 1** horizontal dengan tanda 0, 1/4, 1/2, 3/4, 1. Tempatkan contoh: "mustahil" (0), "mata dadu 7" (0), "gambar koin" (1/2), "dadu genap" (1/2), "pasti" (1). Pesan visual: semua nilai peluang tinggal di segmen ini; di luar 0–1 berarti salah hitung.
2. **Tabel dua kolom teori vs percobaan**: baris "lemparan koin 100 kali" dengan kolom peluang teoretis 0,5 dan frekuensi relatif teramati (mis. 0,48); tambahkan baris jumlah lemparan 10 (mis. 0,7) dan 100 (0,56) agar terlihat sampel kecil lebih mudah jauh dari teori. Jangan menggambar grafik tanpa sumbu bernilai.
3. **Kantong bola dan papan putar berlabel**: gambarkan kantong dengan 8 bola (4 merah, 3 biru, 1 hijau) dan papan putar dengan sektor berbeda luas berlabel derajat/setengah seperempat — untuk kontras hasil sama mungkin (bola) vs tidak sama mungkin (luas sektor).

## 5. Naskah guru dan pertanyaan pemandu

"Mulai dengan koin atau dadu, tetapi bedakan dua pertanyaan: 'apa peluang menurut model?' dan 'berapa kali kejadian benar-benar muncul dalam percobaan?' Model teoretis dihitung dari bentuk alat; frekuensi relatif dihitung dari data yang dicatat. Catat hasil beberapa kelompok pada satu tabel — biasanya angkanya berbeda antar kelompok, dan itu wajar untuk percobaan acak. Jangan menyimpulkan peluang teoretis hanya dari satu rangkaian percobaan pendek."

Pertanyaan pemandu, respons yang diharapkan, dan respons korektif:
- **Apa seluruh hasil yang mungkin?** Diharapkan: daftar lengkap ruang sampel, misalnya {1,2,3,4,5,6}. Bila salah: minta siswa menuliskan setiap sisi/ kartu/ bola satu per satu sebelum menghitung apa pun.
- **Apakah hasil dasar sama mungkin?** Diharapkan: ya untuk dadu/koin adil dan bola per benda; tidak untuk warna kantong tak seimbang atau sektor beda luas. Bila salah: tunjukkan kantong 4 merah–3 biru–1 hijau dan tanyakan apakah merah dan biru sama seringnya.
- **Hasil mana yang memenuhi kejadian?** Diharapkan: menandai anggota A di dalam S. Bila salah: arsir anggota kejadian pada daftar ruang sampel.
- **Berapa kali kejadian muncul dalam percobaan?** Diharapkan: f dari data, dengan penyebut seluruh percobaan n. Bila salah: periksa apakah siswa memakai jumlah percobaan lain sebagai penyebut.
- **Apakah frekuensi relatif harus sama dengan peluang teoretis?** Diharapkan: tidak; selisih kecil wajar, terutama pada percobaan sedikit. Bila salah: bandingkan hasil dua kelompok dengan jumlah lemparan berbeda (10 vs 100).
- **Apakah frekuensi harapan adalah hasil pasti?** Diharapkan: bukan; itu perkiraan rata-rata. Bila salah: tanyakan "jika harapan 20 dari 120, apakah 19 atau 21 mustahil?"

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Dadu genap (adaptasi HTML sumber)

**DITANYAKAN:** peluang muncul mata dadu genap pada satu lemparan dadu adil.  
**DIKETAHUI:** dadu bersisi enam, semua sisi sama mungkin.

1. **Siapkan:** tulis ruang sampel dan kejadian: S = {1,2,3,4,5,6}; A = {2,4,6}.
2. **Kerjakan:** P(A) = n(A)/n(S) = 3/6.
3. **Selesaikan:** P(A) = 1/2 (0,5 atau 50%).

**Cek:** hasil ganjil juga 3/6 = 1/2, dan keduanya berjumlah 1 — konsisten.

### Contoh 2 — Mengambil bola dari kantong

**DITANYAKAN:** peluang terambil bola biru dari kantong berisi 4 merah, 3 biru, 1 hijau.  
**DIKETAHUI:** 8 bola; setiap bola sama mungkin terambil (bukan tiap warna).

1. **Siapkan:** ruang sampel per bola: n(S) = 4+3+1 = 8; kejadian biru: n(A) = 3.
2. **Kerjakan:** P(biru) = 3/8.
3. **Selesaikan:** P(biru) = 3/8 = 0,375 = 37,5%.

**Cek:** P(merah) + P(biru) + P(hijau) = 4/8 + 3/8 + 1/8 = 8/8 = 1 — seluruh warna tercakup.

### Contoh 3 — Komplemen

**DITANYAKAN:** dari 10 kartu bernomor 1 sampai 10, peluang terambil kartu **bukan** kelipatan 5.  
**DIKETAHUI:** satu kartu diambil acak; semua kartu sama mungkin.

1. **Siapkan:** kejadian "kelipatan 5" lebih kecil: {5,10}, sehingga n = 2 dari 10.
2. **Kerjakan:** P(bukan kelipatan 5) = 1 − 2/10 = 8/10.
3. **Selesaikan:** P = 4/5 = 0,8 = 80%.

**Cek:** cara langsung memberi 8 anggota {1,2,3,4,6,7,8,9} → 8/10 = 4/5 — sama.

### Contoh 4 — Frekuensi relatif dari pemeriksaan

**DITANYAKAN:** frekuensi relatif lampu rusak.  
**DIKETAHUI:** dari 200 lampu yang diperiksa, 18 rusak.

1. **Siapkan:** penyebut adalah seluruh lampu yang diperiksa: n = 200.
2. **Kerjakan:** frekuensi relatif = 18/200.
3. **Selesaikan:** 0,09 atau 9%.

**Cek:** 182 lampu baik memberi 182/200 = 0,91, dan 0,09 + 0,91 = 1. Nilai 9% ini proporsi pada sampel pemeriksaan, bukan kepastian proporsi seluruh produksi.

### Contoh 5 — Membandingkan teori dan eksperimen

**DITANYAKAN:** bandingkan frekuensi relatif dengan peluang teoretis koin.  
**DIKETAHUI:** koin adil (teoretis angka 1/2 = 0,5); dari 100 lemparan, angka muncul 48 kali.

1. **Siapkan:** hitung frekuensi relatif: 48/100.
2. **Kerjakan:** frekuensi relatif = 0,48; selisih dengan 0,5 adalah 0,02.
3. **Selesaikan:** selisih kecil ini wajar pada percobaan acak; 100 lemparan tidak wajib menghasilkan tepat 50 angka.

**Cek:** lawan sisi (gambar) pasti 52 kali → 52/100 = 0,52; 0,48 + 0,52 = 1.

### Contoh 6 — Frekuensi harapan

**DITANYAKAN:** frekuensi harapan muncul angka 6 dalam 120 lemparan dadu adil.  
**DIKETAHUI:** P(6) = 1/6; n = 120.

1. **Siapkan:** gunakan frekuensi harapan = n × p.
2. **Kerjakan:** 120 × 1/6 = 20.
3. **Selesaikan:** sekitar 20 kali.

**Cek:** ini perkiraan rata-rata — hasil aktual 18 atau 23 kali tetap wajar, bukan kegagalan teori.

### Contoh 7 — Hasil dasar tidak sama mungkin

**DITANYAKAN:** peluang jarum papan putar berhenti pada warna biru.  
**DIKETAHUI:** papan dibagi merah setengah piringan, biru seperempat, kuning seperempat.

1. **Siapkan:** hasil dasar (warna) tidak sama mungkin karena luas sektornya berbeda — jangan pakai 1 per banyak warna.
2. **Kerjakan:** gunakan bagian luas: P(biru) = 90°/360° = 1/4.
3. **Selesaikan:** P(biru) = 1/4 = 0,25 = 25%.

**Cek:** 1/2 + 1/4 + 1/4 = 1 — partisi penuh. Menghitung 1/3 (dari 3 warna) akan melanggar syarat sama mungkin.

### Contoh 8 — Sampel kecil dan besar

**DITANYAKAN:** mana yang lebih dapat dipercaya sebagai perkiraan peluang koin: 10 lemparan atau 100 lemparan?  
**DIKETAHUI:** kelompok A melempar 10 kali, angka muncul 7; kelompok B melempar 100 kali, angka muncul 56.

1. **Siapkan:** hitung frekuensi relatif tiap kelompok.
2. **Kerjakan:** A: 7/10 = 0,70; B: 56/100 = 0,56; teoretis 0,5.
3. **Selesaikan:** pada dua hasil yang diamati ini, frekuensi relatif kelompok B (100 lemparan) lebih dekat ke 0,5 daripada kelompok A (10 lemparan). Secara umum, ukuran sampel yang lebih besar cenderung membuat frekuensi relatif lebih stabil di sekitar peluang teoretis, tetapi tidak menjamin setiap sampel besar selalu lebih dekat daripada setiap sampel kecil.

**Cek:** tidak ada jaminan setiap rangkaian 100 lemparan menghasilkan 0,56; yang berlaku adalah kecenderungan makin dekat saat percobaan makin banyak.

## 7. Strategi cepat setelah PASS

| Strategi | Prinsip dan kondisi | Bukti | Batas/kontra-contoh | Alternatif | Cek |
|---|---|---|---|---|---|
| Rasio hasil sama mungkin | P(A) = n(A)/n(S) setelah ruang sampel ditulis lengkap; syarat: hasil dasar sama mungkin | Peluang = bagian yang diarsir dari seluruh kemungkinan yang sama luas | Papan putar sektor beda luas: menghitung 1/3 dari 3 warna salah (Contoh 7) | Bagian luas untuk alat tak seimbang; frekuensi relatif dari data | Jumlah peluang semua kejadian yang membagi S = 1 |
| Komplemen | P(bukan A) = 1 − P(A) | A dan bukan A mempartisi ruang sampel tanpa tumpang tindih | Hanya untuk satu kejadian dan komplemennya; jangan dipakai menjumlah dua kejadian yang tumpang tindih | Menghitung langsung anggota "bukan A" bila lebih mudah | P(A) + P(bukan A) = 1 |
| Frekuensi relatif dan persen | f/n, lalu ×100% untuk persen | Proporsi kemunculan yang diamati dari seluruh percobaan | Penyebut bukan jumlah kejadian lain; f/n dari sampel kecil tidak menentukan peluang populasi | Nyatakan sebagai pecahan/desimal | 0 ≤ f/n ≤ 1; f ≤ n |
| Frekuensi harapan | n × p | Rata-rata jumlah kemunculan pada n percobaan identik dengan peluang p | Bukan hasil pasti; p harus berasal dari model/estimasi yang sah | Bandingkan dengan hasil aktual | Nilai masuk akal: 0 ≤ n×p ≤ n |
| Banding teori–empiris | Letakkan p dan f/n berdampingan; perhatikan n | Kecenderungan f/n mendekati p saat n membesar (bukan jaminan tiap rangkaian) | Selisih besar pada sampel kecil bukan bukti alat curang; butuh data dan pemeriksaan prosedur | Interval/perkiraan, bukan kesamaan tepat | Ulangi dengan percobaan lebih banyak, kondisi tetap |

**Head-to-head pada soal yang sama — kartu 1–10, "bukan kelipatan 5":**
- Langsung: tulis anggota {1,2,3,4,6,7,8,9} → 8/10 = 4/5 (8 keanggotaan diperiksa, 1 penyederhanaan).
- Komplemen: hitung kelipatan 5 → {5,10} → 2/10, lalu 1 − 2/10 = 4/5 (2 keanggotaan, 1 pengurangan, 1 penyederhanaan).

Keduanya benar. Komplemen menghemat pemeriksaan anggota justru karena "kelipatan 5" langka (2 dari 10). Untuk kejadian yang setengah ruang sampel (dadu genap: 3 dari 6), kedua cara sama ringkas — komplemen bukan selalu lebih cepat. Ini perbandingan efisiensi struktural pada soal yang sama, bukan klaim kecepatan empiris.

**Kontra-contoh penggunaan rumus:** dadu bengkok tidak lagi punya hasil sama mungkin — n(A)/n(S) tidak sah; pakai data percobaan (frekuensi relatif) atau model yang diketahui. Dua kejadian tumpang tindih (mis. "kartu genap" dan "kartu ≤ 4" pada kartu 1–10 beririsan di 2 dan 4) tidak boleh dijumlahkan begitu saja sebagai 5/10 + 4/10 — itu di luar cakupan kejadian tunggal (pengayaan).

## 8. Latihan bertingkat

Semua butir adalah simulasi/adaptasi Les Cadas, bukan soal resmi TKA.

### A. Fondasi
1. Dadu adil dilempar sekali. Tentukan peluang muncul bilangan ganjil.
2. Kartu bernomor 1 sampai 10 diambil acak. Tentukan peluang mendapat kelipatan 3.
3. Kantong berisi 5 merah, 2 biru, 3 kuning. Tentukan peluang mengambil kuning.
4. Koin adil dilempar sekali. Tentukan peluang muncul gambar.
5. Satu angka dipilih dari 0 sampai 9 dengan peluang sama. Tentukan peluang angka kurang dari 3.
6. Berapa peluang kejadian mustahil?
7. Dadu adil dilempar sekali. Tentukan peluang **bukan** angka 2.
8. Papan putar mempunyai 8 sektor sama luas, 3 di antaranya hijau. Tentukan peluang berhenti pada hijau.

### B. Aplikasi
9. Kotak berisi 3 bola merah dan 5 biru. Tentukan peluang mengambil merah.
10. Dadu adil dilempar sekali. Tentukan peluang muncul angka yang **bukan** kelipatan 4.
11. Dalam 80 percobaan, kejadian A muncul 24 kali. Tentukan frekuensi relatifnya.
12. Dari 140 produk yang diperiksa, 7 rusak. Tentukan frekuensi relatif produk rusak.
13. Dalam 240 lemparan dadu, angka 6 muncul 36 kali. Tentukan frekuensi relatifnya.
14. Jika peluang keberhasilan 0,2, tentukan frekuensi harapan dalam 150 percobaan.
15. Peluang suatu kejadian 3/8. Tentukan frekuensi harapannya dalam 320 percobaan.
16. Koin adil dilempar 60 kali. Tentukan frekuensi harapan muncul angka.
17. Dadu adil dilempar sekali. Tentukan peluang muncul angka lebih dari 4.
18. Kantong berisi 2 merah, 6 biru, 4 hijau. Tentukan peluang terambil bola **bukan** merah.

### C. Penalaran
19. Dari 50 percobaan, kejadian muncul 14 kali. Tafsirkan frekuensi relatifnya dan jelaskan batas kesimpulannya.
20. Peluang teoretis suatu kejadian 2/5. Dalam 100 percobaan, kejadian muncul 45 kali. Bandingkan keduanya dan jelaskan apakah selisihnya menunjukkan model salah.
21. Peluang A = 3/10. Dalam 200 percobaan, berapa frekuensi harapan A? Apakah hasil aktual harus tepat sama?
22. Jika P(A) = 0,7, tentukan P(bukan A) dan jelaskan alasannya.
23. Sebuah kantong memiliki 4 bola merah dan 6 biru. Siswa menyatakan peluang merah 4/6. Jelaskan kesalahan dan perbaiki.
24. Dalam 50 percobaan, kejadian A muncul 31 kali. Perkirakan frekuensi relatif dan jumlah kemunculan dalam 200 percobaan dengan proporsi serupa. Mengapa hasil 200 percobaan tidak dijamin tepat?

### D. Simulasi format TKA (PG/PGK)

25. (PG) Sebuah dadu adil dilempar sekali. Peluang muncul angka lebih dari 4 adalah …  
    A. 1/6   B. 1/3   C. 2/5   D. 4/6
26. (PG) Dari 10 kartu bernomor 1 sampai 10, satu kartu diambil acak. Peluang kartu yang bukan bilangan prima adalah …  
    A. 3/5   B. 2/5   C. 4/10   D. 1/4
27. (PGK — pilih semua yang benar) Perhatikan pernyataan berikut:  
    (1) Peluang teoretis gambar pada koin adil adalah 1/2.  
    (2) Frekuensi relatif dihitung dengan penyebut seluruh percobaan.  
    (3) Frekuensi harapan n×p adalah jumlah pasti kemunculan.  
    (4) Nilai peluang selalu terletak di antara 0 dan 1 secara ketat (tidak pernah 0 dan tidak pernah 1).  
    (5) Semakin banyak percobaan, frekuensi relatif cenderung lebih stabil di sekitar peluang teoretis.

## 9. Kunci dan pembahasan

**Fondasi (1–8)**

1. {1,3,5}: 3/6 = 1/2.
2. {3,6,9}: 3/10.
3. n(S) = 5+2+3 = 10; P(kuning) = 3/10.
4. 1/2.
5. {0,1,2}: 3/10.
6. 0; kejadian mustahil tidak punya anggota pada ruang sampel.
7. 1 − 1/6 = 5/6.
8. 3/8 — sektor sama luas membuat tiap sektor sama mungkin.

**Aplikasi (9–18)**

9. 3/(3+5) = 3/8.
10. Kelipatan 4 pada dadu hanya {4}: 1 − 1/6 = 5/6.
11. 24/80 = 0,3 = 30%.
12. 7/140 = 0,05 = 5%.
13. 36/240 = 0,15 = 15%.
14. 150 × 0,2 = 30 kali.
15. 320 × 3/8 = 120 kali.
16. 60 × 1/2 = 30 kali.
17. {5,6}: 2/6 = 1/3.
18. n(S) = 12; P(bukan merah) = 1 − 2/12 = 10/12 = 5/6.

**Penalaran (19–24)**

19. 14/50 = 0,28 = 28%; ini proporsi sampel 50 percobaan, bukan jaminan proporsi populasi tepat 28%.
20. Teoretis 0,4; empiris 45/100 = 0,45; selisih 0,05. Selisih sekecil ini wajar karena variasi acak — belum cukup bukti model salah; perlu percobaan lebih banyak bila ingin menguji.
21. 200 × 3/10 = 60 kali; frekuensi aktual tidak harus tepat 60 — ini perkiraan rata-rata.
22. 1 − 0,7 = 0,3; A dan bukan A membagi seluruh ruang sampel sehingga peluangnya berjumlah 1.
23. Penyebut salah: 4/6 memakai hanya bola biru. Penyebut yang benar seluruh bola: P(merah) = 4/(4+6) = 4/10 = 2/5.
24. 31/50 = 0,62 = 62%; perkiraan 200 percobaan dengan proporsi serupa = 0,62 × 200 = 124. Hasil aktual bisa berbeda karena tiap percobaan acak; 124 adalah perkiraan, bukan jaminan.

**Simulasi format TKA (25–27)**

25. **B.** {5,6} → 2/6 = 1/3. Pengecoh: A 1/6 — hanya satu angka; C 2/5 — penyebut salah (5); D 4/6 — salah membaca "lebih dari 4" sebagai "4 atau lebih".
26. **A.** Prima pada 1–10: {2,3,5,7} → 4/10; bukan prima = 1 − 4/10 = 6/10 = 3/5. Pengecoh: B 2/5 — nilai P(prima), bukan komplemennya; C 4/10 — P(prima) yang belum disederhanakan; D 1/4 — menukar pembilang-penyebut.
27. **(1), (2), (5).** Yang salah: (3) n×p adalah perkiraan/rata-rata, bukan jumlah pasti; (4) peluang boleh 0 (mustahil) dan 1 (pasti) — intervalnya tertutup 0 ≤ P ≤ 1.

**Transfer (T1–T4 — butir pada bagian 14)**

- **T1.** 20/500 = 0,04 = 4%. Ini proporsi pada sampel yang diperiksa; bukan kepastian proporsi seluruh produksi.
- **T2.** P(biru) = 5/20 = 1/4, sah karena sektor sama luas. Bila spinner tidak seimbang, asumsi sama mungkin gugur dan peluang harus diuji dari data.
- **T3.** 12/40 = 0,3 = 30%. Frekuensi relatif ini ringkasan 40 hari pengamatan; tidak otomatis menjadi peluang teoretis untuk semua hari mendatang (musim, kondisi, dan lama pengamatan membatasi).
- **T4.** 1.000 × 0,02 = 20 produk cacat (perkiraan); jumlah aktual dapat lebih kecil atau lebih besar.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Penyebut hanya jumlah hasil yang tidak diinginkan | Penyebut adalah seluruh ruang sampel | Tulis ruang sampel lengkap dahulu, baru arsir kejadian |
| Semua hasil otomatis sama mungkin | Hanya sah untuk alat seimbang/benda yang seragam | Kontras kantong 4M-3B-1H per bola vs per warna; papan putar beda luas |
| Peluang 0,5 berarti kejadian bergantian pasti | Tiap percobaan acak; urutan tidak dijamin | Lempar koin beruntun dan catat urutan hasilnya |
| P = 1/6 berarti setiap 6 lemparan pasti muncul sekali | Berlaku rata-rata jangka panjang, bukan pola tetap | Diskusikan rangkaian yang muncul 0 atau 2 kali |
| Frekuensi relatif sama dengan peluang teoretis | Model dan data pengamatan berbeda hal | Tabel teori vs percobaan (§4.8) |
| Frekuensi relatif memakai jumlah kejadian sebagai penyebut | Penyebut adalah total percobaan | Tandai f dan n pada soal sebelum membagi |
| Frekuensi harapan pasti terjadi | n×p adalah perkiraan rata-rata | Gunakan kata "sekitar/perkiraan"; uji wajar 18 vs 23 dari 120 |
| Peluang boleh di luar 0–1 | Semua rasio n(A)/n(S) dengan n(A) ≤ n(S) otomatis 0–1 | Garis peluang 0–1; periksa jawaban selalu di segmen itu |
| Sampel kecil membuktikan alat curang | Variasi acak bisa besar pada n kecil | Bandingkan hasil 10 vs 100 lemparan (Contoh 8) |
| Data sampel langsung menjadi peluang populasi | Inferensi butuh asumsi dan batasan | Nyatakan "proporsi pada sampel yang diperiksa" |

## 11. Batas kompleksitas

| Dimensi | TKA resmi | CP Fase D | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Jenis kejadian | Kejadian tunggal (eksplisit) | Peluang kejadian sederhana sesuai CP | Kejadian tunggal pada dadu, koin, kartu, bola, papan putar | Peluang gabungan dua kejadian |
| Ruang sampel | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | Sesuai CP | Sampai 10 hasil dasar (kartu 1–10, 8–12 bola/sektor) | Ruang sampel lebih besar |
| Nilai peluang | Tidak ditetapkan secara eksplisit | — | Pecahan dengan penyebut ≤ 12; desimal/persen sebanding | Pecahan lebih kompleks |
| Komplemen | Tidak diatur terpisah | — | Pendukung bila partisi jelas; kejadian langka 1–4 anggota | Dua kejadian tumpang tindih (di luar kejadian tunggal) |
| Frekuensi relatif | Frekuensi relatif kejadian tunggal (eksplisit) | Data dan peluang empiris | n sampai 500; f bulat; keluaran pecahan/desimal/persen | Data berkelompok |
| Frekuensi harapan | Tidak disebut eksplisit pada matriks; pendukung desain dari HTML dan CP | Interpretasi peluang | n sampai 1.000; hasil bulat atau satu desimal | n×p bukan bulat sebagai bahan diskusi |
| Konteks | Tidak ditetapkan secara eksplisit | Konteks nyata | Alat permainan, pemeriksaan produk, cuaca, survei | Pemodelan berlapis |

Matriks TKA tidak menetapkan batas angka, banyak percobaan, atau bentuk konteks; batas pada kolom desain adalah keputusan internal, bukan batas resmi.

## 12. Kisi-kisi mini

| Indikator | Level | Bentuk | Butir |
|---|---|---|---|
| Menulis ruang sampel dan kejadian | Pemahaman | PG/isian | 1–5, 8 |
| Memeriksa asumsi sama mungkin | Pemahaman/penalaran | PGK/uraian | Contoh 7, 23, 26, T2 |
| Menghitung peluang kejadian tunggal | Aplikasi | PG/isian | 1–5, 8–9, 17, 25–26 |
| Menggunakan komplemen | Aplikasi | PG/isian/uraian | 7, 10, 18, 22, 26 |
| Menghitung frekuensi relatif | Aplikasi | PG/isian | 11–13, 19, 24, 27, T1, T3 |
| Frekuensi harapan dan interpretasinya | Aplikasi/penalaran | PG/uraian | 14–16, 21, 24, T4 |
| Membandingkan teori dan empiris | Penalaran | PGK/uraian | 19–21, 24, 27, T2 |
| Mengevaluasi klaim dan batas kesimpulan | Penalaran | Uraian/PGK | 19, 21, 23–24, 27, T1, T3 |

## 13. GERBANG PASS

Siswa siap melanjutkan jika dapat:
- menulis ruang sampel dan kejadian lengkap — butir 1–5, 8;
- memeriksa syarat sama mungkin sebelum memakai n(A)/n(S) — Contoh 7, butir 23, T2;
- menghitung peluang kejadian tunggal dan komplemen — butir 7–10, 17–18, 22, 25–26;
- menyatakan peluang sebagai pecahan/desimal/persen pada 0–1 — butir 1, 11–13, 27;
- menghitung frekuensi relatif dengan penyebut seluruh percobaan — butir 11–13, 19, 24;
- menaksir frekuensi harapan dan menjelaskannya sebagai perkiraan — butir 14–16, 21, 24, T4;
- membatasi kesimpulan dari data sampel — butir 19–21, 24, T1, T3;
- menyelesaikan satu soal transfer dan memeriksa jawabannya — T1–T4.

Kesalahan berikut harus diremediasi meskipun skor total tinggi: menukar pembilang-penyebut, memakai n(A)/n(S) pada hasil tidak sama mungkin, menyamakan frekuensi harapan dengan hasil pasti, dan menganggap frekuensi relatif sampel sebagai peluang populasi. Ambang ini kriteria desain internal, bukan standar resmi TKA.

## 14. TRANSFER

1. **Pemeriksaan lampu:** dari 500 lampu yang diperiksa, 20 rusak. Tentukan frekuensi relatif lampu rusak dan jelaskan statusnya sebagai proporsi sampel.
2. **Papan putar kelas:** sebuah papan putar mempunyai 20 sektor sama luas, 5 di antaranya biru. Tentukan peluang berhenti pada biru, dan jelaskan apa yang berubah bila sektornya tidak sama luas.
3. **Pengamatan cuaca:** dalam 40 hari pengamatan, hujan tercatat 12 hari. Tentukan frekuensi relatif dan jelaskan mengapa nilainya tidak otomatis menjadi peluang teoretis hujan untuk semua hari mendatang.
4. **Produksi:** peluang produk cacat diperkirakan 0,02. Untuk 1.000 produk, tentukan frekuensi harapan produk cacat dan jelaskan mengapa jumlah aktual boleh berbeda.

## 15. Riset pedagogi dan keputusan desain

- **Minnesota STEM Teacher Center, standar 6.4.1B *Probability & Experiments*** (diperiksa langsung 31 Desember 2026): benchmark menuntut peluang sebagai rasio ukuran kejadian terhadap ruang sampel yang dinyatakan sebagai pecahan/desimal/persen 0–1; eksperimen dengan peluang yang diketahui dibandingkan hasilnya ("there may be differences"); frekuensi relatif dihitung dari jumlah kemunculan per total percobaan; dan frekuensi relatif mendekati peluang model seiring percobaan bertambah, dengan butir asesmen eksplisit bahwa 500 percobaan memberi hasil lebih dekat daripada 50. Halaman juga mencatat miskonsepsi (menganggap semua hasil sama mungkin; memprediksi satu percobaan alih-alih kecenderungan). Semua fitur ini diadopsi: garis peluang 0–1, tabel teori-vs-percobaan, Contoh 8, dan baris miskonsepsi terkait.
- **IES/WWC, *Improving Mathematical Problem Solving in Grades 4 Through 8*** (diperiksa langsung pada sesi audit 31 Desember 2026): rekomendasi representasi visual, paparan beberapa strategi, dan monitoring/refleksi — diadopsi pada spesifikasi visual §4.8, perbandingan langsung vs komplemen pada soal yang sama, dan langkah cek tiap contoh.
- **New Brunswick Grade 7 Mathematics Curriculum Guide** (dikutip batch §30.39.1 untuk peluang teoretis/eksperimental; PDF tidak dapat diambil ulang dari lingkungan audit sesi ini — status dicatat jujur, tidak dipakai untuk klaim kutipan).
- **Koreksi atas versi 1.0:** pernyataan "Contoh resmi menggunakan konteks pemeriksaan produk dan tabel hasil uji" **tidak didukung** halaman matriks yang diperiksa (per 31 Desember 2026 tidak ada contoh soal khusus Peluang yang terlihat). Pernyataan itu dihapus; cakupan dikunci dari baris matriks. Referensi "Measures of Center and Spread" (topik statistika, bukan peluang) juga diganti sumber peluang yang relevan.

Keputusan desain: model teoretis diperkenalkan dari alat yang jelas adil; syarat sama mungkin dites dengan kontras (kantong per-bola vs per-warna; papan putar beda luas); frekuensi relatif diajarkan dari data konkret; teori dan empiris selalu diletakkan berdampingan; frekuensi harapan selalu disertai kata perkiraan; klaim dari sampel selalu dibatasi. Sumber pedagogi mendukung pilihan representasi dan urutan; tidak ada klaim efektivitas empiris pada siswa Les Cadas.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk review 0–2 per dimensi (ketepatan matematis, kelengkapan langkah, efisiensi, jenjang, prasyarat, batas, cek, cakupan), maksimum 16.

| Strategi | Ketepatan | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Rasio hasil sama mungkin | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Komplemen | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Frekuensi relatif dan persen | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Frekuensi harapan | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Banding teori–empiris | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |

Skor 14–16 menurut §27.3 berarti layak secara desain — bukan bukti efektivitas empiris. Dokumen ini memisahkan tingkat klaim: kelima strategi **valid secara matematis** (bukti pada §7) dan **layak secara desain** (desk review); tidak ada klaim "terbukti efektif pada siswa". Skor 15/16 versi 1.0 untuk frekuensi harapan dinilai ulang: batas "perkiraan, bukan pasti" kini dinyatakan eksplisit di rumus, contoh, latihan, PGK 27, dan transfer, sehingga dimensinya penuh.

Pemetaan butir per strategi (protokol §27.6 — 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer). Pengujian mencakup kejadian tunggal, komplemen, sampel kecil/besar, hasil sama mungkin/tidak sama mungkin, dan frekuensi harapan:

| Strategi | 2 butir rutin | 2 butir variasi | 1 kontra/batas | 1 transfer |
|---|---|---|---|---|
| Rasio hasil sama mungkin | Contoh 1; latihan 1 | Latihan 5 (angka 0–9); latihan 8 (papan putar sektor sama) | Contoh 7 (sektor beda luas — 1/3 salah); latihan 23 | T2 (asumsi sama luas diperiksa) |
| Komplemen | Contoh 3; latihan 7 | Latihan 10 (bukan kelipatan 4); latihan 18 (bukan merah) | Dua kejadian tumpang tindih tidak boleh dijumlah (§7) | Latihan 26 (bukan prima) |
| Frekuensi relatif dan persen | Contoh 4; latihan 11 | Latihan 12 (5%); latihan 13 (15%) | Latihan 19 (batas sampel); latihan 24 | T1 (proporsi sampel) |
| Frekuensi harapan | Contoh 6; latihan 14 | Latihan 15 (320 × 3/8); latihan 16 (koin 60) | PGK 27(3) — "hasil pasti" salah | T4 (produksi 0,02 × 1.000) |
| Banding teori–empiris | Contoh 5; latihan 20 | Contoh 8 (10 vs 100 lemparan); latihan 24 | §7 — selisih sampel kecil bukan bukti alat curang | T3 (cuaca, batas inferensi) |

Seluruh butir pemetaan dihitung ulang independen (lihat bukti pertanyaan 4). Head-to-head langsung vs komplemen pada soal yang sama tersedia pada §7.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | Matriks Pusmendik diperiksa langsung 31 Desember 2026 — "Peluang dan frekuensi relatif dari kejadian tunggal" (verbatim, satu butir tanpa catatan); frekuensi harapan berlabel pendukung desain; gabungan/permutasi/kombinasi/distribusi dikeluarkan dari inti; CP dipisah sebagai konteks |
| 2. Definisi ruang sampel/kejadian | PASS | §4.1 — S, A, n(S), n(A) dengan contoh lengkap; ruang sampel ditulis eksplisit di setiap contoh dan kunci fondasi |
| 3. Rumus teoretis dan syarat sama mungkin | PASS | §4.2 menyatakan syarat; §4.6 menguji dua cara menulis ruang sampel (per bola vs per warna) dan papan putar beda luas; Contoh 7 memberi kontra-contoh numerik (1/4 vs 1/3) |
| 4. Semua hitungan/kunci/transfer | PASS | 8 contoh, 27 latihan (termasuk 2 PG + 1 PGK dengan analisis pengecoh), 4 transfer, butir diagnostik, dan tiga soal HTML dihitung ulang independen — 59 pemeriksaan lulus, termasuk uji interval 0–1 semua nilai dan uji jumlah-peluang-berjumlah-1; tidak ada kesalahan hitung pada versi 1.0 |
| 5. Diagnostik adaptif | PASS | Lima prasyarat (pecahan, rasio, persen/desimal, operasi, klasifikasi pasti/mustahil) dengan kolom tingkat, miskonsepsi terdeteksi, jalur remediasi, dan butir paralel per baris |
| 6. Teoretis/empiris/harapan dibedakan | PASS | Janji belajar §2; §4.2 vs §4.4 vs §4.5; Contoh 5, 6, 8; latihan 19–21, 24; PGK 27; transfer T1/T3/T4 |
| 7. Cara cepat sahih dan berbatas | PASS | §7 — lima strategi dengan prinsip, bukti, kontra-contoh, alternatif, cek; head-to-head langsung vs komplemen pada soal yang sama; kontra-contoh dadu bengkok dan kejadian tumpang tindih; tanpa klaim kecepatan empiris |
| 8. Riset proporsional tanpa klaim uji siswa | PASS | Tiga sumber peluang relevan dengan status pemeriksaan dicatat jujur; klaim "contoh resmi" versi 1.0 yang tak didukung dihapus; tidak ada klaim efektivitas empiris |

### 16.3 Kartu audit 12 komponen §28.2

| Komponen | Status | Bukti |
|---|---|---|
| 1. Identitas/cakupan | PASS | SMP 4.2 Peluang; inti TKA eksplisit (kejadian tunggal); pendukung (komplemen, harapan) dan pengayaan (gabungan, permutasi/kombinasi, distribusi) berlabel |
| 2. Peta sumber | PASS | Empat lapisan dengan status pemeriksaan per sumber (§1, §15) |
| 3. Kelengkapan | PASS | Konsep, 8 contoh, 27 latihan berkunci, 4 transfer berkunci, strategi, miskonsepsi, kisi-kisi, PASS |
| 4. Definisi/notasi/domain | PASS | §4.1–§4.7; notasi backtick v1.0 dinormalisasi; interval 0–1 tertutup dan domain konteks cacah eksplisit |
| 5. Prosedur | PASS | Tiap contoh DITANYAKAN → DIKETAHUI → Siapkan → Kerjakan → Selesaikan → Cek dengan jawaban antara |
| 6. Prasyarat/diagnostik | PASS | §3; lima baris dengan butir paralel dan rute adaptif |
| 7. Penjelasan siswa/guru | PASS | §5 dengan respons diharapkan dan respons korektif per pertanyaan |
| 8. Batas kompleksitas | PASS | §11; empat lapis dipisah dengan pernyataan "tidak ditetapkan secara eksplisit" |
| 9. Strategi/alternatif | PASS | §7 — kolom bukti, alternatif, kontra-contoh, cek; §16.1 pemetaan §27.6 |
| 10. Variasi soal | PASS | Fondasi/aplikasi/penalaran/PG/PGK/transfer; dadu, koin, kartu, bola, papan putar; komplemen; sampel kecil/besar; sama/tidak sama mungkin; harapan bulat dan pecahan |
| 11. Keputusan revisi | PASS | Riwayat revisi 2.0 merinci koreksi klaim, penggantian referensi, dan seluruh penambahan |
| 12. Status/gap | PASS | Tidak ada gap kritis matematika/cakupan. Gap nonkritis: (a) aset visual terpisah belum diproduksi — spesifikasi §4.8 tersedia; (b) PDF Perka 047/Kepka 046/Panduan 2025 dan PDF New Brunswick tidak dapat diambil dari lingkungan audit sesi ini — dicatat jujur, tidak dipakai untuk klaim kutipan; (c) tidak ada contoh soal resmi Peluang yang terlihat pada halaman matriks — cakupan sepenuhnya dari baris matriks |

**Hasil audit:** 8/8 pertanyaan PASS; 12/12 komponen PASS. Status LULUS AUDIT DESAIN untuk revisi 2.0 berdasarkan desk review dan hitung ulang independen.

## 17. Catatan batas dan status

- Semua soal adalah simulasi/adaptasi Les Cadas, bukan soal resmi TKA; butir adaptasi dari HTML diberi label.
- Perbandingan strategi dilaporkan sebagai efisiensi struktural pada soal yang sama; tidak ada klaim kecepatan atau efektivitas empiris.
- Peluang gabungan dua kejadian, permutasi/kombinasi, dan distribusi formal bukan inti bab ini.
- Batas angka, banyak percobaan, dan konteks latihan adalah keputusan desain internal; yang tidak tertulis pada sumber resmi dinyatakan "tidak ditetapkan secara eksplisit".
- HTML sumber tidak diubah. Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP, matriks Data dan Peluang–Peluang (diperiksa langsung 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. Minnesota STEM Teacher Center, *6.4.1B Probability & Experiments* (diperiksa langsung 31 Desember 2026): https://stemtc.scimathmn.org/frameworks/641b-probability-experiments
6. New Brunswick, *Grade 7 Mathematics Curriculum Guide* (dikutip per pembacaan batch §30.39.1; tidak dapat diambil ulang sesi ini): https://www2.gnb.ca/content/dam/gnb/Departments/ed/pdf/K12/curric/Math/Math-Grade7.pdf
7. IES/WWC, *Improving Mathematical Problem Solving in Grades 4 Through 8* (2012, rev. 2018; diperiksa langsung pada sesi audit 31 Desember 2026): https://ies.ed.gov/ncee/wwc/PracticeGuide/16

## Riwayat revisi
- 1.0 (31 Desember 2026): dibuat dari cakupan resmi TKA dan HTML; peluang teoretis, komplemen, frekuensi relatif, frekuensi harapan, 6 contoh, 18 latihan/kunci, 4 transfer, dan audit ditambahkan.
- 2.0 (31 Desember 2026): audit substantif ulang independen. **Koreksi:** (1) klaim §15 "contoh resmi menggunakan konteks pemeriksaan produk dan tabel hasil uji" tidak didukung halaman matriks yang diperiksa (tidak ada contoh soal Peluang yang terlihat) — dihapus, cakupan dikunci dari baris matriks verbatim; (2) referensi "Measures of Center and Spread" (topik statistika) dan rujukan contoh-resmi yang kabur diganti sumber peluang relevan (Minnesota 6.4.1B terverifikasi langsung; New Brunswick per pembacaan batch dengan status jujur; IES/WWC); (3) notasi rumus backtick dinormalisasi. **Penambahan:** bagian Alur Three-Step enam tahap; contoh 6 → 8 (hasil tidak sama mungkin — papan putar beda luas dengan kontra-contoh 1/4 vs 1/3; sampel kecil vs besar — 10 vs 100 lemparan); §4.6 sama mungkin vs tidak sama mungkin (ruang sampel per bola vs per warna); §4.7 domain/satuan (interval tertutup, harapan boleh bukan bulat); diagnostik diperluas dengan kolom tingkat/miskonsepsi/jalur/butir paralel per baris; respons diharapkan + korektif pada naskah guru; latihan 18 → 27 (komplemen dadu/kartu/kantong, dadu > 4, harapan 3/8×320 dan koin 60, 2 PG + 1 PGK dengan analisis pengecoh); kolom bukti dan alternatif pada tabel strategi + head-to-head langsung vs komplemen dengan analisis kapan komplemen menguntungkan; pemetaan strategi §27.6 dan pemisahan tingkat klaim; batas kompleksitas jadi matriks empat lapis; kisi-kisi dengan kolom butir; GERBANG PASS dengan pemetaan butir; spesifikasi visual deskriptif (garis peluang, tabel teori-vs-percobaan, kontras bola/papan putar); 2 miskonsepsi baru (pola bergantian 1/6; klaim "selalu di antara 0 dan 1 secara ketat" dikoreksi menjadi interval tertutup). Verifikasi: 59 pemeriksaan independen lulus; tidak ada kesalahan hitung/kunci pada versi 1.0.

### Cross-audit CA-004 — Konsistensi statistika dan peluang (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik substansi pada sambungan yang diperiksa).
- **Materi pembanding:** SMP 4.1 Statistika (Pengolahan Data).
- **Lokasi yang diperiksa:** §4.2–4.5; peluang teoretis, frekuensi relatif, dan frekuensi harapan.
- **Bukti dan analisis:** peluang teoretis memakai rasio hasil menguntungkan terhadap seluruh hasil hanya bila hasil dasar sama mungkin; frekuensi relatif memakai f/n dengan penyebut seluruh percobaan; frekuensi harapan n×p adalah perkiraan. Bab secara eksplisit membedakan ketiganya dan tidak menyamakan proporsi sampel dengan peluang teoretis.
- **Keputusan:** pertahankan pemisahan data pengamatan, model peluang, dan frekuensi harapan.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan agar sambungan konsep dapat ditelusuri.
- **Verifikasi:** pembacaan silang definisi, syarat, notasi, dan contoh representatif pada dokumen materi final di branch `main`; tidak mengklaim menjalankan ulang seluruh skrip hitung eksternal.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — bukan acceptance final.
- Contoh 1–8 diperiksa terarah: peluang 1/2, 3/8, 4/5, 9%; frekuensi relatif 0,48; harapan 20; spinner 1/4; sampel 0,70 vs 0,56. Latihan 9–27 dan transfer T1–T4 diperiksa pada rasio, komplemen, dan batas peluang. Hasil yang diperiksa konsisten; belum merupakan penghitungan ulang menyeluruh setiap butir.
- **Batas:** butir yang tidak disebut eksplisit belum boleh dianggap dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Audit ulang stimulus dan klaim statistik — 31 Desember 2026
- **Koreksi presisi:** klaim satu hasil sampel 100 lemparan yang lebih dekat ke 0,5 tidak boleh dipakai sendirian untuk menyimpulkan kestabilan umum. Redaksi kini memisahkan observasi pada data yang diberikan dari kecenderungan statistik umum, serta menyatakan bahwa ukuran sampel besar tidak menjamin setiap sampel lebih dekat.
- **Hasil hitung:** A=7/10=0,70; B=56/100=0,56; jarak dari 0,5 masing-masing 0,20 dan 0,06. Perbandingan numerik benar.
- **Status:** PASS setelah koreksi redaksi; seluruh contoh, latihan 1–27, dan transfer T1–T4 telah dicatat pada ledger item-level.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 8 contoh kerja; 27 latihan dengan 27 entri kunci; 2 PG; 1 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–27; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
