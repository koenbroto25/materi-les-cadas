# SMP 3.5 — Transformasi Geometri

> **Status: LULUS AUDIT DESAIN — revisi 1.0, 31 Desember 2026.** Materi simulasi Les Cadas, bukan soal resmi TKA. Desk audit, bukan pilot siswa.

## 1. Batas kompetensi dan peta sumber
**Inti eksplisit TKA SMP:** transformasi tunggal refleksi, translasi, rotasi, dan dilatasi terhadap titik, garis, dan bangun datar pada bidang. Materi harus meminta siswa mengenali, melakukan, dan menalar satu transformasi; komposisi beberapa transformasi bukan target inti.

| Lapisan | Isi |
|---|---|
| TKA eksplisit | Refleksi, translasi, rotasi, dilatasi tunggal pada titik/garis/bangun datar |
| CP Fase D | Representasi koordinat, sifat dan perubahan bentuk/posisi |
| Desain internal | Aturan koordinat pusat O, pusat rotasi/dilatasi yang dinyatakan |
| Pengayaan | Komposisi transformasi, matriks, transformasi non-Euclid |

HTML lama menyebut rumus translasi/refleksi, tetapi rotasi tidak diberi aturan dan dilatasi negatif tidak dijelaskan. Materi ini menambahkan pusat, arah/sudut rotasi, serta aturan yang konsisten. HTML tidak diubah.

## 2. Tujuan belajar
Siswa dapat membedakan empat transformasi; menentukan bayangan titik; menerapkan transformasi pada semua titik bangun; dan menjelaskan sifat yang tetap atau berubah.

## 3. Prasyarat dan diagnostik adaptif

| Prasyarat | Diagnostik | Bukti siap | Bantuan |
|---|---|---|---|
| Koordinat | Titik (−2,3): x dan y? | −2 dan 3 | Grid |
| Bilangan negatif | −4+7 | 3 | Garis bilangan |
| Urutan pasangan | (x,y) | x dulu, y kedua | Kartu koordinat |
| Kuadrat/rasio | 2×(3,−1) | (6,−2) | Tabel |
| Sudut | Seperempat putaran | 90° | Busur/putar kertas |

SIAP: lanjut. HAMPIR SIAP: micro-lesson koordinat dan soal paralel. PERLU PEMATANGAN: remediasi selektif, kemudian retest: plot (1,2), hitung −3+5, tentukan pasangan (4,−2), kalikan koordinat oleh 3, identifikasi arah 90° berlawanan jarum jam.

## 4. Empat transformasi

### 4.1 Translasi (geser)
Semua titik bergeser dengan vektor yang sama. Aturan:
`(x,y) → (x+a,y+b)`.
Jarak dan sudut dipertahankan; orientasi tidak dibalik.

### 4.2 Refleksi (cermin)
Titik dicerminkan terhadap garis tertentu. Aturan penting:
- sumbu-X: (x,y)→(x,−y);
- sumbu-Y: (x,y)→(−x,y);
- garis y=x: (x,y)→(y,x).
Jarak titik ke garis cermin dan jarak pasangan titik-bayangan sama. Titik pada garis cermin tetap.

### 4.3 Rotasi (putar)
Rotasi selalu perlu menyebut **pusat, besar sudut, dan arah**. Untuk pusat O(0,0):
- 90° berlawanan arah jarum jam: (x,y)→(−y,x);
- 90° searah jarum jam: (x,y)→(y,−x);
- 180°: (x,y)→(−x,−y).
Jarak dari pusat tetap. Jangan menggunakan aturan pusat O jika pusat berbeda.

### 4.4 Dilatasi (ubah skala)
Untuk pusat O dan faktor k: (x,y)→(kx,ky). Panjang berubah dengan faktor |k|; sudut tetap. Jika k negatif, bayangan berada pada arah berlawanan melalui pusat. Jika pusat C(a,b), bentuk umum: (x',y')=(a+k(x−a), b+k(y−b)).

## 5. Naskah guru dan pertanyaan pemandu
Mulai dengan menggeser, membalik, memutar kertas, dan memperbesar gambar pada grid. Hubungkan gerakan fisik ke pasangan titik asal–bayangan. Setiap titik sudut harus ditransformasikan dengan aturan yang sama.

Pertanyaan:
- Apakah bentuk hanya berpindah, dicerminkan, diputar, atau berubah skala?
- Apa pusat/garis acuan, sudut, arah, dan faktor skala?
- Bagaimana koordinat berubah?
- Sifat apa yang tetap: panjang, sudut, orientasi, atau jarak ke pusat?
- Apakah semua titik bangun sudah dipetakan?

## 6. Contoh kerja

### Contoh 1 — Translasi titik
A(3,−2) ditranslasi T(−4,5). A'=(3−4,−2+5)=**(−1,3)**.

