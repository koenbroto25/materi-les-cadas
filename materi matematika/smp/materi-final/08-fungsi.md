# SMP 2.5 — Fungsi

> **Status: LULUS AUDIT DESAIN — revisi 1.0, 30 Desember 2026.** Semua soal merupakan simulasi Les Cadas, bukan soal resmi TKA. Status ini adalah desk audit dan verifikasi matematis, bukan klaim telah diuji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Aljabar, sub-elemen Fungsi:** relasi dan fungsi (domain, kodomain, range), serta penyajiannya. Matriks TKA menempatkan kompetensi pada level pengetahuan/pemahaman, aplikasi, dan penalaran.

| Lapisan | Sumber | Fungsi |
|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP; Perka BSKAP 047/H/AN/2025 | Menetapkan relasi/fungsi, domain-kodomain-range, dan penyajian |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Mengontekstualkan representasi diagram panah, tabel, pasangan berurutan, grafik, dan pengenalan fungsi linear/nonlinear |
| Pedagogi | IES/REL Algebra Toolkit | Membandingkan representasi dan menjelaskan hubungan input-output |
| Desain internal | Diagnostik, PASS, jumlah latihan, jalur remediasi | Keputusan Les Cadas, bukan standar resmi |

**Pemisahan batas:** matriks TKA secara eksplisit menyebut relasi dan fungsi, domain, kodomain, range, serta penyajian. CP Fase D memperinci representasi diagram panah, tabel, pasangan berurutan, grafik dan membedakan beberapa fungsi non-linear dari fungsi linear secara grafik. Bab inti ini mengajarkan representasi dan pengenalan aturan sederhana. Analisis fungsi kuadrat, invers, komposisi, dan fungsi rasional tidak dijadikan inti.

Catatan sumber HTML: bagian 2.5 hanya muncul sebagai judul “Fungsi”; tidak ditemukan uraian, contoh, atau latihan yang dapat dipertahankan. Materi ini dibangun sebagai unit mandiri.

## 2. Tujuan belajar

Siswa dapat:
1. menjelaskan relasi sebagai hubungan antara dua himpunan;
2. membedakan relasi dan fungsi;
3. menentukan domain, kodomain, dan range;
4. memeriksa apakah setiap input memiliki tepat satu output;
5. menyajikan relasi/fungsi dalam diagram panah, tabel, pasangan berurutan, aturan input-output, dan grafik sederhana;
6. menghitung nilai fungsi untuk input yang termasuk domain;
7. menafsirkan fungsi dalam konteks dan memilih representasi yang sesuai.

**Janji belajar:** fungsi adalah aturan yang memasangkan setiap input dengan tepat satu output. Output boleh sama untuk beberapa input.

## 3. Prasyarat dan diagnostik masuk adaptif

Prasyarat adalah bantuan sesuai kebutuhan, bukan kewajiban semua siswa.

| Prasyarat | Kegunaan | Diagnostik | Bukti siap | Bantuan |
|---|---|---|---|---|
| P3 variabel/substitusi | Menghitung output dari aturan | Jika x=3, hitung 2x+1 | 7 | Micro-lesson variabel |
| P5 koordinat/pasangan | Membaca pasangan dan grafik | Pada (2,5), sebut x dan y | x=2, y=5 | Sumbu dan pasangan berurutan |
| Himpunan/anggota | Memahami domain dan kodomain | Jika A={1,2}, apakah 2 anggota A? | Ya | Kartu himpunan |
| Operasi bilangan dasar | Menghitung output | 3×4+1 | 13 | Operasi bertahap |
| Membaca tabel | Mengambil input-output | Baris x=2, y=5 | (2,5) | Telusuri baris/kolom |

**Jalur adaptif:**
- **SIAP:** kompetensi yang dibutuhkan sudah dikuasai; lanjut ke relasi dan fungsi.
- **HAMPIR SIAP:** satu celah kecil; beri micro-lesson dan satu atau dua soal paralel.
- **PERLU PEMATANGAN:** remediasi hanya pada prasyarat yang gagal, lalu retest.

