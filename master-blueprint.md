# MASTER BLUEPRINT
## Pedoman Universal Produksi Pembelajaran Digital Lintas Mata Pelajaran Les Cadas

- **Status:** Standar induk wajib dibaca sebelum merancang, menulis, membuat, menguji, atau memperbarui paket pembelajaran digital untuk setiap bab.
- **Status audit AI:** REVISED — versi 2.9 memperjelas pengecualian timing khusus domain Matematika, melanjutkan penyelarasan QA lintas domain serta pemisahan pemeriksaan kontrak konten dari pengujian runtime LMS yang dimulai pada v2.8. Status approval pemilik, verifikasi independen, serta otorisasi produksi adalah gerbang terpisah; versi ini belum menyatakan hasil audit ulang independen.
- **Versi:** 2.9
- **Tanggal:** 2 Januari 2027
- **Bahasa:** Indonesia.
- **Cakupan:** seluruh jenjang dan mata pelajaran Les Cadas yang diputuskan untuk dikembangkan menjadi pengalaman belajar digital. Bagian Matematika adalah contoh domain, bukan batas cakupan.
- **Catatan penerapan:** bagian §3–§16 awalnya dirumuskan dengan contoh operasional Matematika; prinsip lintas domain wajib dibaca bersama §26, sedangkan metode/representasi Matematika tidak boleh dipaksakan ke domain lain.
- **Berlaku untuk:** instructional designer, penulis materi, penulis naskah video, pembuat visual, pembuat HTML, penyusun H5P, integrator Cadas, auditor konten, dan QA.
- **Sumber kebenaran konten:** dokumen materi final per bab dan sumber kurikulum/TKA resmi yang diverifikasi.
- **Lokasi blueprint khusus:** disimpan di folder bab yang sama dengan dokumen materi sumber, sesuai standar §5.
- **Status implementasi:** dokumen ini adalah pedoman produksi; bukan klaim bahwa semua HTML, video, H5P, aset, atau integrasi telah dibuat.

---

## 1. Tujuan dan cara menggunakan dokumen ini

Dokumen ini menetapkan **cara universal Les Cadas mengubah materi lintas mata pelajaran menjadi pengalaman belajar digital yang menarik, terarah, adaptif, dapat dinilai, dan mudah diintegrasikan ke aplikasi Cadas**. Metode, representasi, aktivitas, dan asesmen disesuaikan dengan bidang studi dan sumber kurikulum.

Dokumen ini bukan blueprint untuk satu materi tertentu. Ia tidak menetapkan bahwa semua materi harus menggunakan pecahan, estimasi, cerita belanja, atau contoh pilot tertentu. Setiap bab memiliki karakter konsep, prasyarat, representasi, prosedur, konteks, dan jenis soal yang berbeda. Karena itu, setiap bab wajib memiliki blueprint khusus yang menurunkan standar universal ini menjadi desain pembelajaran yang benar-benar sesuai dengan sumber materi bab tersebut.

### 1.1 Aturan wajib setiap kali generate

Sebelum menghasilkan artefak untuk satu bab, proses produksi wajib:

1. Membaca dokumen ini dari awal sampai akhir atau menggunakan versi lengkap yang telah diverifikasi.
2. Membaca dokumen materi final bab yang akan dibuat.
3. Membaca blueprint khusus bab tersebut jika sudah ada.
4. Memeriksa sumber resmi TKA/CP/kurikulum yang relevan dan mencatat tanggal/verifikasi.
5. Memeriksa status aset, video, H5P, dan HTML yang sudah tersedia agar tidak membuat duplikat.
6. Menyusun atau memperbarui blueprint khusus sebelum membuat HTML, video, H5P, atau aset produksi.
7. Memastikan blueprint khusus sudah cukup rinci untuk dibagi menjadi tugas produksi terpisah tanpa mengarang alur atau tujuan.
8. Menjalankan audit konten, pedagogi, matematika, visual, dan teknis sebelum menyatakan paket selesai.

**Jangan langsung generate HTML dari materi final tanpa blueprint khusus.** Materi final adalah sumber isi; blueprint khusus adalah rancangan pengalaman belajar dan instruksi produksi.

### 1.2 Gerbang persetujuan blueprint — persetujuan manusia sederhana

**ATURAN WAJIB DAN TIDAK BOLEH DILANGGAR:** developer, AI agent, instructional designer, atau anggota tim produksi **dilarang membuat, mengubah, atau menghasilkan dokumen turunan/artefak produksi apa pun sebelum blueprint khusus materi berstatus `APPROVED` secara eksplisit oleh pemilik/approver yang berwenang.**

Dokumen/artefak yang dilarang dibuat sebelum approval antara lain: naskah video terpisah, storyboard terpisah, visual brief, prompt produksi aset, bank soal terpisah, answer key, rubrik, activity map H5P, file HTML, kode aplikasi, manifest/package, file konfigurasi, dan dokumen QA. Semua rincian itu harus terlebih dahulu ditulis di dalam `blueprint.md` agar direview sebagai satu rancangan terpadu.

Sebelum approval, hanya boleh:
1. Membaca dan mengaudit sumber materi serta sumber resmi.
2. Membuat atau memperbarui blueprint.md khusus bab sebagai sumber kebenaran desain pedagogi.
3. Menambahkan diagram, flowchart, tabel, naskah narasi, rancangan soal, visual brief, dan spesifikasi teknis pedagogi sebagai bagian di dalam blueprint.
4. Pengecualian yang diizinkan pemilik: membuat atau memperbarui lms-recommendation.md yang hanya menerjemahkan keputusan blueprint menjadi rekomendasi kebutuhan/arsitektur LMS; dokumen ini bukan spesifikasi materi atau artefak produksi pembelajaran.
5. Memperbaiki kedua dokumen tersebut berdasarkan komentar reviewer.
6. Menyampaikan gap/pertanyaan melalui percakapan atau komentar review; jangan membuat dokumen laporan lain.

Status blueprint:
- `DRAFT`: sedang disusun; produksi turunan dilarang.
- `IN_REVIEW`: sedang diajukan untuk persetujuan; produksi turunan dilarang.
- `CHANGES_REQUESTED`: perlu revisi; produksi turunan dilarang.
- `APPROVED`: pemilik materi telah menyatakan “approved”; gerbang persetujuan manusia terpenuhi.
- `SUPERSEDED`: digantikan oleh versi blueprint yang lebih baru.

**Persetujuan manusia dibuat sederhana.** Balasan eksplisit pemilik materi berupa **“approved”** pada blueprint yang sedang diajukan sudah cukup untuk mengubah status menjadi `APPROVED`. Tidak perlu formulir, checklist persetujuan, atau pencatatan nama, tanggal, commit, dan ruang lingkup secara terpisah. Persetujuan ini adalah keputusan final dari manusia untuk rancangan yang diajukan.

Audit khusus oleh AI merupakan tahap pemeriksaan terpisah setelah persetujuan manusia, bukan syarat administratif tambahan agar manusia dapat menyatakan approved. Jika audit AI menemukan masalah substantif, temuan disampaikan untuk keputusan/revisi; status dapat dikembalikan ke `CHANGES_REQUESTED` bila memang perlu perubahan desain.

Setelah APPROVED, perubahan substantif pada kompetensi, routing, naskah, soal, rubrik, visual utama, H5P, atau aturan mastery yang memengaruhi rancangan harus diajukan kembali kepada pemilik materi. Perbaikan teknis minor yang tidak mengubah rancangan dapat mengikuti change log dan QA.

### 1.3 Hierarki dokumen

Urutan sumber kebenaran dan otoritas dokumen:

1. Sumber normatif resmi TKA/CP/kurikulum yang berlaku dan telah diverifikasi.
2. Materi final Les Cadas yang disetujui/audit.
3. Keputusan cakupan dan kebijakan pemilik materi yang terdokumentasi.
4. Master Blueprint domain sebagai standar teknis utama pembuatan blueprint bab. Untuk Matematika gunakan master-blueprint-mat.md; dokumen ini mengatur governance dan kontrak universal.
5. acuan-tka-mat.md dan sumber acuan domain lain adalah dokumen pendukung untuk data, konteks, matriks, profil tahun, serta interpretasi; bukan pengganti atau otoritas yang mengesampingkan master blueprint domain.
6. Blueprint khusus bab, yang wajib menerapkan ketentuan master blueprint domain dan universal.
7. Dokumen produksi turunan: naskah video, storyboard visual, bank soal, paket H5P, spesifikasi HTML.
8. Implementasi HTML/H5P dan hasil runtime.

Jika acuan pendukung memberi data atau konteks yang belum tercermin dalam master blueprint domain, blueprint bab tetap wajib menerapkan aturan teknis yang ditetapkan master blueprint. Usulan perubahan standar harus diajukan ke master blueprint dan disetujui sebelum dipakai sebagai aturan baru.

Blueprint khusus tidak boleh memperluas, mengubah, atau mengurangi kompetensi materi final secara diam-diam. Jika ditemukan pertentangan, hentikan bagian yang terdampak, tulis gap/keputusan, dan minta penetapan sumber kebenaran sebelum produksi.

### 1.4 Hubungan empat dokumen acuan

Untuk governance dokumen internal, `master-blueprint.md` adalah acuan universal tertinggi; `master-blueprint-mat.md` mengoperasionalkan standar domain Matematika dan tidak boleh bertentangan dengan dokumen ini; `ai-audit-reference.md` menguji kepatuhan terhadap master universal serta master domain yang relevan; `ai-audit-reference-mat.md` menerapkan audit universal pada Matematika dan menguji master Matematika. Dokumen audit adalah prosedur pemeriksaan, bukan sumber standar pedagogis baru. Konflik diselesaikan dengan mengacu pada dokumen induk dan memperbaiki dokumen turunan terlebih dahulu. Perubahan prinsip universal memerlukan keputusan eksplisit pemilik dan analisis dampak terhadap dokumen turunan.

---

## 2. Filosofi produk dan janji pembelajaran

### 2.1 Produk adalah pelatih berpikir, bukan buku digital

Pembelajaran HTML Les Cadas tidak boleh hanya menjadi halaman teks yang ditambah gambar, video, kuis, dan animasi. Ia harus mengatur perjalanan belajar siswa:

- Mengetahui tujuan.
- Memeriksa kesiapan.
- Memberikan jalur yang sesuai.
- Menjelaskan konsep melalui video dan visual yang relevan.
- Mengajak siswa mencoba segera.
- Membimbing proses berpikir.
- Mengidentifikasi pola kesalahan.
- Mengurangi bantuan secara bertahap.
- Menguji penerapan mandiri.
- Melaporkan bukti penguasaan ke Cadas.

### 2.2 Janji belajar

> Siswa tidak hanya melihat cara menyelesaikan soal. Siswa memahami konsep, mengerti apa yang ditanyakan, memilih data dan strategi yang tepat, mengerjakan dengan langkah yang sahih, menjelaskan hasil, dan membuktikan kemampuannya pada masalah baru.

### 2.3 Prinsip utama

