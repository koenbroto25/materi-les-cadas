# PROMPT AUDIT FINAL — SD 1.1 Pecahan Senilai

- **Versi prompt:** 1.2 — 2 Januari 2027.

**Target:** `materi matematika/sd/materi-final/01-pecahan-senilai.md`  
**Acuan global:** `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md`  
**Branch:** `main` saja.  
**Status prompt:** FINAL — telah diterapkan pada materi target dan diselaraskan dengan acuan global §30.21/§30.26.  
**Sumber HTML:** `materi matematika/rangkuman materi tka matematika SD.html` hanya sebagai sumber internal; jangan mengubahnya. Kesetaraan byte/provenance mentah bukan gerbang audit.

## Standar audit yang mengikat

## Batas objek audit dan sinkronisasi blueprint

Prompt ini khusus untuk audit **naskah materi siswa** pada `materi matematika/sd/materi-final/01-pecahan-senilai.md`. Prompt ini bukan instruksi audit blueprint teknis SD-01. Audit blueprint menggunakan `ai-audit-reference-mat.md` v1.6 dan objek `materi matematika/sd/materi-final/01-pecahan-senilai/blueprint-1.1-pecahan-senilai.md` pada branch `main`.

Review ahli Matematika bukan persyaratan acceptance dan bukan blocker. Jangan menambahkannya sebagai syarat penutupan temuan. Tetap bedakan audit internal penulis, re-audit independen fresh-room yang diwajibkan aturan proyek, dan approval pemilik. Produksi aset/HTML/H5P, runtime LMS, accessibility testing, pilot, dan kalibrasi empiris merupakan tahap terpisah; jangan menjadikannya blocker kelengkapan naskah kecuali ada klaim khusus yang memang memerlukan bukti tersebut.

---

Lakukan audit independen terhadap materi target dan revisi langsung file tersebut. Audit bukan pemeriksaan keberadaan heading. Periksa matematika, kurikulum, pedagogi, urutan belajar, contoh, seluruh latihan, opsi, kunci, representasi, dan konsistensi editorial.

**Urutan belajar wajib:** DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR → CEK → GERBANG PASS → TIGA LANGKAH CEPAT (hanya setelah PASS) → TRANSFER.

Tiga langkah utama:
1. **Siapkan:** tentukan model/representasi dan strategi berdasarkan hal yang ditanyakan serta data relevan.
2. **Kerjakan:** lakukan operasi inti; tampilkan semua sub-operasi dan jawaban antara yang diperlukan.
3. **Selesaikan:** nyatakan jawaban/interpretasi, satuan bila ada, dan cek kewajaran/kebenaran.

Tiga langkah adalah tiga tahap utama yang mudah dipindai, bukan alasan untuk menyembunyikan penalaran. Jika prasyarat atau subtopik terlalu kompleks, pecah menjadi subbab prasyarat kecil. Setiap subbab kecil memiliki tujuan, prasyarat, penjelasan, contoh tiga tahap, latihan, kriteria PASS, dan remediasi.

PASS adalah gerbang penguasaan yang dirancang dalam materi, bukan klaim bahwa murid nyata sudah diuji. Indikator minimal: mampu mengidentifikasi target dan data relevan; menjelaskan konsep/representasi; menyelesaikan soal rutin dengan tiga tahap; akurat; menyelesaikan variasi penting dan memberi alasan. Sediakan remediasi spesifik untuk indikator yang belum tercapai.

**Tidak boleh:** meminta pilot/uji siswa; menjadikan ketiadaan uji siswa sebagai blocker; memakai status “BELUM DIUJI PADA SISWA” sebagai status audit; mengklaim teknik paling cepat/efektif tanpa studi yang sahih; mengubah HTML sumber; membuat branch selain main; deploy, membuat H5P, atau provision cloud; membuat laporan audit terpisah. Jangan menjadikan provenance byte/HTML mentah sebagai blocker audit desain.

## Kendali mutu bahasa dan pengalaman belajar — wajib

