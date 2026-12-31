# SMP 2.1 — Persamaan Linear Satu Variabel

> **Status: LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL — versi 3.1, 31 Desember 2026.** Seluruh soal merupakan simulasi Les Cadas, bukan soal resmi TKA. Penilaian dilakukan melalui desk review dan verifikasi matematika internal; klaim efektivitas dipisahkan per tingkat pada §17.1.

## 1. Batas kompetensi dan peta sumber

**Inti TKA eksplisit — Elemen Aljabar, sub-elemen Persamaan dan Pertidaksamaan Linier:** “Persamaan linear satu variabel” (portal Kerangka TKA SMP, diperiksa 31 Desember 2026; Perka BSKAP 047/H/AN/2025). Kompetensi mencakup pengetahuan dan pemahaman, aplikasi, dan penalaran: mengenali persamaan, membangun model, menentukan solusi, menafsirkan, dan mengevaluasi penyelesaian. Pertidaksamaan linear satu variabel dan SPLDV adalah sub-elemen tetangga yang dibahas pada bab masing-masing.

| Lapisan | Sumber | Fungsi |
|---|---|---|
| Primer TKA | Portal Kerangka TKA SMP; Perka BSKAP 047/H/AN/2025 | Cakupan persamaan linear satu variabel; level dan bentuk soal |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika 2025 | Pemodelan dan penyelesaian masalah; urutan/prasyarat, bukan batas maksimum TKA |
| Pedagogi | IES/WWC (2015, rev. 2019), *Teaching Strategies for Improving Algebra Knowledge*; IES/REL *Toolkit to Support Evidence-Based Algebra Instruction* | Solved problems, struktur representasi, pemilihan strategi alternatif, bahasa presisi |
| Desain internal | Diagnostik adaptif, latihan, PASS, tingkat kompleksitas | Keputusan Les Cadas, bukan batas resmi |

## 2. Tujuan belajar

Siswa dapat:
1. menjelaskan persamaan sebagai pernyataan bahwa dua ekspresi bernilai sama, dan solusi sebagai nilai variabel yang membuat pernyataan itu benar;
2. menjaga kesetaraan dengan operasi yang sama pada kedua ruas, dan menjelaskan “pindah ruas ganti tanda” hanya sebagai singkatan operasi invers;
3. menyelesaikan persamaan linear satu variabel, termasuk variabel pada kedua ruas, tanda kurung, dan pecahan sederhana;
4. menentukan tiga kemungkinan kasus: solusi tunggal, identitas (semua bilangan real), dan kontradiksi (tidak ada solusi), termasuk perlakuan koefisien nol;
5. membangun persamaan dari masalah cerita, menyelesaikannya, menafsirkan satuan dan domain, serta membedakan solusi persamaan dari solusi konteks;
6. memeriksa solusi dengan substitusi ke persamaan awal dan ke cerita.

## 3. Prasyarat dan diagnostik masuk adaptif

| Prasyarat | Mengapa dibutuhkan | Diagnostik | Bukti siap | Miskonsepsi | Jalur bantuan |
|---|---|---|---|---|---|
| 2.4 bentuk aljabar | Suku, koefisien, suku sejenis, distributif | Sederhanakan 3x+2x | 5x | Menjumlahkan suku tidak sejenis | Micro-lesson suku sejenis (bab 2.4) |
| P0 operasi bilangan bulat | Operasi bertanda muncul pada konstanta dan koefisien | −5+8; 12−17 | 3; −5 | Salah tanda | Garis bilangan (P0) |
| P1 pecahan dan desimal | Pecahan muncul sebagai koefisien dan pada bentuk x/k | Hitung 15/3; berapa 1/2 dari 18? | 5; 9 | Membalik makna pembilang/penyebut | Micro-lesson pecahan (P1) |
| P2 urutan operasi dan tanda kurung | Membaca 2(x+3) dan urutan pengerjaan | 2+3×4 | 14 | Mengerjakan kiri ke kanan tanpa prioritas | Micro-lesson urutan operasi (P2) |
| P3 makna variabel dan substitusi | Menafsirkan solusi dan melakukan cek | Jika x=3, hitung 2x+1 | 7 | x dianggap tanda kali | Micro-lesson variabel (P3) |
| P4 kesetaraan dan operasi invers | Inti metode penyelesaian | Jika 7=7, apa hasilnya bila kedua ruas ditambah 3? | 10=10 | Mengubah satu ruas saja | Model timbangan (P4) |

**Jalur adaptif:** SIAP langsung ke persamaan; HAMPIR SIAP mendapat micro-lesson hanya pada celah yang tampak; PERLU PEMATANGAN diarahkan ke unit prasyarat kritis (P0/P1) atau micro-unit faktor yang relevan, lalu retest. Prasyarat bukan kewajiban bagi siswa yang sudah menunjukkan penguasaan. Retest paralel: 4x+2x; −7+10; jika a=4 hitung a+5; dari 9=9 kurangi 2 pada kedua ruas; hitung 21/3 dan 1/2 dari 30.

## 4. Memahami persamaan

### 4.1 Persamaan dan solusi

Persamaan menyatakan dua ekspresi bernilai sama, misalnya (3x+2=14). Solusi (akar) adalah nilai variabel yang membuat pernyataan benar: untuk x=4, ruas kiri 3(4)+2=14, sama dengan ruas kanan. Ekspresi (3x+2) sendiri tidak mempunyai “nilai x yang menyelesaikan” karena tidak ada tanda sama dengan; ekspresi disederhanakan, persamaan diselesaikan.

### 4.2 Kesetaraan seperti timbangan

Jika dua ruas bernilai sama, melakukan operasi yang sama pada kedua ruas mempertahankan kesetaraan:
- tambahkan atau kurangkan bilangan yang sama pada kedua ruas;
- kalikan kedua ruas dengan bilangan yang sama dan bukan nol;
- bagi kedua ruas dengan bilangan yang sama **bukan nol**.

Jangan mengubah satu ruas saja. Kalimat “pindah ruas ganti tanda” hanyalah singkatan dari operasi invers pada kedua ruas; gunakan singkatan itu hanya setelah alasan timbangan dipahami. Bahasa presisi yang disarankan pedagogi aljabar: “kurangi 5 pada kedua ruas”, bukan “pindahkan 5”.