1. **Concept before shortcut:** konsep dan alasan matematis sebelum rumus cepat atau trik.
2. **Diagnose before teaching:** ukur prasyarat yang relevan sebelum memilih jalur.
3. **Explain then act:** setiap penjelasan penting langsung diikuti aktivitas.
4. **One objective per segment:** satu sesi/video/aktivitas mempunyai tujuan yang jelas.
5. **Model before calculate:** pada soal cerita, pahami dan modelkan masalah sebelum menghitung.
6. **Process plus answer:** nilai proses dan final answer secara terpisah.
7. **Guidance fades:** bantuan berkurang bertahap sampai siswa mandiri.
8. **Transfer proves learning:** penguasaan diuji pada soal baru, bukan hanya mengulang contoh.
9. **Visuals teach:** setiap visual harus membantu memahami satu relasi atau keputusan.
10. **Cadas owns mastery:** aplikasi Cadas menjadi sumber kebenaran progres dan status penguasaan.
11. **Evidence over claims:** bedakan hasil audit desain, tes teknis, dan bukti empiris pembelajaran.
12. **Reuse the engine, customize the lesson:** kerangka sistem dapat digunakan kembali, tetapi isi dan urutan sesi selalu disesuaikan dengan materi.

---

## 3. Model kompetensi — kerangka umum dengan contoh operasional Matematika

Blueprint khusus wajib memetakan kompetensi materi ke lapisan berikut. Tidak semua bab harus memiliki bobot atau jumlah sesi sama; gunakan hanya lapisan yang relevan, tetapi jelaskan alasan bila suatu lapisan tidak berlaku.

### 3.1 Lapisan A — Kesiapan prasyarat

Keterampilan yang harus sudah dimiliki sebelum siswa dapat memahami konsep atau prosedur baru. Setiap prasyarat wajib memiliki:
- ID kompetensi.
- Deskripsi konkret.
- Alasan menjadi prasyarat.
- Materi sumber/asal.
- Indikator yang bisa diamati.
- Butir diagnostik.
- Kriteria lulus.
- Video atau penjelasan remediasi.
- Latihan setelah video.
- Retest.
- Aturan kembali ke alur utama.

Pisahkan:
- **Prasyarat kritis:** kegagalan akan menghambat kompetensi target.
- **Prasyarat penguat:** membantu tetapi tidak selalu harus menjadi blocker.
- **Pengayaan:** bukan prasyarat dan bukan target wajib.

### 3.2 Lapisan B — Pemahaman konsep

Siswa memahami makna, representasi, hubungan, batas berlakunya aturan, dan alasan sebuah prosedur benar. Blueprint harus menyatakan:
- Konsep apa yang dipelajari.
- Miskonsepsi yang mungkin.
- Representasi paling tepat.
- Penjelasan/narasi yang harus disampaikan.
- Apa yang harus mampu dijelaskan siswa setelah sesi.
- Bukti pemahaman yang dikumpulkan.

### 3.3 Lapisan C — Keterampilan prosedural/operasi

Siswa mampu menjalankan prosedur, operasi, rumus, algoritme, atau strategi materi secara akurat. Blueprint wajib menyatakan:
- Kapan prosedur dipakai.
- Kondisi dan batasnya.
- Urutan langkah.
- Contoh kerja.
- Jawaban antara yang harus ditulis.
- Cara memeriksa hasil.
- Kesalahan umum dan feedback.

### 3.4 Lapisan D — Memahami dan memodelkan soal

Untuk materi yang melibatkan pemecahan masalah, siswa harus dilatih:
1. **DITANYAKAN:** apa yang benar-benar diminta?
2. **DIKETAHUI:** informasi yang diberikan.
3. **DATA RELEVAN:** data yang diperlukan, data pengalih, atau informasi yang belum cukup.
4. **HUBUNGAN:** relasi, perubahan, perbandingan, susunan, atau kondisi dalam konteks.
5. **MODEL:** gambar, tabel, persamaan, ekspresi, diagram, atau operasi yang mewakili masalah.

Tidak semua soal membutuhkan semua sublangkah secara eksplisit. Blueprint harus menentukan sublangkah yang relevan dan tidak membuat ritual pengisian yang tidak membantu.

**Larangan kata kunci mekanis:** jangan mengajarkan bahwa satu kata tertentu selalu menentukan satu operasi. Siswa harus memahami relasi dalam soal.

### 3.5 Lapisan E — Metode penyelesaian (contoh domain Matematika)

Untuk Matematika, gunakan metode final materi/standar Les Cadas yang telah disetujui. Bagian ini merupakan contoh operasional domain Matematika, bukan kewajiban metode untuk mata pelajaran lain. Blueprint domain lain harus menetapkan metode berpikir/bertindak yang sesuai dengan kompetensi dan sumbernya:

1. **SIAPKAN:** pastikan pertanyaan dan model dipahami, data/representasi tepat, unit selaras, dan strategi/operasi disiapkan.
2. **KERJAKAN:** jalankan proses dengan benar, tulis perhitungan antara, dan tunjukkan keputusan penting.
3. **SELESAIKAN:** interpretasikan/sederhanakan, periksa kewajaran/operasi balik, sertakan satuan, dan jawab persis yang ditanyakan.

Untuk soal yang tidak berbentuk cerita, blueprint boleh menggunakan tiga langkah yang lebih ringkas tetapi harus konsisten dengan metode pada materi final.

### 3.6 Lapisan F — Penerapan, penalaran, dan transfer

Bentuk aktivitas dapat mencakup:
- Soal langsung.
- Variasi angka.
- Variasi representasi.
- Soal cerita.
- Informasi tidak relevan.
- Informasi tidak cukup.
- Dua atau lebih tahap penyelesaian bila sesuai cakupan.
- Mendeteksi dan memperbaiki kesalahan.
- Membandingkan dua strategi yang sahih.
- Menjelaskan alasan.
- Membuat contoh atau soal sendiri.
- Soal transfer dengan konteks baru.

Blueprint khusus harus membedakan latihan rutin, aplikasi, penalaran, dan transfer. Jangan menaikkan kompleksitas di luar cakupan materi/kurikulum.

---

## 4. Arsitektur perjalanan belajar siswa

### 4.1 Pola perjalanan universal

Urutan berikut adalah kerangka, bukan urutan kaku. Blueprint khusus boleh menggabungkan, memisahkan, atau menghilangkan tahap bila alasan pedagogisnya jelas.

```text
WELCOME / TUJUAN / TANTANGAN
        |
        v
DIAGNOSTIK PRASYARAT
        |
        +-------------------------------+
        |                               |
     SIAP                         BELUM SIAP
        |                               |
        v                               v
KONSEP INTI / VIDEO             PETA KESENJANGAN
        |                               |
        v                               v
PRAKTIK TERBIMBING              VIDEO PRASYARAT
        |                               |
        |                               v
        |                         PRAKTIK PRASYARAT
        |                               |
        |                               v
        |                           RETEST
        |                               |
        +---------------<---------------+
        |
        v
PENGUASAAN KONSEP DAN PROSEDUR
        |
        v
PEMODELAN SOAL / TKA THINKING (bila relevan)
        |
        v
INTEGRASI MODEL + TIGA LANGKAH
        |
        v
LATIHAN MANDIRI / H5P / VARIASI
        |
        v
FINAL TEST MATERI
        |
   +----+----+
   |         |
 PASS      BELUM PASS
   |         |
   v         v
SELESAI   ANALISIS GAP
             |
             v
        REMEDIASI SPESIFIK
             |
             v
          RETEST
             |
             +----> kembali ke bagian yang belum dikuasai
```

### 4.2 Urutan belajar bukan satu jalur linear untuk semua siswa

Sistem harus dapat:
- Melewati penjelasan yang prasyaratnya telah terbukti dikuasai.
- Memberi remediasi hanya pada skill yang belum dikuasai.
- Memungkinkan siswa mengulang video atau sesi.
- Menyimpan posisi belajar.
- Kembali ke aktivitas yang tepat setelah retest.
- Menyediakan jalur alternatif jika siswa gagal berulang.
- Membedakan belum mencoba, sedang belajar, lulus, dan perlu review.

### 4.3 Tentukan kapan TKA Question Understanding diajarkan

Blueprint khusus harus memutuskan posisi pembelajaran pemodelan soal:
- **Pengenalan awal:** siswa boleh diajak memahami pertanyaan secara ringan sejak contoh pertama.
- **Pengajaran eksplisit:** setelah konsep/prosedur dasar cukup dikuasai, latih DITANYAKAN, DIKETAHUI, data relevan, hubungan, dan model secara khusus.
- **Integrasi:** setelah model benar, siswa menerapkan prosedur/tiga langkah.
- **Transfer:** siswa menghadapi variasi soal baru tanpa petunjuk.

Jangan menyatakan bahwa semua materi wajib mempunyai satu modul TKA Detective yang sama. Materi yang lebih konseptual atau simbolik dapat memerlukan penekanan berbeda.

### 4.4 Satu sesi HTML wajib utuh untuk penjelasan dan praktik terbimbing

Prinsip utama:
- Sesi yang menjelaskan satu konsep/metode harus selesai dalam satu pengalaman HTML yang utuh.
- Dalam sesi yang sama, video/narasi, visual, checkpoint, praktik terbimbing, feedback, dan ringkasan harus terhubung.
- Jangan memecah penjelasan video ke satu halaman dan praktik langsungnya ke halaman lain bila pemisahan itu membuat siswa kehilangan konteks.
- Sesi dapat berisi beberapa segmen video pendek, bukan satu video panjang.
- Setelah sesi penjelasan dan praktik terbimbing selesai, siswa boleh diarahkan ke latihan lanjutan yang memakai beberapa jenis H5P.
- Satu materi dapat memiliki banyak sesi HTML. Tidak wajib seluruh bab dibuat sebagai satu HTML raksasa.

### 4.5 Arsitektur sesi

Contoh struktur sesi:
1. Identitas sesi dan tujuan.
2. Pengantar masalah/visual.
3. Penjelasan video mikro pertama.
4. Checkpoint 1.
5. Penjelasan video mikro berikutnya.
6. Checkpoint 2.
7. Contoh kerja dengan tiga langkah.
8. Praktik terbimbing yang dikerjakan siswa.
9. Feedback berdasarkan langkah/kesalahan.
10. Tantangan transfer mini.
11. Ringkasan konsep dan rumus/metode yang sahih.
12. Gerbang untuk lanjut/ulang/remediasi.

Blueprint khusus harus menentukan sesi mana yang memiliki struktur ini dan apa yang berbeda antar sesi.

Untuk domain/kompetensi yang menargetkan performa berbatas waktu, blueprint wajib memisahkan **penguasaan presisi** dari **peningkatan kecepatan** bila keduanya merupakan konstruk/tahap belajar yang berbeda. Siswa harus lebih dahulu membuktikan ketepatan proses/teknik dan jawaban melalui latihan bertahap serta validasi; latihan kecepatan dan manajemen waktu baru dibuka setelah gerbang presisi terpenuhi. Jika presisi turun selama latihan berbatas waktu, jalur pembelajaran harus mengembalikan siswa ke latihan/remediasi presisi yang relevan sebelum melanjutkan peningkatan waktu. Ini adalah prinsip universal bersyarat, bukan kewajiban memakai nama sesi S02-A/S02-B atau metode Three-Step di semua mata pelajaran; rincian fase dan metrik mengikuti blueprint domain. **Pengecualian domain Matematika:** berdasarkan keputusan desain Les Cadas, setiap bab Matematika wajib menyediakan S02-A dan S02-B. TKA menjadi model acuan utama untuk menyusun latihan soal Matematika berbasis waktu dan rancangan ujian sekolah Matematika; rincian operasionalnya wajib mengikuti master-blueprint-mat.md dan acuan-tka-mat.md.