Retest paralel: jika x=4 hitung x+3; tentukan koordinat pada (−1,2); identifikasi anggota {a,b,c}; hitung 2×5; baca output dari tabel x=3, y=8. Jangan meminta siswa mengulang seluruh bab aljabar jika hanya satu prasyarat yang belum siap.

## 4. Memahami relasi dan fungsi

### 4.1 Relasi

Relasi adalah hubungan yang memasangkan anggota suatu himpunan dengan anggota himpunan lain. Contoh: himpunan A berisi siswa, himpunan B berisi nomor sepatu, dan relasi menghubungkan setiap siswa dengan nomor sepatunya.

### 4.2 Fungsi

Fungsi adalah relasi khusus: **setiap anggota domain harus dipasangkan dengan tepat satu anggota kodomain**.

- Satu input tidak boleh memiliki dua output berbeda.
- Dua input berbeda boleh memiliki output yang sama.
- Tidak harus semua anggota kodomain mendapat pasangan dari domain.

### 4.3 Domain, kodomain, dan range

Misalkan A={1,2,3} dan B={2,4,6,8}. Relasi memasangkan 1→2, 2→4, 3→6.

- **Domain:** himpunan input, yaitu {1,2,3}.
- **Kodomain:** himpunan tujuan output yang ditetapkan, yaitu {2,4,6,8}.
- **Range:** output yang benar-benar muncul, yaitu {2,4,6}.

Range merupakan bagian dari kodomain. Angka 8 ada di kodomain, tetapi bukan range karena tidak menerima panah.

### 4.4 Lima cara menyajikan fungsi

1. **Diagram panah:** memperlihatkan input dan output.
2. **Tabel:** memasangkan setiap nilai input dengan output.
3. **Himpunan pasangan berurutan:** menulis pasangan (input, output).
4. **Aturan/rumus:** misalnya f(x)=2x+1.
5. **Grafik:** menampilkan pasangan sebagai titik (x,y) pada bidang koordinat.

Kelima bentuk harus menceritakan hubungan yang sama. Perhatikan urutan pasangan: (x,y), bukan (y,x).

### 4.5 Cara memeriksa apakah relasi merupakan fungsi

- Pada diagram panah: setiap input harus memiliki tepat satu panah keluar.
- Pada tabel/pasangan berurutan: input yang sama tidak boleh mempunyai output berbeda.
- Pada grafik: setiap garis vertikal paling banyak memotong grafik di satu titik. Ini disebut uji garis vertikal.

Contoh: {(1,2),(2,4),(3,4)} merupakan fungsi. Output 4 boleh muncul dua kali. Namun {(1,2),(1,3),(2,4)} bukan fungsi karena input 1 mempunyai dua output.

### 4.6 Aturan fungsi dan domain

Jika f(x)=2x+1, maka:
- f(0)=2(0)+1=1;
- f(2)=2(2)+1=5.

Jika domain ditetapkan {0,1,2}, jangan menghitung atau memasukkan input lain sebagai anggota domain. Dalam konteks jumlah barang, domain biasanya bilangan cacah yang sesuai cerita, bukan seluruh bilangan real.

## 5. Naskah guru dan pertanyaan pemandu

“Bayangkan mesin sederhana. Kita masukkan satu nilai, mesin mengikuti aturan, lalu menghasilkan satu nilai keluaran. Untuk disebut fungsi, setiap input harus memiliki satu hasil yang pasti. Dua input boleh menghasilkan hasil yang sama, seperti dua siswa yang kebetulan memiliki ukuran sepatu sama.”

Pertanyaan pemandu:
- Apa yang menjadi input dan output?
- Apakah setiap input memiliki tepat satu output?
- Mengapa output boleh berulang?
- Apa bedanya kodomain dan range?
- Apakah tabel, diagram panah, dan pasangan berurutan menunjukkan hubungan yang sama?
- Apakah domain cerita mengizinkan nilai negatif atau pecahan?

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Menentukan domain, kodomain, dan range

