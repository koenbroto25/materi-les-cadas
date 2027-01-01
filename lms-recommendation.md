# LMS Recommendation — Orkestrasi Pembelajaran Adaptif

- Repository: koenbroto25/materi-les-cadas
- Dokumen induk: master-blueprint.md
- Blueprint pilot: materi matematika/sd/materi-final/01-pecahan-senilai/blueprint.md
- Status: RECOMMENDATION / DESIGN INPUT — bukan persetujuan implementasi atau deployment.
- Pembaruan: 1 Januari 2027 — kontrak kanonis sesi, routing, evidence, dan accessibility acceptance diselaraskan dengan blueprint Pecahan Senilai v0.4.

## 1. Tujuan

LMS Cadas harus menjadi Learning Orchestrator. HTML/H5P menjalankan satu sesi pedagogis; LMS mengatur hubungan antar-sesi, routing, progress, attempts, mastery, remediasi, dan pelaporan.

Setiap bab dimulai dengan Sesi 0 — Pretest, satu HTML mandiri. LMS menerima evidence per kompetensi dan menentukan jalur. Murid yang lulus prasyarat melewati sesi prasyarat dan langsung masuk Full HTML inti. Murid yang belum siap diarahkan ke satu atau dua HTML prasyarat sesuai gap. Semua murid tetap wajib menyelesaikan Full HTML inti.

## 2. Prinsip arsitektur

1. LMS owns orchestration; HTML tidak menentukan perjalanan lintas-sesi.
2. Setiap artefak adalah unit sesi dengan tujuan dan kondisi selesai yang jelas.
3. Routing berbasis evidence per Skill ID, bukan nilai total saja.
4. Full HTML sesi inti wajib bagi semua murid.
5. Lazy loading: muat hanya artefak dan aset yang diperlukan.
6. Progress dapat dilanjutkan setelah refresh, keluar, atau gangguan jaringan.
7. Evidence historis tidak ditimpa; setiap attempt disimpan.
8. Keputusan mastery dibuat server-side oleh LMS.
9. Setiap evidence terikat ke versi bab, sesi, artefak, dan rubrik.
10. Optimasi teknis tidak boleh memecah kesinambungan pedagogi dalam Full HTML inti.

## 3. Komponen LMS yang diperlukan

### 3.1 Chapter Session Registry
Menyimpan chapter_id/version, session_id, nama, artifact_type (HTML/H5P), artifact reference/version, session_role (pretest, prerequisite, core, practice, final_test, remediation, retest), required/conditional, Skill ID, dependensi, aturan unlock, routing outcome, dan status publikasi.

Harus mendukung banyak sesi latihan, 1–2 sesi prasyarat untuk rancangan pilot, serta aktivitas tambahan yang ditetapkan guru tanpa mengubah mesin routing inti.

### 3.2 Adaptive Routing Engine
Tanggung jawab:
- membaca evidence pretest;
- mengevaluasi hasil per Skill ID berdasarkan kriteria blueprint;
- melewati seluruh sesi prasyarat bila semua prasyarat kritis terpenuhi;
- memilih hanya sesi prasyarat yang relevan bila ada gap;
- membuka Full HTML inti setelah syarat prasyarat terpenuhi;
- memastikan Full HTML inti wajib untuk semua murid;
- mengevaluasi evidence sesi dan memilih langkah berikutnya;
- mencegah infinite loop dan mencatat alasan keputusan.

Routing harus deterministik, dapat diaudit, dan dapat dijelaskan kepada guru. AI generatif tidak boleh menjadi penentu tunggal kelulusan atau routing.

### 3.3 Progress and Attempt Service
Mencatat status sesi (locked, available, in_progress, submitted, passed, needs_support, completed), attempt_id/number, waktu, checkpoint resume, evidence, bantuan/hint yang digunakan, serta versi artefak/rubrik. Attempt baru membuat record baru dan tidak menimpa riwayat.

### 3.4 Competency and Mastery Service
Status kompetensi yang disarankan: not_assessed, insufficient_evidence, developing, demonstrated, mastered, needs_review.

Pisahkan kelulusan sesi, penguasaan skill, dan penyelesaian bab. HTML tidak boleh menetapkan mastery final secara sepihak. LMS menetapkan mastery berdasarkan aturan dan evidence yang disetujui blueprint.

### 3.5 Teacher Assignment Service
Guru dapat menyisipkan latihan tambahan di antara sesi wajib untuk kelas, kelompok, atau individu; aktivitas dapat required atau recommended. Aktivitas tambahan harus tercatat terpisah dan tidak boleh merusak urutan pretest → prasyarat bila diperlukan → inti → latihan → final test.

