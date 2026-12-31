# SMP 2.2 — Pertidaksamaan Linear Satu Variabel

> **Status: LULUS AUDIT DESAIN — revisi 3.0, 31 Desember 2026.** Seluruh butir latihan merupakan simulasi Les Cadas; satu contoh adaptasi dari contoh resmi portal diberi label eksplisit. Status ini adalah hasil desk audit desain. Laporan audit eksternal menyatakan hitung ulang independen seluruh butir; pemeriksaan repositori ini melakukan verifikasi terarah, bukan klaim uji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Fokus TKA eksplisit — Elemen Aljabar, sub-elemen “Persamaan dan Pertidaksamaan Linier”** (ejaan portal): baris matriks ini memuat tiga butir — persamaan linear satu variabel; **pertidaksamaan linear satu variabel**; sistem persamaan linear dua variabel — di bawah deskripsi kompetensi “Memahami, mengaplikasikan, dan bernalar yang lebih tinggi untuk menyelesaikan permasalahan terkait cakupan sub-elemen berikut”. Matriks diperiksa ulang langsung pada portal Pusmendik, 31 Desember 2026. Unit ini memperdalam makna perbandingan, penyelesaian, representasi himpunan solusi, pemodelan konteks batas, dan penalaran; persamaan linear ada di SMP 2.1 dan SPLDV di SMP 2.3.

**Contoh resmi yang diperiksa:** portal SMP menampilkan satu contoh soal pertidaksamaan linear satu variabel — No Soal 13 (layanan antar dengan tarif tetap Rp12.000 dan Rp4.000 per km; anggaran tidak lebih dari Rp40.000), bentuk **PGK MCMA**, kunci “Pernyataan 1, Pernyataan 2, dan Pernyataan 3”. Contoh ini diadaptasi pada Contoh 7 dengan analisis pernyataan; seluruh butir lain simulasi Les Cadas. Contoh resmi No Soal 13 yang diperiksa tidak meminta himpunan solusi pada garis bilangan.

Yang tidak termasuk unit ini: pertidaksamaan dua variabel, nilai mutlak, kuadrat, dan pertidaksamaan pecahan (perkalian kedua ruas dengan bentuk memuat variabel hanya dibahas sebagai peringatan batas, §4.6).

| Lapisan | Isi yang dipakai | Fungsi |
|---|---|---|
| TKA primer | Pusmendik, Kerangka TKA Matematika SMP, matriks Aljabar + contoh No Soal 13 (diperiksa langsung 31 Desember 2026); Perka BSKAP 047/H/AN/2025 | Cakupan sub-elemen, bentuk respons, level kognitif |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Penggunaan persamaan/pertidaksamaan untuk pemecahan masalah; urutan/prasyarat; bukan batas maksimum TKA |
| Pedagogi | IES/WWC, *Teaching Strategies for Improving Algebra Knowledge* (2015, revisi 2019; diperiksa langsung 31 Desember 2026 — tiga rekomendasi: soal terselesaikan, struktur representasi aljabar, pemilihan strategi alternatif); IES/REL *Algebra Toolkit* | Worked examples, struktur tanda, analisis kesalahan, bahasa operasi presisi |
| Keputusan internal | Diagnostik adaptif, PASS, progresi koefisien, tabel domain konteks | Mengatur pembelajaran Les Cadas; bukan batas resmi TKA |

**Status verifikasi sumber:** portal Pusmendik diperiksa langsung pada sesi audit ini. PDF Perka 047 tidak dapat diambil ulang dari lingkungan audit (waktu tunggu server); verifikasi PDF pada tingkat repositori telah dilakukan dan tercatat pada dokumen induk — tidak ada klaim kutipan baru dari PDF pada sesi ini. CP Fase D dipakai sesuai pembacaan terdokumentasi.

## 2. Tujuan belajar dan kriteria penguasaan

Siswa dapat:
1. membedakan persamaan dan pertidaksamaan serta menafsirkan \(<\), \(\le\), \(>\), \(\ge\);
2. menyelesaikan pertidaksamaan linear satu variabel dengan operasi setara pada kedua ruas;
3. menjelaskan mengapa tanda berbalik hanya saat kedua ruas dikali/dibagi bilangan negatif, lewat urutan bilangan;
4. menggambarkan dan membaca himpunan solusi pada garis bilangan (endpoint dan arah);
5. memeriksa interval solusi dengan titik uji di dalam dan di luar;
6. mengenali kasus tanpa solusi dan berlaku untuk semua nilai (variabel hilang);
7. memodelkan batas konteks, menggabungkan hasil aljabar dengan domain (cacah/bulat/tak negatif), dan memeriksa endpoint konteks.

**Kriteria penguasaan per kompetensi (desain internal):** tanpa bantuan, siswa menyelesaikan benar seluruh butir fondasi dan sekurang-kurangnya 7 dari 9 butir aplikasi; menjelaskan alasan pembalikan tanda dengan contoh bilangan; benar pada kedua butir analisis kesalahan tanda; dan pada soal konteks, menyatakan domain serta memeriksa endpoint. Kesalahan membalik tanda atau endpoint diremediasi khusus meskipun skor total tinggi (keputusan dibaca per kompetensi, bukan skor agregat).

## 3. Prasyarat dan diagnostik masuk adaptif

| Prasyarat | Mengapa dibutuhkan | Butir diagnostik | Bukti siap | Miskonsepsi terdeteksi | Jalur remediasi | Butir paralel retest |
|---|---|---|---|---|---|---|
| 2.1 Persamaan linear satu variabel | Operasi setara/operasi invers pada dua ruas | Selesaikan \(2x+3=9\) | \(x=3\) | Mengubah satu ruas saja | Micro-lesson model timbangan (SMP 2.1 §4.2) | \(3x+2=11\) |
| 2.4 Bentuk aljabar (dasar) | Menyederhanakan suku sejenis | Sederhanakan \(5x-2x\) | \(3x\) | Menggabungkan suku tak sejenis | Micro-lesson suku sejenis (SMP 2.4) | \(4a-a\) |
| P3 Makna variabel dan substitusi | Menghitung nilai ekspresi untuk uji titik | Jika \(x=-2\), nilai \(3x+1\)? | \(-5\) | Tanda negatif hilang saat substitusi | Micro-lesson substitusi bertanda | Jika \(a=-3\), nilai \(2a-4\)? (\(-10\)) |
| P0 Urutan bilangan dan negatif | Pembalikan tanda berbasis urutan | Mana lebih besar: \(-2\) atau \(-5\)? | \(-2\) | Salah membaca garis bilangan | Garis bilangan P0 | Bandingkan \(-7\) dan \(-3\) (\(-3\)) |
| P4 Kesetaraan dan operasi invers | Menjaga kebenaran perbandingan saat transformasi | Kurangi 4 dari kedua ruas \(9=9\) | \(5=5\) | Operasi satu ruas | Model timbangan (SMP 2.1) | Kurangi 5 dari kedua ruas \(12=12\) (\(7=7\)) |

**Jalur adaptif (§30.32):** hasil dibaca per baris, bukan skor total. **SIAP** — langsung ke §4. **HAMPIR SIAP** — micro-lesson pada baris yang gagal, lalu retest paralel. **PERLU PEMATANGAN** — unit prasyarat terkait (2.1/2.4/P0) hanya untuk baris kritis yang belum dikuasai, lalu retest; tidak perlu mengulang prasyarat yang sudah dikuasai. Kesalahan pada P0/P4 (kritis untuk pembalikan tanda) ditindaklanjuti meskipun baris lain benar.

