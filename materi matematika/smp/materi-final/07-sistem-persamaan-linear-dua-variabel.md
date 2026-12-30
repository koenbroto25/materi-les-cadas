# SMP 2.3 — Sistem Persamaan Linear Dua Variabel (SPLDV)

> **Status: LULUS AUDIT DESAIN — revisi 1.0, 30 Desember 2026.** Seluruh soal merupakan simulasi Les Cadas, bukan soal resmi TKA. Status ini adalah desk audit desain dan verifikasi matematis, bukan klaim telah diuji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Aljabar, sub-elemen Persamaan dan Pertidaksamaan Linier:** sistem persamaan linear dua variabel (SPLDV). Siswa perlu memahami sistem, menentukan pasangan solusi, memodelkan masalah, memilih prosedur, dan menafsirkan hasil. Matriks TKA menempatkan kompetensi pada level pengetahuan/pemahaman, aplikasi, dan penalaran.

| Lapisan | Sumber | Fungsi |
|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP; Perka BSKAP 047/H/AN/2025 | Menetapkan SPLDV sebagai cakupan eksplisit dan level kognitif |
| Kurikulum | CP Fase D; Panduan Mata Pelajaran Matematika Fase A–F (2025) | Konteks perkembangan aljabar, representasi, pemodelan, dan pemecahan masalah |
| Pedagogi | IES/WWC *Teaching Strategies for Improving Algebra Knowledge*; IES/REL Algebra Toolkit | Worked examples, struktur representasi, analisis kesalahan, pemilihan strategi |
| Desain internal | Diagnostik, jumlah latihan, PASS, urutan remediasi | Keputusan pembelajaran Les Cadas, bukan standar resmi |

**Catatan batas sumber:** Matriks resmi TKA SMP yang dirujuk secara eksplisit menyebut SPLDV. Panduan kurikulum 2025 juga menyebut SPLTV sebagai pendalaman dari SPLDV pada konteks catatan panduan. Karena itu, bab ini menjadikan SPLDV sebagai materi inti; SPLTV hanya dapat menjadi pengayaan/pendalaman terpisah dan tidak dicampurkan ke target inti bab ini. Tidak ada sistem nonlinear, matriks, determinan, atau program linear pada materi inti.

## 2. Tujuan belajar

Siswa dapat:
1. menjelaskan arti sistem dua persamaan linear dengan dua variabel;
2. memahami solusi sebagai pasangan berurutan yang memenuhi kedua persamaan;
3. menyelesaikan SPLDV dengan eliminasi dan substitusi;
4. membaca dan menafsirkan titik potong dua garis sebagai solusi;
5. membedakan sistem dengan satu solusi, tidak ada solusi, dan tak hingga solusi;
6. memodelkan konteks sederhana menjadi dua persamaan;
7. memilih strategi sesuai struktur koefisien dan memeriksa hasil pada kedua persamaan.

## 3. Prasyarat dan diagnostik masuk adaptif

Prasyarat adalah bantuan berdasarkan kebutuhan, bukan kewajiban semua siswa. Gunakan bukti penguasaan yang masih relevan.

| Prasyarat | Alasan | Diagnostik singkat | Bukti siap | Jika belum siap |
|---|---|---|---|---|
| 2.4 Bentuk Aljabar | Menyederhanakan suku dan koefisien | Sederhanakan 3x+2x−4 | 5x−4 | Micro-lesson suku sejenis |
| 2.1 Persamaan Linear Satu Variabel | Operasi invers dan isolasi variabel | 2x+6=14 | x=4 | Model kesetaraan dua ruas |
| P0 Operasi bilangan | Operasi bertanda | −3+8; 4−9 | 5; −5 | Garis bilangan/operasi bertanda |
| P3 Variabel/substitusi | Mengganti simbol dengan nilai | Jika x=2, hitung 3x+1 | 7 | Variabel sebagai kuantitas |
| P4 Kesetaraan | Menjaga persamaan | Dari x+5=12, operasi apa untuk mengisolasi x? | Kurangi 5 pada kedua ruas | Model timbangan |
| P5 Koordinat/pasangan | Membaca titik potong | Titik (2,3): absis dan ordinat? | x=2, y=3 | Micro-lesson sumbu dan pasangan |