Acuan utama §30.21 mengendalikan bukan hanya urutan, tetapi juga nada, kedalaman, dan pengalaman belajar. Jangan mengubah materi menjadi laporan audit yang diberi label untuk siswa.

**Bahasa untuk siswa SD**
- Gunakan kalimat pendek, konkret, hangat, dan langsung. Sapa siswa secara wajar; hindari gaya regulasi, laporan, atau instruksi kepada auditor.
- Mulai dari situasi/pertanyaan yang dapat dibayangkan siswa. Jelaskan makna sebelum memberi aturan atau rumus.
- Setiap simbol, istilah, dan langkah baru harus diterangkan saat pertama kali digunakan dengan contoh yang sesuai usia.
- Gunakan satu ide baru dalam satu bagian kecil. Jangan menumpuk istilah seperti invariansi, domain, efisiensi struktural, algoritma, atau generalisasi dalam penjelasan siswa jika ada ungkapan sederhana yang akurat.
- Jangan menyebut label “DITANYAKAN” dan “DIKETAHUI” sebagai tujuan belajar tersendiri. Keduanya alat bantu membaca soal: siswa harus memahami apa yang dicari dan memilih informasi yang benar-benar berguna.
- Tiga langkah harus terasa sebagai alur berpikir yang alami. Jangan memaksa kalimat menjadi tiga poin bila penjelasan konsep perlu didahulukan; jangan menghilangkan alasan atau sub-langkah penting.
- Hindari pengulangan definisi, contoh, dan instruksi di beberapa bagian. Satu penjelasan utama yang utuh lebih baik daripada beberapa versi yang saling mengulang.
- Bedakan isi yang benar-benar dibaca siswa dari catatan guru/audit. Istilah teknis, sumber, klasifikasi metode, keterbatasan, dan hasil pemeriksaan ditempatkan dalam catatan guru/audit yang ringkas, bukan disisipkan ke narasi siswa.
- Jangan mengklaim materi “mudah”, “paling cepat”, atau “efektif” tanpa dasar. Tunjukkan alasan matematis; biarkan siswa menilai strategi melalui contoh.

**Uji editorial wajib**
Sebelum menyatakan materi lulus, baca bagian siswa dari awal sampai akhir seolah-olah sedang mengajar anak SD. Tanyakan:
1. Apakah siswa tahu mengapa topik ini dipelajari dan apa yang sedang dicari?
2. Apakah contoh dibangun dari makna/representasi menuju simbol, bukan langsung memberi trik?
3. Apakah setiap kalimat diperlukan, dapat dipahami, dan tidak mengulang bagian lain?
4. Apakah bahasa siswa bebas dari istilah audit/riset yang tidak perlu?
5. Apakah setelah penjelasan siswa dapat mencoba sendiri, mengetahui cara memeriksa, dan memahami apa yang perlu diperbaiki jika salah?

Jika tidak, tulis ulang bagian utama. Jangan menyelesaikannya dengan menambah heading, checklist, atau lampiran baru.

**Kendali struktur dokumen**
- Pertahankan satu alur materi ajar yang koheren. Hapus/serap bagian revisi lama yang sudah digantikan; jangan membiarkan beberapa versi instruksi aktif berdampingan.
- Audit desain boleh tetap tertanam dalam file sesuai aturan acuan, tetapi ringkas dan ditempatkan setelah materi siswa sebagai catatan guru/audit.
- Jangan menggandakan contoh/latihan hanya untuk menunjukkan kepatuhan format. Gunakan rujukan silang yang jelas bila pembahasan lengkap sudah tersedia.
- Prioritaskan revisi substantif: ketepatan konsep, penjelasan sebab, urutan prasyarat, mutu contoh, kualitas latihan, dan remediasi. Kelengkapan tabel audit bukan pengganti kualitas mengajar.

## Riset dan perbandingan strategi wajib

