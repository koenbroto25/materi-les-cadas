# SMP 4.2 — Peluang

> **Status: LULUS AUDIT DESAIN — revisi 1.0, 31 Desember 2026.** Materi simulasi Les Cadas, bukan soal resmi TKA. Desk audit matematis, bukan pilot siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA SMP — Peluang:** peluang dan frekuensi relatif dari kejadian tunggal. Siswa perlu memahami, menerapkan, dan bernalar dari situasi, ruang sampel, dan data percobaan.

| Lapisan | Isi |
|---|---|
| TKA eksplisit | Peluang teoretis dan frekuensi relatif/empiris kejadian tunggal |
| Desain internal | Ruang sampel sederhana, kejadian komplemen, frekuensi harapan sebagai interpretasi lanjutan |
| Pendukung | Persentase, pecahan, rasio, perkalian |
| Pengayaan | Peluang gabungan dua kejadian, aturan perkalian formal, permutasi/kombinasi, distribusi peluang |

HTML asli 4.2 sudah memuat ruang sampel dadu, peluang mengambil bola, dan frekuensi harapan, tetapi belum mengajarkan frekuensi relatif dari hasil percobaan. Unit ini menambahkan perbedaan peluang teoretis dan empiris, serta menegaskan bahwa frekuensi harapan adalah perkiraan, bukan kepastian. HTML tidak diubah.

## 2. Tujuan belajar

Siswa dapat menentukan ruang sampel sederhana; menghitung peluang kejadian tunggal pada hasil yang sama mungkin; menafsirkan nilai peluang antara 0 dan 1; menghitung frekuensi relatif dari eksperimen; membandingkan hasil eksperimen dengan peluang teoretis; dan menaksir frekuensi harapan tanpa menganggapnya hasil pasti.

## 3. Prasyarat dan diagnostik adaptif

| Prasyarat | Diagnostik | Bukti siap | Bantuan |
|---|---|---|---|
| Pecahan | Sederhanakan 6/12 | 1/2 | Model bagian |
| Rasio | 3 dari 10 ditulis sebagai pecahan | 3/10 | Diagram 10 kotak |
| Persen/desimal | 0,25 = ?% | 25% | Kisi 100 |
| Operasi | 1/4×80 | 20 | Pengelompokan |
| Klasifikasi | Kejadian pasti atau mustahil? | 1 atau 0 | Garis peluang |

**SIAP:** lanjut. **HAMPIR SIAP:** micro-lesson pecahan/persen dan satu soal paralel. **PERLU PEMATANGAN:** remediasi hanya pada prasyarat yang gagal, kemudian retest: sederhanakan 8/20; tulis 7 dari 12; ubah 0,4 menjadi persen; hitung 1/5×100; klasifikasikan mengambil angka 9 dari dadu enam sisi.

## 4. Konsep peluang

### 4.1 Ruang sampel dan kejadian
Ruang sampel S adalah himpunan seluruh hasil yang mungkin. Kejadian A adalah kumpulan hasil yang memenuhi syarat. Banyak anggota ditulis n(S) dan n(A).

Contoh dadu bersisi enam yang adil:
S={1,2,3,4,5,6}; kejadian genap A={2,4,6}; n(S)=6 dan n(A)=3.

### 4.2 Peluang teoretis
Jika seluruh hasil dasar sama mungkin:
`P(A)=n(A)/n(S)`.
Nilai peluang berada antara 0 dan 1:
- 0: mustahil;
- 1: pasti;
- makin dekat 1: makin mungkin, tetapi tidak berarti pasti terjadi pada satu percobaan.

**Syarat penting:** rumus banyak hasil yang menguntungkan dibagi banyak seluruh hasil hanya langsung berlaku bila hasil dasar sama mungkin. Jangan menganggap semua hasil sama mungkin untuk alat yang tidak seimbang atau situasi dengan peluang berbeda.