### Contoh 2 — Refleksi sumbu-Y
B(−3,4) dicerminkan terhadap sumbu-Y. x berubah tanda, y tetap: B'=**(3,4)**.

### Contoh 3 — Refleksi garis y=x
C(2,−5) dicerminkan terhadap y=x. Koordinat bertukar: C'=**(−5,2)**.

### Contoh 4 — Rotasi 90° berlawanan jarum jam
D(4,1) diputar 90° berlawanan arah jarum jam terhadap O. (x,y)→(−y,x), sehingga D'=**(−1,4)**. Jarak dari O tetap: √17.

### Contoh 5 — Rotasi 180°
E(−2,3) diputar 180° terhadap O. E'=(2,−3).

### Contoh 6 — Dilatasi
F(−2,3) didilatasi berpusat O dengan k=1/2. F'=**(−1,3/2)**. Jarak dari O menjadi setengah.

## 7. Tiga langkah dasar
1. **KENALI:** identifikasi jenis transformasi dan parameter.
2. **PETAKAN:** gunakan aturan pada setiap titik/koordinat.
3. **PERIKSA:** cocokkan sifat yang harus tetap dan periksa semua titik.

## 8. Strategi cepat setelah PASS

| Transformasi | Cara cepat | Batas | Cek |
|---|---|---|---|
| Translasi | Tambahkan vektor ke x dan y | Vektor sama untuk semua titik | Selisih koordinat sama |
| Refleksi sumbu | Ubah tanda koordinat yang tepat | Jangan tertukar sumbu-X/Y | Titik dan bayangan berjarak sama dari cermin |
| Rotasi 90° | Tukar x,y lalu atur tanda sesuai arah | Berlaku untuk pusat O | Jarak dari pusat tetap |
| Dilatasi pusat O | Kalikan kedua koordinat dengan k | Pusat harus O | Rasio jarak ke pusat = |k| |

Catatan: aturan cepat bukan hafalan tanpa gambar. Untuk pusat selain O, gunakan jarak relatif terhadap pusat.

## 9. Latihan bertingkat

### A. Fondasi
1. A(2,3) ditranslasi T(4,−1). Tentukan A'.
2. B(−5,2) direfleksikan terhadap sumbu-X.
3. C(3,−4) direfleksikan terhadap sumbu-Y.
4. D(2,7) direfleksikan terhadap y=x.
5. E(1,3) diputar 180° terhadap O.
6. F(4,−2) didilatasi berpusat O dengan k=2.

### B. Aplikasi
7. Segitiga A(1,1), B(3,1), C(2,4) ditranslasi T(−2,3). Tentukan ketiga bayangan.
8. Titik P(−3,5) diputar 90° berlawanan jarum jam terhadap O.
9. Titik Q(2,−6) diputar 90° searah jarum jam terhadap O.
10. Titik R(−4,2) didilatasi terhadap O dengan k=−1/2.
11. Garis melalui A(1,2) dan B(4,2) direfleksikan terhadap sumbu-X. Tentukan A' dan B'.
12. Titik S(5,−1) direfleksikan terhadap garis y=x, lalu tulis koordinat bayangannya.

### C. Penalaran
13. Siswa menyatakan translasi T(2,−3) mengubah panjang sisi. Evaluasi.
14. Titik (3,−2) dicerminkan terhadap sumbu-X dan sumbu-Y. Bandingkan kedua bayangan.
15. Sebuah titik (2,1) diputar 90° terhadap O dan hasilnya (1,−2). Apakah benar untuk arah berlawanan jarum jam? Jelaskan.
16. Segitiga dengan titik (1,0), (3,0), (1,2) didilatasi k=3 berpusat O. Tentukan luas awal dan luas bayangan.
17. Suatu bayangan memiliki koordinat A'(−4,6) dari A(−2,3), pusat O. Tentukan faktor dilatasi dan jelaskan.
18. Dua titik pada sebuah bangun ditranslasi dengan vektor berbeda. Apakah hasilnya translasi tunggal bangun? Jelaskan.

## 10. Kunci dan pembahasan
1. (6,2).
2. (−5,−2).
3. (−3,−4).
4. (7,2).
5. (−1,−3).
6. (8,−4).
7. A'(−1,4), B'(1,4), C'(0,7).
8. (−5,−3).
9. (−6,−2).
10. (2,−1).
11. A'(1,−2), B'(4,−2).
12. (−1,5).
13. Salah. Translasi mempertahankan panjang dan sudut; semua titik mendapat vektor sama.
14. Refleksi X: (3,2); refleksi Y: (−3,−2). Koordinat yang berubah tanda berbeda.
15. Tidak. 90° berlawanan jarum jam memberi (−y,x)=(−1,2); (1,−2) adalah hasil searah jarum jam.
16. Luas awal = 1/2×2×2=2 satuan². Faktor luas 3²=9, sehingga luas bayangan 18 satuan².
17. k=2 karena kedua koordinat dikali 2.
18. Tidak. Translasi tunggal harus menggeser setiap titik dengan vektor yang sama; jika berbeda, bentuk dapat berubah.

