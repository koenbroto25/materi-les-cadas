# PROMPT AUDIT BAB 1.1 — PECAHAN SENILAI

> Gunakan dokumen ini sebagai instruksi kerja audit. Jangan mengubah standar global atau memperluas cakupan TKA berdasarkan asumsi.

## Konteks dan sumber wajib
Anda bertugas mengaudit dokumen:
`materi matematika/sd/materi-final/01-pecahan-senilai.md`

Sebelum mengaudit, baca utuh dokumen acuan utama:
`materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
Utamakan §4 (Audit cakupan materi SD), §6.1 (temuan konkret SD), §18 (matriks cakupan), §28 (protokol audit), dan §30 (standar kelayakan dokumen bab). Jika isi acuan utama berubah, ikuti versi branch `main) yang paling baru.

Sumber pembanding:
- Portal resmi TKA SD: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Materi awal repo: `materi matematika/rangkuman materi tka matematika SD.html`, bagian 1.1. Jangan menganggap blob repo pasti identik dengan file HTML mentah/orisinal; jika file mentah tidak tersedia, catat keterbatasan provenance.

## Mandat audit
Audit bab 1.1 secara matematis, pedagogis, cakupan, dan kelengkapan dokumen. Pertahankan topik inti: **pecahan senilai menggunakan gambar dan simbol matematika**. Jangan menggeser bab ini menjadi operasi pecahan umum atau topik SMP.

## Langkah audit wajib
1. **Baca acuan utama terlebih dahulu.** Jangan meminta pengguna mengulang standar yang sudah tercantum di sana.
2. **Audit cakupan.** Klasifikasikan setiap subtopik sebagai inti TKA eksplisit, prasyarat/pendukung, pengayaan, atau di luar cakupan. Jangan mengarang batas angka resmi yang tidak ditetapkan sumber.
3. **Audit provenance.** Bedakan isi sumber HTML yang dapat diverifikasi, materi baru, adaptasi, dan contoh simulasi Les Cadas. Jangan mengklaim audit HTML mentah jika yang tersedia hanya blob repo.
4. **Audit matematika.** Periksa setiap definisi, notasi, persamaan, langkah, contoh, latihan, kunci, dan pembahasan. Hitung ulang secara independen. Periksa syarat penyebut tidak nol dan faktor pengali/pembagi tidak nol. Pastikan pembilang dan penyebut dikenai operasi yang sama.
5. **Audit representasi.** Pastikan model gambar/batang menggunakan keseluruhan yang sama ukuran, bagian sama besar, dan jumlah bagian yang diarsir tepat. Garis bilangan harus menempatkan pecahan senilai pada titik yang sama. Tandai gambar yang belum tersedia atau ambigu.
6. **Audit pedagogi.** Periksa tujuan terukur, prasyarat, diagnostik, urutan konkret–visual–simbolik, naskah guru, contoh terbimbing, miskonsepsi, remediasi, latihan, dan mastery check.
7. **Audit solusi.** Setiap contoh harus memuat pemahaman masalah, strategi dan alasan, langkah tanpa lompatan, hasil antara, jawaban akhir, dan pemeriksaan independen.
8. **Audit efisiensi.** Jangan menyebut metode “lebih cepat” tanpa pembandingan yang sah. Bedakan langkah inti dan langkah yang mungkin dipersingkat setelah murid lancar.
9. **Audit asesmen.** Cocokkan indikator dengan kompetensi TKA dan level kognitif resmi (Pengetahuan dan Pemahaman, Aplikasi, Penalaran). Bentuk soal dan stimulus harus sesuai. Jangan menyatakan contoh buatan sebagai soal resmi.
10. **Audit kualitas bahasa dan aksesibilitas.** Gunakan bahasa Indonesia SD yang jelas, konsisten, tidak menyesatkan, dan tidak mengandalkan analogi yang merusak konsep.
11. **Audit gerbang.** Bedakan LULUS AUDIT DESAIN dari TERUJI PADA SISWA. Jangan menyatakan efektivitas atau target waktu sebagai terbukti tanpa uji.

## Fokus khusus bab 1.1
- Pastikan konsep “nilai yang sama” dijelaskan, bukan hanya prosedur kali/bagi.
- Bandingkan representasi 1/2 = 2/4 = 4/8 dengan keseluruhan sama.
- Periksa bahwa perkalian/pembagian pembilang dan penyebut menggunakan bilangan yang sama dan bukan nol.
- Pastikan penyederhanaan menghasilkan bentuk paling sederhana bila itu diminta.
- Periksa bahwa cara kali silang (jika ada) hanya alat verifikasi/alternatif yang dijelaskan, bukan pengganti model konseptual.
- Hindari klaim bahwa pecahan senilai ditentukan oleh tampilan angka semata.

## Keluaran yang harus diterapkan
Edit langsung dokumen bab yang sama dengan mempertahankan riwayat singkat revisi. Tambahkan/benahi:
- status dan ringkasan temuan,
- peta cakupan,
- hasil verifikasi matematika,
- koreksi pedagogis,
- daftar visual yang wajib dibuat/diverifikasi,
- kisi-kisi dan kunci yang telah dicek,
- daftar blocker yang belum dapat diselesaikan.

