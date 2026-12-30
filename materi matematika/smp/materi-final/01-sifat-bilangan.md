# SMP 1.1 — Sifat Bilangan

> **Status: LULUS AUDIT DESAIN — revisi 2.0, 30 Desember 2026.** Materi ini merupakan desain pembelajaran dan simulasi Les Cadas, bukan soal resmi TKA. Status ini tidak menyatakan telah diuji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Fokus TKA eksplisit — Elemen Bilangan, sub-elemen Bilangan Real:** perbandingan dan sifat-sifat bilangan; operasi aritmetika; faktorisasi prima bilangan asli; cakupan bilangan bulat, rasional, irasional, berpangkat bulat, bentuk akar, dan notasi ilmiah. Matriks resmi juga menempatkan estimasi dan rasio dalam sub-elemen Bilangan Real; dua materi tersebut diperdalam pada SMP 1.2 dan 1.3.

| Lapisan | Isi yang dipakai | Fungsi |
|---|---|---|
| TKA primer | Pusmendik, Kerangka TKA Matematika SMP; Perka BSKAP 047/H/AN/2025 | Menetapkan cakupan Bilangan Real dan proses kognitif |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Konteks perkembangan kompetensi |
| Pedagogi | IES/WWC, *Teaching Strategies for Improving Algebra Knowledge* (2015, revisi 2019); *Improving Mathematical Problem Solving Grades 4–8* (2012, revisi 2018) | Worked examples, struktur representasi, strategi alternatif, refleksi |
| Keputusan internal | Progresi angka, diagnostik, variasi latihan dan PASS | Mengatur pembelajaran Les Cadas; bukan batas resmi TKA |

TKA menilai pengetahuan/pemahaman, aplikasi, dan penalaran. Karena itu siswa tidak hanya diminta mengklasifikasikan atau menghitung, tetapi juga menjelaskan alasan, mengevaluasi pernyataan, dan menghubungkan representasi.

## 2. Tujuan belajar dan kriteria penguasaan

Setelah belajar, siswa dapat:
1. mengelompokkan bilangan ke dalam himpunan yang sesuai dan menjelaskan hubungannya;
2. membandingkan bilangan bulat, pecahan, desimal, bentuk akar sederhana, dan notasi ilmiah;
3. menggunakan sifat komutatif, asosiatif, dan distributif secara tepat;
4. memfaktorkan bilangan asli ke faktor prima;
5. menggunakan pangkat bulat dan menyederhanakan bentuk akar dengan syarat yang benar;
6. menulis dan membaca notasi ilmiah;
7. memilih strategi hitung yang efisien tanpa mengorbankan validitas.

## 3. Prasyarat dan diagnostik masuk adaptif

Prasyarat bukan paket wajib untuk semua siswa. Diagnostik hanya memeriksa kemampuan kritis yang dibutuhkan. Gunakan bukti penguasaan sebelumnya bila masih sepadan.

| Prasyarat | Mengapa dibutuhkan | Contoh diagnostik | Bukti siap | Miskonsepsi | Jalur bila belum siap |
|---|---|---|---|---|---|
| Operasi bilangan bulat | Membandingkan dan menghitung bilangan bertanda | Hitung −7+12 dan −3×4 | 5 dan −12 dengan alasan tanda | Bilangan negatif dianggap selalu lebih besar karena nilai mutlak | P0: garis bilangan dan operasi bilangan bulat |
| Pecahan/desimal | Membandingkan rasional | Bandingkan 3/4 dan 0,7 | 3/4=0,75 sehingga lebih besar | Membandingkan pembilang saja | P1: pecahan senilai dan nilai tempat |
| Urutan operasi | Menafsirkan ekspresi | Hitung 18−2×5 | 8; perkalian dahulu | Selalu dari kiri ke kanan | P2: tanda kurung dan prioritas operasi |
| Faktor dasar | Faktorisasi prima | Tuliskan faktor 18 | 1,2,3,6,9,18 | Semua faktor dianggap prima | Micro-lesson faktor dan bilangan prima |

**Rute diagnostik:**  
- **SIAP:** prasyarat kritis terkonfirmasi; langsung masuk konsep inti.  
- **HAMPIR SIAP:** konsep sudah ada, tetapi satu celah lokal; berikan micro-lesson, satu contoh terbimbing, lalu 2–3 butir paralel.  
- **PERLU PEMATANGAN:** prasyarat kritis belum dikuasai; arahkan hanya ke P0/P1/P2 atau micro-unit faktor yang relevan, kemudian retest paralel.

