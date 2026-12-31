# SMP 4.1 — Statistika (Pengolahan Data)

> **Status: LULUS AUDIT DESAIN — revisi 2.1, 31 Desember 2026.** Materi simulasi Les Cadas, bukan soal resmi TKA. Desk audit matematis dan hitung ulang independen (134 pemeriksaan, semua lulus), bukan pilot siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA SMP — Data:** merumuskan pertanyaan untuk memperoleh data; menyajikan dan menginterpretasikan data; menentukan dan menaksir mean, median, modus, dan jangkauan (range); serta membandingkan ukuran pemusatan dan penyebaran beberapa kelompok data. Batasan penyajian pada matriks: tabel, diagram batang, diagram garis, dan diagram lingkaran.

| Lapisan | Isi | Status pemeriksaan (31 Des 2026) |
|---|---|---|
| TKA eksplisit | Perumusan pertanyaan, penyajian/interpretasi data; mean, median, modus, range; perbandingan kelompok | **Portal Pusmendik diperiksa langsung** (matriks + seluruh contoh soal diunduh dan dibaca ulang). Baris matriks Data memuat kompetensi dan batasan penyajian empat bentuk. |
| CP Fase D | Konteks perkembangan (data tunggal/gabungan, mean-median-modus-range pada data nyata) | PDF Kepka 046/Panduan 2025 tidak dapat diambil dari lingkungan audit; dipakai via rekonsiliasi terdokumentasi §30.36, bukan sebagai batas maksimum TKA. |
| Pedagogi | Urutan data → representasi → ukuran → perbandingan; pencilan | Analisis independen + referensi pengajaran statistika SMP yang tercantum pada §18. |
| Desain internal | Tabel frekuensi diskret, data mentah, pencilan, strategi mean acuan | Keputusan Les Cadas, bukan standar resmi. |
| Pendukung | Rata-rata tertimbang sederhana bila bobot/frekuensi diberikan | — |
| Pengayaan | Data berkelompok interval, kuartil/IQR, simpangan baku, inferensi formal | — |

**Contoh soal resmi sub-kompetensi Data (portal, diperiksa langsung 31 Des 2026):**
- **No. 26 (PG, kunci D):** diagram batang peminjaman buku 5 hari; mengevaluasi empat pernyataan interpretasi (tren "selalu meningkat", perbandingan antarhari, selisih Senin–Jumat, hari terbanyak) — penalaran interpretasi diagram, bukan sekadar membaca angka.
- **No. 27 (PGK MCMA, kunci pernyataan 1 dan 2):** diagram garis pengunjung + data persentase penjualan; mengevaluasi pernyataan gabungan dua sajian (kenaikan paling signifikan, jumlah pulpen jika tiap pengunjung membeli satu, klaim tren konsisten, jumlah buku tulis).
- **No. 28 (PG, kunci D):** mean terkonteks — berat telur kecil/sedang/besar 45/55/65 g; kemasan 10 telur harus berata-rata 55 g; sudah berisi 1 besar, 5 sedang, 2 kecil; pilih 2 telur tambahan. Ini butir **mean acuan/deviasi bertanda** dan pencarian nilai agar rata-rata tetap terpenuhi.

Ketiga pola resmi ini dicerminkan pada contoh 6–8 dan butir simulasi D (D19–D25) naskah — struktur soal yang dilatih disesuaikan, data dan konteksnya sendiri.

HTML asli 4.1 memuat definisi mean, median, modus, range serta contoh satu kelompok (ulangan 75–90; tinggi 150–175; usia). Kekurangan utamanya: belum membahas perbandingan dua kelompok, pembacaan representasi data, frekuensi, pencilan, dan pemilihan ukuran pemusatan yang sesuai. Unit ini memperluasnya; HTML tidak diubah.

## 2. Tujuan belajar

Siswa dapat:
1. merumuskan pertanyaan yang dapat dijawab dengan data;
2. membaca dan menafsirkan tabel serta diagram batang, garis, dan lingkaran;
3. menghitung dan menaksir mean, median, modus, dan range — dari data mentah maupun tabel frekuensi;
4. mengevaluasi pernyataan tentang data/sajian (benar/salah) tanpa melampaui informasi yang tercatat;
5. membandingkan dua kelompok dengan ukuran pemusatan dan penyebaran;
6. menjelaskan pengaruh nilai ekstrem dan memilih ukuran yang representatif;
7. menyelesaikan masalah nilai-hilang/mean-terkonteks dengan deviasi bertanda.

**Janji belajar:** pahami dulu data dan pertanyaannya; selesaikan dengan urutan sederhana.

## 3. Prasyarat dan diagnostik adaptif

| Prasyarat | Mengapa dibutuhkan | Diagnostik | Bukti siap | Miskonsepsi terdeteksi | Bantuan | Butir paralel (retest) |
|---|---|---|---|---|---|---|
| Operasi hitung | Menjumlahkan data | 18+22+20 | 60 | Salah bawa angka saat menjumlah panjang | Pengelompokan | 16+19+25 (→60) |
| Pembagian | Mean dan persen | 72÷8 | 9 | Salah posisi koma/pembagian bersusun | Pembagian bersusun | 84÷7 (→12) |
| Urutan bilangan | Median | Urutkan 7,3,9,5 | 3,5,7,9 | Mengurutkan turun/naik terbalik | Garis bilangan | Urutkan 8,2,6,4 (→2,4,6,8) |
| Pecahan/persen | Diagram lingkaran | 1/4 = ?% | 25% | Penyebut/100 tertukar | Kisi 100 | 3/5 = ?% (→60%) |
| Membaca tabel | Frekuensi/modus | Frekuensi terbesar menunjukkan apa? | Nilai paling sering | Frekuensi dibaca sebagai nilai data | Tabel berwarna; bedakan baris x dan f | Frekuensi terbesar dari 2,5,3 (→5, artinya nilai itu paling sering) |

**Jalur adaptif:** **SIAP** — lanjut ke materi. **HAMPIR SIAP** — micro-lesson dan satu soal paralel pada prasyarat yang belum stabil. **PERLU PEMATANGAN** — remediasi hanya prasyarat yang gagal, lalu retest paralel; keputusan dibaca per baris prasyarat, bukan skor total.