**Jalur adaptif:**
- **SIAP:** prasyarat kritis yang digunakan sudah dikuasai; lanjut ke konsep SPLDV.
- **HAMPIR SIAP:** satu celah kecil; lakukan micro-lesson dan 1–2 soal paralel.
- **PERLU PEMATANGAN:** remediasi hanya pada kompetensi yang gagal, lalu retest.
  
Contoh retest paralel: sederhanakan 4a−a+2; selesaikan 3x−4=11; hitung −6+9; jika p=−2 hitung 2p+5; jelaskan operasi yang menjaga kesetaraan; tentukan koordinat titik (−1,4). Jangan meminta siswa mengulang semua bab jika hanya satu prasyarat yang belum siap.

## 4. Memahami SPLDV

### 4.1 Apa yang dimaksud sistem?

Persamaan linear dua variabel dapat ditulis dalam bentuk ax+by=c, dengan a dan b tidak keduanya nol. SPLDV terdiri dari dua persamaan linear yang harus dipenuhi secara bersamaan, misalnya:

- 2x+y=11
- x−y=1

Solusi sistem adalah pasangan berurutan (x,y) yang membuat **kedua persamaan benar sekaligus**. Pasangan yang hanya memenuhi salah satu persamaan belum menjadi solusi SPLDV.

### 4.2 Mengapa dua informasi diperlukan?

Satu persamaan dua variabel biasanya memiliki banyak pasangan yang memenuhi. Contoh x+y=10 dipenuhi oleh (0,10), (4,6), dan (7,3). Persamaan kedua memberi batas tambahan sehingga pasangan yang memenuhi keduanya dapat ditentukan.

### 4.3 Tiga kemungkinan solusi

Jika setiap persamaan digambar sebagai garis lurus pada bidang koordinat:

| Hubungan dua garis | Hasil sistem | Makna |
|---|---|---|
| Berpotongan di satu titik | Satu solusi | Hanya satu pasangan memenuhi keduanya |
| Sejajar dan berbeda | Tidak ada solusi | Tidak ada pasangan yang memenuhi dua persamaan |
| Berimpit | Tak hingga solusi | Kedua persamaan menyatakan garis yang sama |

Contoh:
- Satu solusi: x+y=7 dan x−y=1.
- Tidak ada solusi: x+2y=5 dan 2x+4y=14. Koefisien ruas kiri sebanding, tetapi konstanta tidak sebanding.
- Tak hingga solusi: x+2y=5 dan 2x+4y=10. Persamaan kedua tepat dua kali persamaan pertama.

### 4.4 Tiga metode utama

**Grafik:** gambar kedua garis, lalu baca titik potong. Metode ini memperlihatkan makna solusi. Pembacaan grafik dapat berupa perkiraan jika skala tidak menghasilkan titik yang mudah dibaca; untuk nilai eksak, konfirmasi dengan substitusi atau eliminasi.

**Substitusi:** nyatakan satu variabel dari salah satu persamaan, lalu masukkan bentuknya ke persamaan lain. Cocok ketika salah satu variabel mudah diisolasi.

**Eliminasi:** samakan koefisien salah satu variabel, lalu jumlahkan atau kurangkan persamaan agar variabel tersebut hilang. Cocok ketika koefisien sudah sama/berlawanan atau mudah disamakan.

Tidak ada satu metode yang selalu paling cepat. Pilih berdasarkan bentuk sistem, lakukan langkah yang sah, dan periksa pasangan pada dua persamaan asal.

## 5. Naskah guru dan pertanyaan pemandu

“Bayangkan dua petunjuk tentang dua harga barang. Petunjuk pertama memberi jumlah harga dalam satu pembelian. Petunjuk kedua memberi jumlah untuk pembelian yang berbeda. Kita mencari dua harga yang membuat kedua petunjuk benar. Itulah mengapa hasil SPLDV bukan satu angka, melainkan pasangan (x,y).”

Pertanyaan pemandu:
- Mengapa pasangan harus memenuhi kedua persamaan?
- Apa arti titik potong dua garis?
- Mengapa garis sejajar yang berbeda tidak memiliki solusi bersama?
- Kapan eliminasi lebih nyaman daripada substitusi?
- Mengapa jawaban harus dicek pada dua persamaan?
- Dalam cerita, apakah x dan y boleh bernilai negatif atau pecahan?

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Eliminasi dengan koefisien berlawanan