## 4. Session Manifest contract

Manifest adalah kontrak terstruktur antara blueprint dan LMS. Minimal memuat:
- chapter_id dan chapter_version;
- session_id dan display_name;
- role dan artifact_type;
- artifact_ref serta artifact_version;
- required/conditional;
- target Skill ID dan prerequisite conditions;
- unlock condition dan completion condition;
- next/routing outcomes;
- rubric_version dan status publikasi.

Contoh konseptual:

~~~json
{
  "chapter_id": "SD-01",
  "sessions": [
    {"session_id":"S00","role":"pretest","artifact_type":"html","required":true},
    {"session_id":"SP1","role":"prerequisite","artifact_type":"html","required":"conditional"},
    {"session_id":"SP2","role":"prerequisite","artifact_type":"html","required":"conditional"},
    {"session_id":"S01","role":"core","artifact_type":"html","required":true},
    {"session_id":"S-FINAL","role":"final_test","artifact_type":"html","required":true}
  ]
}
~~~

Contoh ini bukan schema final. Implementasi harus menetapkan JSON Schema, validasi, versioning, dan aturan migrasi.

## 5. Aturan routing

### Setelah pretest
1. Validasi kelengkapan dan integritas evidence.
2. Petakan butir ke Skill ID.
3. Evaluasi setiap prasyarat berdasarkan kriteria blueprint.
4. Semua prasyarat kritis terpenuhi → lewati SP1/SP2 dan buka S01.
5. Ada gap → pilih sesi prasyarat yang menargetkan gap itu saja.
6. Setelah sesi prasyarat, evaluasi evidence baru.
7. Jika gagal berulang, berikan dukungan alternatif/guru; jangan membuat loop tanpa batas.

### Setelah Full HTML inti
S01 wajib untuk semua murid. Sesi ini harus menyelesaikan pembelajaran inti: konsep, video/narasi, checkpoint, metode tiga langkah, dan praktik terbimbing. Selesai S01 tidak otomatis berarti bab selesai.

### Final test dan remediasi
Final test menggunakan butir baru. Kegagalan dipetakan per Skill ID/error code. Remediasi hanya menargetkan gap yang ditemukan. Retest menggunakan butir paralel. Riwayat attempt dipertahankan.

## 6. Kontrak integrasi HTML/H5P

Launch context dari LMS minimal memuat learner/session attempt reference, chapter_id, session_id, manifest_version, artifact_version, target Skill ID, locale, dan token sesi berumur pendek dengan scope terbatas.

Evidence/event dari artefak minimal memuat event_id, session/attempt reference, skill_id, activity_id, response atau ringkasan respons, correctness/score bila tersedia, error_code, hint/support usage, step status, artifact_version, rubric_version, timestamp, dan completion state.

Keamanan:
- validasi learner/session ownership server-side;
- jangan percaya learner_id atau role dari payload client;
- token launch berumur pendek dan scope terbatas;
- schema dan ukuran payload divalidasi;
- event_id/idempotency mencegah duplikasi;
- rate limit endpoint;
- sanitasi teks bebas;
- H5P/xAPI diperlakukan sebagai evidence, bukan otoritas mastery.

## 7. Kinerja, reliabilitas, dan aksesibilitas

- Muat manifest ringan saat bab dibuka; unduh artefak saat sesi dimulai.
- Video/aset besar dimuat sesuai kebutuhan; gunakan poster dan strategi streaming/progressive loading.
- Cache aset immutable berdasarkan versi/hash.
- Pantau ukuran bundle, waktu sampai interaksi pertama, load failure, dan error rate.
- Simpan checkpoint pada transisi penting; pulihkan setelah refresh/disconnect.
- Cegah submit ganda saat jaringan pulih.
- Mobile-first, ramah perangkat low-end, keyboard accessible, target sentuh memadai, tidak bergantung pada warna, dan hormati reduced motion.
- Sediakan fallback ketika media gagal dimuat.

## 8. Dashboard

### Murid
Tampilkan sesi aktif, alasan routing dengan bahasa ramah, progres per kompetensi, aktivitas wajib/tambahan, tombol lanjutkan, status sinkronisasi, dan ringkasan hal yang sudah dikuasai.

### Guru
Tampilkan profil kesiapan kelas per kompetensi, murid yang langsung masuk jalur inti, murid yang memerlukan SP1/SP2 beserta alasan, pola kesalahan, status sesi, assignment tambahan, dan rekomendasi tindak lanjut yang dapat ditinjau guru. Hindari ranking publik dan stigma.

## 9. Auditability dan observability

