# Tata Kelola Tiga Repository Les Cadas

- **Status dokumen:** DRAFT — untuk review dan keputusan Owner; belum menjadi kebijakan final yang disetujui.
- **Versi:** 0.1
- **Tanggal:** 3 Januari 2027
- **Lokasi kanonis:** `koenbroto25/materi-les-cadas/THREE-REPOSITORY-GOVERNANCE.md`
- **Branch kerja:** `main` saja.
- **Tujuan:** menetapkan hubungan, tanggung jawab, alur kerja, dan kontrak antar tiga repository Les Cadas agar produksi materi final berpusat di repository materi, sementara H5P Production berfungsi sebagai salah satu tool dan LMS sebagai Learning Engine.

> Dokumen ini adalah usulan tata kelola lintas-repository. Selama masih DRAFT, dokumen ini tidak mengesampingkan instruksi Owner, `project-rules.md`, master blueprint yang disetujui, atau keputusan eksplisit yang telah berlaku. Ia juga bukan izin untuk mengubah repository lain, database, layanan cloud, atau deployment.

---

## 1. Ringkasan arah produk

**Repository `materi-les-cadas` menjadi pusat authoring, validasi, produksi, dan penyimpanan versi final seluruh materi pembelajaran Les Cadas.**

Materi final tidak harus selalu berupa HTML. Format hasil ditentukan berdasarkan kebutuhan pedagogis dan spesifikasi pada blueprint bab yang dikerjakan. Bentuk deliverable yang dapat dipilih antara lain:
- HTML mandiri untuk satu sesi, rangkaian sesi, atau aktivitas khusus;
- file paket H5P `.h5p`;
- HTML dengan komponen/aktivitas H5P;
- beberapa artefak HTML/H5P yang membentuk satu paket bab;
- aset pendukung seperti SVG, gambar, audio, video, stylesheet, dan data konfigurasi yang menjadi dependensi materi.

Pilihan tersebut bukan kebebasan teknis tanpa batas. Blueprint bab harus menyatakan fungsi pedagogis, sesi, interaksi, response/evidence, kondisi selesai, dependensi, dan format deliverable yang dibutuhkan. Jika bentuk artefak belum ditetapkan, pilihan format merupakan keputusan desain/produksi yang harus ditinjau dan dicatat; tool yang tersedia tidak boleh memaksakan bentuk pembelajaran.

**H5P Production bukan repository utama materi dan bukan Learning Engine.** Ia adalah tool/platform authoring, editing, packaging, validasi, dan/atau preview H5P yang dapat dipakai oleh proses produksi di `materi-les-cadas`. Hasil H5P yang telah diterima sebagai deliverable materi harus disimpan, diberi versi, dan ditelusuri dari repository `materi-les-cadas`.

**LES CADAS LMS adalah Learning Engine dan sistem operasional pembelajaran.** LMS mengelola identitas, enrollment, assignment, delivery, attempt, penyimpanan dan validasi evidence, mastery, routing, remediasi, resume, completion, serta pelaporan. LMS tidak menjadi authoring source of truth materi dan tidak mengambil alih fungsi blueprint.

### 1.1 Tiga sumber kebenaran yang berbeda

| Jenis kebenaran | Sumber kebenaran | Bukan sumber kebenaran |
|---|---|---|
| Kebenaran pedagogis dan isi materi | Blueprint, materi sumber/final, item, kunci, rubrik, feedback dan evidence specification di `materi-les-cadas` | H5P editor, LMS runtime, atau tampilan HTML sebagai penentu isi |
| Kebenaran artefak final | Versi artefak yang diterima dan direkam di `materi-les-cadas`, beserta manifest, hash, provenance dan hasil QA | Workspace sementara H5P Production, file lokal yang belum diserahkan, atau cache runtime LMS |
| Kebenaran operasional learner | LES CADAS LMS: assignment, attempt, response receipt, evidence record, mastery decision, progress dan completion | Browser, local storage, HTML, H5P, xAPI statement tanpa validasi server |

Ketiga sumber kebenaran tersebut saling terhubung melalui ID dan versi yang stabil, bukan dengan saling mengambil alih kewenangan.

## 2. Mandat masing-masing repository

### 2.1 `koenbroto25/materi-les-cadas` — Materi dan produksi final

**Peran yang diusulkan: PRODUCTION SOURCE OF TRUTH.**

Repository ini bertanggung jawab atas seluruh lifecycle konten, dari desain sampai deliverable final yang diterima.

