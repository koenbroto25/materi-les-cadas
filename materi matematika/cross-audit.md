# CROSS-AUDIT MATEMATIKA SMP 1.1–4.2

> **Status dokumen:** protokol kerja dan hasil audit silang tahap pertama; 17 materi telah diinventarisasi dan dibaca, jalur lintas bab prioritas telah diperiksa, serta temuan CA-001–CA-008 dicatat. Audit belum boleh dinyatakan selesai sampai seluruh gerbang §12 diverifikasi. Catatan P0 pada dokumen ini adalah **hipotesis risiko prioritas untuk diverifikasi**, bukan temuan kesalahan yang sudah terbukti. Setelah setiap pasangan/topik diaudit, hasil wajib dicatat pada dokumen materi yang dikomentari dan ditautkan kembali di log dokumen ini.

- Repository: https://github.com/koenbroto25/materi-les-cadas
- Branch kerja: `main` saja
- Folder materi: `materi matematika/smp/materi-final/`
- Acuan induk: [ACUAN-UTAMA](ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md), khususnya §30.67
- Tanggal baseline: 31 Desember 2026
- Batasan: tidak mengubah HTML sumber, tidak membuat branch lain, tidak deploy, tidak membuat H5P, dan tidak melakukan provisioning cloud.

---

## 1. Tujuan dan prinsip kerja

Cross-audit memeriksa apakah 17 materi SMP bekerja sebagai satu kurikulum belajar dan paket persiapan TKA yang koheren. Fokus bukan mengulang audit satu bab secara terisolasi, melainkan menguji sambungan antarbab: konsep yang menjadi prasyarat, konsep yang dipakai ulang, istilah/notasi yang harus stabil, serta potensi kontradiksi atau lompatan pembelajaran.

Prinsip:
1. Satu temuan harus memiliki bukti lokasi pada sedikitnya satu dokumen; temuan lintas bab idealnya menunjuk dua atau lebih dokumen pembanding.
2. Bedakan fakta dalam materi, interpretasi auditor, dan klaim yang membutuhkan verifikasi sumber resmi.
3. Jangan menganggap urutan nomor bab otomatis sama dengan urutan prasyarat.
4. Jangan menyimpulkan suatu topik adalah inti TKA hanya karena tercantum di CP atau bermanfaat secara pedagogis. Label inti TKA eksplisit/prasyarat-pendukung/pengayaan harus ditopang acuan yang relevan.
5. Jangan menyatakan seluruh soal benar hanya karena beberapa sampel atau laporan skrip eksternal lulus.
6. Perubahan dilakukan pada materi yang menjadi lokasi masalah; catatan audit ditempelkan pada bab tersebut agar jejak keputusan terlihat.
7. Setiap perubahan di-fetch ulang dari `main`, diperiksa diff-nya, dan ditautkan dalam log.

## 2. Daftar wajib materi yang diaudit silang

**Daftar berikut adalah scope wajib. Seluruh 17 materi harus masuk inventaris dan tidak boleh ada yang dilewati.** Link langsung menuju file di branch `main`.

1. [SMP 1.1 — Sifat Bilangan](smp/materi-final/01-sifat-bilangan.md)
2. [SMP 1.2 — Estimasi](smp/materi-final/02-estimasi.md)
3. [SMP 1.3 — Rasio](smp/materi-final/03-rasio.md)
4. [SMP 2.1 — Bentuk Aljabar](smp/materi-final/04-bentuk-aljabar.md)
5. [SMP 2.2 — Persamaan Linear Satu Variabel](smp/materi-final/05-persamaan-linear-satu-variabel.md)
6. [SMP 2.3 — Pertidaksamaan Linear Satu Variabel](smp/materi-final/06-pertidaksamaan-linear-satu-variabel.md)
7. [SMP 2.4 — Sistem Persamaan Linear Dua Variabel](smp/materi-final/07-sistem-persamaan-linear-dua-variabel.md)
8. [SMP 2.5 — Fungsi](smp/materi-final/08-fungsi.md)
9. [SMP 2.6 — Barisan dan Deret](smp/materi-final/09-barisan-dan-deret.md)
10. [SMP 3.1 — Sudut](smp/materi-final/10-sudut.md)
11. [SMP 3.2 — Teorema Pythagoras](smp/materi-final/11-teorema-pythagoras.md)
12. [SMP 3.3 — Kekongruenan dan Kesebangunan](smp/materi-final/12-kekongruenan-dan-kesebangunan.md)
13. [SMP 3.4 — Jaring-Jaring Bangun Ruang](smp/materi-final/13-jaring-jaring-bangun-ruang.md)
14. [SMP 3.5 — Transformasi Geometri](smp/materi-final/14-transformasi-geometri.md)
15. [SMP 3.6 — Luas dan Volume Bangun Ruang](smp/materi-final/15-luas-dan-volume-bangun-ruang.md)
16. [SMP 4.1 — Statistika/Pengolahan Data](smp/materi-final/16-statistika-pengolahan-data.md)
17. [SMP 4.2 — Peluang](smp/materi-final/17-peluang.md)

Daftar di atas merupakan daftar kerja wajib, bukan penilaian bahwa seluruh materi telah selesai diperiksa silang.

## 3. Peta prasyarat awal (hipotesis untuk diuji)

Peta ini menggambarkan relasi konseptual yang diperkirakan perlu diperiksa. Panah berarti “umumnya menjadi bekal/prasyarat bagi”, bukan selalu prasyarat formal mutlak untuk setiap butir.

### 3.1 Fondasi bilangan dan pemodelan
- **1.1 Sifat Bilangan → 1.2 Estimasi:** operasi bilangan, nilai tempat, sifat operasi, pecahan/desimal, pangkat/akar dan besaran menjadi fondasi untuk menaksir dan menilai kewajaran.
- **1.1 + 1.2 → 1.3 Rasio:** perhitungan pecahan/desimal/persen, perkiraan besaran, dan pemeriksaan kewajaran mendukung rasio, proporsi, skala, serta laju.
- **1.1 → 2.4 Bentuk Aljabar:** operasi bilangan dan sifat komutatif/asosiatif/distributif menjadi dasar operasi pada suku dan bentuk aljabar.
- **1.2 ↔ 2.2/2.3/2.4/2.5/2.6:** estimasi dapat menjadi strategi pemeriksaan kewajaran hasil model aljabar, tetapi bukan pengganti penyelesaian eksak.

### 3.2 Jalur aljabar
- **2.4 Bentuk Aljabar → 2.1 Persamaan Linear Satu Variabel:** menyederhanakan ekspresi, sifat kesetaraan, substitusi, dan operasi invers.
- **2.1 → 2.2 Pertidaksamaan Linear Satu Variabel:** manipulasi ekspresi dan operasi pada kedua ruas; perlu perhatian khusus pada pembalikan tanda ketika dikali/dibagi bilangan negatif dan domain konteks.
- **2.4 + 2.1 → 2.3 SPLDV:** variabel, ekspresi linear, persamaan, substitusi, eliminasi, dan interpretasi pasangan solusi.
- **2.4 + 2.1 → 2.5 Fungsi:** notasi aljabar, substitusi input, ekspresi keluaran, persamaan sederhana; audit perlu memastikan relasi/fungsi tidak direduksi hanya menjadi rumus linear.
- **1.3 + 2.1 → 2.4/2.5:** rasio, laju, proporsi dan model kontekstual dapat muncul dalam SPLDV dan fungsi. Periksa batas makna “rasio”, “laju”, “variabel bebas/terikat”, domain, kodomain, dan range.
- **2.4 + 2.1 + 2.5 → 2.6 Barisan dan Deret:** pola suku, aturan eksplisit/rekursif, variabel posisi, suku ke-n, dan jumlah suku. Fungsi dapat membantu memodelkan suku sebagai fungsi posisi, tetapi jangan memaksakan formalisme fungsi jika tidak diajarkan sebagai prasyarat eksplisit.

