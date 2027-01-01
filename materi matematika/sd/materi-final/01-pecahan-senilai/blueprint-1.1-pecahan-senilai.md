# Blueprint Khusus — 1.1 Pecahan Senilai

- **Versi:** 0.9 — rekonstruksi kanonis pasca-audit.
- **Tanggal:** 1 Januari 2027.
- **Status desain:** RECONSTRUCTED — MENUNGGU AUDIT AI INDEPENDEN, REVIEW AHLI MATEMATIKA, DAN APPROVAL PEMILIK.
- **Status produksi:** TERKUNCI. Dokumen ini bukan izin membuat HTML, H5P, video, aset final, atau melakukan deployment.
- **Material ID:** SD-01.
- **Jenjang:** SD/MI; persiapan TKA Matematika. Target kelas spesifik masih menunggu konfirmasi pemilik.
- **Sumber materi:** materi matematika/sd/materi-final/01-pecahan-senilai.md.
- **Standar pengendali:** master-blueprint-mat.md, master-blueprint.md, ai-audit-reference-mat.md, dan ai-audit-reference.md.
- **Otoritas:** materi sumber dan kebenaran matematika mengatur isi; Master Blueprint Matematika mengatur desain pedagogis; LMS/Cadas menghitung status, mastery, assignment, dan routing. HTML bukan otoritas keputusan.
- **Dokumen kanonis tunggal:** seluruh spesifikasi aktif berada pada §§1–18. Tidak ada addendum atau bagian lama yang menjadi acuan paralel.

---

## 1. Tujuan, hasil belajar, dan batas cakupan

Bab ini mengajarkan bahwa pecahan berbeda bentuk dapat menyatakan nilai yang sama. Murid membangun pemahaman dari makna pecahan dan satu keseluruhan, kemudian representasi visual dan garis bilangan, prosedur membentuk pecahan senilai, penyederhanaan, justifikasi, dan penerapan konteks yang relevan.

Murid diharapkan mampu:
1. Mengidentifikasi satu keseluruhan, bagian sama besar, pembilang, dan penyebut.
2. Menjelaskan peran ukuran keseluruhan dalam perbandingan.
3. Mengenali pecahan senilai melalui gambar, garis bilangan, dan simbol.
4. Membentuk pecahan senilai dengan mengalikan pembilang dan penyebut dengan faktor bukan nol yang sama.
5. Menyederhanakan pecahan dengan membagi pembilang dan penyebut dengan faktor persekutuan yang sama.
6. Membedakan kesetaraan nilai pecahan dari kesamaan kuantitas absolut ketika ukuran keseluruhan berbeda.
7. Menentukan apakah dua pecahan senilai dan memberi alasan matematis.
8. Memilih strategi yang tepat pada representasi/konteks baru dalam batas materi.

Cakupan yang didukung materi sumber: makna pecahan dan bagian sama besar; pecahan senilai; contoh 1/2 = 2/4 = 4/8 dan 2/3 = 4/6; pembentukan pecahan senilai; penyederhanaan; gambar; garis bilangan; alasan pasangan senilai/tidak senilai. Tidak menambahkan operasi pecahan lain di luar bab.

**Batas konstruk whole — dua kasus yang tidak boleh dicampur:**
- Jika ukuran dua keseluruhan dinyatakan berbeda dan proporsi bagiannya sama, kuantitas absolut bagian tersebut pasti berbeda; keseluruhan yang lebih besar menghasilkan bagian absolut yang lebih besar.
- Jika ukuran dua keseluruhan tidak diketahui, kuantitas absolut tidak dapat ditentukan hanya dari informasi proporsi yang sama.

Keduanya wajib menjadi item yang berbeda. Jangan menggunakan kunci “tidak dapat ditentukan” ketika stimulus secara eksplisit menyatakan ukuran keseluruhan berbeda.

## 2. Standar pengajaran dan Three-Step

Urutan pembelajaran: pahami makna dan prasyarat → representasi → prosedur → latihan terbimbing → Gerbang PASS → Tiga Langkah Cepat → transfer.

Untuk soal konteks, sebelum Three-Step murid mengidentifikasi DITANYAKAN, DIKETAHUI, data relevan, dan hubungan/model. Jangan memaksakan format cerita pada soal simbolik langsung.

| Langkah | Tindakan murid | Prompt | Bukti |
|---|---|---|---|
| SIAPKAN | Pastikan satu keseluruhan, target, data, dan faktor/model yang diperlukan | “Apa yang dibandingkan? Apakah keseluruhannya diketahui? Faktor apa yang sama?” | Target, whole, model/faktor |
| KERJAKAN | Kalikan atau bagi pembilang dan penyebut dengan faktor sama; tunjukkan langkah | “Apa yang dilakukan pada pembilang? Apakah penyebut memakai faktor yang sama?” | Transformasi dan langkah hitung |
| SELESAIKAN | Tulis hasil, periksa kesetaraan, dan jelaskan makna hasil | “Bagaimana kamu tahu nilainya tetap sama? Apakah bentuknya sudah paling sederhana?” | Jawaban, pemeriksaan, alasan |

Satuan/konversi diberi N/A bila tidak relevan. Jangan memberi nilai penuh hanya karena jawaban akhir benar jika proses atau alasan memang merupakan konstruk item.

## 3. Kompetensi dan ID kanonis

| Skill ID | Definisi operasional | Bukti inti |
|---|---|---|
| SD01-FRAC-MEANING | Memahami whole, bagian sama besar, pembilang, penyebut | Identifikasi dan interpretasi |
| SD01-EQUAL-WHOLE | Memahami peran ukuran keseluruhan dalam perbandingan | Membedakan proporsi dan kuantitas absolut |
| SD01-EQUIV-VISUAL | Mengenali nilai sama melalui model visual | Model senilai dan alasan |
| SD01-EQUIV-NUMBERLINE | Mengenali pecahan senilai pada titik yang sama | Penempatan/interpretasi garis bilangan |
| SD01-EQUIV-RULE | Membentuk pecahan senilai dengan faktor sama | Prosedur dan alasan faktor |
| SD01-SIMPLIFY | Menyederhanakan pecahan hingga paling sederhana | Faktor persekutuan dan FPB hasil |
| SD01-EQUIV-JUSTIFY | Memberi alasan apakah dua pecahan senilai | Justifikasi representasi/prosedur |
| SD01-TKA-MODEL | Memodelkan konteks yang relevan | DITANYAKAN, DIKETAHUI, hubungan, data cukup/tidak |

