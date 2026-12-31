# SMP 2.6 — Barisan dan Deret

> **Status: LULUS AUDIT DESAIN — revisi 2.1, 31 Desember 2026.** Semua soal merupakan simulasi/adaptasi Les Cadas, bukan soal resmi TKA. Status ini adalah desk audit desain dan pemeriksaan matematis terarah; laporan audit eksternal menyatakan 65 pemeriksaan lulus, bukan klaim telah diuji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Aljabar, sub-elemen Barisan dan Deret:** "Barisan berhingga bilangan" dan "Deret berhingga bilangan" (kutipan matriks Pusmendik, diperiksa langsung 31 Desember 2026; kolom batasan/catatan pada baris ini kosong). Kompetensi mencakup pengetahuan/pemahaman, aplikasi, dan penalaran.

Yang tidak termasuk unit ini: barisan dan deret geometri formal beserta rumus jumlahnya, barisan tak hingga, limit, notasi sigma formal, Fibonacci, dan pola kuadrat/kubik kompleks — semuanya paling jauh menjadi variasi/pengayaan sederhana. Estimasi dan rasio berada pada elemen lain.

| Lapisan | Isi yang dipakai | Fungsi | Status pemeriksaan |
|---|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP, matriks Aljabar–Barisan dan Deret; Perka BSKAP 047/H/AN/2025 | Menetapkan barisan berhingga dan deret berhingga bilangan | Matriks diperiksa langsung 31 Desember 2026; PDF Perka tidak dapat diambil ulang sesi ini (dirujuk per pembacaan terdokumentasi §30.36.2 acuan induk) |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Mengenali, memprediksi, dan menggeneralisasi pola susunan benda dan bilangan sebagai konteks perkembangan kompetensi — bukan batas maksimum TKA | PDF tidak dapat diambil ulang sesi ini; rumusan CP dirujuk per pembacaan terdokumentasi §30.36.2 |
| Pedagogi pola | Minnesota STEM Teacher Center 2.2.1 Patterns; Carnegie Learning, *Sequences* (Algebra I M1 T2); IES/REL *Toolkit to Support Evidence-Based Algebra Instruction* | Urutan pola konkret → daftar → tabel → aturan; perbandingan representasi; pemilihan strategi | IES/REL diperiksa langsung; Minnesota dan Carnegie diverifikasi melalui cuplikan resmi (halaman penuh tidak dapat diambil sesi ini) — lihat §15 |
| Desain internal | Diagnostik, PASS, jumlah latihan, rentang angka | Mengatur pembelajaran Les Cadas; bukan standar resmi | Keputusan internal, diberi label |

**Pemisahan batas:** TKA eksplisit menyebut barisan berhingga dan deret berhingga bilangan. CP Fase D menyebut mengenali, memprediksi, dan menggeneralisasi pola susunan benda dan bilangan. Materi inti memprioritaskan pola (termasuk pola susunan benda), posisi suku, barisan aritmetika sederhana, masalah balik posisi, dan penjumlahan sejumlah suku terbatas. Rumus suku ke-n dipakai sebagai generalisasi yang dijelaskan dari pola, bukan hafalan. Pola perkalian berulang menjadi variasi/pengayaan; rumus deret geometri, barisan tak hingga, limit, dan sigma formal bukan target inti.

**Contoh resmi TKA yang relevan:** portal menampilkan No. 16 berupa pola titik segitiga dengan pertanyaan pola ke-6 (PG, kunci 21), serta No. 17 berupa potongan papan 240 cm yang setiap potongan berikutnya 12 cm lebih pendek, sebanyak 9 potongan (PGK Kategori; kunci Salah–Benar–Benar). Latihan 13 merupakan adaptasi Les Cadas dari pola titik No. 16 (jumlah titik 1, 3, 6, 10, 15, …); angka dan penyajiannya disusun ulang sebagai deret jumlah titik, bukan salinan soal resmi.

**Catatan sumber HTML (dikoreksi pada revisi 2.0):** catatan versi 1.0 yang menyebut bagian 2.6 "hanya judul tanpa uraian" **keliru**. Pemeriksaan ulang HTML sumber menemukan bagian "2.6 Barisan Bilangan" yang memuat: definisi barisan dan suku; barisan aritmetika (contoh 2, 5, 8, 11, 14) dan geometri (contoh 3, 6, 12, 24); rumus suku ke-n (Uₙ = a + (n−1)b dan Uₙ = a × r^(n−1)); analogi tangga; serta tiga soal kerja — suku ke-10 dari 3, 7, 11, 15 adalah 39; suku ke-6 dari 2, 6, 18, 54 adalah 486; dan 55 pada barisan 5, 10, 15, 20 adalah suku ke-11 (ketiganya dihitung ulang dan benar). Adopsi pada unit ini: analogi tangga (naskah guru), tipe soal "mencari posisi dari nilai suku" (Contoh 5, adaptasi berlabel), dan penyetaraan notasi Uₙ/a/b dengan aₙ/a₁/d. Cakupan geometri HTML tidak dijadikan inti karena matriks TKA menetapkan barisan/deret berhingga bilangan dan deret (penjumlahan suku) memang tidak diuraikan pada HTML.

## 2. Tujuan belajar

Siswa dapat:
1. mengenali pola pada susunan benda dan barisan bilangan;
2. menjelaskan aturan perubahan pola dan apa yang bertambah dari satu posisi ke posisi berikutnya;
3. menentukan suku berikutnya dan suku pada posisi tertentu;
4. membedakan barisan dan deret;
5. menentukan beda tetap pada barisan aritmetika sederhana, termasuk beda negatif;
6. menentukan posisi suku dari nilai yang diketahui (masalah balik) dan memeriksa apakah suatu nilai termasuk barisan;
7. menghitung jumlah suku berhingga melalui penjumlahan langsung, pengelompokan, atau pasangan suku ujung;
8. menganalisis pola dengan beda berubah melalui selisih tingkat berikutnya;
9. memeriksa apakah informasi cukup untuk menentukan satu aturan pola dan menyatakan asumsi bila tidak.

**Janji belajar:** barisan adalah daftar nilai berurutan; deret adalah penjumlahan nilai-nilai dalam barisan.

## 3. Prasyarat dan diagnostik masuk adaptif

Prasyarat adalah bantuan sesuai kebutuhan, bukan kewajiban semua siswa. Lima baris berikut setara 8–10 butir singkat (keputusan desain internal). Gunakan bukti penguasaan sebelumnya bila masih sepadan; kelompokkan hasil per kompetensi, bukan satu skor total.

| Prasyarat | Tingkat | Mengapa dibutuhkan | Butir diagnostik | Bukti siap | Miskonsepsi yang dideteksi | Jalur bila belum siap | Butir paralel (retest) |
|---|---|---|---|---|---|---|---|
| P0 operasi bilangan bulat | Wajib | Menghitung selisih antar suku dan jumlah deret, termasuk barisan menurun yang melintasi nol | Hitung −3+9 dan 5−12 | 6 dan −7 dengan alasan tanda | Tanda hasil diacak; pengurangan bilangan kecil dari besar dianggap mustahil | Unit P0: garis bilangan dan operasi bertanda | −8+15; 9−15 |
| P2 urutan operasi | Wajib | Menghitung a₁+(n−1)d dengan urutan benar | Hitung 5+(6−1)×4 | 25; kurung dan kali dikerjakan dahulu | Selalu dari kiri ke kanan sehingga (n−1)d salah | Micro-lesson prioritas operasi | 7+(5−1)×3 |
| P3 variabel/substitusi | Wajib | Membaca rumus suku ke-n dan menyusun persamaan pada masalah balik | Jika n=3, hitung 2n+1 | 7; n diganti nilainya | n dianggap tanda kali; variabel dianggap bukan bilangan | SMP 2.4 Bentuk Aljabar / micro-lesson variabel | Jika n=4, hitung n+2 |
| P6 pola dan generalisasi | Wajib | Melihat aturan perubahan, termasuk menurun | Tentukan beda 2, 5, 8, 11 | +3 dengan menuliskan selisih antar suku | Cukup melihat satu selisih; beda dianggap harus positif | Micro-lesson pola: tandai perubahan antar suku | Tentukan beda 7, 4, 1, −2 |
| Penomoran posisi suku | Wajib | Memahami notasi suku ke-n | Pada 4, 7, 10, sebut suku ke-2 | 7; posisi dihitung dari 1 | Posisi dihitung dari 0; aₙ dibaca a dikali n | Latihan memberi nomor posisi di atas barisan | Suku ke-3 dari 2, 6, 10, 14 |