## 4. Memahami pertidaksamaan

### 4.1 Makna tanda dan himpunan solusi

- \(x>4\): \(x\) lebih besar dari 4 (4 tidak ikut).
- \(x\ge4\): \(x\) lebih besar atau sama dengan 4 (4 ikut).
- \(x<4\) dan \(x\le4\): kebalikannya.

Persamaan mencari nilai yang membuat dua ruas **sama**; pertidaksamaan mencari **semua nilai** yang membuat perbandingan **benar**. Solusi pertidaksamaan adalah himpunan, biasanya berupa interval — bukan satu angka. Contoh: \(x\ge2\) terpenuhi oleh 2; 2,5; 7; dan seterusnya.

### 4.2 Operasi yang mempertahankan atau membalik tanda

Untuk \(a<b\):
- menambah/mengurangi bilangan yang sama pada kedua ruas: arah **tetap** (\(a+c<b+c\));
- mengalikan/membagi kedua ruas dengan bilangan **positif**: arah **tetap**;
- mengalikan/membagi kedua ruas dengan bilangan **negatif**: arah **berbalik**.

**Aturan tepat:** tanda dibalik hanya ketika kedua ruas dikalikan/dibagi bilangan negatif — bukan setiap kali “melihat tanda negatif”. Konstanta negatif pada suku (mis. \(2x-5>1\)) tidak membalik apa pun; yang menentukan adalah operasi yang kita lakukan pada kedua ruas.

### 4.3 Mengapa pembalikan terjadi: urutan dan refleksi terhadap nol

Urutan bilangan: \(2<5\). Kalikan keduanya dengan \(-1\): \(-2\) dan \(-5\). Pada garis bilangan, \(-2\) terletak **di kanan** \(-5\), jadi \(-2>-5\) — urutan berbalik. Mengalikan dengan bilangan negatif **mencerminkan** posisi bilangan terhadap nol; pencerminan menukar siapa yang lebih kanan (lebih besar). Semua bilangan dicerminkan, sehingga urutan seluruh barisan terbalik. Bagi dengan negatif = kali dengan kebalikannya (juga negatif), sehingga aturan yang sama berlaku.

Uji cepat yang boleh dipakai siswa: sebelum membagi, cek dengan satu pasangan sederhana (\(2<5\) menjadi \(-2>-5\)) untuk memastikan arah hasil.

### 4.4 Garis bilangan

- Lingkaran **kosong** untuk \(<\) atau \(>\): batas tidak ikut.
- Lingkaran **penuh** untuk \(\le\) atau \(\ge\): batas ikut.
- Arsiran ke kanan untuk “lebih besar”; ke kiri untuk “lebih kecil”.

Dua arah kerja sama penting: dari pertidaksamaan ke gambar, dan dari gambar kembali ke pertidaksamaan (Contoh 6; latihan C20, D5). Uji titik memastikan arsiran benar: ambil satu nilai di dalam interval dan satu di luar (Contoh 6, head-to-head §7).

### 4.5 Domain konteks

Hasil aljabar sering berupa interval bilangan real, tetapi konteks membatasi nilai yang bermakna: jumlah orang/barang adalah bilangan **cacah** (0, 1, 2, …); panjang, waktu, dan saldo tidak negatif. Jawaban akhir = **irisan** hasil aljabar dengan syarat konteks, dan untuk “maksimum/minimum” dipilih nilai konteks terbesar/terkecil yang masih memenuhi (endpoint konteks selalu diperiksa: 12 kotak pada L13, 7 km pada Contoh 7).

### 4.6 Kasus variabel hilang dan batas transformasi

**Kasus \(a=0\) (variabel hilang setelah penyederhanaan):** pada bentuk \(ax+b<c\), jika setelah operasi setara suku \(x\) hilang, jangan membagi dengan nol — baca pernyataan sisa:
- pernyataan selalu benar (mis. \(6<10\)): **semua** bilangan real memenuhi;
- pernyataan salah (mis. \(6>10\)): **tidak ada** solusi.
Ini paralel dengan identitas dan kontradiksi pada persamaan (SMP 2.1 §4.3).

**Peringatan transformasi dengan bentuk memuat variabel (batas, pengayaan):** jangan mengalikan/membagi kedua ruas dengan bentuk yang memuat variabel sebelum tandanya diketahui, karena tanda bentuk itu menentukan arah. Kontra-contoh: \(6/x>2\). Mengalikan dengan \(x\) tanpa analisis memberi \(6>2x\) (salah untuk \(x<0\)) atau \(6<2x\) (salah untuk \(x>0\)); solusi sebenarnya \(0<x<3\) (untuk \(x<0\), ruas kiri negatif sehingga tak mungkin melebihi 2). Kasus per kasus harus dianalisis; bentuk seperti ini di luar inti PLSV SMP.

### 4.7 Spesifikasi visual dan representasi

Aset visual terpisah: **BELUM DIPRODUKSI.** Spesifikasi deskriptif (wajib lolos cek anti-ambigu):
1. *Garis bilangan dengan endpoint* — dua panel: \(x>3\) (lingkaran kosong di 3, arsiran ke kanan) dan \(x\ge3\) (lingkaran penuh); label “batas ikut/tidak ikut” pada tiap panel; arsiran juga memakai pola, bukan warna saja.
2. *Refleksi terhadap nol* — garis bilangan dengan 2 dan 5 bertanda panah dari 0, lalu \(-2\) dan \(-5\) sebagai bayangan cermin; keterangan “2<5 tetapi −2>−5”.
3. *Uji titik* — garis bilangan \(x\le4\) dengan titik uji di dalam (mis. 2, diberi tanda ✓) dan di luar (mis. 6, diberi tanda ✗), nilai substitusi ditulis di bawah tiap titik.
4. *Irisan dua syarat pada satu garis bilangan (himpunan solusi majemuk)* — nomor 1 sampai 7 dengan daerah \(2\le x<7\) diarsir, endpoint 2 penuh dan 7 kosong, bilangan bulat di dalam daerah diberi label.
Semua angka berlabel; skala jarak konsisten; dapat dibaca hitam-putih.

## 5. Naskah penjelasan guru

“Persamaan mencari satu titik keseimbangan; pertidaksamaan mencari seluruh daerah yang memenuhi. Menambah/mengurangi kedua ruas dengan bilangan yang sama hanya menggeser semua nilai — urutan tidak berubah. Mengalikan dengan bilangan negatif berbeda: semua nilai dicerminkan terhadap nol, dan pencerminan menukar urutan. Karena itu kita bicara tentang **operasi pada kedua ruas**, bukan tentang ada-tidaknya tanda minus di soal.”