### 4.3 Kejadian komplemen
Komplemen A berarti A tidak terjadi. Untuk satu percobaan:
`P(bukan A)=1−P(A)`.
Cara komplemen sering lebih cepat jika kejadian “bukan A” lebih mudah dihitung, atau sebaliknya. Periksa bahwa A dan bukan A mencakup seluruh kemungkinan dan tidak tumpang tindih.

### 4.4 Frekuensi relatif (peluang empiris)
Dari n percobaan, jika kejadian A muncul f kali:
`frekuensi relatif A = f/n`.
Nilai ini merangkum hasil yang benar-benar diamati. Ia dapat berbeda dari peluang teoretis, terutama pada percobaan sedikit. Saat jumlah percobaan bertambah, frekuensi relatif sering menjadi lebih stabil di sekitar peluang teoretis pada percobaan acak yang dilakukan dengan kondisi tetap; hasil tidak harus tepat sama.

### 4.5 Frekuensi harapan
Jika peluang kejadian diperkirakan p dan percobaan dilakukan n kali:
`frekuensi harapan = n×p`.
Ini nilai rata-rata jangka panjang/perkiraan, bukan janji bahwa jumlah kejadian pada satu rangkaian percobaan pasti sama dengan hasil hitung.

## 5. Naskah guru dan pertanyaan pemandu

Mulai dengan koin atau dadu, tetapi bedakan dua pertanyaan: “apa peluang menurut model?” dan “berapa kali kejadian benar-benar muncul dalam percobaan?” Catat hasil beberapa kelompok di tabel. Jangan menyimpulkan peluang teoretis hanya dari satu percobaan.

Pertanyaan:
- Apa seluruh hasil yang mungkin?
- Apakah hasil dasar sama mungkin?
- Hasil mana memenuhi kejadian yang ditanyakan?
- Berapa kali kejadian muncul dalam percobaan?
- Apakah frekuensi relatif sama dengan peluang teoretis? Jika berbeda, apakah jumlah percobaan cukup besar untuk menilai kestabilan?
- Apakah frekuensi harapan adalah hasil pasti?

## 6. Contoh kerja

### Contoh 1 — Dadu genap
Dadu adil dilempar sekali. S={1,2,3,4,5,6}; A={2,4,6}. P(A)=3/6=**1/2**.

### Contoh 2 — Mengambil bola
Kantong berisi 4 bola merah, 3 biru, dan 1 hijau. Peluang mengambil biru =3/(4+3+1)=**3/8**.

### Contoh 3 — Komplemen
Dari 10 kartu bernomor 1 sampai 10, peluang mengambil kartu bukan kelipatan 5. Kelipatan 5 adalah {5,10}, sehingga P(bukan kelipatan 5)=1−2/10=**8/10=4/5**.

### Contoh 4 — Frekuensi relatif
Dalam 200 lampu yang diperiksa, 18 rusak. Frekuensi relatif rusak =18/200=**0,09 atau 9%**. Ini proporsi pada sampel pemeriksaan, bukan kepastian proporsi seluruh produksi.

### Contoh 5 — Membandingkan teori dan eksperimen
Koin adil memiliki peluang teoretis sisi angka 1/2=0,5. Dalam 100 lemparan, angka muncul 48 kali; frekuensi relatif=48/100=**0,48**. Selisih kecil ini wajar pada percobaan acak; 100 lemparan tidak wajib menghasilkan tepat 50 angka.

### Contoh 6 — Frekuensi harapan
Peluang sebuah dadu adil menunjukkan angka 6 adalah 1/6. Dalam 120 lemparan, frekuensi harapan angka 6 =120×1/6=**20 kali**. Ini perkiraan, bukan hasil yang dijamin.

## 7. Three-Step Solutive Learning