## 4. Memahami data dan pertanyaan statistik

Data adalah informasi yang dikumpulkan untuk menjawab pertanyaan. Pertanyaan statistik biasanya mengantisipasi variasi jawaban, misalnya "Berapa lama perjalanan siswa ke sekolah?" bukan "Berapa jumlah hari dalam satu minggu?"

Urutan kerja:
1. Rumuskan pertanyaan dan tentukan siapa/apa yang diamati.
2. Kumpulkan data dengan cara yang konsisten.
3. Susun data dalam tabel atau diagram yang sesuai.
4. Hitung/tafsirkan ukuran pemusatan dan penyebaran.
5. Tarik kesimpulan yang didukung data; jangan menyatakan sebab-akibat hanya dari pola.

### 4.1 Bentuk penyajian
- **Tabel:** menampilkan kategori/nilai dan frekuensinya.
- **Diagram batang:** membandingkan jumlah pada kategori terpisah.
- **Diagram garis:** menunjukkan perubahan menurut urutan/waktu.
- **Diagram lingkaran:** menunjukkan bagian terhadap keseluruhan; seluruh sektor berjumlah 100% atau 360°.

Saat membaca grafik, periksa judul, label sumbu, satuan, skala, legenda, dan periode. Sumbu yang tidak dimulai dari nol dapat membuat perbedaan tampak lebih besar; baca nilai sebenarnya, bukan hanya tinggi visual. Pernyataan "selalu", "meningkat setiap periode", "paling signifikan" harus diperiksa terhadap **seluruh** pasangan data berurutan — satu penurunan saja mematahkan "selalu meningkat", dan "kenaikan terbesar" ditentukan dengan membandingkan semua selisih antarperiode positif.

## 5. Ukuran pemusatan dan penyebaran

### 5.1 Mean (rerata)
`mean = jumlah seluruh nilai ÷ banyak data`.

Mean menggunakan semua nilai dan peka terhadap nilai ekstrem.

### 5.2 Median
Urutkan data dari kecil ke besar.
- Banyak data ganjil: ambil satu nilai tengah (posisi ke-(n+1)/2).
- Banyak data genap: rata-ratakan dua nilai tengah (posisi ke-n/2 dan ke-(n/2+1)).

Median tidak mudah berubah hanya karena satu nilai sangat besar/kecil.

### 5.3 Modus
Nilai/kategori dengan frekuensi paling tinggi. Data dapat memiliki satu modus, lebih dari satu modus (seri frekuensi tertinggi), atau tidak memiliki modus (semua frekuensi sama).

### 5.4 Jangkauan (range)
`range = nilai terbesar − nilai terkecil`.

Range menggambarkan rentang keseluruhan, tetapi hanya memakai dua nilai ujung sehingga tidak menjelaskan seluruh pola sebaran; dua kelompok dengan range sama dapat memiliki pola sebaran berbeda.

### 5.5 Data dengan tabel frekuensi
Jika nilai x memiliki frekuensi f: banyak data n=Σf dan jumlah nilai=Σ(f×x). Maka:
`mean = Σ(f×x) ÷ Σf`.

Median ditentukan dari posisi kumulatif frekuensi, bukan median dari daftar frekuensi: bangun kolom frekuensi kumulatif, cari letak data ke-(n+1)/2 (ganjil) atau ke-n/2 dan ke-(n/2+1) (genap), lalu baca nilai x pada kelompok yang memuat letak itu.

## Alur Three-Step Solutive Learning
**DITANYAKAN:** ukuran apa (mean/median/modus/range), kelompok mana, dari sajian apa (mentah/tabel/diagram), atau pernyataan/keputusan apa yang harus dievaluasi?
**DIKETAHUI:** data atau sajian (dengan judul, label, satuan, skala, periode), banyak data, frekuensi, dan informasi yang tersedia/ tidak tersedia.
**TIGA LANGKAH DASAR:** (1) **Siapkan** — urutkan data atau bangun tabel fx/frekuensi kumulatif; (2) **Kerjakan** — hitung ukuran yang diminta dengan pembagi/posisi yang benar; (3) **Selesaikan** — nyatakan hasil dengan satuan dan interpretasi yang tidak melampaui data, lalu cek (balik ke total, ke diagram, atau ke data urut).
**GERBANG PASS:** siswa mengurutkan data sebelum median, memakai pembagi yang benar (Σf, bukan banyak kategori), menentukan modus/range, membaca diagram dengan skala, dan menolak pernyataan yang melampaui data.
**TIGA LANGKAH CEPAT setelah PASS:** (1) mean = total/n (tabel frekuensi: Σfx/Σf); (2) mean acuan = a + (jumlah penyimpangan bertanda)/n; (3) median via posisi/frekuensi kumulatif; modus dari frekuensi tertinggi; range dari dua ujung; bandingkan kelompok dengan pusat + sebaran, waspadai pencilan.
**TRANSFER:** data yang sama di sajian berbeda, dua kelompok dengan pusat sama tapi sebaran beda, mean terkonteks (nilai hilang/pemilihan agar rata-rata tercapai), dan evaluasi pernyataan tren pada diagram.

## 6. Naskah guru dan pertanyaan pemandu

Mulai dari pertanyaan nyata yang dekat dengan siswa (waktu tempuh, jumlah buku yang dibaca, atau hasil kuis anonim). Minta siswa menjelaskan siapa yang diamati, variabel yang dicatat, dan bentuk tampilan yang paling membantu. Setelah data ditampilkan, jangan langsung bertanya "berapa mean?"; tanyakan lebih dahulu apa yang terlihat dan apa yang belum dapat disimpulkan.

Ucapkan: "Sebelum menghitung, tanya tiga hal: datanya tentang apa, satuannya apa, dan pertanyaannya minta pusat atau sebaran. Kalau ada satu nilai yang jauh melenceng, tanyakan: nilai itu menggeser mean atau median? Mana yang lebih layak mewakili kelompok ini?"