### 4.3 Bentuk dan tiga kasus persamaan linear satu variabel

Bentuk umum (ax+b=c) atau (ax+b=dx+e). Tujuan manipulasi: isolasi variabel dengan operasi yang menjaga kesetaraan. Setelah disederhanakan ke bentuk (a-d)x=e-b, persamaan linear hanya mempunyai tiga kemungkinan:
- (a-d≠0): **solusi tunggal** x=(e-b)/(a-d);
- (a-d=0) dan (b=e): **identitas** — semua bilangan real adalah solusi;
- (a-d=0) dan (b≠e): **kontradiksi** — tidak ada solusi.

Jangan membagi kedua ruas dengan (a-d) yang bernilai nol; itulah sebabnya kasus kedua dan ketiga dibaca langsung dari pernyataan yang tersisa (misalnya 6=6 benar; 5=9 salah).

### 4.4 Persamaan dari masalah cerita

1. tentukan apa yang dicari;
2. definisikan variabel beserta satuannya;
3. ubah hubungan cerita menjadi persamaan;
4. selesaikan dengan operasi yang sah;
5. tafsirkan jawaban sesuai konteks;
6. cek pada persamaan awal dan pada cerita.

**Solusi persamaan belum tentu solusi konteks.** Jumlah benda/orang harus bilangan cacah; panjang, waktu, dan uang memiliki batas konteks (misalnya tidak negatif). Jika solusi aljabar tidak masuk domain cerita, data atau model perlu diperiksa ulang.

## 5. Gerbang kesiapan awal — PASS prasyarat

Gunakan hasil diagnostik §3 sebelum masuk ke contoh kerja:
- **SIAP:** P0, P3, dan P4 dikuasai; P2 dikuasai sebelum mengerjakan bentuk bertanda kurung; P1 dikuasai sebelum mengerjakan butir pecahan.
- **HAMPIR SIAP:** konsep inti P0/P3/P4 cukup, tetapi masih ada celah P1 atau P2. Lanjutkan latihan inti yang tidak bergantung pada celah tersebut; berikan micro-lesson dan retest sebelum bentuk pecahan atau tanda kurung.
- **PERLU PEMATANGAN:** P0, P3, atau P4 belum stabil. Kembali ke micro-lesson prasyarat yang relevan dan lakukan retest paralel sebelum melanjutkan.

PASS kesiapan awal adalah gerbang prasyarat, **bukan** bukti penguasaan seluruh bab. PASS akhir ditentukan setelah pembelajaran dan latihan pada §13. Siswa yang telah menunjukkan penguasaan tidak perlu mengulang micro-lesson.

## 6. Naskah guru dan pertanyaan pemandu

“Persamaan adalah dua sisi timbangan yang nilainya sama. Kita tidak boleh mengubah satu sisi sendirian. Jika kita mengurangi 5 dari sisi kiri, kita juga mengurangi 5 dari sisi kanan supaya seimbang. Kita ulangi hal yang sama sampai variabel berdiri sendiri. Terakhir, masukkan jawaban kembali untuk memastikan kedua sisi benar-benar sama — dan masukkan juga ke ceritanya.”

| Pertanyaan pemandu | Respons siswa yang diharapkan | Respons guru bila keliru |
|---|---|---|
| “Apa yang harus ditemukan? Apa satuannya?” | Menyebut besaran yang dicari dan satuannya | Minta menunjuk kalimat tanya pada soal |
| “Operasi apa yang menempel pada variabel?” | Misal pada 3x+7: x dikali 3, lalu ditambah 7 | Tulis pita operasi: x → ×3 → +7 |
| “Operasi invers apa yang membukanya?” | Dibalik urutan: kurangi 7, lalu bagi 3 | Tunjukkan timbangan: kurangi 7 dari kedua piring |
| “Apa yang harus dilakukan pada ruas lainnya?” | Operasi yang sama | Tanyakan “kalau hanya sisi kiri yang dikurangi, masih seimbang?” |
| “Setelah disederhanakan, variabelnya ke mana?” | Variabel hilang → baca sisa: benar (identitas) atau salah (kontradiksi) | Uji dua nilai x dan diskusikan mengapa hasilnya selalu sama/selalu beda |
| “Apakah jawaban masuk akal dalam cerita?” | Memeriksa satuan, tanda, dan apakah bilangan cacah bila benda dihitung | Kaitkan dengan domain; bandingkan dengan estimasi kewajaran |

## 7. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Persamaan satu langkah

**DITANYAKAN:** tentukan x pada (x+8=15). **DIKETAHUI:** jumlah x dan 8 adalah 15.
1. **Siapkan:** +8 menempel pada x; lepas dengan mengurangi 8 pada kedua ruas.
2. **Kerjakan:** x+8−8=15−8 → x=7.
3. **Selesaikan:** x=7. **Cek:** 7+8=15.

### Contoh 2 — Koefisien dan konstanta

**DITANYAKAN:** selesaikan (3x+7=22). **DIKETAHUI:** x dikali 3 lalu ditambah 7.
1. **Siapkan:** lepas +7 lebih dulu (operasi terakhir dibuka lebih dulu).
2. **Kerjakan:** 3x+7−7=22−7 → 3x=15; bagi kedua ruas dengan 3 → x=5.
3. **Selesaikan:** x=5. **Cek:** 3(5)+7=22.

### Contoh 3 — Variabel pada kedua ruas

**DITANYAKAN:** selesaikan (5x−12=3x+4). **DIKETAHUI:** variabel di kedua ruas.
1. **Siapkan:** kumpulkan variabel di satu ruas dan konstanta di ruas lain dengan operasi yang sama.
2. **Kerjakan:** kurangi 3x pada kedua ruas: 2x−12=4; tambah 12 pada kedua ruas: 2x=16; bagi 2: x=8.
3. **Selesaikan:** x=8. **Cek:** kiri 5(8)−12=28; kanan 3(8)+4=28.

### Contoh 4 — Tanda kurung

