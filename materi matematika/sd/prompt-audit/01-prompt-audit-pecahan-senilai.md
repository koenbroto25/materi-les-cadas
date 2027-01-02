# PROMPT AUDIT — SD-01 Pecahan Senilai

- **Versi prompt:** 2.0
- **Tanggal:** 3 Januari 2027
- **Objek utama:** Blueprint teknis-pedagogis SD-01 Pecahan Senilai
- **Material ID:** SD-01
- **Naskah siswa:** `materi matematika/sd/materi-final/01-pecahan-senilai.md`
- **Blueprint bab:** `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md`
- **Branch kerja:** `main` saja. Jangan membuat branch lain.
- **Status prompt:** REVISED — instruksi audit terpadu untuk audit internal dan auditor LLM eksternal. Status ini bukan verdict audit atas objek target.
- **Prinsip utama:** audit harus membaca artefak aktual pada branch `main`, menilai konstruk dan bukti secara mandiri, serta memisahkan hasil audit desain dari approval Owner, review independen, produksi, runtime, dan validasi empiris.

---

## 1. Mandat audit dan dua objek yang berbeda

Prompt ini mengatur audit SD-01 dengan dua objek yang saling terkait, tetapi **tidak boleh dicampur status maupun verdict-nya**. Baseline blueprint yang dirujuk untuk audit sekarang adalah **v2.4**. Jika HEAD `main` menunjukkan versi lebih baru, auditor wajib mengikuti isi dan versi aktual serta mencatat perubahan; jangan memaksa audit memakai snapshot v2.4.

### Objek A — Blueprint teknis-pedagogis

File:
`materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md`

Audit mencakup kelengkapan dan kebenaran desain: kompetensi, prasyarat, journey, sesi, flowchart, Full HTML, S02-A/S02-B, Three-Step, Gerbang PASS readiness, validasi penguasaan dasar, strategi cepat, transfer, item, prompt, opsi, kunci, rubrik, evidence, scoring, visual specification, timing, traceability, approval, serta kontrak yang perlu dipenuhi LMS.

### Objek B — Naskah materi siswa

File:
`materi matematika/sd/materi-final/01-pecahan-senilai.md`

Audit mencakup ketepatan matematika, kesesuaian cakupan, kualitas penjelasan untuk SD, urutan konsep, worked examples, latihan, penyelesaian/kunci, miskonsepsi, strategi, transfer, keterbacaan, dan kesesuaian isi dengan blueprint.

### Hubungan dua objek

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

| Prioritas | Dokumen | Versi/status yang diketahui pada 3 Januari 2027 | Fungsi audit |
|---|---|---|---|
| 1 | Sumber resmi kurikulum, regulasi, dan kerangka asesmen TKA yang relevan | Verifikasi versi/tanggal aktual; jangan menganggap snapshot lama masih terbaru | Menentukan batas normatif, kompetensi, jenjang, dan fakta TKA yang boleh diklaim |
| 2 | `materi matematika/sd/materi-final/01-pecahan-senilai.md` | Naskah materi aktual; status historis LULUS AUDIT DESAIN NASKAH MATERI 30 Desember 2026 | Sumber isi dan materi siswa; statusnya hanya berlaku pada naskah yang disetujui |
| 3 | Keputusan Owner yang terdokumentasi dan spesifik objek/versi | Catat bukti dan tanggal; jangan menyimpulkan persetujuan dari perubahan file | Mengatur keputusan eksplisit pemilik dan pengecualian yang sah |
| 4 | `master-blueprint.md` | v2.9; periksa status approval aktual | Standar universal Les Cadas |
| 5 | `master-blueprint-mat.md` | v2.0 — APPROVED khusus versi 2.0 | Standar wajib domain Matematika |
| 6 | `acuan-tka-mat.md` | v1.4 — APPROVED khusus versi 1.4 | Acuan kerangka TKA, profil paket, timing, benchmark, dan batas klaim |
| 7 | `ai-audit-reference.md` | v1.6 — APPROVED khusus versi 1.6 | Aturan audit universal, severity, keputusan, evidence, dan governance |
| 8 | `ai-audit-reference-mat.md` | v2.1; periksa status approval aktual | Checklist dan gerbang audit teknis khusus Matematika |
| 9 | Blueprint bab SD-01 | v2.4 — REVISED; NOT NEWLY OWNER-APPROVED sebagaimana tercatat dalam dokumen | Objek utama audit teknis-pedagogis |
| 10 | `project-rules.md` | Baca versi aktual | Aturan repository, audit independen, approval, dan change control |
| 11 | Dokumen rujukan lain yang disebut secara spesifik | Baca jika tersedia dan relevan | Konteks tambahan; bukan pengganti referensi pengendali |

