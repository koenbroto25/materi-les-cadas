# SMP 2.5 — Fungsi

> **Status: LULUS AUDIT DESAIN — revisi 2.1, 31 Desember 2026.** Semua soal merupakan simulasi Les Cadas, bukan soal resmi TKA. Status ini adalah desk audit desain dan pemeriksaan matematis terarah; laporan audit eksternal menyatakan 75 pemeriksaan lulus, bukan klaim telah diuji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Aljabar, sub-elemen Fungsi:** relasi dan fungsi (domain, kodomain, range), serta penyajiannya. Matriks TKA menempatkan kompetensi pada level pengetahuan/pemahaman, aplikasi, dan penalaran.

| Lapisan | Sumber | Fungsi | Status pemeriksaan (31 Des 2026) |
|---|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP; Perka BSKAP 047/H/AN/2025 | Menetapkan relasi/fungsi, domain-kodomain-range, dan penyajian | **Portal diperiksa langsung.** Baris matriks: "Relasi dan fungsi (domain, kodomain, range), serta penyajiannya"; tanpa kolom batasan tambahan. Contoh soal publik sub-kompetensi Fungsi (No. 15, PG) berstruktur fungsi kontekstual — aturan menyatakan total berat untuk banyaknya batang, lalu siswa substitusi banyak batang tertentu; struktur ini dicerminkan pada butir simulasi D19. PDF Perka 047 tidak dapat diambil dari lingkungan audit ini (timeout); pada repositori, PDF tersebut telah diverifikasi terbuka oleh pemilik materi (§30.48.2 dokumen induk) dan matriksnya sama dengan portal. |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Mengontekstualkan representasi diagram panah, tabel, pasangan berurutan, grafik, dan pengenalan fungsi linear/nonlinear | PDF resmi tidak dapat diakses dari lingkungan audit; rumusan Fase D dipakai sesuai rekonsiliasi terdokumentasi §30.36, bukan sebagai batas maksimum TKA dan bukan klaim kutipan baru. |
| Pedagogi | IES/REL Algebra Toolkit | Analisis contoh benar/salah, struktur representasi, pemilihan strategi | **Halaman resmi diperiksa langsung.** Toolkit dibangun dari tiga rekomendasi WWC: (1) gunakan soal yang sudah diselesaikan — benar dan salah — untuk menganalisis penalaran aljabar; (2) ajarkan struktur representasi aljabar; (3) ajarkan memilih strategi alternatif secara sengaja. Rincian per modul tidak diambil; tidak ada klaim kutipan beyond itu. |
| Desain internal | Diagnostik, PASS, jumlah latihan, jalur remediasi | Keputusan Les Cadas, bukan standar resmi | Analisis independen pada naskah ini. |

**Pemisahan batas:** matriks TKA secara eksplisit menyebut relasi dan fungsi, domain, kodomain, range, serta penyajian. CP Fase D memperinci representasi diagram panah, tabel, pasangan berurutan, grafik dan membedakan beberapa fungsi non-linear dari fungsi linear secara grafik. Bab inti ini mengajarkan representasi dan pengenalan aturan sederhana. Persamaan garis, gradien, fungsi kuadrat, invers, komposisi, dan fungsi rasional tidak dijadikan inti tanpa dasar matriks.

**Catatan sumber HTML (koreksi audit):** bagian 2.5 pada HTML asli bukan hanya judul. HTML memuat definisi fungsi sebagai hubungan input-output dengan satu output untuk setiap input, notasi f(x)/g(x), pengantar domain dan range, serta tiga contoh kerja: f(x)=3x−5 untuk x=4 (hasil 7); f(x)=2x+1 dengan f(a)=9 (a=4); dan h(x)=x²+2 untuk x=−3 (hasil 11). Materi revisi ini memperluas fondasi tersebut dengan kodomain, range sebagai output unik, lima representasi, uji garis vertikal, dan domain kontekstual. Pola input-output/substitusi dipertahankan; contoh kuadrat sumber tidak dijadikan kompetensi inti. HTML tidak diubah.

## 2. Tujuan belajar

Siswa dapat:
1. menjelaskan relasi sebagai hubungan antara dua himpunan;
2. membedakan relasi dan fungsi;
3. menentukan domain, kodomain, dan range;
4. memeriksa apakah setiap input memiliki tepat satu output;
5. menyajikan relasi/fungsi dalam diagram panah, tabel, pasangan berurutan, aturan input-output, dan grafik sederhana;
6. menghitung nilai fungsi untuk input yang termasuk domain;
7. mengubah satu representasi ke representasi lain dan memeriksa konsistensinya;
8. menafsirkan fungsi dalam konteks dan memilih representasi yang sesuai.

**Janji belajar:** fungsi adalah aturan yang memasangkan setiap input dengan tepat satu output. Output boleh sama untuk beberapa input.

## 3. Prasyarat dan diagnostik masuk adaptif

Prasyarat adalah bantuan sesuai kebutuhan, bukan kewajiban semua siswa. Keputusan dibaca per baris: kesalahan pada satu prasyarat kritis ditindaklanjuti meskipun yang lain benar, dan hasil retest membuka materi ini tanpa menjadi label permanen siswa.

