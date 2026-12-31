# MASTER BLUEPRINT
## Cadas Adaptive Video Learning untuk Penguasaan Matematika dan Keterampilan Soal TKA

- **Status:** Blueprint induk — rancangan pembelajaran dan spesifikasi produk; belum merupakan implementasi HTML.
- **Versi:** 1.0
- **Tanggal:** 31 Desember 2026
- **Bahasa:** Indonesia
- **Pilot yang direncanakan:** SD — 1.5 Operasi Bilangan Pecahan; SMP — 1.2 Estimasi (judul/cakupan SMP wajib divalidasi terhadap materi final SMP sebelum storyboard dan bank soal dibekukan).
- **Repositori:** `koenbroto25/materi-les-cadas`
- **Prinsip sumber kebenaran:** materi final yang telah diaudit tetap menjadi sumber konten dan batas kompetensi; blueprint ini mengatur pengalaman belajar digital, asesmen adaptif, video, aktivitas H5P, dan integrasi Cadas.

---

## 1. Ringkasan eksekutif

Cadas Adaptive Video Learning adalah pola pembelajaran digital yang menggabungkan:

1. **Diagnosis prasyarat** untuk mengetahui keterampilan dasar yang sudah dan belum dikuasai.
2. **Video mikro dan visual interaktif** untuk menjelaskan konsep secara singkat dan terarah.
3. **Praktik langsung** setelah setiap penjelasan, bukan menunggu sampai video panjang selesai.
4. **Penguasaan operasi matematika dasar** sebelum siswa menghadapi soal cerita yang lebih kompleks.
5. **TKA Question Detective** untuk melatih siswa memahami pertanyaan, mengidentifikasi data, memilih data relevan, membaca hubungan, dan menyusun model matematika.
6. **Three-Step Solutive Learning** untuk menyelesaikan model masalah: Siapkan → Kerjakan → Selesaikan.
7. **Latihan mandiri, variasi soal, dan transfer** untuk membuktikan bahwa siswa dapat menerapkan metode tanpa bantuan.
8. **Cadas Learning Record** sebagai sumber kebenaran status belajar, progres, dan keputusan mastery.

Tujuan produk bukan sekadar membuat materi menjadi HTML yang menarik. HTML harus bertindak sebagai **pelatih berpikir matematika**: mendeteksi kebutuhan siswa, memberikan bantuan yang tepat, meminta siswa mempraktikkan proses, mengenali pola kesalahan, dan menguji penerapan pada soal baru.

### Janji pembelajaran

> Siswa memahami apa yang ditanyakan, mengetahui data yang diperlukan, memilih hubungan atau operasi yang tepat, menyelesaikan dengan tiga langkah, lalu memeriksa dan menyatakan jawaban akhir secara benar.

### Prinsip desain yang tidak boleh dilanggar

- Jangan menganggap menonton video sampai selesai sebagai bukti penguasaan.
- Jangan menganggap jawaban akhir benar sebagai bukti bahwa proses berpikir benar.
- Jangan memaksa siswa yang sudah menguasai prasyarat menonton semua video dasar.
- Jangan melabeli siswa sebagai lemah; status hanya berlaku untuk keterampilan dan materi yang sedang dipelajari.
- Jangan mengajarkan kata kunci soal cerita sebagai aturan mekanis. Siswa harus memahami hubungan dalam konteks.
- Jangan memakai gambar AI untuk menyatakan angka, pecahan, skala, atau relasi matematis yang harus presisi.
- Jangan menyamakan latihan esai terbuka di modul belajar dengan format resmi soal TKA. Esai dipakai untuk memperlihatkan proses berpikir; bentuk latihan objektif/PG/PGK dapat ditambahkan sesuai kisi-kisi dan contoh resmi yang telah diverifikasi.
- Jangan menyatakan efektivitas empiris sebelum dilakukan uji coba murid.

---

## 2. Landasan materi dan batas cakupan pilot

### 2.1 Pilot SD — 1.5 Operasi Bilangan Pecahan

Materi acuan:

`materi matematika/sd/materi-final/05-operasi-bilangan-pecahan.md`

Versi materi final yang dibaca: **2.0, 31 Desember 2026**, berstatus lulus audit desain dan audit matematika internal.

Cakupan inti yang harus dipertahankan:

- Penjumlahan dan pengurangan bilangan pecahan.
- Perkalian bilangan pecahan dengan bilangan asli.
- Pembagian bilangan pecahan dengan bilangan asli.
- Penyederhanaan hasil.
- Penulisan hasil lebih dari satu sebagai pecahan campuran.
- Pemeriksaan dengan operasi balik dan kewajaran.
- Konteks cerita sampai dua operasi berurutan sebagai latihan aplikasi/transfer.

Batas penting dari materi final:

- Pecahan × pecahan dan pecahan ÷ pecahan bukan kompetensi inti eksplisit bab ini; jika ditampilkan, tempatkan sebagai pengayaan terpisah.
- Pecahan campuran pada inti dipakai sebagai bentuk hasil/interpretasi, bukan sebagai operan latihan inti.
- Pembagi pada pembagian dengan bilangan asli harus n ≥ 1; pembagian dengan nol tidak terdefinisi.
- Metode KPK menjadi metode utama untuk menyamakan penyebut. Kali silang hanya alternatif bersyarat setelah pemahaman konsep dan PASS, bukan metode awal.
- Tiga Langkah Cepat dalam materi final diberikan setelah PASS; jangan mengganti urutan konsep dengan hafalan rumus cepat.

Prasyarat utama dari materi:

1. Makna pembilang dan penyebut.
2. Pecahan senilai.
3. KPK.
4. Kelancaran operasi bilangan dasar.
5. Penguatan garis bilangan pecahan dan pecahan campuran sebagai representasi nilai.

### 2.2 Pilot SMP — Estimasi

Pilot SMP direncanakan pada materi **Estimasi** karena kompetensi ini dapat memperlihatkan perbedaan antara menghitung, memperkirakan, memilih strategi, dan menafsirkan hasil dalam konteks.

Namun, sebelum produksi, tim wajib membaca materi final SMP yang menjadi sumber dan mengunci:

- Nomor dan judul materi yang benar.
- Elemen dan batas kompetensi TKA/CP.
- Jenis estimasi yang benar-benar tercakup.
- Prasyarat numerasi yang relevan.
- Contoh, latihan, kunci, dan batas kompleksitas.
- Istilah dan tiga langkah yang sudah dipakai pada materi final.

Blueprint tidak boleh memperluas materi SMP menjadi batas bawah/atas, interval, atau teknik lain sebagai kompetensi inti kecuali materi final dan sumber kurikulum/TKA yang telah diverifikasi mendukungnya. Contoh anggaran dalam blueprint adalah konteks desain yang perlu disesuaikan dengan cakupan final.

### 2.3 Hierarki sumber kebenaran

Jika terjadi perbedaan, gunakan urutan berikut:

1. Sumber normatif resmi TKA/CP yang telah diverifikasi.
2. Materi final Les Cadas yang telah diaudit dan keputusan cakupan pemilik materi.
3. Kunci dan perhitungan yang diverifikasi secara matematis.
4. Blueprint pengalaman belajar digital ini.
5. Konten video, visual, dan variasi soal yang diproduksi berdasarkan empat lapisan di atas.

