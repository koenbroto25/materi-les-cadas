# Cross-Audit Materi Matematika SD

**Repositori:** `koenbroto25/materi-les-cadas`  
**Branch kerja:** `main` saja  
**Lokasi materi:** `materi matematika/sd/materi-final/`  
**Tanggal dokumen:** 31 Desember 2026  
**Status dokumen:** PROTOKOL AUDIT — INVENTARIS AWAL TERIDENTIFIKASI; AUDIT MENYELURUH BELUM DIMULAI  
**Status acceptance SD:** HOLD / BELUM DITETAPKAN

---

## 1. Tujuan

Dokumen ini menjadi catatan kendali tunggal untuk cross-audit materi Matematika SD. Audit bertujuan memastikan seluruh materi final:
- benar secara matematis dan konsisten pada contoh, latihan, opsi, serta kunci;
- sesuai dengan cakupan TKA SD dan tidak mencampuradukkan cakupan TKA dengan CP;
- mempunyai urutan belajar, prasyarat, penjelasan, latihan, kriteria PASS, dan remediasi yang masuk akal untuk siswa SD;
- memakai bahasa, notasi, satuan, tabel, diagram, dan stimulus visual yang jelas;
- tidak memiliki duplikasi, kontradiksi, celah cakupan, atau ketidakkonsistenan antarmateri.

Dokumen ini adalah protokol dan ledger lintas materi. Keberadaan dokumen ini **bukan** bukti bahwa seluruh materi telah diaudit atau lulus.

## 2. Prinsip audit dan batas klaim

1. Audit dilakukan pada isi aktual di branch `main`, bukan hanya pada judul, heading, atau checklist.
2. Setiap item harus diperiksa. Sampling tidak cukup untuk menyatakan seluruh item dan kunci terverifikasi.
3. Untuk audit hitung ulang, penyelesaian independen harus dicatat sebelum kunci dibuka/dibandingkan. Jika kunci terlihat selama proses, hasilnya tidak boleh disebut blind/key-hidden.
4. Catat sumber, versi/commit, lokasi, dan bukti untuk setiap temuan. Jangan mengarang sumber atau hasil pemeriksaan.
5. Bedakan status audit dokumen dari gerbang PASS yang dirancang untuk siswa. PASS dalam materi bukan bukti siswa nyata telah diuji.
6. Jangan menyatakan efektivitas empiris tanpa studi yang sahih.
7. Aset visual yang belum tersedia dicatat sebagai gap. Soal yang jawabannya bergantung pada gambar tidak boleh dinyatakan siap sebelum stimulus tersedia dan diperiksa.
8. Jangan mengubah HTML sumber internal kecuali ada persetujuan eksplisit. Jangan membuat branch selain `main`, melakukan deployment, membuat H5P, atau provisioning cloud sebagai bagian audit ini.

## 3. Inventaris awal materi final

Direktori `materi matematika/sd/materi-final/` saat penyusunan dokumen berisi 15 berkas berikut:

| No. | Materi | File | Status audit dalam dokumen ini |
|---:|---|---|---|
| 01 | Pecahan Senilai | `01-pecahan-senilai.md` | Belum direkonsiliasi ulang |
| 02 | Perbandingan dan Pengurutan Pecahan | `02-perbandingan-dan-pengurutan-pecahan.md` | Belum diaudit |
| 03 | Relasi Bentuk Pecahan | `03-relasi-bentuk-pecahan.md` | Belum diaudit |
| 04 | Operasi Bilangan Cacah | `04-operasi-bilangan-cacah.md` | Belum diaudit |
| 05 | Operasi Bilangan Pecahan | `05-operasi-bilangan-pecahan.md` | Belum diaudit |
| 06 | KPK, FPB, dan Faktor | `06-kpk-fpb-dan-faktor.md` | Belum diaudit |
| 07 | Bangun Datar | `07-bangun-datar.md` | Belum diaudit |
| 08 | Bangun Ruang dan Visualisasi | `08-bangun-ruang-dan-visualisasi.md` | Belum diaudit |
| 09 | Satuan Panjang | `09-satuan-panjang.md` | Belum diaudit |
| 10 | Satuan Volume dan Berat | `10-satuan-volume-dan-berat.md` | Belum diaudit |
| 11 | Waktu dan Kecepatan | `11-waktu-dan-kecepatan.md` | Belum diaudit |
| 12 | Keliling, Luas, dan Volume | `12-keliling-luas-dan-volume.md` | Belum diaudit |
| 13 | Sudut dan Penaksiran | `13-sudut-dan-penaksiran.md` | Belum diaudit |
| 14 | Penyajian Data | `14-penyajian-data.md` | Belum diaudit |
| 15 | Interpretasi Data | `15-interpretasi-data.md` | Belum diaudit |