1. **DITANYAKAN:** peluang teoretis, frekuensi relatif, atau frekuensi harapan?
2. **DIKETAHUI:** ruang sampel/hasil sama mungkin, banyak kejadian, jumlah percobaan, dan data pengamatan.
3. **TIGA LANGKAH DASAR:** tentukan model/ruang sampel → hitung rasio yang tepat → nyatakan sebagai pecahan/desimal/persen dan tafsirkan.

**Gerbang PASS:** siswa dapat membedakan model teoretis dari data eksperimen, menghitung n(A)/n(S) hanya pada hasil sama mungkin, menghitung f/n, dan menjelaskan bahwa frekuensi harapan bukan hasil pasti.

## 8. Strategi cepat yang sahih setelah PASS

| Strategi | Prinsip dan kondisi | Batas | Cek/alternatif |
|---|---|---|---|
| Sederhanakan rasio | P(A)=hasil menguntungkan/seluruh hasil sama mungkin; sederhanakan pecahan | Tidak sah bila hasil dasar tidak sama mungkin | Periksa total hasil dan asumsi adil |
| Komplemen | P(bukan A)=1−P(A) | A dan komplemennya harus saling melengkapi | Jumlah peluang keduanya =1 |
| Persen dari frekuensi relatif | f/n lalu ×100% | Pembilang harus kejadian yang diamati; penyebut seluruh percobaan | Persen berada 0–100% |
| Frekuensi harapan | n×p | Nilai harapan, bukan hasil pasti; p harus sesuai model | Bandingkan hasil aktual dan perkiraan |
| Bandingkan teori–empiris | Bandingkan p teoretis dan f/n | Selisih pada sampel kecil bukan bukti alat bias | Tambah percobaan dengan kondisi tetap |

**Mengapa cara cepat sahih:** komplemen berasal dari partisi ruang sampel, (P(A)+P(A^c)=1). Frekuensi relatif adalah proporsi pengamatan f dari total n. Perkalian n×p menyatakan banyak kejadian rata-rata yang diharapkan pada n percobaan identik, bukan jumlah yang harus terjadi.

## 9. Latihan bertingkat

### A. Fondasi
1. Dadu adil dilempar sekali. Tentukan peluang muncul bilangan ganjil.
2. Kartu bernomor 1 sampai 10 diambil acak. Tentukan peluang mendapat kelipatan 3.
3. Kantong berisi 5 merah, 2 biru, 3 kuning. Tentukan peluang mengambil kuning.
4. Koin adil dilempar sekali. Tentukan peluang muncul gambar.
5. Satu angka dipilih dari 0 sampai 9 dengan peluang sama. Tentukan peluang angka kurang dari 3.
6. Berapa peluang kejadian mustahil?

### B. Aplikasi
7. Kotak berisi 3 bola merah dan 5 biru. Tentukan peluang mengambil merah.
8. Spinner mempunyai 8 sektor sama luas, 3 hijau. Tentukan peluang berhenti pada hijau.
9. Dalam 80 percobaan, kejadian A muncul 24 kali. Tentukan frekuensi relatif.
10. Dari 140 produk, 7 rusak. Tentukan frekuensi relatif produk rusak.
11. Dalam 240 lemparan dadu, angka 6 muncul 36 kali. Tentukan frekuensi relatif.
12. Jika peluang keberhasilan 0,2, tentukan frekuensi harapan dalam 150 percobaan.

### C. Penalaran
13. Dari 50 percobaan, kejadian muncul 14 kali. Tafsirkan frekuensi relatifnya dan jelaskan batas kesimpulan.
14. Peluang teoretis suatu kejadian 2/5. Dalam 100 percobaan, kejadian muncul 45 kali. Bandingkan keduanya.
15. Peluang A=3/10. Dalam 200 percobaan, berapa frekuensi harapan A? Apakah hasil aktual harus tepat sama?
16. Jika P(A)=0,7, tentukan P(bukan A) dan jelaskan alasan.
17. Sebuah kantong memiliki 4 bola merah dan 6 biru. Siswa menyatakan peluang merah 4/6. Jelaskan kesalahan dan perbaiki.
18. Dalam 50 percobaan, kejadian A muncul 31 kali. Perkirakan frekuensi relatif dan jumlah kemunculan dalam 200 percobaan dengan proporsi serupa. Mengapa hasil 200 percobaan tidak dijamin tepat?