Blueprint tidak berwenang mengubah batas kompetensi materi final secara diam-diam.

---

## 3. Model kompetensi: dua lapisan penguasaan

Sistem harus membedakan dua kemampuan besar. Keduanya saling terkait, tetapi tidak boleh dicampur menjadi satu skor.

### 3.1 Skill A — Penguasaan matematika dasar

Siswa mampu:

- Memahami konsep dan representasi.
- Melakukan operasi dengan benar.
- Menjelaskan alasan prosedur.
- Menuliskan jawaban antara.
- Memeriksa hasil dengan operasi balik atau kewajaran.

Untuk SD 1.5, contohnya adalah memahami unit pecahan, menyamakan penyebut, menjumlah/mengurangkan pembilang, mengalikan atau membagi pecahan dengan bilangan asli, menyederhanakan, dan menafsirkan hasil.

### 3.2 Skill B — TKA Problem Understanding dan Modelling

Siswa mampu:

1. **DITANYAKAN:** mengidentifikasi apa yang benar-benar diminta soal.
2. **DIKETAHUI:** menemukan informasi yang diberikan.
3. **DATA RELEVAN:** memilih informasi yang diperlukan dan mengabaikan informasi yang tidak relevan.
4. **HUBUNGAN:** memahami perubahan, perbandingan, kelompok, bagian sama besar, atau relasi lain dalam konteks.
5. **MODEL/OPERASI:** menyusun representasi atau ekspresi matematika yang sesuai sebelum menghitung.

Skill B tidak boleh direduksi menjadi mencari kata kunci. Kata “ditambah”, “tersisa”, “masing-masing”, atau “lebih banyak” tidak selalu cukup untuk menentukan operasi tanpa memahami hubungan dalam cerita.

### 3.3 Skill C — Three-Step Solutive Learning

Setelah model masalah terbentuk, siswa menerapkan:

1. **SIAPKAN:** siapkan representasi, samakan unit bila diperlukan, tentukan urutan dan operasi, serta pastikan informasi cukup.
2. **KERJAKAN:** jalankan operasi, tampilkan perhitungan antara, dan pertahankan ketelitian.
3. **SELESAIKAN:** sederhanakan/interpretasikan hasil, sertakan satuan, jawab sesuai pertanyaan, dan periksa kewajaran atau operasi balik.

### 3.4 Bentuk integrasi

`TKA Question Understanding → Mathematical Model → Three-Step Solutive Learning → Final Answer`

DITANYAKAN dan DIKETAHUI bukan pengganti tiga langkah. Keduanya merupakan lapisan pemahaman masalah yang mendahului proses penyelesaian.

---

## 4. Arsitektur perjalanan belajar

### 4.1 Alur utama

```text
MULAI MATERI
  |
  v
TUJUAN BELAJAR + TANTANGAN PEMBUKA
  |
  v
TES DIAGNOSTIK PRASYARAT
  |
  +-------------------------------+
  |                               |
  v                               v
PRASYARAT SIAP               ADA PRASYARAT BELUM SIAP
  |                               |
  v                               v
VIDEO KONSEP INTI             PETA KESENJANGAN
  |                               |
  v                               v
PRAKTIK TERBIMBING            VIDEO MIKRO PRASYARAT
  |                               |
  |                               v
  |                           PRAKTIK PRASYARAT
  |                               |
  |                               v
  |                           TES ULANG
  |                               |
  +---------------<---------------+
  |
  v
PENGUASAAN OPERASI DASAR
  |
  v
TKA QUESTION DETECTIVE
  |
  v
INTEGRASI MODEL MASALAH + TIGA LANGKAH
  |
  v
LATIHAN MANDIRI DAN VARIASI
  |
  v
TRANSFER / MASTERY CHALLENGE
  |
  v
LAPORAN PENGUASAAN KE CADAS
```

### 4.2 Urutan pedagogis yang wajib

1. Diagnosis prasyarat dilakukan sebelum video inti.
2. Siswa yang siap boleh langsung ke video inti.
3. Siswa yang belum siap hanya menerima remediasi untuk kompetensi yang belum dikuasai.
4. Setelah retest lulus, siswa masuk ke pembelajaran inti pada titik yang sesuai; jangan mengulang bagian yang sudah terbukti dikuasai.
5. Siswa memahami konsep dan menguasai operasi dasar sebelum menghadapi soal cerita kompleks.
6. Pengenalan ringan terhadap “apa yang ditanyakan” boleh muncul pada contoh awal, tetapi latihan pemodelan TKA intensif dilakukan setelah fondasi operasi siap.
7. Siswa kemudian mempelajari TKA Question Detective secara eksplisit.
8. Setelah mampu membentuk model, siswa menggabungkannya dengan tiga langkah.
9. Mastery hanya ditetapkan melalui latihan mandiri dan soal transfer tanpa bantuan.

### 4.3 Status jalur siswa

- **NOT_DIAGNOSED:** belum menjalani diagnostik.
- **PREREQUISITE_SUPPORT:** mengikuti video dan latihan prasyarat.
- **READY_FOR_CORE:** seluruh prasyarat kritis lulus.
- **CORE_LEARNING:** mengikuti video konsep dan praktik inti.
- **BASIC_OPERATION_PRACTICE:** menguatkan prosedur operasi.
- **TKA_MODELLING_LEARNING:** belajar membaca dan memodelkan soal.
- **INTEGRATED_PRACTICE:** menggabungkan pemodelan dan tiga langkah.
- **INDEPENDENT_PRACTICE:** mengerjakan tanpa bantuan.
- **MASTERED:** memenuhi kriteria mastery yang telah ditetapkan.
- **REVIEW_REQUIRED:** perlu mengulang keterampilan spesifik berdasarkan pola kesalahan.

Status tidak boleh menjadi label kemampuan permanen atau label karakter siswa.

---

## 5. Diagnostik prasyarat dan remediasi adaptif

### 5.1 Prinsip diagnostik

Diagnostik harus menguji keterampilan yang benar-benar diperlukan untuk materi, bukan tes umum yang terlalu panjang. Setiap butir terhubung ke satu `skill_id` dan satu atau lebih `prerequisite_id`.

Hasil diagnostik disimpan per keterampilan. Skor total saja tidak cukup.

### 5.2 Diagnostik SD 1.5

| Prasyarat | Contoh diagnostik | Jawaban | Bukti yang dicari |
|---|---|---:|---|
| Makna pecahan | Berapa banyak unit 1/6 di dalam 5/6? | 5 | Memahami pembilang sebagai banyak unit |
| Pecahan senilai | Ubah 2/3 menjadi penyebut 12 | 8/12 | Mengalikan pembilang dan penyebut dengan faktor sama |
| KPK | KPK dari 4 dan 6 | 12 | Menemukan kelipatan persekutuan terkecil |
| Operasi dasar | 7 × 8 dan 56 ÷ 7 | 56 dan 8 | Kelancaran fakta dasar |
| Bentuk campuran (penguat) | Tulis 7/5 sebagai pecahan campuran | 1 2/5 | Menginterpretasikan hasil lebih dari satu |