Catat keputusan routing beserta evidence, rule/threshold, dan versi manifest; perubahan mastery; attempt; event ditolak/duplikat; kegagalan launch/load/sinkronisasi; durasi load; serta completion funnel per jalur.

Guru/admin harus dapat menjawab mengapa murid diarahkan ke sesi tertentu, evidence apa yang dipakai, dan versi aturan yang berlaku.

## 10. Acceptance criteria

### Routing
- [ ] Semua murid wajib menyelesaikan S00.
- [ ] Murid yang lulus semua prasyarat kritis langsung ke S01.
- [ ] Murid yang lulus tidak dipaksa menjalani SP1/SP2.
- [ ] Murid yang belum siap hanya menerima sesi prasyarat relevan.
- [ ] Semua murid wajib menyelesaikan S01.
- [ ] Routing dapat direproduksi dari evidence dan versi aturan.
- [ ] Tidak ada infinite loop.

### Orkestrasi dan evidence
- [ ] Manifest divalidasi sebelum dipublikasikan.
- [ ] Dependensi sesi menentukan locked/available/completed.
- [ ] HTML/H5P berjalan sebagai unit sesi mandiri.
- [ ] Aktivitas tambahan guru tidak merusak jalur wajib.
- [ ] Evidence terkait Skill ID, Session ID, Activity ID, attempt, artifact version, dan rubric version.
- [ ] Attempt historis tidak ditimpa dan event duplikat idempotent.
- [ ] HTML tidak menetapkan mastery final sendiri.
- [ ] Retest menggunakan butir paralel.

### Kinerja dan keamanan
- [ ] Hanya artefak yang diperlukan yang dimuat.
- [ ] Aset besar tidak dimuat sebelum diperlukan.
- [ ] Resume bekerja setelah refresh/disconnect.
- [ ] Ukuran bundle dan waktu load dipantau.
- [ ] Launch token dan ownership tervalidasi server-side.
- [ ] Payload dibatasi dan divalidasi.
- [ ] Audit trail keputusan routing tersedia.

## 11. Urutan implementasi yang direkomendasikan

1. P0 — Session Registry, ID, manifest schema, status sesi, versioning.
2. P1 — Pretest launch/evidence pipeline.
3. P2 — Adaptive Routing Engine per Skill ID.
4. P3 — Core session orchestration dan kewajiban S01.
5. P4 — Resume, lazy loading, reliability, dan performance measurement.
6. P5 — HTML/H5P integration dan evidence validation.
7. P6 — Final test, remediation, retest.
8. P7 — Teacher assignment dan analytics.

Urutan ini adalah rekomendasi dependensi, bukan izin deploy, migration, atau cloud provisioning.

## 12. Status dan batas klaim

Dokumen ini adalah rekomendasi desain, bukan klaim bahwa fitur sudah tersedia, diuji, atau diterapkan. Sebelum implementasi, audit arsitektur LMS aktual, API, database, autentikasi, H5P runtime, dan performa. Tidak ada deployment, migration, atau cloud provisioning yang diizinkan oleh dokumen ini.

---

## Riwayat revisi
- 0.1 — 31 Desember 2026: rekomendasi awal orkestrasi LMS untuk pretest mandiri, adaptive routing, modular sessions, Full HTML inti wajib, evidence/mastery, lazy loading, resume, keamanan, dan acceptance criteria.

## 13. Konsolidasi kontrak setelah audit blueprint 1 Januari 2027

Ketentuan ini menyelaraskan rekomendasi LMS dengan spesifikasi kanonis pada blueprint bab. Bila contoh lama bertentangan, gunakan bagian ini.

### 13.1 Identitas sesi kanonis
Untuk pilot Pecahan Senilai gunakan S00, SP1, SP2, S01, S02, S-FINAL, S-REMED, dan S-RETEST. S-TRANSFER adalah segmen wajib di dalam S-FINAL (bukan sesi mandiri kecuali manifest versi mendatang menetapkannya). S03–S09 lama adalah segmen internal S01, bukan sesi mandiri. LMS membaca manifest dan tidak mengandalkan urutan hardcoded di HTML.

### 13.2 Kontrak routing
1. S00 wajib untuk bab ini.
2. Evaluasi evidence per Prerequisite ID/Skill ID; insufficient_evidence memicu probe/review, bukan auto-pass.
3. Gap makna/notasi → SP1; gap perkalian/pembagian → SP2; dua gap → SP1 lalu SP2.
4. Setelah prasyarat kritis terpenuhi, S01 dibuka.
5. S01 wajib untuk semua murid.
6. S02 dan aktivitas tambahan mengikuti blueprint/assignment.
7. S-FINAL wajib. Gap membuka S-REMED dan S-RETEST paralel.
8. Setelah dua siklus remediasi tanpa kemajuan, tandai needs_review dan tawarkan dukungan guru; jangan loop tanpa batas.