**DITANYAKAN:** selesaikan (2(x+3)=18). **DIKETAHUI:** faktor 2 mengalikan seluruh isi kurung.
1. **Siapkan:** dua jalan sah — bagi kedua ruas dengan 2, atau kembangkan dengan distributif.
2. **Kerjakan:** bagi 2: x+3=9; kurangi 3 pada kedua ruas: x=6.
3. **Selesaikan:** x=6. **Cek:** 2(6+3)=2(9)=18.

### Contoh 5 — Persamaan dengan pecahan sederhana

**DITANYAKAN:** selesaikan (x/3+4=9). **DIKETAHUI:** x dibagi 3, lalu ditambah 4.
1. **Siapkan:** lepas +4; pecahan x/3 dibuka dengan mengalikan kedua ruas dengan 3.
2. **Kerjakan:** x/3=5; kalikan kedua ruas dengan 3: x=15.
3. **Selesaikan:** x=15. **Cek:** 15/3+4=5+4=9.

### Contoh 6 — Memodelkan cerita

**DITANYAKAN:** umur Rani 5 tahun lebih tua dari Dika; jumlah umur mereka 25 tahun. Berapa umur Dika? **DIKETAHUI:** selisih 5; total 25; umur dalam tahun.
1. **Siapkan:** variabel d = umur Dika (tahun); Rani = d+5.
2. **Kerjakan:** d+(d+5)=25 → 2d+5=25 → 2d=20 → d=10.
3. **Selesaikan:** Dika 10 tahun, Rani 15 tahun. **Cek:** 10+15=25 dan 15−10=5; kedua kondisi terpenuhi.

### Contoh 7 — Identitas dan kontradiksi

**DITANYAKAN:** tentukan banyak solusi (a) (2(x+3)=2x+6) dan (b) (4x+5=4x+9). **DIKETAHUI:** setelah penyederhanaan variabel mungkin hilang.
1. **Siapkan:** sederhanakan dengan operasi setara; bila variabel hilang, baca pernyataan yang tersisa.
2. **Kerjakan:** (a) kembangkan: 2x+6=2x+6; kurangi 2x pada kedua ruas: 6=6 (benar). (b) kurangi 4x pada kedua ruas: 5=9 (salah).
3. **Selesaikan:** (a) semua bilangan real adalah solusi (identitas); (b) tidak ada solusi (kontradiksi). **Cek:** (a) x=0 → 6=6 dan x=5 → 16=16, selalu benar; (b) x=1 → 9=13 salah, dan tidak ada x yang membuatnya benar.
Catatan: membagi kedua ruas dengan koefisien variabel yang telah menjadi 0 tidak sah; kasus ini dibaca langsung.

## 8. Latihan bertingkat

Semua butir adalah **simulasi Les Cadas**, bukan soal resmi TKA.

### A. Fondasi
1. Selesaikan x+6=14.
2. Selesaikan x−9=4.
3. Selesaikan 5x=35.
4. Selesaikan x/4=6.
5. Selesaikan 2x+3=13.
6. Periksa apakah x=3 solusi dari 4x−1=11.

### B. Aplikasi
7. Selesaikan 3x−5=16.
8. Selesaikan 4x+7=2x+19.
9. Selesaikan 2(x−4)=10.
10. Selesaikan x/5−2=4.
11. Selesaikan 3(x+2)=2x+11.
12. Tentukan apakah 2(x+3)=2x+6 memiliki satu solusi, tidak ada solusi, atau semua bilangan real sebagai solusi.
13. Tentukan apakah 4x+5=4x+9 memiliki solusi.
14. Harga 3 tiket sama adalah Rp45.000. Berapa harga satu tiket?

### C. Penalaran dan transfer
15. Umur ibu tiga kali umur anak. Jumlah umur mereka 48 tahun. Tentukan umur anak dan umur ibu, lalu cek.
16. Seorang siswa menyelesaikan 2(x+5)=18 menjadi 2x+5=18. Temukan kesalahannya dan perbaiki.
17. Untuk persamaan 3x+6=3(x+2), jelaskan mengapa semua bilangan real menjadi solusi.
18. Sebuah bilangan dikalikan 4, lalu dikurangi 7, hasilnya 29. Bentuk persamaannya, tentukan bilangan itu, dan cek.
19. Kotak berisi bola merah dan biru. Bola merah dua kali jumlah bola biru. Jumlah seluruh bola 25. Rani menyusun persamaan b+b+b=25 dan memperoleh b=25/3≈8,33. Dapatkah ini menjadi jawaban jumlah bola? Jelaskan apa yang harus diperiksa.
20. Buat satu masalah cerita singkat yang model persamaannya berbentuk 2x+3=17 (atau bentuk setara). Tuliskan variabel dan satuannya, selesaikan, lalu cek pada cerita.

## 9. Kunci dan pembahasan

**A. Fondasi**
1. Kurangi 6 pada kedua ruas: x=14−6=**8**. Cek: 8+6=14.
2. Tambah 9 pada kedua ruas: x=4+9=**13**. Cek: 13−9=4.
3. Bagi kedua ruas dengan 5: x=**7**. Cek: 5×7=35.
4. Kalikan kedua ruas dengan 4: x=**24**. Cek: 24/4=6.
5. Kurangi 3 pada kedua ruas: 2x=10; bagi 2: x=**5**. Cek: 2(5)+3=13.
6. Substitusi: 4(3)−1=11 — **ya**, x=3 solusi.

**B. Aplikasi**
7. Tambah 5: 3x=21; bagi 3: x=**7**. Cek: 3(7)−5=16.
8. Kurangi 7 pada kedua ruas: 4x=2x+12; kurangi 2x pada kedua ruas: 2x=12; bagi 2: x=**6**. Cek: 4(6)+7=31 dan 2(6)+19=31.
9. Bagi kedua ruas dengan 2: x−4=5; tambah 4: x=**9**. Cek: 2(9−4)=10.
10. Tambah 2: x/5=6; kalikan 5: x=**30**. Cek: 30/5−2=4.
11. Kembangkan: 3x+6=2x+11; kurangi 2x pada kedua ruas: x+6=11; kurangi 6: x=**5**. Cek: 3(5+2)=21 dan 2(5)+11=21.
12. Kembangkan: 2x+6=2x+6; kurangi 2x: 6=6 benar → **semua bilangan real** (identitas).
13. Kurangi 4x pada kedua ruas: 5=9 salah → **tidak ada solusi** (kontradiksi).
14. Misal t harga satu tiket: 3t=45.000 → t=**Rp15.000**. Cek: 3×15.000=45.000.

