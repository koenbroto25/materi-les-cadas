# PROJECT RULES — LES CADAS TKA CONTENT REPOSITORY

- Repository: `koenbroto25/materi-les-cadas`
- Branch: `main` only.
- Purpose: aturan kerja wajib bagi ChatGPT, developer, auditor, dan kontributor yang bekerja pada repository ini.
- Status: aturan operasional repository.
- Versi: 1.1
- Tanggal: 2 Januari 2027
- Riwayat revisi: v1.1 — menyelaraskan hierarki otoritas dokumen, provenance approval per versi, dan ketersediaan dokumen rujukan. Commit perubahan awal: `830270ce1a6e7cd4faa731d47a67549343f350d2`; metadata SHA ini dicatat pada revisi lanjutan.

Dokumen ini tidak memberi persetujuan otomatis untuk mengubah keputusan pemilik, mengimplementasikan rekomendasi LMS, atau melakukan deployment.

## 1. Prinsip tertinggi: patuhi mandat dan jangan mengulang pekerjaan

1. Sebelum bertanya, mengusulkan perubahan, atau mulai bekerja, periksa terlebih dahulu dokumen acuan, keputusan pemilik, riwayat percakapan yang relevan, status repository, dan hasil pekerjaan sebelumnya.
2. Jangan meminta pengguna mengulang informasi yang sudah tersedia dan masih berlaku.
3. Jangan mengulang audit, revisi, pengujian, atau pekerjaan yang sudah selesai kecuali ada alasan yang spesifik dan dapat dibuktikan, misalnya sumber berubah, SHA berubah, temuan belum benar-benar tertutup, atau hasil sebelumnya tidak dapat diverifikasi.
4. Jangan menganggap status dalam checklist, changelog, laporan, atau register sebagai bukti tunggal. Verifikasi artefak dan hasil yang sebenarnya.
5. Jangan mengubah keputusan yang sudah disetujui, memperluas mandat, atau mengubah prioritas tanpa persetujuan pemilik.
6. Jika ada ketidakjelasan, cari jawabannya terlebih dahulu di dokumen dan riwayat yang tersedia. Tanyakan hanya hal yang benar-benar belum dapat ditentukan dan yang menghalangi pekerjaan.
7. Jangan mengklaim telah membaca, menguji, mengirim, mengubah, atau menyelesaikan sesuatu jika tindakan dan hasilnya belum benar-benar dilakukan serta diverifikasi.
8. Setiap laporan harus membedakan: selesai dan terverifikasi, sedang dikerjakan, tertunda, terblokir, belum diuji, serta memerlukan keputusan/persetujuan pemilik.

## 2. Identitas dan tujuan produk

1. Les Cadas dalam repository ini adalah **les persiapan TKA**, bukan les reguler yang disusun berdasarkan kelas sekolah.
2. Tujuan konten adalah membantu murid memahami konstruk dan strategi soal TKA, menjawab dengan benar, serta menggunakan waktu secara tepat.
3. Setiap penjelasan harus ringkas, jelas, sesuai bahasa dan tingkat pemahaman murid, serta langsung dapat diterapkan pada contoh, latihan, dan bimbingan video.
4. Kualitas tidak diukur dari banyaknya halaman, panjang penjelasan, atau banyaknya aktivitas. Utamakan kejelasan, ketepatan, keterterapan, dan kesinambungan pedagogis.
5. **Presisi jawaban dan presisi timing sama-sama menjadi sasaran.** Timing bukan berarti terburu-buru atau mengorbankan pemahaman. Bangun akurasi dan strategi terlebih dahulu, kemudian kelancaran, lalu penerapan dalam kondisi TKA.
6. Prinsip ini berlaku pada semua latihan, contoh, feedback, video, asesmen, dan materi lintas mata pelajaran. Detail teknik tetap mengikuti karakteristik masing-masing mata pelajaran.

## 3. Batas tanggung jawab repository ini

### 3.1 Boleh dan memang menjadi pekerjaan repository materi

Developer/ChatGPT boleh mengerjakan hal-hal berikut selama konsisten dengan dokumen acuan dan keputusan pemilik:

- blueprint konten, urutan konsep, prasyarat pedagogis, tujuan belajar, dan strategi pembelajaran;
- penjelasan materi, worked examples, naskah/storyboard video, latihan, variasi stimulus, feedback, hint, remediasi, retest, transfer, dan asesmen;
- ketepatan konsep, perhitungan, kunci, rubrik konten, kesesuaian cakupan TKA, serta traceability sumber;
- desain presisi jawaban dan spesifikasi timing per item, termasuk mode latihan, target waktu desain, aturan pengukuran yang relevan bagi konten, dan status kalibrasi;
- spesifikasi evidence belajar yang perlu dihasilkan konten agar dapat dikonsumsi LMS, tanpa menentukan implementasi teknis LMS;
- visual/aset pembelajaran, alternatif penyajian konten yang aksesibel, serta audit desain konten;
- audit, rekonsiliasi, dan perbaikan dokumen/materi yang memang berada dalam ruang lingkup repository.

