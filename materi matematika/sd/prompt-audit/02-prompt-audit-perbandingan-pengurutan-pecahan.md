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