**Ruang lingkup utama:**
1. Standar, acuan kurikulum/TKA, dan keputusan pedagogis.
2. Blueprint bab dan spesifikasi sesi.
3. Materi sumber, narasi final, worked examples, latihan, stimulus, kunci, rubrik, hint, feedback, remediasi, retest, dan transfer.
4. Definisi Skill ID, prerequisite ID, item ID, dependency, scoring, evidence, serta exit criteria dari sisi konten.
5. Keputusan format artefak per bab/sesi berdasarkan blueprint.
6. Authoring dan produksi HTML, H5P, aset media, serta paket pendukung.
7. QA isi, QA visual/interaksi, aksesibilitas artefak, validasi paket, pengujian kontrak konten, dan acceptance produksi.
8. Penyimpanan versi final dan seluruh provenance yang membuat artefak dapat direproduksi.
9. Release/withdrawal versi konten sebagai keputusan pemilik konten, dengan pemberitahuan kontrak versi kepada LMS.

Repository ini boleh menyimpan source project HTML dan source asset; file HTML hasil build; file `.h5p` final; source konfigurasi aktivitas; gambar, SVG, audio, video, stylesheet, serta data lokal sebagai dependensi artefak; manifest paket; test fixtures non-personal; hasil QA, changelog, checksum dan provenance.

Repository ini tidak mengambil alih implementasi runtime LMS, termasuk auth, learner identity, role, enrollment, database transaksi, penyimpanan attempt/evidence siswa, routing runtime, mastery service, privacy policy, atau infrastruktur delivery.

### 2.2 `koenbroto25/cadas-h5p-production` — Tooling H5P

**Peran yang diusulkan: AUTHORING TOOLCHAIN.**

Repository ini menyediakan tool dan platform untuk membantu authoring/produksi artefak H5P.

**Ruang lingkup utama:**
1. Integrasi dan runtime authoring Lumi/H5P.
2. Create, edit, save, reload, preview dan play H5P.
3. Pengelolaan library H5P yang dibutuhkan authoring dan playback.
4. Validasi struktur paket, dependency, metadata, file, ukuran dan integritas archive.
5. Pembuatan paket H5P dan proses ekspor/impor yang dapat direproduksi.
6. Tooling lokal/otomatisasi authoring, fixture, browser E2E, dan pengujian kompatibilitas.
7. Provenance upstream, versi library, dependency graph, lisensi dan notices.
8. Kontrak teknis output H5P, termasuk cara artefak dikirim kembali dan diverifikasi oleh repository materi.

**Yang bukan tanggung jawab repository ini:**
- menjadi tempat penyimpanan kanonis semua materi final Les Cadas;
- menentukan urutan pedagogis, Skill ID, kunci, rubrik, atau mastery bab;
- menentukan bahwa sebuah aktivitas H5P wajib dipakai hanya karena library tersedia;
- menjadi identity provider atau sistem attempt/mastery/progress siswa;
- menjadi sumber kebenaran status pembelajaran;
- menerbitkan konten learner-facing ke produksi LMS tanpa kontrak, acceptance, dan security gate;
- menyimpan data pribadi/attempt siswa sebagai sistem utama.

H5P Production adalah salah satu alat yang dapat dipilih. Materi yang lebih tepat dibuat sebagai HTML tidak perlu dipaksa menjadi H5P. Sebaliknya, apabila blueprint menetapkan interaksi yang sesuai dengan H5P, H5P Production dapat digunakan untuk membuat dan memvalidasi paketnya.

**Hasil kerja H5P Production:** source/tooling, paket H5P sementara atau hasil ekspor, bukti validasi teknis, dan metadata provenance. Setelah paket dipilih sebagai deliverable bab, file final dan catatan rilisnya harus masuk ke `materi-les-cadas`. Workspace H5P Production bukan pengganti arsip produksi materi.

### 2.3 `koenbroto25/les-cadas-lms` — Learning Engine dan delivery

**Peran yang diusulkan: LEARNING SYSTEM OF RECORD.**

LMS bertanggung jawab atas operasional pembelajaran dan interaksi dengan pengguna.

**Ruang lingkup utama:**
1. Autentikasi, identitas, role dan authorization.
2. Enrollment, kelas, assignment dan hak akses learner.
3. Registry/loader untuk manifest dan versi materi yang telah disetujui.
4. Orkestrasi sesi, prerequisite routing, unlock/lock dan resume.
5. Attempt lifecycle, penerimaan response dan pengelolaan retry.
6. Validasi, persistensi, dan audit evidence.
7. Evaluasi mastery berdasarkan rule/evidence/versi yang ditetapkan kontrak konten.
8. Remediasi, pemilihan retest path-aware, dan progress.
9. Completion sesi/bab, laporan murid/tutor/administrator, dan observability.
10. Keamanan, privasi, retensi, audit, reliability, dan operasional layanan.

**LMS mengonsumsi, bukan mengarang, kontrak konten.** LMS membaca manifest, Skill ID, session ID, item ID, scoring/evidence specification, exit criteria, artefak, versi, dan hash yang dipublikasikan repository materi. Engine menjalankan aturan operasional serta menyimpan keputusan dan bukti. Bila kontrak tidak valid atau artefak tidak cocok dengan manifest, LMS harus menolak/menahan aktivasi atau mengarahkan ke review sesuai kebijakan; jangan menebak atau memperbaiki makna pedagogis secara diam-diam.