### 3.1 Prerequisite ID — tabel otoritatif

| Prerequisite ID | Skill ID | Konstruk | Jenis | Dipakai untuk |
|---|---|---|---|---|
| SD01-PRE-MEANING | SD01-FRAC-MEANING | Whole, bagian sama besar, pembilang/penyebut | Kritis | S00 → SP1 |
| SD01-PRE-EQUAL-WHOLE | SD01-EQUAL-WHOLE | Whole yang dibandingkan dan peran ukurannya | Kritis | S00 → SP1 |
| SD01-PRE-MULT | SD01-EQUIV-RULE | Perkalian bilangan asli sederhana | Kritis untuk pembentukan pecahan | S00 → SP2 |
| SD01-PRE-DIV | SD01-SIMPLIFY | Pembagian bilangan asli sederhana | Kritis untuk penyederhanaan | S00 → SP2 |
| SD01-PRE-COMMON-FACTOR | SD01-SIMPLIFY | Faktor persekutuan sederhana | Penguat; bukan trigger SP2 sendiri | Dukungan terarah |

**Aturan ID:** satu item diagnostik memiliki tepat satu Prerequisite ID primer dan satu Skill ID primer. Jika item memberi bukti sekunder, catat sebagai secondary_skill tanpa mengubah primary mapping. Jangan menukar ID prerequisite dan skill. Prerequisite evidence S00 tidak dihitung sebagai core mastery.

## 4. Arsitektur sesi dan artefak

| Session ID | Fungsi | Artefak | Assignment |
|---|---|---|---|
| S00 | Pretest prasyarat saja | Tepat 1 HTML mandiri | Wajib semua murid |
| SP1 | Penguatan/konfirmasi makna dan whole | Tepat 1 HTML mandiri | Kondisional, hanya gap konsep terkonfirmasi |
| SP2 | Penguatan operasi perkalian/pembagian | Tepat 1 HTML mandiri | Kondisional, hanya gap operasi terkonfirmasi |
| S01 | Full HTML pembelajaran inti | Tepat 1 HTML utuh, sembilan segmen internal | Wajib semua murid |
| S02 | Latihan mandiri/penguatan | HTML/H5P sesuai assignment; tiap artefak punya kontrak sendiri | Kondisional sesuai LMS |
| S-FINAL | Asesmen akhir termasuk transfer | Sesi asesmen tersendiri; transfer menjadi segmen di dalamnya | Wajib |
| S-REMED | Dukungan terarah per skill/error | Artefak yang ditetapkan LMS dari assignment terversi | Kondisional |
| S-RETEST | Asesmen paralel setelah remediasi | Item baru/paralel | Kondisional |

S00, SP1, SP2, dan S01 tidak digabung. Welcome/orientasi adalah segmen internal S01, bukan file/session terpisah. SP1 dan SP2 adalah HTML terpisah. S01 memiliki sembilan segmen internal:
1. Orientasi dan tujuan.
2. Mengingat makna pecahan.
3. Nilai sama, bentuk berbeda.
4. Laboratorium pita/whole.
5. Membentuk pecahan senilai.
6. Garis bilangan.
7. Penyederhanaan.
8. Gerbang PASS.
9. Tiga Langkah Cepat dan pengantar transfer.

**Gerbang penting:** segmen 9 tidak boleh ditampilkan kepada murid yang belum lulus Gerbang PASS. Flowchart pada §7 adalah satu-satunya flowchart routing kanonis.

## 5. S00 — diagnostik prasyarat

### 5.1 Pairing diagnostik konseptual

| Item ID | Prerequisite ID | Skill ID | Prompt ringkas | Kunci |
|---|---|---|---|---|
| PRE-01A | SD01-PRE-MEANING | SD01-FRAC-MEANING | Pilih model 3/5 dari lima bagian sama besar; satu opsi memiliki partisi tidak sama | Tiga dari lima bagian sama besar pada satu whole |
| PRE-02A | SD01-PRE-MEANING | SD01-FRAC-MEANING | Pada representasi baru 4/7, identifikasi pembilang dan penyebut beserta maknanya | Pembilang 4 = bagian dipilih; penyebut 7 = seluruh bagian sama besar |
| PRE-01B | SD01-PRE-EQUAL-WHOLE | SD01-EQUAL-WHOLE | Dua gambar memiliki ukuran whole berbeda; jelaskan syarat membandingkan panjang arsiran | Harus mengetahui ukuran whole; proporsi saja tidak memberi panjang absolut |
| PRE-02B | SD01-PRE-EQUAL-WHOLE | SD01-EQUAL-WHOLE | Dua whole secara eksplisit berbeda ukuran; masing-masing 1/2 diarsir. Apakah panjang arsiran pasti sama? | Pasti berbeda; whole yang lebih besar memiliki setengah yang lebih panjang |
| PROBE-NUM-01A | SD01-PRE-MULT | SD01-EQUIV-RULE | Hitung 7 × 4 | 28 |
| PROBE-NUM-01B | SD01-PRE-MULT | SD01-EQUIV-RULE | Hitung 6 × 5 | 30 |
| PROBE-NUM-02A | SD01-PRE-DIV | SD01-SIMPLIFY | Hitung 42 ÷ 6 | 7 |
| PROBE-NUM-02B | SD01-PRE-DIV | SD01-SIMPLIFY | Hitung 56 ÷ 8 | 7 |

Untuk pasangan konseptual: 2/2 benar = STABLE; 0/2 = GAP_CONFIRMED; 1/2 = PROVISIONAL_GAP dan wajib probe konfirmasi baru sebelum pengajaran. BLANK/INVALID tidak dihitung sebagai salah konsep. Untuk pasangan operasi: 2/2 = STABLE; 0/2 = GAP_CONFIRMED; 1/2 = NEEDS_REVIEW/probe alternatif, bukan SP2 otomatis. BLANK/INVALID masuk pemulihan teknis atau NEEDS_REVIEW.

### 5.2 Aturan readiness

LMS menggunakan empat status dari Master Blueprint Matematika: SIAP, HAMPIR SIAP, PERLU PEMATANGAN, NEEDS_REVIEW. Status ringkasan tidak boleh menghapus bukti gap per prerequisite. Routing memakai gap terkonfirmasi per Prerequisite ID.

