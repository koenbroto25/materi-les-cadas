# MATERIAL PRODUCTION READINESS — 2 JANUARI 2027

## 1. Keputusan operasional

**Produksi materi Matematika baru dapat dimulai** dengan menggunakan:
- `master-blueprint-mat.md` v2.0 — APPROVED oleh Owner pada 2 Januari 2027;
- `PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md` — kontrak bersama 32 prompt;
- `acuan-tka-mat.md` v1.4 — profil dan item contract TKA;
- `ai-audit-reference-mat.md` — prosedur audit domain;
- `master-blueprint.md` dan `ai-audit-reference.md` untuk ketentuan universal yang relevan.

**Jangan memperlakukan seluruh 32 materi lama sebagai sudah memenuhi Master Matematika v2.0.** Audit desain historis dan status lulus yang tertulis di file tetap menjadi bukti sesuai ruang lingkup/tanggalnya, tetapi belum membuktikan penerapan kontrak baru S02-A/S02-B.

## 2. Hasil pemeriksaan 32 materi final

Pemeriksaan dilakukan pada 15 file SD dan 17 file SMP di `main`. Pada 32/32 file yang diperiksa:
- terdapat pembahasan/section lama seperti Gerbang PASS atau Tiga Langkah Cepat/Strategi Cepat;
- tidak ditemukan label eksplisit `S02-A` maupun `S02-B`;
- karena itu, keberadaan bagian “Tiga Langkah Cepat” **tidak boleh dianggap otomatis setara** dengan kontrak S02-B v2.0.

### Inventaris SD — 15 bab

| ID | Materi | Status historis yang tercatat | S02-A/B v2.0 |
|---|---|---|---|
| SD 1.1 | Pecahan Senilai | LULUS AUDIT DESAIN NASKAH MATERI | BELUM DIVERIFIKASI |
| SD 1.2 | Perbandingan dan Pengurutan Pecahan | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 1.3 | Relasi Bentuk Pecahan | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 1.4 | Operasi Bilangan Cacah | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SD 1.5 | Operasi Bilangan Pecahan | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SD 1.6 | KPK, FPB, dan Faktor | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SD 2.1 | Bangun Datar | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 2.2 | Bangun Ruang dan Visualisasi | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 2.3 | Satuan Panjang | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 2.4 | Satuan Volume dan Berat | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 2.5 | Waktu dan Kecepatan | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SD 2.6 | Keliling, Luas, dan Volume | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SD 2.7 | Sudut dan Penaksiran | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SD 3.1 | Penyajian Data | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SD 3.2 | Interpretasi Data | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |

### Inventaris SMP — 17 bab

| ID | Materi | Status historis yang tercatat | S02-A/B v2.0 |
|---|---|---|---|
| SMP 1.1 | Sifat Bilangan | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 1.2 | Estimasi | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 1.3 | Rasio | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 2.4 | Bentuk Aljabar | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 2.1 | Persamaan Linear Satu Variabel | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SMP 2.2 | Pertidaksamaan Linear Satu Variabel | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 2.3 | Sistem Persamaan Linear Dua Variabel | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 2.5 | Fungsi | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 2.6 | Barisan dan Deret | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 3.1 | Sudut | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 3.2 | Teorema Pythagoras | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 3.3 | Kekongruenan dan Kesebangunan | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 3.4 | Jaring-Jaring Bangun Ruang | LULUS AUDIT DESAIN + AUDIT MATEMATIKA INTERNAL | BELUM DIVERIFIKASI |
| SMP 3.5 | Transformasi Geometri | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 3.6 | Luas dan Volume Bangun Ruang | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 4.1 | Statistika/Pengolahan Data | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |
| SMP 4.2 | Peluang | LULUS AUDIT DESAIN | BELUM DIVERIFIKASI |

**Catatan:** status historis pada tabel adalah transkripsi ringkas status yang ditemukan di awal masing-masing file; bukan re-audit penuh pada sesi ini. Pada beberapa file SMP terdapat catatan acceptance item-level dengan pemeriksaan terarah/partial. Ledger 385 latihan juga belum memiliki strict key-blinded evidence.