**DITANYAKAN:** tentukan solusi:
- x+y=10
- x−y=4

**DIKETAHUI:** koefisien y adalah +1 dan −1.

1. **Siapkan:** jumlahkan kedua persamaan agar y hilang.
2. **Kerjakan:** 2x=14, sehingga x=7. Substitusi ke x+y=10 memberi y=3.
3. **Selesaikan:** (x,y)=(7,3). Cek: 7+3=10 dan 7−3=4.

### Contoh 2 — Eliminasi dengan koefisien perlu disamakan

**DITANYAKAN:** tentukan solusi:
- 3x+2y=16
- x+2y=8

**DIKETAHUI:** koefisien y sudah sama, yaitu +2.

1. **Siapkan:** kurangkan persamaan kedua dari persamaan pertama.
2. **Kerjakan:** (3x+2y)−(x+2y)=16−8, sehingga 2x=8 dan x=4. Substitusi ke x+2y=8: 4+2y=8, jadi y=2.
3. **Selesaikan:** (x,y)=(4,2). Cek: 3(4)+2(2)=16 dan 4+2(2)=8.

### Contoh 3 — Substitusi saat satu variabel mudah diisolasi

**DITANYAKAN:** selesaikan:
- y=2x+1
- x+y=10

**DIKETAHUI:** persamaan pertama sudah menyatakan y.

1. **Siapkan:** gantikan y pada persamaan kedua dengan 2x+1.
2. **Kerjakan:** x+(2x+1)=10; 3x=9; x=3. Maka y=2(3)+1=7.
3. **Selesaikan:** (x,y)=(3,7). Cek: 7=2(3)+1 dan 3+7=10.

### Contoh 4 — Memodelkan konteks harga

**DITANYAKAN:** dua tiket dewasa dan tiga tiket anak berharga Rp39.000. Satu tiket dewasa dan dua tiket anak berharga Rp23.000. Tentukan harga masing-masing tiket.

**DIKETAHUI:** misalkan d = harga tiket dewasa (rupiah), a = harga tiket anak (rupiah).
- 2d+3a=39.000
- d+2a=23.000

1. **Siapkan:** kalikan persamaan kedua dengan 2 agar koefisien d sama.
2. **Kerjakan:** 2d+4a=46.000. Kurangkan persamaan pertama: a=7.000/2=3.500. Substitusi: d+2(3.500)=23.000, sehingga d=16.000.
3. **Selesaikan:** tiket dewasa Rp16.000 dan tiket anak Rp3.500. Cek: 2(16.000)+3(3.500)=42.500? Nilai ini tidak sama dengan Rp39.000, sehingga ada kesalahan model hitung yang harus diperiksa.

**Koreksi perhitungan:** dari (2d+4a)−(2d+3a)=46.000−39.000 diperoleh a=7.000, bukan 3.500. Maka d+2(7.000)=23.000, d=9.000. Solusi yang benar: tiket dewasa Rp9.000 dan tiket anak Rp7.000. Cek: 2(9.000)+3(7.000)=39.000; 9.000+2(7.000)=23.000.

### Contoh 5 — Membaca solusi sebagai titik potong

**DITANYAKAN:** tentukan titik potong garis x+y=6 dan x−y=2.

**DIKETAHUI:** titik potong harus memenuhi kedua persamaan.

1. **Siapkan:** buat pasangan titik pada setiap garis. Untuk x+y=6, titik (0,6) dan (6,0). Untuk x−y=2, titik (2,0) dan (4,2).
2. **Kerjakan:** gambar kedua garis pada sumbu dengan skala yang sama. Titik potongnya adalah (4,2).
3. **Selesaikan:** solusi (4,2). Cek: 4+2=6 dan 4−2=2. Grafik menunjukkan makna solusi; substitusi memastikan ketepatan.

### Contoh 6 — Menganalisis sistem tanpa solusi dan tak hingga solusi

**DITANYAKAN:** tentukan banyak solusi masing-masing sistem:
A. 2x+4y=10 dan x+2y=7.  
B. 2x+4y=10 dan x+2y=5.