Pertanyaan pemandu, respons yang diharapkan, dan respons korektif:
- “Apakah 5 ikut menjadi solusi pada \(x\le5\)? Bagaimana kamu tahu?” *(Diharapkan: ya, karena \(5\le5\) benar — tanda \(\le\) memuat “sama dengan”.)* Jika menjawab tidak: uji langsung \(5\le5\), lalu bandingkan dengan \(x<5\).
- “Dari \(x<4\), apa hasilnya jika kedua ruas dikali \(-3\)?” *(Diharapkan: \(-3x>-12\); tanda berbalik karena pengali negatif.)* Jika menjawab \(-3x<-12\): kembalikan ke pasangan \(2<5\rightarrow-2>-5\) dan minta siswa memeriksa satu nilai, mis. \(x=0\): \(0<4\) benar dan \(0>-12\) benar — arah tetap harus konsisten.
- “Pada \(2x-5>1\), ada bilangan negatif. Apakah tandanya dibalik?” *(Diharapkan: tidak; kita baru menambah 5 pada kedua ruas, belum membagi dengan bilangan negatif.)* Jika ragu: tunjukkan operasi yang dilakukan, bukan tanda yang terlihat.
- “Titik mana yang kamu pilih untuk menguji \(x>-2\), dan apa yang harus terjadi?” *(Diharapkan: satu nilai di dalam, mis. 0 → \(0>-2\) benar; satu di luar, mis. \(-3\) → salah.)*
- “Kita dapat \(n\le12{,}5\). Berapa maksimum kotak utuh?” *(Diharapkan: 12, karena jumlah kotak bilangan cacah — periksa endpoint konteks.)* Jika menjawab 12,5 atau 13: tanyakan “bisakah ada 0,5 kotak? cek 13 ke soal.”

Urutan representasi: garis bilangan konkret (posisi, kiri–kanan) → contoh bilangan kecil (\(2<5\)) → simbol dan prosedur. Bahasa operasi presisi: “kurangi 4 **pada kedua ruas**”, bukan “pindahkan 4”.

### Gerbang kesiapan awal — PASS prasyarat

Sebelum mengerjakan contoh kerja, siswa harus memperoleh **PASS** pada lima baris diagnostik §3: persamaan linear satu variabel (2.1), penyederhanaan bentuk aljabar (2.4), substitusi bertanda (P3), urutan bilangan negatif (P0), serta kesetaraan/operasi invers dua ruas (P4). PASS dapat diperoleh langsung atau setelah micro-lesson dan retest paralel pada baris yang gagal. Jika P0 atau P4 belum PASS, siswa belum melanjutkan ke contoh karena keduanya kritis untuk memahami pembalikan tanda dan operasi setara. Gerbang ini adalah keputusan desain internal Les Cadas, bukan standar resmi TKA.

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Koefisien positif

**Ditanyakan:** selesaikan \(2x+5>15\).  
**Diketahui:** pertidaksamaan linear satu variabel, koefisien positif.

1. **Siapkan:** kurangi 5 pada kedua ruas (menggeser urutan; arah tetap).
2. **Kerjakan:** \(2x>10\); bagi kedua ruas dengan 2 (positif, arah tetap): \(x>5\).
3. **Selesaikan:** semua \(x\) lebih besar dari 5. Cek: \(x=6\) memberi \(17>15\) benar; \(x=5\) memberi \(15>15\) salah — batas tidak ikut.

### Contoh 2 — Membagi dengan bilangan negatif

**Ditanyakan:** selesaikan \(-3x<12\).  
**Diketahui:** koefisien \(x\) negatif.

1. **Siapkan:** bagi kedua ruas dengan \(-3\) — pengali negatif berarti tanda harus berbalik.
2. **Kerjakan:** \(x>12:(-3)\), sehingga \(x>-4\).
3. **Selesaikan:** \(x>-4\). Cek: \(x=0\) → \(0<12\) benar; \(x=-5\) → \(15<12\) salah.

### Contoh 3 — Negatif pada suku, bukan pada pembagi

**Ditanyakan:** selesaikan \(4-2x\le10\).  
**Diketahui:** koefisien \(x\) adalah \(-2\).

1. **Siapkan:** kurangi 4 pada kedua ruas.
2. **Kerjakan:** \(-2x\le6\); bagi dengan \(-2\) dan balik tanda: \(x\ge-3\).
3. **Selesaikan:** \(x\ge-3\). Cek: \(x=0\) → \(4\le10\) benar; \(x=-4\) → \(12\le10\) salah.

### Contoh 4 — Konteks ukuran dengan domain

**Ditanyakan:** persegi panjang berpanjang \((2x+3)\) cm dan berlebar \(x\) cm; keliling kurang dari 30 cm. Tentukan batas \(x\).  
**Diketahui:** keliling \(K=2(p+l)\); panjang dan lebar harus positif.

1. **Siapkan:** model \(2((2x+3)+x)<30\), dengan syarat konteks \(x>0\).
2. **Kerjakan:** \(2(3x+3)<30\) → \(6x+6<30\) → \(6x<24\) → \(x<4\).
3. **Selesaikan:** gabungan dengan \(x>0\) memberi \(0<x<4\) (cm). Cek: \(x=2\) → keliling \(18<30\) benar; \(x=4\) → tepat 30, tidak memenuhi “kurang dari”. Hasil aljabar \(x<4\) saja belum lengkap tanpa syarat positif.

### Contoh 5 — Pertidaksamaan majemuk sederhana

**Ditanyakan:** selesaikan \(3\le2x+1<9\).  
**Diketahui:** \(x\) diapit dua batas.

1. **Siapkan:** lakukan operasi yang sama pada ketiga bagian.
2. **Kerjakan:** kurangi 1: \(2\le2x<8\); bagi 2: \(1\le x<4\).
3. **Selesaikan:** \(1\le x<4\). Cek: \(x=1\) → \(3\le3<9\) benar; \(x=4\) → \(3\le9<9\) salah — batas kanan tidak ikut, batas kiri ikut.

### Contoh 6 — Uji titik dan representasi dua arah

**Ditanyakan:** (i) apakah 2, 4, 6 memenuhi \(x\le4\)? (ii) tulis pertidaksamaan dari garis bilangan “lingkaran penuh di \(-1\), arsiran ke kanan”.  
**Diketahui:** definisi \(\le\) dan konvensi gambar.

1. **Siapkan:** uji tiap nilai langsung; baca endpoint dan arah arsiran.
2. **Kerjakan:** (i) \(2\le4\) benar; \(4\le4\) benar; \(6\le4\) salah. (ii) endpoint \(-1\) ikut (penuh), nilai yang memenuhi di kanannya.
3. **Selesaikan:** (i) solusi semua nilai sampai 4 termasuk 4. (ii) pertidaksamaannya \(x\ge-1\). Cek: \(x=0\): \(0\ge-1\) benar dan berada di arah arsiran.

### Contoh 7 — Adaptasi contoh resmi (tarif layanan antar, PGK MCMA)

*Sumber: adaptasi contoh soal resmi portal TKA SMP No Soal 13 (PGK MCMA, kunci Pernyataan 1–3), diperiksa 31 Desember 2026.*

**Ditanyakan:** layanan antar memungut tarif tetap Rp12.000 ditambah Rp4.000 per km. Anggaran Dina tidak lebih dari Rp40.000. Nilai pernyataan: (1) modelnya \(4.000x+12.000\le40.000\); (2) jarak terjauh yang terjangkau 7 km; (3) jarak 8 km melebihi anggaran; (4) menambah 1 km menambah biaya Rp16.000.  
**Diketahui:** tarif tetap + tarif per km; anggaran maksimum; \(x\) = jarak (km).

1. **Siapkan:** tulis biaya sebagai \(4.000x+12.000\); syarat “tidak lebih dari” = \(\le\).
2. **Kerjakan:** \(4.000x\le28.000\) → \(x\le7\). Uji endpoint: \(x=7\) → \(28.000+12.000=40.000\) tepat — masih terjangkau; \(x=8\) → \(44.000>40.000\).
3. **Selesaikan:** Pernyataan (1) benar; (2) benar (maksimum 7 km); (3) benar; (4) **salah** — tiap 1 km hanya menambah Rp4.000 (tarif per km), bukan Rp16.000. Kunci: pernyataan 1, 2, dan 3.

