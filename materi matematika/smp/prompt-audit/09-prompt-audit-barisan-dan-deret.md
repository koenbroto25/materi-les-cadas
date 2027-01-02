# PROMPT AUDIT SUBSTANTIF — SMP 2.6 Barisan dan Deret

## Mandat
Audit dan revisi langsung materi SMP 2.6 Barisan dan Deret. Baca dokumen acuan utama (khusus §5–§9, §27, §28, §30.12, §30.21, §30.32.8–§30.32.11, dan batch §30.35), materi/prompt SD terbaru, materi/prompt SMP 2.3 SPLDV, 2.4 Bentuk Aljabar, 2.1 PLSV, serta bagian 2.6 pada HTML sumber. Catat bila HTML hanya menyediakan judul dan tidak ada uraian materi.

**Target:** \`materi matematika/smp/materi-final/09-barisan-dan-deret.md\`  
**Prompt audit:** \`materi matematika/smp/prompt-audit/09-prompt-audit-barisan-dan-deret.md\`  
**Branch:** \`main\` saja.

## Hierarki sumber
1. Matriks resmi Pusmendik TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. Perka BSKAP 047/H/AN/2025.
3. CP Fase D, Kepka BSKAP 046/H/KR/2025 dan Panduan Matematika Fase A–F (2025).
4. Referensi representasi pola: IES/REL Algebra Toolkit https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/ ; Minnesota STEM Teacher Center https://stemtc.scimathmn.org/frameworks/221-patterns ; Carnegie Learning, Sequences topic overview https://www.carnegielearning.com/shared/TX-SC/A1/A1_M01_T02_Topic_Overview_Final.pdf
5. Analisis matematika independen dan verifikasi seluruh suku, aturan, jumlah, konteks, dan jawaban.

## Batas cakupan
- Inti eksplisit TKA SMP: barisan berhingga bilangan dan deret berhingga bilangan.
- CP Fase D menyebut mengenali, memprediksi, dan menggeneralisasi pola dalam susunan benda dan bilangan. Pisahkan matriks TKA dari konteks CP.
- Barisan adalah daftar suku berurutan; deret adalah penjumlahan suku-suku barisan. Batasi contoh inti pada jumlah suku berhingga.
- Sajikan pola visual/objek, tabel posisi-suku, aturan perubahan, barisan aritmetika sederhana, dan jumlah beberapa suku.
- Rumus suku ke-n sederhana dapat dipakai sebagai generalisasi pendukung CP jika dijelaskan dari pola; jangan memaksakan rumus formal yang tidak dibutuhkan.
- Barisan geometri/perkalian berulang dapat menjadi pengayaan atau variasi sederhana bila sesuai; rumus deret geometri, barisan tak hingga, limit, sigma formal, Fibonacci, pola kuadrat/kubik kompleks bukan inti otomatis.
- Tidak ada batas maksimum jumlah suku atau digit pada matriks resmi yang dinyatakan secara eksplisit; tetapkan kompleksitas latihan sebagai keputusan desain internal.
- Periksa apakah pola memiliki satu aturan yang cukup ditentukan oleh data. Jika aturan tidak unik, jangan menyatakan kelanjutan sebagai satu-satunya kemungkinan tanpa asumsi tambahan.

## Pola wajib
Janji editorial **Pahami dahulu. Selesaikan dengan sederhana.**
- Diagnostik adaptif SIAP/HAMPIR SIAP/PERLU PEMATANGAN untuk P0 operasi bilangan, P2 urutan operasi, P3 variabel/substitusi, P6 pola dan generalisasi, serta penomoran suku.
- Prasyarat bukan kewajiban semua siswa; remediasi selektif dan retest paralel.
- Alur pola konkret → daftar suku → tabel posisi → aturan → deret/jumlah → DITANYAKAN/DIKETAHUI/TIGA LANGKAH DASAR → PASS → strategi cepat → latihan → transfer.
- Minimal 6 contoh kerja, 18 latihan dan kunci, 4 transfer dengan panduan jawaban.
- Naskah guru, pertanyaan pemandu, miskonsepsi, batas kompleksitas, kisi-kisi, riset, 8 pertanyaan, kartu 12 komponen.

## Fokus matematis khusus
1. Bedakan suku ke-n (nilai pada posisi tertentu) dari jumlah n suku pertama.
2. Notasi a1, a2, …, an; n adalah nomor posisi/indeks, bukan otomatis nilai suku.
3. Barisan aritmetika memiliki beda tetap d; an=a1+(n−1)d hanya setelah pola dibuktikan.
4. Deret berhingga Sn=a1+a2+…+an; jangan tertukar dengan an.
5. Untuk barisan aritmetika berhingga, jumlah dapat dihitung dengan memasangkan suku pertama-terakhir: Sn=n(a1+an)/2. Jelaskan alasan pasangan rata-rata; cek bila n ganjil/genap.
6. Jika jumlah suku tidak terlalu banyak, penjumlahan langsung atau pengelompokan dapat lebih transparan; bandingkan dengan rumus.
7. Pola visual harus menjelaskan apa yang bertambah dan bagaimana hubungan posisi dengan jumlah objek; hindari menebak dari beberapa gambar tanpa alasan.
8. Untuk pola dengan beda berubah, cari beda tingkat berikutnya atau jelaskan bahwa data belum cukup menentukan aturan unik.
9. Pola perkalian berulang hanya menjadi pengayaan/variasi; jangan mencampur rumus deret geometri tak hingga ke materi inti.
10. Semua konteks jumlah benda memakai domain bilangan cacah/posisi positif sesuai cerita.
11. Strategi cepat: selisih berurutan, tabel posisi-suku, generalisasi beda tetap, pasangan suku ujung untuk jumlah. Beri kontra-contoh untuk beda yang tidak tetap.
12. Tidak ada klaim metode paling cepat tanpa data uji siswa.

## Delapan pertanyaan audit §30.12
1. Cakupan TKA dan CP dipisahkan akurat?
2. Definisi barisan/deret, suku/indeks/jumlah benar?
3. Semua pola, beda, rumus, jumlah, contoh, latihan, kunci, transfer diverifikasi?
4. Dependensi P0/P2/P3/P6 dipetakan adaptif?
5. Transisi konkret-visual-tabel-simbol dapat diikuti siswa?
6. Batas inti, CP, desain internal, pengayaan jelas?
7. Cara cepat sahih, ada syarat, kontra-contoh, alternatif, cek?
8. Riset pedagogi proporsional dan tanpa klaim uji lokal?

## Audit cara cepat §27.3, §27.6, §27.7
- Skor 0–2 untuk ketepatan, langkah, efisiensi struktural, jenjang, prasyarat, batas, cek, cakupan (maksimum 16).
- Setiap strategi dipetakan ke 2 rutin, 2 variasi, 1 kontra/batas, dan 1 transfer.
- Head-to-head pada deret yang sama: penjumlahan langsung vs pengelompokan/pasangan ujung/rumus.
- Pisahkan valid matematis, layak desain, dan terbukti efektif siswa. Tanpa pilot, waktu/akurasi/retensi/transfer empiris BELUM DIUJI.
- Kesalahan kritis otomatis REVISI/DITOLAK.

## Kartu audit 12 komponen §28.2
Identitas/cakupan; peta sumber; kelengkapan; definisi/notasi/domain; prosedur; prasyarat/diagnostik; naskah guru; batas kompleksitas; strategi/alternatif; variasi soal; keputusan revisi; status/gap. Isi PASS/PARTIAL/FAIL/BLOCKED dengan bukti.

## Gerbang tindakan
Revisi materi target menjadi satu naskah mandiri. Jangan mengubah HTML sumber, membuat branch lain, H5P, deployment, provisioning cloud, atau klaim pilot. Fetch ulang materi dan prompt dari \`main\`; verifikasi seluruh contoh, 18 kunci, 4 transfer, status dan commit. Catat pada §30.57 dokumen acuan utama.

## Riwayat
Versi 1.0 — 30 Desember 2026.

## Sinkronisasi standar 2 Januari 2027
Prompt ini wajib dijalankan bersama [PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md](../../../PROMPT-AUDIT-SYNC-ADDENDUM-2027-01-02.md). Jika ada teks lama yang bertentangan, addendum dan Master Blueprint Matematika v2.0 berlaku. Rujukan ini tidak menyatakan prompt atau materi target telah diaudit ulang.