Pertanyaan pemandu:
- Apa pertanyaan yang hendak dijawab dan data apa yang diperlukan?
- Apakah diagram menampilkan kategori, waktu, atau bagian dari keseluruhan?
- Apakah data perlu diurutkan sebelum mencari median?
- Apakah pembaginya banyak data (Σf) atau banyak kategori?
- Apakah mean atau median lebih mewakili jika ada pencilan?
- Apakah dua kelompok memiliki pusat sama tetapi penyebaran berbeda?
- Apakah pernyataan "selalu/tidak pernah/paling" berlaku untuk seluruh data yang tercatat?

## 7. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Mean, median, modus, range
Data: 6, 7, 7, 8, 10.

**DITANYAKAN:** mean, median, modus, dan range. **DIKETAHUI:** 5 data; satuan bebas; data belum tentu urut.

1. **Siapkan:** urutkan: 6, 7, 7, 8, 10.
2. **Kerjakan:** jumlah = 38; mean = 38/5; median = data ke-3 = 7; modus = 7; range = 10−6.
3. **Selesaikan:** mean = **7,6**; median = **7**; modus = **7**; range = **4**.

**Cek:** 7,6×5 = 38 (kembali ke jumlah); median berada di tengah 2 data kiri 2 data kanan.

### Contoh 2 — Banyak data genap
Data: 12, 14, 15, 15, 18, 22.

**DITANYAKAN:** mean, median, modus, range. **DIKETAHUI:** 6 data (genap).

1. **Siapkan:** data sudah urut; posisi tengah ke-3 dan ke-4.
2. **Kerjakan:** mean = 96/6; median = (15+15)/2; modus = 15; range = 22−12.
3. **Selesaikan:** mean = **16**; median = **15**; modus = **15**; range = **10**.

**Cek:** 16×6 = 96; median 15 membagi 3 data kiri (12,14,15) dan 3 data kanan (15,18,22).

### Contoh 3 — Tabel frekuensi: mean, median, modus
Nilai 60 muncul 2 kali, 70 muncul 3 kali, 80 muncul 4 kali, 90 muncul 1 kali.

**DITANYAKAN:** mean, median, dan modus. **DIKETAHUI:** tabel frekuensi; banyak data bukan 4 melainkan Σf.

1. **Siapkan:** bangun kolom fx dan frekuensi kumulatif.

| x | f | f×x | kumulatif |
|---:|---:|---:|---:|
| 60 | 2 | 120 | 2 |
| 70 | 3 | 210 | 5 |
| 80 | 4 | 320 | 9 |
| 90 | 1 | 90 | 10 |

2. **Kerjakan:** n = 2+3+4+1 = 10; Σfx = 120+210+320+90 = 740; mean = 740/10. Median: n genap → posisi ke-5 dan ke-6. Dari kolom kumulatif: data ke-5 jatuh pada kelompok 70 (kumulatif 5), data ke-6 pada kelompok 80 (kumulatif 9) → dua nilai tengah 70 dan 80. Modus = 80 (f terbesar 4).
3. **Selesaikan:** mean = **74**; median = (70+80)/2 = **75**; modus = **80**.

**Cek:** urai tabel menjadi 60,60,70,70,70,80,80,80,80,90 — data ke-5 = 70 dan ke-6 = 80; median 75. Jumlah = 740. Pembagi adalah 10 (Σf), bukan 4 (banyak nilai berbeda).

### Contoh 4 — Diagram lingkaran
Dari 240 siswa, 25% memilih klub sains.

**DITANYAKAN:** banyak siswa yang memilih sains. **DIKETAHUI:** keseluruhan 240; bagian 25% dari keseluruhan yang sama.

1. **Siapkan:** bagian = persen × keseluruhan.
2. **Kerjakan:** 25/100 × 240 = 60.
3. **Selesaikan:** **60 siswa**.

**Cek:** seperempat dari 240 = 60; persentase harus mengacu pada keseluruhan yang sama (240 siswa, bukan responden lain).

### Contoh 5 — Membandingkan dua kelompok
Kelompok A: 6, 7, 7, 8, 9. Kelompok B: 6, 7, 7, 8, 20.

**DITANYAKAN:** bandingkan mean, median, modus, range kedua kelompok. **DIKETAHUI:** dua kelompok beranggota sama (5); B memiliki satu nilai jauh lebih besar.

1. **Siapkan:** hitung tiap ukuran per kelompok.
2. **Kerjakan:** mean A = 37/5 = 7,4; mean B = 48/5 = 9,6. Median keduanya 7; modus keduanya 7. Range A = 3; range B = 14.
3. **Selesaikan:** nilai 20 menarik mean dan range B ke atas, sedangkan median tetap 7. Jangan menyimpulkan kelompok B "umumnya jauh lebih tinggi" hanya dari mean; empat dari lima nilainya sama dengan A.

**Cek:** tanpa nilai 20, mean B = 28/4 = 7 — satu pencilan menggeser mean dari 7 menjadi 9,6.

### Contoh 6 — Mean acuan dengan penyimpangan bertanda
Data B pada contoh 5: 6, 7, 7, 8, 20.

**DITANYAKAN:** hitung mean dengan nilai acuan a = 7. **DIKETAHUI:** 5 data; acuan 7.

1. **Siapkan:** hitung penyimpangan tiap data dari 7 **dengan tanda**: −1, 0, 0, +1, +13.
2. **Kerjakan:** jumlah penyimpangan = 13; mean = 7 + 13/5.
3. **Selesaikan:** mean = 7 + 2,6 = **9,6**.

**Cek:** sama dengan jumlah langsung: 48/5 = 9,6. Bukti: jika xᵢ = a + dᵢ maka Σxᵢ = 5a + Σdᵢ sehingga mean = a + Σdᵢ/5. Kontra-contoh: jika semua penyimpangan dibuat positif (1,0,0,1,13), hasil 7 + 15/5 = 10 — salah; tanda tidak boleh dibuang.

### Contoh 7 — Menemukan data yang belum diketahui (mean terkonteks)
Rata-rata 5 nilai adalah 80. Empat nilai yang diketahui: 70, 75, 85, 90.