### Contoh 8 — Variabel hilang: semua nilai atau tidak ada

**Ditanyakan:** selesaikan \(3(x+2)<3x+10\).  
**Diketahui:** setelah distribusi, suku \(x\) muncul di kedua ruas.

1. **Siapkan:** jabarkan dan sederhanakan suku sejenis pada kedua ruas.
2. **Kerjakan:** \(3x+6<3x+10\); kurangi \(3x\): \(6<10\).
3. **Selesaikan:** \(6<10\) benar untuk **semua** bilangan real — setiap nilai \(x\) memenuhi. Kontras: \(3x+6>3x+10\) menjadi \(6>10\), yang salah — tidak ada solusi. (Paralel identitas/kontradiksi pada SMP 2.1.) Cek: \(x=0\) → \(6<10\) ✓; \(x=100\) → \(306<310\) ✓.

## 7. Strategi cepat setelah PASS

| Strategi | Dasar matematis | Kapan berguna | Batas/kontra-contoh | Cek |
|---|---|---|---|---|
| Operasi setara berurutan + cek tanda koefisien sebelum membagi | Menambah/mengurangi menggeser urutan; kali/bagi negatif mencerminkan | Semua bentuk \(ax+b<c\) | Konstanta negatif (\(2x-5>1\)) tidak membalik tanda; \(a=0\) dibaca sebagai pernyataan konstan | Substitusi satu titik dalam + cek endpoint |
| Garis bilangan dan uji titik | Solusi = daerah nilai, bukan titik | Menentukan arah/endpoint; menilai pernyataan (format MCMA/Kategori) | Satu titik tidak membuktikan seluruh interval — hanya menemukan kesalahan arah | Uji satu titik di dalam dan satu di luar |
| Irisan dengan domain konteks | Jawaban = aljabar ∩ syarat konteks | Jumlah benda (cacah), panjang/waktu/saldo (tak negatif), anggaran | Hasil aljabar bisa lebih luas dari domain; \(n\le12{,}5\) bukan berarti 12,5 kotak | Periksa endpoint konteks pada soal awal |
| Hindari pindah ruas sebagai mantra | “Pindah ruas ganti tanda” = singkatan operasi invers pada kedua ruas (SMP 2.1) | Setelah operasi setara dipahami | Dipakai tanpa alasan → siswa tak tahu kapan tanda berbalik | Sebut operasi yang dilakukan, bukan tanda yang terlihat |

**Kontra-contoh penting:** pada \(2x-5>1\), konstanta \(-5\) tidak membuat tanda berbalik. Tambah 5 pada kedua ruas → \(2x>6\) → \(x>3\). Tanda hanya berbalik jika kedua ruas dikali/dibagi bilangan negatif.

**Head-to-head 1 — \(-2x+6>10\):**
- *Operasi setara:* kurangi 6 → \(-2x>4\); bagi \(-2\) dan balik → \(x<-2\). Dua keputusan inti (operasi, lalu pembalikan).
- *Uji makna tanda:* coba \(x=-3\): \(12>10\) benar; \(x=0\): \(6>10\) salah → arah ke kiri, batas \(-2\). Tanpa aljabar penuh, tetapi hanya pemeriksaan arah.
- Keduanya konsisten; uji titik adalah pemeriksaan, bukan pengganti aljabar untuk seluruh interval.

**Head-to-head 2 — \(5-x\le2\) (menghindari pembagian negatif):**
- *Cara A:* kurangi 5 → \(-x\le-3\); bagi \(-1\), balik → \(x\ge3\).
- *Cara B (tanpa pembagian negatif):* tambah \(x\) pada kedua ruas (pengali bertanda positif tak diketahui? tidak — \(x\) ditambahkan sebagai suku, bukan dikalikan; penjumlahan selalu aman) → \(5\le2+x\); kurangi 2 → \(3\le x\), yaitu \(x\ge3\).
- Hasil sama. Perhatian: yang berbahaya adalah **mengalikan** dengan bentuk bertanda tak tentu (§4.6); **menambah/mengurang** suku selalu mempertahankan arah. Cek: \(x=3\) → \(2\le2\) ✓; \(x=2\) → \(3\le2\) salah.

## 8. Latihan bertingkat

### A. Fondasi
1. Nyatakan arti \(x>3\) dengan kata-kata.
2. Apakah batas 5 termasuk pada \(x\le5\)?
3. Selesaikan \(x+4>9\).
4. Selesaikan \(x-3\le7\).
5. Selesaikan \(3x<18\).
6. Selesaikan \(-2x>8\).

### B. Aplikasi
7. Selesaikan \(2x+3\le13\).
8. Selesaikan \(5-3x<14\).
9. Selesaikan \(4x-7\ge9\).
10. Selesaikan \(2(x+1)>10\).
11. Selesaikan \(1\le x+2<6\).
12. Gambarkan/uraikan himpunan solusi \(x>-2\) pada garis bilangan.
13. Sebuah lift memiliki batas muatan 600 kg. Sudah ada muatan 180 kg dan setiap kotak 35 kg. Berapa maksimum kotak utuh yang dapat ditambahkan?
14. Lebar \(x\) cm dan panjang \(x+4\) cm. Jika lebar positif dan panjang tidak lebih dari 10 cm, tentukan rentang \(x\).
15. Selesaikan \(2(x+3)\le2x+9\). Apa yang terjadi pada suku \(x\)?

### C. Penalaran dan transfer
16. Seorang siswa menyelesaikan \(-4x\le12\) menjadi \(x\le-3\). Jelaskan kesalahan dan jawaban yang benar.
17. Tentukan solusi \(3x+6<3x+2\). Apakah ada nilai \(x\) yang memenuhi?
18. Untuk \(2\le x<7\), sebutkan bilangan bulat yang memenuhi dan jelaskan kedua endpoint.
19. Buat pertidaksamaan untuk “uang saku Rp50.000 cukup untuk membeli \(n\) roti seharga Rp8.000 per buah dan masih tersisa minimal Rp10.000”, lalu tentukan \(n\) maksimum (bilangan bulat tak negatif).
20. Sebuah garis bilangan menunjukkan lingkaran penuh di \(-1\) dengan arsiran ke kanan. Tulis pertidaksamaannya, lalu jelaskan mengapa \(-1\) ikut.
21. Apakah pertidaksamaan \(5(x-1)>5x-3\) mempunyai solusi? Jelaskan tanpa mencoba semua nilai.

### D. Simulasi format TKA (PG/PGK)
22. **(PG)** Selesaikan \(-2x+3\ge11\). A. \(x\le-4\)  B. \(x\ge-4\)  C. \(x\le4\)  D. \(x\ge4\)
23. **(PG)** Sisa pulsa Dedi Rp8.000; tarif panggilan Rp500 per menit. Jika sisa pulsa harus tetap sekurang-kurangnya Rp2.000, maksimum menit panggilan adalah … A. 10  B. 12  C. 14  D. 16
24. **(PGK MCMA)** Untuk \(3x-1<8\) dengan \(x\) bilangan real, pernyataan yang benar: (1) solusinya \(x<3\); (2) \(x=3\) memenuhi; (3) \(x=0\) memenuhi; (4) semua \(x>3\) memenuhi.
25. **(PGK Kategori — Benar/Salah)** (a) Dari \(x<4\), mengalikan kedua ruas dengan \(-3\) memberi \(-3x>-12\). (b) Dari \(x+2\ge5\) diperoleh \(x\ge3\). (c) Penyelesaian \(5-x<1\) adalah \(x<4\). (d) Himpunan solusi \(x\le5\) digambar dengan lingkaran penuh di 5.
26. **(PG)** Himpunan solusi digambarkan dengan lingkaran kosong di 0 dan arsiran ke kanan. Pertidaksamaannya … A. \(x>0\)  B. \(x\ge0\)  C. \(x<0\)  D. \(x\le0\)