### 4.6 Flowchart interaksi dan routing HTML wajib

Setiap blueprint khusus **wajib memuat flowchart visual rinci untuk seluruh perjalanan HTML siswa**, bukan hanya daftar sesi atau alur linear. Flowchart menunjukkan layar/scene, pilihan siswa, validasi respons, feedback, cabang benar/salah, bantuan, retry, routing berikutnya, dan kondisi keluar.

Minimal flowchart harus memperlihatkan:
- entry/welcome dan orientasi tujuan;
- tantangan pembuka yang memancing rasa ingin tahu;
- diagnostik dan cabang berdasarkan skill;
- sesi video/narasi dan titik pause/checkpoint;
- input atau pilihan siswa;
- respons benar, salah, tidak lengkap, dan tidak valid;
- feedback spesifik dan representasi alternatif;
- latihan terbimbing dan pengurangan bantuan;
- kondisi lanjut/unlock;
- latihan mandiri/H5P;
- final test;
- remediasi, retest, dan loop kembali ke skill terkait;
- completion, refleksi, dan learning report.

Flowchart dibuat minimal pada dua tingkat:
1. **Student journey map:** routing besar antar sesi/halaman.
2. **Interactive exercise flow:** alur rinci untuk setiap jenis interaksi penting, misalnya manipulasi visual, drag-and-drop, isian langkah, short essay, pilihan ganda, analisis kesalahan, dan checkpoint video.

Gunakan Mermaid flowchart atau diagram teks terstruktur yang mudah dipahami developer. Setiap node harus memiliki ID/label konsisten dengan Session ID, Activity ID, Skill ID, Error Code, dan aksi UI. Setiap cabang keputusan harus menyebut kondisi pemicunya; jangan memakai panah ambigu.

### 4.7 UX yang menarik, memuaskan, dan berorientasi siswa

Pedagogi adalah fondasi, tetapi pengalaman harus juga menyenangkan, mudah dipahami, terasa responsif, dan memberi kepuasan saat siswa berhasil. Blueprint khusus wajib menetapkan strategi UX konkret untuk:
- **Curiosity:** pembuka berupa misteri, tantangan, pertanyaan, atau situasi yang mengundang siswa mencoba.
- **Agency:** siswa mempunyai kendali melalui pilihan strategi, manipulasi visual, prediksi, atau eksplorasi yang aman.
- **Visible progress:** tujuan, progres, dan langkah berikutnya terlihat tanpa membuat remediasi terasa sebagai hukuman.
- **Immediate meaningful feedback:** feedback menjelaskan mengapa respons tepat/keliru dan apa yang dapat dicoba berikutnya.
- **Small wins:** tantangan dipecah menjadi keberhasilan kecil yang bermakna.
- **Delight with purpose:** animasi, karakter, suara, cerita, dan gamifikasi memperjelas konsep atau memberi rasa pencapaian, bukan mengganggu.
- **Low friction:** instruksi ringkas, tombol jelas, input sesuai usia, navigasi tidak membingungkan, progres tidak hilang.
- **Emotional safety:** kesalahan menjadi informasi belajar; hindari label negatif, hukuman, leaderboard mempermalukan, atau tekanan waktu yang tidak perlu.
- **Satisfying closure:** sesi berakhir dengan rangkuman, bukti kemajuan, dan tujuan berikutnya yang jelas.

Tetapkan contoh microcopy, state UI, animasi/transisi, feedback, indikator progres, dan reward. Jangan menganggap gamifikasi otomatis menarik; keterpahaman, beban kognitif, dan kepuasan harus diuji bersama murid.

### 4.8 Spesifikasi interactive exercise wajib

Untuk setiap aktivitas interaktif utama, tulis:
1. Skill yang dituju dan alasan aktivitas cocok.
2. Tampilan awal dan instruksi siswa.
3. Objek yang dapat disentuh/digeser/dipilih/diisi.
4. Urutan aksi yang diharapkan.
5. Validasi respons dan aturan jawaban ekuivalen.
6. State benar, salah, belum lengkap, dan input tidak valid.
7. Feedback/microcopy tiap state.
8. Hint bertingkat dan kapan muncul.
9. Retry, reset, dan batas percobaan bila relevan.
10. Kondisi lulus dan routing berikutnya.
11. Event/data yang dicatat.
12. Perilaku ponsel, keyboard, dan aksesibilitas.
13. Fallback jika interaksi tidak berjalan.

Jangan hanya menulis “buat latihan drag and drop”. Developer harus memahami persis apa yang dilihat siswa, apa yang dilakukan, bagaimana sistem merespons, dan kapan siswa berpindah tahap.

---

## 5. Standar struktur folder dan dokumen per materi

### 5.1 Aturan folder

Setiap dokumen materi final yang akan diubah menjadi pengalaman belajar digital wajib memiliki folder khusus bernama sama dengan slug bab, di bawah direktori `materi-final` atau lokasi struktur bab yang telah ditetapkan pemilik repo.

Contoh sumber:
`materi matematika/sd/materi-final/01-pecahan-senilai.md`

Folder bab wajib:
`materi matematika/sd/materi-final/01-pecahan-senilai/`

Dokumen sumber dan blueprint khusus berada di dalam folder tersebut.

### 5.2 Struktur minimum

```text
materi matematika/
└── sd/
    └── materi-final/
        ├── 01-pecahan-senilai.md                 # sumber materi final (dipindahkan secara aman)
        ├── 01-pecahan-senilai/
        │   ├── blueprint.md                      # blueprint khusus bab (WAJIB)
        │   ├── source-map.md                      # peta sumber, versi, cakupan (boleh menjadi bagian blueprint)
        │   ├── sessions/
        │   │   ├── S01-...md                      # spesifikasi sesi dan naskah
        │   │   └── S02-...md
        │   ├── video/
        │   │   ├── storyboard/
        │   │   ├── scripts/
        │   │   └── captions/
        │   ├── visuals/
        │   │   ├── visual-plan.md
        │   │   ├── prompts/
        │   │   ├── svg/
        │   │   └── illustrations/
        │   ├── h5p/
        │   │   ├── activity-map.md
        │   │   └── packages/
        │   ├── question-bank/
        │   │   ├── questions.md
        │   │   ├── answer-key.md
        │   │   └── rubrics.md
        │   ├── html/
        │   │   ├── session-map.md
        │   │   └── package/
        │   └── qa/
        │       ├── content-audit.md
        │       ├── visual-audit.md
        │       ├── technical-test.md
        │       └── acceptance-report.md
```

Direktori turunan tidak perlu dibuat kosong. Buat hanya saat file benar-benar ada atau pekerjaan terkait dimulai.

### 5.3 Pemindahan sumber materi

Permintaan agar folder bab berisi dokumen sumber dan blueprint berarti sumber materi final perlu berada di dalam folder bab. Pemindahan file harus dilakukan dengan aman:
- Jangan mengubah isi materi final saat memindahkannya.
- Pertahankan Git history melalui rename/move jika alat alur kerja memungkinkan.
- Perbarui semua tautan internal yang merujuk lokasi lama.
- Pastikan tidak ada dua salinan yang kemudian berbeda.
- Jika pemindahan berisiko atau referensi luas belum diaudit, blueprint khusus boleh dibuat lebih dahulu dan mencatat source path yang masih berada di lokasi lama; tetapi target struktur final tetap satu sumber yang jelas.
- Jangan menghapus sumber lama sampai semua referensi diperbarui dan verifikasi selesai.

### 5.4 Dokumen blueprint khusus wajib

`blueprint.md` dalam folder bab adalah spesifikasi produksi utama untuk bab tersebut. Dokumen ini harus cukup lengkap sehingga tim produksi dapat memecah pekerjaan menjadi:
- sesi HTML;
- naskah video/narasi;
- storyboard;
- visual;
- checkpoint;
- latihan setelah video;
- paket H5P;
- latihan essay/short answer;
- final test;
- remediasi;
- data integrasi Cadas;
- QA dan acceptance.

**Sebelum status APPROVED, subdokumen dan dokumen turunan tidak boleh dibuat sama sekali.** Seluruh spesifikasi harus berada dalam satu `blueprint.md` agar dapat direview secara utuh. Setelah APPROVED, dokumen turunan boleh dibuat bila membantu produksi, tetapi tidak boleh menyimpang dari blueprint yang disetujui. `blueprint.md` tetap menjadi indeks dan sumber instruksi utama.

---

## 6. Standar isi blueprint khusus per materi

Blueprint khusus **wajib** mempunyai bagian-bagian berikut. Isinya harus spesifik pada sumber materi, bukan salinan teks generik.

### 6.1 Identitas dan provenance

- Jenjang/kelas/fase.
- Nomor dan judul bab.
- Material ID.
- Lokasi dokumen materi sumber.
- Versi/tanggal sumber.
- Status audit materi.
- Sumber TKA/CP/kurikulum yang relevan.
- Tanggal verifikasi sumber resmi.
- Pemilik keputusan cakupan.
- Batas materi dan pengayaan.
- Catatan ketidakpastian/gap.

### 6.2 Peta kompetensi bab

Tabel wajib:

| Skill ID | Kompetensi | Jenis | Indikator terukur | Materi sumber | Target sesi | Bukti mastery |
|---|---|---|---|---|---|---|

Kelompokkan kompetensi menjadi prasyarat, konsep, prosedur, pemodelan soal, aplikasi, penalaran, dan transfer sesuai kebutuhan bab.

### 6.3 Peta prasyarat dan dependency

Untuk setiap prasyarat:

| Prerequisite ID | Prasyarat | Kritis/penguat | Alasan | Diagnostik | Kriteria lulus | Video remediasi | Retest |
|---|---|---|---|---|---|---|---|

Buat graf dependency jika satu skill memerlukan skill lain. Jangan menganggap semua prasyarat harus dikuasai sekaligus bila ada jalur kompetensi yang dapat dipisahkan.

### 6.4 Learning outcomes

Tulis hasil belajar dengan kata kerja yang dapat diamati, misalnya:
- menjelaskan;
- menunjukkan;
- memilih;
- memodelkan;
- menghitung;
- membandingkan;
- mengoreksi;
- menafsirkan;
- memeriksa;
- menyelesaikan.

Hindari hasil belajar kabur seperti “memahami dengan baik” tanpa bukti perilaku.

### 6.5 Peta sesi dan routing pengalaman

Blueprint harus memuat tabel rute:

| Urutan | Session ID | Nama sesi | Tujuan | Syarat masuk | Aktivitas inti | Gerbang keluar | Jalur gagal | Jalur lulus |
|---|---|---|---|---|---|---|---|---|