| Prasyarat | Mengapa dibutuhkan | Butir diagnostik | Bukti siap | Miskonsepsi yang terdeteksi | Bantuan | Butir paralel (retest) |
|---|---|---|---|---|---|---|
| P3 variabel/substitusi | Menghitung output dari aturan | Jika x=3, hitung 2x+1 | 7 | x dianggap tanda kali; substitusi ke posisi salah | Micro-lesson variabel | Jika x=4, hitung 3x−2 (→10) |
| P5 koordinat/pasangan berurutan | Membaca pasangan dan grafik | Pada (2,5), sebut x dan y | x=2, y=5 | Urutan (x,y) dibaca terbalik | Sumbu dan pasangan berurutan | Pada (−1,3), sebut x dan y |
| Himpunan/anggota | Memahami domain dan kodomain | Jika A={1,2}, apakah 2 anggota A? Apakah 4? | Ya; tidak | Himpunan dianggap daftar bebas urutan penting | Kartu himpunan | Anggota dari B={a,b,c}? |
| Operasi bilangan dasar | Menghitung output (termasuk bilangan negatif) | Hitung 3×4+1 dan 2×(−3)+1 | 13 dan −5 | Tanda negatif diabaikan saat substitusi | Operasi bertahap; garis bilangan | Hitung 2×(−4)+3 (→−5) |
| Membaca tabel | Mengambil input-output dari sajian | Dari baris x=2, y=5, tulis pasangannya | (2,5) | Kolom tertukar | Telusuri header baris/kolom | Baris x=3, y=8 → pasangan? |

**Rute diagnostik:**
- **SIAP:** seluruh prasyarat kritis terkonfirmasi; langsung masuk konsep inti.
- **HAMPIR SIAP:** satu celah lokal; micro-lesson singkat dan 1–2 butir paralel sebelum lanjut.
- **PERLU PEMATANGAN:** remediasi hanya pada prasyarat yang gagal, lalu retest paralel.

Retest paralel minimum: jika x=4 hitung x+3; tentukan x dan y pada (−1,2); apakah c anggota {a,b,c}; hitung 2×(−5)+1; baca pasangan dari baris x=3, y=8. Jangan meminta siswa mengulang seluruh bab aljabar jika hanya satu prasyarat yang belum siap.

## Alur Three-Step Solutive Learning
**DITANYAKAN:** apakah soal meminta definisi (relasi/fungsi?), domain/kodomain/range, nilai fungsi (substitusi), pemeriksaan pernyataan, konversi representasi, atau tafsiran konteks?
**DIKETAHUI:** tandai himpunan input dan tujuan, panah/pasangan/titik yang tersedia, aturan dan domain yang ditetapkan, serta konteks (jumlah benda → cacah).
**TIGA LANGKAH DASAR:** (1) **Siapkan** representasi kerja (diagram panah, tabel pasangan, atau titik); (2) **Kerjakan** — periksa ketunggalan output per input, atau substitusikan tiap anggota domain; (3) **Selesaikan** — nyatakan hasil (fungsi/bukan; range; nilai) dengan alasan, lalu cek konsistensi antar-representasi.
**GERBANG PASS:** siswa menentukan domain/kodomain/range dengan benar, menolak relasi ber-input ganda, menerima output berulang, membaca/menghitung aturan pada domain yang ditetapkan, dan mengonversi representasi dengan hasil konsisten.
**TIGA LANGKAH CEPAT setelah PASS:** (1) cek input satu per satu (satu input = tepat satu output); (2) buat tabel pasangan dan hitung output unik untuk range; (3) konversi representasi sebagai cek silang; untuk grafik gunakan uji garis vertikal.
**TRANSFER:** konteks baru (biaya, jarak, banyak benda), representasi berganti bentuk, arah relasi dibalik, dan klaim yang harus dievaluasi terhadap definisi.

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

Range merupakan bagian dari kodomain. Angka 8 ada di kodomain, tetapi bukan range karena tidak menerima panah. Kodomain adalah himpunan tujuan yang **ditetapkan** oleh soal atau pembuat sajian; range ditentukan oleh aturan dan domain, bukan dipilih bebas.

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
- Pada grafik: setiap garis vertikal paling banyak memotong grafik di satu titik. Ini disebut uji garis vertikal. Uji ini memeriksa apakah **y merupakan fungsi dari x** — x adalah input. Jika sumbu peran ditukar (x sebagai fungsi dari y), arah ujinya ikut bertukar menjadi garis horizontal; sebutkan selalu arah mana yang diperiksa. Untuk kumpulan titik berjarak (diskret), cukup periksa setiap nilai x yang muncul: tidak boleh ada dua titik ber-x sama dengan y berbeda.

Contoh: {(1,2),(2,4),(3,4)} merupakan fungsi. Output 4 boleh muncul dua kali. Namun {(1,2),(1,3),(2,4)} bukan fungsi karena input 1 mempunyai dua output.

### 4.6 Aturan fungsi dan domain

Jika f(x)=2x+1, maka:
- f(0)=2(0)+1=1;
- f(2)=2(2)+1=5.

Notasi f(x) dibaca "nilai f pada input x", bukan "f dikali x". Jika domain ditetapkan {0,1,2}, jangan menghitung atau memasukkan input lain sebagai anggota domain. Dalam konteks jumlah barang, domain biasanya bilangan cacah yang sesuai cerita, bukan seluruh bilangan real.