### 3.3 Jalur geometri
- **1.1 + 1.3 → 3.1–3.6:** operasi bilangan, pecahan, rasio, skala, satuan, dan proporsi menjadi bekal perhitungan geometri.
- **3.1 Sudut → 3.2 Pythagoras:** pengenalan segitiga dan sudut siku-siku menjadi prasyarat identifikasi kondisi penggunaan teorema Pythagoras.
- **3.1 + 1.3 → 3.3 Kekongruenan dan Kesebangunan:** relasi sudut, korespondensi titik/sisi, rasio sisi, dan faktor skala.
- **3.2 + 3.3 → 3.4 Jaring-Jaring Bangun Ruang:** Pythagoras dapat dibutuhkan untuk panjang pada bidang/bangun tertentu; kesebangunan/ukuran dan korespondensi mendukung interpretasi ukuran bidang, tetapi audit harus memastikan materi jaring-jaring tidak mengandaikan teknik yang belum diperkenalkan.
- **3.1 + 3.2 + 3.3 → 3.5 Transformasi Geometri:** sudut, jarak, kesebangunan, faktor skala, koordinat, dan invariant. Periksa pemisahan transformasi isometri (translasi, refleksi, rotasi) dari dilatasi.
- **3.2 + 3.3 + 3.4 → 3.6 Luas dan Volume:** luas alas, tinggi tegak, tinggi sisi/rusuk, jaring-jaring, skala, dan Pythagoras untuk panjang yang diperlukan. Audit harus memastikan rumus luas/volume tidak menggunakan “tinggi” yang berbeda tanpa penamaan tegas.

### 3.4 Jalur data dan peluang
- **1.1 + 1.2 → 4.1 Statistika:** operasi pecahan/desimal, pembulatan, perbandingan besaran, dan pemeriksaan kewajaran hasil.
- **4.1 → 4.2 Peluang:** tabel frekuensi, pencatatan hasil, frekuensi relatif, dan interpretasi data percobaan menjadi bekal peluang empiris.
- **1.1 + 1.3 → 4.2:** pecahan, rasio, persen, dan proporsi diperlukan untuk menyatakan peluang teoretis/empiris dan frekuensi harapan.
- **4.2 → 4.1 (umpan balik interpretasi):** hasil percobaan peluang dapat diringkas sebagai data; hubungan ini bersifat aplikasi lintas topik, bukan prasyarat satu arah.

### 3.5 Catatan terhadap urutan bab
Nomor bab dipertahankan sebagai struktur repo. Peta prasyarat tidak mengusulkan pemindahan urutan materi sebelum pemeriksaan isi. Audit akan membedakan:
- prasyarat keras: konsep harus dikuasai agar prosedur/argumen berikutnya bermakna;
- prasyarat lunak: membantu tetapi dapat diajarkan ulang dalam konteks;
- koneksi/penerapan: konsep dipakai kembali, bukan syarat untuk memulai bab;
- pengayaan: memperluas pemahaman namun bukan fondasi wajib.

## 4. Catatan awal P0 — prioritas pemeriksaan, belum temuan terkonfirmasi

> **Penting:** tabel ini adalah baseline screening. Setelah review langsung, status screening dibaca bersama hasil CA-001–CA-007 di §13–§18. Label P0 adalah prioritas pemeriksaan, bukan otomatis temuan kesalahan.

| ID awal | Jalur yang diperiksa | Risiko yang perlu diuji | Kriteria keputusan |
|---|---|---|---|
| P0-SCR-01 | 1.1 → 1.2 → 1.3 | Apakah estimasi memakai pemahaman nilai tempat/operasi yang sudah diajarkan; apakah rasio mengasumsikan operasi pecahan, desimal, persen dan proporsi tanpa pengantar? | Tidak ada prosedur yang bergantung pada konsep belum dikenalkan; istilah dan contoh konsisten. |
| P0-SCR-02 | 1.3 → 2.3/2.5 | Apakah rasio/laju pada bab rasio berubah makna ketika dipakai sebagai gradien/laju perubahan atau aturan fungsi? | Bedakan rasio dua besaran, laju satuan, laju perubahan, dan aturan fungsi; satuan serta variabel dinyatakan. |
| P0-SCR-03 | 2.1 → 2.2/2.3/2.4/2.5/2.6 | Apakah manipulasi bentuk aljabar, tanda negatif, substitusi, dan sifat kesetaraan diterapkan konsisten pada semua bab? | Tidak ada aturan operasi yang bertentangan; pembalikan tanda pertidaksamaan diberi syarat tepat. |
| P0-SCR-04 | 2.2/2.3 → 2.4 | Apakah transisi dari satu variabel ke dua variabel jelas; apakah solusi SPLDV diuji pada kedua persamaan dan ditafsirkan dalam konteks? | Notasi variabel konsisten, eliminasi/substitusi sahih, solusi memenuhi sistem dan domain konteks. |
| P0-SCR-05 | 2.5 → 2.6 | Apakah suku ke-n diposisikan sebagai pola/aturan terhadap posisi dengan istilah dan domain yang benar; apakah deret dibedakan dari barisan? | Barisan = daftar suku; deret = penjumlahan suku; indeks/posisi dan domain dinyatakan. |
| P0-SCR-06 | 3.1 → 3.2 → 3.3 | Apakah sudut siku-siku, korespondensi sudut/sisi, rasio dan faktor skala digunakan tanpa perubahan definisi? | Syarat segitiga siku-siku, korespondensi, kriteria kongruensi/kesebangunan dan rasio dinyatakan benar. |
| P0-SCR-07 | 3.2/3.3/3.4 → 3.6 | Apakah tinggi tegak, tinggi sisi tegak, apotema, rusuk, garis pelukis, luas permukaan dan volume dibedakan konsisten? | Setiap simbol/tinggi mengacu pada ruas yang tepat; rumus cocok dengan geometri yang digambar. |
| P0-SCR-08 | 3.3 ↔ 3.5 → 3.6 | Apakah faktor skala panjang dan faktor skala luas/volume tidak tertukar; apakah dilatasi dibedakan dari isometri? | Panjang, luas, dan volume memakai faktor yang sesuai; invariant transformasi dinyatakan tepat. |
| P0-SCR-09 | 4.1 → 4.2 | Apakah frekuensi, frekuensi relatif, peluang empiris, peluang teoretis, dan frekuensi harapan dibedakan? | Tidak menyamakan proporsi sampel dengan peluang teoretis; asumsi hasil sama mungkin dan ukuran sampel dinyatakan. |
| P0-SCR-10 | Semua 17 bab | Apakah label inti TKA, pendukung/prasyarat, dan pengayaan konsisten dengan sumber resmi; apakah klaim level/format soal tidak melampaui sumber? | Setiap klaim TKA dapat ditelusuri ke acuan resmi; CP/pedagogi diberi label terpisah. |
| P0-SCR-11 | Semua bab | Apakah definisi, simbol, satuan, konvensi pembulatan, format jawaban, serta notasi setara berubah tanpa penjelasan? | Kamus istilah/notasi bersama tidak mengandung konflik atau pengecualian tanpa alasan. |

**Aturan:** jangan mengubah materi hanya berdasarkan tabel screening ini. Auditor harus membuka bagian terkait, mengutip lokasi, memeriksa konteks dan soal, lalu menetapkan status berdasarkan bukti.

## 5. Matriks audit lintas bab yang wajib diisi

Gunakan satu baris per isu (bukan satu baris per bab). Kolom wajib:
- ID final (contoh `CA-001`);
- pasangan/jalur materi;
- file dan heading/nomor contoh/latihan pada setiap sisi;
- aspek (konsep, prasyarat, istilah, notasi, prosedur, cakupan, soal/kunci, representasi);
- bukti ringkas dari kedua sisi;
- status: `KONSISTEN`, `PERLU KLARIFIKASI`, `KONFLIK`, `BELUM DAPAT DIVERIFIKASI`;
- risiko: `P0`, `P1`, `P2`;
- keputusan dan alasan;
- tindakan (tidak perlu perubahan / klarifikasi / revisi);
- verifikasi pascarevisi;
- commit yang memuat perbaikan.