## 10. Kunci dan pembahasan

1. {1,3,5}: 3/6=1/2.
2. {3,6,9}: 3/10.
3. 3/10.
4. 1/2.
5. {0,1,2}: 3/10.
6. 0.
7. 3/(3+5)=3/8.
8. 3/8.
9. 24/80=0,3=30%.
10. 7/140=0,05=5%.
11. 36/240=0,15=15%.
12. 150×0,2=30 kali.
13. 14/50=0,28=28%; ini proporsi sampel, bukan jaminan proporsi populasi tepat 28%.
14. Teoretis 0,4; empiris 0,45; selisih 0,05 atau 5 poin persentase. Keduanya dapat berbeda karena variasi acak.
15. 200×0,3=60 kali; frekuensi aktual tidak harus tepat 60.
16. 1−0,7=0,3 karena A dan bukan A mencakup seluruh kemungkinan.
17. Penyebut harus seluruh bola, bukan hanya biru; P(merah)=4/(4+6)=4/10=2/5.
18. 31/50=0,62=62%; dengan proporsi serupa, perkiraan untuk 200 adalah 0,62×200=124. Ini perkiraan, bukan kepastian.

## 11. Miskonsepsi dan remediasi

| Miskonsepsi | Remediasi |
|---|---|
| Penyebut hanya jumlah hasil yang tidak diinginkan | Tulis seluruh ruang sampel dahulu |
| Semua hasil otomatis sama mungkin | Periksa apakah alat/model adil |
| Peluang 0,5 berarti kejadian bergantian pasti | Tekankan bahwa setiap percobaan acak tidak menjamin urutan |
| Frekuensi relatif sama dengan peluang teoretis | Pisahkan model dan hasil pengamatan |
| Frekuensi relatif memakai jumlah kejadian sebagai penyebut | Penyebut adalah total percobaan |
| Frekuensi harapan pasti terjadi | Gunakan kata “rata-rata/perkiraan” |
| Peluang boleh di luar 0–1 | Tempatkan pada garis peluang 0 sampai 1 |
| Sampel kecil membuktikan alat curang | Perlu data lebih banyak dan pemeriksaan prosedur |

## 12. Batas kompleksitas

- **TKA eksplisit:** peluang dan frekuensi relatif dari kejadian tunggal.
- **Desain internal/pendukung:** ruang sampel sederhana, komplemen, konversi pecahan-desimal-persen, frekuensi harapan untuk menafsirkan model.
- **Pengayaan:** peluang gabungan dua kejadian, kejadian saling bebas/tidak bebas, aturan perkalian formal, permutasi/kombinasi, distribusi peluang.

## 13. Kisi-kisi mini

| Indikator | Level | Bentuk |
|---|---|---|
| Mengenali ruang sampel/kejadian | Pemahaman | PG |
| Menghitung peluang kejadian tunggal | Aplikasi | PG |
| Menghitung frekuensi relatif | Aplikasi | PG/isian |
| Membandingkan teori dan hasil percobaan | Penalaran | PGK |
| Mengevaluasi klaim frekuensi harapan | Penalaran | Uraian/PGK |

## 14. Transfer dan panduan jawaban