**Catatan khusus materi 01:** terdapat file prompt audit khusus dan materi 01 berstatus `LULUS AUDIT DESAIN — 30 Desember 2026`. Status tersebut diperlakukan sebagai bukti audit terdahulu yang harus dipetakan dan diverifikasi ruang lingkupnya; bukan otomatis menjadi hasil cross-audit 15 materi. Jangan mengulang pemeriksaan yang sudah memiliki bukti memadai, tetapi jangan pula menganggap seluruh item sudah lolos tanpa memeriksa catatan dan cakupan buktinya.

Inventaris di atas adalah inventaris file, bukan inventaris item. Jumlah contoh, latihan, PG, PGK, soal uraian/transfer, opsi, dan entri kunci per materi masih harus dihitung serta direkonsiliasi.

## 4. Area pemeriksaan

### 4.1 Akurasi matematika
- Definisi, sifat, rumus, operasi, dan batas berlakunya.
- Setiap langkah hitung dan hasil antara.
- Konsistensi notasi, tanda operasi, pecahan, desimal, persen, dan pembulatan.
- Satuan, konversi, dimensi, serta kewajaran konteks.
- Keunikan jawaban dan kecukupan informasi pada soal.
- Alternatif penyelesaian yang sah dan kondisi yang membuat metode tidak berlaku.

### 4.2 Seluruh item dan kunci
- Inventaris setiap contoh, latihan, soal pilihan ganda (PG), pilihan ganda kompleks (PGK), dan transfer.
- Hitung ulang/selesaikan setiap item tanpa menggunakan kunci sebagai petunjuk.
- Simpan jawaban dan langkah independen pada lembar kerja terpisah atau ledger sebelum membuka kunci.
- Periksa semua opsi: kebenaran, distraktor, kemungkinan lebih dari satu jawaban benar, dan opsi yang ekuivalen.
- Periksa PGK terhadap instruksi dan jumlah jawaban benar.
- Cocokkan nomor, urutan, dan isi kunci dengan item yang tepat.
- Catat mismatch, perbaikan, serta bukti verifikasi ulang.

### 4.3 Kurikulum dan cakupan TKA
- Petakan setiap materi dan subtopik terhadap sumber resmi TKA SD yang berlaku.
- Petakan prasyarat dan perkembangan kompetensi terhadap CP Matematika yang berlaku.
- Tandai materi pengayaan/internal Les Cadas secara terpisah; jangan menyebutnya sebagai tuntutan resmi jika sumber tidak menyatakannya.
- Identifikasi kompetensi yang berulang, tidak tercakup, atau hanya dibahas secara dangkal.
- Jangan membuat batas angka atau batas materi yang tidak dinyatakan sumber resmi.

### 4.4 Pedagogi dan pengalaman belajar
- Urutan prasyarat ke konsep baru.
- Makna dan representasi konkret/visual sebelum simbol abstrak bila relevan.
- Penjelasan alasan, bukan sekadar prosedur atau trik.
- Contoh bertahap dan variasi representasi.
- Kesesuaian beban bahasa dan istilah untuk siswa SD.
- Keselarasan contoh, latihan, PASS, remediasi, dan transfer.
- Tidak ada klaim “paling cepat”, “paling mudah”, atau “paling efektif” tanpa bukti.

### 4.5 Stimulus, visual, dan editorial
- Tabel, diagram, gambar, garis bilangan, bangun, label, legenda, dan skala.
- Kecocokan stimulus dengan data yang disebut dalam teks.
- Keterbacaan, kelengkapan, proporsi, dan tidak menyesatkan.
- Nomor soal, rujukan silang, format, satuan, ejaan, dan konsistensi istilah.
- Bedakan konten siswa dari catatan guru/audit.

## 5. Audit horizontal antarmateri

Selain audit tiap file, periksa hubungan lintas topik berikut:

| Hubungan | Hal yang harus direkonsiliasi |
|---|---|
| 01–03 Pecahan | Makna pecahan, pecahan senilai, perbandingan, pengurutan, representasi, dan bentuk pecahan |
| 03–05 Bentuk dan operasi pecahan | Konsistensi konversi, nilai pecahan, operasi, penyederhanaan, dan prasyarat |
| 04–06 Bilangan cacah dan faktor | Operasi, sifat bilangan, faktor, kelipatan, KPK, FPB |
| 07–08–12 Geometri | Istilah bangun, unsur, jaring-jaring, keliling, luas, volume, dan rumus |
| 09–12 Pengukuran | Satuan, konversi, luas/volume, konsistensi dimensi dan notasi |
| 10–11 Pengukuran kontekstual | Berat/massa, volume, waktu, jarak, kecepatan, dan kesesuaian satuan |
| 13 Geometri dan estimasi | Sudut, pengukuran, penaksiran, toleransi pembulatan |
| 14–15 Data | Sumber data, tabel/diagram, skala, pembacaan, perbandingan, dan interpretasi |

Temuan lintas materi diberi ID `SD-CA-###`, dengan tingkat dampak dan status penyelesaian.

## 6. Prosedur item-level yang wajib

Untuk setiap materi:

1. Catat commit SHA dan checksum/identitas versi file yang diperiksa.
2. Hitung item dan petakan nomor item ke bagian/heading sumber.
3. Buat salinan kerja **question-only** yang menghapus kunci, pembahasan jawaban, dan petunjuk yang membocorkan jawaban.
4. Selesaikan setiap item secara independen; simpan langkah, hasil, satuan, dan alasan.
5. Setelah penyelesaian independen dicatat, buka kunci sumber dan lakukan perbandingan.
6. Periksa seluruh opsi, termasuk opsi salah dan kemungkinan ambiguitas.
7. Tandai setiap mismatch sebagai temuan, revisi materi, dan ulangi verifikasi item yang terdampak.
8. Lakukan rekonsiliasi nomor item dan kunci sampai seluruh item memiliki pasangan yang benar.
9. Simpan bukti ringkas yang dapat diaudit ulang. Jangan mengisi kolom hasil independen dengan menyalin kunci.
10. Beri status item: `PASS`, `FAIL`, atau `HOLD`.

**Kondisi kejujuran blind audit:** jika solver sudah melihat kunci sebelum hasil independen direkam, beri label `NON-BLIND CROSS-CHECK`, bukan `BLIND`. Jika proses blind tidak dapat dibuktikan, status penerimaan item-level tetap HOLD sampai ada verifikasi independen yang memenuhi syarat.

## 7. Format ledger item-level

Ledger per materi minimal memuat kolom:

| Kolom | Isi |
|---|---|
| ID | ID stabil, misalnya SD-01-LAT-001 |
| Materi | Nomor dan judul materi |
| Jenis | Contoh / latihan / PG / PGK / transfer |
| Lokasi | Heading dan nomor item |
| Stimulus | Teks / tabel / gambar / diagram / lainnya |
| Hasil independen | Jawaban dan ringkasan langkah sebelum kunci dibuka |
| Kunci terbit | Isi kunci sumber setelah hasil independen dikunci |
| Hasil banding | Cocok / tidak cocok / ambigu |
| Opsi | Semua opsi dan status validitas |
| Temuan | ID temuan jika ada |
| Revisi | File/commit/perubahan yang dilakukan |
| Verifikasi ulang | Bukti bahwa perbaikan benar |
| Status | PASS / FAIL / HOLD |
| Mode | BLIND VERIFIED / NON-BLIND CROSS-CHECK |

Jangan mengklaim 100% terverifikasi jika ada item tanpa hasil independen atau tanpa rekonsiliasi kunci.

## 8. Kriteria keputusan

- **PASS:** semua pemeriksaan wajib pada ruang lingkup tersebut selesai, bukti tersedia, dan tidak ada temuan kritis/tinggi yang terbuka.
- **PARTIAL:** pemeriksaan dilakukan tetapi sebagian ruang lingkup atau bukti belum lengkap.
- **HOLD:** belum layak diberi keputusan; terdapat bukti penting yang belum tersedia atau blocker belum ditutup.
- **FAIL:** ditemukan kesalahan material yang belum diperbaiki atau materi tidak memenuhi kriteria.

Status materi `LULUS AUDIT DESAIN` hanya dapat dipertahankan/diberikan jika akurasi matematika, cakupan, pedagogi, item-level, opsi/kunci, dan stimulus yang diperlukan telah diverifikasi; temuan kritis ditutup; serta seluruh bukti tercatat. Status file 01 yang sudah ada harus dievaluasi berdasarkan bukti audit terdahulu dan tidak otomatis menjadi status keseluruhan SD.

## 9. Urutan pelaksanaan dan prioritas

| Tahap | Paket | Keluaran |
|---|---|---|
| 0 | Baseline dan provenance | Commit acuan, inventaris file, status audit terdahulu, aturan kerja |
| 1 | Inventaris item 15/15 | Hitungan contoh/latihan/PG/PGK/transfer dan peta kunci |
| 2 | Audit konsep dan kurikulum | Peta cakupan, prasyarat, overlap, dan gap |
| 3 | Audit item-level | Question-only set, hasil independen, rekonsiliasi seluruh opsi/kunci |
| 4 | Audit pedagogi dan editorial | Temuan urutan, bahasa, representasi, PASS/remediasi, konsistensi |
| 5 | Revisi dan retest | Perbaikan pada `main`, bukti verifikasi ulang |
| 6 | Acceptance | Ringkasan final per materi dan lintas materi; daftar gap tersisa |

Prioritas awal:
1. Audit ulang bukti materi 01 agar status sebelumnya dapat direkonsiliasi tanpa pekerjaan ganda.
2. Inventarisasi seluruh 15 materi dan seluruh item sebelum menentukan estimasi beban.
3. Dahulukan temuan yang dapat mengubah jawaban/kunci, membuat soal ambigu, atau mengajarkan konsep keliru.
4. Setelah itu tutup gap kurikulum, pedagogi, stimulus, dan editorial.

## 10. Register temuan

