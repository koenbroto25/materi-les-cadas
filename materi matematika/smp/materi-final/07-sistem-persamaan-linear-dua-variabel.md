# SMP 2.3 — Sistem Persamaan Linear Dua Variabel (SPLDV)

> **Status: LULUS AUDIT DESAIN — revisi 2.1, 31 Desember 2026.** Seluruh soal merupakan simulasi Les Cadas, bukan soal resmi TKA. Status ini adalah hasil desk audit desain dan pemeriksaan matematis terarah; laporan audit eksternal menyatakan 57 pemeriksaan lulus, bukan klaim uji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Aljabar, sub-elemen Persamaan dan Pertidaksamaan Linier:** sistem persamaan linear dua variabel (SPLDV). Matriks pada salinan Perka BSKAP 047/H/AN/2025 diperiksa ulang verbatim pada 31 Desember 2026; cakupan sub-elemen berbunyi: persamaan linear satu variabel; pertidaksamaan linear satu variabel; sistem persamaan linear dua variabel — dengan kompetensi “memahami, mengaplikasikan, dan bernalar yang lebih tinggi”. Contoh soal resmi TKA SMP untuk sub-elemen ini ditampilkan sebagai **No. 14** pada portal Pusmendik dan berformat **PGK Kategori** (pernyataan Benar/Salah dinilai satu per satu), dengan struktur “diketahui solusi (x, y), nilaikan pernyataan tentang parameter”. Portal yang diperiksa tidak menampilkan level kognitif butir secara terpisah, sehingga materi tidak menambahkan label level yang tidak terverifikasi. Format resmi itu disimulasikan pada tier D latihan ini.

| Lapisan | Sumber | Fungsi |
|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP (diperiksa 31 Desember 2026); Perka BSKAP 047/H/AN/2025 (salinan PDF diperiksa verbatim) | Menetapkan SPLDV sebagai cakupan eksplisit, level kognitif, dan format soal resmi |
| Kurikulum | CP Fase D (Kepka BSKAP 046/H/KR/2025); Panduan Mata Pelajaran Matematika Fase A–F (2025) | Konteks perkembangan aljabar, representasi, pemodelan, dan pemecahan masalah |
| Pedagogi | IES/WWC *Teaching Strategies for Improving Algebra Knowledge* (2015, rev. 2019; diperiksa 31 Desember 2026); IES/REL *Toolkit to Support Evidence-Based Algebra Instruction* (diperiksa 31 Desember 2026) | Worked examples dan analisis kesalahan, struktur representasi, pemilihan strategi alternatif |
| Desain internal | Diagnostik, jumlah latihan, PASS, urutan remediasi | Keputusan pembelajaran Les Cadas, bukan standar resmi |

**Catatan HTML sumber:** bagian 2.3 pada HTML memuat definisi SPLDV, metode eliminasi dan substitusi, analogi dua pembelian barang, serta tiga contoh kerja: sistem x+y=10 dan x−y=4 (solusi 7,3); model harga pensil/buku (harga pensil Rp5.000); dan sistem 2x+3y=12 serta x+y=5 (solusi 3,2). Materi ini mempertahankan pola eliminasi dasar, memperluas contoh pemodelan harga, dan menambahkan representasi grafik, tiga kemungkinan jumlah solusi, diagnostik, serta strategi pemilihan metode. HTML sumber tetap tidak diubah.

**Catatan batas sumber:** PDF Kepka 046 dan Panduan 2025 tidak dapat diambil ulang dari lingkungan audit ini (server tidak merespons); rumusan CP Fase D dan catatan SPLTV sebagai pendalaman mengikuti pembacaan terdokumentasi pada §30.35.1 dokumen acuan utama, dan keduanya hanya berfungsi sebagai konteks — tidak ada klaim cakupan yang bergantung padanya. Panduan kurikulum menyebut SPLTV sebagai pendalaman SPLDV; karena matriks TKA menyebut SPLDV, **SPLTV hanya menjadi pengayaan terpisah** dan tidak dicampurkan ke target inti bab ini. Tidak ada sistem nonlinear, matriks, determinan, atau program linear pada materi inti.

## 2. Tujuan belajar

Siswa dapat:
1. menjelaskan arti sistem dua persamaan linear dengan dua variabel;
2. memahami solusi sebagai pasangan berurutan yang memenuhi kedua persamaan;
3. menyelesaikan SPLDV dengan eliminasi dan substitusi;
4. membaca dan menafsirkan titik potong dua garis sebagai solusi;
5. membedakan sistem dengan satu solusi, tidak ada solusi, dan tak hingga solusi;
6. memodelkan konteks sederhana menjadi dua persamaan dan menafsirkan domainnya;
7. memilih strategi sesuai struktur koefisien dan memeriksa hasil pada kedua persamaan;
8. menilai pernyataan Benar/Salah tentang sistem atau solusinya satu per satu dengan menyebut bukti aljabar.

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