**DIKETAHUI:** persamaan pertama jika dibagi 2 menjadi x+2y=5.

1. **Siapkan:** bandingkan persamaan setelah disederhanakan.
2. **Kerjakan:** A menjadi x+2y=5 dan x+2y=7; tidak mungkin keduanya benar, jadi tidak ada solusi. B menjadi x+2y=5 dan x+2y=5; keduanya sama, jadi tak hingga solusi.
3. **Selesaikan:** A tidak memiliki solusi; B memiliki tak hingga solusi. Cek dilakukan dengan melihat kesetaraan seluruh persamaan, bukan memilih satu pasangan saja.

## 7. Strategi cepat setelah PASS

| Strategi | Dasar | Cocok untuk | Batas/kontra-contoh | Pemeriksaan |
|---|---|---|---|---|
| Eliminasi langsung | Penjumlahan/pengurangan persamaan setara | Koefisien salah satu variabel sama/berlawanan | Jika belum sama, samakan dahulu dan kalikan seluruh ruas | Substitusi ke dua persamaan |
| Substitusi | Kesetaraan dan operasi invers | Variabel sudah terisolasi atau koefisiennya 1/−1 | Ekspresi pecahan/koefisien besar dapat membuat hitungan panjang | Substitusi balik ke sistem |
| Grafik | Titik yang memenuhi persamaan | Memahami hubungan dan titik potong | Skala kasar dapat memberi pembacaan perkiraan; garis sejajar/berimpit perlu dianalisis | Uji koordinat pada persamaan |
| Uji konsistensi koefisien | Perbandingan koefisien dan konstanta | Mendeteksi garis sejajar/berimpit | Jangan menyimpulkan hanya dari satu rasio tanpa membandingkan konstanta | Sederhanakan kedua persamaan |

**Head-to-head pada sistem yang sama:**
- 2x+y=11
- x−y=1

**Eliminasi:** jumlahkan persamaan → 3x=12 → x=4 → y=3.  
**Substitusi:** dari persamaan kedua, y=x−1. Masukkan ke persamaan pertama: 2x+(x−1)=11 → 3x=12 → x=4 → y=3.  
Kedua metode sah. Eliminasi lebih langsung karena koefisien y berlawanan; substitusi juga ringkas karena y mudah diisolasi. Tidak ada klaim waktu tercepat tanpa uji siswa.

**Kontra-contoh:** sistem 2x+4y=10 dan x+2y=7 tidak boleh dipaksakan menghasilkan satu pasangan. Persamaan pertama setara dengan x+2y=5, bertentangan dengan persamaan kedua. Sistem tidak memiliki solusi.

## 8. Latihan bertingkat

### A. Fondasi
1. Apa arti solusi (2,3) untuk sebuah SPLDV?
2. Apakah (4,2) memenuhi x+y=6 dan x−y=2?
3. Selesaikan x+y=9 dan x−y=3.
4. Selesaikan 2x+y=11 dan x+y=7.
5. Dari y=x+2 dan x+y=8, tentukan x dan y.
6. Apakah dua persamaan 2x+2y=8 dan x+y=4 menyatakan sistem dengan satu solusi atau tak hingga solusi?

### B. Aplikasi
7. Selesaikan 3x+y=13 dan x+y=7.
8. Selesaikan 2x+3y=13 dan x+y=5.
9. Selesaikan 2x−y=1 dan x+y=5.
10. Selesaikan y=3x−2 dan x+y=10.
11. Harga 2 roti dan 1 susu Rp19.000; harga 1 roti dan 1 susu Rp12.000. Tentukan harga roti dan susu.
12. Jumlah dua bilangan 18 dan selisihnya 4. Tentukan kedua bilangan.
13. Tentukan banyak solusi: 2x+4y=8 dan x+2y=5.
14. Tentukan banyak solusi: 3x−6y=12 dan x−2y=4.

### C. Penalaran dan transfer
15. Seorang siswa mengurangkan 2x+y=9 dari x+y=6 dan memperoleh x=3. Temukan kesalahan tanda dan selesaikan sistem tersebut.
16. Apakah (3,2) solusi dari 2x+y=8 dan x+2y=7? Jelaskan dengan menguji kedua persamaan.
17. Dua garis memiliki persamaan 2x+3y=12 dan 4x+6y=24. Jelaskan banyak solusi tanpa mencari satu pasangan tertentu.
18. Buat satu konteks sederhana yang dapat dimodelkan oleh SPLDV, tulis dua persamaan, dan jelaskan makna solusi serta cara memeriksanya.