Lalu tuliskan routing secara eksplisit:
- halaman/aktivitas pertama;
- keputusan diagnosis;
- rute untuk siswa siap;
- rute prasyarat untuk siswa belum siap;
- retest dan tujuan setelah lulus;
- urutan sesi konsep/prosedur;
- sesi Question Detective jika relevan;
- integrasi tiga langkah;
- latihan mandiri/H5P;
- final test;
- remediasi;
- status selesai dan data yang dilaporkan ke Cadas.

Jangan hanya memberi daftar halaman. Jelaskan apa yang dilihat, dilakukan, dan diputuskan siswa di setiap tahap. Sertakan student journey flowchart dan flowchart interaksi rinci sesuai §4.6–§4.8.

### 6.6 Spesifikasi setiap sesi HTML

Setiap sesi harus memiliki subbagian atau dokumen mandiri yang menjelaskan:

1. Session ID dan judul.
2. Jenis sesi: prasyarat, konsep, prosedur, TKA modelling, integrasi, latihan, atau remediasi.
3. Durasi belajar target (bukan batas keras).
4. Kompetensi/skill ID.
5. Prasyarat dan syarat masuk.
6. Tujuan sesi.
7. Pesan pembuka/misi.
8. Urutan layar/scene.
9. Video yang dipakai dan timestamp segmentasi.
10. Naskah narasi atau referensi ke script.
11. Visual per scene dan interaksinya.
12. Pertanyaan checkpoint per video.
13. Praktik terbimbing setelah checkpoint.
14. Jawaban benar dan bentuk ekuivalen.
15. Feedback setiap miskonsepsi utama.
16. Rubrik penilaian.
17. Gerbang keluar.
18. Jalur bila gagal.
19. Jalur bila lulus.
20. Data yang disimpan Cadas.
21. Aksesibilitas dan fallback.

Setiap spesifikasi sesi HTML wajib menambahkan:
21. Flowchart sesi dan interactive exercise.
22. Microcopy, animasi/transisi, indikator progres, dan feedback states.
23. Mekanisme engagement dan kepuasan siswa serta alasan pedagogisnya.


### 6.7 Naskah dan storyboard video wajib

Untuk setiap video/segmen tulis:

| Field | Isi wajib |
|---|---|
| Video ID | ID unik |
| Tujuan video | Satu tujuan spesifik |
| Target durasi | Estimasi durasi |
| Audiens dan prasyarat | Siapa yang menonton dan apa yang harus diketahui |
| Narator | Gaya bahasa dan kecepatan |
| Naskah | Kalimat yang diucapkan, bukan sekadar poin |
| Adegan | Urutan visual |
| Visual | ID aset |
| Gerakan/animasi | Apa yang berubah dan mengapa |
| On-screen text | Teks ringkas |
| Pause/checkpoint | Waktu berhenti |
| Pertanyaan | Pertanyaan setelah segmen |
| Jawaban | Kunci dan alternatif sah |
| Feedback | Respons untuk benar/salah |
| Transisi | Lanjut ke bagian mana |
| Caption/transkrip | File dan status |

Video tidak boleh hanya direncanakan sebagai judul dan durasi. Narasinya harus cukup rinci untuk direkam/digenerate tanpa menafsirkan ulang konsep.

### 6.8 Pertanyaan antarvideo dan checkpoint

Setiap video atau segmen video wajib memiliki keputusan yang dibuat siswa:
- prediksi;
- mengisi jawaban antara;
- memilih alasan;
- menyusun representasi;
- mendeteksi kesalahan;
- menjawab contoh analog.

Jangan bertanya hanya untuk menjaga perhatian. Pertanyaan harus mengukur tujuan video.

Bila checkpoint gagal:
- berikan feedback singkat;
- tampilkan visual/narasi alternatif bila miskonsepsi konseptual;
- berikan latihan pendek;
- izinkan replay segmen yang relevan;
- catat pola kesalahan.

Bila checkpoint lulus:
- lanjutkan ke penjelasan atau praktik berikutnya;
- jangan mengulang video tanpa alasan.

### 6.9 Bank soal dan format respons

Untuk PG satu jawaban benar, setiap distraktor wajib salah secara deterministik berdasarkan stimulus dan konstruk, tidak ambigu atau tumpang tindih dengan kunci/opsi lain, serta masuk akal sebagai pilihan siswa. Jika digunakan untuk diagnosis, petakan distraktor ke miskonsepsi atau pola kesalahan yang dapat dijelaskan. Jangan membuat opsi jebakan yang hanya menguji tafsir bahasa.

Untuk setiap sesi/aktivitas, blueprint harus merinci:
- soal dan stimulus lengkap;
- kompetensi;
- tipe soal;
- jawaban final;
- langkah/solusi ideal;
- alternatif jawaban ekuivalen;
- rubrik;
- pola kesalahan;
- feedback;
- variasi parameter;
- sumber/provenance;
- status pemeriksaan.

Gunakan format yang tepat untuk tujuan:
- PG/PGK untuk keputusan/asesmen terstruktur;
- isian numerik untuk hasil pasti;
- respons terstruktur/short essay untuk langkah, model, alasan, dan interpretasi ketika ada guru yang menilai;
- pengurutan langkah, pilihan kategori, pilihan diagnosis kesalahan, atau isian nilai antara untuk bukti proses yang perlu dinilai otomatis;
- drag-and-drop/matching untuk pengelompokan atau urutan yang memang sesuai;
- manipulasi visual untuk memahami relasi.

**Batas pembelajaran mandiri:** respons uraian bebas tidak boleh menjadi satu-satunya bukti wajib untuk gate/mastery mandiri. Setiap konstruk proses yang menjadi bukti wajib mandiri harus dioperasionalkan ke format yang dapat dinilai otomatis secara deterministik (misalnya memilih urutan langkah, mengidentifikasi langkah salah, memilih model, atau mengisi nilai antara dengan aturan normalisasi per item). Jika konstruk proses tidak dapat diukur secara valid melalui format deterministik, nyatakan konstruk tersebut di luar gate mandiri dan gunakan hanya pada aktivitas yang dinilai guru. Jangan mengklaim bahwa pilihan jawaban otomatis membuktikan keseluruhan proses berpikir yang tidak benar-benar terobservasi.

Jangan memaksakan semua format pada setiap materi.

### 6.10 H5P activity map

Blueprint harus menyebut:
- aktivitas mana yang dibuat dalam HTML native;
- aktivitas mana yang dibuat sebagai H5P;
- content type H5P dan alasan pemilihannya;
- apakah H5P menilai jawaban atau hanya memberi pengalaman;
- event/xAPI yang diharapkan;
- data yang benar-benar tersedia;
- pemetaan hasil ke skill ID;
- mekanisme penyimpanan;
- fallback jika event atau nilai tidak tersedia.

H5P bukan pilihan otomatis untuk semua latihan. Gunakan HTML native untuk proses esai/tiga langkah yang membutuhkan rubrik khusus jika lebih tepat. H5P digunakan untuk aktivitas interaktif yang memang didukung content type dan runtime Cadas.

### 6.11 Final test dan remediasi per bab

Blueprint khusus wajib menentukan:

- tujuan final test;
- kompetensi yang diukur;
- jumlah/jenis butir;
- distribusi level;
- aturan pemilihan soal;
- batas waktu bila diperlukan dan punya dasar;
- kunci dan rubrik;
- syarat PASS;
- kondisi belum PASS;
- peta kesalahan ke sesi remediasi;
- retest yang berbeda dari soal sebelumnya;
- aturan status mastery;
- data laporan.

Final test tidak boleh hanya mengulang checkpoint video atau menggunakan soal yang sama dengan latihan terbimbing.

### 6.12 Pemetaan sumber ke aset produksi

Blueprint harus memiliki tabel traceability:

| Source section/paragraph | Unsur yang dipakai | Output produksi | ID output | Status |
|---|---|---|---|---|

Dengan peta ini, tim tahu bagian sumber mana yang menjadi narasi video, ilustrasi, contoh kerja, latihan, H5P, short essay, atau final test. Satu paragraf boleh dipetakan ke beberapa output; satu output dapat menggabungkan beberapa bagian sumber.

### 6.13 Mastery dan data Cadas

Blueprint wajib menetapkan:
- skill yang diuji;
- jenis bukti;
- aturan skor;
- skill kritis yang tidak dapat dikompensasi skor total;
- pengaruh bantuan/hint;
- syarat latihan mandiri;
- syarat transfer;
- data yang dikirim ke Cadas;
- status yang diperbarui;
- versi aturan mastery.

Ambang seperti 80% atau jumlah soal transfer tertentu harus ditandai sebagai rancangan awal sampai divalidasi melalui pilot. Jangan mengklaim angka tersebut sebagai standar resmi.

---

## 7. Video pembelajaran: standar produksi dan pedagogi

### 7.1 Video mikro, bukan ceramah panjang

Gunakan satu video untuk satu konsep/keputusan penting. Durasi ditentukan kompleksitas, usia, dan tujuan; durasi pendek adalah preferensi desain, bukan alasan menghilangkan penjelasan yang diperlukan.

Panduan awal:
- Video konsep/prasyarat sederhana: sekitar 1–2 menit.
- Video penjelasan inti/metode: sekitar 2–4 menit.
- Jika lebih panjang, pertimbangkan pemisahan per tujuan dan checkpoint.
- Jangan memecah terlalu kecil sampai konteks dan alur berpikir hilang.

### 7.2 Pola narasi

- Bahasa sesuai usia, jelas, dan tidak bertele-tele.
- Narator menyebut apa yang sedang dilihat.
- Jelaskan alasan, bukan hanya prosedur.
- Satu istilah untuk satu konsep secara konsisten.
- Hindari membacakan seluruh teks layar.
- Tampilkan angka/rumus bersamaan dengan saat dibahas.
- Tunjukkan peralihan dari konkret → visual → simbol jika cocok.
- Beri waktu bagi siswa untuk berpikir.

### 7.3 Video dibimbing aktivitas

Siklus:
`TONTON SEGMEN → JEDA → PERTANYAAN → RESPONS SISWA → FEEDBACK → LANJUT`

Jangan mengharuskan siswa menonton video penuh sebelum mencoba. Sebaliknya, jangan memotong narasi setiap beberapa detik tanpa kebutuhan kognitif.

### 7.4 Video remediasi

Video remediasi harus:
- menarget kesalahan tertentu;
- memakai representasi alternatif bila video utama gagal;
- fokus pada satu prasyarat;
- mengandung latihan;
- menutup dengan retest;
- memiliki jalur keluar kembali ke sesi utama.

### 7.5 Standar hasil media

- File video teroptimasi untuk web dan perangkat seluler.
- Caption/subtitle tersedia.
- Transkrip tersedia.
- Audio jelas.
- Rumus/angka muncul sebagai teks/vector terpisah bila memungkinkan.
- Hak penggunaan musik, gambar, suara, dan narator diperiksa.
- Simpan versi dan provenance file.

---

## 8. Visual dan ilustrasi: akurasi lebih penting daripada dekorasi

### 8.1 Tiga jenis visual

1. **Diagram matematis presisi:** dibuat secara deterministik dengan SVG/HTML/CSS/canvas teruji.
2. **Ilustrasi konteks:** dapat dibuat melalui ImageGen atau Canva.
3. **Animasi proses:** dibuat dengan HTML/SVG agar perubahan nilai/relasi dapat diaudit.