### 2.4 Matriks pembagian kerja

| Aktivitas | Materi Les Cadas | H5P Production | LMS |
|---|---|---|---|
| Menentukan tujuan/urutan pedagogis | Pemilik | Tidak | Menjalankan |
| Blueprint bab dan sesi | Pemilik | Konsumsi kebutuhan teknis | Konsumsi kontrak |
| Kunci, rubrik, feedback, Skill ID | Pemilik | Tidak mengubah makna | Memvalidasi/menerapkan kontrak |
| Memilih HTML vs H5P | Menetapkan dari blueprint | Menyediakan kapabilitas H5P | Menyediakan delivery yang diterima |
| Membuat HTML materi | Pemilik | Tidak | Tidak; hanya integrasi/delivery |
| Membuat/mengedit file H5P | Menentukan spesifikasi dan acceptance konten | Tool utama | Tidak |
| Menyimpan artefak final dan versinya | Pemilik | Bukan arsip kanonis | Menyimpan referensi versi aktif |
| Validasi teknis paket H5P | Acceptance deliverable | Pemilik toolchain | Memvalidasi paket saat ingest |
| Assignment dan enrollment | Tidak | Tidak | Pemilik |
| Attempt dan response receipt | Menentukan field evidence konten | Menghasilkan interaksi H5P | Pemilik pencatatan |
| Mastery dan progress siswa | Menentukan kriteria/rubrik konten | Tidak | Pemilik keputusan runtime |
| xAPI/evidence adapter | Mendefinisikan kebutuhan konten | Menyediakan event dari aktivitas bila relevan | Memvalidasi, menghubungkan ke attempt, menyimpan |
| Keamanan learner/session | Memberi kebutuhan | Mengamankan authoring boundary; bukan learner authority | Pemilik runtime |
| Release artefak materi | Menyetujui isi/versi final | Menghasilkan paket yang diminta | Mengaktifkan versi approved sesuai kebijakan |

## 3. Prinsip desain format deliverable

### 3.1 Blueprint bab menentukan bentuk hasil

Blueprint bab harus mengidentifikasi, untuk setiap sesi/aktivitas: tujuan belajar dan Skill ID/Prerequisite ID; peran pedagogis; struktur konten dan urutan pengalaman; jenis respons dan cara menilainya; evidence dan field minimum; feedback; kondisi selesai; dependensi aset, media dan library; target aksesibilitas/perangkat; **format deliverable yang diusulkan/dipilih** (HTML, H5P, HTML+H5P, atau komposisi multi-artefak); alasan pemilihan dan acceptance criteria.

Jika format belum dapat diputuskan pada tahap blueprint, catat sebagai `FORMAT_PENDING`. Jangan menganggap format final sudah ditentukan hanya dari preferensi developer atau ketersediaan tool.

### 3.2 Panduan memilih format

| Kebutuhan pembelajaran | Bentuk yang dapat dipilih | Catatan |
|---|---|---|
| Penjelasan bertahap, visual naratif, video, worked example, checkpoint dan latihan yang saling berhubungan | HTML mandiri | Tepat ketika pengalaman perlu dikendalikan sebagai satu sesi utuh |
| Interaksi standar yang didukung library H5P dan cocok dengan response/evidence contract | H5P `.h5p` | Periksa library, scoring, event, aksesibilitas, ekspor dan kompatibilitas |
| Satu sesi naratif dengan satu atau beberapa interaksi terstruktur | HTML dengan komponen H5P | Batas komunikasi, persistence dan feedback harus jelas |
| Beberapa sesi dengan jalur dan dependency yang berbeda | Paket multi-artefak | Manifest harus memetakan setiap artefak ke Session ID dan versi |
| Interaksi khusus yang tidak didukung H5P atau memerlukan kontrol UI/logic khusus | HTML/komponen web khusus | Kebutuhan runtime dan keamanan menjadi bagian kontrak LMS |
| Video/visual sebagai pendukung sesi | Aset tertaut di HTML/H5P | Aset dan lisensinya harus ikut dipaketkan/ditelusuri |

Tabel ini adalah panduan, bukan kewajiban. Keputusan akhir harus cocok dengan blueprint bab dan kapabilitas platform yang benar-benar diuji.

### 3.3 Format bukan penentu otoritas

HTML atau H5P boleh mengatur presentasi dan interaksi dalam batas sesi. Artefak tidak boleh menjadi penentu final identitas learner, akses/assignment, official attempt state, server-accepted evidence, mastery, chapter completion, atau routing ke sesi lain.

Nilai atau event dari artefak adalah input yang harus dikaitkan dengan session/attempt/content version dan divalidasi LMS. Activity completion bukan otomatis mastery.

## 4. Siklus hidup satu bab: dari blueprint sampai learner

