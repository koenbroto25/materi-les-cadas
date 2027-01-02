# MASTER BLUEPRINT MATEMATIKA — LES CADAS

- **Status:** APPROVED — versi 2.0 disetujui secara eksplisit oleh Owner pada 2 Januari 2027; jejak approval dicatat pada §16.1. Approval berlaku khusus untuk versi 2.0; tidak diwariskan otomatis ke versi berikutnya dan tidak mengesahkan blueprint bab, dokumen audit, produksi artefak, runtime/integrasi, atau validasi empiris. Status review independen dan verifikasi audit tetap terpisah. Revisi ini tidak membuka otorisasi produksi artefak.
- **Versi:** 2.0
- **Tanggal:** 2 Januari 2027
- **Cakupan:** seluruh jenjang, fase, bab, dan paket Matematika Les Cadas.
- **Dokumen induk universal:** `master-blueprint.md`.
- **Dokumen audit universal:** `ai-audit-reference.md`.
- **Protokol TKA Matematika:** `acuan-tka-mat.md`.
- **Audit khusus Matematika:** `ai-audit-reference-mat.md`.
- **Berlaku untuk:** instructional designer, penulis materi Matematika, penulis naskah, pembuat visual/HTML/H5P, integrator LMS, guru/ahli Matematika, dan auditor.
- **Aturan konflik:** standar universal tetap mengatur approval, provenance, keselamatan, UX, aksesibilitas, evidence, LMS, dan batas klaim. Dokumen ini mengatur keputusan teknis-pedagogis Matematika. Ketentuan resmi kurikulum/asesmen dan kebenaran matematika tidak boleh diubah oleh dokumen internal.

---

## 1. Cara menggunakan standar

Untuk setiap bab Matematika, baca berurutan:

1. `master-blueprint.md` — aturan universal Les Cadas.
2. `acuan-tka-mat.md` — protokol TKA, sumber normatif, profil tahun, matriks, bentuk asesmen, dan parameter pelaksanaan yang terverifikasi.
3. Dokumen materi final bab dan sumber resmi CP/kurikulum yang relevan.
4. Dokumen ini — standar teknis-pedagogis Matematika yang wajib mengoperasionalkan acuan TKA sesuai cakupan bab.
5. `ai-audit-reference.md` dan `ai-audit-reference-mat.md` — standar audit.
6. Blueprint khusus bab yang sedang dirancang.

Urutan otoritas: ketentuan resmi kurikulum/asesmen dan sumber normatif tetap mengungguli dokumen internal; `master-blueprint-mat.md` menetapkan cara operasional desain; `acuan-tka-mat.md` menyediakan profil, provenance, dan konteks TKA. Bila ada perubahan sumber/profil yang berdampak pada standar operasional, revisi master blueprint melalui change control sebelum menerapkannya lintas bab.

Blueprint bab harus menjadi spesifikasi operasional tunggal untuk bab tersebut. Jangan membuat artefak turunan sebelum blueprint mendapat approval eksplisit sesuai gerbang pada master universal.

**Wajib:** semua bab Matematika memiliki S00 pretest diagnostik, materi dan latihan prasyarat yang lengkap, S01 pengalaman belajar inti dalam satu Full HTML utuh; video dan H5P Interactive Video dapat menjadi komponen di dalam sesi tersebut, penerapan Three-Step yang sesuai jenis soal, S02-A penguasaan presisi teknik dan jawaban melalui fase latihan bertahap, S02-B latihan kecepatan dan manajemen waktu dengan pemeliharaan presisi, latihan bertingkat, Gerbang PASS, Tiga Langkah Cepat, dan transfer. Seluruh materi/latihan prasyarat, S02-A, dan S02-B wajib tersedia di repository; LMS menentukan apakah/kapan ditampilkan. Bentuk serta kedalaman setiap komponen harus disesuaikan dengan kompetensi bab; jangan menambahkan soal/teknik di luar cakupan sumber.

## 2. Model kompetensi Matematika

Setiap blueprint bab wajib memetakan target ke Skill ID yang dapat diamati. Gunakan lapisan berikut; gabungkan bila satu kompetensi memang mengukur lebih dari satu lapisan, tetapi jangan menghilangkan bukti yang diperlukan.

| Lapisan | Kompetensi | Bukti minimum |
|---|---|---|
| M0 | Kesiapan/prasyarat | Respons diagnostik per prerequisite/Skill ID |
| M1 | Makna dan konsep | Penjelasan, klasifikasi, representasi atau alasan |
| M2 | Representasi | Translasi konkret/visual/verbal/simbolik yang relevan |
| M3 | Prosedur dan operasi | Langkah antara, hasil, dan validasi prosedur |
| M4 | Pemodelan masalah | Pertanyaan, data, hubungan, model/operasi yang sesuai |
| M5 | Penalaran dan justifikasi | Alasan, pemeriksaan, deteksi/koreksi kesalahan |
| M6 | Aplikasi dan transfer | Soal baru/representasi/konteks baru yang masih dalam batas materi |

Jangan menganggap semua bab memiliki komposisi yang sama. Bab geometri dapat lebih berat pada visual-spasial; bab data pada interpretasi; bab bilangan pada konsep nilai tempat dan operasi. Pemetaan harus mengikuti sumber bab.

### 2.1 Format Skill ID

Gunakan ID stabil, spesifik, dan tidak bergantung pada urutan tampilan. Contoh:

- `SD01-FRAC-MEANING`
- `SD01-EQUIV-VISUAL`
- `SD01-EQUIV-RULE`
- `SD01-SIMPLIFY`
- `SD01-TKA-MODEL`

Setiap Skill ID memiliki: definisi, prasyarat, indikator, bukti, miskonsepsi/error code, aktivitas pengajaran, kriteria evidence, dan relasi ke sesi. Jangan menggunakan satu Skill ID generik untuk konsep dan prosedur yang berbeda.

## 3. Arsitektur prasyarat Matematika — wajib

Prasyarat harus dibuktikan sebelum murid masuk ke prosedur inti yang bergantung padanya. Jangan menyamakan “pernah diajarkan” dengan “sudah dikuasai”.

### 3.1 Kartu prasyarat

Setiap prerequisite wajib memiliki:

| Field | Isi wajib |
|---|---|
| Prerequisite ID | ID unik |
| Skill ID | Kompetensi yang diukur |
| Deskripsi | Perilaku/kemampuan spesifik |
| Jenis | Kritis / penguat |
| Dependency | Skill target yang membutuhkan |
| Alasan | Mengapa prasyarat dibutuhkan |
| Indikator | Respons yang dapat diamati |
| Diagnostik | Minimal satu butir/observasi yang valid |
| Kunci/rubrik | Jawaban dan cara menilai |
| Error code | Kode kesalahan yang dapat ditindaklanjuti |
| Jalur remediasi | Sesi/penjelasan/latihan yang tepat |
| Retest | Butir paralel, bukan salinan |
| Gate | Kondisi lulus dan aturan evidence |

Bedakan:
- **Kritis:** jika belum dikuasai, murid belum dapat mengikuti bagian inti yang bergantung pada skill tersebut.
- **Penguat:** membantu kelancaran, tetapi tidak otomatis memblokir seluruh bab. Berikan dukungan saat dibutuhkan.

Jangan memasukkan prasyarat hanya karena berdekatan topiknya. Harus ada hubungan dependency yang dapat dijelaskan.

### 3.2 S00 pretest

S00 wajib untuk semua murid dan harus berdiri sebagai sesi diagnostik tersendiri.

Persyaratan:
1. Mengukur prasyarat yang benar-benar diperlukan untuk bab.
2. Setiap item terhubung ke Prerequisite ID dan Skill ID.
3. Menggunakan lebih dari satu bentuk bukti bila satu item rawan menebak atau tidak cukup mewakili skill.
4. Memisahkan hasil per skill; skor agregat tidak boleh menjadi satu-satunya dasar routing.
5. Menyediakan kunci, rubrik, error code, serta keputusan untuk respons benar, salah, kosong, tidak lengkap, dan tidak valid.
6. Tidak menguji materi inti yang belum diajarkan sebagai prasyarat.
7. Tidak menghukum murid atau memaksa pengulangan kompetensi yang telah terbukti dikuasai.
8. Retest memakai item paralel dengan tingkat tuntutan sebanding.

### 3.3 Empat status kesiapan dan routing

Gunakan empat status operasional berikut pada profil kesiapan. Status adalah ringkasan, bukan input tunggal untuk routing. LMS wajib membaca evidence dan gap per Prerequisite ID/Skill ID.

| Status | Kondisi operasional tunggal | Makna keputusan |
|---|---|---|
| **SIAP** | Semua prasyarat kritis relevan memiliki evidence yang cukup, konsisten, dan memenuhi kriteria per skill; tidak ada gap kritis terkonfirmasi | Boleh menuju Gerbang PASS readiness; prasyarat penguat dapat diberi dukungan non-blocking |
| **HAMPIR SIAP** | Tepat satu prasyarat kritis memiliki gap terkonfirmasi dan terlokalisasi | Berikan hanya penguatan yang menargetkan gap tersebut |
| **PERLU PEMATANGAN** | Dua atau lebih prasyarat kritis memiliki gap terkonfirmasi berdasarkan evidence memadai | Berikan penguatan bertahap sesuai daftar gap; evaluasi ulang setelah setiap sesi |
| **NEEDS_REVIEW** | Evidence tidak cukup, saling bertentangan, invalid/tidak dapat ditafsirkan, atau gap tidak dapat dipetakan secara andal | Tidak auto-pass dan tidak auto-fail; gunakan probe alternatif atau pemeriksaan guru |

**Matriks keputusan pedagogis/routing konten wajib (implementasi state dan unlock berada di LMS)**