Contoh retest: −8+13; 0,6 dibandingkan 5/8; 20−3×4; faktor prima 30. Hasil retest membuka materi ini, bukan menjadi label permanen siswa.

## 4. Memahami bilangan real

### 4.1 Peta himpunan bilangan

- **Bilangan asli** \\(\\mathbb N\\): pada materi ini gunakan konvensi 1,2,3,…; nol tidak termasuk.
- **Bilangan cacah:** 0,1,2,3,…
- **Bilangan bulat** \\(\\mathbb Z\\): …,−3,−2,−1,0,1,2,3,…
- **Bilangan rasional** \\(\\mathbb Q\\): dapat ditulis \\(a/b\\), dengan (a,b) bilangan bulat dan \\(b\\ne0\\). Desimal berakhir atau berulang termasuk rasional.
- **Bilangan irasional:** bilangan real yang tidak dapat ditulis sebagai \\(a/b\\); desimalnya tidak berakhir dan tidak berulang.
- **Bilangan real** \\(\\mathbb R\\): gabungan bilangan rasional dan irasional.

Hubungan inklusi: \\(\\mathbb N\\subset\\) bilangan cacah \\(\\subset\\mathbb Z\\subset\\mathbb Q\\subset\\mathbb R\\). Bilangan irasional juga bagian dari \\(\\mathbb R\\), tetapi bukan bagian dari \\(\\mathbb Q\\).

Contoh: −4 adalah bulat, rasional, dan real; 0,125 adalah rasional; \\(\\sqrt2\\) irasional; \\(\\sqrt{49}=7\\) rasional. Klasifikasi dapat bertumpuk: bilangan 5 sekaligus asli, cacah, bulat, rasional, dan real.

### 4.2 Membandingkan bilangan

- Garis bilangan: bilangan yang lebih ke kanan lebih besar.
- Bilangan negatif: yang nilai mutlaknya lebih kecil justru lebih besar, misalnya −2>−5.
- Pecahan dan desimal: ubah ke representasi sebanding, misalnya \\(3/8=0,375\\).
- Bentuk akar: bandingkan kuadratnya hanya jika kedua bilangan nonnegatif; misalnya \\(\\sqrt{10}<\\sqrt{12}\\) karena 10<12.
- Notasi ilmiah: samakan pangkat 10 atau bandingkan koefisien setelah eksponen disetarakan.

### 4.3 Operasi aritmetika dan sifat operasi

Operasi pada bilangan real meliputi penjumlahan, pengurangan, perkalian, dan pembagian dengan memperhatikan domain. Pembagian dengan nol tidak terdefinisi. Untuk bilangan bertanda, penjumlahan/pengurangan dapat dipahami melalui perpindahan pada garis bilangan; perkalian/pembagian tanda mengikuti pola hasil kali.

Contoh singkat: \\(-7+12=5\\); \\(-3-5=-8\\); \\((-4)\\times(-6)=24\\); \\(18\\div(-3)=-6\\). Pada pecahan, kalikan pembilang dengan pembilang dan penyebut dengan penyebut; pembagian pecahan dilakukan dengan mengalikan kebalikan pembagi yang bukan nol. Untuk operasi campuran, dahulukan tanda kurung, pangkat/akar, kali/bagi dari kiri ke kanan, lalu tambah/kurang dari kiri ke kanan.


| Sifat | Bentuk | Contoh | Batas penting |
|---|---|---|---|
| Komutatif | (a+b=b+a); (ab=ba) | 7+4=4+7 | Tidak berlaku umum pada pengurangan/pembagian |
| Asosiatif | ((a+b)+c=a+(b+c)); ((ab)c=a(bc)) | (2×5)×4=2×(5×4) | Tidak berlaku umum pada pengurangan/pembagian |
| Distributif | (a(b+c)=ab+ac) | 6(10+2)=60+12 | Juga (a(b-c)=ab-ac) |

Sifat operasi adalah alasan sah untuk mengubah susunan. Jangan mengubah urutan atau pengelompokan pada pengurangan/pembagian seolah-olah sifat komutatif/asosiatif berlaku.

### 4.4 Faktor prima dan pangkat