1. **Pemeriksaan lampu:** 20 dari 500 lampu rusak. Frekuensi relatif=20/500=0,04=4%. Ini proporsi pada sampel yang diperiksa.
2. **Spinner kelas:** 5 dari 20 sektor sama luas berwarna biru. Peluang biru=5/20=1/4. Jika spinner tidak seimbang, asumsi sama mungkin perlu diuji.
3. **Survei cuaca simulasi:** dalam 40 hari pengamatan, hujan tercatat 12 hari. Frekuensi relatif=12/40=0,3=30%; tidak otomatis menjadi peluang teoretis untuk semua hari mendatang.
4. **Produksi:** peluang cacat diperkirakan 0,02. Untuk 1.000 produk, frekuensi harapan cacat=20; jumlah aktual dapat lebih kecil atau lebih besar.

## 15. Riset pedagogi dan keputusan desain

Kerangka TKA secara eksplisit memasukkan peluang dan frekuensi relatif kejadian tunggal. Contoh resmi menggunakan konteks pemeriksaan produk dan tabel hasil uji. Oleh karena itu materi menghubungkan model teoretis sederhana dengan data percobaan nyata/simulasi, menekankan pembilang dan penyebut, dan melatih interpretasi hasil. Frekuensi relatif tidak disamakan dengan peluang teoretis; frekuensi harapan dinyatakan sebagai nilai perkiraan. Ini keputusan desain, bukan klaim uji siswa Les Cadas.

## 16. Audit desain

### Strategi (desk review)
Skor 0–2 per dimensi: ketepatan, langkah, efisiensi, jenjang, prasyarat, batas, cek, cakupan (maksimum 16).

| Strategi | Skor | Status |
|---|---:|---|
| Rasio hasil sama mungkin | 16/16 | Layak dengan syarat kesamaan peluang |
| Komplemen | 16/16 | Layak desain |
| Frekuensi relatif f/n | 16/16 | Layak desain |
| Frekuensi harapan n×p | 15/16 | Layak sebagai perkiraan, bukan kepastian |
| Banding teori–empiris | 16/16 | Layak desain |

### Delapan pertanyaan audit
| Pertanyaan | Status | Bukti |
|---|---|---|
| Cakupan TKA/CP tepat | PASS | Peluang/frekuensi relatif kejadian tunggal |
| Definisi/ruang sampel | PASS | Syarat hasil sama mungkin |
| Rumus/interpretasi | PASS | Teoretis, empiris, harapan dibedakan |
| Semua hitungan/kunci | PASS | 6 contoh, 18 latihan, 4 transfer |
| Prasyarat adaptif | PASS | Pecahan, rasio, persen |
| Batas kompleksitas | PASS | Kejadian tunggal dipisah dari gabungan |
| Strategi cepat sahih | PASS | Bukti, kondisi, batas, cek |
| Riset proporsional | PASS | Kerangka resmi dan konteks empiris |

### Kartu audit 12 komponen
| Komponen | Status |
|---|---|
| Identitas/cakupan | PASS |
| Peta sumber | PASS |
| Kelengkapan | PASS |
| Definisi/notasi | PASS |
| Prosedur | PASS |
| Prasyarat/diagnostik | PASS |
| Naskah guru | PASS |
| Batas kompleksitas | PASS |
| Strategi/alternatif | PASS |
| Variasi soal | PASS |
| Keputusan revisi | PASS |
| Status/gap | PASS |

## 17. Referensi
1. Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. Perka BSKAP Nomor 047/H/AN/2025, Kerangka Asesmen TKA SD/MI dan SMP/MTs.
3. Pennsylvania Department of Education, Measures of Center and Spread (untuk pembanding metode interpretasi data): https://www.pdesas.org/ContentWeb/Content/Content/6142/Lesson
4. Sumber resmi TKA Pusmendik, contoh butir peluang/frekuensi relatif pada konteks pemeriksaan produk.

## Riwayat revisi
1.0 — 31 Desember 2026: materi peluang diperluas dari ruang sampel dan peluang teoretis menjadi peluang/frekuensi relatif kejadian tunggal; frekuensi harapan diberi batas interpretasi; contoh, latihan, transfer, dan audit ditambahkan.