| Kondisi evidence | Keputusan konten/routing |
|---|---|
| Tidak ada gap kritis terkonfirmasi | Status SIAP; lanjut ke Gerbang PASS readiness. |
| Tepat satu gap kritis konseptual/notasi terkonfirmasi | SP1; evaluasi ulang sebelum sesi lain dibuka. |
| Tepat satu gap kritis operasi terkonfirmasi | SP2; evaluasi ulang sebelum sesi lain dibuka. |
| Dua atau lebih gap kritis terkonfirmasi | Pilih SP yang relevan untuk gap pertama; evaluasi ulang. Buka SP berikutnya hanya jika gap-nya masih ada. |
| Hanya gap prasyarat penguat | Tidak memblokir readiness; berikan dukungan terintegrasi/non-blocking pada S01 atau S02 sesuai kebutuhan. |
| Evidence tidak cukup, invalid, atau konflik | NEEDS_REVIEW/probe alternatif; jangan auto-pass atau auto-fail. |

**Invariant routing**
1. Status readiness selalu diturunkan dari evidence per Prerequisite ID/Skill ID; skor agregat tidak dapat menghapus gap kritis.
2. HAMPIR SIAP berarti tepat satu gap kritis terkonfirmasi; PERLU PEMATANGAN berarti sedikitnya dua gap kritis terkonfirmasi. Evidence yang belum cukup/konflik masuk NEEDS_REVIEW, bukan HAMPIR SIAP.
3. Gap prasyarat penguat tidak memblokir readiness dan tidak otomatis membuka SP1/SP2.
4. Setelah setiap SP, evaluasi ulang seluruh gap kritis. Sesi SP berikutnya hanya dibuka jika gap yang menjadi alasannya masih terkonfirmasi.
5. NEEDS_REVIEW bukan status lulus atau kegagalan murid. Keputusan konten hanya dapat berubah setelah evidence baru/probe atau penelaahan guru; implementasi state dan unlock adalah tanggung jawab LMS.
6. Bila dua siklus dukungan konten pada skill yang sama tidak menghasilkan kemajuan evidence, hentikan pengulangan identik dan rekomendasikan probe berbeda atau dukungan guru. Definisi kemajuan ada pada §18.3.

Jangan menetapkan ambang angka universal untuk semua bab. Kriteria evidence dan jumlah bukti ditetapkan per skill. Status SIAP tidak membebaskan murid dari S01.

**Kontrak klasifikasi evidence untuk gap prasyarat (tanpa ambang universal):**
1. Evidence dinilai pada Prerequisite ID/Skill ID, bukan dari skor total saja. Setiap blueprint harus menyatakan bentuk bukti, kriteria respons, dan jumlah observasi yang memadai untuk konstruk tersebut.
2. `GAP_CONFIRMED` hanya boleh diberikan bila respons valid yang dapat ditafsirkan menunjukkan kesalahan/gap yang sama atau saling menguatkan pada bukti yang cukup untuk skill itu. Satu kesalahan yang mungkin disebabkan salah baca, tebakan, atau salah input tidak otomatis membuktikan miskonsepsi.
3. `EVIDENCE_INSUFFICIENT` berlaku bila jumlah/kualitas observasi belum cukup untuk memutuskan. `INVALID` berlaku bila respons tidak dapat dinilai menurut format/aturan item. `INCOMPLETE`/kosong dicatat sebagai respons tersendiri dan tidak otomatis dihitung sebagai bukti gap konseptual; penyebabnya perlu diperiksa bila memengaruhi keputusan.
4. Bukti valid yang saling bertentangan, atau hasil yang tidak dapat dipetakan ke skill secara andal, menghasilkan NEEDS_REVIEW/probe alternatif, bukan auto-pass atau auto-fail.
5. Probe alternatif harus mengubah representasi, konteks, atau cara elicitation yang relevan, tetapi tetap mengukur skill yang sama. Jangan mengulang item identik sebagai konfirmasi.
6. Blueprint boleh menetapkan kriteria/ambang lokal per skill dengan alasan konstruk dan risiko salah klasifikasi; tidak boleh menyalin satu persentase atau jumlah item sebagai aturan universal lintas bab.

**Terminal pedagogis untuk kegagalan berulang:** bila dua siklus dukungan pada skill yang sama tidak menunjukkan kemajuan evidence, hentikan loop konten identik. Berikan satu jalur alternatif yang bermakna (representasi/penjelasan/probe berbeda) dan tampilkan keputusan yang dapat dipahami murid: lanjut bila bukti memenuhi kriteria, atau jeda pada skill tersebut dan minta bantuan guru/pendamping bila bukti tetap belum cukup. Pada pembelajaran mandiri tanpa guru, jangan membuka materi lanjutan yang bergantung pada prasyarat kritis yang belum terbukti; sediakan ringkasan gap dan aktivitas bantuan yang dapat dibawa ke sesi pendampingan. Status, notifikasi, penugasan, dan eskalasi manusia adalah tanggung jawab LMS; konten menetapkan materi alternatif, prasyarat, dan evidence yang dibutuhkan. Ini bukan hukuman atau kegagalan permanen murid.


## 4. Urutan pengajaran Matematika

**Disambiguasi Gerbang PASS:** Gerbang PASS dalam standar Matematika adalah gerbang kesiapan prasyarat/readiness. Istilah PASS pada final test universal berarti lulus asesmen akhir. Keduanya bukan gerbang yang sama dan tidak boleh digabung dalam status, evidence, atau routing.

Pertahankan urutan pedagogis induk Les CADAS: **Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru**.

Makna tahap dan urutan operasionalnya:

1. **Pahami:** jelaskan tujuan, konteks, makna awal konsep, dan aktifkan pengetahuan sebelumnya. Tahap ini tidak boleh mengandaikan prasyarat sudah dikuasai.
2. **Matangkan Prasyarat:** lakukan diagnosis S00 dan berikan penguatan hanya pada prasyarat kritis yang gap-nya terbukti. Prasyarat penguat tidak otomatis memblokir jalur inti.
3. **Lulus Gerbang PASS (readiness):** buktikan kesiapan prasyarat kritis per Skill ID sebelum siswa memasuki penerapan Three-Step. Gerbang ini bukan tes penguasaan akhir Three-Step dan tidak boleh dipakai untuk menguji materi inti yang belum diajarkan.
4. **Terapkan Tiga Langkah Dasar:** setelah readiness terpenuhi, ajarkan dan terapkan SIAPKAN → KERJAKAN → SELESAIKAN melalui contoh kerja dan latihan terbimbing.
5. **Kuasai Strategi Cepat:** setelah latihan Three-Step, periksa penguasaan dasar menggunakan kriteria pada §7. Hanya siswa yang memenuhi bukti dasar yang diperkenalkan strategi cepat. Pemeriksaan ini adalah validasi penguasaan dasar, bukan Gerbang PASS readiness kedua.
6. **Transfer ke Soal Baru:** uji pemilihan dan penerapan strategi pada konteks, representasi, atau struktur masalah baru yang masih berada dalam cakupan kompetensi.

Konsep, representasi, pemodelan, dan prosedur diajarkan pada tahap yang relevan sebelum siswa diminta menerapkannya. Aktivitas boleh berulang secara spiral bila alasan, transisi, dan evidence dinyatakan. Jangan menukar urutan induk atau memakai istilah PASS untuk dua keputusan yang berbeda.

### 4.1 Pemetaan urutan pedagogis ke sesi — kontrak kanonis

Urutan enam tahap di §4 adalah urutan pedagogis, sedangkan S00/S01/S02 adalah identitas sesi/artefak. Pemetaan berikut berlaku sebagai interpretasi kanonis agar perbedaan nama tahap dan sesi tidak dibaca sebagai konflik:

| Tahap pedagogis | Implementasi dalam arsitektur sesi | Batas dan evidence |
|---|---|---|
| **Pahami** | Orientasi/pengaktifan pengetahuan awal pada pembuka perjalanan bab, sebelum diagnostik S00. | Menjelaskan tujuan, konteks, dan apa yang akan dipelajari; tidak mengajarkan prosedur inti atau mengasumsikan prasyarat telah dikuasai. |
| **Matangkan Prasyarat** | S00 mendiagnosis seluruh murid; SP1/SP2 atau dukungan relevan mematangkan hanya gap kritis yang terbukti. | Hasil dipetakan per Prerequisite ID/Skill ID. Murid tanpa gap kritis tetap melewati sesi remediasi, bukan melewati S00. |
| **Lulus Gerbang PASS (readiness)** | Gerbang keputusan setelah S00 dan penguatan prasyarat yang diperlukan, sebelum penerapan Three-Step pada S01. | PASS ini memeriksa readiness prasyarat; bukan validasi penguasaan Three-Step dan bukan final test. |
| **Terapkan Tiga Langkah Dasar** | S01 Full HTML inti: pengajaran konsep, Question Detective bila relevan, contoh kerja, latihan terbimbing, dan praktik Three-Step. | Semua murid wajib menyelesaikan S01; readiness SIAP tidak membebaskan murid dari sesi inti. |
| **Kuasai Strategi Cepat** | S02-A memvalidasi presisi dasar; setelah lulus, S02-B melatih efisiensi dan manajemen waktu. | S02-B wajib tersedia pada setiap bab Matematika, tetapi hanya terbuka setelah S02-A lulus. |
| **Transfer ke Soal Baru** | Transfer bertahap di S01/S02 sesuai tujuan, termasuk variasi/transfer S02-A dan penerapan pada latihan campuran/final test. | Transfer harus mengubah konteks, representasi, atau struktur secara bermakna; jangan menghitung ulang evidence yang sama sebagai dua bukti. |

Dengan demikian, **Pahami bukan sesi remediasi dan bukan materi inti tambahan sebelum pretest**; ia adalah orientasi/pengaktifan singkat. S00 tetap wajib bagi semua murid. **S00 bukan Gerbang PASS**: S00 mengumpulkan diagnosis, sedangkan Gerbang PASS mengambil keputusan readiness berdasarkan evidence yang cukup. Sesi SP hanya diberikan bila gap kritis terbukti. Pemetaan ini tidak mengubah urutan enam tahap atau identitas sesi yang ditetapkan pada bagian lain.

## 5. TKA Question Detective — teknik pemodelan soal

Gunakan untuk soal cerita atau soal yang membutuhkan pemahaman stimulus dan pemodelan. Jangan menjadikannya ritual isian untuk soal simbolik langsung yang tidak memerlukannya.

Lima operasi berpikir:

1. **Find the Question / DITANYAKAN:** apa yang benar-benar diminta?
2. **Find the Data / DIKETAHUI:** informasi apa yang tersedia?
3. **Find the Relationship:** hubungan matematika apa yang mengaitkan data dengan pertanyaan? Bedakan data relevan, pengalih, dan data yang tidak cukup.
4. **Choose the Strategy:** model/representasi/operasi apa yang sesuai dan mengapa?
5. **Check the Answer:** apakah hasil menjawab pertanyaan dan masuk akal?

**Pemetaan ke Lapisan D master universal:** Find the Question menghasilkan bukti DITANYAKAN; Find the Data menghasilkan bukti DIKETAHUI; Find the Relationship mengolah DATA RELEVAN dan HUBUNGAN; Choose the Strategy memilih MODEL/representasi/operasi yang sesuai. Check the Answer adalah pemeriksaan terhadap model, proses, dan hasil, bukan field Lapisan D keenam. Dengan demikian lima operasi Question Detective mengoperasionalkan lima field Lapisan D tanpa membuat dua daftar yang saling bersaing. Dalam §6.1, bukti DITANYAKAN/DIKETAHUI/DATA RELEVAN/HUBUNGAN-MODEL harus dipetakan ke satu lokasi rubrik utama; jangan menghitung ulang bukti yang sama pada SIAPKAN.

Aturan:
- Jangan mengajarkan pencocokan kata kunci mekanis (misalnya satu kata selalu berarti operasi tertentu).
- Murid harus menjelaskan hubungan, bukan sekadar menandai kata.
- Jika informasi tidak cukup atau ada data pengalih, desain harus menguji keputusan itu secara sahih.
- Model dapat berupa gambar, tabel, diagram, persamaan, ekspresi, garis bilangan, atau operasi.
- Question Detective adalah tahap pemahaman/pemodelan; bukan pengganti Three-Step.

## 6. Three-Step Solutive Learning — wajib untuk Matematika

**Landasan universal:** kewajiban Three-Step untuk domain Matematika mengoperasionalkan pola domain pada `master-blueprint.md` §26.8. Penerapannya wajib pada kompetensi/jenis soal yang sesuai, mengikuti cakupan dan metode yang didukung materi final. Ketentuan ini bukan kewajiban universal lintas mata pelajaran.

Gunakan istilah baku: **SIAPKAN → KERJAKAN → SELESAIKAN**. Ketiga langkah harus terlihat dalam contoh kerja, latihan terbimbing, dan asesmen yang memang menilai proses penyelesaian. Jangan hanya menampilkan tiga label tanpa tindakan murid.

### 6.1 Sebelum Three-Step: pahami soal

Untuk soal konteks, Question Detective terlebih dahulu menghasilkan bukti pemahaman/pemodelan:
- **DITANYAKAN** — target yang harus dijawab;
- **DIKETAHUI** — data/informasi yang diberikan;
- **DATA RELEVAN** — data yang diperlukan, pengalih, atau informasi yang belum cukup;
- **HUBUNGAN/MODEL** — relasi matematika yang mewakili situasi.

Untuk soal simbolik langsung, cukup identifikasi target dan data dari ekspresi; jangan memaksakan format soal cerita. Bukti Question Detective menjadi input untuk SIAPKAN, bukan skor kedua atas respons yang sama. Blueprint harus menetapkan satu lokasi rubrik utama untuk setiap evidence dimension agar DITANYAKAN/DIKETAHUI, pemilihan model/operasi, dan pemeriksaan tidak dihitung dua kali.

### 6.2 Tiga langkah dasar

| Langkah | Tindakan murid | Prompt pemandu | Bukti yang dicatat |
|---|---|---|---|
| **SIAPKAN** | Menggunakan hasil pemahaman/pemodelan untuk menyiapkan strategi, operasi, representasi, dan satuan yang diperlukan | “Berdasarkan model yang sudah dipilih, apa yang perlu disiapkan sebelum menghitung?” | Persiapan operasi/representasi/satuan; jangan menilai ulang DITANYAKAN/DIKETAHUI yang sudah dinilai pada Question Detective |
| **KERJAKAN** | Menjalankan operasi/prosedur secara benar; menulis langkah antara yang relevan | “Tunjukkan prosesnya. Apa yang kamu lakukan terlebih dahulu dan mengapa?” | Langkah hitung, transformasi, intermediate values |
| **SELESAIKAN** | Menyederhanakan/mengonversi bila perlu; memeriksa kewajaran atau operasi balik; menulis satuan dan jawaban akhir yang tepat | “Apakah hasilnya masuk akal? Bagaimana memeriksanya? Apakah sudah menjawab pertanyaan?” | Pemeriksaan, interpretasi, satuan, final answer |

Aturan domain:
- Tidak semua soal membutuhkan satuan atau konversi; tandai N/A bila tidak relevan.
- Tidak semua soal membutuhkan model cerita; gunakan representasi yang tepat.
- Pemeriksaan dapat berupa operasi balik, estimasi, substitusi, pembandingan visual, atau cara lain yang sahih.
- Jangan memberi nilai penuh hanya karena final answer benar bila asesmen memang menilai proses.
- Jangan menghukum murid karena tidak menulis langkah yang tidak relevan; rubrik harus sesuai konstruk yang diukur.

### 6.3 Naskah pengajaran dan respons korektif

Untuk setiap contoh kerja/latihan terbimbing, blueprint harus menuliskan:
- pertanyaan pemandu guru/HTML;
- respons yang diharapkan;
- minimal satu respons salah yang mungkin muncul;
- feedback korektif yang spesifik;
- representasi/hint alternatif;
- titik pengurangan bantuan.

Feedback tidak boleh hanya berkata “salah, coba lagi”. Jelaskan kesalahan dan arahkan ke keputusan berikutnya.

## 7. Validasi penguasaan dasar sebelum strategi cepat

Gerbang PASS pada §4 adalah gerbang readiness prasyarat sebelum penerapan Three-Step. Setelah siswa diajarkan dan berlatih Three-Step, blueprint wajib menetapkan validasi penguasaan dasar sebelum strategi cepat diperkenalkan. Jangan menyebut validasi kedua ini sebagai Gerbang PASS agar dua keputusan tidak tertukar.

Setiap blueprint wajib menetapkan:
- kompetensi/Skill ID yang diuji setelah pengajaran dan latihan Three-Step;
- bukti minimum per skill dan alasan jika hanya satu bukti dianggap cukup;
- item baru yang tidak menyalin contoh atau checkpoint;
- kriteria per skill, jawaban ekuivalen, rubrik proses, dan final answer;
- kondisi memenuhi/belum memenuhi/evidence tidak cukup;
- dukungan atau remediasi yang relevan setelah keputusan.

Aturan:
- Tidak ada persentase kelulusan universal.
- Skor agregat tidak boleh mengompensasi kegagalan pada skill kritis.
- Untuk skill kritis, gunakan sekurang-kurangnya dua observasi evidence yang independen (misalnya dua item/keputusan berbeda); pengecualian harus dijustifikasi berdasarkan konstruk dan risiko salah klasifikasi.
- Jawaban benar tanpa alasan/proses tidak memenuhi kriteria bila alasan/proses merupakan target, tetapi bukti proses wajib untuk belajar mandiri harus menggunakan format yang dinilai otomatis secara deterministik.
- Validasi penguasaan dasar ini bukan Gerbang PASS readiness pada §4.

## 8. Tiga Langkah Cepat — strategi efisien setelah dasar

Tiga Langkah Cepat adalah lapisan strategi efisien, bukan pengganti Three-Step dasar. Ajarkan setelah siswa memenuhi validasi penguasaan dasar pada §7 untuk kompetensi yang relevan; Gerbang PASS readiness pada §4 saja belum cukup untuk membuka strategi cepat.

Setiap strategi cepat wajib memuat:
1. **Kapan digunakan** — kondisi/struktur soal yang cocok.
2. **Langkah ringkas** — prosedur efisien yang dapat dijalankan.
3. **Mengapa sahih** — alasan matematis, bukan trik hafalan.
4. **Batas penggunaan** — kondisi ketika strategi tidak berlaku/tidak efisien.
5. **Kontra-contoh** — soal yang tampak mirip tetapi tidak cocok.
6. **Pemeriksaan** — cara memastikan hasil tetap benar.
7. **Transfer** — soal baru untuk menguji pemilihan strategi, bukan hanya meniru.

Jangan menyebut strategi “cepat” bila hanya menghilangkan langkah penting atau menurunkan ketepatan. Murid harus dapat memilih metode dasar saat strategi cepat tidak cocok.

Efisiensi strategi harus dibuktikan melalui dua dimensi yang dicatat terpisah: ketepatan/kualitas penyelesaian dan waktu pengerjaan. Strategi cepat tidak dianggap dikuasai hanya karena siswa menyelesaikannya lebih cepat; hasil dan proses tetap harus benar. Latihan strategi cepat dapat mulai menggunakan benchmark waktu yang sesuai setelah penguasaan dasar tervalidasi, tetapi jangan memaksakan timer pada pengajaran konsep atau remediasi.

## 9. Desain contoh dan latihan

Blueprint bab harus menyediakan contoh kerja dan latihan bertingkat.

### 9.1 Setiap worked example
- tujuan/Skill ID;
- stimulus dan data;
- DITANYAKAN/DIKETAHUI bila relevan;
- representasi/model;
- SIAPKAN, KERJAKAN, SELESAIKAN;
- alasan tiap keputusan penting;
- cek hasil;
- kemungkinan miskonsepsi;
- pertanyaan pemandu dan respons yang diharapkan;
- respons korektif;
- variasi tanpa bantuan.

### 9.2 Jenjang latihan
Gunakan jenjang yang relevan, bukan sekadar menambah angka:
- **Fondasi:** konsep/representasi/prasyarat langsung.
- **Prosedur:** akurasi langkah dasar.
- **Aplikasi:** pemilihan operasi/model pada konteks.
- **Penalaran:** alasan, perbandingan strategi, atau analisis kesalahan.
- **Transfer:** variasi konteks/representasi yang belum dilatih secara identik.

Setiap butir wajib punya Item ID, Skill ID, kunci, solusi, rubrik/scoring rule, error code atau alasan N/A, dan status inti/pengayaan. Prompt, stimulus, opsi, key, scoring, feedback, dan traceability harus saling konsisten.