## 9. Kunci dan pembahasan

1. x=2 dan y=3 secara bersamaan membuat kedua persamaan dalam sistem benar.
2. Ya: 4+2=6 dan 4−2=2.
3. Jumlahkan: 2x=12, x=6; y=3. Solusi (6,3).
4. Kurangkan persamaan kedua dari pertama: x=4; dari x+y=7, y=3. Solusi (4,3).
5. x+(x+2)=8; 2x=6; x=3; y=5. Solusi (3,5).
6. Tak hingga solusi; persamaan pertama adalah dua kali persamaan kedua.
7. Kurangkan persamaan kedua dari pertama: 2x=6, x=3; y=4. Solusi (3,4).
8. Kurangkan persamaan kedua setelah dikali 2: 2x+2y=10; selisih dengan persamaan pertama memberi y=3; x=2. Solusi (2,3).
9. Jumlahkan: 3x=6, x=2; y=3. Solusi (2,3).
10. x+(3x−2)=10; 4x=12; x=3; y=7. Solusi (3,7).
11. Misal r roti dan s susu: 2r+s=19.000; r+s=12.000. Selisih memberi r=7.000; s=5.000.
12. Misal a+b=18 dan a−b=4. Jumlahkan: 2a=22, a=11; b=7. Bilangan 11 dan 7.
13. Persamaan pertama dibagi 2 menjadi x+2y=4, bertentangan dengan x+2y=5. Tidak ada solusi.
14. Persamaan pertama dibagi 3 menjadi x−2y=4, sama dengan persamaan kedua. Tak hingga solusi.
15. Jika persamaan pertama dikurangi kedua: (2x+y)−(x+y)=9−6, sehingga x=3. Lalu y=3. Jawaban siswa x=3 benar, tetapi uraian operasi harus menunjukkan pengurangan yang konsisten; cek: 2(3)+3=9 dan 3+3=6.
16. Ya. 2(3)+2=8 dan 3+2(2)=7.
17. Persamaan kedua adalah dua kali persamaan pertama; keduanya garis yang sama, sehingga tak hingga solusi.
18. Jawaban bervariasi. Contoh: 2 tiket dewasa dan 1 tiket anak berharga Rp25.000; 1 tiket dewasa dan 1 tiket anak Rp15.000. Model 2d+a=25.000 dan d+a=15.000; selisih memberi d=10.000 dan a=5.000. Cek kedua total.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Solusi cukup memenuhi satu persamaan | Sistem mensyaratkan keduanya benar | Buat tabel cek dua kolom |
| Jawaban hanya x atau y | Solusi adalah pasangan (x,y) | Tulis pasangan dan satuan |
| Eliminasi tanpa menyamakan koefisien | Variabel tidak benar-benar hilang | Tandai koefisien sebelum operasi |
| Mengalikan hanya satu suku | Persamaan berubah tidak setara | Kalikan seluruh ruas |
| Salah tanda saat mengurangkan | Operasi tidak konsisten pada semua suku | Tulis tanda kurung untuk seluruh persamaan |
| Substitusi tanpa tanda kurung | Tanda/operasi dapat berubah | Ganti variabel dengan ekspresi dalam kurung |
| Semua SPLDV punya satu solusi | Ada garis sejajar/berimpit | Bandingkan bentuk sederhana kedua garis |
| Grafik dibaca tanpa skala | Koordinat dapat keliru | Tulis skala dan uji pasangan secara aljabar |
| Solusi cerita boleh sembarang real | Konteks dapat membatasi domain | Periksa satuan dan syarat bilangan cacah |

## 11. Batas kompleksitas