Lakukan riset eksternal aktual yang benar-benar dibaca dan analisis matematis mandiri. Pisahkan sumber normatif TKA, CP/kurikulum, pedagogi, dan analisis matematis. Sumber pedagogi mendukung desain pembelajaran, bukan menetapkan cakupan TKA. Catat judul, penerbit/tahun, tautan, bagian yang dibaca, temuan yang relevan, dan batas penggunaannya. Jangan mengarang kutipan atau temuan.

Untuk setiap tipe soal utama, pilih soal representatif yang sama dan bandingkan metode dasar dengan sekurang-kurangnya dua alternatif yang relevan bila tersedia. Nilai: kebenaran/syarat, jumlah tahap dan keputusan, beban kognitif perkiraan beserta alasannya, prasyarat, risiko kesalahan, kemudahan visualisasi, fleksibilitas, dan efisiensi struktural. Jangan menyamakan jumlah operasi lebih sedikit dengan waktu nyata lebih cepat. Putuskan setiap metode sebagai METODE UTAMA / METODE ALTERNATIF / TIPS TAMBAHAN / TIDAK DIREKOMENDASIKAN.

Metode cepat wajib disajikan setelah PASS dalam tiga tahap utama, dengan prinsip/bukti, domain, contoh valid, kontra-contoh/batas, dan cek. Jika tidak ada metode cepat yang unggul atau relevan, katakan demikian.

## Audit kurikulum dan mutu isi

Gunakan sumber resmi TKA SD dan Perka BSKAP 047/H/AN/2025 untuk cakupan TKA; CP Matematika Kepka BSKAP 046/H/KR/2025 untuk urutan/prasyarat; Panduan Mata Pelajaran Matematika 2025 serta IES/WWC/EEF untuk dukungan pedagogi. Jangan mengubah CP menjadi batas maksimum TKA. Jika batas numerik tidak dinyatakan resmi, tulis: “Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa.”

Periksa semua contoh, seluruh latihan, semua opsi dan kunci. Berikan penyelesaian dan alasan yang benar. Tandai soal buatan Les Cadas sebagai simulasi, bukan soal resmi. Pastikan stimulus visual benar-benar tersedia atau materi menyebut spesifikasi aset yang belum dibuat; jangan mengklaim aset telah tersedia.

## Format keluaran audit di dalam materi target

Tambahkan bagian audit final yang memuat:
1. ringkasan keputusan dan status;
2. urutan DITANYAKAN → DIKETAHUI pada setiap tipe soal;
3. peta prasyarat/dependensi dan subbab remediasi;
4. metode dasar tiga tahap dan contoh lengkap;
5. kriteria PASS dan remediasi;
6. riset eksternal yang benar-benar dibaca dan fungsi sumber;
7. tabel head-to-head soal sama;
8. metode cepat tiga tahap setelah PASS dan keputusan tiap strategi;
9. hasil verifikasi item-level untuk seluruh contoh/latihan/opsi/kunci;
10. batas TKA vs CP vs desain internal;
11. miskonsepsi, transfer, dan status visual;
12. gap tersisa yang benar-benar material serta riwayat revisi.

Gunakan status: DRAF GENERASI, ON PROGRESS, BELUM DIAUDIT, BELUM LULUS, LULUS AUDIT DESAIN. Status PASS dalam materi berarti kriteria penguasaan yang dirancang, bukan audit file. LULUS AUDIT DESAIN hanya bila semua kesalahan matematika/cakupan kritis tertutup, semua item dan kunci terverifikasi, urutan pedagogis konsisten, prasyarat/PASS/remediasi tersedia, riset dan pembandingan strategi dilakukan, dan tidak ada gap desain kritis. Visual yang belum menjadi aset boleh dicatat sebagai gap aset nonkritis jika tidak merusak keterpahaman naskah; soal yang bergantung pada gambar tidak boleh dinyatakan siap sebelum stimulusnya ada.

Jangan menambahkan status “BELUM DIUJI PADA SISWA”. Jangan menyatakan efektivitas empiris. Setelah revisi, fetch ulang file materi dan prompt, verifikasi branch main, target, isi audit, seluruh kunci dan status.

