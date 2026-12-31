# Cross-Audit Materi Matematika SD

**Repositori:** `koenbroto25/materi-les-cadas`  
**Branch kerja:** `main` saja  
**Lokasi materi:** `materi matematika/sd/materi-final/`  
**Tanggal dokumen:** 31 Desember 2026  
**Status dokumen:** CROSS-AUDIT ITEM-LEVEL 15/15 TERCATAT; REKONSILIASI LINTAS MATERI DAN ASET VISUAL TERSEDIA DIPERIKSA; BATAS RENDER/PROVENANCE TETAP DINYATAKAN  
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



## 18. Audit ulang perubahan dan snapshot repository — sesi 31 Desember 2026

Bagian ini menjadi pemeriksaan ulang terhadap perubahan repository yang terjadi sampai akhir sesi. Bagian ini **menggantikan urutan kerja sementara pada §17.5**, tetapi tidak menghapus batas bukti pada §16–17.

### 18.1 Pemeriksaan riwayat perubahan di `main`

Riwayat commit terbaru diperiksa langsung pada branch `main`. Empat commit yang relevan:

| Commit | Isi perubahan | File yang berubah | Hasil audit ulang |
|---|---|---|---|
| `7dcb7258050078c3994535cec119a7f2433c21c0` | Penambahan inventaris dan cross-check batch 2 | Hanya `materi matematika/sd/cross-audit-sd.md` | Sesuai ruang lingkup; tidak mengubah materi final |
| `196450c7959b9fa3f1f06bbf2dfd0755ba564c17` | Rekonsiliasi batch 1 | Hanya `materi matematika/sd/cross-audit-sd.md` | Sesuai ruang lingkup |
| `3d7015d304f490f43a66a1fc7a5d16b493f5f259` | Penambahan ledger batch 1 | Hanya `materi matematika/sd/ledger-item-level-sd.md` | File tambahan ini sudah ada sebelum instruksi larangan dokumen baru; tidak ada file baru dibuat pada sesi audit ulang ini |
| `0b42032bad063b78ce7c0951382809b5befd051b` | Baseline inventaris 15 materi | Hanya `materi matematika/sd/cross-audit-sd.md` | Sesuai ruang lingkup |

**Kesimpulan perubahan:** sejak baseline §14, commit batch 1 dan batch 2 yang diperiksa hanya mengubah dokumen cross-audit atau ledger batch 1. Tidak ditemukan perubahan pada 15 file materi final dalam empat commit tersebut. Karena itu, sesi ini tidak boleh dilaporkan sebagai revisi materi ajar; yang diselesaikan adalah rekonsiliasi bukti dan audit ulang dokumen kendali.

### 18.2 Snapshot 15 materi final pada `main`

Seluruh 15 file materi final di-fetch ulang. Blob SHA berikut adalah identitas isi yang diperiksa pada akhir sesi:

| No. | Materi | Blob SHA pada akhir sesi |
|---:|---|---|
| 01 | Pecahan senilai | `6372325fa8836dd2584de171524563cd5322b832` |
| 02 | Perbandingan dan pengurutan pecahan | `a8a62357e75d12cad82520115ff0fcb9ebbef328` |
| 03 | Relasi bentuk pecahan | `cc4b325d9f9f58064179d79e06b6afef544f3aaa` |
| 04 | Operasi bilangan cacah | `c6bdaeeb8b3d214bb5f2714615a96a610af1e8e5` |
| 05 | Operasi bilangan pecahan | `91a76f56b769ca2a523ecdc925fd8912ebfd397c` |
| 06 | KPK, FPB, dan faktor | `244031ff66d94400c6423e8858f02727a0caebae` |
| 07 | Bangun datar | `b15a2dbc62230da9f02355ba708fa867e221e84a` |
| 08 | Bangun ruang dan visualisasi | `a7bc601454453c683b540129252920df7b90f126` |
| 09 | Satuan panjang | `003ba3e70270f5c1d1958a08d69831c7dc704d8a` |
| 10 | Satuan volume dan berat | `85bd445f87c4356ad8b6194c34ec399e3e543682` |
| 11 | Waktu dan kecepatan | `60a6c10217df9944ee3a9236b455fa2c8648d6c6` |
| 12 | Keliling, luas, dan volume | `b93db9c297b0d1a3bb9ab8ed981ab4968001fc0b` |
| 13 | Sudut dan penaksiran | `c83414ab1bd24e7381557416daf3f068a21ffad2` |
| 14 | Penyajian data | `cbba1cfd49bcc34f782a4774b9332ee9549c88fb` |
| 15 | Interpretasi data | `d39136b73a4063705a4bf0ff67348e016fe4429c` |

Hasil fetch: 15/15 file tersedia pada `main`. Snapshot ini membuktikan identitas versi saat diperiksa, bukan membuktikan bahwa seluruh isi setiap file sudah lulus audit independen.

### 18.3 Rekonsiliasi lintas materi dan pemeriksaan substantif sesi ini

- **Materi 01:** empat contoh dan enam latihan teridentifikasi. Pemeriksaan ulang pecahan senilai, penyederhanaan, faktor pembagi, dan enam kunci menunjukkan hasil konsisten. Klaim internal 10/10 merujuk pada 4 contoh + 6 latihan; transfer tiga butir tetap ruang pemeriksaan tersendiri.
- **Materi 02:** lima contoh dan enam latihan teridentifikasi. Perbandingan penyebut sama, pembilang sama, acuan setengah, pengurutan, jarak ke 1, dan penyebut sama pada kunci konsisten pada perhitungan yang ditampilkan.
- **Materi 03:** lima contoh dan tujuh latihan teridentifikasi. Konversi (3/4=0,75=75\%), (0,4=2/5=40\%), (35\%=7/20), (3/8=0,375=37,5\%), dan (1/3=0,333\ldots\) konsisten. Kunci juga membedakan (1/3\approx0,33) dari persamaan eksak. Butir transfer/pengayaan harus tetap dibedakan dari cakupan inti.
- **Materi 04:** lima contoh terbimbing dan tujuh latihan teridentifikasi. Hitung ulang tujuh kunci latihan konsisten: 6.254; 4.325; 864; 52; 15 sisa 5; 33; dan 25 sisa 8. Untuk pembagian bersisa, syarat sisa lebih kecil daripada pembagi terpenuhi.
- **Materi 05–15:** inventaris item-level dan pemeriksaan sampel §16–17 direkonsiliasi dengan snapshot file. Sampel yang tercatat tetap konsisten, termasuk operasi pecahan, KPK/FPB, proyeksi kubus, skala panjang, kecepatan rata-rata yang memasukkan waktu berhenti, sudut, total tabel 28, serta seri frekuensi data.

**Catatan metodologis:** semua pemeriksaan dilakukan setelah kunci tersedia di materi. Maka seluruhnya adalah **NON-BLIND CROSS-CHECK**. Pembacaan ulang ini bukan audit blind, bukan uji empiris, dan tidak menyertifikasi ulang semua visual, opsi, konteks, maupun setiap langkah pembahasan pada 15 materi.

### 18.4 Temuan lintas materi dan status penutupan

| Area | Hasil audit ulang | Status |
|---|---|---|
| Keberadaan materi final | 15/15 ditemukan dan di-fetch ulang | PASS — inventaris |
| Keberadaan prompt audit | Baseline sebelumnya menunjukkan 15/15; prompt khusus dipakai sebagai standar, bukan pengganti pemeriksaan isi | PASS — inventaris |
| Riwayat perubahan sejak baseline | Commit batch 1–2 yang diperiksa hanya mengubah dokumen audit/ledger | PASS — perubahan repository |
| Identitas versi materi | 15 blob SHA direkam pada §18.2 | PASS — snapshot |
| Sampel matematika 01–04 | Perhitungan yang disebut pada §18.3 konsisten | PASS — sampel/non-blind |
| Sampel matematika 05–15 | Pemeriksaan yang tercatat pada §16–17 konsisten | PASS — sampel/non-blind |
| Seluruh item, subitem, opsi, dan kunci 15 materi | Belum ada ledger lengkap yang menunjukkan bukti independen untuk setiap respons dan semua opsi pada seluruh materi | PARTIAL |
| Visual, stimulus, dan keterbacaan lintas materi | Belum dilakukan pemeriksaan visual menyeluruh terhadap setiap stimulus/diagram dan semua konvensinya | PARTIAL |
| Rekonsiliasi seluruh klaim audit internal dengan bukti lintas materi | Belum tuntas | PARTIAL |
| Acceptance seluruh 15 materi | Tidak cukup bukti untuk menyatakan cross-audit menyeluruh selesai | HOLD |

### 18.5 Keputusan akhir sesi