Bilangan prima memiliki tepat dua faktor positif: 1 dan dirinya sendiri. Faktorisasi prima menulis bilangan sebagai hasil kali bilangan-bilangan prima. Contoh (60=2^2\\timesimes3\\timesimes5).

Untuk \\(a\\ne0\\): \\(a^0=1\\), dan \\(a^{-n}=1/a^n\\). Pangkat negatif bukan berarti hasilnya negatif. Misalnya \\(2^{-3}=1/8\\). Basis nol tidak boleh diberi pangkat negatif.

### 4.5 Bentuk akar

\\(\\sqrt a\\) adalah akar kuadrat utama dan bernilai nonnegatif untuk \\(a\\ge0\\). Jika (a) mengandung faktor kuadrat sempurna, keluarkan faktor tersebut: (sqrt{72}=sqrt{36\\timesimes2}=6sqrt2).

Akar tidak dapat didistribusikan terhadap penjumlahan: (sqrt{a+b}
esqrt a+sqrt b) secara umum. Contoh \\(\\sqrt{9+16}=5\\), sedangkan \\(\\sqrt9+\\sqrt{16}=7\\).

### 4.6 Notasi ilmiah

Bentuk baku (a\\timesimes10^n), dengan \\(1\\le |a|<10\\) dan \\(n\\) bilangan bulat. Contoh 4.500.000 = (4,5\\timesimes10^6); 0,00032 = (3,2\\timesimes10^{-4}). Banyaknya perpindahan koma menentukan pangkat, bukan perkiraan bebas.

## 5. Naskah penjelasan guru

“Bilangan adalah cara kita menyatakan jumlah, posisi, ukuran, dan hubungan. Ada bilangan yang dapat ditulis sebagai pecahan dua bilangan bulat, ada yang tidak. Kita tidak perlu menghafal semua nama sekaligus: lihat bentuknya, tentukan himpunan paling khusus, lalu jelaskan alasan. Saat menghitung, sifat operasi membantu memilih jalan yang lebih ringkas, tetapi setiap perubahan harus sah. Cara cepat yang benar selalu punya alasan dan batas.”

Pertanyaan pemandu:
- Apakah −3 termasuk rasional? Mengapa?
- Apakah semua akar merupakan bilangan irasional?
- Mengapa 4(25+1) boleh diubah menjadi 100+4?
- Mengapa 12−5 tidak sama dengan 5−12?
- Bagaimana memeriksa faktorisasi prima?

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Mengklasifikasikan bilangan

**Ditanyakan:** klasifikasi 0, −7, 5/8, \\(\\sqrt{36}\\), dan \\(\\sqrt5\\).  
**Diketahui:** bentuk bilangan yang diberikan.

1. **Siapkan:** tentukan apakah bilangan dapat ditulis sebagai rasio dua bilangan bulat; periksa akar kuadrat sempurna.
2. **Kerjakan:** 0 cacah/bulat/rasional/real; −7 bulat/rasional/real; 5/8 rasional/real; \\(\\sqrt{36}=6\\) asli/cacah/bulat/rasional/real; \\(\\sqrt5\\) irasional/real.
3. **Selesaikan:** kelompokkan sesuai himpunan. Cek: setiap bilangan rasional adalah real, tetapi tidak semua real rasional.

### Contoh 2 — Memilih sifat operasi

**Ditanyakan:** hitung (25\\timesimes16\\timesimes4) secara efisien.  
**Diketahui:** tiga faktor positif.

1. **Siapkan:** kelompokkan 25 dan 4 karena hasilnya 100.
2. **Kerjakan:** ((25\\timesimes4)\\timesimes16=100\\timesimes16=1.600).
3. **Selesaikan:** hasil 1.600. Cek alternatif (25\\timesimes(16\\timesimes4)=25\\timesimes64=1.600).

### Contoh 3 — Faktorisasi prima

**Ditanyakan:** faktorisasi prima 360.  
**Diketahui:** 360 bilangan asli.

1. **Siapkan:** bagi berulang dengan prima terkecil.
2. **Kerjakan:** 360=2×180=2×2×90=2×2×2×45=2³×3²×5.
3. **Selesaikan:** (360=2^3\\timesimes3^2\\timesimes5). Cek hasil kali: 8×9×5=360.

### Contoh 4 — Pangkat dan akar

**Ditanyakan:** sederhanakan \\(2^{-2}+\\sqrt{50}\\).  
**Diketahui:** basis pangkat bukan nol; 50=25×2.