## Fokus matematika khusus bab 1.1
- Makna pecahan sebagai bagian dari satu keseluruhan yang dipartisi sama besar; konsistensi ukuran keseluruhan pada model.
- Invariansi nilai saat pembilang dan penyebut dikalikan/dibagi faktor sama yang tidak nol.
- Pecahan senilai melalui batang/area, garis bilangan, dan simbol; kaitkan representasi secara eksplisit.
- Pembentukan pecahan senilai, penyederhanaan, FPB, pembilang/penyebut yang hilang, dan identifikasi klaim salah.
- Syarat pembagian: faktor pembagi harus membagi pembilang dan penyebut; bentuk paling sederhana ketika FPB=1.
- Perkalian silang hanya sebagai pemeriksaan/alternatif lanjutan dengan domain penyebut tidak nol (untuk pecahan standar gunakan penyebut positif); jelaskan mengapa, jangan jadikan fondasi konsep.

## Soal head-to-head minimum
Gunakan soal sama: “Buat pecahan senilai dengan 1/3 yang penyebutnya 6” atau pilih butir yang setara. Bandingkan model batang/partisi, faktor pengali yang sama, dan uji hasil kali silang. Tambahkan soal penyederhanaan 6/8 atau 12/18 untuk membandingkan pembagian faktor bersama vs FPB sekaligus. Bahas kejelasan, prasyarat, risiko salah, dan keputusan metode.

## Perintah pelaksanaan
1. Audit prompt ini terhadap acuan utama §30.21. Jika ada konflik, §30.21 yang berlaku.
2. Baca materi target secara utuh dan semua catatan relevan di acuan utama. Periksa sumber resmi/pedagogi aktual; jangan hanya mengandalkan ringkasan percakapan.
3. Lakukan analisis matematis mandiri dan riset aktual sebelum memberi keputusan strategi.
4. Revisi langsung materi target secara menyeluruh. Jangan sekadar menambah checklist atau addendum yang membiarkan kontradiksi lama tetap berlaku.
5. Selaraskan status dan hapus semua kalimat lama yang meminta uji siswa/pilot, menjadikan status siswa sebagai blocker, atau menyebut provenance mentah sebagai blocker.
6. Pertahankan karakter penjelasan SD yang sederhana, analogi yang membantu, dan contoh yang dapat diajarkan. Jangan membuat klaim empiris.
7. Jangan mengubah file HTML sumber, membuat branch, deploy, membuat H5P, atau cloud provisioning.
8. Fetch ulang materi dan prompt setelah perubahan. Laporkan bukti verifikasi, status tiap komponen, gap yang tersisa, dan alasan jika belum LULUS.

**Keluaran:** revisi substantif langsung pada materi target, dengan audit desain tertanam di dalam dokumen. Tidak ada laporan audit terpisah. Setelah seluruh butir dan kunci diverifikasi serta tidak ada gap desain kritis, tetapkan status `LULUS AUDIT DESAIN`; jangan mempertahankan `ON PROGRESS` hanya karena belum ada uji siswa atau produksi visual yang memang ditunda. Prompt ini telah diterapkan pada target dan tidak memerlukan pengulangan audit yang sama.

### Riwayat sinkronisasi prompt

- **v1.1 — 2 Januari 2027:** memperjelas bahwa prompt ini mengaudit naskah materi, bukan blueprint teknis; menetapkan rujukan audit blueprint ke `ai-audit-reference-mat.md` v1.6; menghapus kemungkinan penggunaan review ahli Matematika sebagai blocker; memisahkan re-audit independen, approval pemilik, dan tahap produksi/validasi downstream.
- **v1.2 — 2 Januari 2027:** memperbarui dua rujukan ke `ai-audit-reference-mat.md` v1.6 setelah standar audit matematika dinaikkan ke versi tersebut (NF-03).

## Sinkronisasi standar 2 Januari 2027
Prompt ini wajib dijalankan bersama [PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md](../../../PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md). Jika ada teks lama yang bertentangan, addendum dan Master Blueprint Matematika v2.0 berlaku. Rujukan ini tidak menyatakan prompt atau materi target telah diaudit ulang.