## 9. Kunci dan pembahasan

1. \(x\) lebih besar dari 3; 3 tidak ikut.
2. **Ya** — \(5\le5\) benar; tanda \(\le\) memuat “sama dengan”.
3. \(x>5\). Cek batas: \(x=5\) → \(9>9\) salah; \(x=6\) → \(10>9\) benar.
4. \(x\le10\). Cek: \(x=10\) → \(7\le7\) benar.
5. \(x<6\). Cek: \(x=6\) → \(18<18\) salah.
6. Bagi \(-2\), balik: \(x<-4\). Cek: \(x=-5\) → \(10>8\) benar; \(x=-3\) → \(6>8\) salah.
7. \(2x\le10\) → \(x\le5\). Cek: \(x=5\) → \(13\le13\) benar.
8. \(-3x<9\); bagi \(-3\), balik: \(x>-3\). Cek: \(x=0\) → \(5<14\) benar; \(x=-4\) → \(17<14\) salah.
9. \(4x\ge16\) → \(x\ge4\). Cek: \(x=4\) → \(9\ge9\) benar.
10. \(x+1>5\) → \(x>4\). Cek: \(x=4\) → \(10>10\) salah; \(x=5\) → \(12>10\) benar.
11. Kurangi 2 pada ketiga bagian: \(-1\le x<4\). Cek: \(x=-1\) → \(1\le1<6\) benar; \(x=4\) → \(1\le6<6\) salah.
12. Lingkaran **kosong** di \(-2\), arsiran ke kanan (batas tidak ikut karena tanda ketat).
13. \(180+35n\le600\) → \(35n\le420\) → \(n\le12\). Jumlah kotak bilangan cacah → **maksimum 12 kotak**. Cek endpoint: 12 kotak = 180+420=600 tepat; 13 kotak = 635 > 600.
14. \(x>0\) dan \(x+4\le10\) → \(x\le6\) → \(0<x\le6\) (cm). Cek: \(x=6\) → panjang 10, lebar positif ✓.
15. \(2x+6\le2x+9\) → \(6\le9\). Suku \(x\) **hilang**; pernyataan selalu benar → **semua bilangan real** memenuhi (bandingkan Contoh 8).
16. Kesalahan: membagi kedua ruas dengan \(-4\) tanpa membalik tanda. Benar: \(x\ge-3\). Cek: \(x=-3\) → \(12\le12\) benar; \(x=-2\) → \(8\le12\) benar (konsisten, \(-2\ge-3\)); \(x=-4\) → \(16\le12\) salah.
17. Kurangi \(3x\): \(6<2\), pernyataan salah → **tidak ada solusi** (kontradiksi; paralel Contoh 8).
18. Bilangan bulat **2, 3, 4, 5, 6**. Endpoint: 2 ikut karena \(2\le2\) benar (\(\le\)); 7 tidak ikut karena \(7<7\) salah (\(<\)).
19. \(50.000-8.000n\ge10.000\) → \(8.000n\le40.000\) → \(n\le5\). Domain cacah → **maksimum 5 roti**. Cek: 5 roti tersisa \(50.000-40.000=10.000\) tepat ✓; 6 roti tersisa 2.000 < 10.000.
20. **\(x\ge-1\)**. Lingkaran penuh = batas ikut: \(-1\ge-1\) benar (\(\le\)/\(\ge\) memuat “sama dengan”); arsiran ke kanan = nilai lebih besar.
21. **Tidak ada solusi.** \(5x-5>5x-3\) → kurangi \(5x\) → \(-5>-3\), salah untuk semua \(x\) (lihat Contoh 8; \(-5\) terletak di kiri \(-3\) pada garis bilangan).
22. **A.** \(-2x\ge8\); bagi \(-2\), balik → \(x\le-4\). Pengecoh: B lupa membalik; C salah membagi aritmetika; D salah keduanya. Cek \(x=-5\): \(13\ge11\) ✓.
23. **B.** \(8.000-500m\ge2.000\) → \(500m\le6.000\) → \(m\le12\). Pengecoh: C/D mengabaikan batas sisa; A terlalu konservatif. Cek: 12 menit sisa tepat 2.000 ✓.
24. **Pernyataan 1 dan 3.** \(3x<9\) → \(x<3\). (2) salah: \(x=3\) → \(8<8\) salah; (4) salah: mis. \(x=4\) → \(11<8\) salah. Cek (3): \(x=0\) → \(-1<8\) benar.
25. (a) **Benar** — pengali negatif membalik: \(2<5\rightarrow-2>-5\) dan cek \(x=0\): \(0<4\) ✓, \(0>-12\) ✓. (b) **Benar** — kurangi 2: \(x\ge3\). (c) **Salah** — \(-x<-4\), bagi \(-1\), balik → \(x>4\) (cek \(x=5\): \(0<1\) ✓). (d) **Benar** — \(\le\) memakai lingkaran penuh.
26. **A.** Lingkaran kosong = batas tidak ikut (tanda ketat); arsiran ke kanan = “lebih besar”. Pengecoh: B salah membaca endpoint; C/D salah arah.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Respons guru | Latihan pemulihan |
|---|---|---|---|
| “Ada tanda negatif berarti tanda dibalik” | Pembalikan hanya saat **mengalikan/membagi** kedua ruas dengan negatif | Minta siswa menyebut operasi yang dilakukan, bukan tanda yang terlihat; kontra \(2x-5>1\) | Latihan 16; Contoh 2–3; Latihan 25a |
| Negatif pada konstanta membalik tanda | Tidak ada perkalian/pembagian kedua ruas dengan negatif | Bandingkan \(2x-5>1\) (tanda tetap) dengan \(-2x>8\) (berbalik) | Latihan 8–9 |
| Lingkaran kosong dipakai untuk \(\le\) | Endpoint seharusnya ikut | Uji \(x\) = batas langsung pada pertidaksamaan | Latihan 2, 12, 20; Latihan 25d, 26 |
| Semua solusi satu angka | Pertidaksamaan berkarakter interval | Gambarkan pada garis bilangan; uji tiga nilai | Latihan 5, 12; Contoh 6 |
| Hasil aljabar langsung dijadikan jawaban konteks | Domain konteks belum digabung | Irisan dengan syarat cacah/tak negatif; periksa endpoint (12 kotak, 5 roti) | Latihan 13–14, 19, 23 |
| Uji satu titik dianggap bukti penuh | Uji titik hanya memeriksa arah/contoh | Kombinasikan aljabar (menetapkan seluruh interval) + uji titik (memeriksa) | Head-to-head §7; Contoh 6 |
| Suku \(x\) hilang dipaksa “dibagi” | Membagi dengan nol tidak sah; bacalah pernyataan sisa | Baca \(6<10\)/\(6>10\): semua nilai vs tanpa solusi (paralel identitas/kontradiksi 2.1) | Latihan 15, 17, 21; Contoh 8 |
| Mengalikan kedua ruas dengan bentuk memuat variabel | Tanda bentuk tak tentu; arah bisa salah | Larang sampai tanda bentuk dianalisis per kasus; kontra-contoh \(6/x>2\) | §4.6 (peringatan batas) |