### 8.2 Aturan akurasi

Jangan mengandalkan gambar AI untuk:
- pecahan dan pembagian bagian;
- skala garis bilangan;
- sudut atau geometri dengan ukuran tertentu;
- grafik dan tabel data;
- label numerik;
- persamaan;
- ukuran/proporsi kuantitatif;
- diagram yang menjadi bukti jawaban.

Buat elemen tersebut dalam SVG/kode dengan nilai yang dapat diverifikasi.

### 8.3 Setiap visual wajib memiliki brief

- Visual ID.
- Skill/konsep.
- Tujuan belajar.
- Ukuran/aspect ratio.
- Komposisi.
- Objek.
- Label/teks.
- Nilai matematis dan sumber data.
- Interaksi/animasi.
- Palet/kontras.
- Larangan visual/anti-ambigu.
- Metode produksi.
- Cara validasi.
- Lokasi output dan versi.

### 8.4 ImageGen dan Canva

Gunakan ImageGen/Canva untuk ilustrasi konteks, karakter, suasana, dan benda yang tidak memerlukan angka presisi. Jangan menghasilkan satu poster penuh berisi rumus yang harus benar. Tambahkan rumus, label, angka, dan keterangan dalam HTML/SVG setelah ilustrasi dibuat.

### 8.5 Audit visual

Periksa:
- hubungan kuantitatif;
- skala;
- proporsi;
- jumlah bagian;
- label;
- keterbacaan;
- kontras;
- aksesibilitas;
- konsistensi dengan narasi;
- apakah visual benar-benar membantu pemahaman.

---

## 9. Latihan, H5P, dan variasi soal

### 9.1 Peran setelah sesi HTML terbimbing

Sesi HTML yang memadukan penjelasan dan praktik terbimbing harus selesai sebagai satu pengalaman. Setelah itu, siswa dapat masuk ke:
- latihan penguatan;
- latihan variasi;
- latihan penalaran;
- latihan campuran;
- final test;
- remediasi.

Aktivitas tersebut dapat menggunakan H5P, HTML native, atau kombinasi sesuai kebutuhan.

### 9.2 Pemilihan jenis aktivitas

Gunakan:
- Interactive Video bila pertanyaan terintegrasi ke titik tertentu dalam video.
- Fill in the Blanks untuk istilah/jawaban antara yang jelas.
- Drag and Drop untuk relasi/urutan/pengelompokan yang benar-benar cocok.
- Question Set untuk satu rangkaian latihan.
- Multiple Choice/Single Choice untuk keputusan terstruktur.
- HTML native untuk esai, pemodelan multi-tahap, rubrik tiga langkah, dan input yang memerlukan kontrol khusus.

Content type aktual harus diverifikasi terhadap H5P Runtime yang dipakai Cadas.

### 9.3 Variasi soal

Variasi harus tetap mengukur kompetensi yang sama. Perubahan dapat mencakup angka, konteks, representasi, urutan informasi, atau kesalahan yang ditampilkan. Setiap variasi harus:
- lolos hitung ulang;
- memiliki satu jawaban atau kriteria yang jelas;
- tidak ambigu;
- mempertahankan satuan;
- sesuai tingkat kesulitan;
- mempunyai kunci dan rubrik;
- diuji terhadap batas materi.

### 9.4 Respons terstruktur untuk penilaian proses

Untuk aktivitas yang dinilai guru, respons dapat meminta siswa menuliskan:
- DITANYAKAN;
- DIKETAHUI;
- DATA RELEVAN;
- MODEL/OPERASI;
- SIAPKAN;
- KERJAKAN;
- SELESAIKAN;
- FINAL ANSWER.

Blueprint dapat menghilangkan field yang tidak relevan pada soal langsung, tetapi harus menyatakan alasannya.

Untuk pembelajaran mandiri, jangan menjadikan short essay sebagai satu-satunya bukti wajib gate/mastery. Operasionalkan aspek proses yang dapat diamati ke format deterministik (misalnya memilih/mengurutkan langkah, mengidentifikasi kesalahan, memilih model, atau mengisi nilai antara). Jika proses tidak dapat direpresentasikan secara valid dengan format otomatis, tempatkan sebagai aktivitas pengayaan/latihan, bukan bukti kelulusan mandiri; gunakan penilaian guru bila aktivitas tersebut memang diperlukan.

---

## 10. Penilaian, mastery, final test, dan remediasi

### 10.1 Jenis asesmen

Pisahkan:
1. **Diagnostik prasyarat:** mengarahkan jalur awal.
2. **Checkpoint video:** memeriksa tujuan segmen.
3. **Praktik terbimbing:** mengecek proses dengan bantuan.
4. **Latihan mandiri:** mengecek prosedur tanpa bantuan penuh.
5. **TKA modelling assessment:** mengecek pertanyaan/data/model.
6. **Final test per bab:** sampel kompetensi bab secara seimbang.
7. **Transfer:** penerapan pada masalah baru.

### 10.2 Rubrik proses dan jawaban

Nilai komponen terpisah sesuai konstruk:
- Memahami pertanyaan.
- Memilih data.
- Membuat model.
- Menentukan strategi.
- Ketepatan operasi/langkah.
- Interpretasi/pemeriksaan.
- Final answer dan satuan.

Jawaban akhir benar tidak otomatis menutup kesalahan model/prosedur. Model benar tetapi salah hitung memerlukan remediasi berbeda dari model yang salah.

Untuk gate/mastery mandiri, setiap komponen proses yang menjadi bukti wajib harus memiliki indikator respons yang dapat dinilai otomatis secara deterministik. Rubrik tidak boleh menyimpulkan proses yang tidak terobservasi hanya dari jawaban akhir. Uraian bebas dan justifikasi terbuka dapat digunakan pada pembelajaran yang dinilai guru; keduanya bukan satu-satunya bukti wajib untuk kelulusan mandiri.

### 10.3 Final test per bab

Setiap blueprint khusus harus menetapkan:
- kisi-kisi;
- distribusi kompetensi;
- jumlah butir;
- format;
- variasi tingkat kesulitan;
- rubrik;
- aturan lulus;
- ketentuan percobaan;
- kebijakan waktu bila diperlukan;
- aturan remediasi dan retest.

Jangan gunakan kembali soal persis dari video sebagai final test. Gunakan soal baru yang mengukur target yang sama.

### 10.4 Remediasi

Remediasi harus diarahkan berdasarkan error code/skill:
- miskonsepsi konsep → video/visual alternatif;
- prasyarat gagal → materi prasyarat;
- kesalahan prosedur → latihan langkah terkait;
- model soal keliru → Question Detective;
- interpretasi jawaban salah → latihan satuan/konteks;
- transfer gagal → variasi konteks dengan bantuan yang dikurangi.

Setelah remediasi, lakukan retest yang setara tetapi bukan salinan soal sebelumnya.

### 10.5 Status mastery

Status disimpan per skill, bukan hanya satu nilai bab. Contoh:
- belum diuji;
- sedang belajar;
- perlu prasyarat;
- konsep dikuasai;
- prosedur dikuasai;
- pemodelan soal dikuasai;
- latihan mandiri lulus;
- final test lulus;
- mastered;
- perlu review.

Ambang numerik harus ditetapkan per materi dan diberi label awal/teruji. Jangan menyatakan ambang sebagai standar resmi tanpa sumber.

---

## 11. Cadas Learning Record dan integrasi teknis

### 11.1 Pembagian tanggung jawab

| Komponen | Tanggung jawab |
|---|---|
| HTML Learning Session | UI, video, visual, navigasi, input, feedback |
| H5P Runtime | Aktivitas interaktif dan data yang didukung content type |
| Cadas Learning Engine | Routing, identitas, aturan kelulusan, rekomendasi |
| Cadas Learning Record | Catatan percobaan, respons, status, versi, audit |
| Learning Package | Manifest, aset, sesi, konten, rubrik dan konfigurasi |

### 11.2 Cadas menjadi sumber kebenaran

HTML/H5P tidak boleh mengirim klaim “siswa sudah Mastered” untuk langsung dipercaya. Cadas memvalidasi hasil dan menerapkan aturan versi yang berlaku.

### 11.3 Data aktivitas minimum

Tentukan dan dokumentasikan field yang dibutuhkan. Minimal konsepnya:
- package_id/version;
- material_id/version;
- session_id;
- student identity dari sesi Cadas;
- skill_id/prerequisite_id;
- activity_id/type;
- attempt_id/number;
- waktu mulai/selesai;
- respons atau referensi respons;
- skor/max score bila tersedia;
- correctness bila dapat ditentukan;
- hint/support used;
- step status;
- final answer status;
- feedback code;
- source engine;
- validation status;
- aturan/rubrik versi berapa yang digunakan.

### 11.4 H5P/xAPI

- Verifikasi xAPI/event setiap content type yang dipakai.
- Jangan mengasumsikan semua content type mengirim jawaban atau detail yang sama.
- H5P bukan otomatis LRS Cadas.
- Simpan hasil tervalidasi pada Cadas sesuai kontrak.
- Deduplicate event/attempt.
- Pertahankan riwayat retry.
- Audit versi konten dan kunci.
- Jangan mengandalkan JavaScript halaman luar untuk membaca event H5P lintas origin tanpa mekanisme yang didukung dan diuji.
- Jangan melemahkan keamanan origin untuk sekadar menangkap nilai.

### 11.5 Privasi dan keamanan

- Identitas siswa dikelola oleh autentikasi Cadas.
- Kirim data minimum yang diperlukan.
- Batasi akses media dan hasil.
- Validasi payload di server.
- Jangan mengekspos answer key final yang tidak seharusnya terlihat.
- Tentukan retensi data dan akses laporan sesuai kebijakan aplikasi.
- Jangan mengklaim integrasi selesai sebelum uji end-to-end dilakukan.

---

## 12. Standar Learning Package per materi

Blueprint khusus harus memutuskan apakah satu bab menjadi satu paket dengan banyak sesi atau beberapa paket. Jangan menganggap satu bab harus satu HTML penuh.

Struktur konseptual:

```text
<material-slug>/
├── blueprint.md
├── sessions/
│   ├── S01-<slug>/
│   │   ├── session-blueprint.md
│   │   ├── index.html
│   │   ├── script.md
│   │   ├── storyboard.md
│   │   └── assets/
│   └── S02-<slug>/
├── video/
│   ├── scripts/
│   ├── storyboards/
│   ├── renders/
│   ├── captions/
│   └── transcripts/
├── visuals/
│   ├── visual-plan.md
│   ├── prompts/
│   ├── svg/
│   └── illustrations/
├── h5p/
│   ├── activity-map.md
│   └── packages/
├── question-bank/
│   ├── questions/
│   ├── answer-keys/
│   └── rubrics/
├── final-test/
│   ├── blueprint.md
│   ├── question-set/
│   └── answer-key/
├── remediation/
│   ├── remediation-map.md
│   └── activities/
└── qa/
    ├── content-audit.md
    ├── math-audit.md
    ├── visual-audit.md
    ├── technical-test.md
    └── acceptance-report.md
```

