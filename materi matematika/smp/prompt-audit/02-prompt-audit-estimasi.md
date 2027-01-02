# PROMPT AUDIT FINAL — SMP 1.2 Estimasi

## Mandat
Audit dan revisi langsung materi estimasi agar siswa memahami tujuan perkiraan, memilih ketelitian, menggunakan pembulatan/angka kompatibel/batas secara sahih, dan mampu mengevaluasi kewajaran. Jangan menyamakan estimasi dengan jawaban eksak.

**Target:** `materi matematika/smp/materi-final/02-estimasi.md`  
**Acuan utama:** `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`  
**Branch:** `main` saja.

## Hierarki sumber wajib
1. Pusmendik, Kerangka TKA Matematika SMP, Bilangan Real: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. Perka BSKAP No. 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. CP Fase D, Kepka BSKAP No. 046/H/KR/2025: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. Panduan Mata Pelajaran Matematika Fase A–F (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC, Improving Mathematical Problem Solving Grades 4–8 (2012, revised 2018): https://ies.ed.gov/ncee/WWC/PracticeGuide/16

## Standar pedagogis wajib
Ikuti §30.21 dan §30.32: diagnostik adaptif hanya pada prasyarat kritis; jalur SIAP/HAMPIR SIAP/PERLU PEMATANGAN; DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR (Siapkan/Kerjakan/Selesaikan) → cek → PASS → TIGA LANGKAH CEPAT → TRANSFER. Prasyarat bukan kewajiban mengulang bagi semua siswa.

## Delapan pertanyaan audit §30.12
1. Acuan: verifikasi estimasi/perkiraan hasil perhitungan dalam TKA dan CP.
2. Perbaikan: tujuan estimasi, ketelitian, angka kompatibel, pembulatan terarah, rentang, konteks.
3. Penyelesaian: hitung ulang seluruh contoh, latihan, opsi dan kunci; bandingkan dengan nilai eksak.
4. Prasyarat: nilai tempat, operasi, desimal/pecahan, satuan, uang.
5. Penjelasan: guru dapat menjelaskan mengapa ketelitian dipilih.
6. Batas: TKA vs CP vs desain internal; jangan mengarang maksimum digit atau toleransi resmi.
7. Cara cepat: pembulatan, angka kompatibel, kompensasi, batas bawah/atas; domain dan arah bias.
8. Pedagogi: worked examples, perbandingan beberapa strategi, evaluasi kewajaran; desk review, bukan uji siswa.

## Fokus audit khusus
- Awali dengan pertanyaan: untuk apa estimasi digunakan—cek kewajaran, perkiraan dekat, keputusan cukup/tidak, atau batas aman?
- Bedakan pembulatan setiap faktor sebelum operasi dan pembulatan hasil akhir.
- Untuk bilangan positif, pembulatan faktor ke atas tidak otomatis menghasilkan batas atas perkalian jika faktor lain diperlakukan berbeda; buktikan arah dengan monotonisitas dan tanda.
- Untuk penjumlahan, jumlah batas bawah/atas dapat dibuat dengan membatasi setiap suku. Untuk perkalian positif, gunakan batas faktor yang konsisten.
- Angka kompatibel adalah pendekatan yang memudahkan hitung; bandingkan jaraknya dengan nilai eksak.
- Estimasi anggaran konservatif harus memastikan pembulatan tidak meremehkan biaya bila tujuan “uang cukup”.
- Periksa 19,6×12.750: nilai eksak 249.900; 20×12.500=250.000 adalah pendekatan dekat, bukan jawaban eksak.
- Periksa 23×12.500: nilai eksak 287.500; 20×10.000=200.000 terlalu kasar untuk perkiraan dekat dan hanya bisa dipakai jika tujuan eksplisit batas kasar bawah.
- Bedakan “kurang dari”, “lebih dari”, “sekitar”, dan rentang; opsi harus konsisten dengan nilai eksak dan tujuan.
- Jangan klaim estimasi harus selalu mendekati dengan satu aturan pembulatan; ketelitian tergantung konteks.

## Tindakan dan gerbang
1. Revisi materi target menjadi naskah mandiri lengkap.
2. Sertakan diagnostik adaptif, minimal 4 contoh, 18 latihan bertingkat, kunci rinci, remediasi, PASS, transfer.
3. Lakukan head-to-head strategi pada soal yang sama; bandingkan efisiensi struktural tanpa klaim empiris.
4. Isi matriks batas TKA/CP/desain internal dan delapan pertanyaan + kartu 12 komponen.
5. Verifikasi semua nilai eksak, pendekatan, arah batas, satuan, opsi, dan kunci.
6. LULUS AUDIT DESAIN hanya jika tidak ada kesalahan kritis; pilot bukan syarat.
7. Fetch ulang file dari main. Jangan membuat branch, mengubah HTML, H5P, deployment, atau cloud.

## Kartu audit 12 komponen
Identitas/cakupan; sumber; kelengkapan; definisi/notasi; prosedur; prasyarat/diagnostik; naskah guru; batas kompleksitas; strategi/alternatif; variasi; keputusan revisi; status/gap. Cantumkan bukti PASS/PARTIAL/FAIL/BLOCKED.

## Riwayat prompt
- 2.0 (30 Desember 2026): prompt ditulis ulang sesuai §30.21, §30.32, §30.12; memperketat audit tujuan estimasi, batas, dan nilai eksak.

## Sinkronisasi standar 2 Januari 2027
Prompt ini wajib dijalankan bersama [PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md](../../../PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md). Jika ada teks lama yang bertentangan, addendum dan Master Blueprint Matematika v2.0 berlaku. Rujukan ini tidak menyatakan prompt atau materi target telah diaudit ulang.
