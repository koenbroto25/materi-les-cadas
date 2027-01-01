# PROMPT AUDIT INDEPENDEN LLM — LES CADAS MATEMATIKA / PECAHAN SENILAI v0.9

## Mandat

Lakukan audit independen, skeptis, dan berbasis bukti terhadap tiga dokumen primer pada HEAD branch main:

1. Master Blueprint Matematika: https://github.com/koenbroto25/materi-les-cadas/blob/main/master-blueprint-mat.md
2. AI Audit Reference Matematika: https://github.com/koenbroto25/materi-les-cadas/blob/main/ai-audit-reference-mat.md
3. Blueprint Bab 1.1 Pecahan Senilai v0.9: https://github.com/koenbroto25/materi-les-cadas/blob/main/materi%20matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md

Catat commit SHA HEAD, blob SHA, versi, line count, dan tanggal pemeriksaan sebelum audit. Gunakan satu SHA baseline selama audit. Jangan mengedit repository, membuat commit, PR, branch, atau deployment.

## Aturan independensi

- Audit ketiga dokumen primer terlebih dahulu, sebelum membaca folder audit-pilot, revision register, atau laporan audit terdahulu.
- Jika Anda pernah mengerjakan audit/revisi terdahulu, ungkapkan hal tersebut dan jangan menyebut audit ini independen penuh.
- Jangan menganggap checklist, status, atau klaim closure sebagai bukti.
- Jangan menyatakan runtime, HTML, H5P, aksesibilitas, efektivitas, atau kesiapan guru/murid telah PASS tanpa pengujian nyata.
- Jangan mengarang sumber resmi, regulasi, profil TKA, statistik, atau kutipan.
- Gunakan file + heading + nomor baris dan bukti yang dapat diverifikasi.
- Bedakan factual error, kontradiksi, spesifikasi tidak lengkap, risiko implementasi, dan preferensi.

## Konteks keputusan desain yang harus dipertahankan

- Satu GitHub branch main; jangan membuat branch.
- S00 adalah satu HTML diagnostik mandiri, wajib semua murid.
- SP1 dan SP2 adalah HTML mandiri terpisah, hanya saat gap terkait terkonfirmasi.
- S01 adalah satu Full HTML dengan sembilan segmen internal, wajib semua murid.
- LMS/Cadas adalah otoritas routing, scoring, mastery, assignment, dan completion; HTML hanya mengirim response/evidence.
- Gerbang PASS pada S01 segmen 8 harus mendahului Tiga Langkah Cepat pada segmen 9.
- Segmen 9 tidak boleh tampil sebelum PASS.
- S-FINAL adalah asesmen wajib; S-REMED/S-RETEST kondisional.
- Tidak ada produksi/deployment sebelum approval eksplisit pemilik.
- Evidence S00 untuk prerequisite tidak boleh dihitung sebagai core mastery.

## Batas cakupan audit yang wajib dipatuhi

Repository ini khusus konten les persiapan TKA, bukan kurikulum les reguler per kelas. Audit harus menilai kejelasan, keringkasan, bahasa yang sesuai siswa, implementasi penjelasan pada latihan/video, ketepatan matematika, strategi, transfer, serta presisi jawaban dan timing.

Hal-hal berikut berada di luar cakupan repository materi dan tidak boleh dijadikan finding terhadap blueprint konten kecuali terdapat ketergantungan pedagogis langsung yang tidak dapat dipenuhi:
- ketersediaan guru/reviewer, antrean, SLA penilaian manusia;
- privasi/consent wali, identitas murid, retensi/penghapusan data, role permission;
- implementasi LMS, server scoring, infrastruktur, deployment, dan runtime operations.

Auditor boleh menyebut kebutuhan evidence atau kontrak integrasi yang perlu disampaikan ke tim LMS, tetapi jangan meminta kebijakan atau implementasi tersebut ditambahkan ke repository materi. Jangan mengubah pertanyaan owner menjadi keputusan penulis. General/master blueprint sudah owner-approved; blueprint khusus Matematika belum diajukan ke owner dan baru boleh diajukan setelah semua temuan pihak ketiga diselesaikan dan disetujui.

### Audit khusus presisi timing