Satu persamaan dua variabel biasanya memiliki banyak pasangan yang memenuhi. Contoh x+y=10 dipenuhi oleh (0,10), (4,6), dan (7,3). Persamaan kedua memberi batas tambahan sehingga pasangan yang memenuhi keduanya dapat ditentukan. Dua persamaan baru memberi informasi baru jika keduanya **tidak setara**; persamaan yang setara (satu kelipatan dari yang lain) hanya mengulang informasi yang sama.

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

**Substitusi:** nyatakan satu variabel dari salah satu persamaan, lalu masukkan bentuknya ke persamaan lain. Cocok ketika salah satu variabel mudah diisolasi; jika koefisiennya bukan 1/−1, hitungan dapat menjadi panjang dan pecahan muncul.

**Eliminasi:** samakan koefisien salah satu variabel, lalu jumlahkan atau kurangkan persamaan agar variabel tersebut hilang. Cocok ketika koefisien sudah sama/berlawanan atau mudah disamakan. Saat menyamakan, kalikan **seluruh ruas** persamaan yang dipilih.

Tidak ada satu metode yang selalu paling cepat. Pilih berdasarkan bentuk sistem, lakukan langkah yang sah, dan periksa pasangan pada dua persamaan asal.

### 4.5 Spesifikasi visual dan representasi

Untuk menggambar atau memeriksa grafik sistem:
- gunakan skala yang sama dan mudah dibaca pada kedua sumbu; tandai angka pada sumbu;
- setiap garis digambar dari **sekurang-kurangnya dua titik** yang memenuhi persamaannya; labeli tiap garis dengan persamaannya;
- titik potong ditandai jelas dan koordinatnya ditulis; jika pembacaan tidak eksak, tulis “perkiraan” dan konfirmasi lewat substitusi;
- garis sejajar berbeda digambar tidak berpotongan; garis berimpit cukup satu garis dengan dua label;
- tabel cek solusi memakai dua kolom (persamaan 1, persamaan 2) dan satu baris per pasangan uji.

Aset gambar terpisah belum diproduksi; seluruh butir naskah ini dapat dikerjakan dari data teks, dan spesifikasi ini dipakai saat produksi visual.

## 5. Naskah guru dan pertanyaan pemandu

“Bayangkan dua petunjuk tentang dua harga barang. Petunjuk pertama memberi jumlah harga dalam satu pembelian. Petunjuk kedua memberi jumlah untuk pembelian yang berbeda. Kita mencari dua harga yang membuat kedua petunjuk benar. Itulah mengapa hasil SPLDV bukan satu angka, melainkan pasangan (x,y).”

Pertanyaan pemandu:
- Mengapa pasangan harus memenuhi kedua persamaan?
- Apa arti titik potong dua garis?
- Mengapa garis sejajar yang berbeda tidak memiliki solusi bersama?
- Kapan eliminasi lebih nyaman daripada substitusi?
- Mengapa jawaban harus dicek pada dua persamaan?
- Dalam cerita, apakah x dan y boleh bernilai negatif atau pecahan?
- Pada soal Benar/Salah, pernyataan mana yang kamu nila sekarang, dan angka mana yang menjadi buktinya?

Respons siswa yang diharapkan: siswa menyebut pasangan (x,y) dengan satuan (bila ada), menunjuk koefisien yang sama/berlawanan sebagai alasan memilih eliminasi, dan menguji pasangan pada **kedua** persamaan sebelum menjawab. Jika siswa menjawab dari satu persamaan saja atau dari bentuk gambar, ulangi tabel cek dua kolom sebelum melanjutkan.

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Eliminasi dengan koefisien berlawanan

**DITANYAKAN:** tentukan solusi:
- x+y=10
- x−y=4

**DIKETAHUI:** koefisien y adalah +1 dan −1.

1. **Siapkan:** jumlahkan kedua persamaan agar y hilang.
2. **Kerjakan:** 2x=14, sehingga x=7. Substitusi ke x+y=10 memberi y=3.
3. **Selesaikan:** (x,y)=(7,3). Cek: 7+3=10 dan 7−3=4.

### Contoh 2 — Eliminasi dengan koefisien y yang sama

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

1. **Siapkan:** gantikan y pada persamaan kedua dengan (2x+1).
2. **Kerjakan:** x+(2x+1)=10; 3x=9; x=3. Maka y=2(3)+1=7.
3. **Selesaikan:** (x,y)=(3,7). Cek: 7=2(3)+1 dan 3+7=10.

### Contoh 4 — Memodelkan konteks harga

**DITANYAKAN:** dua tiket dewasa dan tiga tiket anak berharga Rp39.000. Satu tiket dewasa dan dua tiket anak berharga Rp23.000. Tentukan harga masing-masing tiket.