**Jalur adaptif:**
- **SIAP:** seluruh prasyarat kritis terkonfirmasi; langsung masuk pola konkret.
- **HAMPIR SIAP:** satu celah lokal; micro-lesson, satu contoh terbimbing, lalu butir paralel.
- **PERLU PEMATANGAN:** remediasi hanya pada prasyarat yang gagal, lalu retest paralel; setelah lulus, kembali ke materi inti tanpa mengulang unit lain.

Retest paralel tersedia pada kolom terakhir. Siswa tidak wajib mengulang seluruh unit P0–P6 karena satu celah; keputusan dibaca per baris prasyarat, dan kesalahan prasyarat kritis ditindaklanjuti meskipun keseluruhan benar.

## Alur Three-Step Solutive Learning

**DITANYAKAN:** satu suku berikutnya? suku pada posisi tertentu? posisi dari nilai yang diketahui? jumlah beberapa suku (deret)? atau memeriksa aturan/asumsi pola?
**DIKETAHUI:** daftar suku atau susunan benda yang tersedia; beda atau aturan perubahan (bila belum, hitung selisih antar suku); berapa suku yang diminta; satuan benda (kursi, batang, rupiah).
**TIGA LANGKAH DASAR:** (1) **Siapkan** — tulis posisi dan suku pada tabel, hitung selisih antar suku, tentukan apakah beda tetap; (2) **Kerjakan** — lanjutkan pola, gunakan aₙ = a₁+(n−1)d setelah beda tetap terbukti, atau jumlahkan deret; (3) **Selesaikan** — nyatakan jawaban dengan satuan, lalu cek dengan menulis beberapa suku awal atau menghitung ulang dengan cara lain.
**GERBANG PASS:** bedakan barisan dan deret, suku dan jumlah, posisi dan nilai; gunakan rumus hanya setelah beda tetap; hitung jumlah dengan cara sah; nyatakan asumsi bila pola belum tentu.
**TIGA LANGKAH CEPAT setelah PASS:** (1) selisih berurutan untuk mengenali jenis pola; (2) tabel posisi-suku untuk posisi jauh; (3) pasangan suku ujung untuk deret aritmetika — selalu dengan syarat, kontra-contoh, dan cek.
**TRANSFER:** konteks nyata (kursi, tabungan, ubin), pola buatan sendiri, pola beda berubah, dan penilaian kecukupan informasi.

## 4. Memahami barisan dan deret

### 4.1 Barisan, suku, dan posisi

Barisan adalah daftar bilangan yang ditulis berurutan menurut posisi. Contoh: 3, 6, 9, 12, 15. Setiap bilangan disebut **suku**. Suku pertama ditulis a₁, suku kedua a₂, dan seterusnya.

Nomor posisi disebut n dan dimulai dari 1, 2, 3, … (bilangan asli). Jadi a₅ berarti suku pada posisi kelima — bukan lima dikali a, dan bukan otomatis bernilai 5.

Tabel posisi-suku membuat hubungan ini terlihat:

| Posisi n | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Suku aₙ | 3 | 6 | 9 | 12 | 15 |

### 4.2 Pola susunan benda: dari konkret ke barisan

Pola barisan sering muncul dari susunan benda. Contoh: persegi dibuat dari batang korek.

- 1 persegi memakai 4 batang;
- 2 persegi berdampingan memakai 7 batang;
- 3 persegi berdampingan memakai 10 batang.

Apa yang bertambah? Setiap persegi baru hanya menambah **3 batang**, karena satu sisinya sudah tersedia dari persegi sebelumnya (sisi yang bersama tidak dihitung dua kali). Jumlah benda bukan ditebak dari gambar — dihitung dari apa yang bertambah:

| Banyak persegi n | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Banyak batang aₙ | 4 | 7 | 10 | 13 |

Daftar batang 4, 7, 10, 13, … adalah barisan dengan beda tetap 3; aturannya aₙ = 4+(n−1)×3. Cek: n=1 memberi 4, n=2 memberi 7, n=3 memberi 10 — cocok dengan gambar.

### 4.3 Aturan perubahan dan beda tetap

Aturan menjelaskan bagaimana suku dibentuk atau berubah. Untuk 3, 6, 9, 12, setiap suku bertambah 3; bilangan 3 adalah **beda tetap** (d = 3).

Periksa selisih antar suku berurutan:
- 6−3 = 3
- 9−6 = 3
- 12−9 = 3

Jika **semua** selisihnya tetap (periksa minimal dua–tiga selisih), barisan disebut **aritmetika**. Jika selisih tidak tetap, jangan menyebut aritmetika dan jangan memakai rumus suku aritmetika.

### 4.4 Suku ke-n barisan aritmetika

Untuk barisan aritmetika, suku pada posisi n:

aₙ = a₁ + (n−1)d

Makna: n posisi suku yang dicari; a₁ suku pertama; d beda tetap. Contoh: 4, 7, 10, 13, … memiliki a₁=4 dan d=3, sehingga suku ke-6 = 4+(6−1)×3 = 19.

Rumus hanya digunakan **setelah** beda tetap dikenali; rumus ini sendiri hanya penulisan ringkas dari "mulai dari a₁, tambahkan d sebanyak n−1 kali". Jangan memasukkan n sebagai nilai suku.

Catatan notasi: beberapa buku — termasuk HTML sumber — menulis Uₙ = a + (n−1)b dengan b sebagai beda. Notasi itu setara dengan aₙ = a₁+(n−1)d; hurufnya berbeda, maknanya sama.

### 4.5 Mencari posisi dari nilai suku (masalah balik)

Kadang nilai suku diketahui dan posisinya yang dicari. Contoh (adaptasi soal HTML sumber): pada barisan 5, 10, 15, 20, …, angka 55 berada pada suku ke-berapa?

Tulis aₙ = a₁+(n−1)d dengan aₙ = 55: 55 = 5+(n−1)×5. Maka 50 = (n−1)×5, sehingga n−1 = 10 dan n = 11. Cek: suku ke-11 = 5+10×5 = 55. Benar.

Syarat penting: n harus bilangan bulat positif. Jika (nilai − a₁) tidak habis dibagi d, nilai itu **bukan** suku barisan — misalnya 42 pada barisan 5, 10, 15, 20, …: (42−5)/5 = 7,4, bukan bulat, jadi 42 tidak pernah muncul pada barisan itu.

### 4.6 Deret berhingga

Deret adalah penjumlahan suku-suku barisan. Jika barisannya 2, 4, 6, 8, deret empat sukunya adalah 2+4+6+8 = 20.

Jumlah n suku pertama ditulis Sₙ. Jangan tertukar:
- aₙ = nilai **satu** suku pada posisi n;
- Sₙ = **jumlah** suku pertama sampai suku ke-n.