## 11. Batas kompleksitas

| Dimensi | Inti TKA eksplisit | CP Fase D | Desain inti Les Cadas | Pengayaan | Status batas |
|---|---|---|---|---|---|
| Bentuk soal | Pertidaksamaan linear satu variabel | Menyelesaikan pertidaksamaan linear dalam pemecahan masalah | \(ax+b<c\), \(ax+b\ge c\), bentuk dua ruas bervariabel, satu tanda kurung | Tanda kurung bertingkat; pecahan/desimal pada koefisien | Rentang desain internal; bukan batas resmi |
| Koefisien/angka | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | Tidak otomatis menjadi batas TKA | Bilangan bulat sederhana, termasuk koefisien negatif dan konstanta negatif | Koefisien pecahan sederhana | Keputusan desain sementara |
| Representasi solusi | Solusi/interpretasi masalah | Konteks dan pemodelan | Garis bilangan (endpoint + arah), interval, kalimat | Notasi interval formal; irisan/gabungan interval | Desain internal |
| Pertidaksamaan majemuk | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | Mendukung pemahaman interval | Bentuk \(a\le x<b\) satu variabel diapit dua batas | “Dan/atau” multi-syarat | Desain internal (penguatan) |
| Domain konteks | Pemodelan masalah | Domain konteks bermakna | Cacah untuk jumlah; tak negatif untuk ukuran/waktu/saldo; endpoint diperiksa | Domain diskrit dengan syarat tambahan | Sesuai kerangka |
| Transformasi dengan bentuk memuat variabel | Di luar inti PLSV; tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | — | Tidak diajarkan sebagai metode; hanya peringatan + kontra-contoh (\(6/x>2\)) | Analisis kasus bagi-variabel (pengayaan terbatas) | Peringatan batas |

## 12. Kisi-kisi mini

| Indikator | Stimulus | Bentuk respons | Level kognitif (alasan) | Butir |
|---|---|---|---|---|
| Membaca tanda dan endpoint | Tanda/nilai batas | Isian | L1 (identifikasi makna tanda) | 1, 2, 12, 20 |
| Menyelesaikan (koefisien positif) | Pertidaksamaan sederhana | Isian | L1/L2 (prosedur langsung) | 3–5, 7, 9–10 |
| Menyelesaikan (koefisien negatif) | Pertidaksamaan koefisien negatif | Isian/PG | L2 (prosedur + keputusan pembalikan) | 6, 8, 22 |
| Pertidaksamaan majemuk | Bentuk diapit dua batas | Isian | L2 (operasi tiga bagian) | 11, 18 |
| Variabel hilang | Bentuk identitas/kontradiksi | Isian/uraian | L2/L3 (membaca pernyataan konstan) | 15, 17, 21 |
| Memodelkan batas konteks + domain | Cerita lift/pulsa/roti/ukuran | Isian/PG | L2 (memodelkan, irisan domain, endpoint) | 13–14, 19, 23 |
| Menilai pernyataan satu per satu | 3–4 pernyataan | **PGK MCMA / PGK Kategori (resmi)** | L2/L3 (evaluasi tiap pernyataan) | 24, 25 |
| Analisis kesalahan | Jawaban siswa | Uraian | L3 (diagnosis + koreksi) | 16 |
| Alasan pembalikan tanda | Klaim/kontra-contoh | Uraian | L3 (justifikasi via urutan bilangan) | 16, 21, 25a–c |
| Membaca representasi dua arah | Deskripsi garis bilangan | PG | L2 (representasi → simbol) | 20, 26 |
| Adaptasi contoh resmi (pemodelan MCMA) | Tarif layanan antar | Uraian/MCMA | L2/L3 (model, endpoint, tarif marginal) | Contoh 7 |

Catatan bentuk: kerangka resmi memakai PG, PGK MCMA, dan PGK Kategori; butir 22–26 melatih ketiganya, sisanya isian/uraian agar proses dan alasan terlihat saat pembelajaran. Butir 13–14 dan 23 dapat dikemas sebagai soal grup dengan satu stimulus konteks bila disusun menjadi paket simulasi.

## 13. GERBANG PASS

Siswa dinyatakan lulus gerbang desain unit ini jika dapat: (1) menafsirkan empat tanda dan menentukan endpoint ikut/tidak; (2) menyelesaikan benar bentuk koefisien positif dan negatif; (3) menjelaskan alasan pembalikan dengan contoh urutan bilangan (\(2<5\rightarrow-2>-5\)); (4) menggambar dan membaca garis bilangan dua arah; (5) menguji titik di dalam dan luar interval; (6) mengenali kasus semua nilai/tanpa solusi; (7) menggabungkan hasil aljabar dengan domain konteks dan memeriksa endpoint. Kesalahan pembalikan tanda atau endpoint diremediasi khusus meskipun skor total tinggi. Kriteria ini desain internal, bukan standar resmi TKA.

## 14. TRANSFER

1. Saldo kartu Rp120.000; setiap perjalanan Rp7.500. Jika saldo minimal harus Rp30.000, berapa maksimum perjalanan?
2. Taman berbentuk persegi bersisi \(x\) meter. Jika keliling paling sedikit 40 m, tentukan batas \(x\).
3. Buat satu pertidaksamaan yang solusinya \(x<-2\), lalu tunjukkan langkah penyelesaiannya.
4. Jelaskan perbedaan himpunan solusi \(x>3\) dan \(x\ge3\) pada garis bilangan, dan beri satu contoh nilai yang termasuk salah satu tetapi tidak pada yang lain.

### 14.1 Panduan jawaban transfer

1. \(120.000-7.500n\ge30.000\) → \(7.500n\le90.000\) → \(n\le12\); domain cacah → **maksimum 12 perjalanan**. Cek: 12 perjalanan sisa tepat 30.000 ✓.
2. \(4x\ge40\) → \(x\ge10\) (m); syarat sisi positif otomatis terpenuhi. Cek: \(x=10\) → keliling 40 ✓.
3. Contoh: \(-2x>4\) → bagi \(-2\), balik → \(x<-2\). (Jawaban lain sah jika langkah dan hasil konsisten.)
4. Keduanya arsiran ke kanan dari 3; bedanya endpoint: \(x>3\) lingkaran kosong (3 tidak ikut), \(x\ge3\) lingkaran penuh (3 ikut). Contoh pemisah: \(x=3\) termasuk pada \(x\ge3\) tetapi tidak pada \(x>3\).

## 15. Riset pedagogi dan keputusan desain