```mermaid
flowchart TD
  A[Materi sumber + acuan resmi] --> B[Blueprint bab]
  B --> C[Review, audit, revisi, approval]
  C --> D{Produksi bab diizinkan?}
  D -- Belum --> C
  D -- Ya --> E[Production plan per sesi/artefak]
  E --> F{Format deliverable}
  F -- HTML --> G[Authoring/build di materi-les-cadas]
  F -- H5P --> H[Authoring melalui H5P Production]
  F -- HTML + H5P --> I[HTML + paket H5P]
  F -- Multi-artefak --> J[Bangun setiap artefak sesuai manifest]
  H --> K[Ekspor paket + provenance]
  I --> K
  G --> L[QA konten, visual, interaksi, a11y, kontrak]
  J --> L
  K --> L
  L --> M{Production acceptance}
  M -- Gagal --> E
  M -- Lulus --> N[Simpan artefak final + manifest + hash di materi-les-cadas]
  N --> O[LMS ingest/validate versi konten]
  O --> P{Kontrak dan security valid?}
  P -- Tidak --> Q[Reject / hold / review]
  P -- Ya --> R[LMS assignment dan delivery]
  R --> S[HTML/H5P menyajikan sesi + mengeluarkan response]
  S --> T[LMS validasi attempt/evidence]
  T --> U[Mastery, routing, resume, report]
```

**Catatan:** kelulusan production acceptance tidak sama dengan LMS ingest acceptance, security acceptance, UAT, atau efektivitas empiris. Setiap gerbang mempunyai bukti dan pemilik yang berbeda.

### 4.1 Gerbang sebelum produksi

Sebuah blueprint tidak otomatis mengizinkan produksi. Sebelum artefak dibuat: versi blueprint dan sumber harus teridentifikasi; status review/audit/approval harus diperiksa; status produksi harus eksplisit; ketidakpastian yang memengaruhi spesifikasi diselesaikan atau ditandai; dan otorisasi produksi Owner harus tercatat sesuai governance yang berlaku.

Status blueprint SD-01 Pecahan Senilai yang diperiksa pada 3 Januari 2027 adalah `REVISED v2.6`, re-verifikasi independen atas revisi dan approval Owner masih pending, serta produksi dinyatakan `TERKUNCI`. Dokumen ini mencatat status referensi tersebut, bukan mengubahnya atau memberikan waiver baru.

### 4.2 Production plan

Setelah produksi diizinkan, buat production plan bab yang mencatat blueprint ID/version/SHA; daftar sesi dan deliverable; format tiap deliverable; lokasi source dan output; owner dan reviewer; aset/library/dependency; acceptance criteria dan test plan; manifest/evidence contract; status, blocker, dan keputusan yang dibutuhkan.

Production plan tidak boleh mengubah spesifikasi pedagogis tanpa revisi blueprint atau keputusan yang sesuai.

### 4.3 Production acceptance

Acceptance di repository materi sekurang-kurangnya memeriksa kesetiaan artefak pada blueprint; kebenaran isi/angka/jawaban/stimulus/feedback; kelengkapan sesi dan cabang; konsistensi ID/versi/evidence; seluruh interaksi dan feedback; pencegahan bocor kunci; tampilan/responsivitas/keyboard/fokus/kontras/alt text/zoom; dependensi dan lisensi; reproduksibilitas/provenance build; serta kecocokan manifest, hash dan hasil QA.

Acceptance ini tidak membuktikan database LMS, security origin, attempt persistence, xAPI ingestion, mastery runtime, atau UAT end-to-end telah lulus.

## 5. Kontrak artefak dan manifest lintas-repository

### 5.1 Identitas dan provenance minimum

| Field | Fungsi |
|---|---|
| `content_id` | Identitas materi/bab |
| `content_version` | Versi paket konten |
| `blueprint_id`, `blueprint_version` | Dokumen desain pengendali |
| `blueprint_sha` | Baseline blueprint yang dipakai |
| `material_source_ref` | Materi sumber |
| `subject_id`, `level` | Domain/jenjang |
| `session_id` | Sesi pedagogis |
| `activity_id` | Aktivitas yang ditampilkan |
| `artifact_id` | Identitas file/artefak |
| `artifact_type` | `html`, `h5p`, `asset`, atau tipe terkontrol lain |
| `artifact_path` | Lokasi artefak dalam paket/repository |
| `artifact_sha256` | Hash file artefak |
| `skill_ids`, `prerequisite_ids` | Konstruk yang relevan |
| `item_ids` | Item yang terdapat dalam artefak |
| `evidence_schema_version` | Versi kontrak evidence |
| `scoring/rubric_ref` | Referensi scoring/rubrik konten |
| `dependency_refs` | Aset dan library yang dibutuhkan |
| `accessibility_status` | Status pengujian aksesibilitas |
| `qa_status` | Status QA konten/artefak |
| `approval_ref` | Referensi keputusan/approval yang relevan |
| `release_status` | Draft, candidate, approved, released, withdrawn, dan status terkontrol lain |