1. Audit ulang perubahan repository selesai: commit terkait diperiksa dan tidak menunjukkan perubahan pada materi final.
2. Snapshot 15 materi final pada `main` selesai dan blob SHA direkam.
3. Pemeriksaan matematika sesi ini memperkuat hasil sampel dan item yang telah direkonsiliasi; semua labelnya **NON-BLIND CROSS-CHECK**.
4. Tidak ada file materi final yang diubah. Tidak ada branch dibuat. Tidak ada dokumen baru dibuat dalam sesi audit ulang ini.
5. **Status cross-audit keseluruhan tetap HOLD**, bukan karena belum ada uji siswa atau produksi aset visual, melainkan karena bukti independen item-level dan pemeriksaan stimulus/opsi seluruh 15 materi belum lengkap. Klaim LULUS AUDIT DESAIN pada naskah individual tidak otomatis berubah menjadi sertifikasi cross-audit keseluruhan.

**Titik lanjut yang tersisa:** lengkapi rekonsiliasi item-level untuk semua subbutir/opsi/kunci dan audit stimulus visual lintas 15 materi di dokumen ini. Jangan membuat ledger atau laporan tambahan; lanjutkan hanya pada `cross-audit-sd.md`.


## 19. Audit item-level terperinci — materi 01–02

Metode: **NON-BLIND CROSS-CHECK**. Naskah beserta kunci sudah terlihat. Pemeriksaan berikut mencakup contoh, latihan bernomor, transfer, konsistensi aturan, dan kunci; bukan uji siswa.

### 19.1 Materi 01 — Pecahan senilai

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 01-C1 | Model pita 3/4 dan 6/8; 6/8 ÷ 2/2 = 3/4 | Konsisten |
| 01-C2 | 2/5 dengan penyebut 20; faktor 4 memberi 8/20 | Konsisten |
| 01-C3 | 9/12 ÷ 3/3 = 3/4 | Konsisten |
| 01-C4 | 1/3 dengan penyebut 9; faktor 3 memberi pembilang 3 | Konsisten |
| 01-L1 | 1/3 = 3/9 | Konsisten |
| 01-L2 | 4/6 = 2/3 setelah dibagi 2 | Konsisten |
| 01-L3 | 15/25 = 3/5 setelah dibagi 5 | Konsisten |
| 01-L4 | 5/10 = 1/2; penyebut hasil 2 | Konsisten |
| 01-L5 | 2/7 tidak sama dengan 2/14; bentuk senilai yang benar 4/14 | Konsisten |
| 01-L6 | 6/8 = 3/4 setelah dibagi 2 | Konsisten |
| 01-T1 | Dua pecahan senilai 3/5: 6/10 dan 12/20 | Tugas memiliki banyak jawaban sah |
| 01-T2 | Contoh pecahan paling sederhana: 2/3; FPB(2,3)=1 | Tugas memiliki banyak jawaban sah |
| 01-T3 | Uji klaim tambah 2 pada pembilang dan penyebut: 1/2 menjadi 3/4, bukan 1/2 | Kunci konseptual yang diminta benar |

**Catatan:** aturan pecahan senilai menggunakan faktor sama yang tidak nol; penyebut awal dan penyebut hasil tidak boleh nol. Penjelasan materi memenuhi syarat ini. Model keseluruhan sama besar dinyatakan eksplisit. Semua 4 contoh dan 6 latihan konsisten; 3 transfer juga tidak menunjukkan kontradiksi.

### 19.2 Materi 02 — Perbandingan dan pengurutan pecahan

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 02-C1 | 7/9 > 5/9 karena penyebut sama | Konsisten |
| 02-C2 | 2/5 > 2/7 untuk pembilang sama dan pecahan positif | Konsisten |
| 02-C3 | 3/8 < 1/2 < 5/9; 5/9 > 1/2 karena 10/9 > 1 | Konsisten |
| 02-C4 | KPK(2,4,5)=20; urutan 8/20 < 10/20 < 15/20 | Konsisten |
| 02-C5 | 3/5 vs 2/3: 9/15 < 10/15; perkalian silang 9 < 10 | Konsisten |
| 02-L1 | 4/7 < 6/7 | Konsisten |
| 02-L2 | 3/4 > 3/5; 15/20 > 12/20 | Konsisten |
| 02-L3 | 1/3=2/6, 3/6, 2/3=4/6 | Konsisten |
| 02-L4 | Jarak 7/8 ke 1 = 1/8; jarak 5/6 ke 1 = 1/6; 1/8 < 1/6 | Konsisten |
| 02-L5 | 2/5 > 2/9 untuk pembilang sama dan positif | Konsisten |
| 02-L6 | 4/5=24/30 < 25/30=5/6 | Konsisten |
| 02-T1 | 1 < 7/6 < 5/4; urutan naik sesuai nilai 1, 1,166…, 1,25 | Konsisten |
| 02-T2 | Contoh 3/5 dan 2/3 berada di antara 1/2 dan 3/4 | Tugas memiliki banyak jawaban sah |
| 02-T3 | Klaim penyebut lebih besar selalu membuat pecahan lebih kecil gugur, misalnya 2/3 > 1/2 | Konsisten |

**Catatan:** aturan pembilang sama dibatasi secara benar pada pecahan positif. Aturan perkalian silang dinyatakan untuk penyebut positif pada penggunaan langsung, dan naskah memperingatkan perlunya menangani tanda penyebut. Tidak ditemukan kesalahan perhitungan pada 5 contoh, 6 latihan, dan 3 transfer.

### 19.3 Kesimpulan batch 01–02

- Materi 01: 4 contoh + 6 latihan + 3 transfer diperiksa; seluruh hitungan/kunci konsisten.
- Materi 02: 5 contoh + 6 latihan + 3 transfer diperiksa; seluruh hitungan/kunci konsisten.
- Tidak ada temuan matematika kritis pada item yang diperiksa.
- Status ini tidak mensertifikasi tampilan visual file HTML sumber, aksesibilitas, atau hasil belajar siswa.
- Kedua materi dapat diberi status **PASS — NON-BLIND ITEM-LEVEL CROSS-CHECK** untuk matematika tertulis pada snapshot ini; status acceptance keseluruhan 15 materi tetap HOLD sampai seluruh materi dan stimulus visual direkonsiliasi.


## 20. Audit item-level terperinci — materi 03–04

Metode: **NON-BLIND CROSS-CHECK**. Naskah dan kunci tersedia selama pemeriksaan.

### 20.1 Materi 03 — Relasi bentuk pecahan

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 03-C1 | 3/4 = 75/100 = 0,75 = 75% | Konsisten |
| 03-C2 | 0,4 = 4/10 = 2/5 = 40% | Konsisten |
| 03-C3 | 35% = 35/100 = 7/20 | Konsisten |
| 03-C4 | 3/8 = 0,375 = 37,5% | Konsisten |
| 03-C5 | 1/3 = 0,333…; 0,33 hanya pembulatan dua desimal | Konsisten |
| 03-L1 | 7/10 = 0,7 = 70% | Konsisten |
| 03-L2 | 0,25 = 25/100 = 1/4 = 25% | Konsisten |
| 03-L3 | 60% = 60/100 = 3/5 = 0,6 | Konsisten |
| 03-L4 | 3/5 = 0,6 = 60% | Konsisten |
| 03-L5 | 0,08 = 8/100 = 8% | Konsisten |
| 03-L6 | 1/3 ≠ 0,33; relasi tepatnya 1/3=0,333… dan 1/3≈0,33 | Konsisten |
| 03-L7 | 9/4 = 2 sisa 1 = 2 1/4 | Konsisten; pendukung |
| 03-T1 | 3/8 = 37,5%; hasil desimal berhingga karena 8=2³ | Konsisten |
| 03-T2 | 1/3×100%=33 1/3%; tidak dapat dinyatakan sebagai persen desimal berhingga yang eksak | Konsisten |
| 03-T3 | 0,5=0,5; 0,5%=0,005; nilai 0,5 seratus kali nilai 0,5% | Konsisten |
| 03-T4 | 125%=125/100=1,25>1 | Konsisten; pendukung |

**Temuan:** tidak ditemukan kesalahan konversi atau penggunaan tanda sama dengan/pendekatan pada butir yang diperiksa. Batas materi membedakan konversi inti dari pecahan campuran dan persen di atas 100% yang diberi label pendukung.

### 20.2 Materi 04 — Operasi bilangan cacah

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 04-CA | 24×15 = 24×(10+5) = 240+120 = 360 | Konsisten |
| 04-CB | 156÷12=13; 12×13=156 | Konsisten |
| 04-CC | 48=7×6+6; 0≤6<7 | Konsisten |
| 04-CD | 48−6×5+12÷3 = 48−30+4 = 22 | Konsisten |
| 04-CE | 28+36+32=96; 96×3=288; 288÷24=12 | Konsisten |
| 04-L1 | 3.485+2.769=6.254 | Konsisten |
| 04-L2 | 8.000−3.675=4.325 | Konsisten |
| 04-L3 | 36×24 = 36×20 + 36×4 = 864 | Konsisten |
| 04-L4 | 936÷18=52; 52×18=936 | Konsisten |
| 04-L5 | 125=8×15+5; sisa 5<8 | Konsisten |
| 04-L6 | 72−8×6+45÷5 = 72−48+9 = 33 | Konsisten |
| 04-L7 | 17×24=408; 408=16×25+8; sisa 8<16 | Konsisten |

