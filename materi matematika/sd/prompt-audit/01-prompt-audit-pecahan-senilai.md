# PROMPT AUDIT — SD-01 Pecahan Senilai

> ## MULAI AUDIT SEKARANG — JANGAN MEMINTA KLARIFIKASI MANDAT
>
> **Tugas Anda adalah MENJALANKAN AUDIT BLUEPRINT SD-01 Pecahan Senilai.** Dokumen ini bukan bahan untuk diringkas, direview sebagai prompt, atau dipilihkan opsi tugasnya.
>
> **Mandat default yang sudah ditetapkan:**
> - Objek audit: **Objek A — blueprint teknis-pedagogis SD-01**.
> - Target: `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md`.
> - Repository: `https://github.com/koenbroto25/materi-les-cadas`.
> - Branch: `main` saja.
> - Mode: **Mode A (fresh-room) hanya jika syarat isolasi pada §3 benar-benar terpenuhi**. Jika tidak, lanjutkan sebagai **Mode B (internal/non-blind)** dan nyatakan alasannya. Jangan berhenti hanya karena Mode A tidak dapat dibuktikan.
> - Objek B (naskah siswa) **bukan** objek audit default. Gunakan hanya sebagai sumber silang jika blueprint merujuknya; jangan memberi verdict atas naskah.
> - Lakukan audit dan keluarkan laporan sesuai §20. Jangan mengubah file repository kecuali pengguna secara terpisah meminta revisi.
>
> **Urutan tindakan wajib:**
> 1. Ambil metadata repository dan HEAD branch `main` melalui konektor GitHub/repository jika tersedia. Search engine bukan mekanisme utama untuk mengambil file; hasil pencarian kosong **bukan** bukti bahwa file GitHub tidak tersedia.
> 2. Coba akses langsung halaman repository, halaman file target, raw content (`raw.githubusercontent.com`), GitHub API, dan konektor repository yang tersedia. Gunakan metode yang benar-benar didukung platform. Jangan mengklaim telah mencoba metode yang tidak tersedia.
> 3. Ambil blueprint target secara utuh dan seluruh referensi yang relevan. Catat untuk setiap file metode akses, URL/path, hasil, versi, commit SHA, blob SHA, dan apakah pembacaan lengkap. Ambil HEAD `main` aktual; jangan mengandalkan snapshot lama.
> 4. Jalankan audit pada seluruh bukti yang berhasil diperoleh. Buat manifest, matriks gate, findings, dan ledger item-level sesuai §20. Jangan hanya menjelaskan rencana audit.
> 5. Jika suatu metode gagal, coba metode akses langsung lain yang tersedia sebelum menyatakan file gagal diakses. Jika konektor/platform tidak menyediakan metode tertentu, catat `NOT AVAILABLE IN THIS SESSION`, bukan `ATTEMPTED / FAILED`.
> 6. Jika sebagian file tidak tersedia, **lanjutkan audit bagian yang didukung file yang berhasil dibaca**. Tandai hanya gate/temuan yang bergantung pada bukti yang hilang sebagai `NOT VERIFIED` atau `NOT AUDITABLE`. Gunakan verdict keseluruhan `PARTIAL AUDIT` bila penilaian substansial masih mungkin dilakukan; gunakan `NOT AUDITABLE` keseluruhan hanya bila artefak inti untuk objek audit tidak tersedia.
> 7. Jika artefak diberikan sebagai lampiran atau salinan teks, audit boleh memakai artefak tersebut dengan label `USER-SUPPLIED SNAPSHOT — REPOSITORY HEAD NOT VERIFIED`, kecuali commit/blob SHA dan kecocokan kontennya berhasil diverifikasi terhadap `main`. Jangan meminta ulang file yang sudah tersedia. Jangan menyebut lampiran sebagai baseline terbaru `main` tanpa bukti.
> 8. Jangan mengarang isi, SHA, error, metode akses, atau status file. Untuk setiap kegagalan, sebutkan URL/path persis, metode yang dicoba, hasil/error aktual, serta lampiran minimum yang masih diperlukan.
> 9. Laporkan dua dimensi secara terpisah: **Independensi** (`FRESH-ROOM DECLARED`, `NON-BLIND`, atau `NOT VERIFIED`) dan **Akses baseline** (`REPOSITORY VERIFIED`, `USER-SUPPLIED SNAPSHOT`, `PARTIAL`, atau `FAILED`). Ketidakmampuan membuktikan isolasi sesi tidak otomatis membatalkan audit isi; ketidakmampuan akses repository juga bukan bukti bahwa sesi bukan fresh-room.
> 10. Jangan bertanya kepada pengguna apakah mereka ingin audit, review prompt, ringkasan, atau revisi. Jangan meminta pengguna memilih Mode A/B; tentukan berdasarkan bukti dan aturan §3. Klarifikasi hanya boleh diminta bila ada konflik mandat yang benar-benar tidak dapat diputuskan dari instruksi ini.
>
> **Format respons pertama Anda:** langsung mulai dengan `AUDIT SD-01 — OBJEK A`, lalu tampilkan status akses repository/baseline. Setelah itu lanjutkan pekerjaan audit. Jangan membuka dengan ringkasan isi prompt atau daftar pilihan layanan.

- **Versi prompt:** 2.3
- **Tanggal:** 3 Januari 2027
- **Objek utama:** Blueprint teknis-pedagogis SD-01 Pecahan Senilai
- **Material ID:** SD-01
- **Naskah siswa:** `materi matematika/sd/materi-final/01-pecahan-senilai.md`
- **Blueprint bab:** `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md`
- **Branch kerja:** `main` saja. Jangan membuat branch lain.
- **Status prompt:** REVISED v2.3 — READY FOR EXTERNAL LLM VALIDATION. Approval Owner atas prompt ini tetap harus dicatat terpisah; status ini bukan verdict audit atas blueprint/naskah dan bukan approval produksi.
- **Prinsip utama:** audit harus membaca artefak aktual pada branch `main` bila dapat diakses; bila tidak, memanfaatkan bukti yang tersedia dengan provenance dan batas klaim eksplisit. Penilaian konstruk harus mandiri serta memisahkan hasil audit desain dari approval Owner, review independen, produksi, runtime, dan validasi empiris.

---

## 1. Mandat audit dan dua objek yang berbeda

**Default scope untuk penggunaan prompt ini: Objek A (blueprint) saja.** Objek B (naskah siswa) hanya diaudit jika Owner/mandat audit secara eksplisit memilih Objek B atau A+B. Auditor tidak boleh memperluas scope menjadi A+B secara otomatis. Jika hanya Objek A yang diaudit, jangan menyatakan keseluruhan paket SD-01 atau kualitas naskah siswa telah lulus.

Prompt ini mengatur audit SD-01 dengan dua objek yang saling terkait, tetapi **tidak boleh dicampur status maupun verdict-nya**. Baseline blueprint yang diketahui saat prompt v2.1 disusun adalah **v2.5** pada `main`, commit `018e2bf3916455868fae90fc8de3e0e6e2e64d91`, blob SHA `c98c984f11b28960e96ca5bfb64ca305bfd6cb8c`. Ini hanya snapshot awal; auditor wajib mengambil HEAD dan isi aktual `main` saat audit dijalankan. Jika versi/commit berubah, audit versi aktual dan catat perubahan, jangan memaksakan v2.5.

### Objek A — Blueprint teknis-pedagogis

File:
`materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md`

Audit mencakup kelengkapan dan kebenaran desain: kompetensi, prasyarat, journey, sesi, flowchart, Full HTML, S02-A/S02-B, Three-Step, Gerbang PASS readiness, validasi penguasaan dasar, strategi cepat, transfer, item, prompt, opsi, kunci, rubrik, evidence, scoring, visual specification, timing, traceability, approval, serta kontrak yang perlu dipenuhi LMS.

### Objek B — Naskah materi siswa

File:
`materi matematika/sd/materi-final/01-pecahan-senilai.md`

Audit mencakup ketepatan matematika, kesesuaian cakupan, kualitas penjelasan untuk SD, urutan konsep, worked examples, latihan, penyelesaian/kunci, miskonsepsi, strategi, transfer, keterbacaan, dan kesesuaian isi dengan blueprint.

### Hubungan dua objek

**Aturan scope dan hasil:** Jika mandat hanya meminta audit blueprint, jalankan Objek A dan cross-reference ke naskah hanya sejauh diperlukan untuk memeriksa klaim yang dirujuk; jangan mengeluarkan verdict untuk Objek B. Jika audit A+B diminta, audit kedua objek secara terpisah, lalu crosswalk. Catat item yang memerlukan naskah sebagai sumber tetapi tidak termasuk verdict Objek B.