**DITANYAKAN:** nilai kelima. **DIKETAHUI:** mean 80; n = 5; empat nilai.

1. **Siapkan:** total yang diperlukan = mean × n.
2. **Kerjakan:** total = 5×80 = 400; jumlah empat nilai = 320; nilai kelima = 400−320 = 80.
3. **Selesaikan:** nilai kelima = **80**.

**Cek:** (70+75+85+90+80)/5 = 400/5 = 80.

### Contoh 8 — Pemilihan agar rata-rata tercapai (pola contoh resmi No. 28)
Berat telur: kecil 45 g, sedang 55 g, besar 65 g. Kemasan berisi 10 telur harus berata-rata 55 g per telur. Satu kemasan sudah berisi 1 besar, 5 sedang, dan 2 kecil; pilih 2 telur tambahan.

**DITANYAKAN:** pasangan 2 telur tambahan agar rata-rata tetap 55 g. **DIKETAHUI:** 8 telur terpasang; 2 slot tersisa; target total = 10×55.

1. **Siapkan (cara deviasi):** gunakan acuan 55. Deviasi telur: besar +10, sedang 0, kecil −10. Deviasi terpasang: +10 + 0×5 + (−10)×2 = −10.
2. **Kerjakan:** dua telur tambahan harus berdeviasi total +10 agar jumlah deviasi 0. Opsi: 2 sedang (+0) → −10; 2 besar (+20) → +10 dari nol? +20−10 = +10 ≠ 0 (total deviasi 10 → mean 56) — salah; besar+kecil (+10−10 = 0) → −10 — salah; besar+sedang (+10+0 = +10) → −10+10 = 0 — benar.
3. **Selesaikan:** pilih **1 telur besar dan 1 telur sedang**.

**Cek (cara total):** terpasang = 65 + 5×55 + 2×45 = 430; target 550; kekurangan 120 = 65+55 → sama besar+sedang. Mean final: (430+120)/10 = 55. Metode deviasi bertanda menghindari perkalian besar; keduanya sah dan saling mengecek.

## 8. Strategi cepat yang sahih setelah PASS

| Strategi | Prinsip dan kapan dipakai | Syarat/batas | Kontra-contoh | Cek/alternatif |
|---|---|---|---|---|
| Mean dari total/frekuensi | mean = total/n; tabel frekuensi: Σfx/Σf | Pembagi = banyak data (Σf), bukan banyak kategori | Tabel {10×2, 20×4, 30×2}: (10+20+30)/3 = 20 **kebetulan** sama dengan Σfx/Σf = 160/8 = 20 — angka berbeda diperlukan untuk menguji pemahaman; ganti {12×2, 15×5, 18×1}: cara salah memberi 15, benar 14,625 | Kalikan mean×n untuk kembali ke total |
| Mean dengan nilai acuan | mean = a + Σ(deviasi bertanda)/n | Deviasi bertanda (+/−); semua nilai terhitung sekali | Membuang tanda: {6,7,7,8,20} thd a=7 memberi 10, bukan 9,6 | Bandingkan dengan jumlah langsung |
| Median posisi | Ganjil: posisi (n+1)/2; genap: rata-rata posisi n/2 dan n/2+1, setelah urut | Wajib urut dulu; tabel frekuensi pakai frekuensi kumulatif | (2,9,4,7) tanpa urut → (9+4)/2 = 6,5 salah; benar (4+7)/2 = 5,5 | Tulis data urut; hitung ulang posisi |
| Modus frekuensi | Frekuensi tertinggi | Frekuensi seri → semua modus dilaporkan; semua sama → tidak ada modus | {8,8,9,9,10}: modus 8 **dan** 9 | Hitung ulang frekuensi; urai tabel |
| Range ujung | maks − min | Hanya dua nilai ujung; tidak menggambarkan seluruh sebaran | {5,5,5,9} dan {5,6,7,9} range sama (4) dengan pola berbeda | Bandingkan juga mean/median |
| Bandingkan pusat dan sebaran | mean/median bersama range; cari pencilan | Kesimpulan dibatasi kelompok/periode yang dicatat | Mean sama (7) tetapi range 4 vs 6 → "sama rata-rata" ≠ "sama sebarannya" | Kembali ke data mentah/diagram |

**Bukti mean acuan:** jika xᵢ = a + dᵢ, maka Σxᵢ = na + Σdᵢ, sehingga mean = a + Σdᵢ/n — sama persis dengan jumlah langsung; perbedaannya hanyalah beban hitung.

## 9. Latihan bertingkat

Semua butir adalah simulasi Les Cadas, bukan soal resmi TKA. A = fondasi, B = aplikasi, C = penalaran, D = simulasi format TKA.

### A. Fondasi
1. Data 4, 6, 8, 10, 12. Tentukan mean, median, modus, dan range.
2. Data 3, 5, 5, 7, 10, 12. Tentukan mean, median, modus, dan range.
3. Nilai 70 muncul 2 kali, 80 muncul 5 kali, dan 90 muncul 3 kali. Tentukan banyak data dan modus.
4. Diagram batang menunjukkan jumlah buku dipinjam: Senin 12, Selasa 18, Rabu 15, Kamis 20. Hari apa paling banyak dan berapa selisih tertinggi-terendah?
5. Dari 200 siswa, 30% memilih olahraga. Berapa siswa yang memilih olahraga?
6. Data 2, 4, 4, 4, 6. Tentukan mean dan modus.

### B. Aplikasi
7. Data waktu tempuh (menit): 10, 12, 12, 14, 17. Tentukan mean dan median.
8. Tabel frekuensi: nilai 5 (frekuensi 2), 6 (frekuensi 3), 8 (frekuensi 1). Tentukan mean.
9. Diagram garis menunjukkan jumlah pengunjung: Januari 40, Februari 55, Maret 50, April 65. Pada perpindahan bulan mana terjadi penurunan dan berapa? Bulan mana kenaikan terbesar dan berapa?
10. Diagram lingkaran menunjukkan 40% dari 150 responden memilih membaca. Berapa responden?
11. Rata-rata 4 bilangan adalah 15. Tiga bilangan adalah 12, 14, dan 18. Tentukan bilangan keempat.
12. Kelompok A memiliki data 5, 6, 7, 8, 9; kelompok B 4, 6, 7, 8, 10. Bandingkan mean, median, dan range.