### 9.3 Format respons dan penilaian otomatis

Untuk pembelajaran mandiri tanpa guru, respons wajib yang menjadi dasar gate/mastery harus dapat dinilai otomatis secara deterministik. Gunakan format yang sesuai konstruk, misalnya PG, PGK MCMA, atau PGK kategori. Respons uraian bebas hanya digunakan sebagai aktivitas yang dinilai guru saat pengajaran langsung; jangan jadikan uraian bebas sebagai satu-satunya bukti wajib untuk membuka gate mandiri.

Untuk PG satu jawaban benar, setiap distraktor wajib salah secara deterministik, tidak ambigu atau tumpang tindih dengan kunci/opsi lain, dan masuk akal sebagai pilihan siswa. Jika digunakan untuk diagnosis, petakan ke miskonsepsi atau pola kesalahan yang dapat dijelaskan; jangan gunakan opsi jebakan berbasis tafsir bahasa.

Untuk setiap item MCMA:
- prompt secara eksplisit menyatakan bahwa satu atau lebih opsi dapat benar;
- setiap opsi diperiksa terhadap stimulus dan konstruk, tanpa opsi tumpang tindih atau ambigu;
- kunci dinyatakan sebagai exact set opsi benar dan dihubungkan ke versi serta urutan opsi;
- scoring rule menyatakan exact-set atau skema parsial secara eksplisit; jangan mengasumsikan partial credit;
- jika exact-set, satu opsi salah yang ikut dipilih atau satu opsi benar yang tidak dipilih membuat respons tidak tepat;
- perubahan stimulus, prompt, opsi, atau urutan opsi memicu pemeriksaan ulang key, scoring, feedback, dan traceability.

Untuk PGK kategori, setiap item wajib menetapkan label kategori, kunci per pernyataan, serta aturan scoring eksplisit: all-or-nothing atau penilaian per pernyataan. Jika skor parsial digunakan, nyatakan rumus, bobot, dan konsekuensi kesalahan; jangan mengklaimnya sebagai skema resmi TKA tanpa sumber normatif yang memverifikasi.

Untuk jawaban numerik/teks pendek, blueprint wajib menetapkan format input, bentuk kanonis, normalisasi yang diterima/ditolak, ekuivalensi matematika, toleransi/satuan bila relevan, serta perilaku untuk blank, malformed, ambigu, dan out-of-domain. Gunakan katalog bentuk kanonis sesuai domain jawaban (misalnya pecahan, desimal, persen, akar, notasi ilmiah, bentuk faktor/ekspansi, suku aljabar, satuan, dan pembulatan) lalu tetapkan aturan per item. Jangan menerapkan normalisasi atau toleransi global tanpa justifikasi. Bentuk ekuivalen yang tidak memenuhi permintaan eksplisit—misalnya pecahan belum paling sederhana—tidak diterima bila prompt meminta bentuk paling sederhana.

## 10. Sesi dan flowchart

### 10.1 Kontrak sesi kanonis

Peta sesi setiap bab wajib ditulis sebagai kontrak implementasi, bukan hanya daftar judul. Setiap baris sesi sekurang-kurangnya menyebut: Session ID, tujuan, status wajib/kondisional, bentuk artefak dan jumlah file, cakupan internal, input/launch context, output/evidence, pemilik keputusan, kondisi selesai, dan transisi/routing berikutnya.

| Session ID | Fungsi dan batas artefak | Bentuk artefak | Status |
|---|---|---|---|
| S00 | Pretest prasyarat saja; tidak memuat orientasi atau pengajaran materi inti | Tepat 1 HTML mandiri | Wajib semua murid |
| SP1 | Penguatan prasyarat konseptual/notasi yang dipilih dari gap S00 | 1 HTML mandiri untuk sesi SP1 | Kondisional |
| SP2 | Penguatan prasyarat prosedural/operasi dasar yang dipilih dari gap S00 | 1 HTML mandiri untuk sesi SP2 | Kondisional |
| S01 | Pengalaman belajar inti setelah kesiapan dan materi prasyarat dalam satu Full HTML utuh; video dan H5P Interactive Video hanya menjadi komponen internal sesi | Tepat 1 Full HTML utuh yang memuat penjelasan, contoh, latihan terbimbing, dan feedback | Wajib tersedia di repository dan wajib diselesaikan semua murid; pemunculan/routing ditentukan LMS |
| S02-A | Jalur penguasaan Three-Step dan pencapaian presisi teknik serta jawaban melalui fase diagnosis, latihan terbimbing, latihan mandiri, variasi/transfer, dan validasi presisi; tidak mengejar kecepatan. S02-A menjadi sumber rujukan/remediasi bila presisi menurun di S02-B | Paket fase latihan terpisah/terstruktur per Skill ID, HTML native dan/atau H5P; jumlah dan pembagian file ditetapkan blueprint bab | Wajib; tersedia setelah S01 |
| S02-B | Jalur khusus peningkatan kecepatan dan manajemen waktu setelah presisi teknik serta jawaban lulus gerbang S02-A. Latihan bertahap dari kelancaran tanpa tekanan → benchmark → latihan berbatas waktu → simulasi paket; akurasi, teknik/proses, jawaban, dan waktu tetap dipantau terpisah | Paket latihan mandiri terpisah per Skill ID/kelompok skill, HTML native dan/atau H5P, dengan item baru dan metrik terpisah | Wajib; unlock setelah S02-A lulus; jika presisi teknik atau jawaban tidak lagi memenuhi kriteria, LMS mengembalikan siswa ke fase S02-A yang relevan |
| S-FINAL | Asesmen akhir bab termasuk segmen transfer yang ditetapkan | Sesi asesmen tersendiri | Wajib semua murid |
| S-REMED | Dukungan terarah untuk skill/error code yang belum terpenuhi | Artefak/aktivitas sesuai gap | Kondisional |
| S-RETEST | Asesmen paralel atas skill yang diremediasi | Sesi asesmen tersendiri atau bagian terkontrol S-REMED | Kondisional |

**Pemisahan yang tidak boleh dilanggar**
1. S00 bukan welcome, bukan pengantar materi, dan bukan bagian awal S01. S00 harus menjadi HTML diagnostik mandiri.
2. S00 mengirim respons/evidence; LMS menghitung profil kesiapan dan memilih routing. HTML S00 tidak memutuskan jalur bab.
3. SP1 dan SP2 masing-masing merupakan materi prasyarat mandiri yang wajib lengkap dan tersedia di repository, termasuk penjelasan, worked examples, latihan, feedback, dan retest. LMS yang menentukan apakah/kapan gap terkait ditampilkan; keduanya tidak boleh digabung otomatis menjadi satu prasyarat universal.
4. S01 adalah satu pengalaman belajar inti yang wajib untuk semua murid dalam tepat satu Full HTML utuh. Video dan H5P Interactive Video boleh digunakan sebagai komponen internal, tetapi tidak menggantikan atau menjadi alternatif terhadap Full HTML inti. Welcome/orientasi merupakan scene/segmen internal, bukan artefak/session terpisah.
5. Scene/segmen internal S01 tidak diberi Session ID baru dan tidak menjadi file terpisah kecuali perubahan blueprint disetujui secara eksplisit. S02-A dan S02-B adalah dua sesi/paket konten mandiri yang berbeda dan wajib tersedia lengkap di repository; S02-B tidak boleh dilebur ke S02-A atau hanya menjadi timer di akhir S02-A.
6. Setelah sesi prasyarat, LMS mengevaluasi evidence baru. S01 dibuka setelah prasyarat kritis terpenuhi atau setelah NEEDS_REVIEW ditangani sesuai kebijakan bab; tidak ada retry identik tanpa batas.
7. Semua sesi mandiri harus memiliki flowchart sendiri dan kontrak input/output yang eksplisit.

**Routing minimum yang harus dinyatakan per bab**
- Semua prasyarat kritis siap → S00 → S01; SP1 dan SP2 dilewati.
- Gap makna/notasi → S00 → SP1 → evaluasi evidence LMS → S01 bila terpenuhi.
- Gap operasi dasar → S00 → SP2 → evaluasi evidence LMS → S01 bila terpenuhi.
- Gap konseptual dan operasi → S00 → SP1 → evaluasi evidence → SP2 hanya jika gap operasi masih terkonfirmasi → evaluasi akhir → S01 bila prasyarat kritis terpenuhi.
- Evidence tidak cukup/bertentangan → NEEDS_REVIEW/probe atau pemeriksaan guru; bukan auto-pass/auto-fail.
- Semua jalur tetap menuju S01; lulus S00 tidak pernah membebaskan murid dari S01.

Setiap blueprint bab boleh menambah SP atau sesi latihan jika ada dependency yang tervalidasi, tetapi wajib mempertahankan pemisahan S00 dan S01 serta menyatakan urutan, syarat pemicu, kondisi exit, dan transisi LMS secara eksplisit.

### 10.2 Flowchart wajib

Setiap blueprint bab Matematika harus memuat master journey, S00, flowchart terpisah untuk setiap sesi prasyarat, satu flowchart S01 kanonis, flowchart artefak HTML/H5P mandiri, S-FINAL, remediasi, dan retest.

**Kontrol determinisme flowchart — batas repository materi/LMS**
- Flowchart pada repository materi adalah **flowchart pedagogis/konten**. Flowchart harus menunjukkan urutan belajar, tujuan aktivitas, decision point yang memang memengaruhi pengajaran, evidence konten yang dihasilkan, kriteria selesai dari sisi pembelajaran, dan transisi pedagogis berikutnya.
- Setiap decision node konten memiliki cabang yang relevan dengan konstruk, misalnya benar, parsial, salah, atau bukti belum cukup. Respons kosong/tidak dapat ditafsirkan tidak boleh dipaksa menjadi bukti benar atau salah; nyatakan bahwa tidak ada kesimpulan mastery dari respons tersebut.
- Setiap loop pedagogis menyebut batas siklus dukungan dan memastikan stimulus/item baru, bukan pengulangan identik. Batas siklus konten tidak boleh diubah menjadi spesifikasi retry platform.
- Terminal flowchart konten menyebut hasil pembelajaran/evidence yang tersedia dan langkah belajar berikutnya. Jangan mensyaratkan atau merancang terminal state runtime seperti interrupted/resumable/failed_technical di repository materi.
- Flowchart repository materi **tidak** mendefinisikan event/API, penyimpanan, idempotency, retry teknis, timeout, antrean reviewer/SLA, override permission, assignment engine, atau state machine LMS. Kebutuhan integrasi boleh disebut sebagai output/evidence yang harus disediakan; desain dan implementasi operasionalnya berada di repository LMS.
- Jika kebutuhan teknis LMS perlu divisualisasikan, buat rujukan/rekomendasi terpisah untuk repository LMS, bukan diagram operasional di blueprint materi.
- Diagram ringkasan harus diberi label NON-CANONICAL/OVERVIEW bila ada diagram detail lain; dua diagram aktif tidak boleh memberi instruksi pedagogis yang bertentangan.
- ID pada diagram konten harus cocok dengan Session ID, Skill ID, Activity ID, Error Code, dan Item ID yang didefinisikan dalam blueprint.

