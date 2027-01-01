# Register Revisi dan Rencana Tindak Lanjut — Pilot Blueprint Matematika

**Status:** PROPOSED / NOT APPLIED  
**Baseline:** `84bcc7737ea2985a4fff83b6450f6ea589ce6a8d`  
**Repository:** https://github.com/koenbroto25/materi-les-cadas  
**Branch:** main

Dokumen ini bukan revisi isi tiga blueprint utama. Ini adalah register usulan perubahan yang perlu dikonfirmasi melalui second opinion LLM dan review pemilik. Jangan menerapkan patch hanya berdasarkan register ini.

## 1. Prinsip pengendalian revisi

1. Tiga dokumen utama tetap menjadi sumber audit pada baseline commit yang tercatat.
2. LLM eksternal hanya memberi temuan dan usulan patch; tidak boleh mengedit repository.
3. Temuan eksternal dan temuan internal direkonsiliasi terlebih dahulu.
4. Tidak ada perubahan pada keputusan desain pemilik tanpa persetujuan eksplisit.
5. Semua perubahan substantif menaikkan versi dokumen yang terdampak dan memerlukan audit ulang.
6. Approval blueprint tidak otomatis mengizinkan produksi HTML/H5P/video atau deployment.

## 2. Usulan revisi berdasarkan pre-audit internal

### REV-PILOT-001 — Matriks readiness-to-routing

**File target:** `master-blueprint-mat.md`, `ai-audit-reference-mat.md`, blueprint Pecahan Senilai.

**Masalah:** Empat status readiness telah didefinisikan, sedangkan pemilihan SP1/SP2 terutama dijelaskan berdasarkan jenis gap. Hubungan antara status ringkas dan keputusan LMS perlu dinyatakan secara eksplisit.

**Usulan patch:**
- Tambahkan aturan bahwa status readiness tidak menjadi satu-satunya input routing.
- LMS harus membaca gap per Prerequisite ID/Skill ID.
- Buat tabel: status × gap konseptual × gap operasi × evidence confidence → next action.
- Tetapkan perilaku NEEDS_REVIEW yang tidak boleh membuka sesi inti secara otomatis jika prasyarat kritis belum jelas.
- Pastikan status HAMPIR SIAP dapat diarahkan ke SP1 saja, SP2 saja, atau dukungan terarah berdasarkan gap aktual.

**Acceptance criteria:** Setiap kombinasi yang mungkin mempunyai satu hasil routing atau satu fallback eksplisit.

### REV-PILOT-002 — Definisi enam butir dan probe adaptif S00

**File target:** Blueprint Pecahan Senilai §17.2 dan §19.2; AI Audit Reference §5.

**Masalah:** Dokumen menyebut enam butir pretest, tetapi PRE-03/PRE-04 yang salah memicu dua latihan konfirmasi. Belum tegas apakah probe tersebut bagian dari S00 atau SP2.

**Usulan patch:**
- Pertahankan enam butir inti sebagai baseline jika itu keputusan desain pemilik.
- Beri Item ID terpisah untuk probe adaptif, misalnya PROBE-NUM-01A/B, jika probe merupakan bagian S00.
- Nyatakan bahwa jumlah butir dasar = 6 dan jumlah maksimum yang dapat tampil = 6 + probe yang dipicu, jika memang itu desain yang dipilih.
- Atau pindahkan latihan konfirmasi ke SP2 jika probe bukan bagian S00.
- Definisikan trigger, scoring, attempt, completion, dan evidence dari probe.
- Jangan mengubah jumlah dasar enam butir tanpa persetujuan pemilik.

**Acceptance criteria:** Developer dapat menentukan jumlah item, pemicu probe, dan kapan S00 selesai tanpa menebak.

### REV-PILOT-003 — Batas retry dan fallback flowchart prasyarat

**File target:** Blueprint Pecahan Senilai §17.2–§17.5, §19.5, §19.5A, §19.5B; AI Audit Reference §5 dan §11.

**Masalah:** Loop probe S00 dan loop feedback SP1/SP2 belum seluruhnya menampilkan kondisi exit/fallback pada diagram.

**Usulan patch:**
- Tambahkan batas attempt yang eksplisit atau parameter kebijakan yang wajib diisi.
- Bedakan retry checkpoint di dalam attempt dari attempt sesi baru.
- Tambahkan cabang evidence memadai, evidence tidak memadai, gangguan teknis, dan NEEDS_REVIEW.
- Tentukan kapan SP1/SP2 berhenti dan LMS mengambil alih.
- Sinkronkan flowchart dengan aturan retry yang telah ada di §19.8.
- Jangan memilih angka batas baru tanpa dasar; jika dua siklus yang berlaku hanya untuk remediasi, jangan otomatis memperluasnya ke S00/SP1/SP2.