1. **Siapkan:** ubah pangkat negatif menjadi kebalikan dan keluarkan faktor kuadrat.
2. **Kerjakan:** \\(2^{-2}=1/4\\); \\(\\sqrt{50}=5\\sqrt2\\).
3. **Selesaikan:** \\(1/4+5\\sqrt2\\). Tidak dapat dijumlahkan menjadi satu suku sejenis. Cek pendekatan: sekitar 7,321.

### Contoh 5 — Operasi bilangan bertanda dan urutan operasi

**Ditanyakan:** hitung \\(18-2\\times(-3)+(-8)\\div2\\).  
**Diketahui:** operasi campuran dengan bilangan bulat.

1. **Siapkan:** kerjakan kali dan bagi sebelum tambah/kurang.
2. **Kerjakan:** \\(2\\times(-3)=-6\\); \\((-8)\\div2=-4\\); sehingga 18−(−6)+(−4)=18+6−4=20.
3. **Selesaikan:** hasil 20. Cek: 18+6−4=20.

### Contoh 6 — Notasi ilmiah

**Ditanyakan:** tulis 0,000072 dalam notasi ilmiah.  
**Diketahui:** koefisien harus minimal 1 dan kurang dari 10.

1. **Siapkan:** geser koma ke kanan sampai angka 7,2.
2. **Kerjakan:** koma bergeser 5 tempat ke kanan, sehingga pangkatnya −5.
3. **Selesaikan:** (7,2\\timesimes10^{-5}). Cek: geser koma lima tempat ke kiri menghasilkan 0,000072.

## 7. Strategi cepat setelah PASS

| Tipe | Metode utama | Dasar dan syarat | Batas/kontra-contoh | Cek |
|---|---|---|---|---|
| Perkalian dekat 100 | \\(99n=(100-1)n\\) | Distributif; n bilangan apa pun | Tidak selalu lebih ringkas untuk semua n | Hitung balik/estimasi |
| Faktor mudah | Kelompokkan faktor | Komutatif dan asosiatif pada perkalian | Tidak boleh mengelompokkan pembagian sesuka hati | Bandingkan hasil eksak |
| Akar | Ambil faktor kuadrat sempurna | \\(\\sqrt{ab}=\\sqrt a\\sqrt b\\) untuk a,b≥0 | Tidak berlaku untuk penjumlahan akar | Kuadratkan hasil |
| Faktorisasi | Bagi dengan prima terkecil | Teorema faktorisasi prima | Jangan berhenti pada faktor komposit | Kalikan faktor |
| Pangkat negatif | Balik menjadi kebalikan | Basis bukan nol | \\(0^{-n}\\) tidak terdefinisi | Ubah ke pecahan |

**Head-to-head:** (99\\timesimes15)  
- Cara langsung: 99×15 = 99×(10+5) = 990+495 = 1.485.  
- Kompensasi: (100−1)×15 = 1.500−15 = 1.485.  
Kedua cara benar. Kompensasi menggunakan satu pengurangan setelah perkalian sederhana; efisiensinya struktural pada angka dekat 100, bukan klaim waktu tercepat untuk semua siswa.

## 8. Latihan bertingkat

### A. Fondasi
1. Apakah −12 bilangan bulat, rasional, dan real? Jelaskan.
2. Tentukan apakah 0,3333… (angka 3 berulang) rasional atau irasional.
3. Bandingkan −4 dan −9.
4. Bandingkan 5/8 dan 0,6.
5. Sebutkan sifat pada \\(8(10+2)=80+16\\).
6. Faktorkan 84 menjadi faktor prima.

### B. Aplikasi
7. Hitung 125×8 dengan pengelompokan.
8. Hitung 99×27 dengan distributif.
9. Sederhanakan (sqrt{98}).
10. Hitung (3^{-2}).
11. Ubah 6.250.000 ke notasi ilmiah.
12. Ubah (4,08\\timesimes10^{-3}) ke desimal.
13. Urutkan (sqrt{16}, 4,1, 4,05) dari terkecil.
14. Faktorkan 540 menjadi faktor prima.

### C. Penalaran dan transfer
15. Seorang siswa menyatakan (sqrt{25+144}=sqrt{25}+sqrt{144}). Tentukan benar/salah dan jelaskan.
16. Apakah 0 termasuk bilangan asli? Jawab berdasarkan konvensi materi ini dan jelaskan mengapa konvensi harus disebutkan.
17. Dua siswa menghitung 25×48. Siswa A: 25×(50−2); siswa B: (25×4)×12. Tunjukkan hasil dan nilai strategi keduanya.
18. Benarkah (2^{-3}=-8)? Jelaskan dan berikan nilai yang benar.