### 4.7 Pasangan suku ujung untuk deret aritmetika

Pada deret aritmetika berhingga, suku pertama dan terakhir berjumlah sama dengan suku kedua dan kedua-terakhir, dan seterusnya.

**n genap** — 3+7+11+15+19+23: (3+23) = 26, (7+19) = 26, (11+15) = 26. Ada n/2 pasangan bernilai sama, sehingga Sₙ = n(a₁+aₙ)/2 = 6×26/2 = 78.

**n ganjil** — 2+4+6+8+10: pasangan (2+10) = 12 dan (4+8) = 12 menyisakan suku tengah 6. Perhatikan bahwa suku tengah tepat sama dengan rata-rata suku pertama dan terakhir: (2+10)/2 = 6. Jadi S₅ = 2 pasangan × 12 + 6 = 30, dan rumus tetap berlaku: S₅ = 5×(2+10)/2 = 5×6 = 30. Suku tengah "berpasangan dengan dirinya sendiri" dalam pandangan rata-rata.

Alasan umumnya (cara Gauss): jumlahkan deret dengan salinannya yang terbalik. Setiap kolom vertikal bernilai a₁+aₙ, ada n kolom, dan hasilnya dua kali Sₙ — karena itu Sₙ = n(a₁+aₙ)/2. Untuk jumlah suku sedikit, penjumlahan langsung sama sahnya dan sering lebih transparan.

### 4.8 Pola dengan beda berubah: selisih tingkat berikutnya

Barisan 1, 3, 7, 13, 21 tidak aritmetika: selisih tingkat pertamanya 2, 4, 6, 8 — bertambah. Selisih tingkat keduanya 4−2 = 2, 6−4 = 2, 8−6 = 2 — tetap. Dengan asumsi pola selisih ini berlanjut, selisih tingkat pertama berikutnya 10, sehingga suku berikutnya 21+10 = 31.

Jika selisih tingkat kedua juga tidak tetap, periksa tingkat berikutnya atau nyatakan bahwa data belum cukup untuk menentukan satu aturan.

### 4.9 Pola tidak selalu unik

Beberapa suku awal tidak selalu menentukan satu aturan untuk semua kelanjutan. Contoh 2, 4, 6 dilanjutkan 8 bila aturannya "tambah 2"; aturan lain — misalnya "tambah 2 tiga kali, lalu tambah 100" — cocok dengan data yang sama tetapi memberi suku ke-4 = 106. Dalam soal sekolah, gunakan pola paling sederhana yang konsisten dengan seluruh informasi dan **nyatakan asumsi** bila diminta kelanjutan.

### 4.10 Domain dan satuan

Posisi n selalu bilangan asli (1, 2, 3, …) — tidak ada posisi ke-0. Nilai suku boleh bilangan bulat, pecahan, desimal, atau negatif. Pada konteks jumlah benda (kursi, batang, ubin), nilai suku adalah bilangan cacah sesuai cerita; tabungan dalam rupiah mengikuti satuan uang.

### 4.11 Spesifikasi visual dan representasi

Aset visual terpisah belum diproduksi; guru menggambar tiga representasi berikut (spesifikasi anti-ambigu):

1. **Tabel posisi-suku** dua baris seperti pada §4.1 — baris atas posisi n, baris bawah suku aₙ; gunakan untuk setiap pembahasan posisi agar siswa tidak menukar posisi dan nilai.
2. **Deretan persegi batang korek** yang bertambah satu persegi ke kanan (§4.2): gambar 1, 2, lalu 3 persegi berdampingan; arsir sisi bersama pada setiap persegi baru agar terlihat mengapa hanya 3 batang yang ditambahkan. Jangan memakai persegi yang menumpuk atau tidak sejajar.
3. **Pita pasangan ujung**: tulis deret 3+7+11+15+19+23 pada satu baris; hubungkan 3 dengan 23, 7 dengan 19, 11 dengan 15 dengan kurung di bawah baris; beri label "26" pada tiap kurung. Untuk n ganjil (2+4+6+8+10), lingkari suku tengah dan tulis "tengah = (2+10)/2 = 6".

## 5. Naskah guru dan pertanyaan pemandu

"Perhatikan urutan bilangan atau susunan benda. Barisan itu seperti tangga: barisan aritmetika adalah tangga yang tinggi setiap anak tangganya sama, sehingga dari satu anak tangga kita tahu semua anak tangga berikutnya (analogi diadopsi dari HTML sumber). Jangan langsung menebak angka berikutnya. Cari apa yang berubah dari satu posisi ke posisi berikutnya. Setelah aturan jelas, kita bisa menentukan suku tertentu. Jika semua suku diminta dijumlahkan, itulah deret."

Pertanyaan pemandu, respons yang diharapkan, dan respons korektif:
- **Apa yang berubah dari suku pertama ke suku kedua?** Diharapkan: selisih kedua suku, misalnya 6−3 = 3. Bila salah: minta siswa menulis tanda kurung antar suku dan menghitung selisihnya satu per satu.
- **Apakah perubahan itu tetap?** Diharapkan: ya bila semua selisih sama; periksa minimal dua–tiga selisih. Bila salah: tunjukkan 2, 5, 9, 14 yang selisihnya 3 lalu 4.
- **Apa arti posisi ke-5?** Diharapkan: suku kelima dalam urutan, ditulis a₅, nilainya dihitung dari aturan. Bila salah: gunakan tabel posisi-suku dan minta siswa menunjuk kolom kelima.
- **Apakah soal meminta satu suku atau jumlah beberapa suku?** Diharapkan: membedakan aₙ dari Sₙ. Bila salah: tulis kedua notasi berdampingan dan tanyakan "yang diminta satu nilai atau total?"
- **Bagaimana memeriksa rumus dengan menulis beberapa suku awal?** Diharapkan: substitusi n = 1, 2, 3 ke rumus dan cocokkan dengan barisan. Bila salah: kerjakan bersama untuk n = 1 dan n = 2.
- **Apakah data yang diberikan cukup untuk menentukan satu aturan?** Diharapkan: data terbatas dapat cocok dengan lebih dari satu aturan; kelanjutan selalu memakai asumsi pola paling sederhana. Bila salah: berikan contoh 2, 4, 6 yang dapat dilanjutkan 8 atau 106 dengan aturan berbeda.

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Pola susunan benda menjadi barisan (konkret → tabel → aturan)

**DITANYAKAN:** berapa batang korek untuk 10 persegi berdampingan?  
**DIKETAHUI:** 1 persegi = 4 batang; setiap persegi baru menambah 3 batang (satu sisi sudah ada).

1. **Siapkan:** buat tabel posisi-suku dari susunan benda: 4, 7, 10, 13, …
2. **Kerjakan:** beda tetap d = 3 dengan a₁ = 4, sehingga a₁₀ = 4+(10−1)×3 = 4+27 = 31.
3. **Selesaikan:** 10 persegi memakai 31 batang.

**Cek:** aturan aₙ = 4+(n−1)×3 memberi 4, 7, 10 untuk n = 1, 2, 3 — cocok dengan gambar.

### Contoh 2 — Melanjutkan pola bertambah tetap

**DITANYAKAN:** tentukan dua suku berikutnya dari 3, 5, 7, 9, …  
**DIKETAHUI:** daftar empat suku pertama.

1. **Siapkan:** hitung selisih antar suku.
2. **Kerjakan:** 5−3 = 2; 7−5 = 2; 9−7 = 2. Tambahkan 2 dua kali: 11, 13.
3. **Selesaikan:** dua suku berikutnya adalah 11 dan 13.

**Cek:** 9+2 = 11 dan 11+2 = 13.