## 5. Naskah guru dan pertanyaan pemandu

"Bayangkan mesin sederhana. Kita masukkan satu nilai, mesin mengikuti aturan, lalu menghasilkan satu nilai keluaran. Untuk disebut fungsi, setiap input harus memiliki satu hasil yang pasti. Dua input boleh menghasilkan hasil yang sama, seperti dua siswa yang kebetulan memiliki ukuran sepatu sama. Kodomain itu seperti daftar semua nominal yang mungkin dicetak; range itu nominal yang benar-benar tercetak."

Pertanyaan pemandu:
- Apa yang menjadi input dan output?
- Apakah setiap input memiliki tepat satu output?
- Mengapa output boleh berulang?
- Apa bedanya kodomain dan range? Siapa yang menetapkan kodomain?
- Apakah tabel, diagram panah, dan pasangan berurutan menunjukkan hubungan yang sama?
- Apakah domain cerita mengizinkan nilai negatif atau pecahan?

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Menentukan domain, kodomain, dan range

Diberikan A={1,2,3}, B={2,4,6,8}, dengan diagram panah:

```
   A          B
 ┌───┐      ┌───┐
 │ 1 │─────▶│ 2 │
 │ 2 │─────▶│ 4 │
 │ 3 │─────▶│ 6 │
 └───┘      │ 8 │  (tidak menerima panah)
            └───┘
```

**DITANYAKAN:** tentukan domain, kodomain, dan range.  
**DIKETAHUI:** himpunan A, B, dan tiga pasangan panah.

1. **Siapkan:** bedakan himpunan input, himpunan tujuan, dan output yang benar-benar muncul.
2. **Kerjakan:** domain={1,2,3}; kodomain={2,4,6,8}; output yang muncul={2,4,6}.
3. **Selesaikan:** range={2,4,6}. Angka 8 tetap anggota kodomain, tetapi bukan range.

**Cek:** setiap output range harus muncul pada salah satu panah; setiap input A memiliki tepat satu panah.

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

**Cek:** jumlah pasangan sama dengan banyak anggota domain, yaitu empat; substitusi dibaca ulang untuk satu nilai (mis. f(2)=3(2)−2=4).

### Contoh 5 — Memodelkan biaya berdasarkan jumlah barang

Biaya layanan tetap Rp2.000 dan biaya setiap barang Rp4.000. Banyak barang n dibatasi pada {0,1,2,3}. Kwitansi dicetak dalam kelipatan Rp2.000 dari Rp2.000 sampai Rp18.000.

**DITANYAKAN:** tulis fungsi biaya, domain, kodomain yang ditetapkan, dan range.  
**DIKETAHUI:** biaya tetap Rp2.000; biaya per barang Rp4.000; domain {0,1,2,3}; kwitansi kelipatan Rp2.000 s.d. Rp18.000.

1. **Siapkan:** total biaya = biaya tetap + biaya setiap barang dikali banyak barang.
2. **Kerjakan:** C(n)=2.000+4.000n. Untuk n=0,1,2,3 diperoleh 2.000; 6.000; 10.000; 14.000.
3. **Selesaikan:** domain={0,1,2,3}; kodomain K={2.000, 4.000, 6.000, 8.000, 10.000, 12.000, 14.000, 16.000, 18.000} (semua nominal kwitansi yang mungkin); range={2.000, 6.000, 10.000, 14.000}.

**Cek:** range adalah bagian dari kodomain — nominal 4.000, 8.000, 12.000, 16.000, dan 18.000 ada di daftar kwitansi tetapi tidak pernah muncul. n adalah jumlah barang, sehingga −1 atau 1,5 tidak boleh dipilih pada konteks ini. Kodomain bisa saja ditetapkan lebih sempit/luas oleh soal; yang tidak berubah adalah range, karena range ditentukan aturan dan domain.

### Contoh 6 — Memeriksa grafik dengan uji garis vertikal

Kumpulan titik pada bidang koordinat: (1,2), (2,3), (3,3), (2,5) — digambarkan berikut:

```
y
5 |    ●
4 |
3 |    ●  ●
2 | ●
1 |
  +-----------
    1  2  3  x
```

**DITANYAKAN:** apakah kumpulan titik itu merupakan grafik fungsi y terhadap x?  
**DIKETAHUI:** ada dua titik dengan x=2, yaitu (2,3) dan (2,5).

1. **Siapkan:** periksa apakah satu nilai x menghasilkan lebih dari satu nilai y.
2. **Kerjakan:** garis vertikal melalui x=2 memotong grafik pada dua titik.
3. **Selesaikan:** bukan fungsi y terhadap x, karena input 2 mempunyai dua output, yaitu 3 dan 5.

**Cek:** hasil sama jika pasangan berurutan diperiksa langsung: pasangan (2,3) dan (2,5) ber-x sama dengan y berbeda. Uji ini memeriksa arah y-terhadap-x; kalau sumbu peran ditukar, uji yang sesuai adalah garis horizontal.

## 7. Strategi cepat setelah PASS