### C. Penalaran
13. Dua kelas memiliki mean nilai sama, tetapi range kelas A = 8 dan kelas B = 20. Apa yang dapat dan tidak dapat disimpulkan?
14. Data 4, 5, 5, 6, 30. Jelaskan pengaruh 30 terhadap mean dan median.
15. Siswa menghitung median 2, 9, 4, 7 sebagai (9+4)/2. Temukan kesalahan dan berikan median yang benar.
16. Data berfrekuensi: 12 muncul 2 kali, 15 muncul 5 kali, 18 muncul 1 kali. Seorang siswa membagi (12+15+18) dengan 3 dan mendapat 15. Evaluasi cara itu dan hitung mean yang benar.
17. Kelompok A: 8, 8, 9, 9, 10; kelompok B: 2, 8, 9, 10, 15. Bandingkan mean, median, modus, dan range. Kelompok mana lebih menyebar menurut range?
18. Sebuah diagram batang memakai sumbu vertikal mulai dari 90, bukan 0. Mengapa pembaca harus berhati-hati ketika membandingkan tinggi batang?

### D. Simulasi format TKA (PG/PGK)

19. (PGK Kategori — Benar/Salah) Diagram batang peminjaman buku: Senin 12, Selasa 18, Rabu 15, Kamis 20; total empat hari 65. Pernyataan:
    (1) Jumlah buku yang dipinjam setiap hari selalu meningkat.
    (2) Jumlah peminjaman pada Rabu lebih sedikit daripada Selasa.
    (3) Rata-rata peminjaman per hari selama empat hari adalah 16,25 buku.
    (4) Hari dengan peminjaman terbanyak adalah Kamis.
20. (PG) Tabel frekuensi: nilai 4 muncul 2 kali, nilai 6 muncul 5 kali, nilai 8 muncul 3 kali. Mean data tersebut adalah …  
    A. 5,8   B. 6,0   C. 6,2   D. 6,5
21. (PG) Data 7, 8, 10, 11. Median data tersebut adalah …  
    A. 8   B. 8,5   C. 9   D. 9,5
22. (PGK MCMA — pilih semua yang benar) Kelompok A: 5, 5, 5, 7, 8; kelompok B: 2, 6, 7, 7, 8. Pernyataan yang benar adalah …  
    (1) Mean kedua kelompok sama, yaitu 6.
    (2) Median kelompok A adalah 5 dan median kelompok B adalah 7.
    (3) Range kelompok A lebih kecil daripada range kelompok B.
    (4) Modus kelompok A adalah 5 dan modus kelompok B adalah 7.
23. (PG) Diagram lingkaran menunjukkan 15% dari 80 responden memilih musik. Banyak responden yang memilih musik adalah …  
    A. 10   B. 12   C. 15   D. 18
24. (PG) Data: 5, 5, 6, 6, 28. Pernyataan yang tepat adalah …  
    A. Mean dan median sama-sama 6.   B. Mean 10; median 6; median lebih mewakili pusat data.   C. Mean 6; median 10.   D. Range 23 dan tidak dipengaruhi nilai 28.
25. (PG) Berat per butir: kecil 45 g, sedang 55 g, besar 65 g. Kemasan 10 telur harus berata-rata 55 g. Sudah terpasang 2 besar, 4 sedang, 2 kecil. Dua telur tambahan agar aturan terpenuhi adalah …  
    A. 2 besar   B. 1 besar dan 1 kecil   C. 1 sedang dan 1 kecil   D. 1 besar dan 1 sedang

## 10. Kunci dan pembahasan

1. Mean = 40/5 = 8; median = 8; tidak ada modus (semua nilai muncul sekali); range = 12−4 = 8.
2. Jumlah = 42, mean = 7; median = (5+7)/2 = 6; modus = 5; range = 12−3 = 9.
3. Banyak data = 2+5+3 = 10; modus = 80.
4. Kamis (20); selisih = 20−12 = 8 buku.
5. 30/100×200 = 60 siswa.
6. Mean = 20/5 = 4; modus = 4.
7. Mean = 65/5 = 13 menit; median = 12 menit.
8. Mean = (5×2+6×3+8×1)/(2+3+1) = 36/6 = 6.
9. Penurunan: Februari→Maret turun 55−50 = 5 pengunjung. Kenaikan terbesar: Maret→April naik 65−50 = 15 (bandingkan juga Jan→Feb = 15 — seri: dua kenaikan sama besar 15; nyatakan keduanya).
10. 40/100×150 = 60 responden.
11. Total = 4×15 = 60; bilangan keempat = 60−(12+14+18) = 16.
12. A: mean 7, median 7, range 4. B: mean 7, median 7, range 6. Mean/median sama; B lebih menyebar menurut range.
13. Pusat rata-rata sama, tetapi rentang kelas B lebih lebar. Range tidak menunjukkan bentuk distribusi lengkap atau sebab variasi.
14. Mean = (4+5+5+6+30)/5 = 10; median = 5. Nilai 30 menarik mean ke atas (tanpa 30, mean empat data = 5), median jauh lebih tahan.
15. Urutkan dahulu: 2, 4, 7, 9; median = (4+7)/2 = 5,5 (bukan 6,5 karena 9 dan 4 belum diurutkan).
16. Cara siswa salah karena mengabaikan frekuensi; mean benar = (12×2+15×5+18×1)/8 = 117/8 = 14,625. (Nilai pada butir ini dipilih agar cara salah menghasilkan angka berbeda: (12+15+18)/3 = 15.)
17. A: mean = 44/5 = 8,8; median = 9; modus 8 dan 9 (seri); range = 2. B: mean = 44/5 = 8,8; median = 9; tidak ada modus (semua sekali); range = 13. B lebih menyebar menurut range.
18. Pemotongan sumbu membesar-besarkan perbedaan visual; baca angka skala dan selisih nilai sebenarnya, bukan tinggi batang saja.