| ID | Materi | Temuan | Dampak | Tindakan | Status |
|---|---|---|---|---|---|
| — | — | Belum ada temuan cross-audit yang dicatat dalam dokumen ini. | — | Audit belum dimulai. | OPEN / NOT ASSESSED |

Jangan menafsirkan tabel kosong sebagai “tidak ada masalah”.

## 11. Status per materi

| Materi | Inventaris item | Matematika | Opsi/kunci | Kurikulum | Pedagogi | Visual/editorial | Keputusan |
|---|---|---|---|---|---|---|---|
| 01 Pecahan Senilai | Belum direkonsiliasi | Bukti terdahulu perlu dipetakan | Bukti terdahulu perlu dipetakan | Perlu pemetaan | Perlu pemetaan | Perlu pemetaan | HOLD cross-audit |
| 02 Perbandingan dan Pengurutan Pecahan | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 03 Relasi Bentuk Pecahan | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 04 Operasi Bilangan Cacah | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 05 Operasi Bilangan Pecahan | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 06 KPK, FPB, dan Faktor | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 07 Bangun Datar | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 08 Bangun Ruang dan Visualisasi | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 09 Satuan Panjang | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 10 Satuan Volume dan Berat | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 11 Waktu dan Kecepatan | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 12 Keliling, Luas, dan Volume | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 13 Sudut dan Penaksiran | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 14 Penyajian Data | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |
| 15 Interpretasi Data | Belum | Belum | Belum | Belum | Belum | Belum | HOLD |

## 12. Sumber dan acuan

Gunakan sumber primer resmi untuk klaim normatif. Saat audit dilaksanakan, catat judul, penerbit, tahun/versi, URL, bagian yang benar-benar dibaca, temuan relevan, dan batas penggunaannya.

