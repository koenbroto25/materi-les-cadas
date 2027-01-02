# AI Audit Reference — Pedoman Audit Blueprint Pembelajaran Les Cadas

- **Status:** REVISED — versi 1.6 menambahkan rujukan eksplisit pada aturan khusus domain Matematika: S02-A dan S02-B wajib di setiap bab, dengan TKA sebagai model acuan latihan soal berbasis waktu dan ujian sekolah Matematika Les Cadas. Status approval dokumen ini: NOT RECORDED / NOT VERIFIED dalam repository; jangan menyimpulkan approval dari changelog atau approval dokumen lain. Dokumen tunduk pada `master-blueprint.md` dan master blueprint domain yang relevan. Approval dokumen audit tidak menggantikan approval blueprint bab atau verifikasi independen.
- **Versi:** 1.6
- **Tanggal:** 2 Januari 2027
- **Cakupan:** master blueprint universal dan seluruh blueprint mata pelajaran/bab Les Cadas.
- **Berlaku untuk:** AI auditor, instructional designer, penulis materi, subject-matter reviewer, guru/akademisi, developer LMS, dan QA.
- **Hubungan dokumen:** mengoperasionalkan `master-blueprint.md` dan wajib menguji blueprint bab terhadap master blueprint domain yang relevan. `lms-recommendation.md` adalah rekomendasi lintas repository bila tersedia/dirujuk, bukan standar pedagogis atau bukti implementasi.
- **Batas:** audit AI menilai kelengkapan, konsistensi, keterlacakan, risiko, dan kesiapan desain. Audit AI bukan pengganti persetujuan manusia, verifikasi ahli bidang studi, uji murid, atau pengujian runtime.

---

## 1. Mengapa dokumen ini ada

Les Cadas tidak boleh membangun pembelajaran digital hanya dari materi sumber yang diubah menjadi halaman HTML, video, atau kuis. Setiap paket harus dirancang sebagai pengalaman belajar yang membawa murid dari kesiapan awal menuju pemahaman, penerapan, penguasaan, dan kemampuan menggunakan pengetahuan pada konteks baru.

Pedoman ini mengumpulkan prinsip dan keputusan desain yang telah ditetapkan pemilik Les Cadas melalui diskusi perancangan. Tujuannya agar audit AI:
1. memahami maksud pedagogi pemilik, bukan sekadar memeriksa apakah dokumen memiliki heading atau checklist;
2. memeriksa master blueprint sebagai standar universal lintas mata pelajaran;
3. memeriksa blueprint tiap mata pelajaran/bab terhadap standar universal tanpa memaksakan bentuk pembelajaran yang tidak cocok dengan bidang studi;
4. menemukan konflik, lubang alur, asumsi yang belum terbukti, dan kebutuhan LMS yang belum ditangani;
5. memberi rekomendasi perbaikan yang konkret, dapat ditelusuri, dan dapat diuji;
6. mencegah AI mengklaim desain sudah benar hanya karena dokumennya tampak lengkap.

**Prinsip tertinggi:** keberhasilan pembelajaran murid adalah tujuan; kelengkapan dokumen, teknologi, animasi, dan gamifikasi adalah sarana.

## 2. Dokumen dan hierarki sumber kebenaran

Auditor harus membaca dokumen aktual dari repository `main`, bukan mengandalkan ingatan, ringkasan percakapan, atau salinan lama.

Urutan sumber kebenaran untuk audit:
1. Sumber resmi kurikulum/standar asesmen yang berlaku dan telah diverifikasi, termasuk CP/TP atau standar bidang studi yang relevan.
2. Materi sumber final yang menjadi dasar bab.
3. Keputusan eksplisit pemilik Les Cadas yang terdokumentasi.
4. `master-blueprint.md` sebagai standar universal tertinggi.
5. Master blueprint domain (misalnya `master-blueprint-mat.md`) sebagai elaborasi teknis-pedagogis yang wajib konsisten dengan standar universal.
6. Dokumen acuan pendukung domain (misalnya `acuan-tka-mat.md`) untuk data/profil/konteks, bukan pengganti master domain.
7. Blueprint khusus mata pelajaran/bab.
8. `lms-recommendation.md` sebagai rekomendasi implementasi lintas repository bila tersedia/dirujuk, bukan standar pedagogis atau bukti implementasi.
9. Dokumen/artefak turunan setelah blueprint disetujui.

Jika sumber saling bertentangan, auditor tidak boleh diam-diam memilih salah satunya. Catat konflik, dampak, sumber yang bertentangan, dan keputusan yang diperlukan. Jangan mengarang standar kurikulum, fakta materi, jawaban, atau kebijakan yang tidak tersedia.

### 2.1 Pisahkan otoritas berdasarkan jenis keputusan

Daftar di atas bukan urutan yang membuat satu dokumen selalu mengalahkan semua dokumen lain. Gunakan otoritas sesuai domain:

- **Kebenaran kurikulum dan asesmen:** sumber resmi yang berlaku dan telah diverifikasi. Keputusan pemilik tidak dapat mengubah fakta atau ketentuan resmi; konflik harus diangkat.
- **Keputusan produk dan pedagogi Les Cadas:** keputusan eksplisit pemilik yang terdokumentasi, sepanjang tidak bertentangan dengan ketentuan kurikulum, keselamatan, atau hukum yang berlaku.
- **Kebenaran materi bab:** materi sumber final dan rujukan bidang studi yang dapat diverifikasi. Jika materi sumber diduga salah, jangan menyalinnya sebagai fakta; tandai dan minta verifikasi ahli.
- **Standar desain:** `master-blueprint.md` menetapkan prinsip universal; master blueprint domain (misalnya `master-blueprint-mat.md`) mengoperasionalkan prinsip untuk bidang studi; blueprint bab menerapkannya secara spesifik dan tidak boleh menghapus persyaratan universal/domain tanpa alasan dan persetujuan.
- **Implementasi teknis:** spesifikasi LMS dan bukti implementasi aktual. lms-recommendation.md adalah rekomendasi desain, bukan bukti bahwa fitur sudah tersedia.
- **Artefak turunan:** harus konsisten dengan blueprint yang telah disetujui dan tidak boleh menjadi sumber keputusan yang mengubahnya secara diam-diam.

Auditor wajib menandai apakah suatu pernyataan adalah fakta terverifikasi, ketentuan resmi, keputusan pemilik, asumsi, atau rekomendasi. Jika statusnya tidak jelas, nyatakan sebagai belum terverifikasi.

### 2.2 Prinsip provenance dan versi

Setiap temuan faktual harus dapat menunjuk ke file, bagian, versi, atau sumber resmi yang mendukungnya. Audit harus mencatat:
- repository dan branch yang diperiksa (standar kerja: `main`);
- commit SHA yang diperiksa;
- nama dan versi dokumen;
- sumber kurikulum/materi yang digunakan;
- tanggal akses/verifikasi sumber eksternal bila relevan;
- bagian yang tidak dapat diverifikasi.

Jangan menyebut audit sebagai audit terhadap versi terkini bila SHA dan isi file belum diperiksa.

## 3. Prinsip inti pedagogi Les Cadas yang wajib dipahami auditor

### 3.1 Pembelajaran harus menghasilkan kemampuan, bukan sekadar konsumsi konten

Murid perlu diberi kesempatan untuk:
- memahami tujuan dan alasan mempelajari materi;
- menghubungkan pengetahuan awal dengan konsep baru;
- melihat/mendengar penjelasan yang sesuai usia;
- membuat prediksi, memilih, mencoba, memanipulasi, menjelaskan, atau memecahkan masalah;
- menerima feedback yang membantu memahami proses berpikir;
- berlatih dengan bantuan yang berkurang secara bertahap;
- membuktikan kemampuan secara mandiri;
- menerapkan pengetahuan pada variasi atau konteks baru.

Menonton video, membuka halaman, menyelesaikan klik, atau memperoleh skor kuis tidak otomatis membuktikan penguasaan.

### 3.2 Diagnosis sebelum menentukan jalur belajar

- Pretest merupakan **Sesi 0 tersendiri**, satu HTML mandiri, wajib bagi semua murid.
- Pretest mengukur prasyarat yang relevan dan dipetakan ke kompetensi/Skill ID.
- Routing didasarkan pada profil kompetensi, bukan hanya satu nilai total.
- Murid yang memenuhi seluruh prasyarat kritis boleh melewati seluruh sesi prasyarat.
- Murid yang belum siap diarahkan ke sesi prasyarat yang benar-benar relevan, umumnya satu atau dua sesi sesuai desain bab.
- Semua murid tetap wajib menyelesaikan Full HTML sesi inti.
- Kriteria lulus harus didasarkan pada kualitas butir, rubrik, dan kompetensi; jangan mengarang ambang universal.
- Pretest tidak boleh menjadi hukuman atau membuat murid mengulang materi yang sudah dikuasai.

### 3.3 Sesi inti harus menjaga kesinambungan pedagogis

Full HTML sesi inti harus menjadi satu pengalaman belajar yang utuh. Untuk materi yang menggunakan video/narasi, konsep, checkpoint, contoh kerja, metode/prosedur, dan praktik terbimbing yang saling terkait harus tetap berada dalam alur sesi yang koheren.

Sesi inti bukan sekadar kumpulan halaman. Murid harus memperoleh penjelasan dan kesempatan menerapkan apa yang baru dipelajari dalam konteks yang sama, dengan feedback dan bantuan bertahap.

### 3.4 Modularitas mengikuti batas pedagogis, bukan pemecahan teknis semata

- Pretest, sesi prasyarat, sesi inti, latihan lanjutan, H5P, final test, dan remediasi dapat menjadi artefak terpisah ketika memiliki tujuan/sesi/routing yang berbeda.
- Setiap HTML atau aktivitas H5P mandiri mempunyai flowchart sesi sendiri.
- Satu master flowchart bab menghubungkan semua sesi dan menunjukkan tipe artefak masing-masing.
- Jangan membuat satu HTML raksasa yang memuat semua jalur bab.
- Jangan memecah satu pengalaman belajar inti secara berlebihan hingga murid kehilangan konteks.
- LMS mengorkestrasi perjalanan lintas sesi; HTML/H5P menjalankan sesi.
- Bila target kompetensi mencakup performa berbatas waktu, periksa apakah blueprint memisahkan penguasaan presisi dari peningkatan kecepatan/manajemen waktu ketika keduanya merupakan tahap belajar berbeda. Jangan menerima latihan timed sebagai pengganti pembuktian presisi.
- Pastikan siswa hanya masuk latihan kecepatan setelah bukti presisi proses/teknik dan jawaban memenuhi kriteria; bila presisi menurun, harus ada jalur kembali ke remediasi/latihan presisi yang relevan sebelum latihan timed dilanjutkan.
- Rincian fase, jumlah artefak, metrik, dan nama sesi mengikuti blueprint domain. Jangan memaksakan label S02-A/S02-B atau teknik Matematika ke mata pelajaran lain.
- Untuk domain Matematika, periksa aturan khusus bahwa S02-A dan S02-B wajib pada setiap bab serta TKA menjadi model acuan desain latihan soal berbasis waktu dan ujian sekolah Matematika. Gunakan master-blueprint-mat.md dan acuan-tka-mat.md; jangan menafsirkan rata-rata paket TKA sebagai hard limit item.