- PROVISIONAL_GAP pada konsep: SP1 hanya menampilkan satu probe konfirmasi baru sebelum pengajaran. Benar → STABLE dan keluar SP1; salah → GAP_CONFIRMED dan pengajaran dimulai.
- Gap operasi harus dikonfirmasi oleh pasangan probe; satu jawaban salah tidak cukup.
- Gap yang tidak jelas, konflik evidence, blank/invalid yang belum pulih, atau uraian yang menunggu scorer → NEEDS_REVIEW/PENDING_REVIEW sesuai jenisnya.
- HAMPIR SIAP tidak otomatis membuka SP; harus ada gap skill yang dapat diidentifikasi.
- Jika dua gap terkonfirmasi, SP dijalankan berurutan dan dievaluasi satu per satu. Gap kedua tetap wajib diselesaikan meski SP pertama gagal.

## 6. SP1 dan SP2 — kontrak pengajaran dan retest

### 6.1 SP1 — makna, notasi, whole

| Item ID | Fungsi/prompt | Kunci/evidence | Feedback |
|---|---|---|---|
| SP1-CF-MEAN-01 | Probe konfirmasi: identifikasi 5/8 pada model baru | Lima dari delapan bagian sama besar | Salah → gap makna terkonfirmasi; benar → keluar untuk skill ini |
| SP1-CF-WHOLE-01 | Probe konfirmasi: dua whole diketahui berbeda ukuran, masing-masing 1/3 diarsir; bandingkan panjang absolut | Pasti berbeda; whole lebih besar memiliki arsiran lebih panjang | Salah → gap whole terkonfirmasi |
| SP1-TEACH-MEAN-01 | Tandai whole dan identifikasi pembilang/penyebut pada model 6/11 | 6 dipilih, 11 bagian total sama besar | ERR-NOTATION: penyebut menghitung semua bagian sama besar; pembilang menghitung bagian dipilih |
| SP1-TEACH-WHOLE-01 | Bandingkan dua pita berbeda panjang, keduanya 1/2; pita 12 cm dan 20 cm | Bagian arsiran 6 cm dan 10 cm; pasti berbeda | ERR-WHOLE-MISMATCH: proporsi sama tidak berarti panjang absolut sama |
| SP1-RT-MEAN-01 | Representasikan 3/8 pada pita baru dan jelaskan | 3 dari 8 bagian sama besar | Lulus jika model dan penjelasan benar |
| SP1-RT-WHOLE-01 | Dua wadah berkapasitas 18 L dan 30 L masing-masing terisi 1/3; bandingkan isi | 6 L dan 10 L; pasti berbeda | Lulus jika membedakan proporsi dan jumlah absolut |

Feedback ladder SP1: (1) tandai satu whole; (2) hitung seluruh bagian sama besar; (3) identifikasi bagian dipilih; (4) untuk perbandingan absolut, cari ukuran whole. Siklus kedua harus memakai stimulus/angka berbeda. Maksimum dua siklus instruksional per skill; sesudahnya NEEDS_REVIEW, bukan retry identik.

### 6.2 SP2 — operasi dasar

| Item ID | Fungsi/prompt | Kunci/evidence | Feedback |
|---|---|---|---|
| SP2-TEACH-M01 | Hitung 9 × 4 melalui kelompok sama besar atau penjumlahan berulang | 36 | ERR-MULTIPLY: “Ada 9 kelompok, masing-masing berisi 4. Hitung seluruhnya: 4+4+4+4+4+4+4+4+4 = 36.” |
| SP2-TEACH-D01 | Hitung 36 ÷ 6 melalui kelompok sama banyak | 6 | ERR-DIVIDE: bentuk kelompok berisi 6; cek 6 × 6 = 36 |
| SP2-RT-M01 | Hitung 8 × 5 dengan representasi array | 40 | Lulus bila hasil dan jumlah kelompok tepat |
| SP2-RT-D01 | Hitung 48 ÷ 8 dan cek dengan perkalian | 6 | Lulus bila hasil dan cek balik tepat |

Feedback ladder SP2: identifikasi kelompok/total → representasi array atau lompatan bilangan → operasi invers untuk pemeriksaan. Siklus kedua wajib memakai angka dan representasi berbeda. Setiap skill punya dua set retest paralel (Cycle A dan Cycle B); hanya satu set dipakai per attempt. Setelah dua siklus tanpa evidence memadai → NEEDS_REVIEW.

## 7. Flowchart routing kanonis

~~~mermaid
flowchart TD
 A[S00 pretest] --> B{Semua prerequisite kritis STABLE?}
 B -- Ya --> C[S01 segmen 1-8]
 B -- Tidak --> D{Gap konsep terkonfirmasi?}
 D -- Ya --> E[SP1: probe konfirmasi bila provisional, lalu pengajaran]
 D -- Tidak --> F{Gap operasi terkonfirmasi?}
 F -- Ya --> G[SP2: pengajaran operasi]
 F -- Tidak --> H[NEEDS_REVIEW / probe alternatif]
 E --> I{Gap konsep selesai?}
 I -- Tidak --> J{Gap operasi terpisah masih terkonfirmasi dan SP2 belum dijalankan?}
 J -- Ya --> G
 J -- Tidak --> H
 I -- Ya --> K{Gap operasi masih terkonfirmasi?}
 K -- Ya --> G
 K -- Tidak --> C
 G --> L{Semua gap kritis yang terkonfirmasi sudah selesai?}
 L -- Ya --> C
 L -- Tidak --> H
 C --> M[Gerbang PASS]
 M -- PASS --> N[S01 segmen 9: Tiga Langkah Cepat]
 M -- Belum PASS --> O[Remediasi skill terkait]
 O --> P[Retest paralel]
 P -- PASS --> N
 P -- Belum / evidence tidak cukup --> H
 N --> Q[S-FINAL]
 Q --> R{Semua skill wajib lulus?}
 R -- Ya --> S[Chapter complete]
 R -- Tidak --> T[S-REMED lalu S-RETEST]
 T --> Q
~~~