| ID | Jalur | Lokasi dan bukti | Status | Risiko | Keputusan/tindakan | Verifikasi/commit |
|---|---|---|---|---|---|---|
| CA-TEMPLATE | Belum diisi | Belum diaudit | BELUM DAPAT DIVERIFIKASI | — | Template | — |

## 6. Protokol review per pasangan dan per bab

Untuk setiap pasangan:
1. Ambil kedua dokumen dari `main` dan catat SHA/commit baseline.
2. Identifikasi konsep yang sama atau konsep yang menjadi input/output antarbab.
3. Bandingkan definisi, notasi, contoh, prosedur, satuan, dan syarat penggunaan.
4. Telusuri minimal satu contoh kerja dan satu butir latihan/kunci yang memakai konsep lintas bab, bila tersedia.
5. Hitung ulang butir terdampak secara independen; untuk gambar, periksa apakah diagram benar-benar mendukung teks dan data.
6. Tentukan status dan risiko; jangan menaikkan ke P0 tanpa dampak kritis yang jelas.
7. Jika ada catatan yang terkait satu bab, tambahkan catatan di bab itu (lihat §7); jika dua bab terdampak, catat pada keduanya dengan ID temuan yang sama dan rujuk silang.
8. Sinkronkan prompt audit hanya jika mandat atau target catatan berubah.
9. Fetch ulang file yang diubah dari `main`, cek diff dan pastikan catatan audit tidak mengubah substansi tanpa sengaja.

## 7. Standar pencatatan langsung di bab yang dikomentari

Setiap bab yang mendapat temuan/komentar harus memiliki blok jejak audit pada bagian akhir dokumen (atau bagian audit yang sudah tersedia). Jangan membuat laporan audit bab terpisah. Gunakan format berikut dan pertahankan catatan lama; tambahkan entri baru, jangan menimpa riwayat:

```markdown
### Cross-audit CA-XXX — [judul isu] (31 Desember 2026)
- **Status:** KONSISTEN / PERLU KLARIFIKASI / KONFLIK / BELUM DAPAT DIVERIFIKASI
- **Risiko:** P0 / P1 / P2
- **Materi pembanding:** [nomor dan nama bab + link]
- **Lokasi yang diperiksa:** [heading, contoh/latihan, nomor butir]
- **Bukti dan analisis:** [perbandingan ringkas; kutip seperlunya]
- **Keputusan:** [dipertahankan / diperjelas / direvisi / menunggu bukti]
- **Tindakan/revisi:** [perubahan persis atau alasan tidak ada perubahan]
- **Verifikasi:** [hitung ulang, fetch ulang, diff, sumber]
- **Commit:** [SHA setelah perubahan; isi setelah commit tersedia]
```

Bila satu isu menyentuh dua bab, blok yang sama dimasukkan pada kedua bab dengan ID CA yang sama, tetapi analisis dan tindakan spesifik per bab. Di dokumen ini, log temuan memuat satu rekaman induk dan link ke catatan di kedua bab.

## 8. Klasifikasi risiko

- **P0 — kritis:** kesalahan konsep/matematika/kunci yang dapat mengajarkan hal salah; prasyarat penting hilang sehingga prosedur inti tidak dapat dipahami; kontradiksi antarbab yang memengaruhi jawaban; klaim cakupan/format resmi yang secara material menyesatkan.
- **P1 — tinggi:** istilah atau notasi tidak konsisten, representasi/prosedur tidak tersambung, prasyarat lunak tidak dijelaskan, atau butir ambigu yang mengganggu pemahaman/asesmen tetapi tidak menyebabkan kesalahan inti sistematis.
- **P2 — moderat/editorial:** konsistensi gaya, contoh tambahan, pengulangan, tata letak, atau penyempurnaan tanpa dampak substansi langsung.

Status screening bukan status final. Risiko final harus disertai justifikasi.

## 9. Urutan eksekusi yang disarankan

### Paket A — Fondasi dan aljabar
1. 1.1 ↔ 1.2 ↔ 1.3
2. 1.1/1.3 ↔ 2.1
3. 2.1 ↔ 2.2 ↔ 2.3
4. 2.1/2.2/1.3 ↔ 2.4
5. 2.1/2.2 ↔ 2.5
6. 2.1/2.5 ↔ 2.6

### Paket B — Geometri
1. 1.1/1.3 ↔ 3.1
2. 3.1 ↔ 3.2
3. 3.1/1.3 ↔ 3.3
4. 3.2/3.3 ↔ 3.4
5. 3.1/3.2/3.3 ↔ 3.5
6. 3.2/3.3/3.4/1.3 ↔ 3.6

### Paket C — Data dan peluang
1. 1.1/1.2 ↔ 4.1
2. 1.1/1.3/4.1 ↔ 4.2

### Paket D — Audit paket menyeluruh
- Konsistensi label cakupan TKA/CP/pengayaan.
- Konsistensi notasi, satuan, istilah, simbol dan konvensi.
- Keseimbangan tingkat kognitif dan format soal.
- Kualitas stimulus visual, tabel, grafik dan diagram.
- Keselarasan contoh, latihan, kunci, pembahasan, kisi-kisi dan strategi.

Paket A–D boleh dikerjakan paralel hanya jika tidak ada dua proses yang menulis file sama bersamaan. Untuk file yang sama, perubahan harus berurutan dan memakai SHA terbaru.

## 10. Sumber dan batas otoritas

1. ACUAN-UTAMA dan keputusan eksplisit pemilik materi: standar internal proyek.
2. Kerangka TKA/Peraturan BSKAP dan halaman resmi Pusmendik: otoritas untuk klaim cakupan/format TKA.
3. CP dan dokumen kurikulum resmi: konteks capaian pembelajaran, bukan pengganti kerangka TKA.
4. Referensi pedagogi/riset: dukungan metode mengajar, bukan penentu cakupan resmi.
5. Materi final dan prompt audit: objek yang diperiksa, bukan sumber untuk membenarkan dirinya sendiri.

Jika sumber bertentangan, catat sumber, tanggal/versi, dan ruang lingkup klaim; jangan diam-diam memilih salah satu.

## 11. Log pelaksanaan dan perubahan

| Tanggal | Paket/aktivitas | Materi terlibat | Hasil | Temuan CA | File bab yang diberi catatan | Commit |
|---|---|---|---|---|---|---|
| 31 Des 2026 | Baseline dan rancangan protokol | SMP 1.1–4.2 | Rancangan disiapkan; audit substantif belum dimulai | P0-SCR-01–11 masih screening | Belum ada | Akan diisi setelah commit |

## 12. Gerbang selesai

Audit silang hanya dapat dinyatakan selesai jika:
- seluruh 17 materi tercatat telah diperiksa;
- semua jalur prasyarat lintas bab yang relevan telah dinilai;
- tidak ada P0 terkonfirmasi yang masih terbuka;
- setiap P1 memiliki keputusan/tindak lanjut eksplisit;
- semua catatan yang relevan ditempel pada bab yang dikomentari;
- setiap revisi telah diperiksa ulang dan di-fetch dari `main`;
- daftar temuan, status, bukti, dan commit terlacak;
- klaim TKA dapat ditelusuri ke sumber resmi;
- batas audit (skrip yang tidak dijalankan, gambar yang tidak tersedia, sumber yang belum dapat diverifikasi) dinyatakan jelas.

**Tidak boleh menyebut “selesai” atau “lulus cross-audit” sebelum seluruh gerbang ini dipenuhi.**


## 13. Hasil audit substantif — CA-001: penomoran dan peta dependensi aljabar

**Tanggal pemeriksaan:** 31 Desember 2026  
**Status:** KONSISTEN setelah koreksi register  
**Risiko:** P1 (risiko navigasi dan salah rujuk pada dokumen cross-audit; tidak ditemukan salah nomor pada judul materi final setelah dibandingkan dengan ACUAN-UTAMA).