### 3.5 Penguasaan harus berbasis evidence

Evidence dapat mencakup respons, langkah, alasan, pola kesalahan, penggunaan hint, percobaan, transfer, dan hasil asesmen. Auditor harus memeriksa apakah:
- setiap tujuan memiliki bukti yang sesuai;
- bukti mengukur kemampuan yang dimaksud, bukan hanya aktivitas yang mudah dihitung;
- aturan mastery dinyatakan dan dapat dijelaskan;
- hasil sesi, mastery kompetensi, dan penyelesaian bab dibedakan;
- evidence memiliki identitas sesi, aktivitas, attempt, dan versi artefak/rubrik;
- retest memakai butir paralel yang tidak sekadar mengulang soal yang gagal.

### 3.6 Feedback dan remediasi harus membantu murid maju

Feedback sebaiknya:
- spesifik terhadap kesalahan atau strategi;
- menjelaskan mengapa jawaban/proses belum tepat;
- memberi hint bertahap dan representasi alternatif bila diperlukan;
- tidak mempermalukan, memberi label negatif, atau menghukum kesalahan;
- mengurangi bantuan ketika murid semakin mampu.

Remediasi harus ditargetkan pada skill/gap yang ditemukan, bukan otomatis mengulang seluruh bab. Kegagalan berulang perlu jalur bantuan yang masuk akal dan tidak menjadi loop tanpa batas.

### 3.7 UX dan keselamatan belajar

Audit harus memeriksa:
- curiosity dan pembuka yang mengundang eksplorasi;
- agency dan kesempatan membuat keputusan;
- progres yang terlihat dan bermakna;
- feedback segera yang informatif;
- small wins dan rasa pencapaian;
- delight/animasi/gamifikasi yang mendukung konsep, bukan dekorasi berlebihan;
- navigasi sederhana, instruksi jelas, beban kognitif sesuai usia;
- emotional safety;
- penutupan sesi yang memberi ringkasan dan langkah berikutnya.

Jangan menganggap gamifikasi, video, karakter, atau animasi otomatis meningkatkan hasil belajar. Harus ada alasan pedagogis dan cara evaluasinya.

## 4. Universal vs subject-specific: jangan memaksakan satu bentuk ke semua mata pelajaran

Master blueprint menetapkan prinsip universal, bukan template konten yang kaku. Auditor harus membedakan:

### Universal — berlaku lintas mata pelajaran
- tujuan dan kompetensi dapat ditelusuri;
- diagnosis kesiapan bila prasyarat relevan;
- alur belajar dan sesi jelas;
- penjelasan dan aktivitas saling terhubung;
- feedback, latihan, asesmen, remediasi, dan transfer;
- aksesibilitas, kesesuaian usia, keselamatan, dan UX;
- evidence, mastery, dan progress;
- flowchart master bab dan flowchart setiap sesi;
- LMS sebagai pengelola perjalanan lintas sesi;
- provenance, versioning, dan acceptance evidence.

### Subject-specific — harus disesuaikan
- bentuk kompetensi dan prasyarat;
- terminologi, representasi, metode, dan strategi berpikir;
- jenis media dan aktivitas;
- bentuk jawaban dan rubrik;
- jenis miskonsepsi/kesalahan;
- format asesmen dan transfer;
- durasi, jumlah sesi, dan urutan pedagogis.

Contoh penerapan:
- Matematika dapat memerlukan representasi konkret-visual-simbolik, penalaran, pemodelan soal, prosedur, dan pemeriksaan hasil.
- Bahasa Indonesia dapat memerlukan pemahaman teks, kosakata, inferensi, struktur, tujuan komunikasi, produksi teks, dan revisi.
- IPA dapat memerlukan observasi, pertanyaan, model/representasi, penalaran bukti, eksperimen aman, dan penjelasan fenomena.
- IPS dapat memerlukan konteks ruang/waktu, sebab-akibat, perspektif, interpretasi sumber, dan penalaran sosial.
- PAI dapat memerlukan ketepatan sumber/konsep, pemahaman nilai, refleksi, penerapan yang sesuai usia, dan kehati-hatian dalam menyampaikan perbedaan pendapat.

Contoh tersebut adalah ilustrasi domain, bukan daftar wajib atau pengganti standar kurikulum. Jangan memaksakan metode tiga langkah matematika ke semua mata pelajaran. Metode tiga langkah digunakan bila sesuai materi dan sumber final.

## 5. Arsitektur perjalanan belajar yang harus diaudit

Auditor harus memeriksa keseluruhan perjalanan, bukan hanya satu artefak:

1. **S00 — Pretest (HTML mandiri):** semua murid.
2. **SP1/SP2 — Prasyarat (HTML terpisah):** kondisional berdasarkan hasil per kompetensi.
3. **S01 — Full HTML inti:** wajib untuk semua murid dalam satu pengalaman HTML utuh; video/H5P dapat disematkan sebagai komponen, bukan menggantikan kontrak HTML inti.
4. **Sesi latihan mandiri:** HTML dan/atau H5P; satu flowchart per sesi/artefak.
5. **Final test bab:** sesi asesmen tersendiri.
6. **Remediasi dan retest:** kondisional, spesifik terhadap gap.
7. **Aktivitas tambahan guru:** bila ada, perlakukan sebagai rekomendasi/fitur LMS opsional, bukan kriteria pedagogis wajib kecuali blueprint induk menetapkannya.

Master flowchart harus menunjukkan nama, ID, jenis artefak, status wajib/kondisional, dan kondisi routing. Flowchart per sesi harus menunjukkan entry, tindakan murid, validasi, feedback, cabang benar/salah/tidak lengkap, hint, retry, completion, evidence, dan transisi keluar.

### Tambahan pemeriksaan perjalanan untuk performa berbatas waktu
Bila target kompetensi memang mencakup performa berbatas waktu, auditor memeriksa bahwa: (1) presisi teknik/proses dan jawaban dibuktikan sebelum latihan kecepatan; (2) fase presisi dan fase waktu memiliki tujuan serta evidence yang jelas; (3) metrik presisi dan waktu dilaporkan terpisah; (4) kecepatan yang meningkat dengan kesalahan bertambah tidak dianggap kemajuan; dan (5) penurunan presisi memicu pengembalian ke latihan/remediasi yang relevan. Kriteria ini bersyarat dan tidak boleh dipaksakan pada domain/kompetensi yang tidak menargetkan performa berbatas waktu.

## 6. Peran LMS, HTML, H5P, dan konten

### LMS Cadas
LMS merupakan pusat identitas murid, kelas, kurikulum, penugasan, nilai, progress, dan orkestrasi pembelajaran. LMS mengatur:
- Session Registry dan Session Manifest;
- adaptive routing berdasarkan evidence/Skill ID;
- unlock dan urutan sesi;
- attempt, progress, resume, dan sinkronisasi;
- mastery dan status penyelesaian bab;
- assignment tambahan guru;
- pelaporan murid/guru dan audit trail.

### HTML
HTML menjalankan satu sesi yang telah ditetapkan blueprint. HTML menampilkan penjelasan, video, visual, checkpoint, latihan, feedback, dan mengirim evidence. HTML tidak menjadi pengendali seluruh perjalanan bab.

### H5P
H5P menjadi engine aktivitas interaktif yang dipilih bila sesuai tujuan. H5P bukan pengganti desain pedagogi, LMS, atau evidence validation. Content type, xAPI/event, attempt, dan hasil yang tersedia harus diverifikasi pada runtime nyata; jangan mengasumsikan semua respons/penalaran tersedia.

### Produksi konten dan render
Tool produksi/render adalah sarana mewujudkan desain yang telah ditetapkan, bukan pemilik keputusan kurikulum atau pedagogi. AI generation bukan pedagogical approval.

## 7. Protokol audit AI

### Tahap 0 — Kunci ruang lingkup dan versi
- Ambil dokumen langsung dari repository dan branch yang ditetapkan.
- Catat SHA setiap file.
- Identifikasi sumber kurikulum dan materi final.
- Daftar file yang tidak tersedia atau tidak dapat dibaca.
- Jangan audit file yang hanya diasumsikan ada.

### Tahap 1 — Audit master blueprint
Periksa apakah master:
- benar-benar universal dan dapat diterapkan lintas mata pelajaran;
- memuat prinsip pembelajaran dan aturan journey;
- memisahkan standar universal dari contoh bidang studi;
- menetapkan approval, provenance, evidence, flowchart, UX, aksesibilitas, dan QA;
- tidak saling bertentangan atau menggandakan aturan secara membingungkan;
- mempunyai mekanisme perubahan/versi yang jelas.

### Tahap 2 — Audit blueprint mata pelajaran/bab
Periksa:
- kesetiaan pada materi final dan sumber kurikulum;
- peta kompetensi, prasyarat, tujuan, dan indikator;
- urutan pedagogis serta beban kognitif;
- pretest dan routing;
- desain setiap sesi dan flowchart;
- mutu item PG satu jawaban benar: distraktor salah secara deterministik, tidak ambigu/tumpang tindih, masuk akal, dan dipetakan ke miskonsepsi/error bila diagnostik;
- narasi/video/checkpoint bila digunakan;
- praktik terbimbing, latihan mandiri, dan H5P;
- asesmen, rubrik, final test, remediasi, retest, transfer;
- UX, aksesibilitas, keselamatan, dan kesesuaian usia;
- keterlacakan sumber → kompetensi → sesi → aktivitas → evidence → keputusan LMS.

### Tahap 3 — Audit konsistensi lintas dokumen
Periksa konflik antara:
- master blueprint dan blueprint khusus;
- blueprint dan materi sumber;
- blueprint dan lms-recommendation;
- flowchart dan tabel sesi;
- Skill ID, Session ID, Activity ID, Error Code, rubric, dan manifest;
- aturan routing, completion, mastery, dan acceptance.

### Tahap 4 — Audit pedagogi kritis
AI auditor harus menguji desain secara adversarial:
- Apakah murid benar-benar belajar atau hanya menekan tombol?
- Apakah pretest mengukur prasyarat yang tepat?
- Apakah murid yang siap dapat langsung masuk inti tanpa kehilangan pembelajaran wajib?
- Apakah murid yang belum siap menerima dukungan yang tepat?
- Apakah setiap penjelasan diikuti kesempatan berpikir/bertindak?
- Apakah feedback menjelaskan kesalahan?
- Apakah bantuan berkurang?
- Apakah final test mengukur transfer, bukan hafalan contoh?
- Apakah remediasi mengatasi akar kesalahan?
- Apakah alur dapat diselesaikan murid sesuai usia dan kemampuan perangkat?