**Perhatian versi dan approval:**
- Approval `master-blueprint-mat.md` v2.0 hanya berlaku untuk versi 2.0; tidak diwariskan otomatis.
- Approval `acuan-tka-mat.md` v1.4 hanya berlaku untuk versi 1.4; tidak mengesahkan blueprint bab atau dokumen audit.
- Approval `ai-audit-reference.md` v1.6 hanya berlaku pada versi 1.6.
- Jangan mengasumsikan `ai-audit-reference-mat.md` v2.1 telah disetujui bila bukti approval eksplisitnya tidak tersedia.
- Blueprint SD-01 v2.4 mencatat approval historis Owner untuk v2.2, tetapi v2.4 berstatus NOT NEWLY OWNER-APPROVED. Jangan menulis bahwa v2.4 telah disetujui.
- Waiver re-audit untuk SD-01 v2.2, bila dirujuk, hanya berlaku pada objek/versi dan batas yang disebut dalam keputusan Owner. Jangan memperluas waiver ke v2.4 atau dokumen lain.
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

Tujuan: memperoleh penilaian mandiri atas baseline terbaru, tanpa bias dari verdict auditor sebelumnya.

1. Baca brief audit, project rules, master universal, master Matematika, acuan TKA, audit references yang berlaku, sumber resmi, naskah materi, dan blueprint target.
2. Catat SHA/versi/status dan batas bukti.
3. Jangan membaca laporan audit sebelumnya, komentar reviewer, register finding historis, atau jawaban penulis sampai verdict awal, daftar temuan, severity, dan acceptance criteria auditor sendiri telah dibekukan.
4. Bandingkan hasil fresh-room dengan register lama hanya setelah verdict awal selesai. Perbedaan harus dijelaskan; jangan mengubah temuan hanya untuk menyamai register lama.
5. Nyatakan secara eksplisit bahwa pemeriksaan dilakukan fresh-room oleh LLM; jangan mengklaim review manusia/ahli atau validasi empiris.

Jika paket dokumen yang tersedia tidak cukup untuk fresh-room, nyatakan NOT AUDITABLE atau audit terbatas. Jangan mengisi kekosongan dengan ingatan.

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

## 4. Prosedur awal dan penguncian baseline

Sebelum memberi temuan:

1. Ambil HEAD branch `main` dan commit SHA. Verifikasi bahwa path dan isi blueprint yang dibaca sesuai dengan `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md` versi v2.4 atau versi lebih baru yang benar-benar ada di HEAD.
2. Fetch semua dokumen wajib dan catat blob SHA setiap file.
3. Catat versi, tanggal, status, approver, scope approval, waiver, serta perubahan sejak baseline audit terakhir.
4. Verifikasi file target benar, bukan duplikat/versi lama.
5. Baca setiap file target secara utuh. Jika terpotong oleh limit pembacaan, lanjutkan rentang sampai lengkap.
6. Buat inventory artefak: sesi, skill, prerequisite, item, opsi, kunci, rubric profile, Asset ID, evidence, target_time, flowchart, dan referensi sumber.
7. Catat semua file yang tidak tersedia sebagai NOT FOUND / NOT VERIFIED. Jangan mengarang pengganti.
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

Untuk setiap fase, periksa keberadaan tujuan, Skill ID, set item/varian, instruksi siswa, urutan aktivitas, bantuan/hint, feedback, evidence, exit criteria, dan aturan remediasi. A5 wajib memakai item baru yang tidak pernah digunakan sebagai bukti formatif sebelumnya. Delapan item S02-01–S02-08 dalam blueprint SD-01 v2.4 adalah bank latihan inti yang dipetakan ke S02-A; jangan otomatis menganggap delapan item itu telah mencakup seluruh fase A1–A5 atau telah menjadi validasi A5. Periksa crosswalk item ke fase yang benar dan identifikasi fase yang belum memiliki konten/item/evidence memadai.