**DIKETAHUI:** misalkan d = harga tiket dewasa (rupiah), a = harga tiket anak (rupiah).
- 2d+3a=39.000
- d+2a=23.000

1. **Siapkan:** kalikan persamaan kedua dengan 2 agar koefisien d sama.
2. **Kerjakan:** 2d+4a=46.000. Kurangkan persamaan pertama: a=7.000. Substitusi ke d+2a=23.000: d+14.000=23.000, sehingga d=9.000.
3. **Selesaikan:** tiket dewasa Rp9.000 dan tiket anak Rp7.000. Cek: 2(9.000)+3(7.000)=39.000; 9.000+2(7.000)=23.000. Domain masuk akal: harga positif dan dalam satuan rupiah.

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
| Grafik | Titik yang memenuhi persamaan | Memahami hubungan dan titik potong | Skala kasar memberi pembacaan perkiraan; garis sejajar/berimpit perlu dianalisis | Uji koordinat pada persamaan |
| Uji konsistensi koefisien | Perbandingan koefisien dan konstanta | Mendeteksi garis sejajar/berimpit sebelum menghitung | Rasio satu variabel saja belum cukup: pada 2x+y=8 dan 4x+y=14 koefisien x sebanding (1:2) tetapi koefisien y tidak (1:1) — sistem tetap memiliki satu solusi, (3,2). Bandingkan rasio x, y, **dan** konstanta | Sederhanakan kedua persamaan dahulu |

**Head-to-head pada sistem yang sama:**
- 2x+y=11
- x−y=1

**Eliminasi:** jumlahkan persamaan → 3x=12 → x=4 → y=3.
**Substitusi:** dari persamaan kedua, y=x−1. Masukkan ke persamaan pertama: 2x+(x−1)=11 → 3x=12 → x=4 → y=3.
Kedua metode sah dan tiba di (4,3) dengan verifikasi 2(4)+3=11 dan 4−3=1. Pada sistem ini eliminasi satu langkah lebih pendek secara struktural karena koefisien y berlawanan; substitusi juga ringkas karena y mudah diisolasi. Tidak ada klaim waktu tercepat; efisiensi struktural dinilai dari jumlah keputusan inti pada naskah.

**Keputusan metode (dipilih dari struktur, bukan slogan):**
- koefisien satu variabel sama/berlawanan → **eliminasi langsung**;
- satu variabel sudah terisolasi atau koefisiennya 1/−1 → **substitusi**;
- butuh makna/hubungan atau taksiran → **grafik**, lalu konfirmasi aljabar bila nilai eksak dituntut;
- dicurigai sejajar/berimpit → **uji konsistensi koefisien** setelah menyederhanakan kedua persamaan.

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
15. Seorang siswa mengurangkan persamaan 2x+y=9 dari persamaan x+y=6 sehingga memperoleh −x=−3, tetapi ia menyimpulkan x=−3. Temukan kesalahan siswa itu, perbaiki, lalu selesaikan sistem 2x+y=9 dan x+y=6.
16. Apakah (3,2) solusi dari 2x+y=8 dan x+2y=7? Jelaskan dengan menguji kedua persamaan.
17. Dua garis memiliki persamaan 2x+3y=12 dan 4x+6y=24. Jelaskan banyak solusi tanpa mencari satu pasangan tertentu.
18. Buat satu konteks sederhana yang dapat dimodelkan oleh SPLDV, tulis dua persamaan, dan jelaskan makna solusi serta cara memeriksanya.
19. Untuk sistem 4x+3y=18 dan 4x−3y=6, metode mana yang lebih langsung: substitusi atau eliminasi? Selesaikan dengan metode pilihanmu dan jelaskan alasanmu.

### D. Simulasi format TKA (PG/PGK)

20. (PG) Solusi sistem x+y=5 dan x−y=1 adalah …  
    A. (2,3)   B. (3,2)   C. (4,1)   D. (1,4)
21. (PG) Solusi sistem 2x+y=9 dan x−y=3 adalah …  
    A. (4,1)   B. (5,−1)   C. (3,3)   D. (2,7)
22. (PGK Kategori — adaptasi pola contoh resmi) Misalkan a dan b bilangan real sehingga sistem persamaan 3x+by=13 dan ax+2y=2 mempunyai solusi (x,y)=(3,−2). Tentukan Benar atau Salah untuk setiap pernyataan!  
    (1) a+b=0.  
    (2) ab merupakan bilangan bulat negatif.  
    (3) a=b.
23. (PGK Kategori) Diketahui sistem 4x+6y=10 dan 2x+3y=5. Tentukan Benar atau Salah untuk setiap pernyataan!  
    (1) Sistem memiliki tepat satu solusi.  
    (2) Setiap pasangan (x,y) yang memenuhi 2x+3y=5 juga memenuhi 4x+6y=10.  
    (3) Grafik kedua persamaan berupa dua garis berimpit.