Tambahkan item representasi visual untuk menunjukkan 3/5 pada pita yang dibagi lima bagian sama besar.

Aturan keputusan:

- **SIAP:** seluruh prasyarat wajib/master lulus.
- **HAMPIR SIAP:** satu prasyarat belum mantap; berikan micro-lesson terarah.
- **PERLU PEMATANGAN:** dua atau lebih prasyarat wajib belum dikuasai; berikan jalur remediasi per keterampilan.
- Prasyarat penguat tidak otomatis menjadi blocker untuk semua subtopik; keputusan harus mengikuti ketergantungan kompetensi.

Jangan menggunakan satu rata-rata untuk meluluskan siswa bila satu prasyarat kritis belum dikuasai.

### 5.3 Remediasi SD

| Pola kesalahan | Intervensi |
|---|---|
| Tidak memahami pembilang/penyebut | Pita pecahan, lipat kertas, arsir bagian sama besar |
| Pecahan senilai salah | Visual pita yang sama panjang dengan pembagian berbeda |
| KPK salah | Daftar kelipatan, tabel, dan latihan memilih kelipatan persekutuan |
| Fakta perkalian/pembagian lemah | Latihan singkat bertahap tanpa mengulang seluruh konsep pecahan |
| Pecahan campuran salah | Garis bilangan dan pengelompokan satu kesatuan utuh |

Setelah video remediasi, siswa harus melakukan praktik dan retest. Menonton video saja tidak mengubah status prasyarat menjadi lulus.

### 5.4 Diagnostik SMP

Diagnostik final wajib diturunkan dari materi Estimasi SMP yang telah dibaca. Kandidat prasyarat yang perlu diverifikasi terhadap materi final:

- Nilai tempat.
- Pembulatan bilangan cacah dan desimal.
- Operasi hitung yang diperlukan.
- Perbandingan besar-kecil dan kewajaran.
- Interpretasi konteks beserta satuan.

Jangan menambahkan topik interval atau batas bawah/atas sebagai prasyarat wajib sebelum cakupan resmi dan materi final mengonfirmasinya.

---

## 6. Video mikro sebagai tutor, bukan tontonan pasif

### 6.1 Standar video

- Video inti: target sekitar 2–4 menit per konsep/metode.
- Video prasyarat: target sekitar 1–2 menit per keterampilan.
- Durasi merupakan target desain, bukan batas mutlak.
- Satu video menjawab satu tujuan belajar yang jelas.
- Setiap penjelasan singkat segera diikuti aktivitas.
- Video harus mempunyai caption/subtitle dan transkrip.
- Kontrol pause, replay, kecepatan, dan navigasi harus jelas.
- Tidak ada auto-play beruntun yang membuat siswa pasif.
- Video tidak menjadi satu-satunya sumber instruksi; teks ringkas dan visual tetap tersedia.

### 6.2 Pola video inti

1. **Hook/masalah:** tunjukkan pertanyaan yang akan dijawab.
2. **Konsep:** jelaskan alasan matematis menggunakan visual.
3. **Langkah 1 — Siapkan:** tampilkan keputusan awal dan jeda untuk respons siswa.
4. **Langkah 2 — Kerjakan:** tampilkan proses hitung dan jeda untuk mencoba.
5. **Langkah 3 — Selesaikan:** sederhanakan, tafsirkan, beri satuan, dan periksa.
6. **Transfer prompt:** berikan satu pertanyaan baru singkat.

### 6.3 Contoh storyboard SD: penjumlahan 1/2 + 1/3

| Adegan | Durasi target | Visual/narasi | Interaksi |
|---|---:|---|---|
| Masalah | 0:00–0:25 | Dua pita 1/2 dan 1/3; ukuran unit berbeda | Prediksi apakah pembilang bisa langsung dijumlah |
| Konsep | 0:25–0:50 | Pita dibagi menjadi unit yang sama | Pilih alasan penyebut perlu disamakan |
| Siapkan | 0:50–1:20 | KPK 2 dan 3 = 6; 1/2 menjadi 3/6 dan 1/3 menjadi 2/6 | Isi dua pecahan senilai |
| Kerjakan | 1:20–1:55 | 3/6 + 2/6 = 5/6 | Selesaikan soal analog |
| Selesaikan | 1:55–2:25 | Cek kewajaran dan bentuk akhir | Pilih pemeriksaan yang tepat |
| Transfer | 2:25–2:45 | Angka baru | Jawab tanpa petunjuk |

### 6.4 Video remediasi SD: pecahan senilai

- Menunjukkan dua pita dengan panjang keseluruhan sama.
- Memperlihatkan 1/2, 2/4, dan 3/6 memiliki nilai sama.
- Menjelaskan pembilang dan penyebut dikalikan faktor yang sama.
- Menghentikan video untuk siswa mengisi bagian kosong.
- Menampilkan feedback sesuai kesalahan.
- Mengakhiri dengan retest pendek.

### 6.5 Video SMP

Storyboard final dibuat setelah audit materi Estimasi SMP. Pola umumnya:

- Menentukan tujuan estimasi.
- Memilih pembulatan/angka kompatibel sesuai tujuan.
- Menghitung perkiraan.
- Menafsirkan apakah hasil cukup untuk menjawab pertanyaan.
- Memisahkan estimasi dari nilai eksak.
- Memeriksa kewajaran.

Jangan menyatakan bahwa pembulatan tertentu merupakan batas atas atau bawah tanpa membuktikan arah pembulatan dan sifat operasi yang digunakan.

---

## 7. TKA Question Detective: membaca dan memodelkan soal

### 7.1 Tujuan

Membentuk kebiasaan berpikir sebelum menghitung. Siswa belajar membaca soal secara teliti dan menyusun model matematika yang tepat.

### 7.2 Lima keterampilan

1. **FIND THE QUESTION — DITANYAKAN**
   - Apa yang diminta?
   - Besaran apa yang harus ditemukan?
   - Apakah yang diminta nilai akhir, selisih, jumlah bagian, atau keputusan?

2. **FIND THE DATA — DIKETAHUI**
   - Informasi apa yang tersedia?
   - Apa nilai, satuan, kondisi, dan relasi yang dinyatakan?

3. **SELECT RELEVANT DATA — DATA RELEVAN**
   - Data mana yang diperlukan?
   - Apakah ada informasi yang tidak relevan?
   - Apakah informasi cukup untuk menjawab?

4. **FIND THE RELATIONSHIP — HUBUNGAN**
   - Apa yang berubah?
   - Apakah ada bagian yang diambil, ditambahkan, dibagi sama, dibandingkan, atau dikelompokkan?
   - Bagaimana urutan peristiwanya?

5. **BUILD THE MODEL — MODEL/OPERASI**
   - Tulis ekspresi, diagram, tabel, atau representasi matematika.
   - Pilih operasi dan urutan yang sesuai.
   - Sebelum menghitung, pastikan model menjawab pertanyaan.

### 7.3 Latihan khusus tanpa menghitung

Sebelum siswa diminta menyelesaikan soal, berikan soal cerita yang hanya meminta:

- Apa yang ditanyakan?
- Apa yang diketahui?
- Data mana yang relevan?
- Hubungan apa yang terjadi?
- Ekspresi/operasi apa yang akan digunakan?