### Bukti dan keputusan

Acuan kanonik pada ACUAN-UTAMA §30.32.8, §30.32.9, dan §30.52–§30.55 menetapkan nomor materi sebagai berikut:

| Nomor kanonik | Materi final | File |
|---|---|---|
| SMP 2.4 | Bentuk Aljabar | [04-bentuk-aljabar.md](smp/materi-final/04-bentuk-aljabar.md) |
| SMP 2.1 | Persamaan Linear Satu Variabel | [05-persamaan-linear-satu-variabel.md](smp/materi-final/05-persamaan-linear-satu-variabel.md) |
| SMP 2.2 | Pertidaksamaan Linear Satu Variabel | [06-pertidaksamaan-linear-satu-variabel.md](smp/materi-final/06-pertidaksamaan-linear-satu-variabel.md) |
| SMP 2.3 | Sistem Persamaan Linear Dua Variabel | [07-sistem-persamaan-linear-dua-variabel.md](smp/materi-final/07-sistem-persamaan-linear-dua-variabel.md) |
| SMP 2.5 | Fungsi | [08-fungsi.md](smp/materi-final/08-fungsi.md) |
| SMP 2.6 | Barisan dan Deret | [09-barisan-dan-deret.md](smp/materi-final/09-barisan-dan-deret.md) |

Nomor 2.4 Bentuk Aljabar adalah penempatan pedagogis yang disengaja sebagai fondasi sebelum 2.1–2.3, bukan salah urut file. HTML awal memang memakai 2.1 Persamaan, 2.2 Pertidaksamaan, 2.3 SPLDV, dan 2.4 Operasi Aljabar; nomor sumber HTML dan nomor pedagogis materi final tidak boleh dipertukarkan.

**Temuan:** peta prasyarat awal `cross-audit.md` sebelumnya keliru menamai Bentuk Aljabar sebagai 2.1, Persamaan Linear sebagai 2.2, Pertidaksamaan sebagai 2.3, dan SPLDV sebagai 2.4. Kesalahan ada pada register cross-audit, bukan pada judul materi final maupun ACUAN-UTAMA.

**Keputusan:** koreksi label dan jalur dependensi di dokumen cross-audit agar mengikuti nomor kanonik di atas. Tidak mengubah substansi maupun nomor judul pada materi final. Jalur pedagogis yang dipertahankan: **2.4 Bentuk Aljabar → 2.1 Persamaan Linear → 2.2 Pertidaksamaan Linear**, dengan **2.3 SPLDV** menggunakan fondasi aljabar dan persamaan. Fungsi 2.5 dan Barisan/Deret 2.6 tetap bernomor sesuai acuan.

**Verifikasi:** judul, rujukan silang, diagnostik/prasyarat dan riwayat revisi pada kelima bab terkait diperiksa langsung dari `main`; ACUAN-UTAMA dibandingkan pada baris §30.32.8–§30.32.9 dan §30.52–§30.55. Tidak ada perubahan isi matematika bab.


## 14. Paket A — hasil pemeriksaan fondasi bilangan, estimasi, rasio, dan aljabar

### CA-005 — Bilangan → estimasi → rasio dan pemodelan
- **Status:** KONSISTEN pada sambungan yang diperiksa.
- **Risiko:** P2.
- **Materi:** SMP 1.1, 1.2, 1.3; sambungan ke SMP 2.3 SPLDV dan SMP 2.5 Fungsi.
- **Bukti:** SMP 1.1 menempatkan operasi dan sifat bilangan sebagai fondasi; SMP 1.2 membedakan estimasi dari hasil eksak serta menguji arah batas; SMP 1.3 mempertahankan urutan rasio, satuan unit rate, skala panjang sejenis, dan syarat model senilai/berbalik nilai.
- **Keputusan:** konsisten. Tidak ditemukan perubahan makna operasi bilangan ketika digunakan untuk estimasi/rasio. Rasio, laju perubahan, dan fungsi tetap dibedakan.
- **Catatan bab:** tersedia pada tiga materi terkait.

### CA-001 — Nomor kanonik dan dependensi aljabar
- **Status:** KONSISTEN setelah koreksi register.
- **Risiko:** P1 pada register cross-audit; judul materi final dan ACUAN-UTAMA sudah konsisten.
- **Bukti:** ACUAN-UTAMA §30.32.8–§30.32.9 dan §30.52–§30.55 menetapkan 2.4 Bentuk Aljabar → 2.1 Persamaan Linear → 2.2 Pertidaksamaan Linear; 2.3 adalah SPLDV. Peta awal cross-audit sebelumnya salah menempelkan nomor 2.1–2.4.
- **Keputusan:** label dan panah dependensi di dokumen ini dikoreksi; judul materi final tidak diubah.
- **Catatan bab:** SMP 1.1, 2.4, 2.1, 2.2, dan 2.3 memiliki blok CA-001.

**Batas pemeriksaan Paket A:** pemeriksaan silang mencakup definisi, urutan prasyarat, istilah/notasi, contoh representatif, dan batas cakupan. Ini bukan klaim bahwa seluruh latihan atau skrip verifikasi semua bab dijalankan ulang pada sesi ini.

## 15. Paket B — hasil pemeriksaan geometri

### CA-006 — Sudut → Pythagoras → kongruensi/kesebangunan
- **Status:** KONSISTEN pada sambungan yang diperiksa.
- **Risiko:** P2.
- **Materi:** SMP 3.1, 3.2, 3.3; koneksi ke 3.5.
- **Bukti:** SMP 3.1 mensyaratkan informasi eksplisit garis sejajar sebelum memakai sifat sudut sehadap/berseberangan dan mengidentifikasi sudut siku-siku 90°. SMP 3.2 membatasi Pythagoras pada segitiga siku-siku serta mengidentifikasi hipotenusa di depan sudut 90°. SMP 3.3 membedakan kongruen (ukuran sama) dari sebangun (sudut sama dan sisi sebanding), termasuk AA yang tidak membuktikan kongruensi.
- **Keputusan:** konsisten; tidak ditemukan pemakaian sifat sudut tanpa syarat atau penyamaan kongruen dengan sebangun pada bagian yang diperiksa.
- **Catatan bab:** SMP 3.1, 3.2, dan 3.3.

### CA-002 — Faktor skala panjang, luas, dan volume
- **Status:** KONSISTEN pada sambungan yang diperiksa.
- **Risiko:** P2.
- **Materi:** SMP 3.3, 3.5, 3.6.
- **Bukti:** SMP 3.3 memakai faktor luas k² untuk bangun sebangun; SMP 3.5 menyatakan dilatasi mengubah panjang menurut |k| dan luas menurut k², sementara translasi/refleksi/rotasi adalah isometri; SMP 3.6 membedakan luas permukaan k² dan volume k³ bila seluruh dimensi linear berubah dengan faktor sama, serta memberi kontra-kasus bila hanya tinggi berubah.
- **Keputusan:** konsisten. Syarat penggunaan k²/k³ dan pembedaan isometri/dilatasi dipertahankan.
- **Catatan bab:** SMP 3.3, 3.5, dan 3.6.

### CA-003 — Jaring-jaring dan pengukuran bangun ruang
- **Status:** KONSISTEN pada sambungan yang diperiksa.
- **Risiko:** P2.
- **Materi:** SMP 3.4 dan 3.6.
- **Bukti:** SMP 3.4 menguji bentuk, susunan, pasangan rusuk, dan lipatan jaring-jaring; luas permukaan hanya koneksi pendukung. SMP 3.6 mengukur volume prisma/limas/bola dan membedakan tinggi tegak, luas alas, luas permukaan, serta satuan persegi/kubik.
- **Keputusan:** konsisten; batas objek/jaring-jaring dan pengukuran volume tidak tercampur.
- **Catatan bab:** SMP 3.4 dan 3.6.