Diberikan A={1,2,3}, B={2,4,6,8}, dengan panah 1→2, 2→4, 3→6.

**DITANYAKAN:** tentukan domain, kodomain, dan range.  
**DIKETAHUI:** himpunan A, B, dan tiga pasangan panah.

1. **Siapkan:** bedakan himpunan input, himpunan tujuan, dan output yang benar-benar muncul.
2. **Kerjakan:** domain={1,2,3}; kodomain={2,4,6,8}; output yang muncul={2,4,6}.
3. **Selesaikan:** range={2,4,6}. Angka 8 tetap anggota kodomain, tetapi bukan range.

**Cek:** setiap output range harus muncul pada salah satu panah.

### Contoh 2 — Memeriksa relasi sebagai fungsi

Relasi R={(1,3),(2,4),(3,5)}.

**DITANYAKAN:** apakah R merupakan fungsi dari input ke output?  
**DIKETAHUI:** input 1, 2, 3 masing-masing muncul satu kali.

1. **Siapkan:** periksa apakah ada input yang dipasangkan dengan lebih dari satu output.
2. **Kerjakan:** 1→3, 2→4, 3→5; setiap input tepat satu output.
3. **Selesaikan:** ya, R merupakan fungsi.

**Cek:** tidak ada input berulang dengan output berbeda.

### Contoh 3 — Output sama tidak membuat relasi gagal menjadi fungsi

Diberikan S={(1,5),(2,5),(3,7)}.

**DITANYAKAN:** apakah S fungsi?  
**DIKETAHUI:** input berbeda dapat mempunyai output sama.

1. **Siapkan:** periksa jumlah output untuk setiap input, bukan jumlah input yang menuju output tertentu.
2. **Kerjakan:** input 1→5; 2→5; 3→7. Setiap input hanya mempunyai satu pasangan.
3. **Selesaikan:** ya, S adalah fungsi. Range={5,7}.

**Cek:** output 5 ditulis satu kali dalam himpunan range walaupun muncul pada dua pasangan.

### Contoh 4 — Menghitung nilai fungsi dari aturan

Diketahui f(x)=3x−2 dengan domain {0,1,2,3}.

**DITANYAKAN:** tentukan tabel input-output dan range.  
**DIKETAHUI:** aturan f(x)=3x−2 dan empat input.

1. **Siapkan:** masukkan setiap anggota domain ke aturan.
2. **Kerjakan:** f(0)=−2; f(1)=1; f(2)=4; f(3)=7.
3. **Selesaikan:** pasangan berurutan {(0,−2),(1,1),(2,4),(3,7)}; range={−2,1,4,7}.

**Cek:** jumlah pasangan sama dengan banyak anggota domain, yaitu empat.

### Contoh 5 — Memodelkan biaya berdasarkan jumlah barang

Biaya layanan tetap Rp2.000 dan biaya setiap barang Rp4.000. Banyak barang n dibatasi pada {0,1,2,3}.

**DITANYAKAN:** tulis fungsi biaya, domain, kodomain yang sesuai, dan range.  
**DIKETAHUI:** biaya tetap Rp2.000 dan biaya per barang Rp4.000.

1. **Siapkan:** total biaya = biaya tetap + biaya setiap barang dikali banyak barang.
2. **Kerjakan:** C(n)=2.000+4.000n. Untuk n=0,1,2,3 diperoleh 2.000; 6.000; 10.000; 14.000.
3. **Selesaikan:** domain={0,1,2,3}; untuk bab ini tetapkan kodomain K={Rp2.000,Rp6.000,Rp10.000,Rp14.000}; range={Rp2.000,Rp6.000,Rp10.000,Rp14.000}.

**Cek:** n adalah jumlah barang, sehingga tidak boleh dipilih −1 atau 1,5 barang pada konteks ini.

### Contoh 6 — Memeriksa grafik dengan uji garis vertikal