**Acceptance criteria:** Semua loop mempunyai terminal state, pemilik keputusan, dan aturan histori attempt.

### REV-PILOT-004 — Event matrix per sesi

**File target:** Blueprint Pecahan Senilai §17.1, §17.7, §19.10; AI Audit Reference §11.

**Masalah:** Kontrak event umum tersedia, tetapi belum ada event matrix per sesi yang memetakan lifecycle lengkap.

**Usulan patch:**
- Buat tabel event untuk S00, SP1, SP2, S01, S02, S-FINAL, S-REMED, dan S-RETEST.
- Nyatakan payload minimum, event_id, attempt_id, artifact_version, rubric_version, skill_id, error_code, completion_state.
- Tetapkan perilaku offline, resume, duplicate submit, dan server validation.
- Pisahkan event progress dari evidence yang digunakan untuk mastery.

**Acceptance criteria:** Implementer LMS dapat menurunkan event handler dan persistence rules tanpa membuat keputusan pedagogis sendiri.

### REV-PILOT-005 — Otoritas flowchart S01

**File target:** Blueprint Pecahan Senilai §17.6 dan §19.4; AI Audit Reference §11.

**Masalah:** Dua flowchart S01 sama-sama tampak sebagai diagram aktif, tetapi tingkat detail checkpoint berbeda.

**Usulan patch:**
- Pilih satu flowchart sebagai kanonis.
- Tandai diagram lainnya sebagai overview/ringkasan.
- Jika keduanya tetap kanonis, sinkronkan urutan segmen, checkpoint, loop feedback, kondisi selesai, dan evidence.
- Pastikan keduanya tetap mewakili satu HTML, satu Session ID S01, dan sembilan segmen internal.

**Acceptance criteria:** Tidak ada developer yang dapat menafsirkan dua diagram sebagai dua alur implementasi berbeda.

### REV-PILOT-006 — Batas audit sumber

**File target:** AI Audit Reference §2 dan blueprint Pecahan Senilai §2/§20.

**Masalah:** Audit tiga dokumen utama tidak otomatis membuktikan kesesuaian semua klaim dengan materi sumber dan regulasi TKA.

**Usulan patch:**
- Dalam laporan second opinion, pisahkan audit internal tiga dokumen dengan audit sumber eksternal.
- Minta auditor menandai klaim yang tidak dapat diverifikasi karena sumber tidak disertakan.
- Jika diperlukan audit konten penuh, tambahkan materi final Pecahan Senilai dan dokumen acuan TKA sebagai bahan read-only tambahan, bukan mengganti tiga dokumen primer.

**Acceptance criteria:** Tidak ada klaim “sudah diverifikasi” tanpa sumber yang benar-benar dibaca.

## 3. Prioritas

| Prioritas | Revisi | Alasan |
|---|---|---|
| P0 | REV-PILOT-001 | Routing murid harus deterministik |
| P0 | REV-PILOT-002 | Definisi enam item/probe memengaruhi kontrak S00 |
| P0 | REV-PILOT-003 | Mencegah loop tanpa batas dan keputusan fallback ambigu |
| P1 | REV-PILOT-005 | Menyatukan sumber implementasi S01 |
| P1 | REV-PILOT-004 | Memperjelas implementasi event/LMS |
| P2 | REV-PILOT-006 | Menetapkan batas klaim audit dan provenance |

## 4. Rekonsiliasi hasil LLM eksternal

Isi tabel setelah menerima laporan independen:

| External Finding ID | Temuan internal terkait | Keputusan | File/section | Tindakan |
|---|---|---|---|---|
| TBD | PILOT-001 | Menunggu review | TBD | Belum diterapkan |
| TBD | PILOT-002 | Menunggu review | TBD | Belum diterapkan |
| TBD | PILOT-003 | Menunggu review | TBD | Belum diterapkan |
| TBD | PILOT-004 | Menunggu review | TBD | Belum diterapkan |
| TBD | PILOT-005 | Menunggu review | TBD | Belum diterapkan |
| TBD | PILOT-006 | Menunggu review | TBD | Belum diterapkan |

## 5. Gate sebelum patch

- [ ] Laporan LLM eksternal diterima dengan evidence file/line.
- [ ] Temuan eksternal dibandingkan dengan pre-audit internal.
- [ ] False positive dipisahkan dari temuan valid.
- [ ] Temuan yang bertentangan dengan keputusan pemilik disajikan untuk keputusan pemilik.
- [ ] Patch spesifik disiapkan per file.
- [ ] Pemilik menyetujui patch substantif.
- [ ] Revisi diterapkan di branch main saja.
- [ ] Audit ulang dilakukan pada SHA hasil revisi.
- [ ] Status approval dan produksi tetap terkunci sampai persetujuan eksplisit.

**Status akhir register:** Tidak ada patch terhadap tiga dokumen utama yang diterapkan oleh dokumen ini.