**C. Penalaran dan transfer**
15. Misal umur anak a tahun; ibu 3a. a+3a=48 → 4a=48 → a=**12**; ibu 3a=**36**. Cek: 12+36=48 dan 36=3×12.
16. Kesalahan: 2 hanya dikalikan ke x, tidak ke 5. Distributif: 2x+10=18 → 2x=8 → x=**4**. Cek: 2(4+5)=18.
17. Kembangkan ruas kanan: 3x+6=3x+6 — pernyataan benar untuk setiap x (identitas); mengurangi 3x memberi 6=6. Karena tidak ada x yang membatasi, **semua bilangan real** solusinya.
18. Misal bilangan n: 4n−7=29 → 4n=36 → n=**9**. Cek: 4(9)−7=29.
19. Jumlah bola harus bilangan cacah; b=25/3 bukan bilangan cacah, jadi **bukan solusi konteks** meskipun sahih secara aljabar (3b=25 benar). Yang harus diperiksa: data soal (mungkin totalnya bukan 25, atau perbandingannya bukan 2:1) atau modelnya. Pelajaran: solusi persamaan belum tentu solusi konteks.
20. Contoh jawaban (banyak jawaban benar): “Harga 2 pulpen sama ditambah ongkos kirim Rp3.000 menjadi Rp17.000. Berapa harga satu pulpen?” → 2p+3.000=17.000 → 2p=14.000 → p=**Rp7.000**. Cek: 2(7.000)+3.000=17.000; harga dalam rupiah bulat — masuk akal.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| “Pindah ruas ganti tanda” sebagai mantra | Operasi setara tidak terlihat | Tulis operasi yang sama pada kedua ruas secara eksplisit; bahasa presisi “kurangi 5 pada kedua ruas” |
| Operasi hanya pada satu ruas | Nilai kesetaraan berubah | Model timbangan; uji dengan substitusi sebelum-sesudah |
| Membagi dengan koefisien nol | Pembagian nol tidak terdefinisi; kasus identitas/kontradiksi terlewat | Bandingkan 2x+6=2(x+3) dan 4x+5=4x+9; baca sisa setelah variabel hilang |
| Semua persamaan dianggap bersolusi tunggal | Kasus identitas/kontradiksi diabaikan | Tiga kasus §4.3; latihan 12, 13, 17 |
| Solusi persamaan langsung dianggap jawaban cerita | Domain konteks diabaikan | Latihan 19; periksa cacah/positif/satuan |
| Distribusi tidak menyentuh semua suku | Faktor di luar kurung hanya menempel sebagian | Warna/kurung: 2(x+5)=2x+10; latihan 16 |
| x dianggap tanda kali | Variabel belum dimaknai sebagai bilangan | P3: substitusi nilai ke variabel |

## 11. Batas kompleksitas — TKA vs CP vs desain internal

| Dimensi | Pernyataan resmi TKA | Bukti | Batas CP/kurikulum | Desain inti Les Cadas | Pengayaan | Alasan/status |
|---|---|---|---|---|---|---|
| Jenis persamaan | “Persamaan linear satu variabel” eksplisit; bentuk soal PG, PGK MCMA, PGK Kategori | Portal SMP elemen Aljabar, diperiksa 31 Desember 2026; Perka 047 | CP Fase D: menyelesaikan dan memodelkan PLSV | ax+b=c dan ax+b=dx+e; satu variabel berpangkat satu | Persamaan dengan parameter | Keputusan desain; rentang internal, bukan batas resmi |
| Kasus solusi | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa. | Matriks tidak membedakan kasus | — | Solusi tunggal, identitas, kontradiksi; larangan membagi koefisien nol | Keluarga persamaan (a−d) mendekati nol | Kasus ini menjadi target desain penalaran internal; sumber resmi yang diperiksa tidak merinci klasifikasi kasus solusi. |
| Jenis bilangan | Cakupan bilangan mencakup bulat, rasional, irasional, berpangkat bulat, akar, notasi ilmiah | Portal SMP (catatan cakupan bilangan) | Fase D: operasi bilangan rasional | Inti: bilangan bulat; pecahan sederhana (penyebut 3–5) setelah P1 siap | Desimal; koefisien pecahan campuran | Pecahan muncul bila prasyarat siap; tanpa kompleksitas yang tidak perlu |
| Langkah penyelesaian | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa. | — | — | Satu-dua transformasi utama; maksimal satu tanda kurung; variabel pada dua ruas | Multi-kurung, pecahan berlapis | Sesuai beban kognitif jenjang; keputusan desain |
| Domain dan interpretasi | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa. | — | Pemodelan konteks Fase D | Solusi konteks diperiksa (cacah, positif, satuan); bedakan solusi persamaan vs konteks | Domain rasional dengan justifikasi | Inti penalaran TKA (menafsirkan, menyimpulkan) |
| Target waktu per butir | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa. | — | — | Tidak dipakai sebagai standar pada naskah ini | — | Angka waktu pada dokumen induk berstatus hipotesis simulasi internal |

## 12. Kisi-kisi mini

| Indikator | Stimulus | Level (alasan) | Bentuk respons |
|---|---|---|---|
| Mengenali persamaan dan solusi | Ekspresi vs persamaan; kandidat nilai | Pemahaman (mengidentifikasi, memahami informasi) | PG; PGK kategori |
| Menyelesaikan PLSV | Persamaan satu/dua tahap, kurung, pecahan | Aplikasi (menerapkan prosedur) | PG/isian |
| Mengidentifikasi kasus identitas/kontradiksi | Persamaan hasil penyederhanaan | Penalaran (menganalisis struktur) | PGK kategori; PGK MCMA |
| Memodelkan konteks | Cerita harga/umur/jumlah | Aplikasi (memodelkan) | PG/uraian |
| Mengevaluasi langkah siswa | Pekerjaan mengandung kesalahan | Penalaran (mengevaluasi) | PGK kategori/uraian |
| Menilai kewajaran solusi konteks | Solusi non-cacah pada konteks benda | Penalaran (menyimpulkan dari domain) | PGK kategori |