### Tahap 5 — Audit implementability dan batas pengujian teknis

**A. Pemeriksaan pada repository materi/blueprint**
Periksa apakah rancangan konten dapat diterjemahkan tanpa menebak:
- manifest konten dan konsistensi Session ID, Skill ID, Activity/Item ID, Error Code, serta versi;
- status sesi, dependensi pedagogis, kondisi selesai, dan transisi;
- definisi input/output evidence, rubrik, attempt secara semantik, dan kebutuhan data;
- routing pedagogis, fallback konten, lazy loading sebagai kebutuhan, serta ukuran/modularitas sesi;
- kebutuhan aksesibilitas dan perangkat yang harus dipenuhi;
- acceptance criteria dan kebutuhan integrasi yang harus diuji di repository LMS.

Pada tahap ini auditor hanya menilai kelengkapan kontrak konten dan implementability rancangan. Jangan menetapkan desain API/state machine, mekanisme penyimpanan, idempotensi, retry teknis, authorization, atau observability runtime sebagai kewajiban isi repository materi.

**B. Pengujian pada repository LMS/artefak produksi**
Pemeriksaan berikut dilakukan pada repository dan lingkungan implementasi yang sesuai, bukan disimpulkan dari blueprint:
- input/output event aktual, attempt, penyimpanan, resume, idempotensi, dan duplicate submit;
- routing/unlock nyata, fallback teknis, network retry, serta pemulihan gangguan;
- keamanan, authorization, validasi payload, akses media, dan proteksi data;
- integrasi H5P/xAPI, observability, browser/perangkat, dan performance;
- unit, integration, E2E, accessibility, serta acceptance tests.

Jangan mengklaim runtime PASS dari pemeriksaan dokumen atau checklist desain. Bedakan audit desain/konten, static/schema validation, unit/integration/E2E, H5P runtime, accessibility testing, dan uji murid. Setiap hasil harus menyebut objek, versi/commit, lingkungan, serta evidence pengujian.

### Tahap 6 — Laporan dan rekomendasi
Untuk setiap temuan, berikan:
- ID temuan;
- tingkat keparahan;
- file/section/line atau kutipan singkat;
- prinsip/requirement yang dilanggar;
- dampak pada pembelajaran murid atau implementasi;
- bukti dan alasan;
- tindakan koreksi yang spesifik;
- kriteria verifikasi setelah perbaikan.

Prioritaskan temuan yang dapat menyebabkan salah ajar, salah routing, mastery palsu, murid terjebak, data hilang, akses tidak aman, atau pengalaman tidak dapat digunakan.

## 8. Severity dan keputusan audit

| Severity | Definisi | Contoh |
|---|---|---|
| **BLOCKER** | Risiko mendasar yang membuat desain tidak aman/tidak sahih/tidak dapat dijalankan | Salah konsep atau kunci, tujuan tidak sesuai sumber, routing membuat murid kehilangan materi inti |
| **CRITICAL** | Mengancam hasil belajar atau validitas evidence secara serius | Pretest salah mengukur prasyarat, mastery tanpa evidence, final test tidak mengukur tujuan |
| **MAJOR** | Gap penting yang perlu diperbaiki sebelum blueprint siap | Flowchart hilang, feedback tidak spesifik, sesi tidak punya kondisi selesai |
| **MINOR** | Perbaikan mutu tanpa mengubah inti desain | Microcopy kurang jelas, metadata belum konsisten |
| **OBSERVATION** | Saran/risiko yang perlu dipantau, belum terbukti sebagai defect | Pilihan media perlu diuji pada perangkat sasaran |

Keputusan audit:

- **PASS:** tidak ada BLOCKER, CRITICAL, atau MAJOR yang masih terbuka. Bukti desain memadai untuk ruang lingkup audit dan batas verifikasi dinyatakan.
- **PASS WITH CONDITIONS:** tidak ada BLOCKER/CRITICAL. Hanya MAJOR yang secara eksplisit diterima sebagai pekerjaan tertunda yang boleh tersisa, dan masing-masing wajib memiliki mitigasi sementara, risiko residual, penanggung jawab, tenggat/tahap penutupan, serta persetujuan pemilik. Status ini bukan izin produksi; kondisi harus ditutup sebelum gerbang produksi yang mensyaratkannya.
- **CHANGES REQUIRED:** terdapat BLOCKER/CRITICAL, atau MAJOR yang belum diperbaiki maupun belum diterima secara eksplisit beserta mitigasinya.
- **NOT AUDITABLE:** sumber, versi, atau evidence penting tidak tersedia sehingga kesimpulan yang andal tidak dapat dibuat.

Severity dan keputusan tidak boleh dinegosiasikan demi memperoleh status lulus. Catat alasan setiap pengecualian dan pihak yang menerimanya. Skor tidak mengubah keputusan severity. **PASS bukan persetujuan manusia, persetujuan akademik, bukti efektivitas belajar, atau izin produksi/deployment.**

## 9. Skor audit — bukan pengganti keputusan

Gunakan dimensi berikut sebagai ringkasan diagnostik, bukan angka tunggal yang menyamarkan blocker. Beri rating tiap dimensi dengan skala yang sama:

- **0 — Tidak ada:** tidak dibahas atau tidak ada bukti.
- **1 — Lemah:** disebutkan, tetapi tidak operasional atau banyak celah.
- **2 — Parsial:** ada rancangan, namun masih ada gap penting.
- **3 — Memadai:** memenuhi persyaratan untuk ruang lingkup audit dengan bukti yang dapat ditelusuri.
- **4 — Kuat:** terintegrasi, konsisten, teruji secara statis, dan memiliki kriteria verifikasi yang jelas.
- **N/A — Tidak relevan:** hanya boleh dipakai dengan alasan spesifik; jangan gunakan untuk menghindari penilaian yang sulit.

Jika skor numerik dihitung, gunakan (rating ÷ 4) × bobot. Untuk N/A, keluarkan bobot dari penyebut dan nyatakan dimensi yang dikecualikan. Skor total hanya alat diagnostik; tidak ada ambang skor yang otomatis menghasilkan PASS. Keputusan tetap mengikuti severity dan kecukupan evidence.

| Dimensi | Bobot panduan |
|---|---:|
| Ketepatan sumber, kurikulum, dan konten | 20 |
| Kualitas pedagogi dan alignment tujuan-aktivitas-asesmen | 20 |
| Pretest, routing, dan dukungan adaptif | 10 |
| Sesi, video, aktivitas, dan kesinambungan belajar | 10 |
| Asesmen, mastery, remediasi, dan transfer | 15 |
| UX, aksesibilitas, kesesuaian usia, learner safety | 10 |
| Integrasi LMS, evidence, performa, dan keamanan | 10 |
| Traceability, provenance, dan konsistensi dokumen | 5 |
| **Total** | **100** |

Skor tidak boleh mengompensasi kesalahan kritis. Blueprint dengan skor tinggi tetapi memiliki satu BLOCKER tetap berstatus CHANGES REQUIRED.

## 10. Traceability matrix wajib

Audit harus memeriksa adanya rantai berikut:

| Tahap | Pertanyaan audit |
|---|---|
| Sumber | Dari mana konsep/fakta/standar berasal? |
| Kompetensi | Kemampuan apa yang harus dimiliki murid? |
| Prasyarat | Apa yang harus sudah dikuasai sebelum belajar? |
| Pretest | Butir apa yang mengukur prasyarat tersebut? |
| Routing | Bagaimana hasil menentukan sesi berikutnya? |
| Pembelajaran | Di sesi mana kompetensi diajarkan? |
| Aktivitas | Apa yang murid lakukan untuk membangun kemampuan? |
| Feedback | Bagaimana kesalahan direspons? |
| Evidence | Bukti apa yang dikumpulkan? |
| Mastery | Aturan apa yang menyatakan kompetensi dikuasai? |
| Transfer | Bagaimana kemampuan diuji pada situasi/soal baru? |
| LMS | Bagaimana progress dan keputusan dicatat serta dilanjutkan? |

Setiap kompetensi target harus memiliki jalur yang dapat ditelusuri. Jika satu mata rantai tidak relevan, blueprint harus menjelaskan alasannya.

## 11. Aturan khusus untuk audit AI

1. AI harus membaca dokumen lengkap yang relevan; jangan hanya membaca ringkasan atau potongan.
2. AI harus membedakan fakta sumber, keputusan pemilik, asumsi desain, dan rekomendasi auditor.
3. AI tidak boleh mengarang isi kurikulum, materi, jawaban, hasil uji, atau fitur LMS yang belum diverifikasi.
4. AI harus mencari counterexample dan edge cases, bukan hanya menyetujui rancangan.
5. AI harus menguji jalur murid siap, belum siap, sebagian siap, gagal berulang, keluar/masuk kembali, jaringan terputus, dan sesi/artefak gagal dimuat.
6. AI harus menguji konsistensi semua ID dan referensi.
7. AI harus menyatakan keterbatasan yang tidak dapat diuji tanpa guru, ahli bidang studi, murid, atau runtime.
8. AI tidak boleh mengklaim siswa telah belajar hanya berdasarkan keberadaan konten.
9. AI tidak boleh mengubah prinsip pemilik atau sumber final secara diam-diam.
10. Jika perlu perubahan substantif, usulkan revisi dan jelaskan dampaknya; jangan mengubah blueprint yang sudah disetujui tanpa otorisasi.
11. AI tidak boleh menyatakan human approval atau academic acceptance atas nama pemilik/guru.
12. AI generation ≠ pedagogical approval.
13. Auditor wajib memeriksa privasi dan perlindungan data murid: minimisasi data, tujuan penggunaan yang jelas, akses terbatas, retensi/penghapusan, keamanan penyimpanan dan transmisi, serta larangan memasukkan data pribadi/sensitif murid ke layanan AI yang tidak disetujui.
14. Auditor wajib memeriksa potensi bias atau perlakuan tidak adil berdasarkan gender, disabilitas, bahasa, latar sosial-ekonomi, budaya, wilayah, dan akses/perangkat. Periksa apakah butir, rubrik, routing, media, dan feedback menciptakan hambatan yang tidak relevan dengan kompetensi.
15. Untuk murid anak, periksa kesesuaian usia, transparansi yang dapat dipahami, keterlibatan orang tua/wali atau mekanisme persetujuan yang berlaku, dan perlindungan dari profiling atau pemantauan berlebihan.
16. AI tidak boleh menjadi satu-satunya pengambil keputusan untuk keputusan pendidikan berdampak tinggi. Keputusan penilaian, penempatan, atau intervensi yang berdampak signifikan harus dapat ditinjau manusia dan memiliki mekanisme koreksi.
17. Periksa aksesibilitas melalui kriteria yang dapat diuji (misalnya navigasi keyboard, struktur heading/label, kontras, teks alternatif, caption/transkrip, fokus, reduced motion, dan alternatif untuk media/interaksi). Pernyataan “accessible” tanpa bukti uji harus ditandai NOT VERIFIED.