Sebuah grafik terdiri atas titik (1,2), (2,3), (3,3), dan (2,5).

**DITANYAKAN:** apakah kumpulan titik itu merupakan grafik fungsi y terhadap x?  
**DIKETAHUI:** ada dua titik dengan x=2, yaitu (2,3) dan (2,5).

1. **Siapkan:** periksa apakah satu nilai x menghasilkan lebih dari satu nilai y.
2. **Kerjakan:** garis vertikal x=2 memotong grafik pada dua titik.
3. **Selesaikan:** bukan fungsi y terhadap x, karena input 2 mempunyai dua output, yaitu 3 dan 5.

**Cek:** hasil sama jika pasangan berurutan diperiksa langsung.

## 7. Strategi cepat setelah PASS

| Strategi | Dasar | Cocok untuk | Batas/kontra-contoh | Pemeriksaan |
|---|---|---|---|---|
| Cek satu input satu output | Definisi fungsi | Diagram panah/pasangan berurutan | Jangan menganggap output berulang sebagai kesalahan | Telusuri setiap input |
| Buat tabel pasangan | Mengorganisasi input-output | Aturan dan data | Tabel tidak boleh menghilangkan anggota domain | Cocokkan semua baris |
| Hitung output unik | Definisi range | Menentukan range | Range bukan seluruh kodomain | Cocokkan output yang benar-benar muncul |
| Uji garis vertikal | Definisi fungsi pada grafik | Grafik relasi x-y | Hanya relevan untuk fungsi y terhadap x | Periksa garis vertikal pada seluruh grafik |

**Head-to-head pada relasi R={(1,3),(2,4),(3,5)}:**
- Diagram panah: telusuri tiga input; masing-masing mempunyai satu panah.
- Tabel/pasangan: periksa input yang berulang; tidak ada input berulang.
- Grafik: plot (1,3),(2,4),(3,5); setiap garis vertikal paling banyak mengenai satu titik.

Ketiga cara memberi keputusan yang sama. Diagram panah mudah memperlihatkan arah pasangan; tabel/pasangan ringkas untuk pemeriksaan; grafik membantu melihat bentuk hubungan. Tidak ada klaim salah satunya selalu lebih cepat untuk semua siswa.

**Kontra-contoh penting:** {(1,2),(1,4),(2,5)} bukan fungsi karena input 1 memiliki dua output. Sebaliknya {(1,2),(2,2),(3,5)} tetap fungsi walaupun output 2 berulang.

## 8. Latihan bertingkat

Semua butir adalah simulasi Les Cadas, bukan soal resmi TKA.

### A. Fondasi
1. A={1,2,3} dipasangkan dengan 1→a, 2→b, 3→c. Tentukan domain.
2. Jika kodomain B={a,b,c,d}, sedangkan panah hanya menuju a,b,c, tentukan range.
3. Apakah {(1,3),(2,4),(3,5)} merupakan fungsi?
4. Apakah {(1,2),(1,3),(2,4)} merupakan fungsi? Jelaskan.
5. Apakah {(1,5),(2,5),(3,7)} merupakan fungsi?
6. Jika f(x)=3x−1, hitung f(2).

### B. Aplikasi
7. Diberikan A={1,2,3}, B={2,4,6,8}, aturan y=2x. Tentukan domain, kodomain, dan range.
8. Diberikan pasangan {(−2,4),(−1,1),(0,0),(1,1)}. Tentukan range.
9. Jika f(x)=2x+3, hitung f(−1), f(0), dan f(2).
10. Apakah {(0,1),(1,1),(2,1)} merupakan fungsi? Apakah setiap output hanya berasal dari satu input? Jelaskan.
11. Apakah {(2,4),(2,6),(3,8)} fungsi dari x ke y? Mengapa?
12. Biaya masuk Rp5.000 ditambah Rp3.000 per wahana. Tulis fungsi biaya untuk n wahana, dengan domain {0,1,2,3}.
13. A={1,2,3}, B={a,b,c,d}, dengan 1→a, 2→a, 3→c. Apakah fungsi tersebut menggunakan seluruh kodomain? Tentukan range.
14. Sebuah grafik mempunyai titik (1,2),(2,3),(3,4). Apakah grafik tersebut fungsi y terhadap x? Gunakan alasan garis vertikal.