Satu indikator dapat muncul pada beberapa level; tidak ada klaim prediksi frekuensi kemunculan butir.

## 13. GERBANG PASS AKHIR

Siswa dinyatakan PASS (target desain, bukan hasil uji) jika dapat:
1. menjelaskan kesetaraan dengan bahasa operasi dua ruas;
2. menyelesaikan persamaan satu/dua tahap termasuk variabel di kedua ruas, tanda kurung, dan pecahan sederhana;
3. membedakan solusi tunggal, identitas, dan kontradiksi, serta menjelaskan larangan membagi dengan nol;
4. memodelkan cerita menjadi persamaan, menyelesaikan, dan menafsirkan satuan/domain;
5. memeriksa solusi dengan substitusi ke persamaan awal dan ke cerita.

Kesalahan mengubah satu ruas saja atau membagi dengan nol wajib diremediasi meskipun skor total tinggi. Rubrik lulus internal: seluruh butir fondasi benar; sedikitnya 6 dari 8 butir aplikasi benar; sedikitnya 4 dari 6 butir penalaran benar dengan alasan sahih.

## 14. Strategi cepat setelah PASS

| Strategi | Dasar | Cocok untuk | Batas/kontra-contoh | Cek |
|---|---|---|---|---|
| Operasi invers dua ruas | Sifat kesetaraan (§4.2) | Bentuk rutin ax+b=c | Jangan mengubah satu ruas saja; jangan membagi dengan nol | Substitusi ke persamaan awal |
| Sederhanakan struktur dulu | Distributif dan suku sejenis | Variabel pada dua ruas, tanda kurung | Distribusi harus menyentuh semua suku dan tandanya | Kembangkan kembali / substitusi |
| Inspeksi/penalaran balik | Definisi solusi | Kandidat kecil yang jelas | Bukan metode umum bila kandidat tidak jelas; gagal total pada kontradiksi | Substitusi penuh |

**Inspeksi untuk kandidat kecil:** pada (3x+2=11), menguji x=3 langsung memberi 3(3)+2=11. Berguna untuk memeriksa kandidat kecil, bukan menggantikan penyelesaian umum.

**Head-to-head 1 — dua urutan operasi invers pada (4x+8=2x+20):**
- Kurangi suku x dahulu: −2x kedua ruas → 2x+8=20 → −8 kedua ruas → 2x=12 → x=6.
- Kurangi konstanta dahulu: −8 kedua ruas → 4x=2x+12 → −2x kedua ruas → 2x=12 → x=6.
- Keduanya sah dengan tiga keputusan inti; tidak ada urutan yang selalu unggul — pilih yang membuat ekspresi mudah dibaca.

**Head-to-head 2 — langsung bagi vs kembangkan dulu pada (2(x−4)=10):**
- Bagi kedua ruas dengan 2: x−4=5 → x=9 (dua keputusan inti).
- Kembangkan dulu: 2x−8=10 → +8 → 2x=18 → ÷2 → x=9 (tiga keputusan inti).
- Keduanya sah; bagi-dulu lebih ringkas di sini. Peringatan: bagi-dulu bisa memunculkan pecahan lebih awal, misalnya (2(x−5)=13) menjadi x−5=6,5; kembangkan-dulu menjaga bilangan bulat lebih lama (2x=23 → x=11,5). Pilih sesuai kenyamanan bilangan.

**Head-to-head 3 — inspeksi vs operasi invers pada (4x+8=2x+20):**
- Inspeksi: mencoba x=6 memberi kiri 32 dan kanan 32 — jadi x=6 memang solusi. Namun, satu uji kandidat hanya membuktikan bahwa kandidat itu memenuhi persamaan, bukan bahwa solusi tersebut tunggal. Pada (4x+8=2x+31), kandidat juga tidak mudah ditebak.
- Operasi invers: −8 kedua ruas → 4x=2x+12 → −2x → 2x=12 → ÷2 → x=6. Tiga keputusan inti, bekerja untuk semua koefisien.
- Keputusan: operasi invers adalah metode utama; inspeksi menjadi pemeriksa cepat untuk kandidat kecil.

## 15. TRANSFER

1. Sebuah paket berisi 4 barang identik dan biaya bungkus Rp6.000. Total harga Rp50.000. Tentukan harga satu barang.
2. Keliling segitiga sama sisi adalah 3x+6 cm. Jika keliling 30 cm, tentukan x dan panjang satu sisi sesuai model.
3. Buat satu persamaan yang memiliki semua bilangan real sebagai solusi dan satu persamaan yang tidak memiliki solusi; jelaskan ciri keduanya setelah disederhanakan.
4. Jelaskan mengapa persamaan 2x+4=2(x+2) tidak dapat digunakan untuk menentukan satu nilai x tertentu.
5. Ganti konteks pada latihan 20 menjadi masalah kecepatan/jarak sederhana (misal: jarak tempuh dengan laju tetap dan jarak awal) yang menghasilkan persamaan linear satu variabel; selesaikan dan cek domain (waktu tidak negatif).

### Panduan jawaban transfer
1. 4b+6.000=50.000 → 4b=44.000 → b=Rp11.000; cek 4(11.000)+6.000=50.000.
2. 3x+6=30 → x=8. Karena keliling segitiga sama sisi = 3 × sisi, sisi = (3x+6)/3 = x+2 = 10 cm; cek 3×10=30 cm.
3. Identitas: x+2=x+2 (atau 2x+4=2(x+2)) — setelah penyederhanaan diperoleh pernyataan benar. Kontradiksi: x+2=x+3 — setelah penyederhanaan diperoleh pernyataan salah. Substitusi nilai tertentu dapat menguji dugaan, tetapi penyederhanaan yang membuktikan kasus berlaku untuk semua nilai atau tidak memiliki solusi.
4. Karena 2x+4=2x+4 benar untuk setiap x; tidak ada satu nilai khusus.
5. Contoh: “Rani berjalan dengan laju tetap 4 km/jam setelah sudah 3 km dari rumah; total jarak 17 km” → 3+4t=17 → t=3,5 jam; cek 3+4(3,5)=17 dan t≥0.