- **IES/WWC, *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students* (2015, revisi 2019; diperiksa langsung 31 Desember 2026).** Tiga rekomendasi: gunakan soal terselesaikan untuk menganalisis penalaran dan strategi; ajarkan struktur representasi aljabar; ajarkan pemilihan strategi alternatif secara sengaja. (Pembacaan terdokumentasi pada dokumen induk mencatat rating bukti minimal untuk dua rekomendasi pertama dan moderat untuk rekomendasi ketiga.) Implementasi pada unit ini: contoh kerja tiga tahap dengan alasan tiap langkah; latihan analisis kesalahan (butir 16, 21, 25); head-to-head dua metode pada soal yang sama; pilihan strategi eksplisit (§7).
- **IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*.** Dipakai untuk contoh benar/salah, pertanyaan reflektif, dan bahasa operasi yang presisi (“kurangi 4 pada kedua ruas”, bukan “pindahkan 4”); sejalan dengan penekanan §28.5 dokumen induk.
- **Kesesuaian jenjang:** pembalikan tanda dijelaskan lewat urutan dan refleksi garis bilangan (§4.3), bukan mantra; model timbangan dari SMP 2.1 dipakai ulang untuk operasi setara; kasus variabel-hilang dikaitkan ke identitas/kontradiksi yang sudah dikenal.
- Semua keputusan di atas adalah desain pengajaran berbasis panduan (desk review); tidak ada klaim hasil uji siswa.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain (0–2 per dimensi; maksimum 16) — bukan data siswa. Bukti per dimensi diringkas pada kolom catatan.

| Strategi | Benar | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Operasi setara + cek tanda koefisien sebelum membagi | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Garis bilangan dan uji titik | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Irisan dengan domain konteks | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Mengalikan kedua ruas dengan bentuk memuat variabel tanpa analisis tanda | 0 | — | — | — | — | 0 | 0 | — | gagal kritis | **DITOLAK** |

Catatan skor: (1) *operasi setara* — benar dengan syarat eksplisit (hanya kali/bagi negatif; kontra-contoh konstanta \(-5\)); efisiensi: bentuk \(ax+b<c\) selesai dalam ≤3 keputusan inti; prasyarat P4 diajarkan di 2.1 dan diuji diagnostik; cek substitusi + endpoint tersedia di tiap contoh. (2) *garis bilangan/uji titik* — keuntungan jelas untuk arah/endpoint dan format pernyataan MCMA/Kategori (contoh resmi No 13 menilai endpoint 7 km); batas “satu titik bukan bukti” dinyatakan eksplisit. (3) *irisan domain* — endpoint konteks selalu diperiksa (12 kotak, 5 roti, 12 perjalanan, 7 km). (4) *strategi kalikan-bentuk-variabel* — gagal kritis menurut §27.3 (menghasilkan solusi salah pada \(6/x>2\)); ditampilkan sebagai kontra-contoh larangan, bukan metode.

**Pemetaan butir §27.6 (min 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer per strategi; klaim hitung ulang penuh berasal dari laporan audit eksternal):**
- Operasi setara: rutin 3–5, 7, 9–10; variasi 6, 8 (koefisien/konstanta negatif), 11 (majemuk), 22 (format PG dengan koefisien negatif); kontra/batas 16 (kesalahan tidak membalik), 17/21 (variabel hilang), kontra \(2x-5>1\); transfer T3.
- Garis bilangan/uji titik: rutin 1–2, 12; variasi 18, 20, 26 (endpoint ganda dan baca gambar → simbol); kontra/batas 25d dan batas “satu titik bukan bukti” pada head-to-head 1; transfer T4.
- Irisan domain: rutin 13–14; variasi 19, 23 (domain cacah pada saldo/roti/pulsa); kontra/batas Contoh 4 (hasil aljabar \(x<4\) disempitkan \(0<x<4\)); transfer T1–T2; Contoh 7 menjadi contoh kerja pendukung (endpoint 7 km vs 8 km).

**Tingkat klaim §27.7:** ketiga strategi layak berstatus **valid secara matematis** (dibuktikan pada naskah) dan **layak secara desain** (desk review §27.3). Klaim efektivitas pada siswa tidak dibuat; **BELUM DIUJI PADA SISWA** (tidak ada data pilot; bukan gerbang audit desain).

### 16.2 Delapan pertanyaan §30.12

| Pertanyaan §30.12 | Status | Bukti |
|---|---|---|
| 1. Acuan | PASS | Matriks Aljabar “Persamaan dan Pertidaksamaan Linier” (tiga butir) diperiksa langsung portal 31 Des 2026; **contoh resmi No Soal 13 (PGK MCMA, kunci P1–P3) ditemukan dan diadaptasi pada Contoh 7 dengan analisis pernyataan**; Perka 047 dirujuk sesuai verifikasi repositori (PDF tidak dapat diambil ulang sesi ini); CP Fase D dipisahkan fungsinya; IES/WWC dan IES/REL diperiksa langsung. |
| 2. Perbaikan | PASS | Dari 2.0: duplikasi heading §16 dihapus; notasi dinormalisasi (artefak `(x>4)`, `\ge`, `\le` diganti delimiter matematis konsisten dengan SMP 1.1 v3.0); prasyarat P3 (substitusi) ditambah dengan butir paralel; kasus \(a=0\) kini punya contoh (8) dan tiga latihan (15, 17, 21); peringatan kalikan-bentuk-variabel dengan kontra-contoh \(6/x>2\) (fokus prompt); naskah guru kini memuat respons diharapkan + korektif; uji titik diperluas dua arah (baca gambar); simulasi format TKA 5 butir (PG/MCMA/Kategori) dengan analisis pengecoh; head-to-head kedua (menghindari pembagian negatif); spesifikasi visual §4.7; klaim “semua simulasi” dikoreksi (ada adaptasi contoh resmi). |
| 3. Penyelesaian | PASS | 8 contoh, 26 latihan, 4 transfer + kunci: laporan audit eksternal menyatakan seluruhnya dihitung ulang independen dengan skrip terpisah. Pemeriksaan terarah sesi repositori ini mencakup uji batas ketat vs tak ketat (x=5 pada \(x>5\) salah; x=−3 pada \(-4x\le12\) benar) dan endpoint konteks (12 kotak, 5 roti, 12 menit, 12 perjalanan, 7 km). Tidak ditemukan kesalahan hitung/kunci pada versi 2.0 dalam laporan tersebut. |
| 4. Prasyarat | PASS | Lima baris (2.1, 2.4, P3, P0, P4) — P3 baru — tujuh kolom §30.32.4 lengkap dengan butir paralel retest dan jalur SIAP/HAMPIR SIAP/PERLU PEMATANGAN per baris. |
| 5. Penjelasan | PASS | Pembalikan dijelaskan via urutan + refleksi terhadap nol (\(2<5\rightarrow-2>-5\)) dengan uji cepat; naskah guru 5 pertanyaan pemandu dengan respons diharapkan dan respons korektif; bahasa operasi presisi. |
| 6. Batas | PASS | Dimensi tanpa ketetapan resmi memakai redaksi “Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa”; transformasi-variabel diberi status peringatan batas; pengayaan dipisahkan. |
| 7. Cara cepat | PASS | Empat baris strategi (satu DITOLAK gagal kritis), skor dengan catatan bukti, pemetaan butir §27.6 lengkap, dua head-to-head, kontra-contoh per strategi, cek tersedia. |
| 8. Pedagogi | PASS | IES/WWC (tiga rekomendasi, diperiksa langsung) dan IES/REL dipakai sesuai fungsi; keputusan desain dipisahkan dari dukungan panduan; tanpa klaim empiris. |

### 16.3 Kartu audit 12 komponen §28.2

