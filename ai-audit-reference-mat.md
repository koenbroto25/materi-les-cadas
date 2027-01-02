# AI AUDIT REFERENCE — BLUEPRINT MATEMATIKA LES CADAS

- **Status:** REVISED — protokol audit teknis khusus Matematika v2.1; diselaraskan dengan master universal dan master domain. Status approval pemilik dan verifikasi independen wajib dibaca terpisah.
- **Versi:** 2.1
- **Tanggal:** 2 Januari 2027
- **Cakupan:** audit terhadap `master-blueprint-mat.md` dan seluruh blueprint bab Matematika Les Cadas.
- **Dokumen pendamping wajib:** `master-blueprint.md`, `master-blueprint-mat.md`, `acuan-tka-mat.md`, `ai-audit-reference.md`, materi final bab, dan sumber resmi Matematika yang relevan.
- **Batas:** audit ini tidak berlaku untuk Bahasa Indonesia, IPA, IPS, PAI, atau mata pelajaran lain. Audit internal tidak boleh disebut audit independen. Jika pemilik secara eksplisit memberi waiver re-audit untuk objek dan versi tertentu, waiver hanya berlaku pada ruang lingkup yang dicatat; status harus tetap disebut OWNER-WAIVED / NOT INDEPENDENTLY VERIFIED, bukan INDEPENDENTLY-CLOSED. Waiver tidak otomatis mengubah gerbang proyek untuk dokumen lain. Approval pemilik tetap terpisah dari verdict audit. Review ahli Matematika bukan persyaratan universal untuk setiap blueprint. Item/penilaian non-deterministik yang membutuhkan pertimbangan manusia tetap memerlukan verifikator manusia yang kompeten; verifikasi ini bukan syarat ahli terpisah untuk seluruh dokumen. Validasi sumber normatif, runtime LMS, accessibility testing, serta uji/pilot murid harus dilaporkan terpisah; tahap downstream tersebut tidak menjadi blocker kelengkapan dokumen blueprint.

---

## 1. Aturan audit

Rujukan timing Matematika wajib dibaca bersama acuan-tka-mat.md versi terbaru dan §13.4–13.5 master-blueprint-mat.md. Bila terdapat perbedaan, laporkan sebagai konflik dokumen; jangan membuat target waktu baru dari asumsi auditor.

Auditor wajib:
1. Membaca dokumen aktual dari repository `main`, bukan ringkasan/ingatan.
2. Mencatat commit SHA, blob SHA, versi, dan status approval.
3. Membaca materi final lengkap dan sumber resmi yang relevan.
4. Memeriksa setiap klaim matematika, contoh, soal, kunci, konversi, diagram, dan rubrik.
5. Menguji alur murid dan routing, bukan sekadar mencari heading/checklist.
6. Memisahkan fakta terverifikasi, keputusan pemilik, asumsi, dan rekomendasi.
7. Tidak mengubah blueprint yang sudah disetujui secara diam-diam.
8. Tidak menyatakan runtime, efektivitas, atau hasil murid PASS tanpa pengujian nyata.

Gunakan severity dan keputusan audit pada `ai-audit-reference.md`. Dokumen ini menambah kriteria domain Matematika, bukan mengganti aturan severity universal.

## 2. Paket yang wajib diperiksa

Untuk setiap audit bab, catat:

| Input | Pemeriksaan |
|---|---|
| `master-blueprint.md` | Universal governance, approval, UX, accessibility, evidence |
| `master-blueprint-mat.md` | Standar domain Matematika dan teknik wajib |
| `acuan-tka-mat.md` | Protokol TKA, materi, level kognitif, bentuk item, dan parameter simulasi |
| `ai-audit-reference.md` | Protokol audit universal |
| Dokumen materi final | Isi, contoh, latihan, kunci, batas |
| CP/TKA/sumber resmi | Validitas cakupan, fase, istilah, status berlaku |
| Blueprint bab | Spesifikasi pengalaman belajar |
| `acuan-tka-mat.md` + §21 dokumen ini | Batas konten TKA, pedagogi, timing, dan provenance; `MATHEMATICS_CONTENT_SCOPE.md` tidak tersedia di repository dan bukan input wajib |
| Blueprint/artefak yang sudah ada | Duplikasi, versi, konflik, provenance |

Jika satu sumber penting tidak tersedia, tandai NOT VERIFIED atau NOT AUDITABLE sesuai dampaknya. Jangan mengisi gap dengan asumsi.

### 2.1 Dua lapis audit dan batas pembuktian



Pisahkan secara eksplisit dua jenis pemeriksaan:

- **Audit internal/konsistensi konten:** memeriksa keselarasan antar dokumen, identitas sesi, urutan pedagogis, item, rubrik, visual, timing pedagogy, dan implementability konten berdasarkan artefak yang benar-benar disertakan.

- **Verifikasi eksternal/provenance:** memeriksa klaim terhadap materi final, CP/kurikulum, regulasi, kerangka TKA, pedoman scoring, serta sumber resmi lain. Setiap klaim harus menyebut sumber, versi/tahun, halaman/bagian atau URL, tanggal akses, dan bagian yang benar-benar diverifikasi.



Jika auditor hanya menerima tiga dokumen utama, hasilnya tidak boleh diklaim sebagai audit menyeluruh atas materi sumber atau regulasi. Klaim yang tidak dapat diverifikasi harus ditandai NOT VERIFIED/NOT AUDITABLE; auditor harus menyebut dokumen tambahan yang diperlukan. Jangan mengubah status NOT VERIFIED menjadi PASS hanya karena dokumen internal mengutip atau menyebut sumber tersebut.



Untuk audit independen fresh-room, reviewer menerima hanya paket dokumen sumber yang secara eksplisit disebut dalam brief audit aktif: aturan proyek/scope, standar universal dan Matematika, protokol TKA, materi sumber yang relevan, serta blueprint yang menjadi objek audit. Jangan memberikan laporan audit, prompt lama, revision register, komentar reviewer, atau daftar temuan terdahulu. Auditor harus menyelesaikan penilaian mandiri sebelum menerima hasil dari auditor lain.

## 3. Gate A — integritas sumber dan matematika

Periksa:

- [ ] Judul, Material ID, jenjang/fase, dan versi benar.
- [ ] Semua tujuan dapat ditelusuri ke materi final/CP/TKA yang relevan.
- [ ] CP dan kisi-kisi TKA tidak dicampur.
- [ ] Batas inti, pendukung, pengayaan, dan transfer dinyatakan.
- [ ] Semua definisi, rumus, operasi, notasi, contoh, dan satuan benar.
- [ ] Semua answer key dihitung ulang secara independen.
- [ ] Langkah antara sahih; pembulatan/estimasi dijelaskan.
- [ ] Jawaban ekuivalen dan toleransi numerik ditetapkan bila relevan.
- [ ] Diagram, tabel, grafik, garis bilangan, dan visual geometri akurat.
- [ ] Tidak ada prosedur di luar cakupan yang disisipkan tanpa label.

### 3.1 Blindness dan provenance audit kunci

Catat apakah auditor melihat kunci sebelum menyelesaikan ulang item:
- **BLIND:** item diselesaikan tanpa melihat kunci.
- **NON-BLIND:** kunci terlihat sebelum pemeriksaan independen.
- **PARTIAL-BLIND:** sebagian item blind dan sebagian non-blind; laporkan per item.

Jangan menyebut audit blind bila kunci sudah terlihat. Simpan hasil hitung ulang dan alasan untuk item berisiko tinggi.

## 4. Gate B — peta kompetensi dan prasyarat

Setiap bab harus memiliki:

- [ ] Skill ID unik untuk konsep, representasi, prosedur, pemodelan, dan justifikasi yang berbeda.
- [ ] Indikator yang dapat diamati dan bukti yang sesuai.
- [ ] Peta dependency prasyarat ke skill target.
- [ ] Pembedaan prasyarat kritis dan penguat.
- [ ] Alasan matematis mengapa setiap prasyarat diperlukan.
- [ ] Diagnostik per skill, bukan hanya nilai total.
- [ ] Kunci/rubrik dan error code.
- [ ] Remediasi spesifik dan retest paralel.
- [ ] Batas materi prasyarat agar tidak berubah menjadi pengajaran ulang seluruh bab sebelumnya.

### 4.1 Uji validitas prasyarat

Untuk setiap prerequisite, auditor menjawab:
1. Skill target mana yang gagal dipelajari jika prasyarat ini belum dikuasai?
2. Apakah butir diagnostik benar-benar mengukur prasyarat tersebut?
3. Bisakah murid gagal karena bahasa, visual, atau beban baca yang tidak relevan?
4. Apakah satu butir cukup, atau perlu bukti kedua?
5. Apakah remediasi menargetkan akar kesalahan?
6. Apakah retest menguji skill yang sama dengan item baru?

Prasyarat yang tidak memiliki hubungan dependency yang jelas harus dihapus, diturunkan menjadi penguat, atau diberi justifikasi.

## 5. Gate C — S00, empat status kesiapan, dan routing

Pastikan S00 wajib untuk semua murid, berupa tepat satu HTML mandiri khusus diagnostik prasyarat. S00 tidak boleh berisi welcome/orientasi pembelajaran inti atau mengajarkan materi bab. Setiap butir dipetakan ke Prerequisite ID, Skill ID, kunci/indikator, rubrik, error code, dan rute gap.

### Audit kontrak sesi dan artefak

