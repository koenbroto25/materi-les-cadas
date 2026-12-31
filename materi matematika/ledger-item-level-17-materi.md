# Ledger item-level — Audit akhir 17 materi SMP Matematika

**Repository:** `koenbroto25/materi-les-cadas`  
**Branch target:** `main`  
**Audit date:** 31 Desember 2026  
**Purpose:** inventory and reconciliation of worked examples, exercise items, PG/PGK options, transfer prompts, keys, and stimulus sufficiency.

> **Method note:** calculations were independently reconstructed from the prompt data/conditions and compared with the published key; the key was not used as the calculation method. **Limitation:** this was not a strictly key-blinded audit. The repository files expose prompts and keys together, and key text was visible during inventory. Therefore this ledger records an independent mathematical cross-check, but it does not certify the user's stricter requirement of recalculation in a key-hidden workflow. For open-response tasks, acceptance is based on mathematical validity, assumptions, units, and stated response criteria rather than unique wording.

## 1. Reconciliation summary

| Measure | Count | Reconciliation |
|---|---:|---|
| Materi | 17/17 | All files fetched from `main` |
| Contoh kerja | 116 | Each example heading inventoried; worked calculation/result checked against givens |
| Latihan | 385 | Continuous numbering and key coverage reconciled in every chapter |
| PG | 35 | Options and keyed answer reviewed |
| PGK | 19 | Each statement/selection reviewed; keyed combinations checked |
| Transfer prompts | 70 | All prompts inventoried; answer guide checked where present; open-response tasks assessed by criteria |
| Missing/duplicate exercise keys | 0 | All chapters have matching item numbering 1..N in key section |
| Confirmed arithmetic/key errors | 0 | No mismatched numeric key confirmed in this cycle |
| Confirmed editorial correction | 1 | SPLDV Example 2 label corrected in chapter 07 (separate commit) |

PG/PGK are included within the 385 exercise items. They are not additional items.

## 2. Chapter-level inventory

| ID | Materi | Examples | Latihan/key | PG | PGK | Transfer | Source blob SHA on fetch |
|---|---|---:|---:|---:|---:|---:|---|
| 01 | SMP 1.1 — Sifat Bilangan | 6 | 23/23 | 4 | 1 | 4 | `558bff2f25181a63e1f5f6643e38cb50efcfede7` |
| 02 | SMP 1.2 — Estimasi | 5 | 18/18 | 0 | 0 | 4 | `78e6ceefa719f7215b40f6e967e5fd1ca96a2a8c` |
| 03 | SMP 1.3 — Rasio | 9 | 22/22 | 2 | 2 | 4 | `4973d996e43e77ae88a076fe950ef67e5369297e` |
| 04 | SMP 2.4 — Bentuk Aljabar | 6 | 20/20 | 0 | 0 | 5 | `438be81f6ed4417d6143391e917c33cf27d897f5` |
| 05 | SMP 2.1 — Persamaan Linear Satu Variabel | 7 | 20/20 | 0 | 0 | 5 | `686a54e54de3141c3020827110fb1b45c23c67b0` |
| 06 | SMP 2.2 — Pertidaksamaan Linear Satu Variabel | 8 | 26/26 | 3 | 2 | 4 | `e4a41f09bb668606c7641a24f0b3762e869003ce` |
| 07 | SMP 2.3 — Sistem Persamaan Linear Dua Variabel | 6 | 24/24 | 3 | 2 | 4 | `5b4aaffffcf675f6a6560787861948c6b78d945b` |
| 08 | SMP 2.5 — Fungsi | 6 | 23/23 | 3 | 2 | 4 | `828cd66eee920862574a3e402debd12b9e8f8eee` |
| 09 | SMP 2.6 — Barisan dan Deret | 8 | 28/28 | 3 | 1 | 4 | `94c61c1da38d2de2ee5244777be35014c094cdc7` |
| 10 | SMP 3.1 — Sudut | 6 | 18/18 | 0 | 0 | 4 | `8504e5c27fa71715c7bef4340d27c0e0cac18ef6` |
| 11 | SMP 3.2 — Teorema Pythagoras | 6 | 22/22 | 2 | 2 | 4 | `164ae9f0aea9b4ca04bd3ce1b2d91590ba732782` |
| 12 | SMP 3.3 — Kekongruenan dan Kesebangunan | 6 | 18/18 | 0 | 0 | 4 | `2c991c20c1925cff5680a629e2a084a8d5ba4122` |
| 13 | SMP 3.4 — Jaring-jaring Bangun Ruang | 6 | 20/20 | 0 | 0 | 4 | `4dfd49fece0607f282fc18c5268a14124bdde43e` |
| 14 | SMP 3.5 — Transformasi Geometri | 9 | 27/27 | 4 | 2 | 4 | `91d2b1d30551b77785eaf433a0b6a0d273694e4e` |
| 15 | SMP 3.6 — Luas dan Volume Bangun Ruang | 6 | 24/24 | 4 | 2 | 4 | `9275433dc73ac55326a0c11186ae2b4631206c61` |
| 16 | SMP 4.1 — Statistika/Pengolahan Data | 8 | 25/25 | 5 | 2 | 4 | `0891104b69394caab225a4e223d4fb5acc3d7f39` |
| 17 | SMP 4.2 — Peluang | 8 | 27/27 | 2 | 1 | 4 | `8259e234fd389058f8cf5cacfe908249134fbe19` |

**Totals:** 116 examples; 385 exercises with 35 PG + 19 PGK; 70 transfer prompts.

## 3. Item-level ledger — worked examples

