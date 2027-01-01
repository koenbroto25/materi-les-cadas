# MATHEMATICS CONTENT SCOPE — LES CADAS

- **Status:** DRAFT — konsolidasi batas yang sudah tertulis pada dokumen acuan; bukan keputusan pemilik baru dan belum mendapat approval tersendiri.
- **Versi:** 0.1
- **Tanggal:** 1 Januari 2027
- **Repository:** `koenbroto25/materi-les-cadas`
- **Branch:** `main` saja.
- **Cakupan:** batas konten, pedagogi, timing, dan approval untuk pekerjaan konten Matematika Les Cadas, SD/MI dan SMP/MTs.
- **Objek audit eksternal aktif:** SD-01 — Pecahan Senilai, kelas 6 SD, blueprint v1.1.
- **Dokumen ini dibuat untuk menutup gap ketersediaan dokumen yang dirujuk oleh `project-rules.md` dan `ai-audit-reference-mat.md`. Isinya mengonsolidasikan aturan yang telah ada; tidak memperluas scope atau menggantikan dokumen sumber.**

> **Batas otoritas:** Jika ada perbedaan, ikuti instruksi/keputusan pemilik dan hierarki dalam `project-rules.md`. Dokumen ini tidak dapat mengubah standar universal, standar domain, sumber resmi, materi final, atau keputusan pemilik. Setiap butir berstatus DRAFT/PROVISIONAL tetap harus ditandai demikian oleh auditor.

---

## 1. Tujuan dan identitas ruang lingkup

Les Cadas dalam repository ini adalah produk persiapan TKA, bukan program les reguler yang disusun sebagai urutan kelas 1–6 SD atau kelas 7–9 SMP. Konten harus membantu murid memahami konstruk dan strategi soal, menjawab dengan benar, serta menggunakan waktu secara tepat.

Untuk seluruh materi persiapan TKA SD, target peserta adalah **kelas 6 SD**. Target ini menjadi acuan bahasa, perkembangan, dan beban kognitif; bukan izin untuk menganggap semua kompetensi pada CP telah diajarkan atau dikuasai.

Cakupan repository materi meliputi desain dan mutu konten: blueprint, konsep, prasyarat, contoh, latihan, stimulus, feedback, remediasi, retest, transfer, asesmen, kunci/rubrik konten, visual/aset pembelajaran, spesifikasi timing konten, traceability, dan audit desain.

Cakupan ini tidak mengambil alih implementasi LMS, kebijakan operasional, data, keamanan, autentikasi, database, routing runtime, penyimpanan, integrasi teknis, deployment, maupun provisioning. Rujuk `project-rules.md` §3 dan `lms-recommendation.md` untuk batas serta rekomendasi terkait.

## 2. Otoritas sumber dan pemisahan cakupan

Gunakan sumber sesuai fungsi masing-masing:

1. **Sumber normatif resmi yang berlaku:** menetapkan ketentuan kurikulum/asesmen dan fakta resmi yang dapat diverifikasi.
2. **Materi final per bab:** sumber isi dan riwayat materi yang benar-benar menjadi dasar pembelajaran; dugaan kesalahan harus ditandai untuk verifikasi, bukan disalin sebagai fakta.
3. **Keputusan eksplisit pemilik:** menetapkan keputusan produk/pedagogi Les Cadas sepanjang tidak bertentangan dengan sumber resmi.
4. **`master-blueprint.md`:** governance dan standar universal lintas mata pelajaran.
5. **`master-blueprint-mat.md`:** standar teknis-pedagogis Matematika; status dokumen harus dibaca sebagaimana tercantum di dokumen itu sendiri.
6. **`acuan-tka-mat.md`:** data/protokol TKA, profil tahun, bentuk asesmen, dan sumber rujukan; bukan pengganti standar domain.
7. **`ai-audit-reference.md` dan `ai-audit-reference-mat.md`:** prosedur audit universal dan domain.
8. **Blueprint bab:** spesifikasi operasional untuk bab tersebut dan harus tetap berada dalam batas materi sumber, standar, serta keputusan pemilik.

Jangan mencampur:
- CP/kurikulum (tujuan, kedalaman, dan pengalaman pembelajaran);
- kerangka TKA (konstruk, cakupan kompetensi/materi yang diukur);
- materi/sumber yang benar-benar telah diajarkan kepada murid;
- contoh soal TKA terdahulu (contoh stimulus/tuntutan, bukan bukti frekuensi atau urutan pengajaran).