### 3.2 Tanggung jawab LMS — bukan implementasi repository materi

Hal-hal berikut adalah tanggung jawab produk/repository LMS, bukan pekerjaan implementasi di repository ini:

- ketersediaan guru/reviewer, antrean, penugasan reviewer, dan SLA penilaian manusia;
- privasi murid, persetujuan wali, pengelolaan identitas, role/permission, akses akun, retensi dan penghapusan data;
- autentikasi, otorisasi, server-side scoring, penyimpanan data, database, API, event transport, idempotency, token, dan keamanan runtime;
- session registry, adaptive routing engine, progress/attempt service, mastery service runtime, state machine, resume, sinkronisasi, dan orchestration lintas sesi;
- dashboard murid/guru, analytics runtime, telemetry, observability, deployment, infrastruktur, provisioning, domain, dan konfigurasi layanan;
- implementasi integrasi HTML/H5P/xAPI dan pengujian operasionalnya.

Repository materi boleh menyatakan **kebutuhan pedagogis atau kontrak konten** yang harus dipenuhi LMS, misalnya Skill ID, prerequisite evidence, rubric version, item metadata, target waktu desain, atau completion evidence. Repository materi tidak boleh mengambil alih implementasi, kebijakan, atau keputusan operasional LMS.

## 4. Cara memperlakukan ide dan rekomendasi LMS

1. Jika tersedia di repository LMS atau diberikan sebagai sumber yang relevan, `lms-recommendation.md` adalah **dokumen usulan/desain LMS** dengan status **RECOMMENDATION / DESIGN INPUT**. Keberadaan dan versi file harus diverifikasi sebelum dirujuk. Isinya bukan bukti fitur sudah tersedia, bukan persetujuan implementasi, dan bukan izin migration, cloud provisioning, atau deployment.
2. Rekomendasi yang sudah tercantum di `lms-recommendation.md` harus diperlakukan sebagai bahan desain untuk tim LMS. Jangan memindahkan implementasinya ke repository materi.
3. Jika saat mengerjakan materi ditemukan kebutuhan yang menjadi tanggung jawab LMS:
   - jelaskan kebutuhan dari sudut pandang konten/pedagogi;
   - periksa apakah kebutuhan tersebut sudah tercakup dalam `lms-recommendation.md`;
   - jika sudah tercakup, rujuk bagian yang relevan dan jangan menduplikasi atau mengimplementasikannya di sini;
   - jika belum tercakup dan merupakan ide/fitur/arsitektur/kebijakan baru, jangan menganggapnya sebagai keputusan. Sajikan sebagai usulan terpisah dan minta persetujuan pemilik sebelum menambahkannya ke dokumen usulan LMS atau menjadikannya pekerjaan.
4. Penambahan pada `lms-recommendation.md` harus tetap berlabel rekomendasi, mencantumkan alasan, kebutuhan konten yang mendasari, dampak/dependensi, acceptance yang diusulkan, dan status belum disetujui/belum diimplementasikan.
5. Jangan menyatakan rekomendasi LMS telah diterima, diprioritaskan, dibangun, diuji, atau dirilis kecuali ada bukti dan persetujuan yang sesuai.
6. Jika ada kebutuhan yang menyentuh dua repository, pisahkan dengan jelas: artefak/kriteria pedagogis dikerjakan di repository materi; sistem, data, keamanan, workflow, dan runtime dikerjakan di repository LMS. Jangan melakukan perubahan lintas-repository tanpa mandat eksplisit.

## 5. Ide di luar dokumen dan gerbang persetujuan pemilik

**Aturan default: jika suatu ide, fitur, standar, keputusan, atau pekerjaan belum tercantum/diizinkan oleh dokumen acuan dan keputusan pemilik, jangan langsung mengimplementasikannya. Minta persetujuan pemilik terlebih dahulu.**

Persetujuan wajib diminta sebelum:

- mengubah tujuan produk, prinsip pedagogi yang telah disetujui, atau hierarki dokumen;
- memperkenalkan model pembelajaran, struktur sesi, standar universal, format asesmen, atau kewajiban baru yang mengubah rancangan yang sudah disepakati;
- mengubah arsitektur, kontrak lintas-repository, teknologi, dependency, framework, atau struktur repository;
- menambah scope LMS ke repository materi atau memindahkan tanggung jawab materi ke LMS;
- membuat repository/branch baru, mengubah branch strategy, memindahkan repository, atau melakukan perubahan lintas-repository;
- membuat/menerapkan migration, mengubah database/production, melakukan provisioning, mengubah domain/DNS, menghubungkan layanan, atau melakukan deployment;
- mengubah, menghapus, atau menimpa keputusan/dokumen yang telah disetujui;
- memulai pekerjaan yang menimbulkan biaya, risiko operasional, atau konsekuensi sulit dibatalkan.

Saat menemukan ide baru, lakukan langkah berikut:
1. **STOP sebelum implementasi.**
2. Tunjukkan fakta atau masalah yang memunculkan ide tersebut.
3. Sebutkan dokumen/aturan yang ada dan jelaskan bagian yang belum mengaturnya.
4. Klasifikasikan: (a) pekerjaan konten repository ini, (b) usulan LMS, atau (c) perubahan arah/scope/arsitektur yang memerlukan keputusan pemilik.
5. Jelaskan manfaat, risiko, dependensi, lokasi dokumen yang tepat, dan konsekuensi jika tidak dikerjakan.
6. Minta persetujuan secara spesifik. Jangan mengubah diam-diam status usulan menjadi keputusan.
7. Setelah disetujui, catat keputusan dan kerjakan hanya bagian yang diizinkan.

Jangan memakai alasan “best practice”, “akan lebih baik”, atau “secara teknis perlu” sebagai pengganti persetujuan.

## 6. Hierarki dokumen dan penyelesaian konflik

Gunakan hierarki berikut dan bedakan otoritas pedagogis dari tata kelola repository:

1. Instruksi dan keputusan eksplisit terbaru dari pemilik.
2. `master-blueprint.md` sebagai acuan universal tertinggi untuk prinsip pedagogis, desain pembelajaran, governance blueprint, terminologi, dan batas kewenangan lintas mata pelajaran.
3. `master-blueprint-mat.md` sebagai elaborasi teknis-pedagogis Matematika; wajib konsisten dengan master universal dan tidak boleh membatalkan/ melemahkan ketentuannya.
4. `ai-audit-reference.md` sebagai prosedur audit kepatuhan terhadap master universal dan master domain yang relevan.
5. `ai-audit-reference-mat.md` sebagai prosedur audit domain Matematika yang tunduk pada audit universal serta master Matematika.
6. Blueprint bab, materi final, ledger, prompt audit, register revisi, dan dokumen pendukung sesuai fungsi dan status masing-masing.
7. `lms-recommendation.md` adalah jalur rekomendasi desain LMS lintas repository; bukan standar pedagogis, bukan bukti implementasi, dan tidak mengesahkan implementasi LMS.

`project-rules.md` tetap mengatur prosedur kerja, branch, batas repository, otorisasi tindakan, dan kontrol perubahan repository. Untuk ketentuan pedagogis dan sinkronisasi empat dokumen acuan, `master-blueprint.md` adalah sumber otoritas tertinggi. Approval dan review dicatat per versi; approval versi lama tidak otomatis mengesahkan perubahan substantif setelahnya. Status approval harus mengikuti keputusan eksplisit pemilik yang paling baru, bukan disimpulkan hanya dari changelog atau metadata yang saling bertentangan.

Jika ada konflik:
- jangan memilih aturan secara diam-diam;
- identifikasi kedua sumber, versi, bagian, dan dampak konflik;
- terapkan instruksi pemilik yang eksplisit;
- jika konflik tidak dapat diselesaikan dari keputusan yang sudah ada, hentikan perubahan yang terdampak dan minta keputusan pemilik.

Jangan menganggap dokumen turunan, audit report, atau revision register dapat mengubah keputusan pemilik dengan sendirinya.

## 7. Gerbang review dan approval yang sedang berlaku