### C. Penalaran dan transfer
15. Domain={−2,−1,0,1,2}, aturan f(x)=2x. Tentukan range.
16. Domain={0,1,2}, aturan g(x)=x²+3. Tentukan pasangan berurutan dan range.
17. Sebuah grafik memuat titik (1,2), (1,4), dan (2,3). Apakah grafik itu fungsi y terhadap x? Gunakan uji garis vertikal.
18. Buat contoh relasi yang bukan fungsi dan contoh fungsi yang memiliki dua input dengan output sama. Jelaskan perbedaannya.

## 9. Kunci dan pembahasan

1. {1,2,3}.
2. {a,b,c}; d tidak menjadi range karena tidak menerima panah.
3. Ya; setiap input muncul tepat satu kali.
4. Tidak; input 1 mempunyai dua output, 2 dan 3.
5. Ya; input berbeda boleh memiliki output sama.
6. f(2)=3(2)−1=5.
7. Domain={1,2,3}; kodomain={2,4,6,8}; range={2,4,6}.
8. {0,1,4}; output 1 hanya ditulis satu kali pada himpunan.
9. f(−1)=1; f(0)=3; f(2)=7.
10. Ya, fungsi. Tidak setiap output berasal dari satu input: output 1 berasal dari tiga input berbeda. Hal ini tetap memenuhi definisi fungsi.
11. Bukan fungsi; input 2 memiliki dua output berbeda, 4 dan 6.
12. C(n)=5.000+3.000n; domain={0,1,2,3}; range={5.000,8.000,11.000,14.000} rupiah.
13. Ya, fungsi; tidak menggunakan seluruh kodomain. Range={a,c}.
14. Ya; setiap x berbeda dan garis vertikal tidak memotong lebih dari satu titik.
15. {−4,−2,0,2,4}.
16. {(0,3),(1,4),(2,7)}; range={3,4,7}.
17. Bukan fungsi. Garis vertikal x=1 memotong grafik di dua titik, sehingga input 1 mempunyai dua output, 2 dan 4.
18. Contoh bukan fungsi {(1,2),(1,3)}; contoh fungsi {(1,2),(2,2)}. Pada contoh pertama input 1 punya dua output; contoh kedua tiap input hanya satu output.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Setiap relasi adalah fungsi | Fungsi memiliki syarat ketunggalan output untuk setiap input | Telusuri panah per input |
| Output tidak boleh berulang | Fungsi tidak mensyaratkan satu-satu | Bandingkan {(1,2),(2,2)} |
| Range sama dengan kodomain | Ada anggota kodomain yang mungkin tidak terpakai | Warnai hanya output yang menerima panah |
| Input boleh memiliki dua output | Melanggar definisi fungsi | Contoh {(1,2),(1,3)} |
| Domain selalu semua bilangan real | Konteks dapat membatasi input | Tentukan himpunan input dari cerita |
| f(2) berarti f dikali 2 | Notasi fungsi menyatakan output saat input 2 | Baca “nilai f pada input 2” |
| Urutan pasangan bebas | (x,y) berarti input lalu output | Labeli kolom x dan y |
| Grafik apa pun adalah fungsi | Garis vertikal dapat memotong lebih dari satu titik | Gunakan uji garis vertikal |

## 11. Batas kompleksitas