| Strategi | Dasar | Cocok untuk | Batas/kontra-contoh | Pemeriksaan |
|---|---|---|---|---|
| Cek satu input satu output | Definisi fungsi | Diagram panah/pasangan berurutan | Jangan menganggap output berulang sebagai kesalahan | Telusuri setiap input |
| Buat tabel pasangan | Mengorganisasi input-output | Aturan dan data | Tabel tidak boleh menghilangkan anggota domain | Cocokkan semua baris |
| Hitung output unik | Definisi range | Menentukan range | Range bukan seluruh kodomain | Cocokkan output yang benar-benar muncul |
| Uji garis vertikal | Definisi fungsi pada grafik | Grafik relasi x-y | Hanya memeriksa arah y terhadap x; sebutkan arahnya | Periksa garis vertikal pada seluruh grafik |
| Konversi representasi | Semua representasi menggambarkan relasi yang sama | Cek silang jawaban; soal yang menyajikan bentuk lain | Konversi tidak mengubah relasi — jika hasil konversi bertentangan, ada kesalahan baca, bukan relasi berubah | Jumlah pasangan tetap; input/output tidak tertukar |

**Head-to-head pada relasi R={(1,3),(2,4),(3,5)}:**
- Diagram panah: telusuri tiga input; masing-masing mempunyai satu panah.
- Tabel/pasangan: periksa input yang berulang; tidak ada input berulang.
- Grafik: plot (1,3),(2,4),(3,5); setiap garis vertikal paling banyak mengenai satu titik.

Ketiga cara memberi keputusan yang sama. Diagram panah mudah memperlihatkan arah pasangan; tabel/pasangan ringkas untuk pemeriksaan; grafik membantu melihat bentuk hubungan. Tidak ada klaim salah satunya selalu lebih cepat untuk semua siswa.

**Kontra-contoh penting:** {(1,2),(1,4),(2,5)} bukan fungsi karena input 1 memiliki dua output. Sebaliknya {(1,2),(2,2),(3,5)} tetap fungsi walaupun output 2 berulang. Sebagai kasus batas: y=x² pada domain {−1,0,1} menghasilkan pasangan (−1,1),(0,0),(1,1) — tetap fungsi karena setiap input hanya punya satu output, meskipun 1 dan −1 menghasilkan output sama.

## 8. Latihan bertingkat

Semua butir adalah simulasi Les Cadas, bukan soal resmi TKA. A = fondasi, B = aplikasi, C = penalaran/transfer, D = simulasi format TKA (label desain internal).

### A. Fondasi
1. A={1,2,3} dipasangkan dengan 1→a, 2→b, 3→c. Tentukan domain.
2. Dari relasi pada nomor 1, kodomain ditetapkan B={a,b,c,d}, sedangkan panah hanya menuju a, b, dan c. Tentukan range.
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
12. Biaya masuk Rp5.000 ditambah Rp3.000 per wahana. Tulis fungsi biaya untuk n wahana, dengan domain {0,1,2,3}, dan tentukan range-nya.
13. A={1,2,3}, B={a,b,c,d}, dengan 1→a, 2→a, 3→c. Apakah fungsi tersebut menggunakan seluruh kodomain? Tentukan range.
14. Kumpulan titik pada bidang koordinat: {(1,2),(2,3),(3,4)}. Apakah kumpulan titik ini fungsi y terhadap x? Gunakan alasan garis vertikal.

### C. Penalaran dan transfer
15. Domain={−2,−1,0,1,2}, aturan f(x)=2x. Tentukan range.
16. Domain={0,1,2}, aturan g(x)=x²+3. Tentukan pasangan berurutan dan range.
17. Kumpulan titik: {(1,2),(1,4),(2,3)}. Apakah kumpulan ini fungsi y terhadap x? Gunakan uji garis vertikal.
18. Buat contoh relasi yang bukan fungsi dan contoh fungsi yang memiliki dua input dengan output sama. Jelaskan perbedaannya.

### D. Simulasi format TKA (PG/PGK)

19. (PG) Sebuah bengkel menerima pesanan cetak kunci. Fungsi B(n)=15.000+10.000n menyatakan biaya (dalam rupiah) untuk membuat n buah kunci. Biaya untuk membuat 4 kunci adalah …  
    A. Rp40.000   B. Rp55.000   C. Rp60.000   D. Rp70.000
20. (PG) Diketahui f(x)=2x+1 dengan domain {−1,0,1,2}. Range fungsi tersebut adalah …  
    A. {1,3}   B. {−1,1,3,5}   C. {1,3,5}   D. {−1,1,3}
21. (PG) Di antara relasi berikut, yang merupakan fungsi dari x ke y adalah …  
    A. {(1,2),(1,3),(2,4)}   B. {(1,2),(2,3),(2,5)}   C. {(1,2),(2,2),(3,2)}   D. {(1,2),(1,4),(2,5)}
22. (PGK — pilih semua yang benar) Relasi yang merupakan fungsi dari x ke y adalah …  
    (1) {(0,1),(1,1),(2,1)}  
    (2) {(1,2),(1,3)}  
    (3) y=x² dengan domain {−1,0,1}  
    (4) {(2,5),(3,5),(2,6)}