Buat direktori turunan saat artefaknya mulai dikerjakan. Blueprint khusus tetap menjadi pusat navigasi ke seluruh output.

### 12.1 Manifest

Minimal:
- package_id;
- package_version;
- material_id;
- source_material_path/version;
- title/grade/phase;
- language;
- session list;
- skill/prerequisite map;
- video/visual/H5P assets;
- question bank version;
- mastery rule version;
- runtime requirements;
- validation state;
- last audit date.

---

## 13. Standar UX, aksesibilitas, dan perangkat

- Mobile-first dan responsif.
- Satu tujuan utama per layar.
- Navigasi sesi jelas dan menampilkan progres yang tidak menyesatkan.
- Jangan memaksa siswa menonton ulang bagian yang sudah dikuasai.
- Video dapat pause/replay dan memiliki caption.
- Teks cukup besar, kontras, dan bahasa sesuai usia.
- Dukungan keyboard dan pembaca layar dipertimbangkan.
- Warna tidak menjadi satu-satunya pembeda.
- Animasi dapat dihentikan atau dikurangi.
- Jawaban dan feedback tidak hilang tanpa penjelasan.
- Sediakan state loading, error, unavailable media, dan offline/network recovery sesuai kemampuan aplikasi.
- Hindari gamifikasi yang mempermalukan siswa atau hanya mengutamakan kecepatan.

---

## 14. QA dan acceptance wajib

### 14.1 Audit sumber dan cakupan
- Apakah materi sumber dan versinya benar?
- Apakah kompetensi sesuai sumber resmi?
- Apakah pengayaan terpisah?
- Apakah ada klaim/soal di luar cakupan?

### 14.2 Audit akurasi bidang studi (domain-specific correctness)
- Verifikasi fakta, konsep, istilah, prosedur, representasi, contoh, latihan, kunci, dan feedback sesuai disiplin ilmu serta sumber yang berlaku.
- Periksa ketepatan model/argumen dan apakah kesimpulan didukung oleh stimulus atau sumber.
- Verifikasi setiap jawaban dan alasan penilaian; pastikan feedback salah tidak memperkuat miskonsepsi atau informasi keliru.
- **Khusus Matematika:** hitung ulang semua variasi dan kunci; periksa domain rumus, tanda, urutan operasi, satuan, pembulatan, dan bentuk ekuivalen.
- **Untuk domain lain:** gunakan pemeriksaan akurasi yang relevan (misalnya validitas sumber dan interpretasi teks IPS/PAI, keselamatan eksperimen IPA, atau kaidah bahasa dan ketepatan makna Bahasa Indonesia). Jangan memaksakan checklist Matematika.

### 14.3 Audit pedagogi
- Apakah prasyarat benar-benar diperlukan?
- Apakah diagnosis membedakan skill?
- Apakah video menjelaskan alasan?
- Apakah checkpoint menguji tujuan?
- Apakah siswa langsung praktik?
- Apakah soal transfer benar-benar baru?
- Apakah bantuan dikurangi secara bertahap?

### 14.4 Audit visual dan representasi
- Periksa akurasi seluruh label, angka, skala, legenda, relasi, proporsi, dan sumber visual sesuai domain.
- Pastikan visual merepresentasikan konsep/stimulus secara benar dan konsisten dengan narasi, item, serta feedback.
- Periksa keterbacaan pada perangkat sasaran, kontras, teks alternatif, dan kebutuhan aksesibilitas.
- **Khusus Matematika:** verifikasi skala, proporsi, satuan, posisi, dan relasi geometris/numerik; jangan memakai ilustrasi dekoratif sebagai sumber data presisi.

### 14.5 Audit implementability dan pengujian teknis
**Pada repository materi/blueprint:**
- Periksa apakah Session ID, Skill ID, Activity/Item ID, prasyarat, input/output evidence, kondisi selesai, dan transisi pedagogis cukup jelas untuk diterjemahkan tanpa menebak.
- Periksa konsistensi flowchart, tabel sesi, rubrik, manifest konten, dan versi artefak.
- Catat kebutuhan integrasi dan acceptance test yang harus dilaksanakan di repository LMS; jangan menyatakan runtime telah lulus.

**Pada repository LMS/artefak produksi:**
- Uji routing nyata, penyimpanan/pemulihan progres, H5P event/data, deduplikasi/retry, permission, akses media, browser/perangkat, package version, dan backward compatibility.
- Uji keamanan, authorization, aksesibilitas teknis, observability, serta perilaku kegagalan sesuai spesifikasi sistem.

Hasil pengujian runtime hanya boleh dilaporkan berdasarkan eksekusi pada artefak dan lingkungan yang disebutkan. Audit blueprint tidak menggantikan pengujian repository LMS.

### 14.6 Pisahkan tiga jenis status

- **PASS desain/konten:** blueprint, isi, soal, kunci, dan rancangan pedagogis memenuhi review.
- **PASS teknis:** runtime, penyimpanan, H5P, routing, aksesibilitas teknis, dan browser telah diuji.
- **Bukti pembelajaran:** data uji murid menunjukkan keterampilan dapat dipakai pada soal baru.

Jangan menyatakan ketiganya lulus hanya berdasarkan salah satunya.

---

## 15. Standar penamaan dan identitas

Gunakan ID konsisten dan stabil:

- Materi: `SD-01`, `SMP-01` atau konvensi repo yang telah ditetapkan.
- Skill: `FRACTION_EQUIVALENCE`, `ROUNDING_PLACE_VALUE`.
- Prasyarat: `PRE-FRACTION-01`.
- Sesi: `SD01-S01`.
- Video: `SD01-VID-S01-01`.
- Visual: `SD01-VIS-01`.
- Aktivitas: `SD01-ACT-S01-01`.
- Soal: `SD01-Q-001`.
- Rubrik: `SD01-RUBRIC-01`.
- Final test: `SD01-FT-01`.

ID harus stabil lintas versi bila kompetensinya sama. Jika konstruk berubah secara substantif, dokumentasikan ID baru atau pemetaan migrasi.

---

## 16. Template blueprint khusus

Blueprint setiap bab wajib mengikuti urutan ini. Jika suatu bagian tidak relevan, beri alasan tertulis, bukan menghilangkannya tanpa keterangan.

1. Identitas, versi, dan provenance.
2. Ringkasan materi dan tujuan digital.
3. Batas kompetensi, sumber resmi, dan pengayaan.
4. Peta kompetensi/skill.
5. Peta prasyarat dan dependency.
6. Diagnostik, kriteria lulus, dan routing.
7. Peta konsep dan miskonsepsi.
8. Peta sesi dan routing experience.
9. Rincian lengkap setiap sesi HTML.
10. Storyboard dan naskah setiap video.
11. Pertanyaan checkpoint antarvideo.
12. Praktik terbimbing.
13. TKA Question Understanding/Modelling bila relevan.
14. Integrasi metode tiga langkah.
15. Bank soal, variasi, kunci, dan rubrik.
16. H5P activity map dan spesifikasi content type.
17. Final test per bab.
18. Remediasi dan retest.
19. Mastery rules dan laporan Cadas.
20. Rencana visual/ilustrasi dan prompt produksi.
21. Pemetaan sumber ke output video/HTML/H5P/soal/visual.
22. Struktur package dan kontrak data.
23. QA dan acceptance criteria.
24. Student journey flowchart.
25. Flowchart interactive exercise per jenis aktivitas.
26. UX engagement, kepuasan, microcopy, feedback states, dan interaksi visual.
27. Status approval, pekerjaan, gap, dan keputusan terbuka.
28. Riwayat revisi.

### 16.1 Template peta sesi

| Session ID | Judul | Tujuan | Prasyarat | Durasi | Video | Checkpoint | Praktik terbimbing | Gate | Jika gagal | Jika lulus |
|---|---|---|---|---|---|---|---|---|---|---|

### 16.2 Template storyboard video

| Waktu | Narasi lengkap | Visual ID | Teks layar | Animasi | Checkpoint | Feedback |
|---|---|---|---|---|---|---|

### 16.3 Template spesifikasi soal

| Question ID | Skill | Stimulus/soal | Data/pertanyaan | Model | Langkah | Final answer | Alternatif | Rubrik | Error code |
|---|---|---|---|---|---|---|---|---|---|

### 16.4 Template traceability

| Referensi materi sumber | Tujuan/konsep | Video/script | Sesi HTML | Aktivitas H5P | Soal | Visual |
|---|---|---|---|---|---|---|

### 16.5 Template keputusan visual

| Visual ID | Konsep | Tujuan belajar | Komposisi | Nilai/label | Metode produksi | Interaksi | Validasi |
|---|---|---|---|---|---|---|---|

---

## 17. Program pilot dan eksperimen

Pilihan materi pilot **bukan bagian normatif universal**. Pilihan pilot adalah daftar kerja sementara untuk membuktikan apakah standar ini dapat diterapkan pada materi berbeda.

Rencana awal yang pernah dibahas:
- satu materi SD yang memiliki operasi/prosedur dan prasyarat jelas;
- satu materi SMP yang menuntut pemilihan strategi dan pemahaman konteks.

Kandidat awal adalah SD Operasi Bilangan Pecahan dan SMP Estimasi. Keduanya harus memiliki blueprint khusus yang tunduk pada standar universal ini. Kandidat SMP harus divalidasi dari dokumen final sebelum ditetapkan. Pilot boleh berubah setelah analisis materi.

Tujuan pilot:
- menguji apakah blueprint khusus cukup operasional;
- menguji satu sesi HTML lengkap dengan video dan praktik terbimbing;
- menguji jalur prasyarat dan retest;
- menguji pemetaan soal dan feedback;
- menguji integrasi H5P dan Cadas;
- menguji kualitas visual;
- menguji apakah siswa dapat menerapkan proses tanpa bantuan.

Jangan mengubah keputusan pilot menjadi asumsi bahwa seluruh bab harus memakai urutan dan jenis visual yang sama.

---

## 18. Blueprint ujian lintas bab/batch

Ujian lintas bab, misalnya ujian gabungan beberapa bab, **bukan bagian yang harus diproduksi bersamaan dengan blueprint materi tunggal**.

Ketika program ujian batch dimulai, buat dokumen blueprint terpisah yang:
- memetakan kompetensi dari beberapa bab;
- memastikan distribusi kompetensi seimbang;
- memeriksa prasyarat lintas bab;
- mengatur stimulus/soal gabungan tanpa mengaburkan konstruk;
- menetapkan tingkat kesulitan dan kisi-kisi;
- mempunyai bank soal, kunci, rubrik, aturan randomisasi, dan final test;
- menghindari pengulangan butir final test bab bila tujuan ujiannya mengukur transfer/cumulative mastery;
- mengirim hasil ke Cadas per skill dan per bab.

Blueprint batch tidak menggantikan blueprint tiap bab. Ia menggunakan skill map dari blueprint bab sebagai sumber.

---

## 19. Perubahan versi dan tata kelola