### Contoh 3 — Menentukan suku pada posisi tertentu

**DITANYAKAN:** tentukan suku ke-8 dari 5, 9, 13, 17, …  
**DIKETAHUI:** a₁ = 5 dan beda d = 4 (selisih tetap).

1. **Siapkan:** gunakan rumus suku ke-n karena beda tetap sudah terbukti.
2. **Kerjakan:** a₈ = 5+(8−1)×4 = 5+28 = 33.
3. **Selesaikan:** suku ke-8 adalah 33.

**Cek:** daftar sukunya 5, 9, 13, 17, 21, 25, 29, 33 — posisi ke-8 bernilai 33.

### Contoh 4 — Barisan menurun

**DITANYAKAN:** tentukan suku ke-7 dari 30, 25, 20, 15, …  
**DIKETAHUI:** setiap suku berkurang 5, sehingga d = −5.

1. **Siapkan:** identifikasi a₁ = 30 dan d = −5; beda negatif sah.
2. **Kerjakan:** a₇ = 30+(7−1)(−5) = 30−30 = 0.
3. **Selesaikan:** suku ke-7 adalah 0.

**Cek:** 30, 25, 20, 15, 10, 5, 0 — suku ketujuh memang 0.

### Contoh 5 — Mencari posisi dari nilai suku (masalah balik; adaptasi soal HTML sumber)

**DITANYAKAN:** pada barisan 5, 10, 15, 20, …, angka 55 adalah suku ke-berapa?  
**DIKETAHUI:** a₁ = 5, d = 5, dan nilai suku aₙ = 55.

1. **Siapkan:** tulis rumus suku ke-n dengan nilai yang diketahui.
2. **Kerjakan:** 55 = 5+(n−1)×5 → 50 = (n−1)×5 → n−1 = 10 → n = 11.
3. **Selesaikan:** 55 adalah suku ke-11; n bulat positif sehingga sah.

**Cek:** a₁₁ = 5+10×5 = 55. Benar.

### Contoh 6 — Menjumlahkan deret dengan cara langsung

**DITANYAKAN:** tentukan jumlah 2+4+6+8+10.  
**DIKETAHUI:** lima suku pertama barisan bilangan genap.

1. **Siapkan:** jumlahkan semua suku karena jumlahnya sedikit.
2. **Kerjakan:** 2+4+6+8+10 = 30.
3. **Selesaikan:** S₅ = 30.

**Cek:** kelompokkan (2+8)+(4+6)+10 = 10+10+10 = 30.

### Contoh 7 — Pasangan suku ujung

**DITANYAKAN:** hitung jumlah 3+7+11+15+19+23.  
**DIKETAHUI:** enam suku barisan aritmetika dengan a₁ = 3, a₆ = 23, d = 4.

1. **Siapkan:** pasangkan suku pertama dengan terakhir, kedua dengan kedua-terakhir, dan seterusnya.
2. **Kerjakan:** (3+23)+(7+19)+(11+15) = 26+26+26 = 78. Dengan rumus: S₆ = 6(3+23)/2 = 78.
3. **Selesaikan:** jumlah enam suku adalah 78.

**Cek:** penjumlahan langsung 3+7+11+15+19+23 = 78.

### Contoh 8 — Pola dengan beda yang berubah

**DITANYAKAN:** prediksi suku berikutnya dari 1, 3, 7, 13, 21, …  
**DIKETAHUI:** selisih berturut-turut 2, 4, 6, 8.

1. **Siapkan:** periksa selisih antar suku; beda tidak tetap, jangan pakai rumus aritmetika.
2. **Kerjakan:** selisih tingkat kedua tetap 2, sehingga selisih berikutnya diprediksi 10; 21+10 = 31.
3. **Selesaikan:** berdasarkan asumsi pola selisih genap berurutan, prediksi suku berikutnya 31.

**Cek:** selisihnya menjadi 2, 4, 6, 8, 10. Prediksi memakai asumsi; beberapa suku awal tanpa aturan tambahan tidak menentukan kelanjutan yang unik.

## 7. Strategi cepat setelah PASS

| Strategi | Dasar matematis dan syarat | Alternatif | Batas/kontra-contoh | Pemeriksaan |
|---|---|---|---|---|
| Selisih berurutan | Beda d = selisih dua suku berurutan; aritmetika hanya bila **semua** selisih tetap | Bandingkan dengan aturan perkalian (bagi suku berurutan) bila selisih tidak tetap | 2, 5, 9, 14 selisihnya 3, 4, 5 — bukan aritmetika | Hitung minimal dua–tiga selisih |
| Tabel posisi-suku | Memasangkan n dengan aₙ secara eksplisit | Daftar suku dengan nomor di atasnya | Salah bila posisi dan nilai tertukar (a₅ ≠ 5) | Uji n = 1, 2, 3 pada tabel |
| Rumus suku ke-n aₙ = a₁+(n−1)d | Penulisan ringkas "tambah d sebanyak n−1 kali"; hanya setelah beda tetap terbukti | Melanjutkan suku satu per satu untuk n kecil | Tak berlaku untuk barisan geometri (2, 4, 8, 16) atau beda berubah (1, 3, 7, 13) | Substitusi n = 1, 2 ke rumus dan cocokkan suku awal |
| Pasangan suku ujung Sₙ = n(a₁+aₙ)/2 | Tiap pasangan (luar→dalam) bernilai a₁+aₙ; suku tengah = rata-rata; dasar: penjumlahan deret dengan salinan terbalik (§4.7) | Penjumlahan langsung untuk n kecil; pengelompokan bebas | Hanya deret **aritmetika** berhingga: 2+4+8+16 = 30, tetapi 4(2+16)/2 = 36 — salah karena geometri | Bandingkan dengan jumlah langsung atau kelompokan |

**Head-to-head pada deret yang sama — 3+7+11+15+19+23:**
- Langsung: 3+7=10; +11=21; +15=36; +19=55; +23=78 → 5 penjumlahan.
- Pengelompokan ujung: (3+23), (7+19), (11+15), lalu 26+26+26 → 5 operasi.
- Rumus: (3+23)=26; 6×26=156; 156/2=78 → 3 operasi.

Ketiganya benar dan menghasilkan 78. Rumus memakai operasi paling sedikit pada deret ini; penjumlahan langsung paling transparan untuk sedikit suku; pengelompokan memperlihatkan mengapa rumus bekerja. Ini perbandingan efisiensi struktural (jumlah operasi) pada soal yang sama — bukan klaim kecepatan empiris untuk semua siswa.

**Kontra-contoh:** 2, 5, 9, 14 memiliki selisih 3, 4, 5 — beda tidak tetap. Jangan memakai rumus aritmetika. Periksa selisih tingkat berikutnya atau nyatakan asumsi pola yang dipakai.

## 8. Latihan bertingkat

Semua butir adalah simulasi/adaptasi Les Cadas, bukan soal resmi TKA.

### A. Fondasi
1. Tentukan dua suku berikutnya: 2, 4, 6, 8, …
2. Tentukan suku berikutnya: 15, 12, 9, 6, …
3. Tentukan suku ke-6: 3, 6, 9, 12, …
4. Tentukan suku ke-8: 7, 11, 15, 19, …
5. Tentukan suku berikutnya: 20, 18, 16, 14, …
6. Jelaskan perbedaan suku ke-5 dan jumlah lima suku pertama.
7. Tentukan suku ke-5: 1/2, 1, 3/2, 2, …
8. Tentukan suku ke-7: 8, 5, 2, −1, …