23. (PGK Kategori — tentukan Benar/Salah tiap pernyataan) Diberikan A={1,2,3}, B={a,b,c,d}, dengan pemetaan 1→b, 2→b, 3→d.  
    (1) Relasi tersebut merupakan fungsi dari A ke B.  
    (2) Range relasi tersebut adalah {a,b,c,d}.  
    (3) Ada anggota kodomain yang tidak menerima panah.  
    (4) Output b berasal dari dua input berbeda, dan hal itu tetap diperbolehkan pada fungsi.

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
17. Bukan fungsi. Garis vertikal melalui x=1 memotong kumpulan titik di dua titik, sehingga input 1 mempunyai dua output, 2 dan 4.
18. Contoh bukan fungsi {(1,2),(1,3)}; contoh fungsi {(1,2),(2,2)}. Pada contoh pertama input 1 punya dua output; contoh kedua tiap input hanya satu output.

**Simulasi format TKA (19–23)**

19. **B.** B(4)=15.000+10.000×4=15.000+40.000=Rp55.000. Analisis pengecoh: A=40.000 (lupa biaya tetap: hanya 10.000×4); C=60.000 (15.000×4, biaya tetap dianggap biaya per kunci); D=70.000 (peran tertukar: 4×15.000+10.000).
20. **B.** f(−1)=−1; f(0)=1; f(1)=3; f(2)=5 → range {−1,1,3,5}. Pengecoh: A dan C lupa input negatif/nol; D kehilangan 5.
21. **C.** Setiap input muncul tepat satu kali; output 2 berulang dari tiga input dan itu diperbolehkan. A, B, D masing-masing memiliki input ganda (1; 2; 1).
22. **(1) dan (3).** (1) semua input satu output (output sama boleh). (3) y=x² pada {−1,0,1} menghasilkan (−1,1),(0,0),(1,1) — setiap input tepat satu output. (2) input 1 punya dua output; (4) input 2 punya dua output.
23. (1) **Benar** — setiap anggota A mempunyai tepat satu panah. (2) **Salah** — range={b,d}, bukan seluruh kodomain. (3) **Benar** — a dan c tidak menerima panah. (4) **Benar** — 1→b dan 2→b; output sama dari input berbeda tetap sahih pada fungsi.

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Setiap relasi adalah fungsi | Fungsi memiliki syarat ketunggalan output untuk setiap input | Telusuri panah per input |
| Output tidak boleh berulang | Fungsi tidak mensyaratkan satu-satu | Bandingkan {(1,2),(2,2)} dan y=x² pada {−1,0,1} |
| Range sama dengan kodomain | Ada anggota kodomain yang mungkin tidak terpakai | Warnai hanya output yang menerima panah; bandingkan contoh 5 |
| Input boleh memiliki dua output | Melanggar definisi fungsi | Contoh {(1,2),(1,3)} |
| Domain selalu semua bilangan real | Konteks dapat membatasi input | Tentukan himpunan input dari cerita (jumlah benda → cacah) |
| f(2) berarti f dikali 2 | Notasi fungsi menyatakan output saat input 2 | Baca "nilai f pada input 2" |
| Urutan pasangan bebas | (x,y) berarti input lalu output | Labeli kolom x dan y |
| Grafik apa pun adalah fungsi | Garis vertikal dapat memotong lebih dari satu titik | Gunakan uji garis vertikal; sebut arah y-terhadap-x |
| Kodomain dianggap hasil hitung | Kodomain ditetapkan soal/pembuat sajian; range yang dihitung | Bandingkan daftar kwitansi (kodomain) dengan kwitansi yang tercetak (range) pada contoh 5 |

## 11. Batas kompleksitas

| Dimensi | Inti TKA | CP Fase D | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Konsep | Relasi dan fungsi, domain/kodomain/range | Relasi dan fungsi | Himpunan kecil dan aturan input-output | Domain lebih kompleks |
| Representasi | Penyajian fungsi | Diagram panah, tabel, pasangan, grafik | Konversi antarrepresentasi sederhana | Representasi gabungan |
| Aturan | Menghitung/menginterpretasi output | Fungsi linear/nonlinear pada grafik | Aturan satu operasi/dua operasi sederhana | Fungsi kuadrat/rasional sebagai pengenalan |
| Sifat | Ketunggalan output | Membandingkan representasi | Fungsi bukan-satu-satu dan range bagian kodomain | Injektif/surjektif sebagai istilah formal |
| Domain | Sesuai konteks | Interpretasi relasi | Bilangan cacah/bulat sederhana, himpunan beranggota ≤ 5 | Domain real dengan pembatasan aljabar |
| Konteks | Tidak dibatasi pada matriks | Interpretasi relasi kontekstual | Biaya/jumlah barang dengan substitusi kecil | Pemodelan multi-langkah |

Matriks TKA tidak menetapkan batas maksimum digit, ukuran domain, atau jumlah pasangan secara eksplisit dalam sumber resmi yang diperiksa. Rentang kecil pada latihan adalah keputusan desain untuk menonjolkan konsep.

## 12. Kisi-kisi mini