- Setiap perubahan blueprint khusus harus mencatat alasan dan dampaknya.
- Perubahan materi sumber memicu pemeriksaan dampak ke video, soal, visual, H5P, dan HTML.
- Perubahan kunci/rubrik memicu penilaian ulang terhadap percobaan terdampak bila diperlukan.
- Versi paket yang sedang digunakan siswa tidak boleh berubah tanpa versioning.
- Jangan menghapus materi lama yang menjadi sumber hasil belajar tanpa kebijakan migrasi.
- Catat apa yang selesai, sedang berjalan, terblokir, dan belum dikerjakan.
- Jangan menyebut file “selesai” bila storyboard/naskah/visual/runtime belum dibuat.
- Perubahan lintas banyak materi harus memakai standar yang sama dan diverifikasi per folder.

---

## 20. Prinsip keputusan desain — apa yang wajib, fleksibel, dan dilarang

### 20.1 Wajib
- Membaca master blueprint dan sumber materi.
- Membuat blueprint khusus sebelum produksi.
- Menunggu status `APPROVED` eksplisit sebelum membuat dokumen/artefak turunan apa pun.
- Menyimpan semua rancangan rinci dalam satu blueprint selama status belum APPROVED.
- Menyertakan student journey flowchart dan flowchart interactive exercise.
- Merancang UX menarik dan memuaskan tanpa mengorbankan akurasi/pedagogi.
- Menempatkan blueprint khusus di folder bab.
- Memetakan prasyarat, sesi, video, checkpoint, latihan, H5P, final test, remediasi, visual, dan data Cadas.
- Menyelesaikan penjelasan dan praktik terbimbing dalam satu sesi HTML yang koheren.
- Menilai proses dan final answer.
- Menguji retest dan transfer.
- Melakukan audit matematika dan visual.

### 20.2 Fleksibel
- Jumlah sesi per bab.
- Durasi video sesuai kompleksitas.
- Jumlah checkpoint.
- Apakah aktivitas memakai H5P atau HTML native.
- Apakah soal menggunakan short essay, PG/PGK, atau campuran.
- Urutan rinci konsep, selama dependency dan alasan pedagogis benar.
- Tema cerita, karakter, dan gaya ilustrasi.
- Jumlah visual dan jenis animasi.

### 20.3 Dilarang
- Membuat naskah, storyboard, visual brief, prompt aset, bank soal terpisah, rubrik terpisah, H5P, HTML, manifest, atau dokumen QA sebelum blueprint khusus berstatus APPROVED.
- Generate langsung tanpa blueprint khusus.
- Copy pola satu materi ke materi lain tanpa analisis sumber.
- Mengubah kompetensi inti tanpa verifikasi.
- Menjadikan visual dekoratif sebagai pengganti representasi konsep.
- Menggunakan AI image sebagai sumber angka atau diagram presisi.
- Menganggap watch completion sebagai mastery.
- Menganggap final answer benar sebagai bukti seluruh proses benar.
- Menganggap H5P otomatis menyimpan seluruh hasil ke Cadas.
- Menganggap semua content type H5P memberikan data yang sama.
- Mengklaim uji teknis atau uji murid yang belum dilakukan.
- Menyatukan final test lintas bab ke blueprint setiap bab; buat blueprint batch terpisah saat dibutuhkan.

---

## 21. Checklist sebelum produksi per materi

### Sumber dan struktur
- [ ] Master blueprint versi terbaru telah dibaca.
- [ ] Materi final yang benar telah dibaca.
- [ ] Sumber resmi dan batas kompetensi diverifikasi.
- [ ] Folder bab sesuai slug telah dibuat.
- [ ] Blueprint khusus ada di folder bab.
- [ ] Tautan sumber/versi/provenance tercatat.

### Pedagogi dan routing
- [ ] Skill map lengkap.
- [ ] Peta prasyarat dan dependency lengkap.
- [ ] Diagnostik dan retest dirancang.
- [ ] Jalur siap/belum siap ditetapkan.
- [ ] Peta semua sesi dan routing dibuat.
- [ ] Sesi HTML penjelasan + praktik terbimbing utuh.
- [ ] Video dan checkpoint ditentukan.
- [ ] TKA modelling ditempatkan secara tepat.
- [ ] Tiga langkah konsisten dengan materi final.
- [ ] Latihan mandiri dan transfer tersedia.

### Konten produksi
- [ ] Naskah video lengkap.
- [ ] Storyboard lengkap.
- [ ] Pertanyaan checkpoint dan kunci tersedia.
- [ ] Bank soal dan variasi tersedia.
- [ ] Rubrik proses dan final answer tersedia.
- [ ] H5P activity map tersedia.
- [ ] Final test dan remediasi ditetapkan.
- [ ] Visual plan dan validasi aset tersedia.

### Integrasi dan acceptance
- [ ] Skill/activity ID stabil.
- [ ] Data yang dikirim ke Cadas ditetapkan.
- [ ] H5P event/score diverifikasi per content type.
- [ ] Mastery ditentukan server/Cadas.
- [ ] QA matematika selesai.
- [ ] QA pedagogi selesai.
- [ ] QA visual selesai.
- [ ] QA teknis selesai.
- [ ] Status acceptance dilaporkan secara terpisah.

---

## 22. Referensi teknis dan pedagogis

Setiap blueprint khusus wajib menambahkan sumber yang benar-benar relevan untuk materinya. Referensi berikut adalah titik awal umum, bukan pengganti verifikasi sumber resmi per bab:

- Pusat Asesmen Pendidikan / portal TKA: https://pusmendik.kemendikdasmen.go.id/tka/
- Kurikulum dan Capaian Pembelajaran Kemendikdasmen: https://kurikulum.kemendikdasmen.go.id/
- H5P Documentation: https://h5p.org/documentation
- xAPI Specification: https://github.com/adlnet/xAPI
- IES What Works Clearinghouse: https://ies.ed.gov/ncee/wwc/
- Education Endowment Foundation: https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports

### Aturan kutip/referensi
- Catat judul, penerbit, tahun, URL, tanggal akses, dan fungsi sumber.
- Bedakan sumber normatif, sumber pedagogi, dan keputusan desain internal.
- Jangan menyebut hasil penelitian sebagai bukti langsung efektivitas implementasi Les Cadas.
- Jangan menyalin soal resmi dalam jumlah atau bentuk yang melanggar hak penggunaan; buat soal simulasi dan beri label dengan jujur.

---

## 23. Pilot registry dan status dokumen turunan

Bagian ini hanya mencatat status pilot sebagai informasi program yang berubah, bukan mengunci isi universal.

| Jenjang | Kandidat | Status | Syarat sebelum blueprint khusus |
|---|---|---|---|
| SD | Operasi Bilangan Pecahan | Kandidat pilot | Gunakan materi final yang telah diaudit; validasi ulang pemetaan sumber dan versi |
| SMP | Estimasi | Kandidat pilot | Baca dokumen final SMP; verifikasi judul, cakupan, prasyarat, dan kunci |

Blueprint khusus setiap kandidat harus dibuat dalam folder babnya masing-masing. Setelah dibuat, tautkan lokasinya pada registry ini.

---

## Riwayat revisi

- **1.0:** rancangan awal yang masih mencampur standar universal dengan pilihan pilot dan contoh materi.
- **2.0 — 31 Desember 2026:** dipisahkan menjadi pedoman universal; ditambahkan standar folder per bab, template blueprint khusus, struktur sesi HTML utuh, spesifikasi naskah/storyboard video, checkpoint, bank soal, H5P, final test, remediasi, traceability sumber-ke-output, visual, integrasi Cadas, tata kelola versi, dan aturan bahwa pilot hanya registry, bukan norma universal.
- **2.1 — 31 Desember 2026:** menambahkan hard approval gate yang melarang dokumen/artefak turunan sebelum blueprint disetujui eksplisit; mewajibkan student journey flowchart, interactive exercise flowchart, dan spesifikasi UX engagement/kepuasan siswa.
- **2.2:** tidak ada entri perubahan terpisah yang dapat diverifikasi pada riwayat yang tersedia; isi versi tidak direkonstruksi tanpa bukti.
- **2.3 — 1 Januari 2027:** memperjelas cakupan universal lintas mata pelajaran, memisahkan pola khusus Matematika, memperbaiki penomoran bagian tambahan, serta menetapkan profil domain dan kewajiban adaptasi subject-specific.
- **2.4 — 1 Januari 2027:** memperjelas otoritas master blueprint domain sebagai acuan utama pembuatan blueprint bab; dokumen acuan TKA berfungsi sebagai sumber pendukung konteks dan data.
- **2.5 — 2 Januari 2027:** memperjelas bahwa bukti proses pada gate/mastery mandiri harus dapat dinilai otomatis secara deterministik; membedakan fresh-room review independen sebelum approval pemilik dari audit AI internal dan human approval.
- **2.6 — 2 Januari 2027:** menambahkan prinsip lintas domain untuk memisahkan gerbang penguasaan presisi dari latihan kecepatan/manajemen waktu bila performa berbatas waktu merupakan target; presisi harus dibuktikan lebih dahulu, dipantau sebagai guardrail, dan dipulihkan melalui remediasi bila menurun. Rincian sesi tetap ditetapkan blueprint domain; S02-A/S02-B dan Three-Step tidak dijadikan kewajiban universal.
- **2.7 — 2 Januari 2027:** menambahkan hierarki empat dokumen acuan; menegaskan konsistensi lintas dokumen untuk kontrak Full HTML inti; menetapkan mutu distraktor PG dan definisi LMS; memperbaiki penomoran template.
- **2.8 — 2 Januari 2027:** menyelaraskan §3.5 sebagai contoh metode domain Matematika, mengubah §14.2 menjadi audit akurasi lintas bidang studi, memperluas audit visual menjadi representasi domain, dan memisahkan pemeriksaan implementability blueprint dari pengujian runtime yang menjadi tanggung jawab repository LMS.
- **2.9 — 2 Januari 2027:** memperjelas pengecualian domain Matematika: S02-A/S02-B wajib di setiap bab Matematika dan TKA menjadi model acuan desain latihan waktu/ujian sekolah Matematika; detail tetap berada di master dan protokol TKA domain.


---

## 24. Standar universal — pretest terpisah dan orkestrasi LMS

Ketentuan ini menjadi standar otoritatif arsitektur perjalanan belajar dan menggantikan pola diagnostik yang menempatkan pretest di dalam Full HTML.

### 24.1 Pretest mandiri
- Setiap bab dimulai dengan Sesi 0 — Pretest, satu artefak HTML mandiri dan wajib untuk semua murid.
- Pretest mengukur kompetensi prasyarat yang relevan, bukan menggantikan pengajaran materi inti.
- Hasil dikirim sebagai evidence per Skill ID kepada LMS.
- Pretest tidak memuat seluruh materi, remediasi panjang, atau logika orkestrasi bab.

### 24.2 Routing berbasis kompetensi
- Jangan menggunakan nilai total sebagai satu-satunya dasar routing.
- Jika seluruh prasyarat kritis terpenuhi, murid melewati seluruh sesi prasyarat dan langsung masuk Sesi 1 — Full HTML inti.
- Jika ada kesenjangan, LMS memilih satu atau dua sesi HTML prasyarat yang relevan.
- Prasyarat yang telah dikuasai tidak perlu diulang.
- Semua murid, termasuk yang langsung lulus pretest, wajib menyelesaikan Full HTML sesi inti.