### CA-007 — Cek kewajaran hipotenusa
- **Status:** DIREVISI.
- **Risiko:** P1 (kelengkapan pemeriksaan kewajaran).
- **Materi:** SMP 3.2 Pythagoras.
- **Bukti:** a dan b didefinisikan sebagai kedua kaki, sedangkan c adalah hipotenusa. Bentuk lama hanya menuliskan b < c < a+b; bentuk ini tidak menyebut secara eksplisit bahwa a juga harus lebih pendek dari c.
- **Tindakan:** semua kemunculan diperjelas menjadi **a < c, b < c, dan c < a+b**. Contoh kaki 5 dan 7 menghasilkan c=√74≈8,60 dan memenuhi ketiga syarat.
- **Catatan bab:** blok CA-007 ditambahkan pada SMP 3.2.

**Batas pemeriksaan Paket B:** definisi, syarat, rumus faktor skala, terminologi tinggi, dan contoh representatif diperiksa. Tidak ada aset gambar terpisah yang diproduksi; spesifikasi visual pada materi tetap menjadi spesifikasi, bukan bukti aset telah dibuat.

## 16. Paket C — data dan peluang

### CA-004 — Statistika, frekuensi relatif, dan peluang
- **Status:** KONSISTEN pada sambungan yang diperiksa.
- **Risiko:** P2.
- **Materi:** SMP 4.1 dan 4.2.
- **Bukti:** SMP 4.1 mengolah data, frekuensi, mean, median, modus, range, dan perbandingan kelompok. SMP 4.2 membedakan peluang teoretis (dengan syarat hasil dasar sama mungkin), frekuensi relatif f/n dari seluruh percobaan, serta frekuensi harapan n×p sebagai perkiraan.
- **Keputusan:** konsisten; tidak ditemukan penyamaan frekuensi relatif sampel dengan peluang teoretis atau frekuensi harapan dengan hasil pasti pada bagian yang diperiksa.
- **Catatan bab:** SMP 4.1 dan 4.2.

**Batas pemeriksaan Paket C:** definisi, penyebut, syarat sama mungkin, interpretasi, dan contoh representatif diperiksa. Klaim hitung ulang 134/59 yang sudah tercantum pada riwayat masing-masing materi tetap merupakan klaim dari audit materi terdahulu; tidak dijalankan ulang sebagai skrip pada sesi cross-audit ini.

## 17. Catatan status dan cakupan pelaksanaan

- Inventaris 17/17 materi final: **dibaca dan diperiksa pada tingkat lintas bab**.
- Jalur lintas bab yang mendapat keputusan tertulis: CA-001 sampai CA-008.
- Temuan konflik matematis P0 terkonfirmasi dari jalur yang diperiksa: **0**.
- Temuan P1: CA-001 (kesalahan label di peta awal cross-audit, bukan pada materi final) dan CA-007 (cek kewajaran Pythagoras diperjelas).
- Temuan P2: tidak ada konflik; sambungan yang diperiksa dinyatakan konsisten.
- Setiap CA-001–CA-006 dan CA-008 dicatat pada bab-bab yang terlibat; CA-007 dicatat pada SMP 3.2.
- Pemeriksaan ini adalah cross-review dokumenter atas isi, definisi, prasyarat, dan contoh representatif. **Tidak** mengklaim menjalankan ulang seluruh skrip, semua butir, semua aset gambar, atau uji siswa untuk 17 materi.
- Klaim cakupan TKA dipertahankan sesuai atribusi dan batas akses sumber yang sudah tercatat pada setiap bab; CP, pedagogi, dan keputusan internal tidak dipakai sebagai pengganti kerangka TKA.
- Batas proyek tetap: branch `main` saja; tidak mengubah HTML; tidak membuat H5P; tidak deploy; tidak provisioning cloud.

## 18. Log pelaksanaan cross-audit

| Aktivitas | Materi | Hasil | Commit |
|---|---|---|---|
| Koreksi peta penomoran dan CA-001 | SMP 1.1, 2.4, 2.1, 2.2, 2.3 + cross-audit | Peta dependensi diperbaiki; catatan langsung di bab | `49048edf`; `d4d15983`; `43b08346`; `c29b89a5`; `8faa1942`; `d0134a80` |
| CA-005/006/002/003/004 catatan bab | SMP 1.1–1.3; 3.1–3.6; 4.1–4.2 | Sambungan konsep diperiksa; catatan ditempel pada bab terkait | `0de2bb1c`; `5e0b224e`; `f441d594`; `2da358b0`; `5063d3a1` |
| CA-007 Pythagoras | SMP 3.2 | Cek kewajaran kedua kaki diperjelas | `0b42d95d` |
| CA-008 Fungsi–barisan/deret | SMP 2.5 dan 2.6 | Pembedaan domain/input-output, posisi/suku, dan jumlah deret dicatat | `f2b7b649`; `c5a9bf06`; `66897de7` |

**Status akhir sesi:** audit silang tahap pertama selesai untuk seluruh 17 materi pada tingkat pemeriksaan lintas bab; **bukan** sertifikasi final bahwa setiap butir, skrip, dan aset seluruh 17 materi telah diuji ulang. Gerbang §12 tetap berlaku untuk audit final penuh.


## 19. CA-008 — Fungsi dan barisan/deret
- **Status:** KONSISTEN pada sambungan yang diperiksa.
- **Risiko:** P2.
- **Materi:** SMP 2.5 Fungsi; SMP 2.6 Barisan dan Deret; fondasi SMP 2.4 Bentuk Aljabar.
- **Bukti:** fungsi menetapkan tepat satu output untuk setiap input dan membedakan domain/kodomain/range. Barisan adalah daftar suku menurut posisi n; deret adalah penjumlahan suku; aₙ adalah satu nilai suku dan Sₙ adalah jumlah suku pertama. Rumus aₙ dapat dipandang sebagai aturan posisi-ke-nilai, tetapi pola konkret dan beda tetap tetap menjadi dasar pembelajaran.
- **Keputusan:** konsisten; tidak memaksakan formalisme fungsi sebagai prasyarat wajib untuk memulai pola konkret.
- **Catatan bab:** blok CA-008 ditambahkan pada SMP 2.5 dan 2.6.



## 20. Status penutupan screening awal P0-SCR

| Screening | Hasil setelah cross-review | Referensi CA / status |
|---|---|---|
| P0-SCR-01 Bilangan → estimasi → rasio | Konsisten pada sambungan yang diperiksa | CA-005 — KONSISTEN |
| P0-SCR-02 Rasio/laju → SPLDV/fungsi | Konsisten pada definisi rasio/unit rate/laju dan pemisahan aturan fungsi; pemeriksaan konteks soal secara menyeluruh masih dapat diperluas | CA-005, CA-008 — KONSISTEN pada bagian yang diperiksa |
| P0-SCR-03 Aljabar → persamaan/pertidaksamaan/fungsi/barisan | Nomor kanonik dikoreksi; prasyarat simbolik dan pembedaan aturan posisi ditinjau | CA-001, CA-008 — KONSISTEN setelah koreksi register |
| P0-SCR-04 Persamaan/pertidaksamaan → SPLDV | Urutan dan nomor kanonik dikoreksi; definisi sistem dan solusi tetap sesuai | CA-001 — KONSISTEN pada sambungan yang diperiksa |
| P0-SCR-05 Fungsi → barisan/deret | Suku sebagai nilai pada posisi dibedakan dari fungsi umum dan jumlah deret | CA-008 — KONSISTEN |
| P0-SCR-06 Sudut → Pythagoras → kesebangunan | Syarat siku-siku, hubungan sudut, dan kongruen/sebangun dibedakan | CA-006 — KONSISTEN |
| P0-SCR-07 Pythagoras/jaring-jaring → pengukuran | Terminologi tinggi tegak dan batas jaring-jaring/volume ditinjau; cek kewajaran Pythagoras diperjelas | CA-003, CA-007 — KONSISTEN setelah revisi |
| P0-SCR-08 Kesebangunan/dilatasi → skala luas/volume | Faktor panjang, luas k², volume k³, dan isometri dibedakan | CA-002 — KONSISTEN |
| P0-SCR-09 Statistika → peluang | Frekuensi data, peluang teoretis, frekuensi relatif, dan harapan dibedakan | CA-004 — KONSISTEN |
| P0-SCR-10 Label cakupan TKA/CP/pengayaan di seluruh 17 bab | Pemisahan dan atribusi dibaca pada setiap materi, tetapi audit ulang independen atas seluruh klaim sumber resmi per butir belum dilakukan | **BELUM DITUTUP** |
| P0-SCR-11 Istilah/notasi/satuan/pembulatan seluruh bab | Istilah kunci pada jalur yang diperiksa konsisten; sweep global semua simbol, satuan, dan konvensi lintas 17 bab belum selesai | **BELUM DITUTUP** |