**Simulasi format TKA (19–25)**

19. (1) **Salah** — Rabu (15) turun dari Selasa (18); "selalu meningkat" gugur dengan satu penurunan. (2) **Benar** — 15 < 18. (3) **Benar** — 65/4 = 16,25. (4) **Benar** — Kamis 20 tertinggi.
20. **C.** Σf = 2+5+3 = 10; Σfx = 4×2+6×5+8×3 = 8+30+24 = 62; mean = 62/10 = **6,2**. Pengecoh B (6,0) adalah rata-rata tiga nilai kategori tanpa memperhitungkan frekuensi; A dan D mewakili kesalahan hitung total atau pembagi.
21. **C.** Data urut 7,8,10,11 (genap): median = (8+10)/2 = 9. Pengecoh: B mengambil satu nilai tengah (8) tanpa merata-ratakan; D = (10+11)/2 salah posisi; A = nilai terkecil.
22. **(1), (2), (3), (4)** — semua benar. Mean A = 30/5 = 6; mean B = 30/5 = 6. Median A (urut 5,5,5,7,8) = 5; median B (2,6,7,7,8) = 7. Range A = 3 < range B = 6. Modus A = 5 (3×); modus B = 7 (2×).
23. **B.** 15/100×80 = 12. Pengecoh: A memotong 15% dari 80 sebagai 10 (salah hitung 0,125×80); C menggunakan 15 sebagai angka langsung; D menghitung 15+3.
24. **B.** Mean = 50/5 = 10; median = 6; range = 23 — nilai 28 menaikkan mean dan range tetapi tidak menggeser median, sehingga median lebih mewakili pusat data ini. A salah mean; C tertukar; D: range memang 23 tetapi justru **dipengaruhi** 28 (tanpa 28, range = 1).
25. **B.** Deviasi thd 55: besar +10, sedang 0, kecil −10. Terpasang: 2(+20)+4(0)+2(−20) = 0 → sudah seimbang, sehingga dua telur tambahan harus berdeviasi total 0: 1 besar (+10) dan 1 kecil (−10). Cek total: terpasang = 2×65+4×55+2×45 = 440; +65+45 = 550; 550/10 = 55 ✓. Pengecoh: A 440+130 = 570 → 57; C 440+100 = 540 → 54; D 440+120 = 560 → 56.

## 11. Miskonsepsi dan remediasi

| Miskonsepsi | Diagnosis | Remediasi |
|---|---|---|
| Mean dibagi banyak kategori | Menganggap Σf = banyak nilai berbeda | Gunakan total frekuensi sebagai banyak data; urai tabel |
| Median dicari sebelum mengurutkan | Posisi diambil dari data mentah | Urutkan dahulu; baru tentukan posisi |
| Modus selalu harus ada satu | Frekuensi seri dianggap tidak sah | Izinkan lebih dari satu atau tidak ada modus |
| Range = nilai terbesar | Lupa mengurangkan minimum | Kurangkan minimum dari maksimum |
| Mean selalu paling mewakili | Pencilan diabaikan | Bandingkan dengan median; hitung ulang tanpa pencilan |
| Diagram batang tinggi = nilai jauh lebih besar | Titik awal sumbu diabaikan | Periksa titik awal dan interval sumbu |
| Frekuensi adalah nilai data | Baris f dibaca sebagai x | Bedakan kolom x dan f dengan warna |
| Kesimpulan sebab-akibat dari diagram | Pola dianggap bukti penyebab | Batasi kesimpulan pada informasi yang tercatat |
| "Selalu meningkat" dari dua titik naik | Tidak memeriksa seluruh pasangan data | Periksa semua selisih antarperiode sebelum mengklaim tren |
| Deviasi dibuat positif semua | Tanda (+/−) dibuang saat mean acuan | Latih data dengan deviasi campuran; bandingkan dengan jumlah langsung |

## 12. Batas kompleksitas

| Dimensi | TKA resmi | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|
| Ukuran data | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | 5–10 data mentah; tabel ≤ 4 nilai berbeda | Data lebih banyak |
| Nilai | Tidak ditetapkan secara eksplisit | Bilangan bulat/desimal satu tempat sederhana; mean hingga dua desimal | Nilai lebih besar/pecahan |
| Representasi | Tabel, diagram batang, garis, lingkaran (batasan matriks) | Keempat bentuk dibaca; diagram dirender dengan judul/label/skala | Sajian ganda (dua diagram dalam satu soal) — sudah ada pada contoh resmi No. 27, diperkenalkan di D-level lanjutan |
| Konteks | Tidak ditetapkan | Waktu tempuh, nilai ulangan, peminjaman buku, pengunjung, telur/berat | Konteks multi-tahap |
| Statistik formal | Mean/median/modus/range eksplisit | Empat ukuran + perbandingan kelompok | Kuartil/IQR, simpangan baku, data berkelompok, inferensi formal |

## 13. Kisi-kisi mini

| Indikator | Level | Bentuk | Butir |
|---|---|---|---|
| Mengenali mean/median/modus/range | Pemahaman | PG | 1–3, 6, 20, 21 |
| Membaca tabel dan diagram | Pemahaman/aplikasi | PG/PGK | 4–5, 8–10, 19, 23 |
| Menghitung ukuran data (frekuensi, terkonteks) | Aplikasi | PG/isian | 7, 11, 20, 25 |
| Membandingkan dua kelompok | Penalaran | PGK MCMA/PGK Kategori | 12, 13, 17, 22 |
| Mengevaluasi pengaruh pencilan/skala diagram | Penalaran | Uraian/PG | 14, 18, 24 |
| Menilai pernyataan tren/interpretasi diagram | Penalaran | PGK Kategori | 9, 19 |
| Menyelesaikan mean terkonteks (deviasi bertanda) | Aplikasi/penalaran | PG | 11, 25, C8, T3 |

## 14. Gerbang PASS