**Invarian:**
1. Segmen Tiga Langkah Cepat hanya terbuka setelah PASS.
2. Kegagalan SP1 tidak menghapus gap operasi yang terpisah; jika gap operasi telah terkonfirmasi, SP2 tetap dijalankan.
3. Jika SP1 gagal sementara gap operasi terpisah telah terkonfirmasi dan SP2 belum dijalankan, jalankan SP2; setelah SP2, evaluasi ulang SEMUA gap. SP2 lulus tidak menghapus gap konsep yang masih terbuka.
4. Setelah semua SP relevan dijalankan, gap belum selesai → NEEDS_REVIEW; S01 tetap terkunci sampai keputusan terdokumentasi.
5. PENDING_REVIEW bukan PASS/FAIL. Sesi menunggu hasil review; murid tidak boleh terjebak tanpa status.
6. Override hanya oleh guru berwenang, server-side, dengan actor, reason, note, timestamp, prior_state, new_state, dan evidence_ref.

## 8. S01 — kontrak sembilan segmen

| Segmen | Isi | Evidence |
|---|---|---|
| 1 | Orientasi, tujuan, tantangan awal tanpa shortcut | started/completed |
| 2 | Makna pecahan, whole, pembilang/penyebut | checkpoint konsep |
| 3 | Nilai sama, bentuk berbeda; pita dengan whole sama | model dan alasan |
| 4 | Laboratorium pita: senilai/tidak senilai | visual state dan penjelasan |
| 5 | Membentuk pecahan senilai dengan faktor sama | prosedur dan faktor |
| 6 | Garis bilangan: nilai pecahan pada titik sama | koordinat/posisi dan alasan |
| 7 | Penyederhanaan; kesetaraan vs bentuk paling sederhana | faktor persekutuan, FPB |
| 8 | Gerbang PASS | status per skill |
| 9 | Tiga Langkah Cepat; hanya jika PASS | pemilihan strategi dan transfer |

### 8.1 Worked examples

| ID | Prompt dan jawaban benar | Respons salah yang diprediksi | Feedback/hint |
|---|---|---|---|
| EX-W01 | Bandingkan 2/6 dan 1/3 pada pita whole sama; arsiran sama panjang, jadi senilai | Menganggap jumlah partisi berbeda berarti nilai berbeda | Overlay pita; tunjukkan pembagian ulang whole yang sama |
| EX-W02 | Buat pecahan senilai dengan 2/5 memakai faktor 4: 2×4=8 dan 5×4=20; hasil 8/20 | 8/15 | “Pembilang memakai ×4 tetapi penyebut ×3. Faktor harus sama. Hitung 5×4.” |
| EX-W03 | Sederhanakan 12/18: bagi keduanya dengan 6 → 2/3; FPB(2,3)=1 | Berhenti pada 6/9 | “6/9 masih dapat dibagi 3. Kesetaraan belum membuktikan paling sederhana.” |
| EX-W04 | Dua pita berbeda panjang 12 cm dan 20 cm masing-masing 1/2 diarsir: 6 cm vs 10 cm | “Sama karena keduanya 1/2” | “Proporsi sama; ukuran whole berbeda. Hitung bagian absolut.” |

Setiap worked example wajib memiliki prompt, respons benar, respons salah, feedback, hint alternatif, dan titik fading. Tabel ini spesifikasi naskah, bukan bukti media telah dibuat.

### 8.2 Checkpoint S01 — item formatif

| Item ID | Prompt/stimulus | Kunci |
|---|---|---|
| CP-01 | Pilih model 4/7 dari tiga gambar; satu memiliki bagian tidak sama besar | 4 dari 7 bagian sama besar |
| CP-02 | Dua pita sama panjang: 2/8 dan 1/4; apakah arsiran sama? | Ya, nilai sama |
| CP-03 | Bandingkan 3/7 dengan 9/21 | Senilai; faktor ×3 |
| CP-04 | Lengkapi 5/12 = ?/36 | 15; faktor ×3 |
| CP-05 | Tempatkan 3/8 dan 6/16 pada garis 0–1 | Titik sama |
| CP-06 | Sederhanakan 15/25 sampai paling sederhana | 3/5; bagi dengan 5; FPB(3,5)=1 |
| CP-07 | Koreksi klaim 3/8 = 9/20 | Tidak senilai; faktor tidak sama; benar 9/24 |
| CP-08 | Konteks: 2/3 dari pita 9 m; tentukan panjang bagian | 6 m |
| CP-09 | Pilih metode untuk memeriksa 5/6 = 15/18 dan jelaskan | Kalikan atas/bawah dengan 3 atau model ekuivalen |

Checkpoint bersifat formatif dan tidak boleh dipakai sebagai dua bukti mastery independen bila item diulang.

## 9. Gerbang PASS dan Tiga Langkah Cepat

### 9.1 Gerbang PASS

Gerbang ditempatkan pada S01 segmen 8. Seluruh item di bawah adalah item baru dan tidak boleh memakai ulang stimulus contoh/checkpoint.

| Item ID | Skill | Prompt dan opsi | Kunci/aturan |
|---|---|---|---|
| GATE-01A | EQUIV-VISUAL | “Pecahan mana yang senilai dengan 3/6?” Opsi: 1/2; 2/5; 2/3 | 1/2; alasan menyebut nilai/whole |
| GATE-01B | EQUIV-RULE | Lengkapi 7/12 = ?/48; jelaskan faktor | 28; ×4 pada atas dan bawah |
| GATE-01C | SIMPLIFY | Sederhanakan 18/24 sampai paling sederhana | 3/4; bagi 6; FPB(3,4)=1 |
| GATE-01D | FRAC-MEANING | Pada 5/9, jelaskan arti 5 dan 9 dalam satu whole | 5 bagian dipilih dari 9 bagian sama besar |
| GATE-01E | EQUAL-WHOLE | Dua whole diketahui berbeda ukuran, masing-masing 2/3 diarsir; bandingkan bagian absolut | Pasti berbeda; whole lebih besar menghasilkan bagian lebih besar |
| GATE-01F | EQUIV-NUMBERLINE | 4/10 dan 2/5 pada garis 0–1; apakah titiknya sama? | Ya, 0,4 |
| GATE-01G | EQUIV-JUSTIFY | Nilai apakah 4/6 = 6/9; beri bukti | Ya; keduanya 2/3 atau 4×9 = 6×6 |
| GATE-01H | TKA-MODEL | Total dua wadah tidak diberikan; keduanya terisi 3/5. Apakah isi absolut sama? | Tidak dapat ditentukan; perlu kapasitas total |