**Kesimpulan:** screening P0-SCR-01–09 telah memperoleh keputusan lintas bab berdasarkan bagian yang diperiksa. P0-SCR-10 dan P0-SCR-11 tetap terbuka untuk audit global sumber resmi dan kamus istilah/notasi. Karena itu status yang tepat adalah **cross-audit tahap pertama selesai; audit final penuh belum selesai**.


---

## 20. Tahap kedua — verifikasi sumber resmi P0-SCR-10 dan baseline P0-SCR-11

**Tanggal:** 31 Desember 2026  
**Branch:** `main`  
**Baseline cross-audit sebelum addendum:** blob `50e6772f3b7f160ab0b7291802f3896bc6ba929e`  
**Status sesi:** verifikasi sumber primer dan pemetaan awal selesai; kedua gerbang global belum ditutup.

### 20.1 Sumber primer yang diperiksa

Sumber otoritatif untuk klaim cakupan TKA SMP adalah **Peraturan Kepala BSKAP Nomor 047/H/AN/2025 tentang Kerangka Asesmen TKA Jenjang SD/MI/Sederajat dan SMP/MTs/Sederajat**, khususnya Lampiran bagian Matematika SMP, tabel muatan dan kompetensi (halaman cetak 21–25).

URL resmi:
- https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf

Bagian yang diverifikasi:
- Elemen: Bilangan, Aljabar, Geometri dan Pengukuran, Data dan Peluang.
- Level kognitif: Pengetahuan dan Pemahaman, Aplikasi, Penalaran.
- Bentuk soal: pilihan ganda sederhana, PGK MCMA, PGK kategori; jenis soal tunggal dan grup.
- Submateri: bilangan real; PLSV, PtLSV, SPLDV; bentuk aljabar; fungsi; barisan dan deret berhingga; hubungan sudut; Pythagoras; kongruensi/kesebangunan; jaring-jaring prisma/tabung/limas/kerucut; transformasi tunggal; pengukuran; statistika; peluang kejadian tunggal.

**Batas penting:** CP Kurikulum Merdeka, materi pedagogis, dan pengayaan tidak otomatis menjadi cakupan eksplisit TKA. Tabel resmi TKA adalah dasar label cakupan; CP adalah sumber terpisah untuk menjelaskan kebutuhan pembelajaran yang lebih luas.

### 20.2 Matriks pemetaan awal seluruh 17 materi

| File materi | Pemetaan terhadap kerangka resmi TKA SMP | Status pemetaan |
|---|---|---|
| 01 Sifat Bilangan | Bilangan real: sifat/perbandingan, operasi, faktorisasi prima, rasional/irasional, pangkat bulat, akar, notasi ilmiah | TERPETAKAN |
| 02 Estimasi | Estimasi/perkiraan hasil perhitungan; juga strategi lintas submateri | TERPETAKAN |
| 03 Rasio | Rasio: skala, proporsi, laju perubahan; senilai dan berbalik nilai | TERPETAKAN |
| 04 Bentuk Aljabar | Bentuk aljabar; sifat komutatif, asosiatif, distributif | TERPETAKAN |
| 05 Persamaan Linear Satu Variabel | Persamaan linear satu variabel | TERPETAKAN |
| 06 Pertidaksamaan Linear Satu Variabel | Pertidaksamaan linear satu variabel | TERPETAKAN |
| 07 SPLDV | Sistem persamaan linear dua variabel | TERPETAKAN |
| 08 Fungsi | Relasi/fungsi; domain, kodomain, range dan penyajian | TERPETAKAN |
| 09 Barisan dan Deret | Barisan berhingga dan deret berhingga | TERPETAKAN |
| 10 Sudut | Hubungan sudut pada garis berpotongan/sejajar dan sudut segitiga | TERPETAKAN |
| 11 Pythagoras | Teorema Pythagoras | TERPETAKAN |
| 12 Kekongruenan dan Kesebangunan | Kekongruenan dan kesebangunan bangun datar | TERPETAKAN |
| 13 Jaring-jaring Bangun Ruang | Jaring-jaring prisma, tabung, limas, kerucut | TERPETAKAN |
| 14 Transformasi Geometri | Transformasi tunggal: refleksi, translasi, rotasi, dilatasi pada titik/garis/bangun datar | TERPETAKAN |
| 15 Luas dan Volume Bangun Ruang | Keliling/luas daerah segi banyak dan lingkaran; volume prisma, limas, bola | TERPETAKAN dengan batas |
| 16 Statistika/Pengolahan Data | Perumusan pertanyaan, penyajian/interpretasi; mean, median, modus, range; perbandingan pusat/sebaran | TERPETAKAN |
| 17 Peluang | Peluang dan frekuensi relatif kejadian tunggal | TERPETAKAN |

Pemetaan tabel ini hanya memastikan setiap judul materi memiliki pasangan pada kerangka resmi. Ini **belum membuktikan setiap subbagian, contoh, latihan, soal transfer, dan klaim level kognitif pada file telah tepat**.

### 20.3 Batas cakupan yang wajib dipertahankan

1. **Volume:** kerangka TKA menyebut volume prisma, limas, dan bola. Volume tabung dan kerucut tidak tercantum sebagai submateri eksplisit pada baris Pengukuran TKA SMP. Jika tetap diajarkan, labeli sebagai CP/pengayaan/pendukung sesuai bukti kurikulum; jangan klaim sebagai cakupan eksplisit TKA.
2. **Jaring-jaring:** prisma, tabung, limas, dan kerucut secara eksplisit tercantum pada submateri Objek Geometri. Jangan mencampur submateri jaring-jaring ini dengan daftar bangun pada submateri volume.
3. **Peluang:** rumusan eksplisitnya adalah peluang dan frekuensi relatif dari kejadian tunggal. Materi lebih luas seperti distribusi atau kejadian majemuk tidak boleh diberi label inti TKA tanpa dasar sumber yang eksplisit.
4. **Barisan/deret:** kerangka menyebut barisan berhingga dan deret berhingga; rumus/jenis lanjutan harus diberi label yang proporsional, bukan diasumsikan seluruhnya wajib.
5. **Fungsi:** domain, kodomain, range dan penyajian semuanya disebut eksplisit; jangan menghilangkan kodomain dari definisi/representasi fungsi.
6. **Transformasi:** kerangka menyebut transformasi tunggal terhadap titik, garis, dan bangun datar; jangan otomatis mengklaim komposisi transformasi sebagai cakupan eksplisit.

### 20.4 Baseline P0-SCR-11 — audit istilah, simbol, satuan, dan konvensi

Pemeriksaan awal pada 17 file menunjukkan sejumlah konvensi sudah dinyatakan eksplisit, tetapi belum cukup untuk menyatakan konsisten secara global:
- Pythagoras membedakan kuadrat panjang dan panjang, meminta satuan sisi sama, serta menetapkan hipotenusa sebagai sisi terpanjang.
- Kesebangunan menggunakan faktor skala panjang dan kuadrat faktor skala untuk luas.
- Luas/volume memisahkan satuan persegi dan kubik serta memberi aturan bentuk eksak dengan π.
- Statistika membedakan mean data tunggal dan mean berfrekuensi.
- Peluang membedakan peluang tak bersatuan, frekuensi relatif, dan frekuensi harapan yang menyatakan banyak kejadian.
- Transformasi menyebut arah rotasi dan aturan koordinat; pemeriksaan seluruh pusat transformasi belum selesai.