| Session ID | Auditor wajib menemukan | BLOCKER/CRITICAL bila |
|---|---|---|
| S00 | Satu HTML diagnostik; jumlah item dasar dan probe sesuai blueprint bab; evidence per skill; output LMS | Jumlah item/probe tidak terdefinisi dalam blueprint bab, pengajaran inti, atau routing diputuskan HTML |
| SP1 | Materi penguatan prasyarat konseptual/notasi yang dipicu oleh gap terverifikasi; format, jumlah contoh/latihan/retest, dan cakupan ditetapkan blueprint bab | Gap konseptual tidak ditargetkan atau materi/latihan yang diperlukan tidak tersedia |
| SP2 | Materi penguatan prasyarat prosedural/operasi yang dipicu oleh gap terverifikasi; format, jumlah contoh/latihan/retest, dan cakupan ditetapkan blueprint bab | Gap prosedural tidak ditargetkan atau prosedur dituntut tanpa pengajaran yang memadai |
| S01 | Satu pengalaman belajar inti dalam satu Full HTML utuh; video/H5P Interactive Video boleh menjadi komponen di dalamnya; Three-Step dan Gerbang PASS readiness mengikuti urutan induk; validasi penguasaan dasar dilakukan setelah latihan Three-Step dan sebelum strategi cepat | S01 tidak memuat satu pengalaman HTML utuh atau tidak memiliki latihan terbimbing yang memadai |
| S02-A | Paket latihan mandiri wajib untuk presisi teknik/proses dan jawaban; fase A1–A5, item baru, evidence per Skill ID, dan validasi presisi | S02-A tidak membuktikan presisi teknik/proses dan jawaban secara bersamaan, atau memakai kecepatan sebagai syarat lulus |
| S02-B | Paket latihan kecepatan/manajemen waktu; hanya terbuka setelah S02-A lulus; presisi dipantau sebagai guardrail dan penurunan memicu pengembalian ke S02-A | S02-B terbuka sebelum S02-A lulus, tidak memantau presisi, atau tidak memiliki aturan pengembalian/validasi ulang |
| S-FINAL | Asesmen tersendiri, cakupan skill dan transfer terpetakan | Tidak ada aturan exit/transfer |
| S-REMED/S-RETEST | Gap/error-to-skill, aktivitas spesifik, item paralel, histori attempt, batas retry/fallback | Remediasi generik, item retest identik, atau loop tak berujung |

### Audit routing minimum

- [ ] Matriks status readiness × gap konseptual × gap operasi × evidence conflict tersedia dan deterministik.
- [ ] SIAP + tanpa gap terkonfirmasi → S01; SIAP yang bertentangan dengan evidence gap → NEEDS_REVIEW.
- [ ] HAMPIR SIAP/PERLU PEMATANGAN diarahkan hanya berdasarkan gap yang terbukti, bukan status saja.
- [ ] Tepat satu gap kritis terkonfirmasi → hanya SP yang relevan; dua atau lebih gap → dukungan bertahap, evaluasi ulang setelah setiap SP.
- [ ] Gap prasyarat penguat tidak memblokir readiness; dukung secara non-blocking dalam sesi yang relevan.
- [ ] Evidence tidak cukup/konflik/invalid → NEEDS_REVIEW atau probe alternatif, bukan auto-pass/auto-fail.
- [ ] Setelah setiap SP, evaluasi ulang seluruh gap; sesi berikutnya hanya dilanjutkan jika gap terkait masih terkonfirmasi.
- [ ] Semua murid tetap wajib menyelesaikan S01; segmen strategi cepat hanya terbuka setelah validasi penguasaan dasar pasca-Three-Step, bukan hanya setelah Gerbang PASS readiness.
- [ ] Retest/probe memakai item baru/paralel; histori attempt dipertahankan.
- [ ] Semua loop mempunyai batas, terminal state, dan fallback eksplisit.
- [ ] HTML mengirim evidence; LMS menentukan routing lintas sesi dan mastery.
- [ ] Kriteria keputusan ditetapkan per skill; tidak ada ambang persentase universal.
- [ ] Pemetaan enam tahap pedagogis ke S00/SP/S01/S02-A/S02-B/S-FINAL jelas; Pahami adalah orientasi/pengaktifan sebelum S00, S00 adalah diagnosis, dan Gerbang PASS readiness adalah keputusan setelah evidence prasyarat terkumpul.
- [ ] GAP_CONFIRMED hanya ditetapkan dari evidence valid, dapat ditafsirkan, cukup dan saling menguatkan per Skill ID; satu respons ambigu tidak otomatis membuktikan miskonsepsi.
- [ ] BLANK, INVALID, PARTIAL, INCOMPLETE, EVIDENCE_INSUFFICIENT, dan bukti yang saling bertentangan diperlakukan terpisah; kondisi tidak pasti menuju NEEDS_REVIEW/probe alternatif.
- [ ] Kegagalan berulang menghentikan loop identik dan menyediakan jalur alternatif serta terminal learner-facing; LMS tetap bertanggung jawab atas state, unlock, notifikasi dan eskalasi.


## 6. Gate D — konsep, representasi, dan prosedur

Audit urutan pengajaran:
1. Makna konsep sebelum shortcut.
2. Representasi sesuai karakter materi.
3. Translasi antarrepresentasi benar.
4. Prosedur diajarkan dengan alasan, kondisi, dan batas.
5. Contoh kerja menunjukkan langkah antara dan pemeriksaan.
6. Latihan mengurangi bantuan secara bertahap.
7. Kesalahan umum dipetakan ke feedback/remediasi.

Adversarial checks:
- Apakah murid bisa menghafal prosedur tanpa memahami makna?
- Apakah diagram dapat dibaca dengan dua cara yang tidak dimaksud?
- Apakah skala/ukuran visual konsisten?
- Apakah ada contoh kontra yang membedakan aturan yang mirip?
- Apakah urutan konsep menuntut skill yang belum diuji?
- Apakah soal menguji matematika atau justru kemampuan membaca yang tidak relevan?

## 7. Gate E — Three-Step Solutive Learning

Three-Step wajib pada desain Matematika yang mengajarkan penyelesaian soal/prosedur. Auditor harus memeriksa tindakan nyata, bukan sekadar label.

| Langkah | Bukti minimum yang dicari |
|---|---|
| SIAPKAN | Target/DITANYAKAN, data relevan/DIKETAHUI, model/operasi, persiapan atau penyamaan satuan bila diperlukan |
| KERJAKAN | Proses/prosedur dan langkah antara yang sahih |
| SELESAIKAN | Interpretasi, penyederhanaan/konversi bila perlu, cek kewajaran/operasi balik, satuan dan final answer bila relevan |

Periksa juga:
- [ ] Untuk soal konteks, Question Detective/pemodelan dilakukan sebelum Three-Step.
- [ ] Untuk soal simbolik langsung, tidak dipaksakan format cerita.
- [ ] Setiap langkah memiliki prompt pemandu dan respons yang diharapkan.
- [ ] Ada minimal satu kesalahan umum dan feedback korektif yang sesuai.
- [ ] Bukti proses dan jawaban akhir dinilai terpisah bila keduanya menjadi target.
- [ ] Rubrik tidak menuntut komponen yang tidak relevan.

BLOCKER bila teknik mengajarkan operasi yang salah atau menghasilkan jawaban salah. CRITICAL bila Three-Step hanya dekorasi, atau murid dapat lulus tanpa melakukan kompetensi proses yang menjadi tujuan.

## 8. Gate F — TKA Question Detective

Periksa lima operasi berpikir:

1. Find the Question / DITANYAKAN.
2. Find the Data / DIKETAHUI.
3. Find the Relationship.
4. Choose the Strategy.
5. Check the Answer.

Kriteria:
- [ ] Digunakan pada soal cerita/pemodelan yang relevan.
- [ ] Data relevan, pengalih, dan tidak cukup dibedakan bila ada.
- [ ] Hubungan matematika dinyatakan, bukan hanya kata kunci.
- [ ] Model/operasi dipilih dengan alasan.
- [ ] Jawaban dikembalikan ke pertanyaan.
- [ ] Tidak menjadi ritual untuk soal simbolik langsung.
- [ ] Soal konteks tervalidasi dan tidak ambigu.

Uji kontra:
- Ganti kata kunci tetapi pertahankan relasi matematika; apakah strategi tetap benar?
- Tambahkan data pengalih; apakah murid dapat mengabaikannya dengan alasan?
- Kurangi data penting; apakah murid dapat menyatakan informasi belum cukup?
- Ubah urutan kalimat; apakah model tetap berdasarkan relasi, bukan posisi kata?

## 9. Gate G — Gerbang PASS, Tiga Langkah Cepat, dan transfer

### 9.1 Gerbang PASS readiness dan validasi penguasaan dasar

- [ ] Gerbang PASS readiness memeriksa prasyarat kritis per Skill ID setelah pematangan prasyarat dan sebelum penerapan Three-Step.
- [ ] Gerbang PASS readiness tidak menguji materi inti yang belum diajarkan.
- [ ] Setelah Three-Step diajarkan dan dilatih, validasi penguasaan dasar terpisah dilakukan sebelum Tiga Langkah Cepat.
- [ ] Item validasi baru dan tidak menyalin contoh/checkpoint.
- [ ] Kriteria per skill kritis, kondisi insufficient_evidence, dan bukti minimum dinyatakan.
- [ ] Skor agregat tidak mengompensasi kegagalan skill kritis.
- [ ] Jawaban, proses, alasan, dan cek dinilai sesuai konstruk; bukti proses gate mandiri dapat dinilai otomatis secara deterministik.
- [ ] Skill kritis memiliki sekurang-kurangnya dua observasi evidence independen, kecuali ada justifikasi konstruk-spesifik.

### 9.2 Tiga Langkah Cepat

- [ ] Baru diperkenalkan setelah validasi penguasaan dasar pasca-Three-Step memenuhi kriteria; Gerbang PASS readiness saja tidak cukup.
- [ ] Kondisi penggunaan jelas.
- [ ] Alasan matematis sahih.
- [ ] Batas penggunaan jelas.
- [ ] Ada kontra-contoh.
- [ ] Ada metode cek.
- [ ] Murid tetap mampu kembali ke metode dasar.

CRITICAL jika shortcut diajarkan sebelum kompetensi dasar atau dipresentasikan sebagai aturan universal padahal hanya berlaku pada kondisi tertentu.

### 9.3 Transfer

- [ ] Konteks/angka/representasi baru.
- [ ] Tidak sekadar mengganti angka dari contoh.
- [ ] Menguji pemilihan strategi dan alasan.
- [ ] Masih dalam batas kompetensi yang dinyatakan.
- [ ] Retest dan transfer dibedakan: retest menguji skill yang diremediasi; transfer menguji penerapan lebih luas.