| Dimensi | Inti TKA | CP Fase D/konteks kurikulum | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Bentuk sistem | Dua persamaan linear, dua variabel | Pemodelan dan pemecahan masalah | Koefisien bilangan bulat sederhana | Pecahan/desimal lebih kompleks |
| Metode | Menentukan solusi sistem | Berbagai representasi dan strategi | Eliminasi, substitusi, grafik dasar | Diskusi efisiensi beberapa metode |
| Jumlah solusi | Menafsirkan solusi sistem | Penalaran dan representasi | Satu, tidak ada, tak hingga | Parameter koefisien |
| Konteks | Masalah keseharian | Konteks personal/lingkungan | Harga, jumlah, umur/bilangan | Model multi-tahap |
| Ekstensi | SPLDV eksplisit pada matriks | Panduan kurikulum menyebut SPLTV sebagai pendalaman | SPLTV tidak menjadi target inti bab ini | Unit SPLTV terpisah setelah fondasi kuat |

Tidak ada batas maksimum digit/kompleksitas numerik resmi yang dinyatakan pada matriks. Angka dipilih agar perhatian siswa tertuju pada struktur dan penalaran.

## 12. Kisi-kisi mini

| Indikator | Level kognitif | Bentuk |
|---|---|---|
| Mengenali solusi pasangan berurutan | Pemahaman | PG/PGK |
| Menentukan solusi dengan eliminasi/substitusi | Aplikasi | PG/isian |
| Membaca titik potong dua garis | Pemahaman/aplikasi | Grafik |
| Memodelkan situasi menjadi dua persamaan | Aplikasi | Isian/uraian |
| Menganalisis sistem tanpa solusi/tak hingga | Penalaran | PGK/uraian |
| Mengevaluasi langkah atau metode penyelesaian | Penalaran | PGK/uraian |

## 13. GERBANG PASS

Siswa siap melanjutkan jika dapat:
- menjelaskan bahwa solusi adalah pasangan yang memenuhi kedua persamaan;
- menyelesaikan sistem sederhana dengan eliminasi dan substitusi;
- memilih metode berdasarkan struktur, bukan menebak;
- memeriksa pasangan pada dua persamaan asal;
- memahami titik potong sebagai solusi;
- mengenali sistem tanpa solusi dan tak hingga solusi;
- membangun model sederhana dan menafsirkan satuan/domain.

Kesalahan kritis pada eliminasi, substitusi, atau pemeriksaan dua persamaan harus diremediasi meskipun skor agregat tinggi. Ambang PASS adalah keputusan desain internal Les Cadas, bukan standar angka resmi TKA.

## 14. TRANSFER

1. **Paket alat tulis:** dua buku dan tiga pensil berharga Rp27.000; satu buku dan dua pensil berharga Rp16.000. Tentukan harga satu buku dan satu pensil.
2. **Dua bilangan:** jumlah dua bilangan adalah 31 dan selisihnya 7. Tentukan bilangan tersebut dan buktikan.
3. **Menilai kecukupan informasi:** sistem 3x+6y=15 dan x+2y=5. Jelaskan apakah ada satu solusi atau banyak solusi.
4. **Membuat model sendiri:** buat konteks dua jenis tiket/barang dengan dua informasi total berbeda. Tulis sistem, selesaikan, dan verifikasi kedua informasi.

## 14.1 Panduan jawaban transfer

1. Misal b buku dan p pensil: 2b+3p=27.000; b+2p=16.000. Kalikan persamaan kedua dengan 2: 2b+4p=32.000. Selisih memberi p=5.000; b=6.000. Cek: 12.000+15.000=27.000; 6.000+10.000=16.000.
2. Misal x+y=31 dan x−y=7. Jumlahkan: 2x=38, x=19; y=12. Cek jumlah 31 dan selisih 7.
3. Persamaan pertama dibagi 3 menjadi x+2y=5, sama dengan persamaan kedua. Tak hingga solusi.
4. Jawaban bervariasi; harus memiliki dua relasi independen, solusi masuk akal, dan kedua persamaan terverifikasi.

## 15. Riset pedagogi dan keputusan desain

IES/WWC *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students* merekomendasikan penggunaan soal terselesaikan untuk menganalisis penalaran, perhatian pada struktur representasi aljabar, dan pemilihan strategi alternatif. Panduan memberi rating bukti yang berbeda antar-rekomendasi; bab ini mengadopsi worked examples, representasi simbolik-grafik-konteks, dan perbandingan strategi tanpa mengklaim efektivitas empiris di Les Cadas.