**Temuan:** kelima contoh terbimbing dan tujuh latihan cocok dengan operasi, urutan operasi, serta identitas pembagian bersisa. Tidak ditemukan kesalahan hitung atau kunci pada item yang diperiksa. Klaim provenance HTML sumber mentah tetap belum tersertifikasi, sebagaimana dinyatakan dalam naskah.

### 20.3 Kesimpulan batch 03–04

- Materi 03: 5 contoh, 7 latihan, dan 4 transfer diperiksa; hasil matematika konsisten.
- Materi 04: 5 contoh terbimbing dan 7 latihan diperiksa; seluruh hitungan/kunci konsisten.
- Status matematika tertulis: **PASS — NON-BLIND ITEM-LEVEL CROSS-CHECK** untuk item yang tercantum.
- Belum menjadi pengesahan visual/provenance sumber atau uji siswa; acceptance keseluruhan tetap HOLD.


## 21. Audit item-level terperinci — materi 05–07

Metode: **NON-BLIND CROSS-CHECK**. Semua perhitungan dibandingkan dengan soal dan kunci pada snapshot `main`; hasil di bawah tidak mengklaim blind audit.

### 21.1 Materi 05 — Operasi bilangan pecahan

**Contoh kerja:** C1 (2/7+3/7=5/7); C2 (1/2+1/4=3/4); C3 (5/6-1/3=1/2); C4 (3×2/5=6/5=1,1/5); C5 (3/4÷3=1/4); C6 (1-3/8=5/8); C7 (3/4-1/8+1/2=6/8-1/8+4/8=9/8=1,1/8). **Ketujuh contoh konsisten.**

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 05-L1 | 3/8+2/8=5/8 | Konsisten |
| 05-L2 | 4/9+2/9=6/9=2/3 | Konsisten |
| 05-L3 | 7/10−1/5=7/10−2/10=1/2 | Konsisten |
| 05-L4 | 1−2/5=5/5−2/5=3/5 | Konsisten |
| 05-L5 | 5×2/7=10/7=1 3/7 | Konsisten |
| 05-L6 | 4/5÷2=4/10=2/5 | Konsisten |
| 05-L7 | 2/3+1/6=5/6 | Konsisten |
| 05-L8 | 1/2+1/5=5/10+2/10=7/10 | Konsisten |
| 05-L9 | 2/3+3/4=8/12+9/12=17/12=1 5/12 | Konsisten |
| 05-L10 | 7/8−3/4=1/8 | Konsisten |
| 05-L11 | 9/10−2/5=5/10=1/2 | Konsisten |
| 05-L12 | 2/5+1/3=6/15+5/15=11/15 | Konsisten |
| 05-L13 | 7×2/9=14/9=1 5/9 | Konsisten |
| 05-L14 | 5/8÷2=5/16 | Konsisten |
| 05-L15 | 5/6÷3=5/18 meter | Konsisten |
| 05-L16 | 3/4−1/8=5/8 kg | Konsisten |
| 05-L17 | 7/8÷2=7/16 meter | Konsisten |
| 05-L18 | 5/6−1/3+1/2=5/6−2/6+3/6=1 L | Konsisten |
| 05-L19 | 1/2+1/3=3/6+2/6=5/6; 2/5 mustahil karena lebih kecil dari 1/2 | Konsisten |
| 05-L20 | Contoh 1/2÷2=1/4 dan 3/4÷3=1/4 | Konsisten |
| 05-L21 | 4×3/5=12/5>3/5; untuk n≥2 dan pecahan positif, n·a/b>a/b | Konsisten |
| 05-L22 | 2/3÷2=2/6=1/3, bukan 2/3×2 | Konsisten |
| 05-L23 | 9/10÷3=9/30=3/10=(9÷3)/10 | Konsisten |

**Pemeriksaan strategi cepat:** rumus ((a/b)+(c/d)=(ad+bc)/(bd)) dan pengurangan ((ad-bc)/(bd)) sah untuk penyebut positif; naskah membatasi domain dan menyebut pemeriksaan dengan penyebut sama. Tidak ditemukan kesalahan matematika pada 7 contoh dan 23 latihan/kunci.

### 21.2 Materi 06 — KPK, FPB, dan faktor

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 06-CA | Faktor 18 = 1,2,3,6,9,18 | Konsisten |
| 06-CB | KPK(6,8)=24 | Konsisten |
| 06-CC | FPB(24,36)=12; 12 paket, masing-masing 2 apel dan 3 jeruk | Konsisten |
| 06-CD | 24=2³×3 dan 36=2²×3²; FPB=12, KPK=72 | Konsisten |
| 06-CE | KPK(2,3,4)=12 minggu | Konsisten dengan asumsi mulai bersama |
| 06-CF | Jadwal mulai hari 0 dan 2, interval 6 dan 8; pertama bertemu hari 18, berikutnya berjarak 24 | Konsisten |
| 06-CG | Untuk dua bilangan: (24×36)/FPB 12 = KPK 72; pembatasan identitas untuk dua bilangan dinyatakan | Konsisten |
| 06-L1 | Faktor 20 = 1,2,4,5,10,20 | Konsisten |
| 06-L2 | Lima kelipatan positif pertama 7 = 7,14,21,28,35 | Konsisten |
| 06-L3 | FPB(18,30)=6 | Konsisten |
| 06-L4 | KPK(6,9)=18 | Konsisten |
| 06-L5 | FPB(12,18)=6; KPK=36 | Konsisten |
| 06-L6 | Faktor 36 = 1,2,3,4,6,9,12,18,36; berhenti di pasangan 6×6 | Konsisten |
| 06-L7 | KPK(8,12)=24 menit | Konsisten |
| 06-L8 | FPB(30,42)=6 paket; 5 merah dan 7 biru per paket | Konsisten |
| 06-L9 | KPK(6,8,15)=120 | Konsisten |
| 06-L10 | KPK(15,20)=60 menit; 06.00+60 menit=07.00 | Konsisten |
| 06-L11 | FPB(72,96)=24 cm; masing-masing 3 dan 4 potongan | Konsisten |
| 06-L12 | FPB(36,48,60)=12 | Konsisten |
| 06-L13 | KPK(12,18)=36; kejadian bersama ke-3 setelah detik 0 adalah detik 108 | Konsisten |
| 06-L14 | KPK(4,6)=12, bukan 24 | Konsisten |
| 06-L15 | FPB(8,12)=4; FPB(4,8)=4 sebagai contoh pendukung | Konsisten |
| 06-L16 | Relatif prima 4 dan 9: FPB=1, KPK=36 | Konsisten |
| 06-L17 | Pernyataan: Benar, Benar, Salah, Salah | Konsisten |
| 06-L18 | Faktor 48 sekaligus kelipatan 6 pada opsi: 12, 24, 48 | Konsisten |
| 06-L19 | KPK(9,12)=36, bukan 108; FPB=3 | Konsisten |
| 06-L20 | Fase awal berbeda: hari pertama 18; jarak berikutnya 24 hari | Konsisten |

**Temuan:** asumsi fase awal sama dibedakan dari fase awal berbeda; identitas FPB×KPK secara eksplisit dibatasi pada dua bilangan. Kunci PGK 17 dan MCMA 18 cocok dengan himpunan jawaban. Tidak ditemukan kesalahan hitung pada 7 contoh dan 20 latihan/kunci.