- Nilai apakah timing menjadi bagian dari progres latihan secara bertahap, bukan angka detik arbitrer.
- Pastikan SETIAP item latihan memiliki timing_mode dan target_time_sec individual, selain kriteria presisi jawaban.
- Pastikan setiap jenis latihan menghubungkan strategi, ketepatan jawaban, dan efisiensi waktu secara tepat.
- Bedakan target desain dari benchmark empiris yang sudah dikalibrasi; nilai yang belum dipilotkan harus PROVISIONAL/NOT_CALIBRATED, bukan dihilangkan dari spesifikasi item.
- Jangan menyimpulkan mastery dari kecepatan saja; jawaban cepat tetapi salah bukan penguasaan.
- Audit field per item: timing_mode (ACCURACY_FIRST/GUIDED_TIMING/TKA_TIMED), target_time_sec, timing start/stop rule, accuracy criterion, dan timing_calibration_status.
- Periksa bahwa video, worked example, feedback, dan latihan mengajarkan metode yang sama dan dapat langsung diterapkan.

## Ruang lingkup audit

### A. Governance dan konsistensi tiga dokumen
Periksa hierarki standar universal → Master Blueprint Matematika → Audit Reference → blueprint bab. Cari aturan yang bertentangan, duplikasi, status/approval tidak konsisten, dan ketentuan audit tanpa dasar.

### B. Matematika — hitung ulang semua butir
Periksa setiap operasi, faktor, pecahan, key, feedback, visual specification, contoh, retest, dan alasan. Perhatikan setidaknya:
- 2/5 × 4/4 = 8/20; 2/5 × 3/3 = 6/15.
- 12/18 = 2/3; FPB(2,3)=1.
- 9 × 4 = 36; feedback harus menyebut sembilan kelompok, masing-masing empat.
- Jika ukuran whole diketahui berbeda dan proporsi sama, kuantitas absolut pasti berbeda.
- Jika ukuran whole tidak diketahui, kuantitas absolut tidak dapat ditentukan dari proporsi saja.
- Kunci harus menjawab prompt yang benar-benar ditulis; jangan mengoreksi prompt secara diam-diam.
Cari kesalahan lain, jangan terbatas pada contoh di atas.

### C. Item novelty dan asesmen
- Bandingkan worked examples, checkpoint, gate, final, transfer, dan retest.
- Temukan stimulus numerik/kontekstual yang berulang sehingga evidence mastery tidak independen.
- Verifikasi setiap MCQ punya target, opsi, satu key, dan alasan jika dibutuhkan.
- Verifikasi S-FINAL FT-01 sampai FT-16 aktif dan memiliki prompt, format, key/rubric, Skill ID, scorer, dan evidence.
- Uji coverage semua skill: FRAC-MEANING, EQUAL-WHOLE, EQUIV-VISUAL, EQUIV-NUMBERLINE, EQUIV-RULE, SIMPLIFY, EQUIV-JUSTIFY, TKA-MODEL.
- Periksa apakah dua bukti positif per skill benar-benar independen dan cukup.
- Uji novelty FT-14/FT-15 terhadap sumber materi, contoh, checkpoint, gate, dan item lainnya.
- Periksa kasus “senilai” dan “tidak senilai”, termasuk jawaban alasan yang salah/parsial.

### D. Prerequisite ID, Skill ID, dan urutan pedagogis
- Periksa setiap item S00 dipetakan ke tepat satu primary Prerequisite ID dan Skill ID.
- Periksa pairing diagnostik 2/2, 1/2, 0/2, respons kosong, dan respons yang tidak dapat ditafsirkan sebagai evidence konten.
- Periksa PROVISIONAL_GAP, probe konfirmasi SP1, dan gap operasi independen.
- Adversarial case wajib: SP1 gagal sementara SP2 masih diperlukan; keberhasilan SP2 tidak boleh menghapus gap konsep yang belum selesai.
- Jika dua gap terkonfirmasi, kedua gap harus memperoleh penguatan yang relevan sebelum siswa dianggap siap mengikuti pembelajaran inti.
- Pastikan urutan pedagogis dan tabel prasyarat konsisten. Implementasi routing teknis berada di LMS dan bukan objek audit ini.

### E. Sesi, feedback, latihan, dan retest
- Periksa tujuan belajar, input pengetahuan, output kompetensi, dan kondisi selesai secara pedagogis untuk S00, SP1, SP2, S01, S02, S-FINAL, S-REMED, dan S-RETEST.
- Setiap worked example: prompt, respons benar/salah, feedback, hint alternatif, dan fading.
- SP1 memiliki konfirmasi terpisah untuk makna dan whole.
- SP2 feedback harus cocok dengan prompt dan operasi.
- Dua set retest paralel per skill; jangan salin item awal.
- Pastikan latihan mengembangkan presisi jawaban dan timing secara bertahap; kecepatan tidak menggantikan ketepatan.
- Periksa konsistensi penjelasan video, contoh, feedback, dan latihan sehingga strategi yang diajarkan langsung dapat diterapkan siswa.