24. (PG) Harga 2 pensil dan 1 buku Rp13.000; harga 1 pensil dan 1 buku Rp9.000. Harga satu pensil adalah …  
    A. Rp4.000   B. Rp5.000   C. Rp9.000   D. Rp13.000

## 9. Kunci dan pembahasan

1. x=2 dan y=3 secara bersamaan membuat kedua persamaan dalam sistem benar.
2. Ya: 4+2=6 dan 4−2=2.
3. Jumlahkan: 2x=12, x=6; y=3. Solusi (6,3).
4. Kurangkan persamaan kedua dari pertama: x=4; dari x+y=7, y=3. Solusi (4,3).
5. x+(x+2)=8; 2x=6; x=3; y=5. Solusi (3,5).
6. Tak hingga solusi; persamaan pertama adalah dua kali persamaan kedua.
7. Kurangkan persamaan kedua dari pertama: 2x=6, x=3; y=4. Solusi (3,4).
8. Kalikan persamaan kedua dengan 2: 2x+2y=10; selisih dengan persamaan pertama memberi y=3; x=2. Solusi (2,3). Alternatif substitusi: y=5−x → 2x+3(5−x)=13 → 15−x=13 → x=2, y=3.
9. Jumlahkan: 3x=6, x=2; y=3. Solusi (2,3).
10. x+(3x−2)=10; 4x=12; x=3; y=7. Solusi (3,7).
11. Misal r roti dan s susu: 2r+s=19.000; r+s=12.000. Selisih memberi r=7.000; s=5.000. Cek: 14.000+5.000=19.000; 7.000+5.000=12.000.
12. Misal a+b=18 dan a−b=4. Jumlahkan: 2a=22, a=11; b=7. Bilangan 11 dan 7.
13. Persamaan pertama dibagi 2 menjadi x+2y=4, bertentangan dengan x+2y=5. Tidak ada solusi. (Eliminasi ×2 pada persamaan kedua menghasilkan 2x+4y=10; selisihnya 0=−2 — kontradiksi.)
14. Persamaan pertama dibagi 3 menjadi x−2y=4, sama dengan persamaan kedua. Tak hingga solusi.
15. Dari −x=−3, kalikan kedua ruas dengan −1 (atau bagi dengan −1): x=3, bukan −3. Kesalahan siswa: tanda hilang saat mengubah −x menjadi x. Solusi sistem: x=3; substitusi ke x+y=6 memberi y=3. Solusi (3,3). Cek: 2(3)+3=9 dan 3+3=6.
16. Ya. 2(3)+2=8 dan 3+2(2)=7.
17. Persamaan kedua adalah dua kali persamaan pertama; keduanya garis yang sama, sehingga tak hingga solusi.
18. Jawaban bervariasi. Contoh: 2 tiket dewasa dan 1 tiket anak berharga Rp25.000; 1 tiket dewasa dan 1 tiket anak Rp15.000. Model 2d+a=25.000 dan d+a=15.000; selisih memberi d=10.000 dan a=5.000. Cek kedua total.
19. Eliminasi lebih langsung: koefisien y berlawanan (+3 dan −3), sehingga menjumlahkan langsung menghilangkan y: 8x=24, x=3; lalu 4(3)+3y=18 → y=2. Solusi (3,2). Substitusi menuntut mengisolasi y=(18−4x)/3 — bentuk pecahan yang memperpanjang hitungan. Cek: 4(3)+3(2)=18 dan 4(3)−3(2)=6.
20. B. Jumlahkan: 2x=6 → x=3, y=2. Analisis pengecoh: (2,3), (4,1), dan (1,4) semuanya memenuhi x+y=5 tetapi gagal pada x−y=1 — jawaban dari satu persamaan saja.
21. A. Jumlahkan: 3x=12 → x=4, y=1. Analisis pengecoh: (5,−1) dan (3,3) memenuhi 2x+y=9 tetapi gagal pada x−y=3; (2,7) gagal pada keduanya.
22. Benar, Benar, Salah. Substitusi (3,−2): dari 3x+by=13 → 9−2b=13 → b=−2; dari ax+2y=2 → 3a−4=2 → a=2. (1) a+b=0 ✓. (2) ab=−4 ✓ bilangan bulat negatif. (3) a=2 ≠ b=−2.
23. Salah, Benar, Benar. (1) Persamaan pertama = 2 × persamaan kedua, sehingga garis berimpit dan solusinya tak hingga, bukan tepat satu. (2) Jika 2x+3y=5, maka 4x+6y=2(2x+3y)=10 ✓. (3) Setara → satu garis yang sama ✓.
24. A. Misal p pensil, b buku: 2p+b=13.000; p+b=9.000. Selisih: p=4.000; b=5.000. Analisis pengecoh: Rp5.000 harga buku, Rp9.000 dan Rp13.000 adalah total pada stimulus.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Solusi cukup memenuhi satu persamaan | Sistem mensyaratkan keduanya benar | Buat tabel cek dua kolom |
| Jawaban hanya x atau y | Solusi adalah pasangan (x,y) | Tulis pasangan dan satuan |
| Eliminasi tanpa menyamakan koefisien | Variabel tidak benar-benar hilang | Tandai koefisien sebelum operasi |
| Mengalikan hanya satu suku | Persamaan berubah tidak setara | Kalikan seluruh ruas |
| Salah tanda saat mengurangkan | Operasi tidak konsisten pada semua suku | Tulis tanda kurung untuk seluruh persamaan; uji dengan satu nilai |
| Dari −x=−3 disimpulkan x=−3 | Tanda pada kedua ruas belum dipindahkan | Kalikan kedua ruas dengan −1; cek dengan substitusi |
| Substitusi tanpa tanda kurung | Tanda/operasi dapat berubah | Ganti variabel dengan ekspresi dalam kurung |
| Semua SPLDV punya satu solusi | Ada garis sejajar/berimpit | Bandingkan bentuk sederhana kedua garis |
| Rasio satu koefisien cukup menyimpulkan sejajar | Sejajar menuntut seluruh koefisien sebanding, termasuk konstanta untuk berimpit | Uji rasio x, y, dan konstanta; sederhanakan dahulu |
| Grafik dibaca tanpa skala | Koordinat dapat keliru | Tulis skala dan uji pasangan secara aljabar |
| Solusi cerita boleh sembarang real | Konteks dapat membatasi domain | Periksa satuan dan syarat bilangan cacah/positif |
| Semua pernyataan PGK dinilai dari satu perhitungan | Tiap pernyataan bisa menguji hal berbeda | Kerjakan satu pernyataan satu baris; sebut bukti tiap baris |