## 9. Kunci dan pembahasan

1. Ya. −12 bulat, dapat ditulis −12/1, sehingga rasional dan real.
2. Rasional: 0,333…=1/3.
3. −4>−9 karena −4 berada di kanan −9.
4. 5/8=0,625, jadi 5/8>0,6.
5. Distributif.
6. 84=2²×3×7.
7. (125×8)=1.000.
8. (100−1)×27=2.700−27=2.673.
9. √(49×2)=7√2.
10. 1/3²=1/9.
11. 6,25×10⁶.
12. 0,00408.
13. 4; 4,05; 4,1. Karena √16=4.
14. 540=54×10=2×3³×2×5=2²×3³×5.
15. Salah. Ruas kiri √169=13; ruas kanan 5+12=17. Akar tidak distributif terhadap penjumlahan.
16. Dalam konvensi materi ini, tidak. Bilangan asli dimulai dari 1; sebagian buku memasukkan 0, sehingga konvensi harus dinyatakan.
17. A: 25×50−25×2=1.250−50=1.200. B: 100×12=1.200. Keduanya sah; B sangat ringkas karena 25×4=100.
18. Salah. 2⁻³=1/2³=1/8, bukan −8.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa keliru | Remediasi |
|---|---|---|
| Semua akar irasional | Akar kuadrat sempurna menghasilkan bilangan bulat | Bandingkan √36 dan √5 |
| −9 lebih besar dari −4 | Mengabaikan arah garis bilangan | Letakkan pada garis bilangan |
| Komutatif berlaku untuk pengurangan | 8−3≠3−8 | Gunakan pasangan contoh dan kontra-contoh |
| Pangkat negatif membuat hasil negatif | Tanda pangkat bukan tanda bilangan | Tulis sebagai kebalikan |
| √(a+b)=√a+√b | Akar tidak distributif terhadap tambah | Uji 25+144 |
| Faktorisasi prima berhenti di faktor komposit | Belum semua faktor prima | Pecah sampai faktor prima |

## 11. Batas kompleksitas

| Dimensi | TKA resmi | CP/kurikulum | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Jenis bilangan | Bulat, rasional, irasional, pangkat bulat, akar, notasi ilmiah | Konteks Fase D | Contoh dengan bentuk yang dapat ditafsirkan | Kombinasi beberapa representasi |
| Banyak digit | Tidak ditetapkan eksplisit | Tidak dijadikan batas TKA otomatis | Angka terpilih untuk menonjolkan sifat | Bilangan lebih besar/lebih banyak operasi |
| Pangkat | Pangkat bulat disebut eksplisit | Sesuai CP yang berlaku | Pangkat kecil, basis bukan nol | Ekspresi gabungan |
| Bentuk akar | Bilangan akar disebut eksplisit | Sesuai CP | Kuadrat sempurna dan penyederhanaan sederhana | Perbandingan bentuk akar lebih kompleks |
| Faktorisasi | Faktorisasi prima bilangan asli eksplisit | Keterampilan bilangan | Bilangan dengan beberapa faktor prima | Menghubungkan FPB/KPK |
| Penalaran | Aplikasi dan penalaran | Fase D | Jelaskan sifat, evaluasi kesalahan | Generalisasi pola |

## 12. Kisi-kisi mini

| Indikator | Level yang dapat dilatih | Bentuk |
|---|---|---|
| Mengklasifikasi bilangan | Pemahaman | PG/PGK |
| Membandingkan bilangan | Pemahaman/aplikasi | PG/PGK |
| Memilih sifat operasi | Aplikasi | PG/uraian singkat |
| Faktorisasi prima | Aplikasi | Isian/PGK |
| Mengevaluasi klaim tentang akar/pangkat | Penalaran | PGK/uraian |
| Memilih strategi hitung | Penalaran | PGK |

## 13. GERBANG PASS

Siswa dinyatakan siap pada unit ini jika dapat:
- mengklasifikasikan bilangan dan menjelaskan alasan;
- membandingkan bilangan bertanda/rasional/akar secara benar;
- menerapkan sifat operasi tanpa memperluasnya ke operasi yang tidak sesuai;
- menyelesaikan faktorisasi, pangkat, akar, dan notasi ilmiah;
- menyelesaikan satu soal transfer dan memeriksa jawabannya.