1. Blueprint menetapkan apa yang harus diajarkan, dilatihkan, dinilai, dibuktikan, dan ditelusuri.
2. Naskah materi menunjukkan bagaimana konsep dijelaskan dan diajarkan kepada siswa.
3. Setiap klaim, contoh, teknik, prasyarat, visual, atau strategi dalam naskah harus konsisten dengan cakupan dan tujuan blueprint.
4. Blueprint yang lengkap tidak otomatis membuat naskah berkualitas; naskah yang benar secara matematika tidak otomatis membuktikan blueprint siap.
5. Jangan menyatakan keseluruhan SD-01 LULUS jika salah satu objek yang termasuk ruang lingkup audit belum diperiksa. Nyatakan secara eksplisit bila hanya Objek A atau Objek B yang diperiksa.
6. Jangan mengubah naskah/blueprint yang sudah disetujui secara diam-diam. Catat versi, status approval, perubahan yang diusulkan, dan siapa yang berwenang menyetujuinya.

---

## 2. Paket referensi normatif dan urutan otoritas

Ambil semua file dari branch `main` pada saat audit. Catat commit SHA, blob SHA, versi dokumen, tanggal/status approval, dan tanggal pengambilan. Jangan memakai ingatan, ringkasan percakapan, atau salinan lokal lama sebagai pengganti isi aktual.

### Referensi wajib

Path kanonis pada repository (diverifikasi pada snapshot prompt v2.1):

| Prioritas | Dokumen | Path repository |
|---|---|---|
| 1 | Sumber resmi kurikulum, regulasi, dan kerangka TKA | URL resmi yang relevan; auditor wajib membuka sumber primer aktual |
| 2 | Naskah materi siswa SD-01 | `materi matematika/sd/materi-final/01-pecahan-senilai.md` |
| 3 | Keputusan Owner | Bukti keputusan yang tersedia dan spesifik objek/versi; jangan mengasumsikan semua keputusan berada dalam satu file |
| 4 | Master Blueprint universal | `master-blueprint.md` |
| 5 | Master Blueprint Matematika | `master-blueprint-mat.md` |
| 6 | Acuan TKA Matematika | `acuan-tka-mat.md` |
| 7 | AI Audit Reference universal | `ai-audit-reference.md` |
| 8 | AI Audit Reference Matematika | `ai-audit-reference-mat.md` |
| 9 | Blueprint bab SD-01 | `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md` |
| 10 | Project Rules | `project-rules.md` |

Snapshot prompt v2.1: `master-blueprint.md` v2.9; `master-blueprint-mat.md` v2.0; `acuan-tka-mat.md` v1.4; `ai-audit-reference.md` v1.6; `ai-audit-reference-mat.md` v2.1; `project-rules.md` v1.1; blueprint SD-01 v2.5. Status approval setiap dokumen harus dibaca dari isi aktual, bukan dari tabel ini saja. Khusus `ai-audit-reference.md` v1.6, metadata awal menyebut approval NOT RECORDED/NOT VERIFIED, sementara bagian approval di dalam file memuat status APPROVED; catat sebagai konflik internal dan status approval NOT VERIFIED sampai ada bukti yang merekonsiliasikannya. Jangan menyalin status APPROVED dari satu bagian tanpa menyelesaikan konflik.

Ambil semua file dari branch `main` pada saat audit. Catat commit SHA, blob SHA, versi dokumen, tanggal/status approval, dan tanggal pengambilan. Jangan memakai ingatan, ringkasan percakapan, atau salinan lokal lama sebagai pengganti isi aktual.

**Perhatian versi dan approval:**
- Approval `master-blueprint-mat.md` v2.0 hanya berlaku untuk versi 2.0; tidak diwariskan otomatis.
- Approval `acuan-tka-mat.md` v1.4 hanya berlaku untuk versi 1.4; tidak mengesahkan blueprint bab atau dokumen audit.
- `ai-audit-reference.md` v1.6 memuat konflik metadata approval; jangan menganggapnya APPROVED atau NOT APPROVED secara final sebelum bukti/rekonsiliasi tersedia. Catat status `NOT VERIFIED`.
- Jangan mengasumsikan `ai-audit-reference-mat.md` v2.1 telah disetujui bila bukti approval eksplisitnya tidak tersedia.
- Blueprint SD-01 v2.5 mencatat approval historis Owner untuk v2.2, tetapi v2.5 berstatus NOT NEWLY OWNER-APPROVED. Jangan menulis bahwa v2.5 telah disetujui. Approval historis v2.2 tidak diwariskan ke v2.5.
- Waiver re-audit untuk SD-01 v2.2, bila dirujuk, hanya berlaku pada objek/versi dan batas yang disebut dalam keputusan Owner. Jangan memperluas waiver ke v2.5 atau dokumen lain.
- Persetujuan standar tidak otomatis mengesahkan blueprint bab, perubahan baru, implementasi LMS, aset, produksi, atau deployment.

### Cara menangani konflik sumber

1. Sumber resmi mengendalikan klaim regulasi/kurikulum/TKA.
2. Materi final mengendalikan isi dan metode yang memang diajarkan, sepanjang tidak bertentangan dengan sumber resmi atau keputusan Owner yang sah.
3. Keputusan eksplisit Owner mengendalikan keputusan produk/desain dalam batas objek dan versi yang disetujui; keputusan itu tidak dapat mengubah fakta matematika atau regulasi.
4. Master universal mengendalikan standar lintas mata pelajaran.
5. Master Matematika mengoperasionalkan standar universal untuk domain Matematika.
6. Acuan TKA mengendalikan interpretasi protokol/profil TKA dan timing.
7. Audit reference universal mengendalikan severity, governance, evidence dan format keputusan.
8. Audit reference Matematika menambahkan kontrol domain yang wajib, bukan mengganti standar universal.
9. Blueprint bab mengoperasionalkan seluruh standar di atas untuk SD-01.
10. Bila dua dokumen setara berbeda versi atau saling bertentangan, jangan memilih diam-diam. Catat konflik, dampak, sumber yang dipakai, dan butir yang perlu dikoreksi.
11. Catatan historis, changelog, atau register temuan bukan bukti bahwa isi aktif benar. Periksa langsung isi bagian yang dirujuk.

---

## 3. Mode kerja auditor

Pilih dan nyatakan satu mode sebelum membuka materi temuan terdahulu.

### Mode A — Fresh-room / re-audit independen LLM

### 3.1 Protokol isolasi fresh-room untuk LLM eksternal

Fresh-room adalah kondisi proses yang harus dibuktikan, bukan label yang cukup ditulis oleh auditor. Untuk Mode A:

1. Jalankan audit pada percakapan/sesi baru yang tidak memuat percakapan penulis, laporan audit lama, register finding, atau hasil audit internal. Jika platform tidak dapat menjamin konteks baru, nyatakan keterbatasan dan jangan klaim fresh-room.
2. Berikan hanya mandat, prompt audit, daftar/path referensi normatif, dan artefak target yang diperlukan. Jangan berikan §15.4, §15.6, register finding lama, changelog koreksi, atau verdict terdahulu sebelum verdict awal dibekukan.
3. Auditor harus mencatat sendiri sumber yang berhasil/tidak berhasil diakses, versi, commit/blob SHA, dan batas akses. Jangan menganggap dokumen tersedia hanya karena disebut dalam prompt.
4. Auditor menyerahkan dan mengunci (a) verdict awal, (b) daftar finding, (c) severity, (d) acceptance criteria, (e) ledger item-level, dan (f) daftar sumber sebelum menerima materi historis.
5. Setelah paket awal dikunci, baru berikan temuan lama untuk reconciliation. Auditor tidak boleh menghapus finding awal hanya agar cocok dengan catatan penulis; perubahan penilaian harus disertai bukti baru dan alasan eksplisit.
6. Catat nama/model LLM, provider/platform bila diketahui, tanggal, versi prompt, mode, scope, apakah sesi baru, file yang diberikan, dan apakah browsing/repository access tersedia. Jangan mengklaim isolasi teknis yang tidak dapat diverifikasi.
7. Jika auditor telah melihat materi historis sebelum mengunci verdict, klasifikasikan sebagai Mode B / NON-BLIND, bukan Mode A.


Tujuan: memperoleh penilaian mandiri atas baseline terbaru, tanpa bias dari verdict auditor sebelumnya.

1. Baca brief audit, project rules, master universal, master Matematika, acuan TKA, audit references yang berlaku, sumber resmi, dan blueprint target. Baca naskah siswa secara penuh hanya bila scope mencakup Objek B; untuk Objek A, buka bagian naskah hanya bila dibutuhkan sebagai sumber silang yang dirujuk blueprint.
2. Catat SHA/versi/status dan batas bukti.