Acuan internal yang telah teridentifikasi:
- `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
- `materi matematika/rangkuman materi tka matematika SD.html` (sumber internal; jangan diubah tanpa persetujuan).
- `materi matematika/sd/prompt-audit/01-prompt-audit-pecahan-senilai.md` (prompt audit khusus materi 01).

Acuan eksternal yang harus diverifikasi dan dibaca pada tahap audit:
- Sumber resmi Pusmendik/TKA SD yang berlaku untuk kerangka dan bentuk asesmen.
- Peraturan/ketentuan BSKAP yang berlaku terkait TKA SD.
- CP Matematika SD/MI yang berlaku untuk prasyarat dan perkembangan kompetensi.
- Panduan Mata Pelajaran Matematika yang berlaku.
- Sumber pedagogi tepercaya (misalnya IES/WWC/EEF) hanya untuk mendukung keputusan desain pembelajaran, bukan menetapkan cakupan resmi TKA.

Daftar ini adalah daftar target verifikasi, bukan pernyataan bahwa semua sumber telah dibaca pada penyusunan dokumen.

## 13. Riwayat perubahan

| Tanggal | Perubahan |
|---|---|
| 31 Desember 2026 | Dokumen cross-audit SD dibuat sebagai protokol, inventaris awal 15 materi final, dan baseline status. Belum ada hasil audit baru yang diklaim. |


## 14. Hasil baseline repository — 31 Desember 2026

Pemeriksaan struktur repository pada `main` menemukan:
- **15/15** file materi final pada direktori `materi-final/`.
- **15/15** file prompt audit pada direktori `prompt-audit/`.
- Materi 01–15 memiliki pasangan prompt audit bernomor sesuai topik.
- Seluruh 15 materi memuat klaim status audit terdahulu dengan label `LULUS AUDIT DESAIN` atau `LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL`. Ini adalah **status yang tertulis di naskah**, belum merupakan pengesahan ulang oleh cross-audit ini.

### Pemetaan status terdahulu dan catatan yang perlu direkonsiliasi

| Materi | Status yang tertulis pada materi | Catatan baseline / pemeriksaan lanjutan |
|---|---|---|
| 01 Pecahan Senilai | LULUS AUDIT DESAIN, 30 Desember 2026 | Prompt audit khusus tersedia; perlu petakan bukti item-level terdahulu dan ruang lingkup audit. |
| 02 Perbandingan dan Pengurutan Pecahan | LULUS AUDIT DESAIN, 30 Desember 2026 | Klaim verifikasi seluruh contoh/latihan/kunci perlu direkonsiliasi dengan ledger dan bukti independen. |
| 03 Relasi Bentuk Pecahan | LULUS AUDIT DESAIN, 30 Desember 2026 | Periksa konsistensi konversi eksak vs pendekatan dan batas pengayaan sesuai bukti yang tercatat. |
| 04 Operasi Bilangan Cacah | LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL | Struktur naskah lebih ringkas/berbeda dari format materi 05–15; periksa cakupan contoh, latihan, dan bukti auditnya. |
| 05 Operasi Bilangan Pecahan | LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL | Naskah panjang dengan bagian latihan bertingkat; perlu inventaris item aktual dan pemeriksaan kunci. |
| 06 KPK, FPB, dan Faktor | LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL | Ada klaim gap nonkritis terkait aset visual dan akses ulang sumber CP; verifikasi batas klaim dan bukti. |
| 07 Bangun Datar | LULUS AUDIT DESAIN | Naskah menyebut 7 contoh dan 18 latihan dihitung ulang; verifikasi ledger/bukti dan seluruh stimulus. |
| 08 Bangun Ruang dan Visualisasi | LULUS AUDIT DESAIN, revisi 3.0 | Naskah menyatakan hitung ulang independen; periksa kelengkapan stimulus visual dan semua item yang merujuknya. |
| 09 Satuan Panjang | LULUS AUDIT DESAIN, 31 Desember 2026 | Naskah menyebut 7 contoh dan 12 latihan; inventaris ulang dan rekonsiliasi item. |
| 10 Satuan Volume dan Berat | LULUS AUDIT DESAIN, audit substantif 31 Desember 2026 | Naskah mengklaim seluruh contoh/latihan/opsi/kunci dihitung ulang; validasi bukti, satuan, dan stimulus. |
| 11 Waktu dan Kecepatan | LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL | Catatan materi menyebut sebagian referensi CP tidak diverifikasi ulang langsung; jangan menghapus batas ini saat acceptance. |
| 12 Keliling, Luas, dan Volume | LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL | Periksa batas cakupan volume, dimensi, bangun gabungan, dan klaim stimulus lengkap. |
| 13 Sudut dan Penaksiran | LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL | Naskah menyebut gap nonkritis aset visual dan akses ulang PDF CP; verifikasi dampak pada item. |
| 14 Penyajian Data | LULUS AUDIT DESAIN | Naskah menyebut 6 contoh dan 20 latihan/kunci; validasi ledger, skala, legenda, dan bentuk PGK. |
| 15 Interpretasi Data | LULUS AUDIT DESAIN | Naskah menyebut 76 pemeriksaan; periksa pemetaan 76 pemeriksaan terhadap seluruh contoh, latihan, transfer, dan stimulus. |

### Kesimpulan baseline

- Inventaris file lengkap secara struktur: **15 materi + 15 prompt audit**.
- Belum tersedia dalam dokumen cross-audit ini satu ledger terpadu yang membuktikan jumlah total item, cakupan tiap item, hasil independen, dan rekonsiliasi kunci untuk 15 materi.
- Status PASS pada materi individual tetap merupakan klaim/status terdahulu sampai bukti pendukungnya direkonsiliasi.
- Belum ada kesimpulan bahwa ada kesalahan matematika pada materi tertentu; belum ada pula dasar untuk menyatakan tidak ada kesalahan.
- Tahap berikutnya adalah inventaris item-level 15/15, dimulai dengan ekstraksi daftar contoh/latihan dan pemetaan nomor kunci, kemudian audit horizontal.

**Mode pemeriksaan baseline:** pemeriksaan struktur direktori, judul/heading, dan pernyataan status yang tertulis. Ini bukan hitung ulang independen seluruh item dan bukan blind audit.


## 15. Inventaris struktur item — pemetaan awal

Pemetaan ini dihitung dari heading pada 15 naskah final di branch `main`. Angka contoh adalah hitungan heading contoh kerja yang eksplisit; untuk beberapa naskah formatnya memakai label A–G, bukan nomor. Hitungan ini **bukan** pengesahan kebenaran matematis atau hitungan final seluruh subbutir.

| No. | Materi | Contoh kerja terdeteksi | Bagian latihan/kunci | Catatan inventaris |
|---:|---|---:|---|---|
| 1 | Pecahan senilai | 4 | Coba sendiri + kunci; tantangan transfer | 6 latihan respons terbuka tercantum dalam naskah. |
| 2 | Perbandingan dan pengurutan pecahan | 5 | Coba sendiri + kunci; tantangan transfer | 6 latihan utama tercantum dalam naskah. |
| 3 | Relasi bentuk pecahan | 5 | Coba sendiri + kunci; tantangan transfer | Perlu hitung ulang butir dan subbutir dari bagian latihan. |
| 4 | Operasi bilangan cacah | Bagian “Contoh terbimbing” (tidak memakai heading Contoh bernomor) | Latihan formatif + kunci | Format berbeda dari naskah 05–15; audit kesetaraan kedalaman dan bukti. |
| 5 | Operasi bilangan pecahan | 7 | Latihan bertingkat A/B/C + kunci; transfer | Ada daftar hitung ulang khusus pada §17; jadikan ledger sumber utama setelah rekonsiliasi. |
| 6 | KPK, FPB, dan faktor | 7 (Contoh A–G) | Latihan bertingkat + kunci | Format contoh memakai huruf; latihan perlu dipetakan per subbagian. |
| 7 | Bangun datar | 7 | Latihan bertingkat A/B/C + kunci; transfer | Inventaris item harus mempertahankan subbutir dan stimulus geometri. |
| 8 | Bangun ruang dan visualisasi | 6 | Latihan bertingkat A/B/C + kunci; transfer | Stimulus denah/tampak perlu dicatat per item, bukan hanya nomor. |
| 9 | Satuan panjang | 5 | Latihan bertingkat dan kunci; tantangan transfer + kunci tantangan | Bagian latihan menyebut 12 butir; 3 butir transfer terdeteksi. |
| 10 | Satuan volume dan berat | 9 | Latihan formatif + kunci | Ada daftar hitung ulang seluruh contoh, latihan, opsi, dan kunci pada §18. |
| 11 | Waktu dan kecepatan | 5 | Latihan formatif dan kunci | Bagian latihan mencantumkan 14 butir pada inventaris awal; cek ulang format respons dan subbutir. |
| 12 | Keliling, luas, dan volume | 7 | Latihan bertingkat A/B/C + kunci; transfer | Ada daftar hitung ulang khusus pada §19; rekonsiliasi dengan daftar tersebut. |
| 13 | Sudut dan penaksiran | 7 (Contoh A–G) | Latihan bertingkat + kunci | Format contoh memakai huruf; inventaris awal mendeteksi 21 butir latihan. |
| 14 | Penyajian data | 6 | Latihan bertingkat A/B/C + kunci; transfer | Stimulus tabel/piktogram/diagram harus dicatat bersama item. |
| 15 | Interpretasi data | 6 | Latihan bertingkat A/B/C + kunci; transfer | Materi menyebut 76 pemeriksaan untuk versi 3.0; klaim tersebut belum direkonsiliasi di cross-audit ini. |

### 15.1 Batas keandalan inventaris

- Hitungan contoh pada tabel bersumber dari heading eksplisit dan dapat dipakai sebagai peta navigasi.
- Hitungan latihan tidak boleh dijumlahkan menjadi total lintas bab karena format daftar, subbutir, dan transfer berbeda; beberapa naskah memiliki daftar hitung ulang khusus yang harus menjadi rujukan.
- Pemindaian otomatis awal menemukan struktur daftar yang tidak seragam. Karena itu, nilai latihan yang belum diverifikasi tidak dipaksakan menjadi angka final.
- Status audit tetap **HOLD**. Inventaris struktur bukan verifikasi jawaban, opsi PG/PGK, kecukupan stimulus, atau ketepatan kunci.

### 15.2 Prioritas rekonsiliasi berikutnya

1. Ambil daftar hitung ulang khusus pada §17/§18/§19 untuk materi 05, 10, dan 12, lalu cocokkan dengan item aktual.
2. Rekonsiliasi format latihan dan subbutir untuk materi 01–04, 06–09, 11, 13–15.
3. Buat ledger item-level dengan ID unik per butir, jenis respons, stimulus, kunci, status blind/non-blind, hasil hitung ulang, dan bukti.
4. Lakukan cross-check matematika item demi item; setiap pemeriksaan yang dilakukan setelah kunci terlihat harus berlabel **NON-BLIND CROSS-CHECK**.



## 16. Rekonsiliasi ledger item-level — batch prioritas 1

Ledger terpisah dibuat untuk materi 05, 10, dan 12:

- `ledger-item-level-sd.md` — [lihat ledger item-level batch 1](https://github.com/koenbroto25/materi-les-cadas/blob/main/materi%20matematika/sd/ledger-item-level-sd.md).
- Materi 05: 7 contoh dan 23 latihan; jawaban pokok yang dicatat konsisten dengan perhitungan ulang.
- Materi 10: 9 contoh dan 23 latihan; subbutir 5(a/b), 9(a/b), dan 21(1–3) dipisahkan agar jumlah respons tidak tertukar dengan jumlah nomor.
- Materi 12: 7 heading contoh (8 kasus matematis karena contoh 7a/7b) dan 21 latihan; subbutir 15(a/b) serta 20(a/b) dipisahkan.

**Temuan metodologis:** angka 50, 61, dan 39 pada daftar hitung ulang masing-masing materi adalah jumlah pemeriksaan/operasi yang diklaim, bukan jumlah soal. Ledger mempertahankan metrik item dan metrik pemeriksaan secara terpisah.

**Batas:** pemeriksaan batch dilakukan setelah kunci terlihat. Seluruh status harus disebut **NON-BLIND CROSS-CHECK**. Hasil aritmetika yang konsisten tidak otomatis mengesahkan stimulus, visual, provenance contoh resmi, kesesuaian cakupan, atau seluruh penjelasan.

**Status:** batch 1 selesai untuk rekonsiliasi aritmetika jawaban pokok yang terdaftar; cross-audit SD keseluruhan tetap **HOLD**. Tidak ada materi final yang diubah.



## 17. Rekonsiliasi inventaris item-level — batch 2 (tanpa dokumen tambahan)

Batch 2 mencakup materi 01–04, 06–09, 11, dan 13–15. Seluruh sumber dibaca langsung dari file materi final di branch `main`. Bagian ini hanya memperbarui dokumen induk; tidak membuat file ledger/dokumen baru.

### 17.1 Pemetaan contoh dan latihan

| No. | Materi | Contoh kerja | Latihan inti | Transfer terpisah | Struktur dan catatan |
|---:|---|---:|---:|---:|---|
| 1 | Pecahan senilai | 4 | 6 | 3 | Latihan §6, kunci §6; transfer §10. |
| 2 | Perbandingan dan pengurutan pecahan | 5 | 6 | 3 | Latihan §4, kunci §4; transfer §8. |
| 3 | Relasi bentuk pecahan | 5 | 7 | 4 | Latihan §8, kunci §8; transfer §12. Butir pendukung 9/4→pecahan campuran diberi label pendukung. |
| 4 | Operasi bilangan cacah | 5 contoh terbimbing (A–E) | 7 | Tidak terpisah | Format lebih ringkas; contoh A–E mencakup distributif, pembagian eksak/bersisa, operasi kombinasi, dan konteks multioperasi. |
| 6 | KPK, FPB, dan faktor | 7 (A–G) | 20 | Terintegrasi pada butir 20 dan bagian transfer | Butir 17 PGK Kategori dan 18 PGK MCMA; butir 20 memiliki subbagian (i)/(ii). |
| 7 | Bangun datar | 7 | 18 | Terintegrasi pada butir 14–18 dan §14 | Latihan A 6, B 7, C 5. Butir 14 merupakan adaptasi pola contoh resmi. |
| 8 | Bangun ruang dan visualisasi | 6 | 18 | 4 tugas pada §14 | Latihan A 6, B 6, C 6. Butir 6, 11, dan 13 memiliki subbutir; arah depan/kanan adalah bagian stimulus penting. |
| 9 | Satuan panjang | 5 | 12 | 3 | Latihan §162; transfer §211 dan kunci §216. Naskah juga memiliki verifikasi item-level §252 yang harus direkonsiliasi pada audit substansi. |
| 11 | Waktu dan kecepatan | 5 | 14 | Terintegrasi pada butir 12 dan 14 | Butir 12 dan 14 ditandai transfer/penalaran; perlu cek asumsi durasi berhenti dan makna kecepatan rata-rata. |
| 13 | Sudut dan penaksiran | 7 (A–G) | 21 | Terintegrasi pada butir 20–21 | A 7, B 9, C 3, D 2. Butir 18 PGK MCMA dan 19 PGK Kategori. |
| 14 | Penyajian data | 6 | 20 | Terintegrasi pada butir 13–20 dan §14 | A 6, B 6, C 8. Butir 19 PGK Kategori; 20 PGK MCMA. |
| 15 | Interpretasi data | 6 | 21 | 4 tugas pada §14 | A 7, B 8, C 6. Butir 7, 14, 15, dan 19 memiliki beberapa subpertanyaan; cek total dan satuan. |

**Catatan hitungan:** jumlah latihan adalah jumlah nomor utama, bukan jumlah semua respons. Subbutir, pernyataan PGK, atau komponen (a)/(b)/(c) perlu ID turunan ketika ledger diperluas. Contoh kerja dihitung dari heading/label contoh, bukan dari jumlah langkah di dalam contoh.

### 17.2 Hasil pemeriksaan struktur dan konsistensi awal

1. **Materi 01–03:** jumlah contoh dan nomor latihan cocok dengan struktur heading dan bagian kunci. Ketiganya menyediakan tantangan transfer terpisah. Belum dilakukan verifikasi aritmetika menyeluruh per item pada batch ini.
2. **Materi 04:** struktur memang lebih ringkas daripada materi 05–15, tetapi memiliki lima contoh terbimbing dan tujuh latihan. Perbedaan format bukan otomatis kekurangan; yang perlu diperiksa adalah cakupan empat operasi, urutan operasi, pembagian bersisa, serta konteks multioperasi.
3. **Materi 06:** tujuh contoh dan dua puluh latihan terpetakan. Butir 17–18 memakai PGK; butir 20 menguji fase awal berbeda. Jangan menerapkan KPK biasa tanpa memeriksa apakah dua jadwal mulai pada fase yang sama.
4. **Materi 07:** 18 latihan cocok dengan tiga tingkat A/B/C. Butir 14–18 memerlukan penalaran sifat bangun; klasifikasi inklusif/eksklusif harus tetap dinyatakan karena memengaruhi jawaban.
5. **Materi 08:** 18 latihan cocok dengan kunci 1–18. Butir 6, 11, dan 13 memuat subpertanyaan. Proyeksi tampak depan/samping tidak boleh disamakan dengan jumlah seluruh kubus; arah pandang dan urutan depan→belakang adalah bagian wajib stimulus.
6. **Materi 09:** 12 latihan utama dan tiga transfer terpisah. Naskah mempunyai bagian verifikasi item-level tersendiri; bagian itu perlu dibandingkan dengan item aktual sebelum status angka dianggap final.
7. **Materi 11:** 14 latihan utama cocok dengan kunci 1–14. Butir 12 (perjalanan dengan jeda) dan 14 (rata-rata dua kecepatan) tidak boleh diselesaikan dengan rata-rata aritmetika sederhana tanpa memperhatikan jarak/waktu yang ditempuh.
8. **Materi 13:** 21 latihan dan 21 entri kunci. Butir 19 memiliki empat pernyataan Benar/Salah; jumlah respons lebih besar daripada jumlah nomor. Butir 16 mengasumsikan kedua jarum tepat pada angka 5 dan 12, menghasilkan sudut terkecil 150°.
9. **Materi 14:** 20 latihan dan 20 entri kunci. Butir 19 dan 20 adalah PGK. Pada butir 20, total anggota tabel adalah 28, sehingga pernyataan “total 27” salah; kunci memilih pernyataan (1) dan (2), konsisten.
10. **Materi 15:** 21 latihan dan 21 entri kunci. Butir 7, 14, 15, dan 19 berisi subpertanyaan; butir 11 membedakan jumlah kehadiran dari jumlah individu unik; butir 16–17 menguji batas kesimpulan kausal dan data yang tidak dicatat.

### 17.3 Pemeriksaan hitung sampel yang dapat dipastikan dari butir terstruktur

| Materi/item | Pemeriksaan | Hasil hitung | Status awal |
|---|---|---|---|
| 04-L03 | 36×24 | 36×(20+4)=720+144=864 | Konsisten |
| 04-L04 | 936÷18 | 52; 52×18=936 | Konsisten |
| 04-L05 | 125÷8 | 15 sisa 5; 8×15+5=125 dan 0≤5<8 | Konsisten |
| 04-L06 | 72−8×6+45÷5 | 72−48+9=33 | Konsisten |
| 06-L09 | KPK(6,8,15) | 2³×3×5=120 | Konsisten |
| 06-L12 | FPB(36,48,60) | 12 membagi ketiganya; tidak ada faktor bersama lebih besar | Konsisten |
| 06-L20 | Jadwal fase awal 0 dan 2, interval 6 dan 8 | Pertemuan pertama hari 18; berikutnya berjarak 24 hari | Konsisten dengan garis waktu |
| 08-L13 | Empat petak terisi, dua kolom tampak [2,2] | Total mungkin 6, 7, atau 8; rentang 6–8 | Konsisten |
| 09-T03 | Skala peta 1:50.000, jarak 6 cm | 300.000 cm = 3.000 m = 3 km | Konsisten |
| 11-L12 | 80 km dalam 2 jam, berhenti 30 menit, lalu 60 km dalam 1 jam | Total 140 km / 3,5 jam = 40 km/jam | Konsisten jika yang diminta kecepatan rata-rata seluruh perjalanan termasuk berhenti |
| 13-L14 | 90° + x + 35° = 180° | x=55° | Konsisten |
| 14-L20 | Total anggota 12+5+8+3 | 28; klaim total 27 salah | Kunci konsisten |
| 15-L14 | Skala 1 baris=2; R=7 baris, P=5 baris | R=14, P=10, selisih 4 | Konsisten |
| 15-L15 | Frekuensi 3+5+2+4+1+5 | 20; angka 2 dan 6 seri tertinggi (5 kali) | Konsisten |

Pemeriksaan sampel di atas bukan pengganti audit setiap opsi, setiap stimulus, dan seluruh kunci. Butir yang tidak tercantum tidak boleh dianggap sudah diverifikasi.

### 17.4 Batas dan status batch 2

- Pemeriksaan struktur dan hitung sampel dilakukan setelah kunci tersedia; labelnya **NON-BLIND CROSS-CHECK**.
- Tidak dilakukan perubahan pada materi final.
- Belum dilakukan audit penuh atas semua opsi PG/PGK, gambar, tabel, skala, dan pembahasan.
- Klaim “lulus audit desain” yang ada di masing-masing naskah tetap merupakan klaim sumber sampai bukti item-level direkonsiliasi.
- Status batch 2: **INVENTARIS SELESAI; CROSS-CHECK MATEMATIKA MENYELURUH BELUM SELESAI**.
- Status cross-audit SD keseluruhan tetap **HOLD**.

### 17.5 Urutan kerja selanjutnya

1. Audit item-level materi 01–04: verifikasi semua contoh, latihan, jawaban, notasi, dan batas kompetensi.
2. Audit item-level materi 06–09: periksa khusus jadwal fase awal (06), klasifikasi inklusif (07), orientasi proyeksi (08), dan bagian verifikasi yang sudah ada (09).
3. Audit item-level materi 11, 13–15: cek waktu/kecepatan, PGK dan geometri sudut, konsistensi skala/total data, serta klaim yang melampaui data.
4. Perbarui status per materi hanya jika semua bukti yang disyaratkan sudah tersedia; jangan menaikkan status berdasarkan hitungan contoh/latihan saja.

