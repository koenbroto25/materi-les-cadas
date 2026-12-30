# PROMPT AUDIT BAB 1.6 — KPK, FPB, DAN FAKTOR

## Dokumen target dan acuan wajib
Audit: `materi matematika/sd/materi-final/06-kpk-fpb-dan-faktor.md`.

Baca lebih dahulu acuan utama terkini:
`materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`
Prioritaskan §4, §6.1, §8, §18.1, §28, dan §30.

Sumber resmi:
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Portal TKA SD dan contoh resmi: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- CP Matematika Fase C, Kepka BSKAP 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf

Sumber internal: `materi matematika/rangkuman materi tka matematika SD.html`, subbab 1.6. Blob GitHub bukan bukti bahwa HTML mentah/orisinal telah diverifikasi.

## Mandat
Audit faktor, kelipatan, KPK, dan FPB bilangan asli. Fokus pada pemahaman makna, pemilihan model yang tepat, dan interpretasi hasil dalam konteks. Jangan menjadikan kata kunci cerita sebagai satu-satunya penentu KPK atau FPB.

## Prosedur audit wajib
1. Baca acuan utama; cocokkan cakupan dengan §18.1.
2. Bedakan inti TKA eksplisit dari prasyarat/pengayaan. Faktorisasi prima boleh menjadi metode pendukung, tetapi jangan menambahkan batas angka resmi yang tidak dinyatakan.
3. Periksa definisi faktor, kelipatan, faktor persekutuan, kelipatan persekutuan, FPB, KPK, dan bilangan prima.
4. Hitung ulang semua daftar faktor/kelipatan, faktorisasi prima, KPK, FPB, jawaban soal, dan kunci.
5. Periksa metode daftar faktor/kelipatan dan faktorisasi prima. Untuk faktorisasi prima, FPB menggunakan faktor prima yang sama dengan pangkat terkecil; KPK menggunakan seluruh faktor prima dengan pangkat terbesar.
6. Pastikan KPK merupakan kelipatan semua bilangan yang diminta dan paling kecil.
7. Pastikan FPB membagi habis semua bilangan dan paling besar di antara faktor persekutuan.
8. Audit konteks KPK: kejadian berulang, waktu awal, interval, dan pertanyaan “berapa lama lagi” harus jelas. Bedakan waktu awal (sudah bersama sekarang) dari waktu pertemuan berikutnya.
9. Audit konteks FPB: pastikan pembagian identik, isi tiap kelompok sesuai syarat, tidak ada sisa, dan jumlah kelompok/ukuran kelompok yang ditanya tidak tertukar.
10. Periksa visual garis waktu, tabel kelipatan, pasangan faktor, pohon faktor, dan model kelompok.
11. Audit prasyarat, diagnostik, naskah guru, worked examples, latihan bertahap, miskonsepsi, remediasi, dan retrieval practice.
12. Petakan soal ke tiga level kognitif berdasarkan proses yang diperlukan.
13. Verifikasi contoh resmi pada portal SD; contoh tiga sekolah dengan interval 2, 3, dan 4 minggu memiliki KPK 12 minggu. Jangan mengklaim simulasi sebagai soal resmi.
14. Periksa rentang desain bilangan dan jumlah operand. Pisahkan CP, rentang desain sementara, pengayaan, dan batas resmi.
15. Jangan menyatakan metode paling cepat/efektif tanpa uji.

## Fokus khusus
- Bedakan faktor dan kelipatan secara eksplisit.
- KPK tidak selalu hasil perkalian semua bilangan; periksa kelipatan persekutuan.
- FPB bukan otomatis bilangan terkecil atau jumlah terkecil.
- Dalam konteks keranjang, jelaskan mengapa jumlah keranjang harus membagi habis setiap jenis benda dan mengapa FPB memaksimalkan jumlahnya.
- Dalam konteks jadwal, tentukan apakah yang dicari kejadian pertama setelah saat ini atau kejadian pada waktu tertentu.
- Contoh HTML awal: KPK(6,8)=24; FPB(24,36)=12; KPK(4,6,8)=24. Verifikasi ulang semua langkah.
- Soal portal resmi: tiga sekolah berolahraga setiap 2, 3, 4 minggu; verifikasi kembali jawaban 12 minggu.

## Keluaran audit
Edit dokumen materi target yang sama. Tambahkan status audit, peta cakupan, inventaris sumber, hasil hitung ulang semua butir, koreksi konsep/representasi, keputusan mempertahankan atau merevisi metode, kebutuhan visual, kisi-kisi, remediasi, batas kompleksitas, dan riwayat revisi. Jangan buat laporan audit terpisah.

Status: LULUS AUDIT DESAIN / LULUS BERSYARAT / BELUM LULUS. “TERUJI PADA SISWA” hanya bila ada bukti nyata.

## Batas tindakan
Jangan mengubah HTML, membuat branch baru, membuat laporan audit terpisah, H5P, cloud provisioning, atau deployment. Jangan mengubah acuan utama kecuali indeks/status yang didukung. Gunakan branch main dan fetch ulang file untuk verifikasi.