PASS hanya jika semua Skill ID wajib memiliki bukti sesuai rubrik; tidak ada kompensasi lintas skill. Jawaban benar tanpa alasan tidak lulus pada item yang mensyaratkan alasan. BLANK/INVALID/technical failure tidak dihitung sebagai INCORRECT. Uraian menunggu scorer manusia dan berstatus PENDING_REVIEW.

### 9.2 Tiga Langkah Cepat

**SD01-FAST-01:** (1) pilih faktor k; (2) kalikan atau bagi pembilang DAN penyebut dengan k yang sama; (3) periksa kesetaraan dan apakah bentuk sudah paling sederhana. Dasar matematis: mengalikan/membagi dengan k/k = 1, k ≠ 0. Untuk penyederhanaan, k harus faktor persekutuan; bentuk paling sederhana memerlukan FPB pembilang dan penyebut = 1.

Kapan digunakan: ketika hubungan faktor pembilang/penyebut dapat diidentifikasi. Batas: tidak digunakan untuk menyimpulkan kuantitas absolut dari proporsi tanpa ukuran whole. Kontra-contoh: 2/5 → 8/15 salah (×4 dan ×3); 2/5 → 8/20 benar (×4 dan ×4). Murid tetap harus mampu memakai metode dasar bila shortcut tidak cocok.

## 10. S-FINAL — spesifikasi lengkap asesmen akhir

Semua item di bawah aktif dan wajib memiliki prompt, format respons, satu kunci atau rubrik, primary Skill ID, scorer, serta evidence. Tidak ada rujukan ke FT-01–FT-10 lama sebagai spesifikasi aktif. Set item ini berbeda dari worked examples, checkpoint, dan Gerbang PASS.

| Item ID | Skill | Stimulus/prompt | Format | Kunci/rubrik ringkas |
|---|---|---|---|---|
| FT-01 | FRAC-MEANING | Model baru: 7 bagian sama besar, 4 diarsir. Tulis pecahan dan makna penyebut | Terstruktur | 4/7; penyebut 7 adalah jumlah bagian sama besar |
| FT-02 | EQUIV-VISUAL | Pilih pecahan senilai dengan 3/4: 6/8, 6/10, 9/16 | PG | 6/8 |
| FT-03 | EQUIV-VISUAL | “Pecahan mana yang senilai dengan 6/9?” Opsi: 2/3, 3/4, 4/5 | PG + alasan singkat | 2/3 |
| FT-04 | EQUIV-NUMBERLINE | Pada garis 0–1, tandai 5/10 dan 1/2; jelaskan relasinya | Interaktif + alasan | Titik sama pada 0,5 |
| FT-05 | EQUIV-RULE | Lengkapi 7/10 = ?/50 dan tunjukkan transformasi | Isian + proses | 35; ×5 atas dan bawah |
| FT-06 | EQUIV-RULE | Bentuk pecahan senilai dengan 5/11 menggunakan faktor 4 | Isian + proses | 20/44 |
| FT-07 | SIMPLIFY | Sederhanakan 21/28 sampai paling sederhana; jelaskan faktor | Isian + alasan | 3/4; bagi 7; FPB(3,4)=1 |
| FT-08 | SIMPLIFY | Apakah 16/24 sudah paling sederhana? Jika tidak, sederhanakan | Isian + alasan | Tidak; 2/3 setelah dibagi 8; FPB(2,3)=1 |
| FT-09 | EQUIV-JUSTIFY | Murid menyatakan 4/10 = 8/20 karena atas dan bawah dikali 2. Nilai klaim | Uraian singkat | Klaim benar; transformasi faktor sama |
| FT-10 | EQUIV-JUSTIFY | Apakah 5/14 dan 10/21 senilai? Buktikan atau bantah | Uraian terstruktur | Tidak; 5×21 ≠ 14×10 |
| FT-11 | EQUAL-WHOLE | Dua papan panjang 18 cm dan 30 cm. Masing-masing 1/3 ditandai. Apakah panjang tanda pasti sama? | PG + alasan | Pasti berbeda: 6 cm dan 10 cm |
| FT-12 | EQUAL-WHOLE | Dua tangki berbeda kapasitas, masing-masing terisi 5/11. Kapasitas tidak dicantumkan. Apakah volume air sama? | PG + alasan | Tidak dapat ditentukan; perlu kapasitas total |
| FT-13 | TKA-MODEL | Pita 45 m dipakai 7/9. Tentukan panjang yang dipakai dan tunjukkan model | Konteks terstruktur | 35 m; 7/9 × 45 |
| FT-14 | EQUIV-TRANSFER | Tiga kartu pecahan 7/13, 14/26, 21/39 dalam pola titik pada grid baru; pilih kartu bernilai sama dan jelaskan faktor | Klasifikasi + alasan | Ketiganya senilai; 14/26 = 7/13 ×2; 21/39 = 7/13 ×3 |
| FT-15 | EQUIV-TRANSFER | Diberi 5/13 dan 15/39 pada papan skor; pilih strategi efisien untuk membuktikan kesetaraan dan tunjukkan | Strategi + proses | Kalikan pembilang/penyebut 5/13 dengan 3 atau sederhanakan 15/39 dengan 3 |
| FT-16 | EQUIV-JUSTIFY | Nilai pernyataan “Jika pembilang dan penyebut berbeda, pecahan pasti tidak senilai.” Beri contoh bantahan | PG + alasan | Salah; contoh 4/9 = 8/18 |

**Catatan transfer:** FT-14 dan FT-15 menguji pemilihan strategi pada representasi baru; bukan mengulang konteks whole berbeda. Kebaruan harus diperiksa lagi terhadap materi sumber lengkap dan seluruh artefak sebelum item dikalibrasi.

### 10.1 Scoring dan mastery

- PG/isian terstruktur: server-side exact key atau daftar jawaban ekuivalen terversi.
- Visual: server memvalidasi state, koordinat, partisi, dan relasi; bukan menerima klaim client.
- Uraian: guru/reviewer manusia menggunakan rubric_version. AI bukan otoritas final pada pilot.
- Uraian belum dinilai → PENDING_REVIEW; bukan PASS atau INCORRECT.
- Blank, invalid, dan failed_technical dipisahkan.
- Core mastery memerlukan minimal dua bukti positif dari dua item berbeda per skill wajib; minimal satu item baru/representasi berbeda bila konstruk memerlukan. Bukti prerequisite S00 tidak dihitung sebagai core mastery.
- Chapter complete mensyaratkan seluruh skill wajib mastered dan semua sesi wajib selesai. Completion bukan sinonim mastery.