Contoh:

> Sebuah tali panjangnya 5/6 meter dipotong menjadi 3 bagian sama panjang. Berapa panjang tiap bagian?

Model yang diharapkan:

`(5/6) ÷ 3`

Pada tahap ini siswa belum perlu menghitung 5/18. Tujuan latihan adalah menguji pemodelan masalah.

### 7.4 Latihan mendeteksi informasi tidak relevan

Sediakan cerita dengan satu informasi tambahan yang tidak diperlukan. Siswa harus menjelaskan mengapa informasi itu tidak diperlukan. Jangan membuat informasi pengalih yang membingungkan atau tidak wajar.

### 7.5 Latihan membongkar kesalahan

Tampilkan solusi keliru, misalnya:

`1/2 + 1/3 = 2/5`

Siswa diminta:

- Menunjukkan letak kesalahan.
- Menjelaskan mengapa cara itu salah.
- Memperbaiki model/perhitungan.
- Menulis jawaban benar.

### 7.6 Larangan metode kata kunci

Jangan membuat aturan seperti:
- “tersisa” selalu berarti pengurangan;
- “masing-masing” selalu berarti pembagian;
- “lebih banyak” selalu berarti penjumlahan.

Kata dapat menjadi petunjuk bahasa, tetapi operasi ditentukan oleh hubungan matematis dan apa yang ditanyakan.

---

## 8. Integrasi Three-Step Solutive Learning

### 8.1 Urutan lengkap

`DITANYAKAN → DIKETAHUI → DATA RELEVAN → HUBUNGAN/MODEL → SIAPKAN → KERJAKAN → SELESAIKAN → FINAL ANSWER`

### 8.2 Makna tiga langkah

**LANGKAH 1 — SIAPKAN**

- Pastikan model masalah benar.
- Pilih operasi dan urutannya.
- Samakan unit pecahan jika diperlukan.
- Tentukan representasi yang membantu.
- Tulis rencana singkat.

**LANGKAH 2 — KERJAKAN**

- Jalankan operasi sesuai model.
- Tulis perhitungan antara.
- Perhatikan urutan operasi.
- Jangan menghilangkan satuan ketika relevan.
- Periksa tanda, nilai, dan ketelitian.

**LANGKAH 3 — SELESAIKAN**

- Sederhanakan atau ubah bentuk hasil bila diperlukan.
- Tafsirkan hasil dalam konteks.
- Periksa kewajaran/operasi balik.
- Jawab persis pertanyaan yang diminta.
- Sertakan satuan dan kalimat kesimpulan bila soal konteks.

### 8.3 Contoh integrasi SD — botol jus

Soal:

> Sebuah botol berisi 3/4 liter jus. Jus diminum sebanyak 1/8 liter, kemudian ditambahkan lagi 1/2 liter. Berapa liter jus di dalam botol sekarang?

**Pemahaman soal**

- DITANYAKAN: isi akhir botol.
- DIKETAHUI: awal 3/4 L; diminum 1/8 L; ditambah 1/2 L.
- DATA RELEVAN: ketiga nilai dan urutan peristiwa.
- HUBUNGAN/MODEL: 3/4 − 1/8 + 1/2.

**Tiga langkah**

1. Siapkan: KPK(4,8,2)=8; 3/4=6/8; 1/2=4/8.
2. Kerjakan: 6/8 − 1/8 + 4/8 = 9/8.
3. Selesaikan: 9/8 L = 1 1/8 L; cek dengan operasi balik dan kewajaran.

**Final answer:** 1 1/8 liter.

### 8.4 Short essay terstruktur

Setiap latihan utama menyediakan kolom:

- DITANYAKAN.
- DIKETAHUI.
- DATA RELEVAN.
- MODEL/OPERASI.
- LANGKAH 1 — SIAPKAN.
- LANGKAH 2 — KERJAKAN.
- LANGKAH 3 — SELESAIKAN.
- FINAL ANSWER.
- OPSIONAL: alasan atau pemeriksaan.

Short essay adalah format latihan untuk membuat proses berpikir terlihat. Untuk simulasi bentuk TKA, bank soal juga dapat menyediakan PG, PGK, atau format lain yang telah dipetakan ke kerangka resmi. Jangan menyebut short essay sebagai format resmi TKA jika sumber resmi tidak menyatakannya.

---

## 9. Desain latihan, bank soal, dan variasi adaptif

### 9.1 Tingkatan latihan

| Level | Nama | Bentuk | Bantuan |
|---|---|---|---|
| 1 | Guided Recall | Mirip contoh video | Video/petunjuk tersedia |
| 2 | Guided Application | Angka/konteks berubah | Petunjuk bertahap |
| 3 | Model Before Calculate | Soal cerita tanpa menghitung dahulu | Bantuan terbatas |
| 4 | Independent Application | Soal cerita dan operasi mandiri | Tanpa petunjuk |
| 5 | Error Detective | Menilai dan memperbaiki solusi | Tanpa petunjuk |
| 6 | Transfer Challenge | Konteks/struktur baru | Tanpa video dan hint |

### 9.2 Pemanfaatan latihan SD yang sudah tersedia

Materi SD 1.5 memiliki 23 latihan bertingkat:

- Latihan 1–6: fondasi.
- Latihan 7–18: aplikasi.
- Latihan 19–23: penalaran dan transfer.

Pemetaan awal ke HTML:

| Kelompok | Penggunaan digital |
|---|---|
| Fondasi | Penguasaan operasi dasar dan feedback prosedural |
| Aplikasi simbolik | Kelancaran dan variasi prosedur |
| Aplikasi cerita | Question Detective dan model matematika |
| Penalaran | Analisis kesalahan, alasan, dan perbandingan metode |
| Transfer | Soal baru yang tidak sama dengan video/contoh |

Materi yang sudah ada dipertahankan sebagai sumber. Variasi baru harus menambah konteks atau struktur tanpa keluar dari batas kompetensi.

### 9.3 Aturan variasi soal

Setiap soal harus mempunyai:

- ID unik.
- Skill ID.
- Prerequisite ID (jika berlaku).
- Tingkat kesulitan.
- Jenis stimulus.
- Format respons.
- Kunci jawaban.
- Bentuk jawaban ekuivalen yang diterima.
- Rubrik proses.
- Miskonsepsi yang ditargetkan.
- Feedback untuk jawaban salah.
- Aturan satuan/toleransi jika relevan.
- Provenance: materi/blueprint/sumber yang menjadi dasar.

Randomisasi hanya boleh mengubah parameter yang sudah divalidasi. Jangan menghasilkan angka, satuan, atau konteks yang membuat soal ambigu atau di luar cakupan.

### 9.4 Short essay dan final answer

Pemeriksaan harus memisahkan:

1. Pemahaman pertanyaan.
2. Pemilihan data.
3. Model/operasi.
4. Ketepatan langkah perhitungan.
5. Interpretasi dan final answer.

Jawaban akhir benar tidak otomatis membuat seluruh proses PASS. Jawaban antara yang benar juga tidak cukup bila kesimpulan tidak menjawab pertanyaan.

### 9.5 Variasi H5P

H5P dapat dipakai untuk aktivitas yang cocok, misalnya:

- Interactive Video.
- Fill in the Blanks.
- Drag and Drop.
- Single Choice/Multiple Choice.
- Question Set.
- Summary atau aktivitas penguatan lain yang tersedia pada runtime terpasang.

Pilih content type berdasarkan tujuan pedagogis, bukan karena banyaknya jenis aktivitas. Tidak semua tipe H5P memberikan data jawaban dan xAPI dengan bentuk yang sama; verifikasi tiap tipe yang digunakan.

---

## 10. Mastery, gerbang PASS, dan laporan penguasaan

### 10.1 Dua skor utama

Cadas harus menyimpan sekurang-kurangnya dua dimensi:

- **Mathematical Operation Mastery**
- **TKA Problem-Solving Mastery**

Status keseluruhan tidak boleh menutupi kelemahan salah satu dimensi.

### 10.2 Gerbang mastery awal

Ambang berikut merupakan rancangan operasional pilot, bukan standar resmi TKA atau bukti empiris efektivitas.

**A. Prasyarat**
- Seluruh prasyarat kritis lulus.
- Jika ada yang gagal, remediasi dan retest harus tuntas.

**B. Operasi dasar**
- Target awal minimal 80% pada latihan mandiri.
- Keterampilan kritis wajib benar; skor agregat tidak dapat menutupi miskonsepsi inti.
- Siswa dapat menjelaskan alasan prosedur pada contoh terpilih.

**C. TKA Question Detective**
- Dapat mengidentifikasi pertanyaan.
- Dapat memilih data relevan.
- Dapat membangun model/operasi yang tepat.
- Dapat menjelaskan alasan pemilihan operasi pada soal terpilih.

**D. Integrasi**
- Dapat mengerjakan soal cerita menggunakan tiga langkah.
- Langkah kritis dan final answer harus benar.
- Tidak bergantung pada video atau hint.

**E. Transfer**
- Minimal dua soal baru tanpa bantuan sebagai rancangan awal.
- Soal berbeda konteks atau susunan informasi dari contoh.
- Jawaban dan proses memenuhi rubrik.
- Jumlah/jenis butir akhir ditetapkan setelah pilot dan analisis kualitas soal.

### 10.3 Penanganan hasil yang campuran

| Hasil | Keputusan |
|---|---|
| Operasi dasar lulus, modelling gagal | Tetap berlatih Question Detective; jangan mengulang semua operasi |
| Modelling lulus, operasi gagal | Remediasi operasi spesifik |
| Model benar, hitungan salah | Feedback prosedural dan latihan hitung |
| Final answer benar, proses salah | Belum mastery; minta pembuktian proses |
| Semua latihan terbimbing lulus, transfer gagal | Belum mastery; tambah variasi konteks dan kurangi bantuan bertahap |
| Semua kriteria terpenuhi | Mastered |

### 10.4 Laporan siswa

Laporan harus menampilkan:

- Prasyarat yang sudah dikuasai.
- Prasyarat yang sempat diremediasi.
- Progres video dan aktivitas.
- Penguasaan operasi.
- Penguasaan membaca/memodelkan soal.
- Kualitas tiga langkah.
- Kesalahan yang berhasil diperbaiki.
- Hasil latihan mandiri.
- Hasil transfer.
- Status akhir dan rekomendasi latihan berikutnya.

Hindari peringkat atau label yang mempermalukan. Laporan harus membantu siswa memahami langkah belajar berikutnya.

---

## 11. Rencana visual dan produksi aset

### 11.1 Prinsip produksi

Bagi visual menjadi tiga kelas:

1. **Visual matematis presisi:** SVG/HTML/CSS yang dibangun secara deterministik.
2. **Visual konteks/cerita:** ImageGen atau Canva untuk ilustrasi suasana, karakter, benda, dan latar.
3. **Animasi proses:** SVG/HTML/CSS agar angka, segmen, dan relasi berubah dengan akurat serta dapat dikendalikan siswa.

AI generatif tidak boleh menjadi sumber akhir untuk angka, pecahan, label, skala, garis bilangan, tabel, persamaan, atau diagram kuantitatif. Semua elemen tersebut ditambahkan melalui kode/vektor yang dapat diuji.

### 11.2 Paket visual SD 1.5

| ID aset | Nama | Spesifikasi wajib | Metode |
|---|---|---|---|
| SD-FR-V01 | Pita unit pecahan | Panjang total sama; segmen sama besar; arsir dan label 1/2, 1/3, 1/6 | SVG |
| SD-FR-V02 | Pecahan senilai | 1/2, 2/4, 3/6 memiliki panjang/luas arsiran setara | SVG |
| SD-FR-V03 | Mesin penyama penyebut | Animasi 1/2→3/6 dan 1/3→2/6; label KPK 6 | SVG/HTML |
| SD-FR-V04 | Kelompok berulang | Tiga kelompok 2/5 menjadi 6/5; lima unit per satu kesatuan | SVG |
| SD-FR-V05 | Pembagian sama besar | 3/4 dibagi 3 menjadi tiga bagian 1/4; keseluruhan 1 ditandai | SVG |
| SD-FR-V06 | Garis bilangan 0–2 | Skala perlima konsisten; 6/5 dan 1 1/5 berimpit | SVG |
| SD-FR-V07 | Cerita botol jus | Botol, gelas ukur, dan perubahan isi; angka/label ditambahkan di HTML | ImageGen/Canva + SVG |
| SD-FR-V08 | Detektif soal | Penanda DITANYAKAN, DIKETAHUI, DATA RELEVAN, MODEL | HTML/SVG |

Anti-ambigu:
- Keseluruhan harus diberi label.
- Bagian harus sama besar.
- Warna tidak menjadi satu-satunya pembeda; gunakan arsir, garis, label, atau pola.
- Garis bilangan harus memakai skala yang konsisten.
- Ilustrasi botol tidak boleh digunakan sebagai bukti kuantitatif kecuali skala dan levelnya dirancang presisi.

### 11.3 Paket visual SMP Estimasi

Paket final ditetapkan setelah materi SMP diaudit. Kandidat awal:

| ID aset | Nama | Spesifikasi |
|---|---|---|
| SMP-ES-V01 | Garis bilangan pembulatan | Posisi angka, titik acuan, dan jarak skala akurat |
| SMP-ES-V02 | Mesin pembulatan | Menunjukkan nilai awal, ketelitian pembulatan, dan hasil |
| SMP-ES-V03 | Simulasi konteks | Belanja/anggaran dengan label harga ditambahkan secara presisi melalui HTML |
| SMP-ES-V04 | Estimasi vs eksak | Dua hasil berdampingan dan selisih yang dihitung |
| SMP-ES-V05 | Pemeriksa kewajaran | Siswa memilih apakah perkiraan cukup untuk tujuan soal |

Jangan memproduksi diagram batas bawah/atas atau interval sebagai materi inti sebelum diverifikasi pada materi final dan acuan resmi.

### 11.4 Alur produksi visual

1. Buat spesifikasi setiap aset: tujuan pedagogis, dimensi, label, relasi, interaksi, dan anti-ambigu.
2. Buat ilustrasi konteks melalui ImageGen/Canva bila diperlukan.
3. Buat diagram matematis presisi dengan SVG/HTML.
4. Review matematis oleh pemeriksa yang tidak hanya melihat estetika.
5. Uji responsif pada layar ponsel.
6. Catat nama aset, versi, checksum, sumber, dan materi yang memakai aset.