## 11. Rubrik, evidence, dan mastery

Setiap spesifikasi evidence konten harus mengidentifikasi sekurang-kurangnya:
- chapter/material ID dan version;
- session ID dan activity/item ID;
- Skill ID dan/atau Prerequisite ID;
- item/artifact/rubric version;
- response atau referensi respons yang diperlukan;
- correctness/score bila relevan;
- process/step evidence bila dinilai;
- error code/hint bila ada;
- status evidence: sufficient, insufficient, invalid, atau not applicable sesuai rubrik.

Attempt ID, timestamp, penyimpanan, event transport, API, idempotency, dan implementasi event merupakan tanggung jawab LMS. Blueprint hanya menyatakan kebutuhan evidence konten dan makna pedagogisnya; jangan menetapkan mekanisme teknis penyimpanan atau pengiriman.

Pisahkan:
- **activity completion** — aktivitas selesai;
- **skill evidence** — bukti kemampuan tertentu;
- **skill mastery** — status penguasaan menurut rule;
- **chapter completion** — seluruh kewajiban bab terpenuhi.

LMS menjadi sumber kebenaran mastery dan routing lintas sesi. HTML/H5P mengirim evidence; tidak menetapkan mastery final. Jangan mengklaim mastery dari video view, jumlah klik, atau skor total saja.

## 12. Standar visual dan representasi matematika

- Diagram/garis bilangan/tabel harus memiliki skala, label, ukuran, dan relasi yang benar.
- Pecahan: keseluruhan dan bagian sama besar harus benar; pembilang/penyebut harus sesuai visual.
- Geometri: bentuk, sudut, ukuran, orientasi, dan relasi tidak boleh menyesatkan.
- Pengukuran: besaran, satuan, konversi, dan simbol harus benar.
- Data: angka, frekuensi, skala, sumbu, dan legenda harus cocok dengan sumber.
- Visual dekoratif tidak boleh menyamar sebagai bukti matematis.
- Gunakan SVG/HTML terukur untuk diagram yang memerlukan presisi. Jangan mengandalkan gambar generatif untuk geometri/kuantitas presisi.
- Informasi tidak boleh bergantung pada warna saja.

## 13. Kontrak TKA Matematika — wajib diterapkan pada setiap blueprint bab

**Master Blueprint Matematika ini adalah ACUAN UTAMA dan kontrak teknis yang wajib diikuti saat membuat blueprint setiap bab Matematika.** Blueprint bab tidak boleh hanya merujuk ke dokumen acuan lalu menentukan sendiri pendekatan TKA. Semua persyaratan operasional pada bagian ini wajib diterjemahkan menjadi rancangan konkret di blueprint bab.

acuan-tka-mat.md adalah dokumen pendukung yang dibaca untuk memperoleh konteks, sumber normatif, profil tahun, matriks, bentuk asesmen, dan parameter TKA. Dokumen tersebut tidak menggantikan master blueprint ini. Jika ditemukan informasi TKA baru yang belum terakomodasi, catat gap dan usulkan pembaruan master blueprint sebelum menerapkannya sebagai standar lintas bab.

### 13.1 Analisis cakupan dan kemunculan materi TKA

Sebelum merancang latihan, blueprint bab wajib memiliki TKA Topic & Evidence Analysis:

| Field | Isi wajib |
|---|---|
| Jenjang/profil | SD/MI atau SMP/MTs, tahun profil, sumber normatif |
| Materi bab | Materi/submateri dan batas cakupan |
| Elemen/sub-elemen | Pemetaan ke matriks resmi |
| Relevansi TKA | In-scope / supporting / out-of-scope / not applicable |
| Pola kemunculan | Materi/submateri yang ditemukan pada contoh, soal resmi, atau paket TKA yang sahih |
| Bukti kemunculan | ID/nama sumber, tahun, halaman/nomor item/URL, tanggal akses |
| Bentuk stimulus | Teks, gambar, diagram, tabel, grafik, garis bilangan, bangun geometri, peta/ilustrasi, atau gabungan |
| Tuntutan kognitif | Knowing / Applying / Reasoning sesuai sumber resmi |
| Catatan desain | Apa yang wajib direpresentasikan dalam latihan dan ujian bab |

Jangan menulis klaim “sering muncul” berdasarkan ingatan atau intuisi. Gunakan korpus soal resmi/contoh resmi yang dapat diperiksa. Jika hanya satu sumber tersedia, tulis “teramati pada sumber X”, bukan “sering muncul”. Catat jumlah sampel dan tahun; jangan menyimpulkan frekuensi populasi dari sampel kecil. Soal latihan buatan Les Cadas tidak boleh disamarkan sebagai soal resmi.

### 13.2 Jenis latihan TKA-like yang wajib dipertimbangkan

Setiap blueprint bab harus memilih dan memetakan bentuk respons yang relevan:
- pilihan ganda satu jawaban benar;
- pilihan ganda kompleks/multi-select;
- pilihan ganda kompleks kategori (mis. benar/salah atau sesuai/tidak sesuai untuk beberapa pernyataan);
- respons terbuka/isian/penjelasan sebagai latihan pedagogis tambahan bila lebih tepat untuk mengukur proses.

Tiga format pertama adalah bentuk item TKA yang disebut dalam protokol acuan; format respons terbuka dapat digunakan untuk pembelajaran dan evidence proses, tetapi jangan mengklaimnya sebagai format TKA jika tidak didukung profil resmi.

Setiap format yang relevan harus muncul pada peta latihan dan/atau asesmen bab dengan alasan. Tidak semua format wajib dipaksakan ke setiap bab. Jika satu format tidak relevan, tulis N/A beserta alasan. Jangan membuat semua latihan hanya berupa soal cerita atau hanya PG.

### 13.3 Keragaman stimulus dan aset visual — wajib

Blueprint wajib mengaudit ragam stimulus yang dibutuhkan oleh materi dan profil TKA, bukan hanya ragam teks soal. Pilih dari:
- soal berbasis narasi/konteks;
- gambar atau ilustrasi sebagai data/stimulus;
- diagram/model matematika;
- bangun, sudut, jaring-jaring, koordinat, atau representasi geometri;
- tabel dan data;
- grafik/diagram data;
- garis bilangan;
- ekspresi, notasi, atau bentuk simbolik;
- kombinasi teks dan visual.

Untuk setiap jenis stimulus yang relevan, blueprint wajib menyertakan sekurang-kurangnya satu contoh rancangan item/representasi dan aset yang diperlukan. Jika jenis stimulus tidak relevan, nyatakan alasan. Visual tidak boleh hanya dekorasi; jelaskan data/relasi yang harus dibaca siswa. Aset gambar harus akurat, berlabel, dapat dibaca, memiliki alt text/aksesibilitas, dan ditautkan ke item serta Skill ID. Jangan membuat visual geometri/kuantitas presisi dengan gambar generatif tanpa verifikasi matematis.

### 13.4 Kompetensi performa berbatas waktu dan target waktu latihan

Kemampuan menyelesaikan soal secara efisien dalam batas waktu merupakan kompetensi yang sengaja dilatih melalui **kerangka penyusunan latihan soal Matematika berbasis waktu**. TKA menjadi model acuan utama Les Cadas untuk merancang latihan ini dan ujian sekolah Matematika. Karena S02-B wajib tersedia pada semua bab Matematika, setiap blueprint bab wajib menyusun latihan waktu yang sesuai dengan skill dan tingkat kesulitan bab; bentuk serta intensitas timer mengikuti tahap kesiapan siswa, bukan dipasang seragam pada semua aktivitas.

Kerangka ini bukan hanya untuk simulasi ujian penuh. Ia mengatur pemilihan item, benchmark waktu, urutan latihan, pencatatan presisi dan waktu, serta latihan pengelolaan waktu paket. Setiap blueprint bab wajib memetakan bukti kemampuan berikut:

1. **Kelancaran akurat:** menjalankan prosedur yang telah dikuasai dengan benar dan konsisten.
2. **Efisiensi strategi:** memilih strategi dasar atau strategi cepat yang sahih sesuai struktur soal tanpa mengorbankan ketepatan.
3. **Pengambilan keputusan waktu:** mengenali tuntutan item, menghindari kebuntuan yang tidak produktif, memutuskan kapan melanjutkan/menandai/melewati item bila format paket mengizinkan, dan kembali untuk meninjau.
4. **Alokasi waktu paket:** membagi waktu secara adaptif menurut jumlah dan karakteristik item; tidak mengasumsikan semua item harus mendapat waktu sama.
5. **Pemeriksaan dalam batas waktu:** menyisakan kesempatan untuk memeriksa jawaban dan memastikan respons telah menjawab pertanyaan.

Pemetaan tersebut tidak berarti semua bab harus mengajarkan strategi melewati soal. Gunakan hanya pada latihan campuran atau paket yang memiliki beberapa item dan memungkinkan keputusan alokasi waktu. Pada satu soal tunggal, fokuskan pada kelancaran dan efisiensi strategi.

Gunakan target editorial per item berikut sebagai parameter awal internal, bukan standar mutlak:

| Difficulty internal | Target awal |
|---|---:|
| Easy | 60 detik |
| Medium | 90 detik |
| Hard | 120 detik |
| Not calibrated | Tidak ditetapkan |

