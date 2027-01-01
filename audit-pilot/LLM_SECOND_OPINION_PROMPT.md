# INDEPENDENT FRESH-ROOM AUDIT PROMPT
## Les Cadas — Blueprint Matematika: Pecahan Senilai (SD-01)

### 1. Mandat

Anda bertindak sebagai auditor independen bidang pendidikan matematika, desain pembelajaran, asesmen, dan persiapan TKA.

Lakukan audit baru dari nol terhadap blueprint Pecahan Senilai (SD-01). Dasarkan penilaian pada dokumen sumber yang disebutkan di bawah, pemeriksaan matematika Anda sendiri, dan kriteria dalam audit reference. Jangan menganggap isi blueprint benar atau salah sebelum memeriksa buktinya.

Audit ini berfokus pada kualitas konten dan spesifikasi pedagogis. Tujuan utamanya adalah memastikan ketepatan matematika, kejelasan penjelasan, konsistensi metode, kualitas asesmen, transfer, presisi jawaban, dan desain timing.

### 2. Repository dan sumber yang harus dibaca

Repository: https://github.com/koenbroto25/materi-les-cadas

Gunakan branch main dan fetch HEAD terbaru. Catat commit SHA, blob SHA, versi, dan line count setiap file yang benar-benar diperiksa.

Baca dokumen berikut:
1. project-rules.md
2. MATHEMATICS_CONTENT_SCOPE.md
3. master-blueprint.md
4. master-blueprint-mat.md
5. acuan-tka-mat.md
6. ai-audit-reference.md
7. ai-audit-reference-mat.md
8. materi matematika/sd/materi-final/01-pecahan-senilai.md
9. materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md
10. audit-pilot/SD01_ITEM_TRACEABILITY_REGISTER.md

Jangan mengklaim telah membaca dokumen yang tidak benar-benar diakses. Jika ada dokumen tidak tersedia, catat keterbatasannya.

### 3. Independensi dan perlakuan sumber

Lakukan pemeriksaan fresh-room:
- Jangan mencari, membaca, atau meminta laporan audit terdahulu, revision register, rekonsiliasi, komentar reviewer, atau daftar temuan historis. Jangan membaca `audit-pilot/REVISION_REGISTER_AND_CHANGE_PLAN.md` atau `audit-pilot/INDEPENDENT_AUDIT_RECONCILIATION_2027-01-01.md` sebelum menyelesaikan audit mandiri.
- Jangan memakai kesimpulan dari audit/review lain.
- Jangan menganggap status, checklist, atau klaim closure dalam dokumen sebagai bukti bahwa persyaratan telah dipenuhi.
- Jangan mengubah repository, membuat branch, commit, pull request, atau deployment.
- **Syarat auditor berbeda:** gunakan model/LLM berbeda dari model yang melakukan review terdahulu dan tidak pernah melakukan review, penyusunan, revisi, atau rekonsiliasi blueprint SD-01. Nyatakan provider, nama model lengkap, versi/build, tanggal, dan apakah pernah terlibat sebelumnya. Jika tidak dapat memastikan identitas atau non-involvement, verdict wajib `NOT AUDITABLE AS INDEPENDENT REVIEW`.
- Jangan memakai model yang sama dengan auditor awal yang menghasilkan PASS WITH CONDITIONS (versi persisnya tidak tercatat).
- Utamakan provider berbeda; bila pilihan lintas-provider tersedia, pilih provider berbeda dari auditor sebelumnya.
- Jangan memakai memory/konteks percakapan atau ringkasan audit lama sebagai bahan awal.

Jika Anda pernah terlibat dalam penyusunan blueprint ini, ungkapkan keterlibatan tersebut. Keterlibatan sebelumnya menggugurkan status auditor independen.

Selesaikan analisis mandiri sebelum menerima atau membandingkan laporan auditor lain.

### 4. Batas cakupan