## 3. Syarat migrasi setiap materi lama ke v2.0

Setiap bab harus ditinjau dan diperbarui dengan bukti berikut sebelum diberi label “v2.0 conformant”:
1. Pemetaan Pahami → S00 → SP (jika gap terbukti) → readiness PASS → S01.
2. S01 wajib diselesaikan semua siswa, termasuk yang lolos pretest.
3. **S02-A A1–A5**: diagnosis teknik/kesalahan; terbimbing; mandiri; variasi/transfer; validasi presisi dengan item baru.
4. **S02-B B1–B3**: kelancaran dengan tekanan minimal; benchmark waktu sesuai status kalibrasi; latihan campuran/paket dan manajemen waktu.
5. Bukti presisi teknik/proses dan jawaban dicatat terpisah dari waktu; kriteria per Skill ID.
6. Aturan stop/return ke S02-A bila presisi turun, diikuti validasi ulang.
7. Item contract per soal: difficulty, calibration status, target time, evidence, format, kunci/rubrik, Skill ID dan sesi.
8. Tidak ada klaim waktu empiris tanpa data pilot; 60/90/120 detik tetap benchmark editorial awal, dan 150 detik tetap konteks rata-rata paket.

## 4. Pekerjaan lintas materi yang masih terbuka

- **P0-SCR-10:** traceability setiap klaim TKA/CP/pengayaan ke sumber resmi per subbagian dan per butir.
- **P0-SCR-11:** sweep global notasi, simbol, satuan, indeks, desimal/pemisah ribuan, dan pembulatan.
- **385 latihan SMP:** worksheet key-hidden dan perhitungan independen per item belum tersedia; strict blind acceptance NOT CERTIFIED.
- **Cross-audit CA-001–CA-008 / §23.2:** tetap terbuka sampai semua gerbang memiliki bukti dan fetch pascaperubahan.
- **Independent review:** harus dibedakan dari audit penulis, keputusan Owner, dan uji empiris.
- **Universal master/audit approval:** Master Universal v2.9 dan Audit Universal v1.6 belum memiliki approval eksplisit yang tercatat dalam register ini.

## 5. Urutan kerja paling cepat

1. Mulai materi baru atau satu bab prioritas baru menggunakan standar v2.0 + addendum ini; jangan menunggu semua legacy audit ditutup.
2. Untuk materi lama, lakukan migrasi S02-A/S02-B per bab dengan urutan SD/SMP yang ditetapkan Owner; jangan sekadar mengganti judul section.
3. Jalankan P0-SCR-10 dan P0-SCR-11 sebagai audit lintas bab paralel, dengan temuan dan bukti per file.
4. Bangun worksheet key-hidden 385 item dan hitung ulang per item sebelum membuka kunci.
5. Tutup CA dan §23.2 hanya setelah seluruh bukti, catatan bab, SHA, dan fetch ulang tersedia.
6. Update register dan sync report setelah setiap batch kerja.

## 6. Definisi siap produksi

- **READY TO AUTHOR:** standar, prompt, sumber, dan kontrak audit aktif tersedia. Status ini telah tercapai untuk materi Matematika baru.
- **READY FOR CONTENT ACCEPTANCE:** materi baru/lama telah melewati audit konten dan matematika dengan bukti per item.
- **V2.0 CONFORMANT:** pemetaan S00/SP/S01, S02-A, S02-B, transfer, timing dan evidence diterapkan serta diverifikasi pada bab.
- **CROSS-AUDIT CLOSED:** seluruh gerbang §12/§23 dan P0-SCR-10/11 ditutup dengan bukti.
- **PRODUCTION/RUNTIME ACCEPTED:** hanya setelah tahap produksi dan pengujian runtime di repository/lingkungan yang berwenang; bukan status yang dapat diberikan oleh repository materi.

**Kesimpulan:** standar authoring untuk materi Matematika baru telah siap digunakan. Legacy 32 bab belum boleh diklaim seluruhnya conformant v2.0; migrasi S02-A/S02-B dan closure cross-audit masih menjadi pekerjaan terpisah.