**Default audit Mode A untuk mandat blueprint SD-01:** Objek A saja. Objek B tidak otomatis menjadi objek audit hanya karena path-nya tercantum.
3. Jangan membaca laporan audit sebelumnya, komentar reviewer, register finding historis, atau jawaban penulis sampai verdict awal, daftar temuan, severity, dan acceptance criteria auditor sendiri telah dibekukan.
4. Bandingkan hasil fresh-room dengan register lama hanya setelah verdict awal selesai. Perbedaan harus dijelaskan; jangan mengubah temuan hanya untuk menyamai register lama.
5. Nyatakan secara eksplisit bahwa pemeriksaan dilakukan fresh-room oleh LLM; jangan mengklaim review manusia/ahli atau validasi empiris.

Jika isolasi fresh-room tidak dapat diverifikasi, laporkan Independensi = NOT VERIFIED dan lanjutkan penilaian isi sebagai audit terbatas/non-blind sesuai bukti yang tersedia. Gunakan NOT AUDITABLE hanya untuk bagian yang artefak intinya tidak tersedia. Jangan mengisi kekosongan dengan ingatan.

### Mode B — Audit internal / consistency audit

Tujuan: memeriksa integritas versi aktif, konsistensi lintas file, tindakan penulis, perubahan, dan status closure.

1. Baca semua dokumen pengendali dan riwayat temuan yang relevan.
2. Verifikasi setiap klaim closure terhadap isi aktual pada commit terbaru.
3. Periksa prompt, opsi, kunci, rubrik, evidence, visual reference, traceability, dan flowchart pada lokasi sumbernya, bukan hanya daftar status.
4. Tandai tindakan penulis sebagai AUTHOR-ADDRESSED / AUTHOR-FIXED sampai benar-benar diverifikasi oleh auditor yang berwenang.
5. Audit internal oleh penulis tidak boleh dilabeli fresh-room independen.
6. Jika auditor adalah LLM yang membantu penulis dan tidak memiliki pemisahan independensi, sebut audit tersebut INTERNAL / NON-BLIND.

### Mode C — Audit gabungan dua objek

Gunakan bila Objek A dan Objek B diperiksa bersama. Jalankan pemeriksaan blueprint dan naskah secara terpisah dahulu, lalu lakukan crosswalk. Jangan membiarkan hasil baik pada satu objek menutupi kegagalan objek lain.

---

## 3.2 Protokol akses repository dan pemulihan akses

### A. Search engine bukan bukti akses file

Pencarian search engine yang tidak menghasilkan hasil bukan bukti bahwa repository/file GitHub tidak tersedia. Pengambilan file harus diuji melalui URL langsung atau konektor repository yang sesuai. Catat metode dan hasil aktual; jangan menyimpulkan seluruh repository gagal diakses hanya dari satu metode.

### B. Klasifikasi akses per file

Gunakan satu status untuk setiap file:

- `FULLY_READ`: isi lengkap berhasil diperoleh dan dapat diperiksa.
- `PARTIALLY_READ`: hanya sebagian isi berhasil diperoleh; catat rentang yang terbaca.
- `METADATA_ONLY`: metadata/commit/blob tersedia, tetapi isi tidak diperoleh.
- `ACCESS_FAILED`: upaya akses langsung yang tersedia telah dilakukan dan gagal; sebutkan metode serta error aktual.
- `NOT_ATTEMPTED`: belum dicoba.
- `NOT_AVAILABLE_IN_SESSION`: metode/konektor yang diperlukan memang tidak tersedia pada sesi/platform.
- `NOT_REQUIRED`: tidak diperlukan untuk scope audit yang ditetapkan.

Jangan menyatukan status file-file tersebut menjadi satu pernyataan umum bahwa repository tidak dapat diakses.

### C. Prioritas dokumen dan dampak ketidaktersediaan

Gunakan klasifikasi berikut untuk mengatur kelanjutan pekerjaan, bukan untuk mengubah hierarki otoritas pada §2:

| Prioritas operasional | Dokumen | Dampak jika tidak tersedia |
|---|---|---|
| P0 | Blueprint SD-01 yang menjadi objek audit | Substansi Objek A tidak dapat diaudit tanpa isi blueprint. |
| P1 | Master Blueprint universal dan Matematika | Gate yang bergantung pada standar tersebut menjadi NOT VERIFIED; kontrol internal blueprint yang tidak bergantung padanya tetap dapat diperiksa. |
| P1 | AI Audit Reference universal dan Matematika | Severity/governance yang tidak dapat diverifikasi harus dibatasi atau NOT VERIFIED; jangan mengarang standar pengganti. |
| P1 | Acuan TKA dan sumber resmi | Klaim kurikulum/TKA terkait tidak dapat dinyatakan terverifikasi; audit matematika/desain lain yang independen dari klaim tersebut tetap dapat dilakukan. |
| P2 | Naskah siswa SD-01 | Batasi cross-reference yang memerlukan naskah; Objek B tetap NOT IN SCOPE pada mandat default. |
| P2 | Project Rules dan bukti keputusan Owner | Status governance/approval yang memerlukan dokumen tersebut menjadi NOT VERIFIED. |

Prioritas operasional ini tidak mengizinkan auditor mengabaikan sumber wajib untuk gate yang memang bergantung padanya.

### D. Penggunaan lampiran dan snapshot pengguna

Jika pengguna menyediakan file atau salinan dokumen:

1. Periksa artefak yang benar-benar tersedia dan catat nama file serta cakupan isinya.
2. Catat versi dokumen dan SHA-256 jika dapat dihitung; jangan mengarang SHA.
3. Bedakan file lampiran dari baseline repository yang diverifikasi langsung.
4. Gunakan lampiran untuk audit terbatas bila isi dan cakupannya memadai.
5. Hanya nyatakan cocok dengan `main` jika commit/blob SHA atau isi dapat dicocokkan dengan bukti repository yang aktual.
6. Jangan meminta ulang artefak yang telah tersedia dalam sesi.

### E. Kapan verdict NOT AUDITABLE digunakan

- `NOT AUDITABLE` berlaku untuk file/gate yang bukti intinya tidak tersedia.
- `PARTIAL AUDIT` berlaku bila sebagian substansi objek tetap dapat dinilai dari bukti yang benar-benar dibaca.
- Verdict keseluruhan `NOT AUDITABLE` hanya digunakan bila artefak inti objek audit tidak tersedia sehingga tidak ada penilaian substantif yang dapat dilakukan.
- Jangan menyatakan PASS pada gate yang memerlukan bukti wajib yang hilang.

### F. Independensi dan akses adalah dua dimensi terpisah

Laporkan:
- **Independensi:** `FRESH-ROOM DECLARED`, `NON-BLIND`, atau `NOT VERIFIED`.
- **Akses baseline:** `REPOSITORY VERIFIED`, `USER-SUPPLIED SNAPSHOT`, `PARTIAL`, atau `FAILED`.

Jangan menyimpulkan kegagalan akses repository sebagai bukti sesi bukan fresh-room. Jangan pula mengklaim isolasi teknis fresh-room jika platform tidak menyediakan bukti tersebut.

---

## 4. Prosedur awal dan penguncian baseline

### 4.1 Manifest baseline wajib

Buat tabel manifest untuk seluruh file yang benar-benar diakses: path kanonis, branch/ref, commit SHA, blob SHA, versi dokumen, tanggal dokumen, status approval, approver/scope bila tercatat, akses penuh/parsial, dan hasil verifikasi. Untuk snapshot penyusunan prompt v2.1, HEAD `main` yang teramati adalah `018e2bf3916455868fae90fc8de3e0e6e2e64d91`; auditor harus mengambil ulang HEAD. Bila tidak tersedia akses ke commit/blob SHA atau isi lengkap, tandai keterbatasan dan jangan mengklaim baseline terkunci.

Sebelum memberi temuan:

1. Ambil HEAD branch `main` dan commit SHA. Snapshot prompt v2.1 adalah blueprint v2.5, blob SHA `c98c984f11b28960e96ca5bfb64ca305bfd6cb8c`; ini bukan pengganti fetch aktual. Jika HEAD memuat versi lebih baru, gunakan versi aktual dan dokumentasikan perbedaannya.
2. Fetch semua dokumen wajib dan catat blob SHA setiap file.
3. Catat versi, tanggal, status, approver, scope approval, waiver, serta perubahan sejak baseline audit terakhir.
4. Verifikasi file target benar, bukan duplikat/versi lama.
5. Baca setiap file target secara utuh. Jika terpotong oleh limit pembacaan, lanjutkan rentang sampai lengkap.
6. Buat inventory artefak: sesi, skill, prerequisite, item, opsi, kunci, rubric profile, Asset ID, evidence, target_time, flowchart, dan referensi sumber.
7. Catat semua file dengan klasifikasi akses per-file pada §3.2. Bedakan ACCESS_FAILED, NOT_AVAILABLE_IN_SESSION, PARTIALLY_READ, dan NOT_ATTEMPTED; jangan mengarang pengganti.
8. Jangan mengubah branch selain `main`. Jangan melakukan push, commit, merge, deploy, atau mutasi produksi bila tidak ada izin yang eksplisit.
9. Jika tugas meminta revisi langsung, lakukan perubahan dengan perubahan sekecil dan sekonsisten mungkin, lalu fetch ulang file dan verifikasi blob SHA/HEAD.