Ambang internal: minimal satu bukti benar untuk setiap kompetensi kritis; satu kesalahan konsep pada domain/sifat operasi harus diremediasi meskipun skor total tinggi. Ini bukan standar angka resmi TKA.

## 14. TRANSFER

1. Sebuah sensor mencatat (0,0000048) meter. Tuliskan notasi ilmiahnya dan jelaskan mengapa pangkatnya negatif.
2. Diberikan A=√45 dan B=3√5. Apakah A=B? Tunjukkan transformasi yang sah.
3. Seorang siswa mengubah 6(20−3) menjadi 120−3. Temukan kesalahan dan perbaiki.
4. Susun dua cara menghitung 125×24 dan jelaskan sifat yang digunakan.

## 15. Riset pedagogi dan keputusan desain

IES/WWC *Teaching Strategies for Improving Algebra Knowledge* merekomendasikan penggunaan soal terselesaikan untuk menganalisis penalaran, pengenalan struktur representasi, dan pemilihan strategi alternatif. IES/WWC *Improving Mathematical Problem Solving Grades 4–8* mendukung penggunaan representasi visual serta pemantauan/refleksi proses pemecahan masalah. Implementasi di bab ini: contoh beralasan, garis bilangan, tabel himpunan, contoh-kontra-contoh, dan perbandingan dua strategi. Ini desk review berbasis panduan, bukan klaim hasil uji siswa.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

| Pertanyaan §30.12 | Status | Bukti |
|---|---|---|
| 1. Acuan | PASS | Matriks resmi TKA Bilangan Real dan sumber CP/pedagogi dipisah |
| 2. Perbaikan | PASS | Himpunan, sifat, faktor prima, pangkat, akar, notasi ilmiah dibahas |
| 3. Penyelesaian | PASS | 6 contoh, 18 latihan, 18 kunci diperiksa ulang |
| 4. Prasyarat | PASS | Diagnostik adaptif dan jalur remediasi disediakan |
| 5. Penjelasan | PASS | Naskah guru, garis bilangan, contoh dan miskonsepsi tersedia |
| 6. Batas | PASS | TKA/CP/desain internal dibedakan |
| 7. Cara cepat | PASS | Distributif/pengelompokan/akar disertai syarat dan kontra-contoh |
| 8. Pedagogi | PASS | Worked examples, representasi, pilihan strategi; tanpa klaim empiris |

| Komponen audit 12 | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | Bilangan Real |
| Peta sumber | PASS | TKA, CP, pedagogi |
| Kelengkapan | PASS | Seluruh cakupan yang ditargetkan |
| Definisi/notasi/domain | PASS | Syarat pangkat, akar, sifat |
| Prosedur | PASS | 5 contoh tiga tahap |
| Prasyarat/diagnostik | PASS | 4 prasyarat dan rute adaptif |
| Naskah guru | PASS | §5 |
| Batas kompleksitas | PASS | §11 |
| Strategi/alternatif | PASS | §7 |
| Variasi soal | PASS | 18 latihan + transfer |
| Keputusan revisi | PASS | Draf 1.0 disusun ulang menjadi 2.0 |
| Status/gap | PASS | Tidak ada gap desain kritis pada naskah |

## 17. Catatan batas dan status

- Seluruh soal adalah simulasi Les Cadas, bukan soal resmi TKA.
- Batas digit, jumlah operasi, dan kompleksitas numerik tidak diklaim sebagai batas resmi.
- Tidak ada klaim uji siswa atau efektivitas empiris.
- HTML sumber tidak diubah; tidak ada H5P, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP, Bilangan Real: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, *Teaching Strategies for Improving Algebra Knowledge* (2015, rev. 2019): https://ies.ed.gov/ncee/wwc/practiceguide/20
6. IES/WWC, *Improving Mathematical Problem Solving Grades 4–8* (2012, rev. 2018): https://ies.ed.gov/ncee/WWC/PracticeGuide/16

## Riwayat revisi
- 1.0: draf generasi awal.
- 2.0 (30 Desember 2026): ditulis ulang; cakupan, diagnostik adaptif, 6 contoh, 18 latihan/kunci, strategi, transfer, dan audit desain dilengkapi.