| Indikator | Level yang dapat dilatih | Bentuk | Butir |
|---|---|---|---|
| Mengidentifikasi relasi dan fungsi | Pemahaman | PG/PGK | 3–5, 10–11, 21–22 |
| Menentukan domain, kodomain, range | Pemahaman | Isian/PG | 1–2, 7, 13, 20, 23 |
| Menghitung output dari aturan (konteks) | Aplikasi | Isian/PG | 6, 9, 12, 15–16, 19 |
| Mengubah tabel/pasangan ke representasi lain | Aplikasi | Isian/uraian | 8, 14, 16, T3 |
| Mengevaluasi relasi yang bukan fungsi | Penalaran | PGK/uraian | 4, 11, 17, 22, T3 |
| Menafsirkan domain dan range konteks | Penalaran | PGK Kategori/uraian | 12–13, 23, T1, T2, T4 |

## 13. GERBANG PASS

Siswa siap melanjutkan jika dapat:
- menjelaskan perbedaan relasi dan fungsi;
- menentukan domain, kodomain, dan range, termasuk mengapa range bagian dari kodomain;
- mengenali input yang memiliki dua output;
- memahami bahwa output boleh berulang;
- membaca aturan dan menghitung output pada domain yang ditetapkan;
- mengubah satu representasi ke representasi lain dan memeriksa konsistensinya;
- menafsirkan domain/range sesuai konteks.

Kesalahan ketunggalan output atau tertukarnya domain dan range harus diremediasi wajib meskipun skor total tinggi. Remediasi: kembali ke diagram panah satu input satu panah (untuk ketunggalan), atau ke contoh 5 (untuk kodomain vs range), lalu retest dengan butir paralel. PASS adalah kriteria desain internal, bukan standar angka resmi atau klaim bahwa siswa nyata telah diuji.

## 14. TRANSFER

1. **Penyewaan sepeda:** biaya awal Rp6.000 dan Rp4.000 per jam. Definisikan fungsi biaya untuk 0 sampai 4 jam. Tentukan domain dan range. Berikan satu contoh kodomain yang memuat anggota yang tidak terpakai.
2. **Relasi siswa-kelas:** satu siswa hanya terdaftar pada satu kelas, tetapi satu kelas memiliki banyak siswa. Jelaskan apakah relasi siswa ke kelas merupakan fungsi. Bagaimana jika arah relasi dibalik?
3. **Menganalisis grafik:** buat empat titik yang membentuk fungsi dan satu kumpulan titik yang bukan fungsi. Jelaskan dengan uji garis vertikal, dan sebutkan arah (y terhadap x) yang sedang diperiksa.
4. **Rancang sendiri:** buat himpunan domain dan kodomain dengan tiga input; buat fungsi yang tidak memakai semua anggota kodomain dan tentukan range.

## 14.1 Panduan jawaban transfer

1. C(h)=6.000+4.000h; domain={0,1,2,3,4}; range={6.000,10.000,14.000,18.000,22.000} rupiah. Contoh kodomain dengan anggota tak terpakai: kelipatan Rp2.000 dari Rp6.000 sampai Rp24.000 — Rp8.000, Rp12.000, dst. ada di kodomain tetapi tidak muncul.
2. Siswa→kelas adalah fungsi jika setiap siswa hanya punya satu kelas pada konteks yang ditetapkan. Kelas→siswa bukan fungsi jika satu kelas memiliki beberapa siswa, karena satu input kelas memiliki banyak output siswa.
3. Contoh fungsi {(0,1),(1,2),(2,3),(3,4)}. Contoh bukan fungsi {(1,2),(1,4),(2,5)} karena garis vertikal melalui x=1 memotong dua titik.
4. Contoh domain={1,2,3}, kodomain={a,b,c,d}, fungsi 1→a, 2→a, 3→c; range={a,c}; anggota b dan d tidak terpakai.

## 15. Riset pedagogi dan keputusan desain

IES/REL Algebra Toolkit (diperiksa pada halaman resminya, 31 Desember 2026) dibangun dari tiga rekomendasi panduan WWC: **(1) gunakan soal yang sudah diselesaikan — baik contoh benar maupun salah — untuk melibatkan siswa menganalisis penalaran dan strategi aljabar; (2) ajarkan siswa menggunakan struktur representasi aljabar; (3) ajarkan memilih strategi alternatif secara sengaja.** Toolkit ini berupa program pengembangan profesional (PLC) untuk pendidik menengah/atasan di Amerika Serikat.

Penerapan pada bab ini:
- Rekomendasi 1 → tabel miskonsepsi dan butir kontra-contoh (relasi bukan fungsi, output berulang, range ≠ kodomain), serta analisis pengecoh pada butir simulasi PG (D19).
- Rekomendasi 2 → satu relasi yang sama disajikan dalam lima bentuk dan diuji konsistensinya (contoh 1–4, 6; konversi representasi sebagai strategi cek).
- Rekomendasi 3 → head-to-head diagram panah vs tabel/pasangan vs grafik pada relasi yang sama, dengan syarat dan batas tiap cara.

CP Fase D mengharapkan penyajian relasi/fungsi melalui diagram panah, tabel, pasangan berurutan, dan grafik (dipakai sebagai konteks kurikulum via rekonsiliasi terdokumentasi, bukan kutipan langsung PDF). Keputusan desain: mulai dari mesin input-output dan diagram panah; definisi diperiksa per input sebelum notasi f(x); tabel/pasangan mencegah salah urutan; grafik dipakai sebagai representasi dan uji garis vertikal; domain konteks dibatasi eksplisit, terutama jumlah benda; kodomain selalu dinyatakan sebagai himpunan yang ditetapkan, bukan hasil hitungan.

