# PROMPT AUDIT BAB 1.3 — RELASI BENTUK PECAHAN

## Konteks dan sumber wajib
Audit dokumen:
`materi matematika/sd/materi-final/03-relasi-bentuk-pecahan.md`

Sebelum bekerja, baca dokumen acuan utama:
`materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
Prioritaskan §4, §6.1, §18.1, §28, dan §30. Gunakan versi terbaru pada branch `main`.

Sumber resmi:
- Portal TKA SD: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf

Sumber awal:
`materi matematika/rangkuman materi tka matematika SD.html`, bagian 1.3. Jangan menganggap salinan HTML repo identik dengan HTML mentah/orisinal tanpa verifikasi.

## Mandat audit
Audit bab yang menghubungkan tiga representasi yang disebut eksplisit dalam kerangka: **pecahan sederhana, desimal, dan persen**. Pastikan hubungan nilai menjadi pusat pembelajaran.

## Langkah audit wajib
1. Baca acuan utama terlebih dahulu dan ikuti hierarki sumber.
2. Klasifikasikan pecahan sederhana, desimal, dan persen sebagai inti TKA eksplisit. Klasifikasikan pecahan campuran/tak wajar atau bentuk lanjutan lain secara hati-hati sebagai pendukung/pengayaan kecuali sumber resmi secara eksplisit memasukkannya.
3. Jangan mengarang batas penyebut, jumlah digit desimal, atau batas persentase resmi.
4. Verifikasi semua konversi pecahan ↔ desimal ↔ persen secara independen. Periksa koma desimal, faktor 10/100, tanda persen, penyederhanaan, dan pembulatan.
5. Bedakan nilai desimal eksak dan pendekatan. Jika pecahan menghasilkan desimal berulang, nyatakan dengan benar; jangan menyajikan pembulatan seolah-olah sama persis.
6. Periksa penjelasan bahwa persen berarti per seratus. Pastikan 0,5 = 50% sedangkan 0,5% = 0,005; jangan mencampur keduanya.
7. Audit model visual: petak 10×10, batang, garis bilangan, dan tabel nilai tempat harus merepresentasikan nilai yang sama serta diberi label.
8. Periksa peran pecahan campuran. Jangan mengulang definisi keliru “dipakai kalau pembilang lebih besar dari penyebut” tanpa menjelaskan pecahan tak wajar, nilai, dan kesetaraan representasi.
9. Audit tujuan, prasyarat, diagnostik, penjelasan guru, contoh langkah demi langkah, hasil antara, pemeriksaan, miskonsepsi, remediasi, latihan, kunci, dan kriteria mastery.
10. Petakan indikator ke kompetensi dan tiga level kognitif TKA resmi. Jangan memaksakan satu level tetap pada setiap subtopik.
11. Bedakan butir resmi, adaptasi, dan simulasi buatan. Jangan menyatakan soal buatan sebagai soal resmi.
12. Jangan mengklaim hasil pembelajaran efektif atau target waktu teruji tanpa data pilot siswa.

## Fokus khusus
- Uji secara rinci konversi seperti 3/4 = 0,75 = 75%, 2/5 = 0,4 = 40%, dan 3/8 = 0,375 = 37,5%.
- Periksa contoh persen lebih dari 100% jika dipertahankan; beri label sebagai perluasan/pengayaan dan pastikan 125% = 1,25 = 125/100 = 5/4 = 1 1/4.
- Pastikan “persen” tidak diperlakukan sebagai simbol yang sekadar ditempelkan setelah mengalikan angka.
- Periksa bahasa tentang desimal: 0,25 dibaca dua puluh lima perseratus, bukan dua puluh lima persepuluh.
- Jika menggunakan konteks diskon, bagian, atau hasil survei, pastikan keseluruhan/total acuannya jelas.

## Keluaran yang harus diterapkan
Perbarui dokumen bab yang sama dengan status, temuan, klasifikasi cakupan, hasil cek ulang seluruh konversi, perbaikan konsep, daftar kebutuhan visual, serta blocker yang masih ada. Tidak perlu membuat laporan audit bab terpisah.

Status wajib membedakan:
- **LULUS AUDIT DESAIN**: seluruh gerbang desain lolos.
- **LULUS BERSYARAT**: hanya blocker non-kritis yang tersisa dan disebutkan.
- **BELUM LULUS**: masih ada masalah kritis matematika/cakupan/pedagogi.
- **TERUJI PADA SISWA**: hanya jika bukti uji siswa tersedia; jangan mengklaim berdasarkan penilaian model.

## Batas tindakan
- Jangan mengubah file HTML sumber.
- Jangan mengubah acuan utama selain pembaruan indeks/status yang benar-benar didukung audit.
- Gunakan branch `main` saja.
- Jangan melakukan deployment, cloud provisioning, atau membuat H5P.
- Verifikasi hasil edit melalui fetch kembali dari GitHub.

## Checklist akhir
- [ ] Acuan utama dibaca.
- [ ] Tiga representasi inti dipertahankan.
- [ ] Semua konversi dihitung ulang dan diperiksa.
- [ ] Desimal berulang/pendekatan ditangani benar.
- [ ] Pecahan campuran diklasifikasikan dengan tepat.
- [ ] Kebutuhan visual dicatat.
- [ ] Kunci dan penjelasan konsisten.
- [ ] Status audit tidak disamakan dengan uji siswa.
- [ ] File hasil diverifikasi di branch `main`.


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