## 9.4 Audit kerangka latihan Matematika berbasis waktu

Auditor wajib memperlakukan latihan berbasis waktu sebagai bagian desain wajib setiap bab Matematika, bukan sekadar opsi simulasi ujian. TKA adalah model acuan utama Les Cadas untuk merancang latihan waktu dan ujian sekolah Matematika. Audit harus memeriksa:

1. S02-B tersedia untuk setiap bab dan hanya dibuka setelah S02-A lulus.
2. Item latihan dipetakan ke Skill ID, cakupan TKA/CP yang benar, format respons, difficulty internal, target waktu, dan status kalibrasi.
3. Profil paket TKA tahun/jenjang yang digunakan dapat ditelusuri ke acuan-tka-mat.md.
4. Ritme agregat paket (profil TKA 2026: 150 detik/butir secara aritmetis) tidak disalahartikan sebagai hard limit atau alokasi seragam per item.
5. Benchmark editorial 60/90/120 detik dipisahkan dari standar resmi TKA dan waktu aktual siswa.
6. Paket melatih alokasi waktu adaptif, keputusan lanjut/tandai/lewati bila format memungkinkan, kembali ke item, serta pemeriksaan akhir.
7. Akurasi jawaban, presisi teknik/proses, waktu aktual, dan pola kesalahan dicatat/ditafsirkan terpisah.
8. Kemajuan waktu tidak dinyatakan berhasil jika presisi atau akurasi turun; kegagalan guardrail mengembalikan siswa ke remediasi S02-A terkait dan validasi ulang.
9. Concept learning, worked example, latihan terbimbing awal, dan remediasi tidak dipaksa menggunakan timer.
10. Klaim efektivitas target waktu/strategi cepat memerlukan data pilot siswa; desk review saja tidak cukup.

Temuan audit harus membedakan kesalahan rancangan latihan item, kesalahan pacing paket, ketidakakuratan matematika, dan ketiadaan data kalibrasi. Jangan menutup gap hanya karena angka target sudah ditulis di blueprint.

## 10. Gate H — asesmen, remediasi, retest, mastery

Periksa:
- [ ] Final test memetakan semua skill target.
- [ ] Item ID unik; kunci dan solusi diverifikasi terpisah dari penyusun melalui penyelesaian ulang independen oleh pemeriksa kedua yang kompeten atau pemeriksaan komputasional yang dapat direproduksi; metode, versi item, tanggal, hasil, dan disposition dicatat.
- [ ] PG satu jawaban benar: setiap distraktor salah secara deterministik, tidak ambigu/tumpang tindih dengan kunci atau opsi lain, dan masuk akal; bila diagnostik, pemetaan miskonsepsi/error dapat dijelaskan.
- [ ] PGK MCMA: instruksi multi-select eksplisit; exact-set key terikat ke versi dan urutan opsi; aturan exact-set/parsial dinyatakan; setiap opsi diperiksa terhadap stimulus; perubahan opsi/prompt memicu revalidasi key, scoring, feedback, dan traceability.
- [ ] Normalisasi jawaban per item ditetapkan secara eksplisit: bentuk kanonis, variasi/ekuivalensi yang diterima, variasi yang ditolak, aturan toleransi/satuan/pembulatan bila relevan, serta perilaku untuk respons blank, malformed, ambigu, dan out-of-domain. Jangan menerapkan normalisasi atau toleransi global tanpa justifikasi; cocokkan dengan `master-blueprint-mat.md` §9.3.
- [ ] PGK kategori memiliki scoring rule eksplisit per item (all-or-nothing atau per pernyataan) dan error/evidence per pernyataan bila digunakan untuk diagnosis; jangan mengklaim skema internal sebagai aturan resmi TKA tanpa sumber normatif.
- [ ] Bukti proses pada gate mandiri dapat dinilai otomatis secara deterministik; uraian bebas tidak menjadi satu-satunya bukti wajib tanpa guru penilai.
- [ ] Bukti DITANYAKAN/DIKETAHUI/RELATION yang dihasilkan Question Detective dipetakan ke satu lokasi rubrik utama dan tidak dinilai ulang sebagai bukti terpisah pada SIAPKAN.
- [ ] Rubrik memisahkan proses, alasan, representasi, cek, dan jawaban akhir sesuai konstruk.
- [ ] Error code mengarah ke remediasi tertentu.
- [ ] Retest menggunakan item paralel: Skill ID dan tuntutan kognitif sama, tingkat kesulitan sebanding, tetapi stimulus/representasi/angka/susunan informasi baru; tidak mengulang item yang sama.
- [ ] Transfer mengubah konteks/representasi/struktur secara bermakna; mengganti angka saja tidak cukup.
- [ ] Latihan ulang memiliki batas pedagogis dan alternatif item yang tidak mengulang stimulus.
- [ ] Evidence per skill dapat ditelusuri ke item dan rubrik yang berlaku.
- [ ] Kriteria mastery konten dibedakan dari sekadar penyelesaian latihan.
- [ ] Completion latihan, evidence, dan mastery konten tidak dicampur.

Jangan menyimpulkan efektivitas pembelajaran dari kelengkapan blueprint atau skor simulasi AI.

## 11. Gate I — flowchart dan implementability

Cocokkan seluruh diagram dengan tabel, manifest, dan ID.

- [ ] Urutan belajar menampilkan S00, SP1/SP2 kondisional, S01 wajib, dan sesi setelahnya sebagai kebutuhan pedagogis.
- [ ] S00 menunjukkan item dasar dan probe sesuai blueprint bab, lengkap dengan ID, kompetensi yang diukur, dan evidence.
- [ ] SP1/SP2 terpisah; masing-masing menunjukkan gap kompetensi yang dituju, HTML mandiri, checkpoint, evidence, batas siklus pedagogis, dan kondisi selesai.
- [ ] S01 memiliki tepat satu flowchart kanonis, jumlah segmen sesuai blueprint bab, satu Session ID, dan bentuk artefak sesuai kontrak bab.
- [ ] Diagram ringkasan S01 ditandai overview/non-canonical dan tidak menduplikasi instruksi implementasi.
- [ ] Jawaban benar, salah, parsial, kosong, dan bukti belum cukup dibedakan pada level rubrik konten.
- [ ] Setiap remediasi memiliki kondisi selesai dan item alternatif.
- [ ] Semua ID sesi, skill, prerequisite, activity, dan item konsisten.

Implementasi event, offline, network retry, resume, duplicate submit, authorization, H5P/xAPI, dan runtime merupakan audit repository LMS. Auditor materi hanya boleh mencatat kebutuhan integrasi konten yang relevan, tanpa meminta spesifikasi teknis tersebut ditambahkan ke repository ini.

## 12. Gate J — 14 komponen blueprint Matematika

Berikan hasil PASS/FAIL/NOT VERIFIED untuk tiap komponen:

1. Identity & source.
2. Outcome map.
3. Prerequisite map.
4. S00 diagnostic.
5. Core learning map.
6. Three-Step lesson design.
7. Question Detective map.
8. Worked examples & exercise ladder.
9. PASS gate & quick strategy.
10. Transfer & final assessment.
11. Remediation & retest.
12. Content integration and QA requirements.
13. Timed Performance & Time Management.
14. S02-A/S02-B separation.

Komponen Question Detective dapat dinyatakan NOT APPLICABLE untuk subbagian yang murni simbolik, dengan alasan; jangan menghapus pemodelan dari bab yang memang memiliki soal konteks.

## 13. Adversarial audit wajib

Auditor harus membuat setidaknya satu uji kontra untuk setiap risiko yang relevan:

- prasyarat yang tampak dekat topiknya tetapi sebenarnya tidak dibutuhkan;
- pretest yang bisa dijawab dengan menebak;
- murid lulus skor agregat tetapi gagal skill kritis;
- jawaban akhir benar dengan proses salah;
- proses benar tetapi jawaban tidak menjawab pertanyaan;
- penggunaan operasi karena kata kunci, bukan relasi;
- shortcut diterapkan di luar kondisi;
- diagram visual tidak berskala;
- retest mengulang item yang sama;
- evidence tidak cukup tetapi sistem auto-pass;
- murid siap melewati S01;
- remediasi berputar tanpa batas.

Catat stimulus uji, respons yang diharapkan, respons desain aktual, gap, severity, dan kriteria koreksi.

## 14. Laporan audit

Laporan wajib mencantumkan:

1. Repository, branch, commit SHA, blob SHA tiap file.
2. Versi/status blueprint dan sumber.
3. Ruang lingkup yang diperiksa/tidak diperiksa.
4. Status BLIND/NON-BLIND/PARTIAL-BLIND untuk audit item.
5. Ringkasan keputusan.
6. Temuan ber-ID, severity, lokasi, bukti, dampak, koreksi, dan verifikasi.
7. Hasil 14 komponen.
8. Hasil adversarial tests.
9. Batas klaim: desain, static checks, runtime, aksesibilitas, dan uji murid dipisahkan.
10. Status akhir: PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE sesuai standar universal.

Jangan menggunakan skor total untuk menutupi BLOCKER/CRITICAL. Temuan substantif mengembalikan blueprint ke CHANGES_REQUESTED; jangan mengubah blueprint approved secara diam-diam.

## 15. Acceptance dan batas audit

**Blueprint Matematika dapat dinyatakan PASS audit desain hanya jika:**
- tidak ada BLOCKER, CRITICAL, atau MAJOR terbuka sesuai aturan universal;
- semua kunci/operasi/representasi yang diperiksa benar;
- prasyarat dan routing dapat dijalankan tanpa menebak;
- Three-Step diterapkan substantif;
- Gerbang PASS readiness mendahului penerapan Three-Step; validasi penguasaan dasar pasca-Three-Step mendahului Tiga Langkah Cepat;
- transfer, remediasi, retest, dan evidence dapat ditelusuri;
- flowchart dan tabel konsisten;
- batas sumber dan verifikasi dinyatakan.

