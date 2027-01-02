# ACUAN TKA MATEMATIKA — PROTOKOL TEKNIS LES CADAS

- **Status:** APPROVED — versi 1.4 telah dibaca dan disetujui secara eksplisit oleh Owner pada 2 Januari 2027. Persetujuan berlaku khusus untuk dokumen dan versi ini; perubahan substantif berikutnya memerlukan pengajuan persetujuan ulang.
- **Versi:** 1.4
- **Tanggal verifikasi dokumen:** 2 Januari 2027
- **Cakupan:** TKA Matematika SD/MI dan SMP/MTs; profil ujian harus dipilih per tahun.
- **Dipakai oleh:** `master-blueprint-mat.md`, `ai-audit-reference-mat.md`, blueprint bab Matematika, dan rekomendasi LMS pada `lms-recommendation.md`.
- **Prinsip:** dokumen ini memuat protokol dan data acuan TKA serta kerangka parameter untuk menyusun latihan Matematika berbasis waktu. Master blueprint mengoperasionalkan kerangka ini ke sesi dan bab.
- **Keputusan desain Owner:** TKA menjadi model acuan utama untuk merancang latihan soal berbatas waktu dan ujian sekolah Matematika Les Cadas. Ini adalah keputusan desain Les Cadas, bukan klaim bahwa TKA menggantikan seluruh kurikulum atau semua bentuk ujian sekolah.

---

## 1. Source-of-truth dan aturan versi

### 1.1 Sumber normatif dan verifikasi operasional resmi

| ID | Sumber | Pemakaian |
|---|---|---|
| TKA-FRAME-2025 | Peraturan Kepala BSKAP No. 047/H/AN/2025, Kerangka Asesmen TKA SD/MI dan SMP/MTs | Kerangka materi, kompetensi, level kognitif dan matriks asesmen |
| TKA-GUIDE-2026 | Kepmendikdasmen No. 56 Tahun 2026, Pedoman Penyelenggaraan TKA dan AN | Pelaksanaan, mata uji, jadwal dan alokasi waktu TKA 2026 |
| TKA-SD-WEB | Portal resmi Pusat Asesmen Pendidikan, kerangka TKA Matematika SD | Interpretasi/cek silang matriks SD terkini |
| TKA-SMP-WEB | Portal resmi Pusat Asesmen Pendidikan, kerangka TKA Matematika SMP | Interpretasi/cek silang matriks SMP terkini |
| TKA-OPS-2026 | Publikasi resmi BBPMP Kemendikdasmen pascapelaksanaan TKA SD/SMP 2026 | Konfirmasi operasional jumlah 30 soal; bukan pengganti regulasi normatif |

URL:
- https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/Kepmendikdasmen_No_56_Tahun_2026_Pedoman_TKA_AN.pdf
- https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- https://bbpmpjatim.kemendikdasmen.go.id/main/ini-jadwal-lengkap-tka-sd-dan-smp-2026-dan-sesinya/
- https://www.kemendikdasmen.go.id/siaran-pers/15057-kepala-smpn-2-wates-akui-tka-jadi-kesempatan-murid-menguji-kemampuan-berpikir-tingkat-tinggi

Aturan:
1. Gunakan dokumen normatif sebagai rujukan utama; portal resmi menjadi cek silang konten dan pembaruan.
2. Catat nomor regulasi, tahun, tanggal akses, jenjang, dan versi profil di setiap blueprint paket.
3. Jangan memakai informasi jadwal/kuota yang berasal dari berita sekunder untuk menggantikan regulasi.
4. Jika regulasi tahun baru terbit, buat profil tahun baru; jangan menimpa profil historis.
5. Bila dua sumber berbeda, tandai CONFLICT dan tahan klaim yang terdampak sampai sumber normatif/penjelasan resmi memastikan.
6. Profil 2026 dalam dokumen ini adalah snapshot historis 2026, bukan ketentuan permanen untuk ujian berikutnya.

## 2. Profil pelaksanaan TKA SD/SMP 2026