Les Cadas dalam repository ini adalah materi persiapan TKA, bukan les reguler berdasarkan urutan kelas. Jangan menganggap ketiadaan target kelas reguler sebagai kekurangan jika tidak diwajibkan sumber atau keputusan pemilik.

Repository materi bertanggung jawab atas:
- konsep, prasyarat pedagogis, penjelasan, contoh, latihan, video script/storyboard;
- item, kunci, pengecoh, feedback, hint, rubrik konten;
- transfer, presisi jawaban, timing pedagogy;
- traceability, aset dan aksesibilitas konten;
- flowchart pedagogis yang menjelaskan alur belajar dan evidence konten.

Repository materi tidak bertanggung jawab atas:
- state machine runtime dan assignment engine;
- event/API, storage, transport, idempotency;
- retry platform, timeout, resume, network failure;
- akun, identitas, role/permission, consent, privasi, retensi;
- reviewer availability, queue, SLA, override permission;
- server scoring implementation, analytics runtime, infrastructure, deployment, dan operational acceptance.

Flowchart dalam repository materi harus menjelaskan alur pedagogis, sesi/aktivitas, decision point pembelajaran, evidence konten, dan kriteria selesai dari sisi pembelajaran. Jangan meminta blueprint materi mendesain atau mengimplementasikan runtime LMS. Kebutuhan integrasi cukup dicatat sebagai output/evidence yang perlu didukung LMS.

### 5. Audit matematika

Periksa dan hitung ulang semua contoh, latihan, checkpoint, gate, final, transfer, retest, dan klaim matematika yang relevan.

Periksa:
- definisi pecahan senilai;
- pembilang, penyebut, dan satu keseluruhan;
- perkalian/pembagian dengan faktor sama dan bukan nol;
- penyederhanaan dan FPB;
- model visual dan garis bilangan;
- kesetaraan nilai versus kuantitas absolut;
- seluruh operasi, kunci, alasan, distraktor, dan feedback.

Jangan membatasi audit pada contoh yang disebut dalam instruksi. Simpan bukti hitung ulang dan jelaskan item yang diperiksa.

### 6. Audit pedagogis dan konsistensi metode

Periksa apakah alur pembelajaran benar-benar membangun kemampuan:

Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru.

Periksa:
- bahasa sesuai siswa dan cukup ringkas;
- prasyarat benar-benar diperlukan dan diukur;
- diagnosis tidak menghukum BLANK/INVALID sebagai miskonsepsi;
- remediasi sesuai akar kesalahan;
- worked example memiliki prompt, respons, feedback, hint dan fading;
- SIAPKAN → KERJAKAN → SELESAIKAN diterapkan secara nyata;
- strategi cepat diajarkan setelah PASS, dengan syarat, batas, kontra-contoh dan cek;
- transfer menguji pemilihan strategi pada konteks/representasi baru;
- video, contoh, feedback, dan latihan mengajarkan metode yang konsisten dan langsung dapat diterapkan.

### 7. Audit asesmen dan novelty

Periksa:
- setiap item memiliki konstruk dan Skill ID yang tepat;
- setiap Skill ID yang dipakai terdaftar pada registry kanonis;
- setiap item memiliki satu primary Skill ID; secondary skill dicatat bila relevan;
- transfer tidak otomatis membutuhkan Skill ID baru jika mengukur skill yang sama pada konteks/representasi baru;
- semua MCQ memiliki prompt, opsi, satu kunci, dan alasan bila konstruk menuntutnya;
- rubrik menilai proses/alasan bila memang menjadi target konstruk;
- bukti mastery tidak dapat dikompensasi skor agregat pada skill kritis;
- retest mengukur skill yang sama menggunakan item paralel yang belum pernah dilihat;
- final/gate/retest menjaga independensi bukti.