### 11.5 Standar tampilan

- Mobile-first.
- Satu fokus visual utama per layar.
- Teks singkat, bahasa Indonesia sederhana, istilah matematika konsisten.
- Kontras memadai dan label tidak bergantung pada warna.
- Animasi dapat dihentikan, diulang, atau dilewati setelah pemahaman diperiksa.
- Hindari dekorasi yang tidak membantu konsep.
- Diagram dan teks harus saling berdekatan.
- Sediakan mode reduced motion bila memungkinkan.

---

## 12. Arsitektur HTML, H5P, dan Cadas

### 12.1 Pembagian tanggung jawab

| Komponen | Tanggung jawab |
|---|---|
| HTML Learning Package | Antarmuka, jalur belajar, video, visual, short essay, feedback, navigasi |
| H5P Runtime | Aktivitas interaktif yang sesuai, kuis, interactive video, dan event/hasil yang didukung |
| Cadas Learning Engine | Identitas siswa, aturan jalur, mastery, pemetaan skill, rekomendasi latihan |
| Cadas Learning Record | Penyimpanan percobaan, jawaban, skor, status, progres, dan audit |
| Content Package | Manifest, konten, media, bank soal, rubrik, konfigurasi, versi |

### 12.2 HTML tidak menjadi sumber kebenaran mastery

HTML boleh menampilkan feedback dan mengatur interaksi lokal, tetapi status resmi mastery harus diputuskan Cadas berdasarkan data tervalidasi dan aturan versi yang diketahui server.

### 12.3 H5P dan xAPI

- H5P dapat mengirim pernyataan xAPI untuk aktivitas yang mendukungnya.
- xAPI statement bukan jaminan bahwa semua detail jawaban atau semua event tersedia untuk setiap content type.
- Cadas harus memvalidasi statement dan memetakan hasil ke skill/activity ID.
- H5P bukan LRS yang otomatis menyimpan seluruh rekam belajar aplikasi.
- Uji event, skor, respons, completion, dan retry pada setiap content type yang dipakai.
- Jangan mengasumsikan semua content type mengeluarkan struktur xAPI yang sama.

### 12.4 Batas lintas domain

Dokumentasi H5P menyatakan bahwa JavaScript pada halaman luar tidak dapat begitu saja mengamati interaksi H5P yang di-embed dari domain eksternal. Akses ke dispatcher/event internal memerlukan pola hosting dan komunikasi yang sesuai; jangan mengandalkan `H5P.externalDispatcher` lintas origin tanpa bukti teknis.

Sebelum implementasi, audit arsitektur H5P Cadas dan tentukan salah satu pola yang benar-benar didukung:

- H5P dan kode pemantau berada pada origin yang sama; atau
- integrasi memakai mekanisme komunikasi resmi/teruji yang tersedia; atau
- hasil dikirim melalui endpoint/server-side flow yang aman dan didukung.

Jangan menurunkan keamanan browser atau membuka akses lintas origin secara longgar hanya untuk menangkap event.

### 12.5 Kontrak data konseptual

Setiap aktivitas perlu memiliki sekurang-kurangnya:

- `package_id`
- `package_version`
- `material_id`
- `student_id` (dikelola Cadas, bukan dipercaya dari input klien)
- `skill_id`
- `prerequisite_id` bila relevan
- `activity_id`
- `activity_type`
- `attempt_id`
- `attempt_number`
- `started_at` / `completed_at`
- `response` atau referensi respons
- `score` dan `max_score` bila tersedia
- `correctness` bila dapat ditentukan
- `hint_used`
- `video_progress` bila tersedia
- `step_1_status`, `step_2_status`, `step_3_status` untuk aktivitas yang menilainya
- `final_answer_status`
- `feedback_code`
- `source_engine` (HTML/H5P/Cadas)
- `validation_status`

Contoh catatan:

| Field | Contoh |
|---|---|
| material_id | SD-1.5 |
| skill_id | FRACTION_EQUIVALENCE |
| activity_id | SD15-PRE-02 |
| activity_type | prerequisite_quiz |
| attempt_number | 2 |
| score | 4/5 |
| hint_used | true |
| mastery_status | in_progress |

Ini adalah kontrak konseptual, bukan skema database final. Skema harus disesuaikan dengan arsitektur Cadas yang telah diaudit.

### 12.6 Validasi dan keamanan

- Identitas siswa diambil dari sesi Cadas yang tervalidasi.
- Klien tidak boleh mengirim status mastery final yang langsung dipercaya server.
- Validasi nilai, ID aktivitas, versi paket, dan format jawaban.
- Cegah duplikasi event dengan event/attempt ID yang stabil.
- Simpan versi kunci/rubrik yang digunakan saat penilaian.
- Catat percobaan ulang tanpa menimpa riwayat sebelumnya.
- Batasi data pribadi yang dikirim ke H5P atau pihak media.
- Media harus memiliki akses dan kontrol yang sesuai.
- Jangan mengirim jawaban lengkap/kunci ke klien sebelum diperlukan bila hal itu merusak asesmen.

---

## 13. Format Learning Package

Setiap materi dibungkus sebagai paket berversi agar Cadas dapat meng-attach materi tanpa menulis ulang mesin pembelajaran.

Struktur konseptual:

```text
SD-1.5-operasi-pecahan/
├── manifest.json
├── learning-flow.json
├── skill-map.json
├── prerequisite-map.json
├── mastery-rules.json
├── question-bank.json
├── answer-rubrics.json
├── index.html
├── videos/
│   ├── core/
│   └── prerequisite/
├── visuals/
│   ├── svg/
│   └── illustrations/
├── h5p/
│   └── activities/
├── captions/
├── transcripts/
└── qa/
    ├── content-validation.json
    └── asset-validation.json
```

### 13.1 Manifest minimal

Manifest harus menjelaskan:

- Package ID dan versi.
- Judul dan jenjang.
- Material ID dan versi sumber.
- Bahasa.
- Daftar skill.
- Daftar prerequisite.
- Daftar aktivitas.
- Daftar aset/video.
- Versi runtime/ketergantungan H5P yang dibutuhkan.
- Aturan mastery yang berlaku.
- Status validasi dan tanggal audit.

### 13.2 Versi dan provenance

- Perubahan materi sumber harus dicatat.
- Paket menyimpan versi materi yang menjadi dasar.
- Soal, rubrik, video, dan aset memiliki versi.
- Perubahan kunci jawaban harus memicu review dampak terhadap hasil lama.
- Jangan mengganti paket aktif secara diam-diam ketika siswa sedang mengerjakan percobaan.

---

## 14. Pengalaman antarmuka siswa

### 14.1 Struktur layar