### 24.3 Pemisahan tanggung jawab
- HTML/H5P menjalankan satu sesi dengan tujuan, interaksi, feedback, dan kondisi penyelesaian yang jelas.
- Istilah **LMS** dalam dokumen Les Cadas merujuk pada Cadas Learning Engine/LMS Cadas sebagai sistem orkestrasi identitas, kelas, progress, evidence, dan mastery. Definisi ini tidak menyatakan bahwa seluruh kemampuan tersebut telah diimplementasikan atau diuji.
- LMS mengatur perjalanan antarsesi: routing, unlock, progress, attempts, resume, mastery, remediasi, dan pelaporan.
- Artefak hanya mengirim evidence; LMS memutuskan status penguasaan dan sesi berikutnya.

### 24.4 Session Manifest
Setiap bab harus memiliki definisi sesi terstruktur berisi Session ID, jenis artefak, tujuan/Skill ID, status wajib atau kondisional, prasyarat, aturan unlock, versi, dan tujuan routing. Manifest dibaca LMS dan harus konsisten dengan blueprint.

### 24.5 Kinerja dan modularitas
- Gunakan lazy loading: muat hanya sesi yang dibutuhkan.
- Jangan mengunduh semua HTML/H5P dan aset bab saat murid membuka bab.
- Hindari satu HTML raksasa yang mengatur seluruh cabang.
- Hindari pemecahan berlebihan; Full HTML inti tetap satu pengalaman utuh yang menghubungkan penjelasan/media, checkpoint, strategi inti yang sesuai bidang studi, dan praktik terbimbing.
- Simpan progress dan evidence di LMS agar sesi dapat dilanjutkan.

### 24.6 Flowchart wajib
Setiap blueprint bab wajib memuat master flowchart bab dan flowchart setiap sesi HTML/H5P. Master flowchart harus memberi label eksplisit: Sesi 0 — Pretest (HTML), Sesi P1/P2 — Prasyarat (HTML, kondisional), Sesi 1 — Full HTML (Inti, wajib), sesi latihan HTML/H5P, Final Test, remediasi, dan retest.

### 24.7 Dokumen pendamping LMS
lms-recommendation.md menerjemahkan blueprint menjadi kebutuhan implementasi LMS: orkestrasi sesi, manifest, routing, evidence, mastery, resume, lazy loading, integrasi H5P, keamanan, analitik, dan acceptance criteria. Dokumen ini bukan pengganti blueprint dan bukan izin implementasi atau deployment.



---

## 25. Acuan audit AI lintas mata pelajaran

Seluruh audit AI terhadap master blueprint maupun blueprint khusus mata pelajaran/bab wajib menggunakan dokumen **`ai-audit-reference.md`** sebagai pedoman audit bersama. Pedoman tersebut menguraikan prinsip pedagogi Les Cadas, pembedaan standar universal dan penyesuaian mata pelajaran, protokol audit, severity, traceability, format laporan, serta batas klaim AI.

Pisahkan dua aktivitas: **fresh-room review independen** untuk menguji dokumen sebelum diajukan kepada pemilik sesuai project-rules.md, dan **audit AI internal** untuk memeriksa konsistensi/acceptance sesuai pedoman audit. Fresh-room review oleh LLM eksternal dapat dicatat sebagai review AI independen, bukan sebagai review manusia/ahli atau validasi empiris. Audit AI internal dan fresh-room review tidak menggantikan approval pemilik, verifikasi sumber resmi, atau pengujian runtime. Approval pemilik tetap merupakan keputusan terpisah.



## 26. Standar universal lintas mata pelajaran — otoritas dan adaptasi domain

Bagian ini menetapkan cakupan universal dokumen. Jika bagian lama yang berorientasi Matematika bertentangan dengan §26, gunakan §26. Bagian kompetensi prosedural, Three-Step, TKA Question Detective, representasi pecahan, dan contoh perhitungan adalah pola khusus Matematika, bukan kewajiban lintas mata pelajaran.

### 26.1 Cakupan universal
Master Blueprint berlaku untuk seluruh mata pelajaran, jenjang, dan fase Les Cadas yang dipilih untuk pembelajaran digital: Matematika, Bahasa Indonesia, IPA, IPS, PAI, dan mata pelajaran lain yang ditetapkan kemudian. Prinsip universal:
- tujuan/kompetensi bersumber dan dapat ditelusuri;
- prasyarat didiagnosis bila relevan dan dapat diuji secara valid;
- perjalanan belajar terdiri dari sesi dengan tujuan, entry, exit, dan evidence yang jelas;
- penjelasan diikuti aktivitas berpikir/bertindak;
- feedback, latihan, asesmen, remediasi, dan transfer selaras dengan tujuan;
- progress dan evidence disimpan serta dapat ditinjau;
- aksesibilitas, kesesuaian usia, fairness, privasi, dan learner safety dirancang sejak awal;
- LMS mengorkestrasi perjalanan lintas sesi;
- klaim desain, runtime, dan hasil belajar dipisahkan.

### 26.2 Universal versus subject-specific

| Universal — berlaku lintas mata pelajaran | Khusus domain — dipilih bila relevan |
|---|---|
| Provenance sumber dan kompetensi | Representasi, istilah, metode, strategi berpikir khas bidang studi |
| Learning outcome terukur | Three-Step Matematika, Question Detective, eksperimen IPA, analisis teks, interpretasi sumber IPS |
| Peta sesi, routing, kondisi selesai | Jumlah sesi, durasi, media, urutan materi |
| Aktivitas yang menguji tujuan | Manipulasi visual, diskusi, eksperimen, produksi teks, latihan hitung, simulasi |
| Feedback dan dukungan spesifik | Error taxonomy dan rubrik khusus domain |
| Asesmen, mastery, remediasi, retest, transfer | Jenis respons dan evidence yang sah untuk kompetensi domain |
| Flowchart master dan flowchart tiap sesi | Bentuk diagram/aktivitas yang sesuai materi |
| Evidence, attempt, versi, audit trail | Instrumen dan indikator evidence khusus domain |

Jangan menyalin contoh Matematika menjadi kewajiban Bahasa Indonesia, IPA, IPS, atau PAI. Blueprint wajib menjelaskan alasan pemilihan/penghilangan metode.

### 26.3 Profil domain minimum
Panduan adaptasi (bukan silabus atau standar kurikulum):
- **Matematika:** konsep, representasi konkret/visual/simbolik bila sesuai, prosedur, penalaran, pemodelan, pemeriksaan, transfer.
- **Bahasa Indonesia:** pemahaman teks, kosakata, inferensi, struktur/genre, tujuan komunikasi, produksi teks, revisi.
- **IPA:** observasi, pertanyaan, model/representasi, penalaran berbasis bukti, eksperimen aman bila relevan, penjelasan fenomena.
- **IPS:** ruang/waktu, konteks sosial, sebab-akibat, perspektif, interpretasi sumber, penalaran sosial.
- **PAI:** ketepatan sumber/konsep, pemahaman nilai, refleksi, penerapan sesuai usia, kehati-hatian terhadap perbedaan penafsiran.

CP/kurikulum dan sumber normatif resmi harus diverifikasi terpisah untuk setiap domain. Daftar profil ini tidak menggantikan CP, TP, atau standar asesmen resmi.

### 26.4 Diagnosis dan routing lintas domain
S00 Pretest mandiri wajib untuk semua murid pada setiap bab. Butir mengukur kesiapan/prasyarat yang relevan; jika tidak ada prasyarat bermakna, gunakan baseline readiness/diagnostic yang tidak menguji materi inti yang belum diajarkan. Jangan membuat pretest formalitas. LMS merutekan berdasarkan evidence per kompetensi. Murid yang lulus prasyarat melewati sesi prasyarat, tetapi tetap wajib menyelesaikan S01 Full HTML inti.

### 26.5 S01 Full HTML inti
S01 Full HTML inti wajib untuk semua murid pada setiap bab. Sesi memadukan orientasi, penjelasan/narasi/media, checkpoint, aktivitas, praktik terbimbing, feedback, dan ringkasan. Urutan dan bentuknya ditentukan domain; tidak semua materi harus menggunakan video atau Three-Step. Jangan memecah rangkaian penjelasan-praktik yang saling bergantung hanya demi modularitas teknis. Sesi lanjutan, H5P, asesmen, dan remediasi dapat menjadi unit terpisah.

### 26.6 Assessment dan mastery
Setiap learning outcome dipetakan ke aktivitas dan evidence yang benar-benar mengukur kemampuan. Bedakan completion, skor aktivitas, mastery kompetensi, dan penyelesaian bab. Menonton, klik, atau skor H5P tidak otomatis membuktikan mastery. Aturan mastery spesifik per kompetensi, transparan, dapat ditinjau guru, dan AI tidak menjadi satu-satunya pengambil keputusan berdampak tinggi.

### 26.7 Kewajiban blueprint lintas domain
Setiap blueprint bab wajib menyertakan: (1) sumber/versi dan peta kompetensi; (2) alasan prasyarat dan diagnostik bila relevan; (3) peta sesi dan master flowchart; (4) flowchart setiap sesi HTML/H5P/asesmen mandiri; (5) aktivitas, feedback, evidence; (6) kisi-kisi asesmen, rubrik, mastery, remediasi, retest, transfer; (7) traceability sumber → kompetensi → sesi → aktivitas → evidence → keputusan LMS; (8) aksesibilitas, usia, fairness, privasi, learner safety; (9) acceptance criteria desain dan daftar pengujian runtime yang belum dilakukan.

Bila performa berbatas waktu relevan, blueprint juga wajib menetapkan: (10) gerbang presisi teknik/proses dan jawaban sebelum latihan kecepatan; (11) fase latihan presisi dan validasi dengan item/evidence yang memadai; (12) fase peningkatan kelancaran, benchmark, dan/atau simulasi waktu sesuai konstruk; (13) metrik presisi dan waktu yang dicatat terpisah; serta (14) aturan remediasi/kembali ke fase presisi bila ketepatan menurun. Jangan memaksakan timer atau struktur ini pada mata pelajaran/kompetensi yang tidak menargetkan performa berbatas waktu.

### 26.8 Status pola domain Matematika
Bagian Three-Step, TKA modelling, contoh rumus, dan contoh pecahan tetap berlaku sebagai panduan Matematika jika sesuai sumber. Bagian tersebut bukan kewajiban universal. Blueprint mata pelajaran lain wajib memakai profil dan metode yang sesuai sumber serta keputusan pemilik.




---

## Persetujuan Owner

- **Dokumen:** `master-blueprint.md`
- **Versi yang disetujui:** 2.9
- **Status persetujuan Owner:** `APPROVED`
- **Tanggal persetujuan:** 3 Januari 2027
- **Keputusan:** Owner memberikan persetujuan eksplisit atas versi 2.9.
- **Batas persetujuan:** persetujuan berlaku untuk dokumen dan versi ini. Persetujuan tidak menyatakan bahwa seluruh blueprint bab, artefak produksi, implementasi/runtime LMS, atau efektivitas pembelajaran telah selesai atau tervalidasi. Fresh-room review, audit AI internal, otorisasi produksi, QA artefak, acceptance runtime, dan validasi empiris tetap merupakan gerbang terpisah sesuai ketentuan dokumen.