**Larangan baseline:** tidak boleh mengutip hasil audit lama sebagai bukti bahwa versi terbaru sudah lulus. Tidak boleh menyatakan CI PASS tanpa workflow/status aktual pada commit yang diperiksa.

---

## 5. Alur induk pedagogis Matematika

Urutan wajib dari Master Blueprint Matematika v2.0:

**Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru.**

Pemetaan fungsional untuk audit SD-01:

- **Pahami:** orientasi singkat/pengaktifan konteks. Bukan remediasi dan bukan alasan untuk menambah materi inti sebelum diagnosis.
- **Matangkan Prasyarat:** S00 diagnosis wajib bagi semua murid; SP1/SP2 hanya diberikan bila gap relevan terkonfirmasi.
- **Gerbang PASS readiness:** keputusan kesiapan prasyarat setelah evidence cukup. Bukan S00, bukan final test, dan bukan validasi penguasaan Three-Step.
- **Terapkan Three-Step:** S01 Full HTML inti wajib bagi semua murid, termasuk siswa yang siap pada pretest.
- **Validasi penguasaan dasar:** setelah pengajaran dan latihan Three-Step, sebelum strategi cepat. Ini keputusan berbeda dari Gerbang PASS readiness.
- **Kuasai strategi cepat:** hanya setelah presisi penguasaan dasar terpenuhi.
- **Transfer:** tugas baru yang mengubah konteks, representasi, atau struktur secara bermakna; jangan menghitung evidence yang sama dua kali.

**Khusus domain Matematika:** istilah, metode, skill, urutan, dan aturan domain Matematika tidak boleh dipaksakan ke mata pelajaran lain.

---

## 6. Gate A — batas materi dan kebenaran matematika

Periksa seluruh klaim matematika pada blueprint dan naskah:

1. Definisi pecahan, whole, bagian sama besar, pembilang, penyebut.
2. Makna pecahan sebagai bagian dari satu keseluruhan atau konteks kelompok yang sesuai.
3. Perbedaan nilai proporsi dengan kuantitas absolut.
4. Kesetaraan pecahan dengan gambar, model area/batang, garis bilangan, dan notasi.
5. Perkalian/pembagian pembilang dan penyebut oleh faktor sama yang tidak nol.
6. Syarat pembagian: faktor membagi pembilang dan penyebut; untuk bentuk paling sederhana, FPB pembilang dan penyebut = 1.
7. Kebenaran operasi, satuan, rasio, koordinat, label, dan kesimpulan.
8. Validitas kontra-contoh dan distraktor.
9. Tidak ada teknik atau operasi di luar cakupan materi/sumber yang diizinkan tanpa justifikasi serta pengajaran prasyarat.
10. Hasil kali silang hanya pemeriksaan/alternatif lanjutan dengan penyebut tidak nol; jangan menjadikannya fondasi pemahaman pecahan senilai.

### Dua konstruk whole yang wajib dibedakan

- Jika ukuran dua whole secara eksplisit berbeda dan proporsinya sama, bagian absolutnya berbeda; whole yang lebih besar menghasilkan bagian absolut lebih besar.
- Jika ukuran whole tidak tersedia, kuantitas absolut tidak dapat ditentukan hanya dari proporsi.

Jangan memberi kunci “tidak dapat ditentukan” pada situasi pertama. Jangan memberi jawaban volume/panjang absolut pada situasi kedua tanpa data whole.

Untuk setiap kesalahan, berikan hitungan/koreksi mandiri dan jelaskan dampaknya terhadap konstruk, kunci, skill, dan transfer.

**BLOCKER** bila prosedur/rumus inti salah atau menghasilkan jawaban salah. Gunakan severity universal sesuai dampak; kesalahan minor pada notasi tidak boleh dinaikkan tanpa alasan dampak.

---

## 7. Gate B — kurikulum dan TKA

1. Verifikasi kerangka TKA SD/MI yang berlaku dari sumber resmi Pusat Asesmen Pendidikan/Kemendikdasmen. Baca sumber primer, bukan hanya kutipan dokumen internal.
2. Verifikasi Perka BSKAP Nomor 047/H/AN/2025 tentang Kerangka Asesmen TKA SD/MI dan SMP/MTs pada versi/salinan resmi yang berlaku.
3. Periksa CP Matematika yang relevan dari regulasi resmi yang sesuai; gunakan CP untuk memahami pembelajaran/prasyarat, bukan sebagai batas maksimum otomatis bagi TKA.
4. Bedakan kompetensi yang tercantum dalam kerangka TKA, contoh soal resmi, soal buatan Les Cadas, dan klasifikasi internal.
5. Jangan mengklaim frekuensi kemunculan, bobot, distribusi tahun, level kesulitan resmi, atau prediksi ujian jika sumber resmi tidak mendukungnya.
6. Soal buatan Les Cadas harus dilabeli simulasi/latihan internal; jangan disebut soal resmi TKA.
7. Catat sumber, penerbit/lembaga, judul, nomor/tahun regulasi, tanggal akses, bagian yang benar-benar diperiksa, fakta yang didukung, dan batas interpretasi.

Jika sumber primer tidak dapat diakses, tandai klaim yang relevan NOT VERIFIED; jangan membuatnya PASS hanya karena blueprint mengutip URL.

---

## 8. Gate C — journey, sesi, dan kontrak artefak

Periksa identitas sesi, assignment, prasyarat, urutan, input, output, exit criteria, serta transisi. Diagram harus konsisten dengan tabel sesi dan isi rinci.

### S00, SP1, SP2

- S00 pretest prasyarat wajib untuk semua siswa; item diagnostik tidak menjadi bukti mastery core.
- BLANK/INVALID atau evidence tidak cukup tidak boleh diubah menjadi INCORRECT atau gap otomatis.
- Status prasyarat harus dapat ditafsirkan per Prerequisite ID/Skill ID.
- SP1 hanya untuk gap konsep/meaning/whole yang terkonfirmasi.
- SP2 hanya untuk gap operasi yang terkonfirmasi; cek perkalian/pembagian, representasi, retest, siklus A/B, dan batas faktor/prasyarat yang dinyatakan master.
- Pastikan kondisi NEEDS_REVIEW/probe alternatif jelas dan tidak membuat loop tak berujung.

### S01 — Full HTML inti

- Harus satu pengalaman belajar inti dalam satu Full HTML utuh dan wajib bagi semua murid.
- Video dan H5P Interactive Video boleh menjadi komponen internal; bukan pengganti keseluruhan S01.
- Periksa kesesuaian tujuan, penjelasan, media, checkpoint, latihan terbimbing, feedback, gate, dan completion.
- Segmen strategi cepat tidak boleh ditampilkan sebelum validasi penguasaan dasar pasca-Three-Step.
- Pastikan isi HTML dapat dipahami sebagai pelajaran lengkap, bukan hanya player video/kuis.

### S02-A — presisi teknik/proses dan jawaban

Fase wajib A1–A5:
- A1 diagnosis teknik dan pola kesalahan;
- A2 latihan terbimbing untuk prosedur Three-Step yang benar;
- A3 latihan mandiri tanpa bantuan;
- A4 variasi dan transfer;
- A5 validasi presisi memakai item baru.

Untuk setiap fase, periksa keberadaan tujuan, Skill ID, set item/varian, instruksi siswa, urutan aktivitas, bantuan/hint, feedback, evidence, exit criteria, dan aturan remediasi. A5 wajib memakai item baru yang tidak pernah digunakan sebagai bukti formatif sebelumnya. Pada blueprint v2.5, periksa kontrak A1–A5 yang aktif dan crosswalk item aktual per fase. Snapshot v2.5 mencatat A1 diagnosis memakai item yang sudah ada; A2 guided variants; A3 delapan item baru; A4 delapan item baru; A5 delapan item validasi baru. Jangan menganggap label fase atau jumlah item sebagai bukti kelengkapan. Verifikasi satu per satu tujuan, Skill ID, prompt, stimulus, opsi/kunci, feedback, evidence, exit criteria, dan novelty A5 terhadap semua item formatif sebelumnya.