Status PASS audit desain tidak berarti:
- blueprint telah disetujui pemilik;
- HTML/video/H5P sudah dibuat;
- H5P xAPI/runtime sudah berfungsi;
- accessibility telah lulus;
- murid telah belajar/berhasil;
- produksi atau deployment diizinkan.

Audit ulang diperlukan setelah perubahan substantif pada kompetensi, prasyarat, routing, Three-Step, soal/kunci, PASS gate, quick strategy, transfer, mastery, atau kontrak event.

## 16. Klarifikasi audit lintas bab pasca-audit independen — 1 Januari 2027

### 16.1 Jumlah artefak dan item

Angka jumlah item, probe, segmen, checkpoint, dan retest tidak boleh di-hardcode sebagai standar lintas bab. Nilainya harus mengikuti blueprint bab yang diaudit. Audit menilai apakah jumlah yang ditetapkan memadai untuk konstruk, validitas diagnostik, risiko menebak, dan implementability. Enam item dasar dan sembilan segmen adalah keputusan khusus pilot Pecahan Senilai, bukan persyaratan universal.

### 16.2 Routing deterministik

Untuk setiap item diagnostik, auditor harus menemukan aturan eksplisit bagi CORRECT, PARTIAL, INCORRECT, BLANK dan INVALID. Untuk probe, semua kombinasi hasil yang mungkin harus memiliki satu outcome. Evidence yang tidak lengkap atau bertentangan tidak boleh otomatis dianggap salah atau benar; gunakan NEEDS_REVIEW. Setelah setiap sesi remediasi, semua prasyarat kritis dievaluasi ulang dan S01 hanya terbuka setelah semuanya terpenuhi atau ada override manusia berwenang yang tercatat.

### 16.3 Audit pada commit tertentu

Auditor boleh menerima SHA yang dipatok sebagai objek audit, dengan syarat:
1. SHA dan blob SHA tiap file dicatat.
2. Auditor menyebut apakah SHA tersebut sama dengan HEAD main pada waktu audit.
3. Bila berbeda dari HEAD main, hasil hanya berlaku untuk SHA yang diaudit dan tidak boleh diklaim sebagai audit HEAD main.
4. Perubahan setelah SHA audit memerlukan audit ulang atas SHA baru.

### 16.4 Scoring, evidence dan status

Auditor harus memeriksa pemisahan prerequisite evidence dari core mastery evidence, scorer tiap format, pending human review, status blank/invalid/technical failure, ambang per komponen, bukti lintas item, dan definisi chapter completion. Tidak boleh menerima istilah “dua kesempatan” tanpa definisi item, sesi, scorer, versi, dan cara menggabungkan evidence.

### 16.5 Status audit dan batas klaim

Audit AI internal yang menghasilkan verdict acceptance blueprint dilakukan setelah approval pemilik sesuai `master-blueprint.md` §1.2. Pemeriksaan AI sebelum approval hanya konsultasi/quality feedback, bukan audit acceptance formal. Audit AI bukan approval pemilik, review guru/ahli, verifikasi sumber yang belum diakses, uji runtime, uji aksesibilitas, atau uji murid. Semua status tersebut harus dilaporkan terpisah.

## 17. Batas domain

Dokumen ini khusus Matematika. Jangan menyalin teknik Three-Step, Question Detective, empat status kesiapan Matematika, atau rubrik operasi ke blueprint mata pelajaran lain. Mata pelajaran lain menggunakan metode domain masing-masing dan tetap tunduk pada standar universal Les Cadas.


## 18. Gate K — TKA, klasifikasi item, dan timing

Gunakan `acuan-tka-mat.md`. Auditor wajib memeriksa tahun/jenjang profil dan sumber resmi yang dipakai.

- [ ] Elemen/sub-elemen sesuai jenjang dan profil tahun.
- [ ] `cognitive_level` menggunakan konstruk resmi Knowing, Applying, Reasoning.
- [ ] `item_difficulty` Easy/Medium/Hard dinilai terpisah dari level kognitif.
- [ ] Alasan difficulty berbasis tuntutan matematis, bukan panjang teks/jumlah angka/level kognitif saja.
- [ ] Bentuk respons sesuai profil dan item memiliki kunci/rubrik.
- [ ] `target_time_sec` sesuai protokol internal; jangan otomatis ditetapkan untuk item `not_calibrated`.
- [ ] Target editorial tidak diklaim sebagai ketentuan resmi TKA.
- [ ] Jumlah soal dan durasi simulasi cocok dengan profil jenjang/tahun.
- [ ] Sumber, regulasi, tanggal verifikasi, dan status berlaku tercatat.
- [ ] Waktu aktual siswa dipakai sebagai evidence diagnostik, bukan untuk mengubah difficulty item.
- [ ] Akurasi, waktu, strategi/proses, dan konsistensi dianalisis terpisah.
- [ ] Idle, pause, timeout, revisi, dan gangguan jaringan ditandai.

BLOCKER bila jumlah soal/durasi diklaim resmi tanpa sumber dan tahun yang cocok. MAJOR bila cognitive level dan difficulty dicampur atau waktu aktual menjadi satu-satunya penentu mastery.


## 19. Gate L — pemeriksaan kemunculan TKA, bentuk soal, stimulus, dan aset

Auditor wajib menjawab pertanyaan substantif berikut untuk setiap bab, bukan sekadar memeriksa keberadaan kolom:

1. Materi/submateri apa yang tercakup dalam kerangka TKA untuk jenjang dan profil tahun ini?
2. Materi/submateri apa yang paling sering atau berulang kali tampak pada sumber soal/contoh TKA yang dapat diverifikasi? Tunjukkan item, tahun, sumber, jumlah sampel, dan batas inferensi. Jika tidak tersedia korpus yang cukup, nyatakan NOT VERIFIED; jangan menebak frekuensi.
3. Bagaimana bentuk soal yang ditemukan: pilihan ganda satu jawaban, pilihan ganda kompleks, kategori, atau bentuk lain yang memang disebut profil resmi?
4. Bagaimana stimulus disajikan: narasi, gambar, diagram, tabel, grafik, garis bilangan, geometri, simbol, atau kombinasi?
5. Apakah blueprint mengajarkan siswa membaca dan menggunakan bentuk stimulus tersebut, bukan hanya mengerjakan soal cerita?
6. Apakah latihan dan ujian akhir bab memiliki sampel item TKA-like yang representatif terhadap materi, format, level kognitif, difficulty, dan ragam stimulus yang relevan?
7. Apakah semua aset visual yang diperlukan sudah ada/direncanakan, akurat, terbaca, diberi label, accessible, dan ditautkan ke item serta Skill ID?
8. Apakah item dan aset sudah ditelusuri ke sumber resmi/soal contoh, atau jelas dilabeli sebagai item orisinal Les Cadas?

Checklist:
- [ ] TKA Topic & Evidence Analysis tersedia dengan sumber, tahun, item/page, tanggal akses, dan sample size.
- [ ] Klaim frekuensi didukung korpus yang memadai; klaim terbatas ditulis sebagai observasi terbatas.
- [ ] Format respons TKA yang relevan dipetakan ke latihan dan ujian akhir bab.
- [ ] Stimulus visual/nonvisual relevan dipetakan; tidak semua soal diseragamkan menjadi soal cerita.
- [ ] Item yang membutuhkan gambar/diagram/tabel/grafik/garis bilangan memiliki aset yang tepat.
- [ ] Aset diperiksa akurasi, label, skala, keterbacaan, alt text, provenance, dan lisensi.
- [ ] Latihan bertahap, latihan campuran, timed practice, dan ujian akhir bab memuat cakupan TKA-like yang sesuai.
- [ ] Ujian akhir bab tidak diklaim sebagai simulasi penuh TKA jika profil jumlah/durasi tidak terpenuhi.
- [ ] Tidak ada kuota/komposisi buatan yang diklaim sebagai aturan resmi.

BLOCKER bila blueprint mengabaikan stimulus penting yang menjadi bagian konstruk materi (misalnya geometri/data) atau salah merepresentasikan stimulus visual. MAJOR bila latihan/ujian akhir hanya berisi satu bentuk soal padahal sumber relevan menunjukkan variasi format/stimulus yang diperlukan. MAJOR bila klaim “sering muncul” tidak memiliki bukti.


---

## 20. Catatan historis audit SD-01 Pecahan Senilai v1.0 — non-normatif

Bagian ini adalah catatan historis untuk memahami konteks audit SD-01 v1.0. **Bukan checklist acceptance lintas bab, bukan spesifikasi aktif SD-01 v2.2, dan bukan dasar untuk menilai bab Matematika lain.** Untuk audit aktual, gunakan blueprint bab dan versi materi yang sedang berlaku serta kriteria umum pada bagian lain dokumen ini.

Butir berikut hanya menunjukkan jenis risiko yang pernah diperiksa pada SD-01 v1.0; seluruh ID, angka, siklus, dan struktur khusus di bawah tidak boleh diterapkan sebagai kewajiban universal:

1. Dua konstruk whole dipisahkan: ukuran whole diketahui berbeda → kuantitas bagian pasti berbeda; ukuran whole tidak diketahui → kuantitas absolut tidak dapat ditentukan.
2. Setiap MCQ memiliki target eksplisit, opsi, satu kunci, dan alasan bila konstruk meminta justifikasi. Periksa GATE-01A dan FT-03.
3. Periksa novelty antara worked examples, checkpoint, gate, final, retest, S02, dan seluruh latihan prasyarat. Pengulangan yang sengaja untuk scaffolding harus diberi alasan; pengulangan yang memungkinkan jawaban mastery dihafal harus diperbaiki. Bandingkan stimulus, struktur, dan nilai hasil, bukan hanya ID atau angka.
4. S-FINAL memiliki item aktif FT-01–FT-16 dengan prompt, format, key/rubric, Skill ID, dan evidence konten. S02 memiliki paket latihan mandiri yang lengkap dan traceable. Tidak boleh mengandalkan FT-01–FT-10 historis.
5. Gerbang PASS mencakup FRAC-MEANING, EQUAL-WHOLE, EQUIV-VISUAL, EQUIV-NUMBERLINE, EQUIV-RULE, SIMPLIFY, EQUIV-JUSTIFY, dan TKA-MODEL.
6. Segmen 9 Tiga Langkah Cepat hanya dapat dibuka setelah PASS; jalur belum PASS tidak boleh menerima SD01-FAST-01.
7. Pairing Prerequisite ID ↔ Skill ID pada §3.1 konsisten dengan setiap item S00 dan routing.
8. SP1 mempunyai probe konfirmasi terpisah untuk makna dan whole; SP2 membatasi faktor/pembagi pada rentang 2–5 serta memiliki dua siklus item perkalian/pembagian yang prompt, kunci, feedback, dan traceability-nya harus konsisten.
9. Dua gap yang masih ada harus dirutekan secara deterministik; SP pertama yang gagal tidak boleh menghilangkan SP kedua yang masih relevan.
10. Rubrik membedakan respons benar, salah, parsial, kosong, dan bukti belum cukup pada level konten; jangan mendefinisikan workflow operasional status LMS.
11. Setiap item dan aset memiliki traceability, kebutuhan evidence, serta alternatif aksesibilitas konten yang dapat diperiksa.
12. Runtime, privacy, consent, role, server scoring, event transport, dan operational state machine ditandai di luar cakupan audit repository materi dan dirujuk ke repository LMS bila diperlukan.

Temuan pada v0.9 tidak boleh dianggap CLOSED hanya karena tabel register atau riwayat revisi menyatakan telah ditangani. Setiap closure memerlukan bukti aktual dari konten dan/atau uji yang sesuai.


## 21. Ketentuan TKA content scope dan presisi timing per item

1. Materi SD dikembangkan untuk persiapan TKA dengan target siswa kelas 6 SD. Struktur materi tetap berdasarkan kompetensi TKA, bukan urutan les reguler kelas 1–6.
2. Penjelasan harus ringkas, jelas, sesuai bahasa siswa, dan langsung dapat diterapkan pada latihan soal.
3. Video, worked example, feedback, dan latihan harus mengajarkan strategi serta langkah yang konsisten.
4. Setiap item wajib memiliki spesifikasi presisi jawaban. Spesifikasi timing wajib dilengkapi bila item/aktivitas memang menggunakan timing; field tersebut tidak wajib dipaksakan pada seluruh item.
5. Jika timing digunakan, catat timing_mode (ACCURACY_FIRST, GUIDED_TIMING, atau TKA_TIMED), target_time_sec bila sudah ditetapkan, aturan mulai/berhenti, kriteria akurasi, serta calibration_status. Gunakan `not_calibrated` bila target belum memiliki dasar; jangan mengarang angka atau menghilangkan status.
6. Jawaban cepat tetapi salah tidak menjadi mastery. Presisi timing harus dibangun setelah siswa memahami strategi dan dapat menerapkannya dengan benar.
7. Ketersediaan guru/reviewer, privasi/consent murid, retention, roles, server scoring, event transport, state machine, infrastruktur, dan operasional LMS berada di luar audit repository materi. Catat kebutuhan integrasi konten saja; jangan meminta implementasi kebijakan LMS di repository materi.
8. Approval berlaku per versi dan harus diambil dari status terkini yang telah dikonfirmasi pemilik. Jangan mengasumsikan status approval dari versi lama atau changelog yang saling bertentangan. Pisahkan approval pemilik dari review fresh-room/independen dan audit AI internal; approval tidak membuktikan verifikasi independen.
---

## 22. Protokol audit presisi lintas blueprint Matematika

Bagian ini berlaku untuk audit master blueprint dan blueprint bab Matematika berikutnya. Gunakan bersama `project-rules.md`, `master-blueprint.md`, `master-blueprint-mat.md`, `acuan-tka-mat.md`, dan standar audit universal. `MATHEMATICS_CONTENT_SCOPE.md` tidak tersedia pada repository saat sinkronisasi ini; jangan menjadikannya input wajib. Cakupan TKA dirujuk ke `acuan-tka-mat.md` dan ketentuan terkait dalam dokumen ini. Bagian ini memperjelas cara memeriksa bukti dan batas kewenangan; tidak mengganti keputusan pemilik atau menambahkan kewajiban LMS ke repository materi.

### 22.1 Provenance dan paket audit

Sebelum menilai isi, auditor wajib:
1. Mengunci satu commit SHA dan menyebut apakah SHA tersebut sama dengan HEAD main pada waktu audit.
2. Mencatat blob SHA, versi, dan status setiap dokumen yang diperiksa.
3. Memisahkan dokumen wajib, dokumen pendukung yang benar-benar dibaca, dan dokumen yang tidak diperiksa.
4. Tidak mengklaim audit regulasi/CP/TKA telah diverifikasi jika sumber normatif asli tidak dibuka dan diperiksa langsung.
5. Menyatakan apakah pemeriksaan kunci dilakukan secara BLIND, NON-BLIND, atau PARTIAL-BLIND per item/kelompok item.
6. Membedakan audit dokumen statis, pemeriksaan hitung ulang, pemeriksaan aset, runtime, aksesibilitas, uji guru, uji murid, dan kalibrasi empiris.

Audit tidak boleh menyebut “menyeluruh” tanpa menyatakan objek dan batas yang benar-benar diperiksa.

### 22.2 Batas flowchart konten dan flowchart LMS

Auditor harus menerapkan batas flowchart yang telah ditetapkan pada project-rules.md dan §10.2 master-blueprint-mat.md:

**Flowchart yang wajib ada di repository materi:**
- perjalanan pedagogis bab;
- urutan aktivitas dan sesi konten;
- kondisi pedagogis yang menentukan materi/latihan yang dipelajari;
- urutan pengajaran, checkpoint, Gerbang PASS, strategi cepat, transfer;
- alur remediasi dan retest dari sisi materi;
- evidence konten yang dihasilkan dan kriteria selesai dari sisi pembelajaran.

**Bukan kewajiban implementasi repository materi:**
- state machine runtime;
- assignment engine dan adaptive routing teknis;
- event/API, transport, storage, idempotency;
- retry teknis, timeout, resume, network failure;
- antrean reviewer, SLA, override permission;
- terminal state operasional LMS.

Respons BLANK, INVALID, PARTIAL, atau evidence tidak cukup harus dibedakan pada rubrik/kriteria konten bila relevan. Namun blueprint materi hanya menyatakan bahwa respons tersebut tidak membuktikan mastery atau memerlukan bukti tambahan. Jangan meminta blueprint materi menentukan bagaimana LMS menyimpan event, mengatur retry platform, atau mengoperasikan NEEDS_REVIEW.

Jika diagram konten tidak ada, temuan dapat berlaku pada repository materi. Jika diagram konten sudah ada tetapi tidak merinci runtime LMS, itu bukan temuan repository materi. Jangan menaikkan temuan menjadi BLOCKER hanya karena detail teknis LMS tidak tersedia di blueprint materi.

### 22.3 Skill ID dan transfer

Gunakan daftar Skill ID kanonis sebagai daftar tertutup untuk setiap blueprint bab:
- Setiap Skill ID yang dipakai pada item harus didefinisikan dalam registry.
- Cocokkan seluruh pemakaian ID terhadap registry secara otomatis atau dengan pemeriksaan lengkap; laporkan semua ID yang tidak terdaftar.
- Jangan membuat Skill ID baru hanya karena suatu item memakai konteks, angka, atau representasi baru.
- Transfer adalah tuntutan aplikasi pada konteks/representasi baru dan dapat menguji Skill ID yang sudah ada.
- Buat Skill ID transfer terpisah hanya jika terdapat konstruk/kemampuan yang berbeda secara operasional, dengan indikator, bukti, prasyarat, dan rubrik tersendiri.
- Jika satu item mengukur beberapa skill, tentukan primary Skill ID dan secondary skill bila relevan; jangan mengganti pemetaan dengan label generik.

### 22.4 Traceability per item — tidak boleh memakai rentang sebagai pengganti

Setiap item individual harus memiliki satu record. Baris seperti FT-01–FT-16, CP-01–CP-09, atau RT-A/B hanya boleh dipakai sebagai ringkasan cakupan, bukan bukti bahwa register lengkap.

Periksa sekurang-kurangnya:
- item_id dan versi;
- session_id/activity_id;
- source_reference/provenance;
- primary Skill ID dan prerequisite ID/N/A beralasan;
- asset_id/N/A beralasan;
- format/stimulus;
- cognitive_level;
- scoring_spec, key/rubric_version;
- error_code/N/A beralasan;
- evidence_fields;
- accuracy_criterion;
- timing_mode bila item menggunakan timing;
- target_time_sec bila target telah ditetapkan, atau status `not_calibrated` bila belum ada dasar target;
- timing_start_stop_rule bila timing digunakan;
- calibration_status menggunakan enum kanonis pada acuan-tka-mat.md;
- review_status;
- novelty_check.

Aturan pengisian:
1. N/A hanya boleh dipakai dengan alasan spesifik; jangan mengosongkan field wajib.
2. `not_calibrated` bukan nilai waktu numerik dan tidak boleh dipresentasikan sebagai target yang telah ditetapkan. Nilai enum item_difficulty yang disimpan harus lowercase `not_calibrated`; jangan menggantinya dengan `NOT_CALIBRATED`. Field `calibration_status` terpisah dan harus memakai enum persis dari acuan TKA, misalnya `reviewed_not_piloted` tidak sama dengan `piloted`.
3. Jika angka target belum memiliki dasar, jangan mengarang angka untuk menutup kolom. Tandai belum dikalibrasi dan nyatakan sebagai pekerjaan terbuka sebelum timed practice/approval yang mensyaratkannya.
4. Draft, pending, atau not_reviewed adalah status, bukan bukti bahwa isi field sudah valid.
5. Kelengkapan register tidak sama dengan validitas item; auditor tetap harus memeriksa kunci, rubrik, konstruk, dan provenance.

### 22.5 Cognitive level dan difficulty