Siswa siap melanjutkan jika dapat:
1. mengurutkan data sebelum mencari median (ganjil/genap);
2. menghitung mean dengan pembagi yang benar (Σf untuk tabel frekuensi);
3. menentukan modus (termasuk seri/tanpa modus) dan range;
4. membaca diagram dengan memeriksa judul, label, satuan, skala, dan titik awal sumbu;
5. membandingkan dua kelompok dengan pusat + sebaran dan menyebut keterbatasan range;
6. menjelaskan pengaruh pencilan pada mean vs median;
7. menyelesaikan masalah nilai-hilang/mean terkonteks dengan deviasi bertanda;
8. memberi interpretasi yang tidak melampaui data (menolak "selalu", sebab-akibat).

Remediasi jika belum: kembali ke satu set data kecil diurutkan bersama; satu diagram dua batang dibaca skalanya; satu pencilan dihapus lalu mean dihitung ulang. Ulangi hanya indikator yang gagal, lalu retest dengan butir paralel. PASS adalah kriteria desain internal, bukan klaim uji siswa.

## 15. Transfer dan panduan jawaban

1. **Waktu perjalanan:** data 8, 10, 10, 12, 15 menit. Mean = 55/5 = 11; median = 10; modus = 10; range = 7. Median dapat mewakili waktu tipikal; jelaskan bahwa konteks dapat memengaruhi pilihan (jika kehabisan waktu penting, nilai maksimum juga diperhatikan).
2. **Peminjaman buku dua kelas:** kelas A 2,3,3,4,4 (mean 3,2; median 3; range 2); kelas B 0,2,3,4,6 (mean 3; median 3; range 6). Pusat mirip, B lebih menyebar menurut range; kesimpulan "kelas A lebih rajin membaca" tidak otomatis — pusat hampir sama.
3. **Anggaran kegiatan:** lima kelompok menghabiskan Rp40 ribu, Rp45 ribu, Rp45 ribu, Rp50 ribu, Rp100 ribu. Mean Rp56 ribu; median Rp45 ribu; nilai Rp100 ribu menaikkan mean (tanpa nilainya, mean = Rp45 ribu). Untuk "pengeluaran tipikal", median lebih mewakili; jelaskan alasannya, bukan sekadar memilih angka.
4. **Survei pilihan klub:** dari 240 siswa, 35% memilih olahraga, 25% sains, sisanya seni. Olahraga 84 siswa; sains 60; seni 40% = 96 siswa. Cek: persentase berjumlah 100% dan 84+60+96 = 240.

## 16. Riset pedagogi dan keputusan desain

Kerangka TKA meminta siswa merumuskan pertanyaan, membaca tabel/diagram, menafsirkan data, menghitung ukuran pemusatan/penyebaran, dan membandingkan kelompok. Tiga contoh resmi sub-elemen Data (No. 26–28; diperiksa langsung pada portal) menunjukkan tiga penekanan: (a) evaluasi pernyataan interpretasi diagram (PG/PGK MCMA) yang menuntut pemeriksaan **seluruh** pasangan data dan gabungan dua sajian; (b) mean terkonteks dengan deviasi bertanda (pemilihan telur agar rata-rata tercapai). Keputusan desain: unit menggunakan satu data yang dibaca dalam beberapa representasi, contoh dua kelompok dengan mean/median sama tetapi range berbeda, latihan evaluasi pernyataan tren, dan masalah mean terkonteks dua arah (nilai hilang; pemilihan agar target tercapai). Ini keputusan desain yang didukung struktur resmi, bukan klaim efektivitas Les Cadas.

## 17. Audit desain

### Strategi (desk review)
Skor 0–2 per dimensi: ketepatan, langkah, efisiensi, jenjang, prasyarat, batas, cek, cakupan (maksimum 16). Uji: data ganjil/genap, frekuensi, pencilan, dua kelompok, grafik, interpretasi.

| Strategi | Skor | Status | Butir uji (rutin; variasi; kontra/batas; transfer) |
|---|---:|---|---|
| Mean total/frekuensi | 16/16 | Layak desain | C1, C3, C7; L8, L20, D20; kontra L16; T2, T4 |
| Mean nilai acuan | 16/16 | Layak dengan syarat tanda | C6, C7; C8, D25; kontra (tanda dibuang) di §8; T3 |
| Median posisi/kumulatif | 16/16 | Layak desain | C1–C3, L7; L21; kontra L15; T1–T2 |
| Modus frekuensi | 16/16 | Layak desain | C1–C3; L3, L6, L17 (seri/tanpa modus); kontra L17-B; T1 |
| Range dan perbandingan pusat/sebaran | 15/16 | Layak dengan batas range | C5, L12; L13, L17, L22; kontra L18/D24; T2–T3 |

### Delapan pertanyaan audit
| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP akurat dan terpisah | PASS | Baris matriks Data + batasan penyajian diperiksa langsung; CP dicatat terpisah via rekonsiliasi, bukan kutipan langsung. |
| 2. Definisi mean/median/modus/range tepat | PASS | Definisi + posisi ganjil/genap + frekuensi kumulatif + modus seri/tanpa modus + batas range dua ujung. |
| 3. Representasi tabel dan grafik dibaca akurat | PASS | Keempat bentuk dibaca dengan judul/label/satuan/skala; pernyataan tren diperiksa seluruh pasangan. |
| 4. Semua hitungan/kunci/transfer benar | PASS | Laporan audit yang diserahkan mencatat 134 pemeriksaan matematis lulus. Review LLM sesi ini menemukan uraian pengecoh D20 tidak cocok dengan opsi; stimulus/opsi diperbaiki dan mean berbobot 6,2 diverifikasi ulang. Satu butir draf (D25) sebelumnya juga diperbaiki sebelum finalisasi. |
| 5. Diagnostik dan remediasi adaptif relevan | PASS | Lima prasyarat dengan deteksi miskonsepsi + retest paralel per baris. |
| 6. Perbandingan kelompok tidak melampaui data | PASS | Kesimpulan dibatasi kelompok/periode tercatat; "sama rata-rata ≠ sama sebaran". |
| 7. Cara cepat sahih, terbukti, berbatas | PASS | Bukti mean acuan; kontra-contoh tanda; tabel frekuensi; syarat urut; batas range. |
| 8. Riset proporsional, tanpa klaim uji siswa | PASS | Struktur contoh resmi dipetakan; tanpa klaim efektivitas lokal. |