### 21.3 Materi 07 — Bangun datar

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 07-C1 | Sisi 5,5,8 memenuhi 5+5>8; klasifikasi sama kaki | Konsisten |
| 07-C2 | 35°+55°+90°=180°; siku-siku | Konsisten |
| 07-C3 | Sisi 6,6,6 → sama sisi; sudut 60°,60°,60° → lancip | Konsisten |
| 07-C4 | Empat sudut siku-siku memastikan persegi panjang; tanpa data empat sisi sama, belum pasti persegi | Konsisten |
| 07-C5 | Dua pasang sisi berhadapan sejajar → jajar genjang; tidak otomatis memenuhi sifat khusus persegi panjang/belah ketupat | Konsisten |
| 07-C6 | Empat sisi sama dan tanpa sudut siku-siku → belah ketupat; kondisi (v) menyingkirkan persegi | Konsisten |
| 07-C7 | Potongan persegi diagonal: dua segitiga sama kaki siku-siku; susunan yang dijelaskan dapat membentuk persegi dan jajar genjang | Konsisten |
| 07-L1 | Tiga ruas garis membentuk segitiga dengan 3 titik sudut | Konsisten |
| 07-L2 | 7+7>10; segitiga sama kaki dapat dibentuk | Konsisten |
| 07-L3 | 40°+50°+90°=180°; segitiga siku-siku | Konsisten |
| 07-L4 | Klasifikasi sisi dan sudut menjawab dua dasar berbeda | Konsisten |
| 07-L5 | 5 ruas garis = segilima; 8 = segidelapan | Konsisten |
| 07-L6 | Empat ruas garis + satu busur bukan segi banyak | Konsisten |
| 07-L7 | 6,6,6 → sama sisi; 60°,60°,60° → lancip | Konsisten |
| 07-L8 | Empat sisi sama, tanpa siku-siku → belah ketupat | Konsisten |
| 07-L9 | Empat sudut siku-siku dan sisi berhadapan sama → persegi panjang; persegi belum pasti | Konsisten |
| 07-L10 | 5,5,8,8 dengan pasangan sama berdekatan → layang-layang, bukan belah ketupat | Konsisten |
| 07-L11 | Dua persegi sisi 4 cm menempel penuh → persegi panjang 4×8 cm | Konsisten |
| 07-L12 | Potongan diagonal persegi → dua segitiga identik, sama kaki, siku-siku | Konsisten |
| 07-L13 | Jajar genjang termasuk trapesium pada konvensi inklusif, bukan eksklusif | Konsisten dengan konvensi yang dinyatakan |
| 07-L14 | Empat sisi sama, dua pasang sejajar, diagonal tegak lurus, tanpa siku-siku → belah ketupat | Konsisten |
| 07-L15 | Persegi memenuhi seluruh sifat persegi panjang; pernyataan murid salah | Konsisten |
| 07-L16 | Belah ketupat adalah jajar genjang karena dua pasang sisi berhadapan sejajar | Konsisten |
| 07-L17 | Rotasi 45° tidak mengubah sifat penentu persegi panjang | Konsisten |
| 07-L18 | Dua segitiga hasil potong diagonal dapat disusun kembali menjadi persegi panjang atau jajar genjang sesuai sisi tempel | Konsisten; syarat susunan dijelaskan |

**Catatan geometri:** klasifikasi segitiga menurut sisi/sudut dipisahkan; konvensi sama kaki dan trapesium inklusif disebut eksplisit. Jawaban nama bangun mengikuti sifat, bukan orientasi gambar. Tidak ditemukan kesalahan pada 7 contoh dan 18 latihan/kunci yang diperiksa.

### 21.4 Kesimpulan batch 05–07

- Materi 05: 7 contoh dan 23 latihan/kunci konsisten.
- Materi 06: 7 contoh dan 20 latihan/kunci konsisten.
- Materi 07: 7 contoh dan 18 latihan/kunci konsisten.
- Tidak ditemukan kesalahan matematika kritis pada item tertulis yang diperiksa.
- Status batch 05–07: **PASS — NON-BLIND ITEM-LEVEL CROSS-CHECK** untuk matematika tertulis dan konsistensi jawaban. Audit visual eksternal dan uji siswa tidak diklaim selesai.


## 22. Audit item-level terperinci — materi 08–10

Metode: **NON-BLIND CROSS-CHECK**. Pemeriksaan dilakukan terhadap teks stimulus, data numerik, kunci, satuan, serta orientasi yang dijelaskan. Tidak mengklaim inspeksi visual aset grafis eksternal yang tidak tersedia pada file teks.

### 22.1 Materi 08 — Bangun ruang dan visualisasi

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 08-C1 | Denah [2,1,0] dan [1,3,2]: total 9; tampak atas 5 petak; per lapis 5+3+1=9 | Konsisten |
| 08-C2 | Tampak depan maksimum kolom [2,3,2]; tampak samping kanan per baris depan→belakang [2,3] | Konsisten |
| 08-C3 | Jumlah tinggi tampak depan 2+3+2=7 bukan total 9; selisih 2 kubus tersembunyi dari depan | Konsisten |
| 08-C4 | Tampak atas semua petak terisi dan tampak depan [2,1]: dua denah yang cocok memberi total 5 dan 6 | Konsisten |
| 08-C5 | Balok 2×2×1 + tumpukan 1×1×2 tanpa tumpang tindih = 4+2=6 kubus | Konsisten |
| 08-C6 | Denah [2,1]/[1,3]: total 7; tampak depan [2,3]; terlihat 5; tersembunyi 2 | Konsisten |
| 08-L1 | Kubus: 6 sisi, 12 rusuk, 8 titik sudut | Konsisten |
| 08-L2 | Balok: 12 rusuk, 8 titik sudut; sisi berhadapan kongruen | Konsisten |
| 08-L3 | Kubus merupakan balok khusus dengan panjang=lebar=tinggi | Konsisten |
| 08-L4 | Denah satu baris [1,3,2] berjumlah 6 | Konsisten |
| 08-L5 | Denah [1,2]/[2,1] berjumlah 6 | Konsisten |
| 08-L6 | Denah [3,1]/[0,2]: 3 petak terisi dan total 6 kubus | Konsisten |
| 08-L7 | Denah [2,1]/[1,3]: total 7; tampak depan [2,3] | Konsisten |
| 08-L8 | Tampak samping kanan urutan depan→belakang [2,3] | Konsisten |
| 08-L9 | Denah [1,0,2]/[2,1,1]: total 7; tampak depan [2,1,2] | Konsisten |
| 08-L10 | Tampak depan [1,3,2] tidak menentukan total; contoh 6 dan 9 kubus sama-sama cocok | Konsisten |
| 08-L11 | Enam petak terisi berarti minimum 6 kubus; tinggi tidak diketahui dari tampak atas | Konsisten |
| 08-L12 | Balok 3×2×1 + tumpukan 1×1×2 tanpa tumpang tindih = 8 kubus | Konsisten |
| 08-L13 | Empat petak terisi dan tampak depan [2,2] memungkinkan total 6, 7, atau 8; min 6, maks 8 | Konsisten |
| 08-L14 | Denah [1,2]/[2,1]: total 6, tampak depan [2,2], tersembunyi 2 | Konsisten |
| 08-L15 | Dua denah dengan tampak depan [2,1] dapat berjumlah 3 dan 4 | Konsisten |
| 08-L16 | Tampak samping kanan dari depan→belakang adalah [2,3], bukan [3,2] | Konsisten |
| 08-L17 | Satu baris kedalaman [1,2,3] tidak memiliki kubus saling menutupi; total sama dengan jumlah tampak 6 | Konsisten |
| 08-L18 | Balok 4×3×2 adalah contoh balok bukan kubus | Konsisten |

**Catatan orientasi:** urutan depan→belakang disebut eksplisit; maksimum proyeksi tidak disamakan dengan total kubus. Perbedaan antara 0 (pasti kosong) dan tidak ada data (belum diketahui) juga dijelaskan. Tidak ditemukan kesalahan hitung atau logika proyeksi pada enam contoh dan 18 latihan/kunci.

### 22.2 Materi 09 — Satuan panjang

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 09-C1 | 18 cm×10=180 mm | Konsisten |
| 09-C2 | 1,45 m×100=145 cm | Konsisten |
| 09-C3 | 3.600 mm÷1.000=3,6 m | Konsisten |
| 09-C4 | 1,2 m=120 cm; 120+75=195 cm=1,95 m | Konsisten |
| 09-C5 | Taksiran 100 cm vs ukur 118 cm; selisih 18 cm | Konsisten |
| 09-L1 | 7 cm=70 mm | Konsisten |
| 09-L2 | 4 m=400 cm | Konsisten |
| 09-L3 | 2,5 km=2.500 m | Konsisten |
| 09-L4 | 3.400 mm=3,4 m | Konsisten |
| 09-L5 | 560 cm=5,6 m | Konsisten |
| 09-L6 | 1,25 m=125 cm | Konsisten |
| 09-L7 | 2 m−65 cm=200−65=135 cm | Konsisten |
| 09-L8 | 1,4 km+850 m=1.400+850=2.250 m | Konsisten |
| 09-L9 | 2.800 mm=2,8 m > 2,6 m; selisih 0,2 m | Konsisten |
| 09-L10 | Panjang dari tanda 2 cm sampai 17 cm = 17−2=15 cm | Konsisten |
| 09-L11 | 1,5 m=150 cm; selisih dengan 148 cm = 2 cm | Konsisten |
| 09-L12 | Skala 1:100.000; 3 cm×100.000=300.000 cm=3 km | Konsisten |

**Catatan:** urutan mm–cm–dm–m–dam–hm–km dan faktor konversinya konsisten. Naskah mengingatkan pengukuran dimulai dari tanda nol, bukan ujung penggaris yang rusak. Butir peta mencantumkan skala sehingga jawaban dapat ditentukan.