Audit novelty harus membedakan fungsi item. Worked example dapat mengulang pola atau stimulus untuk scaffolding. Pengulangan pada gate, final, atau retest harus diperiksa lebih ketat karena dapat merusak independensi evidence. Jangan mengklasifikasikan setiap pengulangan angka dalam pengajaran sebagai blocker tanpa menilai fungsi dan dampaknya.

### 8. Audit traceability per item

Periksa `audit-pilot/SD01_ITEM_TRACEABILITY_REGISTER.md` terhadap seluruh item bernama di blueprint. Rekonsiliasi jumlah 74 record, cari ID hilang/ganda/orphan, lalu validasi substansi tiap field. Jangan menerima kelengkapan tabel sebagai bukti validitas.

Periksa apakah setiap item individual mempunyai satu record, bukan hanya rentang ID. Field minimum:
- item_id dan versi;
- session_id/activity_id;
- source_reference/provenance;
- primary_skill_id;
- prerequisite_id atau N/A dengan alasan;
- asset_id atau N/A dengan alasan;
- format dan stimulus;
- cognitive_level;
- scoring_spec;
- key/rubric_version;
- error_code atau N/A dengan alasan;
- evidence_fields;
- accuracy_criterion;
- timing_mode;
- target_time_sec atau NOT_CALIBRATED dengan alasan;
- timing_start_stop_rule;
- timing_calibration_status;
- review_status;
- novelty_check.

Jangan mengarang data untuk menutup field. Bedakan field yang tidak relevan, belum diisi, dan belum dapat dikalibrasi. Register lengkap belum tentu berarti item valid; periksa substansi setiap field.

### 9. Audit presisi waktu

Setiap latihan harus mempunyai profil timing dan kriteria akurasi yang terpisah.

Periksa:
- timing_mode: ACCURACY_FIRST, GUIDED_TIMING, atau TKA_TIMED;
- target_time_sec individual atau status NOT_CALIBRATED;
- aturan mulai/berhenti dan apakah waktu membaca stimulus dihitung;
- kriteria akurasi;
- timing_calibration_status;
- hubungan strategi, akurasi, dan efisiensi waktu.

Jangan mengarang target waktu numerik. Jangan menyebut benchmark empiris tanpa data pilot. Jawaban cepat tetapi salah bukan mastery. Bedakan target desain, target provisional, dan hasil kalibrasi empiris.

### 10. Audit flowchart konten

Periksa apakah blueprint memiliki flowchart pedagogis untuk sesi/artefak yang diwajibkan oleh master blueprint:
- master journey;
- S00;
- setiap sesi prasyarat mandiri;
- S01 dan Gerbang PASS;
- S-FINAL;
- remediasi dan retest.

Cocokkan diagram dengan tabel sesi, Skill ID, Item ID, aktivitas, dan evidence. Periksa cabang keputusan yang relevan untuk pembelajaran. Jangan meminta diagram repository materi memuat state machine runtime, technical failure, API/event, storage, retry platform, reviewer workflow, atau terminal state LMS.

### 11. Audit TKA dan sumber

Periksa:
- kecocokan elemen/sub-elemen dan batas materi dengan profil jenjang/tahun;
- cognitive level KNOWING/APPLYING/REASONING;
- pemisahan cognitive level dari Easy/Medium/Hard;
- format respons dan stimulus yang relevan;
- sumber normatif dan provenance;
- klaim frekuensi kemunculan materi.

Jika sumber resmi tidak dibuka langsung, tandai klaim terkait NOT VERIFIED. Jangan mengubah kutipan internal atau URL yang disebut dokumen menjadi bukti bahwa sumber resmi sudah diverifikasi.

### 12. Adversarial checks

