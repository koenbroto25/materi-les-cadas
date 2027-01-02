# PROMPT AUDIT SYNC ADDENDUM — 2 JANUARI 2027

**Cakupan:** seluruh 32 prompt audit Matematika pada folder `materi matematika/sd/prompt-audit/` (15 prompt) dan `materi matematika/smp/prompt-audit/` (17 prompt).

**Otoritas:** `master-blueprint-mat.md` v2.0 (APPROVED oleh Owner pada 2 Januari 2027), dibaca bersama `master-blueprint.md`, `acuan-tka-mat.md` v1.4, dan `ai-audit-reference-mat.md` versi terkini. Addendum ini menyelaraskan prompt lama; tidak menggantikan fokus matematika khusus tiap bab. Bila teks prompt lama bertentangan dengan kontrak di bawah, kontrak master yang disetujui dan addendum ini yang berlaku.

## 1. Urutan pedagogis dan pemetaan sesi wajib

Semua prompt audit bab Matematika wajib memeriksa urutan:

**Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru.**

Pemetaan operasional:
1. **Pahami:** orientasi/aktivasi singkat; bukan remediasi dan bukan pengganti pembelajaran inti.
2. **S00:** diagnostik prasyarat untuk seluruh siswa.
3. **SP1/SP2:** remediasi terarah hanya untuk gap kritis yang terbukti; bukan pengulangan wajib bagi semua siswa.
4. **Gerbang readiness PASS:** dilakukan setelah diagnosis dan remediasi yang relevan, sebelum Tiga Langkah Dasar di S01.
5. **S01:** pembelajaran inti; wajib diselesaikan semua siswa, termasuk siswa yang lolos pretest.
6. **S02-A:** validasi presisi teknik/proses dan jawaban.
7. **S02-B:** latihan kelancaran, kecepatan, dan manajemen waktu; **wajib ada pada setiap bab Matematika**, hanya dibuka setelah gerbang presisi S02-A terpenuhi.
8. **Transfer:** menguji penerapan pada soal/konteks baru dan harus dapat ditelusuri ke kompetensi.

Jangan mengubah urutan enam tahap utama. Jangan menempatkan strategi cepat sebelum penguasaan dasar dan gerbang presisi.

## 2. Kontrak evidence prasyarat

- Tandai `GAP_CONFIRMED` hanya bila evidence valid, dapat ditafsirkan, cukup, dan konvergen untuk Skill ID terkait.
- Jawaban kosong/tidak lengkap tidak otomatis membuktikan miskonsepsi.
- Evidence invalid, tidak cukup, atau saling bertentangan menghasilkan `NEEDS_REVIEW` dan probe alternatif; jangan otomatis PASS atau gagal.
- Probe alternatif mengubah representasi/konteks/cara elicitation tetapi tetap mengukur Skill ID yang sama.
- Jangan menetapkan ambang persentase universal tanpa dasar konstruk dan evidence.
- Setelah dua siklus dukungan tanpa kemajuan, hentikan pengulangan identik; gunakan representasi/probe alternatif dan sediakan hasil akhir yang jelas bagi siswa belajar mandiri (jeda/minta bantuan). Pisahkan keputusan pedagogis dari mekanisme routing LMS.

## 3. Timing Matematika

- `item_difficulty` menggunakan enum lowercase, termasuk `not_calibrated`; `calibration_status` adalah field terpisah sesuai protokol TKA.
- Bedakan `reviewed_not_piloted` dari `piloted`; jangan menyebut benchmark editorial sebagai hasil kalibrasi.
- Ritme agregat 150 detik per item adalah konteks paket TKA (75 menit/30 item), bukan batas keras setiap soal.
- Benchmark editorial 60/90/120 detik adalah titik awal internal, bukan waktu empiris yang sudah tervalidasi.
- Catat waktu aktual siswa hanya bila benar-benar diukur; pisahkan dari target/benchmark dan skor presisi.
- S02-B wajib di setiap bab, tetapi harus didahului S02-A. Jika presisi menurun, kembali ke latihan presisi relevan dan validasi ulang sebelum latihan waktu.

## 4. Format asesmen dan klaim

- Untuk belajar mandiri, gunakan bentuk yang dapat dinilai otomatis (PG, PGK-MCMA, atau PGK kategori) sesuai kontrak item; uraian bebas hanya untuk pengajaran langsung ketika guru dapat menilai.
- Audit soal, opsi, kunci, rubrik, normalisasi jawaban, satuan, pembulatan, dan ketunggalan jawaban sebagai satu kontrak.
- Pisahkan status valid matematis, kelayakan desain, independent review, approval Owner, produksi aset, runtime/LMS, dan efektivitas empiris.
- Jangan mengklaim uji murid, pilot, efektivitas, kalibrasi, runtime, atau acceptance independen tanpa evidence spesifik.
- Audit dan revisi penulis hanya berstatus AUTHOR-ADDRESSED sampai closure independen dibuktikan.

## 5. Instruksi penerapan untuk auditor

Saat menjalankan salah satu dari 32 prompt:
1. Baca addendum ini dan versi aktual master/audit/acuan yang disebut di atas.
2. Terapkan ketentuan universal ini bersama fokus bab pada prompt yang sedang dijalankan.
3. Periksa apakah materi final dan blueprint bab benar-benar menerapkan kontrak; keberadaan kalimat/ceklist saja bukan bukti implementasi.
4. Catat temuan per file, per Skill ID/item, status, bukti, perubahan, dan SHA.
5. Jangan mengubah atau menandai PASS pada prompt/materi yang tidak diperiksa.

**Status addendum:** kontrak sinkronisasi dokumen. Ini bukan laporan bahwa seluruh 32 prompt atau 32 materi telah diaudit ulang, bukan acceptance seluruh repository, dan bukan otorisasi produksi aset/runtime.