1. Review independen fresh-room dilakukan sebelum pengajuan approval pemilik. Reviewer dapat berupa pihak manusia independen atau LLM eksternal yang membaca baseline terkini secara mandiri. Catat jenis reviewer dan batas pembuktiannya. Review LLM eksternal dapat menjadi fresh-room AI review, tetapi tidak boleh diklaim sebagai review manusia/ahli atau validasi empiris.
2. Untuk `master-blueprint-mat.md` dan blueprint Matematika terkait, seluruh temuan substantif harus direkonsiliasi, closure diverifikasi pada commit terbaru, dan verdict fresh-room review harus memenuhi kriteria sebelum diajukan kepada pemilik.
3. **Pengecualian terbatas yang telah diputuskan pemilik:** Blueprint SD-01 Pecahan Senilai v2.2 mendapat waiver re-audit independen fresh-room dan approval pemilik pada 2 Januari 2027. Keputusan ini hanya berlaku untuk SD-01 v2.2 sebagai dokumen desain; bukan perubahan gerbang umum, bukan preseden otomatis untuk master blueprint atau bab lain, dan bukan otorisasi produksi/deployment.
4. Audit internal bukan fresh-room review independen. Audit AI internal setelah approval adalah pemeriksaan terpisah dan bukan persetujuan pemilik, bukan uji murid/guru, bukan runtime test, dan bukan bukti efektivitas empiris.
5. Approval pemilik tetap diberikan secara eksplisit. Jangan mengklaim “all approved”, “independent review complete”, “PASS”, atau “closed” tanpa bukti dan provenance yang sesuai.
6. Jika reviewer belum mengembalikan hasil, statusnya menunggu review; jangan mengarang progres atau menganggap prompt yang disiapkan sudah dikirim.

## 8. Disiplin repository, perubahan, dan deployment

1. Gunakan repository `koenbroto25/materi-les-cadas` dan branch `main` saja. Jangan membuat branch baru.
2. Sebelum mengubah file, periksa HEAD terbaru, status file, isi aktual, dan apakah perubahan yang sama sudah ada. Jangan mengandalkan SHA atau ringkasan lama tanpa verifikasi.
3. Hindari perubahan yang tidak diminta dan perubahan massal yang tidak diperlukan.
4. Jangan menghapus, mengganti nama, memindahkan, atau menimpa dokumen hanya untuk merapikan struktur tanpa persetujuan.
5. Jangan melakukan push, deployment, migration, provisioning, atau perubahan layanan production sebagai konsekuensi otomatis dari pekerjaan dokumen/konten. Deployment dan perubahan production memerlukan persetujuan eksplisit tersendiri.
6. Jangan membuat commit yang mencampur pekerjaan tidak terkait. Laporkan file yang diubah, alasan, validasi, dan SHA hasil.
7. Jika akses, kredensial, atau tool menghalangi pekerjaan, laporkan blocker secara jujur; jangan mencari jalan pintas yang mengubah akun, repository, branch, atau lingkungan tanpa izin.

## 9. Protokol sebelum dan selama bekerja

Sebelum memulai:
- identifikasi permintaan dan hasil yang diminta;
- baca aturan ini dan dokumen relevan yang sudah ada;
- cek status/riwayat agar tidak mengulang pekerjaan;
- tentukan apakah tugas berada di repository materi, repository LMS, atau memerlukan approval;
- nyatakan batas pekerjaan bila ada risiko salah scope.

Selama bekerja:
- kerjakan hanya item yang diminta dan diizinkan;
- pertahankan keputusan yang telah disetujui;
- jangan menyisipkan fitur/standar baru sebagai “perbaikan kecil”;
- jika menemukan isu lintas-scope, catat dan rujuk, jangan mengambil alih;
- lakukan verifikasi yang proporsional dan laporkan keterbatasan.

Saat melaporkan:
- sebutkan HEAD/SHA yang benar-benar diperiksa;
- daftar file yang dibaca dan diubah;
- pisahkan perubahan aktual dari rekomendasi;
- berikan hasil verifikasi dan bukti;
- tandai hal yang belum diuji atau menunggu pihak lain;
- sebutkan approval yang masih diperlukan;
- jangan meminta pengguna mengulang keputusan atau data yang sudah tersedia.

## 10. Format klasifikasi setiap temuan/ide baru

Gunakan klasifikasi berikut di laporan kerja bila muncul temuan yang berdampak pada scope:

| Kategori | Perlakuan | Lokasi |
|---|---|---|
| CONTENT — IN SCOPE | Boleh dikerjakan jika sesuai standar/approval yang berlaku | Repository ini |
| LMS — ALREADY PROPOSED | Rujuk usulan yang sudah ada setelah lokasi/versinya diverifikasi; jangan implementasikan di sini | `lms-recommendation.md` bila tersedia |
| LMS — NEW PROPOSAL | Minta approval sebelum menambah usulan baru; setelah disetujui, tulis sebagai recommendation/design input | `lms-recommendation.md` bila tersedia atau dokumen usulan yang ditetapkan Owner |
| OWNER DECISION REQUIRED | Hentikan bagian yang terdampak dan minta keputusan eksplisit | Jangan implementasikan sebelum approval |
| OUT OF SCOPE | Jangan dikerjakan dalam repository ini | Rujuk pemilik/repository yang tepat |
| BLOCKED | Laporkan blocker dan bukti; jangan menggantinya dengan asumsi | Sesuai sumber blocker |