### B. Aplikasi
9. Barisan 4, 7, 10, 13, … tentukan suku ke-10.
10. Hitung jumlah empat suku: 2+5+8+11.
11. Barisan 6, 10, 14, 18, … tentukan suku ke-7.
12. Hitung jumlah empat suku: 30+25+20+15.
13. (Adaptasi pola titik pada contoh resmi TKA No. 16.) Pola titik membentuk jumlah 1, 3, 6, 10, 15, … Prediksi suku ke-6 dengan memeriksa pertambahannya.
14. Barisan 2, 4, 8, 16, … tentukan suku berikutnya dan sebutkan aturan yang digunakan.
15. Hitung deret berhingga 5+10+15+20.
16. Hitung jumlah lima bilangan ganjil pertama: 1+3+5+7+9.
17. Pada barisan 6, 11, 16, 21, …, nilai 71 muncul sebagai suku ke-berapa?
18. Pada pola persegi batang korek (4, 7, 10, 13, … batang), berapa batang untuk 8 persegi?

### C. Penalaran dan transfer
19. Barisan 2, 5, 10, 17, … memiliki selisih 3, 5, 7. Dengan asumsi selisih berikutnya bertambah 2, tentukan suku berikutnya.
20. Seorang siswa menyatakan suku berikutnya dari 4, 7, 10, 13 pasti 16. Jelaskan asumsi yang digunakan dan mengapa data terbatas dapat memiliki aturan lain.
21. Hitung jumlah delapan suku pertama barisan 2, 4, 6, 8, …
22. Buat barisan berhingga enam suku dengan beda tetap negatif. Tulis deretnya dan hitung jumlah keenam suku.
23. Apakah 42 termasuk barisan 5, 10, 15, 20, …? Jelaskan tanpa menulis barisan sampai jauh.
24. Barisan 1, 4, 9, 16, 25, … bukan barisan aritmetika. Periksa selisihnya, gunakan selisih tingkat kedua untuk memprediksi suku ke-6, dan jelaskan mengapa rumus aritmetika tidak boleh dipakai.

### D. Simulasi format TKA (PG/PGK)

25. (PG) Suku ke-12 dari barisan 7, 11, 15, … adalah …  
    A. 47   B. 51   C. 55   D. 59
26. (PG) Jumlah 4+9+14+19+24 adalah …  
    A. 70   B. 24   C. 140   D. 46
27. (PG) Barisan 3, 6, 12, 24, … mengikuti pola …  
    A. beda tetap 3   B. beda tetap 6   C. dikalikan 2 setiap langkah   D. bilangan kuadrat
28. (PGK — pilih semua yang benar) Untuk barisan 2, 4, 6, 8, …:  
    (1) suku ke-10 adalah 20;  
    (2) jumlah sepuluh suku pertama adalah 200;  
    (3) 30 muncul sebagai suku ke-15;  
    (4) barisan ini aritmetika dengan beda 2;  
    (5) 25 muncul pada barisan ini.

## 9. Kunci dan pembahasan

**Fondasi (1–8)**

1. 10 dan 12; beda tetap +2.
2. 3; beda tetap −3.
3. a₆ = 3+(6−1)×3 = 18.
4. a₈ = 7+(8−1)×4 = 35.
5. 12; berkurang 2.
6. Suku ke-5 (a₅) adalah satu nilai pada posisi kelima; jumlah lima suku pertama (S₅) adalah a₁+a₂+a₃+a₄+a₅.
7. Beda 1/2; a₅ = 2+1/2 = 5/2.
8. Beda −3; a₇ = 8+(7−1)(−3) = 8−18 = −10. Barisan: 8, 5, 2, −1, −4, −7, −10.

**Aplikasi (9–18)**

9. a₁₀ = 4+(10−1)×3 = 31.
10. 2+5+8+11 = 26.
11. a₇ = 6+(7−1)×4 = 30.
12. 30+25+20+15 = 90; kelompokkan (30+15)+(25+20) = 45+45 = 90.
13. Selisihnya +2, +3, +4, +5; berikutnya diprediksi +6, sehingga suku ke-6 = 15+6 = 21.
14. 32, dengan aturan setiap suku dikali 2. Ini pola perkalian berulang; rumus aritmetika tidak berlaku dan rumus deret geometri tidak dibutuhkan untuk sekadar melanjutkan.
15. 5+10+15+20 = 50; pasangan ujung: 4(5+20)/2 = 50.
16. 1+3+5+7+9 = 25; pasangan (1+9)+(3+7)+5 = 10+10+5 = 25.
17. 71 = 6+(n−1)×5 → 65 = (n−1)×5 → n−1 = 13 → n = 14. Cek: a₁₄ = 6+13×5 = 71.
18. a₈ = 4+(8−1)×3 = 25 batang (aturan 3n+1).

**Penalaran dan transfer (19–24)**

19. Selisih berikutnya 9; suku berikutnya 17+9 = 26.
20. Asumsinya beda tetap +3. Aturan lain juga cocok dengan empat suku awal tetapi memberi suku kelima berbeda — misalnya +3 pada tiga perubahan pertama lalu +4 memberi 17. Tanpa keterangan aturan, 16 adalah kelanjutan paling sederhana berdasarkan beda tetap, bukan satu-satunya kemungkinan logis.
21. a₈ = 2+(8−1)×2 = 16; S₈ = 8(2+16)/2 = 72.
22. Jawaban bervariasi. Contoh 20, 18, 16, 14, 12, 10 (d = −2); deretnya 20+18+16+14+12+10 = 90; cek 6(20+10)/2 = 90.
23. Bukan. Jika 42 = 5+(n−1)×5, maka (42−5)/5 = 7,4 — bukan bilangan bulat, jadi tidak ada posisi n yang sah.
24. Selisih tingkat pertama 3, 5, 7, 9 (tidak tetap — karena itu rumus aritmetika tidak boleh dipakai); selisih tingkat kedua 2, 2, 2 tetap, sehingga selisih berikutnya 11 dan suku ke-6 = 25+11 = 36 (= 6²).

**Simulasi format TKA (25–28)**

25. **B.** a₁₂ = 7+(12−1)×4 = 51. Pengecoh: A 47 = 7+10×4 (salah hitung n−1 sebagai 10); C 55 = 7+12×4 (memakai n, bukan n−1); D 59 = 7+13×4 (kelebihan satu langkah).
26. **A.** S₅ = 5(4+24)/2 = 70; langsung: 4+9+14+19+24 = 70. Pengecoh: B 24 — hanya suku terakhir (menukar aₙ dengan Sₙ); C 140 = 5×28 — lalu membagi dua; D 46 — jumlah empat suku pertama saja.
27. **C.** 3→6→12→24 masing-masing dikalikan 2, sehingga suku berikutnya 48. Pengecoh: A — selisih dua suku pertama memang 3, tetapi 6→12 adalah +6 (menyimpulkan beda tetap dari satu selisih); B — menyamar sebagai "beda" dari selisih kedua; D — 3, 6, 12, 24 bukan barisan kuadrat.
28. **(1), (3), (4).** (1) a₁₀ = 2+9×2 = 20; (3) 30 = 2+2(n−1) → n = 15; (4) semua selisih 2. Yang salah: (2) S₁₀ = 10(2+20)/2 = 110, bukan 200 (200 berasal dari 10×20 — menukar aₙ dengan Sₙ); (5) 25 ganjil, sedangkan semua suku barisan genap; (25−2)/2 = 11,5 bukan bulat.

**Transfer (T1–T4 — butir pada bagian 14)**