Nama/format manifest final merupakan keputusan teknis lintas-repo yang masih perlu disepakati; tabel ini bukan JSON schema yang sudah disetujui.

### 5.2 Manifest paket bab

Manifest harus menghubungkan blueprint ke artefak konkret: sesi wajib/kondisional; entry/exit condition; daftar deliverable dan format; urutan artefak; item/Skill ID/Prerequisite ID; referensi kunci, rubrik, scoring dan error code; response/evidence contract; dependency aset/library dan checksum; versi/hash tiap artefak; status review, QA, approval dan release.

Manifest harus dapat menunjukkan apakah sebuah sesi direalisasikan sebagai satu HTML, satu H5P, HTML dengan embedded H5P, atau lebih dari satu artefak. Jangan menyamakan satu Session ID dengan satu file secara otomatis.

### 5.3 Versi dan perubahan

1. Blueprint, konten, item, artefak, manifest, evidence schema, dan mastery rule mempunyai versi atau referensi versi yang dapat ditelusuri.
2. Mengganti artefak setelah release menghasilkan content version baru; jangan menimpa file yang sedang direferensikan attempt aktif tanpa kebijakan versi yang jelas.
3. Hasil H5P yang diekspor harus memiliki hash dan provenance H5P Production/library graph.
4. Hash membuktikan integritas byte, bukan kebenaran isi atau kelulusan acceptance.
5. Rollback/withdrawal mempertahankan jejak versi lama dan mengatur assignment/attempt aktif melalui kebijakan LMS.
6. Perubahan pedagogis kembali ke blueprint dan melalui review/approval, bukan hanya edit langsung pada HTML/H5P.

## 6. Hubungan teknis H5P Production dan Materi Les Cadas

### 6.1 Alur authoring

1. Tim materi menyiapkan spesifikasi aktivitas H5P dalam blueprint/production plan.
2. Spesifikasi menentukan konten, pertanyaan, opsi, kunci, feedback, perilaku, Skill ID, response/evidence, dan acceptance.
3. Authoring dilakukan melalui H5P Production atau tool authoring lain yang disetujui.
4. H5P Production memvalidasi library, dependency closure, struktur archive, file path, metadata, ukuran, checksum, dan kemampuan editor/player yang benar-benar didukung.
5. Paket diekspor sebagai `.h5p`, diberi hash, versi toolchain, library graph, dan provenance.
6. Tim materi melakukan review pedagogis dan production acceptance terhadap paket aktual.
7. Paket yang diterima disimpan sebagai artefak final di repository materi beserta metadata dan catatan uji.
8. LMS mengonsumsi paket versi tertentu setelah ingest validation, security gate, dan acceptance LMS terpenuhi.

### 6.2 Create/Edit/Save/Reload/Preview/Play

Keberhasilan toolchain H5P tidak boleh dinyatakan hanya karena editor terbuka. Bukti browser authoring accepted harus mencakup create content type; mengisi seluruh field wajib; mengisi opsi dan jawaban benar; save dan respons save aktual; reload pada content ID yang sama; verifikasi pertanyaan/opsi/kunci/metadata; preview/play; uji respons benar/salah dan feedback; pemeriksaan console/network; serta validasi paket hasil ekspor.

### 6.3 Batas H5P dan xAPI

- H5P adalah format/adapter aktivitas, bukan Learning Engine.
- H5P completion atau score tidak otomatis sama dengan mastery.
- xAPI adalah sumber event/statement, bukan sumber kebenaran progres.
- LMS harus mengikat event ke learner, enrollment, attempt, activity, content version, item, verb, result, waktu dan konteks yang sah; event invalid, replay, duplicate, out-of-order atau di luar ownership harus ditangani sesuai aturan integritas.
- Kebutuhan evidence berasal dari blueprint dan kontrak LMS yang disetujui, bukan penambahan event tanpa tujuan.
- Jika library H5P tidak dapat mengeluarkan evidence yang diwajibkan, evaluasi HTML/custom interaction atau perubahan desain yang direview; jangan mengarang evidence yang tidak terobservasi.

### 6.4 Isolasi dan keamanan learner-facing

Paket H5P learner-facing hanya boleh diaktifkan setelah batas origin dan security acceptance disetujui. Authoring tool, editor, preview internal, dan learner playback memiliki threat model berbeda.

Sebelum isolated learner delivery diterima, gunakan kebijakan fail-closed yang berlaku. Jangan mematikan isolasi demi menampilkan paket; menaruh editor/admin authoring pada authenticated LMS origin; mempercayai grant/token dari client tanpa validasi server; menganggap test lokal/synthetic fixture sebagai production security acceptance; atau mengganti delivery path LMS ke Lumi/H5P runtime tanpa kontrak dan keputusan perubahan arsitektur eksplisit.

## 7. Hubungan LMS dan artefak materi

