# PROMPT AUDIT BAB 1.4 — OPERASI BILANGAN CACAH

## Dokumen target dan acuan wajib
Audit: `materi matematika/sd/materi-final/04-operasi-bilangan-cacah.md`.

Sebelum mulai, baca dokumen acuan utama terkini di branch `main`:
`materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
Prioritaskan §4, §6.1, §8, §18.1, §28, dan §30. Jangan meminta pengguna mengulang standar yang sudah ada.

Sumber primer:
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Portal resmi TKA SD dan contoh soal: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- CP Matematika Fase C, Kepka BSKAP 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf

Sumber materi awal: `materi matematika/rangkuman materi tka matematika SD.html`, bagian 1.4. Blob GitHub belum boleh dianggap identik dengan HTML mentah/orisinal.

## Mandat
Audit materi empat operasi bilangan cacah secara menyeluruh. Inti TKA mencakup penjumlahan, pengurangan, perkalian, dan pembagian bilangan cacah. Perkuat operasi kombinasi, interpretasi sisa, pemodelan konteks, dan pemeriksaan jawaban. Jangan memperluas bab ke operasi pecahan/desimal/negatif.

## Prosedur audit wajib
1. Baca acuan utama terlebih dahulu dan petakan setiap bagian terhadap §18.1.
2. Bedakan cakupan eksplisit TKA dari kedalaman CP Fase C. CP menyebut operasi bilangan cacah sampai 100.000, sedangkan angka maksimum TKA tidak boleh disimpulkan dari CP.
3. Audit semua definisi, notasi, algoritma, sifat operasi, contoh, latihan, kunci, satuan, dan interpretasi konteks.
4. Hitung ulang seluruh hasil secara independen. Periksa operasi gabungan, tanda kurung, urutan operasi, dan operasi setingkat dari kiri ke kanan.
5. Verifikasi sifat komutatif/asosiatif hanya untuk penjumlahan dan perkalian; jangan menerapkannya secara umum pada pengurangan/pembagian. Verifikasi distributif.
6. Audit pembagian bersisa dengan persamaan a=bq+r dan syarat 0≤r<b untuk pembagi positif.
7. Periksa keputusan interpretasi sisa: apakah diminta sisa, kelompok lengkap, jumlah wadah minimum, atau hasil pembagian sama rata? Jangan otomatis membulatkan.
8. Periksa representasi konkret, diagram kelompok, array perkalian, garis bilangan, dan algoritma simbolik; hubungkan representasi dan simbol.
9. Audit prasyarat, diagnostik, urutan CRA, naskah guru, worked examples, latihan terpandu, latihan mandiri, retrieval practice, miskonsepsi, dan remediasi.
10. Periksa soal kontekstual multioperasi: informasi diketahui/ditanya, model matematika, urutan operasi, satuan, dan interpretasi.
11. Cocokkan karakteristik soal resmi di portal. Contoh resmi harus diverifikasi dari portal asli dan diberi nomor/URL; jangan menyebut soal simulasi sebagai soal resmi.
12. Audit tiga level kognitif dan proses berpikir TKA. Level harus dipetakan per butir berdasarkan tuntutan, bukan label otomatis per topik.
13. Audit rentang angka: pisahkan batas resmi, CP Fase C, rentang desain sementara, dan pengayaan. Jangan mengklaim batas digit resmi tanpa dokumen yang menyatakannya.
14. Tinjau apakah penjelasan sesuai usia dan tidak mengandalkan kata kunci soal sebagai pengganti pemodelan.
15. Jangan mengklaim strategi paling cepat atau efektivitas tanpa uji setara pada siswa.

## Fokus khusus yang tidak boleh terlewat
- Bilangan cacah mencakup nol.
- Pembagian partitif (membagi jumlah kepada sejumlah penerima) berbeda dari pembagian kuotitif (menentukan banyak kelompok).
- Sisa pembagian harus lebih kecil daripada pembagi.
- Pada konteks barang/wadah, interpretasi sisa mengikuti pertanyaan.
- Operasi kombinasi: tanda kurung; kali/bagi sebelum tambah/kurang; operasi setingkat kiri ke kanan.
- Soal TKA resmi yang tersedia pada portal memuat konteks jumlah peserta × buku per siswa ÷ isi dus dan konteks panjang batang dipotong dengan sisa. Verifikasi ulang teks/kunci di portal sebelum menyebutnya.
- Setiap contoh harus punya jawaban antara, alasan, dan pemeriksaan.

## Hasil audit yang harus diterapkan
Edit langsung dokumen target, bukan membuat laporan audit terpisah. Tambahkan:
- status gerbang dan tanggal;
- peta cakupan;
- inventaris sumber HTML yang dapat diverifikasi;
- daftar semua butir yang dihitung ulang;
- koreksi matematika/editorial;
- hasil audit prasyarat, pedagogi, visual, asesmen;
- batas kompleksitas dengan label sumber;
- riwayat revisi dan blocker.

Status: LULUS AUDIT DESAIN / LULUS BERSYARAT / BELUM LULUS. “TERUJI PADA SISWA” hanya jika bukti uji nyata tersedia.

## Batas tindakan
Jangan mengubah HTML sumber, membuat branch baru, mengubah acuan global kecuali indeks/status yang didukung, membuat H5P, provisioning cloud, atau deployment. Gunakan branch `main`. Fetch ulang file sesudah perubahan untuk memverifikasi.

## Checklist
- [ ] §18.1 TKA dibaca dan diterapkan.
- [ ] Semua operasi dan urutan operasi benar.
- [ ] Pembagian bersisa dan interpretasi konteks benar.
- [ ] Sifat operasi dipakai dengan syarat tepat.
- [ ] Contoh, latihan, kunci, dan jawaban antara diverifikasi.
- [ ] CP tidak disalahartikan sebagai batas TKA.
- [ ] Sumber resmi, HTML internal, dan simulasi dibedakan.
- [ ] Visual dan aksesibilitas diperiksa.
- [ ] Status audit terpisah dari uji siswa.
- [ ] Dokumen target diverifikasi di main.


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