### Kartu audit 12 komponen
| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | SMP 4.1; inti TKA dan pengayaan dipisah. |
| Peta sumber | PASS | Portal diperiksa langsung (matriks + 3 contoh resmi); CP via rekonsiliasi; status akses dicatat jujur. |
| Kelengkapan | PASS | 8 contoh, 25 latihan/kunci, 4 transfer, strategi, miskonsepsi, kisi-kisi, PASS. |
| Definisi/notasi | PASS | Notasi Σfx/Σf, posisi median, frekuensi kumulatif; stimulus dirender/ditabelkan lengkap. |
| Prosedur | PASS | DITANYAKAN/DIKETAHUI/tiga langkah + cek pada tiap contoh. |
| Prasyarat/diagnostik | PASS | Tabel + jalur adaptif + retest. |
| Naskah guru | PASS | §6 + ucapan guru + pertanyaan pemandu. |
| Batas kompleksitas | PASS | §12 per dimensi dengan status batas resmi jujur. |
| Strategi/alternatif | PASS | §8 + skor §17 dengan pemetaan butir. |
| Variasi soal | PASS | Ganjil/genap, frekuensi, pencilan, dua kelompok, diagram, tren, mean terkonteks, format resmi. |
| Keputusan revisi | PASS | Dirinci pada audit butir 4 dan riwayat. |
| Status/gap | PASS | Tidak ada gap kritis; pengecualian nonkritis akses PDF resmi dicatat. |

## 18. Referensi
1. Pusmendik, Kerangka TKA Matematika SMP (matriks Data dan contoh soal No. 26–28), diperiksa langsung 31 Desember 2026: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. Perka BSKAP Nomor 047/H/AN/2025, Kerangka Asesmen TKA SD/MI dan SMP/MTs: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. Kepka BSKAP 046/H/KR/2025, CP Matematika Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. Utah State Office of Education/Utah Middle School Math Project, Grade 7 Statistics: https://www.uen.org/emedia/resources/MSM/7Ch7Textbook.pdf
5. Pennsylvania Department of Education, Measures of Center and Spread: https://www.pdesas.org/ContentWeb/Content/Content/6142/Lesson
6. Verifikasi mean/median/modus/range/frekuensi/mean-konteks: analisis independen pada naskah ini (skrip verifikasi 134 pemeriksaan).

## Riwayat revisi
- 1.0 — 31 Desember 2026: materi 4.1 diperluas dari ukuran satu kelompok menjadi penyajian, interpretasi, perbandingan kelompok, strategi cepat sahih, latihan, transfer, dan audit.
- 2.1 — 31 Desember 2026: review LLM ulang menemukan uraian pengecoh D20 tidak konsisten (rata-rata kategori 6,0 tidak sesuai dengan opsi A yang tertulis 5). Frekuensi diubah menjadi 4×2, 6×5, 8×3; mean berbobot 6,2, sedangkan rata-rata kategori 6,0 kini menjadi pengecoh B yang jelas. Kunci C dihitung ulang.
- 2.0 — 31 Desember 2026: audit substantif mandiri. Contoh resmi No. 26–28 portal diperiksa langsung dan strukturnya dicerminkan (contoh 6–8: mean acuan bertanda, nilai hilang, pemilihan telur; bagian D: 7 butir PG/PGK termasuk evaluasi pernyataan tren); frekuensi kumulatif untuk median tabel; urutan kerja + pengecekan tren "seluruh pasangan"; diagnostik diperkaya deteksi miskonsepsi + retest per baris; alur enam tahap §30.21 eksplisit; latihan 18 → 25; butir 16 (mean frekuensi) diganti angkanya agar cara salah tidak lagi kebetulan sama dengan kunci; miskonsepsi baru (tren dari dua titik, tanda deviasi); kisi-kisi dengan butir; batas kompleksitas dalam tabel; verifikasi penuh 134 pemeriksaan independen — dua kekeliruan draf ditemukan dan dikoreksi sebelum finalisasi (opsi ganda sah pada butir telur D25 → dirancang ulang; kunci pengecoh No. 20 kebetulan sama dengan kunci → diberi catatan dan butir pembeda di L16). Status: **LULUS AUDIT DESAIN**.

### Cross-audit CA-004 — Konsistensi jalur konsep lintas materi (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik substansi pada sambungan yang diperiksa).
- **Materi pembanding:** SMP 4.2 Peluang.
- **Lokasi yang diperiksa:** §4–§5; frekuensi tabel, ukuran data, mean/median/modus/range.
- **Bukti dan analisis:** Statistika merangkum data dan frekuensi untuk menjawab pertanyaan data; ukuran pemusatan/penyebaran (mean, median, modus, range) tidak disamakan dengan peluang. Frekuensi tabel digunakan sebagai banyak kemunculan dan penyebut total data ketika menghitung ukuran statistik.
- **Keputusan:** Pertahankan perbedaan ukuran statistik dari probabilitas kejadian.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan agar sambungan konsep dan batas cakupan dapat ditelusuri.
- **Verifikasi:** pembacaan silang definisi, syarat, notasi, dan contoh representatif pada dokumen materi final di branch `main`; tidak mengklaim menjalankan ulang seluruh skrip hitung eksternal.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — bukan acceptance final.
- Contoh 1–8 diperiksa terarah: mean 7,6; median tabel frekuensi 75; mean kelompok 9,6; telur tambahan besar+sedang. Latihan 7–18 dan PG/PGK 19–25 diperiksa khusus pada mean berfrekuensi, median genap, tie tren, dan opsi D25; hasil konsisten dengan revisi 2.1. Belum merupakan penghitungan ulang menyeluruh setiap butir.
- **Batas:** butir yang tidak disebut eksplisit belum boleh dianggap dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 8 contoh kerja; 25 latihan dengan 25 entri kunci; 5 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–25; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