## 16. Riset pedagogi dan keputusan desain

1. **IES/WWC (2015, rev. 2019), *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students*** — tiga rekomendasi terverifikasi pada halaman resmi panduan (kelas 6–12): (1) gunakan soal terselesaikan agar siswa menganalisis penalaran aljabar; (2) ajarkan pemanfaatan struktur representasi aljabar; (3) ajarkan pemilihan strategi alternatif secara sengaja. Penerapan: contoh kerja DITANYAKAN/DIKETAHUI/Tiga Langkah, analisis langkah keliru (latihan 16), tiga head-to-head (§14). Rating bukti per rekomendasi (minimal/moderat) dicatat pada dokumen induk §30.34.5. https://ies.ed.gov/ncee/wwc/practiceguide/20
2. **IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*** — materi pendamping rekomendasi WWC; modul resminya memuat telaah langkah penyelesaian (“subtracting 8 from both sides is a valid …”) dan penekanan bahasa matematika presisi pada operasi kedua ruas (“Precise math language … both sides of the equation”). Penerapan: bahasa “kurangi 5 pada kedua ruas” pada seluruh naskah dan naskah guru; analisis pekerjaan siswa pada latihan 16. Verifikasi melalui berkas resmi toolkit (introduction dan Module 2); halaman utama bertanda waktu tunggal saat audit — dicatat apa adanya. https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/
3. Kedua sumber adalah dukungan desain pedagogi dari konteks AS; bukan norma TKA Indonesia dan bukan bukti efektivitas Les Cadas. Tidak ada klaim metode paling cepat/efektif.

## 17. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 17.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain (0–2 per dimensi; maksimum 16) — bukan data siswa:

| Strategi | Benar | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Operasi invers dua ruas | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 |
| Sederhanakan struktur dulu | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 |
| Inspeksi/penalaran balik | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 |

Tingkat klaim dipisahkan (§27.7): ketiganya **valid secara matematis** (diverifikasi pada §18) dan **layak secara desain** (skor 14–16, batas dan cek tersedia); **efektif pada siswa: BELUM DIUJI** — waktu/akurasi/retensi siswa tidak diukur dalam audit desain ini, dan tidak ada klaim keunggulan empiris. Skor 15/16 inspeksi mencerminkan efisiensi terbatas pada kandidat kecil (kontra: latihan 13).

### 17.2 Pemetaan butir per strategi (§27.6)

| Strategi | Rutin (≥2) | Variasi (≥2) | Kontra/batas (≥1) | Transfer/penalaran (≥1) |
|---|---|---|---|---|
| Operasi invers dua ruas | Contoh 1–2; latihan 1–3, 5, 7 | Latihan 8 (variabel dua ruas); latihan 4, 10 (pecahan) | Latihan 13 (koefisien nol → jangan membagi; 5=9) | Latihan 15 (model umur); transfer 1 (paket) |
| Sederhanakan struktur dulu | Contoh 4; latihan 9 | Contoh 3 (tanpa kurung); latihan 11 (kurung + variabel dua ruas) | Latihan 16 (distribusi salah) | Latihan 17 (jelaskan identitas lewat struktur) |
| Inspeksi/penalaran balik | Latihan 6 (uji kandidat); contoh inspeksi §14 (3x+2=11) | Uji kandidat pada latihan 8 (x=6) dan latihan 11 (x=5) | Latihan 13: beberapa tebakan yang gagal tidak membuktikan tidak ada solusi; bukti harus melalui reduksi 5=9 | Transfer 3: substitusi menguji dugaan, sedangkan penyederhanaan membuktikan identitas/kontradiksi |

Seluruh butir pemetaan diverifikasi hitung ulang (§18).

### 17.3 Delapan pertanyaan §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Acuannya dari mana | PASS | Peta sumber §1; “persamaan linear satu variabel” terverifikasi pada portal SMP 31 Desember 2026; CP dipisahkan sebagai urutan/prasyarat. |
| 2. Apa yang perlu dikembangkan/diperbaiki | PASS (diperbaiki pada versi ini) | Versi 2.0 belum memuat prasyarat P1 pecahan pada diagnostik, contoh identitas/kontradiksi, pemetaan butir per strategi §27.6, head-to-head struktur dan inspeksi, spesifikasi visual, dan daftar hitung ulang; duplikasi judul bagian 16 diperbaiki. Semua dilengkapi pada versi 3.0. |
| 3. Penyelesaian | PASS | 7 contoh, 20 latihan, 5 transfer, dan seluruh cek dihitung ulang independen — 70 pemeriksaan eksak: 0 kegagalan (§18). |
| 4. Prasyarat | PASS (dilengkapi) | 2.4, P0, P1 (baru), P2, P3, P4 dengan diagnostik, miskonsepsi, jalur bantuan, dan retest paralel; jalur adaptif SIAP/HAMPIR SIAP/PERLU PEMATANGAN. |
| 5. Penjelasan | PASS | Model timbangan §4.2; naskah guru dengan tabel pertanyaan pemandu, respons diharapkan, dan respons korektif §6. |
| 6. Batas | PASS | §11 memisahkan pernyataan resmi (verbatim + bukti), CP, desain internal, pengayaan; dimensi tanpa dasar resmi memakai kalimat “Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa.” |
| 7. Cara cepat | PASS (diperkuat) | Tiga strategi dengan dasar, batas, kontra-contoh, dan cek; tiga head-to-head termasuk struktur vs langsung dan inspeksi vs invers pada soal yang sama; larangan membagi koefisien nol. |
| 8. Klaim pedagogis | PASS | Riset dipetakan ke penerapan konkret; rating bukti dicatat dengan atribusi; klaim efektivitas dipisahkan per tingkat (§17.1) tanpa klaim empiris. |