Kelulusan harus menilai **presisi teknik/proses dan presisi jawaban secara bersamaan** per Skill ID. Kecepatan bukan kriteria lulus S02-A. Setiap fase memiliki tujuan, item, feedback, error code, evidence, exit criteria, dan remediasi yang dapat ditelusuri.

### S02-B — kecepatan dan manajemen waktu

Snapshot v2.5 memuat enam item: `S02-B1-01`, `S02-B1-02`, `S02-B2-01`, `S02-B2-02`, `S02-B3-01`, dan `S02-B3-02` (dua per fase). Auditor wajib memverifikasi isi, Skill ID, key, timing guardrail, dan kriteria performa aktual pada blueprint yang di-fetch; jangan menganggap daftar ID ini tetap jika versi blueprint berubah.

S02-B wajib tersedia pada setiap bab Matematika, tetapi hanya dibuka setelah S02-A lulus:
- B1 kelancaran dengan tekanan waktu minimal/tanpa timer ketat;
- B2 benchmark waktu per item setelah target direview dan dikalibrasi;
- B3 latihan campuran/simulasi paket berbatas waktu dan manajemen alokasi.

Periksa bahwa S02-B benar-benar merupakan paket/fase konten terpisah dari S02-A dan tidak sekadar satu tombol timer setelah latihan presisi. Verifikasi bank item/paket, Skill ID, kategori kesulitan, target waktu per item, aturan membaca/mulai/berhenti timer, akurasi dan presisi proses yang dipantau, strategi alokasi waktu, serta kriteria exit tiap fase. B2/B3 tidak boleh memakai target numerik yang belum ditetapkan dan dikalibrasi. Bila target belum tersedia, aktivitas waktu harus berstatus observasi non-penilaian; jangan mengarang target.

Akurasi, presisi proses, jawaban, dan waktu harus dipantau terpisah. Kecepatan tanpa presisi bukan keberhasilan.

**Aturan pengembalian:** ketika presisi teknik/proses atau jawaban turun di bawah kriteria S02-A, hentikan progresi timed dan kembalikan siswa ke fase S02-A sesuai Skill ID/error code. Setelah remediasi, validasi presisi ulang dengan item baru sebelum siswa melanjutkan S02-B. Flowchart harus menunjukkan alur kembali tersebut.

### S-FINAL, S-REMED, S-RETEST

- Final test menilai mastery dan transfer; tidak otomatis menjadi latihan waktu.
- Gap harus dipetakan ke Skill ID/error code dan aktivitas remediasi konten yang tepat.
- Retest menggunakan item baru/paralel dengan skill dan tuntutan sebanding.
- Jangan menganggap mengganti angka atau warna saja membuktikan novelty.
- Evidence berbantuan hint atau pengulangan item yang sama tidak boleh dihitung sebagai dua bukti independen.

---

## 9. Gate D — Three-Step Solutive Learning

Three-Step Matematika wajib diterapkan secara substantif pada jenis soal yang relevan:

1. **SIAPKAN:** pahami yang ditanyakan dan diketahui, pilih informasi relevan, tentukan model/representasi serta strategi.
2. **KERJAKAN:** lakukan operasi inti; tampilkan proses, sub-operasi, transformasi, dan jawaban antara yang diperlukan.
3. **SELESAIKAN:** tulis kesimpulan/jawaban, satuan bila ada, serta cek kewajaran dan kebenaran.

Periksa tindakan nyata siswa, bukan sekadar label tiga langkah. Untuk soal konteks, Question Detective/pemodelan dilakukan sebelum Three-Step. Untuk item simbolik, jangan memaksakan narasi DITANYAKAN/DIKETAHUI yang tidak berguna.

Tentukan apakah contoh, latihan, dan asesmen benar-benar mengukur proses yang dinyatakan. Untuk belajar mandiri, evidence wajib harus dapat dinilai otomatis secara deterministik; gunakan PG, PGK MCMA, PGK kategori, atau isian terstruktur yang memiliki aturan normalisasi eksplisit. Uraian bebas hanya aktivitas tambahan yang dinilai guru langsung, bukan completion/mastery wajib otomatis.

---

## 10. Gate E — Gerbang PASS readiness, validasi dasar, strategi cepat, transfer

### Gerbang PASS readiness

- Memeriksa readiness prasyarat setelah S00 dan remediasi prasyarat yang relevan.
- Evidence cukup dan dapat ditafsirkan per Skill ID.
- Tidak menguji materi inti yang belum diajarkan.
- Bukan sekadar skor total; jangan ada kompensasi lintas skill tanpa dasar.
- Evidence konflik, invalid, atau tidak cukup → NEEDS_REVIEW/probe alternatif, bukan auto-pass/auto-fail.

### Validasi penguasaan dasar pasca-Three-Step

- Keputusan terpisah dari readiness gate.
- Dilakukan setelah siswa diajar dan berlatih Three-Step.
- Mengukur presisi proses dan jawaban sebelum strategi cepat dibuka.
- Kriteria harus terukur per Skill ID dan memiliki bukti item berbeda.

### Tiga Langkah Cepat

Audit setiap strategi untuk:
- syarat kapan strategi berlaku;
- alasan/bukti matematis;
- langkah yang dapat diikuti siswa;
- contoh valid;
- kontra-contoh/batas penggunaan;
- cara mengecek hasil;
- prasyarat yang dibutuhkan;
- risiko miskonsepsi.

Strategi cepat bukan pengganti metode dasar. Jangan menyebutnya paling cepat/efektif tanpa studi atau bukti relevan. Bila tidak ada strategi cepat yang lebih sesuai, catat demikian dan pertahankan metode dasar.

### Transfer

Transfer harus menguji penerapan pada konteks/representasi/struktur baru yang mengukur skill terkait. Nilai kesetaraan konstruk dan tingkat tuntutan; jangan menyamakan novelty dengan perubahan angka atau tata letak kosmetik.

---

## 11. Gate F — item, opsi, kunci, scoring, dan normalisasi

Lakukan pemeriksaan item-level untuk seluruh item aktif, tidak hanya sampel atau contoh yang dipilih.

Untuk setiap item, verifikasi:

1. Item ID dan versi item.
2. Sesi/source reference, primary Skill ID, prerequisite ID bila relevan.
3. Tujuan/konstruk dan alasan item diposisikan pada sesi tersebut.
4. Prompt dan stimulus lengkap.
5. Semua opsi, distraktor, exact-set key, jawaban numerik, unit, serta jawaban antara yang diwajibkan.
6. Format respons dan scoring_basis.
7. Rubric profile dan komponen evidence yang diwajibkan.
8. Error code, feedback, hint, dan remediasi.
9. Asset ID/varian yang tepat atau keterangan tidak menggunakan aset.
10. Accuracy criterion dan independence-of-evidence.
11. Timing mode/target waktu bila relevan.
12. Mapping ke matriks traceability dan bank rubrik.

### PGK MCMA

- Instruksi multi-select harus eksplisit.
- Opsi harus spesifik terhadap prompt/stimulus; distraktor memetakan miskonsepsi tertentu.
- Exact-set answer key wajib menyebut seluruh himpunan opsi benar.
- Jika exact-set, satu opsi benar terlewat atau satu opsi salah dipilih berarti respons tidak tepat.
- Jika ada partial credit, rumus/aturan parsial harus tertulis; jangan diasumsikan.
- Periksa answer leakage: opsi tidak boleh memberi petunjuk yang membocorkan jawaban tanpa penalaran yang dimaksud.
- Perubahan prompt, opsi, stimulus, atau urutan opsi memicu pemeriksaan ulang key, scoring, feedback, dan item_version.

### Isian angka/pecahan/teks pendek

Nyatakan format, satuan, bentuk ekuivalen yang diperbolehkan, normalisasi, toleransi, urutan field, dan penanganan blank/invalid. Jangan mengizinkan ekuivalensi jika prompt meminta bentuk paling sederhana atau jawaban unit-spesifik tanpa aturan eksplisit.

---

## 12. Gate G — novelty, dependensi visual, dan evidence

### Novelty dan independensi evidence

Bandingkan pasangan/klaster:
- materi sumber dan worked example;
- worked example → checkpoint;
- checkpoint → gate;
- gate → S-FINAL;
- S-FINAL → retest;
- prerequisite/SP → item core;
- latihan → transfer.

Bandingkan prompt, stimulus, angka, representasi, struktur penalaran, operasi respons, opsi, dan tuntutan kognitif. Pengulangan untuk scaffolding boleh dipertahankan jika tujuannya jelas, tetapi tidak boleh dihitung sebagai bukti mastery independen. Retest harus mengukur Skill ID sama dengan item baru/tuntutan sebanding.

### Aset visual