| Parameter | SD/MI 2026 | SMP/MTs 2026 |
|---|---|---|
| Mata uji hari pertama | Matematika termasuk Numerasi | Matematika termasuk Numerasi |
| Jumlah butir Matematika | 30 butir (terkonfirmasi melalui publikasi resmi BBPMP Kemendikdasmen pascapelaksanaan; bukan angka yang dinyatakan dalam Perkaban 047/H/AN/2025) | 30 butir (terkonfirmasi melalui publikasi resmi BBPMP Kemendikdasmen dan siaran pers Kemendikdasmen pascapelaksanaan; bukan angka yang dinyatakan dalam Perkaban 047/H/AN/2025) |
| Alokasi Matematika | 75 menit | 75 menit |
| Rata-rata aritmetis (75 menit ÷ 30 butir) | 2,5 menit/butir; informasi agregat, bukan target atau hard limit per item | 2,5 menit/butir; informasi agregat, bukan target atau hard limit per item |
| Latihan sebelum mata uji | 10 menit | 10 menit |
| Survei setelah mata uji | Survei Karakter 20 menit | Survei Karakter 20 menit |

Interpretasi:
- Alokasi 75 menit adalah durasi mata uji Matematika yang ditetapkan dalam Kepmendikdasmen No. 56 Tahun 2026, Pedoman Penyelenggaraan TKA dan AN.
- Jumlah 30 butir dikonfirmasi oleh publikasi resmi BBPMP Kemendikdasmen pascapelaksanaan TKA SD/SMP 2026; siaran pers resmi Kemendikdasmen juga memuat kesaksian peserta SMP tentang 30 soal dalam 75 menit. Bukti ini mendukung profil operasional pelaksanaan 2026, tetapi tidak boleh dikutip seolah-olah jumlah 30 ditetapkan oleh Perkaban 047/H/AN/2025.
- Dengan demikian, angka 30 berstatus VERIFIED — OFFICIAL POST-ADMINISTRATION REPORT, bukan NORMATIVE REQUIREMENT. Simpan provenance dan jenis sumber secara eksplisit.
- Rata-rata 2,5 menit adalah pembagian aritmetis total waktu dengan jumlah butir; distribusi waktu aktual antaritem tidak diketahui dan angka ini tidak boleh dipakai sebagai hard limit atau target wajib per item.
- Jangan menetapkan hard limit per item berdasarkan pembagian durasi total.
- Simulasi yang mengklaim mereplikasi profil resmi hanya boleh menetapkan jumlah item setelah parameter itu ditemukan pada sumber normatif primer yang dapat dikutip.
- Untuk tahun selain 2026, verifikasi pedoman tahun tersebut sebelum menggunakan angka historis.

## 2.1 Fungsi profil TKA dalam penyusunan latihan berbasis waktu

Profil TKA bukan sekadar referensi untuk membuat simulasi ujian penuh. Profil tersebut menjadi model acuan untuk menyusun **latihan soal Matematika berbasis waktu** dan rancangan ujian sekolah Matematika Les Cadas. Setiap bab wajib memiliki jalur latihan waktu S02-B setelah presisi S02-A tervalidasi.

Pisahkan empat lapisan parameter:
1. **Profil paket TKA:** jenjang, tahun, jumlah butir, durasi resmi, format, cakupan dan konstruk. Profil 2026 adalah snapshot historis, bukan angka permanen.
2. **Ritme rata-rata paket:** pada profil operasional TKA 2026, 75 menit ÷ 30 butir = 150 detik atau 2,5 menit per butir secara aritmetis. Angka ini menjadi titik orientasi ritme dan manajemen waktu paket, bukan jatah seragam atau hard limit per item.
3. **Target desain latihan per item:** benchmark awal internal Easy 60 detik, Medium 90 detik, Hard 120 detik; item yang belum punya dasar target harus not_calibrated. Angka ini bukan standar resmi TKA dan harus dikalibrasi dengan uji coba.
4. **Waktu aktual siswa:** data observasi yang dibandingkan dengan ketepatan jawaban, presisi proses, kesalahan, keyakinan dan strategi; bukan untuk mengubah difficulty item.