### 22.3 Materi 10 — Satuan volume dan berat

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 10-C1 | 2,5 L=2.500 mL | Konsisten |
| 10-C2 | 750 mL=0,75 L | Konsisten |
| 10-C3 | 3,4 kg=3.400 g | Konsisten |
| 10-C4 | 1 kg 250 g+750 g=1.250+750=2.000 g=2 kg | Konsisten |
| 10-C5 | 600+450=1.050 mL=1,05 L; kelebihan dari 1 L=50 mL | Konsisten |
| 10-C6 | Kubus rusuk 1 dm: 1 dm³=1 L; massa tidak otomatis 1 kg | Konsisten |
| 10-C7 | 2,5 kL=2.500 L=2.500.000 mL | Konsisten |
| 10-C8 | Beras 3.000 g + gula 1.000 g + mi 425 g = 4.425 g; 425 g<500 g; 500 g>425 g | Konsisten dengan kunci resmi P1 dan P3 |
| 10-C9 | 0,8 hL=80 L; 80÷20=4 pengisian, bukan 5 | Konsisten dengan adaptasi; pernyataan portal yang tidak terbaca tidak disalin |
| 10-L1 | 4 L=4.000 mL | Konsisten |
| 10-L2 | 350 mL=0,35 L | Konsisten |
| 10-L3 | 7 dL=700 mL | Konsisten |
| 10-L4 | 2,5 kL=2.500 L | Konsisten |
| 10-L5a/b | 3 daL=30 L; 2,5 hL=250 L | Konsisten |
| 10-L6 | 450 cL=4,5 L | Konsisten |
| 10-L7 | 5 kg=5.000 g | Konsisten |
| 10-L8 | 850 g=0,85 kg | Konsisten |
| 10-L9a/b | 6 dag=60 g; 3 hg=300 g | Konsisten |
| 10-L10 | 1.250 mg=1,25 g | Konsisten |
| 10-L11 | 2,5 dg=250 mg | Konsisten |
| 10-L12 | 1 kg 350 g=1.350 g | Konsisten |
| 10-L13 | 1,25 L+350 mL=1.600 mL=1,6 L | Konsisten |
| 10-L14 | 3×250 g=750 g=0,75 kg | Konsisten |
| 10-L15 | 2.000−1.450=550 mL | Konsisten |
| 10-L16 | 2,4 kL=2.400 L=2.400.000 mL | Konsisten |
| 10-L17 | 250 mL+1,5 L=1.750 mL=1,75 L | Konsisten |
| 10-L18 | 1.200 g=1,2 kg<1,5 kg | Konsisten |
| 10-L19 | Liter mengukur volume; kilogram massa; relasi tergantung massa jenis | Konsisten |
| 10-L20 | Kubus 10 cm: 1.000 cm³=1.000 mL=1 L | Konsisten |
| 10-L21 | (1) benar; (2) salah karena 2.500 g=25 hg; (3) benar | Konsisten |
| 10-L22 | 3,2 kL=3.200 L, bukan 32 L | Konsisten |
| 10-L23 | 0,75 m³=750 L=750.000 mL | Konsisten |

**Catatan satuan:** massa dan kapasitas tidak dicampur; kesetaraan 1 dm³=1 L dan 1 cm³=1 mL dipakai untuk volume, sedangkan konversi massa menggunakan satuan massa. Soal 19 secara tepat menolak generalisasi 1 L=1 kg untuk semua zat. Tidak ditemukan kesalahan hitung pada sembilan contoh dan 23 latihan/kunci.

### 22.4 Kesimpulan batch 08–10

- Materi 08: 6 contoh dan 18 latihan/kunci konsisten pada denah, total kubus, proyeksi, orientasi, dan informasi yang belum cukup.
- Materi 09: 5 contoh dan 12 latihan/kunci konsisten.
- Materi 10: 9 contoh dan 23 latihan/kunci konsisten, termasuk subbutir konversi.
- Status batch 08–10: **PASS — NON-BLIND ITEM-LEVEL CROSS-CHECK** untuk matematika tertulis dan konsistensi kunci.
- Stimulus denah/tabel yang direpresentasikan sebagai teks telah diperiksa secara logis; tidak berarti seluruh tampilan grafis pada HTML sumber telah diuji pada perangkat.


## 23. Audit item-level terperinci — materi 11–15

Metode: **NON-BLIND CROSS-CHECK**. Semua item di bawah diperiksa setelah kunci terlihat. Untuk item terbuka, pemeriksaan mencakup contoh jawaban sah dan kecukupan alasan; tidak membatasi jawaban hanya pada satu bentuk yang setara.

### 23.1 Materi 11 — Waktu dan kecepatan

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 11-C1 | 08.35→09.00=25 menit; →10.00=60; →10.10=10; total 1 j 35 m | Konsisten |
| 11-C2 | 22.40→24.00=1 j 20 m; 00.00→01.15=1 j 15 m; total 2 j 35 m | Konsisten |
| 11-C3 | 12 km/jam×2,5 jam=30 km | Konsisten |
| 11-C4 | 150 km÷50 km/jam=3 jam | Konsisten |
| 11-C5 | (60+40) km÷(1+1) jam=50 km/jam | Konsisten |
| 11-L1 | 3 menit×60=180 detik | Konsisten |
| 11-L2 | 2,5 jam×60=150 menit | Konsisten |
| 11-L3 | 4 pekan×7=28 hari | Konsisten |
| 11-L4 | 07.25→08.10=45 menit | Konsisten |
| 11-L5 | 09.40→11.05=1 jam 25 menit | Konsisten |
| 11-L6 | 21.50→24.00=2 j 10 m; →00.20=20 m; total 2 j 30 m | Konsisten |
| 11-L7 | Februari tahun kabisat=29 hari | Konsisten |
| 11-L8 | 15 km/jam×3 jam=45 km | Konsisten |
| 11-L9 | 180 km÷60 km/jam=3 jam | Konsisten |
| 11-L10 | 12 km÷2 jam=6 km/jam | Konsisten |
| 11-L11 | 30 menit=0,5 jam; 2,4÷0,5=4,8 km/jam | Konsisten |
| 11-L12 | 80+60=140 km; waktu termasuk berhenti=2+0,5+1=3,5 jam; rata-rata=40 km/jam | Konsisten dengan instruksi termasuk berhenti |
| 11-L13 | Bulan kalender berjumlah 28/29/30/31 hari | Konsisten |
| 11-L14 | Rata-rata dua laju tidak selalu 50; harus memakai total jarak÷total waktu dan durasi tiap tahap | Konsisten |

**Catatan:** definisi waktu perjalanan pada butir 12 menyebut berhenti ikut dihitung; karena itu total waktu 3,5 jam benar. Naskah tidak menyamakan satu bulan dengan 30 hari dan tidak memakai rata-rata aritmetika laju sebagai aturan universal.

### 23.2 Materi 12 — Keliling, luas, dan volume

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 12-C1 | K persegi panjang 8×5 = 2(8+5)=26 cm | Konsisten |
| 12-C2 | Luas segitiga = ½×10×6=30 cm² | Konsisten |
| 12-C3 | Luas L = 8×6−3×2=42 cm²; dekomposisi 8×4+5×2=42 | Konsisten |
| 12-C4 | Potongan tepat di sudut: keliling 28−3−2+3+2=28 cm | Konsisten |
| 12-C5 | Trapesium: ½(10+6)×4=32 cm² | Konsisten |
| 12-C6 | Volume balok 6×4×3=72 cm³ | Konsisten |
| 12-C7a | Gabungan tanpa tumpang tindih: 2×3×2 + 1×2×2 = 12+4=16 cm³ | Konsisten |
| 12-C7b | Balok 6×4×4 dikurangi rongga 2×2×2 = 96−8=88 cm³ | Konsisten |
| 12-L1 | Persegi sisi 7: K=28 cm | Konsisten |
| 12-L2 | Persegi panjang 9×4: K=26 cm | Konsisten |
| 12-L3 | Segitiga sisi 5,6,7: K=18 cm | Konsisten |
| 12-L4 | Persegi panjang 8×5: L=40 cm² | Konsisten |
| 12-L5 | Persegi sisi 6: L=36 cm² | Konsisten |
| 12-L6 | Segitiga alas 12, tinggi tegak lurus 5: L=30 cm² | Konsisten |
| 12-L7 | Kubus sisi 4: V=64 cm³ | Konsisten |
| 12-L8 | Balok 8×3×2: V=48 cm³ | Konsisten |
| 12-L9 | Luas 10×8 dikurangi 2×3 = 74 cm² | Konsisten |
| 12-L10 | Luas L 7×5 dikurangi 2×2 = 31 cm² | Konsisten |
| 12-L11 | Segi enam beraturan sisi 5: K=6×5=30 cm | Konsisten |
| 12-L12 | Potongan sudut tidak mengubah keliling persegi panjang 7×5: 24 cm | Konsisten |
| 12-L13 | Trapesium siku-siku: 5×4 + ½×4×4 = 28 cm² | Konsisten |
| 12-L14 | Kebun 12×8: pagar 40 m; rumput 96 m² | Konsisten |
| 12-L15a/b | Akuarium 50×30×40=60.000 cm³=60 L | Konsisten |
| 12-L16 | Gabungan tanpa tumpang tindih: 24+18=42 cm³ | Konsisten |
| 12-L17 | Bagian kedua 90−35=55 cm³ | Konsisten |
| 12-L18 | Luas segitiga ½×10×6=30 cm², bukan 60 | Konsisten |
| 12-L19 | 24+12−6 irisan=30 cm³ | Konsisten |
| 12-L20a/b | Potongan sudut: 32 cm; potongan tengah sisi: 36 cm | Konsisten |
| 12-L21 | Persegi 6×6 dan persegi panjang 8×4 sama-sama K=24 cm, luas 36 dan 32 cm² | Konsisten |