### 13.3 Session Manifest — schema konseptual minimum
Setiap sesi memerlukan chapter_id, chapter_version, session_id, session_role, artifact_type, artifact_ref, artifact_version, required, conditional, dependencies, unlock_rule, skill_ids, prerequisite_ids, activity_ids, completion_rule, routing_outcomes, rubric_version, manifest_version, dan publication_state. Manifest divalidasi sebelum publish. Ini bukan JSON Schema final; implementasi tetap memerlukan schema formal, versioning, dan validasi.

### 13.4 Event dan evidence
Setiap event memiliki event_id/idempotency key, session/attempt/activity reference, skill_id, artifact/rubric version, response atau response_ref, correctness/score bila relevan, error_code, hint_count, step_status, timestamp, dan completion_state. Server memverifikasi ownership dan token; jangan percaya learner_id atau role dari payload client. Retry membuat attempt baru dan tidak menimpa histori.

### 13.5 Aksesibilitas dan perlindungan murid
Acceptance mencakup keyboard/focus, label dan heading semantik, kontras, teks alternatif, caption/transkrip, non-color cues, reduced motion, alternatif drag/tap, layar kecil/zoom, serta state error/offline/sync. Data murid diminimalkan, tujuan penggunaan dijelaskan, akses dibatasi, retensi/penghapusan ditetapkan, dan AI bukan satu-satunya penentu keputusan berdampak tinggi.

### 13.6 Batas klaim
Ini tetap rekomendasi desain. Belum ada implementasi routing, manifest schema, API, database, H5P runtime, atau accessibility yang diuji/diubah. Tidak ada migration, provisioning, atau deployment yang diizinkan.


## 14. Mathematical Performance Analytics (MPA) — rekomendasi LMS

**Status:** DESIGN INPUT. Belum diimplementasikan, belum diuji pada runtime LMS, dan bukan izin migration/deployment.

MPA adalah analitik diagnostik Matematika untuk membantu guru memetakan kemampuan dari evidence pengerjaan item. MPA bukan stopwatch kompetisi, bukan nilai kemampuan tunggal, dan bukan pengganti keputusan pedagogis guru.

### 14.1 Pemisahan otoritas

| Field | Sumber otoritatif | Dapat diubah siswa |
|---|---|---|
| item_difficulty | Item bank/blueprint disetujui | Tidak |
| cognitive_level | Pemetaan item ke kerangka TKA | Tidak |
| target_time_sec | Profil item oleh penyusun sesuai acuan-tka-mat.md | Tidak |
| actual_time_ms | Event runtime tervalidasi LMS | Tidak |
| is_correct/score | Evaluator/rubrik berversi | Tidak |
| process/strategy evidence | Respons/aktivitas yang dinilai dengan rubrik | Evidence berasal dari siswa; penilaiannya terotorisasi |
| teacher_interpretation | Guru | Guru berizin, dengan audit trail |

### 14.2 Metadata item Matematika

Setiap item yang dianalisis minimal memuat:
- item_id, item_version, chapter_id, chapter_version;
- skill_ids[], prerequisite_ids[];
- tka_applicability, tka_element, tka_sub_element;
- cognitive_level: knowing / applying / reasoning / not_mapped;
- item_difficulty: easy / medium / hard / not_calibrated;
- difficulty_rationale, review_status;
- target_time_sec atau null;
- response_format, scoring_rubric_version;
- timing_policy_id, source_ref, source_verified_at.

Difficulty tidak boleh diprediksi dari cognitive_level saja. Item not_calibrated belum boleh diberi target waktu otomatis.

### 14.3 Event waktu dan respons

Event minimal:
- event_id, attempt_id, learner_ref;
- item_id, item_version, session_id, artifact_version;
- presented_at, first_interaction_at, submitted_at;
- active_time_ms dan elapsed_time_ms bila dapat dibedakan;
- pause_duration_ms, idle_duration_ms, visibility_change_count bila tersedia;
- answer_revision_count;
- response_status: answered / skipped / timeout / abandoned;
- is_correct, score, error_code;
- hint_count, process_evidence_ref, strategy_evidence_ref;
- timing_quality: valid / suspect_idle / interrupted / incomplete / not_available;
- client_event_time, server_received_at, idempotency_key.