Gunakan KNOWING, APPLYING, dan REASONING sesuai definisi pada acuan-tka-mat.md untuk jenjang/profil yang sedang diaudit.

- Klasifikasikan per item, bukan hanya per bab.
- Berikan alasan berdasarkan operasi kognitif yang diminta item.
- Pisahkan cognitive level dari Easy/Medium/Hard.
- Jangan menetapkan level hanya dari panjang narasi, jumlah angka, atau waktu pengerjaan.
- Klasifikasi awal penulis boleh dicatat PROVISIONAL/NOT_INDEPENDENTLY_REVIEWED; jangan mengklaim telah divalidasi secara independen.
- Jika sumber resmi atau profil jenjang belum diverifikasi, tandai kesesuaian normatif sebagai NOT VERIFIED.

### 22.6 Novelty dan independensi bukti

Audit novelty harus membedakan fungsi pedagogis item:
- Worked example dan item pengajaran boleh mengulang struktur/angka secara sengaja bila pengulangan membantu pemodelan atau penguatan.
- Checkpoint, Gerbang PASS, final assessment, dan retest harus menjaga independensi bukti sesuai konstruk dan tujuan penggunaannya.
- Retest tidak boleh mengulang item identik; stimulus baru harus tetap mengukur skill yang sama dengan tingkat tuntutan sebanding.
- Transfer harus mengubah konteks/representasi atau cara penyajian secara bermakna, bukan sekadar mengganti angka.
- Duplikasi stimulus pengajaran bukan otomatis BLOCKER/MAJOR. Nilai dampak terhadap novelty, scaffolding, kebocoran kunci, dan validitas evidence; severity harus sebanding.
- Periksa seluruh item terhadap materi sumber, worked examples, checkpoint, gate, final, retest, serta item lain. Laporkan pasangan yang dibandingkan dan alasan mengapa duplikasi merusak atau tidak merusak bukti.

### 22.7 Status lintas dokumen dan target jenjang

Auditor harus membedakan status berdasarkan objek yang dinilai:
- Lulus audit naskah materi tidak berarti blueprint teknis/pedagogis/asesmen lulus.
- Lulus audit blueprint tidak berarti aset/HTML/H5P/video telah dibuat atau diuji.
- Audit internal AI bukan re-audit independen fresh-room sesuai `project-rules.md`, bukan approval pemilik, dan bukan bukti uji murid, runtime, aksesibilitas, atau kalibrasi empiris. Review ahli Matematika tidak diwajibkan sebagai gerbang acceptance.

Untuk seluruh materi persiapan TKA SD Les Cadas, target peserta adalah kelas 6 SD. Jangan meminta pemilik menentukan target kelas berulang kali. Gunakan kelas 6 SD sebagai acuan bahasa, perkembangan, dan beban kognitif; jangan mengubah repository menjadi urutan les reguler kelas 1–6.

### 22.8 Severity, disposition, dan closure

Untuk setiap temuan, auditor wajib menyatakan:
- severity;
- apakah masalah berada di repository materi, LMS, sumber normatif, atau memerlukan keputusan pemilik;
- apakah temuan merupakan fakta, ketidaksesuaian standar, risiko, atau rekomendasi;
- acceptance criteria yang dapat diverifikasi;
- bukti yang diperlukan untuk closure.

Gunakan disposition berikut dalam rekonsiliasi:
- VALID — IN SCOPE: temuan benar dan harus diperbaiki di repository materi.
- VALID — LMS BOUNDARY: kebutuhan valid, tetapi implementasi berada di repository LMS.
- PARTIAL: sebagian benar; perbaiki rumusan/lingkup temuan.
- NOT VALID: bukti tidak mendukung temuan.
- OWNER DECISION: terdapat keputusan desain yang tidak dapat diambil auditor.
- OPEN — EVIDENCE REQUIRED: belum dapat ditutup karena artefak atau pengujian belum tersedia.

Aturan closure:
1. Perubahan oleh penulis hanya berarti AUTHOR-ADDRESSED, bukan otomatis INDEPENDENTLY-CLOSED.
2. Temuan eksternal baru dinyatakan INDEPENDENTLY-CLOSED setelah auditor independen memeriksa artefak pada commit baru dan menerima acceptance criteria.
3. Review ahli Matematika bukan jalur closure wajib. Jika suatu isu benar-benar membutuhkan keputusan pemilik, catat OWNER DECISION; jika membutuhkan pemeriksaan independen, gunakan re-audit fresh-room sesuai project-rules.md.
4. Temuan yang memerlukan pilot/kalibrasi tetap OPEN hanya untuk klaim empiris/kalibrasi yang dinilai; hal itu bukan blocker kelengkapan dokumen blueprint kecuali acceptance criteria eksplisit memang mensyaratkan bukti empiris.
5. Jangan mengubah verdict menjadi PASS jika BLOCKER/CRITICAL/MAJOR yang valid masih terbuka.

### 22.9 Checklist audit untuk blueprint bab berikutnya

Sebelum mengeluarkan verdict, auditor wajib memastikan:
- [ ] Baseline commit dan blob SHA tiap dokumen tercatat.
- [ ] Scope dan batas dokumen yang tidak diperiksa dinyatakan.
- [ ] Semua Skill ID item cocok dengan registry.
- [ ] Semua item individual tercatat dalam traceability register.
- [ ] Cognitive level dan difficulty dipisahkan serta diberi alasan.
- [ ] Jika timing digunakan, mode dan aturan mulai/berhenti tercatat; jika target belum memiliki dasar, status `not_calibrated` digunakan tanpa angka rekaan.
- [ ] Flowchart pedagogis ada untuk sesi/artefak yang diwajibkan; tidak menuntut implementasi runtime LMS di repository materi.
- [ ] Novelty diperiksa lintas sumber, contoh, checkpoint, gate, final, dan retest dengan mempertimbangkan fungsi pedagogis item.
- [ ] Kunci, rubrik, stimulus, visual, dan contoh dihitung/diperiksa ulang.
- [ ] Transfer menguji penerapan bermakna pada variasi baru.
- [ ] Kebutuhan integrasi LMS dipisahkan dari kewajiban konten.
- [ ] Status naskah, blueprint, approval, runtime, aksesibilitas, dan efektivitas tidak dicampur.
- [ ] Setiap temuan memiliki bukti, severity, disposition, acceptance criteria, dan status closure yang benar.
- [ ] Riwayat pembelajaran sebelumnya dapat ditelusuri; jangan menganggap CP, kerangka TKA, atau soal terdahulu sebagai bukti bahwa kompetensi telah diajarkan kepada siswa.
- [ ] Setiap angka, operasi antara, faktor, hasil, satuan, dan representasi sesuai tahap belajar/usia SD serta prasyarat yang telah diajarkan.
- [ ] Batas numerik editorial dibedakan dari batas normatif resmi; jangan menciptakan batas resmi yang tidak dinyatakan sumber.
- [ ] Soal konteks mengukur konstruk bab; jangan mengubahnya menjadi tes operasi lain yang hanya berdekatan dengan topik.


### 22.10 Riwayat pembelajaran sebelumnya dan batas numerik sesuai usia

Prinsip utama untuk materi persiapan TKA: **materi yang diuji harus berakar pada kompetensi, konsep, representasi, dan operasi yang telah diajarkan sebelumnya kepada siswa.** Kerangka TKA menetapkan relevansi asesmen; bukan silabus pengajaran yang otomatis membenarkan pengenalan materi baru. Soal TKA terdahulu dapat memberi contoh stimulus/tuntutan, tetapi tidak membuktikan frekuensi kemunculan, tidak menetapkan urutan pembelajaran, dan tidak menggantikan bukti bahwa suatu kompetensi telah diajarkan.

Auditor wajib memisahkan empat lapis bukti:
1. **Prior learning evidence:** materi/sumber pembelajaran sebelumnya, urutan prasyarat, dan kompetensi yang benar-benar diajarkan.
2. **CP/fase:** kesesuaian perkembangan dan cakupan kompetensi pembelajaran.
3. **Kerangka TKA/profil tahun:** relevansi kompetensi untuk asesmen yang berlaku.
4. **Soal/contoh TKA terdahulu:** observasi bentuk stimulus dan tuntutan, bukan satu-satunya sumber scope atau dasar klaim frekuensi.

Untuk setiap item, periksa:
- apakah konstruk, operasi, representasi, istilah, dan strategi telah diajarkan sebelum item diberikan;
- apakah item hanya mentransfer pengetahuan yang telah dipelajari ke konteks/representasi baru, atau justru memperkenalkan prosedur baru;
- apakah prasyarat numerik (perkalian, pembagian, faktor, desimal, pengukuran, konversi satuan) telah diajarkan dan dibuktikan;
- rentang pembilang/penyebut, faktor, bilangan antara, hasil, keseluruhan, satuan, jumlah langkah, dan kompleksitas hitung;
- apakah beban numerik mendukung konstruk atau menjadi sumber kesulitan yang tidak relevan;
- apakah angka yang dipakai realistis, mudah dibaca, dan sesuai perkembangan siswa SD;
- apakah desimal/perseratusan, bilangan besar, pecahan campuran, atau operasi multi-langkah memerlukan kompetensi yang belum pernah diajarkan.

**Tidak ada batas maksimum numerik universal yang boleh dikarang auditor.** Gunakan batas resmi jika sumber normatif benar-benar menetapkannya. Jika tidak, nilai profil numerik editorial per bab berdasarkan sumber pembelajaran terdahulu, CP/fase, prasyarat, serta kompleksitas operasi. Profil editorial harus diberi label PROVISIONAL bila belum divalidasi ahli/pilot dan tidak boleh dipresentasikan sebagai batas resmi TKA/kurikulum.

Temuan MAJOR/CRITICAL jika item wajib mengukur operasi atau konsep baru yang tidak pernah diajarkan, atau beban numerik membuat item terutama menguji kemampuan aritmetika di luar konstruk yang dinyatakan. Rekomendasi tidak otomatis menjadi temuan; auditor harus menunjukkan item, bukti prior learning yang tersedia/tidak tersedia, operasi yang dituntut, dan dampaknya.