## 11. Batas kompleksitas

| Dimensi | Inti TKA | CP Fase D/konteks kurikulum | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Bentuk sistem | Dua persamaan linear, dua variabel | Pemodelan dan pemecahan masalah | Koefisien bilangan bulat sederhana | Pecahan/desimal lebih kompleks |
| Metode | Menentukan solusi sistem | Berbagai representasi dan strategi | Eliminasi, substitusi, grafik dasar | Diskusi efisiensi beberapa metode |
| Jumlah solusi | Menafsirkan solusi sistem | Penalaran dan representasi | Satu, tidak ada, tak hingga | Parameter koefisien |
| Bentuk respons | Contoh resmi SMP sub-elemen ini berformat PGK Kategori (pernyataan Benar/Salah); kerangka mengenal soal tunggal dan grup | Sesuai fase | Isian/uraian untuk kelas; 5 butir simulasi PG/PGK pada tier D | Soal grup satu stimulus |
| Konteks | Masalah keseharian | Konteks personal/lingkungan | Harga, jumlah, umur/bilangan | Model multi-tahap |
| Ekstensi | SPLDV eksplisit pada matriks | Panduan kurikulum menyebut SPLTV sebagai pendalaman | SPLTV tidak menjadi target inti bab ini | Unit SPLTV terpisah setelah fondasi kuat |

Tidak ada batas maksimum digit/kompleksitas numerik resmi yang dinyatakan pada matriks; angka dipilih agar perhatian siswa tertuju pada struktur dan penalaran.

## 12. Kisi-kisi mini

| Indikator | Level kognitif | Bentuk respons | Butir rujukan |
|---|---|---|---|
| Mengenali solusi pasangan berurutan | Pemahaman | PG/PGK/isian | Latihan 1–2, 16, 20 |
| Menentukan solusi dengan eliminasi/substitusi | Aplikasi | PG/isian | Contoh 1–3; Latihan 3–5, 7–10, 19, 21 |
| Membaca titik potong dua garis | Pemahaman/aplikasi | Grafik/isian | Contoh 5; Latihan 2 |
| Memodelkan situasi menjadi dua persamaan | Aplikasi | Isian/PG | Contoh 4; Latihan 11–12, 18, 24; Transfer 1–2, 4 |
| Menganalisis sistem tanpa solusi/tak hingga | Penalaran | PGK/uraian | Contoh 6; Latihan 6, 13–14, 17, 23; Transfer 3 |
| Mengevaluasi langkah atau metode penyelesaian | Penalaran | Uraian | Latihan 15, 19 |
| Menilai pernyataan Benar/Salah dengan parameter/solusi | Aplikasi/penalaran | **PGK Kategori (pola resmi)** | Latihan 22–23 |

## 13. GERBANG PASS