Gunakan status:
- **LULUS AUDIT DESAIN** hanya jika semua pemeriksaan desain wajib lolos.
- **LULUS BERSYARAT** jika ada blocker non-kritis yang dinyatakan jelas.
- **BELUM LULUS** jika ada kesalahan matematika, cakupan, atau pedagogi kritis.
- **TERUJI PADA SISWA** hanya setelah ada bukti uji nyata; jangan menyamakan dengan lulus audit desain.

## Batas tindakan
- Jangan mengubah dokumen acuan utama kecuali memperbarui indeks/status bab sesuai hasil nyata.
- Jangan membuat laporan audit bab terpisah; hasil audit harus menyatu ke dokumen bab.
- Jangan mengubah file HTML sumber.
- Jangan membuat branch baru; gunakan `main` saja.
- Jangan melakukan deployment, provisioning cloud, atau membuat H5P.
- Jangan mengklaim perubahan berhasil sebelum memverifikasi file hasil fetch kembali dari GitHub.

## Checklist akhir
- [ ] Acuan utama dibaca dan standar §28/§30 diterapkan.
- [ ] Cakupan eksplisit TKA tidak melebar.
- [ ] Semua operasi dan jawaban dihitung ulang.
- [ ] Representasi visual benar dan tidak ambigu.
- [ ] Tujuan, prasyarat, penjelasan, contoh, latihan, dan remediasi lengkap.
- [ ] Sumber resmi, sumber awal, dan materi baru dibedakan.
- [ ] Status audit dan status uji siswa dipisahkan.
- [ ] Dokumen bab diverifikasi kembali di branch `main`.


## Addendum wajib — standar acuan terbaru §30.12
Audit wajib menjawab delapan pertanyaan secara eksplisit:
1. **Acuan:** verifikasi Kerangka TKA (Perka BSKAP 047/H/AN/2025 dan portal SD), CP Matematika Fase C (Kepka BSKAP 046/H/KR/2025), Panduan Mata Pelajaran Matematika 2025, serta referensi konsep/pedagogi yang relevan. Catat bagian, fungsi sumber, URL, tanggal pemeriksaan; pisahkan normatif dan pedagogi.
2. **Provenance HTML:** cocokkan file sumber SD, subbab ini, nomor soal, contoh, tips, rumus, visual. Gunakan status DIPERTAHANKAN/DIREVISI/DIKEMBANGKAN/DIPINDAHKAN/TIDAK DIGUNAKAN/BLOCKED. Jangan mengarang nomor atau menganggap hasil ekstraksi repo identik dengan raw HTML asli.
3. **Penyelesaian:** hitung ulang setiap contoh, latihan, opsi, dan kunci; tulis informasi → model → strategi/operasi → setiap langkah dan alasan → satuan/interpretasi → pemeriksaan.
4. **Prasyarat:** validasi keterampilan prasyarat, urutan antar bab, dan diagnostik.
5. **Penjelasan guru:** pastikan dapat langsung diucapkan; cek representasi konkret/visual/simbolik, pertanyaan pemandu, contoh kerja, miskonsepsi dan respons guru.
6. **Batas soal:** matriks terpisah untuk batas resmi TKA, CP/kurikulum, dan batas desain internal. Jika batas digit/penyebut/jumlah operasi tidak dinyatakan resmi, tulis “tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa”. Usulan internal wajib beralasan dan berlabel.
7. **Cara cepat:** bukti/dasar, syarat, contoh valid, kondisi gagal/kurang efisien, alternatif konseptual, dan cek jawaban; cari kontra-contoh.
8. **Efektivitas:** tanpa pilot tulis BELUM DIUJI PADA SISWA. Rencanakan pengukuran waktu, akurasi, pola kesalahan, pemahaman (alasan/representasi), retensi bila diukur, transfer ke konteks baru; catat peserta, instrumen, kondisi, dan keterbatasan.

### Sumber tambahan untuk dinilai
- Panduan Mata Pelajaran Matematika 2025: https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf (panduan implementasi/pedagogi, bukan pengganti kerangka TKA).
- IES/WWC, Developing Effective Fractions Instruction K–8 (2010): https://ies.ed.gov/ncee/WWC/PracticeGuide/15/Published (khusus pecahan, garis bilangan, alasan prosedur).
- EEF, Improving Mathematics in Key Stages 2 and 3: https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/Maths-ks-2-3 (asesmen, representasi, worked examples, problem solving).

### Keluaran dan batas tindakan
Edit dokumen materi target yang sama; buat matriks PASS/PARTIAL/FAIL/BLOCKED dengan bukti dan tindakan. Jangan buat laporan audit terpisah. Jangan naikkan status ke LULUS AUDIT DESAIN sebelum gap kritis selesai. Efektivitas boleh NOT TESTED dengan protokol tersedia. HTML tidak diubah; hanya branch main; tidak membuat H5P, cloud provisioning, atau deployment. Fetch ulang setelah edit.