- **T1.** a₁ = 12, d = 3. a₈ = 12+7×3 = 33 kursi; S₈ = 8(12+33)/2 = 180 kursi. Cek daftar baris: 12, 15, 18, 21, 24, 27, 30, 33 — jumlahnya 180.
- **T2.** a₁ = 10.000, d = 5.000. a₆ = 10.000+5×5.000 = Rp35.000; S₆ = 6(10.000+35.000)/2 = Rp135.000.
- **T3.** Selisih 3, 5, 7; dengan asumsi bertambah 2, selisih berikutnya 9, sehingga suku kelima = 19+9 = 28. Prediksi bergantung pada asumsi; tanpa asumsi, data empat suku tidak menentukan satu kelanjutan unik.
- **T4.** Jawaban bervariasi. Contoh: 2, 5, 8, 11, 14 (d = 3); suku ke-5 = 14; deret 2+5+8+11+14 = 40; cek 5(2+14)/2 = 40.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Suku ke-n sama dengan jumlah n suku | Nilai satu posisi berbeda dari total beberapa posisi | Tulis aₙ dan Sₙ berdampingan pada satu contoh |
| Beda dihitung dari suku pertama saja | Beda adalah perubahan antar suku berurutan | Tulis selisih setiap pasangan |
| Menyimpulkan aritmetika dari satu selisih | Satu selisih bisa kebetulan sama | Periksa minimal dua–tiga selisih; uji 2, 5, 9, 14 |
| n adalah nilai suku | n menunjukkan posisi, bukan nilai | Beri nomor posisi di atas barisan; gunakan tabel posisi-suku |
| aₙ dibaca "a dikali n" | Notasi posisi bukan perkalian | Tulis aₙ dengan n kecil di bawah; uji n = 1 |
| Semua pola adalah aritmetika | Tidak semua beda tetap (ada perkalian berulang, beda berubah) | Bandingkan 3, 6, 9 dengan 2, 4, 8 |
| Rumus dipakai sebelum pola terbukti | Asumsi beda tetap mungkin salah | Uji tiga atau lebih selisih sebelum memakai rumus |
| Masalah balik ditebak tanpa persamaan | Posisi harus dihitung, bukan ditebak | Susun aₙ = a₁+(n−1)d dengan nilai diketahui, selesaikan n, cek n bulat positif |
| Jumlah deret sama dengan suku terakhir | Deret menjumlahkan semua suku yang diminta | Tulis tanda tambah di antara suku |
| Rumus pasangan ujung diterapkan pada deret apa pun | Rumus itu khusus deret aritmetika berhingga | Uji 2+4+8+16 = 30 ≠ 4(2+16)/2 = 36 |
| Pola awal menentukan satu aturan unik | Banyak aturan dapat cocok pada data terbatas | Minta siswa menyatakan asumsi; contoh 2, 4, 6 → 8 atau 106 |
| Barisan menurun dianggap "tidak berpola" | Beda negatif adalah beda tetap yang sah | Gunakan garis bilangan mundur; contoh 30, 25, 20, 15 |

## 11. Batas kompleksitas

| Dimensi | TKA resmi | CP Fase D | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Objek | Barisan berhingga dan deret berhingga bilangan (eksplisit) | Pola susunan benda dan bilangan | 4–10 suku awal; posisi hingga n = 15 | Pola visual lebih kompleks; posisi lebih jauh |
| Nilai suku | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | Sesuai CP | Bilangan bulat kecil; variasi pecahan (d = 1/2) dan nilai negatif lintas nol | Desimal pada beda; nilai besar |
| Beda | Tidak ditetapkan secara eksplisit | — | Bilangan bulat −9…9, satu variasi 1/2 | Beda pecahan/desimal lain |
| Masalah balik (cari n) | Tidak diatur terpisah; termasuk penalaran pada barisan berhingga | Generalisasi pola | Nilai dan n bulat kecil; termasuk kasus "bukan suku" | Diskusi nilai bukan suku dengan pecahan |
| Deret/jumlah | Deret berhingga (eksplisit) | Penjumlahan dalam pemodelan pola | n ≤ 10; langsung, pengelompokan, pasangan ujung, rumus | Deret perkalian berulang kecil via penjumlahan langsung |
| Pola beda berubah | Tidak ditetapkan secara eksplisit | Memprediksi dan menggeneralisasi pola | Selisih tingkat pertama dan kedua sederhana | Pola rekursif lebih kompleks |
| Konteks | Tidak ditetapkan secara eksplisit | Konteks nyata | Kursi, tabungan, ubin, batang korek; jumlah benda bilangan cacah | Konteks gabungan |

Matriks TKA tidak menetapkan maksimum digit, jumlah suku, atau rumus wajib; batas pada kolom desain adalah keputusan internal, bukan batas resmi.

## 12. Kisi-kisi mini

| Indikator | Level kognitif | Bentuk | Butir |
|---|---|---|---|
| Mengenali suku, posisi, dan beda | Pemahaman | PG/PGK/isian | 1–6, 27, 28 |
| Pola susunan benda → barisan | Pemahaman/aplikasi | Isian/uraian | 13, 18, T4 |
| Menentukan suku ke-n (naik, menurun, pecahan) | Aplikasi | PG/isian | 3–4, 7–9, 11, 25 |
| Masalah balik posisi dan keanggotaan suku | Aplikasi/penalaran | Isian/PGK | 17, 23, 28 |
| Menghitung deret berhingga | Aplikasi | PG/uraian | 10, 12, 15–16, 21–22, 26 |
| Menganalisis pola beda berubah | Penalaran | PGK/uraian | 13, 19, 24, T3 |
| Mengevaluasi keunikan aturan/asumsi | Penalaran | Uraian | 20, 23, T3 |
| Memilih strategi hitung | Penalaran | PGK/uraian | 14, 16, T1–T2 |

## 13. GERBANG PASS

Siswa siap melanjutkan jika dapat:
- membedakan barisan dan deret serta suku ke-n (aₙ) dari jumlah n suku (Sₙ) — butir 6, 26, 28;
- mengenali suku dan nomor posisi melalui tabel posisi-suku — butir 1–6;
- menentukan beda dari beberapa suku berurutan, termasuk beda negatif — butir 2, 5, 8;
- menggunakan rumus suku ke-n hanya setelah beda tetap dibuktikan — butir 9, 11, 25;
- menyelesaikan masalah balik posisi dan memeriksa keanggotaan suku — butir 17, 23;
- menghitung jumlah suku berhingga dengan penjumlahan, pengelompokan, atau pasangan ujung — butir 10, 12, 15–16, 21–22;
- menjelaskan asumsi saat pola tidak menentukan satu kelanjutan unik — butir 19–20, 24, T3;
- menyelesaikan satu soal transfer dan memeriksa jawabannya — T1–T4.

Kesalahan mencampur suku dan jumlah, atau memakai rumus aritmetika pada beda yang tidak tetap, harus diremediasi meskipun skor total tinggi. Ambang ini kriteria desain internal, bukan standar resmi TKA.

## 14. TRANSFER

1. **Susunan kursi:** baris pertama memiliki 12 kursi. Setiap baris berikutnya bertambah 3 kursi. Tentukan jumlah kursi pada baris ke-8 dan total kursi pada delapan baris.
2. **Tabungan mingguan:** minggu pertama Rp10.000 dan setiap minggu bertambah Rp5.000. Tentukan setoran minggu ke-6 dan total setoran enam minggu.
3. **Pola ubin:** susunan ubin membentuk 4, 7, 12, 19, … Selisihnya 3, 5, 7. Dengan asumsi selisih bertambah 2, prediksi suku kelima dan jelaskan batas prediksi tersebut.
4. **Buat pola sendiri:** susun barisan berhingga 5 suku, tulis aturannya, tentukan suku ke-5, bentuk deretnya, dan hitung jumlahnya.

## 15. Riset pedagogi dan keputusan desain