Tujuan latihan adalah membangun kemampuan mengerjakan item secara akurat dan efisien, lalu mengelola keseluruhan paket secara adaptif. Siswa tidak dilatih untuk berhenti otomatis pada 150 detik per soal. Paket harus memberi ruang bagi variasi tuntutan item, penandaan/pelewatan bila format memungkinkan, kembali ke item, dan pemeriksaan akhir.

Untuk ujian sekolah Matematika yang dirancang mengikuti model TKA, blueprint harus menyebut profil TKA tahun/jenjang yang dijadikan acuan dan menyesuaikan durasi, komposisi, cakupan, format, serta jumlah item. Jika tidak meniru keseluruhan profil, sebut sebagai latihan/paket berbasis model TKA, bukan simulasi TKA penuh.

## 3. Format item asesmen

Kerangka TKA menjelaskan bentuk soal:
- pilihan ganda satu jawaban benar;
- pilihan ganda kompleks dengan lebih dari satu jawaban benar;
- pilihan ganda kompleks kategori, ketika beberapa pernyataan dinilai dengan label kategori (misalnya benar/salah atau sesuai/tidak sesuai).

Catat untuk setiap item:
- `response_format`;
- jumlah opsi/pernyataan;
- aturan scoring (termasuk apakah partial credit berlaku, hanya bila sumber/pedoman menyatakannya);
- answer key/rubric version;
- apakah item berdiri sendiri atau bagian stimulus bersama;
- stimulus_ref dan group_id bila item berkelompok.

Jangan menambahkan aturan partial credit yang tidak terverifikasi. Bedakan bentuk item dari cara scoring.

### 3.1 Stimulus dan representasi item

Bentuk respons tidak sama dengan bentuk stimulus. Setiap item dapat menyajikan stimulus melalui narasi, gambar, diagram, tabel, grafik, garis bilangan, bangun geometri, ekspresi simbolik, atau kombinasi. Blueprint bab wajib menganalisis stimulus yang benar-benar relevan dengan submateri dan sumber contoh TKA; jangan menyimpulkan bahwa semua item TKA berupa soal cerita.

Untuk analisis pola kemunculan materi/jenis stimulus, catat sumber resmi/contoh soal yang dapat ditelusuri, tahun, nomor item/halaman, jumlah item yang diperiksa, dan keterbatasan sampel. Jangan menyebut suatu materi “sering muncul” tanpa korpus yang memadai. Dokumen ini menyediakan konteks dan sumber; standar wajib perancangan blueprint ditetapkan dalam master-blueprint-mat.md.

## 4. Cakupan materi TKA

### 4.1 SD/MI

Elemen resmi:
1. Bilangan.
2. Geometri dan Pengukuran.
3. Data.

Blueprint bab harus mencocokkan setiap submateri dengan matriks asesmen SD yang berlaku. Jangan menganggap seluruh konten kurikulum otomatis diujikan dengan proporsi sama. Untuk detail sub-elemen, salin/tautkan matriks normatif terkini ketika blueprint bab dibuat; jangan mengandalkan daftar ringkas ini bila rincian batasan diperlukan.

### 4.2 SMP/MTs

Elemen resmi:
1. Bilangan.
2. Aljabar.
3. Geometri dan Pengukuran.
4. Data dan Peluang.

Blueprint bab harus mencocokkan submateri dan batas cakupan dengan matriks SMP yang berlaku. Logika matematika terintegrasi ke elemen matematika; jangan membuat elemen terpisah tanpa sumber resmi.

### 4.3 Relasi CP dan TKA

- CP/kurikulum: mengatur tujuan, urutan, kedalaman, dan pengalaman pembelajaran.
- Kerangka TKA: mengatur konstruk, cakupan kompetensi dan materi yang diukur.
- TKA tidak menggantikan keseluruhan kurikulum.
- Penambahan konten di luar matriks TKA harus diberi label (kurikulum/non-TKA/pengayaan/transfer), bukan diam-diam dimasukkan sebagai cakupan TKA.

## 5. Kompetensi dan level kognitif resmi