### 17.4 Kartu audit 12 komponen §28.2

| Komponen | Status | Bukti |
|---|---|---|
| 1. Identitas/cakupan | PASS | Persamaan linear satu variabel; tetangga (pertidaksamaan, SPLDV) dipisahkan ke babnya. |
| 2. Peta sumber | PASS | §1 lapisan sumber dengan fungsi; tanggal pemeriksaan. |
| 3. Kelengkapan | PASS | Konsep, 7 contoh, 20 latihan + kunci pembahasan penuh, 5 transfer, strategi, remediasi. |
| 4. Definisi/notasi/domain | PASS | Persamaan vs ekspresi; solusi/akar; tiga kasus; larangan bagi nol; domain konteks. |
| 5. Prosedur | PASS | Tiga Langkah dengan jawaban antara pada seluruh contoh; operasi dua ruas eksplisit pada pembahasan. |
| 6. Prasyarat/diagnostik | PASS | Enam prasyarat + retest paralel; jalur adaptif. |
| 7. Naskah guru | PASS | §6 dengan pertanyaan pemandu, respons diharapkan, koreksi. |
| 8. Batas kompleksitas | PASS | §11 enam dimensi, resmi/CP/desain/pengayaan terpisah. |
| 9. Strategi/alternatif | PASS | §14 + §17.1–17.2: skor rubrik, pemetaan butir, tiga tingkat klaim. |
| 10. Variasi | PASS (diperluas) | Fondasi 6, aplikasi 8, penalaran 6 termasuk domain konteks dan konstruksi soal; identitas/kontradiksi, kurung, pecahan, pemodelan. |
| 11. Keputusan revisi | PASS | Riwayat revisi mencatat perubahan 2.0→3.0 dan alasannya. |
| 12. Status/gap | PASS | Tidak ada gap naskah kritis; keterbatasan akses sumber dicatat jujur (§20). |

## 18. Daftar hitung ulang seluruh contoh, latihan, dan transfer

Seluruh butir diselesaikan ulang dua kali: manual dan dengan penyelesai pecahan eksak (70 pemeriksaan, 0 kegagalan).

| Butir | Bentuk | Solusi terverifikasi | Cek |
|---|---|---|---|
| Contoh 1 | x+8=15 | x=7 | 7+8=15 |
| Contoh 2 | 3x+7=22 | x=5 | 3(5)+7=22 |
| Contoh 3 | 5x−12=3x+4 | x=8 | 28=28 |
| Contoh 4 | 2(x+3)=18 | x=6 | 2(9)=18 |
| Contoh 5 | x/3+4=9 | x=15 | 5+4=9 |
| Contoh 6 | d+(d+5)=25 | d=10; Rani 15 | 10+15=25; selisih 5 |
| Contoh 7a | 2(x+3)=2x+6 | identitas | x=0→6=6; x=5→16=16 |
| Contoh 7b | 4x+5=4x+9 | kontradiksi | x=1→9≠13 |
| Latihan 1 | x+6=14 | x=8 | 8+6=14 |
| Latihan 2 | x−9=4 | x=13 | 13−9=4 |
| Latihan 3 | 5x=35 | x=7 | 5×7=35 |
| Latihan 4 | x/4=6 | x=24 | 24/4=6 |
| Latihan 5 | 2x+3=13 | x=5 | 13 |
| Latihan 6 | uji x=3 pada 4x−1 | solusi | 12−1=11 |
| Latihan 7 | 3x−5=16 | x=7 | 16 |
| Latihan 8 | 4x+7=2x+19 | x=6 | 31=31 |
| Latihan 9 | 2(x−4)=10 | x=9 | 2(5)=10 |
| Latihan 10 | x/5−2=4 | x=30 | 6−2=4 |
| Latihan 11 | 3(x+2)=2x+11 | x=5 | 21=21 |
| Latihan 12 | 2(x+3)=2x+6 | semua bilangan real | distribusi identik |
| Latihan 13 | 4x+5=4x+9 | tidak ada solusi | 5=9 salah |
| Latihan 14 | 3t=45.000 | Rp15.000 | 45.000 |
| Latihan 15 | a+3a=48 | anak 12; ibu 36 | 48; 36=3×12 |
| Latihan 16 | 2x+10=18 | x=4 | 2(9)=18 |
| Latihan 17 | 3x+6=3(x+2) | semua bilangan real | 3x+6=3x+6 |
| Latihan 18 | 4n−7=29 | n=9 | 36−7=29 |
| Latihan 19 | 3b=25 | b=25/3 — bukan cacah | solusi aljabar sahih, konteks tidak |
| Latihan 20 | 2p+3.000=17.000 | Rp7.000 | 17.000 |
| Transfer 1 | 4b+6.000=50.000 | Rp11.000 | 50.000 |
| Transfer 2 | 3x+6=30 | x=8; sisi 10 cm | 30 cm |
| Transfer 3 | x+2=x+2; x+2=x+3 | identitas; kontradiksi | penyederhanaan langsung |
| Transfer 4 | 2x+4=2(x+2) | semua bilangan real | 2x+4=2x+4 |
| Transfer 5 | 3+4t=17 | t=3,5 jam | 3+14=17; t≥0 |
| Head-to-head 2b | 2(x−5)=13 | x=11,5 | 2(6,5)=13 |
| Head-to-head 3 var | 4x+8=2x+31 | x=11,5 | 54=54 |

## 19. Spesifikasi visual

Aset yang direncanakan (status: **BELUM DIBUAT**; seluruh soal naskah dapat dijawab tanpa gambar):
1. **Model timbangan** untuk x+8=15: dua piring — kiri berisi kotak bertanda x dan 8 koin satuan, kanan 15 koin; versi kedua menampilkan pengurangan 8 koin dari kedua piring sehingga kotak x sejajar 7 koin. Legenda: kotak = nilai x yang sama di setiap kemunculan; koin = satuan.
2. **Pita operasi** untuk 3x+7=22: x → ×3 → +7 pada ruas kiri, sejajar 22 pada ruas kanan; panah balik menunjukkan invers (−7, ÷3). Anti-ambigu: arah panah dan label operasi wajib.
3. **Diagram tiga kasus** pada garis bilangan: (a-d)x=e-b dengan tiga cabang — solusi tunggal (satu titik), identitas (seluruh garis bilangan), kontradiksi (garis kosong dengan pernyataan salah). Anti-ambigu: label kasus dan contoh angka pada tiap cabang.
Pemeriksaan anti-ambigu: nilai kotak konsisten, satuan koin seragam, tanda operasi eksplisit, warna bukan satu-satunya penanda.