| Dimensi | Inti TKA | CP Fase D | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Konsep | Relasi dan fungsi, domain/kodomain/range | Relasi dan fungsi | Himpunan kecil dan aturan input-output | Domain lebih kompleks |
| Representasi | Penyajian fungsi | Diagram panah, tabel, pasangan, grafik | Konversi antarrepresentasi sederhana | Representasi gabungan |
| Aturan | Menghitung/menginterpretasi output | Fungsi linear/nonlinear pada grafik | Aturan satu operasi/dua operasi sederhana | Fungsi kuadrat/rasional |
| Sifat | Ketunggalan output | Membandingkan representasi | Fungsi bukan-satu-satu dan range bagian kodomain | Injektif/surjektif sebagai istilah formal |
| Domain | Sesuai konteks | Interpretasi relasi | Bilangan cacah/bulat sederhana | Domain real dengan pembatasan aljabar |

Matriks TKA tidak menetapkan batas maksimum digit, ukuran domain, atau jumlah pasangan secara eksplisit. Rentang kecil pada latihan adalah keputusan desain untuk menonjolkan konsep.

## 12. Kisi-kisi mini

| Indikator | Level kognitif | Bentuk |
|---|---|---|
| Mengidentifikasi relasi dan fungsi | Pemahaman | PG/PGK |
| Menentukan domain, kodomain, range | Pemahaman | Diagram/pasangan |
| Menghitung output dari aturan | Aplikasi | Isian/PG |
| Mengubah tabel ke pasangan/grafik | Aplikasi | Tabel/grafik |
| Mengevaluasi relasi yang bukan fungsi | Penalaran | PGK/uraian |
| Menafsirkan domain dan range konteks | Penalaran | Uraian |

## 13. GERBANG PASS

Siswa siap melanjutkan jika dapat:
- menjelaskan perbedaan relasi dan fungsi;
- menentukan domain, kodomain, dan range;
- mengenali input yang memiliki dua output;
- memahami bahwa output boleh berulang;
- membaca aturan dan menghitung output pada domain yang ditetapkan;
- mengubah satu representasi ke representasi lain dan memeriksa konsistensinya;
- menafsirkan domain/range sesuai konteks.

Kesalahan ketunggalan output atau tertukarnya domain dan range harus diremediasi walaupun skor total tinggi. PASS adalah kriteria desain internal, bukan standar angka resmi atau klaim bahwa siswa nyata telah diuji.

## 14. TRANSFER

1. **Penyewaan sepeda:** biaya awal Rp6.000 dan Rp4.000 per jam. Definisikan fungsi biaya untuk 0 sampai 4 jam. Tentukan domain dan range.
2. **Relasi siswa-kelas:** satu siswa hanya terdaftar pada satu kelas, tetapi satu kelas memiliki banyak siswa. Jelaskan apakah relasi siswa ke kelas merupakan fungsi. Bagaimana jika arah relasi dibalik?
3. **Menganalisis grafik:** buat empat titik yang membentuk fungsi dan satu kumpulan titik yang bukan fungsi. Jelaskan dengan uji garis vertikal.
4. **Rancang sendiri:** buat himpunan domain dan kodomain dengan tiga input; buat fungsi yang tidak memakai semua anggota kodomain dan tentukan range.

## 14.1 Panduan jawaban transfer

1. C(h)=6.000+4.000h; domain={0,1,2,3,4}; range={6.000,10.000,14.000,18.000,22.000} rupiah.
2. Siswa→kelas adalah fungsi jika setiap siswa hanya punya satu kelas pada konteks yang ditetapkan. Kelas→siswa bukan fungsi jika satu kelas memiliki beberapa siswa, karena satu input kelas memiliki banyak output siswa.
3. Contoh fungsi {(0,1),(1,2),(2,3),(3,4)}. Contoh bukan fungsi {(1,2),(1,4),(2,5)} karena x=1 memiliki dua y.
4. Contoh domain={1,2,3}, kodomain={a,b,c,d}, fungsi 1→a, 2→a, 3→c; range={a,c}.

## 15. Riset pedagogi dan keputusan desain