### F. Batas integrasi LMS
- Pastikan blueprint menyatakan kebutuhan evidence belajar secara cukup jelas untuk diintegrasikan.
- Jangan audit atau meminta perubahan terhadap privasi, consent wali, akun murid, role permission, server scoring, event transport, idempotency, antrean guru, SLA reviewer, infrastruktur, atau operasional LMS.
- Jika ada ketergantungan konten yang belum dapat dipenuhi tanpa LMS, catat sebagai kebutuhan integrasi singkat dan tandai pemiliknya di repository LMS; jangan mengubahnya menjadi finding implementasi repository materi.

### G. Aksesibilitas, TKA, dan kalibrasi
- Periksa alternatif nonvisual per asset/item, keyboard, screen reader, caption/transkrip, reduced motion, focus, kontras, dan non-drag input.
- Semua item yang belum diuji harus not_calibrated; jangan mempertahankan target waktu numerik sebagai hasil empiris.
- Verifikasi klaim TKA melalui sumber resmi jika tersedia. Stimulus resmi contoh nomor 22 tetap NOT VERIFIED jika sumber belum diperiksa.
- Satu cognitive level utama per item; difficulty dan waktu belum dikalibrasi.

## Adversarial tests minimum

Uji setidaknya 20 skenario:
1. Semua prerequisite STABLE.
2. Gap makna saja.
3. Gap whole saja.
4. Gap operasi saja.
5. Dua gap terkonfirmasi.
6. SP1 gagal, SP2 tidak diperlukan.
7. SP1 gagal, SP2 masih diperlukan dan kemudian lulus.
8. SP1 lulus, SP2 gagal.
9. SP1 gagal, SP2 lulus, gap konsep tetap terbuka.
10. Probe 2/2.
11. Probe 1/2.
12. Probe 0/2.
13. BLANK/INVALID.
14. Benar tanpa alasan saat alasan diwajibkan.
15. Proses benar, jawaban akhir salah.
16. Whole diketahui berbeda.
17. Whole tidak diketahui.
18. Human scorer belum tersedia.
19. Duplicate event_id.
20. Network failure permanen.
21. Murid mencoba mempelajari Tiga Langkah Cepat sebelum Gerbang PASS.
22. Murid lulus satu skill tetapi masih gagal skill wajib lain.
23. Murid menjawab cepat tetapi salah; timing tidak boleh dianggap mastery.
24. Murid menjawab benar tetapi tidak dapat menunjukkan alasan yang diminta.
25. Retest menggunakan stimulus yang benar-benar baru dan tidak mengulang contoh/checkpoint/gate.

Untuk setiap skenario: input, expected route/state, documented route/state, determinism, gap, severity.

## Severity dan verdict

Severity: BLOCKER, CRITICAL, MAJOR, MODERATE, MINOR, OBSERVATION. Beri confidence HIGH/MEDIUM/LOW.

Verdict: PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE. Satu temuan BLOCKER/CRITICAL/MAJOR terbuka tidak boleh ditutupi skor rata-rata.

## Format laporan wajib

1. Executive verdict.
2. Provenance: commit SHA, blob SHA, versi, line count, file yang dibaca.
3. Summary temuan per severity.
4. Findings table: ID, severity/confidence, lokasi, bukti, dampak, rekomendasi, acceptance criteria.
5. Matriks konsistensi tiga dokumen.
6. Math re-check per item.
7. Novelty/independence audit.
8. Routing dan adversarial test matrix.
9. Pedagogi, diagnostik, mastery, transfer.
10. Pedagogi, implementasi materi, aksesibilitas konten, dan presisi timing.
11. TKA dan sumber yang diverifikasi/tidak diverifikasi.
12. Closure matrix R-01 sampai R-25 dan O-01, berdasarkan bukti dokumen aktual.
13. Owner questions yang benar-benar tidak dapat diputuskan dari dokumen.
14. Batas klaim: apa yang memerlukan guru, aset, runtime, atau sumber eksternal.
15. Rekomendasi P0/P1/P2.

Jangan mengedit repo. Jangan mengaudit kebijakan atau implementasi LMS. Jangan menyatakan materi siap produksi atau disetujui pemilik. Jangan menganggap audit dokumen sebagai runtime test atau approval.

## Instruksi akhir

Bersikap kritis dan adil. Prioritaskan kebenaran matematika, kejelasan dan keringkasan penjelasan, keterterapan pada soal, presisi jawaban dan timing, transfer, serta kejelasan evidence konten. Laporkan ketidakpastian secara eksplisit.