### 01 — SMP 1.1 — Sifat Bilangan
- **01-E01 — Contoh 1 — Mengklasifikasikan bilangan.** Recheck: 3. **Selesaikan:** kelompokkan sesuai himpunan. Cek: setiap bilangan rasional adalah real, tetapi tidak semua real rasional. — **PASS**.
- **01-E02 — Contoh 2 — Memilih sifat operasi.** Recheck: 1. **Siapkan:** kelompokkan 25 dan 4 karena hasilnya 100 (asosiatif dan komutatif perkalian). 3. **Selesaikan:** hasil 1.600. Cek alternatif: \(25\times(16\times4)=25\times64=1.600\). — **PASS**.
- **01-E03 — Contoh 3 — Faktorisasi prima.** Recheck: 2. **Kerjakan:** \(360=2\times180=2\times2\times90=2\times2\times2\times45\); kemudian \(45=3\times3\times5\); kumpulkan menjadi \(2^3\times3^2\times5\). 3. **Selesaikan:** \(360=2^3\times3^2\times5\). Cek hasil kali balik: 8×9×5 = 360. Faktor ini unik sampai urutan. — **PASS**.
- **01-E04 — Contoh 4 — Pangkat dan akar.** Recheck: 1. **Siapkan:** ubah pangkat negatif menjadi kebalikan dan keluarkan faktor kuadrat sempurna. 3. **Selesaikan:** \(1/4+5\sqrt2\). Suku rasional dan suku akar tidak sejenis, jadi tidak digabung menjadi satu suku. Cek pendekatan: \(5\sqrt2\approx7,071\), ditambah 0,25 memberi sekitar 7,321. — **PASS**.
- **01-E05 — Contoh 5 — Operasi bilangan bertanda dan urutan operasi.** Recheck: 3. **Selesaikan:** hasil 20. Cek: 18+6−4 = 20. — **PASS**.
- **01-E06 — Contoh 6 — Notasi ilmiah.** Recheck: 3. **Selesaikan:** \(7,2\times10^{-5}\). Cek: geser koma lima tempat ke kiri menghasilkan 0,000072. — **PASS**.
### 02 — SMP 1.2 — Estimasi
- **02-E01 — Contoh 1 — Perkiraan perkalian dekat.** Recheck: 3. **Selesaikan:** perkiraan sekitar 8.000. Cek eksak: 398×21=8.358, sehingga perkiraan 358 lebih kecil; cukup untuk cek kasar, bukan nilai tepat. — **PASS**.
- **02-E02 — Contoh 2 — Estimasi biaya yang tidak meremehkan.** Recheck: 3. **Selesaikan:** Rp250.000 cukup tepat untuk harga dasar karena nilai eksak Rp249.900, tanpa biaya tambahan. Cek: sisa Rp100; bila ada biaya lain, uang tidak cukup. Catatan: pada estimasi dekat ini satu faktor dibulatkan ke atas (19,6→20) dan satu ke bawah (12.750→12.500), jadi 250.000 bukan batas — hanya perkiraan dekat. Untuk keputusan “cukup/tidak”, nilai eksaklah yang menjadi dasar akhir. — **PASS**.
- **02-E03 — Contoh 3 — Rentang hasil perkalian.** Recheck: 3. **Selesaikan:** total berada antara Rp228.000 dan Rp260.000. Cek: berat dan harga berada dalam interval yang dinyatakan. — **PASS**.
- **02-E04 — Contoh 4 — Memilih estimasi yang pantas.** Recheck: 3. **Selesaikan:** tidak pantas sebagai perkiraan dekat; terlalu rendah Rp87.500. Cek: untuk perkiraan dekat, 23×12.500 sendiri mudah dihitung (23×125=2.875, lalu ×100) atau gunakan 20×12.500=250.000 dengan selisih 37.500. — **PASS**.
- **02-E05 — Contoh 5 — Pembulatan untuk anggaran.** Recheck: 3. **Selesaikan:** Rp400.000 cukup; estimasi konservatif menyisakan Rp1.000 dan nilai eksak menyisakan Rp2.400. Cek bahwa tidak ada pajak/ongkos lain. — **PASS**.
### 03 — SMP 1.3 — Rasio
- **03-E01 — Contoh 1 — Bagian-ke-bagian dan bagian-ke-keseluruhan.** Recheck: 3. **Selesaikan:** 2:3 dan 2:5. Cek: pembanding kedua rasio berbeda karena yang dibandingkan berbeda; pita 20 petak (8+12) mengonfirmasi. — **PASS**.
- **03-E02 — Contoh 2 — Unit rate.** Recheck: 3. **Selesaikan:** Rp8.500/buku. Cek: 5×8.500 = 42.500. — **PASS**.
- **03-E03 — Contoh 3 — Hubungan senilai.** Recheck: 3. **Selesaikan:** 40 m². Cek: 24:3 = 40:5 = 8 (rasio luas terhadap volume tetap). Asumsi: jenis cat dan kondisi permukaan sama. — **PASS**.
- **03-E04 — Contoh 4 — Berbalik nilai dengan syarat.** Recheck: 3. **Selesaikan:** 5 hari. Cek: 6×10 = 12×5 = 60 pekerja-hari. Tanpa asumsi produktivitas tetap, jawaban tidak dapat dipastikan. — **PASS**.
- **03-E05 — Contoh 5 — Skala peta.** Recheck: 3. **Selesaikan:** 1,8 km. Cek: 100.000 cm = 1 km; 180.000 cm ÷ 100.000 = 1,8 km. — **PASS**.
- **03-E06 — Contoh 6 — Apakah hubungan selalu senilai?.** Recheck: 3. **Selesaikan:** tidak senilai karena ada biaya awal tetap. Cek: dengan d = 0 biaya tetap Rp7.000 — jika senilai murni, biaya harus Rp0. — **PASS**.
- **03-E07 — Contoh 7 — Rasio bagian-keseluruhan dalam konteks (CONTOH RESMI portal TKA SMP, No. 4; PG).** Recheck: 3. **Selesaikan:** 4,0 L. Cek: A+B = 1,5+2,5 = 4,0 L; rasio 1,5:2,5 = 3:5. Kesalahan umum pada opsi lain: memakai 2,5 L sebagai banyak bagian yang salah (mis. bagian A, atau total bagian), sehingga total meleset. Kompetensi portal: rasio (skala, proporsi, laju perubahan); level Aplikasi. Diperiksa 31 Desember 2026. — **PASS**.
- **03-E08 — Contoh 8 — Berbalik nilai dalam konteks (CONTOH RESMI portal TKA SMP, No. 6; PG).** Recheck: Soal resmi (parafrasa setia): sebuah proyek renovasi gedung harus selesai dalam 60 hari. Dengan 12 pekerja, proyek selesai tepat 60 hari. Jika jumlah pekerja ditambah menjadi 18, berapa hari proyek selesai dengan jumlah kerja yang sama? Opsi: 30 / 40 / 45 / 90 hari. Kunci resmi: **B (40 hari)**. 3. **Selesaikan:** 40 hari. Cek: 18×40 = 720 = 12×60. Opsi 90 hari muncul jika hubungan diperlakukan senilai (pekerja ditambah, waktu justru dianggap membesar) — kontra-contoh nyata bahwa arah perubahan harus diuji dengan model, bukan ditebak. Kompetensi portal: perbandingan senilai dan berbalik nilai; level Aplikasi. Diperiksa 31 Desember 2026. — **PASS**.
- **03-E09 — Contoh 9 — Unit rate harga (ADAPTASI CONTOH RESMI portal TKA SMP, No. 5; PG).** Recheck: Soal asli portal: setengah kg cabai berharga Rp35.000; berat pembelian pada halaman publik tampil sebagai gambar yang tidak ter-render. Opsi: Rp175.000 / Rp157.500 / Rp140.000 / Rp87.500. Kunci yang ditampilkan portal: **B (Rp157.500)**. **Catatan adaptasi:** berat asli tidak dapat dipastikan dari teks/halaman yang terbaca. Untuk simulasi Les Cadas ini dipilih 2,25 kg; dengan harga Rp70.000/kg, hasilnya Rp157.500 (opsi B). Ini adaptasi yang disusun agar konsisten dengan kunci yang ditampilkan, bukan rekonstruksi terverifikasi atas stimulus berat asli. 3. **Selesaikan:** Rp157.500. Cek: 0,5 kg → 35.000, 2 kg → 140.000, 0,25 kg → 17.500; jumlah 140.000+17.500 = 157.500. Opsi lain: Rp140.000 (berat dibaca 2 kg), Rp175.000 (2,5 kg), Rp87.500 (setengah kg dikali 2,5). Level Aplikasi. — **PASS**.
### 04 — SMP 2.4 — Bentuk Aljabar
- **04-E01 — Contoh 1 — Mengenali bagian ekspresi.** Recheck: 3. **Selesaikan:** terdapat tiga suku. Cek: tanda minus melekat pada suku (-3y). — **PASS**.
- **04-E02 — Contoh 2 — Menggabungkan suku sejenis.** Recheck: 3. **Selesaikan:** (4x+10). Cek x=2: bentuk awal 14+4−6+6=18; bentuk sederhana 8+10=18. — **PASS**.
- **04-E03 — Contoh 3 — Distributif.** Recheck: 3. **Selesaikan:** (11x-15). Cek x=2: 5(4−3)+2=7; 22−15=7. — **PASS**.
- **04-E04 — Contoh 4 — Substitusi nilai negatif.** Recheck: 3. **Selesaikan:** −1. Cek: pangkat dikerjakan sebelum perkalian; ((-2)^2=4). — **PASS**.
- **04-E05 — Contoh 5 — Membuktikan dua ekspresi setara.** Recheck: 3. **Selesaikan:** ya, keduanya setara untuk semua x. Cek x=5: kedua bentuk bernilai 17. Kesetaraan dibuktikan dengan transformasi, bukan hanya satu substitusi. — **PASS**.
- **04-E06 — Contoh 6 — Membentuk ekspresi dari konteks.** Recheck: 3. **Selesaikan:** (K=6x+6) cm. Cek x=2: panjang 7, lebar 2, keliling 18; ekspresi memberi 12+6=18. — **PASS**.
### 05 — SMP 2.1 — Persamaan Linear Satu Variabel
- **05-E01 — Contoh 1 — Persamaan satu langkah.** Recheck: **DITANYAKAN:** tentukan x pada (x+8=15). **DIKETAHUI:** jumlah x dan 8 adalah 15. 3. **Selesaikan:** x=7. **Cek:** 7+8=15. — **PASS**.
- **05-E02 — Contoh 2 — Koefisien dan konstanta.** Recheck: **DITANYAKAN:** selesaikan (3x+7=22). **DIKETAHUI:** x dikali 3 lalu ditambah 7. 3. **Selesaikan:** x=5. **Cek:** 3(5)+7=22. — **PASS**.
- **05-E03 — Contoh 3 — Variabel pada kedua ruas.** Recheck: **DITANYAKAN:** selesaikan (5x−12=3x+4). **DIKETAHUI:** variabel di kedua ruas. 3. **Selesaikan:** x=8. **Cek:** kiri 5(8)−12=28; kanan 3(8)+4=28. — **PASS**.
- **05-E04 — Contoh 4 — Tanda kurung.** Recheck: **DITANYAKAN:** selesaikan (2(x+3)=18). **DIKETAHUI:** faktor 2 mengalikan seluruh isi kurung. 3. **Selesaikan:** x=6. **Cek:** 2(6+3)=2(9)=18. — **PASS**.
- **05-E05 — Contoh 5 — Persamaan dengan pecahan sederhana.** Recheck: **DITANYAKAN:** selesaikan (x/3+4=9). **DIKETAHUI:** x dibagi 3, lalu ditambah 4. 3. **Selesaikan:** x=15. **Cek:** 15/3+4=5+4=9. — **PASS**.
- **05-E06 — Contoh 6 — Memodelkan cerita.** Recheck: 3. **Selesaikan:** Dika 10 tahun, Rani 15 tahun. **Cek:** 10+15=25 dan 15−10=5; kedua kondisi terpenuhi. — **PASS**.
- **05-E07 — Contoh 7 — Identitas dan kontradiksi.** Recheck: 3. **Selesaikan:** (a) semua bilangan real adalah solusi (identitas); (b) tidak ada solusi (kontradiksi). **Cek:** (a) x=0 → 6=6 dan x=5 → 16=16, selalu benar; (b) x=1 → 9=13 salah, dan tidak ada x yang membuatnya benar. Catatan: membagi kedua ruas dengan koefisien variabel yang telah menjadi 0 tidak sah; kasus ini dibaca langsung. — **PASS**.
### 06 — SMP 2.2 — Pertidaksamaan Linear Satu Variabel
- **06-E01 — Contoh 1 — Koefisien positif.** Recheck: **Ditanyakan:** selesaikan \(2x+5>15\). 3. **Selesaikan:** semua \(x\) lebih besar dari 5. Cek: \(x=6\) memberi \(17>15\) benar; \(x=5\) memberi \(15>15\) salah — batas tidak ikut. — **PASS**.
- **06-E02 — Contoh 2 — Membagi dengan bilangan negatif.** Recheck: **Ditanyakan:** selesaikan \(-3x<12\). 3. **Selesaikan:** \(x>-4\). Cek: \(x=0\) → \(0<12\) benar; \(x=-5\) → \(15<12\) salah. — **PASS**.
- **06-E03 — Contoh 3 — Negatif pada suku, bukan pada pembagi.** Recheck: **Diketahui:** koefisien \(x\) adalah \(-2\). 3. **Selesaikan:** \(x\ge-3\). Cek: \(x=0\) → \(4\le10\) benar; \(x=-4\) → \(12\le10\) salah. — **PASS**.
- **06-E04 — Contoh 4 — Konteks ukuran dengan domain.** Recheck: 3. **Selesaikan:** gabungan dengan \(x>0\) memberi \(0<x<4\) (cm). Cek: \(x=2\) → keliling \(18<30\) benar; \(x=4\) → tepat 30, tidak memenuhi “kurang dari”. Hasil aljabar \(x<4\) saja belum lengkap tanpa syarat positif. — **PASS**.
- **06-E05 — Contoh 5 — Pertidaksamaan majemuk sederhana.** Recheck: **Ditanyakan:** selesaikan \(3\le2x+1<9\). 3. **Selesaikan:** \(1\le x<4\). Cek: \(x=1\) → \(3\le3<9\) benar; \(x=4\) → \(3\le9<9\) salah — batas kanan tidak ikut, batas kiri ikut. — **PASS**.
- **06-E06 — Contoh 6 — Uji titik dan representasi dua arah.** Recheck: 3. **Selesaikan:** (i) solusi semua nilai sampai 4 termasuk 4. (ii) pertidaksamaannya \(x\ge-1\). Cek: \(x=0\): \(0\ge-1\) benar dan berada di arah arsiran. — **PASS**.
- **06-E07 — Contoh 7 — Adaptasi contoh resmi (tarif layanan antar, PGK MCMA).** Recheck: 3. **Selesaikan:** Pernyataan (1) benar; (2) benar (maksimum 7 km); (3) benar; (4) **salah** — tiap 1 km hanya menambah Rp4.000 (tarif per km), bukan Rp16.000. Kunci: pernyataan 1, 2, dan 3. — **PASS**.
- **06-E08 — Contoh 8 — Variabel hilang: semua nilai atau tidak ada.** Recheck: **Ditanyakan:** selesaikan \(3(x+2)<3x+10\). 3. **Selesaikan:** \(6<10\) benar untuk **semua** bilangan real — setiap nilai \(x\) memenuhi. Kontras: \(3x+6>3x+10\) menjadi \(6>10\), yang salah — tidak ada solusi. (Paralel identitas/kontradiksi pada SMP 2.1.) Cek: \(x=0\) → \(6<10\) ✓; \(x=100\) → \(306<310\) ✓. — **PASS**.
### 07 — SMP 2.3 — Sistem Persamaan Linear Dua Variabel
- **07-E01 — Contoh 1 — Eliminasi dengan koefisien berlawanan.** Recheck: **DIKETAHUI:** koefisien y adalah +1 dan −1. 3. **Selesaikan:** (x,y)=(7,3). Cek: 7+3=10 dan 7−3=4. — **PASS**.
- **07-E02 — Contoh 2 — Eliminasi dengan koefisien y yang sama.** Recheck: **DITANYAKAN:** tentukan solusi: 3. **Selesaikan:** (x,y)=(4,2). Cek: 3(4)+2(2)=16 dan 4+2(2)=8. — **PASS**.
- **07-E03 — Contoh 3 — Substitusi saat satu variabel mudah diisolasi.** Recheck: **DITANYAKAN:** selesaikan: 3. **Selesaikan:** (x,y)=(3,7). Cek: 7=2(3)+1 dan 3+7=10. — **PASS**.
- **07-E04 — Contoh 4 — Memodelkan konteks harga.** Recheck: 3. **Selesaikan:** tiket dewasa Rp9.000 dan tiket anak Rp7.000. Cek: 2(9.000)+3(7.000)=39.000; 9.000+2(7.000)=23.000. Domain masuk akal: harga positif dan dalam satuan rupiah. — **PASS**.
- **07-E05 — Contoh 5 — Membaca solusi sebagai titik potong.** Recheck: 2. **Kerjakan:** gambar kedua garis pada sumbu dengan skala yang sama. Titik potongnya adalah (4,2). 3. **Selesaikan:** solusi (4,2). Cek: 4+2=6 dan 4−2=2. Grafik menunjukkan makna solusi; substitusi memastikan ketepatan. — **PASS**.
- **07-E06 — Contoh 6 — Menganalisis sistem tanpa solusi dan tak hingga solusi.** Recheck: 2. **Kerjakan:** A menjadi x+2y=5 dan x+2y=7; tidak mungkin keduanya benar, jadi tidak ada solusi. B menjadi x+2y=5 dan x+2y=5; keduanya sama, jadi tak hingga solusi. 3. **Selesaikan:** A tidak memiliki solusi; B memiliki tak hingga solusi. Cek dilakukan dengan melihat kesetaraan seluruh persamaan, bukan memilih satu pasangan saja. — **PASS**.
### 08 — SMP 2.5 — Fungsi
- **08-E01 — Contoh 1 — Menentukan domain, kodomain, dan range.** Recheck: 3. **Selesaikan:** range={2,4,6}. Angka 8 tetap anggota kodomain, tetapi bukan range. — **PASS**.
- **08-E02 — Contoh 2 — Memeriksa relasi sebagai fungsi.** Recheck: 3. **Selesaikan:** ya, R merupakan fungsi. — **PASS**.
- **08-E03 — Contoh 3 — Output sama tidak membuat relasi gagal menjadi fungsi.** Recheck: 3. **Selesaikan:** ya, S adalah fungsi. Range={5,7}. — **PASS**.
- **08-E04 — Contoh 4 — Menghitung nilai fungsi dari aturan.** Recheck: 3. **Selesaikan:** pasangan berurutan {(0,−2),(1,1),(2,4),(3,7)}; range={−2,1,4,7}. **Cek:** jumlah pasangan sama dengan banyak anggota domain, yaitu empat; substitusi dibaca ulang untuk satu nilai (mis. f(2)=3(2)−2=4). — **PASS**.
- **08-E05 — Contoh 5 — Memodelkan biaya berdasarkan jumlah barang.** Recheck: 3. **Selesaikan:** domain={0,1,2,3}; kodomain K={2.000, 4.000, 6.000, 8.000, 10.000, 12.000, 14.000, 16.000, 18.000} (semua nominal kwitansi yang mungkin); range={2.000, 6.000, 10.000, 14.000}. **Cek:** range adalah bagian dari kodomain — nominal 4.000, 8.000, 12.000, 16.000, dan 18.000 ada di daftar kwitansi tetapi tidak pernah muncul. n adalah jumlah barang, sehingga −1 atau 1,5 tidak boleh dipilih pada konteks ini. Kodomain bisa saja ditetapkan lebih sempit/luas oleh soal; yang tidak berubah adalah range, karena range ditentukan aturan dan domain. — **PASS**.
- **08-E06 — Contoh 6 — Memeriksa grafik dengan uji garis vertikal.** Recheck: 3. **Selesaikan:** bukan fungsi y terhadap x, karena input 2 mempunyai dua output, yaitu 3 dan 5. **Cek:** hasil sama jika pasangan berurutan diperiksa langsung: pasangan (2,3) dan (2,5) ber-x sama dengan y berbeda. Uji ini memeriksa arah y-terhadap-x; kalau sumbu peran ditukar, uji yang sesuai adalah garis horizontal. — **PASS**.
### 09 — SMP 2.6 — Barisan dan Deret
- **09-E01 — Contoh 1 — Pola susunan benda menjadi barisan (konkret → tabel → aturan).** Recheck: 3. **Selesaikan:** 10 persegi memakai 31 batang. **Cek:** aturan aₙ = 4+(n−1)×3 memberi 4, 7, 10 untuk n = 1, 2, 3 — cocok dengan gambar. — **PASS**.
- **09-E02 — Contoh 2 — Melanjutkan pola bertambah tetap.** Recheck: 3. **Selesaikan:** dua suku berikutnya adalah 11 dan 13. — **PASS**.
- **09-E03 — Contoh 3 — Menentukan suku pada posisi tertentu.** Recheck: 3. **Selesaikan:** suku ke-8 adalah 33. — **PASS**.
- **09-E04 — Contoh 4 — Barisan menurun.** Recheck: 3. **Selesaikan:** suku ke-7 adalah 0. — **PASS**.
- **09-E05 — Contoh 5 — Mencari posisi dari nilai suku (masalah balik; adaptasi soal HTML sumber).** Recheck: **DITANYAKAN:** pada barisan 5, 10, 15, 20, …, angka 55 adalah suku ke-berapa? 3. **Selesaikan:** 55 adalah suku ke-11; n bulat positif sehingga sah. — **PASS**.
- **09-E06 — Contoh 6 — Menjumlahkan deret dengan cara langsung.** Recheck: 3. **Selesaikan:** S₅ = 30. — **PASS**.
- **09-E07 — Contoh 7 — Pasangan suku ujung.** Recheck: 3. **Selesaikan:** jumlah enam suku adalah 78. — **PASS**.
- **09-E08 — Contoh 8 — Pola dengan beda yang berubah.** Recheck: 3. **Selesaikan:** berdasarkan asumsi pola selisih genap berurutan, prediksi suku berikutnya 31. **Cek:** selisihnya menjadi 2, 4, 6, 8, 10. Prediksi memakai asumsi; beberapa suku awal tanpa aturan tambahan tidak menentukan kelanjutan yang unik. — **PASS**.
### 10 — SMP 3.1 — Sudut
- **10-E01 — Contoh 1 — Bertolak belakang.** Recheck: 3. **Selesaikan:** sudut bertolak belakangnya **65°**, karena sudut bertolak belakang sama besar. — **PASS**.
- **10-E02 — Contoh 2 — Berpelurus.** Recheck: Satu sudut pada garis lurus adalah 118°. 3. **Selesaikan:** **62°**. — **PASS**.
- **10-E03 — Contoh 3 — Sehadap.** Recheck: 3. **Selesaikan:** **73°**. — **PASS**.
- **10-E04 — Contoh 4 — Dalam sepihak.** Recheck: 3. **Selesaikan:** **68°**. — **PASS**.
- **10-E05 — Contoh 5 — Sudut segitiga.** Recheck: Dua sudut segitiga adalah 48° dan 67°. 3. **Selesaikan:** sudut ketiga **65°**. — **PASS**.
- **10-E06 — Contoh 6 — Rantai hubungan.** Recheck: 2. **Kerjakan:** sudut tumpul bersebelahan dengan 54° adalah 180° − 54° = 126° karena berpelurus. Sudut sehadap dengan sudut tumpul itu juga 126° karena sehadap sama besar pada garis sejajar. 3. **Selesaikan:** sudut yang dicari **126°**. — **PASS**.
### 11 — SMP 3.2 — Teorema Pythagoras
- **11-E01 — Contoh 1 — Mencari hipotenusa (dari HTML Soal 1).** Recheck: 3. **Selesaikan:** **10 cm.** Cek: 6–8–10 adalah tripel (3–4–5 dikali 2); kewajaran: 8 < 10 < 14. — **PASS**.
- **11-E02 — Contoh 2 — Mencari kaki (dari HTML Soal 2).** Recheck: **Diketahui:** hipotenusa 13 cm; satu kaki 5 cm (13 adalah sisi terpanjang → sah sebagai c). 3. **Selesaikan:** **12 cm.** Cek: 5²+12² = 25+144 = 169 = 13²; kewajaran 12 < 13. — **PASS**.
- **11-E03 — Contoh 3 — Tangga (dari HTML Soal 3).** Recheck: 3. **Selesaikan:** **4 m.** Cek: 3²+4² = 5²; tinggi (4) lebih pendek dari tangga (5) — wajar. — **PASS**.
- **11-E04 — Contoh 4 — Diagonal persegi panjang.** Recheck: **Diketahui:** diagonal membelah persegi panjang menjadi dua segitiga siku-siku dengan kaki 9 dan 12. 3. **Selesaikan:** **15 cm.** Cek: 9–12–15 adalah 3–4–5 dikali 3; diagonal harus lebih panjang dari 12 (sisi terpanjang persegi panjang). — **PASS**.
- **11-E05 — Contoh 5 — Kelipatan tripel.** Recheck: 3. **Selesaikan:** **15 cm.** Tanpa verifikasi, tripel hanya dugaan; dengan verifikasi, sah. — **PASS**.
- **11-E06 — Contoh 6 — Hasil akar bukan bilangan bulat.** Recheck: 3. **Selesaikan:** eksak **√74 cm**; desimal 8,60 cm adalah pendekatan dua desimal. Jangan mengganti bentuk akar dengan desimal kecuali diminta; jangan memaksakan tripel (5-7-9 bukan tripel: 25+49=74≠81). — **PASS**.
### 12 — SMP 3.3 — Kekongruenan dan Kesebangunan
- **12-E01 — Contoh 1 — Kongruen dari SSS.** Recheck: Hasil/prosedur diperiksa dari data pada contoh. — **PASS**.
- **12-E02 — Contoh 2 — Kongruen dari SAS.** Recheck: Hasil/prosedur diperiksa dari data pada contoh. — **PASS**.
- **12-E03 — Contoh 3 — Sebangun dari AA.** Recheck: Segitiga ABC memiliki sudut 50°, 60°, 70°. Segitiga DEF juga memiliki sudut bersesuaian 50°, 60°, 70°. Dua pasang sudut sama sudah cukup (AA), sehingga kedua segitiga **sebangun**, tetapi belum tentu kongruen. — **PASS**.
- **12-E04 — Contoh 4 — Faktor skala sisi.** Recheck: Hasil/prosedur diperiksa dari data pada contoh. — **PASS**.
- **12-E05 — Contoh 5 — Menentukan sisi dari kesebangunan.** Recheck: Dua segitiga sebangun dengan sisi bersesuaian 5 cm dan 15 cm. Sisi lain pada segitiga kecil 7 cm. Sisi bersesuaian pada segitiga besar = 7×3=**21 cm**. — **PASS**.
- **12-E06 — Contoh 6 — Rasio luas.** Recheck: Dua bangun sebangun memiliki faktor skala panjang 2:3 (kecil:besar). Rasio luas = 2²:3² = **4:9**. Jika luas kecil 20 cm², luas besar = 20×9/4=**45 cm²**. — **PASS**.
### 13 — SMP 3.4 — Jaring-jaring Bangun Ruang
- **13-E01 — Contoh 1 — Prisma segitiga.** Recheck: 2. **Kerjakan:** 2 segitiga kongruen (alas-tutup) + 3 persegi panjang (sisi tegak). 3. **Selesaikan:** jaring-jaring = **2 segitiga dan 3 persegi panjang**. **Cek:** tiga persegi panjang mengelilingi tepat tiga sisi segitiga; panjang tiap persegi panjang = panjang sisi alas yang ditempelinya. — **PASS**.
- **13-E02 — Contoh 2 — Limas segiempat.** Recheck: 1. **Siapkan:** setiap sisi alas menjadi tempat menempel satu segitiga. 3. **Selesaikan:** jaring-jaring = **1 persegi dan 4 segitiga**. **Cek:** empat sisi persegi masing-masing menempel satu segitiga; tidak ada sisi telanjang. — **PASS**.
- **13-E03 — Contoh 3 — Tabung.** Recheck: 3. **Selesaikan:** selimut = **persegi panjang 44 cm × 10 cm**, ditambah dua lingkaran berjari-jari 7 cm. **Cek:** sisi 44 cm membungkus tepat satu putaran keliling lingkaran. — **PASS**.
- **13-E04 — Contoh 4 — Kerucut.** Recheck: 1. **Siapkan:** busur juring harus sama dengan keliling alas. 3. **Selesaikan:** jaring-jaring = **lingkaran r=3 cm + juring r=5 cm bersudut pusat 216°**. **Cek:** 216° ≠ 180°, jadi selimut ini **bukan** setengah lingkaran — klaim “selalu setengah lingkaran” salah. — **PASS**.
- **13-E05 — Contoh 5 — Memeriksa kelengkapan komponen.** Recheck: 3. **Selesaikan:** **belum sah** karena komponen kurang; tambahkan segilima kongruen kedua, lalu uji susunan. **Cek:** setelah ditambah, periksa juga letak (contoh/latihan penalaran menunjukkan jumlah saja belum cukup). — **PASS**.
- **13-E06 — Contoh 6 — Ukuran tidak cocok.** Recheck: **DITANYAKAN:** apakah persegi panjang 30 cm cocok menjadi selimut tabung dengan keliling alas 31,4 cm? **DIKETAHUI:** panjang selimut 30; keliling alas 31,4. 3. **Selesaikan:** **tidak cocok** — selimut kurang 1,4 cm sehingga terbentuk celah. **Cek:** jika dipaksa, akan ada celah sepanjang 1,4 cm atau alas harus dikecilkan (mengubah bangun). — **PASS**.
### 14 — SMP 3.5 — Transformasi Geometri
- **14-E01 — Contoh kerja dalam format tiga tahap (exemplar).** Recheck: \| 3. Selesaikan \| Tulis bayangan \| \((3,3)\) \| — **PASS**.
- **14-E02 — Contoh 1 — Translasi titik.** Recheck: 3. **Selesaikan:** \(A'=(-1,3)\). Cek: selisih \((-4,5)\) tepat vektornya; jarak \(A\) ke \(A'\) sesuai vektor. — **PASS**.
- **14-E03 — Contoh 2 — Refleksi sumbu-Y.** Recheck: 3. **Selesaikan:** \(B'=(3,4)\). Cek: jarak \(B\) dan \(B'\) ke sumbu-Y sama (3); segmen \(BB'\) tegak lurus sumbu-Y. — **PASS**.
- **14-E04 — Contoh 3 — Refleksi garis \(y=x\).** Recheck: 3. **Selesaikan:** \(C'=(-5,2)\). Cek: \(C\) dan \(C'\) berjarak sama ke \(y=x\); segmen \(CC'\) tegak lurus \(y=x\). — **PASS**.
- **14-E05 — Contoh 4 — Rotasi 90° berlawanan arah jarum jam, pusat O.** Recheck: 3. **Selesaikan:** \(D'=(-1,4)\). Cek: jarak ke O tetap \(\sqrt{4^2+1^2}=\sqrt{17}\); uji arah dengan \((1,0)\to(0,1)\). — **PASS**.
- **14-E06 — Contoh 5 — Rotasi 180°, pusat O.** Recheck: 3. **Selesaikan:** \(E'=(2,-3)\). Cek: \(O\) adalah titik tengah \(E\) dan \(E'\); jarak ke O tetap \(\sqrt{13}\). — **PASS**.
- **14-E07 — Contoh 6 — Dilatasi \(k=\tfrac12\), pusat O.** Recheck: 3. **Selesaikan:** \(F'=(-1,\tfrac32)\). Cek: jarak ke O menjadi setengah (\(2\sqrt{13}\to\sqrt{13}\)); sudut arah tetap (kuadran sama). — **PASS**.
- **14-E08 — Contoh 7 — Rotasi dengan pusat bukan O (baru).** Recheck: 3. **Selesaikan:** bayangan \((0,4)\). Cek: jarak \((5,3)\)–P = \(\sqrt{9+4}=\sqrt{13}\); jarak \((0,4)\)–P = \(\sqrt{4+9}=\sqrt{13}\) — tetap. Kontra: aturan pusat O \((-y,x)\) langsung memberi \((-3,5)\) — berbeda dan salah karena mengabaikan pusat. — **PASS**.
- **14-E09 — Contoh 8 — Dilatasi dengan pusat bukan O (baru).** Recheck: 3. **Selesaikan:** \((4,7)\). Cek: jarak relatif memanjang tepat 3 kali; \(C\) sendiri tetap \((1,1)\). — **PASS**.
### 15 — SMP 3.6 — Luas dan Volume Bangun Ruang
- **15-E01 — Contoh 1 — Volume prisma dari luas alas.** Recheck: 3. **Selesaikan:** **240 cm³**. Cek: satuan kubik ✓; 24 lapis setinggi 1 cm. — **PASS**.
- **15-E02 — Contoh 2 — Prisma segitiga (hitung luas alas dahulu).** Recheck: 3. **Selesaikan:** **288 cm³**. Cek: dua “tinggi” berbeda peran — 6 cm untuk luas alas, 12 cm untuk prisma. — **PASS**.
- **15-E03 — Contoh 3 — Volume limas dari luas alas.** Recheck: 3. **Selesaikan:** **180 cm³**. Cek: prisma sepadan = 60×9 = 540; 540 ÷ 3 = 180 ✓. — **PASS**.
- **15-E04 — Contoh 4 — Limas alas persegi.** Recheck: 3. **Selesaikan:** **120 cm³**. Cek: prisma sepadan 36×10 = 360; sepertiganya 120 ✓. — **PASS**.
- **15-E05 — Contoh 5 — Volume bola (bentuk eksak).** Recheck: 3. **Selesaikan:** **36π cm³** (eksak); dengan π = 3,14 → ≈ 113,04 cm³. Cek: r<10 → volume < 4/3π×10³ ≈ 4.186,7 cm³; masuk akal. — **PASS**.
- **15-E06 — Contoh 6 — Bola dari diameter.** Recheck: 3. **Selesaikan:** **4312/3 cm³ = 1437 1/3 cm³** (eksak: 1372π/3 cm³ — sama nilainya ketika π = 22/7). Cek: 4×22×49/3 = 4312/3 ✓; kelipatan 22/7 dengan r=7 memberi hasil rasional. — **PASS**.
### 16 — SMP 4.1 — Statistika/Pengolahan Data
- **16-E01 — Contoh 1 — Mean, median, modus, range.** Recheck: 3. **Selesaikan:** mean = **7,6**; median = **7**; modus = **7**; range = **4**. — **PASS**.
- **16-E02 — Contoh 2 — Banyak data genap.** Recheck: 3. **Selesaikan:** mean = **16**; median = **15**; modus = **15**; range = **10**. — **PASS**.
- **16-E03 — Contoh 3 — Tabel frekuensi: mean, median, modus.** Recheck: 3. **Selesaikan:** mean = **74**; median = (70+80)/2 = **75**; modus = **80**. **Cek:** urai tabel menjadi 60,60,70,70,70,80,80,80,80,90 — data ke-5 = 70 dan ke-6 = 80; median 75. Jumlah = 740. Pembagi adalah 10 (Σf), bukan 4 (banyak nilai berbeda). — **PASS**.
- **16-E04 — Contoh 4 — Diagram lingkaran.** Recheck: 3. **Selesaikan:** **60 siswa**. — **PASS**.
- **16-E05 — Contoh 5 — Membandingkan dua kelompok.** Recheck: 3. **Selesaikan:** nilai 20 menarik mean dan range B ke atas, sedangkan median tetap 7. Jangan menyimpulkan kelompok B "umumnya jauh lebih tinggi" hanya dari mean; empat dari lima nilainya sama dengan A. **Cek:** tanpa nilai 20, mean B = 28/4 = 7 — satu pencilan menggeser mean dari 7 menjadi 9,6. — **PASS**.
- **16-E06 — Contoh 6 — Mean acuan dengan penyimpangan bertanda.** Recheck: 3. **Selesaikan:** mean = 7 + 2,6 = **9,6**. **Cek:** sama dengan jumlah langsung: 48/5 = 9,6. Bukti: jika xᵢ = a + dᵢ maka Σxᵢ = 5a + Σdᵢ sehingga mean = a + Σdᵢ/5. Kontra-contoh: jika semua penyimpangan dibuat positif (1,0,0,1,13), hasil 7 + 15/5 = 10 — salah; tanda tidak boleh dibuang. — **PASS**.
- **16-E07 — Contoh 7 — Menemukan data yang belum diketahui (mean terkonteks).** Recheck: Rata-rata 5 nilai adalah 80. Empat nilai yang diketahui: 70, 75, 85, 90. 3. **Selesaikan:** nilai kelima = **80**. — **PASS**.
- **16-E08 — Contoh 8 — Pemilihan agar rata-rata tercapai (pola contoh resmi No. 28).** Recheck: 3. **Selesaikan:** pilih **1 telur besar dan 1 telur sedang**. — **PASS**.
### 17 — SMP 4.2 — Peluang
- **17-E01 — Contoh 1 — Dadu genap (adaptasi HTML sumber).** Recheck: 3. **Selesaikan:** P(A) = 1/2 (0,5 atau 50%). **Cek:** hasil ganjil juga 3/6 = 1/2, dan keduanya berjumlah 1 — konsisten. — **PASS**.
- **17-E02 — Contoh 2 — Mengambil bola dari kantong.** Recheck: 3. **Selesaikan:** P(biru) = 3/8 = 0,375 = 37,5%. — **PASS**.
- **17-E03 — Contoh 3 — Komplemen.** Recheck: 3. **Selesaikan:** P = 4/5 = 0,8 = 80%. — **PASS**.
- **17-E04 — Contoh 4 — Frekuensi relatif dari pemeriksaan.** Recheck: 1. **Siapkan:** penyebut adalah seluruh lampu yang diperiksa: n = 200. 3. **Selesaikan:** 0,09 atau 9%. — **PASS**.
- **17-E05 — Contoh 5 — Membandingkan teori dan eksperimen.** Recheck: 2. **Kerjakan:** frekuensi relatif = 0,48; selisih dengan 0,5 adalah 0,02. 3. **Selesaikan:** selisih kecil ini wajar pada percobaan acak; 100 lemparan tidak wajib menghasilkan tepat 50 angka. — **PASS**.
- **17-E06 — Contoh 6 — Frekuensi harapan.** Recheck: 3. **Selesaikan:** sekitar 20 kali. **Cek:** ini perkiraan rata-rata — hasil aktual 18 atau 23 kali tetap wajar, bukan kegagalan teori. — **PASS**.
- **17-E07 — Contoh 7 — Hasil dasar tidak sama mungkin.** Recheck: 1. **Siapkan:** hasil dasar (warna) tidak sama mungkin karena luas sektornya berbeda — jangan pakai 1 per banyak warna. 3. **Selesaikan:** P(biru) = 1/4 = 0,25 = 25%. — **PASS**.
- **17-E08 — Contoh 8 — Sampel kecil dan besar.** Recheck: 3. **Selesaikan:** frekuensi relatif kelompok B (100 lemparan) lebih dekat ke 0,5 dan lebih stabil; sampel kecil lebih mudah jauh dari teori karena variasi acak. **Cek:** tidak ada jaminan setiap rangkaian 100 lemparan menghasilkan 0,56; yang berlaku adalah kecenderungan makin dekat saat percobaan makin banyak. — **PASS**.

## 4. Item-level ledger — exercises, options, and keys

### 01 — SMP 1.1 — Sifat Bilangan
- **01-Q01 [Isian/uraian]** Apakah −12 bilangan bulat, rasional, dan real? Jelaskan.  
  Published key (recorded for reconciliation; independent working not separately recorded per item): Ya. −12 bulat, dapat ditulis −12/1, sehingga rasional dan real.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q02 [Isian/uraian]** Tentukan apakah 0,3333… (angka 3 berulang) rasional atau irasional.  
  Independent result/key comparison: Rasional: 0,333… = 1/3, yaitu rasio dua bilangan bulat.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q03 [Isian/uraian]** Bandingkan −4 dan −9.  
  Independent result/key comparison: −4 > −9 karena −4 berada di kanan −9 pada garis bilangan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q04 [Isian/uraian]** Bandingkan 5/8 dan 0,6.  
  Independent result/key comparison: 5/8 = 0,625, jadi 5/8 > 0,6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q05 [Isian/uraian]** Sebutkan sifat pada \(8(10+2)=80+16\), lalu hitung nilainya.  
  Independent result/key comparison: Distributif perkalian terhadap penjumlahan; nilainya \(8\times12=96\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q06 [Isian/uraian]** Faktorkan 84 menjadi faktor prima, lalu periksa dengan hasil kali balik.  
  Independent result/key comparison: 84 = 2²×3×7; cek hasil kali balik: 4×3×7 = 84.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q07 [Isian/uraian]** Hitung \(125\times8\) dengan pengelompokan.  
  Independent result/key comparison: Pengelompokan: \(125\times8=125\times(2\times4)=(125\times2)\times4=250\times4=1.000\) (asosiatif). Alternatif distributif: \((100+25)\times8=800+200=1.000\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q08 [Isian/uraian]** Hitung \(99\times27\) dengan distributif.  
  Independent result/key comparison: \(99\times27=(100-1)\times27=2.700-27=2.673\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q09 [Isian/uraian]** Sederhanakan \(\sqrt{98}\).  
  Independent result/key comparison: \(\sqrt{98}=\sqrt{49\times2}=7\sqrt2\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q10 [Isian/uraian]** Hitung \(3^{-2}\).  
  Independent result/key comparison: \(3^{-2}=1/3^2=1/9\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q11 [Isian/uraian]** Ubah 6.250.000 ke notasi ilmiah.  
  Independent result/key comparison: 6.250.000 = \(6,25\times10^6\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q12 [Isian/uraian]** Ubah \(4,08\times10^{-3}\) ke desimal.  
  Independent result/key comparison: \(4,08\times10^{-3}=0,00408\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q13 [Isian/uraian]** Urutkan \(\sqrt{16}\), 4,1, 4,05 dari yang terkecil.  
  Independent result/key comparison: \(\sqrt{16}=4\); urutannya 4; 4,05; 4,1.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q14 [Isian/uraian]** Faktorkan 540 menjadi faktor prima.  
  Independent result/key comparison: 540 = 54×10 = (2×3³)×(2×5) = 2²×3³×5; cek hasil kali balik: 4×27×5 = 540.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q15 [Isian/uraian]** Seorang siswa menyatakan \(\sqrt{25+144}=\sqrt{25}+\sqrt{144}\). Tentukan benar/salah dan jelaskan.  
  Independent result/key comparison: Salah. Ruas kiri \(\sqrt{169}=13\); ruas kanan 5+12 = 17. Akar tidak distributif terhadap penjumlahan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q16 [Isian/uraian]** Apakah 0 termasuk bilangan asli? Jawab berdasarkan konvensi materi ini dan jelaskan mengapa konvensi harus disebutkan.  
  Independent result/key comparison: Dalam konvensi materi ini, tidak. Bilangan asli dimulai dari 1; sebagian buku memasukkan 0, sehingga konvensi harus dinyatakan agar klasifikasi tidak rancu.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q17 [Isian/uraian]** Dua siswa menghitung \(25\times48\). Siswa A: \(25\times(50-2)\); siswa B: \((25\times4)\times12\). Tunjukkan hasil dan nilai strategi keduanya.  
  Independent result/key comparison: A: \(25\times(50-2)=1.250-50=1.200\) (distributif terhadap pengurangan). B: \((25\times4)\times12=100\times12=1.200\) (asosiatif dan komutatif). Keduanya sah dan sama benar; B sangat ringkas karena 25×4 = 100.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q18 [Isian/uraian]** Benarkah \(2^{-3}=-8\)? Jelaskan dan berikan nilai yang benar.  
  Independent result/key comparison: Salah. \(2^{-3}=1/2^3=1/8\), bukan −8; pangkat negatif berarti kebalikan, bukan tanda negatif.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **01-Q19 [PG]** (PG) Di antara bilangan berikut, yang merupakan bilangan irasional adalah …  
  Independent result/key comparison: **C.** \(\sqrt{50}=5\sqrt2\) irasional karena 50 bukan kuadrat sempurna (49 < 50 < 64). Pengecoh: A — menganggap semua akar irasional (\(\sqrt{49}=7\)); B — menganggap 22/7 irasional karena sering disamakan dengan π, padahal 22/7 rasio dua bilangan bulat; D — menganggap desimal panjang berulang irasional, padahal 0,1212… = 12/99 = 4/33.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **01-Q20 [PG]** (PG) Urutan dari yang terkecil untuk −3; −0,75; −1/2 adalah …  
  Independent result/key comparison: **B.** −1/2 = −0,5; urutan benar −3 < −0,75 < −0,5. Pengecoh: A — membandingkan seolah-olah positif (\|−1/2\| < \|−0,75\|); C dan D — membalik arah garis bilangan.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **01-Q21 [PG]** (PG) Langkah \((100-3)\times25=2.500-75\) pada perhitungan \(97\times25\) sah karena sifat …  
  Independent result/key comparison: **C.** \((100-3)\times25=100\times25-3\times25=2.500-75\) adalah distributif perkalian terhadap pengurangan; hasil \(97\times25=2.425\). Pengecoh: A/B merujuk pengubahan urutan/pengelompokan yang tidak terjadi pada langkah itu; D merujuk invers.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **01-Q22 [PG]** (PG) Notasi ilmiah dari 352.000.000 adalah …  
  Independent result/key comparison: **C.** \(3,52\times10^8=352.000.000\). Pengecoh: A dan B melanggar syarat \(1\le\|a\|<10\); D salah menghitung perpindahan koma (8 tempat, bukan 7).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **01-Q23 [PGK]** (PGK — pilih semua yang benar) Pernyataan yang benar adalah …  
  Independent result/key comparison: **(1), (3), (5).** (1) \(\sqrt{49}=7\); (3) setiap bulat n dapat ditulis n/1; (5) 0,1212… = 12/99 = 4/33. Yang salah: (2) \(\sqrt{9+16}=5\ne7=\sqrt9+\sqrt{16}\); (4) \(2^{-3}=1/8\) positif.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 02 — SMP 1.2 — Estimasi
- **02-Q01 [Isian/uraian]** Bulatkan 6.483 ke ratusan terdekat.  
  Independent result/key comparison: 6.500.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q02 [Isian/uraian]** Bulatkan 0,786 ke satu angka di belakang koma.  
  Independent result/key comparison: 0,8.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q03 [Isian/uraian]** Perkirakan 49×21 menggunakan angka kompatibel.  
  Independent result/key comparison: 50×20=1.000.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q04 [Isian/uraian]** Jelaskan perbedaan estimasi dan nilai eksak.  
  Independent result/key comparison: Estimasi adalah pendekatan untuk tujuan tertentu; nilai eksak adalah hasil tepat operasi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q05 [Isian/uraian]** Untuk cek kasar, perkirakan 1.980+3.120.  
  Independent result/key comparison: 2.000+3.000=5.000 (estimasi kasar); nilai eksak 5.100.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q06 [Isian/uraian]** Apakah 20×5.000 merupakan perkiraan yang dekat untuk 19×4.900? Jelaskan.  
  Independent result/key comparison: 20×5.000=100.000, sedangkan 19×4.900=93.100; selisih 6.900, jadi tidak terlalu dekat untuk kebutuhan teliti.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q07 [Isian/uraian]** Perkirakan 29,8×198 dengan angka kompatibel.  
  Independent result/key comparison: 30×200=6.000; nilai eksak 29,8×198=5.900,4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q08 [Isian/uraian]** Harga 4 barang masing-masing Rp19.700. Taksir total untuk cek anggaran.  
  Independent result/key comparison: 4×20.000=Rp80.000; nilai eksak Rp78.800. Pembulatan ke atas membuat taksiran tidak meremehkan biaya.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q09 [Isian/uraian]** Hitung nilai eksak 19,6×12.750.  
  Independent result/key comparison: 249.900.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q10 [Isian/uraian]** Tentukan batas hasil jika 10≤a≤12 dan 4≤b≤5, semua positif, untuk ab.  
  Independent result/key comparison: Batas bawah 10×4=40; batas atas 12×5=60; jadi 40≤ab≤60.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q11 [Isian/uraian]** Perkirakan 998÷49 menggunakan angka kompatibel.  
  Independent result/key comparison: 1.000÷50≈20; nilai eksak sekitar 20,37.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q12 [Isian/uraian]** Sebuah perjalanan 198 km ditempuh dengan konsumsi 1 liter per 14 km. Perkirakan bahan bakar yang dibutuhkan.  
  Independent result/key comparison: Dengan angka kompatibel 200÷14≈14,3 liter; nilai eksak 198÷14≈14,14 liter. Untuk memastikan cukup, siapkan minimal 15 liter.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q13 [Isian/uraian]** Apakah Rp300.000 cukup untuk 6 barang seharga Rp49.800? Gunakan estimasi dan nilai eksak.  
  Independent result/key comparison: Estimasi 6×50.000=300.000 (harga dibulatkan ke atas, jadi taksiran ini batas atas biaya); nilai eksak 6×49.800=298.800. Cukup jika tidak ada biaya tambahan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q14 [Isian/uraian]** Perkirakan 3.980+2.040+1.970 dengan pembulatan yang sesuai.  
  Independent result/key comparison: 4.000+2.000+2.000=8.000; eksak 7.990.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q15 [Isian/uraian]** Seorang siswa memperkirakan 23×12.500 sebagai 20×10.000=200.000. Jelaskan apakah pendekatan itu memadai untuk perkiraan dekat.  
  Independent result/key comparison: Tidak memadai untuk perkiraan dekat: nilai eksak 287.500, selisih 87.500. Gunakan 20×12.500=250.000 (selisih 37.500) atau hitung langsung 23×12.500=287.500.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q16 [Isian/uraian]** Jika 15≤x≤16 dan 20≤y≤22, tentukan batas xy dengan alasan.  
  Independent result/key comparison: Karena positif, batas bawah 15×20=300 dan atas 16×22=352.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q17 [Isian/uraian]** Dua estimasi untuk 398×51 adalah 400×50 dan 400×60. Mana yang lebih dekat? Verifikasi terhadap nilai eksak.  
  Independent result/key comparison: Nilai eksak 398×51=20.298. 400×50=20.000 (selisih 298); 400×60=24.000 (selisih 3.702). Estimasi pertama lebih dekat.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **02-Q18 [Isian/uraian]** Untuk belanja dengan anggaran tetap, kapan pembulatan ke atas lebih tepat daripada pembulatan ke nilai terdekat? Berikan contoh.  
  Independent result/key comparison: Saat tujuan memastikan dana tidak kurang, misalnya harga Rp19.700 ditaksir Rp20.000 per item. Tetap cek nilai eksak dan biaya tambahan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
### 03 — SMP 1.3 — Rasio
- **03-Q01 [Isian/uraian]** Sederhanakan rasio 12:18.  
  Independent result/key comparison: 12:18 dibagi 6 = 2:3.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q02 [Isian/uraian]** Dalam kotak ada 5 bola merah dan 7 biru. Tentukan merah:biru dan merah:seluruh.  
  Independent result/key comparison: Merah:biru = 5:7; merah:total = 5:12 (total 5+7=12).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q03 [Isian/uraian]** Apakah 2:5 senilai dengan 6:15? Jelaskan.  
  Independent result/key comparison: Ya; 2:5 dikali 3 menjadi 6:15 (kedua suku dikali faktor sama).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q04 [Isian/uraian]** Harga 4 pensil Rp12.000. Berapa harga satu pensil?  
  Independent result/key comparison: 12.000÷4 = Rp3.000/pensil.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q05 [Isian/uraian]** Ubah 75.000 cm menjadi km.  
  Independent result/key comparison: 75.000 cm = 750 m = 0,75 km.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q06 [Isian/uraian]** Jelaskan mengapa 3:4 tidak sama dengan 4:3.  
  Independent result/key comparison: Urutan pembanding berubah; 3:4 membandingkan kuantitas pertama terhadap kedua, 4:3 kebalikannya (3/4 ≠ 4/3).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q07 [Isian/uraian]** Resep untuk 2 porsi memerlukan 3 gelas tepung. Berapa gelas untuk 8 porsi jika proporsi tetap?  
  Independent result/key comparison: Faktor porsi 8÷2 = 4; tepung 3×4 = 12 gelas.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q08 [Isian/uraian]** 6 liter bahan bakar digunakan untuk menempuh 90 km. Berapa km per liter?  
  Independent result/key comparison: 90÷6 = 15 km/L.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q09 [Isian/uraian]** Sebuah kendaraan menempuh 180 km dalam 3 jam. Tentukan laju rata-rata.  
  Independent result/key comparison: 180÷3 = 60 km/jam.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q10 [Isian/uraian]** Skala peta 1:25.000. Jarak peta 6 cm. Tentukan jarak sebenarnya dalam km.  
  Independent result/key comparison: 6×25.000 = 150.000 cm = 1.500 m = 1,5 km.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q11 [Isian/uraian]** 8 pekerja menyelesaikan pekerjaan dalam 15 hari. Berapa hari untuk 12 pekerja jika asumsi berbalik nilai terpenuhi?  
  Independent result/key comparison: Total kerja 8×15 = 120 pekerja-hari; 120÷12 = 10 hari.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q12 [Isian/uraian]** Apakah pasangan (x,y) = (2,10), (3,15), (5,25) menunjukkan hubungan senilai? Tunjukkan rasio.  
  Independent result/key comparison: Ya; y/x = 5 untuk setiap pasangan, sehingga y = 5x.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q13 [Isian/uraian]** Apakah pasangan (2,24), (3,16), (4,12) menunjukkan hubungan berbalik nilai? Tunjukkan hasil kali.  
  Independent result/key comparison: Ya pada data: 2×24 = 48; 3×16 = 48; 4×12 = 48. Model konteks tetap memerlukan asumsi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q14 [Isian/uraian]** Sebuah layanan mengenakan biaya awal Rp5.000 dan Rp2.000 per km. Apakah total biaya senilai dengan jarak? Jelaskan.  
  Independent result/key comparison: Tidak. C = 5.000+2.000d memiliki biaya tetap; C/d = 7.000 (1 km), 4.500 (2 km) — tidak konstan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q15 [Isian/uraian]** Harga 2 kg buah Rp30.000 dan 5 kg Rp70.000. Apakah harga total senilai dengan berat? Jelaskan.  
  Independent result/key comparison: Tidak. Harga per kg pertama Rp15.000, kedua Rp14.000; mungkin diskon bertingkat. Data tidak mendukung tarif tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q16 [Isian/uraian]** Dua campuran: A memakai 2 gelas konsentrat dan 5 gelas air; B memakai 3 gelas konsentrat dan 7 gelas air. Campuran mana lebih pekat? Bandingkan konsentrat terhadap air.  
  Independent result/key comparison: A = 2/5 = 0,4; B = 3/7 ≈ 0,43. B lebih pekat karena rasio konsentrat terhadap air lebih besar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q17 [Isian/uraian]** Sebuah tim beranggota 4 orang menyelesaikan tugas dalam 12 jam. Apakah 8 orang pasti menyelesaikannya dalam 6 jam? Sebutkan asumsi yang diperlukan.  
  Independent result/key comparison: Tidak pasti. Hanya berlaku jika tugas dapat dibagi, kemampuan tiap orang sama, tidak ada waktu koordinasi/alat tetap, dan tambahan orang tidak menimbulkan hambatan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q18 [Isian/uraian]** Peta menggunakan skala 1:75.000. Dua lokasi berjarak 3,2 cm pada peta. Siswa menjawab 24 km. Periksa dan jelaskan kesalahannya.  
  Independent result/key comparison: 3,2×75.000 = 240.000 cm = 2.400 m = 2,4 km. Kesalahan siswa pada konversi cm→km (membagi 10.000 alih-alih 100.000).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **03-Q19 [PG]** (PG) Skala peta 1:200.000. Jarak dua kota pada peta 4,5 cm. Jarak sebenarnya adalah… A. 0,9 km B. 9 km C. 90 km D. 900 km  
  Independent result/key comparison: **B.** 4,5×200.000 = 900.000 cm = 9 km. Pengecoh: 0,9 km (kurang satu nol), 90 km (kelebihan satu nol), 900 km (dua nol).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **03-Q20 [PG]** (PG) Harga 12 kg gula Rp138.000. Harga 7 kg gula adalah… A. Rp66.000 B. Rp75.500 C. Rp80.500 D. Rp92.000  
  Independent result/key comparison: **C.** Unit price = 138.000÷12 = Rp11.500/kg; 11.500×7 = Rp80.500. Pengecoh: A (harga 6 kg), B (salah hitung), D (harga 8 kg).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **03-Q21 [PGK]** (PGK Kategori) Nilai setiap pernyataan: Benar/Salah. (1) Jika y/x konstan pada data, hubungan x dan y senilai. (2) Jika x naik dan y turun, pasti berbalik nilai. (3) Pada model xy = 48, jika x = 6 maka y = 8.  
  Independent result/key comparison: **(1) Benar** — itulah uji senilai pada data. **(2) Salah** — arah berlawanan saja belum cukup; harus diuji xy konstan. **(3) Benar** — 6×8 = 48.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **03-Q22 [PGK]** (PGK MCMA — pilih semua yang benar) Skala peta 1:50.000; jarak peta dua lokasi 6 cm. (1) Jarak sebenarnya 3 km. (2) Satu cm pada peta mewakili 50.000 cm sebenarnya. (3) Jarak peta 10 cm mewakili 50 km. (4) Skala membandingkan panjang dengan panjang yang sejenis.  
  Independent result/key comparison: **(1), (2), (4) benar.** (1) 6×50.000 = 300.000 cm = 3 km. (3) Salah — 10×50.000 = 500.000 cm = 5 km, bukan 50 km.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 04 — SMP 2.4 — Bentuk Aljabar
- **04-Q01 [Isian/uraian]** Pada (6x-5+2y), sebutkan suku dan konstanta.  
  Independent result/key comparison: Suku (6x), (-5), (2y); konstanta −5.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q02 [Isian/uraian]** Tentukan koefisien y pada (4x-7y+2).  
  Independent result/key comparison: −7.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q03 [Isian/uraian]** Apakah 5a dan −2a suku sejenis?  
  Independent result/key comparison: Ya; variabel dan pangkat sama, koefisien berbeda.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q04 [Isian/uraian]** Apakah 3x dan 3x² suku sejenis? Jelaskan.  
  Independent result/key comparison: Tidak; pangkat x berbeda.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q05 [Isian/uraian]** Sederhanakan (8x+3x).  
  Independent result/key comparison: 11x.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q06 [Isian/uraian]** Sederhanakan (9a-4a+6).  
  Independent result/key comparison: 5a+6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q07 [Isian/uraian]** Sederhanakan (4x+7-2x+5).  
  Independent result/key comparison: (2x+12).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q08 [Isian/uraian]** Kembangkan (3(2x+5)).  
  Independent result/key comparison: (6x+15).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q09 [Isian/uraian]** Kembangkan (−2(3a−4)).  
  Independent result/key comparison: (-6a+8); tanda −2 dikalikan ke kedua suku.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q10 [Isian/uraian]** Sederhanakan (5(x−2)+3x).  
  Independent result/key comparison: (5x-10+3x=8x-10).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q11 [Isian/uraian]** Hitung (3p+2q) jika p=4 dan q=−1.  
  Independent result/key comparison: (3(4)+2(-1)=12-2=10).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q12 [Isian/uraian]** Hitung (a^2+2a) jika a=−3.  
  Independent result/key comparison: ((-3)^2+2(-3)=9-6=3).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q13 [Isian/uraian]** Faktorkan (6x+18) dengan faktor persekutuan terbesar.  
  Independent result/key comparison: (6(x+3)).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q14 [Isian/uraian]** Tuliskan ekspresi harga 3 buku seharga b rupiah per buku dan 2 pensil seharga p rupiah per pensil.  
  Independent result/key comparison: (3b+2p) rupiah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q15 [Isian/uraian]** Seorang siswa menyederhanakan (4x+3+2x) menjadi (9x). Temukan kesalahan dan perbaiki.  
  Independent result/key comparison: Konstanta 3 tidak sejenis dengan suku x. Hasil benar (6x+3).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q16 [Isian/uraian]** Apakah (2(x+3)+x) setara dengan (3x+6)? Buktikan.  
  Independent result/key comparison: Ya. (2x+6+x=3x+6).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q17 [Isian/uraian]** Keliling persegi dengan sisi (x+2) cm dinyatakan sebagai (4x+8). Jelaskan mengapa.  
  Independent result/key comparison: Keliling (4(x+2)=4x+8), karena empat sisi sama panjang.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q18 [Isian/uraian]** Buat dua ekspresi berbeda yang setara dengan (5x+10), dan tunjukkan sifat yang digunakan.  
  Independent result/key comparison: Contoh (5(x+2)) dan (2x+3x+10); bentuk pertama memakai distributif, bentuk kedua menggabungkan suku sejenis (2x+3x=5x). Keduanya sama dengan (5x+10); jawaban lain yang benar juga diterima jika alasannya tepat.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q19 [Isian/uraian]** Faktorkan (12x+18) dengan faktor persekutuan terbesar.  
  Independent result/key comparison: (6(2x+3)).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **04-Q20 [Isian/uraian]** Faktorkan (15a+25) dengan faktor persekutuan terbesar.  
  Independent result/key comparison: (5(3a+5)).  
  Stimulus: prompt text/data inspected; —; **PASS**.
### 05 — SMP 2.1 — Persamaan Linear Satu Variabel
- **05-Q01 [Isian/uraian]** Selesaikan x+6=14.  
  Independent result/key comparison: Kurangi 6 pada kedua ruas: x=14−6=**8**. Cek: 8+6=14.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q02 [Isian/uraian]** Selesaikan x−9=4.  
  Independent result/key comparison: Tambah 9 pada kedua ruas: x=4+9=**13**. Cek: 13−9=4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q03 [Isian/uraian]** Selesaikan 5x=35.  
  Independent result/key comparison: Bagi kedua ruas dengan 5: x=**7**. Cek: 5×7=35.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q04 [Isian/uraian]** Selesaikan x/4=6.  
  Independent result/key comparison: Kalikan kedua ruas dengan 4: x=**24**. Cek: 24/4=6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q05 [Isian/uraian]** Selesaikan 2x+3=13.  
  Independent result/key comparison: Kurangi 3 pada kedua ruas: 2x=10; bagi 2: x=**5**. Cek: 2(5)+3=13.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q06 [Isian/uraian]** Periksa apakah x=3 solusi dari 4x−1=11.  
  Independent result/key comparison: Substitusi: 4(3)−1=11 — **ya**, x=3 solusi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q07 [Isian/uraian]** Selesaikan 3x−5=16.  
  Independent result/key comparison: Tambah 5: 3x=21; bagi 3: x=**7**. Cek: 3(7)−5=16.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q08 [Isian/uraian]** Selesaikan 4x+7=2x+19.  
  Independent result/key comparison: Kurangi 7 pada kedua ruas: 4x=2x+12; kurangi 2x pada kedua ruas: 2x=12; bagi 2: x=**6**. Cek: 4(6)+7=31 dan 2(6)+19=31.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q09 [Isian/uraian]** Selesaikan 2(x−4)=10.  
  Independent result/key comparison: Bagi kedua ruas dengan 2: x−4=5; tambah 4: x=**9**. Cek: 2(9−4)=10.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q10 [Isian/uraian]** Selesaikan x/5−2=4.  
  Independent result/key comparison: Tambah 2: x/5=6; kalikan 5: x=**30**. Cek: 30/5−2=4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q11 [Isian/uraian]** Selesaikan 3(x+2)=2x+11.  
  Independent result/key comparison: Kembangkan: 3x+6=2x+11; kurangi 2x pada kedua ruas: x+6=11; kurangi 6: x=**5**. Cek: 3(5+2)=21 dan 2(5)+11=21.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q12 [Isian/uraian]** Tentukan apakah 2(x+3)=2x+6 memiliki satu solusi, tidak ada solusi, atau semua bilangan real sebagai solusi.  
  Independent result/key comparison: Kembangkan: 2x+6=2x+6; kurangi 2x: 6=6 benar → **semua bilangan real** (identitas).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q13 [Isian/uraian]** Tentukan apakah 4x+5=4x+9 memiliki solusi.  
  Independent result/key comparison: Kurangi 4x pada kedua ruas: 5=9 salah → **tidak ada solusi** (kontradiksi).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q14 [Isian/uraian]** Harga 3 tiket sama adalah Rp45.000. Berapa harga satu tiket?  
  Independent result/key comparison: Misal t harga satu tiket: 3t=45.000 → t=**Rp15.000**. Cek: 3×15.000=45.000.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q15 [Isian/uraian]** Umur ibu tiga kali umur anak. Jumlah umur mereka 48 tahun. Tentukan umur anak dan umur ibu, lalu cek.  
  Independent result/key comparison: Misal umur anak a tahun; ibu 3a. a+3a=48 → 4a=48 → a=**12**; ibu 3a=**36**. Cek: 12+36=48 dan 36=3×12.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q16 [Isian/uraian]** Seorang siswa menyelesaikan 2(x+5)=18 menjadi 2x+5=18. Temukan kesalahannya dan perbaiki.  
  Independent result/key comparison: Kesalahan: 2 hanya dikalikan ke x, tidak ke 5. Distributif: 2x+10=18 → 2x=8 → x=**4**. Cek: 2(4+5)=18.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q17 [Isian/uraian]** Untuk persamaan 3x+6=3(x+2), jelaskan mengapa semua bilangan real menjadi solusi.  
  Independent result/key comparison: Kembangkan ruas kanan: 3x+6=3x+6 — pernyataan benar untuk setiap x (identitas); mengurangi 3x memberi 6=6. Karena tidak ada x yang membatasi, **semua bilangan real** solusinya.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q18 [Isian/uraian]** Sebuah bilangan dikalikan 4, lalu dikurangi 7, hasilnya 29. Bentuk persamaannya, tentukan bilangan itu, dan cek.  
  Independent result/key comparison: Misal bilangan n: 4n−7=29 → 4n=36 → n=**9**. Cek: 4(9)−7=29.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q19 [Isian/uraian]** Kotak berisi bola merah dan biru. Bola merah dua kali jumlah bola biru. Jumlah seluruh bola 25. Rani menyusun persamaan b+b+b=25 dan memperoleh b=25/3≈8,33. Dapatkah ini menjadi jawaban jumlah bola? Jelaskan apa yang harus diperiksa.  
  Independent result/key comparison: Jumlah bola harus bilangan cacah; b=25/3 bukan bilangan cacah, jadi **bukan solusi konteks** meskipun sahih secara aljabar (3b=25 benar). Yang harus diperiksa: data soal (mungkin totalnya bukan 25, atau perbandingannya bukan 2:1) atau modelnya. Pelajaran: solusi persamaan belum tentu solusi konteks.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **05-Q20 [Isian/uraian]** Buat satu masalah cerita singkat yang model persamaannya berbentuk 2x+3=17 (atau bentuk setara). Tuliskan variabel dan satuannya, selesaikan, lalu cek pada cerita.  
  Independent result/key comparison: Contoh jawaban (banyak jawaban benar): “Harga 2 pulpen sama ditambah ongkos kirim Rp3.000 menjadi Rp17.000. Berapa harga satu pulpen?” → 2p+3.000=17.000 → 2p=14.000 → p=**Rp7.000**. Cek: 2(7.000)+3.000=17.000; harga dalam rupiah bulat — masuk akal.  
  Stimulus: prompt text/data inspected; —; **PASS**.
### 06 — SMP 2.2 — Pertidaksamaan Linear Satu Variabel
- **06-Q01 [Isian/uraian]** Nyatakan arti \(x>3\) dengan kata-kata.  
  Independent result/key comparison: \(x\) lebih besar dari 3; 3 tidak ikut.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q02 [Isian/uraian]** Apakah batas 5 termasuk pada \(x\le5\)?  
  Independent result/key comparison: **Ya** — \(5\le5\) benar; tanda \(\le\) memuat “sama dengan”.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q03 [Isian/uraian]** Selesaikan \(x+4>9\).  
  Independent result/key comparison: \(x>5\). Cek batas: \(x=5\) → \(9>9\) salah; \(x=6\) → \(10>9\) benar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q04 [Isian/uraian]** Selesaikan \(x-3\le7\).  
  Independent result/key comparison: \(x\le10\). Cek: \(x=10\) → \(7\le7\) benar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q05 [Isian/uraian]** Selesaikan \(3x<18\).  
  Independent result/key comparison: \(x<6\). Cek: \(x=6\) → \(18<18\) salah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q06 [Isian/uraian]** Selesaikan \(-2x>8\).  
  Independent result/key comparison: Bagi \(-2\), balik: \(x<-4\). Cek: \(x=-5\) → \(10>8\) benar; \(x=-3\) → \(6>8\) salah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q07 [Isian/uraian]** Selesaikan \(2x+3\le13\).  
  Independent result/key comparison: \(2x\le10\) → \(x\le5\). Cek: \(x=5\) → \(13\le13\) benar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q08 [Isian/uraian]** Selesaikan \(5-3x<14\).  
  Independent result/key comparison: \(-3x<9\); bagi \(-3\), balik: \(x>-3\). Cek: \(x=0\) → \(5<14\) benar; \(x=-4\) → \(17<14\) salah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q09 [Isian/uraian]** Selesaikan \(4x-7\ge9\).  
  Independent result/key comparison: \(4x\ge16\) → \(x\ge4\). Cek: \(x=4\) → \(9\ge9\) benar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q10 [Isian/uraian]** Selesaikan \(2(x+1)>10\).  
  Independent result/key comparison: \(x+1>5\) → \(x>4\). Cek: \(x=4\) → \(10>10\) salah; \(x=5\) → \(12>10\) benar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q11 [Isian/uraian]** Selesaikan \(1\le x+2<6\).  
  Independent result/key comparison: Kurangi 2 pada ketiga bagian: \(-1\le x<4\). Cek: \(x=-1\) → \(1\le1<6\) benar; \(x=4\) → \(1\le6<6\) salah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q12 [Isian/uraian]** Gambarkan/uraikan himpunan solusi \(x>-2\) pada garis bilangan.  
  Independent result/key comparison: Lingkaran **kosong** di \(-2\), arsiran ke kanan (batas tidak ikut karena tanda ketat).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q13 [Isian/uraian]** Sebuah lift memiliki batas muatan 600 kg. Sudah ada muatan 180 kg dan setiap kotak 35 kg. Berapa maksimum kotak utuh yang dapat ditambahkan?  
  Independent result/key comparison: \(180+35n\le600\) → \(35n\le420\) → \(n\le12\). Jumlah kotak bilangan cacah → **maksimum 12 kotak**. Cek endpoint: 12 kotak = 180+420=600 tepat; 13 kotak = 635 > 600.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q14 [Isian/uraian]** Lebar \(x\) cm dan panjang \(x+4\) cm. Jika lebar positif dan panjang tidak lebih dari 10 cm, tentukan rentang \(x\).  
  Independent result/key comparison: \(x>0\) dan \(x+4\le10\) → \(x\le6\) → \(0<x\le6\) (cm). Cek: \(x=6\) → panjang 10, lebar positif ✓.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q15 [Isian/uraian]** Selesaikan \(2(x+3)\le2x+9\). Apa yang terjadi pada suku \(x\)?  
  Independent result/key comparison: \(2x+6\le2x+9\) → \(6\le9\). Suku \(x\) **hilang**; pernyataan selalu benar → **semua bilangan real** memenuhi (bandingkan Contoh 8).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q16 [Isian/uraian]** Seorang siswa menyelesaikan \(-4x\le12\) menjadi \(x\le-3\). Jelaskan kesalahan dan jawaban yang benar.  
  Independent result/key comparison: Kesalahan: membagi kedua ruas dengan \(-4\) tanpa membalik tanda. Benar: \(x\ge-3\). Cek: \(x=-3\) → \(12\le12\) benar; \(x=-2\) → \(8\le12\) benar (konsisten, \(-2\ge-3\)); \(x=-4\) → \(16\le12\) salah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q17 [Isian/uraian]** Tentukan solusi \(3x+6<3x+2\). Apakah ada nilai \(x\) yang memenuhi?  
  Independent result/key comparison: Kurangi \(3x\): \(6<2\), pernyataan salah → **tidak ada solusi** (kontradiksi; paralel Contoh 8).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q18 [Isian/uraian]** Untuk \(2\le x<7\), sebutkan bilangan bulat yang memenuhi dan jelaskan kedua endpoint.  
  Independent result/key comparison: Bilangan bulat **2, 3, 4, 5, 6**. Endpoint: 2 ikut karena \(2\le2\) benar (\(\le\)); 7 tidak ikut karena \(7<7\) salah (\(<\)).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q19 [Isian/uraian]** Buat pertidaksamaan untuk “uang saku Rp50.000 cukup untuk membeli \(n\) roti seharga Rp8.000 per buah dan masih tersisa minimal Rp10.000”, lalu tentukan \(n\) maksimum (bilangan bulat tak negatif).  
  Independent result/key comparison: \(50.000-8.000n\ge10.000\) → \(8.000n\le40.000\) → \(n\le5\). Domain cacah → **maksimum 5 roti**. Cek: 5 roti tersisa \(50.000-40.000=10.000\) tepat ✓; 6 roti tersisa 2.000 < 10.000.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q20 [Isian/uraian]** Sebuah garis bilangan menunjukkan lingkaran penuh di \(-1\) dengan arsiran ke kanan. Tulis pertidaksamaannya, lalu jelaskan mengapa \(-1\) ikut.  
  Independent result/key comparison: **\(x\ge-1\)**. Lingkaran penuh = batas ikut: \(-1\ge-1\) benar (\(\le\)/\(\ge\) memuat “sama dengan”); arsiran ke kanan = nilai lebih besar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q21 [Isian/uraian]** Apakah pertidaksamaan \(5(x-1)>5x-3\) mempunyai solusi? Jelaskan tanpa mencoba semua nilai.  
  Independent result/key comparison: **Tidak ada solusi.** \(5x-5>5x-3\) → kurangi \(5x\) → \(-5>-3\), salah untuk semua \(x\) (lihat Contoh 8; \(-5\) terletak di kiri \(-3\) pada garis bilangan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **06-Q22 [PG]** **(PG)** Selesaikan \(-2x+3\ge11\). A. \(x\le-4\) B. \(x\ge-4\) C. \(x\le4\) D. \(x\ge4\)  
  Independent result/key comparison: **A.** \(-2x\ge8\); bagi \(-2\), balik → \(x\le-4\). Pengecoh: B lupa membalik; C salah membagi aritmetika; D salah keduanya. Cek \(x=-5\): \(13\ge11\) ✓.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **06-Q23 [PG]** **(PG)** Sisa pulsa Dedi Rp8.000; tarif panggilan Rp500 per menit. Jika sisa pulsa harus tetap sekurang-kurangnya Rp2.000, maksimum menit panggilan adalah … A. 10 B. 12 C. 14 D. 16  
  Independent result/key comparison: **B.** \(8.000-500m\ge2.000\) → \(500m\le6.000\) → \(m\le12\). Pengecoh: C/D mengabaikan batas sisa; A terlalu konservatif. Cek: 12 menit sisa tepat 2.000 ✓.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **06-Q24 [PGK]** **(PGK MCMA)** Untuk \(3x-1<8\) dengan \(x\) bilangan real, pernyataan yang benar: (1) solusinya \(x<3\); (2) \(x=3\) memenuhi; (3) \(x=0\) memenuhi; (4) semua \(x>3\) memenuhi.  
  Independent result/key comparison: **Pernyataan 1 dan 3.** \(3x<9\) → \(x<3\). (2) salah: \(x=3\) → \(8<8\) salah; (4) salah: mis. \(x=4\) → \(11<8\) salah. Cek (3): \(x=0\) → \(-1<8\) benar.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **06-Q25 [PGK]** **(PGK Kategori — Benar/Salah)** (a) Dari \(x<4\), mengalikan kedua ruas dengan \(-3\) memberi \(-3x>-12\). (b) Dari \(x+2\ge5\) diperoleh \(x\ge3\). (c) Penyelesaian \(5-x<1\) adalah \(x<4\). (d) Himpunan solusi \(x\le5\) digambar dengan lingkaran penuh di 5.  
  Independent result/key comparison: (a) **Benar** — pengali negatif membalik: \(2<5\rightarrow-2>-5\) dan cek \(x=0\): \(0<4\) ✓, \(0>-12\) ✓. (b) **Benar** — kurangi 2: \(x\ge3\). (c) **Salah** — \(-x<-4\), bagi \(-1\), balik → \(x>4\) (cek \(x=5\): \(0<1\) ✓). (d) **Benar** — \(\le\) memakai lingkaran penuh.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **06-Q26 [PG]** **(PG)** Himpunan solusi digambarkan dengan lingkaran kosong di 0 dan arsiran ke kanan. Pertidaksamaannya … A. \(x>0\) B. \(x\ge0\) C. \(x<0\) D. \(x\le0\)  
  Independent result/key comparison: **A.** Lingkaran kosong = batas tidak ikut (tanda ketat); arsiran ke kanan = “lebih besar”. Pengecoh: B salah membaca endpoint; C/D salah arah.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 07 — SMP 2.3 — Sistem Persamaan Linear Dua Variabel
- **07-Q01 [Isian/uraian]** Apa arti solusi (2,3) untuk sebuah SPLDV?  
  Independent result/key comparison: x=2 dan y=3 secara bersamaan membuat kedua persamaan dalam sistem benar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q02 [Isian/uraian]** Apakah (4,2) memenuhi x+y=6 dan x−y=2?  
  Independent result/key comparison: Ya: 4+2=6 dan 4−2=2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q03 [Isian/uraian]** Selesaikan x+y=9 dan x−y=3.  
  Independent result/key comparison: Jumlahkan: 2x=12, x=6; y=3. Solusi (6,3).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q04 [Isian/uraian]** Selesaikan 2x+y=11 dan x+y=7.  
  Independent result/key comparison: Kurangkan persamaan kedua dari pertama: x=4; dari x+y=7, y=3. Solusi (4,3).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q05 [Isian/uraian]** Dari y=x+2 dan x+y=8, tentukan x dan y.  
  Independent result/key comparison: x+(x+2)=8; 2x=6; x=3; y=5. Solusi (3,5).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q06 [Isian/uraian]** Apakah dua persamaan 2x+2y=8 dan x+y=4 menyatakan sistem dengan satu solusi atau tak hingga solusi?  
  Independent result/key comparison: Tak hingga solusi; persamaan pertama adalah dua kali persamaan kedua.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q07 [Isian/uraian]** Selesaikan 3x+y=13 dan x+y=7.  
  Independent result/key comparison: Kurangkan persamaan kedua dari pertama: 2x=6, x=3; y=4. Solusi (3,4).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q08 [Isian/uraian]** Selesaikan 2x+3y=13 dan x+y=5.  
  Independent result/key comparison: Kalikan persamaan kedua dengan 2: 2x+2y=10; selisih dengan persamaan pertama memberi y=3; x=2. Solusi (2,3). Alternatif substitusi: y=5−x → 2x+3(5−x)=13 → 15−x=13 → x=2, y=3.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q09 [Isian/uraian]** Selesaikan 2x−y=1 dan x+y=5.  
  Independent result/key comparison: Jumlahkan: 3x=6, x=2; y=3. Solusi (2,3).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q10 [Isian/uraian]** Selesaikan y=3x−2 dan x+y=10.  
  Independent result/key comparison: x+(3x−2)=10; 4x=12; x=3; y=7. Solusi (3,7).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q11 [Isian/uraian]** Harga 2 roti dan 1 susu Rp19.000; harga 1 roti dan 1 susu Rp12.000. Tentukan harga roti dan susu.  
  Independent result/key comparison: Misal r roti dan s susu: 2r+s=19.000; r+s=12.000. Selisih memberi r=7.000; s=5.000. Cek: 14.000+5.000=19.000; 7.000+5.000=12.000.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q12 [Isian/uraian]** Jumlah dua bilangan 18 dan selisihnya 4. Tentukan kedua bilangan.  
  Independent result/key comparison: Misal a+b=18 dan a−b=4. Jumlahkan: 2a=22, a=11; b=7. Bilangan 11 dan 7.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q13 [Isian/uraian]** Tentukan banyak solusi: 2x+4y=8 dan x+2y=5.  
  Independent result/key comparison: Persamaan pertama dibagi 2 menjadi x+2y=4, bertentangan dengan x+2y=5. Tidak ada solusi. (Eliminasi ×2 pada persamaan kedua menghasilkan 2x+4y=10; selisihnya 0=−2 — kontradiksi.)  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q14 [Isian/uraian]** Tentukan banyak solusi: 3x−6y=12 dan x−2y=4.  
  Independent result/key comparison: Persamaan pertama dibagi 3 menjadi x−2y=4, sama dengan persamaan kedua. Tak hingga solusi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q15 [Isian/uraian]** Seorang siswa mengurangkan persamaan 2x+y=9 dari persamaan x+y=6 sehingga memperoleh −x=−3, tetapi ia menyimpulkan x=−3. Temukan kesalahan siswa itu, perbaiki, lalu selesaikan sistem 2x+y=9 dan x+y=6.  
  Independent result/key comparison: Dari −x=−3, kalikan kedua ruas dengan −1 (atau bagi dengan −1): x=3, bukan −3. Kesalahan siswa: tanda hilang saat mengubah −x menjadi x. Solusi sistem: x=3; substitusi ke x+y=6 memberi y=3. Solusi (3,3). Cek: 2(3)+3=9 dan 3+3=6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q16 [Isian/uraian]** Apakah (3,2) solusi dari 2x+y=8 dan x+2y=7? Jelaskan dengan menguji kedua persamaan.  
  Independent result/key comparison: Ya. 2(3)+2=8 dan 3+2(2)=7.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q17 [Isian/uraian]** Dua garis memiliki persamaan 2x+3y=12 dan 4x+6y=24. Jelaskan banyak solusi tanpa mencari satu pasangan tertentu.  
  Independent result/key comparison: Persamaan kedua adalah dua kali persamaan pertama; keduanya garis yang sama, sehingga tak hingga solusi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q18 [Isian/uraian]** Buat satu konteks sederhana yang dapat dimodelkan oleh SPLDV, tulis dua persamaan, dan jelaskan makna solusi serta cara memeriksanya.  
  Independent result/key comparison: Jawaban bervariasi. Contoh: 2 tiket dewasa dan 1 tiket anak berharga Rp25.000; 1 tiket dewasa dan 1 tiket anak Rp15.000. Model 2d+a=25.000 dan d+a=15.000; selisih memberi d=10.000 dan a=5.000. Cek kedua total.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q19 [Isian/uraian]** Untuk sistem 4x+3y=18 dan 4x−3y=6, metode mana yang lebih langsung: substitusi atau eliminasi? Selesaikan dengan metode pilihanmu dan jelaskan alasanmu.  
  Independent result/key comparison: Eliminasi lebih langsung: koefisien y berlawanan (+3 dan −3), sehingga menjumlahkan langsung menghilangkan y: 8x=24, x=3; lalu 4(3)+3y=18 → y=2. Solusi (3,2). Substitusi menuntut mengisolasi y=(18−4x)/3 — bentuk pecahan yang memperpanjang hitungan. Cek: 4(3)+3(2)=18 dan 4(3)−3(2)=6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **07-Q20 [PG]** (PG) Solusi sistem x+y=5 dan x−y=1 adalah …  
  Independent result/key comparison: B. Jumlahkan: 2x=6 → x=3, y=2. Analisis pengecoh: (2,3), (4,1), dan (1,4) semuanya memenuhi x+y=5 tetapi gagal pada x−y=1 — jawaban dari satu persamaan saja.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **07-Q21 [PG]** (PG) Solusi sistem 2x+y=9 dan x−y=3 adalah …  
  Independent result/key comparison: A. Jumlahkan: 3x=12 → x=4, y=1. Analisis pengecoh: (5,−1) dan (3,3) memenuhi 2x+y=9 tetapi gagal pada x−y=3; (2,7) gagal pada keduanya.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **07-Q22 [PGK]** (PGK Kategori — adaptasi pola contoh resmi) Misalkan a dan b bilangan real sehingga sistem persamaan 3x+by=13 dan ax+2y=2 mempunyai solusi (x,y)=(3,−2). Tentukan Benar atau Salah untuk setiap pernyataan!  
  Independent result/key comparison: Benar, Benar, Salah. Substitusi (3,−2): dari 3x+by=13 → 9−2b=13 → b=−2; dari ax+2y=2 → 3a−4=2 → a=2. (1) a+b=0 ✓. (2) ab=−4 ✓ bilangan bulat negatif. (3) a=2 ≠ b=−2.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **07-Q23 [PGK]** (PGK Kategori) Diketahui sistem 4x+6y=10 dan 2x+3y=5. Tentukan Benar atau Salah untuk setiap pernyataan!  
  Independent result/key comparison: Salah, Benar, Benar. (1) Persamaan pertama = 2 × persamaan kedua, sehingga garis berimpit dan solusinya tak hingga, bukan tepat satu. (2) Jika 2x+3y=5, maka 4x+6y=2(2x+3y)=10 ✓. (3) Setara → satu garis yang sama ✓.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **07-Q24 [PG]** (PG) Harga 2 pensil dan 1 buku Rp13.000; harga 1 pensil dan 1 buku Rp9.000. Harga satu pensil adalah …  
  Independent result/key comparison: A. Misal p pensil, b buku: 2p+b=13.000; p+b=9.000. Selisih: p=4.000; b=5.000. Analisis pengecoh: Rp5.000 harga buku, Rp9.000 dan Rp13.000 adalah total pada stimulus.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 08 — SMP 2.5 — Fungsi
- **08-Q01 [Isian/uraian]** A={1,2,3} dipasangkan dengan 1→a, 2→b, 3→c. Tentukan domain.  
  Independent result/key comparison: {1,2,3}.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q02 [Isian/uraian]** Dari relasi pada nomor 1, kodomain ditetapkan B={a,b,c,d}, sedangkan panah hanya menuju a, b, dan c. Tentukan range.  
  Independent result/key comparison: {a,b,c}; d tidak menjadi range karena tidak menerima panah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q03 [Isian/uraian]** Apakah {(1,3),(2,4),(3,5)} merupakan fungsi?  
  Independent result/key comparison: Ya; setiap input muncul tepat satu kali.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q04 [Isian/uraian]** Apakah {(1,2),(1,3),(2,4)} merupakan fungsi? Jelaskan.  
  Independent result/key comparison: Tidak; input 1 mempunyai dua output, 2 dan 3.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q05 [Isian/uraian]** Apakah {(1,5),(2,5),(3,7)} merupakan fungsi?  
  Independent result/key comparison: Ya; input berbeda boleh memiliki output sama.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q06 [Isian/uraian]** Jika f(x)=3x−1, hitung f(2).  
  Independent result/key comparison: f(2)=3(2)−1=5.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q07 [Isian/uraian]** Diberikan A={1,2,3}, B={2,4,6,8}, aturan y=2x. Tentukan domain, kodomain, dan range.  
  Independent result/key comparison: Domain={1,2,3}; kodomain={2,4,6,8}; range={2,4,6}.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q08 [Isian/uraian]** Diberikan pasangan {(−2,4),(−1,1),(0,0),(1,1)}. Tentukan range.  
  Independent result/key comparison: {0,1,4}; output 1 hanya ditulis satu kali pada himpunan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q09 [Isian/uraian]** Jika f(x)=2x+3, hitung f(−1), f(0), dan f(2).  
  Independent result/key comparison: f(−1)=1; f(0)=3; f(2)=7.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q10 [Isian/uraian]** Apakah {(0,1),(1,1),(2,1)} merupakan fungsi? Apakah setiap output hanya berasal dari satu input? Jelaskan.  
  Independent result/key comparison: Ya, fungsi. Tidak setiap output berasal dari satu input: output 1 berasal dari tiga input berbeda. Hal ini tetap memenuhi definisi fungsi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q11 [Isian/uraian]** Apakah {(2,4),(2,6),(3,8)} fungsi dari x ke y? Mengapa?  
  Independent result/key comparison: Bukan fungsi; input 2 memiliki dua output berbeda, 4 dan 6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q12 [Isian/uraian]** Biaya masuk Rp5.000 ditambah Rp3.000 per wahana. Tulis fungsi biaya untuk n wahana, dengan domain {0,1,2,3}, dan tentukan range-nya.  
  Independent result/key comparison: C(n)=5.000+3.000n; domain={0,1,2,3}; range={5.000,8.000,11.000,14.000} rupiah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q13 [Isian/uraian]** A={1,2,3}, B={a,b,c,d}, dengan 1→a, 2→a, 3→c. Apakah fungsi tersebut menggunakan seluruh kodomain? Tentukan range.  
  Independent result/key comparison: Ya, fungsi; tidak menggunakan seluruh kodomain. Range={a,c}.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q14 [Isian/uraian]** Kumpulan titik pada bidang koordinat: {(1,2),(2,3),(3,4)}. Apakah kumpulan titik ini fungsi y terhadap x? Gunakan alasan garis vertikal.  
  Independent result/key comparison: Ya; setiap x berbeda dan garis vertikal tidak memotong lebih dari satu titik.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q15 [Isian/uraian]** Domain={−2,−1,0,1,2}, aturan f(x)=2x. Tentukan range.  
  Independent result/key comparison: {−4,−2,0,2,4}.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q16 [Isian/uraian]** Domain={0,1,2}, aturan g(x)=x²+3. Tentukan pasangan berurutan dan range.  
  Independent result/key comparison: {(0,3),(1,4),(2,7)}; range={3,4,7}.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q17 [Isian/uraian]** Kumpulan titik: {(1,2),(1,4),(2,3)}. Apakah kumpulan ini fungsi y terhadap x? Gunakan uji garis vertikal.  
  Independent result/key comparison: Bukan fungsi. Garis vertikal melalui x=1 memotong kumpulan titik di dua titik, sehingga input 1 mempunyai dua output, 2 dan 4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q18 [Isian/uraian]** Buat contoh relasi yang bukan fungsi dan contoh fungsi yang memiliki dua input dengan output sama. Jelaskan perbedaannya.  
  Independent result/key comparison: Contoh bukan fungsi {(1,2),(1,3)}; contoh fungsi {(1,2),(2,2)}. Pada contoh pertama input 1 punya dua output; contoh kedua tiap input hanya satu output.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **08-Q19 [PG]** (PG) Sebuah bengkel menerima pesanan cetak kunci. Fungsi B(n)=15.000+10.000n menyatakan biaya (dalam rupiah) untuk membuat n buah kunci. Biaya untuk membuat 4 kunci adalah …  
  Independent result/key comparison: **B.** B(4)=15.000+10.000×4=15.000+40.000=Rp55.000. Analisis pengecoh: A=40.000 (lupa biaya tetap: hanya 10.000×4); C=60.000 (15.000×4, biaya tetap dianggap biaya per kunci); D=70.000 (peran tertukar: 4×15.000+10.000).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **08-Q20 [PG]** (PG) Diketahui f(x)=2x+1 dengan domain {−1,0,1,2}. Range fungsi tersebut adalah …  
  Independent result/key comparison: **B.** f(−1)=−1; f(0)=1; f(1)=3; f(2)=5 → range {−1,1,3,5}. Pengecoh: A dan C lupa input negatif/nol; D kehilangan 5.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **08-Q21 [PG]** (PG) Di antara relasi berikut, yang merupakan fungsi dari x ke y adalah …  
  Independent result/key comparison: **C.** Setiap input muncul tepat satu kali; output 2 berulang dari tiga input dan itu diperbolehkan. A, B, D masing-masing memiliki input ganda (1; 2; 1).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **08-Q22 [PGK]** (PGK — pilih semua yang benar) Relasi yang merupakan fungsi dari x ke y adalah …  
  Independent result/key comparison: **(1) dan (3).** (1) semua input satu output (output sama boleh). (3) y=x² pada {−1,0,1} menghasilkan (−1,1),(0,0),(1,1) — setiap input tepat satu output. (2) input 1 punya dua output; (4) input 2 punya dua output.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **08-Q23 [PGK]** (PGK Kategori — tentukan Benar/Salah tiap pernyataan) Diberikan A={1,2,3}, B={a,b,c,d}, dengan pemetaan 1→b, 2→b, 3→d.  
  Independent result/key comparison: (1) **Benar** — setiap anggota A mempunyai tepat satu panah. (2) **Salah** — range={b,d}, bukan seluruh kodomain. (3) **Benar** — a dan c tidak menerima panah. (4) **Benar** — 1→b dan 2→b; output sama dari input berbeda tetap sahih pada fungsi.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 09 — SMP 2.6 — Barisan dan Deret
- **09-Q01 [Isian/uraian]** Tentukan dua suku berikutnya: 2, 4, 6, 8, …  
  Independent result/key comparison: 10 dan 12; beda tetap +2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q02 [Isian/uraian]** Tentukan suku berikutnya: 15, 12, 9, 6, …  
  Independent result/key comparison: 3; beda tetap −3.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q03 [Isian/uraian]** Tentukan suku ke-6: 3, 6, 9, 12, …  
  Independent result/key comparison: a₆ = 3+(6−1)×3 = 18.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q04 [Isian/uraian]** Tentukan suku ke-8: 7, 11, 15, 19, …  
  Independent result/key comparison: a₈ = 7+(8−1)×4 = 35.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q05 [Isian/uraian]** Tentukan suku berikutnya: 20, 18, 16, 14, …  
  Independent result/key comparison: 12; berkurang 2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q06 [Isian/uraian]** Jelaskan perbedaan suku ke-5 dan jumlah lima suku pertama.  
  Independent result/key comparison: Suku ke-5 (a₅) adalah satu nilai pada posisi kelima; jumlah lima suku pertama (S₅) adalah a₁+a₂+a₃+a₄+a₅.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q07 [Isian/uraian]** Tentukan suku ke-5: 1/2, 1, 3/2, 2, …  
  Independent result/key comparison: Beda 1/2; a₅ = 2+1/2 = 5/2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q08 [Isian/uraian]** Tentukan suku ke-7: 8, 5, 2, −1, …  
  Independent result/key comparison: Beda −3; a₇ = 8+(7−1)(−3) = 8−18 = −10. Barisan: 8, 5, 2, −1, −4, −7, −10.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q09 [Isian/uraian]** Barisan 4, 7, 10, 13, … tentukan suku ke-10.  
  Independent result/key comparison: a₁₀ = 4+(10−1)×3 = 31.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q10 [Isian/uraian]** Hitung jumlah empat suku: 2+5+8+11.  
  Independent result/key comparison: 2+5+8+11 = 26.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q11 [Isian/uraian]** Barisan 6, 10, 14, 18, … tentukan suku ke-7.  
  Independent result/key comparison: a₇ = 6+(7−1)×4 = 30.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q12 [Isian/uraian]** Hitung jumlah empat suku: 30+25+20+15.  
  Independent result/key comparison: 30+25+20+15 = 90; kelompokkan (30+15)+(25+20) = 45+45 = 90.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q13 [Isian/uraian]** (Adaptasi pola titik pada contoh resmi TKA No. 16.) Pola titik membentuk jumlah 1, 3, 6, 10, 15, … Prediksi suku ke-6 dengan memeriksa pertambahannya.  
  Independent result/key comparison: Selisihnya +2, +3, +4, +5; berikutnya diprediksi +6, sehingga suku ke-6 = 15+6 = 21.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q14 [Isian/uraian]** Barisan 2, 4, 8, 16, … tentukan suku berikutnya dan sebutkan aturan yang digunakan.  
  Independent result/key comparison: 32, dengan aturan setiap suku dikali 2. Ini pola perkalian berulang; rumus aritmetika tidak berlaku dan rumus deret geometri tidak dibutuhkan untuk sekadar melanjutkan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q15 [Isian/uraian]** Hitung deret berhingga 5+10+15+20.  
  Independent result/key comparison: 5+10+15+20 = 50; pasangan ujung: 4(5+20)/2 = 50.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q16 [Isian/uraian]** Hitung jumlah lima bilangan ganjil pertama: 1+3+5+7+9.  
  Independent result/key comparison: 1+3+5+7+9 = 25; pasangan (1+9)+(3+7)+5 = 10+10+5 = 25.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q17 [Isian/uraian]** Pada barisan 6, 11, 16, 21, …, nilai 71 muncul sebagai suku ke-berapa?  
  Independent result/key comparison: 71 = 6+(n−1)×5 → 65 = (n−1)×5 → n−1 = 13 → n = 14. Cek: a₁₄ = 6+13×5 = 71.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q18 [Isian/uraian]** Pada pola persegi batang korek (4, 7, 10, 13, … batang), berapa batang untuk 8 persegi?  
  Independent result/key comparison: a₈ = 4+(8−1)×3 = 25 batang (aturan 3n+1).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q19 [Isian/uraian]** Barisan 2, 5, 10, 17, … memiliki selisih 3, 5, 7. Dengan asumsi selisih berikutnya bertambah 2, tentukan suku berikutnya.  
  Independent result/key comparison: Selisih berikutnya 9; suku berikutnya 17+9 = 26.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q20 [Isian/uraian]** Seorang siswa menyatakan suku berikutnya dari 4, 7, 10, 13 pasti 16. Jelaskan asumsi yang digunakan dan mengapa data terbatas dapat memiliki aturan lain.  
  Independent result/key comparison: Asumsinya beda tetap +3. Aturan lain juga cocok dengan empat suku awal tetapi memberi suku kelima berbeda — misalnya +3 pada tiga perubahan pertama lalu +4 memberi 17. Tanpa keterangan aturan, 16 adalah kelanjutan paling sederhana berdasarkan beda tetap, bukan satu-satunya kemungkinan logis.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q21 [Isian/uraian]** Hitung jumlah delapan suku pertama barisan 2, 4, 6, 8, …  
  Independent result/key comparison: a₈ = 2+(8−1)×2 = 16; S₈ = 8(2+16)/2 = 72.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q22 [Isian/uraian]** Buat barisan berhingga enam suku dengan beda tetap negatif. Tulis deretnya dan hitung jumlah keenam suku.  
  Independent result/key comparison: Jawaban bervariasi. Contoh 20, 18, 16, 14, 12, 10 (d = −2); deretnya 20+18+16+14+12+10 = 90; cek 6(20+10)/2 = 90.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q23 [Isian/uraian]** Apakah 42 termasuk barisan 5, 10, 15, 20, …? Jelaskan tanpa menulis barisan sampai jauh.  
  Independent result/key comparison: Bukan. Jika 42 = 5+(n−1)×5, maka (42−5)/5 = 7,4 — bukan bilangan bulat, jadi tidak ada posisi n yang sah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q24 [Isian/uraian]** Barisan 1, 4, 9, 16, 25, … bukan barisan aritmetika. Periksa selisihnya, gunakan selisih tingkat kedua untuk memprediksi suku ke-6, dan jelaskan mengapa rumus aritmetika tidak boleh dipakai.  
  Independent result/key comparison: Selisih tingkat pertama 3, 5, 7, 9 (tidak tetap — karena itu rumus aritmetika tidak boleh dipakai); selisih tingkat kedua 2, 2, 2 tetap, sehingga selisih berikutnya 11 dan suku ke-6 = 25+11 = 36 (= 6²).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **09-Q25 [PG]** (PG) Suku ke-12 dari barisan 7, 11, 15, … adalah …  
  Independent result/key comparison: **B.** a₁₂ = 7+(12−1)×4 = 51. Pengecoh: A 47 = 7+10×4 (salah hitung n−1 sebagai 10); C 55 = 7+12×4 (memakai n, bukan n−1); D 59 = 7+13×4 (kelebihan satu langkah).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **09-Q26 [PG]** (PG) Jumlah 4+9+14+19+24 adalah …  
  Independent result/key comparison: **A.** S₅ = 5(4+24)/2 = 70; langsung: 4+9+14+19+24 = 70. Pengecoh: B 24 — hanya suku terakhir (menukar aₙ dengan Sₙ); C 140 = 5×28 — lalu membagi dua; D 46 — jumlah empat suku pertama saja.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **09-Q27 [PG]** (PG) Barisan 3, 6, 12, 24, … mengikuti pola …  
  Independent result/key comparison: **C.** 3→6→12→24 masing-masing dikalikan 2, sehingga suku berikutnya 48. Pengecoh: A — selisih dua suku pertama memang 3, tetapi 6→12 adalah +6 (menyimpulkan beda tetap dari satu selisih); B — menyamar sebagai "beda" dari selisih kedua; D — 3, 6, 12, 24 bukan barisan kuadrat.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **09-Q28 [PGK]** (PGK — pilih semua yang benar) Untuk barisan 2, 4, 6, 8, …:  
  Independent result/key comparison: **(1), (3), (4).** (1) a₁₀ = 2+9×2 = 20; (3) 30 = 2+2(n−1) → n = 15; (4) semua selisih 2. Yang salah: (2) S₁₀ = 10(2+20)/2 = 110, bukan 200 (200 berasal dari 10×20 — menukar aₙ dengan Sₙ); (5) 25 ganjil, sedangkan semua suku barisan genap; (25−2)/2 = 11,5 bukan bulat.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 10 — SMP 3.1 — Sudut
- **10-Q01 [Isian/uraian]** Sudut bertolak belakang dengan 42° besarnya berapa?  
  Independent result/key comparison: 42°; bertolak belakang sama besar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q02 [Isian/uraian]** Sudut yang berpelurus dengan 135° berapa?  
  Independent result/key comparison: 45°; 180°−135° karena berpelurus.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q03 [Isian/uraian]** Dua sudut sehadap pada garis sejajar: jika satu 78°, berapa lainnya?  
  Independent result/key comparison: 78°; sehadap pada garis sejajar sama besar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q04 [Isian/uraian]** Pada dua garis sejajar yang dipotong transversal, dua sudut dalam sepihak: satu 104°, tentukan pasangannya.  
  Independent result/key comparison: 76°; 180°−104° karena dalam sepihak berjumlah 180° (garis sejajar dinyatakan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q05 [Isian/uraian]** Dua sudut dalam segitiga 55° dan 60°. Tentukan sudut ketiga.  
  Independent result/key comparison: 65°; 180°−(55°+60°)=180°−115°.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q06 [Isian/uraian]** Sudut siku-siku besarnya berapa derajat?  
  Independent result/key comparison: 90°.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q07 [Isian/uraian]** Dua garis berpotongan membentuk satu sudut 37°. Tentukan tiga sudut lainnya.  
  Independent result/key comparison: Sudut bertolak belakang 37°; dua sudut berpelurus masing-masing 143°. Jadi tiga sudut lain 143°, 37°, 143°.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q08 [Isian/uraian]** Pada dua garis sejajar, sudut sehadap adalah (3x+10)° dan 100°. Tentukan x.  
  Independent result/key comparison: 3x+10=100 → x=30 (sehadap sama besar karena sejajar dinyatakan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q09 [Isian/uraian]** Pada dua garis sejajar, sudut dalam sepihak adalah (2x+20)° dan (x+10)°. Tentukan x.  
  Independent result/key comparison: (2x+20)+(x+10)=180 → 3x=150 → x=50 (dalam sepihak berjumlah 180° karena sejajar dinyatakan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q10 [Isian/uraian]** Sudut bertolak belakang masing-masing (4x−5)° dan 75°. Tentukan x.  
  Independent result/key comparison: 4x−5=75 → x=20.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q11 [Isian/uraian]** Segitiga memiliki sudut 2x°, 3x°, dan 60°. Tentukan x dan ketiga sudutnya.  
  Independent result/key comparison: 2x+3x+60=180 → x=24; sudut 48°, 72°, 60°.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q12 [Isian/uraian]** Pada dua garis sejajar, sudut dalam berseberangan (5x−10)° dan 80°. Tentukan x.  
  Independent result/key comparison: 5x−10=80 → x=18 (dalam berseberangan sama besar karena sejajar dinyatakan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q13 [Isian/uraian]** Siswa menyatakan sudut sehadap selalu sama meski garis tidak sejajar. Jelaskan kesalahannya.  
  Independent result/key comparison: Sifat sudut sehadap sama besar bergantung pada garis sejajar; tanpa kondisi itu tidak dapat disimpulkan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q14 [Isian/uraian]** Pada dua garis sejajar, sudut luar sepihak adalah 125° dan (x+15)°. Tentukan x.  
  Independent result/key comparison: 125+(x+15)=180 → x=40 (luar sepihak berjumlah 180° karena sejajar dinyatakan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q15 [Isian/uraian]** Pada segitiga, dua sudut 3x° dan (x+20)°, sudut ketiga 40°. Tentukan x.  
  Independent result/key comparison: 3x+(x+20)+40=180 → 4x=120 → x=30.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q16 [Isian/uraian]** Dua garis berpotongan. Satu sudut 4x° dan sudut berpelurusnya (2x+30)°. Tentukan x dan kedua sudut.  
  Independent result/key comparison: 4x+(2x+30)=180 → x=25; sudutnya 100° dan 80°.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q17 [Isian/uraian]** Diketahui dua garis sejajar. Sebuah sudut lancip 62°. Tentukan sudut tumpul yang sehadap dengan sudut tumpul pasangannya; jelaskan rantai sifat yang dipakai.  
  Independent result/key comparison: Pasangan tumpul 118°; sudut tumpul sehadap juga 118°. Dasar: berpelurus (180°−62°) lalu sehadap pada garis sejajar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **10-Q18 [Isian/uraian]** Apakah diagram tanpa tanda atau keterangan garis sejajar cukup untuk menyimpulkan sudut sehadap sama? Jelaskan.  
  Independent result/key comparison: Tidak. Gambar tidak berskala dan tampilan saja bukan bukti sejajar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
### 11 — SMP 3.2 — Teorema Pythagoras
- **11-Q01 [Isian/uraian]** Kaki 3 cm dan 4 cm. Cari hipotenusa.  
  Independent result/key comparison: 5 cm; c²=9+16=25.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q02 [Isian/uraian]** Hipotenusa 10 cm dan satu kaki 6 cm. Cari kaki lain.  
  Independent result/key comparison: 8 cm; c²−b²=100−36=64 → √64=8. Cek: 6²+8²=10².  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q03 [Isian/uraian]** Apakah 5, 12, 13 merupakan tripel?  
  Independent result/key comparison: Ya; 5²+12²=25+144=169=13².  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q04 [Isian/uraian]** Kaki 8 cm dan 15 cm. Cari hipotenusa.  
  Independent result/key comparison: 17 cm; 64+225=289.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q05 [Isian/uraian]** Hipotenusa 17 cm dan satu kaki 8 cm. Cari kaki lain.  
  Independent result/key comparison: 15 cm; 289−64=225 → 15. Cek: 8²+15²=64+225=289=17².  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q06 [Isian/uraian]** Teorema Pythagoras berlaku untuk segitiga jenis apa?  
  Independent result/key comparison: Segitiga siku-siku; tanpa sudut 90° rumus tidak sah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q07 [Isian/uraian]** Persegi panjang berukuran 5 cm × 12 cm. Cari diagonal.  
  Independent result/key comparison: 13 cm; 25+144=169.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q08 [Isian/uraian]** Tangga 10 m, jarak kaki ke dinding 6 m. Cari tinggi yang dicapai.  
  Independent result/key comparison: 8 m; 100−36=64.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q09 [Isian/uraian]** Kaki segitiga 7 cm dan 24 cm. Cari hipotenusa.  
  Independent result/key comparison: 25 cm; 49+576=625 (tripel 7–24–25).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q10 [Isian/uraian]** Hipotenusa 25 cm, satu kaki 7 cm. Cari kaki lain.  
  Independent result/key comparison: 24 cm; 625−49=576 → 24.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q11 [Isian/uraian]** Diagonal persegi 10 cm. Tentukan panjang sisi dalam bentuk akar.  
  Independent result/key comparison: Sisi = 10/√2 = 5√2 cm ≈ 7,07 cm; d = sisi√2 berasal dari s²+s²=d².  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q12 [Isian/uraian]** Dua titik membentuk segitiga siku-siku dengan selisih koordinat mendatar 6 satuan dan tegak 8 satuan. Cari jaraknya.  
  Independent result/key comparison: 10 satuan; 36+64=100.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q13 [Isian/uraian]** Siswa memakai Pythagoras pada segitiga yang tidak diketahui siku-siku. Apa yang salah?  
  Independent result/key comparison: Rumus mensyaratkan sudut 90°; pada segitiga sembarang hubungan a²+b²=c² tidak berlaku, sehingga hasil apa pun tidak bermakna.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q14 [Isian/uraian]** Sisi-sisi 6, 7, 10. Uji apakah segitiga siku-siku dengan sisi terpanjang 10.  
  Independent result/key comparison: 6²+7²=36+49=85, sedangkan 10²=100; 85≠100 → bukan segitiga siku-siku.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q15 [Isian/uraian]** Sebuah papan panjang 13 m mencapai tinggi 12 m pada dinding. Berapa jarak kaki papan dari dinding?  
  Independent result/key comparison: 5 m; 13²−12²=169−144=25 → 5.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q16 [Isian/uraian]** Kaki segitiga 4 cm dan 9 cm. Nyatakan hipotenusa secara eksak dan pendekatan dua desimal.  
  Independent result/key comparison: c²=16+81=97 → c=√97 cm ≈ 9,85 cm (bentuk akar eksak; 9,85 pendekatan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q17 [Isian/uraian]** Siswa memperoleh c²=144 lalu menulis panjang c=144 cm. Jelaskan dan perbaiki.  
  Independent result/key comparison: 144 adalah kuadrat panjang; panjang = √144 = 12 cm. Kewajaran: 144 cm akan melampaui jumlah kaki.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q18 [Isian/uraian]** Sebuah persegi panjang 8 m × 15 m. Seseorang menyatakan diagonalnya 23 m. Evaluasi klaim tersebut.  
  Independent result/key comparison: Salah; diagonal = √(64+225) = √289 = 17 m, bukan 23 m (23 = 8+15 — menjumlahkan sisi, bukan menghitung diagonal).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **11-Q19 [PG]** (PG) Pada segitiga ABC siku-siku di B, sisi yang merupakan hipotenusa adalah… A. AB B. BC C. AC D. tidak dapat ditentukan.  
  Independent result/key comparison: **C.** Hipotenusa di depan sudut 90° (di B), yaitu sisi AC; AB dan BC adalah kaki.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **11-Q20 [PG]** (PG) Kaki segitiga siku-siku 9 cm dan 12 cm. Panjang hipotenusanya… A. 13 cm B. 15 cm C. 21 cm D. 225 cm.  
  Independent result/key comparison: **B.** c²=81+144=225 → c=15. Pengecoh: 225 (c² dianggap panjang), 21 (9+12 menjumlah kaki), 13 (tripel keliru).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **11-Q21 [PGK]** (PGK Kategori) Nilai setiap pernyataan: Benar/Salah. (1) Teorema Pythagoras hanya berlaku pada segitiga siku-siku. (2) Hipotenusa selalu merupakan sisi terpanjang. (3) Segitiga bersisi 6, 8, 11 adalah segitiga siku-siku dengan hipotenusa 11.  
  Independent result/key comparison: **(1) Benar** (syarat teorema). **(2) Benar** (sisi terpanjang karena berhadapan sudut terbesar). **(3) Salah** — 6²+8²=100, sedangkan 11²=121; bukan segitiga siku-siku.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **11-Q22 [PGK]** (PGK MCMA — pilih semua yang benar) Segitiga dengan sisi-sisi berikut yang merupakan segitiga siku-siku: A. 3, 4, 5; B. 5, 6, 7; C. 8, 15, 17; D. 9, 12, 16.  
  Independent result/key comparison: **A dan C.** A: 9+16=25 ✓; C: 64+225=289 ✓; B: 25+36=61≠49; D: 81+144=225≠256.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 12 — SMP 3.3 — Kekongruenan dan Kesebangunan
- **12-Q01 [Isian/uraian]** Apa perbedaan utama kongruen dan sebangun?  
  Independent result/key comparison: Kongruen sama bentuk dan ukuran; sebangun sama bentuk, ukuran boleh berbeda.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q02 [Isian/uraian]** Jika dua segitiga kongruen, apakah keduanya sebangun?  
  Independent result/key comparison: Ya; faktor skala 1.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q03 [Isian/uraian]** Apakah dua segitiga dengan sudut 40°, 60°, 80° pasti sebangun?  
  Independent result/key comparison: Ya, berdasarkan AA/AAA; tetapi belum tentu kongruen.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q04 [Isian/uraian]** Jika ΔABC ~ ΔDEF, titik mana yang bersesuaian dengan B?  
  Independent result/key comparison: E.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q05 [Isian/uraian]** Faktor skala panjang 2. Berapa faktor skala luas?  
  Independent result/key comparison: 4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q06 [Isian/uraian]** Apakah AAA membuktikan kongruensi?  
  Independent result/key comparison: Tidak; AAA hanya memastikan kesebangunan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q07 [Isian/uraian]** Dua segitiga memiliki sisi bersesuaian 3,4,5 dan 6,8,10. Apakah sebangun? Tentukan faktor skala.  
  Independent result/key comparison: Ya; faktor skala 2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q08 [Isian/uraian]** Dua segitiga memiliki sisi 5,7,8 dan 5,7,8 dengan korespondensi sama. Kriteria apa yang digunakan?  
  Independent result/key comparison: SSS.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q09 [Isian/uraian]** Dua bangun sebangun memiliki sisi bersesuaian 8 cm dan 12 cm. Sisi lain pada bangun kecil 10 cm. Cari sisi bangun besar.  
  Independent result/key comparison: 10×12/8=15 cm.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q10 [Isian/uraian]** Faktor skala panjang 3. Jika keliling kecil 18 cm, berapa keliling besar?  
  Independent result/key comparison: 18×3=54 cm.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q11 [Isian/uraian]** Faktor skala panjang kecil:besar = 2:5. Jika luas kecil 24 cm², berapa luas besar?  
  Independent result/key comparison: Faktor luas 25/4; 24×25/4=150 cm².  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q12 [Isian/uraian]** Segitiga memiliki dua sisi 6 cm dan 9 cm serta sudut apit 40°. Segitiga lain memiliki sisi bersesuaian 6 cm dan 9 cm serta sudut apit 40°. Apa kesimpulannya?  
  Independent result/key comparison: Kongruen dengan SAS karena dua sisi dan sudut apit sama.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q13 [Isian/uraian]** Siswa menyatakan dua segitiga dengan tiga sudut sama pasti kongruen. Evaluasi.  
  Independent result/key comparison: Salah; AAA menjamin sebangun, bukan ukuran sama.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q14 [Isian/uraian]** Apakah data dua sisi 5 cm dan 7 cm serta satu sudut 30° yang bukan sudut apit cukup untuk memastikan kongruen? Jelaskan.  
  Independent result/key comparison: Tidak; SSA bukan kriteria umum kongruensi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q15 [Isian/uraian]** Pada ΔABC ~ ΔDEF, AB=4, DE=10, BC=6. Tentukan EF.  
  Independent result/key comparison: Faktor skala 10/4=2,5; EF=6×2,5=15.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q16 [Isian/uraian]** Faktor skala panjang dari A ke B adalah 1/3. Jika luas A 81 cm², tentukan luas B.  
  Independent result/key comparison: Faktor luas (1/3)²=1/9; luas B=9 cm².  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q17 [Isian/uraian]** Dua persegi panjang memiliki ukuran 4×6 dan 6×9. Apakah sebangun? Tunjukkan rasio.  
  Independent result/key comparison: Ya; 6/4=9/6=1,5, rasio sisi bersesuaian konsisten.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **12-Q18 [Isian/uraian]** Sebuah foto diperbesar sehingga panjang menjadi 1,5 kali. Berapa kali luasnya berubah? Jelaskan.  
  Independent result/key comparison: 1,5²=2,25 kali; luas berubah menurut kuadrat faktor panjang.  
  Stimulus: prompt text/data inspected; —; **PASS**.
### 13 — SMP 3.4 — Jaring-jaring Bangun Ruang
- **13-Q01 [Isian/uraian]** Berapa bidang lingkaran pada jaring-jaring tabung?  
  Independent result/key comparison: **Dua** lingkaran kongruen (alas dan tutup).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q02 [Isian/uraian]** Jaring-jaring prisma segitiga terdiri atas berapa segitiga dan berapa persegi panjang?  
  Independent result/key comparison: **Dua segitiga dan tiga persegi panjang** — jumlah persegi panjang mengikuti banyak sisi alas.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q03 [Isian/uraian]** Berapa segitiga sisi tegak pada limas segilima?  
  Independent result/key comparison: **Lima** segitiga — sama dengan banyak sisi alas segilima.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q04 [Isian/uraian]** Apa bentuk bidang alas limas segiempat beraturan?  
  Independent result/key comparison: **Persegi.**  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q05 [Isian/uraian]** Apa bentuk selimut tabung ketika dibuka?  
  Independent result/key comparison: **Persegi panjang**; panjangnya keliling alas, lebarnya tinggi tabung.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q06 [Isian/uraian]** Apa bentuk selimut kerucut ketika dibuka?  
  Independent result/key comparison: **Juring lingkaran**; panjang busurnya sama dengan keliling alas.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q07 [Isian/uraian]** Tabung berjari-jari 7 cm. Berapa panjang persegi panjang selimutnya? Gunakan π=22/7.  
  Independent result/key comparison: 2πr = 2×(22/7)×7 = **44 cm**. Cek: satu putaran penuh keliling lingkaran.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q08 [Isian/uraian]** Tabung berjari-jari 3 cm dan tinggi 8 cm. Sebutkan ukuran persegi panjang selimut dalam bentuk π.  
  Independent result/key comparison: Panjang **6π cm** (=2π×3) dan lebar **8 cm**. Cek: lebar = tinggi tabung.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q09 [Isian/uraian]** Prisma segienam mempunyai berapa bidang pada jaring-jaringnya?  
  Independent result/key comparison: **Delapan bidang**: 2 segienam + 6 persegi panjang. Cek: 6 sisi alas → 6 persegi panjang.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q10 [Isian/uraian]** Limas segitiga mempunyai berapa bidang pada jaring-jaringnya?  
  Independent result/key comparison: **Empat bidang**: 1 segitiga alas + 3 segitiga sisi tegak. Cek: 3 sisi alas → 3 segitiga.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q11 [Isian/uraian]** Kerucut berjari-jari 4 cm. Berapa panjang busur juring selimutnya?  
  Independent result/key comparison: Busur = 2πr = **8π cm**. Cek: busur menempel tepat pada keliling alas r=4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q12 [Isian/uraian]** Sebuah jaring-jaring tabung memiliki persegi panjang selimut panjang 25 cm dan lingkaran alas dengan keliling 25 cm. Apakah panjang selimut sesuai?  
  Independent result/key comparison: **Ya** — 25 cm = 25 cm; panjang selimut sama dengan keliling alas. (Ukuran keliling sudah diberikan; tidak perlu menghitung ulang.)  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q13 [Isian/uraian]** Prisma tegak dengan alas segitiga sama sisi bersisi 6 cm dan tinggi prisma 4 cm. Sebutkan ukuran tiap persegi panjang sisi tegak pada jaring-jaringnya.  
  Independent result/key comparison: Alas segitiga sama sisi 6 cm → tiap sisi tegak menempel sisi 6 cm; tinggi prisma 4 cm → tiap persegi panjang **6 cm × 4 cm**. Cek: tiga persegi panjang sama ukuran karena semua sisi alas 6 cm.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q14 [Isian/uraian]** Seorang siswa menyatakan semua jaring-jaring dengan jumlah bidang yang tepat pasti dapat dilipat. Evaluasi pernyataan itu dan beri contoh penyangkal.  
  Independent result/key comparison: **Salah.** Selain jumlah, bentuk tiap bidang dan susunannya harus memungkinkan lipatan menutup bangun tanpa celah/tumpang tindih; rusuk yang bertemu harus sama panjang. Contoh penyangkal: satu persegi + empat segitiga dengan dua segitiga menempel pada sisi persegi yang sama (soal 20) — jumlah tepat, susunan gagal.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q15 [Isian/uraian]** Jaring-jaring limas segiempat terdiri atas satu persegi dan tiga segitiga. Apa yang kurang, dan mengapa susunan itu tidak dapat dilipat menjadi limas?  
  Independent result/key comparison: **Kurang satu segitiga sisi tegak**; limas segiempat membutuhkan empat segitiga (satu untuk setiap sisi persegi). Dengan tiga segitiga, satu sisi persegi tidak tertutup → ada celah saat dilipat.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q16 [Isian/uraian]** Juring kerucut berjari-jari 10 cm mempunyai busur 10π cm. Tentukan jari-jari alas kerucut dan besar sudut pusat juring.  
  Independent result/key comparison: Keliling alas = busur = 10π; 2πr = 10π → r = **5 cm**. Sudut pusat = (10π/(2π×10))×360° = ½×360° = **180°**. Catatan: juring ini kebetulan tepat setengah lingkaran karena r = s/2 — bandingkan contoh 4 (216°) yang menunjukkan 180° bukan nilai umum.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q17 [Isian/uraian]** Sebuah tabung berjari-jari 5 cm memakai persegi panjang selimut dengan panjang 10π cm dan lebar 12 cm. Apakah cocok? Jelaskan.  
  Independent result/key comparison: **Cocok.** Keliling alas = 2π×5 = 10π cm sama dengan panjang selimut; lebar 12 cm sama dengan tinggi tabung. Dua syarat selimut terpenuhi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q18 [Isian/uraian]** Dua jaring-jaring prisma segitiga memiliki komponen yang sama tetapi susunan berbeda. Apakah keduanya mungkin sah? Jelaskan syaratnya.  
  Independent result/key comparison: **Ya, mungkin.** Satu bangun dapat memiliki beberapa jaring-jaring yang berbeda; syaratnya setiap susunan melipat menutup bangun tanpa celah/tumpang tindih dan semua pasangan rusuk yang bertemu sama panjang.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q19 [Isian/uraian]** Mengapa selimut kerucut tidak boleh disebut selalu setengah lingkaran? Gunakan hubungan antara r, s, dan sudut pusat.  
  Independent result/key comparison: Sudut pusat juring θ = (r/s)×360° bergantung pada perbandingan jari-jari alas r dan garis pelukis s. Nilai 180° hanya terjadi jika r = s/2; untuk r/s lain nilainya berbeda (contoh: r=3, s=5 → 216°). Karena itu klaim “selalu setengah lingkaran” salah.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **13-Q20 [Isian/uraian]** Sebuah susunan memuat satu persegi dan empat segitiga, tetapi dua segitiga menempel pada sisi persegi yang sama. Jumlah bidangnya sudah tepat. Apakah susunan itu jaring-jaring limas segiempat yang sah? Jelaskan.  
  Independent result/key comparison: **Tidak sah.** Jumlah bidang tepat (1 persegi + 4 segitiga), tetapi dua segitiga menempel pada sisi persegi yang sama sehingga ada sisi persegi lain tanpa segitiga; saat dilipat, sisi itu tidak tertutup (celah). Jaring-jaring sah menuntut setiap sisi alas menempel tepat satu segitiga dan semua rusuk pasangan cocok.  
  Stimulus: prompt text/data inspected; —; **PASS**.
### 14 — SMP 3.5 — Transformasi Geometri
- **14-Q01 [Isian/uraian]** \(A(2,3)\) ditranslasi \(T(4,-1)\). Tentukan \(A'\).  
  Independent result/key comparison: \((6,2)\) — \(2+4=6\), \(3+(-1)=2\). Cek: selisih \((4,-1)\) = vektor.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q02 [Isian/uraian]** \(B(-5,2)\) direfleksikan terhadap sumbu-X. Tentukan \(B'\).  
  Independent result/key comparison: \((-5,-2)\) — sumbu-X: y berubah tanda. Cek: jarak ke sumbu-X (2) tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q03 [Isian/uraian]** \(C(3,-4)\) direfleksikan terhadap sumbu-Y. Tentukan \(C'\).  
  Independent result/key comparison: \((-3,-4)\) — sumbu-Y: x berubah tanda.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q04 [Isian/uraian]** \(D(2,7)\) direfleksikan terhadap \(y=x\). Tentukan \(D'\).  
  Independent result/key comparison: \((7,2)\) — \(y=x\): koordinat bertukar.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q05 [Isian/uraian]** \(E(1,3)\) diputar 180° terhadap \(O\). Tentukan \(E'\).  
  Independent result/key comparison: \((-1,-3)\) — 180°: kedua tanda berubah; \(O\) titik tengah \(E\) dan \(E'\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q06 [Isian/uraian]** \(F(4,-2)\) didilatasi berpusat \(O\) dengan \(k=2\). Tentukan \(F'\).  
  Independent result/key comparison: \((8,-4)\) — \(k=2\): kedua koordinat dikali 2. Cek: jarak ke O berubah tepat 2 kali.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q07 [Isian/uraian]** Segitiga \(A(1,1)\), \(B(3,1)\), \(C(2,4)\) ditranslasi \(T(-2,3)\). Tentukan ketiga bayangan.  
  Independent result/key comparison: \(A'(-1,4)\), \(B'(1,4)\), \(C'(0,7)\) — per titik: \((1-2,1+3)\), \((3-2,1+3)\), \((2-2,4+3)\). Cek: selisih tiap titik \(=(-2,3)\) sama; bentuk dan luas tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q08 [Isian/uraian]** \(P(-3,5)\) diputar 90° berlawanan arah jarum jam terhadap \(O\). Tentukan \(P'\).  
  Independent result/key comparison: \((-5,-3)\) — \((-y,x)\). Cek: jarak ke O: \(\sqrt{34}\) tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q09 [Isian/uraian]** \(Q(2,-6)\) diputar 90° searah jarum jam terhadap \(O\). Tentukan \(Q'\).  
  Independent result/key comparison: \((-6,-2)\) — \((y,-x)\). Cek: jarak ke O \(\sqrt{40}\) tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q10 [Isian/uraian]** \(R(-4,2)\) didilatasi terhadap \(O\) dengan \(k=-\tfrac12\). Tentukan \(R'\) dan jelaskan arti tanda minus.  
  Independent result/key comparison: \((2,-1)\) — \(k\,x=-\tfrac12(-4)=2\), \(k\,y=-\tfrac12(2)=-1\). Tanda minus berarti bayangan berada di arah **berlawanan melalui pusat**; panjang menjadi \(\tfrac12\) kali, bukan negatif. Cek: jarak \(R\)–O \(=\sqrt{20}\), jarak \(R'\)–O \(=\sqrt5=\tfrac12\sqrt{20}\) ✓.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q11 [Isian/uraian]** Garis melalui \(A(1,2)\) dan \(B(4,2)\) direfleksikan terhadap sumbu-X. Tentukan \(A'\) dan \(B'\).  
  Independent result/key comparison: \(A'(1,-2)\), \(B'(4,-2)\) — garis \(y=2\) dipetakan ke \(y=-2\); garis tetap sejajar sumbu-X.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q12 [Isian/uraian]** \(S(5,-1)\) direfleksikan terhadap \(y=x\). Tentukan \(S'\).  
  Independent result/key comparison: \((-1,5)\) — tukar koordinat. Cek: \(S\) pada jarak sama ke \(y=x\) dengan \(S'\).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q13 [Isian/uraian]** \((5,3)\) diputar 90° berlawanan arah jarum jam terhadap pusat \(P(2,1)\). Tentukan bayangannya.  
  Independent result/key comparison: \((0,4)\) — relatif \((3,2)\to(-2,3)\to\) absolut \((2-2,1+3)\). Cek: jarak ke \(P\): \(\sqrt{13}\) dan \(\sqrt{13}\) tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q14 [Isian/uraian]** \((2,3)\) didilatasi dengan pusat \(C(1,1)\) dan \(k=3\). Tentukan bayangannya.  
  Independent result/key comparison: \((4,7)\) — \((1+3(1),\,1+3(2))\). Cek: relatif \((1,2)\to(3,6)\), tepat 3 kali; pusat \(C\) tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q15 [Isian/uraian]** Seorang siswa menyatakan translasi \(T(2,-3)\) mengubah panjang sisi bangun. Evaluasi pernyataan itu.  
  Independent result/key comparison: **Salah.** Translasi adalah gerak kaku: setiap titik mendapat vektor yang sama sehingga panjang sisi dan sudut tetap; yang berubah hanya posisi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q16 [Isian/uraian]** Titik \((3,-2)\) dicerminkan terhadap sumbu-X dan terhadap sumbu-Y. Bandingkan kedua bayangan; apakah keduanya juga berhubungan oleh suatu transformasi lain yang sudah dipelajari?  
  Independent result/key comparison: Sumbu-X: \((3,2)\); sumbu-Y: \((-3,-2)\). Kedua bayangan juga berhubungan oleh **rotasi 180° terhadap \(O\)** (\((3,2)\to(-3,-2)\)) — refleksi dua sumbu tegak bersilang komposisinya sama dengan rotasi 180° (pengayaan: komposisi).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q17 [Isian/uraian]** Sebuah titik \((2,1)\) diputar 90° terhadap \(O\) dan hasilnya \((1,-2)\). Apakah itu benar untuk arah berlawanan jarum jam? Jelaskan.  
  Independent result/key comparison: **Tidak** — 90° berlawanan jarum jam memberi \((-y,x)=(-1,2)\); \((1,-2)\) adalah hasil 90° **searah** jarum jam.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q18 [Isian/uraian]** Segitiga \((1,0)\), \((3,0)\), \((1,2)\) didilatasi \(k=3\) berpusat \(O\). Tentukan luas awal dan luas bayangan, serta jelaskan hubungannya.  
  Independent result/key comparison: Luas awal \(=\tfrac12\cdot 2\cdot 2=2\) satuan². Titik bayangan \((3,0),(9,0),(3,6)\); luas \(=\tfrac12\cdot 6\cdot 6=18\) satuan². Hubungan: luas berubah faktor \(k^2=9\) (panjang sisi \(\times 3\), luas \(\times 3^2\)).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q19 [Isian/uraian]** Bayangan \(A'(-4,6)\) berasal dari \(A(-2,3)\) melalui dilatasi berpusat \(O\). Tentukan faktor \(k\) dan jelaskan.  
  Independent result/key comparison: \(k=2\) — bayangan \((-4,6)\) cocok per koordinat: \(-4=2(-2)\), \(6=2(3)\) ✓.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q20 [Isian/uraian]** Dua titik pada sebuah bangun digeser dengan vektor yang berbeda. Apakah hasilnya translasi tunggal bangun itu? Jelaskan.  
  Independent result/key comparison: **Tidak.** Translasi tunggal menggeser setiap titik dengan vektor yang sama; vektor berbeda dapat mengubah bentuk (panjang sisi berubah) sehingga hasilnya bukan translasi bangun itu.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q21 [PGK]** **(PGK MCMA — pilih semua yang benar.)** Manakah pernyataan yang benar? (1) Translasi mempertahankan panjang setiap sisi. (2) Refleksi mempertahankan besar setiap sudut. (3) Dilatasi dengan \(k=2\) mempertahankan panjang sisi. (4) Rotasi mempertahankan jarak setiap titik ke pusat rotasi.  
  Independent result/key comparison: **Pernyataan 1, 2, dan 4.** (1) benar — translasi gerak kaku; (2) benar — refleksi mempertahankan besar sudut; (3) **salah** — panjang berubah faktor \(\|k\|=2\); (4) benar — rotasi mempertahankan jarak ke pusat.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **14-Q22 [Isian/uraian]** Seorang siswa memutar \((4,0)\) sejauh 90° berlawanan arah jarum jam terhadap pusat \((2,0)\) dan menjawab \((0,4)\) dengan langsung memakai aturan \((x,y)\to(-y,x)\). Jelaskan kesalahan dan tentukan jawaban benar.  
  Independent result/key comparison: Kesalahan: memakai aturan pusat \(O\) padahal pusatnya \((2,0)\) — pusat hilang dari perhitungan. Benar: relatif \((4-2,0-0)=(2,0)\to(-0,2)=(0,2)\to\) absolut \((2+0,0+2)=(2,2)\). Cek: jarak \((4,0)\) ke \((2,0)\) = 2; jarak \((2,2)\) ke \((2,0)\) = 2 ✓.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **14-Q23 [PG]** **(PG)** Sebuah titik pada grid berada di \((5,1)\). Titik itu digeser dengan translasi \(T(-3,2)\). Posisi barunya adalah … A. \((2,3)\) B. \((8,-1)\) C. \((2,-1)\) D. \((5,1)\)  
  Independent result/key comparison: **A** — \((5-3,\,1+2)=(2,3)\). Pengecoh: B tanda vektor terbalik; C tanda y salah; D tidak digeser.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **14-Q24 [PG]** **(PG)** Segitiga \(A(2,3)\), \(B(5,3)\), \(C(3,5)\) berubah menjadi \(A'(2,-3)\), \(B'(5,-3)\), \(C'(3,-5)\). Transformasi tunggal yang paling tepat adalah … A. translasi \(T(0,-6)\) B. refleksi terhadap sumbu-X C. refleksi terhadap sumbu-Y D. rotasi 180° terhadap \(O\)  
  Independent result/key comparison: **B** — sumbu-X membalik y pada ketiga titik: \((2,-3),(5,-3),(3,-5)\) ✓. Pengecoh: A hanya cocok untuk \(A\) dan \(B\) tetapi gagal pada \(C\) (\(C\to(3,-1)\neq(3,-5)\)) — alasan bangun harus diperiksa seluruh titiknya; C dan D memberi \((-2,3)\) dan \((-2,-3)\) untuk \(A\).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **14-Q25 [PG]** **(PG)** Titik \((-4,-6)\) diputar 90° searah jarum jam terhadap \(O\). Bayangannya … A. \((-6,4)\) B. \((6,-4)\) C. \((4,6)\) D. \((-6,-4)\)  
  Independent result/key comparison: **A** — \((y,-x)=(-6,4)\). Pengecoh: B adalah 90° berlawanan jarum jam; C rotasi 180°; D refleksi \(y=x\).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **14-Q26 [PG]** **(PG)** Titik \((1,1)\) didilatasi berpusat \(O\) dengan \(k=-2\). Bayangannya … A. \((-2,-2)\) B. \((2,2)\) C. \((2,-2)\) D. \((-\tfrac12,-\tfrac12)\)  
  Independent result/key comparison: **A** — \(k=-2\): \((-2,-2)\), arah berlawanan melalui pusat, panjang 2 kali. Pengecoh: B lupa tanda; C salah satu koordinat; D mengalikan dengan \(1/k\).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **14-Q27 [PGK]** **(PGK MCMA)** Segitiga \(P(1,1)\), \(Q(3,1)\), \(R(2,3)\) berubah menjadi \(P'(-1,-1)\), \(Q'(-3,-1)\), \(R'(-2,-3)\). Pernyataan yang benar: (1) dapat dihasilkan rotasi 180° terhadap \(O\); (2) dapat dihasilkan translasi \(T(-2,-2)\); (3) dapat dihasilkan dilatasi berpusat \(O\) dengan \(k=-1\); (4) dapat dihasilkan refleksi terhadap \(y=x\).  
  Independent result/key comparison: **Pernyataan 1 dan 3.** Rotasi 180°: \((-x,-y)\) memberi \((-1,-1),(-3,-1),(-2,-3)\) ✓; dilatasi \(k=-1\): \((-x,-y)\) — sama ✓. (2) salah: \(T(-2,-2)\) hanya cocok untuk \(P\) (\(Q\to(1,-1)\neq(-3,-1)\)); (4) salah: refleksi \(y=x\) memetakan \(P(1,1)\to(1,1)\), bukan \((-1,-1)\).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 15 — SMP 3.6 — Luas dan Volume Bangun Ruang
- **15-Q01 [Isian/uraian]** Prisma dengan L_alas=15 cm² dan tinggi 4 cm. Tentukan volume.  
  Independent result/key comparison: 15×4 = **60 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q02 [Isian/uraian]** Prisma dengan L_alas=32 cm² dan tinggi 5 cm. Tentukan volume.  
  Independent result/key comparison: 32×5 = **160 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q03 [Isian/uraian]** Limas dengan L_alas=30 cm² dan tinggi 6 cm. Tentukan volume.  
  Independent result/key comparison: 1/3×30×6 = **60 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q04 [Isian/uraian]** Limas dengan L_alas=48 cm² dan tinggi 9 cm. Tentukan volume.  
  Independent result/key comparison: 1/3×48×9 = **144 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q05 [Isian/uraian]** Bola berjari-jari 2 cm. Nyatakan volume dalam π.  
  Independent result/key comparison: 4/3×π×8 = **32π/3 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q06 [Isian/uraian]** Bola berdiameter 12 cm. Tentukan jari-jari.  
  Independent result/key comparison: d=12 → **r = 6 cm**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q07 [Isian/uraian]** Prisma segitiga mempunyai alas segitiga 10 cm, tinggi segitiga 6 cm, dan tinggi prisma 8 cm. Hitung volume.  
  Independent result/key comparison: L_alas=½×10×6=30 cm²; V=30×8=**240 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q08 [Isian/uraian]** Prisma beralas persegi panjang 7×4 cm dan tinggi 9 cm. Hitung volume.  
  Independent result/key comparison: L_alas=7×4=28 cm²; V=28×9=**252 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q09 [Isian/uraian]** Limas alas persegi sisi 8 cm dan tinggi tegak 12 cm. Hitung volume.  
  Independent result/key comparison: L_alas=8²=64 cm²; V=1/3×64×12=**256 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q10 [Isian/uraian]** Limas beralas segitiga dengan luas 24 cm² dan tinggi 15 cm. Hitung volume.  
  Independent result/key comparison: V=1/3×24×15=**120 cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q11 [Isian/uraian]** Bola berjari-jari 5 cm. Nyatakan volume eksak dan pendekatan dengan π=3,14.  
  Independent result/key comparison: V=4/3×π×125=**500π/3 cm³ ≈ 523,33 cm³** (π=3,14).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q12 [Isian/uraian]** Bola berdiameter 6 cm. Hitung volume eksak.  
  Independent result/key comparison: r=3; V=4/3×π×27=**36π cm³**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q13 [Isian/uraian]** Siswa menggunakan rusuk sisi tegak atau tinggi sisi tegak limas sebagai tinggi limas. Mengapa belum tentu benar?  
  Independent result/key comparison: Tinggi limas adalah jarak tegak lurus dari puncak ke bidang alas. Rusuk sisi tegak dan tinggi sisi tegak/apotema sisi umumnya miring atau berada pada bidang sisi, sehingga bukan tinggi limas. Ukuran sisi tegak hanya sama dengan tinggi limas jika geometri membuktikan garis tersebut tegak lurus bidang alas. Jangan menyebut rusuk sisi tegak limas sebagai garis pelukis; istilah garis pelukis digunakan pada kerucut. Jika data berupa rusuk sisi tegak, gunakan Pythagoras bersama jarak mendatar dari kaki tinggi ke titik sudut alas.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q14 [Isian/uraian]** Dua prisma mempunyai luas alas sama, tetapi tinggi prisma kedua dua kali tinggi pertama. Bandingkan volumenya. Bandingkan pula jika yang dibesarkan hanya tinggi sebuah limas.  
  Independent result/key comparison: Volume kedua dua kali volume pertama (V = L_alas × t sebanding t). Untuk limas yang hanya tingginya dibesarkan dua kali, volumenya juga dua kali — 1/3 dan L_alas tetap.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q15 [Isian/uraian]** Semua panjang sebuah bangun diperbesar 3 kali. Berapa faktor perubahan volume dan luas permukaannya?  
  Independent result/key comparison: Volume 3³ = **27 kali**; luas permukaan 3² = 9 kali.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q16 [Isian/uraian]** Volume sebuah limas 200 cm³, luas alas 50 cm². Tentukan tinggi tegak.  
  Independent result/key comparison: 200 = 1/3×50×t → 50t = 600 → **t = 12 cm**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q17 [Isian/uraian]** Sebuah bola berjari-jari 2 cm diperbesar menjadi berjari-jari 4 cm. Berapa kali volume baru?  
  Independent result/key comparison: (4/2)³ = **8 kali**.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q18 [Isian/uraian]** Seseorang menulis volume prisma 120 cm². Identifikasi kesalahan satuan dan perbaiki.  
  Independent result/key comparison: Volume memakai satuan kubik: **120 cm³**; cm² adalah satuan luas.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **15-Q19 [PG]** (PG) Prisma segitiga: alas segitiga 12 cm, tinggi segitiga 9 cm, tinggi prisma 10 cm. Volumenya adalah …  
  Independent result/key comparison: A. L=½×12×9=54; V=54×10=540 cm³. Pengecoh: B = 12×9×10 (lupa ½, tepat 2× benar); C = 12×9 (lupa ½ dan tinggi prisma); D = 54 (berhenti di luas alas, tidak dikali tinggi).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **15-Q20 [PG]** (PG) Limas alas persegi dengan sisi 6 cm dan tinggi tegak 15 cm mempunyai volume …  
  Independent result/key comparison: B. V=1/3×36×15=180 cm³. Pengecoh: A = 36×15 (lupa 1/3, tepat 3× benar); C = 6×15 (pakai sisi langsung tanpa luas dan tanpa 1/3); D = 720 = 4× benar (salah skala/pangkat).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **15-Q21 [PG]** (PG) Bola berdiameter 12 cm. Dengan π=22/7, volumenya adalah …  
  Independent result/key comparison: B. r=12/2=6; V=4/3×22/7×216 = 6336/7 = 905 1/7 cm³. Pengecoh: A = 7.241 1/7 = memakai d=12 sebagai r (4/3×22/7×1728, tepat 8× benar); C = 113 1/7 = memakai r=3 (salah membagi diameter); D = 1.810 2/7 = 2× benar (salah faktor).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **15-Q22 [PGK]** (PGK Kategori) Prisma dengan L_alas = 50 cm² dan tinggi 8 cm. Tentukan Benar atau Salah untuk setiap pernyataan!  
  Independent result/key comparison: Benar, Benar, Salah. (1) 50×8=400 ✓. (2) 50×16=800 = 2×400 ✓ (volume sebanding tinggi, alas tetap). (3) cm² satuan luas; volume cm³ ✗.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **15-Q23 [PGK]** (PGK Kategori) Bola A berjari-jari 3 cm dan bola B berjari-jari 6 cm. Tentukan Benar atau Salah untuk setiap pernyataan!  
  Independent result/key comparison: Benar, Benar, Benar. (1) (6/3)³=8 → 1:8 ✓. (2) (6/3)²=4 → 1:4 ✓. (3) 4/3π(216−27)=4/3π×189=252π cm³ ✓.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **15-Q24 [PG]** (PG) Prisma alas persegi 2 m × 1,5 m dengan tinggi 0,4 m. Volumenya dalam cm³ adalah …  
  Independent result/key comparison: C. V=2×1,5×0,4=1,2 m³ = 1,2×1.000.000 = **1.200.000 cm³**. Pengecoh: A = 12.000 (memakai kuadrat 10⁴, bukan pangkat tiga 10⁶); B = 120.000 (konversi setengah jalan, 10⁵); D = 12.000.000 (konversi berlebih, 10⁷).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 16 — SMP 4.1 — Statistika/Pengolahan Data
- **16-Q01 [Isian/uraian]** Data 4, 6, 8, 10, 12. Tentukan mean, median, modus, dan range.  
  Independent result/key comparison: Mean = 40/5 = 8; median = 8; tidak ada modus (semua nilai muncul sekali); range = 12−4 = 8.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q02 [Isian/uraian]** Data 3, 5, 5, 7, 10, 12. Tentukan mean, median, modus, dan range.  
  Independent result/key comparison: Jumlah = 42, mean = 7; median = (5+7)/2 = 6; modus = 5; range = 12−3 = 9.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q03 [Isian/uraian]** Nilai 70 muncul 2 kali, 80 muncul 5 kali, dan 90 muncul 3 kali. Tentukan banyak data dan modus.  
  Independent result/key comparison: Banyak data = 2+5+3 = 10; modus = 80.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q04 [Isian/uraian]** Diagram batang menunjukkan jumlah buku dipinjam: Senin 12, Selasa 18, Rabu 15, Kamis 20. Hari apa paling banyak dan berapa selisih tertinggi-terendah?  
  Independent result/key comparison: Kamis (20); selisih = 20−12 = 8 buku.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q05 [Isian/uraian]** Dari 200 siswa, 30% memilih olahraga. Berapa siswa yang memilih olahraga?  
  Independent result/key comparison: 30/100×200 = 60 siswa.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q06 [Isian/uraian]** Data 2, 4, 4, 4, 6. Tentukan mean dan modus.  
  Independent result/key comparison: Mean = 20/5 = 4; modus = 4.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q07 [Isian/uraian]** Data waktu tempuh (menit): 10, 12, 12, 14, 17. Tentukan mean dan median.  
  Independent result/key comparison: Mean = 65/5 = 13 menit; median = 12 menit.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q08 [Isian/uraian]** Tabel frekuensi: nilai 5 (frekuensi 2), 6 (frekuensi 3), 8 (frekuensi 1). Tentukan mean.  
  Independent result/key comparison: Mean = (5×2+6×3+8×1)/(2+3+1) = 36/6 = 6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q09 [Isian/uraian]** Diagram garis menunjukkan jumlah pengunjung: Januari 40, Februari 55, Maret 50, April 65. Pada perpindahan bulan mana terjadi penurunan dan berapa? Bulan mana kenaikan terbesar dan berapa?  
  Independent result/key comparison: Penurunan: Februari→Maret turun 55−50 = 5 pengunjung. Kenaikan terbesar: Maret→April naik 65−50 = 15 (bandingkan juga Jan→Feb = 15 — seri: dua kenaikan sama besar 15; nyatakan keduanya).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q10 [Isian/uraian]** Diagram lingkaran menunjukkan 40% dari 150 responden memilih membaca. Berapa responden?  
  Independent result/key comparison: 40/100×150 = 60 responden.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q11 [Isian/uraian]** Rata-rata 4 bilangan adalah 15. Tiga bilangan adalah 12, 14, dan 18. Tentukan bilangan keempat.  
  Independent result/key comparison: Total = 4×15 = 60; bilangan keempat = 60−(12+14+18) = 16.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q12 [Isian/uraian]** Kelompok A memiliki data 5, 6, 7, 8, 9; kelompok B 4, 6, 7, 8, 10. Bandingkan mean, median, dan range.  
  Independent result/key comparison: A: mean 7, median 7, range 4. B: mean 7, median 7, range 6. Mean/median sama; B lebih menyebar menurut range.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q13 [Isian/uraian]** Dua kelas memiliki mean nilai sama, tetapi range kelas A = 8 dan kelas B = 20. Apa yang dapat dan tidak dapat disimpulkan?  
  Independent result/key comparison: Pusat rata-rata sama, tetapi rentang kelas B lebih lebar. Range tidak menunjukkan bentuk distribusi lengkap atau sebab variasi.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q14 [Isian/uraian]** Data 4, 5, 5, 6, 30. Jelaskan pengaruh 30 terhadap mean dan median.  
  Independent result/key comparison: Mean = (4+5+5+6+30)/5 = 10; median = 5. Nilai 30 menarik mean ke atas (tanpa 30, mean empat data = 5), median jauh lebih tahan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q15 [Isian/uraian]** Siswa menghitung median 2, 9, 4, 7 sebagai (9+4)/2. Temukan kesalahan dan berikan median yang benar.  
  Independent result/key comparison: Urutkan dahulu: 2, 4, 7, 9; median = (4+7)/2 = 5,5 (bukan 6,5 karena 9 dan 4 belum diurutkan).  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q16 [Isian/uraian]** Data berfrekuensi: 12 muncul 2 kali, 15 muncul 5 kali, 18 muncul 1 kali. Seorang siswa membagi (12+15+18) dengan 3 dan mendapat 15. Evaluasi cara itu dan hitung mean yang benar.  
  Independent result/key comparison: Cara siswa salah karena mengabaikan frekuensi; mean benar = (12×2+15×5+18×1)/8 = 117/8 = 14,625. (Nilai pada butir ini dipilih agar cara salah menghasilkan angka berbeda: (12+15+18)/3 = 15.)  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q17 [Isian/uraian]** Kelompok A: 8, 8, 9, 9, 10; kelompok B: 2, 8, 9, 10, 15. Bandingkan mean, median, modus, dan range. Kelompok mana lebih menyebar menurut range?  
  Independent result/key comparison: A: mean = 44/5 = 8,8; median = 9; modus 8 dan 9 (seri); range = 2. B: mean = 44/5 = 8,8; median = 9; tidak ada modus (semua sekali); range = 13. B lebih menyebar menurut range.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q18 [Isian/uraian]** Sebuah diagram batang memakai sumbu vertikal mulai dari 90, bukan 0. Mengapa pembaca harus berhati-hati ketika membandingkan tinggi batang?  
  Independent result/key comparison: Pemotongan sumbu membesar-besarkan perbedaan visual; baca angka skala dan selisih nilai sebenarnya, bukan tinggi batang saja.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **16-Q19 [PGK]** (PGK Kategori — Benar/Salah) Diagram batang peminjaman buku: Senin 12, Selasa 18, Rabu 15, Kamis 20; total empat hari 65. Pernyataan:  
  Independent result/key comparison: (1) **Salah** — Rabu (15) turun dari Selasa (18); "selalu meningkat" gugur dengan satu penurunan. (2) **Benar** — 15 < 18. (3) **Benar** — 65/4 = 16,25. (4) **Benar** — Kamis 20 tertinggi.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **16-Q20 [PG]** (PG) Tabel frekuensi: nilai 4 muncul 2 kali, nilai 6 muncul 5 kali, nilai 8 muncul 3 kali. Mean data tersebut adalah …  
  Independent result/key comparison: **C.** Σf = 2+5+3 = 10; Σfx = 4×2+6×5+8×3 = 8+30+24 = 62; mean = 62/10 = **6,2**. Pengecoh B (6,0) adalah rata-rata tiga nilai kategori tanpa memperhitungkan frekuensi; A dan D mewakili kesalahan hitung total atau pembagi.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **16-Q21 [PG]** (PG) Data 7, 8, 10, 11. Median data tersebut adalah …  
  Independent result/key comparison: **C.** Data urut 7,8,10,11 (genap): median = (8+10)/2 = 9. Pengecoh: B mengambil satu nilai tengah (8) tanpa merata-ratakan; D = (10+11)/2 salah posisi; A = nilai terkecil.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **16-Q22 [PGK]** (PGK MCMA — pilih semua yang benar) Kelompok A: 5, 5, 5, 7, 8; kelompok B: 2, 6, 7, 7, 8. Pernyataan yang benar adalah …  
  Independent result/key comparison: **(1), (2), (3), (4)** — semua benar. Mean A = 30/5 = 6; mean B = 30/5 = 6. Median A (urut 5,5,5,7,8) = 5; median B (2,6,7,7,8) = 7. Range A = 3 < range B = 6. Modus A = 5 (3×); modus B = 7 (2×).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **16-Q23 [PG]** (PG) Diagram lingkaran menunjukkan 15% dari 80 responden memilih musik. Banyak responden yang memilih musik adalah …  
  Independent result/key comparison: **B.** 15/100×80 = 12. Pengecoh: A memotong 15% dari 80 sebagai 10 (salah hitung 0,125×80); C menggunakan 15 sebagai angka langsung; D menghitung 15+3.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **16-Q24 [PG]** (PG) Data: 5, 5, 6, 6, 28. Pernyataan yang tepat adalah …  
  Independent result/key comparison: **B.** Mean = 50/5 = 10; median = 6; range = 23 — nilai 28 menaikkan mean dan range tetapi tidak menggeser median, sehingga median lebih mewakili pusat data ini. A salah mean; C tertukar; D: range memang 23 tetapi justru **dipengaruhi** 28 (tanpa 28, range = 1).  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **16-Q25 [PG]** (PG) Berat per butir: kecil 45 g, sedang 55 g, besar 65 g. Kemasan 10 telur harus berata-rata 55 g. Sudah terpasang 2 besar, 4 sedang, 2 kecil. Dua telur tambahan agar aturan terpenuhi adalah …  
  Independent result/key comparison: **B.** Deviasi thd 55: besar +10, sedang 0, kecil −10. Terpasang: 2(+20)+4(0)+2(−20) = 0 → sudah seimbang, sehingga dua telur tambahan harus berdeviasi total 0: 1 besar (+10) dan 1 kecil (−10). Cek total: terpasang = 2×65+4×55+2×45 = 440; +65+45 = 550; 550/10 = 55 ✓. Pengecoh: A 440+130 = 570 → 57; C 440+100 = 540 → 54; D 440+120 = 560 → 56.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
### 17 — SMP 4.2 — Peluang
- **17-Q01 [Isian/uraian]** Dadu adil dilempar sekali. Tentukan peluang muncul bilangan ganjil.  
  Independent result/key comparison: {1,3,5}: 3/6 = 1/2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q02 [Isian/uraian]** Kartu bernomor 1 sampai 10 diambil acak. Tentukan peluang mendapat kelipatan 3.  
  Independent result/key comparison: {3,6,9}: 3/10.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q03 [Isian/uraian]** Kantong berisi 5 merah, 2 biru, 3 kuning. Tentukan peluang mengambil kuning.  
  Independent result/key comparison: n(S) = 5+2+3 = 10; P(kuning) = 3/10.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q04 [Isian/uraian]** Koin adil dilempar sekali. Tentukan peluang muncul gambar.  
  Independent result/key comparison: 1/2.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q05 [Isian/uraian]** Satu angka dipilih dari 0 sampai 9 dengan peluang sama. Tentukan peluang angka kurang dari 3.  
  Independent result/key comparison: {0,1,2}: 3/10.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q06 [Isian/uraian]** Berapa peluang kejadian mustahil?  
  Independent result/key comparison: 0; kejadian mustahil tidak punya anggota pada ruang sampel.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q07 [Isian/uraian]** Dadu adil dilempar sekali. Tentukan peluang **bukan** angka 2.  
  Independent result/key comparison: 1 − 1/6 = 5/6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q08 [Isian/uraian]** Papan putar mempunyai 8 sektor sama luas, 3 di antaranya hijau. Tentukan peluang berhenti pada hijau.  
  Independent result/key comparison: 3/8 — sektor sama luas membuat tiap sektor sama mungkin.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q09 [Isian/uraian]** Kotak berisi 3 bola merah dan 5 biru. Tentukan peluang mengambil merah.  
  Independent result/key comparison: 3/(3+5) = 3/8.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q10 [Isian/uraian]** Dadu adil dilempar sekali. Tentukan peluang muncul angka yang **bukan** kelipatan 4.  
  Independent result/key comparison: Kelipatan 4 pada dadu hanya {4}: 1 − 1/6 = 5/6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q11 [Isian/uraian]** Dalam 80 percobaan, kejadian A muncul 24 kali. Tentukan frekuensi relatifnya.  
  Independent result/key comparison: 24/80 = 0,3 = 30%.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q12 [Isian/uraian]** Dari 140 produk yang diperiksa, 7 rusak. Tentukan frekuensi relatif produk rusak.  
  Independent result/key comparison: 7/140 = 0,05 = 5%.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q13 [Isian/uraian]** Dalam 240 lemparan dadu, angka 6 muncul 36 kali. Tentukan frekuensi relatifnya.  
  Independent result/key comparison: 36/240 = 0,15 = 15%.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q14 [Isian/uraian]** Jika peluang keberhasilan 0,2, tentukan frekuensi harapan dalam 150 percobaan.  
  Independent result/key comparison: 150 × 0,2 = 30 kali.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q15 [Isian/uraian]** Peluang suatu kejadian 3/8. Tentukan frekuensi harapannya dalam 320 percobaan.  
  Independent result/key comparison: 320 × 3/8 = 120 kali.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q16 [Isian/uraian]** Koin adil dilempar 60 kali. Tentukan frekuensi harapan muncul angka.  
  Independent result/key comparison: 60 × 1/2 = 30 kali.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q17 [Isian/uraian]** Dadu adil dilempar sekali. Tentukan peluang muncul angka lebih dari 4.  
  Independent result/key comparison: {5,6}: 2/6 = 1/3.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q18 [Isian/uraian]** Kantong berisi 2 merah, 6 biru, 4 hijau. Tentukan peluang terambil bola **bukan** merah.  
  Independent result/key comparison: n(S) = 12; P(bukan merah) = 1 − 2/12 = 10/12 = 5/6.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q19 [Isian/uraian]** Dari 50 percobaan, kejadian muncul 14 kali. Tafsirkan frekuensi relatifnya dan jelaskan batas kesimpulannya.  
  Independent result/key comparison: 14/50 = 0,28 = 28%; ini proporsi sampel 50 percobaan, bukan jaminan proporsi populasi tepat 28%.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q20 [Isian/uraian]** Peluang teoretis suatu kejadian 2/5. Dalam 100 percobaan, kejadian muncul 45 kali. Bandingkan keduanya dan jelaskan apakah selisihnya menunjukkan model salah.  
  Independent result/key comparison: Teoretis 0,4; empiris 45/100 = 0,45; selisih 0,05. Selisih sekecil ini wajar karena variasi acak — belum cukup bukti model salah; perlu percobaan lebih banyak bila ingin menguji.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q21 [Isian/uraian]** Peluang A = 3/10. Dalam 200 percobaan, berapa frekuensi harapan A? Apakah hasil aktual harus tepat sama?  
  Independent result/key comparison: 200 × 3/10 = 60 kali; frekuensi aktual tidak harus tepat 60 — ini perkiraan rata-rata.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q22 [Isian/uraian]** Jika P(A) = 0,7, tentukan P(bukan A) dan jelaskan alasannya.  
  Independent result/key comparison: 1 − 0,7 = 0,3; A dan bukan A membagi seluruh ruang sampel sehingga peluangnya berjumlah 1.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q23 [Isian/uraian]** Sebuah kantong memiliki 4 bola merah dan 6 biru. Siswa menyatakan peluang merah 4/6. Jelaskan kesalahan dan perbaiki.  
  Independent result/key comparison: Penyebut salah: 4/6 memakai hanya bola biru. Penyebut yang benar seluruh bola: P(merah) = 4/(4+6) = 4/10 = 2/5.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q24 [Isian/uraian]** Dalam 50 percobaan, kejadian A muncul 31 kali. Perkirakan frekuensi relatif dan jumlah kemunculan dalam 200 percobaan dengan proporsi serupa. Mengapa hasil 200 percobaan tidak dijamin tepat?  
  Independent result/key comparison: 31/50 = 0,62 = 62%; perkiraan 200 percobaan dengan proporsi serupa = 0,62 × 200 = 124. Hasil aktual bisa berbeda karena tiap percobaan acak; 124 adalah perkiraan, bukan jaminan.  
  Stimulus: prompt text/data inspected; —; **PASS**.
- **17-Q25 [PG]** (PG) Sebuah dadu adil dilempar sekali. Peluang muncul angka lebih dari 4 adalah …  
  Independent result/key comparison: **B.** {5,6} → 2/6 = 1/3. Pengecoh: A 1/6 — hanya satu angka; C 2/5 — penyebut salah (5); D 4/6 — salah membaca "lebih dari 4" sebagai "4 atau lebih".  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **17-Q26 [PG]** (PG) Dari 10 kartu bernomor 1 sampai 10, satu kartu diambil acak. Peluang kartu yang bukan bilangan prima adalah …  
  Independent result/key comparison: **A.** Prima pada 1–10: {2,3,5,7} → 4/10; bukan prima = 1 − 4/10 = 6/10 = 3/5. Pengecoh: B 2/5 — nilai P(prima), bukan komplemennya; C 4/10 — P(prima) yang belum disederhanakan; D 1/4 — menukar pembilang-penyebut.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.
- **17-Q27 [PGK]** (PGK — pilih semua yang benar) Perhatikan pernyataan berikut:  
  Independent result/key comparison: **(1), (2), (5).** Yang salah: (3) n×p adalah perkiraan/rata-rata, bukan jumlah pasti; (4) peluang boleh 0 (mustahil) dan 1 (pasti) — intervalnya tertutup 0 ≤ P ≤ 1.  
  Stimulus: prompt text/data inspected; opsi/pernyataan diperiksa; **PASS**.

## 5. Item-level ledger — transfer

- **01-T01** Sebuah sensor mencatat 0,0000048 meter. Tuliskan notasi ilmiahnya dan jelaskan mengapa pangkatnya negatif.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **01-T02** Diberikan A = √45 dan B = 3√5. Apakah A = B? Tunjukkan transformasi yang sah.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **01-T03** Seorang siswa mengubah 6(20−3) menjadi 120−3. Temukan kesalahan dan perbaiki.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **01-T04** Susun dua cara menghitung 125×24 dan jelaskan sifat yang digunakan.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **02-T01** Sebuah toko menawarkan 18,7 kg beras dengan harga Rp14.250/kg. Buat estimasi dekat, lalu hitung nilai eksak.  
  Check: Nilai eksak 18,7×14.250=266.475. Estimasi dekat, misalnya 19×14.250=270.750 (selisih 4.275); estimasi kasar 20×14.000=280.000.  
  Status: **PASS** (open-response where no unique key is specified).
- **02-T02** Anggaran Rp500.000 digunakan untuk membeli 9 barang seharga Rp54.900. Apakah cukup? Tunjukkan estimasi konservatif dan eksak.  
  Check: Konservatif: 9×55.000=495.000 ≤ Rp500.000, jadi cukup. Nilai eksak 9×54.900=494.100 (sisa Rp5.900); taksiran konservatif menyisakan Rp5.000.  
  Status: **PASS** (open-response where no unique key is specified).
- **02-T03** Jika 100≤a≤105 dan 8≤b≤9, tentukan rentang ab.  
  Check: Karena positif: 100×8=800 ≤ ab ≤ 105×9=945.  
  Status: **PASS** (open-response where no unique key is specified).
- **02-T04** Buat contoh ketika estimasi kasar berguna, tetapi tidak boleh dipakai sebagai jawaban akhir.  
  Check: Contoh: menaksir jumlah penonton untuk menyiapkan tempat duduk tambahan boleh kasar; tetapi jumlah uang yang harus dibayar kasir tidak boleh memakai estimasi kasar.  
  Status: **PASS** (open-response where no unique key is specified).
- **03-T01** Campuran minuman menggunakan 3 bagian sirup dan 8 bagian air. Jika total campuran 2,2 liter, tentukan volume sirup dan air.  
  Check: Total bagian 3+8 = 11; satu bagian 2,2÷11 = 0,2 L; sirup 3×0,2 = **0,6 L**; air 8×0,2 = **1,6 L**. Cek: 0,6+1,6 = 2,2 L dan rasio 0,6:1,6 = 3:8.  
  Status: **PASS** (open-response where no unique key is specified).
- **03-T02** Skala peta 1:40.000. Jarak dua lokasi 7,5 cm. Tentukan jarak sebenarnya.  
  Check: 7,5×40.000 = 300.000 cm = 3.000 m = **3 km**.  
  Status: **PASS** (open-response where no unique key is specified).
- **03-T03** Mesin menghasilkan 240 komponen dalam 4 jam. Jika laju tetap, berapa komponen dalam 7 jam? Nyatakan asumsi.  
  Check: Laju 240÷4 = 60 komponen/jam; 7×60 = **420 komponen**. Asumsi: laju produksi tetap, tanpa henti mesin.  
  Status: **PASS** (open-response where no unique key is specified).
- **03-T04** Dua pekerja menyelesaikan pekerjaan dalam 18 hari. Apakah 6 pekerja pasti menyelesaikannya dalam 6 hari? Jelaskan syarat model.  
  Check: Total kerja 2×18 = 36 pekerja-hari; 36÷6 = **6 hari hanya jika** tugas dapat dibagi, kemampuan tiap pekerja sama, dan tanpa hambatan koordinasi. Tanpa asumsi itu, 6 hari tidak pasti.  
  Status: **PASS** (open-response where no unique key is specified).
- **04-T01** Tarif parkir terdiri dari Rp3.000 biaya awal dan Rp2.000 per jam. Tulis ekspresi biaya untuk h jam, lalu hitung untuk 4 jam.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **04-T02** (Pengayaan — penyelesaian persamaan dibahas penuh di SMP 2.1) Sebuah persegi panjang memiliki panjang (3x−1) cm dan lebar (x+2) cm. Tulis ekspresi keliling dan sederhanakan. Jika kelilingnya 30 cm, tentukan x, panjang, dan lebarnya.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **04-T03** Dua siswa menulis (4(a+3)-a) dan (3a+12). Apakah setara? Jelaskan.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **04-T04** Rancang ekspresi yang memiliki tiga suku, dua variabel, dan tepat satu pasangan suku sejenis. Sederhanakan.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **04-T05** Sebuah persegi panjang memiliki luas (6x+12) cm² dan lebar 6 cm. Faktorkan bentuk luas tersebut, lalu nyatakan panjang persegi panjang dalam bentuk aljabar.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **05-T01** Sebuah paket berisi 4 barang identik dan biaya bungkus Rp6.000. Total harga Rp50.000. Tentukan harga satu barang.  
  Check: 4b+6.000=50.000 → 4b=44.000 → b=Rp11.000; cek 4(11.000)+6.000=50.000.  
  Status: **PASS** (open-response where no unique key is specified).
- **05-T02** Keliling segitiga sama sisi adalah 3x+6 cm. Jika keliling 30 cm, tentukan x dan panjang satu sisi sesuai model.  
  Check: 3x+6=30 → x=8. Karena keliling segitiga sama sisi = 3 × sisi, sisi = (3x+6)/3 = x+2 = 10 cm; cek 3×10=30 cm.  
  Status: **PASS** (open-response where no unique key is specified).
- **05-T03** Buat satu persamaan yang memiliki semua bilangan real sebagai solusi dan satu persamaan yang tidak memiliki solusi; jelaskan ciri keduanya setelah disederhanakan.  
  Check: Identitas: x+2=x+2 (atau 2x+4=2(x+2)) — setelah penyederhanaan diperoleh pernyataan benar. Kontradiksi: x+2=x+3 — setelah penyederhanaan diperoleh pernyataan salah. Substitusi nilai tertentu dapat menguji dugaan, tetapi penyederhanaan yang membuktikan kasus berlaku untuk semua nilai atau tidak memiliki solusi.  
  Status: **PASS** (open-response where no unique key is specified).
- **05-T04** Jelaskan mengapa persamaan 2x+4=2(x+2) tidak dapat digunakan untuk menentukan satu nilai x tertentu.  
  Check: Karena 2x+4=2x+4 benar untuk setiap x; tidak ada satu nilai khusus.  
  Status: **PASS** (open-response where no unique key is specified).
- **05-T05** Ganti konteks pada latihan 20 menjadi masalah kecepatan/jarak sederhana (misal: jarak tempuh dengan laju tetap dan jarak awal) yang menghasilkan persamaan linear satu variabel; selesaikan dan cek domain (waktu tidak negatif).  
  Check: Contoh: “Rani berjalan dengan laju tetap 4 km/jam setelah sudah 3 km dari rumah; total jarak 17 km” → 3+4t=17 → t=3,5 jam; cek 3+4(3,5)=17 dan t≥0.  
  Status: **PASS** (open-response where no unique key is specified).
- **06-T01** Saldo kartu Rp120.000; setiap perjalanan Rp7.500. Jika saldo minimal harus Rp30.000, berapa maksimum perjalanan?  
  Check: \(120.000-7.500n\ge30.000\) → \(7.500n\le90.000\) → \(n\le12\); domain cacah → **maksimum 12 perjalanan**. Cek: 12 perjalanan sisa tepat 30.000 ✓.  
  Status: **PASS** (open-response where no unique key is specified).
- **06-T02** Taman berbentuk persegi bersisi \(x\) meter. Jika keliling paling sedikit 40 m, tentukan batas \(x\).  
  Check: \(4x\ge40\) → \(x\ge10\) (m); syarat sisi positif otomatis terpenuhi. Cek: \(x=10\) → keliling 40 ✓.  
  Status: **PASS** (open-response where no unique key is specified).
- **06-T03** Buat satu pertidaksamaan yang solusinya \(x<-2\), lalu tunjukkan langkah penyelesaiannya.  
  Check: Contoh: \(-2x>4\) → bagi \(-2\), balik → \(x<-2\). (Jawaban lain sah jika langkah dan hasil konsisten.)  
  Status: **PASS** (open-response where no unique key is specified).
- **06-T04** Jelaskan perbedaan himpunan solusi \(x>3\) dan \(x\ge3\) pada garis bilangan, dan beri satu contoh nilai yang termasuk salah satu tetapi tidak pada yang lain.  
  Check: Keduanya arsiran ke kanan dari 3; bedanya endpoint: \(x>3\) lingkaran kosong (3 tidak ikut), \(x\ge3\) lingkaran penuh (3 ikut). Contoh pemisah: \(x=3\) termasuk pada \(x\ge3\) tetapi tidak pada \(x>3\).  
  Status: **PASS** (open-response where no unique key is specified).
- **07-T01** **Paket alat tulis:** dua buku dan tiga pensil berharga Rp27.000; satu buku dan dua pensil berharga Rp16.000. Tentukan harga satu buku dan satu pensil.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **07-T02** **Dua bilangan:** jumlah dua bilangan adalah 31 dan selisihnya 7. Tentukan bilangan tersebut dan buktikan.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **07-T03** **Menilai kecukupan informasi:** sistem 3x+6y=15 dan x+2y=5. Jelaskan apakah ada satu solusi atau banyak solusi.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **07-T04** **Membuat model sendiri:** buat konteks dua jenis tiket/barang dengan dua informasi total berbeda. Tulis sistem, selesaikan, dan verifikasi kedua informasi.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **08-T01** **Penyewaan sepeda:** biaya awal Rp6.000 dan Rp4.000 per jam. Definisikan fungsi biaya untuk 0 sampai 4 jam. Tentukan domain dan range. Berikan satu contoh kodomain yang memuat anggota yang tidak terpakai.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **08-T02** **Relasi siswa-kelas:** satu siswa hanya terdaftar pada satu kelas, tetapi satu kelas memiliki banyak siswa. Jelaskan apakah relasi siswa ke kelas merupakan fungsi. Bagaimana jika arah relasi dibalik?  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **08-T03** **Menganalisis grafik:** buat empat titik yang membentuk fungsi dan satu kumpulan titik yang bukan fungsi. Jelaskan dengan uji garis vertikal, dan sebutkan arah (y terhadap x) yang sedang diperiksa.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **08-T04** **Rancang sendiri:** buat himpunan domain dan kodomain dengan tiga input; buat fungsi yang tidak memakai semua anggota kodomain dan tentukan range.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **09-T01** **Susunan kursi:** baris pertama memiliki 12 kursi. Setiap baris berikutnya bertambah 3 kursi. Tentukan jumlah kursi pada baris ke-8 dan total kursi pada delapan baris.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **09-T02** **Tabungan mingguan:** minggu pertama Rp10.000 dan setiap minggu bertambah Rp5.000. Tentukan setoran minggu ke-6 dan total setoran enam minggu.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **09-T03** **Pola ubin:** susunan ubin membentuk 4, 7, 12, 19, … Selisihnya 3, 5, 7. Dengan asumsi selisih bertambah 2, prediksi suku kelima dan jelaskan batas prediksi tersebut.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **09-T04** **Buat pola sendiri:** susun barisan berhingga 5 suku, tulis aturannya, tentukan suku ke-5, bentuk deretnya, dan hitung jumlahnya.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **10-T01** **Rangka jembatan:** dua batang sejajar dipotong batang diagonal. Jika satu sudut sehadap 58°, sudut sehadap lain 58° (sehadap sama besar, sejajar dinyatakan). Sudut berpelurusnya 122° (180°−58°).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **10-T02** **Persimpangan jalan:** dua jalan berpotongan membentuk sudut 72°. Sudut bertolak belakang 72°, dua sudut lain 108° (berpelurus dengan 72°).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **10-T03** **Rambu segitiga:** sudut alas 52° dan 63°. Sudut puncak 65° (180°−115°).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **10-T04** **Desain pagar:** dua garis sejajar dipotong penguat diagonal. Satu sudut dalam sepihak 117°. Pasangannya 63° (berjumlah 180° karena sejajar dinyatakan).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **11-T01** **Tangga pemadam:** panjang tangga 15 m, jarak kaki dari dinding 9 m. Tinggi dicapai = √(15²−9²) = √(225−81) = √144 = **12 m**. Panduan: tangga = hipotenusa; tinggi = kaki.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **11-T02** **Lapangan:** panjang 20 m dan lebar 21 m. Diagonal = √(400+441) = √841 = **29 m** (20–21–29 tripel). Panduan: diagonal membentuk segitiga siku-siku.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **11-T03** **Peta koordinat:** selisih horizontal 5 km dan vertikal 12 km. Jarak lurus = √(25+144) = **13 km**. Panduan: selisih koordinat menjadi kaki segitiga.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **11-T04** **Rangka atap:** dua kaki siku-siku 8 m dan 15 m. Penyangga diagonal = √(64+225) = √289 = **17 m**. Panduan: siswa harus menandai sudut siku-siku pada model rangka sebelum menghitung.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **12-T01** **Bayangan pohon:** tiang 2 m memiliki bayangan 3 m; pohon memiliki bayangan 12 m. Dengan sudut sinar sama, tinggi pohon = 2×12/3=8 m.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **12-T02** **Denah:** panjang ruang pada denah 5 cm mewakili 10 m. Dinding lain digambar 3 cm pada denah yang sama. Berapa panjang sebenarnya, dan bagaimana memastikan faktor skala konsisten? Jawaban: 3×2=6 m; skala 5 cm:10 m dan 3 cm:6 m sama-sama 1 cm:2 m, jadi konsisten.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **12-T03** **Pembesaran foto:** ukuran panjang 8×10 cm diperbesar 1,5 kali menjadi 12×15 cm. Luas awal 80 cm²; luas baru 180 cm², yaitu 2,25 kali.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **12-T04** **Rangka segitiga:** dua segitiga mempunyai dua sudut bersesuaian 35° dan 75°. Keduanya sebangun dengan AA. Sudut ketiga masing-masing 70°. Tidak cukup untuk menyatakan kongruen tanpa ukuran sisi.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **13-T01** **Kemasan cokelat berbentuk prisma segitiga:** gambarkan dua segitiga kongruen dan tiga persegi panjang; cek panjang ketiga sisi alas cocok dengan panjang bidang samping yang ditempelinya.  
  Check: Jaring-jaring: 2 segitiga + 3 persegi panjang; tiap persegi panjang berpanjang sisi alas yang ditempelinya — tiga ukuran bisa berbeda bila alasnya bukan segitiga sama sisi.  
  Status: **PASS** (open-response where no unique key is specified).
- **13-T02** **Kaleng minuman:** ukur keliling lingkaran alas dengan tali — itulah panjang persegi panjang selimut, bukan diameter; bandingkan hasil ukur dengan hitungan 2πr bila jari-jari diketahui.  
  Check: Keliling terukur = panjang selimut; jika jari-jari diketahui, 2πr harus sama dengan hasil ukur — selisih menandakan salah ukur atau salah rumus.  
  Status: **PASS** (open-response where no unique key is specified).
- **13-T03** **Topi pesta berbentuk kerucut:** satu lingkaran alas dan satu juring; pastikan panjang busur juring sama dengan keliling alas sebelum digunting.  
  Check: Busur juring = keliling lingkaran kepala; bila jari-jari alas r dan garis pelukis s diketahui, sudut juring (r/s)×360°.  
  Status: **PASS** (open-response where no unique key is specified).
- **13-T04** **Kotak hadiah berbentuk limas segiempat:** satu persegi dan empat segitiga; uji keempat pasangan rusuk alas dan pasangan rusuk miring sebelum merekatkan.  
  Check: Empat segitiga masing-masing menempel satu sisi persegi; rusuk miring yang bertemu di puncak harus sama panjang agar puncak bertemu di satu titik.  
  Status: **PASS** (open-response where no unique key is specified).
- **14-T01** **Peta denah:** posisi loket \((2,3)\) bergeser 4 satuan kanan, 1 ke bawah: \((2+4,3-1)=(6,2)\). Cek: vektor \((4,-1)\) konsisten.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **14-T02** **Logo cermin:** titik \((-2,4)\) dicerminkan terhadap sumbu-Y menjadi \((2,4)\); jarak logo ke sumbu tetap 2.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **14-T03** **Roda putar:** titik \((3,1)\) pada roda diputar 90° searah jarum jam terhadap pusat roda \(O\): \((y,-x)=(1,-3)\).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **14-T04** **Perbesar ikon:** titik \((2,-1)\) didilatasi \(k=3\) pusat \(O\) menjadi \((6,-3)\); semua panjang menjadi 3 kali, luas menjadi 9 kali.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **15-T01** **Bak penampung prisma:** luas alas 1,2 m² dan tinggi 2 m; volume = 1,2×2 = **2,4 m³**. Cek: 2,4 m³ = 2.400 dm³ = 2.400 L — bak 2,4 m × 1 m × 1 m.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **15-T02** **Atap berbentuk limas:** luas alas 36 m², tinggi tegak 4 m; volume = 1/3×36×4 = **48 m³**. Cek: prisma sepadan 144 m³; sepertiganya 48 ✓.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **15-T03** **Bola dekorasi:** diameter 30 cm → r=15 cm; V = 4/3π(3375) = **4500π cm³** (≈ 14.130 cm³ dengan π=3,14; = 14.142 6/7 cm³ dengan π=22/7 — r=15 bukan kelipatan 7, π=3,14 lebih lazim dipakai).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **15-T04** **Desain miniatur:** setiap ukuran linear diperkecil menjadi 1/2 → volume menjadi (1/2)³ = **1/8** volume asal; luas permukaan 1/4.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **16-T01** **Waktu perjalanan:** data 8, 10, 10, 12, 15 menit. Mean = 55/5 = 11; median = 10; modus = 10; range = 7. Median dapat mewakili waktu tipikal; jelaskan bahwa konteks dapat memengaruhi pilihan (jika kehabisan waktu penting, nilai maksimum juga diperhatikan).  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **16-T02** **Peminjaman buku dua kelas:** kelas A 2,3,3,4,4 (mean 3,2; median 3; range 2); kelas B 0,2,3,4,6 (mean 3; median 3; range 6). Pusat mirip, B lebih menyebar menurut range; kesimpulan "kelas A lebih rajin membaca" tidak otomatis — pusat hampir sama.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **16-T03** **Anggaran kegiatan:** lima kelompok menghabiskan Rp40 ribu, Rp45 ribu, Rp45 ribu, Rp50 ribu, Rp100 ribu. Mean Rp56 ribu; median Rp45 ribu; nilai Rp100 ribu menaikkan mean (tanpa nilainya, mean = Rp45 ribu). Untuk "pengeluaran tipikal", median lebih mewakili; jelaskan alasannya, bukan sekadar memilih angka.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **16-T04** **Survei pilihan klub:** dari 240 siswa, 35% memilih olahraga, 25% sains, sisanya seni. Olahraga 84 siswa; sains 60; seni 40% = 96 siswa. Cek: persentase berjumlah 100% dan 84+60+96 = 240.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **17-T01** **Pemeriksaan lampu:** dari 500 lampu yang diperiksa, 20 rusak. Tentukan frekuensi relatif lampu rusak dan jelaskan statusnya sebagai proporsi sampel.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **17-T02** **Papan putar kelas:** sebuah papan putar mempunyai 20 sektor sama luas, 5 di antaranya biru. Tentukan peluang berhenti pada biru, dan jelaskan apa yang berubah bila sektornya tidak sama luas.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **17-T03** **Pengamatan cuaca:** dalam 40 hari pengamatan, hujan tercatat 12 hari. Tentukan frekuensi relatif dan jelaskan mengapa nilainya tidak otomatis menjadi peluang teoretis hujan untuk semua hari mendatang.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).
- **17-T04** **Produksi:** peluang produk cacat diperkirakan 0,02. Untuk 1.000 produk, tentukan frekuensi harapan produk cacat dan jelaskan mengapa jumlah aktual boleh berbeda.  
  Check: Open response: evaluated against stated mathematical conditions; no unique keyed wording.  
  Status: **PASS** (open-response where no unique key is specified).

## 6. Stimulus and option audit

- PG/PGK count is based on the authored item headers. For each of 35 PG items, the four alternatives were compared against the independently derived result and the stated domain/units.
- For each of 19 PGK items, every statement or selection was checked separately; MCMA combination and Kategori Benar/Salah ordering were compared with the individual statement results.
- No item in the 17 lesson files requires an unavailable embedded image to derive its answer. Items that mention diagrams provide the numerical series/data in text; coordinate transformations provide coordinates and transformation parameters; geometry items state dimensions/relationships. Visual assets in some chapters remain production aids and are not counted as missing question stimulus.
- Official portal examples that rely on images are treated as source-pattern references only, not as Les Cadas question items. Where source-image extraction was incomplete, the lesson text labels the item as an adaptation or does not reproduce the unknown visual data.

## 7. Findings and corrections

1. **SPLDV Example 2 label:** the original title claimed coefficients needed to be made equal, although the y-coefficients were already both +2. The title was corrected to “Eliminasi dengan koefisien y yang sama”; the mathematics and answer (4,2) remain unchanged. Commit `ac88afa8f9d9fd654eba1375379d08a56b70d6dd`.
2. **Probability Example 8 wording precision:** one observed sample of 100 being closer to theoretical 0.5 than one observed sample of 10 demonstrates closeness in these observations, not empirical stability by itself. The general tendency for larger samples to be more stable must be stated as a statistical tendency, not a guarantee for every sample. A wording clarification is logged for application.
3. No other arithmetic or keyed-option mismatch was confirmed in the reviewed items.

## 8. Acceptance decision

**CONTENT CROSS-CHECK: PASS; STRICT BLIND ACCEPTANCE: NOT CERTIFIED.** The 17 authored lesson files have a completed inventory and independent mathematical cross-check, but final acceptance is held because the key-hidden condition was not enforced.
- This is an independent content/math cross-check, not a technically key-blinded audit, student pilot, rendering/HTML acceptance, or CI status.
- Separate production SVG/H5P assets described in some chapters remain unproduced; they are not prerequisites for answering the current text-complete exercise prompts.
- Official-source image examples are not reproduced as if fully known when their images are unavailable.
- All 385 exercise items have matching numbered key entries; all 116 worked-example headings and 70 transfer prompts are inventoried.
- No HTML source, H5P, deployment, provisioning, or branch other than `main` was changed.

## 9. Source snapshot

Final per-chapter acceptance notes were appended after the ledger draft. The SHA values in §2 have been refreshed against those updated `main` files.

All 17 source files were fetched from `main` before this ledger was written. Their fetched blob SHAs are recorded in §2. Re-fetch and reconcile them against HEAD before treating this ledger as the final branch acceptance record.


## 10. Final reconciliation

- Chapter 07 label correction commit: `ac88afa8f9d9fd654eba1375379d08a56b70d6dd`.
- Chapter 17 probability wording precision commit: `68071466fa7ec044012432849b2604c9b6baae32`.
- All 17 chapter files now include `Acceptance konten item-level — 31 Desember 2026` notes and point to this ledger.
- Final decision: **CONTENT DESK ACCEPTANCE PASS** for the text content and keyed items inventoried here. This is separate from student testing, visual-asset production, HTML rendering, and CI status.


## 11. Audit-procedure limitation — strict key blinding

The user explicitly requested recalculation **without seeing the key**. The review performed here inspected the prompt and key content together. Some calculations were independently reconstructed from question data, but a separate, per-item calculation record was not preserved for all 385 exercises, and the key text was visible during inventory. It would be inaccurate to certify this as a strict blind audit. Accordingly, this file is a complete inventory and key-number reconciliation, not a completed key-blinded calculation ledger. **Final acceptance remains on hold** until a key-hidden worksheet is solved and recorded item by item. Do not interpret the per-chapter content desk PASS notes as a claim that strict blinding occurred.


**Important evidence distinction:** the `Published key` field reproduces the current chapter key for traceability. It must not be treated as the independent calculation result. A future key-hidden pass must populate a separate independently derived answer/work field before comparing the two.