Periksa seluruh Asset ID/varian yang dipakai:
- kecocokan whole, jumlah partisi, arsiran, ukuran, skala, label, orientasi, proporsi, satuan, dan relasi matematis;
- apakah source visual tersedia atau baru berupa spesifikasi;
- apakah setiap item memakai varian yang benar;
- alt text, deskripsi, alternatif nonvisual, kontras, fokus, keyboard/tap, dan pembaca layar pada level spesifikasi.

Jangan menyebut file aset tersedia bila tidak ada. Bedakan SPECIFIED, SOURCE EXISTS, REVIEWED, APPROVED, dan RUNTIME-TESTED. Jika aset belum diproduksi, catat ASSET NOT PRODUCED/NOT VERIFIED; hal ini dapat non-blocking terhadap kelengkapan dokumen bila spesifikasi memadai, tetapi item visual belum siap produksi sampai aset benar tersedia dan ditinjau.

### Evidence

Periksa apakah evidence benar-benar dapat menunjukkan konstruk yang dinyatakan: jawaban, proses, alasan, representasi, waktu, penggunaan hint, dan status respons. Jangan menghitung ulang satu respons sebagai bukti independen. Jangan mengklaim mastery hanya dari kecepatan atau skor agregat.

---

## 13. Gate H — timing dan acuan TKA

Timing Matematika wajib dibaca bersama `acuan-tka-mat.md` v1.4 dan ketentuan timing pada `master-blueprint-mat.md` v2.0.

Bedakan secara tegas:
1. ritme agregat paket TKA (rata-rata aritmetis dari durasi dan jumlah butir, bukan target/hard limit setiap item);
2. benchmark desain editorial per item Easy 60 detik, Medium 90 detik, Hard 120 detik;
3. target_time_sec individual SD-01;
4. actual_time siswa dari observasi/pilot.

Owner menyetujui kerangka benchmark internal Easy/Medium/Hard 60/90/120 detik pada 3 Januari 2027 sebagai benchmark desain yang perlu dikalibrasi. Persetujuan itu **bukan** hasil kalibrasi empiris dan tidak otomatis menetapkan difficulty/target untuk setiap item SD-01.

Periksa:
- apakah semua target waktu yang diisi punya klasifikasi/item rationale dan dasar kalibrasi;
- apakah item belum terkalibrasi tetap `NOT_CALIBRATED`, tanpa angka rekaan;
- apakah S02-A menjaga akurasi/presisi tanpa timer sebagai syarat lulus;
- apakah S02-B memisahkan presisi dan waktu;
- apakah target waktu pada latihan timed baru digunakan sesudah presisi lulus dan target item/paket memadai;
- apakah actual_time diperlakukan sebagai observasi, bukan bukti mastery otomatis;
- apakah latihan campuran/simulasi mengajarkan alokasi waktu paket, bukan sekadar timer seragam per item;
- apakah penurunan presisi memicu kembali ke S02-A.

Jangan mengubah 150 detik rata-rata paket menjadi hard limit universal per item. Jangan mengklaim 60/90/120 sebagai ketentuan resmi TKA.

---

## 14. Gate I — kualitas bahasa dan pengalaman siswa SD

Saat mengaudit naskah, baca seolah-olah sedang mengajar murid SD kelas sasaran.

- Kalimat pendek, konkret, hangat, dan akurat.
- Makna dan representasi mendahului aturan/rumus.
- Istilah dijelaskan saat pertama dipakai.
- Satu ide baru per bagian kecil.
- Hindari istilah audit/riset dalam narasi siswa.
- Tiga langkah merupakan alur pikir, bukan format kaku yang menghilangkan penjelasan.
- Jangan ulang definisi/contoh tanpa fungsi pedagogis.
- Bedakan narasi siswa dari catatan guru/audit.
- Sediakan contoh kerja, latihan mandiri, feedback, remediasi, dan cek hasil.
- Visual harus membantu konsep; jangan memakai dekorasi yang mengaburkan whole/partisi/rasio.
- Jangan membuat klaim “mudah”, “tercepat”, atau “efektif” tanpa alasan/bukti.

Jika kualitas bahasa/urutan tidak baik, revisi substantif paragraf dan aktivitas. Jangan menyelesaikannya dengan menambah heading atau checklist.

---

## 15. Gate J — traceability dan konsistensi lintas dokumen

Buat crosswalk yang menghubungkan:

`Sumber/kompetensi → topik → Prerequisite ID → Skill ID → sesi → prompt/item → stimulus/Asset ID → format respons → key/rubric → error code → evidence → timing → acceptance criteria → LMS need`.

Periksa:
- jumlah item dan ID unik;
- seluruh item SD-01 pada matriks versi yang diaudit. Snapshot v2.5 memiliki 122 baris dan 122 Item ID unik; jumlah aktual wajib dihitung ulang dari file yang diambil.
- 13 kolom matriks dan delimiter konsisten;
- item_version berbeda dari versi dokumen;
- setiap rubric_profile terdefinisi dan terhubung ke item;
- setiap Asset ID valid, sesuai varian, dan tidak menunjuk file yang telah dihapus;
- setiap prompt, key, rubric, visual, feedback, dan traceability sesuai satu sama lain;
- status aktif tidak bertentangan dengan riwayat historis;
- seluruh referensi versi dokumen pengendali tepat.

Jangan menyatakan seluruh item lengkap hanya berdasarkan jumlah baris; cocokkan setiap ID, field, sumber, dan isi aktual.

---

## 16. Riset eksternal dan pembandingan strategi

### 16.1 Evidence log wajib untuk riset eksternal

Untuk setiap klaim eksternal yang memengaruhi finding atau acceptance, buat evidence log dengan kolom: Claim ID; klaim yang diuji; lembaga/penerbit; judul sumber; URL yang benar-benar dibuka; nomor/tahun regulasi atau versi; tanggal publikasi/pembaruan; tanggal akses; halaman/bagian/paragraf; kutipan singkat atau ringkasan bukti; kesimpulan yang didukung; batas inferensi; status PRIMARY/SECONDARY/NOT VERIFIED. Sumber primer wajib untuk klaim regulasi, CP, kerangka asesmen TKA, dan contoh resmi. Sumber sekunder hanya konteks tambahan.

Jika URL tidak dapat dibuka atau konten tidak dapat diperiksa, catat NOT VERIFIED. URL yang hanya tercantum dalam blueprint bukan bukti bahwa sumber telah diverifikasi. Jangan mengarang tanggal, halaman, nomor regulasi, atau isi sumber.


Gunakan sumber aktual yang benar-benar dibuka/dibaca:
- sumber resmi TKA dan regulasi untuk cakupan;
- CP/panduan resmi untuk konteks kurikulum/prasyarat;
- referensi pedagogi tepercaya untuk keputusan pembelajaran;
- analisis matematis independen untuk membuktikan metode.

Catat judul, penerbit/lembaga, tahun/tanggal, tautan, bagian yang dibaca, klaim yang didukung, dan batas penggunaan. Jangan menyamakan referensi pedagogi internasional dengan aturan TKA Indonesia.

Untuk tipe soal utama, bandingkan metode dasar dengan alternatif yang relevan pada **soal yang sama**:
- kebenaran dan syarat;
- jumlah tahap/keputusan;
- prasyarat;
- beban kognitif yang diperkirakan dan alasan;
- risiko salah;
- visualisasi;
- fleksibilitas;
- efisiensi struktural.

Jangan mengklaim jumlah operasi lebih sedikit berarti lebih cepat pada waktu nyata. Setiap metode diberi disposisi: METODE UTAMA / METODE ALTERNATIF / TIPS TAMBAHAN / TIDAK DIREKOMENDASIKAN.

Minimal bandingkan:
1. Membentuk pecahan senilai dengan (1/3) berpenyebut 6 melalui model batang/area, faktor pengali sama, dan hasil kali silang sebagai pemeriksaan.
2. Menyederhanakan (6/8) atau (12/18) melalui pembagian bertahap dan FPB.

---

## 17. Severity, status temuan, dan keputusan audit

Gunakan definisi severity dan decision dari `ai-audit-reference.md` v1.6 setelah memeriksa konflik status/approval yang dicatat pada §2. Jika konflik konten atau versi memengaruhi definisi, catat dan gunakan definisi severity yang dapat diverifikasi. Audit Reference Matematika v2.1 menambahkan gate domain dan tidak mengganti severity universal.

| Severity | Pemakaian |
|---|---|
| BLOCKER | Kesalahan inti yang membuat desain tidak dapat digunakan/menyebabkan hasil matematis atau keputusan mastery keliru; gerbang keselamatan/kebenaran utama gagal |
| CRITICAL | Risiko serius pada validitas penguasaan, urutan pedagogis, evidence, atau kesiapan siswa yang tidak dapat diterima |
| MAJOR | Kesenjangan substantif pada kompetensi, prasyarat, sesi, item, kunci, scoring, timing, transfer, atau traceability yang memengaruhi hasil belajar/validitas |
| MINOR | Kesalahan terbatas yang tidak merusak konstruk utama tetapi harus diperbaiki |
| OBSERVATION | Risiko/peningkatan yang perlu dipertimbangkan, bukan otomatis syarat lulus |

