# PROMPT AUDIT BAB 1.5 — OPERASI BILANGAN PECAHAN

## Dokumen target dan acuan wajib
Audit: `materi matematika/sd/materi-final/05-operasi-bilangan-pecahan.md`.

Baca dahulu dokumen acuan utama terkini:
`materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
Prioritaskan §4.1, §6.1, §8, §18.1, §28, dan §30.

Sumber primer:
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Portal TKA SD: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- CP Fase C, Kepka BSKAP 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf

Sumber internal: `materi matematika/rangkuman materi tka matematika SD.html`, subbab 1.5. File yang tersedia di GitHub belum terverifikasi sebagai HTML mentah/orisinal.

## Mandat dan batas inti yang tidak boleh dilanggar
Audit operasi pecahan sesuai cakupan eksplisit TKA SD:
- penjumlahan pecahan;
- pengurangan pecahan;
- perkalian pecahan dengan bilangan asli;
- pembagian pecahan dengan bilangan asli.

Jangan memasukkan pecahan × pecahan atau pecahan ÷ pecahan ke materi inti. Jika dibahas sebagai pengayaan, pisahkan secara tegas, jelaskan bukan contoh kompetensi eksplisit TKA SD, dan jangan menambahkannya tanpa keputusan pemilik materi.

## Prosedur audit
1. Baca acuan utama dan cocokkan dengan matriks §18.1.
2. Klasifikasikan inti TKA, prasyarat, pendukung, pengayaan, dan di luar cakupan.
3. Audit definisi pecahan, pembilang, penyebut, pecahan senilai, satu keseluruhan, dan ukuran bagian.
4. Hitung ulang setiap operasi, konversi pecahan senilai, penyederhanaan, latihan, dan kunci.
5. Untuk tambah/kurang, pastikan penyebut disamakan melalui pecahan senilai; jangan pernah menjumlahkan atau mengurangkan penyebut secara langsung.
6. Untuk kali pecahan × bilangan asli, periksa makna penjumlahan berulang dan aturan simbolik; urutan faktor boleh dipertukarkan hanya dengan menjelaskan sifat komutatif perkalian.
7. Untuk bagi pecahan ÷ bilangan asli positif, pastikan model pembagian menjadi n bagian sama besar dan hubungan (a/b)÷n=a/(bn). Pembagian oleh nol tidak terdefinisi.
8. Periksa hasil lebih dari satu, pecahan tak wajar, dan pecahan campuran tanpa salah menyatakan cakupan. Gunakan garis bilangan atau model ukuran untuk interpretasi.
9. Periksa representasi konkret/visual/simbolik: pita pecahan, area, garis bilangan, dan partisi yang sama besar.
10. Audit semua worked example menurut format §30.7: pemahaman, strategi, tindakan, alasan, hasil antara, cek, interpretasi.
11. Audit diagnostik prasyarat, naskah guru, latihan bertahap, error analysis, remediasi, retrieval practice, dan evaluasi mastery.
12. Petakan butir ke Pengetahuan dan Pemahaman, Aplikasi, atau Penalaran berdasarkan tuntutan sebenarnya.
13. Periksa contoh resmi TKA jika dipakai. Ekstraksi yang menampilkan placeholder Image tidak cukup untuk merekonstruksi soal; periksa visual asli atau jangan reproduksi.
14. Pisahkan batas resmi, CP Fase C, rentang desain latihan, dan pengayaan. Tidak ada batas digit universal yang boleh dikarang.
15. Jangan membuat klaim kecepatan/efektivitas tanpa uji siswa.

## Fokus khusus
- Koreksi contoh HTML lama 2/5 × 3/4 dan 3/4 ÷ 1/2: keduanya benar secara matematika tetapi tidak boleh menjadi contoh inti eksplisit bab ini.
- Pertahankan dan periksa 1/3 + 1/4 = 7/12.
- Tambahkan contoh pengurangan pecahan yang belum memadai di HTML awal.
- Ajarkan 3 × 2/5 sebagai tiga kelompok 2/5; ajarkan 3/4 ÷ 2 sebagai membagi 3/4 menjadi dua bagian sama besar.
- Periksa kasus penyebut sama dan berbeda, hasil yang perlu disederhanakan, serta hasil pecahan tak wajar.
- Hindari frasa “balik pecahan pembagi” sebagai aturan umum pada bab inti ini, karena pembagi yang dimaksud adalah bilangan asli, bukan pecahan.
- Jelaskan bahwa operasi kali/bagi dengan bilangan asli tidak menggunakan aturan yang sama seperti tambah/kurang.

## Keluaran audit
Perbarui dokumen materi target yang sama. Sertakan status gerbang, peta cakupan, inventaris sumber, hasil verifikasi setiap hitungan, revisi pedagogis, kebutuhan visual, kisi-kisi, kunci, remediasi, batas kompleksitas, dan riwayat perubahan. Jangan buat laporan audit terpisah.

Status: LULUS AUDIT DESAIN / LULUS BERSYARAT / BELUM LULUS. Status TERUJI PADA SISWA hanya berdasarkan data uji nyata.

## Batas tindakan
Jangan mengubah HTML, membuat branch lain, mengubah acuan utama selain indeks/status yang didukung, membuat H5P, melakukan cloud provisioning atau deployment. Gunakan main. Fetch ulang hasil edit untuk verifikasi.

## Checklist
- [ ] Batas operasi pecahan TKA diikuti.
- [ ] Operasi pecahan × pecahan dan ÷ pecahan tidak masuk inti.
- [ ] Semua operasi dan penyederhanaan benar.
- [ ] Model pecahan dan penjelasan konsep tepat.
- [ ] Contoh pengurangan dan pembagian pecahan dengan bilangan asli lengkap.
- [ ] Kunci, jawaban antara, dan satuan diperiksa.
- [ ] Sumber resmi/CP/HTML/simulasi dibedakan.
- [ ] Status audit dan uji siswa dipisahkan.
- [ ] File diverifikasi di branch main.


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