Aturan penggunaan:
1. Difficulty, cognitive level, target waktu, dan waktu aktual siswa adalah field terpisah. Untuk item yang belum memiliki dasar target memadai, gunakan status `not_calibrated` dan jangan menetapkan target numerik. Dalam item contract, `item_difficulty: not_calibrated` adalah nilai enum lowercase; `calibration_status` adalah field terpisah dengan enum pada `acuan-tka-mat.md` §8. Jangan memakai `NOT_CALIBRATED` sebagai nilai enum alternatif atau menyamakan status review (`reviewed_not_piloted`) dengan pilot empiris (`piloted`).
2. Target berlaku untuk latihan kelancaran/performance practice dan perencanaan paket, bukan untuk memutus siswa saat belajar konsep. Target item ditentukan berdasarkan operasi, jumlah keputusan/langkah, representasi, beban baca, dan profil siswa.
3. Pada concept learning, worked example, latihan terbimbing awal, dan remediasi, siswa diberi waktu memadai/tanpa timer paksa. Jangan menggunakan tekanan waktu untuk menggantikan pengajaran atau menutup gap prasyarat.
4. Urutan pengembangan: akurasi dan penguasaan dasar → kelancaran tanpa tekanan waktu berlebihan → latihan dengan benchmark waktu → latihan campuran/timed practice → simulasi paket sesuai profil yang terverifikasi. Blueprint bab harus menyatakan kapan dan dengan bukti apa siswa siap naik ke tahap berikutnya.
5. Pada timed practice, target ditampilkan sebagai benchmark/indikator, bukan auto-fail. Catat akurasi dan waktu secara terpisah; waktu lebih cepat dengan akurasi/proses yang memburuk bukan kemajuan.
6. Pada latihan campuran/paket, blueprint harus merancang praktik pengalokasian waktu, keputusan lanjut/menandai/melewati item bila relevan, dan pemeriksaan ulang. Jangan menganggap rata-rata waktu per item sebagai hard limit tiap item.
7. Definisi pengukuran active/elapsed, event, penyimpanan, dan analitik siswa merupakan detail instrumentasi LMS; blueprint konten hanya menjelaskan tujuan timing, kondisi aktivitas, serta evidence yang diperlukan.
8. Item belum dikalibrasi tidak boleh diberi target secara otomatis.
9. cognitive_level Knowing/Applying/Reasoning tidak boleh dipakai untuk menetapkan difficulty atau target waktu secara otomatis.
10. Target 60/90/120 adalah benchmark internal awal, bukan ketentuan resmi TKA dan bukan nilai universal lintas item. Kalibrasi memerlukan data uji coba yang representatif; jangan mengklaim standar waktu siswa hanya dari target editorial penyusun.

TKA adalah model acuan desain latihan waktu dan ujian sekolah Matematika Les Cadas. Gunakan profil tahun/jenjang yang terverifikasi dalam acuan-tka-mat.md. Profil TKA 2026 (75 menit/30 butir) menghasilkan ritme rata-rata agregat 2,5 menit per butir; angka ini menjadi orientasi pacing paket, bukan batas atau jatah seragam tiap item. Benchmark editorial 60/90/120 detik berfungsi untuk merancang latihan item Easy/Medium/Hard, bukan ketentuan resmi TKA. Waktu aktual siswa harus dievaluasi bersama akurasi dan presisi. Jangan menyamakan ketiga lapisan tersebut.

### 13.5 Standar soal TKA-like dalam latihan dan ujian akhir bab

Setiap blueprint bab wajib menyediakan TKA-style item coverage matrix yang mencakup:

| Komponen | Persyaratan |
|---|---|
| Kompetensi/submateri | Semua skill inti bab dan bagian TKA-relevant |
| Cognitive level | Level yang relevan berdasarkan konstruk dan tuntutan item |
| Item format | Format respons TKA yang relevan |
| Stimulus modality | Teks, gambar, diagram, tabel, grafik, simbol, atau gabungan |
| Difficulty | Easy/Medium/Hard internal, dengan alasan |
| Target waktu | 60/90/120 detik atau not_calibrated |
| Evidence | Kunci, solusi, rubrik, error code, Skill ID |
| Lokasi | Sesi latihan, practice set, Gerbang PASS, final test |

Minimal desain:
- Latihan bertahap: memperkenalkan bentuk item TKA-like yang sesuai materi, dengan scaffold yang kemudian dikurangi.
- Latihan campuran: menggabungkan format dan stimulus berbeda agar siswa tidak hanya mengenali satu pola.
- **S02-A — penguasaan presisi teknik dan jawaban:** jalur wajib yang dibagi menjadi fase latihan soal bertahap: (A1) diagnosis teknik dan pola kesalahan; (A2) latihan terbimbing untuk membangun prosedur Three-Step yang benar; (A3) latihan mandiri tanpa bantuan; (A4) variasi dan transfer untuk menguji penerapan pada soal baru; (A5) validasi presisi menggunakan item baru. Setiap fase harus memiliki tujuan/Skill ID, item, feedback/error code, evidence, dan aturan remediasi. Kelulusan S02-A mensyaratkan presisi teknik/proses dan presisi jawaban secara bersamaan berdasarkan kriteria per Skill ID; waktu bukan parameter kelulusan. Siswa yang belum presisi diarahkan ke fase remediasi yang sesuai dan menjalani validasi ulang dengan item paralel.
- **S02-B — peningkatan kecepatan dan manajemen waktu:** hanya dibuka setelah siswa lulus gerbang presisi S02-A. Fase latihan: (B1) kelancaran dengan tekanan waktu minimal/tanpa timer ketat; (B2) latihan dengan benchmark waktu terkalibrasi; (B3) latihan campuran/simulasi paket berbatas waktu untuk strategi alokasi waktu, keputusan lanjut/tandai/lewati bila format memungkinkan, dan pemeriksaan ulang. Fokus S02-B adalah meningkatkan kecepatan dan performa waktu tanpa menurunkan presisi. S02-B tidak mengajarkan ulang presisi sebagai sasaran utamanya; presisi teknik/proses dan jawaban tetap menjadi guardrail yang dipantau.
- **Aturan pengembalian:** bila pada S02-B presisi teknik/proses atau jawaban turun di bawah kriteria S02-A, hentikan progresi waktu dan kembalikan siswa ke fase S02-A yang sesuai dengan Skill ID/error code penyebabnya. Setelah remediasi, siswa harus lulus validasi presisi ulang sebelum melanjutkan S02-B. LMS mengelola status, routing, unlock, dan riwayat; HTML/H5P hanya menghasilkan evidence konten.
- **Acuan waktu TKA 2026:** 75 menit untuk 30 butir menghasilkan rata-rata aritmetis 2,5 menit/butir (150 detik) pada tingkat paket. Ini bukan batas maksimal, target wajib, atau hard limit untuk setiap item; distribusi waktu antaritem tidak ditetapkan oleh angka rata-rata tersebut. Latihan S02-B harus melatih ritme dan alokasi waktu paket, termasuk memberi waktu lebih pada item yang menuntut lebih banyak dan menghemat waktu pada item yang lebih sederhana. Gunakan target item internal 60/90/120 detik hanya sebagai benchmark editorial awal sesuai status kalibrasi, bukan sebagai ketentuan resmi TKA atau auto-fail.
- **Kriteria kemajuan S02-B:** peningkatan waktu hanya dianggap kemajuan jika presisi teknik/proses dan ketepatan jawaban tetap memenuhi kriteria S02-A. Hasil lebih cepat dengan kesalahan lebih banyak bukan peningkatan performa. Bila presisi turun di bawah ambang S02-A, siswa dikembalikan ke fase remediasi S02-A yang relevan; bukan sekadar diberi tambahan timer.
- Ujian akhir bab: memuat sampel representatif dari submateri/skill inti, bentuk item relevan, ragam stimulus yang sesuai, serta kondisi waktu yang dinyatakan. Bila menggunakan timer, jelaskan konstruk performa berbatas waktu yang hendak diamati; jangan mengubahnya menjadi satu-satunya ukuran mastery konsep. Jangan menjadikan ujian akhir seluruhnya soal cerita bila konstruk bab memerlukan diagram, tabel, grafik, gambar, atau simbol.
- Transfer: sekurang-kurangnya sebagian item memakai konteks, representasi, atau cara penyajian yang belum identik dengan contoh.

Tidak ada kuota persentase universal untuk format, stimulus, elemen, atau cognitive level kecuali sumber resmi profil tahun menetapkannya. Blueprint bab wajib memberikan alasan distribusi berdasarkan cakupan bab, bukti kemunculan, dan tujuan belajar. Untuk klaim simulasi TKA penuh, gunakan jumlah item/durasi resmi pada profil jenjang/tahun yang terverifikasi; ujian akhir satu bab tidak boleh dilabeli simulasi TKA penuh.

### 13.6 Traceability wajib per item dan aset

Setiap item TKA-like harus dapat ditelusuri:
source/profile → topic/subtopic → Skill ID → cognitive_level → item_format → stimulus_type → asset_id → item_difficulty → target_time_sec → session → rubric/evidence → LMS.

Jika stimulus visual dipakai, catat asset_id, jenis visual, sumber atau brief; data/relasi yang harus dibaca; spesifikasi akurasi dan label; ukuran/resolusi dan keterbacaan; alt text/deskripsi aksesibel; item dan Skill ID yang memakai aset; serta status produksi dan QA aktual. Catat review subject-matter bila dilakukan, tetapi review ahli Matematika bukan persyaratan acceptance atau blocker.

## 14. Kartu spesifikasi bab — 14 komponen

Setiap blueprint Matematika wajib memiliki 14 kartu/komponen berikut:

1. **Identity & source:** Material ID, jenjang/fase, judul, sumber, versi, batas cakupan.
2. **Outcome map:** tujuan, kompetensi, Skill ID, indikator.
3. **Prerequisite map:** dependency, status kritis/penguat, alasan.
4. **S00 diagnostic:** item, kunci, rubrik, error code, readiness routing.
5. **Core learning map:** urutan konsep → representasi → prosedur.
6. **Three-Step lesson design:** contoh, prompt guru, respons, feedback.
7. **Question Detective map:** hanya pada soal yang memerlukan pemodelan.
8. **Worked examples & exercise ladder:** fondasi, prosedur, aplikasi, penalaran.
9. **PASS gate & quick strategy:** kriteria skill, Tiga Langkah Cepat, batas/kontra-contoh/cek.
10. **Transfer & final assessment:** item baru, rubrik, mastery evidence.
11. **Remediation & retest:** error-to-skill routing, parallel items, needs_review.
12. **Content integration & QA contract:** flowchart pedagogis, kebutuhan evidence konten, aksesibilitas, spesifikasi H5P/HTML, versioning, dan acceptance konten. Detail runtime, event transport, API, storage, dan permission tetap milik repository LMS.
13. **Timed Performance & Time Management:** kompetensi performa berbatas waktu yang relevan, prasyarat akurasi/penguasaan, progresi latihan tanpa timer → benchmark → timed practice/paket, target dan status kalibrasi per item, strategi alokasi waktu, metrik akurasi/proses/waktu yang terpisah, serta batas penggunaan timer.
14. **S02-A/S02-B separation:** fase A1–A5 untuk presisi teknik dan jawaban, kriteria lulus simultan per Skill ID, fase B1–B3 khusus kecepatan/manajemen waktu, syarat unlock, item baru, pemantauan presisi sebagai guardrail, serta aturan pengembalian ke fase S02-A dan validasi ulang.

## 15. Definition of Done blueprint Matematika

Blueprint belum siap diajukan approval bila:
- sumber materi dan kurikulum belum diverifikasi;
- kompetensi/Skill ID tidak terukur;
- prasyarat tidak memiliki dependency dan bukti;
- S00 tidak memetakan item ke skill;
- routing empat status readiness tidak jelas;
- Three-Step hanya menjadi slogan tanpa prompt, respons, dan evidence;
- Question Detective dipakai secara mekanis atau tidak relevan;
- contoh kerja tidak menunjukkan alasan dan pemeriksaan;
- latihan tidak bertingkat;
- Gerbang PASS tidak memiliki kriteria per skill;
- Tiga Langkah Cepat tidak memiliki kondisi, batas, kontra-contoh, dan cek;
- transfer tidak menguji pemilihan strategi pada variasi baru;
- flowchart wajib hilang atau bertentangan dengan tabel sesi;
- answer key/rubrik belum diverifikasi;
- prompt, stimulus, opsi, key, scoring, feedback, dan traceability tidak konsisten;
- MCMA tidak memiliki instruksi multi-select dan exact-set/scoring rule yang jelas;
- respons wajib pembelajaran mandiri tidak dapat dinilai otomatis secara deterministik;
- aturan jawaban ekuivalen/normalisasi input ambigu atau tidak ditetapkan per item;
- traceability sumber → skill → prerequisite → item → session → activity → evidence konten terputus;
- TKA Topic & Evidence Analysis tidak ada atau klaim kemunculan materi tidak memiliki sumber/sampel;
- bentuk item TKA-like yang relevan tidak dipetakan ke latihan dan ujian akhir bab;
- ragam stimulus (gambar, diagram, tabel, grafik, garis bilangan, geometri, simbol) yang relevan tidak dianalisis atau tidak memiliki aset yang diperlukan;
- target waktu per item tidak ditetapkan untuk timed practice atau dipakai sebagai auto-fail saat pembelajaran;
- kompetensi performa berbatas waktu yang relevan tidak dipetakan ke latihan bertahap, timed practice, atau asesmen paket;
- S02-A tidak dipecah menjadi fase latihan bertahap yang berakhir pada validasi presisi teknik dan jawaban;
- S02-A tidak memiliki kriteria kelulusan simultan presisi teknik/proses dan presisi jawaban per Skill ID, atau tidak memiliki remediasi/validasi ulang dengan item paralel;
- S02-B tidak dikhususkan untuk peningkatan kecepatan dan manajemen waktu setelah lulus S02-A;
- S02-B tidak memiliki progresi kelancaran → benchmark terkalibrasi → latihan campuran/simulasi paket berbatas waktu;
- S02-B tidak memantau presisi sebagai guardrail atau tidak mengembalikan siswa ke fase S02-A yang relevan ketika presisi teknik/jawaban turun;
- latihan timed tidak memisahkan akurasi, proses, dan waktu atau tidak memiliki aturan interpretasi hasil;
- latihan campuran/paket tidak melatih keputusan alokasi waktu dan pemeriksaan ulang ketika konstruk tersebut relevan;
- final test bab tidak memiliki coverage matrix untuk skill, cognitive level, format, stimulus, difficulty, waktu, dan evidence.

## 16. Status dan perubahan

- Dokumen ini adalah standar khusus Matematika dan berdampingan dengan master universal.
- Tidak mengubah standar untuk Bahasa Indonesia, IPA, IPS, PAI, atau mata pelajaran lain.
- Perubahan pada definisi Three-Step, prasyarat, Gerbang PASS, Tiga Langkah Cepat, dan routing merupakan perubahan substantif dan perlu versioning/review.
- Persetujuan blueprint bab tetap mengikuti aturan sederhana pada `master-blueprint.md`.
- Approval dokumen master ini tidak otomatis menyetujui blueprint bab atau artefak produksi.
- Approval blueprint/design, production authorization, production QA, runtime/integration acceptance, dan empirical validation adalah gerbang terpisah. Approval satu gerbang tidak otomatis memberi izin pada gerbang berikutnya.
- Master Blueprint Matematika adalah acuan utama operasional untuk seluruh blueprint bab Matematika. acuan-tka-mat.md adalah acuan pendukung konteks/profil/sumber; jika ada gap, revisi master blueprint melalui change control.
- Setiap perubahan pada bentuk item TKA, stimulus/aset, target waktu, atau standar ujian akhir bab harus dicatat dalam version history dan diaudit ulang.

### 16.1 Riwayat versi

- **v2.0 — 2 Januari 2027:** menegaskan bahwa Master Blueprint Matematika adalah kerangka untuk menyusun latihan soal berbasis waktu, bukan hanya panduan simulasi ujian; menetapkan TKA sebagai model acuan utama latihan waktu dan rancangan ujian sekolah Matematika Les Cadas; membedakan ritme paket agregat 2,5 menit dari benchmark editorial per item 60/90/120 detik dan waktu aktual siswa; memperjelas S02-B wajib untuk seluruh bab Matematika. **Status: APPROVED oleh Owner pada 2 Januari 2027.** Approval ini terbatas pada `master-blueprint-mat.md` versi 2.0; tidak otomatis menyetujui blueprint bab, dokumen audit, produksi, runtime/integrasi, atau validasi empiris.
- **v1.9 — 2 Januari 2027:** menyelaraskan kontrak S01 dengan Full HTML inti universal pada §1 dan §10.1; video/H5P hanya komponen internal, bukan alternatif artefak S01. Memperbaiki jumlah kartu spesifikasi menjadi 14; memperjelas landasan Three-Step dan disambiguasi Gerbang PASS; menambahkan standar mutu distraktor PG. Commit perubahan: `752a31148e2dee457630c2ee00cf76de042952cc`.
- **Catatan baseline riwayat:** riwayat versi yang dapat diverifikasi dalam repository dimulai pada v1.4; entri v1.0–v1.3 tidak tersedia dan tidak direkonstruksi tanpa bukti.
- **Jejak approval:** Owner mengonfirmasi **Master Matematika v1.5 APPROVED** sebagai jejak historis khusus versi v1.5. Selanjutnya, Owner memberikan persetujuan baru untuk **versi 1.9 pada 2 Januari 2027**. Pada **2 Januari 2027**, Owner memberikan approval baru untuk **versi 2.0**. Setiap approval hanya berlaku pada versi yang disebut eksplisit; approval versi sebelumnya tidak diwariskan otomatis ke versi berikutnya.
- **v1.8 — 2 Januari 2027:** mengoreksi pembagian fungsi S02. S02-A kini menjadi jalur penguasaan presisi teknik dan jawaban melalui fase A1 diagnosis, A2 latihan terbimbing, A3 latihan mandiri, A4 variasi/transfer, dan A5 validasi presisi; kelulusan memerlukan presisi teknik/proses dan jawaban sekaligus, tanpa target kecepatan. S02-B kini khusus peningkatan kecepatan dan manajemen waktu melalui B1 kelancaran, B2 benchmark waktu terkalibrasi, dan B3 simulasi paket. Presisi dipantau sebagai guardrail; bila turun, siswa dikembalikan ke fase S02-A yang relevan dan harus lulus validasi ulang sebelum kembali ke S02-B. Perubahan v1.8 belum dinyatakan independently reviewed.
- **v1.7 — 2 Januari 2027:** memecah S02 menjadi S02-A (penguasaan Three-Step dengan presisi teknik dan jawaban, tanpa menjadikan kecepatan sebagai tujuan utama) dan S02-B (latihan mandiri khusus presisi teknik, jawaban, dan waktu). Menetapkan urutan unlock S02-B setelah bukti penguasaan dasar S02-A, serta mengoperasionalkan rata-rata 150 detik/butir sebagai acuan agregat paket TKA 2026, bukan hard limit per item. Perubahan v1.7 belum dinyatakan independently reviewed.
- **v1.6 — 2 Januari 2027:** mencatat approval pemilik atas standar desain Matematika v1.5 dan memperluas standar menjadi kompetensi performa berbatas waktu: progresi akurasi → kelancaran → benchmark → timed practice/paket, pengelolaan waktu, pemeriksaan ulang, pemisahan metrik akurasi/proses/waktu, serta DoD dan kartu spesifikasi khusus. Memperjelas urutan baca agar `acuan-tka-mat.md` menjadi referensi wajib eksplisit. Perubahan v1.6 belum dinyatakan independently reviewed.
- **v1.5 — 2 Januari 2027:** menutup/menangani temuan review F-01 sampai F-11 dan F-13: menyelaraskan urutan pedagogis dan makna Gerbang PASS, mendeterminiskan readiness/routing, mengoperasionalkan bukti proses otomatis, verifikasi kunci independen, scoring PGK kategori per item, novelty/lantai bukti, normalisasi lintas domain jawaban, batas LMS, serta kosakata timing/governance. F-12 ditangani pada Audit Reference Matematika v1.8.
- **v1.4 — 2 Januari 2027:** revisi internal pasca-SD-01 v2.2; memperjelas urutan pedagogis induk, respons mandiri yang dapat dinilai otomatis, exact-set MCMA, normalisasi jawaban per item, evidence konten versus implementasi LMS, kontrol novelty/visual, serta pemisahan approval desain dari otorisasi produksi. Menunggu review independen pihak ketiga dan approval pemilik.