**Catatan:** satuan panjang/luas/volume dibedakan; tinggi segitiga dinyatakan tegak lurus; komplemen dipakai hanya bila potongan berada di dalam; irisan volume dikurangkan satu kali. Tidak ditemukan kesalahan hitung pada 7 heading contoh (8 kasus karena 7a/7b) dan 21 latihan/kunci.

### 23.3 Materi 13 — Sudut dan penaksiran

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 13-CA | 125° berada di antara 90° dan 180° → tumpul | Konsisten |
| 13-CB | Busur: nol pada kaki awal; 65° dipilih, bukan 115° | Konsisten |
| 13-CC | Putaran 12 ke 3 searah jarum jam = ¼×360°=90° | Konsisten dengan arah yang dinyatakan |
| 13-CD | Sedikit lebih lebar dari 90° dan jauh dari 180° → sekitar 110° | Konsisten dengan deskripsi, bukan ukur presisi |
| 13-CE | Empat kali penggaris 30 cm ≈120 cm | Konsisten sebagai taksiran |
| 13-CF | Sudut bertolak belakang 40°; dua sudut bersebelahan 140° | Konsisten |
| 13-CG | 125°+x=180° → x=55° | Konsisten |
| 13-L1 | 40° lancip | Konsisten |
| 13-L2 | 90° siku-siku | Konsisten |
| 13-L3 | 150° tumpul | Konsisten |
| 13-L4 | Setengah putaran=180° | Konsisten |
| 13-L5 | Panjang kaki tidak menentukan besar sudut; bukaan yang menentukan | Konsisten |
| 13-L6 | Orientasi berbeda tidak mengubah bukaan yang sama | Konsisten |
| 13-L7 | 118° pada skala nol kaki awal → tumpul | Konsisten |
| 13-L8 | 90°−34°=56° | Konsisten |
| 13-L9 | Taksiran paling dekat di bawah 90° dari opsi =85° | Konsisten |
| 13-L10 | Putaran 12 ke 6 searah jarum jam=180° | Konsisten |
| 13-L11 | 180°−25°=155°; tumpul | Konsisten |
| 13-L12 | 5×25 cm≈125 cm | Konsisten sebagai taksiran |
| 13-L13 | Setengah 1 L≈500 mL | Konsisten |
| 13-L14 | 90°+x+35°=180° →55° | Konsisten |
| 13-L15 | Bertolak belakang 75°; sudut samping 105° masing-masing | Konsisten |
| 13-L16 | Pukul 05.00, jarum tepat pada angka: sudut terkecil 150° | Konsisten dengan asumsi jarum tepat pada tanda |
| 13-L17 | Sudut lancip pada busur dua skala: 35°, bukan 145° | Konsisten |
| 13-L18 | Sudut tumpul pada opsi: 95° dan 145° | Konsisten |
| 13-L19 | (a) Benar; (b) Benar; (c) Salah; (d) Benar | Konsisten |
| 13-L20 | Segitiga: 180°−55°−65°=60° | Konsisten |
| 13-L21 | Tinggi pintu paling masuk akal sekitar 2 m | Konsisten sebagai estimasi berbasis pembanding |

**Catatan:** pembacaan busur memakai skala yang nolnya berada pada kaki awal; taksiran diberi kata “sekitar”; asumsi jarum jam tepat pada angka dinyatakan. Tidak ditemukan kesalahan matematika pada 7 contoh dan 21 latihan/kunci.

### 23.4 Materi 14 — Penyajian data

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 14-C1 | Data warna merah 3, biru 3, hijau 1, kuning 1; total 8 | Konsisten |
| 14-C2 | Legenda 1 simbol=2: A=8, B=6, C=10; total 24 | Konsisten |
| 14-C3 | Batang A/B/C/D =4/6/3/5; total 18 | Konsisten |
| 14-C4 | Diagram batang untuk perbandingan; tabel untuk angka tepat; total tetap 120 | Konsisten |
| 14-C5 | Interval 2 harus berjarak visual sama | Konsisten |
| 14-C6 | Piktogram: Rina 10, Dika 8, Siti 3; Benar/Salah = B/S/B | Konsisten |
| 14-L1 | A=3, B=2, C=1 | Konsisten |
| 14-L2 | Frekuensi = banyak data dalam kategori | Konsisten |
| 14-L3 | 4 simbol×3 benda=12 benda | Konsisten |
| 14-L4 | Komponen diagram: judul, kategori/sumbu kategori, sumbu nilai/skala | Konsisten |
| 14-L5 | Total tabel memeriksa data hilang/ganda | Konsisten |
| 14-L6 | Data 2,3,2,4,3,2 → 2:3; 3:2; 4:1; total 6 | Konsisten |
| 14-L7 | Merah 5, biru 4, hijau 3 simbol | Konsisten |
| 14-L8 | Skala interval 2: A=6, B=10, C=8 | Konsisten |
| 14-L9 | 7 simbol×4=28 | Konsisten |
| 14-L10 | 8+6+5+3=22 | Konsisten |
| 14-L11 | Tabel vs diagram dipilih sesuai kebutuhan angka tepat/perbandingan | Konsisten |
| 14-L12 | Batang P pada 6 → frekuensi 6 | Konsisten |
| 14-L13 | Selisih data mentah 15 dengan frekuensi 14 menunjukkan data hilang/salah kategori; pemeriksaan ulang tepat | Konsisten |
| 14-L14 | 10÷5=2 simbol; 15÷5=3 simbol | Konsisten |
| 14-L15 | Sumbu 0,1,3,4 memiliki interval tak sama; skala visual salah | Konsisten |
| 14-L16 | Data 8,8,9,10,10,10,11 → frekuensi 8:2, 9:1, 10:3, 11:1 | Konsisten |
| 14-L17 | 2½ simbol×4 tiket=10 tiket | Konsisten |
| 14-L18 | Jawaban terbuka; kriteria total, turus, label, skala dan batang sebanding dinyatakan | Konsisten |
| 14-L19 | Diagram pengunjung: total 50; Rabu bukan terbanyak; selisih 15−5=10 → B/S/B | Konsisten |
| 14-L20 | Tabel ekskul total 28; benar hanya (1) dan (2) | Konsisten |

**Catatan:** nilai total 28 pada butir 20, bukan 27; kunci memilih (1) dan (2) dengan benar. Skala, legenda, jumlah data, dan pernyataan Benar/Salah konsisten pada item yang diperiksa.

### 23.5 Materi 15 — Interpretasi data

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 15-C1 | Buku: tertinggi 25, terendah 18, selisih 7 | Konsisten |
| 15-C2 | Piktogram 4+3+2=9 simbol; 9×3=27 tanaman | Konsisten |
| 15-C3 | Diagram batang 12,16,14,18; total 60; pernyataan B/B/S | Konsisten |
| 15-C4 | Skala 5: nilai 15,25,20,30,10; total 100; pernyataan B/S/S | Konsisten |
| 15-C5 | B=12 terbanyak dalam pekan tercatat; klaim “selalu” tidak didukung | Konsisten |
| 15-C6 | Stok tertinggi 24 sebagai acuan sementara, bukan jaminan kebutuhan | Konsisten |
| 15-L1 | Terbanyak Selasa=15 | Konsisten |
| 15-L2 | Tersedikit Rabu=9 | Konsisten |
| 15-L3 | 15−9=6 | Konsisten |
| 15-L4 | 4+6+5=15 | Konsisten |
| 15-L5 | 11−7=4 | Konsisten |
| 15-L6 | Judul/satuan diperlukan untuk menghindari salah tafsir | Konsisten |
| 15-L7a/b | 6+4=10 siswa; selisih 2 siswa | Konsisten dengan kelompok terpisah |
| 15-L8 | 14+18+16=48; B terbanyak | Konsisten |
| 15-L9 | Y=20; X=12; selisih 8 | Konsisten |
| 15-L10 | 25−20=5 unit | Konsisten |
| 15-L11 | Total kehadiran 114; bukan otomatis 114 individu unik | Konsisten |
| 15-L12 | Rabu 22 adalah nilai terbesar pada tiga hari yang ditampilkan | Konsisten |
| 15-L13 | Total air 325 L; A−B=25 L | Konsisten |
| 15-L14a/b/c | P=10, Q=6, R=14, S=8; R terbesar; R−P=4 | Konsisten |
| 15-L15a/b/c | Angka 2 dan 6 seri 5 kali; total 20; frekuensi 2 lima kali frekuensi 5 | Konsisten |
| 15-L16 | Kenaikan penjualan bersamaan hujan tidak membuktikan sebab tunggal | Konsisten |
| 15-L17 | Kunjungan akhir pekan tidak dapat disimpulkan dari data Senin–Jumat | Konsisten |
| 15-L18 | 15−10=5; 15÷10=1,5 | Konsisten |
| 15-L19 | 30÷20=1,5; Q bukan dua kali P | Konsisten |
| 15-L20 | A=C=24; B paling sedikit; total 66; klaim lintas periode tidak didukung | Konsisten |
| 15-L21 | Acuan tertinggi 35 kursi plus cadangan; keterbatasan tiga pertemuan disebut | Konsisten sebagai rekomendasi bersyarat |