Gunakan status finding:
- OPEN;
- AUTHOR-ADDRESSED / AUTHOR-FIXED;
- VERIFIED-FIXED (hanya untuk perbaikan yang diperiksa dan terbukti);
- INDEPENDENTLY-CLOSED (hanya jika auditor independen menguji commit baru dan menerima acceptance criteria);
- OWNER-ACCEPTED / OWNER-WAIVED (keputusan owner yang spesifik, bukan closure audit);
- NOT VERIFIED;
- NOT AUDITABLE.

Keputusan akhir:
- **PASS:** tidak ada BLOCKER/CRITICAL/MAJOR terbuka; evidence desain memadai untuk scope audit.
- **PASS WITH CONDITIONS:** tidak ada BLOCKER/CRITICAL; hanya MAJOR yang secara eksplisit diterima sebagai tertunda dengan mitigasi, residual risk, owner/penanggung jawab, tahap penutupan, dan persetujuan yang dapat dibuktikan.
- **CHANGES REQUIRED:** ada BLOCKER/CRITICAL/MAJOR valid yang belum ditutup atau evidence desain tidak memadai.
- **NOT AUDITABLE:** paket sumber/artefak kunci tidak tersedia untuk melakukan penilaian yang diminta.

Tidak ada skor rata-rata yang boleh menutupi BLOCKER/CRITICAL/MAJOR. Jangan menegosiasikan severity untuk mendapatkan PASS. Status LULUS audit desain tidak berarti Owner approval, review independen, runtime PASS, efektivitas empiris, pilot, kalibrasi, atau izin produksi.

### Batas waiver dan approval

- Owner-Waived bukan INDEPENDENTLY-CLOSED.
- Owner-Accepted bukan bukti bahwa temuan telah diperbaiki.
- Audit internal penulis bukan review fresh-room.
- Review LLM eksternal dapat menjadi fresh-room jika benar-benar membaca baseline sendiri dan tidak melihat temuan terdahulu sebelum verdict awal; sebut tetap sebagai LLM review, bukan review manusia/ahli.
- Review ahli Matematika bukan syarat acceptance umum yang boleh ditambahkan auditor secara sepihak. Bila suatu item membutuhkan judgement manusia yang tidak dapat diverifikasi otomatis, nyatakan jenis verifikator yang dibutuhkan pada item itu; jangan menjadikannya kewajiban review ahli menyeluruh.
- Pilot, kalibrasi empiris, runtime, aksesibilitas aktual, produksi H5P/HTML/aset, dan deployment adalah tahap berbeda. Laporkan bila tidak diuji; jangan mengklaim lulus. Jangan jadikan hal-hal tersebut blocker kelengkapan dokumen bila acceptance standard menyatakannya sebagai tahap downstream.

---

## 18. Format temuan wajib

Setiap finding harus mempunyai:

| Field | Isi |
|---|---|
| Finding ID | Unik dan stabil |
| Severity | BLOCKER / CRITICAL / MAJOR / MINOR / OBSERVATION |
| Object | Blueprint / naskah / cross-object |
| Lokasi | Heading, tabel, Item ID, baris, flowchart/node |
| Evidence | Kutipan/data aktual dan rujukan file/versi/commit |
| Expected | Aturan/master/acuan yang dilanggar |
| Actual | Yang tertulis/terjadi pada artefak |
| Impact | Dampak konkret pada pembelajaran, validitas, atau implementability |
| Required correction | Koreksi yang spesifik, bukan saran kabur |
| Acceptance criteria | Kondisi yang harus dapat diuji untuk closure |
| Disposition/status | OPEN/AUTHOR-FIXED/VERIFIED-FIXED/INDEPENDENTLY-CLOSED/dll |
| Verification | Bukti setelah revisi, commit dan blob SHA |

Jangan membuat finding tanpa bukti lokasi. Jangan menandai CLOSED karena paragraf changelog berkata sudah diperbaiki. Jika tidak ada bukti cukup, gunakan NOT VERIFIED.

---

## 19. Protokol revisi langsung dan change control

Bila diminta merevisi file:

1. Lakukan audit baseline dahulu dan simpan daftar finding serta acceptance criteria.
2. Buat perubahan langsung pada file yang menjadi objek mandat saja. File referensi lain tidak boleh diubah tanpa mandat.
3. Jangan mengubah branch selain `main`; jangan membuat branch, PR, atau deploy bila tidak diminta.
4. Jangan mengubah database/produksi, membuat HTML/H5P, membuat aset final, atau cloud resources tanpa izin produksi terpisah.
5. Pertahankan isi yang benar; jangan menulis ulang secara luas tanpa manfaat yang jelas.
6. Jangan menghapus provenance historis. Tandai catatan lama sebagai historis bila sudah tidak berlaku.
7. Jangan menyebut revisi penulis sebagai audit independen.
8. Jika temuan memerlukan keputusan Owner, tandai NEEDS OWNER DECISION; jangan mengambil keputusan atas nama Owner.
9. Bila perubahan satu file membuat referensi lintas dokumen basi, catat dependency dan usulkan perubahan terpisah; jangan mengubah file lain di luar scope.

### Verifikasi pasca-revisi

- Fetch ulang setiap file yang diubah dari `main`.
- Cocokkan blob SHA yang dikembalikan, konten, commit SHA, dan HEAD.
- Periksa seluruh acceptance criteria satu per satu.
- Jalankan pemeriksaan struktural yang relevan, misalnya jumlah ID, keunikan ID, delimiter matriks, field wajib, referensi/Asset ID, hitung ulang aritmetika, dan semua link/versi.
- Jika workflow/CI ada, baca hasil aktual pada exact HEAD. Jika tidak ada, nyatakan tidak ada; jangan klaim PASS.
- Bedakan pemeriksaan statis internal dengan audit independen, runtime, dan validasi empiris.

---

## 20. Keluaran audit

**Output harus cukup agar auditor lain dapat mereproduksi keputusan.** Sertakan manifest baseline, evidence log sumber eksternal, ledger item-level penuh, dan daftar file yang tidak tersedia. Jangan mengganti bukti dengan skor agregat.

### Ringkasan eksekutif

- Mode audit: Fresh-room / Internal / Combined
- Objek yang diaudit: A / B / A+B
- Repository, branch, HEAD commit SHA
- Blob SHA dan versi tiap objek
- Versi referensi pengendali dan status approval
- Verdict keseluruhan dan verdict per objek
- Jumlah temuan per severity
- Batas audit dan hal yang tidak diperiksa

### Matriks gerbang

Untuk default scope Objek A, gate bahasa siswa hanya dinilai pada bagian blueprint yang menentukan microcopy/pengalaman siswa; kualitas naskah siswa tidak diberi verdict. Jika Objek B tidak termasuk scope, tulis `NOT IN SCOPE` untuk verdict naskah.

Berikan PASS / FAIL / NOT VERIFIED / NOT IN SCOPE untuk:
1. Source/version governance;
2. scope dan kebenaran matematika;
3. kurikulum/TKA;
4. prerequisite dan routing;
5. S01 Full HTML;
6. Three-Step;
7. PASS readiness dan validasi penguasaan dasar;
8. Tiga Langkah Cepat dan transfer;
9. S02-A;
10. S02-B dan guardrail presisi;
11. S-FINAL/remediasi/retest;
12. item/opsi/kunci/scoring;
13. novelty/evidence;
14. visual/accessibility specification;
15. timing/TKA;
16. traceability dan cross-document consistency;
17. bahasa dan pengalaman belajar siswa;
18. approval, waiver, dan production boundary.

### Daftar finding

Gunakan format temuan pada §18. Sertakan evidence aktual. Pisahkan temuan desain dari isu runtime/produksi/empiris.

### Audit item-level dan crosswalk

### Ledger item-level wajib (untuk seluruh item aktif)

Lampirkan satu baris untuk setiap Item ID aktif, bukan hanya sampel. Minimal kolom: Item ID; item_version; source/session; primary Skill ID; prerequisite bila ada; format; stimulus/Asset ID; prompt checked; options checked; exact key/answer checked; arithmetic checked; rubric/scoring checked; error code/feedback; evidence criterion; novelty cluster/pair checked; timing mode; target_time_sec; traceability checked; result PASS/FAIL/NOT VERIFIED; finding ID bila ada. Setiap sel harus berisi status yang dapat diaudit, bukan tanda centang tanpa bukti.