Kompetensi matematis yang diukur mencakup:
- pengetahuan matematika;
- representasi matematis;
- penalaran (termasuk logika/pembuktian sesuai jenjang);
- pemecahan masalah matematis;
- koneksi matematis.

Level kognitif:
| Kode | Label | Proses yang tercakup (sesuaikan rumusan jenjang di sumber resmi) |
|---|---|---|
| KNOWING | Pengetahuan dan Pemahaman | Menghitung, memahami informasi, mengelompokkan, mengidentifikasi |
| APPLYING | Aplikasi | Memodelkan, mengaplikasikan, menginterpretasikan |
| REASONING | Penalaran | Menganalisis, memecahkan masalah nonrutin, mengevaluasi, menyimpulkan, menggeneralisasi |

Aturan:
1. Gunakan istilah resmi sesuai jenjang; jangan menambahkan proses yang tidak tercantum pada sumber jenjang tersebut.
2. Satu elemen/sub-elemen dapat diukur pada satu atau beberapa level kognitif.
3. Jangan memaksa satu level kognitif untuk satu bab secara keseluruhan.
4. Level kognitif bukan label tingkat kesulitan item.
5. Jangan menetapkan proporsi level kognitif seragam pada setiap bab tanpa dasar dari blueprint paket atau sumber resmi.
6. Untuk simulasi yang meniru komposisi asesmen tertentu, simpan komposisi dan sumbernya sebagai profil terpisah, bukan sebagai ketentuan permanen.

## 6. Klasifikasi kesulitan item internal Les Cadas

**Easy/Medium/Hard adalah klasifikasi editorial-operasional Les Cadas, bukan kategori resmi TKA.** Klasifikasi ditetapkan oleh penyusun sebelum item dipakai, diperiksa reviewer, dan dikalibrasi melalui data uji coba bila tersedia.

### 6.1 Rubrik klasifikasi

| Dimensi | Easy | Medium | Hard |
|---|---|---|---|
| Konsep | Satu konsep familiar | Satu konsep dengan kondisi/representasi yang perlu dipilih | Integrasi beberapa konsep atau relasi |
| Operasi/prosedur | Langsung, rutin, sedikit langkah | Beberapa langkah/prosedur berurutan | Strategi tidak langsung/bercabang atau beberapa prosedur berinteraksi |
| Representasi | Eksplisit dan familiar | Perlu interpretasi/translasi representasi | Perlu menghubungkan beberapa representasi/menyusun model |
| Informasi | Data relevan eksplisit | Perlu memilah/menggabungkan data | Kondisi kompleks, data pengalih/ketidakcukupan yang menuntut evaluasi |
| Penalaran | Identifikasi/penerapan rutin | Pemilihan strategi atau interpretasi | Analisis, evaluasi, generalisasi atau transfer nonrutin |

Cara menetapkan:
1. Identifikasi konstruk/Skill ID yang diuji.
2. Tulis solusi ideal dan jumlah keputusan matematis penting.
3. Nilai tiap dimensi dengan bukti dari item.
4. Tetapkan level keseluruhan berdasarkan tuntutan dominan dan risiko bottleneck; jangan sekadar menjumlah kolom.
5. Cantumkan alasan klasifikasi dan reviewer.
6. Item ambigu atau belum diuji diberi `not_calibrated`, bukan dipaksakan ke kategori.
7. Kalibrasi ulang jika data pilot menunjukkan kategori tidak sesuai; simpan riwayat versi dan alasan perubahan.

Panjang narasi, jumlah angka, penggunaan gambar, level kognitif, dan waktu seorang siswa mengerjakan bukan penentu tunggal kategori.

### 6.2 Target waktu editorial per item

| Difficulty internal | Target waktu penyusun |
|---|---:|
| Easy | 60 detik |
| Medium | 90 detik |
| Hard | 120 detik |
| Not calibrated | Tidak ditetapkan |

Target ini adalah benchmark desain item/latihan Les Cadas, bukan ketentuan resmi TKA dan bukan batas paksa siswa selama belajar. Target harus diverifikasi melalui uji coba representatif sebelum dipakai sebagai klaim performa.