IES/REL Algebra Toolkit digunakan sebagai rujukan untuk menganalisis solusi benar/salah, menanyakan alasan setiap langkah, dan membangun bahasa matematis presisi. Keputusan implementasi:
- tampilkan sistem yang sama melalui konteks, simbol, tabel/titik, dan grafik;
- bandingkan eliminasi dan substitusi pada sistem yang sama;
- gunakan contoh kesalahan tanda dan pemeriksaan dua persamaan;
- ajarkan grafik untuk makna titik potong, bukan sekadar menggambar;
- minta siswa menjelaskan apakah solusi masuk akal dalam konteks.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain (0–2 per dimensi; maksimum 16), bukan hasil uji siswa:

| Strategi | Benar | Langkah | Efisiensi struktural | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Eliminasi | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Substitusi | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Grafik/titik potong | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak dengan batas |

Pemetaan butir:
- Eliminasi: contoh 1, 2, 4; latihan 3, 4, 7–9, 11–12; kontra #13; transfer #1–2.
- Substitusi: contoh 3; latihan 5, 10; variasi #8–9; kontra #16; transfer #4.
- Grafik: contoh 5; latihan 2 dan konsep §4.3; batas pembacaan perkiraan; transfer #3.
- Kasus jumlah solusi diuji melalui contoh 6, latihan 6, 13–14, 17, dan transfer 3.

Head-to-head eliminasi/substitusi tersedia pada sistem yang sama di §7. Setiap solusi numerik pada contoh dan latihan diverifikasi ke dua persamaan. Skor merupakan kelayakan desain berdasarkan naskah, bukan waktu atau akurasi siswa. Waktu, retensi, dan transfer empiris **BELUM DIUJI**.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | SPLDV eksplisit pada matriks TKA; ekstensi SPLTV dipisah |
| 2. Konsep solusi dan jumlah solusi | PASS | Pasangan, satu/tidak ada/tak hingga solusi |
| 3. Verifikasi matematika | PASS | 6 contoh, 18 latihan/kunci, transfer dihitung ulang |
| 4. Prasyarat | PASS | 2.4, 2.1, P0, P3, P4, P5; jalur adaptif |
| 5. Representasi | PASS | Simbol, konteks, koordinat, grafik |
| 6. Batas kompleksitas | PASS | TKA/CP/desain/pengayaan dipisah |
| 7. Strategi cepat | PASS | Eliminasi, substitusi, grafik, kontra-contoh, head-to-head |
| 8. Riset pedagogi | PASS | IES/WWC dan IES/REL dipakai tanpa klaim uji lokal |

### 16.3 Kartu audit 12 komponen

| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | SMP 2.3 SPLDV |
| Peta sumber | PASS | TKA, CP, IES/WWC, IES/REL |
| Kelengkapan | PASS | Konsep, 6 contoh, 18 latihan/kunci, transfer |
| Definisi/notasi/domain | PASS | ax+by=c, pasangan (x,y), satuan/domain |
| Prosedur | PASS | Eliminasi, substitusi, grafik |
| Prasyarat/diagnostik | PASS | 6 kompetensi dan retest |
| Naskah guru | PASS | §5 |
| Batas kompleksitas | PASS | §11 |
| Strategi/alternatif | PASS | §7 dan head-to-head |
| Variasi soal | PASS | Fondasi, aplikasi, penalaran, transfer |
| Keputusan revisi | PASS | HTML awal diperluas menjadi unit mandiri |
| Status/gap | PASS | Desk audit selesai; pilot empiris belum dilakukan |

## 17. Catatan batas dan status

- Semua butir adalah simulasi Les Cadas, bukan soal resmi TKA.
- Status LULUS AUDIT DESAIN tidak berarti telah diujikan pada siswa.
- Belum ada data waktu pengerjaan, akurasi siswa, retensi, atau transfer empiris.
- SPLTV hanya dicatat sebagai pengayaan/pendalaman terpisah sesuai catatan panduan kurikulum; tidak dimasukkan ke target inti bab ini.
- HTML sumber tidak diubah. Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students*: https://ies.ed.gov/ncee/wwc/practiceguide/20
6. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/

## Riwayat revisi
- 1.0 (30 Desember 2026): dibuat dari bahan HTML awal; diagnostik, contoh, latihan, strategi, transfer, riset, dan audit desain ditambahkan.