### 10.2 Rubrik uraian

Setiap komponen wajib dinilai 0/1:
1. Model/representasi tepat.
2. Transformasi/prosedur tepat.
3. Alasan relevan.
4. Kesimpulan tepat.

N/A hanya untuk komponen yang sejak desain dinyatakan tidak relevan. Item lulus jika seluruh komponen wajib = 1. Jika respons sebagian benar, simpan PARTIAL dan komponen rubrik; jangan mengubahnya menjadi CORRECT hanya dari jawaban akhir.

## 11. Remediasi, retest, dan terminal states

S-REMED ditentukan per Skill ID dan error_code, bukan berdasarkan skor agregat. S-RETEST menggunakan set paralel yang belum pernah dilihat murid.

| Skill | Retest Cycle A | Retest Cycle B | Kriteria lulus |
|---|---|---|---|
| FRAC-MEANING | RT-MEAN-A: model 5/9 baru | RT-MEAN-B: model 3/8 baru | Model dan interpretasi pembilang/penyebut benar |
| EQUAL-WHOLE | RT-WHOLE-A: whole 15 cm vs 24 cm, masing-masing 1/3 | RT-WHOLE-B: kapasitas 21 L vs 36 L, masing-masing 2/3 | Menjawab pasti berbeda bila ukuran diketahui berbeda; menjelaskan data yang diperlukan |
| EQUIV-VISUAL | RT-VIS-A: 3/9 dan 1/3 pada grid baru | RT-VIS-B: 4/12 dan 1/3 pada susunan titik | Mengidentifikasi kesetaraan dan memberi alasan |
| EQUIV-NUMBERLINE | RT-NL-A: 3/6 dan 1/2 | RT-NL-B: 4/8 dan 2/4 | Menempatkan nilai pada titik sama |
| EQUIV-RULE | RT-RULE-A: 5/9 dengan faktor 4 → 20/36 | RT-RULE-B: 4/11 dengan faktor 3 → 12/33 | Faktor sama pada atas dan bawah |
| SIMPLIFY | RT-SIMP-A: 18/30 → 3/5 | RT-SIMP-B: 24/32 → 3/4 | Faktor persekutuan dan FPB hasil = 1 |
| EQUIV-JUSTIFY | RT-JUST-A: nilai 6/10 dan 9/15 | RT-JUST-B: nilai 4/7 dan 12/21 | Justifikasi benar dan relevan |
| TKA-MODEL | RT-MODEL-A: konteks 3/5 dari 25 m | RT-MODEL-B: konteks 2/3 dari 27 L | Menetapkan target, data, hubungan, dan hasil |

Retest adalah rancangan item; sebelum penggunaan perlu review ahli dan novelty check. Dua cycle maksimum per skill. Gagal setelah cycle B → NEEDS_REVIEW dan rujukan guru; tidak ada retry identik.

| State | Makna | Transisi yang diizinkan |
|---|---|---|
| PASS | Semua kriteria item/skill yang dinilai terpenuhi | Lanjut ke segmen/sesi berikutnya yang diizinkan |
| NOT_YET | Respons dinilai tetapi kriteria belum terpenuhi | Assignment remediasi sesuai gap |
| PENDING_REVIEW | Respons menunggu penilai manusia | Tetap antre; setelah dinilai menjadi PASS atau NOT_YET |
| NEEDS_REVIEW | Evidence ambigu/konflik atau batas siklus tercapai | Review guru/probe alternatif/override sah |
| BLANK | Tidak ada jawaban | Prompt ulang sesuai kebijakan; bukan salah |
| INVALID | Format/respons tidak dapat diparse | Minta perbaikan atau pemulihan teknis |
| failed_technical | Submit/storage/network gagal melewati retry teknis | Simpan draft; retry idempoten atau dukungan teknis |
| abandoned | Murid keluar sebelum selesai | Resume dari state tersimpan; tidak diberi PASS |

**Human review workflow:** uraian masuk antrean dengan item_id, learner_ref pseudonim, rubric_version, response, attempt_id, submitted_at, dan review_status. Guru berwenang mengambil tugas, memberi skor per komponen dan alasan, lalu submit keputusan server-side. SLA belum ditetapkan pemilik; sampai reviewer tersedia status tetap PENDING_REVIEW dan LMS menahan keputusan yang bergantung pada item tersebut. Murid dapat melanjutkan aktivitas non-dependent yang diizinkan, tetapi tidak dapat melewati gate/final mastery yang membutuhkan keputusan tersebut.

## 12. Question Detective — konteks terdaftar

| Item ID | Konteks/prompt | Kunci | Sesi |
|---|---|---|---|
| CTX-01 | Dua pita berbeda panjang masing-masing 2/3 diarsir; panjang total tidak diberikan. Apakah panjang arsiran sama? | Tidak dapat ditentukan; butuh panjang total | S01/latihan konteks |
| CTX-02 | Dua pita berukuran 15 cm dan 24 cm masing-masing 2/3 diarsir. Bandingkan panjang arsiran | 10 cm dan 16 cm; pasti berbeda | S01/latihan konteks |
| CTX-03 | Dua pita memiliki panjang 2/5 m dan 8/20 m. Apakah panjangnya sama? | Ya; 8/20 = 2/5 | S01/latihan konteks |

Murid mengidentifikasi DITANYAKAN, DIKETAHUI, hubungan, data cukup/tidak, strategi, dan pemeriksaan. CTX-01 dan CTX-02 sengaja berbeda: ukuran whole tidak diketahui versus dinyatakan berbeda.

## 13. Aset visual dan aksesibilitas