### 7.1 LMS sebagai orchestrator

LMS membaca manifest yang disetujui; memverifikasi versi dan integritas artefak; membuat assignment/enrollment; menentukan sesi yang boleh diakses; menyediakan konteks session/attempt; menerima respons/evidence; memvalidasi dan menyimpan evidence; menerapkan mastery rule; memulihkan progress/resume; menentukan assignment remediasi/retest berdasarkan gap terkonfirmasi; serta merekam report dan audit trail.

LMS tidak boleh mengubah tujuan/urutan pedagogis tanpa revisi sumber; menciptakan item/kunci/feedback untuk mengisi konten hilang; menafsirkan skor H5P sebagai mastery universal; membuka sesi berdasarkan flag `passed=true` dari browser; atau mengubah/menimpa artefak final dalam repository materi.

### 7.2 Artefak sebagai presentation/activity layer

HTML/H5P menampilkan pengalaman yang disetujui, mengumpulkan respons yang ditentukan, melakukan validasi lokal untuk UX, memberi feedback konten, mengeluarkan evidence/event yang dapat diamati, dan melaporkan status aktivitas tanpa mengklaim status resmi bab/learner.

Jika sesi memerlukan data server, artefak meminta layanan LMS melalui kontrak aman. Tidak ada kredensial rahasia, data lintas learner, atau keputusan mastery yang dipercayakan kepada client.

### 7.3 Completion yang harus terpisah

| Konsep | Pemilik definisi | Sistem pencatat resmi |
|---|---|---|
| Aktivitas terlihat/dimulai | Konten/aktivitas | LMS berdasarkan event valid |
| Activity completion | Blueprint/definisi aktivitas | LMS |
| Attempt submitted | Aturan attempt + artefak response | LMS |
| Evidence accepted | Evidence contract | LMS |
| Skill mastery | Kriteria konten + mastery rule version | LMS |
| Session completion | Blueprint | LMS |
| Chapter completion | Blueprint + kebijakan produk | LMS |
| Teacher review | Rubrik dan alur tutor | LMS |

## 8. Alur perubahan dan release lintas-repository

### 8.1 Urutan normal

1. Perubahan pedagogis dimulai di `materi-les-cadas`.
2. Jika membutuhkan kapabilitas authoring H5P yang belum tersedia, buat usulan kebutuhan/tooling untuk `cadas-h5p-production`; jangan menaruh logika pedagogis ke toolchain.
3. Jika membutuhkan kapabilitas runtime atau perubahan kontrak LMS, tulis sebagai proposal di repository LMS dan minta approval sesuai governance.
4. Perubahan tooling/engine diuji terpisah dan mengembalikan bukti kompatibilitas.
5. Materi memproduksi/meninjau artefak aktual dan menyimpan final release.
6. LMS mengonsumsi versi konten berdasarkan manifest dan melakukan acceptance ingest/runtime.
7. UAT learner/tutor dan release produk dilakukan setelah acceptance security dan operational terpenuhi.

### 8.2 Ketika kontrak berubah

Perubahan format manifest, field wajib, response/evidence schema, identitas versi konten/item, event/xAPI mapping, ingest/publish, learner delivery H5P, authentication/origin boundary, mastery rule versioning atau attempt lifecycle memerlukan koordinasi lintas-repo dan approval relevan.

Tidak boleh ada perubahan kontrak hanya pada satu sisi lalu menganggap sisi lain kompatibel. Perubahan harus mencatat contract version, backward-compatibility/migration plan, test evidence, rollout/rollback, dan keputusan Owner.

### 8.3 Release/withdrawal

Repository materi menerbitkan artefak dan metadata versi final. LMS memutuskan kapan versi tersebut diaktifkan untuk cohort/assignment sesuai kebijakan. Versi materi baru tidak otomatis mengubah attempt yang sedang berjalan. Withdrawal harus memiliki alasan, dampak, pengganti (bila ada), dan instruksi penanganan assignment aktif.

## 9. Tahapan implementasi yang disarankan

Urutan ini adalah proposal tingkat tinggi, bukan status pekerjaan yang telah disetujui atau izin implementasi.