IES/REL Algebra Toolkit menekankan bahwa representasi berbeda (persamaan, grafik, dan konteks) dapat menonjolkan informasi yang berbeda; membandingkan representasi membantu siswa melihat hubungan kuantitas dan struktur. CP Fase D mengharapkan penyajian relasi/fungsi melalui diagram panah, tabel, pasangan berurutan, dan grafik. Karena itu bab ini menggunakan satu hubungan yang sama dalam beberapa bentuk, meminta siswa menjelaskan input-output, dan menguji konsistensi.

Keputusan desain:
- mulai dari mesin input-output dan diagram panah;
- definisi fungsi diperiksa per input sebelum menggunakan notasi f(x);
- tabel/pasangan berurutan dipakai untuk menghindari kesalahan urutan;
- grafik dipakai sebagai representasi dan uji garis vertikal;
- domain konteks dibatasi secara eksplisit, terutama jumlah benda.

Riset ini mendukung pilihan representasi dan pertanyaan guru; tidak membuktikan efektivitas materi Les Cadas. Tidak ada pilot siswa.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain 0–2 per dimensi, maksimum 16; bukan hasil uji siswa.

| Strategi | Benar | Langkah | Efisiensi struktural | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Cek satu input satu output | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Tabel/pasangan berurutan | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Uji garis vertikal | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak dengan batas |

Pemetaan butir: cek input (contoh 2–3, latihan 3–5, 10–11; kontra #4; transfer #2); tabel/pasangan (contoh 4–5, latihan 6–9, 12, 15–16; kontra #17; transfer #1 dan #4); grafik/uji garis vertikal (contoh 6, latihan 14 dan 17; kontra pada contoh 6; transfer #3). Head-to-head pada relasi yang sama ada di §7. Skor menilai desain; waktu, akurasi, retensi, dan transfer empiris **BELUM DIUJI**.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | Relasi/fungsi eksplisit TKA; representasi CP dipisah |
| 2. Definisi dan himpunan | PASS | Domain, kodomain, range, ketunggalan output |
| 3. Verifikasi matematika | PASS | 6 contoh, 18 latihan/kunci, 4 transfer |
| 4. Prasyarat | PASS | P3, P5, himpunan, operasi, tabel |
| 5. Representasi | PASS | Diagram panah, tabel, pasangan, aturan, grafik |
| 6. Batas kompleksitas | PASS | TKA/CP/desain/pengayaan dipisah |
| 7. Strategi cepat | PASS | Cek input, tabel, range, uji garis vertikal |
| 8. Riset pedagogi | PASS | IES/REL dan CP dipakai proporsional |

### 16.3 Kartu audit 12 komponen

| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | SMP 2.5 Fungsi |
| Peta sumber | PASS | TKA, CP, IES/REL |
| Kelengkapan | PASS | Konsep, 6 contoh, 18 latihan/kunci, transfer |
| Definisi/notasi/domain | PASS | Relasi, fungsi, domain, kodomain, range |
| Prosedur | PASS | Diagram, tabel, pasangan, aturan, grafik |
| Prasyarat/diagnostik | PASS | 5 kompetensi dan retest |
| Naskah guru | PASS | §5 |
| Batas kompleksitas | PASS | §11 |
| Strategi/alternatif | PASS | §7 dan head-to-head |
| Variasi soal | PASS | Fondasi, aplikasi, penalaran, transfer |
| Keputusan revisi | PASS | HTML sumber hanya judul; naskah mandiri dibuat |
| Status/gap | PASS | Desk audit selesai; pilot empiris belum dilakukan |

## 17. Catatan batas dan status

- Semua soal adalah simulasi Les Cadas, bukan soal resmi TKA.
- Tidak ada klaim siswa nyata telah PASS atau bahwa metode terbukti paling cepat.
- Belum ada pengukuran waktu, akurasi, retensi, atau transfer empiris.
- HTML sumber tidak diubah. Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/intro

## Riwayat revisi
- 1.0 (30 Desember 2026): dibuat sebagai unit mandiri dari cakupan resmi TKA/CP; diagnostik, contoh, latihan, strategi, transfer, riset, dan audit ditambahkan.