## 12. Gerbang persetujuan dan urutan kerja

Urutan review dan approval yang berlaku:
1. Blueprint disusun dan diperiksa terhadap sumber serta aturan yang berlaku.
2. Lakukan fresh-room review independen sebelum pengajuan approval pemilik sesuai project-rules.md. Review dapat dilakukan oleh reviewer manusia independen atau LLM eksternal yang membaca baseline terkini secara mandiri; catat jenis reviewer dan batasnya. Review LLM bukan review manusia/ahli dan bukan bukti efektivitas empiris.
3. Rekonsiliasi temuan, perbaiki dokumen, dan verifikasi closure pada commit terbaru.
4. Pemilik memberikan keputusan manusia dengan balasan eksplisit **“approved”** atau meminta perubahan.
5. Setelah approval pemilik, audit AI internal dapat dilakukan untuk memeriksa konsistensi/acceptance sesuai pedoman ini. Temuan BLOCKER/CRITICAL atau perubahan desain substantif dikembalikan kepada pemilik dan dapat mengubah status menjadi CHANGES_REQUESTED.
6. Artefak turunan hanya boleh diproduksi setelah blueprint approved dan otorisasi produksi terpisah terpenuhi.
7. Human/teacher/academic review tetap diperlukan ketika suatu keputusan atau penilaian memang membutuhkan keahlian atau observasi pembelajaran nyata; ini tidak berarti review ahli wajib untuk setiap dokumen blueprint.

Audit AI internal, fresh-room review independen, human approval, dan pengujian empiris adalah aktivitas berbeda. Jangan menyamakan atau mengklaim satu sebagai pengganti yang lain.

## 13. Format laporan audit AI

Laporan audit harus memiliki:

### A. Identitas audit
- repository, branch, commit SHA;
- dokumen dan versi yang diaudit;
- sumber kurikulum/materi;
- tanggal audit;
- ruang lingkup dan pengecualian.

### B. Executive decision
- PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE;
- skor ringkasan per dimensi;
- jumlah temuan per severity;
- batas klaim yang belum diverifikasi.

### C. Temuan
Gunakan tabel:

| ID | Severity | Dokumen/bagian | Bukti | Dampak | Koreksi | Verifikasi |
|---|---|---|---|---|---|---|

### D. Simulasi perjalanan murid
Minimal simulasi:
- murid lulus semua prasyarat;
- murid gagal satu prasyarat;
- murid gagal beberapa prasyarat;
- murid lulus setelah penguatan;
- murid gagal berulang;
- murid kembali setelah keluar/gangguan;
- murid menyelesaikan sesi inti tetapi belum lulus final test.

### E. Konsistensi lintas dokumen
Catat konflik ID, istilah, routing, versi, evidence, dan kontrak LMS.

### F. Keputusan tindak lanjut
Pisahkan:
- wajib diperbaiki sebelum produksi;
- perlu validasi ahli/guru;
- perlu pengujian runtime;
- saran peningkatan berikutnya.

Jangan menyembunyikan temuan terbuka dalam catatan umum.

## 14. Acceptance criteria untuk pedoman audit ini

- [ ] Dapat digunakan untuk master blueprint dan blueprint lintas mata pelajaran.
- [ ] Membedakan prinsip universal dan desain khusus mata pelajaran.
- [ ] Menguji pedagogi, bukan sekadar format dokumen.
- [ ] Memeriksa pretest, adaptive routing, Full HTML inti wajib, latihan, final test, remediasi, dan transfer.
- [ ] Memeriksa flowchart master dan flowchart setiap sesi.
- [ ] Memeriksa UX, aksesibilitas, kesesuaian usia, dan keselamatan murid.
- [ ] Memeriksa LMS orchestration, evidence, mastery, dan performance.
- [ ] Memerlukan provenance, commit SHA, dan traceability.
- [ ] Memiliki severity, keputusan, dan format laporan.
- [ ] Membedakan audit desain dari pengujian runtime dan bukti empiris.
- [ ] Tidak menggantikan approval manusia atau review ahli.
- [ ] Memuat pemeriksaan privasi, minimisasi data, keamanan, bias, fairness, dan perlindungan anak.
- [ ] Menilai aksesibilitas dengan kriteria yang dapat diuji dan membedakan desain dari hasil pengujian.
- [ ] Menyediakan skala penilaian yang konsisten serta keputusan yang tidak bergantung pada skor total.
- [ ] Mempunyai mekanisme self-audit, versioning, dan change control.
- [ ] Tidak memberi izin produksi/deployment dengan sendirinya.

## 15. Batas kemampuan dan kewajiban kejujuran

AI dapat memeriksa konsistensi logika, kelengkapan rancangan, ketepatan yang dapat dihitung/diverifikasi, keterlacakan, dan risiko implementasi. AI tidak dapat menyimpulkan bahwa murid sungguh memahami materi hanya dari blueprint. Klaim efektivitas belajar memerlukan uji dengan murid dan/atau data pembelajaran yang sahih. Klaim aksesibilitas memerlukan pengujian yang sesuai, bukan sekadar pernyataan desain. Klaim runtime memerlukan eksekusi nyata.