- **IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*** (diperiksa langsung 31 Desember 2026): toolkit menerapkan tiga rekomendasi WWC — analisis soal terselesaikan, penggunaan struktur representasi, dan pemilihan strategi alternatif — serta mendorong pertanyaan tentang kuantitas dan perbandingan struktur. Dipakai untuk membenarkan tabel posisi-suku, analisis contoh dan kontra-contoh, serta perbandingan tiga cara menjumlah deret. Toolkit tidak membahas barisan secara khusus dan tidak diklaim demikian.
- **Minnesota STEM Teacher Center, standar 2.2.1 Patterns** (diverifikasi melalui halaman resmi 31 Desember 2026; halaman penuh tidak dapat diakses sesi ini): "recognize, create, describe, and use patterns and rules to solve real-world and mathematical problems" — mendukung urutan kenali → deskripsikan → aturan → pakai pada masalah.
- **Carnegie Learning, *Sequences* (Texas Algebra I, Module 1 Topic 2)** (diverifikasi melalui cuplikan resmi 31 Desember 2026; PDF tidak dapat diambil langsung): siswa bergerak "from recognizing patterns of numbers, letters, and shapes to identifying arithmetic and geometric sequences" — mendukung alur pola konkret/visual → daftar → tabel → identifikasi jenis barisan.
- **HTML sumber** (bagian 2.6 Barisan Bilangan): analogi tangga dan soal posisi-n diadopsi dengan label adaptasi; cakupan geometri HTML tidak dijadukan inti (lihat §1).

Keputusan desain:
- mulai dari pola konkret/susunan benda dan selisih, bukan rumus;
- tulis nomor posisi dan nilai suku pada tabel sebelum notasi simbolik;
- minta siswa memeriksa rumus dengan suku awal;
- bedakan suku ke-n dari jumlah n suku;
- masalah balik diberikan setelah rumus suku dipahami, sebagai jembatan ke persamaan sederhana (SMP 2.1);
- bandingkan penjumlahan langsung, pengelompokan, dan rumus pasangan pada deret yang sama;
- nyatakan asumsi saat pola belum unik.

Sumber pedagogi mendukung pilihan representasi dan urutan pengajaran; tidak ada klaim efektivitas empiris pada siswa Les Cadas.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk review 0–2 per dimensi (ketepatan matematis, kelengkapan langkah, efisiensi, jenjang, prasyarat, batas, cek, cakupan), maksimum 16.

| Strategi | Ketepatan | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Selisih berurutan | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Tabel posisi-suku | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Rumus suku ke-n | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |
| Pasangan suku ujung | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Valid matematis; layak desain |

Skor 14–16 menurut §27.3 berarti layak secara desain; ini bukan bukti efektivitas empiris. Dokumen ini memisahkan tingkat klaim: keempat strategi **valid secara matematis** (alasan dan syarat di §7) dan **layak secara desain** (desk review); tidak ada klaim "terbukti efektif pada siswa" karena belum ada pengukuran semacam itu dan itu bukan gerbang audit desain.

Pemetaan butir per strategi (protokol §27.6 — 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer):

| Strategi | 2 butir rutin | 2 butir variasi | 1 kontra/batas | 1 transfer |
|---|---|---|---|---|
| Selisih berurutan | Contoh 2; latihan 3 | Latihan 7 (beda pecahan); latihan 8 (menurun lintas nol) | Kontra-contoh 2, 5, 9, 14 (§7); latihan 24 | T3 (pola ubin dengan beda berubah) |
| Tabel posisi-suku | Contoh 1; Contoh 4 | Latihan 13 (pola titik); latihan 18 (pola batang) | Latihan 6 (posisi ≠ nilai; a₅ ≠ 5) | T4 (pola buatan sendiri) |
| Rumus suku ke-n | Latihan 9; latihan 11 | Latihan 4 (a₈); Contoh 4 (d negatif) | Latihan 14 (geometri) dan 24 (beda berubah) — rumus tak berlaku | T1–T2 (menentukan suku pada posisi jauh dalam konteks kursi/tabungan) |
| Pasangan suku ujung | Contoh 7; latihan 16 | Latihan 12 (menurun); latihan 22 (barisan buatan siswa) | 2+4+8+16 = 30 ≠ 4(2+16)/2 = 36 (deret geometri) | T1 (S₈ = 180) dan T2 (S₆ = 135.000) |

Pemetaan strategi telah diperbaiki agar setiap strategi memiliki butir transfer yang benar-benar berada pada bagian TRANSFER. Laporan audit eksternal menyatakan seluruh butir pemetaan dihitung ulang; pemeriksaan sesi repositori ini melakukan verifikasi matematis terarah. Head-to-head tiga metode pada deret yang sama beserta hitungan jumlah operasi tersedia pada §7.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | Matriks Pusmendik diperiksa langsung 31 Desember 2026 — "Barisan berhingga bilangan; Deret berhingga bilangan" (verbatim); CP Fase D pola benda/bilangan dicatat terpisah sebagai konteks; geometri formal, tak hingga, limit, sigma dikeluarkan dari inti |
| 2. Definisi dan notasi | PASS | Barisan, suku, posisi n, beda d, deret, aₙ vs Sₙ dibedakan konsisten; notasi buku lain (Uₙ, a, b) disetarakan; domain n bilangan asli dan konteks cacah dinyatakan (§4.10) |
| 3. Verifikasi matematika | PASS | 8 contoh, 28 latihan (termasuk 4 PG/PGK dengan analisis pengecoh), 4 transfer, seluruh butir diagnostik, dan tiga soal HTML. Laporan audit eksternal menyatakan 65 pemeriksaan (termasuk verifikasi ganda Sₙ langsung vs rumus) lulus; pemeriksaan sesi repositori ini bersifat terarah. |
| 4. Prasyarat | PASS | P0, P2, P3, P6, penomoran posisi — lima baris dengan tingkat wajib, miskonsepsi yang dideteksi, jalur remediasi berunit, dan butir paralel per baris (§3) |
| 5. Transisi representasi | PASS | Alur konkret (batang korek) → daftar → tabel posisi → aturan → deret (§4.2, Contoh 1, Alur Three-Step); naskah guru memuat respons diharapkan dan korektif |
| 6. Batas | PASS | Tabel §11 memisahkan TKA resmi (dengan frasa "tidak ditetapkan secara eksplisit" bila tak tertulis), CP, desain inti, pengayaan |
| 7. Strategi cepat | PASS | Empat strategi dengan dasar, syarat, alternatif, kontra-contoh, dan cek (§7); head-to-head tiga metode + hitungan operasi pada deret yang sama; tanpa klaim kecepatan empiris |
| 8. Riset pedagogi | PASS | Tiga sumber pedagogi dipakai proporsional dengan status pemeriksaan dicatat jujur (langsung vs cuplikan resmi vs tidak dapat diambil); tidak ada klaim efektivitas empiris |

### 16.3 Kartu audit 12 komponen §28.2