| Tahap | Fokus | Hasil yang perlu dibuktikan |
|---|---|---|
| G0 — Governance | Review dan approval dokumen tiga repo serta keputusan tanggung jawab | Owner menyetujui source of truth, boundaries, approval gates |
| G1 — Content production baseline | Tetapkan struktur bab, production plan, manifest minimum, QA dan release di repo materi | Satu bab memiliki blueprint yang sah, production authorization, source dan output berversi |
| G2 — HTML vertical slice | Produksi satu sesi/bab berbentuk HTML sesuai blueprint | Build/review/response/evidence contract dan artefak final dapat direproduksi |
| G3 — LMS content ingest | Implementasikan pembacaan manifest dan validasi satu paket HTML | Assignment sampai response/evidence/mastery dapat diuji end-to-end |
| G4 — H5P toolchain completion | Buktikan authoring paket H5P nyata Create→Save→Reload→Play dan ekspor | Paket H5P dapat dibuat, diekspor, divalidasi dan disimpan sebagai deliverable materi |
| G5 — H5P LMS adapter | Integrasi paket H5P ke delivery LMS melalui contract/security gate | Ingest, isolation, event validation, attempt binding, feedback dan report |
| G6 — Multi-format chapter | Dukung bab dengan HTML, H5P, atau kombinasi berdasarkan manifest | Satu bab dapat menggabungkan format tanpa kehilangan traceability dan evidence |
| G7 — Production/UAT | Security, accessibility, recovery, performance, tutor/learner UAT dan release | Semua acceptance spesifik telah lulus dan keputusan release tercatat |

**Prinsip prioritas:** buktikan satu vertical slice pembelajaran dengan format paling sederhana yang cocok (HTML dapat menjadi pilihan awal), dari artefak final repository materi sampai evidence dan mastery LMS. H5P dikembangkan sebagai jalur format/tool tambahan, bukan prasyarat yang menahan seluruh produksi materi. Pilihan ini tidak mewajibkan semua bab memakai HTML.

## 10. Status awal berdasarkan pemeriksaan 3 Januari 2027

Status berikut adalah snapshot pemeriksaan dokumen dan CI pada saat penyusunan, bukan deklarasi status permanen. Periksa ulang HEAD dan bukti sebelum mengambil tindakan.

### 10.1 Repository materi