Kelulusan harus menilai **presisi teknik/proses dan presisi jawaban secara bersamaan** per Skill ID. Kecepatan bukan kriteria lulus S02-A. Setiap fase memiliki tujuan, item, feedback, error code, evidence, exit criteria, dan remediasi yang dapat ditelusuri.

### S02-B — kecepatan dan manajemen waktu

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
- seluruh 84 item SD-01 pada matriks versi yang diaudit (atau jumlah aktual bila blueprint berubah);
- 13 kolom matriks dan delimiter konsisten;
- item_version berbeda dari versi dokumen;
- setiap rubric_profile terdefinisi dan terhubung ke item;
- setiap Asset ID valid, sesuai varian, dan tidak menunjuk file yang telah dihapus;
- setiap prompt, key, rubric, visual, feedback, dan traceability sesuai satu sama lain;
- status aktif tidak bertentangan dengan riwayat historis;
- seluruh referensi versi dokumen pengendali tepat.

Jangan menyatakan 84/84 lengkap hanya berdasarkan jumlah baris; cocokkan ID, field, sumber, dan isi aktual.

---

## 16. Riset eksternal dan pembandingan strategi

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

Gunakan definisi severity dan decision dari `ai-audit-reference.md` v1.6. Audit Reference Matematika v2.1 menambahkan gate domain dan tidak mengganti severity universal.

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

Berikan PASS / FAIL / NOT VERIFIED untuk:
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

Periksa seluruh 84 baris matriks yang tercantum pada blueprint v2.4 sebagai baseline awal, tetapi gunakan jumlah/ID aktual bila dokumen berubah. Jumlah 84 saja bukan bukti integritas; cocokkan satu per satu dengan prompt dan sumber spesifikasi. Cocokkan juga setiap item latihan S02-A terhadap fase A1–A5 dan setiap item/paket S02-B terhadap B1–B3. Bila bank latihan, mapping Skill ID, target waktu, atau evidence pada suatu fase belum disediakan, catat temuan spesifik; jangan menyatakan S02-A/S02-B lengkap hanya karena label sesi dan flowchart tersedia.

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
4. Baca blueprint dan naskah penuh.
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
- **v2.0 — 3 Januari 2027:** rekonstruksi prompt menjadi protokol audit dua objek; memperbarui rujukan ke Master Blueprint Matematika v2.0, Acuan TKA v1.4, Audit Reference Universal v1.6, Audit Reference Matematika v2.1, dan blueprint SD-01 v2.4; menambahkan mode fresh-room/internal/combined; memperjelas governance dan approval per versi; mengoperasionalkan S01 Full HTML, S02-A/S02-B, Three-Step, dua jenis PASS, item-level exact-set MCMA, novelty, visual, timing, traceability, evidence, severity, closure, dan verifikasi pasca-revisi. Revisi prompt ini tidak menyatakan Objek A/B sudah diaudit ulang dan tidak mengubah status approval keduanya.

## 25. Approval dan batas penggunaan

- Dokumen ini adalah instruksi audit yang dapat digunakan auditor internal Les Cadas maupun LLM eksternal.
- Auditor harus menyatakan versi prompt yang dipakai, mode audit, scope, model/identitas reviewer bila relevan, tanggal, baseline commit, dan semua batas verifikasi.
- Prompt ini tidak menggantikan dokumen standar pengendali. Jika referensi pengendali berubah, auditor wajib membaca versi aktual dan menandai prompt yang tertinggal.
- Perubahan prompt ini tidak menyetujui blueprint SD-01 v2.4, tidak menyatakan naskah telah diaudit ulang, tidak menutup finding lama, dan tidak mengizinkan produksi.
- Approval prompt hanya berlaku jika Owner menyetujuinya secara eksplisit pada versi yang disebutkan. Jangan mengarang approval atau menambahkan status APPROVED tanpa evidence.