**Risiko pemeriksaan lanjutan:** notasi (a_n)/(S_n), indeks mulai, domain fungsi, simbol ketaksamaan, tanda desimal/pemisah ribuan, penggunaan satuan pada laju, penamaan tinggi tegak/tinggi sisi/garis pelukis, dan aturan pembulatan.

Belum ada konflik global P0 yang dapat ditetapkan hanya dari sweep awal ini. Status yang benar adalah **PARTIAL / BELUM DAPAT DITUTUP** sampai seluruh pemakaian aktual dan butir soal diverifikasi.

### 20.5 Pemeriksaan butir yang masih wajib

Untuk setiap 17 materi, auditor tahap berikutnya wajib:
1. Inventaris semua contoh, latihan, soal transfer, opsi, kunci, pembahasan, dan stimulus.
2. Hitung ulang setiap butir secara independen; jangan menggunakan kunci sebagai sumber kebenaran.
3. Verifikasi kecukupan informasi, asumsi, domain, satuan, pembulatan, dan ketunggalan/kemajemukan jawaban.
4. Cocokkan setiap butir dengan submateri TKA/CP/pengayaan dan level kognitif secara terpisah.
5. Catat nomor butir dan hasil perhitungan dalam log per materi; setiap koreksi harus disertai fetch ulang dan SHA baru.

### 20.6 Keputusan sesi

- P0-SCR-10: **PARTIAL** — sumber primer berhasil dibaca dan seluruh 17 judul dipetakan; audit per klaim dan per butir belum selesai.
- P0-SCR-11: **PARTIAL** — baseline notasi telah dipindai; pemeriksaan pemakaian global dan seluruh butir belum selesai.
- Audit hitung ulang seluruh butir: **BELUM DIMULAI SEBAGAI SWEEP MENYELURUH**.
- Tidak ada perubahan pada materi final atau HTML sumber dalam sesi addendum ini.
- Tidak ada H5P, deployment, provisioning, atau branch baru.


## 21. Siklus audit lanjutan — 31 Desember 2026

**Status:** PARTIAL — acceptance akhir belum lulus.

- Seluruh 17 materi dibaca ulang pada bagian contoh, latihan, kunci, dan transfer; dilakukan pemeriksaan aritmetika/aljabar/koordinat/satuan secara terarah. Catatan hasil dan batas pemeriksaan ditempel pada masing-masing file.
- Notasi yang ditinjau: koma desimal, titik pemisah ribuan, simbol relasi, indeks (a_n) dan jumlah (S_n), domain-kodomain-range, satuan panjang/luas/volume, satuan laju, sudut, faktor skala, dan peluang.
- **Temuan terkonfirmasi:** SMP 2.3 memiliki judul Contoh 2 yang tidak sesuai isi. Koefisien (y) kedua persamaan sudah sama-sama +2, sehingga judul diperbaiki menjadi “Eliminasi dengan koefisien y yang sama”. Isi hitung dan kunci ((4,2)) tetap benar. Commit: `ac88afa8f9d9fd654eba1375379d08a56b70d6dd`.
- Pada item-item representatif yang disebut di catatan bab, tidak ditemukan ketidakcocokan hitung/kunci. Ini bukan klaim seluruh butir sudah dihitung ulang.
- Catatan siklus lanjutan ditempelkan pada seluruh 17 file; setiap catatan menyatakan PARTIAL dan menyebut batas cakupannya.

### Gerbang acceptance

**BELUM LULUS / BELUM DITUTUP.** Belum ada ledger item-level terpadu untuk semua contoh, latihan, transfer, diagnostik, seluruh opsi/distraktor PG/PGK, stimulus, satuan, pembulatan, dan cakupan TKA di 17 bab. Karena itu tidak ada klaim acceptance final atau CI PASS baru. Status baru boleh ditutup setelah ledger 17/17 lengkap, semua ketidakcocokan diselesaikan, catatan bab direkonsiliasi, dan HEAD `main` diverifikasi.

Tidak ada perubahan HTML, H5P, deployment, provisioning, atau branch baru.


---

## 22. Ledger item-level dan gerbang acceptance — 31 Desember 2026

**Status:** **CONTENT CROSS-CHECK PASS; STRICT BLIND ACCEPTANCE NOT CERTIFIED.** Bagian ini menggantikan status PARTIAL awal pada §21 untuk inventaris dan rekonsiliasi, tetapi menahan acceptance akhir karena persyaratan key-hidden belum dipenuhi.

### 22.1 Inventaris dan rekonsiliasi

Ledger: `materi matematika/ledger-item-level-17-materi.md`.

| Cakupan | Hasil |
|---|---:|
| Materi final | 17/17 |
| Contoh kerja | 116 |
| Latihan dengan kunci bernomor cocok | 385/385 |
| PG | 35 |
| PGK (MCMA/Kategori) | 19 |
| Soal transfer | 70 |
| Nomor kunci hilang/ganda | 0 |
| Mismatch hitung/kunci terkonfirmasi | 0 |

PG/PGK termasuk di dalam 385 latihan. Opsi PG dan setiap pernyataan PGK ditinjau terhadap hasil matematis; stimulus teks, data diagram, koordinat, domain, satuan, dan asumsi konteks diperiksa. Soal transfer ditinjau sesuai kriteria jawaban terbuka dan panduan jawaban yang tersedia.

### 22.2 Koreksi yang diterapkan

1. **SMP 2.3 SPLDV — label Contoh 2:** judul diperbaiki karena koefisien (y) sudah sama-sama +2. Isi hitung dan kunci (4,2) tidak berubah. Commit: `ac88afa8f9d9fd654eba1375379d08a56b70d6dd`.
2. **SMP 4.2 Peluang — interpretasi sampel:** redaksi Contoh 8 diperjelas agar satu observasi sampel 100 lemparan yang lebih dekat pada 0,5 tidak dianggap bukti kestabilan umum. Hasil A=0,70 dan B=0,56 benar. Commit: `68071466fa7ec044012432849b2604c9b6baae32`.

Tidak ditemukan mismatch hitung/kunci lain pada cross-check ini.

### 22.3 Status per bab

Semua 17 file materi final memiliki bagian **Acceptance konten item-level — 31 Desember 2026** dan menunjuk ke ledger. Catatan PASS per bab adalah **content desk cross-check**, bukan bukti bahwa hasil hitung independen telah dicatat per item atau prosedur key-blinded telah dilakukan.

### 22.4 Batas dan keputusan acceptance

- **Selesai:** inventaris 17/17, rekonsiliasi nomor 385/385, inventaris 116 contoh, review 35 PG + 19 PGK, dan inventaris 70 soal transfer. Pemeriksaan matematis terarah telah dilakukan pada naskah dan kunci.
- **Belum tersertifikasi:** ledger saat ini merekam kunci terbitan untuk rekonsiliasi, bukan kolom hasil hitung independen yang terpisah bagi setiap butir. Prompt dan kunci berada dalam file Markdown yang sama dan teks kunci terlihat saat inventaris.
- Karena pengguna secara eksplisit meminta hitung ulang tanpa melihat kunci, **acceptance akhir ditahan** sampai worksheet key-hidden dibuat, setiap butir dihitung dan hasil independennya dicatat tanpa membuka kunci, lalu hasil tersebut baru dibandingkan dengan kunci.
- Aset visual pendukung yang belum diproduksi tetap berstatus produksi; butir yang ada menggunakan data teks yang cukup. Tidak ada HTML, H5P, deployment, provisioning, atau branch selain `main` yang diubah.

### 22.5 HEAD untuk kelanjutan

Semua perubahan sampai bagian ini berada di branch `main`. Status CI pada HEAD register tidak PASS: GitHub menunjukkan `pending`, tanpa status checks dan tanpa workflow run. Ini tidak membatalkan cross-check konten, tetapi juga tidak boleh disebut CI PASS.