**Catatan:** kesimpulan dibatasi pada periode dan kategori yang disajikan; jumlah kehadiran dibedakan dari jumlah individu unik; data bersamaan tidak diperlakukan sebagai bukti sebab-akibat. Nilai seri pada butir 15-L15 dinyatakan benar oleh kunci.

### 23.6 Kesimpulan batch 11–15

- Materi 11: 5 contoh dan 14 latihan/kunci konsisten.
- Materi 12: 7 heading contoh (8 kasus) dan 21 latihan/kunci konsisten.
- Materi 13: 7 contoh dan 21 latihan/kunci konsisten.
- Materi 14: 6 contoh dan 20 latihan/kunci konsisten.
- Materi 15: 6 contoh dan 21 latihan/kunci konsisten.
- Status batch 11–15: **PASS — NON-BLIND ITEM-LEVEL CROSS-CHECK** untuk matematika tertulis, data, kunci, dan interpretasi pada snapshot yang diperiksa.
- Pemeriksaan ini tidak menggantikan uji tampilan HTML pada perangkat, aksesibilitas visual, atau pilot siswa.


## 24. Rekonsiliasi lintas materi, prompt audit, dan aset visual

### 24.1 Pasangan materi–prompt

Seluruh 15 prompt audit di `materi matematika/sd/prompt-audit/` di-fetch ulang dari `main`. Masing-masing target path cocok dengan materi final bernomor/topik sama.

| Materi | Prompt audit | Status pasangan |
|---:|---|---|
| 01 | `01-prompt-audit-pecahan-senilai.md` | Cocok |
| 02 | `02-prompt-audit-perbandingan-pengurutan-pecahan.md` | Cocok |
| 03 | `03-prompt-audit-relasi-bentuk-pecahan.md` | Cocok |
| 04 | `04-prompt-audit-operasi-bilangan-cacah.md` | Cocok |
| 05 | `05-prompt-audit-operasi-bilangan-pecahan.md` | Cocok |
| 06 | `06-prompt-audit-kpk-fpb-dan-faktor.md` | Cocok |
| 07 | `07-prompt-audit-bangun-datar.md` | Cocok |
| 08 | `08-prompt-audit-bangun-ruang-dan-visualisasi.md` | Cocok |
| 09 | `09-prompt-audit-satuan-panjang.md` | Cocok |
| 10 | `10-prompt-audit-satuan-volume-dan-berat.md` | Cocok |
| 11 | `11-prompt-audit-waktu-dan-kecepatan.md` | Cocok |
| 12 | `12-prompt-audit-keliling-luas-dan-volume.md` | Cocok |
| 13 | `13-prompt-audit-sudut-dan-penaksiran.md` | Cocok |
| 14 | `14-prompt-audit-penyajian-data.md` | Cocok |
| 15 | `15-prompt-audit-interpretasi-data.md` | Cocok |

Hasil: 15/15 prompt tersedia dan menunjuk materi target yang tepat. Prompt merupakan spesifikasi audit; keberadaannya tidak menggantikan bukti pemeriksaan pada §§19–23.

### 24.2 Pemeriksaan konsistensi konsep antarmateri

| Hubungan | Titik silang yang diperiksa | Hasil |
|---|---|---|
| 01 → 02 | Pecahan senilai menjadi prasyarat penyamaan penyebut/perbandingan; aturan pengali sama konsisten | Konsisten |
| 02 → 03 | Magnitudo pecahan dan pecahan di atas 1 menjadi jembatan relasi desimal/persen; tanda eksak vs pendekatan dijaga | Konsisten |
| 03 → 05 | Konversi pecahan/desimal/persen tidak mengubah aturan operasi pecahan; pecahan campuran dipakai sebagai bentuk hasil >1 | Konsisten |
| 05 → 06 | KPK penyebut dipakai pada penjumlahan/pengurangan; definisi KPK dan metode faktorisasi selaras | Konsisten |
| 07 → 13 | Jumlah sudut segitiga 180° pada bangun datar dipakai sebagai sifat/cek pada materi sudut; tidak ada kontradiksi | Konsisten |
| 08 → 12 | Kubus adalah balok khusus; volume dihitung dengan lapisan/kubus satuan dan rumus p×l×t; konversi cm³ ke liter konsisten | Konsisten |
| 09 → 12 | Satuan panjang cm/m menjadi dasar dimensi luas dan volume; faktor panjang tidak disalahgunakan sebagai faktor luas/volume | Konsisten |
| 10 → 12 | 1 cm³=1 mL dan 1 dm³=1 L; massa kg/g dipisahkan dari kapasitas L/mL | Konsisten |
| 11 → 13 | Durasi dan satuan waktu terpisah dari pengukuran sudut; penaksiran tetap menyebut satuan dan pembanding | Konsisten |
| 14 → 15 | Tabel/piktogram/diagram batang dan legenda/skala dipakai konsisten; interpretasi membatasi kesimpulan pada data yang tersedia | Konsisten |

**Catatan:** pemeriksaan silang di atas adalah rekonsiliasi definisi, aturan, satuan, dan asumsi yang tampak pada materi final. Ini bukan klaim bahwa seluruh sumber kurikulum eksternal diverifikasi ulang dari awal pada sesi ini.

### 24.3 Aset visual yang tersedia

Direktori `materi matematika/sd/aset-visual/` pada `main` berisi tiga SVG. Ketiganya diperiksa pada isi sumber SVG:

| Aset | Isi matematis | Hasil |
|---|---|---|
| `01-pecahan-senilai.svg` | Dua batang panjang sama, 3/4 dan 6/8; titik pada garis bilangan 3/4=6/8 | Konsisten |
| `02-perbandingan-pecahan.svg` | Batang 2/5 lebih panjang dari 2/7; garis bilangan menempatkan 3/8<1/2<5/9 | Konsisten |
| `03-relasi-bentuk-pecahan.svg` | Kisi 10×10 dengan 25 kotak diarsir; teks 25/100=0,25=25%, 0,4=40%, 0,04=4%, 0,375=37,5% | Konsisten |

Tidak ditemukan ketidaksesuaian matematis pada koordinat/label utama yang tertulis dalam tiga SVG tersebut. Batas pemeriksaan: sumber SVG dibaca sebagai kode; tidak dilakukan pengujian render lintas browser, ukuran layar, kontras aktual, atau aksesibilitas pembaca layar. Direktori aset visual tidak memuat SVG terpisah untuk materi 04–15; stimulus materi tersebut berupa teks, tabel, kisi, diagram monospace, atau deskripsi yang terdapat di naskah.

### 24.4 Rekap cakupan pemeriksaan item-level

| Materi | Contoh kerja | Latihan utama | Transfer/struktur khusus | Status pemeriksaan matematika tertulis |
|---:|---:|---:|---|---|
| 01 | 4 | 6 | 3 transfer | PASS — non-blind |
| 02 | 5 | 6 | 3 transfer | PASS — non-blind |
| 03 | 5 | 7 | 4 transfer/pendukung | PASS — non-blind |
| 04 | 5 | 7 | 7 latihan | PASS — non-blind |
| 05 | 7 | 23 | Transfer dalam butir 19–23 | PASS — non-blind |
| 06 | 7 | 20 | Fase awal berbeda; PGK | PASS — non-blind |
| 07 | 7 | 18 | Konvensi inklusif; komposisi | PASS — non-blind |
| 08 | 6 | 18 | Proyeksi/orientasi; subbutir | PASS — non-blind |
| 09 | 5 | 12 | 3 tantangan transfer, termasuk skala peta | PASS — non-blind |
| 10 | 9 | 23 | Subbutir konversi; PGK | PASS — non-blind |
| 11 | 5 | 14 | Kecepatan rata-rata/berhenti | PASS — non-blind |
| 12 | 7 heading / 8 kasus | 21 | Irisan/rongga; subbutir | PASS — non-blind |
| 13 | 7 | 21 | Empat pernyataan PGK; jam | PASS — non-blind |
| 14 | 6 | 20 | PGK Kategori dan MCMA | PASS — non-blind |
| 15 | 6 | 21 | Subpertanyaan dan interpretasi | PASS — non-blind |