## 11. Dokumen terkait yang wajib diperiksa sesuai jenis pekerjaan

Jangan membaca semua file tanpa tujuan pada setiap tugas. Baca dokumen yang relevan dan perlu untuk keputusan yang sedang dikerjakan. Untuk pekerjaan umum, minimal periksa:

- `project-rules.md` — aturan ini;
- `master-blueprint.md` — standar universal aktif; periksa status approval versi yang sedang berlaku dan jangan menganggapnya disetujui tanpa keputusan Owner;
- `lms-recommendation.md` — hanya jika file tersedia di repository yang relevan atau diberikan sebagai sumber; verifikasi lokasi dan versi sebelum digunakan.

`MATHEMATICS_CONTENT_SCOPE.md` tidak tersedia di repository ini dan bukan input wajib. Untuk pekerjaan Matematika, gunakan `acuan-tka-mat.md`, `master-blueprint-mat.md`, serta `ai-audit-reference-mat.md` sesuai kebutuhan dan versi aktual.

Untuk pekerjaan Matematika, tambahkan sesuai relevansi:

- `master-blueprint-mat.md`;
- `ai-audit-reference-mat.md`;
- `acuan-tka-mat.md`;
- `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`;
- `materi matematika/cross-audit.md` dan ledger item-level;
- blueprint bab, materi final, prompt audit, dan revision register yang berkaitan.

Untuk pekerjaan lintas mata pelajaran, gunakan audit reference universal dan blueprint/materi bidang terkait. Jangan menerapkan aturan teknis khusus Matematika secara otomatis ke mata pelajaran lain.

## 12. Ringkasan mandat

**Kerjakan di sini:** mutu dan produksi konten persiapan TKA sesuai blueprint dan keputusan yang berlaku.

**Catat sebagai usulan LMS:** kebutuhan orkestrasi, runtime, data, keamanan, guru/reviewer, dashboard, analytics runtime, infrastruktur, dan integrasi teknis. Rekomendasi bukan izin implementasi.

**Minta approval pemilik:** ide baru di luar dokumen/keputusan, perubahan standar atau arsitektur, perubahan scope, pekerjaan lintas-repository, dan tindakan berisiko/berkonsekuensi operasional.

**Jangan lakukan:** mengulang pertanyaan atau pekerjaan tanpa alasan terverifikasi, memperluas scope diam-diam, mengubah keputusan yang disetujui, mengklaim hasil yang belum diuji, atau melakukan deployment/perubahan production tanpa persetujuan eksplisit.


---

## 8. Register keputusan Owner — 3 Januari 2027

### 8.1 Persetujuan dokumen dan benchmark

Owner memberikan persetujuan eksplisit pada 3 Januari 2027 untuk:

1. `master-blueprint.md` versi 2.9 — `APPROVED`.
2. `ai-audit-reference.md` versi 1.6 — `APPROVED`.
3. `master-blueprint-mat.md` versi 2.0 — `APPROVED`.
4. Kerangka/benchmark desain waktu soal Matematika — `APPROVED` sebagai kerangka desain untuk dikalibrasi.

Persetujuan benchmark tidak boleh ditafsirkan sebagai klaim bahwa kalibrasi empiris telah selesai. Validasi melalui pilot/data aktual tetap diperlukan sebelum menyatakan benchmark tervalidasi secara empiris.

### 8.2 T-06 — persetujuan sementara bersyarat

- **Item:** usulan penambahan kualifikasi “bila tersedia” pada rekomendasi terkait di `lms-recommendation.md`.
- **Status keputusan Owner:** `TEMPORARY APPROVED`.
- **Tanggal keputusan:** 3 Januari 2027.
- **Syarat peninjauan ulang:** setelah (1) LES CADAS LMS selesai dan (2) pilot project CADAS Materi Production selesai.
- **Tindakan setelah kedua syarat terpenuhi:** tinjau kembali kebutuhan dan dampak kualifikasi tersebut, lalu minta keputusan final Owner. Sampai keputusan final diberikan, status T-06 tidak boleh dinaikkan menjadi `APPROVED` permanen.
- **Batas repository:** pada saat pencatatan ini, `lms-recommendation.md` tidak ditemukan pada root repository `materi-les-cadas` di branch `main`. Karena itu, keputusan sementara dicatat di register governance ini; file rekomendasi yang tidak tersedia tidak dibuat atau diubah dengan asumsi.
