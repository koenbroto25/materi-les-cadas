# PROMPT AUDIT BAB 1.2 — PERBANDINGAN DAN PENGURUTAN PECAHAN

## Konteks dan sumber wajib
Audit dokumen:
`materi matematika/sd/materi-final/02-perbandingan-dan-pengurutan-pecahan.md`

Baca lebih dahulu dokumen acuan utama:
`materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
Prioritas: §4, §6.1, §18.1, §28, dan §30. Ikuti versi terkini pada branch `main`.

Sumber resmi:
- https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf

Sumber awal:
`materi matematika/rangkuman materi tka matematika SD.html`, bagian 1.2. Judul daftar navigasi dan isi dapat berbeda. Verifikasi apa yang benar-benar tersedia; jangan mengklaim kesetaraan dengan file HTML mentah jika tidak tersedia.

## Mandat audit
Audit kesesuaian bab dengan cakupan inti **perbandingan dan pengurutan bilangan pecahan**. Tujuan utamanya adalah membangun alasan matematis dan kemampuan memilih strategi, bukan sekadar menghafal kali silang.

## Langkah audit wajib
1. Baca acuan utama dan ikuti hierarki sumbernya.
2. Klasifikasikan materi menjadi inti TKA eksplisit, prasyarat/pendukung, pengayaan, atau di luar cakupan.
3. Jangan membuat batas angka resmi, rentang penyebut, atau target waktu yang tidak dinyatakan sumber.
4. Verifikasi semua ketaksamaan, pecahan senilai, konversi, urutan, dan jawaban dengan hitung independen.
5. Pastikan penyebut positif/tidak nol untuk strategi yang digunakan; nyatakan asumsi pecahan positif bila membahas “pembilang sama, penyebut lebih kecil berarti nilai lebih besar”.
6. Periksa strategi penyebut sama, pembilang sama, pecahan acuan, garis bilangan, dan perkalian silang. Jelaskan kapan masing-masing cocok.
7. Jika menggunakan perkalian silang, pastikan aturan benar: untuk penyebut positif, bandingkan a×d dan c×b untuk a/b versus c/d. Jelaskan kaitannya dengan penyebut sama agar tidak menjadi mantra hafalan.
8. Periksa setiap contoh dan latihan, termasuk langkah antara, pembalikan tanda, urutan naik/turun, dan pemeriksaan kewajaran.
9. Periksa representasi visual: panjang keseluruhan sama, partisi sama besar, label jelas, skala garis bilangan konsisten.
10. Audit tujuan, diagnostik prasyarat, naskah guru, contoh terbimbing, miskonsepsi, remediasi, latihan, kunci, dan kriteria mastery.
11. Petakan indikator ke kompetensi TKA dan tiga level kognitif resmi: Pengetahuan dan Pemahaman, Aplikasi, Penalaran. Hindari klaim bahwa tiap indikator hanya punya satu level.
12. Bedakan soal resmi yang benar-benar bersumber dari pemerintah dari contoh adaptasi atau simulasi Les Cadas.
13. Jangan membuat klaim efisiensi atau efektivitas tanpa perbandingan/pilot nyata.

## Fokus khusus
- Jangan mengajarkan “penyebut lebih besar berarti pecahan lebih besar”; gunakan model keseluruhan yang sama.
- Jangan mengajarkan “pembilang lebih besar selalu berarti pecahan lebih besar”.
- Ajarkan alasan sebelum algoritma ringkas.
- Pastikan urutan tiga atau lebih pecahan benar dan strategi dapat diperiksa.
- Untuk desimal berulang, hindari pembulatan yang dapat mengubah hasil perbandingan; gunakan pecahan eksak jika perlu.
- Jika soal konteks menggunakan “lebih dekat ke 1/lebih besar”, definisikan apa yang dibandingkan dan periksa jaraknya secara benar.

## Keluaran yang harus diterapkan
Perbarui dokumen bab yang sama. Tambahkan status audit, temuan, peta cakupan, verifikasi independen semua hitungan, perbaikan penjelasan, daftar kebutuhan visual, dan blocker. Pertahankan satu dokumen final per bab; jangan membuat laporan audit terpisah.

Status harus membedakan:
- **LULUS AUDIT DESAIN**
- **LULUS BERSYARAT**
- **BELUM LULUS**
- **TERUJI PADA SISWA** (hanya jika ada bukti uji siswa nyata)

## Batas tindakan
- Jangan mengubah HTML sumber.
- Jangan memperluas standar global atau mengubah acuan utama kecuali pembaruan indeks/status yang didukung hasil audit.
- Jangan membuat branch selain `main`.
- Jangan deploy, provision cloud, atau membuat H5P.
- Verifikasi kembali semua perubahan melalui fetch GitHub.

## Checklist akhir
- [ ] Acuan utama dibaca.
- [ ] Seluruh perbandingan dan urutan dihitung ulang.
- [ ] Strategi diajarkan dengan alasan dan syarat yang benar.
- [ ] Tidak ada visual ambigu atau klaim sumber palsu.
- [ ] Materi inti tidak melebar.
- [ ] Semua kunci dan pembahasan cocok.
- [ ] Status desain dan uji siswa dipisahkan.
- [ ] Dokumen bab terverifikasi pada `main`.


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