- [materi-les-cadas](https://github.com/koenbroto25/materi-les-cadas)
- Peran yang diusulkan: pusat produksi dan arsip materi final.
- Acuan: `project-rules.md`, master blueprint universal/domain, audit reference, materi sumber dan blueprint bab.
- Referensi yang diperiksa: [Blueprint 1.1 Pecahan Senilai](https://github.com/koenbroto25/materi-les-cadas/blob/main/materi%20matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md).
- Status referensi SD-01 pada file yang diperiksa: v2.6 revised; re-verifikasi independen atas revisi dan approval Owner masih pending; produksi terkunci.
- Blueprint tersebut memetakan S00/SP sebagai HTML mandiri dan S01 sebagai satu Full HTML; H5P dapat menjadi komponen internal. Blueprint juga menyatakan H5P Question Set bukan kontrak wajib dan bentuk aktivitas diputuskan saat produksi setelah kemampuan platform/library diverifikasi. Ini mendukung pemilihan format per bab.

### 10.2 H5P Production

- [cadas-h5p-production](https://github.com/koenbroto25/cadas-h5p-production)
- Peran yang diusulkan: authoring/build/validation toolchain H5P.
- Snapshot bukti yang diperiksa: asset acquisition dan real Lumi HTTP synthetic PoC memiliki bukti lulus pada job yang dicatat; browser authoring/play masih gagal pada gate Create/Edit/Save/Reload/Preview/Play. Workflow persistence masih terbuka, isolated learner security belum diterima, legal/license review belum selesai, dan final acceptance belum dimulai.
- Implikasi: toolchain belum boleh dianggap siap sebagai jalur produksi H5P end-to-end. Kegagalan acceptance toolchain tidak menghalangi authoring HTML di repository materi, sepanjang kontrak LMS yang dipakai telah disepakati dan diuji.

### 10.3 LMS

- [les-cadas-lms](https://github.com/koenbroto25/les-cadas-lms)
- Rekomendasi: [lms-recommendation.md](https://github.com/koenbroto25/les-cadas-lms/blob/main/lms-recommendation.md), DRAFT v1.0 tanggal 2 Januari 2027.
- Peran yang diusulkan: Learning Engine dan sistem operasional.
- Rekomendasi memisahkan konten/blueprint dari runtime, menyatakan LMS sebagai source of truth attempt/evidence/mastery/progress, dan memerlukan manifest versi serta evidence contract.
- CI #1532 pada baseline yang diperiksa tidak lulus penuh: job Windows sukses, tetapi job Ubuntu gagal pada H5P browser playback/xAPI forwarding test dengan mock API; production build pada job tersebut tidak berjalan setelah kegagalan.
- Implikasi: rekomendasi adalah design input, bukan bukti seluruh LMS telah mengimplementasikan kontrak atau menerima paket materi final.

### 10.4 Status lintas-repo

| Area | Penilaian snapshot | Status |
|---|---|---|
| Pembagian tanggung jawab konseptual | Tiga repo dapat saling melengkapi tanpa menyatukan ownership | Directionally aligned |
| Repo materi sebagai produksi final | Diusulkan dan perlu diselaraskan secara eksplisit dengan `project-rules.md` | Owner review required |
| Blueprint per bab | Referensi SD-01 memberi contoh spesifikasi pedagogis/artefak yang rinci | Perlu cek status blueprint satu per satu |
| Pilihan HTML/H5P | Didukung pola artefak SD-01; keputusan harus per bab | Production plan per format diperlukan |
| H5P authoring E2E | Browser acceptance belum lulus pada snapshot | Not accepted |
| LMS end-to-end | Recommendation draft; CI/vertical slice masih memiliki gap | Not proven |
| Manifest lintas-repo | Semantik sudah direkomendasikan, format/schema final belum disepakati | Contract proposal |
| Learner H5P isolation | Security gate belum diterima | Blocked / fail closed |
| Production release | Acceptance lintas sistem belum lengkap | Not release-ready |

## 11. Guardrails dan larangan

1. **Branch:** gunakan `main` saja untuk ketiga repository. Jangan membuat branch.
2. **No silent scope transfer:** jangan memindahkan tanggung jawab LMS ke repo materi atau menjadikan H5P Production pemilik semua materi.
3. **No automatic approval:** dokumen ini, rekomendasi LMS, atau keberadaan blueprint tidak memberi izin produksi, migration, provisioning atau deployment.
4. **Database:** jangan melakukan Production DB write, schema change, migration, RLS change atau destructive action tanpa izin eksplisit.
5. **Cloud:** jangan deploy Vercel, mengubah domain/DNS/TLS, provisioning storage/worker atau secret tanpa izin eksplisit.
6. **H5P isolation:** learner playback harus fail-closed sampai isolated-origin security acceptance lulus.
7. **No false PASS:** jangan klaim CI, browser E2E, production acceptance, UAT, security, accessibility atau empirical validation lulus tanpa evidence pada SHA dan scope yang tepat.
8. **No synthetic-to-production leap:** local fixture, synthetic identity dan temporary filesystem hanya membuktikan scope test tersebut.
9. **No forced format:** jangan mengubah semua materi menjadi H5P atau semua menjadi HTML. Blueprint bab dan kebutuhan belajar yang memutuskan.
10. **No learner data in content repo:** repository materi hanya memakai fixtures non-personal; data murid/attempt/evidence nyata dikelola LMS sesuai privacy governance.
11. **No artifact authority:** jangan mempercayai `passed=true`, `mastery=true`, skor atau xAPI dari client tanpa validasi LMS.
12. **No genuine export request prematurely:** jangan meminta ekspor Lumi nyata dari Owner sebelum Tutor UX/dashboard siap dan ada permintaan eksplisit yang mengubah guardrail ini.

## 12. Keputusan Owner yang diperlukan sebelum finalisasi

Dokumen ini sengaja belum mengubah repository rules atau mengesahkan implementasi. Review Owner diperlukan untuk menetapkan:
1. Apakah `materi-les-cadas` menjadi **repository produksi dan arsip kanonis seluruh materi final**, bukan hanya repository authoring konten/blueprint.
2. Apakah `cadas-h5p-production` ditegaskan sebagai toolchain H5P yang hasil finalnya diserahkan dan disimpan di `materi-les-cadas`.
3. Apakah format deliverable ditentukan per blueprint bab, sehingga HTML, H5P, HTML+H5P, dan multi-artefak diperbolehkan jika spesifikasi dan acceptance memadai.
4. Apakah dokumen ini menjadi dasar untuk merevisi `project-rules.md` dan menyelaraskan `lms-recommendation.md` serta roadmap tiga repo.
5. Penamaan/lokasi manifest kanonis, contract version, dan aturan release lintas repo.
6. Gerbang approval: pemisahan antara blueprint approval, production authorization, production acceptance, LMS ingest/security acceptance, UAT, dan release approval.

Sampai keputusan tersebut diberikan: dokumen tetap DRAFT; tidak ada file lain yang otomatis berubah; tidak ada implementasi lintas-repository yang diotorisasi; dan blueprint bab tetap tunduk pada status approval serta production lock yang tertulis pada versinya.

## 13. Perubahan dan review dokumen

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1 | 3 Januari 2027 | Draft awal tata kelola tiga repo; menetapkan repository materi sebagai pusat produksi final, H5P Production sebagai toolchain H5P, LMS sebagai Learning Engine; menetapkan format deliverable per blueprint bab. | DRAFT — Owner review pending |

### Checklist review

- [ ] Owner menyetujui arah repository materi sebagai produksi final.
- [ ] Owner menyetujui batas peran H5P Production sebagai tool.
- [ ] Owner menyetujui batas peran LMS sebagai Learning Engine.
- [ ] Format deliverable per bab disetujui.
- [ ] Kontrak manifest dan versi disetujui atau ditugaskan untuk desain lanjutan.
- [ ] `project-rules.md` diselaraskan setelah keputusan.
- [ ] `lms-recommendation.md` diselaraskan setelah keputusan.
- [ ] Roadmap masing-masing repo diperbarui setelah keputusan dan perubahan yang benar-benar dilakukan.

**Status akhir dokumen: DRAFT — belum memperoleh approval Owner.**