## 23. Catatan acceptance historis SD-01 v2.2 — contoh non-normatif

Bagian ini mendokumentasikan kontrol yang diterapkan pada SD-01 v2.2 sebagai contoh historis. **Checklist, ID, dan ketentuan yang khusus pada SD-01 tidak menjadi persyaratan lintas bab.** Untuk audit bab lain, gunakan kriteria umum §1–§22 serta §24 dan blueprint aktif bab yang sedang diperiksa. Bagian ini tidak mengubah isi blueprint yang telah disetujui tanpa proses perubahan tersendiri.

### 23.1 Rekonsiliasi item end-to-end

Untuk setiap item, auditor wajib memeriksa satu rantai utuh berikut, bukan hanya memeriksa kolom traceability atau kunci secara terpisah:
1. tujuan/konstruk dan Skill ID;
2. stimulus, konteks, diagram, tabel, atau visual;
3. prompt/instruksi dan tuntutan respons;
4. opsi jawaban atau ruang respons;
5. exact key/accepted answer set;
6. scoring rule dan rubrik;
7. feedback, error code, serta remediasi;
8. versi item dan provenance;
9. traceability register;
10. peran item dalam checkpoint, Gerbang PASS, final, retest, atau transfer.

Periksa keselarasan semantik, bukan hanya kecocokan ID. Prompt “pilih semua” harus mempunyai opsi lengkap dan exact key yang benar; visual harus mendukung klaim yang dinilai; rubrik tidak boleh memberi kredit pada alasan yang tidak diminta atau menerima jawaban yang bertentangan dengan stimulus.

### 23.2 MCMA dan bentuk respons yang dapat dinilai otomatis

Untuk setiap item PGK MCMA, wajib periksa:
- prompt menyatakan secara eksplisit bahwa satu atau lebih pilihan dapat benar;
- semua opsi berbeda secara substantif, tidak saling tumpang tindih, dan tidak membuat jawaban benar bergantung pada tafsir bahasa;
- exact-set answer key dicatat sebagai himpunan opsi yang benar, bukan hanya jumlah opsi atau huruf yang tidak ditautkan ke prompt;
- setiap opsi benar dan salah diperiksa satu per satu terhadap stimulus dan konstruk;
- aturan scoring menyatakan apakah harus tepat seluruh himpunan (exact-set) atau memakai skema parsial; jangan mengasumsikan partial credit;
- bila exact-set digunakan, tambahan satu opsi salah atau hilangnya satu opsi benar tidak boleh dinilai benar;
- urutan opsi boleh berubah hanya jika key dan mapping ikut diperbarui;
- setiap perubahan prompt, stimulus, opsi, atau urutan opsi memicu pemeriksaan ulang key, scoring, feedback, dan traceability.

Untuk pembelajaran mandiri tanpa guru, respons yang diwajibkan harus dapat dinilai otomatis secara deterministik, misalnya PG, PGK MCMA, atau PGK kategori. Respons uraian bebas hanya boleh menjadi aktivitas yang dinilai guru saat pengajaran langsung; jangan menjadikannya satu-satunya bukti wajib untuk membuka gate mandiri. Jika item mengandung jawaban numerik/teks pendek, spesifikasi harus menyatakan format respons, normalisasi yang diizinkan, toleransi, dan aturan penilaian.

### 23.3 Normalisasi input dan jawaban ekuivalen

Normalisasi bukan izin untuk menebak maksud murid. Untuk setiap item yang menerima lebih dari satu bentuk jawaban, dokumentasikan bentuk kanonis, variasi yang diterima, variasi yang ditolak, aturan ekuivalensi matematika, toleransi numerik dan satuan bila ada, serta perilaku untuk input kosong, malformed, ambigu, atau di luar domain.

Uji setidaknya jawaban kanonis, setiap variasi yang diterima, variasi yang tampak mirip tetapi tidak ekuivalen, input malformed, dan nilai batas. Jangan menerapkan toleransi numerik, penyederhanaan pecahan, konversi satuan, atau penghapusan karakter secara global bila tidak relevan dengan konstruk item.

Untuk pecahan, auditor harus membedakan ekuivalensi nilai dari format yang diminta. Jika prompt meminta bentuk paling sederhana, pecahan ekuivalen yang belum disederhanakan tidak otomatis diterima. Jika prompt hanya meminta nilai, bentuk ekuivalen dapat diterima bila aturan item menyatakannya. Jika item menilai prosedur, jawaban akhir yang benar tidak menggantikan bukti proses yang menjadi konstruk.

### 23.4 Validitas visual dan representasi

Jika jawaban bergantung pada visual, auditor harus memeriksa file/aset aktual bila tersedia. Spesifikasi visual dalam blueprint bukan bukti bahwa aset final sudah benar atau sudah diproduksi.

Periksa whole/unit yang dibandingkan, jumlah bagian, kesetaraan bagian, arsiran, label, skala, orientasi, proporsi, elemen dekoratif, alternatif teks/aksesibilitas, dan mapping Asset ID ke prompt/item.

Jika aset belum ada, catat ASSET NOT PRODUCED atau NOT VERIFIED; jangan memberi PASS pada akurasi visual aktual. Hal tersebut dapat tetap non-blocking bagi approval dokumen bila spesifikasi blueprint memadai dan aturan acceptance menyatakannya sebagai tahap produksi terpisah.

### 23.5 Novelty, independensi bukti, dan variasi retest

Bandingkan isi item, bukan hanya ID atau angka. Buat pasangan/kelompok perbandingan untuk worked example → checkpoint, checkpoint → Gerbang PASS, Gerbang PASS → final, final → retest, pengajaran/prasyarat → item mastery, serta item mastery → transfer.

Untuk setiap pasangan, nyatakan apakah pengulangan adalah scaffolding yang disengaja, latihan prosedur, atau kebocoran bukti. Retest harus menggunakan item baru yang menguji skill sama dengan tuntutan sebanding. Transfer harus menuntut penerapan bermakna pada konteks/representasi/struktur baru. Jangan menyatakan novelty lulus hanya karena ID, angka, atau redaksi berbeda.

### 23.6 Status temuan, closure, dan owner waiver

Gunakan status berikut secara konsisten:

| Status | Makna dan bukti minimum |
|---|---|
| OPEN | Temuan belum ditangani atau acceptance criteria belum dipenuhi. |
| AUTHOR-ADDRESSED | Penulis telah melakukan perubahan; belum berarti temuan diverifikasi pihak lain. |
| INDEPENDENTLY-CLOSED | Auditor independen memeriksa commit/artefak baru dan menerima acceptance criteria. |
| OWNER-ACCEPTED | Pemilik secara eksplisit menerima risiko/penyimpangan yang dijelaskan; bukan bukti bahwa masalah teknis telah diperbaiki. |
| OWNER-WAIVED | Pemilik secara eksplisit membebaskan objek/versi tertentu dari suatu gerbang review/pengujian; ruang lingkup, alasan, tanggal, dan dampak harus dicatat. |
| NOT-APPLICABLE | Kriteria tidak relevan, disertai alasan spesifik. |

Aturan wajib:
1. AUTHOR-ADDRESSED tidak otomatis menjadi INDEPENDENTLY-CLOSED.
2. OWNER-ACCEPTED dan OWNER-WAIVED bukan sinonim PASS dan tidak boleh ditampilkan sebagai verifikasi independen.
3. Waiver harus menyebut pemilik pemberi keputusan, tanggal, objek, versi/commit, gerbang yang diwaive, alasan bila tersedia, batas cakupan, dan dampak terhadap klaim.
4. Waiver untuk satu blueprint/versi tidak berlaku otomatis untuk master blueprint, bab lain, atau versi baru.
5. Bila waiver diberikan untuk re-audit independen, tulis verdict audit internal secara terpisah dan nyatakan NOT INDEPENDENTLY VERIFIED.
6. Waiver tidak boleh menyembunyikan temuan yang belum terselesaikan, bukti yang belum tersedia, atau risiko yang masih berlaku.
7. Jangan menyatakan INDEPENDENTLY-CLOSED jika pemeriksaan independen tidak terjadi. Jangan menyatakan keseluruhan blueprint PASS hanya karena pemilik memberi waiver; jelaskan dasar audit internal dan residual risk.
8. Approval pemilik merupakan keputusan governance terpisah. Catat status approval, tanggal, objek/versi, cakupan yang disetujui, dan batas yang tidak ikut disetujui.

### 23.7 Approval dokumen versus otorisasi produksi

Setiap laporan dan blueprint wajib memisahkan gerbang berikut:
1. Content/material approval: persetujuan naskah atau materi sumber.
2. Blueprint/design approval: persetujuan spesifikasi pedagogis, asesmen, sesi, item, dan kontrak konten.
3. Production authorization: izin membuat aset final, HTML, video, H5P, atau artefak turunan.
4. Production QA: pemeriksaan hasil produksi aktual terhadap blueprint.
5. Runtime/integration acceptance: pengujian integrasi dan perilaku di LMS.
6. Empirical validation: uji guru/murid, pilot, kalibrasi timing, dan evaluasi efektivitas.

Approval pada satu gerbang tidak otomatis mengesahkan gerbang berikutnya. Blueprint yang disetujui tidak membuktikan aset telah diproduksi, runtime berfungsi, atau pembelajaran efektif. Jika produksi masih terkunci, nyatakan eksplisit dan jangan mulai membuat artefak produksi.

### 23.8 Contoh penerapan keputusan SD-01 v2.2

Catat kasus berikut sebagai preseden terbatas, bukan kebijakan waiver global:
- Objek: Blueprint SD-01 Pecahan Senilai v2.2.
- Keputusan pemilik: re-audit independen fresh-room dilewati atas instruksi eksplisit pemilik pada 2 Januari 2027.
- Status audit: PASS — AUDIT INTERNAL PENULIS; bukan verdict independen.
- Status waiver: OWNER-WAIVED untuk re-audit independen SD-01 v2.2 saja.
- Status approval: APPROVED oleh pemilik pada 2 Januari 2027 sebagai dokumen desain.
- Batas: aset final V01–V10 belum diproduksi; runtime, aksesibilitas, pilot, kalibrasi empiris, dan efektivitas belum diuji. Approval desain tidak memberi izin produksi/deployment.
- Preseden ini tidak mengubah gerbang review Master Blueprint Matematika atau blueprint bab lain.