Pemisahan mutlak:
- `item_difficulty`: label tetap milik item, ditetapkan penyusun.
- `target_time_sec`: benchmark item berdasarkan protokol internal.
- `actual_time_ms`: observasi terhadap siswa, dikumpulkan LMS.
- Waktu siswa tidak pernah mengubah label difficulty item.

## 7. Komposisi paket final exercise dan simulasi

Setiap paket harus mempunyai manifest item dan ringkasan:
- jumlah item;
- distribusi item per elemen/sub-elemen;
- distribusi cognitive_level;
- distribusi item_difficulty;
- format respons;
- skill coverage;
- jumlah stimulus tunggal/grup;
- total target_time_sec;
- durasi paket;
- waktu/review reserve bila ditetapkan.

Pemeriksaan:
1. Pastikan semua target skill yang dinyatakan benar-benar terwakili.
2. Jangan menyimpulkan paket representatif dari jumlah soal saja.
3. Jangan menyamakan distribusi difficulty dengan distribusi cognitive_level.
4. Bila paket menyatakan simulasi TKA 2026 SD/SMP, gunakan durasi 75 menit dan jumlah 30 item berdasarkan sumber operasional resmi pascapelaksanaan; jangan menyebut jumlah item sebagai ketentuan Perkaban 047/H/AN/2025.
5. Komposisi item harus mengikuti blueprint paket dan materi yang relevan; jangan mengarang kuota per elemen jika tidak tersedia di sumber resmi.
6. Untuk latihan akhir satu bab, tidak wajib memakai 30 item atau 75 menit; nyatakan bahwa itu asesmen bab, bukan simulasi TKA penuh.
7. Total target item tidak harus sama dengan durasi paket; selisih adalah ruang alokasi untuk item yang memerlukan waktu lebih dan review.

## 8. Item contract — schema minimum

Contoh konseptual:

```json
{
  "item_id": "MAT-SMP-ALG-001",
  "item_version": "1.0",
  "grade_band": "SMP",
  "tka_profile": "TKA-SMP-2026",
  "tka_applicability": "in_scope",
  "tka_element": "Aljabar",
  "tka_sub_element": "Persamaan Linear Satu Variabel",
  "skill_ids": ["SMP-ALG-PLSV"],
  "cognitive_level": "applying",
  "item_difficulty": "medium",
  "difficulty_rationale": "Pemodelan kontekstual dan dua keputusan prosedural",
  "target_time_sec": 90,
  "timing_mode": "GUIDED_TIMING",
  "timing_start_stop_rule": "Mulai saat item tampil; berhenti saat respons dikirim",
  "response_format": "single_choice",
  "rubric_version": "1.0",
  "calibration_status": "reviewed_not_piloted",
  "source_ref": "Perkaban-047-2025"
}
```

Enum yang diizinkan:
- `tka_applicability`: in_scope / supporting / out_of_scope / not_applicable
- `cognitive_level`: knowing / applying / reasoning / not_mapped
- `item_difficulty`: easy / medium / hard / not_calibrated
- `response_format`: single_choice / multiple_select / complex_category / constructed_response / interactive
- `timing_mode`: ACCURACY_FIRST / GUIDED_TIMING / TKA_TIMED (field hanya wajib bila item menggunakan timing)
- `timing_start_stop_rule`: aturan operasional pengukuran pada konteks penggunaan; implementasi instrumentasi berada di LMS
- `calibration_status`: draft / not_calibrated / reviewed_not_piloted / piloted / recalibrated

Schema final perlu JSON Schema dan validasi implementasi sebelum dipakai produksi.

## 9. Audit protocol untuk setiap paket

Auditor wajib menghasilkan PASS/FAIL/NOT VERIFIED:
- kecocokan jenjang, tahun, dan sumber;
- elemen/sub-elemen dan batas cakupan;
- kompetensi dan cognitive level;
- format item dan scoring;
- difficulty dan justifikasi;
- target waktu item;
- total item/durasi;
- representasi komposisi paket;
- review reserve;
- provenance dan versi.