## 23. Rekonsiliasi acceptance dan status gerbang — 2 Januari 2027

**Tujuan:** menyatukan hasil CA-001–CA-008, screening P0-SCR, ledger item-level, dan gerbang §12 tanpa menaikkan status melampaui bukti.

**Baseline rekonsiliasi:** branch `main`; cross-audit blob `88a734bd23b30afe4994477dccd7106f4aa70e88`; ledger item-level blob `ef1012ede1b191bf17059f8e42c23f376231b2a2`. Semua perubahan/rujukan harus di-fetch ulang dari HEAD setelah commit addendum ini.

### 23.1 Keputusan per CA

| ID | Hasil yang tercatat | Batas bukti | Status acceptance |
|---|---|---|---|
| CA-001 | Nomor kanonik dan dependensi aljabar konsisten setelah koreksi register. | Keputusan berlaku pada sambungan dan label yang diperiksa; bukan sertifikasi seluruh butir bab. | AUTHOR-ADDRESSED; hasil substantif tercatat |
| CA-002 | Faktor skala panjang, luas, dan volume dibedakan konsisten. | Sambungan konsep yang diperiksa. | AUTHOR-ADDRESSED; hasil substantif tercatat |
| CA-003 | Terminologi jaring-jaring dan pengukuran ditinjau. | Sambungan konsep yang diperiksa. | AUTHOR-ADDRESSED; hasil substantif tercatat |
| CA-004 | Statistika, frekuensi relatif, peluang teoretis, dan harapan dibedakan. | Sambungan konsep yang diperiksa. | AUTHOR-ADDRESSED; hasil substantif tercatat |
| CA-005 | Bilangan, estimasi, rasio, unit rate, dan pemodelan konsisten pada sambungan yang diperiksa. | Pemeriksaan konteks soal secara menyeluruh masih dapat diperluas. | AUTHOR-ADDRESSED; hasil substantif tercatat |
| CA-006 | Sudut, Pythagoras, kongruensi, dan kesebangunan konsisten pada sambungan yang diperiksa. | Sambungan konsep yang diperiksa. | AUTHOR-ADDRESSED; hasil substantif tercatat |
| CA-007 | Cek kewajaran Pythagoras diperjelas melalui revisi SMP 3.2. | Perlu dipahami sebagai koreksi/penajaman, bukan bukti audit seluruh butir. | AUTHOR-ADDRESSED; revisi tercatat |
| CA-008 | Fungsi, input-output, posisi/suku barisan, dan jumlah deret dibedakan. | Sambungan konsep yang diperiksa. | AUTHOR-ADDRESSED; hasil substantif tercatat |

AUTHOR-ADDRESSED tidak sama dengan INDEPENDENTLY-CLOSED. Tidak ada CA yang dinaikkan menjadi independently closed tanpa review independen yang sesuai.

### 23.2 Rekonsiliasi gerbang §12

| Gerbang §12 | Bukti terkini | Keputusan |
|---|---|---|
| Seluruh 17 materi tercatat diperiksa | Inventaris 17/17 dan catatan CA pada materi terkait. | TERPENUHI untuk inventaris/review yang tercatat. |
| Semua jalur prasyarat relevan dinilai | CA-001–CA-008 dan P0-SCR-01–09 mempunyai hasil tertulis pada sambungan yang diperiksa. P0-SCR-02 masih menyebut perluasan konteks soal. | PARTIAL; tidak boleh diperluas menjadi klaim semua jalur dan semua item. |
| Tidak ada P0 terkonfirmasi yang terbuka | Tidak ada P0 kesalahan terkonfirmasi pada CA-001–CA-008; P0-SCR-10 dan P0-SCR-11 masih berstatus BELUM DITUTUP sebagai screening global. | BELUM TERPENUHI. |
| Setiap P1 memiliki keputusan/tindak lanjut | CA-001 dan CA-007 memiliki keputusan/revisi tertulis; catatan lainnya tercatat pada bab terkait. | TERPENUHI pada P1 yang teridentifikasi; tetap tunduk pada verifikasi catatan/commit. |
| Catatan relevan ditempel pada bab terkait | Log §18 menyebut catatan CA-001–CA-008 telah ditambahkan pada bab yang terlibat. | TERCATAT; provenance file/commit tetap harus dipelihara. |
| Setiap revisi di-fetch ulang dari main | Riwayat commit tersedia; fetch pascaperubahan untuk baseline rekonsiliasi ini wajib dilakukan. | PARTIAL sampai verifikasi pascakomit addendum. |
| Klaim TKA dapat ditelusuri ke sumber resmi | Sumber primer dan pemetaan judul tercatat pada §20.1–20.2. Audit per klaim/subbagian/butir belum lengkap. | PARTIAL; P0-SCR-10 tetap terbuka. |
| Batas audit dinyatakan | §20.3–20.6 dan ledger §8–§11 menyatakan batas pemeriksaan. | TERPENUHI. |

### 23.3 Batas acceptance ledger — 385 latihan

Ledger item-level mencatat 385 latihan dengan nomor kunci yang cocok, 116 contoh kerja, 35 PG, 19 PGK, dan 70 transfer. Namun, ledger secara eksplisit menyatakan bahwa prompt dan kunci terlihat bersamaan serta tidak ada rekaman hasil hitung independen key-hidden untuk seluruh 385 item.

Karena itu:
- `CONTENT DESK ACCEPTANCE PASS` hanya berlaku pada inventaris dan cross-check non-blind yang dijelaskan ledger;
- `STRICT BLIND ACCEPTANCE` tetap `NOT CERTIFIED`;
- tidak boleh menyebut 385 soal telah lulus hitung ulang key-hidden;
- penerimaan akhir ledger tetap ditahan sampai worksheet key-hidden per item tersedia, berisi hasil/jejak hitung independen sebelum kunci dibuka, lalu dilakukan rekonsiliasi hasil independen terhadap kunci.

### 23.4 Status akhir rekonsiliasi

**CROSS-AUDIT ACCEPTANCE: NOT CLOSED / NOT PASS.**

Alasan yang menentukan:
1. P0-SCR-10 (verifikasi klaim cakupan TKA/CP/pengayaan per klaim dan per butir) belum ditutup.
2. P0-SCR-11 (sweep global istilah, notasi, satuan, dan pembulatan pada 17 materi) belum ditutup.
3. Acceptance ledger 385 latihan belum memiliki bukti strict key-blinded per item.
4. Sejumlah hasil CA adalah keputusan pada sambungan yang diperiksa, bukan bukti bahwa semua butir lintas 17 materi telah diaudit ulang.

**Langkah penutupan berikutnya (urutan wajib):**
1. Buat worksheet key-hidden yang memuat prompt/item ID dan data soal saja; jangan sertakan kunci, pembahasan, atau jawaban terbitan.
2. Catat perhitungan/penalaran independen per item sebelum membuka kunci; simpan jejak yang dapat diaudit.
3. Setelah seluruh item yang diwajibkan selesai, buka kunci dan rekonsiliasi jawaban, distraktor, satuan, pembulatan, asumsi, dan ketunggalan jawaban.
4. Selesaikan P0-SCR-10 per klaim sumber dan per item; bedakan TKA eksplisit, CP, pengayaan, dan dukungan pedagogis.
5. Selesaikan P0-SCR-11 melalui sweep global semua istilah, simbol, satuan, indeks, desimal/pemisah ribuan, dan aturan pembulatan.
6. Periksa semua catatan bab, perbaikan, dan SHA dari `main`; tutup setiap temuan hanya dengan bukti yang sesuai.
7. Jalankan kembali matriks §23.2. Hanya jika seluruh gerbang wajib terpenuhi, acceptance dapat diajukan untuk penutupan.

Tidak ada perubahan pada materi final dalam addendum ini. Addendum ini merekonsiliasi status; bukan pengganti worksheet key-hidden dan bukan klaim bahwa audit global telah selesai.