Siswa siap melanjutkan jika dapat:
- menjelaskan bahwa solusi adalah pasangan yang memenuhi kedua persamaan;
- menyelesaikan sistem sederhana dengan eliminasi dan substitusi;
- memilih metode berdasarkan struktur, bukan menebak;
- memeriksa pasangan pada dua persamaan asal;
- memahami titik potong sebagai solusi;
- mengenali sistem tanpa solusi dan tak hingga solusi;
- membangun model sederhana dan menafsirkan satuan/domain;
- menilai pernyataan Benar/Salah satu per satu dengan menyebut bukti aljabar.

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

IES/WWC *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students* (2015, rev. 2019) memuat tiga rekomendasi: menggunakan soal terselesaikan untuk menganalisis penalaran dan strategi aljabar; mengajarkan struktur representasi aljabar; dan mengajarkan pemilihan strategi alternatif secara sengaja. Panduan memberi rating bukti yang berbeda antar-rekomendasi; bab ini mengadopsi ketiganya — worked examples dengan alasan tiap langkah (Contoh 1–6), analisis penyelesaian yang mengandung kesalahan (Latihan 15), perbandingan metode pada sistem yang sama (§7) — tanpa mengklaim efektivitas empiris di Les Cadas.

IES/REL *Toolkit to Support Evidence-Based Algebra Instruction* adalah paket pengembangan profesional yang dibangun di atas panduan WKC tersebut; modulnya mencakup analisis solusi benar dan salah (ditandai jelas sebagai salah), pertanyaan pemandu “apa yang dilakukan dahulu dan mengapa”, serta pemilihan strategi. Keputusan implementasi:
- tampilkan sistem yang sama melalui konteks, simbol, tabel/titik, dan grafik;
- bandingkan eliminasi dan substitusi pada sistem yang sama;
- gunakan contoh kesalahan tanda dan pemeriksaan dua persamaan;
- ajarkan grafik untuk makna titik potong, bukan sekadar menggambar;
- minta siswa menjelaskan apakah solusi masuk akal dalam konteks.

Kedua sumber diperiksa langsung pada 31 Desember 2026 dan dipakai proporsional sebagai dukungan desain, bukan norma TKA Indonesia.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain (0–2 per dimensi; maksimum 16). Status setiap strategi: **sah secara matematis dan layak secara desain**; bukan klaim efektivitas empiris pada siswa.

| Strategi | Benar | Langkah | Efisiensi struktural | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Eliminasi | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Substitusi | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Grafik/titik potong | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak dengan batas pembacaan visual |
| Uji konsistensi koefisien | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain untuk deteksi kasus khusus |

Pemetaan butir per strategi (protokol §27.6 — minimum 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer/penalaran):
- **Eliminasi:** rutin Latihan 3, 4, 7; variasi Latihan 8 (samakan koefisien), 12 (konteks jumlah–selisih); kontra/batas Latihan 13 (eliminasi menghasilkan kontradiksi 0=−2); transfer Latihan 19 (pemilihan metode), 24, Transfer 1–2.
- **Substitusi:** rutin Contoh 3, Latihan 5, 10; variasi Latihan 8 (alternatif substitusi y=5−x), 22 (substitusi solusi ke persamaan berparameter); kontra/batas Latihan 19 (koefisien bukan 1 menghasilkan pecahan — substitusi kurang efisien); transfer Transfer 4.
- **Grafik:** rutin Contoh 5, Latihan 2; variasi Latihan 17, 23 (analisis berimpit); kontra/batas pembacaan perkiraan pada §4.4/§7 dan spesifikasi skala §4.5; transfer Transfer 3.
- **Uji konsistensi koefisien:** rutin Latihan 13, 14; variasi Latihan 17, 23; kontra/batas contoh 2x+y=8 dan 4x+y=14 pada §7 (rasio satu koefisien saja menyesatkan); transfer Transfer 3.
- Kasus jumlah solusi diuji menyeluruh melalui Contoh 6; Latihan 6, 13–14, 17, 23; Transfer 3.