Server memvalidasi ownership, urutan event, rentang waktu, duplikasi, versi item, dan konsistensi submit. Jangan menyamakan elapsed time dengan active thinking time ketika tab idle, siswa meninggalkan halaman, atau jaringan terputus. Jika active time tidak dapat diukur andal, simpan elapsed time dengan quality flag dan jangan jadikan dasar diagnosis tunggal.

### 14.4 Indikator laporan guru

Tampilkan terpisah:
1. Accuracy per Skill ID dan kategori item.
2. Waktu aktif/elapsed beserta quality flag.
3. Median, mean, distribusi/persentil dan jumlah sampel.
4. Persentase item selesai dalam target (target attainment).
5. Error code/miskonsepsi dan bantuan/hint.
6. Strategy/process evidence jika tersedia dan dapat dinilai.
7. Konsistensi antar-attempt dan item paralel.
8. Perbandingan pretest → latihan → final test pada Skill ID sama.
9. Pola benar-cepat, benar-lambat, salah-cepat, salah-lambat.
10. Rekomendasi tindak lanjut yang ditinjau guru, bukan diagnosis otomatis.

Tampilkan sample_size. Jangan membuat median/persentil atau klaim pola jika sampel terlalu kecil. Jangan membuat ranking publik siswa.

### 14.5 Matriks interpretasi diagnostik

| Pola evidence | Saran untuk guru |
|---|---|
| Akurasi rendah, waktu singkat | Periksa tebakan, pemahaman stimulus, miskonsepsi atau strategi terlalu dini |
| Akurasi rendah, waktu lama | Periksa prasyarat, konsep, representasi, dan pemodelan |
| Akurasi tinggi, waktu lama | Periksa kelancaran prosedur, strategi, keraguan, atau pemeriksaan berulang |
| Akurasi tinggi, waktu sesuai target | Evidence positif; cek konsistensi dan transfer |
| Waktu ekstrem, correctness apa pun | Periksa skip, timestamp, idle, atau gangguan; jangan langsung simpulkan |
| Timing quality tidak valid | Keluarkan dari analisis speed; evidence jawaban masih dapat dipakai bila valid |

Kecepatan tidak menggantikan mastery. Mastery tetap mengikuti kriteria Skill ID dan rubrik blueprint. MPA menambah evidence diagnostik dan rekomendasi tindak lanjut untuk guru.

### 14.6 Kontrak latihan akhir, ujian bab, dan simulasi TKA

- Final exercise dan chapter examination Matematika harus memuat jumlah item, distribusi difficulty, distribusi cognitive level, elemen/sub-elemen, format respons, total target waktu item, alokasi waktu ujian, dan review reserve bila ditetapkan.
- Simulasi TKA memilih profil tahun/jenjang dari acuan-tka-mat.md; jangan hardcode satu tahun untuk masa mendatang.
- Target 60/90/120 detik adalah target internal per item Easy/Medium/Hard setelah item dikalibrasi, bukan batas resmi TKA dan bukan batas pemutusan siswa saat belajar.
- Profil TKA SD/SMP 2026: 30 butir Matematika dan Numerasi dalam 75 menit; rata-rata alokasi 150 detik/butir. Ini berlaku hanya untuk profil 2026 yang dirujuk, bukan aturan permanen.
- Actual student time dikumpulkan sebagai data laporan guru. LMS tidak mengganti kategori item berdasarkan waktu siswa.
- Learning mode dapat tanpa tekanan waktu. Performance/simulation mode dapat mengaktifkan timer sesuai profil paket.
- Siswa dapat meninjau/mengubah respons sebelum submit sesuai aturan mode. Review reserve ditentukan pada level paket, tidak dipaksakan sebagai pengurangan target tiap item.

### 14.7 Acceptance criteria MPA

- [ ] Metadata item tervalidasi dan berversi.
- [ ] cognitive_level dan item_difficulty independen.
- [ ] not_calibrated tidak mendapat target waktu otomatis.
- [ ] Target vs actual dihitung dari policy dan event valid.
- [ ] Active time tidak disamakan dengan elapsed time saat idle/interrupted.
- [ ] Submit, pause, resume, revisi, timeout, abandoned ditangani.
- [ ] Event idempotent dan server-validated.
- [ ] Laporan menunjukkan sample size dan quality flag.
- [ ] Akurasi, waktu, strategi, konsistensi terpisah.
- [ ] Guru dapat melihat bukti per Skill ID.
- [ ] Tidak ada auto-fail atau auto-mastery berdasarkan speed.
- [ ] Akses, retensi, minimisasi data, dan audit trail ditetapkan.
- [ ] Runtime, security, dan usability diuji sebelum klaim implemented.