Adversarial checks:
- Item Knowing yang sulit karena integrasi representasi — apakah salah diberi Easy?
- Item Reasoning yang pendek dan sederhana — apakah salah otomatis diberi Hard?
- Item mudah dengan teks panjang — apakah salah dianggap Hard?
- Item sulit dengan sedikit angka — apakah tuntutan penalarannya tetap terdeteksi?
- Siswa lambat pada item Easy — apakah label item tetap Easy?
- Siswa cepat menebak item Hard — apakah label tetap Hard?
- Total target item melebihi alokasi paket — apakah desain paket ditinjau?
- Profil tahun lama dipakai sebagai aturan baru — apakah sistem menandai stale profile?

## 10. Perubahan profil dan versioning

Untuk setiap tahun baru:
1. Ambil regulasi/pedoman dan kerangka resmi terbaru.
2. Buat profil baru (contoh `TKA-SMP-2027`) tanpa mengubah snapshot 2026.
3. Catat perubahan jumlah item, durasi, materi, format respons, jadwal, dan komposisi bila tersedia.
4. Jalankan diff terhadap profil sebelumnya.
5. Perbarui link, tanggal verifikasi dan status.
6. Perbarui blueprint latihan/simulasi yang terdampak.
7. Perbarui audit dan LMS hanya setelah sumber resmi terverifikasi.

Jangan membuat angka/kuota tahun baru dari asumsi atau berita tidak resmi.

## 11. Change log

- 1.0 — 1 Januari 2027: protokol pertama; pemisahan profil resmi TKA, klasifikasi item internal, target waktu item, dan data aktual siswa.
- 1.1 — 1 Januari 2027: memperjelas pemisahan bentuk respons dan stimulus, serta persyaratan evidence untuk klaim frekuensi kemunculan materi/jenis soal.
- 1.2 — 2 Januari 2027: menandai jumlah 30 butir TKA 2026 sebagai belum terverifikasi dari sumber primer yang diperiksa; menghapus rata-rata turunan 2,5 menit/butir; menyelaraskan schema timing dan status kalibrasi.
- 1.3 — 2 Januari 2027: memperbarui status jumlah 30 butir menjadi VERIFIED — OFFICIAL POST-ADMINISTRATION REPORT berdasarkan publikasi resmi BBPMP Kemendikdasmen dan siaran pers resmi Kemendikdasmen; mempertahankan pembedaan antara bukti operasional dan ketentuan normatif.
- 1.4 — 2 Januari 2027: menetapkan fungsi profil TKA sebagai model acuan desain latihan Matematika berbasis waktu dan ujian sekolah Matematika Les Cadas; mengunci pemisahan profil paket, ritme agregat 2,5 menit, benchmark item 60/90/120 detik, dan waktu aktual siswa. Owner menyetujui versi 1.4 pada 2 Januari 2027; approval dicatat pada §12.

## 12. Persetujuan Owner

- **Dokumen:** `acuan-tka-mat.md`
- **Versi yang disetujui:** 1.4
- **Status:** `APPROVED`
- **Approver:** Owner Les Cadas
- **Tanggal persetujuan:** 2 Januari 2027
- **Dasar persetujuan:** Owner menyatakan telah membaca dokumen dan memberikan persetujuan eksplisit ("approved").
- **Batas persetujuan:** hanya berlaku untuk `acuan-tka-mat.md` versi 1.4; tidak otomatis menyetujui `master-blueprint-mat.md`, `ai-audit-reference-mat.md`, blueprint bab, implementasi LMS, atau versi dokumen berikutnya.
- **Penegasan keputusan Owner — 3 Januari 2027:** Owner menyetujui kerangka/benchmark desain waktu internal Matematika (Easy 60 detik, Medium 90 detik, Hard 120 detik) sebagai benchmark desain yang perlu dikalibrasi. Persetujuan ini bukan bukti bahwa kalibrasi empiris telah selesai atau bahwa angka tersebut telah tervalidasi pada populasi murid; status kalibrasi item tetap harus mengikuti evidence pilot dan protokol dokumen.