Riset ini mendukung pilihan representasi dan pertanyaan guru; tidak membuktikan efektivitas materi Les Cadas. Tidak ada pilot siswa; waktu/akurasi/retensi/transfer empiris BELUM DIUJI.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain 0–2 per dimensi, maksimum 16; bukan hasil uji siswa.

| Strategi | Benar | Langkah | Efisiensi struktural | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Cek satu input satu output | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Tabel/pasangan berurutan | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Uji garis vertikal | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak dengan batas (hanya arah y-thd-x) |
| Konversi representasi | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak sebagai cek silang, bukan jalan pintas |

Pemetaan butir (minimal 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer per strategi):
- **Cek input:** rutin contoh 2–3, latihan 3–5; variasi latihan 10–11, 21; kontra latihan 4, 22(2)(4); transfer 2, T3.
- **Tabel/pasangan:** rutin contoh 4, latihan 6; variasi latihan 8–9, 15–16, 19–20; kontra latihan 17; transfer 1, T4.
- **Uji garis vertikal:** rutin contoh 6 dan latihan 14; variasi latihan 17 dan 21; kontra contoh 6 dan latihan 21 (opsi A/B/D); transfer 3.
- **Konversi representasi:** rutin contoh 1–4; variasi latihan 7–8, 13–14; kontra: konversi yang bertentangan menandakan salah baca (dibahas di §7); transfer 3–4.

Head-to-head pada relasi yang sama ada di §7. Skor menilai desain; waktu, akurasi, retensi, dan transfer empiris **BELUM DIUJI**. Tanpa pilot, ketiga klaim "valid matematis / layak desain / terbukti efektif pada siswa" dipisahkan; hanya dua yang pertama yang dinilai di sini.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP | PASS | Baris matriks Fungsi diperiksa langsung pada portal Pusmendik (31-12-2026): "Relasi dan fungsi (domain, kodomain, range), serta penyajiannya"; CP Fase D dipisah sebagai konteks representasi. Pengecualian nonkritis: PDF Perka/Kepka/Panduan tidak dapat diambil dari lingkungan audit; penopang dijelaskan pada peta sumber. |
| 2. Definisi dan himpunan | PASS | Relasi, fungsi, domain, kodomain (himpunan tujuan yang ditetapkan), range (output yang muncul, bagian dari kodomain), ketunggalan output; ditambah konteks arah uji garis vertikal. |
| 3. Verifikasi matematika | PASS | 6 contoh, 23 latihan/kunci (18 bertingkat + 5 simulasi format TKA), 4 transfer. Laporan audit eksternal menyatakan 75 pemeriksaan dengan skrip (relasi, pemetaan, range, substitusi, render plot) lulus; pemeriksaan sesi repositori ini bersifat terarah. |
| 4. Prasyarat | PASS | P3, P5, himpunan, operasi (termasuk bilangan negatif), membaca tabel; kolom miskonsepsi-terdeteksi dan butir paralel retest; rute SIAP/HAMPIR SIAP/PERLU PEMATANGAN dibaca per baris. |
| 5. Representasi | PASS | Diagram panah (dirender), tabel, pasangan berurutan, aturan, grafik (dirender) konsisten satu sama lain; konversi dilatih dan dicek. |
| 6. Batas kompleksitas | PASS | TKA/CP/desain/pengayaan dipisah per dimensi; batas resmi yang tidak disebut sumber dinyatakan demikian. |
| 7. Strategi cepat | PASS | Empat strategi dengan dasar, syarat, batas, kontra-contoh (y=x²; peran tertukar), alternatif, dan cek; head-to-head tiga representasi pada relasi sama. |
| 8. Riset pedagogi | PASS | Deskripsi IES/REL diperbarui ke isi terverifikasi (tiga rekomendasi WWC) dan dipetakan ke fitur naskah; tanpa klaim efektivitas lokal; CP dipakai via rekonsiliasi terdokumentasi. |

### 16.3 Kartu audit 12 komponen

| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | SMP 2.5 Fungsi; inti TKA dan batas non-inti (gradien, kuadrat, invers, komposisi, rasional) dinyatakan. |
| Peta sumber | PASS | TKA (portal diperiksa langsung), CP (rekonsiliasi terdokumentasi), IES/REL (halaman resmi diperiksa), desain internal — dengan status pemeriksaan per sumber. |
| Kelengkapan | PASS | Konsep, 6 contoh, 23 latihan/kunci termasuk 5 simulasi PG/PGK, 4 transfer berpanduan. |
| Definisi/notasi/domain | PASS | Relasi, fungsi, domain, kodomain, range, f(x); stimulus diagram panah dan grafik dirender langsung pada naskah. |
| Prosedur | PASS | DITANYAKAN/DIKETAHUI/tiga langkah pada tiap contoh, dengan cek eksplisit. |
| Prasyarat/diagnostik | PASS | Lima prasyarat dengan deteksi miskonsepsi dan retest paralel; rute adaptif. |
| Naskah guru | PASS | §5 dengan analogi mesin dan kwitansi; pertanyaan pemandu. |
| Batas kompleksitas | PASS | §11 per dimensi dengan label sumber batas. |
| Strategi/alternatif | PASS | §7 + head-to-head + skor §16.1 termasuk strategi baru (konversi representasi). |
| Variasi soal | PASS | Fondasi, aplikasi, penalaran/transfer, simulasi format TKA; kontra-contoh dan kasus batas. |
| Keputusan revisi | PASS | Dicatat pada §16.2 butir 3 dan riwayat revisi; HTML sumber yang memuat definisi dan tiga contoh telah diinventarisasi; unit revisi memperluasnya. |
| Status/gap | PASS | Tidak ada gap kritis. Gap nonkritis: PDF resmi tidak dapat diambil dari lingkungan audit (penopang dijelaskan); aset visual produksi (SVG/H5P) belum dibuat — stimulus pada naskah sudah lengkap dan terbaca. |