### 23.9 Checklist acceptance hasil SD-01

Sebelum menutup audit blueprint Matematika, auditor harus memastikan:
- [ ] seluruh item aktual tercatat individual; jumlah harus dihitung dari artefak, bukan disalin dari klaim;
- [ ] tidak ada duplicate item ID dan struktur register konsisten;
- [ ] prompt, stimulus, opsi, key, scoring, feedback, error code, dan traceability diperiksa silang;
- [ ] semua MCMA memiliki instruksi multi-select eksplisit dan exact-set key/scoring yang tidak ambigu;
- [ ] jawaban ekuivalen dan normalisasi input ditentukan per item, bukan diasumsikan global;
- [ ] bentuk respons mandiri dapat dinilai otomatis; uraian bebas tidak menjadi gate wajib tanpa guru;
- [ ] visual aktual diperiksa jika tersedia; visual yang belum diproduksi ditandai belum diverifikasi;
- [ ] novelty dan independensi bukti diuji lintas fungsi item;
- [ ] semua temuan mempunyai status, severity, disposition, acceptance criteria, dan bukti closure;
- [ ] waiver dan owner acceptance dicatat dengan ruang lingkup terbatas dan tidak disamakan dengan independent closure;
- [ ] approval desain dipisahkan dari otorisasi produksi, QA, runtime, dan validasi empiris;
- [ ] residual risk dan pekerjaan downstream tetap terlihat.

## 24. Gate M — pemisahan S02-A presisi dan S02-B performa waktu

Gate ini wajib digunakan untuk mengaudit `master-blueprint-mat.md` dan setiap blueprint bab Matematika yang menerapkan S02. Auditor tidak boleh menyamakan presisi teknik/jawaban dengan kecepatan.

### 24.1 S02-A — penguasaan presisi teknik dan jawaban

Periksa apakah S02-A dibagi menjadi fase latihan yang mempunyai tujuan, Skill ID, item, feedback, evidence, dan kondisi selesai yang dapat diperiksa:

- [ ] **A1 Diagnosis teknik:** mengidentifikasi kesalahan pemahaman, pemilihan strategi, dan/atau penerapan Three-Step.
- [ ] **A2 Latihan terbimbing:** membangun prosedur SIAPKAN → KERJAKAN → SELESAIKAN dengan bantuan dan feedback korektif.
- [ ] **A3 Latihan mandiri:** menguji penerapan teknik tanpa bantuan penuh.
- [ ] **A4 Variasi dan transfer:** menguji penerapan pada item/konteks/representasi baru, bukan sekadar mengganti angka.
- [ ] **A5 Validasi presisi:** menggunakan item baru yang tidak dipakai pada latihan sebelumnya untuk membuktikan penguasaan.
- [ ] Kelulusan S02-A mensyaratkan **presisi teknik/proses dan presisi jawaban secara bersamaan** sesuai kriteria per Skill ID.
- [ ] Kecepatan/waktu bukan syarat kelulusan S02-A; timer tidak boleh mengganggu pembuktian presisi.
- [ ] Siswa yang belum memenuhi kriteria diarahkan ke fase remediasi yang sesuai dengan Skill ID/error code, kemudian menjalani validasi ulang menggunakan item paralel.
- [ ] Bukti untuk keputusan presisi mencukupi dan independen sesuai lantai bukti §18.3; item validasi bukan salinan contoh/checkpoint.

### 24.2 S02-B — peningkatan kecepatan dan manajemen waktu

Periksa apakah S02-B hanya dibuka setelah gerbang presisi S02-A lulus dan memiliki progresi yang jelas:

- [ ] **B1 Kelancaran:** meningkatkan kelancaran penerapan teknik yang sudah dikuasai tanpa tekanan timer ketat.
- [ ] **B2 Benchmark waktu:** latihan dengan target waktu yang memiliki dasar dan status kalibrasi yang dinyatakan.
- [ ] **B3 Latihan campuran/simulasi paket:** melatih alokasi waktu, pemilihan strategi, keputusan lanjut/tandai/lewati bila format memungkinkan, serta pemeriksaan ulang.
- [ ] Tujuan utama S02-B adalah peningkatan kecepatan dan manajemen waktu; bukan mengajarkan ulang presisi sebagai konstruk utama.
- [ ] Presisi teknik/proses dan jawaban tetap dipantau sebagai guardrail; metrik presisi dan waktu dicatat serta dilaporkan terpisah.
- [ ] Hasil lebih cepat dengan kesalahan bertambah tidak dinilai sebagai kemajuan.
- [ ] Target waktu per item mengikuti status kalibrasi; rata-rata waktu paket TKA tidak diubah menjadi hard limit per item.
- [ ] Jumlah item, paket, dan pengulangan ditentukan per Skill ID/blueprint bab; jangan mengunci jumlah universal tanpa dasar.

### 24.3 Pengembalian dari S02-B ke S02-A

- [ ] Blueprint menetapkan kondisi terukur yang menunjukkan presisi teknik/proses atau jawaban turun di bawah kriteria S02-A.
- [ ] Saat presisi turun, progresi timed dihentikan dan siswa dikembalikan ke fase S02-A yang relevan berdasarkan Skill ID/error code.
- [ ] Remediasi tidak mengulang paket identik secara mekanis; gunakan dukungan dan item paralel yang sesuai dengan akar kesalahan.
- [ ] Siswa wajib lulus validasi presisi ulang sebelum melanjutkan S02-B.
- [ ] Flowchart pedagogis menampilkan arah kembali tersebut; implementasi state, routing, unlock, penyimpanan, dan riwayat tetap menjadi tanggung jawab LMS, bukan detail runtime di repository materi.

**Temuan MAJOR** bila S02-A dan S02-B masih mencampur sasaran presisi dan waktu, fase latihan tidak menghasilkan evidence yang dapat diverifikasi, atau aturan kembali tidak tersedia. **BLOCKER/CRITICAL** bila desain memaksa siswa mengejar waktu sebelum presisi terbukti sehingga berisiko mengukuhkan prosedur/jawaban yang salah, atau menganggap hasil cepat yang salah sebagai mastery. Tingkat severity akhir mengikuti dampak aktual pada blueprint yang diaudit.

## 25. Change log
- **v2.1 — 2 Januari 2027:** menambahkan aturan bahwa timing Matematika harus dibaca bersama `acuan-tka-mat.md` dan §13.4–13.5 `master-blueprint-mat.md`; menambahkan §9.4 untuk audit kerangka latihan Matematika berbasis waktu yang mewajibkan S02-B di setiap bab setelah S02-A, pemetaan item/Skill ID dan target waktu, pemisahan ritme paket 150 detik dari benchmark editorial 60/90/120 detik serta waktu aktual siswa, pemeriksaan alokasi waktu adaptif dan presisi sebagai guardrail, dan kebutuhan data pilot untuk klaim efektivitas. Provenance: commit `634102b31a9b70867b9322d724ce53f830bf907c` (penambahan isi v2.1) dan `9d09cbf74df26428d93084091ce12c80b7335cff` (penyelarasan header/status v2.1).

- **Catatan provenance versi awal:** riwayat yang tersedia dalam repository dimulai pada v1.5; entri v1.0–v1.4 tidak tersedia dan tidak direkonstruksi tanpa bukti.
- **v1.5 — 2 Januari 2027:** menghapus review ahli Matematika sebagai persyaratan acceptance/closure; membedakan re-audit independen fresh-room dan approval pemilik dari review ahli; memperjelas bahwa pilot, kalibrasi, runtime, aksesibilitas, dan produksi aset merupakan pemeriksaan/tahap terpisah dan tidak otomatis menjadi blocker kelengkapan dokumen; mengganti status `PENDING_EXPERT_REVIEW` menjadi `NOT_INDEPENDENTLY_REVIEWED`.
- **v1.6 — 2 Januari 2027:** menyelaraskan checklist audit SP2 dengan kontrak SD-01 terkini: faktor/pembagi 2–5, prompt dan evidence Cycle A/B, serta pengecekan silang prompt–kunci–rubrik–traceability; review ahli tetap bukan gerbang acceptance.
- **v1.7 — 2 Januari 2027:** menambahkan kontrol acceptance SD-01 v2.2 untuk MCMA exact-set, normalisasi jawaban, visual, novelty, status closure/waiver, dan pemisahan approval desain dari otorisasi produksi.
- **v1.8 — 2 Januari 2027:** merekonsiliasi review fresh-room: menghapus kriteria sesi yang mengunci desain SD-01 dari acceptance lintas bab, memberi label non-normatif pada catatan historis SD-01 v1.0, menyelaraskan routing dan timing, menambahkan verifikasi kunci independen, bukti proses otomatis, scoring PGK kategori, serta definisi item paralel/transfer. Penomoran subbagian §22–§23 diselaraskan.
- **v1.9 — 2 Januari 2027:** menambahkan Gate M untuk mengaudit pemisahan S02-A (fase A1–A5 guna membuktikan presisi teknik/proses dan jawaban) dari S02-B (fase B1–B3 khusus peningkatan kecepatan/manajemen waktu), gerbang presisi, pemantauan metrik terpisah, pengembalian ke fase S02-A yang relevan, dan validasi ulang sebelum kembali ke latihan waktu.
- **v2.0 — 2 Januari 2027:** menyelaraskan Gate C untuk kontrak S01 Full HTML inti dan S02-A/S02-B; memperluas Gate H untuk standar distraktor PG, MCMA exact-set, dan normalisasi jawaban per item; memperbarui Gate J menjadi 14 komponen; memindahkan Gate M ke §24 dan Change log ke §25; menyelaraskan urutan audit pasca-approval serta provenance referensi. Commit perubahan: `5720058888d36e57f7b1b0835a597c760e98690b`.