1. **Welcome:** tujuan, misi, dan tantangan pembuka.
2. **Quick Diagnose:** diagnostik prasyarat.
3. **Learning Path:** hasil dan jalur yang direkomendasikan.
4. **Prerequisite Studio:** video mikro dan latihan remediasi.
5. **Concept Studio:** video inti dan visual konsep.
6. **Guided Practice:** video berhenti pada checkpoint, siswa menjawab.
7. **Basic Operation Lab:** latihan operasi.
8. **TKA Question Detective:** membaca, memilih data, dan memodelkan.
9. **Three-Step Workshop:** latihan Siapkan/Kerjakan/Selesaikan.
10. **Independent Practice:** short essay dan variasi.
11. **Mastery Challenge:** soal transfer tanpa bantuan.
12. **Learning Report:** hasil dan langkah berikutnya.

### 14.2 Prinsip gamifikasi

- Misi dan cerita dipakai untuk memberi konteks, bukan dekorasi semata.
- Reward diberikan untuk strategi benar, perbaikan kesalahan, dan konsistensi proses.
- Jangan memberi reward hanya karena cepat.
- Hindari leaderboard publik untuk kemampuan yang sedang berkembang.
- Berikan feedback yang spesifik dan tidak mempermalukan.
- Siswa dapat mengulang latihan tanpa kehilangan progres yang sudah tercatat.

### 14.3 Tutor feedback

Tutor tidak perlu menggunakan AI percakapan pada pilot. Mulai dengan feedback berbasis aturan yang deterministik:

- Jika penyebut dijumlah, tampilkan visual unit pecahan.
- Jika KPK salah, tampilkan kelipatan.
- Jika model operasi salah, kembali ke hubungan cerita.
- Jika perhitungan salah tetapi model benar, berikan latihan prosedur.
- Jika final answer tanpa satuan, minta interpretasi.
- Jika estimasi dianggap nilai eksak, tampilkan perbedaan perkiraan dan hasil eksak.

AI dapat dipertimbangkan kemudian untuk bantuan bahasa, tetapi tidak menjadi sumber kunci matematika atau keputusan mastery tanpa verifikasi.

---

## 15. Spesifikasi latihan TKA dan validasi soal

### 15.1 Setiap soal harus punya blueprint

- Kompetensi/indikator.
- Skill yang diukur.
- Level proses kognitif.
- Prasyarat.
- Stimulus dan data.
- Pertanyaan eksplisit.
- Model yang diharapkan.
- Operasi.
- Kunci final.
- Rubrik proses.
- Miskonsepsi.
- Format respons.
- Variasi yang diperbolehkan.
- Sumber/basis konten.

### 15.2 Pemeriksaan soal

Sebelum masuk paket:

1. Periksa apakah pertanyaan jelas.
2. Periksa apakah data cukup dan tidak ambigu.
3. Periksa apakah data pengalih benar-benar tidak relevan bila digunakan.
4. Hitung jawaban secara independen.
5. Verifikasi semua satuan.
6. Pastikan model yang diharapkan sahih.
7. Pastikan semua bentuk jawaban ekuivalen yang diterima benar.
8. Pastikan rubrik tidak memberi PASS pada proses yang salah.
9. Pastikan variasi tidak mengubah kompetensi atau kesulitan secara tidak sengaja.
10. Tandai apakah soal merupakan simulasi Les Cadas atau soal resmi yang sumbernya dapat diverifikasi.

### 15.3 Pemetaan format

Short essay adalah format pedagogis untuk membuat langkah dan alasan siswa terlihat. Untuk persiapan TKA, latihan dapat pula disajikan dalam bentuk PG/PGK sesuai bentuk yang didukung sumber resmi. Satu kompetensi dapat dilatih dengan beberapa format, tetapi format tidak boleh mengubah konstruk kemampuan yang diukur.

---

## 16. Acceptance criteria pilot

### 16.1 Acceptance konten

- Seluruh isi sesuai materi final dan batas TKA/CP yang telah diverifikasi.
- Tidak ada rumus/operasi di luar cakupan inti yang tampil sebagai kompetensi wajib.
- Semua contoh, soal, kunci, dan feedback diverifikasi.
- Semua soal memiliki skill ID, kunci, dan rubrik.
- Bahasa konsisten menggunakan istilah “murid”.
- Tidak ada klaim bahwa soal simulasi adalah soal resmi TKA.

### 16.2 Acceptance pedagogis

- Diagnostik menguji prasyarat yang relevan.
- Jalur SIAP dan BELUM SIAP bekerja sesuai hasil per skill.
- Remediasi spesifik dan diikuti retest.
- Video selalu terhubung ke checkpoint praktik.
- Operasi dasar diuji sebelum latihan cerita kompleks.
- TKA Question Detective melatih pertanyaan, data, relevansi, hubungan, dan model.
- Tiga langkah diajarkan setelah model masalah terbentuk.
- Latihan mandiri mengurangi/menghilangkan bantuan.
- Mastery memerlukan transfer tanpa bantuan.

### 16.3 Acceptance visual

- Semua diagram matematis presisi diuji terhadap nilai/relasi yang dimaksud.
- Panjang keseluruhan, pembagian, skala, dan label konsisten.
- Ilustrasi AI tidak memuat angka/rumus yang tidak diverifikasi.
- Teks tetap terbaca di layar ponsel.
- Kontras, subtitle, dan reduced motion diperhatikan.

### 16.4 Acceptance teknis

- Paket dapat dibuka pada perangkat dan browser yang ditetapkan.
- Responsif pada ponsel dan desktop.
- Video dan aset memiliki fallback yang layak.
- Progress tidak hilang ketika halaman dimuat ulang sesuai kontrak penyimpanan.
- Hasil H5P yang dibutuhkan benar-benar diterima dan dipetakan.
- Tidak ada ketergantungan pada event lintas domain yang tidak didukung.
- Jawaban, percobaan, dan versi paket tercatat secara konsisten.
- Server memvalidasi hasil sebelum mengubah status mastery.
- Uji keamanan dan privasi selesai.

### 16.5 Acceptance pembelajaran empiris

Setelah acceptance desain dan teknis, lakukan uji coba terbatas bersama murid dengan persetujuan yang sesuai. Ukur:

- Apakah instruksi dipahami?
- Apakah video cukup singkat dan jelas?
- Apakah siswa dapat mengulang metode tanpa video?
- Apakah diagnosis memberi jalur yang tepat?
- Apakah kesalahan yang sama berkurang setelah remediasi?
- Apakah siswa dapat mentransfer metode ke soal baru?
- Apakah waktu dan beban kognitif wajar?

Hasil uji coba harus dilaporkan apa adanya. Jangan menyatakan metode efektif hanya berdasarkan kelulusan tes internal atau keberhasilan teknis HTML.

---

## 17. Tahapan implementasi

### Tahap 0 — Validasi blueprint dan sumber

- Review blueprint ini.
- Kunci materi SD 1.5 sebagai pilot SD.
- Baca dan audit materi final Estimasi SMP.
- Kunci cakupan, prasyarat, dan indikator SMP.
- Tetapkan ID kompetensi dan skema konten bersama.

**Output:** blueprint disetujui dan source map dua pilot.

### Tahap 1 — Instructional design

- Rancang diagnostik dan remediasi SD/SMP.
- Rancang storyboard video inti dan prasyarat.
- Rancang TKA Question Detective.
- Rancang latihan short essay, model, dan final answer.
- Tetapkan mastery rubric dan transfer challenge.

**Output:** dua instructional design packs.

### Tahap 2 — Visual production specification