| Komponen | Status | Bukti |
|---|---|---|
| 1. Identitas/cakupan | PASS | Sub-elemen dikutip verbatim (tiga butir); adaptasi contoh resmi dilabeli; yang di luar inti dinyatakan. |
| 2. Peta sumber | PASS | Empat lapisan + status verifikasi per sumber (portal langsung; PDF sesi ini gagal, verifikasi repositori dirujuk). |
| 3. Kelengkapan | PASS | Seluruh komponen arsitektur §30.32.6 tersedia; 8 contoh, 26 latihan + kunci penuh, 4 transfer, 5 simulasi format resmi. |
| 4. Definisi/notasi/domain | PASS | Empat tanda, endpoint, garis bilangan, domain konteks, kasus \(a=0\) didefinisikan; notasi dinormalisasi v3.0. |
| 5. Prosedur | PASS | Tiap contoh tiga tahap dengan jawaban antara, cek, dan interpretasi; dua arah representasi. |
| 6. Prasyarat/diagnostik | PASS | Lima baris tujuh kolom + retest paralel + jalur adaptif. |
| 7. Naskah guru | PASS | §5 dengan respons diharapkan dan korektif; urutan representasi dinyatakan. |
| 8. Batas kompleksitas | PASS | §11 enam dimensi; batas resmi/CP/desain/pengayaan dipisah. |
| 9. Strategi/alternatif | PASS | §7 + §16.1: skor, kontra-contoh, dua head-to-head, satu strategi DITOLAK. |
| 10. Variasi soal | PASS | Rutin, koefisien negatif, majemuk, variabel-hilang, konteks tiga domain, analisis kesalahan, baca-gambar dua arah, format resmi PG/MCMA/Kategori. |
| 11. Keputusan revisi | PASS | Dirinci pada Riwayat revisi 3.0. |
| 12. Status/gap | PASS | Gap nonkritis: aset visual terpisah belum diproduksi (spesifikasi §4.7); PDF Perka 047 tidak dapat diambil ulang sesi ini, sedangkan CP Fase D digunakan berdasarkan pembacaan terdokumentasi. Tidak ada gap kritis naskah. |

## 17. Catatan batas dan status

- Seluruh butir latihan adalah simulasi Les Cadas; Contoh 7 adalah adaptasi contoh resmi portal (No Soal 13) dan diberi label eksplisit; tidak ada butir yang diklaim “pernah keluar”.
- Batas digit, koefisien, dan kompleksitas tidak diklaim sebagai batas resmi; yang tidak tertulis pada sumber resmi dinyatakan “tidak ditetapkan eksplisit”.
- Laporan audit eksternal menyatakan seluruh butir dihitung ulang independen; pemeriksaan repositori ini melakukan desk review dan cek matematis terarah. Uji siswa bukan bagian gerbang audit desain.
- Unit ini bergantung pada 2.1 (operasi setara) dan 2.4 (penyederhanaan); siswa yang lulus diagnostik tidak perlu mengulang prasyarat.
- HTML sumber tidak diubah; tidak ada H5P, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP/MTs, matriks Aljabar “Persamaan dan Pertidaksamaan Linier” + contoh No Soal 13 (PGK MCMA) — diperiksa langsung 31 Desember 2026: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025 (bentuk respons dan level kognitif; verifikasi PDF pada tingkat repositori): https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students* (2015, rev. 2019) — diperiksa langsung 31 Desember 2026: https://ies.ed.gov/ncee/wwc/practiceguide/20
6. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/
7. Catatan verifikasi: laporan audit eksternal menyatakan skrip pengecekan independen atas seluruh contoh, latihan, opsi, kunci, dan endpoint (31 Desember 2026); skrip tersebut tidak disertakan dalam repo.

## Riwayat revisi
- 1.0: bahan awal HTML.
- 2.0 (30 Desember 2026): ditulis ulang; diagnostik adaptif, 6 contoh, 18 latihan/kunci, strategi, transfer, riset, dan audit desain dilengkapi (batch §30.34).
- 3.0 (31 Desember 2026): audit substantif ulang. Koreksi editorial: heading §16 ganda disatukan (16.1–16.3); seluruh notasi dinormalisasi — artefak `(x>4)`, `(a+c<b+c)`, `\ge`, `\le` dari 2.0 diganti delimiter matematis konsisten dengan SMP 1.1 v3.0; klaim “semua soal simulasi” dikoreksi setelah ditemukan contoh resmi No Soal 13 pada portal. Cakupan: kasus \(a=0\) (semua nilai vs tanpa solusi) kini berkontoh (Contoh 8) dan berlatih (15, 17, 21); peringatan transformasi dengan bentuk memuat variabel + kontra-contoh \(6/x>2\) (§4.6, sesuai fokus prompt); prasyarat P3 substitusi ditambah (5 baris × 7 kolom dengan retest paralel); respons siswa yang diharapkan pada naskah guru; uji titik dua arah (baca gambar → pertidaksamaan); spesifikasi visual §4.7; 8 latihan baru (total 26: 15, 20, 21, dan 5 simulasi format resmi 22–26 PG/MCMA/Kategori dengan analisis pengecoh); head-to-head kedua (menghindari pembagian negatif); pemetaan butir §27.6 per strategi dan skor §27.3 dengan catatan bukti, termasuk satu strategi DITOLAK gagal kritis; kisi-kisi per butir dengan bentuk respons dan alasan level. Verifikasi eksternal yang diserahkan: seluruh 8 contoh + 26 latihan + 4 transfer dilaporkan dihitung ulang independen; tidak ditemukan kesalahan hitung/kunci pada 2.0. Pemeriksaan sesi repositori ini bersifat terarah. HTML sumber tidak diubah; pekerjaan pada branch `main`.

### Cross-audit CA-001 — Penomoran kanonik dan dependensi aljabar (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P1 (register cross-audit; tidak ada salah nomor yang perlu diperbaiki pada isi bab ini)
- **Materi pembanding:** SMP 2.4 Bentuk Aljabar; SMP 2.1 Persamaan Linear Satu Variabel
- **Lokasi yang diperiksa:** judul bab, §1 batas kompetensi, tabel prasyarat/diagnostik, rujukan silang, dan riwayat revisi yang relevan.
- **Bukti dan analisis:** ACUAN-UTAMA menetapkan SMP 2.3 adalah SPLDV; menggunakan fondasi bentuk aljabar dan persamaan. Penomoran pedagogis ini berbeda dari nomor subbab pada HTML sumber lama; keduanya tidak boleh dicampur.
- **Keputusan:** pertahankan nomor dan substansi bab; koreksi dilakukan pada peta prasyarat dan register cross-audit.
- **Tindakan/revisi:** tidak ada perubahan matematika; catatan ini ditambahkan untuk menjaga keterlacakan lintas bab.
- **Verifikasi:** file diambil dari branch `main` dan dibandingkan dengan ACUAN-UTAMA §30.32.8–§30.32.9 dan §30.52–§30.55.
- **Commit:** dicatat pada log commit cross-audit.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — catatan ini tidak menggantikan audit ulang seluruh butir.
- Pemeriksaan representatif: Contoh 2–8 (pembalikan tanda, domain 0<x<4, interval 1≤x<4, tarif maksimum 7 km, kasus semua/tidak ada solusi), latihan 6, 8–11, 13–21, serta PG/PGK 22–26. Kunci yang diperiksa konsisten; belum merupakan penghitungan ulang menyeluruh setiap butir.
- **Batas:** contoh, latihan, transfer, opsi, dan kunci yang tidak disebut eksplisit belum boleh dianggap sudah dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 8 contoh kerja; 26 latihan dengan 26 entri kunci; 3 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–26; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