Semua 15 materi sekarang memiliki catatan item-level di dokumen ini. Hitungan latihan adalah nomor utama; jumlah subrespons dapat lebih besar.

### 24.5 Keputusan akhir setelah audit item-level dan rekonsiliasi

1. **Audit matematika tertulis:** PASS pada 15/15 materi untuk seluruh contoh, latihan, dan kunci yang direkonsiliasi dalam §§19–23. Label wajib: **NON-BLIND ITEM-LEVEL CROSS-CHECK**.
2. **Konsistensi lintas materi:** PASS pada hubungan konsep dan satuan yang tercatat pada §24.2.
3. **Pasangan prompt audit:** PASS inventaris 15/15 pada §24.1.
4. **Aset visual yang tersedia:** 3/3 SVG yang ada diperiksa secara matematis pada §24.3.
5. **Batas yang belum diuji:** render SVG lintas browser/perangkat, kontras dan aksesibilitas visual aktual, serta kesetaraan/provenance byte HTML sumber lama. Materi teks tidak diuji sebagai pilot kepada siswa.
6. **Tidak ada revisi materi final:** semua blob SHA 15 materi yang di-fetch ulang tetap identik dengan snapshot §18.2. Perubahan sesi ini hanya pada dokumen cross-audit.

**Status akhir:** **ITEM-LEVEL CROSS-AUDIT MATEMATIKA 15/15 = PASS (NON-BLIND)**. **ALL CROSS-AUDIT END-TO-END = HOLD TERBATAS** sampai pengujian render/aksesibilitas visual dan pemeriksaan provenance yang memang diperlukan selesai. Jangan menyamakan PASS matematika tertulis dengan sertifikasi visual atau hasil belajar siswa.


## 25. Tambahan rekonsiliasi tantangan transfer materi 09

Pada pemeriksaan lanjutan, bagian **Tantangan transfer** materi 09 direkonsiliasi terpisah agar tidak tercampur dengan 12 latihan utama.

| ID | Pemeriksaan independen | Hasil |
|---|---|---|
| 09-T1 | 2,7 m=270 cm; 2.800 mm=280 cm; 2.900 mm=290 cm. Urutan: 2,7 m < 280 cm < 2.900 mm | Konsisten |
| 09-T2 | 3,5 m=350 cm; 350−125=225 cm=2,25 m | Konsisten |
| 09-T3 | 6 cm×50.000=300.000 cm=3.000 m=3 km | Konsisten |

**Koreksi kelengkapan ledger:** baris rekap materi 09 pada §24.4 kini menyebut 12 latihan utama dan 3 tantangan transfer. Ketiganya konsisten; status materi 09 tetap **PASS — NON-BLIND ITEM-LEVEL CROSS-CHECK** untuk matematika tertulis.


## 26. Audit visual dan aksesibilitas — pemeriksaan sumber dan batas render

### 26.1 Tiga aset SVG: pemeriksaan geometri, label, dan kontras

Pemeriksaan dilakukan pada source SVG yang tersimpan di `materi matematika/sd/aset-visual/`. Koordinat, ukuran, label, pembagian, dan warna sumber dihitung/dibaca langsung.

| Aset | Validasi isi visual | Hasil |
|---|---|---|
| 01 Pecahan senilai | Dua batang sama panjang 560 unit; arsiran 420 unit (3/4) pada keduanya; pembagian 4 dan 8 bagian tepat; titik 3/4=6/8 berada pada posisi 75% garis | PASS sumber |
| 02 Perbandingan pecahan | Batang 2/5 mengarsir 168/420; 2/7 mengarsir 120/420; garis bilangan menempatkan 3/8 pada 0,375 dan 5/9 pada 0,555… di sekitar 1/2 | PASS sumber |
| 03 Relasi bentuk pecahan | Kisi 10×10 berisi tepat 25 kotak diarsir; teks 25/100=0,25=25%; contoh 0,4=40%, 0,04=4%, dan 0,375=37,5% benar | PASS sumber |

Pemeriksaan batas kanvas: seluruh koordinat teks utama dan objek berada dalam viewBox masing-masing. Tidak tampak objek utama terpotong menurut koordinat sumber.

### 26.2 Kontras warna

Perhitungan kontras relatif dari nilai warna pada SVG:

| Pasangan | Rasio kontras | Makna |
|---|---:|---|
| Teks gelap `#172033` pada putih `#ffffff` | 16,27:1 | Memenuhi ambang teks WCAG AA |
| Biru penanda `#2463a6` pada putih | 6,16:1 | Kontras kuat untuk penanda |
| Arsiran `#8bb8e8` pada putih | 2,08:1 | Tidak cukup jika warna arsiran berdiri sendiri sebagai satu-satunya pembeda |

Keputusan: arsiran biru muda tidak boleh menjadi satu-satunya pembawa informasi. Pada SVG 01–03, pembagian/tepi sel memakai garis gelap, sementara label teks menjelaskan makna; struktur tidak bergantung pada warna saja. Untuk produksi berikutnya, pertahankan garis batas gelap dan label/tekstual. Jangan menghapus outline atau mengandalkan perbedaan biru muda–putih saja.

### 26.3 Stimulus diagram berbasis teks pada materi 08 dan 14–15

- Materi 08 memakai denah/kisi berangka dan menetapkan orientasi depan→belakang serta tampak samping; pemeriksaan sumber sebelumnya memastikan proyeksi tidak disamakan dengan total kubus.
- Materi 14 menggunakan tabel dan diagram/piktogram berbasis teks dengan legenda dan skala eksplisit.
- Materi 15 menggunakan tabel Markdown dan diagram batang/piktogram dalam blok monospace. Panjang batang contoh 3 sesuai 12/16/14/18 pada skala 2; contoh 4 sesuai 15/25/20/30/10 pada skala 5; latihan 14 sesuai P=10, Q=6, R=14, S=8 pada skala 2; latihan 19 sesuai P=20 dan Q=30 pada skala 10.
- Untuk diagram tanpa nilai tercetak, skala dan jumlah blok ditulis pada stimulus, dan penjelasan/kunci menyediakan representasi tekstual numerik. Ini menjaga keterpecahan makna bagi pembaca yang tidak mengandalkan warna.
- Tidak ditemukan gambar eksternal wajib pada 15 materi yang harus ditebak ukurannya untuk menyelesaikan soal. Materi yang menyatakan aset ilustrasi belum dibuat juga menandai bahwa aset tersebut bukan syarat jawaban item.

### 26.4 Batas pengujian dan keputusan aksesibilitas

**Yang sudah PASS:** validasi sumber matematis/koordinat pada 3 SVG; pemeriksaan rasio kontras warna; pemeriksaan struktur label/skala pada diagram teks yang disebut di atas.

**Belum diuji dan tidak boleh diklaim PASS:**
1. Rendering nyata SVG di Chrome, Firefox, Safari, perangkat mobile, dan mode zoom.
2. Pemeriksaan DOM/semantik ketika SVG/Markdown dipasang ke LMS; nama aksesibel, urutan baca, keyboard, dan screen reader.
3. Pengujian visual regression pada ukuran viewport berbeda dan cetak/PDF.
4. Pemeriksaan kontras seluruh elemen setelah tema/stylesheet aplikasi diterapkan.

**Tindakan produksi yang disarankan sebelum publikasi web:** sertakan judul/description SVG atau teks alternatif yang setara; pertahankan outline dan label; uji zoom 200%; pastikan diagram batang monospace tidak dibungkus baris pada layar sempit atau sediakan tabel alternatif; jalankan pemeriksaan keyboard dan screen reader pada halaman LMS.

### 26.5 Status audit setelah pemeriksaan visual sumber

- Audit item-level matematika tertulis: **PASS 15/15 — NON-BLIND**.
- Rekonsiliasi prompt dan konsep lintas materi: **PASS**.
- Aset SVG tersedia: **PASS 3/3 pada source-level**.
- Diagram teks yang diperiksa: **PASS pada nilai/skala dan keterbacaan tekstual sumber**.
- Render/browser/accessibility runtime: **NOT TESTED**.

Dengan demikian, status end-to-end tetap **HOLD TERBATAS** hanya untuk validasi runtime dan integrasi visual di LMS, bukan karena ditemukan kesalahan matematika pada materi.