Klaim frekuensi kemunculan, profil pelaksanaan tahun baru, perubahan regulasi, dan kompetensi prior learning tidak boleh dinyatakan VERIFIED tanpa bukti primer yang relevan.

## 3. Prinsip pedagogis Matematika

Gunakan alur fungsional berikut sesuai konstruk bab:

**Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru.**

Penerapan operasional wajib mengikuti `master-blueprint-mat.md`, termasuk:
- diagnosis prasyarat sebelum pengajaran inti;
- Skill ID dan evidence yang dapat diamati;
- pemisahan prasyarat kritis dan penguat;
- penjelasan makna sebelum prosedur/shortcut;
- representasi yang sesuai dengan konsep;
- Three-Step Matematika: **SIAPKAN → KERJAKAN → SELESAIKAN**;
- Gerbang PASS sebelum strategi cepat;
- transfer yang mengubah konteks/representasi/tuntutan secara bermakna tanpa keluar dari cakupan materi.

Jangan memaksakan format soal cerita pada soal simbolik langsung. Question Detective digunakan ketika soal memang membutuhkan pemahaman stimulus dan pemodelan. Jangan mengajarkan pencocokan kata kunci mekanis.

## 4. Riwayat belajar dan prasyarat

TKA mengukur hasil belajar; kerangka TKA atau CP tidak otomatis membuktikan bahwa suatu kompetensi telah diajarkan kepada murid. Untuk setiap item, periksa apakah konstruk, operasi, representasi, istilah, strategi, dan prasyarat numeriknya telah diajarkan sebelumnya.

Auditor harus membedakan:
- **PRIOR-LEARNING VERIFIED:** tersedia bukti sumber pembelajaran terdahulu yang benar-benar mendukung kompetensi/prasyarat;
- **PRIOR-LEARNING NOT VERIFIED:** bukti tidak tersedia atau tidak cukup;
- **OUT OF SCOPE:** item mengukur konsep/prosedur yang tidak termasuk cakupan bab dan tidak dapat dibenarkan sebagai transfer yang sah.

Jika sumber pembelajaran terdahulu tidak tersedia, jangan menyimpulkan murid telah mempelajarinya hanya karena CP/kerangka TKA mencantumkannya. Tandai gap dan sebutkan bukti yang diperlukan.

## 5. Batas numerik dan kesulitan

Tidak ada batas maksimum numerik universal yang boleh dikarang sebagai ketentuan resmi TKA/kurikulum. Batas editorial per bab harus diberi label sebagai keputusan desain internal dan dinilai terhadap sumber pembelajaran terdahulu, CP/fase, prasyarat, usia, serta kompleksitas operasi.

Untuk SD-01 — Pecahan Senilai, blueprint v1.1 menyatakan profil numerik kerja berikut sebagai **batas desain editorial konservatif, bukan batas resmi TKA**:
- pembilang/penyebut dan hasil transformasi paling banyak 50;
- faktor utama 2–5; faktor 6 atau 7 hanya bila prasyaratnya telah diajarkan dan dapat dibuktikan;
- keseluruhan konteks paling banyak 45 satuan dan pembagian tepat bila penghitungan bagian diperlukan;
- desimal tidak diperlukan untuk membuktikan kesetaraan pecahan; jika dipakai sebagai label garis bilangan, paling banyak satu angka di belakang koma dan harus telah diajarkan.

Auditor tetap harus memeriksa setiap angka, operasi antara, faktor, hasil, satuan, dan beban langkah terhadap bukti prior learning. Angka di atas tidak membuktikan bahwa prasyarat terkait telah diajarkan. Status validasi ahli/pilot tidak boleh diklaim tanpa bukti.

Kesulitan Easy/Medium/Hard adalah klasifikasi editorial-operasional Les Cadas, bukan kategori resmi TKA. Cognitive level KNOWING/APPLYING/REASONING harus dipisahkan dari difficulty dan mengikuti rumusan sumber resmi untuk jenjang/profil yang diaudit.

## 6. Presisi jawaban dan timing

Setiap item latihan wajib memiliki spesifikasi:
- `timing_mode`;
- `target_time_sec` individual atau status eksplisit `NOT_CALIBRATED`;
- aturan mulai dan berhenti waktu;
- kriteria akurasi;
- status kalibrasi.