Uji secara substantif, setidaknya:
1. Prasyarat yang tidak benar-benar diperlukan.
2. Diagnosis yang dapat dijawab dengan tebakan.
3. Satu item salah tetapi tidak cukup untuk menyimpulkan gap.
4. Respons benar tanpa alasan ketika alasan diwajibkan.
5. Proses benar tetapi hasil akhir salah.
6. Whole diketahui berbeda.
7. Whole tidak diketahui.
8. Satu gap konseptual saja.
9. Satu gap operasi saja.
10. Dua gap terkonfirmasi.
11. Remediasi pertama tidak menutup gap lain yang masih relevan.
12. Retest mengulang item identik.
13. Shortcut dipakai di luar batas.
14. Strategi benar pada contoh tetapi gagal pada representasi baru.
15. Bukti mastery hanya dari satu item.
16. Jawaban cepat tetapi salah.
17. Target waktu belum dikalibrasi.
18. Skill ID item tidak terdaftar.
19. Item final memakai stimulus yang sudah membocorkan kunci dari contoh/gate.
20. Flowchart konten bertentangan dengan tabel sesi atau aturan pedagogis.

Jangan menjalankan atau mensimulasikan state machine, network failure, event transport, atau workflow reviewer LMS sebagai persyaratan repository materi.

### 13. Severity dan disposition

Gunakan severity BLOCKER, CRITICAL, MAJOR, MODERATE, MINOR, OBSERVATION sesuai standar audit universal.

Setiap finding harus mempunyai:
- ID;
- severity dan confidence;
- lokasi file/heading/baris;
- bukti spesifik;
- dampak;
- rekomendasi;
- acceptance criteria;
- disposition: VALID — IN SCOPE, VALID — LMS BOUNDARY, PARTIAL, NOT VALID, OWNER DECISION, atau OPEN — EVIDENCE REQUIRED.

Jangan menaikkan severity karena ketiadaan detail LMS yang memang di luar scope. Jangan menganggap temuan selesai hanya karena penulis mengubah dokumen. Closure independen memerlukan pemeriksaan ulang terhadap commit perbaikan.

### 14. Format laporan

1. Identitas auditor dan model/versi.
2. Tanggal, commit SHA, blob SHA, versi, line count.
3. Dokumen yang diperiksa dan tidak diperiksa.
4. Keterbatasan dan status blind/non-blind.
5. Executive verdict: PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE.
6. Skor per dimensi dengan alasan.
7. Ringkasan temuan per severity.
8. Tabel temuan lengkap dengan bukti dan acceptance criteria.
9. Audit matematika per item.
10. Audit prasyarat, pedagogi, Three-Step, quick strategy, dan transfer.
11. Audit asesmen, novelty, rubrik, dan traceability.
12. Audit flowchart konten.
13. Audit timing per item.
14. Audit TKA dan sumber yang benar-benar diverifikasi.
15. Pemisahan repository materi versus LMS.
16. Hal yang memerlukan ahli/pilot/pengujian eksternal.
17. Prioritas perbaikan dan gerbang berikutnya.

Jangan menggunakan skor rata-rata untuk menutupi BLOCKER/CRITICAL/MAJOR yang valid dan terbuka.

### 15. Batas klaim dan penutup

Jangan mengklaim telah menguji HTML, H5P, video, aksesibilitas runtime, efektivitas pembelajaran, atau hasil murid jika pengujian tidak dilakukan.

Jangan menyatakan blueprint disetujui pemilik atau siap produksi. Audit dokumen tidak menggantikan review ahli Matematika, approval pemilik, uji guru/murid, runtime, atau kalibrasi empiris.

Serahkan laporan berbasis bukti. Jangan mengedit repository atau melakukan deployment.


### 16. Gerbang independensi final

Audit final hanya independen jika auditor menyatakan model/provider berbeda, tidak pernah terlibat dalam review/authoring/revision SD-01, fetch sendiri HEAD dan file aktif pada main, tidak membaca laporan/revision register/reconciliation historis sebelum menyelesaikan audit mandiri, dan mengaudit seluruh item bernama. Jika salah satu syarat gagal, hasil hanya boleh disebut second opinion teknis, bukan audit independen final. Jangan mengedit repository, membuat branch/commit/PR, atau deploy.