| Komponen | Status | Bukti |
|---|---|---|
| 1. Identitas/cakupan | PASS | SMP 2.6 Barisan dan Deret; inti TKA eksplisit; non-inti (geometri formal, tak hingga, sigma) dinyatakan |
| 2. Peta sumber | PASS | Empat lapisan dengan status pemeriksaan per sumber (§1, §15) |
| 3. Kelengkapan | PASS | Konsep, 8 contoh, 28 latihan berkunci, 4 transfer berkunci, strategi, miskonsepsi, kisi-kisi, PASS |
| 4. Definisi/notasi/domain | PASS | §4; domain posisi dan konteks cacah eksplisit (§4.10) |
| 5. Prosedur | PASS | Setiap contoh DITANYAKAN → DIKETAHUI → Siapkan → Kerjakan → Selesaikan → Cek, dengan jawaban antara |
| 6. Prasyarat/diagnostik | PASS | §3; lima prasyarat kritis dengan butir paralel dan rute adaptif |
| 7. Penjelasan siswa/guru | PASS | §5 dengan respons diharapkan dan respons korektif; analogi tangga berlabel |
| 8. Batas kompleksitas | PASS | §11; tiga lapis dipisah |
| 9. Strategi/alternatif | PASS | §7 — kolom alternatif, kontra-contoh, cek; §16.1 pemetaan §27.6 |
| 10. Variasi soal | PASS | Fondasi/aplikasi/penalaran/PG/PGK/transfer; naik, menurun, pecahan, geometri, beda berubah, balik, keanggotaan |
| 11. Keputusan revisi | PASS | Riwayat revisi 2.0 merinci koreksi dan penambahan, termasuk koreksi catatan HTML |
| 12. Status/gap | PASS | Tidak ada gap kritis matematika/cakupan. Gap nonkritis: (a) aset visual terpisah belum diproduksi — spesifikasi §4.11 tersedia; (b) PDF Perka 047/Kepka 046/Panduan 2025 serta halaman penuh Minnesota/Carnegie tidak dapat diambil dari lingkungan audit sesi ini — status dicatat jujur, tidak dipakai untuk klaim kutipan |

**Hasil audit:** 8/8 pertanyaan PASS; 12/12 komponen PASS. Status LULUS AUDIT DESAIN untuk revisi 2.1 berdasarkan desk review dan pemeriksaan matematis terarah; laporan 65 pemeriksaan berasal dari audit eksternal.

## 17. Catatan batas dan status

- Semua soal adalah simulasi/adaptasi Les Cadas, bukan soal resmi TKA; soal adaptasi dari HTML sumber dan contoh resmi No. 16 diberi label.
- Perbandingan strategi dilaporkan sebagai efisiensi struktural (jumlah operasi pada soal yang sama); tidak ada klaim kecepatan atau efektivitas empiris.
- Barisan/deret geometri formal, tak hingga, limit, dan sigma formal bukan inti bab ini.
- Batas digit, jumlah suku, dan jenis nilai pada latihan adalah keputusan desain internal; yang tidak tertulis pada sumber resmi dinyatakan "tidak ditetapkan secara eksplisit".
- HTML sumber tidak diubah. Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP, matriks Aljabar–Barisan dan Deret (diperiksa langsung 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. Minnesota STEM Teacher Center, *2.2.1 Patterns* (diverifikasi melalui halaman resmi, 31 Desember 2026): https://stemtc.scimathmn.org/frameworks/221-patterns
6. Carnegie Learning, *Sequences Topic Overview*, Texas Algebra I M1 T2 (diverifikasi melalui cuplikan resmi, 31 Desember 2026): https://www.carnegielearning.com/shared/TX-SC/A1/A1_M01_T02_Topic_Overview_Final.pdf
7. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction* (diperiksa langsung 31 Desember 2026): https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/

## Riwayat revisi
- 1.0 (30 Desember 2026): dibuat sebagai unit mandiri; diagnostik, contoh, latihan, strategi, transfer, riset, dan audit ditambahkan.
- 2.0 (31 Desember 2026): audit final ulang independen. **Koreksi faktual:** catatan "HTML hanya judul" pada §1 keliru — pemeriksaan ulang menemukan bagian "2.6 Barisan Bilangan" lengkap (definisi aritmetika/geometri, rumus suku ke-n, analogi tangga, tiga soal); catatan diganti dengan inventaris adopsi berlabel. **Penambahan:** pola susunan benda konkret (batang korek) dengan tabel posisi-suku (§4.2, Contoh 1); tipe masalah balik posisi + keanggotaan suku (§4.5, Contoh 5 — adaptasi HTML; latihan 17, 23, 28); selisih tingkat kedua (§4.8, latihan 24); domain posisi/konteks (§4.10); spesifikasi visual deskriptif (§4.11); bagian Alur Three-Step; notasi buku lain (Uₙ, a, b); dasar pasangan ujung dengan kasus ganjil/genap dan cara Gauss (§4.7); kolom tingkat, miskonsepsi terdeteksi, dan butir paralel per baris pada diagnostik (§3); respons diharapkan dan korektif pada naskah guru; latihan diperluas 18 → 28 (pecahan d=1/2, menurun lintas nol, balik, batang, kuadrat, keanggotaan, 3 PG + 1 PGK dengan analisis pengecoh); pemetaan strategi per §27.6 (2 rutin/2 variasi/1 kontra/1 transfer) dan pemisahan tingkat klaim; kolom alternatif pada tabel strategi; hitungan jumlah operasi pada head-to-head. **Pembersihan §30.12.4/§30.16:** label status uji-siswa dan catatan pilot sebagai gap dihapus dari §16–§17, diganti pemisahan klaim valid-matematis/layak-desain. Verifikasi eksternal: laporan audit menyatakan 65 pemeriksaan independen lulus; sesi repositori ini tidak mengulang seluruh skrip.
- 2.1 (31 Desember 2026): contoh resmi TKA No. 16 dan No. 17 ditautkan dengan tepat; Latihan 13 diberi label adaptasi pola titik No. 16. Pemetaan strategi §27.6 diperbaiki: selisih berurutan memakai transfer T3, sedangkan rumus suku ke-n memakai transfer T1–T2, bukan contoh/latihan masalah balik sebagai pengganti transfer. Klaim 65 pemeriksaan diatribusikan kepada laporan audit eksternal; pemeriksaan sesi repositori ini bersifat terarah.


### Cross-audit CA-008 — Barisan, deret, dan notasi fungsi (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik pada sambungan konsep yang diperiksa).
- **Materi pembanding:** SMP 2.5 Fungsi; SMP 2.4 Bentuk Aljabar.
- **Lokasi yang diperiksa:** §4.1–4.7; posisi n, suku aₙ, jumlah Sₙ, rumus aritmetika, dan operasi/substitusi aljabar.
- **Bukti dan analisis:** Bab ini mendefinisikan barisan sebagai daftar nilai berurutan dan deret sebagai penjumlahan suku; n adalah posisi bilangan asli positif, aₙ adalah nilai satu suku, sedangkan Sₙ adalah jumlah suku pertama. Rumus aₙ merupakan aturan yang dapat dibaca sebagai hubungan posisi-ke-nilai, tetapi isi bab tidak menyamakan semua barisan dengan fungsi linear atau mengasumsikan fungsi formal sebagai prasyarat.
- **Keputusan:** pertahankan perbedaan barisan/deret dan suku/jumlah; pola konkret dan beda tetap diperiksa sebelum rumus aritmetika digunakan.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan.
- **Verifikasi:** pembacaan silang definisi, notasi, syarat beda tetap, dan contoh representatif di branch `main`; tidak mengklaim menjalankan ulang semua skrip.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — catatan ini tidak menggantikan audit ulang seluruh butir.
- Pemeriksaan representatif: Contoh 1–8 (a₁₀=31; a₈=33; a₇=0; posisi 55 adalah 11; S₆=78; prediksi beda berubah), latihan 7–18, 21–28, dan transfer T1–T4. Hasil yang diperiksa konsisten; aturan pola tak unik dinyatakan sebagai asumsi, bukan kepastian.
- **Batas:** contoh, latihan, transfer, opsi, dan kunci yang tidak disebut eksplisit belum boleh dianggap sudah dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 8 contoh kerja; 28 latihan dengan 28 entri kunci; 3 PG; 1 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–28; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