## Checklist
- [ ] Definisi faktor dan kelipatan tidak tertukar.
- [ ] Semua faktor, kelipatan, KPK, FPB dihitung ulang.
- [ ] Faktorisasi prima dan pangkat minimum/maksimum tepat.
- [ ] Pemodelan KPK/FPB sesuai struktur konteks.
- [ ] Jawaban akhir diinterpretasikan sesuai pertanyaan.
- [ ] Soal resmi dan simulasi dibedakan.
- [ ] Visual dan penjelasan guru memadai.
- [ ] Status audit terpisah dari uji siswa.
- [ ] File diverifikasi di main.


## Addendum wajib — standar acuan terbaru §30.12
Audit wajib menjawab delapan pertanyaan: (1) acuan resmi TKA, CP, panduan matematika dan sumber pedagogi dengan bagian/URL/fungsi; (2) provenance HTML per nomor soal/contoh/tips/rumus/visual, tanpa mengarang nomor dan tanpa menganggap ekstraksi repo sebagai raw HTML; (3) hitung ulang semua contoh, latihan, opsi, kunci beserta model, setiap langkah, alasan, interpretasi, dan cek; (4) prasyarat dan diagnostik; (5) naskah guru, representasi, miskonsepsi dan respons; (6) batas resmi TKA vs CP vs desain latihan internal; (7) bukti/syarat/batas/kontra-contoh/alternatif/cek cara cepat; (8) efektivitas: BELUM DIUJI PADA SISWA tanpa pilot, rencanakan waktu, akurasi, pola kesalahan, pemahaman, retensi, dan transfer.

Untuk bab KPK/FPB, audit khusus: bedakan model jadwal berulang dari pembagian kelompok identik; jangan memilih dari kata kunci saja; uji waktu awal yang sama/berbeda; buktikan minimal KPK dan maksimal FPB; verifikasi faktorisasi prima (pangkat terbesar untuk KPK, terkecil untuk FPB); uji strategi mulai dari kelipatan terbesar terhadap kasus yang tidak efisien; catat jumlah operand dan rentang angka sebagai usulan desain internal saja bila sumber resmi tidak menetapkannya.

Sumber tambahan untuk dinilai: Panduan Mata Pelajaran Matematika 2025 https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf ; IES elementary mathematics guide https://ies.ed.gov/ncee/wwc/PracticeGuide/26 ; EEF KS2/KS3 https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/Maths-ks-2-3 . Pisahkan sumber normatif dan pedagogi.

Di dokumen materi yang sama, buat matriks PASS/PARTIAL/FAIL/BLOCKED dengan bukti/tindakan. Jangan buat laporan audit terpisah; jangan naikkan status sebelum gap kritis selesai. HTML tidak diubah, branch main saja, tanpa H5P/cloud/deployment. Fetch ulang hasil edit.

### Delapan pertanyaan wajib — checklist eksplisit §30.12
- **Acuannya dari mana?** Verifikasi kerangka resmi TKA, CP, Panduan Matematika 2025, dan referensi konsep/pedagogi; catat bagian dan fungsi masing-masing.
- **Materi awal berasal dari mana?** Telusuri HTML subbab 1.6, Soal 1–3, ringkasan, contoh, dan tips; beri status provenance dan jangan mengklaim raw HTML terverifikasi.
- **Bagaimana menyelesaikannya?** Hitung ulang setiap contoh/latihan/kunci dengan model, langkah antara, alasan, interpretasi, dan cek.
- **Apa prasyaratnya?** Periksa faktor, kelipatan, pembagian habis, bilangan prima, dan diagnostik.
- **Bagaimana menjelaskannya?** Nilai naskah guru, representasi jadwal/kelompok, dan respons terhadap miskonsepsi.
- **Seberapa jauh batas soalnya?** Pisahkan batas resmi TKA, CP, dan rentang desain internal; jika tidak disebut resmi, tulis tidak ditetapkan eksplisit.
- **Apakah cara cepatnya sahih?** Buktikan faktorisasi prima dan strategi kelipatan; uji syarat, kasus batas, alternatif, dan pemeriksaan.
- **Apakah efektif?** Tanpa pilot, tulis BELUM DIUJI PADA SISWA; siapkan metrik waktu, akurasi, pola kesalahan, pemahaman, retensi, dan transfer.


### Rumusan delapan pertanyaan persis sesuai acuan induk
1. **Acuannya dari mana?** — sumber resmi TKA, CP/kurikulum, konsep matematika, dan pedagogi.
2. **Materi awal berasal dari mana?** — HTML asli, nomor soal, contoh, tips, rumus, dan visual.
3. **Bagaimana menyelesaikannya?** — langkah lengkap, alasan matematis, interpretasi, dan pemeriksaan.
4. **Apa prasyaratnya?** — keterampilan yang harus dikuasai sebelumnya dan diagnostiknya.
5. **Bagaimana menjelaskannya?** — penjelasan sederhana siap disampaikan guru kepada siswa.
6. **Seberapa jauh batas soalnya?** — digit, nilai, operand, operasi, dan kompleksitas konteks dengan label resmi/CP/desain.
7. **Apakah cara cepatnya sahih?** — bukti, syarat, batas, alternatif, kontra-contoh, dan cek jawaban.
8. **Apakah efektif?** — waktu, akurasi, kesalahan, pemahaman, retensi/transfer; status NOT TESTED jika belum ada pilot.