Jumlah ledger harus sama dengan jumlah Item ID unik pada matriks aktif. Laporkan jumlah total, diperiksa penuh, tidak diperiksa, NOT VERIFIED, dan duplikat ID. Jika ada item tidak diperiksa penuh, jangan menyatakan item-level audit 100% atau PASS penuh untuk Gate F/J. Bila batas token/konteks menghalangi pemeriksaan, pecah pekerjaan menjadi batch terindeks dan rekonsiliasi seluruh ID; jangan mengurangi scope diam-diam.


Tampilkan jumlah item aktual yang diperiksa, item yang tidak dapat diperiksa, aritmetika yang diuji, exact-set/normalisasi, rubric mapping, dan traceability. Jangan mengklaim seluruh item terverifikasi bila hanya sampel.

### Keputusan dan next action

Tentukan koreksi wajib, temuan tertunda, residual risk, keputusan Owner yang diperlukan, dan acceptance criteria. Jangan menambahkan tugas yang tidak relevan ke scope.

---

## 21. Fokus SD-01 Pecahan Senilai

Periksa secara khusus:
- makna pecahan sebagai bagian dari whole yang dipartisi sama besar;
- pecahan senilai melalui batang/area, garis bilangan, dan simbol;
- whole identik saat membandingkan luas bagian visual;
- invariansi nilai dengan faktor sama pada pembilang dan penyebut;
- pembentukan pecahan senilai dan missing numerator/denominator;
- penyederhanaan bertahap dan FPB;
- validitas klaim serta contoh tandingan;
- hubungan proporsi dengan kuantitas absolut;
- kecukupan data whole yang diketahui/tidak diketahui;
- model konteks bagian/whole dan unit;
- semua Skill ID, prerequisite, item, rubrik, error code, retest, transfer, dan Asset ID pada blueprint;
- batas materi sumber dan cakupan TKA SD.

Snapshot blueprint v2.5 memuat 122 baris matriks dan 122 Item ID unik: 8 READY, 8 A3, 8 A4, 8 A5, dan 6 S02-B (masing-masing dua item untuk B1, B2, B3). Angka ini adalah baseline snapshot, bukan hard-coded acceptance untuk revisi mendatang. Auditor wajib menghitung ulang jumlah/ID aktual dan membuat ledger per-item. Cocokkan setiap item S02-A terhadap A1–A5 dan setiap item S02-B terhadap B1–B3. Verifikasi bahwa keenam item S02-B tidak menggantikan bank presisi S02-A; waktu yang belum dikalibrasi tetap NOT_CALIBRATED dan tidak boleh menjadi kriteria lulus.

---

## 22. Larangan dan batas klaim

JANGAN:
- mengandalkan ingatan percakapan atau file lama;
- membaca laporan lama sebelum verdict awal pada mode fresh-room;
- menganggap changelog sebagai bukti closure;
- mencampur audit naskah dengan audit blueprint;
- menyatakan PASS hanya karena heading/checklist tersedia;
- mengubah BLANK/INVALID/NEEDS_REVIEW menjadi INCORRECT atau auto-fail;
- menganggap variasi angka, warna, atau layout sebagai novelty yang cukup;
- menganggap aset specification sebagai aset final;
- memaksa uraian bebas untuk mastery mandiri;
- memakai timer sebelum presisi terbukti atau target item terkalibrasi;
- menyatakan 60/90/120 detik sebagai aturan resmi TKA;
- menyamakan 150 detik rata-rata paket dengan batas per item;
- menyebut review internal sebagai independen;
- menyebut OWNER-WAIVED sebagai INDEPENDENTLY-CLOSED;
- menyatakan pilot, runtime, accessibility, H5P, CI, atau efektivitas PASS tanpa bukti aktual;
- menjadikan review ahli Matematika menyeluruh sebagai blocker tambahan;
- membuat branch selain `main`, deploy, provision cloud, atau produksi tanpa izin;
- mengubah file HTML sumber/artefak lain yang tidak termasuk scope.

Jika evidence tidak tersedia, nyatakan **NOT VERIFIED**. Jika dokumen/artefak yang dibutuhkan tidak tersedia sehingga penilaian tak dapat dilakukan, nyatakan **NOT AUDITABLE**.

---

## 23. Urutan kerja ringkas bagi LLM auditor

1. Nyatakan mode dan scope.
2. Fetch baseline `main`, catat SHA, versi, approval.
3. Baca seluruh standar pengendali dan sumber.
4. Baca blueprint penuh; baca naskah penuh hanya jika Objek B termasuk scope. Untuk Objek A, periksa hanya rujukan naskah yang diperlukan dan catat batasnya.
5. Pada fresh-room: kunci verdict awal sebelum membaca audit terdahulu.
6. Audit Gate A–J dan seluruh kontrol khusus SD-01.
7. Periksa seluruh item/matriks, bukan sampel saja.
8. Bandingkan blueprint dengan naskah serta seluruh referensi.
9. Tetapkan severity, verdict, residual risk, dan acceptance criteria.
10. Jika diminta revisi, lakukan perubahan hanya pada scope yang diizinkan.
11. Fetch ulang dan verifikasi exact commit/blob/HEAD.
12. Laporkan apa yang diuji, apa yang tidak diuji, dan batas klaim.

---

## 24. Riwayat versi prompt

- **v1.0–v1.2 — 2 Januari 2027:** prompt awal berfokus pada audit naskah siswa; versi sebelumnya membedakan audit naskah dari blueprint teknis tetapi hanya memberi rujukan ke standar audit lama.
- **v2.0 — 3 Januari 2027:** rekonstruksi prompt menjadi protokol audit dua objek; memperbarui rujukan standar dan blueprint SD-01 v2.4; menambahkan mode fresh-room/internal/combined serta governance dan kontrol item-level.
- **v2.1 — 3 Januari 2027:** menyelaraskan baseline blueprint ke v2.5; menetapkan Objek A sebagai default scope dan Objek B sebagai scope opsional eksplisit; menambahkan path kanonis referensi; memperkuat isolasi fresh-room, penguncian baseline, ledger 100% item, pemeriksaan S02-A A1–A5/S02-B B1–B3, bukti riset eksternal, dan rekonsiliasi status approval/versi.\n- **v2.2 — 3 Januari 2027:** menambahkan blok eksekusi wajib di halaman pertama agar LLM langsung menjalankan audit Objek A, tidak meminta klarifikasi mandat yang sudah ditetapkan, mencoba akses GitHub sebelum menyatakan sumber tidak tersedia, melanjutkan audit terbatas bila sebagian sumber gagal, dan memilih mode audit berdasarkan bukti. Perubahan ini memperjelas alur pemakaian; bukan hasil audit blueprint, bukan approval Owner, dan bukan izin produksi.
- **v2.3 — 3 Januari 2027:** memperkuat ketahanan akses repository: membedakan pencarian search engine dari pengambilan file langsung; menetapkan urutan upaya akses yang dapat diverifikasi; mengklasifikasikan status akses per file; menambahkan prioritas operasional dokumen; mengizinkan audit berbasis lampiran dengan provenance yang eksplisit; memisahkan status independensi dari status akses; dan membedakan PARTIAL AUDIT dari NOT AUDITABLE. Kriteria pedagogis, matematika, severity, acceptance, serta scope substantif v2.2 dipertahankan.

## 25. Approval dan batas penggunaan

- Dokumen ini adalah instruksi untuk langsung menjalankan audit blueprint oleh auditor internal Les Cadas maupun LLM eksternal. Default scope-nya Objek A (blueprint) saja; scope A+B harus diminta secara eksplisit. Blok eksekusi di halaman pertama adalah instruksi operasional utama jika dokumen ini ditempelkan sebagai prompt.
- Auditor harus menyatakan versi prompt yang dipakai, mode audit, scope, model/identitas reviewer bila relevan, tanggal, baseline commit, semua file/path/sha yang diakses, status sesi fresh-room, dan semua batas verifikasi.
- Prompt ini tidak menggantikan dokumen standar pengendali. Jika referensi pengendali berubah, auditor wajib membaca versi aktual dan menandai prompt yang tertinggal.
- Perubahan prompt ini tidak menyetujui blueprint SD-01 v2.5, tidak menyatakan naskah telah diaudit ulang, tidak menutup finding lama, dan tidak mengizinkan produksi.
- Approval prompt hanya berlaku jika Owner menyetujuinya secara eksplisit pada versi yang disebutkan. Jangan mengarang approval atau menambahkan status APPROVED tanpa evidence. Pada saat revisi v2.2 ini dibuat, approval Owner untuk prompt v2.2 belum dicatat; statusnya REVISED / READY FOR EXTERNAL LLM REVIEW, bukan APPROVED.