Timing mode minimal membedakan `ACCURACY_FIRST`, `GUIDED_TIMING`, dan `TKA_TIMED`. Target yang belum diuji harus berstatus `PROVISIONAL`/`NOT_CALIBRATED`; jangan mengarang benchmark empiris. Jawaban cepat tetapi salah bukan mastery. Presisi timing dibangun setelah strategi dipahami dan diterapkan dengan benar.

Profil pelaksanaan TKA 2026 dalam `acuan-tka-mat.md` adalah snapshot historis 2026, bukan ketentuan permanen untuk tahun berikutnya. Jangan menggunakannya untuk mengklaim profil 2027 tanpa verifikasi pedoman resmi tahun 2027.

## 7. Cakupan audit item dan bukti

Untuk audit blueprint bab, periksa seluruh item individual, bukan sampel saja. Setiap item harus dapat ditelusuri dan diperiksa untuk:
- item ID dan versi;
- sesi/aktivitas;
- sumber/provenance;
- primary Skill ID dan prerequisite ID/N/A beralasan;
- stimulus/format dan asset ID/N/A beralasan;
- cognitive level dan alasan;
- difficulty dan alasan;
- scoring, key/rubric version;
- error code/N/A beralasan;
- evidence fields dan accuracy criterion;
- timing mode, target/status, start-stop rule, calibration status;
- review status dan novelty check.

Kelengkapan register tidak sama dengan validitas item. Auditor harus menghitung ulang kunci secara independen, memeriksa langkah, stimulus, visual, rubrik, novelty, transfer, serta alur pedagogis. Catat apakah pemeriksaan kunci BLIND, NON-BLIND, atau PARTIAL-BLIND.

Untuk audit independen fresh-room, auditor harus menerima paket sumber yang dinyatakan dalam brief aktif dan tidak menerima laporan audit terdahulu, prompt lama, revision register, komentar reviewer, atau daftar temuan lama. Auditor menyelesaikan penilaian mandiri sebelum hasil auditor lain diberikan.

## 8. Approval dan status

- Status DRAFT/IN_REVIEW/CHANGES_REQUESTED tidak mengizinkan produksi turunan.
- Blueprint Matematika harus menyelesaikan review independen pihak ketiga, penanganan temuan, dan verifikasi closure sebelum diajukan untuk review/approval pemilik, sesuai `project-rules.md`.
- Audit AI bukan review ahli Matematika, approval pemilik, uji murid, uji guru, runtime test, accessibility test, atau bukti efektivitas empiris.
- Perubahan penulis hanya berstatus AUTHOR-ADDRESSED. Temuan eksternal baru menjadi INDEPENDENTLY-CLOSED setelah auditor independen memeriksa artefak pada commit baru dan menerima acceptance criteria.
- Temuan yang memerlukan review ahli tetap menunggu ahli; temuan yang memerlukan pilot/kalibrasi tetap terbuka sampai bukti tersedia.
- Produksi HTML/H5P/video/aset final dan deployment tetap terkunci sampai gerbang approval yang berlaku terpenuhi.

## 9. Status keterbatasan dan pertanyaan yang belum diputuskan

Dokumen ini tidak menciptakan keputusan baru untuk menutup kekosongan bukti. Hal-hal berikut harus ditandai auditor sebagai belum diverifikasi/terbuka bila tidak ada bukti tambahan:
1. Bukti sumber pembelajaran terdahulu untuk tiap prasyarat dan operasi numerik yang digunakan pada SD-01.
2. Validasi ahli atas profil numerik editorial dan klasifikasi cognitive level/difficulty.
3. Kalibrasi empiris target waktu per item.
4. Validitas visual/aset aktual (blueprint hanya menyediakan spesifikasi; aset final belum otomatis ada).
5. Runtime, aksesibilitas implementasi, dan hasil uji murid.

Setiap konflik yang memerlukan keputusan pemilik harus dihentikan dan diajukan secara spesifik; jangan diselesaikan dengan asumsi.

---

## 10. Referensi kanonis

- `project-rules.md`
- `master-blueprint.md`
- `master-blueprint-mat.md`
- `acuan-tka-mat.md`
- `ai-audit-reference.md`
- `ai-audit-reference-mat.md`
- `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
- `materi matematika/sd/materi-final/01-pecahan-senilai.md`
- `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md`

