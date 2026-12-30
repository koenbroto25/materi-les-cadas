# PROMPT AUDIT SUBSTANTIF BAB 2.4 — Satuan Volume dan Berat

## Mandat

Lakukan audit desain matematis, kurikuler, pedagogis, visual, dan editorial secara independen. Audit harus membaca dokumen acuan utama, materi target, serta sumber resmi/pendukung yang relevan. Jangan memberi PASS hanya karena sebuah subbagian atau tabel sudah tersedia. Jika materi kurang dalam, revisi langsung dokumen target sampai dapat dipakai sebagai acuan guru.

**Target materi:** `materi matematika/sd/materi-final/10-satuan-volume-dan-berat.md`  
**Acuan utama:** `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`  
**Branch:** `main` saja.  
**Status awal:** DRAF GENERASI 1.0 — belum lulus audit desain.

## Ruang lingkup dan keputusan yang wajib dipatuhi

- Nilai langsung dokumen hasil revisi; tidak perlu melakukan provenance tracking, pencocokan dengan HTML, atau pelaporan selisih sumber.
- Uji siswa, pilot, dan pengukuran efektivitas lapangan bukan bagian audit dan bukan blocker.
- Jangan membuat klaim empiris “terbukti efektif/lebih cepat” tanpa bukti.
- Jangan mengubah HTML sumber, membuat branch lain, deploy, membuat H5P, atau provision cloud.
- Audit dan catatan keputusan ditempatkan di dokumen materi target; jangan membuat laporan audit terpisah.

## Sumber yang wajib diperiksa

1. Portal resmi TKA Matematika SD/MI: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
   - Verifikasi bahwa volume benda menggunakan satuan baku dan hubungan satuan mL, dL, cL, L, daL, hL, kL tercantum.
   - Verifikasi bahwa berat benda menggunakan satuan baku dan hubungan mg, dg, cg, g, dag, hg, kg tercantum.
2. Kepka BSKAP 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
   - Periksa CP Fase B: pengukuran panjang/berat baku, hubungan g–kg, serta estimasi luas/volume dengan satuan tidak baku dan baku berupa bilangan cacah.
3. Panduan Matematika Fase A–F (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
   - Periksa urutan pengajaran dari alat dan atribut ukur, satuan baku, konversi, estimasi, volume dengan kubus satuan, dan kapasitas liter.
4. IES/WWC, Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades (2021): https://ies.ed.gov/ncee/wwc/PracticeGuide/26
   - Gunakan hanya untuk mendukung instruksi sistematis, bahasa matematis, dan representasi konkret/semi-konkret; bukan norma TKA.

Catat judul, lembaga, tahun, bagian yang dibaca, dan fungsi sumber. Jangan mengutip bagian yang belum dibaca.

## Delapan pertanyaan audit §30.12

Untuk setiap pertanyaan, berikan status PASS/PARTIAL/FAIL/BLOCKED dan bukti spesifik:
1. **Acuannya dari mana?** Cocokkan setiap klaim TKA, CP, dan konsep dengan sumber tepat.
2. **Apa yang perlu dikembangkan atau diperbaiki?** Periksa apakah tujuan, konsep, contoh, latihan, dan penjelasan mencakup semua kebutuhan topik.
3. **Bagaimana menyelesaikannya?** Hitung ulang setiap contoh dan seluruh 20 latihan; periksa langkah, jawaban antara, satuan, interpretasi, dan cek.
4. **Apa prasyaratnya?** Validasi operasi 10/100/1.000, nilai tempat desimal, pembacaan alat, dan perbandingan besaran.
5. **Bagaimana menjelaskannya?** Pastikan naskah guru menghubungkan objek nyata → besaran → alat/satuan → kesetaraan → konversi → aplikasi.
6. **Seberapa jauh batas soalnya?** Pisahkan daftar resmi TKA, rumusan CP, dan keputusan desain internal. Jangan membuat batas digit resmi.
7. **Apakah strategi dan cara cepatnya sahih?** Buktikan faktor satuan/tangga, arah konversi, hubungan kubik-liter, serta kontra-contoh.
8. **Apakah klaim pedagogis dapat dipertanggungjawabkan?** Nilai koherensi urutan, representasi, latihan, remediasi, dan kesesuaian jenjang melalui desk review; tidak memerlukan pilot.

## Kartu audit 12 komponen §28.2

Isi dengan status dan bukti:
1. Identitas/cakupan.
2. Peta sumber.
3. Kelengkapan isi: konsep, rumus, contoh, latihan, strategi, kunci.
4. Kebenaran definisi, notasi, satuan, domain, dan stimulus.
5. Prosedur penyelesaian dan alasan setiap langkah.
6. Prasyarat dan indikator diagnostik.
7. Penjelasan siswa dan naskah guru.
8. Batas kompleksitas dan ketepatan unit.
9. Strategi utama, alternatif, kondisi, dan kontra-contoh.
10. Variasi rutin, aplikasi, batas, dan transfer.
11. Keputusan revisi per komponen.
12. Status dan gap yang benar-benar memengaruhi mutu.

## Fokus audit khusus

- Pastikan urutan kapasitas: mL–cL–dL–L–daL–hL–kL; setiap langkah berdekatan faktor 10.
- Pastikan urutan berat: mg–cg–dg–g–dag–hg–kg; setiap langkah berdekatan faktor 10.
- Verifikasi seluruh relasi, termasuk 1 L = 1.000 mL; 1 kg = 1.000 g; 1 hL = 100 L; 1 kL = 1.000 L.
- Bedakan volume, kapasitas, dan berat/massa. Jelaskan istilah “berat” mengikuti penggunaan TKA/SD, tanpa mengajarkan bahwa kg adalah satuan gaya.
- Periksa bahwa 1 L tidak dinyatakan sama dengan 1 kg untuk semua zat.
- Verifikasi hubungan 1 cm³ = 1 mL; 1 dm³ = 1 L; 1 m³ = 1.000 L, dan beri konteksnya secara tepat.
- Pastikan faktor konversi tidak diterapkan serampangan ke semua jarak satuan.
- Audit soal campuran, pembagian kemasan, estimasi, dan semua pembahasan.

## Revisi dan keluaran wajib

1. Revisi langsung materi target; jangan hanya menambahkan checklist.
2. Lengkapi contoh kerja dengan diketahui/ditanya, strategi, alasan, operasi, jawaban antara, satuan, interpretasi, dan pemeriksaan.
3. Hitung ulang seluruh kunci; perbaiki setiap kesalahan.
4. Perbaiki matriks TKA vs CP vs desain internal.
5. Pastikan miskonsepsi dan remediasi memberi respons guru yang operasional.
6. Lengkapi spesifikasi visual yang tidak ambigu.
7. Tambahkan matriks delapan pertanyaan dan kartu 12 komponen dengan bukti.
8. Cantumkan riwayat revisi ringkas.

## Status akhir

- **LULUS AUDIT DESAIN:** seluruh gap kritis tertutup; matematika, cakupan, penjelasan, latihan, kunci, dan visual (bila diperlukan) telah diperiksa.
- **BELUM LULUS:** masih ada kesalahan, bagian dangkal, kunci yang belum diverifikasi, cakupan keliru, atau visual penting ambigu.

Setelah revisi, fetch ulang materi dan prompt dari `main`, pastikan target path benar dan tidak ada ketentuan provenance HTML atau uji siswa yang dijadikan blocker.