Head-to-head eliminasi/substitusi tersedia pada sistem yang sama di §7. Laporan audit eksternal menyatakan 57 pemeriksaan independen atas solusi numerik; pada sesi repositori ini dilakukan pemeriksaan matematis terarah terhadap contoh, kunci, dan model konteks, bukan eksekusi ulang penuh skrip eksternal. Skor merupakan kelayakan desain berdasarkan naskah; kesalahan matematis kritis otomatis mengubah status menjadi REVISI/DITOLAK.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | SPLDV eksplisit pada matriks (salinan Perka 047 diperiksa verbatim 31 Desember 2026); contoh soal resmi sub-elemen ini berformat PGK Kategori; ekstensi SPLTV dipisah sebagai pengayaan; CP/Panduan diakui dari pembacaan terdokumentasi karena server tidak dapat diakses |
| 2. Konsep solusi dan jumlah solusi | PASS | Pasangan berurutan memenuhi kedua persamaan; satu/tidak ada/tak hingga solusi dengan dasar perbandingan koefisien |
| 3. Verifikasi matematika | PASS | 6 contoh, 24 latihan/kunci (termasuk 5 simulasi PG/PGK), 4 transfer. Laporan audit eksternal menyatakan 57 pemeriksaan lulus; pemeriksaan sesi repositori ini bersifat terarah, termasuk cek solusi pada kedua persamaan asal dan model konteks. Koreksi redaksi Latihan 15 konsisten dengan operasi x+y=6 dikurangi 2x+y=9 sehingga −x=−3. |
| 4. Prasyarat | PASS | 2.4, 2.1, P0, P3, P4, P5 dengan jalur SIAP/HAMPIR SIAP/PERLU PEMATANGAN, retest paralel, tanpa paksaan mengulang seluruh bab |
| 5. Representasi | PASS | Simbol, konteks, koordinat, grafik; spesifikasi visual §4.5; naskah guru memuat respons siswa yang diharapkan |
| 6. Batas kompleksitas | PASS | TKA/CP/desain/pengayaan dipisah; dimensi bentuk respons ditambah mengikuti contoh resmi; tidak ada batas resmi yang dikarang |
| 7. Strategi cepat | PASS | Empat strategi dengan dasar, syarat, kontra-contoh, cek, head-to-head, dan skor rubrik; keputusan metode berbasis struktur |
| 8. Riset pedagogi | PASS | IES/WWC (tiga rekomendasi dikonfirmasi langsung) dan IES/REL (modul solusi benar/salah dikonfirmasi) dipakai proporsional; klaim “bahasa matematis presisi” dari versi 1.0 disesuaikan dengan isi sumber; tanpa klaim empiris lokal |

### 16.3 Kartu audit 12 komponen

| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | SMP 2.3 SPLDV, sub-elemen Persamaan dan Pertidaksamaan Linier |
| Peta sumber | PASS | TKA (matriks + contoh resmi), CP, IES/WWC, IES/REL, desain internal — dipisah dengan tanggal pemeriksaan |
| Kelengkapan | PASS | Konsep, 6 contoh, 24 latihan/kunci (termasuk tier simulasi format resmi), 4 transfer, strategi, miskonsepsi |
| Definisi/notasi/domain | PASS | ax+by=c dengan syarat a,b tidak keduanya nol; pasangan (x,y); satuan/domain konteks |
| Prosedur | PASS | Eliminasi, substitusi, grafik; setiap contoh memuat jawaban antara dan cek dua persamaan |
| Prasyarat/diagnostik | PASS | 6 kompetensi, rute adaptif, retest paralel |
| Naskah guru | PASS | §5 dengan respons diharapkan dan respons korektif |
| Batas kompleksitas | PASS | §11, empat lapis dipisah |
| Strategi/alternatif | PASS | §7 + skor rubrik + pemetaan butir protokol §27.6 |
| Variasi soal | PASS | Fondasi, aplikasi, penalaran, simulasi format TKA, transfer |
| Keputusan revisi | PASS | Riwayat revisi 2.0 merinci seluruh keputusan |
| Status/gap | PASS | Gap nonkritis: aset visual terpisah belum diproduksi (spesifikasi §4.5 tersedia); PDF CP/Panduan tidak dapat diambil ulang pada sesi audit — dirujuk sesuai pembacaan terdokumentasi |

## 17. Catatan batas dan status