| Asset ID | Spesifikasi visual | Item pemakai | Alternatif nonvisual |
|---|---|---|---|
| SD01-V01 | Varian per item: PRE-01A satu whole 5 partisi, 3 diarsir; FT-01 satu whole 7 partisi, 4 diarsir | PRE-01A, FT-01 | Teks “3 dari 5 bagian sama besar” |
| SD01-V02 | Dua pita whole sama panjang; 2/6 dan 1/3 | EX-W01, CP-02 | Deskripsi partisi dan panjang arsiran |
| SD01-V03 | Dua model whole sama, satu pasangan senilai dan satu tidak | CP-01, latihan | Tabel jumlah total/dipilih |
| SD01-V04 | Varian per item: PRE-02B dua whole berbeda masing-masing 1/2; EX-W04 whole 12/20 cm masing-masing 1/2; FT-11 whole 18/30 cm masing-masing 1/3 | PRE-02B, EX-W04, FT-11 | Tabel ukuran whole dan hasil bagian absolut sesuai item |
| SD01-V05 | Model 2/5 → 8/20 dengan empat subdivisi | EX-W02 | Tabel transformasi atas/bawah |
| SD01-V06 | Garis 0–1 dengan pecahan senilai pada titik sama | CP-05, FT-04 | Tabel posisi pecahan dan koordinat |
| SD01-V07 | 12/18 → 2/3; faktor persekutuan | EX-W03, latihan | Langkah hitung teks |
| SD01-V08 | Representasi grid/kartu untuk transfer | FT-14 | Daftar kartu dan relasi nilai |
| SD01-V09 | Dua whole berbeda ukuran dengan proporsi sama | CTX-01, CTX-02 | Data ukuran/proporsi dalam tabel |
| SD01-V10 | Varian GATE-01A: 1/2, 2/5, 2/3; varian FT-03: 2/3, 3/4, 4/5 | GATE-01A, FT-03 | Pilihan teks dengan nilai pecahan |

Setiap visual wajib memiliki alt text netral, deskripsi panjang, label semantik, alternatif nonvisual setara, dan urutan fokus. Drag bukan satu-satunya input; keyboard, tap, pembaca layar, kontras, caption/transkrip, reduced motion, dan status fokus diuji. Semua aset masih spesifikasi desain; aksesibilitas runtime NOT VERIFIED.

## 14. Kontrak data dan LMS

### 14.1 Client submission — bukan keputusan scoring

Client mengirim respons mentah dan metadata, bukan status CORRECT/PASS yang dipercaya server.

~~~json
{
  "schema_version": "1.1",
  "event_id": "uuid",
  "event_type": "response_submitted",
  "learner_ref": "pseudonymous-id",
  "chapter_id": "SD-01",
  "session_id": "S00|SP1|SP2|S01|S02|S-FINAL|S-REMED|S-RETEST",
  "activity_id": "stable-id",
  "item_id": "stable-id",
  "skill_id": "SD01-EQUIV-RULE",
  "prerequisite_id": "SD01-PRE-MULT",
  "attempt_id": "uuid",
  "attempt_no": 1,
  "cycle_no": 1,
  "item_version": "0.9",
  "artifact_version": "0.9",
  "rubric_version": "0.9",
  "response": {},
  "client_response_state": "SUBMITTED|BLANK|INVALID",
  "client_timestamp": "ISO-8601"
}
~~~

### 14.2 Server scoring result

Server memvalidasi assignment, ownership, item/artifact/rubric version, jawaban, dan status. Server menghasilkan result terpisah.

~~~json
{
  "event_id": "uuid",
  "scoring_authority": "server",
  "response_status": "CORRECT|PARTIAL|INCORRECT|BLANK|INVALID|PENDING_REVIEW|failed_technical",
  "skill_id": "SD01-EQUIV-RULE",
  "prerequisite_id": "SD01-PRE-MULT",
  "error_code": null,
  "rubric_version": "0.9",
  "evidence_ref": "server-evidence-id",
  "completion_state": "IN_PROGRESS|COMPLETED|BLOCKED",
  "scored_at": "ISO-8601"
}
~~~

event_id adalah idempotency key. Duplicate tidak boleh menggandakan evidence. Server mengotorisasi assignment, attempt, role, review, dan override. Simpan artifact_version, item_version, rubric_version, skill_id, prerequisite_id, error_code, completion_state, attempt/cycle, dan provenance.

### 14.3 Privasi dan teknis

Sebelum implementasi, pemilik wajib menetapkan notice/consent wali, dasar pemrosesan, retensi, penghapusan, akses laporan, dan role permission. Gunakan pseudonymous learner_ref dan minimisasi data. Retensi dan consent belum diputuskan. Retry teknis: maksimal 3 pengiriman ulang idempoten dengan backoff; setelah itu failed_technical dan antrean dukungan. Batas ini aturan desain teknis, bukan bukti runtime.

## 15. Traceability item — register wajib

Setiap item harus memiliki satu baris traceability. Kolom wajib: item_id; session_id; source_reference; primary_skill_id; prerequisite_id atau N/A beralasan; asset_id atau none beralasan; format; cognitive_level; scorer; key/rubric_version; error_code; evidence_fields; provenance; review_status; novelty_check.

| Item ID/rentang | Sesi | Primary Skill | Prerequisite ID | Asset | Scorer | Review status |
|---|---|---|---|---|---|---|
| PRE-01A, PRE-02A | S00 | FRAC-MEANING | SD01-PRE-MEANING | V01/none | Server | Draft |
| PRE-01B, PRE-02B | S00 | EQUAL-WHOLE | SD01-PRE-EQUAL-WHOLE | V04 | Server/structured | Draft |
| PROBE-NUM-01A/B | S00 | EQUIV-RULE | SD01-PRE-MULT | none | Server | Draft |
| PROBE-NUM-02A/B | S00 | SIMPLIFY | SD01-PRE-DIV | none | Server | Draft |
| SP1-CF/TEACH/RT-MEAN | SP1 | FRAC-MEANING | SD01-PRE-MEANING | V01 | Server | Draft |
| SP1-CF/TEACH/RT-WHOLE | SP1 | EQUAL-WHOLE | SD01-PRE-EQUAL-WHOLE | V04/V09 | Server | Draft |
| SP2-TEACH/RT-M | SP2 | EQUIV-RULE | SD01-PRE-MULT | none | Server | Draft |
| SP2-TEACH/RT-D | SP2 | SIMPLIFY | SD01-PRE-DIV | none | Server | Draft |
| EX-W01–EX-W04 | S01 | VISUAL/RULE/SIMPLIFY/WHOLE | N/A | V02/V04/V05/V07 | Formative | Draft |
| CP-01–CP-09 | S01 | Per §8.2 | N/A | Per §8.2 | Server/structured | Draft |
| GATE-01A–H | S01 | Per §9.1 | N/A | V10/V04/V06 | Server/human | Draft |
| FT-01–FT-16 | S-FINAL | Per §10 | N/A | Per §10/§13 | Server/human per format | Draft |
| RT-MEAN-A/B | S-RETEST | FRAC-MEANING | SD01-PRE-MEANING | V01 | Server | Draft |
| RT-WHOLE-A/B | S-RETEST | EQUAL-WHOLE | SD01-PRE-EQUAL-WHOLE | V04/V09 | Server | Draft |
| RT-VIS-A/B | S-RETEST | EQUIV-VISUAL | N/A | V03 | Server | Draft |
| RT-NL-A/B | S-RETEST | EQUIV-NUMBERLINE | N/A | V06 | Server | Draft |
| RT-RULE-A/B | S-RETEST | EQUIV-RULE | N/A | V05 | Server | Draft |
| RT-SIMP-A/B | S-RETEST | SIMPLIFY | N/A | V07 | Server | Draft |
| RT-JUST-A/B | S-RETEST | EQUIV-JUSTIFY | N/A | none | Human/server structured | Draft |
| RT-MODEL-A/B | S-RETEST | TKA-MODEL | N/A | none | Server/human | Draft |
| CTX-01–CTX-03 | S01/S02 | TKA-MODEL | N/A | V04/V09 | Server/human | Draft |