## 11. Miskonsepsi dan remediasi
| Miskonsepsi | Remediasi |
|---|---|
| Translasi berarti memutar | Bandingkan vektor perpindahan tiap titik |
| Refleksi X dan Y tertukar | Tandai sumbu cermin dan koordinat yang berubah |
| Rotasi tanpa pusat/arah | Wajib tulis pusat, sudut, arah |
| Rotasi 90° selalu (y,−x) | Gunakan panah arah dan uji titik (1,0) |
| Dilatasi mengubah sudut | Ukur sudut sebelum/sesudah |
| k negatif berarti panjang negatif | Panjang memakai |k|; tanda menentukan arah |
| Hanya satu titik bangun yang dipetakan | Transformasikan seluruh titik sudut |

## 12. Batas kompleksitas
TKA inti adalah transformasi tunggal pada titik, garis, dan bangun datar. Aturan koordinat di pusat O dan refleksi pada sumbu/garis y=x merupakan desain internal untuk mengoperasionalkan kompetensi. Pusat rotasi/dilatasi lain dapat digunakan jika dinyatakan jelas. Komposisi, matriks, dan pembuktian formal bukan inti.

## 13. Kisi-kisi mini
| Indikator | Level | Bentuk |
|---|---|---|
| Mengenali jenis transformasi | Pemahaman | PG |
| Menentukan bayangan titik | Aplikasi | Isian |
| Mentransformasi bangun | Aplikasi | PGK |
| Mengevaluasi aturan/arah | Penalaran | PGK |
| Menjelaskan sifat invariant | Penalaran | Uraian |

## 14. Gerbang PASS
Siswa dapat membedakan empat transformasi; menyebut parameter rotasi/dilatasi; menerapkan aturan secara konsisten ke semua titik; dan memeriksa sifat yang tetap. Kesalahan tanda/arah atau penggunaan aturan pusat O untuk pusat lain perlu remediasi.

## 15. Transfer dan panduan jawaban
1. **Peta denah:** posisi loket (2,3) bergeser 4 satuan ke kanan dan 1 ke bawah menjadi (6,2).
2. **Logo cermin:** titik (−2,4) dicerminkan terhadap sumbu-Y menjadi (2,4); jarak ke sumbu tetap.
3. **Roda putar:** titik (3,1) diputar 90° searah jarum jam menjadi (1,−3).
4. **Perbesar ikon:** titik (2,−1) didilatasi k=3 berpusat O menjadi (6,−3); semua panjang menjadi 3 kali dan luas menjadi 9 kali.

## 16. Riset pedagogi dan keputusan desain
Minnesota STEM Teacher Center menyarankan manipulatif, prediksi hasil transformasi, dan pengaitan istilah dengan gerak geser–cermin–putar. Kajian learning progression transformasi menekankan perpindahan dari gerak fisik ke korespondensi titik dan pemetaan. Karena itu materi bergerak dari gerakan kertas ke grid dan aturan koordinat; ini keputusan desain berbasis literatur, bukan bukti efektivitas lokal.

## 17. Audit desain
### Strategi (desk review)
| Strategi | Skor | Status |
|---|---:|---|
| Translasi vektor | 16/16 | Layak desain |
| Refleksi | 16/16 | Layak desain |
| Rotasi pusat O | 15/16 | Layak dengan penegasan arah |
| Dilatasi pusat O | 16/16 | Layak desain |

### Delapan pertanyaan audit
| Pertanyaan | Status | Bukti |
|---|---|---|
| Cakupan TKA/CP terpisah | PASS | Transformasi tunggal |
| Definisi | PASS | Empat jenis dan parameter |
| Aturan koordinat | PASS | Rumus dan pusat eksplisit |
| Contoh/kunci | PASS | 6 contoh, 18 latihan |
| Prasyarat adaptif | PASS | Koordinat, tanda, sudut |
| Batas inti/pengayaan | PASS | Komposisi dipisah |
| Strategi cepat | PASS | Aturan, syarat, cek |
| Riset proporsional | PASS | Sumber pedagogi, tanpa klaim lokal |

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

## 18. Referensi
1. Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. Minnesota STEM Teacher Center, Geometric Transformations: https://stemtc.scimathmn.org/frameworks/433-geometric-transformations
3. Fife et al., A Learning Progression for Geometric Transformations (2019): https://onlinelibrary.wiley.com/doi/full/10.1002/ets2.12236

## Riwayat revisi
1.0 — 31 Desember 2026: materi HTML diperluas; rotasi, parameter, aturan koordinat, contoh, latihan, transfer, dan audit ditambahkan.