## 17. Catatan batas dan status

- Semua soal adalah simulasi Les Cadas, bukan soal resmi TKA.
- Tidak ada klaim siswa nyata telah PASS atau bahwa metode terbukti paling cepat.
- Belum ada pengukuran waktu, akurasi, retensi, atau transfer empiris.
- HTML sumber tidak diubah. Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP (matriks Aljabar—Fungsi dan contoh soal publik), diperiksa 31 Desember 2026: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction* (tiga rekomendasi WWC), diperiksa 31 Desember 2026: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/intro
6. Verifikasi relasi, pemetaan, range, substitusi, dan render grafik: analisis independen pada naskah ini (skrip verifikasi 75 pemeriksaan).

## Riwayat revisi

- 1.0 (30 Desember 2026): dibuat sebagai unit mandiri dari cakupan resmi TKA/CP; diagnostik, contoh, latihan, strategi, transfer, riset, dan audit ditambahkan.
- 2.0 (31 Desember 2026): audit substantif mandiri. Peta sumber memuat status pemeriksaan (portal SMP diperiksa langsung; struktur contoh resmi No. 15 dicerminkan pada D19; deskripsi IES/REL dikoreksi ke isi terverifikasi — tiga rekomendasi WWC); alur enam tahap §30.21 eksplisit; diagnostik diperkaya deteksi miskonsepsi dan retest paralel; contoh 5 didesain ulang dengan kodomain alami (range bagian sejati dari kodomain, lima nominal tak terpakai); contoh 1 dan 6 kini dirender (diagram panah dua kolom; plot koordinat); latihan 14/17 dipresisikan menjadi kumpulan titik; latihan 2 dikaitkan eksplisit ke relasi nomor 1; ditambah strategi konversi representasi dan kasus batas y=x²; ditambah bagian D simulasi format TKA (5 butir PG/PGK dengan analisis pengecoh); kisi-kisi memuat bentuk respons dan butir; laporan audit eksternal menyatakan 75 pemeriksaan independen lulus; pemeriksaan sesi repositori ini bersifat terarah. Status: **LULUS AUDIT DESAIN**.
- 2.1 (31 Desember 2026): koreksi catatan sumber HTML setelah pemeriksaan ulang terhadap bagian 2.5 yang ternyata memuat definisi dan tiga contoh kerja; klaim lama “hanya judul” dihapus dari peta sumber dan kartu audit. Pemetaan uji garis vertikal dilengkapi dua butir rutin, dan jumlah strategi pada pertanyaan audit diselaraskan menjadi empat sesuai tabel §16.1. Klaim 75 pemeriksaan diatribusikan kepada laporan audit eksternal, bukan diklaim dijalankan ulang penuh pada sesi repositori ini.


### Cross-audit CA-008 — Fungsi dan barisan/deret (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik pada sambungan konsep yang diperiksa).
- **Materi pembanding:** SMP 2.6 Barisan dan Deret; SMP 2.4 Bentuk Aljabar.
- **Lokasi yang diperiksa:** §4.1–4.6; domain, input-output, aturan fungsi, suku dan posisi barisan.
- **Bukti dan analisis:** Fungsi dipahami sebagai relasi dengan tepat satu output untuk setiap input, dengan domain/kodomain/range dibedakan. Barisan dipahami sebagai daftar suku menurut posisi n, sedangkan deret adalah penjumlahan suku-suku; notasi suku aₙ tidak disamakan dengan jumlah Sₙ. Aljabar 2.4 mendukung substitusi dan aturan suku ke-n.
- **Keputusan:** pertahankan pembedaan fungsi, barisan, suku, dan deret; tidak memaksakan fungsi formal sebagai prasyarat yang harus dikuasai sebelum pola konkret.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan.
- **Verifikasi:** pembacaan silang definisi, domain posisi, notasi, dan contoh representatif di branch `main`; tidak mengklaim menjalankan ulang semua skrip.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — catatan ini tidak menggantikan audit ulang seluruh butir.
- Pemeriksaan representatif: Contoh 1–6 (domain/kodomain/range, fungsi dengan output berulang, substitusi, domain konteks, uji garis vertikal), latihan 7–17 dan PG/PGK 19–23. Nilai fungsi dan klasifikasi relasi yang diperiksa konsisten; belum merupakan penghitungan ulang menyeluruh semua butir.
- **Batas:** contoh, latihan, transfer, opsi, dan kunci yang tidak disebut eksplisit belum boleh dianggap sudah dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 6 contoh kerja; 23 latihan dengan 23 entri kunci; 3 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–23; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