- Seluruh soal adalah simulasi Les Cadas, bukan soal resmi TKA; Latihan 22 mengadaptasi pola contoh resmi dan diberi label demikian.
- Status LULUS AUDIT DESAIN menyatakan kelayakan isi dan desain berdasarkan desk review dan hitung ulang independen; uji siswa bukan bagian gerbang audit desain dan efektivitas empiris tidak diklaim.
- Batas digit dan kompleksitas numerik tidak diklaim sebagai batas resmi; yang tidak tertulis pada sumber resmi dinyatakan “tidak ditetapkan eksplisit”.
- SPLTV hanya dicatat sebagai pengayaan/pendalaman terpisah sesuai catatan panduan; tidak dimasukkan ke target inti bab ini.
- HTML sumber tidak diubah. Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP (diperiksa 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025 (salinan PDF, matriks SMP diperiksa verbatim 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students* (2015, rev. 2019; diperiksa 31 Desember 2026): https://ies.ed.gov/ncee/wwc/practiceguide/20
6. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction* (diperiksa 31 Desember 2026): https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/

## Riwayat revisi

- 1.0 (30 Desember 2026): dibuat dari bahan HTML awal; diagnostik, contoh, latihan, strategi, transfer, riset, dan audit desain ditambahkan.
- 2.0 (31 Desember 2026): audit substantif ulang independen. Verifikasi sumber: matriks SMP pada salinan PDF Perka 047 diperiksa verbatim; **contoh soal resmi SPLDV ditemukan berformat PGK Kategori** (solusi diketahui, pernyataan parameter dinilai Benar/Salah) dan format resminya kini disimulasikan; IES/WWC dan IES/REL diperiksa langsung. Koreksi: redaksi Latihan 15 (urutan pengurangan kini konsisten dengan kesalahan tanda −x=−3 → x=−3 yang ditampilkan); klaim REL tentang “bahasa matematis presisi” disesuaikan dengan isi sumber; label status empiris versi 1.0 dibersihkan sesuai §30.12.4 (desk review, tanpa label operasional). Penambahan: tier D “Simulasi format TKA” (Latihan 20–24: 3 PG + 2 PGK dengan analisis pengecoh); Latihan 19 pemilihan metode substitusi vs eliminasi; strategi “uji konsistensi koefisien” diberi kontra-contoh eksplisit (rasio satu koefisien menyesatkan) dan skor rubrik; spesifikasi visual §4.5; kisi-kisi ditambah bentuk respons dan butir rujukan; batas kompleksitas ditambah baris bentuk respons; miskonsepsi ditambah (tanda −x=−3, rasio tunggal, format PGK); naskah guru ditambah respons siswa yang diharapkan. Audit eksternal melaporkan 57 pemeriksaan lulus; pemeriksaan sesi repositori ini tidak mengulang seluruh skrip tersebut.
- 2.1 (31 Desember 2026): nomor contoh resmi diperbaiki dari No. 3 menjadi No. 14 sesuai portal Pusmendik; label level kognitif per butir dihapus karena tidak tampil terpisah pada halaman yang diperiksa. Inventaris bagian 2.3 HTML ditambahkan untuk membedakan materi sumber dari perluasan unit. Klaim 57 pemeriksaan diatribusikan kepada laporan audit eksternal; sesi repositori melakukan verifikasi matematis terarah. Tidak ada perubahan HTML, prompt, atau cakupan inti.


### Cross-audit CA-001 — Penomoran kanonik dan dependensi aljabar (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P1 (register cross-audit; tidak ada salah nomor yang perlu diperbaiki pada isi bab ini)
- **Materi pembanding:** SMP 2.4 Bentuk Aljabar; SMP 2.1 Persamaan Linear Satu Variabel; SMP 2.2 Pertidaksamaan; SMP 2.3 SPLDV
- **Lokasi yang diperiksa:** judul bab, §1 batas kompetensi, tabel prasyarat/diagnostik, rujukan silang, dan riwayat revisi yang relevan.
- **Bukti dan analisis:** ACUAN-UTAMA menetapkan SMP 2.4 Bentuk Aljabar adalah fondasi simbolik yang diajarkan sebelum persamaan/pertidaksamaan/SPLDV. Penomoran pedagogis ini berbeda dari nomor subbab pada HTML sumber lama; keduanya tidak boleh dicampur.
- **Keputusan:** pertahankan nomor dan substansi bab; koreksi dilakukan pada peta prasyarat dan register cross-audit.
- **Tindakan/revisi:** tidak ada perubahan matematika; catatan ini ditambahkan untuk menjaga keterlacakan lintas bab.
- **Verifikasi:** file diambil dari branch `main` dan dibandingkan dengan ACUAN-UTAMA §30.32.8–§30.32.9 dan §30.52–§30.55.
- **Commit:** dicatat pada log commit cross-audit.


### Audit ulang notasi dan konsistensi label — 31 Desember 2026
- **Temuan nyata:** judul Contoh 2 sebelumnya menyatakan koefisien perlu disamakan, padahal koefisien (y) pada kedua persamaan sudah sama-sama (+2), dan justru dapat langsung dieliminasi dengan pengurangan. Isi perhitungan dan kunci ((4,2)) benar; yang keliru adalah label metode.
- **Revisi:** judul diubah menjadi “Eliminasi dengan koefisien y yang sama”. Tidak ada perubahan pada persamaan, langkah, hasil, atau kunci.
- **Verifikasi terarah:** substitusi ((4,2)) memberi (3(4)+2(2)=16) dan (4+2(2)=8). Contoh 1, 3, 4, 5, 6 dan butir latihan/PGK yang ditampilkan pada bagian yang dibaca diperiksa terhadap substitusi/eliminasi dasar; belum menjadi bukti hitung ulang menyeluruh seluruh butir pada bab.
- **Status:** koreksi label diterapkan; audit ulang item-level menyeluruh tetap perlu ditutup dalam acceptance register.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 6 contoh kerja; 24 latihan dengan 24 entri kunci; 3 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–24; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