---

## 17. Klarifikasi standar setelah audit independen — 1 Januari 2027

Bagian ini mengklarifikasi aturan lintas bab dan mengesampingkan interpretasi yang bertentangan pada versi sebelumnya.

### 17.1 Definisi readiness dan bukti routing

- HAMPIR SIAP berarti tepat satu prasyarat kritis memiliki gap terkonfirmasi dan terlokalisasi berdasarkan evidence memadai. Evidence tunggal/tidak cukup tanpa gap yang dapat dipastikan masuk NEEDS_REVIEW, bukan HAMPIR SIAP.
- PERLU PEMATANGAN berarti dua atau lebih prasyarat kritis memiliki gap terkonfirmasi berdasarkan evidence memadai.
- NEEDS_REVIEW berarti evidence tidak cukup, kontradiktif, invalid/tidak dapat ditafsirkan, gap tidak dapat dipetakan, atau batas dukungan konten tercapai. Status ini bukan PASS dan bukan kegagalan murid.
- Setiap blueprint wajib mendefinisikan hasil CORRECT, PARTIAL, INCORRECT, BLANK, INVALID dan probe alternatif per item/skill.
- Setelah setiap SP, evaluasi ulang seluruh gap kritis. SP berikutnya hanya relevan jika gap pemicunya masih terkonfirmasi. Persyaratan ini adalah kontrak pedagogis; implementasi state, unlock, dan override merupakan tanggung jawab LMS.
- Evidence prasyarat tidak boleh digunakan sebagai mastery skill inti kecuali konstruknya memang sama dan pemetaan itu dijustifikasi secara eksplisit.

### 17.2 Parameter per bab, bukan angka lintas bab

Jumlah item S00, jumlah probe adaptif, jumlah segmen S01, jumlah item final, dan jumlah retest ditetapkan oleh blueprint bab berdasarkan kompetensi dan risiko salah klasifikasi. Standar ini tidak mewajibkan enam item S00 atau sembilan segmen S01 untuk semua bab. Auditor harus menilai kelengkapan dan determinisme sesuai rancangan bab, bukan membandingkan dengan angka pilot Pecahan Senilai.

### 17.3 Target waktu

Difficulty, cognitive level, dan target waktu adalah field terpisah. Target editorial 60/90/120 detik pada §13.4 adalah benchmark internal awal, bukan target universal yang harus dipaksakan ke semua item. Blueprint bab menetapkan target per item berdasarkan operasi, jumlah langkah, representasi, beban baca, dan profil siswa; gunakan status kanonis `not_calibrated` bila target belum memiliki dasar yang cukup. Jangan mengarang angka hanya untuk melengkapi tabel. Target internal bukan syarat lulus dan tidak menjadi auto-fail. Kosakata status kalibrasi item mengikuti `acuan-tka-mat.md`: `draft`, `not_calibrated`, `reviewed_not_piloted`, `piloted`, atau `recalibrated`.

### 17.4 Fresh-room review, audit AI, dan approval

Fresh-room review independen dilakukan sebelum pengajuan approval pemilik sesuai `project-rules.md`. Reviewer dapat berupa manusia independen atau LLM eksternal yang membaca baseline terkini secara mandiri; jenis reviewer dan batas pembuktiannya harus dicatat. Review LLM eksternal bukan review manusia/ahli dan bukan validasi empiris. Audit AI internal merupakan aktivitas terpisah dan dapat dilakukan setelah approval untuk pemeriksaan acceptance. Review ahli Matematika bukan persyaratan acceptance universal tersendiri. Status dokumen harus tunggal dan menyebut tahap aktual; jangan memakai FINAL/APPROVED bila approval belum diberikan. Approval blueprint tidak otomatis menjadi production authorization.

## 18. Kontrol desain dan acceptance pasca-SD-01 v2.2

Bagian ini mengonsolidasikan keputusan desain yang telah diuji dalam penyusunan SD-01 Pecahan Senilai v2.2. Standar ini berlaku sebagai kriteria desain untuk blueprint Matematika berikutnya. Penerapannya tidak mengubah blueprint bab yang telah disetujui tanpa change control.

### 18.1 Rekonsiliasi item end-to-end

Setiap item harus diperiksa sebagai satu kontrak utuh: konstruk/Skill ID → stimulus/visual → prompt → opsi/respons → key → scoring/rubrik → feedback/error code → retest/remediasi → traceability/version. Pemeriksaan hanya pada key atau matriks tidak cukup. Perubahan satu komponen harus memicu pemeriksaan dependensi yang terpengaruh.

Setiap kunci dan solusi harus memiliki verifikasi yang terpisah dari penyusunnya. Verifikasi dapat berupa (a) penyelesaian ulang independen oleh pemeriksa kedua yang kompeten, atau (b) pemeriksaan komputasional/skrip yang dapat direproduksi untuk item deterministik, disertai pemeriksaan bahwa model/rumus dan domainnya benar. Catat verifier/method, tanggal, item version, hasil, dan disposition. Ini tidak menetapkan kewajiban universal reviewer ahli Matematika; item yang memerlukan pertimbangan non-deterministik harus ditelaah manusia yang kompeten dan tidak boleh diperlakukan sebagai auto-graded tanpa dasar.

### 18.2 Exactness dan ekuivalensi jawaban

- Kunci harus spesifik terhadap versi item dan opsi.
- Aturan exact-set, partial credit, toleransi numerik, satuan, bentuk ekuivalen, dan format paling sederhana ditetapkan per item.
- Jawaban benar tidak menggantikan proses/justifikasi bila proses/justifikasi merupakan konstruk yang diukur.
- Input blank, invalid, malformed, ambigu, dan di luar domain tidak boleh diperlakukan sebagai jawaban salah biasa bila rubrik membutuhkan status berbeda.
- Tidak boleh ada asumsi bahwa semua bentuk ekuivalen diterima; aturan mengikuti redaksi prompt.

### 18.3 Novelty dan bukti

Blueprint harus membedakan item pengajaran/scaffolding dari item yang dipakai untuk keputusan penguasaan. Checkpoint, validasi penguasaan dasar, final, dan retest harus menjaga independensi bukti sesuai konstruk.

- **Item paralel/retest:** mengukur Skill ID dan tuntutan kognitif yang sama pada tingkat kesulitan sebanding, tetapi menggunakan stimulus/angka/representasi atau susunan informasi baru sehingga tidak dapat dijawab hanya dengan mengingat jawaban sebelumnya. Retest tidak boleh mengulang item yang sama.
- **Transfer:** menguji penerapan kompetensi pada konteks, representasi, atau struktur masalah yang bermakna baru. Mengganti angka saja tanpa mengubah tuntutan pemilihan/penalaran bukan bukti transfer.
- **Kemajuan evidence:** ditunjukkan oleh perubahan teramati yang relevan terhadap skill, misalnya peningkatan ketepatan, berkurangnya error code yang sama, berkurangnya bantuan yang dibutuhkan, atau keberhasilan pada item paralel. Waktu lebih cepat saja bukan bukti kemajuan bila akurasi turun.
- **Lantai bukti:** skill kritis memerlukan sekurang-kurangnya dua observasi evidence independen untuk keputusan penguasaan, kecuali blueprint memberi alasan konstruk-spesifik mengapa satu observasi cukup dan menjelaskan mitigasi risiko salah klasifikasi.

### 18.4 Visual dan aset

Blueprint menetapkan brief dan kriteria akurasi; aset final diperiksa setelah diproduksi. Jangan menyatakan visual aktual telah diverifikasi jika file aset belum ada. Status aset harus dinyatakan terpisah: specified, produced, QA-passed, atau not produced/not verified. Aset yang belum diproduksi tidak otomatis menggagalkan approval dokumen jika spesifikasinya lengkap dan aturan acceptance menyatakannya sebagai tahap produksi terpisah.

### 18.5 Gerbang persetujuan

Bedakan secara eksplisit:
1. approval materi sumber;
2. approval blueprint/desain;
3. otorisasi produksi aset/HTML/video/H5P;
4. QA artefak produksi;
5. acceptance runtime/integrasi LMS;
6. validasi empiris melalui guru/murid, pilot, kalibrasi, atau evaluasi.

Blueprint yang disetujui tidak membuktikan aset telah diproduksi, runtime berfungsi, atau pembelajaran efektif. Produksi hanya dimulai setelah mandat/otorisasi produksi yang terpisah.

### 18.6 Status audit dan keputusan pemilik

Audit internal, fresh-room review independen (termasuk review oleh LLM eksternal), keputusan pemilik, dan uji empiris harus dicatat sebagai status berbeda. Review oleh LLM eksternal dapat menjadi bukti fresh-room AI review bila reviewer membaca baseline terkini secara mandiri; review tersebut tidak boleh dilabeli sebagai review manusia/ahli atau bukti efektivitas empiris. Perubahan penulis berarti AUTHOR-ADDRESSED, bukan otomatis INDEPENDENTLY-CLOSED. Waiver pemilik hanya berlaku pada objek/versi/gerbang yang disebut eksplisit dan tidak menjadi bukti verifikasi independen. Untuk Master Blueprint Matematika ini, gerbang review independen pada project-rules.md tetap berlaku kecuali pemilik memberikan keputusan waiver eksplisit yang secara khusus menyebut dokumen ini. Owner menyetujui Master Blueprint Matematika v1.9, kemudian memberikan approval baru untuk versi 2.0 pada 2 Januari 2027; Owner kembali menegaskan persetujuan versi 2.0 pada 3 Januari 2027 (jejak lengkap pada §16.1). Status review independen/AI dan validasi empiris tetap terpisah serta tidak boleh diklaim selesai hanya karena approval Owner.