## 20. Catatan batas dan status

- Seluruh soal adalah simulasi Les Cadas; tidak ada butir yang diklaim sebagai soal resmi TKA, dan tidak ada contoh resmi portal yang direproduksi.
- Portal Kerangka TKA SMP diperiksa langsung 31 Desember 2026; halaman utama IES/REL Algebra Toolkit hanya dapat dikonfirmasi melalui berkas resmi toolkit (introduction dan Module 2) — keterbatasan ini dicatat apa adanya.
- PDF Perka BSKAP 047/H/AN/2025 dan Kepka 046/H/KR/2025 tidak dapat diunduh saat audit; cakupan diverifikasi melalui portal resmi dan rumusan CP Fase D dikorroborasi melalui salinan resmi terbitan.
- Materi bergantung pada 2.4 Bentuk Aljabar dan unit prasyarat P0–P4 (§3); siswa yang telah menunjukkan penguasaan tidak perlu mengulang.
- Tidak ada H5P, deployment, cloud provisioning, perubahan HTML sumber, atau branch selain main.
- **Keputusan akhir: LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL.** Delapan pertanyaan dan 12 komponen PASS dengan bukti; tidak ada kesalahan matematika/cakupan kritis.

## 21. Referensi

1. Pusat Asesmen Pendidikan, Kerangka TKA Matematika SMP/MTs, elemen Aljabar (diperiksa 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Matematika Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students* (2015, rev. 2019): https://ies.ed.gov/ncee/wwc/practiceguide/20
6. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction* (introduction; Module 2): https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/
7. Materi internal: rangkuman materi TKA Matematika SMP.html, subbab 2.1 (bahan pemahaman awal); analisis matematis independen pada naskah ini.

## Riwayat revisi
- 1.0: bahan awal HTML.
- 2.0 (30 Desember 2026): naskah ditulis ulang; diagnostik, 6 contoh, 18 latihan/kunci, strategi, transfer, riset, dan audit dilengkapi.
- 3.0 (31 Desember 2026): audit substantif ulang — judul bagian audit yang terduplikasi diperbaiki; prasyarat P1 pecahan ditambahkan pada diagnostik beserta retest paralel; contoh 7 (identitas dan kontradiksi) ditambahkan; tiga kasus solusi dan larangan membagi koefisien nol dipertegas (§4.3); naskah guru diperlengkapi tabel respons diharapkan/koreksi; ditambah head-to-head struktur-vs-langsung dan inspeksi-vs-invers pada soal yang sama; latihan ditambah 2 butir penalaran (domain konteks; konstruksi soal) menjadi 20; pembahasan kunci diperbaiki agar operasi dua ruas eksplisit dan interpretasi lengkap; pemetaan butir per strategi §27.6 ditambahkan; tingkat klaim strategi dipisahkan; matriks batas enam dimensi; kisi-kisi ditambah stimulus dan alasan level; daftar hitung ulang dan spesifikasi visual ditambahkan; seluruh butir diverifikasi independen (70 pemeriksaan eksak, 0 gagal).
- 3.1 (31 Desember 2026): urutan belajar diperjelas dengan PASS kesiapan prasyarat dan PASS akhir sebelum strategi cepat; strategi cepat dipindahkan setelah gerbang PASS akhir; operasi perkalian dua ruas dibatasi pada pengali bukan nol; batas klaim kasus solusi diperjelas; bukti inspeksi dibedakan dari pembuktian umum; kunci transfer 2 ditulis lengkap; salah ketik dan spesifikasi diagram garis bilangan diperbaiki.

### Cross-audit CA-001 — Penomoran kanonik dan dependensi aljabar (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P1 (register cross-audit; tidak ada salah nomor yang perlu diperbaiki pada isi bab ini)
- **Materi pembanding:** SMP 2.1 Persamaan Linear Satu Variabel; SMP 2.4 Bentuk Aljabar; SMP 2.3 SPLDV
- **Lokasi yang diperiksa:** judul bab, §1 batas kompetensi, tabel prasyarat/diagnostik, rujukan silang, dan riwayat revisi yang relevan.
- **Bukti dan analisis:** ACUAN-UTAMA menetapkan SMP 2.2 adalah Pertidaksamaan Linear Satu Variabel; prasyaratnya mencakup SMP 2.1 dan SMP 2.4. Penomoran pedagogis ini berbeda dari nomor subbab pada HTML sumber lama; keduanya tidak boleh dicampur.
- **Keputusan:** pertahankan nomor dan substansi bab; koreksi dilakukan pada peta prasyarat dan register cross-audit.
- **Tindakan/revisi:** tidak ada perubahan matematika; catatan ini ditambahkan untuk menjaga keterlacakan lintas bab.
- **Verifikasi:** file diambil dari branch `main` dan dibandingkan dengan ACUAN-UTAMA §30.32.8–§30.32.9 dan §30.52–§30.55.
- **Commit:** dicatat pada log commit cross-audit.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — catatan ini tidak menggantikan audit ulang seluruh butir.
- Pemeriksaan representatif: Contoh 3–7 (x=8; x=6; x=15; umur 10/15; identitas/kontradiksi), latihan 8–20, termasuk konteks bilangan cacah pada latihan 19 dan model 2p+3.000=17.000 pada latihan 20. Hasil yang diperiksa konsisten; belum merupakan penghitungan ulang setiap butir 1–20.
- **Batas:** contoh, latihan, transfer, opsi, dan kunci yang tidak disebut eksplisit belum boleh dianggap sudah dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 7 contoh kerja; 20 latihan dengan 20 entri kunci; 0 PG; 0 PGK; 5 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–20; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