- Finalisasi spesifikasi SVG.
- Buat storyboard ilustrasi.
- Buat prompt/brief ImageGen atau Canva.
- Tetapkan label, ukuran, proporsi, dan validasi.
- Buat asset manifest.

**Output:** visual production pack yang siap diproduksi.

### Tahap 3 — Shared learning engine

- Bangun alur diagnosis dan jalur.
- Bangun player video/checkpoint.
- Bangun short essay dan rubrik.
- Bangun feedback deterministik.
- Bangun mastery engine.
- Bangun Learning Package loader.

**Output:** mesin bersama untuk dua pilot.

### Tahap 4 — Integrasi H5P dan Cadas

- Verifikasi runtime dan content type.
- Uji xAPI/event dan hasil.
- Tetapkan mekanisme komunikasi yang aman.
- Implementasikan penyimpanan hasil.
- Uji versi paket, retry, dan deduplikasi.

**Output:** integrasi hasil aktivitas yang terverifikasi.

### Tahap 5 — Pilot acceptance

- Uji semua cabang diagnosis.
- Uji remediasi dan retest.
- Uji jawaban benar/salah dan ekuivalensi.
- Uji soal transfer.
- Uji mobile, aksesibilitas, dan performa.
- Lakukan uji coba murid terkontrol setelah persetujuan.

**Output:** laporan acceptance terpisah untuk SD dan SMP.

### Tahap 6 — Replikasi ke materi lain

Setelah pilot diterima, gunakan engine yang sama untuk materi lain. Setiap materi harus mempunyai peta prasyarat, skill, storyboard, visual, soal, rubrik, dan acceptance sendiri. Jangan sekadar menyalin template lalu mengganti judul.

---

## 18. Risiko utama dan mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Video terlalu panjang | Siswa pasif dan kehilangan fokus | Pecah menjadi video mikro dengan checkpoint |
| Diagnostik terlalu sulit/panjang | Salah mengarahkan siswa | Uji validitas butir dan batasi ke prasyarat relevan |
| Siswa lulus karena menebak | Status siap keliru | Gunakan beberapa bukti/variasi untuk skill kritis |
| Hanya mengukur final answer | Proses salah tidak terdeteksi | Rubrik langkah dan model |
| Menghafal kata kunci | Salah memilih operasi | Latihan hubungan cerita dan soal dengan informasi pengalih |
| Visual matematika salah | Miskonsepsi | SVG deterministik dan review matematika |
| H5P tidak mengirim data yang diperlukan | Cadas tidak dapat menilai | Uji tiap content type sebelum produksi |
| Komunikasi lintas domain gagal | Hasil tidak tercatat | Gunakan pola hosting/integrasi yang didukung |
| Variasi soal tidak setara | Skor tidak sebanding | Validasi parameter dan tingkat kesulitan |
| Terlalu cepat memberi mastery | Penguasaan semu | Transfer tanpa bantuan dan dua dimensi mastery |
| Klaim efektivitas berlebihan | Keputusan produk salah | Pisahkan acceptance desain, teknis, dan empiris |

---

## 19. Keputusan yang sudah ditetapkan dan hal yang masih terbuka

### Keputusan desain yang sudah ditetapkan dalam blueprint

- Dua lapisan utama: operasi matematika dasar dan pemahaman/pemodelan soal TKA.
- DITANYAKAN/DIKETAHUI/data relevan/model mendahului tiga langkah penyelesaian.
- Tes prasyarat dilakukan sebelum video inti.
- Siswa yang belum siap mendapat video prasyarat, praktik, dan retest.
- Video mikro diselingi checkpoint praktik.
- Operasi dasar dikuasai sebelum latihan cerita kompleks.
- TKA Question Detective diajarkan eksplisit.
- Short essay menampilkan proses dan final answer.
- H5P dipakai untuk aktivitas yang sesuai; Cadas menjadi sumber kebenaran mastery.
- Visual matematis presisi dibuat dengan SVG/HTML, bukan mengandalkan gambar AI.
- Pilot SD adalah materi 1.5 Operasi Bilangan Pecahan.
- Pilot SMP direncanakan pada Estimasi, dengan validasi materi final sebagai prasyarat produksi.

### Hal yang harus divalidasi sebelum coding

- Materi final SMP Estimasi dan batas kompetensinya.
- Bentuk diagnostik dan jumlah butir.
- Ambang mastery setelah uji coba.
- Content type H5P yang akan dipakai.
- Jalur teknis komunikasi H5P–Cadas.
- Skema penyimpanan final.
- Format video, hosting, dan kontrol akses.
- Spesifikasi aksesibilitas dan perangkat target.
- Kesiapan naskah video, storyboard, dan seluruh aset visual.

---

## 20. Definisi keberhasilan produk

Pilot berhasil secara desain apabila siswa mendapat jalur yang sesuai dengan kebutuhan, memahami konsep, menguasai operasi, dapat membaca dan memodelkan soal, menerapkan tiga langkah, dan mendapat penilaian proses yang transparan.

Pilot berhasil secara teknis apabila paket dapat dijalankan, hasil aktivitas tercatat secara aman, dan Cadas dapat menentukan status belajar secara konsisten.

Pilot baru dapat dinyatakan berhasil secara pembelajaran setelah uji coba bersama murid memberikan bukti bahwa siswa benar-benar mampu menerapkan keterampilan pada soal baru. Ketiga jenis keberhasilan tersebut harus dilaporkan secara terpisah.

**Standar akhir Les Cadas:**

> Bukan sekadar siswa selesai menonton. Bukan sekadar siswa memperoleh skor. Siswa harus memahami pertanyaan, memilih data yang tepat, membangun model matematika, menyelesaikan dengan tiga langkah, dan membuktikan penguasaan pada masalah baru.

---

## Referensi dan dokumen sumber

### Dokumen internal

1. [Materi final SD 1.5 Operasi Bilangan Pecahan](materi%20matematika/sd/materi-final/05-operasi-bilangan-pecahan.md).
2. [Cross-audit SD](materi%20matematika/sd/cross-audit-sd.md).

### Acuan resmi dan pedagogi yang dicatat dalam materi final

1. Pusat Asesmen Pendidikan, Kerangka TKA Matematika SD/MI: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
2. Peraturan Kepala BSKAP Nomor 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. Keputusan Kepala BSKAP Nomor 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. IES/WWC, *Developing Effective Fractions Instruction for Kindergarten Through 8th Grade*: https://ies.ed.gov/ncee/WWC/PracticeGuide/15/Published
5. IES/WWC, *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades*: https://ies.ed.gov/ncee/wwc/PracticeGuide/26
6. Education Endowment Foundation, *Improving Mathematics in Key Stages 2 and 3*: https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/Maths-ks-2-3
7. H5P Documentation: https://h5p.org/documentation
8. xAPI Specification: https://github.com/adlnet/xAPI-Spec

---

## Riwayat revisi

- **1.0 — 31 Desember 2026:** blueprint induk pertama; menyatukan diagnosis prasyarat, video mikro, praktik terbimbing, penguasaan operasi, TKA Question Detective, Three-Step Solutive Learning, latihan short essay, mastery dua dimensi, visual presisi, H5P, integrasi Cadas, dan acceptance pilot.