Jika evidence belum tersedia, tandai **NOT VERIFIED**, bukan PASS.

## 16. Self-audit, pemeliharaan, dan perubahan standar

Dokumen pedoman audit ini juga harus diaudit. Sebelum digunakan pada blueprint baru atau saat terjadi revisi besar, auditor harus memeriksa:

1. **Konsistensi internal:** tidak ada definisi, severity, keputusan, bobot, atau gerbang yang saling bertentangan.
2. **Konsistensi dengan keputusan pemilik:** perubahan keputusan pedagogi/produk yang terdokumentasi sudah tercermin, tanpa mengubah keputusan lama secara diam-diam.
3. **Kecukupan lintas mata pelajaran:** contoh domain tidak berubah menjadi kewajiban universal; kebutuhan khas tiap mata pelajaran tetap dapat dinilai.
4. **Kecukupan bukti:** setiap kriteria audit memiliki cara verifikasi dan batas klaim.
5. **Perlindungan murid:** privasi, fairness, aksesibilitas, kesesuaian usia, dan learner safety tercakup.
6. **Keterlaksanaan:** auditor dapat menerapkan pedoman tanpa menebak status approval, ruang lingkup, atau standar keputusan.
7. **Uji konsistensi keputusan:** gunakan sekurangnya satu contoh hipotetis PASS, PASS WITH CONDITIONS, CHANGES REQUIRED, dan NOT AUDITABLE untuk memastikan aturan menghasilkan keputusan yang konsisten.

### Change control

- Setiap perubahan standar harus mencatat versi, tanggal, alasan, bagian yang berubah, dampak pada audit terdahulu, dan commit SHA.
- Perubahan yang mengubah prinsip atau gerbang approval harus diperlakukan sebagai perubahan substantif dan memerlukan keputusan pemilik.
- Audit terdahulu tidak otomatis berubah akibat pembaruan standar. Jika revisi memengaruhi hasil, lakukan impact review dan audit ulang pada dokumen terkait.
- Jangan mengubah blueprint hanya karena standar audit diperbarui. Ajukan temuan/rekomendasi, lalu ikuti gerbang persetujuan blueprint.
- Status standar audit dan status blueprint adalah dua hal berbeda.

---

## Riwayat revisi
- **1.0 — 31 Desember 2026:** pedoman acuan audit AI lintas mata pelajaran berdasarkan prinsip dan keputusan pedagogi Les Cadas; mencakup universal-vs-subject-specific, adaptive journey, LMS orchestration, evidence, severity, traceability, approval, dan batas klaim.
- **1.1 — 1 Januari 2027:** memperkuat tata kelola sumber dan keputusan audit: domain otoritas, severity, rubrik skor, privasi/perlindungan anak, bias/fairness, aksesibilitas, self-audit, dan change control.
- **1.2 — 2 Januari 2027:** menyelaraskan urutan fresh-room review independen sebelum approval pemilik, audit AI internal setelah approval, serta batas klaim reviewer LLM eksternal.
- **1.3 — 2 Januari 2027:** menambahkan kriteria universal bersyarat untuk kompetensi berbatas waktu: bukti presisi mendahului latihan kecepatan, presisi dipantau terpisah dari waktu, dan penurunan presisi memicu remediasi relevan; detail tetap mengikuti blueprint domain.
- **1.4 — 2 Januari 2027:** memperjelas hierarki audit dengan master blueprint domain dan acuan pendukung; menyelaraskan kontrak S01 Full HTML inti; menambahkan pemeriksaan kualitas distraktor PG; menempatkan aktivitas tambahan guru sebagai rekomendasi opsional kecuali diwajibkan blueprint; memperjelas subordinasi dan approval dokumen audit. Commit perubahan yang tercatat: `6a61be604534fd8303b386d9fc5da1840f9fb7d7`.
- **1.5 — 2 Januari 2027:** memisahkan audit implementability blueprint/konten pada repository materi dari pengujian teknis/runtime pada repository LMS. Blueprint menetapkan kontrak konten, kebutuhan integrasi, dan acceptance criteria; event transport, penyimpanan, idempotensi, retry, authorization, observability, serta pengujian runtime harus diverifikasi pada implementasi.
- **1.6 — 2 Januari 2027:** menambahkan rujukan eksplisit ke ketentuan khusus domain Matematika: S02-A dan S02-B wajib pada setiap bab, serta TKA menjadi model acuan desain latihan waktu dan ujian sekolah Matematika. Ketentuan ini tetap khusus domain Matematika, bukan kewajiban universal lintas mata pelajaran.


---

## Persetujuan Owner

- **Dokumen:** `ai-audit-reference.md`
- **Versi yang disetujui:** 1.6
- **Status persetujuan Owner:** `APPROVED`
- **Tanggal persetujuan:** 3 Januari 2027
- **Keputusan:** Owner memberikan persetujuan eksplisit atas versi 1.6 sebagai pedoman audit AI lintas mata pelajaran.
- **Batas persetujuan:** persetujuan ini mengesahkan standar/prosedur audit pada versi tersebut; tidak menyatakan bahwa audit ulang seluruh materi telah dilakukan, semua temuan terdahulu telah ditutup, atau bukti empiris/runtime telah tersedia. Setiap audit tetap harus menyertakan bukti aktual sesuai protokol.