Tabel ini registry minimum, bukan klaim seluruh field telah lolos review. Sebelum approval, setiap baris harus dilengkapi source_reference tepat ke dokumen sumber, cognitive_level, error_code, rubric_version, evidence_fields, provenance, dan novelty_check. Item tanpa field wajib tidak boleh masuk produksi.

## 16. Timing, calibration, TKA, dan batas verifikasi

Semua item belum diuji pilot; item_difficulty=not_calibrated dan target_time_sec=not_calibrated. Hapus target 60/90/120 detik dan rentang durasi lama dari spesifikasi aktif. Timer tidak menjadi auto-fail. Cognitive level ditetapkan satu level utama per item setelah review; FT-03 saat ini Knowing and Understanding. Klasifikasi item lain menunggu review ahli.

Kesesuaian materi dengan cakupan TKA tidak boleh diperluas tanpa sumber resmi yang diperiksa. Klaim stimulus resmi contoh nomor 22 tetap NOT VERIFIED. Tidak ada klaim frekuensi kemunculan, profil 2027, atau distribusi resmi tanpa sumber langsung.

## 17. Acceptance, approval, dan batas klaim

### 17.1 Acceptance dokumen

- [ ] Audit matematika independen: seluruh angka, kunci, transformasi, whole-known/unknown.
- [ ] Audit konstruk: skill, prerequisite, evidence, gate, final, transfer.
- [ ] Audit novelty: item final/retest dibandingkan sumber, contoh, checkpoint, gate, dan satu sama lain.
- [ ] Audit flowchart: seluruh state dan kombinasi gap menghasilkan satu rute.
- [ ] Audit LMS: client/server schema, idempotency, PENDING_REVIEW, terminal states, override.
- [ ] Traceability lengkap untuk setiap item.
- [ ] Review aksesibilitas per aset.
- [ ] Review guru/ahli Matematika.
- [ ] Audit LLM independen pada commit terbaru, dalam konteks baru tanpa laporan audit lama.
- [ ] Approval eksplisit pemilik.

### 17.2 Batas klaim

Belum ada aset final, HTML, H5P, runtime, uji aksesibilitas, uji guru/murid, kalibrasi, atau efektivitas pembelajaran. Blueprint ini belum teacher-ready dan belum production-ready. Audit LLM tidak menggantikan review ahli, approval pemilik, atau pengujian implementasi.

### 17.3 Batas cakupan repository materi

Repository ini khusus mengembangkan konten les persiapan TKA. Materi tidak diturunkan dari kelas reguler, melainkan dari kompetensi, karakteristik soal, strategi, dan kebutuhan performa siswa dalam persiapan TKA.

Setiap topik, sesi, dan durasi harus memenuhi prinsip:
1. Penjelasan ringkas, jelas, dan cukup untuk membangun pemahaman; tidak memperpanjang materi tanpa manfaat belajar.
2. Bahasa disesuaikan dengan siswa dan istilah matematika dijelaskan secara tepat.
3. Setiap penjelasan bersifat implementatif: siswa dapat langsung menerapkan langkahnya pada latihan soal.
4. Video bimbingan memperagakan cara berpikir, langkah, pemeriksaan, dan strategi yang benar-benar dapat dipakai saat mengerjakan soal.
5. Semua latihan — bukan hanya latihan kecepatan — melatih presisi jawaban dan presisi timing. Timing dilatih bertahap setelah strategi dan ketepatan dipahami; tidak boleh mendorong tebakan atau mengorbankan akurasi.
6. Strategi cepat harus memiliki syarat penggunaan, batas, contoh, kontra-contoh, dan cara memeriksa hasil.

**Di luar cakupan repository materi:** ketersediaan guru/reviewer, antrean dan SLA penilaian manusia, identitas/akun murid, consent wali, privasi dan keamanan data, retensi/penghapusan, role permission, infrastruktur, serta operasional LMS. Hal-hal tersebut dimiliki dan dirancang di repository LMS. Blueprint materi hanya boleh mendefinisikan kebutuhan pedagogis/evidence yang perlu dipenuhi LMS; jangan mendesain atau mengimplementasikan kebijakan LMS di repository ini.

### 17.4 Status persetujuan

- Master Blueprint Matematika: sudah disetujui pemilik.
- Blueprint khusus Matematika: menunggu review LLM pihak ketiga.
- Blueprint khusus Matematika belum boleh diajukan untuk review pemilik sampai seluruh temuan review pihak ketiga telah diperbaiki, diverifikasi, dan dinyatakan approved.
- Status progres, checklist internal, atau penutupan temuan oleh penulis bukan pengganti persetujuan pihak ketiga maupun persetujuan pemilik.

## 18. Riwayat dan provenance rekonstruksi

- v0.1–v0.8.1: versi historis dan addenda yang telah digantikan. Isi lama tidak menjadi spesifikasi aktif.
- v0.9 — 1 Januari 2027: rekonstruksi satu dokumen kanonis; aturan aktif dipindahkan ke §§1–18; konflik whole-size, final assessment, PASS gate, prerequisite mapping, routing, scoring, traceability, dan event schema ditangani secara eksplisit.
- Rekonstruksi ini tidak menyatakan seluruh finding audit telah CLOSED. Closure harus ditetapkan oleh audit internal adversarial dan second opinion independen.
