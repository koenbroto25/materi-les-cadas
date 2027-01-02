# ACUAN UTAMA REVISI DAN PEMATANGAN MATERI TKA MATEMATIKA SD & SMP 2027

> **ATURAN DOKUMEN — BERLAKU SETELAH KEPUTUSAN PENGGUNA TERBARU:** Gunakan satu **dokumen induk/acuan global** ini untuk standar, hierarki sumber, ruang lingkup, aturan QA, indeks seluruh materi, roadmap, keputusan lintas bab, dan status keseluruhan. Selain itu, setiap bab/subbab yang diaudit wajib mempunyai **satu dokumen materi final mandiri** di folder jenjangnya. Dokumen per bab memuat audit dan hasil penyempurnaan sekaligus, lalu menjadi acuan tunggal untuk penjelasan guru, kisi-kisi, simulasi soal, pembahasan, dan kunci jawaban bab tersebut. Jangan membuat laporan audit bab terpisah atau dokumen tambahan lain yang tidak diminta. Dokumen batch cukup berupa ringkasan status di dokumen induk; jangan membuat file laporan batch terpisah kecuali diminta. Dua HTML sumber tetap tidak diubah tanpa izin.

> **Kaidah repo:** gunakan satu branch `main`; semua pekerjaan tetap di bawah `materi matematika/`; susun dokumen final pada `materi matematika/sd/materi-final/` dan kelak `materi matematika/smp/materi-final/`. Nama file wajib memuat nomor urut dan nama materi singkat yang mudah dikenali, bukan nomor saja. Jangan membuat branch lain, mengubah HTML sumber, memproduksi H5P, atau melakukan deployment tanpa persetujuan pengguna.

**Repository:** https://github.com/koenbroto25/materi-les-cadas  
**Branch:** `main`  
**Folder:** `materi matematika/`  
**Tanggal baseline:** 30 Desember 2026  
**Status:** Acuan revisi dan pematangan; belum merupakan materi final atau persetujuan produksi.

---

## 1. Tujuan

Mengembangkan materi Matematika TKA SD dan SMP yang tepat cakupan, benar secara matematika, mudah dipahami, melatih pengetahuan/pemahaman, aplikasi dan penalaran, serta siap dikembangkan menjadi LMS/H5P setelah melalui verifikasi dan persetujuan.

Prinsip utama:
- konsep dipahami sebelum trik/cara cepat;
- representasi konkret, visual, tabel, diagram, dan simbol dihubungkan secara eksplisit;
- setiap rumus dijelaskan makna serta syarat penggunaannya;
- semua hasil perhitungan diperiksa independen;
- setiap topik melatih pemahaman, aplikasi, dan penalaran sesuai kerangka;
- konten induk tervalidasi dahulu, baru diproduksi menjadi aktivitas LMS/H5P.

## 2. Berkas sumber

Dua file HTML harus disimpan persis seperti diunggah, tidak diedit dalam fase baseline ini.

| File | Keterangan | Ukuran asli |
|---|---|---:|
| `rangkuman materi tka matematika SD.html` | Master Matematika TKA SD, daftar dan uraian 15 subbab | 68.191 byte |
| `rangkuman materi tka matematika SMP.html` | Master Matematika TKA SMP, uraian subbab | 71.015 byte |

Pemeriksaan sumber: keduanya UTF-8. File SD mencantumkan 15 subbab dan daftar aktualnya 15. File SMP menyebut “15 Sub Bab Lengkap” tetapi daftar aktual berisi **17 subbab** (1.1–1.3, 2.1–2.6, 3.1–3.6, 4.1–4.2). Perbaiki judul/jumlah tersebut hanya pada tahap revisi yang diizinkan.

## 3. Sumber resmi dan ketentuan TKA

### 3.1 Acuan primer yang diperiksa

1. Halaman resmi Pusmendik — kerangka TKA Matematika SD: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
2. Halaman resmi Pusmendik — kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
3. Peraturan Kepala BSKAP Nomor 47 Tahun 2025 tentang Kerangka Asesmen TKA SD/MI dan SMP/MTs: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
4. Buletin Asesmen Pusmendik Vol. 27 Tahun 2025: https://pusmendik.kemendikdasmen.go.id/uploads/buletin/2025_12_Buletin_Asesmen_Vol_27_2025.pdf
5. Siaran pers Kemendikdasmen tentang TKA 2027: https://www.kemendikdasmen.go.id/download/file/2391

### 3.2 Muatan dan kompetensi

**SD:** elemen Bilangan, Geometri dan Pengukuran, serta Data. Kerangka menyatakan kemampuan pengetahuan matematika, representasi matematis, penalaran, pemecahan masalah, dan koneksi matematis. Materi disajikan dalam konteks matematika maupun keseharian.

**SMP:** elemen Bilangan, Aljabar, Geometri dan Pengukuran, serta Data dan Peluang. Penggunaan logika matematika diintegrasikan pada tiap elemen; soal dapat memakai konteks matematika dan keseharian.

TKA tidak hanya menguji hitung rutin. Perlu latihan pada level Pengetahuan dan Pemahaman, Aplikasi, dan Penalaran. Proses berpikir dapat meliputi menghitung, memahami informasi, mengidentifikasi/mengelompokkan, memodelkan, memecahkan masalah, mengevaluasi strategi, menyimpulkan, dan melakukan generalisasi sesuai jenjang dan sub-elemen.

### 3.3 Jadwal TKA 2027

Siaran pers resmi Kemendikdasmen yang diperiksa pada 30 Desember 2026 menyatakan:
- SMP/MTs: **29 Maret–1 April 2027**;
- SD/MI: **5–8 April 2027**;
- pengumuman hasil: **10 Mei 2027**.

Sumber: https://www.kemendikdasmen.go.id/download/file/2391

Tanggal ini menggantikan tanggal yang sempat disebut di analisis percakapan sebelumnya. Verifikasi ulang sumber pemerintah sebelum menyusun kalender rinci karena jadwal bisa diperbarui. Jangan menyebut adanya kisi-kisi khusus 2027 yang menggantikan kerangka resmi tanpa menemukan dokumen resmi yang eksplisit.

## 4. Audit cakupan materi SD

| Subbab sumber SD | Status baseline (audit awal) | Temuan dan arahan baseline |
|---|---|---|
| 1.1 Pecahan Senilai | Sesuai | Perkuat gambar, batang pecahan, garis bilangan, dan simbol. |
| 1.2 Perbandingan dan Pengurutan Pecahan | Sesuai | Ajarkan alasan perbandingan, bukan hanya kali silang. |
| 1.3 Relasi Bentuk Pecahan | Sesuai | Hubungkan pecahan sederhana, desimal, persen melalui representasi. |
| 1.4 Operasi Bilangan Cacah | Sesuai | Tambah operasi kombinasi, interpretasi sisa, dan konteks. |
| 1.5 Operasi Bilangan Pecahan | Perlu revisi batasan | Kerangka SD menyebut tambah/kurang pecahan serta kali/bagi pecahan dengan bilangan asli. Contoh pecahan × pecahan dan pecahan ÷ pecahan bukan contoh utama keterampilan eksplisit tersebut. |
| 1.6 KPK, FPB, dan Faktor | Sesuai | Perkaya pemodelan kontekstual dan interpretasi. |
| 2.1 Bangun Datar | Sebagian sesuai | Pastikan ragam bentuk dan sifat yang perlu dikenali tertangani. |
| 2.2 Bangun Ruang dan Visualisasi | Perlu penguatan besar | Kompetensi eksplisit mencakup konstruksi bangun ruang dan visualisasi spasial dari depan, atas, samping. Sumber lebih banyak menghafal sisi/rusuk/titik sudut. |
| 2.3 Satuan Panjang | Sesuai, perlu integrasi | Hubungkan konversi dengan estimasi dan masalah pengukuran. |
| 2.4 Satuan Volume dan Berat | Tidak lengkap | Lengkapi satuan pengukuran yang relevan; bedakan massa dan berat secara ilmiah. Liter/ml bukan satu-satunya representasi volume. |
| 2.5 Waktu dan Kecepatan | Sesuai, perlu pendalaman | Perkuat pemodelan durasi dan laju dalam konteks. |
| 2.6 Keliling, Luas, dan Volume | Tidak lengkap | Pemetaan rumus/konteks bangun datar dan bangun ruang belum cukup; periksa per bagian terhadap kerangka aktif. |
| 2.7 Sudut dan Penaksiran | Sebagian sesuai | Soal penaksiran membutuhkan gambar/stimulus visual yang nyata dan jelas. |
| 3.1 Penyajian Data | Tidak lengkap | Perkuat tabel, piktogram, diagram batang, dan representasi eksplisit lain pada matriks aktif. |
| 3.2 Interpretasi Data | Perlu pendalaman | Lebihkan membaca, membandingkan, menyimpulkan, dan menggunakan data; jangan otomatis memasukkan seluruh statistik SMP ke inti SD. |

### 4.1 Batasan khusus operasi pecahan SD

**Status tindak lanjut:** bagian ini adalah temuan baseline, bukan status terkini seluruh materi. Subbab 1.1–1.3 telah direvisi dan lulus audit desain menurut §30.27. Baris 1.5 tetap merupakan arahan yang belum ditutup oleh batch 1.1–1.3; audit dan revisi operasi pecahan 1.5 harus dilakukan sebagai batch tersendiri. Baris 1.4, 1.6, dan subbab 2.x–3.x juga tidak otomatis dianggap final hanya karena tercantum dalam tabel baseline.

Kerangka resmi mencantumkan:
- pecahan senilai menggunakan gambar dan simbol;
- perbandingan dan pengurutan pecahan;
- relasi pecahan sederhana, desimal, dan persen;
- operasi empat hitung bilangan cacah;
- tambah/kurang pecahan;
- kali/bagi pecahan dengan bilangan asli;
- kelipatan, faktor, KPK, FPB bilangan asli.

Arahan: pertahankan tambah pecahan; tambah pengurangan; tambah contoh pecahan dikali bilangan asli dan pecahan dibagi bilangan asli. Contoh (2/5 	imes 3/4) serta (3/4 div 1/2) benar secara matematika, tetapi jangan dipakai sebagai contoh inti kompetensi pecahan TKA SD yang dinyatakan eksplisit. Bila ingin dipertahankan, labeli sebagai pengayaan dan minta persetujuan pemilik materi.

### 4.2 Visualisasi spasial SD

Buat stimulus yang menguji:
- tampak depan, atas, dan samping;
- membangun atau membaca susunan kubus satuan;
- jumlah kubus jika seluruh informasi memadai;
- hubungan representasi 3D dan 2D.

Gambar harus disertakan, tidak ambigu, dan semua informasi yang dibutuhkan terlihat.

## 5. Audit cakupan materi SMP

| Subbab sumber SMP | Status awal | Temuan dan arahan |
|---|---|---|
| 1.1 Sifat Bilangan | Tidak lengkap | Tambahkan perbandingan/sifat bilangan, operasi, faktorisasi prima, bilangan rasional/irasional, pangkat bulat, bentuk akar, notasi ilmiah. |
| 1.2 Estimasi | Sesuai, perlu pendalaman | Tambah angka kompatibel, pemeriksaan kewajaran, estimasi batas, alasan pemilihan pembulatan. |
| 1.3 Rasio | Perlu perluasan | Cakup skala, proporsi, laju perubahan, senilai dan berbalik nilai. |
| 2.1 Persamaan Linear | Sesuai | Pastikan fokus pada persamaan linear satu variabel dan pemodelan. |
| 2.2 Pertidaksamaan Linear | Sesuai | Fokus satu variabel; perhatikan domain/arti variabel di soal kontekstual. |
| 2.3 SPLDV | Sesuai | Tambah interpretasi solusi dan pemodelan. |
| 2.4 Operasi Aljabar | Perlu konsistensi | Cakup bentuk aljabar dan sifat komutatif, asosiatif, distributif; tambah contoh non-rutin. |
| 2.5 Fungsi | Tidak lengkap | Tambahkan relasi, domain, kodomain, range, diagram panah, tabel, pasangan berurutan, grafik/representasi sesuai matriks. |
| 2.6 Barisan Bilangan | Tidak lengkap | Kerangka mencantumkan barisan berhingga dan deret berhingga; sumber hanya mengajarkan pola/suku ke-n. |
| 3.1 Sudut | Sesuai, perlu kelengkapan visual | Perkuat sudut garis berpotongan, sejajar/transversal, sudut segitiga, notasi dan diagram. |
| 3.2 Pythagoras | Sesuai | Tambah konteks/pemodelan dan verifikasi kecukupan variasi soal. |
| 3.3 Kesebangunan | Perlu revisi konsep | Tambahkan kekongruenan; kriteria kesebangunan AA, SAS, SSS dengan korespondensi yang benar. |
| 3.4 Bangun Ruang | Tidak lengkap | Kerangka menyebut jaring-jaring prisma, tabung, limas, kerucut. Sumber dominan unsur sisi/rusuk/titik sudut. |
| 3.5 Transformasi Geometri | Perlu verifikasi batasan | Jangan memberi porsi inti tanpa memeriksa matriks TKA aktif. Jika tidak eksplisit, pertimbangkan prasyarat/pengayaan. |
| 3.6 Luas dan Volume Bangun Ruang | Perlu verifikasi cakupan | Rumus umum tabung, kerucut, bola pada prinsipnya benar; verifikasi bagian yang termasuk batasan TKA aktif sebelum menjadikannya inti. |
| 4.1 Statistika | Perlu perluasan | Perkuat interpretasi/perbandingan dua kelompok data bila tercantum pada matriks aktif. |
| 4.2 Peluang | Perlu pendalaman | Tambahkan frekuensi relatif/empiris; bedakan peluang teoretis dan hasil percobaan. |

Setiap subtopik nantinya harus diberi klasifikasi: **inti TKA eksplisit**, **prasyarat/pendukung**, atau **pengayaan**. Materi kurikulum sekolah yang lebih luas tidak otomatis menjadi kisi-kisi eksplisit TKA, namun juga tidak otomatis harus dihapus.

## 6. Audit teori, definisi, soal, dan hitungan — temuan konkret

Banyak hitungan yang tercantum telah menghasilkan jawaban benar, tetapi belum ada sertifikasi bahwa seluruh butir telah diverifikasi secara formal satu per satu. Daftar di bawah ini mencatat temuan awal.

### 6.1 SD

| Topik | Temuan | Arahan |
|---|---|---|
| Relasi bentuk pecahan | Kalimat pecahan campuran “dipakai kalau pembilang lebih besar dari penyebut” terlalu sederhana. | Jelaskan pecahan tak wajar dan bentuk campuran sebagai representasi nilai yang sama. |
| Operasi pecahan | Contoh × pecahan dan ÷ pecahan tidak sesuai sebagai contoh utama batasan eksplisit TKA SD. | Ganti dengan operasi pecahan terhadap bilangan asli atau pindahkan ke pengayaan setelah persetujuan. |
| Bangun datar | Definisi trapesium “tepat satu pasang sisi sejajar” bergantung konvensi inklusif/eksklusif. | Nyatakan dan gunakan konvensi yang konsisten dengan sumber kurikulum rujukan. |
| Bangun ruang | Istilah rusuk tabung/kerucut bergantung definisi rusuk lengkung pada konvensi sekolah. | Nyatakan istilah secara konsisten; bedakan rusuk lengkung dan garis lurus bila relevan. |
| Volume/massa | 1 ml = 1 gram hanya pendekatan untuk air dalam kondisi biasa; tidak berlaku umum untuk minyak atau benda lain. Massa dan berat tercampur. | Nyatakan batas pendekatan air; gunakan istilah massa secara ilmiah dan jelaskan bahasa sehari-hari. |
| Taksiran sudut | “L terbalik sedikit melebar” tidak dapat diverifikasi tanpa gambar. | Sertakan stimulus visual atau ubah menjadi pertanyaan konseptual. |
| Penyajian data | Soal “diagram batang yang benar” tidak menyertakan gambar/pilihan diagram; ada salah ketik “Digram Garis”. | Lengkapi diagram/pilihan dan perbaiki ejaan. |
| Interpretasi data | Perhitungan mean/median/modus pada contoh benar, tetapi interpretasi dan kesimpulan dari data sedikit. | Tambahkan soal mengambil kesimpulan yang didukung/tidak didukung data. |

Pemeriksaan hitung SD yang sudah dilakukan:
- (24	imes15=360) benar.
- (156div12=13) benar.
- sisa (48div7=6) benar.
- (1/3+1/4=7/12) benar.
- (2/5	imes3/4=3/10) benar secara matematika, tetapi bukan contoh inti TKA SD yang sesuai batasan tersebut.
- (3/4div1/2=3/2) benar secara matematika, tetapi bukan contoh inti TKA SD yang sesuai batasan tersebut.
- KPK(4,6,8)=24; FPB(24,36)=12 benar.
- jumlah panjang semua rusuk balok 6×4×3: (4(6+4+3)=52) cm benar.
- 2,5 L=2.500 ml; 3.500 kg=3,5 ton benar.
- durasi 08.45–11.20=2 jam 35 menit benar.
- volume akuarium 50×30×40=60.000 cm³=60 L benar.
- 25% dari 80=20; total penjualan buah=100 kg benar.
- mean 70,80,60,90,75=75; median data tinggi 149 cm benar.

### 6.2 SMP

| Topik | Temuan | Arahan |
|---|---|---|
| Estimasi harga | 23 kg dibulatkan ke 20 kg dan Rp12.500 ke Rp10.000 menghasilkan Rp200.000, sedangkan nilai sebenarnya Rp287.500. Terlalu kasar/bias tanpa penjelasan tujuan. | Pilih pembulatan yang lebih representatif atau jelaskan sebagai estimasi kasar/batas bawah. |
| Estimasi penjumlahan | Pembulatan masing-masing 7.506→7.500 dan 2.491→2.500 menghasilkan 10.000. Benar untuk estimasi per bilangan; jumlah eksak 9.997 yang dibulatkan ke ratusan juga 10.000. | Perjelas redaksi: pembulatan masing-masing bilangan sebelum menjumlahkan. |
| Pertidaksamaan geometri | Hasil (x<4) benar secara aljabar, tetapi lebar (x) dan panjang (2x+3) harus positif. | Jawaban lengkap: (0<x<4). |
| Aturan tanda pertidaksamaan | “Kalau ketemu negatif, tanda harus dibalik” terlalu umum. | Nyatakan pembalikan hanya terjadi ketika kedua ruas dikali/dibagi bilangan negatif. |
| Kesebangunan | “Sisi sebanding” harus menyebut seluruh sisi yang bersesuaian; korespondensi sudut harus tepat. | Ajarkan AA, SAS, SSS dan pasangan yang bersesuaian. Bedakan kongruen dan sebangun. |
| Jaring-jaring kerucut | Selimut kerucut bukan selalu setengah lingkaran. Secara umum selimut menjadi juring lingkaran. | Perbaiki definisi dan jelaskan sudut pusat bergantung ukuran kerucut. |
| Transformasi | Rotasi disebut tetapi tidak ada rumus/contoh. | Lengkapi hanya bila diputuskan relevan terhadap kerangka aktif atau beri label pengayaan. |
| Luas/volume | Contoh hanya volume tabung, volume kerucut, luas permukaan bola. | Petakan tiap rumus terhadap kerangka aktif; hindari klaim seluruhnya inti tanpa bukti. |
| Statistika | Contoh mean/median/modus/range satu dataset; belum ada pembandingan dua kelompok. | Tambah analisis komparatif jika sesuai kerangka aktif. |
| Peluang | Peluang teoritis dan frekuensi harapan ada; frekuensi relatif/empiris belum ada. | Tambahkan data percobaan dan bandingkan frekuensi relatif dengan peluang teoretis. |
| Jumlah subbab | Judul menyebut 15, daftar aktual 17. | Rekonsiliasi judul/metadata pada revisi yang diizinkan. |

Pemeriksaan hitung SMP yang sudah dilakukan:
- 25×17×4=1.700 benar.
- 99×15=1.485 benar.
- 48×53≈50×50=2.500 benar sebagai estimasi pembulatan puluhan; nilai eksak 2.544.
- 8 buku dari harga 5 buku Rp25.000 = Rp40.000 benar.
- 12 pekerja×10 hari=120 hari-orang; 15 pekerja memerlukan 8 hari, dengan asumsi produktivitas tetap, benar.
- skala 1:500.000, jarak peta 4 cm=20 km benar.
- 5x−12=3x+4 menghasilkan x=8 benar.
- SPLDV x+y=10 dan x−y=4 menghasilkan x=7,y=3 benar.
- SPLDV 2x+3y=12 dan x+y=5 menghasilkan x=3,y=2 benar.
- 4x(x+3)=4x²+12x benar.
- f(4)=7 untuk 3x−5; a=4 untuk f(a)=9 pada 2a+1; h(−3)=11 benar.
- aritmetika U10=39; geometri U6=486; 55 adalah suku ke-11 benar.
- sudut dalam sepihak 70° menghasilkan 110°; sudut segitiga ketiga 70° benar.
- Pythagoras 6-8-10, 5-12-13, dan tangga 3-4-5 benar.
- rasio sisi 2:3 membuat rasio luas 4:9; luas besar 45 cm² jika luas kecil 20 cm² benar.
- tinggi pohon dari bayangan 15 m benar.
- EF=15 cm benar jika korespondensi A↔D, B↔E, C↔F dinyatakan.
- prisma segiempat 6 sisi/12 rusuk/8 titik; limas segitiga 4/6/4; limas 5 sisi =8 rusuk/5 titik benar.
- translasi (5,1), refleksi terhadap Y menjadi (2,4), dilatasi koordinat faktor 2 benar.
- volume tabung 1.540 cm³; volume kerucut 301,44 cm³; luas permukaan bola 2.464 cm² benar.
- mean 80; median 162,5; modus 12; range 3 benar.
- peluang dadu genap 1/2; bola biru 3/10; frekuensi harapan koin 50 dari 100 benar dengan asumsi adil.

**Batas audit:** temuan hitung ini adalah pemeriksaan contoh yang terbaca dan struktur isi, bukan bukti semua butir sudah diuji otomatis. Fase QA harus memeriksa setiap butir, termasuk jawaban, satuan, pembulatan, stimulus, dan kemungkinan multi-tafsir.

## 7. Standar validasi cara cepat

Setiap cara cepat harus mencantumkan:
1. prinsip/sifat matematika yang mendasari;
2. kondisi/batas penggunaan;
3. penjelasan atau bukti singkat;
4. contoh penggunaan;
5. potensi kondisi saat metode tidak tepat/tidak efisien;
6. cara mengecek hasil;
7. metode konseptual/alternatif.

Metode yang pada prinsipnya sahih, dengan syarat tepat:
- kali silang membandingkan pecahan dengan penyebut positif;
- penyamaan penyebut memakai KPK;
- pengelompokan perkalian memakai komutatif/asosiatif;
- 99=100−1 memakai distributif;
- membagi pecahan dengan mengalikan kebalikan pembagi (pembagi bukan nol);
- KPK untuk jadwal berulang dengan periode tetap;
- FPB untuk pembagian maksimum sama rata;
- total kerja tetap pada perbandingan berbalik nilai hanya jika produktivitas dan kondisi konstan;
- eliminasi/substitusi SPLDV;
- substitusi fungsi;
- tripel Pythagoras;
- rasio luas adalah kuadrat rasio sisi pada bangun sebangun.

Perbaikan redaksi:
- tanda pertidaksamaan dibalik hanya ketika kedua ruas dikali/dibagi bilangan negatif;
- pecahan campuran dijelaskan melalui pecahan tak wajar;
- estimasi harus mempertimbangkan tujuan dan ketelitian;
- 1 ml≈1 g hanya sebagai pendekatan massa air;
- kali silang bukan pengganti pemahaman visual pecahan;
- rasio kesebangunan harus menetapkan korespondensi.

## 8. Riset pedagogi dan metode pengajaran

### 8.1 Concrete–Representational–Abstract (CRA)
Urutan:
1. Concrete: benda/manipulatif (kertas lipat, fraction strips, kubus satuan, alat ukur).
2. Representational: gambar, diagram, garis bilangan, tabel, jaring-jaring.
3. Abstract: simbol, operasi, rumus, notasi formal.

CRA bukan aturan bahwa semua soal harus memakai benda fisik; pilih representasi yang membantu dan kurangi dukungan bertahap.

### 8.2 Worked examples dan faded guidance
- Tampilkan contoh lengkap dengan alasan tiap langkah.
- Berikan contoh kedua dengan beberapa langkah dikosongkan.
- Lanjutkan latihan mandiri.
- Variasikan konteks setelah prosedur dipahami.

### 8.3 Error analysis
Berikan contoh kesalahan siswa yang realistis. Minta siswa menentukan salah/benar, menunjukkan langkah salah, menerangkan miskonsepsi, memperbaiki dan memeriksa kembali. Misalnya (1/2+1/3=2/5), gunakan gambar untuk menjelaskan mengapa penyebut tidak dijumlah langsung.

### 8.4 Retrieval practice dan spaced review
- Sisipkan kuis singkat materi lama pada sesi berikutnya.
- Campur materi terdahulu dengan materi baru secara bertahap.
- Gunakan kuis kumulatif per rumpun.
- Ulangi prasyarat yang sering terlupakan, dengan umpan balik bermakna.

### 8.5 Penalaran dan konteks
Setiap topik idealnya mempunyai soal representasi/identifikasi, prosedural, aplikasi konteks, penalaran/non-rutin, serta evaluasi strategi atau analisis kesalahan. Sesuaikan proporsi dengan kompetensi, bukan kuota tetap.

### 8.6 Referensi pedagogi
- EEF, *Improving Mathematics in Key Stages 2 and 3*: https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/maths-ks-2-3
- IES, *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades*: https://ies.ed.gov/ncee/wwc/PracticeGuide/26
- EEF Teaching and Learning Toolkit — Maths: https://educationendowmentfoundation.org.uk/education-evidence/teaching-learning-toolkit/maths

Metode ini adalah rekomendasi pedagogis berbasis riset, bukan jaminan peningkatan skor tanpa evaluasi. Pilih sesuai usia, prasyarat, dan tujuan.

## 9. Standar struktur satu unit materi

Pada tahap revisi yang diizinkan, setiap subbab sebaiknya berisi:
1. Identitas topik, elemen, sub-elemen dan status cakupan.
2. Tujuan belajar terukur.
3. Prasyarat.
4. Pemantik/konteks.
5. Konsep inti dalam bahasa siswa.
6. Representasi visual/model.
7. Definisi, sifat, rumus dan syarat penggunaan.
8. Contoh penyelesaian dengan alasan setiap langkah.
9. Cara cepat yang terbukti dan memiliki batasan.
10. Kesalahan umum/miskonsepsi.
11. Latihan pemahaman, aplikasi, dan penalaran.
12. Pembahasan dan umpan balik.
13. Ringkasan dan retrieval practice.
14. Status QA.

Panjang materi boleh berbeda. Akurasi dan tujuan belajar lebih penting daripada jumlah halaman.

## 10. Standar bank soal

Setiap butir nantinya mempunyai:
- ID;
- jenjang, elemen, sub-elemen, topik;
- tujuan belajar;
- label inti TKA/prasyarat/pengayaan;
- level kognitif;
- stimulus/informasi lengkap;
- tipe soal dan opsi;
- kunci;
- pembahasan;
- alasan pengecoh;
- kesulitan/waktu internal jika dibutuhkan;
- sumber atau dasar konstruksi;
- status pemeriksaan matematika dan editorial.

Kriteria:
- soal dapat dijawab dari informasi yang tersedia;
- gambar yang dirujuk harus benar-benar ada;
- satuan, notasi, tanda desimal, dan pembulatan konsisten;
- kunci tidak ambigu;
- pengecoh merepresentasikan miskonsepsi masuk akal;
- soal penalaran meminta analisis, evaluasi, generalisasi, atau kesimpulan, bukan sekadar hitungan panjang;
- kunci dan pembahasan dihitung/verifikasi secara independen.

## 11. Rencana H5P/LMS — belum dimulai dan perlu persetujuan

H5P belum dibuat. Setelah materi induk disetujui dan lulus QA, opsi:
- Interactive Book untuk satu unit;
- Course Presentation untuk penjelasan bertahap;
- Drag and Drop untuk relasi/klasifikasi;
- Image Hotspots untuk geometri;
- Fill in the Blanks untuk melengkapi langkah;
- Multiple Choice untuk cek pemahaman dan miskonsepsi;
- Question Set untuk evaluasi campuran;
- Interactive Video untuk checkpoint.

Aktivitas harus mempunyai tujuan belajar dan umpan balik yang menjelaskan alasan. Visual perlu jelas, kontras, label terbaca, tidak hanya mengandalkan warna. Uji keyboard, teks alternatif, navigasi, skor, pelaporan, dan kompatibilitas LMS pada tahap integrasi. H5P adalah lapisan interaksi; materi induk tervalidasi tetap sumber kebenaran.

## 12. Roadmap terpadu (dipelihara di dokumen ini; jangan dibuat file roadmap terpisah)

| Fase | Pekerjaan | Catatan/keluaran di dokumen ini | Gerbang |
|---|---|---|---|
| Phase 0 — Baseline | Inventaris, simpan sumber, mapping awal, audit gap | Audit dan daftar temuan di atas | Berkas sumber utuh dan temuan awal tercatat |
| Phase 1 — Kurikulum | Rekonsiliasi setiap topik dengan matriks resmi | Perbarui tabel cakupan | Status inti/prasyarat/pengayaan jelas |
| Phase 2 — Mathematical QA | Periksa semua teori, definisi, rumus, cara cepat dan hitungan | Catat koreksi dan bukti | Tidak ada kesalahan kritis; setiap butir punya status |
| Phase 3 — Pedagogy | Perbaiki penjelasan, urutan konsep dan visual | Catat hasil review topik | Sesuai usia/prasyarat dan dapat dipahami |
| Phase 4 — Assessment | Susun/perbaiki soal dan pembahasan | Catat mutu bank soal | Stimulus, kunci, pengecoh, level tervalidasi |
| Phase 5 — H5P preparation | Storyboard dan pemetaan aktivitas | Catat spesifikasi/status di sini | Disetujui pengguna sebelum produksi |
| Phase 6 — Acceptance | Audit kurikulum, matematika, pedagogi, soal, aksesibilitas, LMS | Catat hasil final di sini | Semua gate lulus dan pengguna menyetujui |

Pekerjaan paralel setelah struktur dan batasan disepakati: stream kurikulum SD/SMP, QA matematika SD/SMP, pedagogi, dan asesmen. Ketergantungan harus dihormati: finalisasi konten menunggu cakupan resmi dan definisi topik.

## 13. Kriteria penerimaan topik

| Pemeriksaan | Kriteria lulus |
|---|---|
| Kurikulum | Ada acuan resmi; label inti/prasyarat/pengayaan jelas |
| Tujuan | Terukur |
| Prasyarat | Dinyatakan dan tidak ada lompatan konsep |
| Definisi | Benar dan tidak ambigu |
| Rumus/sifat | Benar; simbol, satuan, dan syarat jelas |
| Hitungan | Dicek ulang independen |
| Cara cepat | Sahih, dibuktikan dan dibatasi syaratnya |
| Representasi | Visual/diagram konsisten dengan simbol |
| Contoh | Menjelaskan alasan, bukan hanya prosedur |
| Latihan | Memuat pemahaman, aplikasi, penalaran |
| Kunci | Pembahasan dan distraktor konsisten |
| Bahasa | Sederhana dan istilah konsisten |
| Aksesibilitas | Visual terbaca, label/alt text, tidak hanya warna |
| H5P | Tujuan, interaksi, feedback, tracking benar (tahap produksi) |
| Status | Reviewer/tanggal/bukti dicatat |

Status: `NOT_STARTED`, `IN_REVIEW`, `REVISION_REQUIRED`, `VERIFIED`, `READY_FOR_LMS`, `BLOCKED`. Status kurikulum, matematika, pedagogi dan produksi harus dilaporkan terpisah.

## 14. Prioritas

**P0 — wajib sebelum klaim sesuai TKA**

SD:
1. Perbaiki batasan operasi pecahan.
2. Lengkapi visualisasi spasial tampak depan/atas/samping.
3. Tambahkan representasi/konstruksi bangun ruang.
4. Lengkapi pengukuran dan satuan volume/massa.
5. Petakan luas/keliling/volume dengan benar sesuai matriks.
6. Pastikan data dan interpretasinya lengkap.

SMP:
1. Lengkapi bilangan real, faktorisasi prima, pangkat bulat, akar dan notasi ilmiah.
2. Lengkapi rasio: skala, proporsi, laju perubahan, senilai/berbalik nilai.
3. Lengkapi domain/kodomain/range dan representasi fungsi.
4. Lengkapi barisan dan deret berhingga.
5. Lengkapi kekongruenan/kesebangunan, Pythagoras, relasi sudut, jaring-jaring bangun ruang.
6. Lengkapi data/peluang sesuai matriks aktif.

**P1 — matematika dan pedagogi**
1. Koreksi jaring-jaring kerucut menjadi juring, bukan selalu setengah lingkaran.
2. Perbaiki domain pertidaksamaan.
3. Perjelas kriteria kesebangunan/kekongruenan.
4. Perbaiki estimasi terlalu kasar dan redaksi.
5. Perjelas pecahan campuran, massa/berat, dan pendekatan ml-gram.
6. Lengkapi stimulus visual hilang.
7. Perbaiki ejaan, notasi, satuan.
8. Terapkan CRA, worked examples, faded guidance, error analysis dan spaced review.

**P2 — produksi mutu (belum dilakukan)**
1. Bank soal terstruktur dan pembahasan.
2. Aset visual orisinal.
3. Storyboard H5P.
4. Uji aksesibilitas dan UX.
5. Uji integrasi LMS hanya setelah diizinkan.

## 15. Status baseline

| Area | Status | Catatan |
|---|---|---|
| Repository | Tersedia | Repo baru/kosong saat baseline; default branch `main` |
| Folder materi matematika | Baseline | Semua file ditempatkan di folder tunggal |
| HTML SD | Sumber tersimpan | Tidak diedit |
| HTML SMP | Sumber tersimpan | Tidak diedit |
| Audit kerangka TKA | IN_REVIEW | Halaman resmi/regulasi diperiksa 30 Desember 2026 |
| Audit hitungan | IN_REVIEW | Banyak sampel benar, belum seluruh butir diuji formal |
| Teori/definisi | REVISION_REQUIRED | Temuan SD dan SMP dicatat |
| Cakupan SD | REVISION_REQUIRED | Batasan pecahan, visualisasi, pengukuran, data |
| Cakupan SMP | REVISION_REQUIRED | Sejumlah sub-elemen resmi belum cukup |
| Pedagogi | REVISION_REQUIRED | Bahasa komunikatif baik; perlu visual, penalaran dan error analysis |
| Bank soal | NOT_STARTED | Contoh saat ini belum merupakan bank soal terstruktur |
| H5P | NOT_STARTED | Belum diproduksi |
| Integrasi LMS | NOT_STARTED | Belum dimulai |
| Persetujuan revisi/publikasi | BLOCKED | Belum diberikan |

## 16. Keputusan terbuka

1. Topik yang tidak disebut eksplisit dalam matriks TKA aktif akan diputuskan sebagai prasyarat/pengayaan atau dipertahankan berdasarkan bukti resmi.
2. Tetapkan konvensi definisi trapesium sesuai buku/kurikulum rujukan.
3. Tetapkan bahasa massa/berat yang akurat sekaligus sesuai tingkat SD.
4. Tetapkan rumus luas/volume inti berdasarkan matriks aktif, bukan asumsi.
5. Tetapkan blueprint jumlah/komposisi soal setelah cakupan final.
6. Tentukan format sumber konten jangka panjang; jangan membuat format/file baru sebelum izin.
7. Tentukan gerbang persetujuan sebelum HTML direvisi dan H5P diproduksi.

## 17. Catatan perubahan (bagian dari dokumen ini; bukan file terpisah)

- **30 Desember 2026 — Baseline awal:** catat dua HTML sumber, batas satu dokumen acuan, hasil audit cakupan SD/SMP, temuan teori/hitungan, metode pedagogi, sumber resmi, prioritas, roadmap, dan QA.
- Pembaruan selanjutnya ditambahkan di bagian ini dan pada tabel/status terkait. Dilarang membuat changelog lain.

---

**Instruksi operasional:** Sebelum melanjutkan pekerjaan, baca dokumen ini. Semua pembaruan dicatat di sini. Jangan menambah dokumen/file lain, mengedit HTML sumber, membuat H5P, membuat branch, atau deploy tanpa persetujuan eksplisit pengguna.


## 18. Phase 1 — Rekonsiliasi ulang dengan matriks resmi terkini (30 Desember 2026)

Bagian ini adalah koreksi dan penajaman atas audit awal di atas. Jika ada perbedaan dengan bagian 4–5 atau bagian lain sebelumnya, **bagian 18 ini yang berlaku** karena didasarkan pada penelusuran ulang halaman kerangka Pusmendik dan Buletin Asesmen Vol. 27.

### 18.1 Matriks resmi TKA SD — cakupan yang harus dipetakan

**A. Bilangan — Bilangan Rasional**
- Pecahan senilai menggunakan gambar dan simbol matematika.
- Perbandingan dan pengurutan bilangan pecahan.
- Relasi berbagai bentuk pecahan: pecahan sederhana, desimal, persen.
- Operasi tambah, kurang, kali, bagi bilangan cacah.
- Operasi tambah dan kurang bilangan pecahan; operasi kali dan bagi bilangan pecahan dengan bilangan asli.
- Kelipatan, faktor, KPK, FPB bilangan asli.

**B. Geometri dan Pengukuran — Objek Geometri**
- Bentuk bangun datar.
- Konstruksi bangun ruang dan visualisasi spasial: bagian depan, atas, samping.
- Batasan bentuk: bangun datar meliputi segitiga, segiempat, segi banyak; bangun ruang meliputi kubus, balok, dan gabungannya.

**C. Geometri dan Pengukuran — Pengukuran**
- Panjang benda dan hubungan satuan baku: mm, dm, cm, m, dam, hm, km.
- Volume benda dan hubungan satuan baku: ml, dl, cl, l, dal, hl, kl.
- Berat benda dan hubungan satuan baku: mg, dg, cg, g, dag, hg, kg.
- Waktu dan hubungan satuan: detik, menit, jam, hari, pekan, bulan, tahun.
- Laju perubahan/kecepatan.
- Keliling dan luas bangun datar: segitiga, segiempat, segi banyak.
- Volume bangun ruang: kubus, balok, dan gabungannya.
- Besar sudut dan penaksiran ukuran.

**D. Data — Penyajian dan Penggunaan Data**
- Penyajian data: gambar, piktogram, diagram batang, tabel frekuensi.
- Pengambilan informasi dan penggunaan data.

**Koreksi atas audit awal SD:**
1. Jangan mengajarkan mean, median, modus sebagai sub-elemen inti TKA SD hanya karena ada di materi SMP. Matriks SD yang diperiksa menyebut pengambilan informasi dan penggunaan data, bukan ukuran pemusatan data.
2. Diagram garis bukan salah satu bentuk yang disebut dalam daftar batasan penyajian data SD pada matriks resmi yang diperiksa; jangan masukkan sebagai target inti tanpa alasan kurikuler tambahan.
3. Tangga satuan SD harus lengkap seperti daftar di atas; jangan hanya mencontohkan satuan yang paling sering dipakai.
4. Batasan bentuk ruang kubus, balok, dan gabungannya harus tampak pada materi dan soal.
5. Pengukuran berat menggunakan tangga satuan massa yang dicantumkan matriks; jelaskan istilah “berat” yang dipakai di soal sekolah dan bedakan secara ilmiah dari massa.

### 18.2 Matriks resmi TKA SMP — cakupan yang harus dipetakan

**A. Bilangan — Bilangan Real**
- Perbandingan dan sifat-sifat bilangan.
- Operasi aritmetika pada bilangan.
- Estimasi/perkiraan hasil perhitungan.
- Faktorisasi prima bilangan asli.
- Rasio: skala, proporsi, laju perubahan.
- Perbandingan senilai dan berbalik nilai.
- Batasan jenis bilangan: bilangan bulat, rasional, irasional, berpangkat bulat, bilangan akar, notasi ilmiah.

**B. Aljabar**
- Persamaan dan pertidaksamaan linear satu variabel.
- Sistem persamaan linear dua variabel.
- Bentuk aljabar dan sifat komutatif, asosiatif, distributif.
- Relasi dan fungsi: domain, kodomain, range, serta penyajiannya.
- Barisan berhingga bilangan dan deret berhingga bilangan.

**C. Geometri dan Pengukuran — Objek Geometri**
- Hubungan antar-sudut oleh dua garis berpotongan dan dua garis sejajar yang dipotong garis transversal, termasuk besar sudut dalam segitiga.
- Teorema Pythagoras.
- Kekongruenan dan kesebangunan bangun datar.
- Jaring-jaring bangun ruang: prisma, tabung, limas, kerucut.

**D. Geometri dan Pengukuran — Transformasi Geometri**
- Transformasi tunggal: refleksi, translasi, rotasi, dilatasi terhadap titik, garis, dan bangun datar pada bidang.

**E. Geometri dan Pengukuran — Pengukuran**
- Keliling dan luas bangun datar: daerah segi banyak, lingkaran, dan daerah gabungannya.
- Volume bangun ruang: prisma, limas, dan bola.

**F. Data dan Peluang**
- Perumusan pertanyaan untuk mendapatkan data, penyajian, dan interpretasi data.
- Penentuan dan penaksiran mean, median, modus, dan range.
- Perbandingan ukuran pemusatan dan ukuran penyebaran beberapa kelompok data.
- Penyajian data meliputi diagram batang, diagram garis, diagram lingkaran, dan tabel.
- Peluang dan frekuensi relatif dari kejadian tunggal.

**Koreksi atas audit awal SMP:**
1. Transformasi geometri adalah cakupan eksplisit TKA SMP, bukan topik yang status intinya perlu diragukan. Lengkapi transformasi tunggal refleksi, translasi, rotasi, dilatasi terhadap titik, garis, dan bangun datar.
2. Volume bangun ruang yang disebut eksplisit untuk pengukuran SMP adalah **prisma, limas, dan bola**. Volume tabung dan kerucut tidak tercantum pada daftar volume tersebut. Namun jaring-jaring tabung dan kerucut tetap tercantum sebagai objek geometri. Jangan menyamakan kompetensi jaring-jaring dengan kompetensi menghitung volume.
3. Keliling/luas bangun datar mencakup segi banyak, lingkaran, dan daerah gabungan. Jangan membatasi latihan hanya pada rumus bangun datar dasar.
4. Data SMP wajib memuat perbandingan ukuran pemusatan dan penyebaran beberapa kelompok data, bukan hanya menghitung mean/median/modus satu kumpulan.
5. Peluang mencakup peluang dan frekuensi relatif kejadian tunggal; frekuensi harapan bukan pengganti latihan frekuensi relatif.
6. Level kognitif harus terlihat dalam soal: pengetahuan/pemahaman (menghitung, memahami informasi, mengelompokkan, mengidentifikasi), aplikasi (memodelkan, menerapkan, menginterpretasikan), penalaran (menganalisis, masalah nonrutin, mengevaluasi, menyimpulkan, generalisasi, justifikasi).

### 18.3 Sumber primer untuk rekonsiliasi

- Pusmendik TKA SD: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- Pusmendik TKA SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- Buletin Asesmen Pusmendik Vol. 27, halaman 20–21 (SD) dan 25–26 (SMP): https://pusmendik.kemendikdasmen.go.id/uploads/buletin/2025_12_Buletin_Asesmen_Vol_27_2025.pdf
- Peraturan Kepala BSKAP Nomor 47 Tahun 2025, kerangka asesmen TKA SD/MI dan SMP/MTs: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf

Halaman kerangka Pusmendik yang ditelusuri kembali pada 30 Desember 2026 menampilkan matriks di atas. Matriks resmi menjadi acuan; ringkasan sekunder tidak boleh menggeser batasan aslinya.

## 19. Penggunaan materi HTML sebagai bahan awal

File HTML SD/SMP yang disediakan pengguna merupakan bahan awal untuk memahami materi terdahulu. Pengguna memahami isi sumber tersebut dan sejak awal meminta pengembangan serta revisi. Karena itu, perbedaan antara HTML awal dan dokumen hasil revisi merupakan konsekuensi yang disengaja dari instruksi revisi, bukan anomali yang harus direkonsiliasi.

Ketentuan:
1. Gunakan isi HTML sebagai bahan referensi awal bila relevan dengan bab yang sedang dikerjakan.
2. Jangan melakukan provenance tracking, pemetaan asal setiap soal/contoh/tips, pencocokan nomor butir, raw-byte verification, checksum comparison, atau rekonsiliasi perbedaan HTML dengan naskah revisi.
3. Jangan menjadikan struktur HTML, kesamaan byte, ketersediaan raw file, atau keterlacakan item sebagai dimensi audit, gap, blocker, atau gerbang penerimaan.
4. Jangan mengubah HTML sumber kecuali pengguna secara terpisah meminta perubahan tersebut.
5. Kualitas dokumen hasil revisi dinilai langsung berdasarkan kebenaran matematika, kesesuaian TKA/CP, kelengkapan pengajaran, kualitas latihan/kunci, strategi, visual, dan konsistensi editorial.

Keputusan ini menghapus ketentuan lama tentang pemulihan integritas HTML sebagai pekerjaan wajib.

## 20. Status sumber dan materi

| Area | Status | Catatan |
|---|---|---|
| Kerangka resmi TKA SD | VERIFIED (framework) | Cakupan dirinci di §18.1. |
| Kerangka resmi TKA SMP | VERIFIED (framework) | Cakupan dirinci di §18.2. |
| Materi awal HTML SD/SMP | BAHAN REFERENSI AWAL | Dipakai untuk memahami materi yang diminta direvisi; tidak memerlukan provenance tracking atau rekonsiliasi. |
| Koreksi materi SD/SMP | DINILAI PADA DOKUMEN HASIL REVISI | Perbedaan dari HTML awal memang dapat terjadi karena instruksi pengembangan pengguna. |
| Produksi H5P/LMS | NOT STARTED | Menunggu materi final dan persetujuan terpisah. |

## 21. Catatan perubahan dokumen

- **30 Desember 2026 — Phase 1 framework reconciliation:** matriks SD dan SMP dirinci ulang dari halaman resmi Pusmendik dan Buletin Asesmen Vol. 27. Dikoreksi status transformasi SMP menjadi cakupan inti; volume SMP dibatasi ke prisma, limas, bola; data SD dipertegas tanpa mean/median/modus sebagai sub-elemen eksplisit.
- **30 Desember 2026 — Koreksi ruang lingkup sumber:** provenance, rekonsiliasi HTML, dan verifikasi raw byte tidak diperlukan. HTML digunakan sebagai bahan awal sesuai instruksi revisi pengguna; hasil revisi dinilai berdasarkan mutu isinya.


## 22. Phase 2 — Audit matematika dan isi materi: temuan tambahan dari raw HTML (30 Desember 2026)

Audit ini dilakukan pada unggahan raw HTML lokal yang tersedia, bukan pada salinan ekstraksi teks di GitHub. Temuan di bawah adalah koreksi tambahan yang dapat ditunjuk pada subbab sumber. Bagian ini melengkapi dan, jika ada perbedaan, memperjelas bagian 6–7.

### 22.1 Temuan matematika/konsep SD

| Lokasi | Temuan | Tingkat | Arahan koreksi |
|---|---|---|---|
| 1.4 Operasi Bilangan Cacah — definisi | Tertulis “semua bilangan bulat positif dimulai dari 0”. Ini kontradiktif karena bilangan positif tidak mencakup nol. | P1 konsep | Tulis: bilangan cacah adalah bilangan bulat tidak negatif, yaitu 0, 1, 2, 3, … |
| 1.3 Relasi Bentuk Pecahan | Pecahan campuran disebut dipakai ketika pembilang lebih besar dari penyebut. Ini tidak menjelaskan bahwa pecahan tak wajar dapat ditulis sebagai pecahan campuran, tetapi tidak wajib; keduanya representasi nilai yang sama. | P1 konsep | Definisikan pecahan tak wajar dan tunjukkan konversi dua arah; jangan menyatakan pecahan campuran sebagai satu-satunya bentuk saat pembilang lebih besar. |
| 2.1 Bangun Datar | Trapesium didefinisikan mempunyai tepat satu pasang sisi sejajar. Definisi ini bergantung pada konvensi eksklusif/inklusif yang dipakai buku/kurikulum. | P2 terminologi | Nyatakan konvensi dan konsisten dengan referensi sekolah yang digunakan. |
| 2.1 Bangun Datar | Tips “Ingingat” adalah salah ketik; beberapa jenis segiempat seperti layang-layang belum tampak dalam ringkasan. | P2 editorial/cakupan | Koreksi ejaan dan pastikan bentuk bangun datar yang diperlukan tercakup. |
| 2.2 Bangun Ruang dan Visualisasi | Kubus, balok, tabung, kerucut, bola dijelaskan, tetapi kompetensi TKA SD membatasi bangun ruang pada kubus, balok, dan gabungannya; visualisasi depan/atas/samping belum diajarkan lewat soal yang memadai. | P0 cakupan | Fokuskan latihan inti pada kubus, balok, gabungan, konstruksi dan tampak depan/atas/samping. Tabung/kerucut/bola dapat diberi label pengayaan bila tetap dipakai. |
| 2.4 Satuan Volume dan Berat | Ringkasan hanya memuat L/ml dan g/kg/ton, padahal matriks resmi memuat tangga satuan lengkap volume (ml, dl, cl, l, dal, hl, kl) dan berat (mg, dg, cg, g, dag, hg, kg). | P0 cakupan | Lengkapi seluruh relasi satuan; jelaskan konversi antar-langkah dan konteks. |
| 2.4 Satuan Volume dan Berat | “1 ml = 1 gram” ditulis sebagai hubungan untuk air murni tanpa menyebut bahwa ini pendekatan densitas pada kondisi tertentu. | P1 konsep | Tulis “sekitar 1 g” untuk 1 ml air pada kondisi biasa/pendekatan sekolah; jangan generalisasi ke zat lain. Bedakan massa dan berat. |
| 2.5 Waktu dan Kecepatan | Daftar waktu tidak memuat hubungan satuan secara lengkap; bulan tidak memiliki jumlah hari tetap. | P1 cakupan/ketelitian | Tambahkan detik-menit-jam-hari-pekan-bulan-tahun; untuk konversi bulan ke hari nyatakan asumsi kalender/konteks, jangan menetapkan satu nilai universal. |
| 2.6 Keliling, Luas, dan Volume | Penjelasan hanya memberi luas persegi panjang, keliling persegi, volume balok; contoh belum meliputi keliling/luas segitiga, segiempat, segi banyak dan volume kubus/balok/gabungan. | P0 cakupan | Buat peta rumus sesuai matriks SD dan latihan gabungan; jangan hanya satu contoh per jenis. |
| 2.7 Sudut dan Penaksiran — Soal 3 | Soal “huruf L terbalik sedikit melebar” tidak menyertakan diagram atau ukuran yang memungkinkan estimasi terverifikasi. | P1 stimulus | Sertakan ilustrasi yang jelas atau ubah soal menjadi pertanyaan konseptual dengan informasi cukup. |
| 3.1 Penyajian Data | Materi menyebut berbagai bentuk penyajian; matriks SD secara spesifik menyebut gambar, piktogram, diagram batang, tabel frekuensi. | P0 alignment | Pastikan keempat bentuk itu menjadi inti; diagram garis/lingkaran jangan dinyatakan sebagai target eksplisit SD tanpa dasar tambahan. |
| 3.2 Interpretasi Data | Materi memasukkan mean, median, modus. Ketiganya bukan sub-elemen eksplisit pada matriks SD yang diperiksa; target SD adalah mengambil informasi dan menggunakan data. | P0 alignment | Prioritaskan pertanyaan, pembacaan, interpretasi, perbandingan dan penggunaan data. Tempatkan statistik sebagai pengayaan jika tetap dipertahankan. |

### 22.2 Temuan matematika/konsep SMP

| Lokasi | Temuan | Tingkat | Arahan koreksi |
|---|---|---|---|
| 1.1 Sifat Bilangan | Isi saat ini terutama sifat komutatif, asosiatif, distributif. Cakupan resmi Bilangan Real lebih luas: jenis/perbandingan/sifat bilangan, operasi, estimasi, faktorisasi prima, rasio, senilai/berbalik nilai, bilangan bulat/rasional/irasional, pangkat bulat, akar, notasi ilmiah. | P0 cakupan | Tambah submateri yang hilang dan contoh berjenjang; jangan menyebut satu subbab ini sudah mewakili Bilangan Real. |
| 1.2 Estimasi — Soal 2 | 23 kg dibulatkan ke 20 kg dan Rp12.500 ke Rp10.000 menghasilkan Rp200.000, jauh di bawah nilai tepat Rp287.500. Strategi tidak menjelaskan bahwa estimasi sengaja sangat kasar atau batas bawah. | P1 strategi | Pilih pembulatan lebih representatif (mis. 23≈20 dan Rp12.500≈Rp13.000 menghasilkan sekitar Rp260.000) atau jelaskan tingkat kekasaran dan arah bias. |
| 1.3 Rasio | “Senilai = satu naik, yang lain naik” dan “berbalik nilai = satu naik, yang lain turun” belum cukup sebagai definisi; hubungan arah naik/turun saja tidak membuktikan proporsionalitas. | P1 konsep | Senilai: rasio dua besaran tetap (dengan konteks proporsional); berbalik nilai: hasil kali dua besaran tetap, dengan asumsi kondisi/produktivitas tetap. Sertakan tabel dan grafik bila sesuai. |
| 1.3 Rasio | Contoh pekerja dan waktu memerlukan asumsi kerja tetap, produktivitas sama, dan tidak ada faktor lain yang memengaruhi. | P1 syarat | Cantumkan asumsi sebelum memakai hasil kali pekerja×hari konstan. |
| 2.1 Persamaan Linear | Bentuk umum (ax+b=c) tidak menyebut (a\ne0). | P2 ketelitian | Nyatakan koefisien variabel tidak nol untuk persamaan linear satu variabel bentuk tersebut. |
| 2.2 Pertidaksamaan — tips | Penjelasan utama sudah benar bahwa tanda berbalik saat kedua ruas dikali/dibagi bilangan negatif, tetapi tips “Kalau ketemu negatif, tanda pertidaksamaan harus dibalik” bertentangan/terlalu umum. | P1 miskonsepsi | Ubah: tanda hanya dibalik ketika kedua ruas dikali atau dibagi bilangan negatif; tidak dibalik ketika sekadar menjumpai atau memindahkan suku negatif. |
| 2.2 Pertidaksamaan — Soal 3 | Diperoleh (x<4), tetapi (x) adalah lebar persegi panjang dan panjang (2x+3); dimensi harus positif. | P1 domain | Solusi kontekstual lengkap: (0<x<4). |
| 2.5 Fungsi | Definisi menyebut domain dan range, tetapi kodomain dan penyajian fungsi belum dibahas. | P0 cakupan | Tambahkan domain, kodomain, range; diagram panah, tabel, pasangan berurutan, dan representasi lain yang sesuai. |
| 2.6 Barisan Bilangan | Barisan aritmetika/geometri dan suku ke-n ada; deret berhingga belum dijelaskan atau dicontohkan. Istilah rasio disebut “rasio pembagi”, yang dapat menyesatkan. | P0 cakupan/P1 istilah | Tambahkan jumlah deret berhingga; gunakan “rasio” atau “pengali tetap” untuk barisan geometri, bukan “rasio pembagi”. |
| 3.1 Sudut | Istilah “bersebrangan dalam” salah eja; istilah baku yang digunakan adalah “berseberangan dalam”. | P2 editorial | Koreksi ejaan dan pertahankan diagram posisi sudut yang jelas. |
| 3.3 Kesebangunan | Kriteria “sisi-sisi bersesuaian sebanding” tidak menyebut bahwa ketiga pasang sisi harus sebanding (SSS); kriteria SAS perlu menyebut sudut apit. Materi kongruensi belum ada. | P0 cakupan/P1 konsep | Ajarkan AA, SAS (sudut apit), SSS (ketiga pasang sisi), dan kekongruenan sebagai bentuk khusus dengan ukuran sama. |
| 3.4 Bangun Ruang | Jaring-jaring kerucut disebut selalu setengah lingkaran. Secara umum selimut kerucut jika dibuka adalah juring lingkaran; sudut pusatnya bergantung pada jari-jari alas dan garis pelukis. | P1 kesalahan konsep | Koreksi definisi dan berikan ilustrasi juring; setengah lingkaran hanya kasus khusus. |
| 3.4 Bangun Ruang | Materi utama banyak membahas unsur sisi/rusuk/titik sudut, tetapi belum cukup menguji jaring-jaring prisma, tabung, limas, kerucut seperti yang tercantum dalam matriks. | P0 cakupan | Tambahkan latihan memilih, mengidentifikasi dan menghubungkan jaring-jaring dengan bangun ruang. |
| 3.5 Transformasi Geometri | Ringkasan menyebut translasi/refleksi/rotasi/dilatasi, tetapi contoh hanya translasi, refleksi sumbu Y, dan dilatasi; rotasi tidak mempunyai aturan/contoh. Cakupan resmi juga menyebut transformasi terhadap titik, garis, dan bangun datar. | P0 cakupan | Lengkapi rotasi dan transformasi tunggal pada titik, garis, bangun datar. Nyatakan pusat, arah dan besar sudut rotasi; pusat/faktor dilatasi; garis cermin. |
| 3.6 Luas dan Volume Bangun Ruang | Materi dan contoh berfokus volume tabung/kerucut serta luas permukaan tabung/kerucut/bola. Matriks TKA SMP yang diperiksa menyebut keliling/luas bangun datar (poligon, lingkaran, gabungan) serta **volume prisma, limas, bola**. | P0 mismatch | Susun ulang agar mencakup volume prisma, limas, bola; keliling/luas bangun datar dipetakan ke subbab pengukuran. Volume tabung/kerucut dan luas permukaan bangun ruang jangan diberi label inti TKA SMP tanpa acuan resmi tambahan. |
| 3.6 Perbandingan volume | “Volume bola sekitar dua pertiga tabung yang sama jari-jari dan tingginya” kurang jelas. Hubungan (V_{bola}=2/3 V_{tabung}) berlaku jika tabung memiliki jari-jari (r) dan tinggi (2r) (diameter bola). | P1 ketelitian | Nyatakan tinggi tabung sama dengan diameter bola; jangan menyebut “tinggi sama” tanpa menjelaskan objek pembanding. |
| 4.1 Statistika | Contoh hanya menghitung ukuran satu dataset. | P0 cakupan | Tambahkan perbandingan ukuran pemusatan dan penyebaran dari beberapa kelompok data. |
| 4.2 Peluang | Soal terakhir menghitung frekuensi harapan, tetapi belum melatih frekuensi relatif dari hasil percobaan nyata. | P0 cakupan | Tambahkan tabel hasil percobaan, frekuensi relatif, dan interpretasinya; bedakan dari peluang teoretis/frekuensi harapan. |

### 22.3 Hitungan sampel tambahan dan catatan keabsahan

- (25\times17\times4=1.700), (99\times15=1.485), (48\times53=2.544) benar; estimasi 2.500 pada pembulatan puluhan wajar.
- Harga tepat 23×Rp12.500 = Rp287.500; estimasi Rp200.000 pada contoh terlalu rendah tanpa label “estimasi kasar/batas bawah”.
- Skala 1:500.000 dan jarak peta 4 cm menghasilkan 20 km, benar.
- Pertidaksamaan soal persegi panjang: (2((2x+3)+x)<30\Rightarrow x<4) secara aljabar; setelah domain dimensi positif, (0<x<4).
- Kesebangunan soal luas: rasio sisi 2:3 memberi rasio luas 4:9; luas 20 cm² menjadi 45 cm², benar.
- Kesebangunan tiang/bayangan: (6/4=h/10\Rightarrow h=15) m, benar dengan asumsi sudut elevasi matahari sama pada waktu yang sama dan permukaan datar.
- Segitiga Pythagoras 6-8-10, 5-12-13, dan 3-4-5 benar.
- Volume tabung (r=7,t=10): 1.540 cm³ benar.
- Volume kerucut (r=6,t=8): 301,44 cm³ benar.
- Luas permukaan bola (r=14): 2.464 cm² benar.
- Namun kebenaran aritmetika contoh tidak otomatis berarti contoh tersebut berada dalam cakupan inti TKA SMP; cakupan harus dinilai terpisah.

### 22.4 Status Phase 2

| Jalur audit | Status | Sisa pekerjaan |
|---|---|---|
| Definisi dan teori SD | IN_REVIEW | Verifikasi seluruh subbab dan istilah |
| Perhitungan/soal SD | IN_REVIEW | Periksa seluruh butir satu per satu; belum dinyatakan lulus menyeluruh |
| Definisi dan teori SMP | IN_REVIEW | Verifikasi seluruh subbab dan syarat penggunaan |
| Perhitungan/soal SMP | IN_REVIEW | Periksa seluruh butir satu per satu; belum dinyatakan lulus menyeluruh |
| Alignment kurikulum | REVISION_REQUIRED | Materi yang berlebih/kurang perlu ditandai dan diputuskan |
| Pedagogi | REVISION_REQUIRED | Tambah visual, contoh terbimbing, variasi representasi, dan analisis kesalahan |
| Revisi HTML | BLOCKED | Belum ada izin mengubah sumber |
| Pemulihan raw HTML GitHub | BLOCKED | Konektor yang tersedia tidak menyediakan transfer file lokal raw; perlu jalur unggah raw yang mempertahankan byte |



### 22.5 Temuan tambahan dari pemeriksaan seluruh kartu soal

Pemeriksaan struktur HTML menunjukkan 15 kartu subbab SD dan 17 kartu subbab SMP; sebagian besar subbab memuat tiga kartu soal, sedangkan subbab KPK/FPB SD memuat tiga kartu soal. Jawaban hitungan yang ditampilkan pada sampel yang diperiksa secara umum sesuai dengan operasi yang ditulis. Namun, berikut temuan tambahan yang perlu masuk daftar koreksi:

| Lokasi | Temuan | Arahan |
|---|---|---|
| SMP 3.4 Bangun Ruang — Tips Soal 1 | Pernyataan “Prisma segiempat = balok” tidak selalu benar. Prisma segiempat dapat memiliki alas segiempat selain persegi panjang dan dapat berupa prisma miring; balok hanyalah kasus khusus prisma tegak beralas persegi panjang. | Hapus penyamaan tersebut. Nyatakan bahwa prisma segiempat memiliki 6 sisi, 12 rusuk, dan 8 titik sudut, sedangkan balok adalah salah satu bentuk khususnya. |
| SMP 3.4 Bangun Ruang — definisi prisma | Alas dan tutup disebut “sebangun”. Untuk prisma, dua bidang alas harus sejajar dan kongruen (sama bentuk dan ukuran), bukan sekadar sebangun. | Ubah menjadi “dua bidang alas yang sejajar dan kongruen”; sisi tegaknya berbentuk jajargenjang (untuk prisma tegak berbentuk persegi panjang). |
| SD 3.1 Penyajian Data — Soal 2 | Stimulus memakai diagram lingkaran, sedangkan bentuk penyajian yang disebut eksplisit dalam matriks TKA SD adalah gambar, piktogram, diagram batang, dan tabel frekuensi. | Diagram lingkaran dapat dipertahankan sebagai pengayaan/transfer, tetapi jangan menggantikan latihan inti pada bentuk yang disebut eksplisit. |
| SD 2.6 Keliling, Luas, dan Volume — ringkasan | Rumus “volume = panjang × lebar × tinggi” ditulis sebagai rumus umum, padahal bentuk tersebut khusus untuk balok. | Beri label “volume balok”; volume kubus (s^3); volume gabungan dihitung dari bagian-bagian yang sesuai. |
| SMP 3.6 Luas dan Volume Bangun Ruang — logika cepat | Perbandingan volume bola dengan tabung hanya benar bila tabung pembanding memiliki jari-jari sama dengan bola dan tinggi sama dengan diameter bola (2r). | Tambahkan syarat geometri secara eksplisit. |
| SD 3.2 Interpretasi Data — contoh mean/median/modus | Operasi hitung mean/median/modus yang ditampilkan benar, tetapi topik tersebut bukan sub-elemen eksplisit matriks TKA SD yang diperiksa. | Statuskan sebagai pengayaan, bukan inti, kecuali ada kerangka resmi yang diperbarui. |

Catatan cakupan soal: kesesuaian aritmetika tidak otomatis membuktikan kesesuaian asesmen. Contoh yang benar secara hitungan tetapi di luar daftar materi eksplisit perlu ditandai pengayaan/prasyarat dan tidak boleh menggeser latihan inti. Pemeriksaan seluruh butir secara independen tetap belum selesai dan statusnya IN_REVIEW.


## 23. Phase 3 — Full audit cara cepat, kelayakan usia, dan perbandingan pendekatan GASING (30 Desember 2026)

### 23.1 Prinsip penilaian

Cara cepat dinilai bukan hanya dari kecepatan atau hasil akhir. Setiap strategi harus:
1. benar secara matematis dan mempunyai alasan yang dapat dijelaskan;
2. sesuai prasyarat pengetahuan siswa SD kelas atas atau SMP;
3. menyatakan syarat/batas pemakaian dan kasus ketika strategi tidak efisien;
4. menghubungkan representasi konkret/visual ke simbol;
5. memberi kesempatan siswa memilih strategi, bukan memaksakan satu trik;
6. diikuti pemeriksaan kewajaran, penjelasan, dan soal transfer/nonrutin.

**Kesimpulan pedagogis:** mayoritas strategi yang ada di HTML dapat dipertahankan sebagai strategi alternatif, tetapi belum layak disajikan sebagai kumpulan “trik hafalan” tanpa syarat. Format yang direkomendasikan ialah: *pahami konsep → lihat metode standar → bandingkan cara cepat → tentukan kapan cocok → cek hasil → latihan variasi*. Kecepatan bukan tujuan tunggal; keluwesan, ketepatan, dan alasan pemilihan strategi lebih penting.

### 23.2 Audit cara cepat SD

| Subbab | Strategi cepat dalam HTML | Penilaian usia/konsep | Keputusan |
|---|---|---|---|
| 1.1 Pecahan senilai | Kali silang untuk memeriksa kesetaraan | Sahih untuk penyebut positif, tetapi terlalu simbolik bila menjadi pengenalan pertama pecahan. Anak perlu memahami bahwa dua pecahan menunjukkan nilai yang sama. | **Pertahankan sebagai cara cek lanjutan.** Dahului strip pecahan/diagram luas dan penyederhanaan faktor bersama. |
| 1.2 Perbandingan pecahan | Kali silang; samakan penyebut; ubah ke desimal | Ketiganya benar dengan syarat yang tepat. Mengubah semua pecahan ke desimal tidak selalu efisien dan dapat menghasilkan desimal berulang/pembulatan. | **Pertahankan dengan pemilihan strategi.** Gunakan benchmark (0, 1/2, 1) dan penyebut sama untuk kasus mudah; kali silang untuk dua pecahan berpenyebut positif; desimal hanya bila konversi mudah/eksak atau ketelitian dijelaskan. |
| 1.3 Pecahan, desimal, persen | Ubah penyebut ke 10/100; kalikan 100% | Cocok untuk kelas atas SD setelah nilai tempat desimal dan makna persen dikuasai. Daftar khusus penyebut 5, 4, 25 bukan aturan universal. | **Pertahankan sebagai pola khusus, bukan hafalan umum.** Tambahkan contoh penyebut lain dan jelaskan mengapa mengalikan pembilang/penyebut dengan bilangan sama tidak mengubah nilai. |
| 1.4 Bilangan cacah | Pecah 15 menjadi 10+5; pasangan 25×4; bagi bertahap; sisa < pembagi | Strategi distributif dan pembagian bertahap sesuai usia serta membangun number sense. | **Pertahankan.** Tampilkan model luas/array untuk distributif, lalu contoh mental. Perbaiki istilah bilangan cacah pada temuan §22.1. |
| 1.5 Pecahan | Kali silang untuk penjumlahan pecahan; balik pembagi untuk pembagian pecahan | Rumus penjumlahan silang sah untuk dua pecahan, tetapi menyamarkan ide satuan bagian yang sama. Pembagian pecahan dengan pecahan bukan keterampilan inti yang tertulis eksplisit pada matriks TKA SD yang diperiksa. Kalimat “dibagi pecahan malah jadi lebih besar” tidak selalu benar (mis. membagi dengan 2 justru mengecilkan). | **Revisi wajib.** Utamakan model/penyebut sama untuk tambah-kurang; kali silang sebagai opsi ringkas setelah paham. Pindahkan pecahan ÷ pecahan ke pengayaan bila diinginkan. Ganti penjelasan pembagian dengan prinsip “membagi bilangan positif dengan bilangan antara 0 dan 1 menghasilkan hasil lebih besar”; sebutkan syaratnya, jangan generalisasi. |
| 1.6 KPK/FPB | Mulai dari kelipatan terbesar; daftar faktor; petunjuk kata “bersama lagi”/“paling banyak” | Dapat bekerja untuk bilangan kecil, tetapi pencarian kelipatan berulang kurang efisien untuk bilangan besar. Kata kunci saja bisa menyesatkan karena konteks harus dimodelkan. | **Pertahankan sebagai strategi awal sederhana.** Tambahkan faktorisasi prima/irisan faktor untuk bilangan lebih besar serta langkah menguji apakah jawaban memenuhi konteks. |
| 2.1 Bangun datar | Identifikasi berdasarkan sisi/sudut; bedakan persegi dan belah ketupat | Sesuai usia jika disertai gambar dan sifat, bukan hanya ciri visual. | **Pertahankan.** Tambahkan diagram klasifikasi dan contoh/noncontoh; rapikan definisi trapesium sesuai konvensi. |
| 2.2 Bangun ruang | Rumus cepat jumlah sisi/rusuk/titik sudut; jumlah rusuk balok = 4(p+l+t) | Rumus balok benar, tetapi fokus hafalan tidak memenuhi kebutuhan visualisasi tampak depan/atas/samping dan susunan kubus satuan. | **Jangan jadikan hafalan sebagai fokus utama.** Pertahankan rumus sebagai ringkasan setelah siswa membangun/menggambar bangun; tambahkan latihan tampak 2D dan gabungan kubus/balok sesuai matriks. |
| 2.3 Panjang | Tangga satuan, geser koma | Efektif untuk satuan metrik dengan faktor 10 per langkah; mudah salah arah jika siswa hanya menghafal “geser koma”. | **Pertahankan dengan model nilai tempat.** Wajib tulis satuan awal/akhir dan faktor konversi; ajarkan pembagian saat ke satuan lebih besar, perkalian saat ke satuan lebih kecil. |
| 2.4 Volume/berat | L↔ml, kg↔ton, pasangan 750+250 ml | Benar untuk konversi yang dicontohkan, tetapi tangga volume dan massa belum lengkap. Liter adalah satuan kapasitas/volume; kg adalah massa. | **Pertahankan contoh pasangan angka.** Lengkapi tangga satuan sesuai matriks; jangan samakan ml dan gram tanpa konteks densitas air. |
| 2.5 Waktu/kecepatan | Durasi dengan “meminjam”; rumus jarak=kecepatan×waktu | Cocok untuk SD atas. Strategi garis waktu sering lebih intuitif daripada meminjam menit secara mekanis. | **Pertahankan dan tambah garis waktu.** Tegaskan konsistensi satuan kecepatan dan waktu. |
| 2.6 Keliling/luas/volume | Keliling sebagai pagar, luas sebagai keramik, volume akuarium; faktorisasi 50×30×40 | Analogi dekat dengan kehidupan dan strategi pengelompokan hitung baik. Tetapi rumus balok tidak boleh dianggap rumus semua bangun ruang. | **Pertahankan.** Tambahkan gambar petak/luas, penjumlahan sisi, kubus, balok dan gabungan; beri label setiap rumus sesuai bentuknya. |
| 2.7 Sudut | Patokan 90°, kategori lancip/siku-siku/tumpul; sudut jam 03.00 | Sesuai usia dan sederhana. Estimasi sudut tanpa gambar tidak dapat dinilai. | **Pertahankan.** Tambahkan sudut acuan/pojok kertas dan diagram yang terukur; jangan menebak rentang angka dari stimulus yang tidak tersedia. |
| 3.1 Penyajian data | 25%=1/4; perbandingan tinggi batang | Strategi 25%=1/4 sangat efektif dan sesuai usia. | **Pertahankan.** Pastikan piktogram, gambar, diagram batang, tabel frekuensi menjadi latihan inti; diagram lingkaran sebagai pengayaan bila matriks tetap demikian. |
| 3.2 Interpretasi data | Mean dengan selisih terhadap angka acuan; median urut; modus frekuensi | Selisih dari angka acuan adalah strategi mental yang baik, tetapi mean/median/modus bukan sub-elemen eksplisit SD pada matriks yang diperiksa. | **Label pengayaan.** Untuk inti SD prioritaskan membaca, membandingkan, menyimpulkan, dan menggunakan informasi data. |

### 23.3 Audit cara cepat SMP

| Subbab | Strategi cepat dalam HTML | Penilaian usia/konsep | Keputusan |
|---|---|---|---|
| 1.1 Sifat bilangan | Pengelompokan 25×4; 99=100−1; distributif | Sesuai SMP dan matematis kuat; membangun sifat operasi. | **Pertahankan dan perluas.** Beri alasan sifat komutatif/asosiatif/distributif dan latihan memilih pengelompokan paling efisien. |
| 1.2 Estimasi | Pembulatan puluhan/ratusan | Sesuai usia. Contoh harga 23×Rp12.500 dibulatkan menjadi 20×Rp10.000 terlalu kasar dan condong ke bawah tanpa penjelasan. | **Revisi contoh.** Bandingkan estimasi kasar dan representatif; gunakan angka kompatibel, lalu bandingkan hasil estimasi dengan nilai eksak. |
| 1.3 Rasio | Cara silang; total pekerja×hari; konversi skala | Cara silang benar untuk proporsi yang sah. Perkalian pekerja×hari tetap hanya jika total pekerjaan, produktivitas, dan kondisi kerja konstan. | **Pertahankan dengan syarat eksplisit.** Ajarkan tabel rasio/unit rate sebelum rumus silang; siswa harus mengenali apakah hubungan benar-benar senilai/berbalik nilai. |
| 2.1 Persamaan | Pindah ruas/ubah tanda; substitusi untuk cek | Prosedur ringkas, tetapi frasa “pindahkan angka dengan mengubah tanda” berisiko menjadi aturan mekanis tanpa prinsip operasi setara. | **Revisi redaksi.** Ajarkan operasi yang sama pada kedua ruas terlebih dahulu; setelah paham, boleh gunakan notasi pindah ruas sebagai singkatan. Pertahankan substitusi sebagai verifikasi. |
| 2.2 Pertidaksamaan | Kerjakan seperti persamaan; balik tanda untuk negatif | Aturan pokok benar; tips “kalau ketemu negatif” salah generalisasi. | **Koreksi wajib.** Tanda hanya dibalik saat kedua ruas dikali/dibagi bilangan negatif. Tambahkan garis bilangan dan uji satu nilai. |
| 2.3 SPLDV | Eliminasi cepat untuk x+y dan x−y; selisih harga | Sangat cocok SMP dan efisien pada koefisien yang cocok, tetapi tidak berlaku sebagai trik universal untuk semua SPLDV. | **Pertahankan sebagai kasus khusus.** Tunjukkan kapan eliminasi langsung berlaku; ajarkan penyamaan koefisien/substitusi dan cek solusi ke kedua persamaan. |
| 2.4 Aljabar | Kelompokkan suku sejenis; distributif | Sesuai jenjang. Analogi apel/jeruk membantu awal, tetapi perlu beralih ke makna variabel dan pangkat. | **Pertahankan.** Tambahkan contoh suku dengan pangkat berbeda dan kesalahan umum seperti 3x+2y=5xy. |
| 2.5 Fungsi | Substitusi input; kuadrat bilangan negatif | Cocok SMP. Kalimat “negatif berpangkat genap positif” perlu membatasi tanda kurung dan eksponen bulat genap. | **Pertahankan dengan notasi presisi.** Bandingkan (−3)²=9 dengan −3²=−9 sesuai konvensi operasi. |
| 2.6 Barisan | Aritmetika tambah beda (n−1) kali; geometri kali rasio | Strategi langsung sesuai SMP. “Rasio pembagi” salah istilah; soal jumlah deret belum ada. | **Pertahankan dan lengkapi.** Tambahkan deret berhingga dan latihan menemukan pola yang tidak sekadar menebak. |
| 3.1 Sudut | Huruf X/Z/U/F | Mnemonik mudah diingat tetapi rawan salah posisi jika diagram tidak jelas atau garis tidak sejajar. | **Pertahankan sebagai pengingat, bukan bukti.** Sertakan diagram dengan posisi transversal dan label sudut yang tepat; siswa harus menyebut alasan kesetaraan/suplemen. |
| 3.2 Pythagoras | Hafal tripel 3-4-5, 5-12-13, 8-15-17, 7-24-25 | Sesuai SMP sebagai pengenalan pola, tetapi hafalan tidak menggantikan syarat segitiga siku-siku dan pemahaman kuadrat. | **Pertahankan sebagai shortcut pengenalan.** Tambahkan verifikasi a²+b²=c² dan contoh non-triplet yang perlu akar. |
| 3.3 Kesebangunan | Rasio luas = kuadrat rasio sisi; bayangan | Efektif dan sesuai SMP jika korespondensi sisi benar dan kondisi sudut sama. | **Pertahankan dengan diagram korespondensi.** Tambahkan alasan kuadrat berasal dari dua dimensi; lengkapi AA/SAS/SSS dan kongruensi. |
| 3.4 Bangun ruang | Hitung sisi/rusuk/titik; analogi jaring-jaring | Rumus Euler/struktur dapat menjadi strategi, tetapi penyamaan prisma segiempat dengan balok salah dan jaring kerucut bukan selalu setengah lingkaran. | **Koreksi wajib.** Utamakan jaring-jaring sesuai matriks; prisma segiempat bukan selalu balok. |
| 3.5 Transformasi | Aturan tanda koordinat translasi/refleksi/dilatasi | Rumus berguna setelah siswa memahami gerak geometris; rotasi belum diberi cara cepat. | **Pertahankan dan lengkapi.** Mulai dari grid/gerak titik, kemudian aturan koordinat; untuk rotasi nyatakan pusat, arah, dan sudut. |
| 3.6 Luas/volume | Pilihan π=22/7 atau 3,14; perbandingan volume bola-tabung | Pemilihan π berdasarkan kelipatan 7 terlalu sederhana; 22/7 adalah pendekatan, bukan nilai tepat π. Perbandingan bola-tabung hanya benar dengan tinggi tabung 2r. Materi contoh saat ini juga tidak selaras dengan volume inti prisma/limas/bola. | **Jangan jadikan inti sebelum alignment.** Ajarkan pemilihan pendekatan π sesuai instruksi soal; perbaiki syarat perbandingan volume dan prioritaskan cakupan resmi. |
| 4.1 Statistika | Mean lewat deviasi dari angka acuan; median urut; modus frekuensi | Cara deviasi efektif untuk data yang dekat dengan nilai acuan dan cocok SMP. | **Pertahankan sebagai alternatif.** Tambahkan perbandingan dua kelompok dan ukuran penyebaran sesuai matriks. |
| 4.2 Peluang | P(A)=n(A)/n(S); frekuensi harapan n/2 untuk koin | Benar untuk model peluang teoretis dengan koin adil; “selalu 1/2” hanya berlaku pada koin seimbang dan sisi yang setara. Frekuensi harapan bukan hasil yang pasti terjadi. | **Revisi redaksi.** Nyatakan asumsi koin adil dan bedakan peluang teoretis, frekuensi relatif hasil eksperimen, dan frekuensi harapan. |

### 23.4 Prof. Yohanes Surya dan metode GASING

“Cara cepat Prof. Surya” yang paling dikenal adalah pendekatan **GASING (Gampang, Asyik, dan Menyenangkan)**. GASING tidak tepat diperlakukan hanya sebagai daftar trik mental. Deskripsi yang ditemukan menekankan urutan belajar dari konkret, menuju abstrak, lalu kemampuan menghitung/mencongak dengan lancar. Karena itu, nilai yang dapat diadopsi untuk materi ini adalah:
- mulai dari benda/aksi konkret atau model yang dapat disentuh/dilihat;
- lanjutkan ke gambar, pola, pengelompokan, garis bilangan, atau model area;
- baru tuliskan simbol dan prosedur ringkas;
- latih kelancaran secara bertahap dan menyenangkan, tanpa menghilangkan penjelasan alasan.

**Batas bukti:** ada laporan dan studi yang menunjukkan potensi GASING untuk operasi dasar dan keterlibatan siswa. Namun, tinjauan sistematis yang terbit pada 2026 menilai banyak studi GASING masih memiliki kelemahan metodologis; hanya sedikit yang berkualitas tinggi/moderat, dan keunggulan terhadap metode konkret-ke-abstrak aktif tidak terbukti konsisten. Karena itu, dokumen ini tidak menyimpulkan GASING lebih unggul secara umum daripada strategi lain. Adopsi yang disarankan adalah mengambil prinsip konkret→representasi→abstrak dan latihan kelancaran, lalu menguji hasilnya pada siswa sasaran.

### 23.5 Perbandingan pendekatan yang direkomendasikan

| Pendekatan | Kekuatan | Risiko jika digunakan sendiri | Peran yang disarankan |
|---|---|---|---|
| GASING / konkret→abstrak→lancar | Mengurangi abstraksi awal; mendukung intuisi bilangan dan kelancaran hitung | Bukti superioritas umum terbatas; tidak otomatis mengembangkan seluruh penalaran TKA | Inspirasi utama untuk konsep bilangan dan operasi dasar, bukan satu-satunya metode semua topik |
| CRA (Concrete–Representational–Abstract) | Menjembatani benda, gambar, dan simbol secara eksplisit | Bisa memakan waktu jika representasi tidak relevan/terlalu dekoratif | Kerangka default untuk konsep baru dan miskonsepsi |
| Worked examples → contoh rumpang → latihan mandiri | Mengurangi beban kognitif awal dan menunjukkan proses | Siswa bisa meniru tanpa memahami bila tidak diminta menjelaskan | Struktur setiap penjelasan soal |
| Number sense / strategi fleksibel | Membantu memilih pengelompokan, angka acuan, estimasi, dan pemeriksaan | Perlu banyak variasi soal; tidak cukup dengan satu contoh | Bank cara cepat SD dan SMP |
| Error analysis | Mengungkap miskonsepsi dan memperkuat alasan | Harus memakai kesalahan yang realistis dan umpan balik tepat | Sisipkan minimal satu contoh salah-perbaiki pada topik rawan |
| Retrieval practice + latihan bersela/bervariasi | Membantu retensi jangka panjang dan pemanggilan strategi | Tes berulang tanpa umpan balik/variasi dapat menjadi hafalan dangkal | Kuis kumulatif singkat dan latihan campuran |

### 23.6 Pola penyajian yang disarankan untuk setiap “cara cepat”

Setiap kartu strategi dalam materi final sebaiknya menggunakan susunan:
1. **Konsep inti:** apa yang sedang dihitung dan mengapa.
2. **Cara dasar/visual:** satu model, diagram, atau penalaran singkat.
3. **Cara cepat:** prosedur ringkas yang sahih.
4. **Kapan digunakan:** ciri struktur soal, bukan hanya kata kunci.
5. **Kapan jangan digunakan:** contoh kontra atau syarat yang tidak terpenuhi.
6. **Cek cepat:** substitusi, estimasi, satuan, atau uji kewajaran.
7. **Latihan transfer:** soal dengan angka/konteks berbeda dan satu soal penalaran.

Untuk TKA, satu subbab tidak cukup berisi tiga soal prosedural yang serupa. Setelah contoh dasar, perlu soal representasi, aplikasi konteks, dan penalaran/analisis kesalahan sesuai level.

### 23.7 Prioritas tindak lanjut Phase 3

- **P0:** koreksi aturan pertidaksamaan; perbaiki pembagian pecahan yang terlalu digeneralisasi; hilangkan “prisma segiempat = balok”; koreksi jaring kerucut; selaraskan topik cepat dengan cakupan inti TKA.
- **P1:** ubah kali silang pecahan menjadi strategi alternatif setelah representasi; perbaiki estimasi harga; tambahkan syarat perbandingan berbalik nilai; jelaskan kapan metode desimal efisien; tambahkan rotasi dan cara cek.
- **P2:** rapikan analogi/istilah, variasi soal, dan visual pendukung; tambahkan latihan strategi pilihan siswa.

### 23.8 Referensi pedagogi yang diperiksa

- NCTM, *Procedural Fluency*: https://www.nctm.org/uploadedFiles/Standards_and_Positions/Position_Statements/PROCEDURAL_FLUENCY.pdf — pemahaman konsep perlu mendahului dan berjalan bersama prosedur; siswa memerlukan beberapa strategi untuk memilih secara fleksibel.
- UK Department for Education, *Research Review Series: Mathematics*: https://www.gov.uk/government/publications/research-review-series-mathematics/research-review-series-mathematics — worked examples, representasi visual, latihan yang bersela dan keseimbangan latihan fakta/prosedur/strategi.
- Victorian Department of Education, *Teach explicitly to build maths knowledge and skills*: https://arc.educationapps.vic.gov.au/learning/sites/primary-maths-guidance/10674/Teach-explicitly-to-build-maths-knowledge-and-skills — pemodelan eksplisit, contoh kerja, latihan bervariasi, dan kelancaran bermakna.
- Studi GASING tentang tahapan konkret–abstrak–mencocok: https://files.eric.ed.gov/fulltext/EJ1079625.pdf — konteks studi yang ditemukan adalah pembelajaran perkalian 1–10 pada mahasiswa matrikulasi, sehingga generalisasi ke seluruh siswa SD/SMP perlu hati-hati.
- Tinjauan sistematis kualitas bukti GASING (2026): https://jes.ejournal.unri.ac.id/index.php/JES/article/view/3055 — kualitas metodologis mayoritas studi yang ditinjau rendah; bukti belum cukup untuk menyatakan GASING unggul secara umum.
- Studi campuran GASING siswa kelas V (2026): https://journal.foundae.com/index.php/jasme/article/view/1678 — relevan sebagai indikasi potensi, bukan bukti tunggal keunggulan universal.

### 23.9 Status Phase 3

| Area | Status | Catatan |
|---|---|---|
| Inventaris strategi cepat SD | REVIEWED (content-level) | Seluruh 15 subbab dipetakan; revisi belum diterapkan ke HTML |
| Inventaris strategi cepat SMP | REVIEWED (content-level) | Seluruh 17 subbab dipetakan; revisi belum diterapkan ke HTML |
| Kelayakan usia SD/SMP | REVIEWED (pedagogical criteria) | Penilaian berbasis level kelas atas SD dan SMP; uji lapangan siswa belum dilakukan |
| Perbandingan GASING | RESEARCHED (desk review) | Prinsip yang dapat diadopsi teridentifikasi; superioritas tidak diklaim |
| Revisi dua HTML | TIDAK TERMASUK PEKERJAAN | Fokus revisi berada pada dokumen materi baru. |
| Validasi efektivitas strategi | NOT TESTED | Perlu uji diagnostik/pilot dan analisis hasil siswa |



## 24. Phase 4 — Target kecepatan penyelesaian soal dan kalibrasi tingkat kesulitan subjektif (30 Desember 2026)

### 24.1 Prinsip baru: cara cepat harus sahih sekaligus memenuhi target waktu

Audit cara cepat tidak boleh berhenti pada pertanyaan “apakah prosedurnya benar?”. Dokumen ini menjadi salah satu landasan riset untuk **kerangka penyusunan latihan soal Matematika berbasis waktu**. TKA menjadi model acuan utama Les Cadas untuk merancang latihan tersebut dan ujian sekolah Matematika. Strategi dinilai dari apakah siswa yang telah menguasai prasyarat dapat menyelesaikan soal secara akurat dan efisien, lalu menerapkan pengelolaan waktu pada paket. Metode yang benar tetapi secara konsisten terlalu lambat perlu dikembangkan; metode cepat yang menurunkan ketepatan tidak dapat dinyatakan unggul.

Gunakan parameter desain latihan awal berikut dengan fungsi yang dibedakan:
- anggaran rata-rata: **2,5 menit per soal**;
- target soal yang dirasakan mudah: sekitar **1 menit**;
- target soal yang dirasakan sedang: sekitar **1,5 menit**;
- target soal yang dirasakan sulit: sekitar **2 menit**;
- sisa anggaran dipertahankan sebagai cadangan untuk soal yang ternyata memerlukan waktu lebih panjang, perpindahan strategi, dan pemeriksaan ulang.

Ritme 2,5 menit adalah **rata-rata agregat paket** pada profil TKA 2026 yang terverifikasi dalam acuan-tka-mat.md; bukan batas individual. Target 1/1,5/2 menit adalah **benchmark editorial awal per item** untuk merancang latihan, bukan klaim target resmi TKA atau standar universal siswa. Anggaran aktual harus dihitung dari durasi dan jumlah soal pada paket/sesi TKA resmi yang sedang digunakan. Jika anggaran 2,5 menit merupakan rata-rata sesi, jangan mengartikannya sebagai batas keras setiap butir. Target 1/1,5/2 menit menyediakan ruang cadangan terhadap rata-rata 2,5 menit.

### 24.2 Kesulitan bersifat subjektif bagi siswa, tetapi perlu dikalibrasi dengan data

Label mudah/sedang/sulit dalam strategi pengerjaan pertama-tama ditentukan oleh **persepsi siswa terhadap soal**, bukan hanya label guru atau pembuat soal. Persepsi ini penting untuk keputusan alokasi waktu saat ujian. Akan tetapi, persepsi saja tidak cukup untuk menilai penguasaan; siswa dapat salah menilai soal yang sebenarnya dikuasai atau merasa soal mudah tetapi berulang kali keliru.

Karena itu, setiap butir simulasi perlu mencatat dua jenis data:
1. **Penilaian subjektif siswa:** mudah, sedang, atau sulit, ditentukan sebelum atau segera setelah pengerjaan sesuai desain simulasi.
2. **Kinerja aktual:** waktu penyelesaian, benar/salah, jenis kesalahan, tingkat keyakinan, dan apakah siswa menggunakan bantuan/catatan.

Interpretasi:
- merasa mudah + cepat + benar: keterampilan relatif otomatis/siap ujian;
- merasa mudah + cepat + salah: kemungkinan terlalu percaya diri, miskonsepsi, atau kurang pemeriksaan;
- merasa sulit + lambat + benar: konsep mungkin dipahami tetapi belum lancar; perlu latihan variasi dan pengurangan langkah;
- merasa sulit + lambat + salah: perlu kembali ke konsep/prasyarat, bukan menambah trik;
- merasa sulit + cepat + benar: bisa jadi strategi efektif yang belum dikenali siswa sebagai kekuatan; perlu umpan balik dan pengulangan untuk menguji konsistensi.

Dengan demikian, klasifikasi subjektif digunakan untuk keputusan waktu, sedangkan data kinerja digunakan untuk diagnosis dan desain pembelajaran.

### 24.3 Jika hampir semua soal dirasakan sulit

Jika seorang siswa menggolongkan hampir semua soal sebagai sulit, skema 1/1,5/2 menit tidak otomatis menyelesaikan masalah. Ini merupakan indikator bahwa siswa belum memiliki cukup banyak prosedur yang lancar, belum mengenali pola soal, atau prasyarat konsepnya belum kokoh.

Tindak lanjut bukan memaksa siswa mempercepat semua jawaban. Lakukan diagnosis berdasarkan pola kesalahan:
- belum memahami konsep/representasi → kembali ke konkret, visual, dan makna;
- paham konsep tetapi banyak langkah → gunakan worked examples, contoh rumpang, dan strategi yang lebih ringkas;
- sering salah fakta dasar/operasi → latihan kelancaran singkat dan bersela dengan umpan balik;
- tidak mengenali struktur soal → latihan klasifikasi dan soal bervariasi;
- benar tetapi lambat karena memeriksa berulang → ajarkan pemeriksaan yang efisien dan terarah;
- salah karena terburu-buru → latih penandaan informasi, satuan, tanda operasi, dan pemeriksaan titik rawan.

Tujuannya adalah mengubah sebagian soal yang awalnya dirasakan sulit menjadi sedang atau mudah melalui peningkatan penguasaan, bukan sekadar menurunkan target waktu.

### 24.4 Protokol audit kecepatan untuk setiap metode

Setiap metode cepat yang direkomendasikan harus diuji melalui protokol berikut:
1. Pilih soal representatif yang sesuai cakupan TKA dan prasyarat jenjang.
2. Catat penyelesaian dengan metode standar dan metode cepat secara terpisah.
3. Uji pada beberapa siswa yang telah menerima pembelajaran prasyarat; jangan hanya memakai waktu demonstrasi guru atau pembuat materi.
4. Minta siswa menilai tingkat kesulitan secara subjektif dan catat keyakinannya.
5. Catat waktu dari mulai membaca soal hingga jawaban final, serta waktu pemeriksaan jika dilakukan terpisah.
6. Catat ketepatan, langkah yang dilewati, kesalahan, dan apakah metode dapat dijelaskan kembali.
7. Ulangi dengan variasi angka, redaksi, dan konteks agar tidak sekadar mengukur hafalan satu contoh.
8. Bandingkan median waktu dan tingkat ketepatan metode standar vs metode cepat; laporkan juga variasi antar siswa, bukan hanya rata-rata kelompok.
9. Nyatakan metode unggul hanya jika penghematan waktunya nyata dan ketepatan tidak turun secara berarti.
10. Jika metode lebih cepat hanya pada satu bentuk soal, beri label “khusus untuk pola ini”, bukan strategi umum.

**Kriteria lulus metode:** benar secara matematis, dapat dipahami siswa sasaran, bisa dipilih secara tepat, meningkatkan kecepatan atau mengurangi beban langkah pada pola soal yang relevan, serta tidak menurunkan ketepatan secara berarti. Kecepatan tanpa akurasi tidak lulus; akurasi yang terlalu lambat perlu strategi/latihan lanjutan.

### 24.5 Rubrik awal untuk target waktu

| Persepsi siswa | Target waktu awal | Makna operasional |
|---|---:|---|
| Mudah | ±1 menit | Kenali pola, pilih strategi langsung, hitung, cek titik rawan. |
| Sedang | ±1,5 menit | Perlu satu atau beberapa langkah penalaran; hindari mengulang proses yang tidak perlu. |
| Sulit | ±2 menit | Perlu strategi lebih panjang; tetap jaga batas dan putuskan apakah perlu ditandai untuk kembali. |
| Cadangan | Hingga anggaran rata-rata sesi 2,5 menit dan sisa waktu paket | Untuk butir yang melampaui perkiraan, pemeriksaan, dan peninjauan ulang. |

Rubrik ini merupakan baseline eksperimen, bukan standar universal. Jangan memaksa siswa berhenti mengerjakan tepat pada detik ke-60/90/120 saat pembelajaran. Target waktu digunakan untuk simulasi dan evaluasi setelah siswa memahami materi; selama pembelajaran konsep, berikan waktu yang cukup untuk menjelaskan alasan.

### 24.6 Rancangan simulasi yang mengukur manfaat cara cepat

Untuk setiap topik, siapkan pasangan soal setara (bukan soal identik yang diulang):
- putaran A: siswa memakai strategi yang biasa digunakan;
- putaran B: siswa mempelajari/diingatkan strategi alternatif lalu mengerjakan soal setara;
- urutan A/B dapat diseimbangkan antarsiswa agar efek latihan tidak selalu menguntungkan putaran kedua;
- bandingkan median waktu, persentase benar, kesalahan konsep, dan keyakinan siswa;
- lakukan tes tunda/variasi konteks untuk memeriksa apakah kecepatan bertahan dan tidak hanya muncul karena ingatan jangka pendek.

Jangan menyimpulkan metode lebih baik hanya karena satu siswa atau satu soal lebih cepat. Hasil harus ditinjau per topik dan per tingkat penguasaan.

### 24.7 Dampak terhadap rancangan materi

Materi final perlu menampilkan cara cepat sebagai strategi yang memiliki **profil waktu dan akurasi**, bukan hanya tips:
- “metode dasar” dan “metode cepat” ditampilkan berdampingan;
- beri keterangan pola soal yang cocok;
- tampilkan waktu sasaran sebagai hasil uji pada siswa, bukan klaim tanpa pengukuran;
- cantumkan tingkat keberhasilan/akurasi bila data pilot memadai;
- siapkan pilihan strategi alternatif jika siswa tidak nyaman dengan satu metode;
- latihan bertahap diarahkan agar siswa menguasai strategi dan menggeser soal dari kategori sulit ke sedang/mudah;
- sediakan latihan simulasi dengan keputusan lanjut, tandai, dan kembali, tanpa mendorong siswa meninggalkan soal secara prematur.

### 24.8 Hubungan dengan standar operasional Matematika Les Cadas

Phase 4 ini adalah landasan riset/rasional desain, bukan sumber angka operasional yang berdiri sendiri. Untuk implementasi lintas bab, gunakan urutan otoritas dan parameter berikut:
- master-blueprint-mat.md menetapkan S02-B wajib untuk semua bab Matematika, urutan unlock setelah S02-A, guardrail presisi, dan struktur latihan.
- acuan-tka-mat.md menjadi sumber profil TKA per tahun/jenjang, definisi ritme agregat paket, benchmark editorial item, dan schema timing.
- Profil TKA 2026 75 menit/30 butir = 150 detik rata-rata paket; bukan hard limit item.
- Benchmark Easy/Medium/Hard 60/90/120 detik adalah titik awal desain item; target item wajib disesuaikan dengan tuntutan soal dan status kalibrasi.
- Latihan satu item mengembangkan kelancaran/strategi; latihan campuran dan paket mengembangkan pacing, alokasi, keputusan lanjut/tandai/kembali, serta pemeriksaan.
- S02-A tetap menguji presisi tanpa syarat waktu; S02-B menguji peningkatan waktu dengan presisi sebagai guardrail.
- Ujian sekolah Matematika yang dirancang mengikuti model TKA harus menyebut profil tahun/jenjang yang digunakan dan tidak boleh disebut simulasi TKA penuh kecuali komposisi/durasi/cakupannya benar-benar mengikuti profil tersebut.

### 24.9 Status Phase 4

| Area | Status | Catatan |
|---|---|---|
| Ritme rata-rata paket 2,5 menit (TKA 2026) | VERIFIED — ARITMETIS BERDASARKAN PROFIL OPERASIONAL | 75 menit/30 butir; hanya rata-rata agregat paket, bukan batas item atau norma universal |
| Target mudah/sedang/sulit 1/1,5/2 menit | PROPOSED BASELINE | Kategori subjektif siswa; perlu validasi pilot |
| Pembedaan persepsi dan kinerja aktual | DEFINED | Wajib catat persepsi, waktu, ketepatan, kesalahan, keyakinan |
| Rubrik kelulusan metode cepat | DEFINED | Akurasi, pemahaman, kecocokan, penghematan waktu |
| Pengukuran empiris metode SD/SMP | NOT TESTED | Belum ada sampel waktu/akurasi siswa sasaran |
| Klaim keunggulan metode tertentu | NOT APPROVED | Tidak boleh menyebut metode tercepat/terbaik sebelum uji yang adil |

## 25. Phase 5 — Audit ulang dan riset teknik penyelesaian efisien (30 Desember 2026)

### 25.1 Pertanyaan audit dan keputusan utama

Pertanyaan audit: apakah cara cepat yang tercantum pada dua materi HTML sudah sesuai dengan kesepakatan Phase 4, atau ada strategi yang lebih tepat?

**Keputusan:** inventaris cara cepat lama secara umum masih berguna sebagai kumpulan strategi alternatif, tetapi belum cukup untuk dijadikan sistem cara cepat final. Beberapa teknik perlu diganti urutan pengajarannya, beberapa perlu dilengkapi syarat, dan beberapa teknik yang lebih adaptif perlu ditambahkan. Tidak ada satu trik yang paling cepat untuk semua soal atau semua siswa.

Standar final mengikuti empat lapis:
1. **Validitas:** langkah benar secara matematis dan semua syarat dinyatakan.
2. **Kecocokan pola:** strategi dipilih karena struktur angka/soal mendukungnya, bukan semata-mata karena kata kunci.
3. **Efisiensi terukur:** pada soal setara, strategi mengurangi waktu atau langkah bagi siswa sasaran.
4. **Ketepatan dan transfer:** akurasi tidak turun; siswa dapat menjelaskan alasan, memeriksa jawaban, dan memakai strategi pada variasi soal.

Cara cepat yang belum diuji pada siswa diberi status **KANDIDAT STRATEGI**, bukan “terbukti tercepat”. Audit desk research tidak dapat membuktikan waktu penyelesaian aktual.

### 25.2 Hasil audit terhadap cara cepat yang sudah ada

| Kelompok strategi lama | Hasil audit | Keputusan |
|---|---|---|
| Kali silang pecahan | Sahih pada kondisi yang tepat, tetapi terlalu sering dijadikan jalan utama dan kurang menunjukkan makna pecahan. Tidak selalu paling cepat dibanding benchmark, penyebut sama, atau pecahan senilai sederhana. | Turunkan menjadi strategi pembanding/cek; jangan jadikan metode default. |
| Menyamakan penyebut | Benar dan konseptual, tetapi memakai KPK bisa menambah langkah jika penyebut memiliki faktor yang sama atau soal mudah dikenali. | Pertahankan; tambahkan penyederhanaan faktor bersama dan benchmark. |
| Mengubah pecahan ke desimal | Efisien bila desimalnya mudah/berhenti dan ketelitian sesuai. Tidak efisien untuk desimal berulang atau pembulatan yang berisiko mengubah urutan. | Strategi kondisional, bukan aturan umum. |
| Distributif, pengelompokan, 99 = 100 − 1, pasangan 25 × 4 | Kuat secara matematis, sesuai SD atas/SMP, dan mendukung number sense. | Pertahankan; perluas ke kompensasi, bilangan kompatibel, dan pemilihan bentuk hitung. |
| Petunjuk kata untuk KPK/FPB atau operasi soal cerita | Kata kunci saja dapat menyesatkan; hubungan matematika harus dimodelkan. | Ubah menjadi identifikasi struktur/kondisi; jangan mengajarkan “kata X pasti operasi Y”. |
| Tangga satuan/geser koma | Benar untuk satuan metrik berbasis 10, tetapi prosedur geser koma tanpa faktor dan arah rawan salah. | Pertahankan dengan tabel faktor konversi dan analisis satuan. |
| Rumus jarak = kecepatan × waktu | Benar jika satuan konsisten; garis waktu/tabel dapat lebih mudah untuk durasi dan perubahan waktu. | Pertahankan rumus setelah model garis waktu dan cek satuan. |
| Pindah ruas/ubah tanda | Dapat menjadi singkatan setelah prinsip operasi setara dipahami, tetapi tidak boleh diajarkan sebagai aturan tanda tanpa alasan. | Prioritaskan model keseimbangan/operasi setara; pindah ruas sebagai notasi ringkas lanjutan. |
| Eliminasi SPLDV langsung | Sangat cepat untuk koefisien yang cocok; tidak selalu langsung berlaku. | Pertahankan sebagai kasus khusus; tambah penyamaan koefisien dan substitusi. |
| Mnemonik sudut X/Z/U/F | Dapat membantu mengingat pasangan sudut, tetapi bergantung pada posisi diagram dan syarat garis sejajar. | Hanya alat bantu ingatan; alasan geometri dan diagram tetap wajib. |
| Hafalan tripel Pythagoras | Sangat efisien untuk tripel yang dikenal, tetapi tidak menggantikan syarat segitiga siku-siku atau teorema. | Pertahankan sebagai pengenalan pola; tambah estimasi/akar dan verifikasi. |
| Rasio luas = kuadrat rasio sisi | Benar untuk bangun sebangun dan sisi yang bersesuaian; salah jika korespondensi tidak tepat. | Pertahankan; tampilkan pasangan sisi dan alasan dua dimensi. |
| Aturan koordinat transformasi | Efisien setelah siswa memahami posisi/gerak pada grid; rotasi dan pusat transformasi harus dinyatakan. | Pertahankan; lengkapi rotasi serta pusat, arah, sudut, dan faktor. |
| Pilih π dari kelipatan 7 | Heuristik terlalu sederhana; 22/7 adalah pendekatan, bukan nilai tepat π. | Ganti dengan membaca instruksi soal dan memilih pendekatan sesuai ketelitian. |
| Mean dengan angka acuan/deviasi | Efisien bila data dekat angka acuan dan penyimpangan mudah dijumlahkan. | Pertahankan sebagai alternatif SMP, bukan satu-satunya metode. |
| Peluang koin/dadu dan frekuensi harapan | Rumus dasar benar dengan ruang sampel/asumsi yang tepat; frekuensi harapan tidak menggantikan frekuensi relatif empiris. | Pertahankan dengan asumsi model dan data percobaan. |

### 25.3 Strategi yang lebih sesuai untuk ditambahkan atau dinaikkan prioritasnya

Strategi berikut dipilih karena dapat mengurangi langkah pada pola tertentu sekaligus memperkuat hubungan bilangan/representasi. Ini adalah rekomendasi berbasis riset dan analisis matematis, bukan klaim bahwa semuanya sudah terbukti paling cepat pada siswa pengguna.

| Jenjang/topik | Strategi kandidat | Contoh struktur yang cocok | Batas penggunaan/cek |
|---|---|---|---|
| SD bilangan cacah | **Kompensasi (make a ten / make a hundred):** ubah ke bilangan bulat dekat lalu koreksi selisih. | 98 + 35 = 100 + 33; 199 + 67 = 200 + 66. | Jelaskan perubahan nilai yang dikompensasi; cek dengan operasi balik/estimasi. |
| SD perkalian | **Distributif dan pengelompokan faktor:** pecah bilangan sesuai puluhan atau pasangan faktor yang mudah. | 18 × 5 = (20 × 5) − (2 × 5); 25 × 16 = 25 × 4 × 4 = 100 × 4. | Tidak semua pemecahan lebih singkat; pilih yang menghasilkan fakta hitung mudah. |
| SD pembagian | **Pembagian berbasis kelipatan kompatibel dan dekomposisi:** uraikan bilangan menjadi kelipatan pembagi yang mudah. | 156 ÷ 12 = (120 + 36) ÷ 12 = 10 + 3. | Pembagian harus eksak atau sisa ditangani benar; periksa hasil kali balik. |
| SD pecahan | **Benchmark 0, 1/2, 1; make-a-whole; penyederhanaan faktor bersama.** | Membandingkan 5/8 dan 3/4 lewat 1/2 dan 1; 3/8 + 5/8 = 1. | Benchmark tidak selalu memutuskan perbandingan; lanjutkan ke penyebut sama atau strategi lain jika perlu. |
| SD pecahan operasi | **Model area/strip → satuan bagian sama → algoritma ringkas.** | 1/4 + 2/4; pecahan × bilangan asli dan pecahan ÷ bilangan asli sesuai batas inti SD. | Jangan mengajarkan aturan pembagian pecahan dengan pecahan sebagai kompetensi inti SD tanpa dasar kerangka. |
| SD KPK/FPB | **Faktorisasi prima dengan pangkat tertinggi/terendah** untuk bilangan lebih besar; daftar kelipatan/faktor untuk bilangan kecil. | KPK dan FPB dari dua/tiga bilangan. | Siswa harus memodelkan apakah konteks meminta pertemuan berulang atau pembagian maksimum sama rata; kata kunci saja tidak cukup. |
| SD pengukuran | **Faktor konversi dan analisis satuan** (unit-factor method) alih-alih hanya “geser koma”. | km → m; kl → l; kg → g. | Tuliskan satuan yang dicoret dan satuan hasil; jangan mencampur kapasitas/volume dengan massa. |
| SD waktu | **Garis waktu dan lompatan terstruktur** untuk durasi melewati jam/hari. | 08.45 ke 11.20: ke 09.00, ke 11.00, ke 11.20. | Cocok untuk durasi; untuk kecepatan, samakan satuan sebelum memakai rumus. |
| SD geometri/pengukuran | **Dekomposisi dan kompensasi luas** dengan petak/grid; hitung bangun gabungan sebagai bagian sederhana. | Bangun L dipecah menjadi dua persegi panjang atau dilengkapi menjadi persegi panjang lalu dikurangi. | Diagram dan ukuran harus lengkap; jangan gunakan rumus balok untuk semua bangun ruang. |
| SD data | **Baca pertanyaan dahulu, identifikasi kategori/sumbu/skala, lalu bandingkan nilai.** | Tabel frekuensi, piktogram, diagram batang. | Perhatikan skala sumbu dan kunci piktogram; hindari membaca tinggi batang tanpa skala. |
| SMP bilangan/estimasi | **Angka kompatibel, kompensasi, batas atas/bawah, dan estimasi dua arah.** | 48 × 53 ≈ 50 × 50; harga 23 × Rp12.500 diestimasi dengan pembulatan yang tidak terlalu kasar. | Tulis tujuan estimasi dan cek selisih terhadap hasil eksak jika tersedia; jangan menyamakan estimasi dengan jawaban pasti. |
| SMP rasio | **Tabel rasio dan unit rate** sebelum aturan tiga/kali silang. | Harga per satuan, skala, kecepatan, resep; hubungan senilai/berbalik nilai. | Pastikan rasio konstan atau hasil kali konstan sesuai model; tidak semua hubungan naik-turun adalah proporsi. |
| SMP persamaan | **Relational thinking / melihat struktur kedua ruas** dan operasi setara. | 4(x + 2) = 12 → x + 2 = 3 → x = 1. | Hanya bila struktur memungkinkan operasi sah yang sama pada kedua ruas; selain itu gunakan langkah aljabar umum. |
| SMP pertidaksamaan | **Garis bilangan + uji nilai** untuk menentukan arah/daerah solusi. | Solusi x < 4 atau 0 < x < 4 pada konteks dimensi. | Tanda dibalik hanya saat mengalikan/membagi kedua ruas dengan bilangan negatif. |
| SMP SPLDV | **Pilih eliminasi berdasarkan koefisien; substitusi bila satu variabel mudah diisolasi.** | x+y dan x−y langsung dieliminasi; koefisien lain disamakan lebih dahulu. | Periksa solusi pada kedua persamaan; tidak ada satu metode tercepat untuk semua sistem. |
| SMP barisan/deret | **Tabel selisih/rasio dan struktur jumlah berhingga** sebelum menghafal rumus. | Barisan aritmetika/geometri, jumlah n suku. | Uji beberapa suku; pola awal tidak selalu menentukan satu aturan tunggal. |
| SMP sudut/geometri | **Tandai garis sejajar, transversal, sudut acuan, dan pasangan bersesuaian pada diagram.** | Sudut sehadap/berseberangan/dalam sepihak dan jumlah sudut segitiga. | Mnemonik X/Z/F bukan bukti; pastikan syarat garis sejajar/posisi benar. |
| SMP Pythagoras | **Cek tripel, estimasi panjang, baru hitung akar jika tidak cocok.** | Segitiga siku-siku dengan sisi integer atau non-integer. | Pastikan sudut siku-siku dan sisi miring diidentifikasi benar. |
| SMP kesebangunan | **Rasio satu sisi bersesuaian sebagai faktor skala**, kemudian gunakan korespondensi untuk sisi/luas. | Soal bayangan, peta, model bangun. | AA/SAS/SSS harus terpenuhi; rasio luas kuadrat rasio sisi hanya untuk bangun sebangun. |
| SMP transformasi | **Aturan koordinat per transformasi dengan titik uji**; rotasi dari pusat yang ditetapkan. | Refleksi, translasi, rotasi, dilatasi pada grid. | Uji satu titik dan periksa orientasi/jarak; pusat dan arah tidak boleh diasumsikan. |
| SMP statistika | **Deviasi dari nilai acuan untuk mean**, lalu bandingkan median/range/ukuran penyebaran antarkelompok melalui plot/tabel. | Dua kelompok data dengan ukuran atau sebaran berbeda. | Strategi deviasi cocok jika angka acuan memudahkan; jangan menyimpulkan hanya dari mean. |
| SMP peluang | **Frekuensi relatif dari tabel percobaan** dan perbandingan dengan peluang teoretis. | Kejadian tunggal pada percobaan berulang. | Ruang sampel teoretis harus jelas; hasil empiris dapat berfluktuasi dan bukan jaminan hasil berikutnya. |

### 25.4 Arsitektur pengajaran strategi yang direkomendasikan

Bukan satu urutan kaku untuk setiap soal, melainkan alur bertahap:
1. **Makna dan representasi:** siswa memahami objek/relasi matematika.
2. **Metode dasar yang dapat diandalkan:** satu penyelesaian yang jelas dan benar.
3. **Dua strategi alternatif yang relevan:** bandingkan metode standar dengan strategi fleksibel yang cocok untuk pola tersebut.
4. **Pemilihan strategi:** siswa mengenali ciri soal dan menjelaskan mengapa strategi dipilih.
5. **Latihan transfer:** variasikan angka, redaksi, konteks, dan bentuk representasi.
6. **Kelancaran setelah paham:** latihan singkat, teratur, dengan umpan balik dan kenaikan kesulitan bertahap.
7. **Pemeriksaan efisien:** estimasi, operasi balik, substitusi, satuan, atau uji titik rawan.

Setiap kartu “cara cepat” sebaiknya memuat:
- nama strategi dan prinsip matematis;
- pola soal yang cocok;
- contoh langkah ringkas;
- kondisi tidak cocok/kesalahan umum;
- cara cek;
- metode dasar pembanding;
- status bukti: matematis tervalidasi, rekomendasi pedagogis, atau sudah diuji pada siswa.

### 25.5 Riset eksternal dan batas interpretasi bukti

**A. Procedural fluency — NCTM (2023).** NCTM mendefinisikan kelancaran prosedural sebagai kemampuan menggunakan prosedur secara efisien, fleksibel, akurat, mentransfernya ke konteks berbeda, dan mengenali kapan suatu strategi lebih tepat. Pernyataan posisi ini menegaskan bahwa pemahaman konsep harus mendahului dan berjalan bersama prosedur, siswa perlu memiliki repertoar beberapa strategi, dan strategi tidak boleh diajarkan sebagai urutan kaku. Contoh yang relevan termasuk kompensasi 98+35 menjadi 100+33 serta relational thinking pada persamaan. Ini mendukung penguatan kompensasi, strategi fleksibel, dan pemilihan metode; bukan dukungan bagi trik hafalan tunggal.
Sumber: NCTM, *Procedural Fluency: Reasoning and Decision-Making, Not Rote Application of Procedures* (January 2023): https://www.nctm.org/uploadedFiles/Standards_and_Positions/Position_Statements/PROCEDURAL_FLUENCY.pdf

**B. Problem solving kelas 4–8 — What Works Clearinghouse/IES.** Practice Guide *Improving Mathematical Problem Solving in Grades 4 Through 8* (2012, revisi 2018) memberi dukungan kuat pada pemantauan/refleksi proses dan penggunaan representasi visual, serta dukungan moderat pada paparan beberapa strategi pemecahan masalah. Ini relevan untuk siswa kelas atas SD dan SMP: strategi cepat harus diajarkan bersama representasi, refleksi, dan perbandingan metode, bukan sebagai daftar trik terpisah.
Sumber: https://ies.ed.gov/ncee/wwc/PracticeGuide/16/Published

**C. Intervensi matematika SD — What Works Clearinghouse/IES (2021).** Practice Guide *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades* merekomendasikan instruksi sistematis, bahasa matematika yang jelas, representasi konkret/semi-konkret, garis bilangan, instruksi soal cerita, dan aktivitas berwaktu sebagai salah satu komponen untuk membangun kelancaran. Aktivitas berwaktu yang dibahas berlangsung 1–5 menit, dilakukan setelah siswa mempelajari konsep selama beberapa pelajaran, bukan untuk memperkenalkan konsep. Panduan ini tidak mendukung sekadar lembar kerja berwaktu tanpa umpan balik; kegiatan perlu target peningkatan, umpan balik langsung, dan tingkat kesulitan bertahap. Rekomendasi aktivitas berwaktu didukung kuat dalam konteks intervensi siswa SD yang mengalami kesulitan matematika; jangan digeneralisasi sebagai bukti bahwa seluruh simulasi ujian harus dipaksa pada target detik yang sama.
Sumber: https://ies.ed.gov/ncee/WWC/Docs/PracticeGuide/WWC2021006-Math-PG.pdf

**D. Procedural fluency dan number sense — National Research Council/National Academies.** *Adding It Up: Helping Children Learn Mathematics* menjelaskan kelancaran prosedural sebagai pengetahuan prosedur, kapan dan bagaimana menggunakannya, serta kemampuan menjalankannya secara fleksibel, akurat, dan efisien. Uraian mental arithmetic mendukung penggunaan strategi kiri-ke-kanan, sifat distributif, pemfaktoran, dan pengelompokan untuk menyesuaikan hitungan dengan karakter angka. Ini menjadi dasar konseptual bagi kompensasi, angka kompatibel, dekomposisi, dan pengelompokan faktor.
Sumber: https://www.nationalacademies.org/read/9822/chapter/6 dan https://www.nationalacademies.org/read/9822/chapter/8

**E. Latihan pengambilan kembali dan jeda — meta-analisis 2025.** Murray, Horner, dan Göbel, *A Meta-Analytic Review of the Effectiveness of Spacing and Retrieval Practice for Mathematics Learning*, melaporkan efek kecil hingga sedang untuk latihan bersela dibanding latihan yang dipadatkan (g = 0,28; 27 studi; 53 effect sizes). Temuan ini mendukung latihan singkat yang diulang pada sesi berbeda dan kuis kumulatif, tetapi bukan bukti langsung bahwa satu trik tertentu mempercepat penyelesaian soal ujian.
Sumber: https://eric.ed.gov/?id=EJ1478558

**F. Worked examples dan penjelasan diri — eksperimen kelas 4–5, 2025.** Studi *Preparing 4th and 5th graders to learn algebra with worked examples and self-explanation prompts* melaporkan manfaat mempelajari serta menjelaskan contoh kerja untuk pengetahuan aljabar dasar dalam eksperimen kelas selama satu tahun di 58 kelas. Ini mendukung pola contoh terselesaikan → siswa menjelaskan alasan → contoh rumpang → latihan mandiri, bukan hanya menunjukkan jawaban cepat.
Sumber: https://www.sciencedirect.com/science/article/pii/S0022096525001547

**Catatan pertentangan dan batas bukti waktu:** NCTM memperingatkan bahwa tes berwaktu bukan ukuran lengkap kelancaran prosedural dan dapat berdampak negatif pada sebagian siswa. IES, dalam konteks intervensi SD, mendukung aktivitas berwaktu singkat sebagai satu komponen setelah konsep diajarkan, dengan umpan balik dan kemajuan bertahap. Kedua sumber dapat dipadukan: jangan menjadikan kecepatan sebagai definisi penguasaan atau alat memperkenalkan konsep; gunakan latihan waktu singkat secara terbatas setelah pemahaman terbentuk, dan ukur akurasi, fleksibilitas, serta pemahaman bersama waktu.

### 25.6 Dampak terhadap target waktu Phase 4

- Ritme 2,5 menit berstatus **VERIFIED sebagai rata-rata aritmetis profil operasional TKA 2026** (75 menit/30 butir), bukan norma universal dan bukan batas per item. Target item 1/1,5/2 menit tetap **PROPOSED BASELINE editorial** sampai dikalibrasi; riset tidak menetapkan durasi ideal universal per soal.
- Riset yang diperiksa mendukung pembentukan kelancaran melalui latihan singkat dan terarah, tetapi tidak menetapkan bahwa semua soal TKA SD/SMP harus selesai dalam 1, 1,5, atau 2 menit.
- Label mudah/sedang/sulit tetap persepsi siswa untuk keputusan saat simulasi; diagnosis penguasaan harus memakai akurasi, waktu, jenis kesalahan, keyakinan, dan transfer.
- Jangan menggunakan tekanan waktu untuk mengajarkan konsep baru. Gunakan waktu sebagai metrik latihan setelah konsep dan strategi dikuasai.
- Sebelum menjadikan angka waktu sebagai target final, hitung ulang dari durasi dan jumlah soal sesi TKA yang benar-benar berlaku serta uji pada beberapa siswa dengan tingkat penguasaan berbeda.

### 25.7 Protokol uji strategi yang diperbarui

Untuk setiap strategi kandidat:
1. Susun sedikitnya dua soal setara dengan struktur yang sama tetapi angka/redaksi berbeda.
2. Pastikan siswa memahami konsep dan prasyarat sebelum uji waktu.
3. Seimbangkan urutan metode standar dan metode alternatif antarsiswa agar efek latihan tidak bias.
4. Rekam waktu baca/pemodelan, waktu hitung, dan waktu pemeriksaan secara terpisah bila memungkinkan.
5. Catat persepsi kesulitan sebelum melihat hasil, akurasi, jenis kesalahan, keyakinan, dan kemampuan menjelaskan metode.
6. Ulangi pada variasi soal dan lakukan tes tunda/transfer.
7. Bandingkan median waktu dan akurasi per strategi, tingkat penguasaan, dan tipe soal; jangan hanya membandingkan rata-rata seluruh topik.
8. Tetapkan ambang penurunan akurasi yang dapat diterima sebelum uji; bila waktu membaik tetapi akurasi turun secara berarti, strategi tidak lulus.
9. Jika strategi hanya unggul pada struktur tertentu, labeli secara spesifik.
10. Laporkan ukuran sampel dan keterbatasan; jangan menyebut hasil satu siswa sebagai bukti umum.

### 25.8 Status Phase 5

| Area | Status | Catatan |
|---|---|---|
| Baca ulang bagian cara cepat dalam master document | COMPLETED | §23 dan §24 dibaca ulang sebagai basis audit |
| Audit kesesuaian strategi lama | COMPLETED (desk audit) | Strategi dipilah: pertahankan, kondisional, revisi, atau jangan jadikan default |
| Riset strategi dan pedagogi | COMPLETED (desk research) | NCTM, IES/WWC, National Academies, meta-analisis retrieval/spacing, dan studi worked examples diperiksa |
| Rekomendasi teknik tambahan | PROPOSED | Kompensasi, angka kompatibel, dekomposisi, benchmark pecahan, unit rate, relational thinking, dan strategi representasional |
| Perbandingan waktu/akurasi pada siswa sasaran | NOT TESTED | Tidak ada data pilot siswa dalam audit ini |
| Klaim teknik tercepat/terbaik | NOT APPROVED | Memerlukan uji setara dan transfer |
| Revisi dua HTML | BLOCKED / menunggu izin | Tidak ada HTML yang diubah |


## 26. Phase 6 — Riset implementasi teknik tambahan pada setiap subbab SD dan SMP (30 Desember 2026)

### 26.1 Kesimpulan riset: daftar teknik belum cukup; yang harus dikembangkan adalah sistem pengajarannya

**Jawaban:** tambahan teknik yang diusulkan di §25 belum cukup jika hanya ditempelkan ke HTML sebagai kotak “tips cepat”. Yang perlu dikembangkan lebih lanjut adalah cara siswa membangun pemahaman, mengenali pola, memilih strategi, dan mengevaluasi hasil. Pengembangan berikutnya bukan menambah sebanyak mungkin trik, melainkan membangun **repertoar strategi yang terstruktur dan dapat dipilih**.

Temuan riset utama:

1. **Representasi konkret/semi-konkret dan garis bilangan.** WWC/IES 2021 memberi tingkat bukti kuat untuk instruksi sistematis, bahasa matematika yang jelas, representasi konkret/semi-konkret yang dipilih dengan baik, penggunaan garis bilangan, pengajaran soal cerita, dan aktivitas berwaktu singkat sebagai salah satu komponen kelancaran pada konteks intervensi SD. Aktivitas berwaktu 1–5 menit ditempatkan setelah konsep diajarkan selama beberapa pelajaran; bukan untuk memperkenalkan konsep. Lembar kerja berwaktu tanpa dukungan, umpan balik, dan kenaikan kesulitan bertahap tidak direkomendasikan.
   Sumber: https://ies.ed.gov/ncee/wwc/PracticeGuide/26 dan bagian Recommendation 6 https://ies.ed.gov/ncee/WWC/Docs/PracticeGuide/WWC2021006-Math-PG.pdf#page=58

2. **Strategi pecahan harus dibangun dari magnitude dan representasi.** Practice Guide WWC untuk pecahan K–8 menganjurkan penggunaan garis bilangan untuk memaknai pecahan sebagai bilangan/magnitudo serta menghubungkan pecahan, desimal, dan persen. Riset intervensi pecahan menunjukkan kombinasi beberapa komponen—representasi konkret/visual, rentang dan urutan contoh—lebih masuk akal daripada mengandalkan satu trik. Review intervensi pecahan 2019 menemukan peningkatan pada ukuran hasil yang dekat dengan materi intervensi, tetapi efek pada ukuran generalisasi dan hasil jangka jauh lebih beragam; artinya transfer tetap harus diuji.
   Sumber: https://ies.ed.gov/ncee/wwc/docs/practiceguide/fractions_pg_093010.pdf ; https://eric.ed.gov/?id=EJ1204830 ; https://journals.sagepub.com/doi/10.1177/07319487241288823

3. **Strategi rasio harus dimulai dari hubungan multiplikatif, bukan prosedur kali silang.** IES/REL fractions toolkit menyarankan pemahaman strategi seperti buildup dan unit ratio, serta representasi tabel rasio, double number line, dan tape diagram sebelum cross-multiplication. Panduan kurikulum Connected Mathematics juga memperlihatkan bahwa unit rate, tabel, grafik, dan persamaan saling terhubung; cross-multiplication bukan metode universal dan kadang tidak lebih singkat. Siswa harus terlebih dahulu memeriksa apakah situasinya benar-benar proporsional.
   Sumber: https://ies.ed.gov/ncee/rel/fractions-grade-6/intro ; https://connectedmath.msu.edu/teacher-guide/comparing-and-scaling.aspx ; https://stemtc.scimathmn.org/frameworks/722a-represent-proportional-relationships

4. **Siswa SMP perlu diajar memilih strategi, tetapi tidak dibanjiri banyak metode sekaligus.** WWC/IES Algebra Practice Guide (revisi 2019) memberi dukungan moderat untuk mengajarkan pemilihan strategi aljabar alternatif. Panduan menyarankan siswa menjelaskan alasan pemilihan, membandingkan validitas/efisiensi/kecocokan, dan menganalisis contoh terselesaikan serta contoh salah. Strategi alternatif paling bermanfaat setelah siswa memiliki pengetahuan prosedural dasar; kenalkan satu strategi pada satu waktu dan beri latihan sebelum menambah strategi baru.
   Sumber: https://ies.ed.gov/ncee/wwc/practiceguide/20 ; toolkit implementasi: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/intro

5. **Representasi visual membantu pemecahan masalah kelas 4–8.** WWC/IES memberi dukungan kuat pada pengajaran representasi visual untuk pemecahan masalah dan dukungan moderat pada paparan beberapa strategi. Diagram harus dipilih sesuai struktur soal (misalnya strip diagram untuk perbandingan, tabel untuk rasio), digunakan konsisten untuk jenis soal serupa, dan dihubungkan ke notasi matematika.
   Sumber: https://ies.ed.gov/ncee/wwc/practiceguide/16 ; https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/wwc_mps_pg_vr.pdf

6. **Latihan bersela membantu retensi, bukan bukti kecepatan satu trik.** Meta-analisis 2025 menemukan efek kecil hingga sedang latihan bersela dibanding latihan yang dipadatkan (g=0,28; 27 studi; 53 effect sizes). Terapkan kuis kumulatif singkat pada beberapa sesi dan variasikan soal; jangan menafsirkan hasil ini sebagai bukti bahwa strategi mental tertentu lebih cepat.
   Sumber: https://eric.ed.gov/?id=EJ1478558

7. **Visualisasi ruang membutuhkan transisi konkret–gambar–representasi abstrak.** Studi desain pembelajaran visualisasi bangun kubus kelas dasar mengembangkan lintasan dari model kubus konkret, gambar 2D, sampai kode numerik tampak atas. Studi kelas V di Indonesia (sampel 26 siswa usia 11–12) juga mengidentifikasi perlunya menghubungkan visual, verbal, dan simbolik; konteks sehari-hari saja tidak otomatis menghasilkan visualisasi spasial.
   Sumber: https://www.sciencedirect.com/science/article/abs/pii/S0732312313000205 ; https://www.journal.foundae.com/index.php/jasme/article/view/813

**Batas bukti:** sumber-sumber di atas mendukung prinsip pengajaran dan beberapa representasi. Sumber tersebut tidak membuktikan bahwa teknik yang diusulkan adalah teknik tercepat untuk siswa TKA Indonesia atau bahwa target 1/1,5/2 menit sudah optimal. Klaim waktu tetap memerlukan uji lokal.

### 26.2 Arsitektur penjelasan kepada siswa

Untuk mencegah “cara cepat” menjadi hafalan tanpa makna, setiap subbab memakai pola penjelasan berikut. Ini adalah pola penyajian materi, bukan kewajiban memakai semua model dalam setiap soal.

1. **Masalah/tujuan:** “Apa yang diminta soal?” Siswa menyebutkan besaran, bentuk, atau hubungan yang dicari.
2. **Makna:** guru menunjukkan objek, garis bilangan, gambar, tabel, diagram, atau konteks yang relevan.
3. **Metode dasar:** satu penyelesaian yang benar dan dapat diikuti.
4. **Strategi alternatif:** perkenalkan satu strategi yang mengurangi langkah pada pola tertentu.
5. **Alasan:** siswa melengkapi kalimat “Cara ini bekerja karena …”.
6. **Batas:** tunjukkan satu contoh ketika strategi tidak cocok atau membutuhkan syarat tambahan.
7. **Pilih dan cek:** siswa memilih strategi dan memeriksa jawaban dengan cara independen.
8. **Latihan bertahap:** contoh lengkap → contoh rumpang → latihan mandiri → soal transfer.
9. **Kelancaran:** setelah pemahaman stabil, gunakan latihan singkat berwaktu dengan umpan balik, bukan tekanan waktu ketika konsep baru diperkenalkan.

Pertanyaan guru yang dapat dipakai:
- “Apa yang kamu ketahui dan apa yang ditanyakan?”
- “Hubungan apa yang terlihat pada angka/gambar?”
- “Adakah cara yang lebih sederhana untuk angka ini?”
- “Mengapa langkah itu sah?”
- “Pada soal seperti apa cara ini tidak cocok?”
- “Bagaimana kamu tahu jawabanmu masuk akal?”
- “Bisakah kamu menyelesaikan soal yang sama dengan cara lain?”
- “Apa yang berubah jika angkanya atau konteksnya diubah?”

### 26.3 Matriks implementasi SD — 15 subbab

| Subbab | Teknik tambahan/prioritas | Cara menjelaskan kepada siswa | Contoh penerapan dan batas |
|---|---|---|---|
| SD 1.1 Pecahan Senilai | Strip pecahan, garis bilangan, faktor pengali/pembagi bersama; kali silang hanya sebagai cek lanjutan. | “Dua pecahan senilai menempati titik yang sama pada garis bilangan atau menutupi bagian yang sama dari satu utuh.” Minta siswa tunjukkan dengan dua representasi sebelum menulis simbol. | 1/2 = 2/4 = 4/8. Tunjukkan bahwa pembilang dan penyebut dikali bilangan sama. Kali silang tidak perlu menjadi langkah pertama. |
| SD 1.2 Perbandingan dan Pengurutan Pecahan | Benchmark 0, 1/2, 1; pecahan satuan; penyebut sama; perbandingan pembilang/penyebut dengan alasan; kali silang kondisional. | “Pecahan mana yang lebih dekat ke satu utuh atau setengah?” Ajarkan siswa membuat perkiraan posisi, lalu memilih cara pembuktian. | Bandingkan 5/8 dan 3/4: 5/8=0,625 dan 3/4=0,75; atau ubah ke penyebut 8: 5/8<6/8. Benchmark membantu, tetapi jika kedua pecahan berada pada sisi patokan yang sama, perlu strategi lain. |
| SD 1.3 Relasi Bentuk Pecahan | Peta hubungan pecahan–desimal–persen; garis bilangan dan kisi 10×10; nilai tempat. | “Penyebut 100 berarti berapa dari seratus bagian? Bagaimana nilai yang sama ditulis sebagai desimal?” Hindari aturan “kali 100” tanpa menjelaskan perubahan representasi. | 3/4=75/100=0,75=75%. Jangan menganggap semua pecahan mudah diubah menjadi desimal berhingga; bedakan nilai eksak dan pembulatan. |
| SD 1.4 Operasi Bilangan Cacah | Kompensasi, make-a-ten/make-a-hundred, dekomposisi, distributif, bilangan kompatibel, estimasi. | “Apakah angka ini bisa dibuat menjadi puluhan/ratusan penuh, lalu selisihnya dikembalikan?” Gunakan garis bilangan atau array sebelum strategi mental. | 98+35=100+33=133; 18×5=(20×5)−(2×5)=90. Strategi dipilih menurut bentuk angka, bukan dipaksakan pada semua operasi. |
| SD 1.5 Operasi Bilangan Pecahan | Model strip/garis bilangan; penyebut sama; make-a-whole; pecahan × bilangan asli; pecahan ÷ bilangan asli; penyederhanaan faktor sebelum mengalikan. | “Satuan bagiannya harus sama sebelum dijumlahkan. Perkalian pecahan dengan bilangan asli berarti mengambil beberapa kelompok pecahan.” Untuk pembagian, jelaskan makna membagi sama rata atau berapa kelompok yang terbentuk sesuai operasi pada kerangka. | 1/4+2/4=3/4; 3/5×2=6/5; 3/4÷3=1/4. Jangan menjadikan pecahan ÷ pecahan sebagai inti TKA SD berdasarkan matriks yang diperiksa. |
| SD 1.6 KPK, FPB, dan Faktor | Daftar kelipatan/faktor untuk bilangan kecil; faktorisasi prima untuk bilangan lebih besar; pengelompokan faktor. | “Apakah kita mencari waktu bertemu kembali, atau ukuran kelompok terbesar yang sama?” Minta siswa menggambar garis waktu/kelompok sebelum memilih KPK atau FPB. | Jadwal berulang 4 dan 6 hari → KPK 12; 24 benda dibagi ke kelompok sama maksimum → gunakan FPB dengan jumlah kelompok/isi yang ditafsirkan benar. Jangan memilih hanya dari kata “bersama” atau “paling banyak”. |
| SD 2.1 Bangun Datar | Klasifikasi berdasarkan sifat, diagram keluarga bangun, contoh/noncontoh, dekomposisi. | “Bangun ini termasuk keluarga apa? Sifat mana yang membuatnya masuk kelompok itu?” Ajarkan sifat sisi sejajar, sama panjang, dan sudut; bukan hanya penampilan. | Persegi juga merupakan persegi panjang dan belah ketupat menurut klasifikasi inklusif yang digunakan. Nyatakan konvensi trapesium secara konsisten. |
| SD 2.2 Bangun Ruang dan Visualisasi | Kubus satuan; susun-bongkar; tampak depan/atas/samping; kode angka tampak atas; hitung lapisan. | “Jika kita melihat dari atas, berapa kubus terlihat pada setiap posisi? Berapa tinggi tumpukannya?” Siswa membangun model, menggambar tampak, baru membaca kode. | Susunan kubus bertingkat: tabel tampak atas menuliskan tinggi tiap posisi. Jangan menebak kubus tersembunyi bila gambar tidak memberi informasi cukup. Fokus inti pada kubus, balok, dan gabungannya. |
| SD 2.3 Satuan Panjang | Analisis satuan/faktor konversi, tabel nilai tempat, perkiraan ukuran sebelum konversi. | “Satuan tujuan lebih kecil atau lebih besar? Apakah angka hasil harus lebih besar atau lebih kecil?” Tulis faktor 10/100/1.000 dan satuannya. | 2,4 km=2.400 m. Jangan hanya menggeser koma tanpa menunjukkan arah dan alasan. |
| SD 2.4 Satuan Volume dan Berat | Tangga lengkap satuan kapasitas/volume dan massa; faktor konversi; pasangan angka kompatibel; analisis satuan. | “Besaran apa yang diukur: kapasitas/volume atau massa?” Siswa menyebut satuan awal, satuan tujuan, dan faktor konversinya. | 1,5 L=1.500 ml; 2,4 kg=2.400 g. Jangan menyatakan ml=gram secara umum; pendekatan 1 ml≈1 g hanya untuk air pada kondisi biasa. |
| SD 2.5 Waktu dan Kecepatan | Garis waktu, lompatan bertahap, tabel jarak–waktu–kecepatan, penyamaan satuan. | “Berapa lama sampai jam bulat berikutnya? Berapa lama dari sana ke waktu akhir?” Untuk kecepatan, “satuan waktunya sudah sama belum?” | 08.45→09.00 (15 menit)→11.00 (2 jam)→11.20 (20 menit), total 2 jam 35 menit. Untuk kecepatan, samakan jam/menit dan km/m terlebih dahulu. |
| SD 2.6 Keliling, Luas, dan Volume | Dekomposisi/komposisi bangun, grid, kompensasi luas, pengelompokan perkalian; rumus dipetakan per bentuk. | “Apakah lebih mudah memecah bangun atau melengkapinya lalu mengurangi bagian kosong?” Bedakan panjang tepi, daerah yang ditutupi, dan ruang yang diisi. | Bangun L dipecah menjadi dua persegi panjang; volume gabungan kubus/balok dijumlahkan bagian yang tidak tumpang tindih. V=p×l×t hanya untuk balok; kubus V=s³. |
| SD 2.7 Sudut dan Penaksiran | Sudut acuan 90°/180°; pojok kertas; membandingkan bukaan; estimasi sebelum pengukuran. | “Apakah bukaan lebih kecil, sama, atau lebih besar dari sudut siku-siku?” Tekankan bahwa panjang kaki sudut tidak menentukan besar sudut. | Perkirakan sudut 35° sebagai kurang dari 90°, lalu cocokkan dengan gambar/alat ukur. Stimulus harus jelas dan tidak boleh hanya berupa deskripsi verbal ambigu. |
| SD 3.1 Penyajian Data | Baca judul, kategori, skala, legenda; tabel frekuensi; piktogram dan diagram batang; estimasi selisih. | “Apa yang dihitung? Satu gambar mewakili berapa? Skala sumbu naik berapa?” Minta siswa menyebut data sebelum menyimpulkan. | Jika satu gambar mewakili 5 benda, tiga gambar berarti 15, bukan 3. Bentuk inti mengikuti matriks: gambar, piktogram, diagram batang, tabel frekuensi. |
| SD 3.2 Interpretasi Data | Strategi pertanyaan–bukti–kesimpulan; perbandingan kategori; identifikasi informasi yang tidak didukung data. | “Kesimpulan mana yang benar-benar didukung tabel/grafik? Angka mana yang menjadi buktinya?” | Dari tabel penjualan, siswa menyebut kategori terbanyak dan selisihnya. Mean/median/modus tetap pengayaan, bukan inti eksplisit SD pada matriks yang diperiksa. |

### 26.4 Matriks implementasi SMP — 17 subbab

| Subbab | Teknik tambahan/prioritas | Cara menjelaskan kepada siswa | Contoh penerapan dan batas |
|---|---|---|---|
| SMP 1.1 Sifat Bilangan | Kompensasi, distributif, pengelompokan faktor, angka kompatibel, estimasi dan pemeriksaan balik. | “Sifat operasi mana yang membuat pengelompokan ini lebih mudah tanpa mengubah nilai?” Minta siswa menandai sifat komutatif/asosiatif/distributif yang digunakan. | 99×15=(100−1)×15=1.485; 25×16=(25×4)×4=400. Tidak semua pemfaktoran mengurangi langkah. |
| SMP 1.2 Estimasi | Angka kompatibel; pembulatan terarah; batas atas/bawah; estimasi dua tingkat (kasar dan representatif). | “Kita butuh perkiraan seberapa teliti? Apakah pembulatan membuat hasil terlalu besar atau kecil?” Siswa menyatakan tujuan dan arah estimasi. | 48×53≈50×50=2.500; nilai eksak 2.544. Estimasi Rp200.000 dari 23×Rp12.500 terlalu kasar bila digunakan sebagai perkiraan dekat; tunjukkan kisaran atau angka kompatibel. |
| SMP 1.3 Rasio | Unit rate, tabel rasio, double number line, tape diagram, scaling/buildup; cross-multiplication sebagai algoritma lanjutan. | “Apa arti setiap satu unit? Apakah rasio tetap? Jika satu besaran dikali 3, apakah yang lain juga?” Bedakan rasio senilai dari hubungan yang hanya sama-sama naik/turun. | 3 barang Rp18.000 → Rp6.000/barang → 7 barang Rp42.000 jika harga per barang tetap. Pekerja×hari konstan hanya dengan pekerjaan dan produktivitas tetap. |
| SMP 2.1 Persamaan Linear | Relational thinking, operasi setara, struktur faktor, substitusi/cek. | “Operasi apa yang sama-sama bisa dilakukan pada kedua ruas? Adakah faktor yang bisa disederhanakan lebih dahulu?” Pindah ruas diperkenalkan setelah siswa memahami kesetaraan. | 4(x+2)=12 → x+2=3 → x=1. Siswa memeriksa dengan substitusi. Jangan membatalkan faktor jika syaratnya tidak terpenuhi. |
| SMP 2.2 Pertidaksamaan Linear | Garis bilangan, uji nilai, operasi setara, interpretasi domain kontekstual. | “Bilangan mana yang memenuhi? Jika kedua ruas dibagi bilangan negatif, apa yang berubah pada urutan?” | −2x<6 → x>−3; uji x=0. Tanda dibalik hanya saat mengalikan/membagi kedua ruas dengan bilangan negatif. |
| SMP 2.3 SPLDV | Pilih eliminasi dari koefisien; penyamaan koefisien; substitusi bila satu variabel mudah diisolasi; cek dua persamaan. | “Variabel mana yang paling mudah dihilangkan? Apakah koefisiennya sudah sama atau berlawanan?” | x+y=10 dan x−y=4 → jumlahkan langsung. Untuk koefisien lain, samakan kelipatan dahulu; jangan memaksakan eliminasi langsung. |
| SMP 2.4 Operasi Aljabar | Suku sejenis dengan model simbolik; distributif; faktorisasi sederhana; error analysis. | “Apa yang membuat dua suku sejenis? Bagian mana koefisien dan mana variabel?” Bandingkan contoh benar dan salah. | 3x+2x=5x, tetapi 3x+2y tidak dapat menjadi 5xy. Pangkat variabel harus diperhatikan. |
| SMP 2.5 Fungsi | Tabel input-output, aturan fungsi, domain-kodomain-range, substitusi, representasi verbal/grafik/pasangan. | “Jika input berubah, bagaimana output berubah? Apakah setiap input punya tepat satu output?” Hubungkan tabel ke aturan simbolik. | f(x)=3x−5; f(4)=7. Bedakan (−3)² dan −3²; tanda kurung penting. |
| SMP 2.6 Barisan Bilangan | Tabel selisih/rasio, rekonstruksi suku, rumus suku ke-n, deret berhingga melalui pasangan/struktur. | “Apa yang tetap: selisih atau rasio? Bagaimana membuktikan pola berlaku untuk suku yang diminta?” | Aritmetika 2,5,8,… beda 3; geometri 3,6,12,… rasio 2. Untuk deret, tunjukkan pasangan suku atau rumus jumlah; jangan menebak pola dari dua suku saja. |
| SMP 3.1 Sudut | Tandai garis sejajar/transversal, beri kode sudut, gunakan pasangan sudut dan jumlah 180°/jumlah sudut segitiga. | “Garis mana yang sejajar? Sudut mana yang sehadap/berseberangan/dalam sepihak? Apa alasan hubungannya?” | X/Z/F hanya mnemonic setelah diagram dan syarat sejajar dikenali. |
| SMP 3.2 Pythagoras | Kenali sisi miring, cek tripel, estimasi kuadrat, gunakan akar bila perlu. | “Sisi mana berhadapan dengan sudut 90°? Apakah angka membentuk tripel? Bagaimana mengecek kuadratnya?” | 6-8-10 dapat dikenali sebagai 3-4-5 dikali 2. Jika tidak cocok tripel, gunakan a²+b²=c² dan akar. |
| SMP 3.3 Kesebangunan | Korespondensi sisi/sudut, faktor skala, AA/SAS/SSS, rasio luas kuadrat rasio sisi; kongruensi. | “Sudut/sisi mana yang bersesuaian? Faktor pengalinya berapa? Mengapa luas berubah dengan kuadrat?” | Rasio sisi 2:3 → rasio luas 4:9 hanya bila bangun sebangun. Sertakan diagram panah korespondensi. |
| SMP 3.4 Bangun Ruang | Jaring-jaring dengan potong-lipat, identifikasi sisi alas/tutup/selimut, hitung elemen dengan struktur prisma/limas. | “Sisi mana yang bertemu ketika dilipat? Apakah ukuran dan posisi sisi cocok?” Minta siswa membayangkan lipatan dari bentuk 2D ke 3D. | Selimut kerucut adalah juring, tidak selalu setengah lingkaran. Prisma segiempat bukan selalu balok. Cakupan jaring-jaring: prisma, tabung, limas, kerucut. |
| SMP 3.5 Transformasi Geometri | Grid koordinat, vektor perpindahan, garis cermin, pusat dan sudut rotasi, pusat/faktor dilatasi; titik uji. | “Apa yang tetap dan apa yang berubah: jarak, arah, ukuran, atau orientasi?” Gunakan satu titik uji untuk memeriksa aturan. | Translasi mempertahankan ukuran; refleksi membalik orientasi; rotasi perlu pusat/arah/sudut; dilatasi perlu pusat/faktor. Terapkan pada titik, garis, bangun datar. |
| SMP 3.6 Luas dan Volume Bangun Ruang | Dekomposisi/komposisi luas poligon dan lingkaran; volume prisma/limas/bola; estimasi satuan kubik dan hubungan dimensi. | “Bangun gabungan bisa dipecah menjadi apa? Untuk volume, apa luas alas dan tinggi tegaknya?” Siswa menulis satuan kuadrat/kubik. | Volume prisma = luas alas×tinggi; limas = 1/3 luas alas×tinggi; bola sesuai rumus. Selaraskan latihan inti dengan matriks: keliling/luas poligon, lingkaran, gabungan; volume prisma, limas, bola. Jangan menggeser fokus ke volume tabung/kerucut yang tidak disebut pada daftar volume resmi yang diperiksa. |
| SMP 4.1 Statistika | Bandingkan kelompok melalui tabel/plot; mean dengan deviasi dari acuan; median dan range; jelaskan pusat serta sebaran. | “Kelompok mana yang lebih tinggi pusatnya? Mana yang lebih bervariasi? Apakah mean saja cukup?” | Dua kelompok bisa memiliki mean sama tetapi sebaran berbeda. Jangan menyimpulkan karakter seluruh data dari satu ukuran. |
| SMP 4.2 Peluang | Ruang sampel eksplisit, peluang teoretis, tabel frekuensi eksperimen, frekuensi relatif, perbandingan empiris-teoretis. | “Berapa kali kejadian muncul dibanding jumlah percobaan? Apakah frekuensi relatif sama dengan peluang teoretis atau hanya mendekatinya?” | 18 kali muncul dari 60 percobaan → frekuensi relatif 0,3. Hasil eksperimen dapat berbeda; frekuensi harapan bukan hasil yang dijamin. |

### 26.5 Teknik tambahan lintas topik yang masih diperlukan

Tambahan strategi pada §25 perlu dilengkapi dengan komponen berikut agar seluruh kompetensi TKA terlayani:

| Komponen | Mengapa diperlukan | Implementasi |
|---|---|---|
| Diagram batang/tape diagram dan tabel | Membantu soal cerita, perbandingan bagian-keseluruhan, dan rasio. | Ajarkan memilih diagram sesuai hubungan, bukan menggambar cerita secara dekoratif. |
| Double number line | Menjaga dua kuantitas berbeda satuan tetap terhubung. | Gunakan pada skala, kecepatan, harga per unit, dan rasio. |
| Estimasi batas atas/bawah | Menghindari estimasi yang terlalu kasar dan membantu memeriksa hasil. | Minta siswa memberi kisaran, bukan hanya satu angka pembulatan, pada soal yang sesuai. |
| Analisis kesalahan (worked-example errors) | Mengubah kesalahan umum menjadi kesempatan memahami syarat strategi. | Sajikan solusi salah yang ditandai jelas; siswa menemukan langkah salah, alasan, dan perbaikannya. |
| Strategi cek independen | Mencegah kecepatan mengorbankan akurasi. | Operasi balik, substitusi, estimasi, uji nilai, cek satuan, dan pemeriksaan diagram. |
| Pemilihan strategi berdasarkan struktur | Mencegah penggunaan satu trik untuk semua soal. | Siswa membandingkan dua metode pada soal setara dan menyebut validitas, efisiensi, serta kecocokannya. |
| Visualisasi 3D/transformasi | Kompetensi spasial dan transformasi tidak dapat dipenuhi dengan hafalan rumus saja. | Gunakan model kubus, tampak ortogonal, grid koordinat, lipat-jaring, dan titik uji. |
| Interpretasi data dan variasi | Mengembangkan penalaran, bukan hanya hitung statistik. | Gunakan pertanyaan “apa yang didukung data/tidak didukung data?” dan bandingkan dua kelompok. |

### 26.6 Contoh format penjelasan langsung kepada siswa

**Contoh SD — kompensasi 98 + 35**

- Cara biasa: 98 + 35.
- Guru bertanya: “98 kurang berapa agar menjadi 100?”
- Siswa: “Kurang 2.”
- Guru: “Kalau 98 kita tambah 2, apa yang harus dilakukan pada 35 agar jumlah tetap?”
- Siswa: “35 dikurangi 2.”
- Strategi: 98+35 = 100+33 = 133.
- Cek: 100+33 memang 133; perkiraan 100+35 sedikit lebih besar.

Kalimat konsep: **“Kita memindahkan 2 dari satu bilangan ke bilangan lain. Jumlah total tidak berubah, tetapi hitungannya menjadi lebih mudah.”**

**Contoh SD — membandingkan 5/8 dan 3/4**

- Guru: “Mana yang lebih dekat ke satu utuh?”
- Siswa dapat melihat 3/4 = 6/8.
- Jadi 5/8 < 6/8 = 3/4.
- Guru: “Mengapa kita boleh mengubah 3/4 menjadi 6/8?”
- Siswa: “Karena pembilang dan penyebut dikali 2, jadi nilainya tetap.”

Kalimat konsep: **“Pecahan senilai menunjukkan besar yang sama, hanya jumlah bagian yang digunakan berbeda.”**

**Contoh SMP — rasio unit rate**

- Soal: 3 buku berharga Rp18.000. Berapa harga 7 buku dengan harga per buku tetap?
- Guru: “Apa yang kita cari dahulu agar mudah?”
- Siswa: “Harga satu buku.”
- Hitung: Rp18.000÷3=Rp6.000 per buku; 7×Rp6.000=Rp42.000.
- Cek: 3 buku kembali menghasilkan Rp18.000.
- Guru memberi contoh tandingan: harga paket 3 buku mungkin diskon; jika harga per buku berubah, proporsi tidak otomatis berlaku.

Kalimat konsep: **“Unit rate adalah nilai untuk satu unit. Kita boleh mengalikan jika nilai per unit tetap.”**

**Contoh SMP — memilih strategi SPLDV**

- Sistem: x+y=10 dan x−y=4.
- Guru: “Koefisien variabel mana yang sudah saling menghilangkan?”
- Siswa: “+y dan −y.”
- Maka jumlahkan persamaan: 2x=14, sehingga x=7 dan y=3.
- Cek kedua persamaan.
- Contoh tandingan: jika koefisien y tidak berlawanan, samakan koefisien terlebih dahulu atau gunakan substitusi.

Kalimat konsep: **“Kita memilih eliminasi langsung karena satu variabel sudah memiliki koefisien yang berlawanan.”**

### 26.7 Rekomendasi struktur latihan per subbab

Jangan hanya menambahkan satu contoh cara cepat. Setiap subbab idealnya memiliki urutan latihan:

1. **Diagnostik konsep:** 1–2 butir untuk memastikan prasyarat.
2. **Contoh dasar terbimbing:** guru/model menunjukkan alasan setiap langkah.
3. **Contoh strategi alternatif:** satu pola yang memang cocok untuk teknik cepat.
4. **Contoh kontra:** soal yang tampak mirip tetapi tidak cocok dengan teknik tersebut.
5. **Latihan rumpang:** siswa melengkapi sebagian langkah dan menjelaskan alasannya.
6. **Latihan pemilihan:** dua atau tiga soal campuran; siswa memilih strategi sendiri.
7. **Latihan transfer/penalaran:** angka, konteks, atau representasi berbeda.
8. **Latihan kelancaran:** setelah penguasaan konsep, latihan singkat dengan umpan balik dan target bertahap.
9. **Cek retensi:** kuis bersela pada sesi berikutnya.

Jumlah butir di atas adalah rancangan struktur, bukan ketentuan jumlah soal resmi TKA. Sesuaikan beban dengan waktu belajar dan kebutuhan siswa.

### 26.8 Apakah perlu teknik lebih banyak lagi?

**Tidak perlu menambah trik tanpa batas.** Penambahan yang paling bernilai setelah tahap ini adalah:
- membangun *strategy selection*: kapan memilih strategi A atau B;
- membangun *error diagnosis*: mengapa siswa memilih teknik yang salah;
- mengembangkan *worked examples* dan contoh kontra;
- menghubungkan tiap strategi dengan representasi dan notasi;
- menguji transfer pada soal baru;
- menguji waktu dan akurasi per tingkat penguasaan siswa.

Teknik baru hanya boleh masuk jika memiliki manfaat yang jelas, syarat yang dapat dijelaskan, dan tidak menduplikasi strategi yang sudah ada. Jika dua strategi sama-sama benar, materi sebaiknya menunjukkan perbandingan dan kondisi pemilihan, bukan menetapkan satu sebagai pemenang tanpa data.

### 26.9 Keputusan tahap dan status

| Area | Status | Catatan |
|---|---|---|
| Riset mendalam representasi, pecahan, rasio, aljabar, visualisasi ruang, kelancaran | COMPLETED (desk research) | Sumber primer WWC/IES, National Academies, dan riset peer-reviewed ditelaah |
| Implementasi teknik tambahan pada 15 subbab SD | COMPLETED (design proposal) | Strategi, cara menjelaskan, contoh, batas penggunaan dicantumkan |
| Implementasi teknik tambahan pada 17 subbab SMP | COMPLETED (design proposal) | Strategi, cara menjelaskan, contoh, batas penggunaan dicantumkan |
| Naskah penjelasan siswa | COMPLETED (sample scripts) | Contoh SD dan SMP disertakan; belum seluruh kartu HTML |
| Rancangan latihan per subbab | DEFINED | Diagnostik → terbimbing → alternatif → kontra → rumpang → pemilihan → transfer → kelancaran |
| Uji kelas dan validasi waktu/akurasi | NOT TESTED | Membutuhkan siswa sasaran dan instrumen uji |
| Klaim teknik paling cepat/efektif | NOT APPROVED | Tidak dibuat tanpa hasil uji |
| Revisi HTML SD/SMP | TIDAK TERMASUK PEKERJAAN | Materi hasil revisi dikerjakan pada dokumen bab. |


### 26.10 Referensi tambahan yang diperiksa

- WWC/IES, *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades* (2021): https://ies.ed.gov/ncee/wwc/PracticeGuide/26
- WWC/IES, Recommendation 6 — Timed Activities: https://ies.ed.gov/ncee/WWC/Docs/PracticeGuide/WWC2021006-Math-PG.pdf#page=58
- WWC/IES, *Developing Effective Fractions Instruction for Kindergarten Through 8th Grade*: https://ies.ed.gov/ncee/wwc/docs/practiceguide/fractions_pg_093010.pdf
- Roesslein & Codding (2019), *Fraction Interventions for Struggling Elementary Math Learners: A Review of the Literature*: https://eric.ed.gov/?id=EJ1204830
- Systematic review/meta-analysis, *Identifying Key Instructional Practices in Rational Number Interventions*: https://journals.sagepub.com/doi/10.1177/07319487241288823
- IES/REL, *Teaching Fractions Toolkit*, Module 5 — ratio, rate, proportion: https://ies.ed.gov/ncee/rel/fractions-grade-6/intro
- Connected Mathematics Project, *Comparing and Scaling*: https://connectedmath.msu.edu/teacher-guide/comparing-and-scaling.aspx
- Minnesota STEM Teacher Center, *Represent Proportional Relationships*: https://stemtc.scimathmn.org/frameworks/722a-represent-proportional-relationships
- WWC/IES, *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students*: https://ies.ed.gov/ncee/wwc/practiceguide/20
- IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction in Middle and High School*: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/intro
- WWC/IES, *Improving Mathematical Problem Solving in Grades 4 Through 8*: https://ies.ed.gov/ncee/wwc/practiceguide/16
- Jacqueline J. Sack (2013), *Development of a top-view numeric coding teaching-learning trajectory within an elementary grades 3-D visualization design research project*: https://www.sciencedirect.com/science/article/abs/pii/S0732312313000205
- Studi kelas V Indonesia, *Geometry from coastal life: A grounded theory of primary students’ 3D geometry understanding in Northern Coastal West Java*: https://www.journal.foundae.com/index.php/jasme/article/view/813
- Murray, Horner & Göbel (2025), *A Meta-Analytic Review of the Effectiveness of Spacing and Retrieval Practice for Mathematics Learning*: https://eric.ed.gov/?id=EJ1478558
## 27. Audit Mendalam Cara Cepat per Subbab — Standar, Metode, dan Keputusan

**Keputusan pemilik materi (30 Desember 2026):** seluruh cara cepat pada materi TKA Matematika SD dan SMP wajib diaudit per subbab, bukan hanya ditinjau secara umum. Audit mencakup strategi yang sudah tertulis di HTML sumber maupun usulan pemantapan/upgrade Markdown. Tujuannya memastikan strategi benar secara matematis, dapat diajarkan, efisien untuk tipe soal yang sesuai, memiliki jumlah langkah yang wajar, serta tidak membutuhkan prasyarat yang belum diajarkan.

**Status saat bagian ini ditambahkan:** standar dan rancangan audit ditetapkan; audit terperinci per butir untuk seluruh 32 subbab **BELUM SELESAI**. Materi Markdown SD/SMP yang sudah ditingkatkan sebelumnya belum boleh dianggap sebagai hasil audit efektivitas. Tidak ada klaim strategi paling cepat/terefektif sebelum pengujian siswa.

### 27.1 Pertanyaan wajib untuk setiap strategi

Untuk setiap cara cepat, auditor wajib menjawab dan mencatat:

1. **Benar secara matematis?** Sifat, definisi, rumus, operasi, dan transformasi yang dipakai valid atau tidak?
2. **Langkahnya tepat?** Apakah setiap transisi sah; adakah langkah yang dilewati sehingga siswa berisiko salah memahami?
3. **Efisien?** Dibandingkan prosedur standar dan alternatif lain, apakah strategi benar-benar mengurangi operasi, beban kognitif, atau waktu?
4. **Berapa langkahnya?** Berapa langkah inti minimum dan berapa langkah penjelasan/pemeriksaan yang tetap perlu ditampilkan?
5. **Mudah diajarkan?** Apakah bahasa, representasi, dan notasi sesuai tingkat SD/SMP?
6. **Prasyaratnya apa?** Apakah siswa perlu menguasai konsep, fakta bilangan, rumus, atau keterampilan lain terlebih dahulu?
7. **Kapan berlaku/tidak berlaku?** Apa syarat, batas, asumsi, pengecualian, dan contoh kontra?
8. **Bagaimana memeriksa hasil?** Apakah tersedia pemeriksaan independen melalui operasi balik, substitusi, estimasi, satuan, diagram, atau uji nilai?
9. **Apakah sesuai cakupan TKA?** Apakah strategi untuk materi inti, prasyarat/pendukung, atau pengayaan?
10. **Apakah efektif bagi siswa sasaran?** Adakah data ketepatan, waktu, kesalahan, pemahaman, retensi, dan transfer? Jika belum ada, status harus tetap “belum diuji”.

### 27.2 Standar jumlah langkah

Tidak ada jumlah langkah universal untuk semua soal. Target awal untuk menyunting contoh dan mengajarkan prosedur:

| Kompleksitas prosedur | Target langkah inti | Catatan |
|---|---:|---|
| Sangat sederhana | 1–2 | Pengenalan fakta/pola atau satu operasi langsung |
| Rutin sederhana | 2–3 | Prosedur dengan satu keputusan dan satu/dua operasi |
| Menengah | 3–4 | Beberapa operasi atau transformasi yang saling terkait |
| Kompleks/penalaran | 4–5 atau lebih | Pemodelan, beberapa konsep, kondisi, dan interpretasi |

Ketentuan:
- Angka di atas adalah **panduan editorial**, bukan batas wajib atau target waktu resmi TKA.
- Satu “langkah” harus mewakili satu tindakan/keputusan matematis yang bermakna; jangan memecah satu operasi menjadi banyak langkah kosmetik atau menggabungkan beberapa keputusan berbeda menjadi satu langkah.
- Pisahkan **langkah inti penyelesaian**, **alasan matematis**, dan **langkah pemeriksaan** agar jumlah langkah dapat dibandingkan secara adil.
- Jangan menghapus alasan, syarat, atau pemeriksaan penting hanya demi mengurangi jumlah langkah.
- Jika strategi ringkas hanya cocok untuk bilangan/struktur tertentu, sebutkan syaratnya secara eksplisit.
- Sajikan cara konseptual terlebih dahulu; strategi ringkas dapat diperkenalkan setelah konsep dan prosedur dasar dikuasai.

### 27.3 Rubrik penilaian strategi

Nilai tiap dimensi 0–2. Skor ini membantu memprioritaskan revisi, bukan menggantikan pertimbangan ahli atau uji siswa.

| Dimensi | 0 | 1 | 2 |
|---|---|---|---|
| Ketepatan matematis | Salah/tidak sah | Benar dengan syarat yang belum jelas | Benar dan syarat dinyatakan |
| Kelengkapan langkah | Ada lompatan/kekeliruan | Dapat diikuti tetapi ada alasan yang hilang | Langkah dan alasan cukup jelas |
| Efisiensi | Tidak efisien/menambah beban | Setara atau hanya kadang lebih ringkas | Ada keuntungan jelas pada tipe soal yang ditentukan |
| Kesesuaian jenjang | Terlalu sulit/tidak sesuai | Perlu scaffolding tambahan | Bahasa dan prasyarat sesuai jenjang |
| Prasyarat | Prasyarat penting tidak diajarkan | Prasyarat disebut tetapi belum dipastikan | Prasyarat diajarkan/terpenuhi |
| Batas penggunaan | Tidak disebut/menyesatkan | Sebagian disebut | Kondisi, kontra-contoh, dan pengecualian cukup |
| Pemeriksaan hasil | Tidak tersedia | Pemeriksaan terbatas | Ada pemeriksaan independen yang tepat |
| Kesesuaian cakupan | Di luar cakupan tanpa label | Status cakupan belum jelas | Diberi label inti/pendukung/pengayaan dengan tepat |

Interpretasi skor maksimum 16:
- **14–16:** layak secara desain untuk masuk tahap uji; bukan bukti efektivitas empiris.
- **10–13:** perlu revisi terarah sebelum uji.
- **0–9:** desain strategi perlu dirancang ulang atau dipindahkan ke pengayaan/dihapus setelah verifikasi.
- **Gagal kritis:** kesalahan matematis, syarat penggunaan yang membahayakan pemahaman, atau jawaban salah membuat strategi otomatis berstatus **REVISI/DITOLAK**, tanpa memandang skor total.

### 27.4 Matriks audit per subbab — SD (15 subbab)

| Subbab | Fokus audit cara cepat | Prasyarat/materi tambahan yang perlu diperiksa | Risiko yang harus diuji |
|---|---|---|---|
| SD 1.1 Pecahan Senilai | Faktor pengali/pembagi yang sama; penyederhanaan; uji kali silang | Makna pembilang/penyebut, satuan utuh, faktor dan FPB | Membagi dengan faktor yang bukan pembagi keduanya; mengira tampilan berbeda berarti nilai berbeda |
| SD 1.2 Perbandingan Pecahan | Pecahan acuan, penyebut sama, pembilang sama, perkalian silang | Pecahan senilai, garis bilangan, pecahan acuan 0, 1/2, 1 | Kali silang tanpa syarat penyebut positif; memilih metode tidak efisien |
| SD 1.3 Relasi Bentuk Pecahan | Konversi pecahan–desimal–persen dan pemilihan representasi | Pembagian, nilai tempat desimal, persen sebagai per seratus | Desimal berulang, salah geser koma, menyamakan persen dengan angka biasa |
| SD 1.4 Operasi Bilangan Cacah | Kompensasi, pengelompokan, distributif, algoritma standar | Nilai tempat, fakta dasar operasi, sifat operasi | Kompensasi tidak menjaga nilai; strategi mental menambah beban |
| SD 1.5 Operasi Bilangan Pecahan | Penyebut sama/KPK, model bagian, kali/bagi dengan bilangan asli sesuai batas SD | Pecahan senilai, makna operasi, pembagian dan perkalian bilangan asli | Menggunakan aturan kali/bagi pecahan tanpa memahami konteks; materi di luar batas inti SD |
| SD 1.6 KPK, FPB, dan Faktor | Daftar kelipatan/faktor, faktorisasi prima, pemilihan KPK vs FPB | Kelipatan, faktor, bilangan prima, pembagian habis | Salah memilih KPK/FPB hanya dari kata kunci; daftar menjadi panjang/tidak efisien |
| SD 2.1 Bangun Datar | Klasifikasi sifat, dekomposisi, pengenalan simetri/sisi/sudut | Garis, ruas, sudut, sejajar, tegak lurus | Mengandalkan bentuk gambar prototipe; definisi trapesium tidak konsisten |
| SD 2.2 Bangun Ruang dan Visualisasi | Tampak depan/atas/samping, kubus satuan, lapisan dan susunan | Orientasi spasial, tampak ortogonal, hitung per posisi | Menebak kubus tersembunyi; gambar tidak cukup menentukan satu jawaban |
| SD 2.3 Satuan Panjang | Faktor konversi, tabel satuan, estimasi ukuran | Nilai tempat, perkalian/pembagian 10 dan pangkatnya | Arah konversi salah; hasil tidak masuk akal; satuan hilang |
| SD 2.4 Satuan Volume dan Berat | Konversi kapasitas/volume dan massa; analisis satuan | Hubungan L–mL dan kg–g serta tangga satuan sesuai kerangka | Menyamakan massa dengan volume; menganggap 1 mL=1 g untuk semua zat |
| SD 2.5 Waktu dan Kecepatan | Garis waktu, lompatan bertahap, rumus segitiga jarak–kecepatan–waktu | Konversi jam/menit/detik dan km/m | Salah pinjam waktu atau mencampur satuan; menganggap kecepatan konstan tanpa informasi |
| SD 2.6 Keliling, Luas, dan Volume | Dekomposisi/komposisi, kompensasi luas, rumus sesuai bangun | Satuan panjang/luas/volume, sifat bangun, luas alas | Tertukar keliling-luas-volume; menghitung bagian tumpang tindih dua kali |
| SD 2.7 Sudut dan Penaksiran | Sudut acuan 90°/180°, estimasi, penggunaan alat ukur | Garis, sudut, satuan derajat | Mengukur panjang kaki alih-alih bukaan; gambar tidak berskala/ambigu |
| SD 3.1 Penyajian Data | Baca skala, legenda, piktogram, tabel frekuensi, diagram batang | Hitung dasar, kategori, skala dan satuan | Salah baca skala/ikon; sumbu terpotong atau stimulus tidak lengkap |
| SD 3.2 Interpretasi Data | Total, selisih, perbandingan, kesimpulan berbasis bukti | Membaca tabel/grafik, operasi dasar | Menarik kesimpulan yang tidak didukung data; memasukkan statistik pengayaan sebagai inti |

### 27.5 Matriks audit per subbab — SMP (17 subbab)

| Subbab | Fokus audit cara cepat | Prasyarat/materi tambahan yang perlu diperiksa | Risiko yang harus diuji |
|---|---|---|---|
| SMP 1.1 Sifat Bilangan | Komutatif/asosiatif/distributif, kompensasi, faktorisasi, operasi bilangan | Bilangan bulat/rasional/irasional, faktor prima, pangkat dan akar sesuai cakupan | Menerapkan sifat pada operasi yang tidak memenuhi; trik angka khusus digeneralisasi |
| SMP 1.2 Estimasi | Angka kompatibel, pembulatan terarah, rentang batas, cek kewajaran | Nilai tempat, pembulatan, operasi dan satuan | Estimasi terlalu kasar/berbias; tidak menyatakan tingkat ketelitian |
| SMP 1.3 Rasio | Unit rate, tabel rasio, garis bilangan ganda, skala, senilai/berbalik nilai | Pecahan, proporsi, satuan, laju | Menganggap dua besaran proporsional tanpa syarat; cross-multiplication tanpa pemodelan |
| SMP 2.1 Persamaan Linear | Operasi setara, isolasi variabel, penyederhanaan struktur | Bilangan negatif, distributif, pecahan, kesetaraan | “Pindah ruas” sebagai mantra tanpa operasi setara; pembatalan tidak sah |
| SMP 2.2 Pertidaksamaan | Operasi setara, pembalikan tanda, garis bilangan, uji nilai | Operasi bilangan negatif, interval, domain kontekstual | Membalik tanda hanya karena melihat bilangan negatif; lupa syarat variabel |
| SMP 2.3 SPLDV | Eliminasi langsung, penyamaan koefisien, substitusi, pemilihan metode | Persamaan linear, operasi aljabar, pemodelan | Salah mengalikan seluruh ruas; hanya memeriksa satu persamaan |
| SMP 2.4 Operasi Aljabar | Suku sejenis, distributif, pengelompokan, faktorisasi | Variabel, koefisien, pangkat, operasi bilangan | Menggabungkan suku tak sejenis; salah tanda saat membuka kurung |
| SMP 2.5 Fungsi | Substitusi, tabel input-output, representasi, domain-kodomain-range | Operasi aljabar, koordinat dan relasi | Menyamakan range dengan kodomain; salah menangani tanda negatif/pangkat |
| SMP 2.6 Barisan Bilangan | Selisih/rasio, suku ke-n, jumlah deret berhingga | Operasi pangkat, pola, persamaan sederhana | Menebak pola dari terlalu sedikit suku; salah membedakan suku dan jumlah |
| SMP 3.1 Sudut | Pasangan sudut, garis sejajar/transversal, sudut segitiga | Jenis sudut, garis sejajar, jumlah sudut | Menggunakan relasi sudut tanpa memastikan garis sejajar; salah identifikasi posisi |
| SMP 3.2 Pythagoras | Kenali sisi miring, tripel, estimasi kuadrat, akar | Kuadrat, akar, segitiga siku-siku | Memakai pada segitiga bukan siku-siku; sisi miring salah ditentukan |
| SMP 3.3 Kesebangunan dan Kekongruenan | Korespondensi, AA/SAS/SSS, faktor skala, rasio luas | Sudut, rasio, operasi pecahan | Pasangan sisi tidak bersesuaian; menerapkan rasio luas pada bangun yang tidak sebangun |
| SMP 3.4 Bangun Ruang | Jaring-jaring, lipat-buka, unsur prisma/tabung/limas/kerucut sesuai cakupan | Poligon, lingkaran, luas, visualisasi 3D | Jaring-jaring tidak dapat dilipat; selimut kerucut dianggap selalu setengah lingkaran |
| SMP 3.5 Transformasi Geometri | Aturan koordinat, vektor, refleksi, rotasi, dilatasi | Koordinat Kartesius, bilangan negatif, skala dan sudut | Rumus dipakai tanpa menyebut pusat/garis/sudut/faktor; cakupan inti belum terkonfirmasi |
| SMP 3.6 Luas dan Volume | Dekomposisi luas, luas lingkaran/gabungan, volume prisma/limas/bola sesuai kerangka | Luas alas, tinggi tegak, satuan kuadrat/kubik, π | Rumus bangun salah; memasukkan tabung/kerucut sebagai fokus inti tanpa dasar kerangka |
| SMP 4.1 Statistika | Mean, median, modus, range; perbandingan pusat dan sebaran | Urutan data, operasi, tabel/diagram | Mean saja dipakai untuk menyimpulkan; data belum diurutkan untuk median |
| SMP 4.2 Peluang | Ruang sampel, peluang teoretis, frekuensi relatif/empiris | Pecahan, rasio, pencacahan sederhana | Menganggap frekuensi relatif harus sama dengan peluang teoretis; asumsi kejadian adil tidak disebut |

### 27.6 Protokol pengujian strategi

Untuk setiap strategi yang akan dipertahankan:

1. **Uji rutin:** minimal dua butir dengan struktur langsung untuk memeriksa prosedur.
2. **Uji variasi:** minimal dua butir dengan angka, susunan, representasi, atau konteks berbeda.
3. **Uji kontra/batas:** minimal satu butir yang tampak mirip tetapi syarat strategi tidak terpenuhi, atau strategi tersebut bukan pilihan yang efisien.
4. **Uji transfer/penalaran:** minimal satu butir yang meminta siswa memilih strategi, memodelkan, menjelaskan, atau menilai jawaban.
5. **Verifikasi jawaban:** hitung ulang secara independen; periksa satuan, domain, pembulatan, stimulus, dan semua opsi.
6. **Perbandingan metode:** bandingkan strategi cepat dengan prosedur standar pada butir setara. Catat langkah inti, waktu, kesalahan, dan penjelasan siswa.

Minimum di atas merupakan desain audit per strategi, bukan kuota resmi TKA. Jika satu subbab memuat beberapa strategi yang berbeda, tiap strategi harus diuji pada kondisi yang relevan; satu set soal tidak otomatis memvalidasi semua strategi.

### 27.7 Ukuran efektivitas dan tingkat klaim

Catat sekurang-kurangnya:
- akurasi/jawaban benar;
- waktu penyelesaian;
- jumlah langkah inti dan kesalahan prosedural;
- jenis miskonsepsi;
- kemampuan menjelaskan alasan dan syarat penggunaan;
- keberhasilan memilih strategi yang tepat;
- transfer ke soal baru;
- retensi pada pengukuran tertunda;
- tingkat keyakinan/kesulitan yang dirasakan siswa sebagai data pendukung, bukan ukuran tunggal.

Pisahkan tiga tingkat kesimpulan:
- **Valid secara matematis:** ditentukan melalui pemeriksaan konsep dan bukti.
- **Layak secara pedagogis/desain:** langkah, bahasa, prasyarat, batas, dan contoh sudah memadai.
- **Terbukti efektif pada siswa:** hanya boleh dinyatakan setelah pilot dengan siswa sasaran, prosedur pengukuran yang jelas, dan hasil yang dianalisis. Perbandingan waktu harus memperhatikan akurasi; strategi yang lebih cepat tetapi meningkatkan kesalahan tidak dinyatakan unggul.

Target latihan mudah sekitar 1 menit, sedang sekitar 1,5 menit, dan sulit maksimal sekitar 2 menit tetap hanya target simulasi operasional yang pernah dibahas; bukan batas waktu resmi dan bukan kriteria tunggal lulus strategi. Jangan menjadikan target tersebut tekanan bagi siswa sebelum penguasaan konsep.

### 27.8 Klasifikasi materi tambahan

Setiap kebutuhan tambahan yang ditemukan dalam audit diberi salah satu label:

- **WAJIB/PRASYARAT:** konsep yang diperlukan untuk memahami atau menjalankan strategi dan harus diajarkan sebelum strategi digunakan.
- **PENGUAT STRATEGI:** representasi, fakta dasar, atau prosedur yang membantu kelancaran dan mengurangi kesalahan.
- **PENGAYAAN:** materi di luar kompetensi inti eksplisit yang dapat ditawarkan terpisah jika manfaatnya jelas.

Materi tambahan tidak otomatis ditambahkan ke inti TKA. Periksa kembali kerangka resmi dan tujuan pembelajaran; jelaskan alasan penambahan serta konsekuensi waktu belajar. Bila materi berada di luar cakupan eksplisit, labeli dengan jelas dan jangan mengaburkan prioritas.

### 27.9 Format catatan hasil audit setiap strategi

Gunakan format seragam berikut di dalam pembaruan dokumen acuan:

| Kolom | Isi |
|---|---|
| ID | Jenjang, subbab, dan nomor strategi |
| Sumber | HTML sumber, upgrade Markdown, atau usulan baru |
| Tipe soal | Struktur soal tempat strategi digunakan |
| Prosedur awal | Langkah asli persis sebelum revisi |
| Temuan | Kesalahan, lompatan, redundansi, atau batas yang hilang |
| Prasyarat | Pengetahuan yang harus sudah dikuasai |
| Strategi revisi | Prosedur yang direkomendasikan |
| Jumlah langkah | Langkah inti, alasan, dan cek dipisahkan |
| Alternatif | Metode standar/alternatif dan kondisi pemilihannya |
| Batas penggunaan | Kondisi berlaku, tidak berlaku, dan kontra-contoh |
| Hasil uji | Butir uji dan hasil verifikasi jawaban |
| Efektivitas | Data waktu, akurasi, kesalahan, transfer, retensi jika tersedia |
| Skor | Rubrik §27.3 dan catatan kualitatif |
| Status | BELUM DIAUDIT / REVISI / LULUS DESAIN / LULUS MATEMATIS / TERUJI PADA SISWA |

### 27.10 Urutan pelaksanaan dan status awal

| Tahap | Kegiatan | Status awal |
|---|---|---|
| A | Inventarisasi seluruh strategi pada 15 subbab SD | BELUM DIAUDIT TERPERINCI |
| B | Inventarisasi seluruh strategi pada 17 subbab SMP | BELUM DIAUDIT TERPERINCI |
| C | Audit matematis dan verifikasi semua contoh/jawaban | BELUM SELESAI |
| D | Audit jumlah langkah dan perbandingan efisiensi alternatif | BELUM SELESAI |
| E | Pemetaan prasyarat dan materi tambahan | STANDAR DITETAPKAN; PEMETAAN PER STRATEGI BELUM SELESAI |
| F | Uji variasi, kontra, dan transfer untuk tiap strategi | BELUM DILAKSANAKAN |
| G | Pilot siswa untuk waktu, akurasi, pemahaman, dan retensi | BELUM DILAKSANAKAN |
| H | Revisi final Markdown SD/SMP berdasarkan temuan | MENUNGGU HASIL AUDIT |
| I | Revisi HTML sumber | BELUM DIOTORISASI; JANGAN DIUBAH |

**Urutan prioritas audit:** mulai dari strategi yang berisiko salah konsep atau salah cakupan; lanjutkan ke strategi yang sering dipakai dan berpotensi menimbulkan miskonsepsi; kemudian strategi efisiensi/mental math; terakhir strategi pengayaan. Semua 32 subbab tetap harus tercakup.

**Keputusan pemeliharaan (disesuaikan dengan keputusan pengguna terbaru):** standar dan indeks global tetap berada di dokumen induk. Hasil audit dan materi final per bab ditempatkan bersama dalam satu dokumen final bab yang sesuai. Jangan membuat dokumen audit bab atau laporan batch terpisah. Dua HTML sumber tetap tidak diubah tanpa izin.
## 28. Standar Acuan dan Audit Bertahap per Bab/Subbab

**Keputusan pemilik materi (30 Desember 2026):** audit tidak harus menyelesaikan banyak bab sekaligus. Pekerjaan dapat dimulai dari **1 bab, 2 bab, atau maksimal 3 bab per batch**, lalu hasilnya diperiksa dan dicatat sebelum melanjutkan batch berikutnya. Kualitas dan ketertelusuran lebih penting daripada jumlah bab yang dinyatakan selesai.

Setiap bab/subbab harus memiliki acuan kompetensi dan konsep yang jelas, prosedur penyelesaian, prasyarat yang wajib dikuasai, penjelasan yang akan disampaikan kepada siswa, serta batas kompleksitas soal yang sesuai jenjang.

### 28.1 Hierarki acuan dan sumber

Acuan harus disebutkan dengan jelas sesuai fungsi masing-masing. Tidak diperlukan pelacakan asal setiap unsur dari HTML awal.

| Prioritas | Jenis acuan | Fungsi dan aturan |
|---|---|---|
| 1 | Kerangka resmi TKA aktif dari Pusmendik/BSKAP dan regulasi yang berlaku | Menetapkan kompetensi, cakupan, proses berpikir, konteks, serta batas eksplisit jika memang dinyatakan. Ini acuan utama untuk klaim tentang TKA. |
| 2 | Dokumen kurikulum/capaian pembelajaran resmi dan buku teks resmi/referensi pemerintah yang sesuai jenjang | Memeriksa urutan konsep, tingkat kedalaman, istilah, dan prasyarat pembelajaran. Tidak boleh dianggap sebagai batas soal TKA jika tidak dinyatakan dalam kerangka TKA. |
| 3 | Referensi matematika dan pedagogi/riset yang dapat dipercaya | Mendukung kebenaran konsep, pilihan representasi, urutan pengajaran, worked examples, latihan, dan strategi belajar. Tidak menggantikan kerangka resmi untuk menetapkan cakupan TKA. |
| 4 | Analisis matematis mandiri | Memverifikasi rumus, syarat, jawaban, efisiensi, variasi, dan kontra-contoh. Semua perhitungan perlu diperiksa independen. |

**Format sumber minimal per subbab:**
- **Acuan kompetensi:** nama dokumen/halaman resmi, penerbit, tahun/versi, tautan, kompetensi atau bagian yang relevan.
- **Acuan konsep/prasyarat:** buku/dokumen kurikulum atau referensi matematika yang sesuai, bab/halaman bila tersedia.
- **Acuan pedagogi/strategi:** sumber riset/pedagogi atau pembuktian matematis; jelaskan strategi mana yang didukung.
- **Status bukti:** primer/resmi, pendukung, atau keputusan desain internal.

HTML awal boleh dibaca sebagai bahan pemahaman isi terdahulu, tetapi tidak perlu dicantumkan, dipetakan, diberi identitas butir, atau dilacak sebagai provenance.

### 28.2 Kartu audit wajib untuk setiap bab/subbab

Setiap bab/subbab baru boleh dinyatakan selesai diaudit jika kartu berikut terisi:

1. **Identitas dan cakupan:** jenjang, bab/subbab, kompetensi TKA yang dituju, serta label inti eksplisit/prasyarat/pendukung/pengayaan.
2. **Peta sumber:** acuan resmi, acuan konsep, dan referensi strategi yang benar-benar mendukung keputusan materi.
3. **Kelengkapan isi:** konsep, contoh, strategi, rumus, tips, latihan, dan jawaban yang perlu ada pada dokumen hasil revisi.
4. **Audit kebenaran:** definisi, notasi, rumus, satuan, domain, syarat, jawaban, dan stimulus.
5. **Prosedur penyelesaian:** langkah dari membaca soal sampai jawaban, dengan alasan matematis pada setiap keputusan penting.
6. **Prasyarat wajib:** apa yang harus sudah dikuasai siswa sebelum bab diajarkan; indikator sederhana untuk menyatakan prasyarat telah dikuasai.
7. **Penjelasan untuk siswa:** bahasa sederhana, representasi, analogi yang tidak menyesatkan, contoh terpandu, dan miskonsepsi.
8. **Batas kompleksitas/angka:** rentang bilangan, digit, penyebut, operasi, bentuk representasi, dan kompleksitas konteks yang layak untuk jenjang.
9. **Strategi dan alternatif:** cara standar, cara cepat, kondisi pemilihan, jumlah langkah, kontra-contoh, serta cek jawaban.
10. **Uji variasi:** soal rutin, variasi, batas penggunaan, dan transfer/penalaran beserta verifikasi jawaban.
11. **Keputusan revisi:** pertahankan, perbaiki, pindahkan ke pengayaan, atau hapus setelah dasar keputusan dijelaskan.
12. **Status dan gap:** yang sudah diverifikasi, sumber yang belum tersedia, kekurangan isi/desain, atau keputusan lanjutan yang benar-benar memengaruhi mutu materi. Uji siswa tidak dicatat sebagai gap audit.

### 28.3 Cara menyusun langkah penyelesaian

Setiap contoh soal harus menjelaskan proses secara utuh dan konsisten:

- **Langkah 0 — Pahami soal:** identifikasi yang diketahui, yang ditanya, satuan, batas/domain, dan informasi yang tidak relevan.
- **Langkah 1 — Pilih representasi/strategi:** tentukan operasi, diagram, tabel, model, atau rumus; jelaskan mengapa pilihan itu cocok.
- **Langkah inti — Kerjakan:** tampilkan transformasi/perhitungan tanpa lompatan yang mengubah makna.
- **Langkah cek — Verifikasi:** substitusi, operasi balik, estimasi, cek satuan, atau pemeriksaan gambar sesuai topik.
- **Jawaban — Interpretasi:** tulis hasil dengan satuan dan makna sesuai pertanyaan.

Langkah 0 dan pemeriksaan boleh tidak ditampilkan sebagai nomor tersendiri pada soal sangat sederhana, tetapi fungsi pemahaman dan verifikasi tetap harus dipenuhi. Jumlah langkah bukan kosmetik. Untuk membandingkan strategi, hitung tindakan/keputusan matematis yang benar-benar dilakukan, bukan banyaknya baris penulisan.

### 28.4 Prasyarat dan definisi “wajib master”

Prasyarat harus dibedakan menjadi:
- **Wajib master:** tanpa penguasaan ini siswa cenderung tidak dapat memahami prosedur inti atau akan melakukan kesalahan mendasar.
- **Perlu lancar:** belum harus otomatis/cepat, tetapi siswa perlu dapat menggunakannya dengan bantuan ringan.
- **Penguat:** mempermudah representasi atau pemilihan strategi, namun bukan syarat untuk memulai konsep.
- **Pengayaan:** tidak wajib untuk mencapai kompetensi inti yang sedang diajarkan.

Untuk setiap prasyarat, cantumkan konsep/keterampilan, mengapa dibutuhkan, indikator penguasaan yang dapat diamati, tes diagnostik singkat, dan tindakan remedial bila belum dikuasai. Jangan menganggap siswa menguasai prasyarat hanya karena materi tersebut pernah diajarkan di kelas sebelumnya.

### 28.5 Penjelasan langsung kepada siswa

Penjelasan siswa tidak boleh hanya berupa rumus dan instruksi “pindah ruas”, “kali silang”, “pakai rumus”, atau mnemonic. Setiap strategi harus memiliki:
- **Makna:** apa yang sedang dihitung/dibandingkan/dicari?
- **Representasi:** gambar, benda, garis bilangan, tabel, diagram, atau simbol yang membantu.
- **Alasan:** mengapa operasi atau transformasi tersebut sah?
- **Contoh berpikir:** guru mengucapkan proses pemilihan strategi secara singkat.
- **Kesalahan umum:** contoh kesalahan dan cara memperbaikinya.
- **Bahasa ringkas untuk diingat:** ringkasan yang akurat, tidak menghapus syarat penggunaan.

Analogi harus membantu konsep, bukan menggantikan definisi. Hindari kalimat yang lucu tetapi secara matematis ambigu.

### 28.6 Batas kompleksitas soal dan angka menurut jenjang

**Penting:** batas digit perkalian, besarnya bilangan, jumlah digit penyebut pecahan, atau angka maksimum tidak boleh diklaim sebagai “limit resmi TKA” kecuali dokumen resmi yang diperiksa memang menyebutkannya. Kerangka kompetensi dapat menyebut jenis kemampuan tanpa menentukan maksimum digit. Dalam keadaan demikian, dokumen harus membedakan batas resmi (jika ada bukti eksplisit), rentang desain latihan yang dipilih tim materi, dan variasi pengayaan di luar rentang inti latihan.

**Tidak boleh menetapkan satu batas angka universal untuk seluruh SD atau SMP.** Kompleksitas harus mengikuti kompetensi, operasi, beban langkah, konteks, dan tujuan soal. TKA SD juga tidak otomatis berarti semua operasi hanya memakai satu digit atau dua digit.

Untuk setiap subbab, buat tabel batas dengan kolom: rentang angka; banyak digit operand/hasil antara/hasil akhir; rentang pembilang dan penyebut; jumlah operasi berurutan; bentuk representasi; kompleksitas konteks; asumsi/domain; dan status batas (resmi eksplisit / keputusan desain latihan / pengayaan).

Contoh penerapan:
- **Perkalian SD:** audit harus menguji apakah latihan inti memerlukan 1 digit × 1 digit, 2 digit × 1 digit, 2 digit × 2 digit, atau bentuk lain. Keputusan akhir dicocokkan dengan kompetensi, tahap kelas, contoh resmi yang tersedia, dan tujuan item. Jangan menyebut 2 digit × 2 digit sebagai maksimum TKA jika sumber resmi tidak menetapkannya.
- **Pecahan SD:** periksa pembilang/penyebut satu atau dua digit, penyebut sama/berbeda, kebutuhan KPK, penyederhanaan, serta operasi pecahan dengan bilangan asli sesuai kompetensi. Banyak digit bukan satu-satunya ukuran kesulitan; 7/12 dan 5/8 dapat lebih menantang daripada pecahan berangka besar dengan pola mudah.
- **SMP:** uji variasi bilangan bulat positif/negatif, pecahan/desimal, koefisien, akar/pangkat, dan kompleksitas aljabar sesuai kompetensi. Hindari menaikkan digit semata-mata agar soal tampak sulit.
- **Geometri:** batas kompleksitas dapat berupa jumlah bangun gabungan, banyak informasi ukuran, bentuk diagram, kebutuhan visualisasi, dan jumlah relasi, bukan digit saja.
- **Data/peluang:** kompleksitas dapat berupa jumlah kategori/data, skala grafik, banyak tahap interpretasi, ukuran ruang sampel, dan jenis kesimpulan.

Rentang desain awal harus diuji dengan siswa sasaran dan disesuaikan. Jika belum ada bukti, tandai **“rentang desain sementara—belum divalidasi”**.

### 28.7 Proses kerja bertahap: 1–3 subbab per batch

1. Pilih 1, 2, atau 3 subbab yang berdekatan/berkaitan atau satu subbab prioritas.
2. Kumpulkan sumber resmi dan sumber konsep yang diperlukan; gunakan materi HTML awal hanya sebagai bahan pemahaman bila relevan.
3. Kembangkan dan periksa contoh, prosedur, tips, serta jawaban yang diperlukan dalam dokumen hasil revisi; tidak perlu membuat peta asal dari HTML.
4. Audit matematis dan batas cakupan.
5. Petakan prasyarat wajib master dan buat indikator diagnostik.
6. Rancang penjelasan siswa serta prosedur langkah demi langkah.
7. Tetapkan rentang angka/kompleksitas latihan inti, variasi, dan pengayaan; beri label sumber batasnya.
8. Bandingkan cara standar dan cara cepat; uji variasi serta kontra-contoh.
9. Tulis keputusan dan status batch di dokumen acuan ini.
10. Setelah batch diperiksa, lanjut ke batch berikutnya.

Satu batch boleh berakhir dengan status **BELUM SELESAI** jika sumber, keputusan batas, atau validasi belum memadai. Jangan memaksakan status lulus demi menutup batch.

### 28.8 Definisi selesai untuk satu bab/subbab

Subbab dinyatakan **LULUS AUDIT DESAIN** hanya jika acuan kompetensi yang relevan telah diperiksa; semua contoh/strategi dalam dokumen hasil revisi telah diperiksa matematis; prosedur dan alasan langkah dapat diikuti; prasyarat wajib master dan indikator penguasaan ditetapkan; penjelasan siswa sesuai jenjang; batas angka/kompleksitas dinyatakan jujur sebagai batas resmi atau keputusan desain sementara; kondisi penggunaan, kontra-contoh, dan pemeriksaan hasil tersedia; serta soal variasi telah diverifikasi.

Status **TERUJI PADA SISWA** tetap terpisah dan baru diberikan setelah pilot yang memadai. Lulus audit desain bukan bukti empiris bahwa metode paling cepat/efektif.

### 28.9 Aturan pembaruan dokumen

Standar, indeks, ringkasan hasil batch, keputusan lintas bab, dan status keseluruhan dicatat di dokumen induk. Kartu audit lengkap dan materi pembelajaran final per bab ditempatkan di satu dokumen final bab yang bersangkutan; jangan memisahkan laporan audit dari materi final. HTML asli tetap tidak diubah sampai ada izin. Upgrade Markdown lama bukan otomatis sumber final; gunakan hanya setelah rekonsiliasi dengan hasil audit bab.

## 29. PETA JENIS SOAL TKA DAN TINGKAT KOMPLEKSITAS

**Tujuan bagian ini:** menetapkan dasar resmi dan aturan analisis untuk menjawab dua pertanyaan: (a) jenis soal seperti apa yang digunakan/dicontohkan dalam TKA Matematika SD dan SMP; dan (b) bagaimana tingkat tuntutan berpikir serta kompleksitas soal perlu dibaca. Bagian ini tidak boleh mengubah dugaan menjadi klaim statistik tentang frekuensi kemunculan.

### 29.1 Temuan resmi: struktur dan bentuk soal

Berdasarkan Peraturan Kepala BSKAP Nomor 047/H/AN/2025 tentang Kerangka Asesmen TKA Jenjang SD/MI/Sederajat dan SMP/MTs/Sederajat, bagian II “Mata Uji dan Jenis Soal” (khususnya uraian soal tunggal/grup dan tiga bentuk respons):

1. **Soal tunggal:** satu soal berdiri sendiri dan tidak terkait dengan soal lain.
2. **Soal grup:** beberapa soal mengacu pada satu stimulus yang sama.
3. **Pilihan ganda sederhana (PG):** satu pilihan jawaban benar.
4. **Pilihan ganda kompleks MCMA:** lebih dari satu pilihan dapat benar; peserta memilih semua pilihan yang dianggap benar.
5. **Pilihan ganda kompleks kategori:** setiap pernyataan perlu diberi respons, misalnya Benar/Salah atau Sesuai/Tidak Sesuai.

Ketiga bentuk respons tersebut adalah bentuk resmi yang disebut dalam kerangka 047/H/AN/2025. Soal tunggal dan soal grup adalah cara pengorganisasian soal/stimulus, bukan bentuk respons tambahan. Tim materi tidak boleh menyamakan “soal cerita”, “soal HOTS”, “soal grup”, dan “MCMA”; istilah tersebut menunjuk aspek yang berbeda.

**Implikasi pembelajaran:** siswa perlu berlatih memahami perintah, membaca stimulus, mengerjakan satu pertanyaan, memilih lebih dari satu jawaban jika diminta, serta mengevaluasi setiap pernyataan secara terpisah. Latihan PG saja tidak cukup untuk merepresentasikan seluruh bentuk respons resmi.

### 29.2 Temuan resmi: level kognitif Matematika

Kerangka asesmen TKA Matematika SD dan SMP menggunakan tiga level kognitif. Level ini menggambarkan proses berpikir, bukan label persentase atau frekuensi soal mudah/sedang/sulit.

| Level resmi | Nama | Proses berpikir yang perlu diwakili dalam latihan |
|---|---|---|
| 1 | Pengetahuan dan Pemahaman (*Knowing and Understanding*) | Menghitung dengan prosedur; memahami informasi dari grafik/tabel/diagram/visual; mengelompokkan; mengidentifikasi objek atau konsep. |
| 2 | Aplikasi (*Applying*) | Memodelkan masalah kontekstual ke kalimat matematika; menerapkan strategi/operasi yang familiar dan rutin; menginterpretasikan situasi atau representasi matematika. |
| 3 | Penalaran (*Reasoning*) | Menganalisis hubungan beberapa konsep; memecahkan masalah dalam situasi baru/tidak rutin; mengevaluasi strategi/solusi; menyimpulkan secara valid; melakukan generalisasi. |

Satu sub-elemen materi dapat diukur pada satu atau beberapa level kognitif. Karena itu:
- Jangan memberi label bahwa suatu topik hanya “Level 1” atau hanya “HOTS” tanpa menilai tuntutan itemnya.
- Jangan menganggap soal menjadi Level 3 hanya karena angka besar, kalimat panjang, atau konteks cerita.
- Soal dengan angka sederhana dapat menuntut penalaran jika siswa harus menghubungkan konsep, mengevaluasi klaim, atau menyimpulkan dari bukti.
- Soal hitung dengan angka besar dapat tetap Level 1 jika hanya menuntut prosedur langsung yang telah dikenal.
- Penetapan level dilakukan per butir soal berdasarkan proses berpikir yang benar-benar diperlukan, bukan berdasarkan topik atau bentuk pilihan jawabannya.

### 29.3 Cakupan materi dan konteks: SD

Kerangka resmi Matematika SD membagi muatan ke dalam elemen:
- **Bilangan**, termasuk bilangan rasional (pecahan senilai; perbandingan/pengurutan pecahan; relasi pecahan, desimal, persen; operasi bilangan cacah; operasi pecahan sesuai batasan; kelipatan, faktor, KPK, dan FPB).
- **Geometri dan Pengukuran**, termasuk objek geometri, visualisasi spasial, pengukuran, hubungan satuan, waktu, kecepatan, keliling/luas/volume, sudut, dan penaksiran ukuran sesuai matriks.
- **Data**, termasuk penyajian data melalui gambar, piktogram, diagram batang, tabel frekuensi, serta pengambilan dan penggunaan informasi.

Kompetensi matematis yang diukur mencakup pengetahuan matematika, representasi matematis, penalaran, pemecahan masalah matematis, dan koneksi matematis. Konteks dapat berupa konteks matematika maupun keseharian, termasuk lingkup personal, keluarga, dan lingkungan sekitar.

**Pola latihan yang relevan (contoh desain, bukan klaim frekuensi):**
- mengenali/merepresentasikan pecahan melalui gambar dan simbol;
- membandingkan atau mengurutkan pecahan;
- menghubungkan pecahan, desimal, dan persen;
- memilih operasi dan menyelesaikan masalah bilangan cacah/pecahan sesuai ruang lingkup;
- menggunakan faktor, kelipatan, KPK, atau FPB untuk memecahkan situasi;
- membaca tampak bangun, mengukur, menaksir, atau menghitung ukuran sesuai batasan geometri/pengukuran;
- membaca tabel/diagram, membandingkan data, dan menarik kesimpulan.

Daftar tersebut adalah peta bentuk latihan yang diturunkan dari cakupan kompetensi. Daftar itu bukan urutan topik paling sering muncul.

### 29.4 Cakupan materi dan konteks: SMP

Kerangka resmi Matematika SMP memuat elemen Bilangan, Aljabar, Geometri dan Pengukuran, serta Data dan Peluang. Pemetaan latihan harus merujuk pada sub-elemen dan batasan yang tercantum dalam matriks asesmen resmi SMP yang berlaku; jangan mengimpor materi SMA atau pengayaan di luar batasan tersebut.

**Pola latihan yang relevan (contoh desain, bukan klaim frekuensi):**
- melakukan perhitungan dan estimasi bilangan dalam cakupan resmi;
- memodelkan rasio/perbandingan atau masalah kontekstual;
- menyusun dan menyelesaikan model aljabar sesuai sub-elemen;
- membaca relasi/fungsi atau pola dari representasi yang diberikan;
- menggunakan hubungan geometri/pengukuran untuk menentukan ukuran atau menilai pernyataan;
- membaca, membandingkan, dan menginterpretasi data;
- menentukan atau menafsirkan peluang sesuai cakupan resmi.

Setiap contoh konkret wajib diperiksa kembali terhadap matriks resmi SMP sebelum masuk ke bahan ajar. Bagian ini tidak memberi izin memperluas ruang lingkup.

### 29.5 Apa yang dapat dan tidak dapat dikatakan tentang “sering muncul”

**Dapat dinyatakan berdasarkan dokumen resmi:**
- bentuk respons yang ditetapkan;
- elemen, sub-elemen, kompetensi, dan level kognitif yang tercantum;
- karakteristik contoh publik yang benar-benar diperiksa dan dapat dirujuk ke sumbernya.

**Belum dapat dinyatakan tanpa data empiris representatif:**
- topik tertentu “paling sering keluar” atau mempunyai peluang kemunculan paling tinggi;
- persentase soal untuk setiap topik atau level kognitif;
- proporsi soal mudah, sedang, dan sulit;
- pola pasti yang akan berulang pada pelaksanaan berikutnya;
- prediksi nomor, bentuk, atau kombinasi materi yang akan keluar.

Kerangka asesmen menetapkan apa yang dapat diukur, bukan tabel frekuensi kemunculan setiap submateri. Contoh soal publik menunjukkan contoh operasionalisasi kompetensi, tetapi tidak otomatis menjadi sampel acak atau representatif dari seluruh paket tes. Karena itu, jangan menghitung proporsi contoh publik sebagai prediksi proporsi soal ujian.

Gunakan istilah yang presisi:
- **“Ditentukan dalam kerangka resmi”** untuk ketentuan eksplisit.
- **“Terlihat pada contoh publik yang diperiksa”** untuk observasi atas contoh tertentu.
- **“Pola latihan yang disarankan”** untuk keputusan desain pengajaran.
- **“Sering muncul”** hanya jika tersedia kumpulan soal resmi yang sah, cukup besar, relevan dengan jenjang/tahun, metode penghitungan transparan, serta keterbatasan sampelnya dijelaskan.

### 29.6 Rubrik kompleksitas butir: jangan menyamakan level kognitif dengan tingkat kesulitan empiris

Untuk keperluan desain dan audit, nilai setiap butir pada dimensi berikut secara terpisah:

| Dimensi | Pertanyaan audit |
|---|---|
| Tuntutan kognitif | Apakah item meminta mengingat/menghitung, menerapkan prosedur, atau menganalisis/mengevaluasi/menyimpulkan? |
| Jumlah konsep | Berapa konsep/prinsip yang benar-benar harus dihubungkan? |
| Langkah keputusan | Berapa keputusan matematis yang harus dibuat siswa, bukan sekadar banyak baris hitungan? |
| Keterusterangan informasi | Apakah informasi dan operasi disebut langsung atau siswa harus memilih/menurunkan informasi yang diperlukan? |
| Representasi | Apakah siswa bekerja dengan simbol, gambar, garis bilangan, tabel, grafik, diagram, atau berpindah antarrepresentasi? |
| Beban numerik | Banyak digit, jenis bilangan, operasi, hasil antara, kebutuhan penyederhanaan/estimasi, serta risiko kesalahan hitung. |
| Konteks dan bahasa | Seberapa banyak informasi relevan/tidak relevan, kosakata, dan hubungan antar-informasi yang harus dipahami? |
| Bentuk respons | PG, MCMA, atau kategori; apakah siswa perlu mengevaluasi beberapa opsi/pernyataan? |
| Kebaruan/transfer | Apakah situasi rutin atau menuntut penerapan konsep pada situasi baru/tidak rutin? |

Jangan menjumlahkan dimensi tersebut menjadi skor “kesulitan TKA resmi”. Jika tim membuat indeks internal, namai **indeks kompleksitas latihan internal**, jelaskan rubrik dan bobotnya, serta jangan menyebutnya skala resmi atau prediksi kesulitan ujian.

### 29.7 Klasifikasi latihan internal untuk pembelajaran

Untuk mengurutkan latihan, tim boleh menggunakan empat label pedagogis berikut. Label ini adalah kategori desain Les Cadas, **bukan level resmi TKA**:

| Label internal | Karakteristik desain | Fungsi |
|---|---|---|
| A — Fondasi | Satu konsep dominan, informasi langsung, prosedur dasar | Memastikan konsep dan prasyarat dipahami. |
| B — Aplikasi | Konteks familiar, pemilihan operasi/representasi, satu atau beberapa langkah | Memastikan siswa mampu menggunakan konsep. |
| C — Penalaran | Menghubungkan konsep, mengevaluasi pernyataan/strategi, atau menyimpulkan | Melatih proses Level 3 jika tuntutan item memang sesuai. |
| D — Transfer | Situasi baru/tidak rutin atau representasi yang tidak biasa, tetap dalam cakupan | Melatih transfer tanpa keluar dari batas kompetensi. |

Pemetaan A–D ke Level 1–3 tidak otomatis satu banding satu. Sebuah latihan A atau B dapat memuat penalaran sederhana, dan latihan C/D hanya boleh disebut Level 3 apabila proses berpikir yang diperlukan memenuhi deskripsi resmi Level 3.

### 29.8 Protokol untuk mengetahui distribusi dan pola aktual

Jika kelak ingin menjawab “apa yang sering muncul” secara empiris:
1. Tetapkan populasi data: jenjang, tahun, jenis dokumen/paket, dan status publik/resmi.
2. Kumpulkan hanya soal yang boleh digunakan dan dapat diverifikasi asalnya.
3. Catat setiap butir berdasarkan elemen, sub-elemen, kompetensi, bentuk respons, level kognitif, konteks, dan karakteristik stimulus.
4. Tetapkan aturan untuk soal grup: catat stimulus dan setiap butir terkait agar tidak terjadi penghitungan ganda atau salah unit analisis.
5. Lakukan pengodean independen pada sebagian butir; selesaikan perbedaan klasifikasi dengan alasan tertulis.
6. Hitung jumlah dan proporsi per kategori dengan denominator yang jelas.
7. Laporkan keterbatasan: sampel tidak lengkap, contoh publik bukan paket operasional, tahun berbeda, atau perubahan kerangka.
8. Jangan menggeneralisasi hasil satu paket/contoh ke semua pelaksanaan TKA.

### 29.9 Sumber primer yang harus dipakai

1. **Peraturan Kepala BSKAP Nomor 047/H/AN/2025**, *Kerangka Asesmen Tes Kemampuan Akademik Jenjang SD/MI/Sederajat dan SMP/MTs/Sederajat*. Bagian II “Mata Uji dan Jenis Soal” untuk soal tunggal/grup dan bentuk respons; bagian III untuk muatan, kompetensi, level kognitif, serta matriks SD dan SMP. Salinan resmi: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
2. **Portal resmi Pusmendik — Kerangka TKA Matematika SD**, untuk definisi, muatan, kompetensi, matriks asesmen, dan contoh soal publik yang ditampilkan pada halaman: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
3. **Portal resmi Pusmendik — Kerangka TKA Matematika SMP**, untuk definisi, muatan, kompetensi, matriks asesmen, dan contoh soal publik yang ditampilkan pada halaman: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/

**Catatan validitas sumber:** sebelum setiap batch audit, periksa kembali apakah ada kerangka/peraturan resmi yang lebih baru atau perubahan portal. Jika ada pembaruan, catat tanggal, nomor dokumen, bagian yang berubah, dan dampaknya terhadap audit. Jangan menganggap halaman contoh soal publik sebagai statistik distribusi soal.

### 29.10 Keputusan desain yang berlaku untuk seluruh audit

- Setiap subbab SD/SMP harus dipetakan ke elemen/sub-elemen resmi, kompetensi, dan level kognitif yang mungkin diukur.
- Setiap subbab perlu mempunyai contoh latihan yang mencakup bentuk respons resmi yang relevan; jangan memaksakan semua bentuk pada setiap konsep jika tidak wajar.
- Setiap butir latihan harus diberi label bentuk respons, level kognitif dengan alasan, serta kompleksitas internal.
- Kesulitan harus dinaikkan melalui tuntutan konsep, keputusan, representasi, dan penalaran yang sesuai cakupan; bukan dengan memperbesar angka secara sembarang.
- Pemetaan “sering muncul” tetap **BELUM DAPAT DISIMPULKAN** sampai analisis kumpulan soal representatif dilakukan.
- Klaim “paling sering”, “pasti keluar”, “dominan”, dan persentase distribusi tidak boleh ditulis sebagai fakta tanpa data dan metode yang dapat diaudit.

## 30. AUDIT KELAYAKAN DOKUMEN ACUAN UTAMA SEBAGAI STANDAR SELURUH BAB

**Tanggal audit:** 30 Desember 2026  
**Objek:** dokumen induk ini, seluruh bagian §1–§29, struktur aturan, sumber, matriks TKA, standar audit, QA, dan kesiapan menjadi acuan dokumen final per bab.  
**Branch:** `main`  
**Metode:** pembacaan isi dokumen pada GitHub, pemeriksaan konsistensi internal lintas bagian, dan pencocokan ulang terhadap sumber resmi Pusmendik/BSKAP serta sumber CP resmi yang tersedia.

### 30.1 Kesimpulan audit

**Status dokumen sebelum koreksi §30: BELUM LAYAK menjadi acuan final semua bab tanpa pembenahan.**

Alasannya bukan karena seluruh isi salah. Dokumen sudah mempunyai fondasi kuat: matriks TKA SD/SMP terurai, temuan materi sumber dicatat, strategi cepat diberi batas, prasyarat dan langkah penyelesaian dirumuskan, serta klaim frekuensi soal dibatasi. Namun, ditemukan konflik aturan, kekurangan standar keluaran materi final, rujukan portal yang sudah tidak sesuai, dan status/target yang berpotensi disalahartikan.

**Status setelah koreksi tata kelola dan penambahan standar pada bagian ini: LAYAK BERSYARAT sebagai dokumen induk/standar global.** Dokumen ini belum membuat satu pun bab menjadi materi final. Kelayakan setiap bab baru dapat dipastikan setelah dokumen final bab dibuat, sumbernya diperiksa, dan seluruh gerbang QA lulus.

### 30.2 Hasil audit: bagian yang sudah memadai dan dipertahankan

| Area | Hasil | Dasar keputusan |
|---|---|---|
| Hierarki sumber TKA | MEMADAI | §28.1 menempatkan kerangka resmi TKA sebagai acuan utama untuk klaim cakupan dan kompetensi. |
| Pemetaan cakupan SD | MEMADAI SEBAGAI BASELINE | §18.1 sejalan dengan matriks resmi SD yang diperiksa: Bilangan Rasional; Objek Geometri; Pengukuran; Data. |
| Pemetaan cakupan SMP | MEMADAI SEBAGAI BASELINE | §18.2 sejalan dengan matriks resmi SMP yang diperiksa: Bilangan Real; Aljabar; Objek Geometri; Transformasi; Pengukuran; Data dan Peluang. |
| Level kognitif | MEMADAI | Tiga level resmi Pengetahuan dan Pemahaman, Aplikasi, Penalaran dan deskripsi proses berpikir sudah dibedakan. |
| Bentuk soal | MEMADAI | PG, PGK-MCMA, PGK kategori, soal tunggal dan soal grup sudah dibedakan. |
| Batas klaim “sering muncul” | MEMADAI | §29 melarang prediksi frekuensi tanpa sampel representatif dan metode penghitungan yang transparan. |
| Batas angka/kompleksitas | MEMADAI SEBAGAI PRINSIP | §28.6 melarang mengarang limit resmi; rentang desain harus diberi label sementara sampai tervalidasi. |
| Audit strategi cepat | MEMADAI SEBAGAI KERANGKA | §7, §23–§27 mensyaratkan validitas, prasyarat, syarat penggunaan, kontra-contoh, pemeriksaan, dan pemisahan klaim desk review dari uji siswa. |
| Prasyarat dan penjelasan | MEMADAI SEBAGAI KERANGKA | §28.3–§28.5 sudah menetapkan alasan langkah, prasyarat, representasi, miskonsepsi, dan penjelasan siswa. |
| Penggunaan materi awal | DI LUAR GERBANG AUDIT | HTML hanya bahan pemahaman; mutu dinilai langsung pada dokumen hasil revisi. |

### 30.3 Temuan wajib koreksi sebelum dokumen menjadi standar operasional

| ID | Temuan | Risiko | Koreksi/keputusan |
|---|---|---|---|
| M-01 | Aturan awal menyatakan hanya satu dokumen dan melarang file per bab; keputusan pengguna terbaru justru meminta satu materi final per bab. | Konflik instruksi dapat membuat pekerjaan salah struktur atau menolak keluaran yang diminta. | Blok aturan di awal dokumen telah diganti: satu dokumen induk global + satu dokumen materi final per bab. |
| M-02 | §27.10 dan §28.9 masih melarang dokumen audit terpisah dan mengharuskan semua kartu audit berada di satu dokumen. | Bertentangan dengan model dokumen final per bab. | Aturan penutup §27 dan §28 telah diperbarui. Audit harus menjadi bagian dari dokumen final bab, bukan file audit terpisah. |
| M-03 | Dokumen belum menetapkan secara lengkap bahwa setiap dokumen bab harus berupa materi final yang dapat langsung dipakai guru dan menjadi sumber tunggal untuk kisi-kisi, soal, pembahasan, dan kunci. | Dokumen bab berisiko hanya menjadi laporan audit atau ringkasan teori. | Standar wajib keluaran per bab ditetapkan pada §30.5–§30.7. |
| M-04 | §29.9 memuat URL portal Pusmendik lama pada domain `kemdikbud.go.id`. | Tautan dapat salah/berubah dan menyulitkan verifikasi. | URL diganti ke halaman kerangka aktif pada domain `pusmendik.kemendikdasmen.go.id`. |
| M-05 | Sumber CP resmi disebut secara umum pada §28.1 tetapi belum dicatat sebagai keputusan/sumber primer bernomor dan bertahun. | Urutan konsep, kelas/fase, serta prasyarat dapat diputuskan tanpa dasar CP yang dapat dilacak. | Tambahkan Keputusan Kepala BSKAP Nomor 046/H/KR/2025 tentang Capaian Pembelajaran; CP dipakai untuk kedalaman dan urutan belajar, bukan untuk memperluas cakupan TKA. |
| M-06 | Temuan historis tentang status target waktu pada baseline audit sebelumnya. | Risiko salah tafsir antara pacing paket dan target item. | **Diperbarui oleh protokol TKA v1.4 dan Master Matematika v2.0:** 2,5 menit adalah rata-rata agregat profil TKA 2026 yang terverifikasi; target item 1/1,5/2 menit tetap benchmark editorial awal yang memerlukan kalibrasi. Temuan lama tidak lagi menjadi rumusan operasional terkini. |
| M-07 | Struktur materi §9 dan bank soal §10 masih berupa daftar komponen umum; belum mengatur keluaran langkah demi langkah dan jawaban antara. | Penjelasan guru berisiko melompati proses berpikir; kunci jawaban hanya memuat hasil akhir. | Spesifikasi rinci dan wajib ditambahkan pada §30.5–§30.7. |
| M-08 | Status historis §15, §20, §22–§29 berada di beberapa tempat dan tidak ada satu tabel status terkini yang mengikat. | Pembaca dapat keliru menganggap status lama masih berlaku atau menganggap semua bab sudah diaudit. | Tabel status otoritatif saat ini ditetapkan pada §30.9; jika berbeda dengan tabel status historis sebelumnya, §30.9 yang berlaku sampai diperbarui. |
| M-09 | Contoh resmi pada portal dapat memuat gambar/stimulus yang pada hasil ekstraksi teks tampil sebagai placeholder “Image”. | Soal bisa direproduksi tanpa stimulus penting atau ditafsirkan salah. | Setiap contoh resmi yang digunakan wajib diperiksa tampilan asli dan seluruh gambar/tabel/diagramnya; teks hasil ekstraksi saja tidak cukup. |
| M-10 | Sumber pedagogi dan CP perlu dibedakan dari sumber batas TKA. | Materi yang ada di CP atau buku dapat salah diberi label inti TKA. | Kerangka TKA menetapkan target TKA; CP/buku mendukung urutan, kedalaman, prasyarat, dan pengayaan. Setiap isi diberi label eksplisit. |

### 30.4 Sumber resmi yang dikunci untuk standar global

1. **Kerangka TKA:** Peraturan Kepala BSKAP Nomor 047/H/AN/2025, *Kerangka Asesmen Tes Kemampuan Akademik Jenjang SD/MI/Sederajat dan SMP/MTs/Sederajat*. Bagian II untuk jenis soal; bagian Matematika SD dan SMP untuk muatan, kompetensi, level kognitif, dan matriks. URL resmi: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
2. **Portal kerangka dan contoh resmi TKA Matematika SD:** https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
3. **Portal kerangka dan contoh resmi TKA Matematika SMP:** https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
4. **Capaian Pembelajaran:** Keputusan Kepala BSKAP Nomor 046/H/KR/2025 tentang Capaian Pembelajaran pada PAUD, jenjang pendidikan dasar, dan pendidikan menengah. URL dokumen resmi: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
5. **Pembagian fase CP:** Fase C umumnya kelas V–VI SD; Fase D umumnya kelas VII–IX SMP. Gunakan dokumen CP resmi untuk memeriksa urutan, kedalaman, dan prasyarat. Jangan menyamakan seluruh isi CP dengan materi yang diukur eksplisit dalam TKA.
6. **Jadwal TKA 2027:** siaran pers Kemendikdasmen Nomor 1072/sipers/A6/XII/2026, 23 Desember 2026, menyebut TKA SMP/MTs 29 Maret–1 April 2027, SD/MI 5–8 April 2027, dan pengumuman hasil 10 Mei 2027. Ini adalah informasi jadwal yang dapat berubah, bukan bagian dari batas materi. URL: https://www.kemendikdasmen.go.id/download/file/2391

**Aturan sumber:** periksa kembali versi dan tanggal akses pada awal setiap batch. Jika regulasi, portal, atau CP berubah, catat perbedaan dan dampaknya sebelum menggunakan versi baru. Sumber resmi harus dibedakan dari buku teks, sumber pedagogi, materi HTML internal, dan simulasi buatan.

### 30.5 Arsitektur dokumen: satu induk global dan satu dokumen final per bab

**Dokumen induk ini** adalah otoritas untuk:
- standar dan hierarki sumber;
- ruang lingkup TKA SD/SMP;
- aturan kompleksitas, langkah, pedagogi, asesmen, dan QA;
- indeks materi final per bab;
- ringkasan hasil batch, blocker, keputusan lintas bab, dan status keseluruhan.

**Setiap dokumen bab** adalah otoritas isi untuk bab itu sendiri:
- materi final dan penjelasan guru;
- langkah penyelesaian, metode standar dan strategi efisien;
- contoh resmi yang telah diverifikasi, adaptasi, dan simulasi buatan;
- kisi-kisi, indikator, level kognitif, bentuk respons;
- soal, kunci, jawaban antara, pembahasan, dan remediasi.

Tidak boleh ada dua dokumen yang mengklaim sebagai acuan final untuk bab yang sama. Jika dokumen bab direvisi, indeks di dokumen induk harus menunjuk versi/commit terbaru. Materi lain (slide, lembar kerja, H5P, bank soal turunan) harus dibuat dari dokumen final bab, bukan dari catatan mentah atau HTML yang belum diaudit.

**Struktur folder SD yang disetujui untuk pelaksanaan audit:**

```text
materi matematika/
├── ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md
└── sd/
    ├── materi-final/
    │   ├── 01-<nama-materi-singkat>.md
    │   ├── 02-<nama-materi-singkat>.md
    │   ├── 03-<nama-materi-singkat>.md
    │   └── ...
    └── prompt-audit/
        ├── 01-prompt-audit-<nama-materi>.md
        ├── 02-prompt-audit-<nama-materi>.md
        ├── 03-prompt-audit-<nama-materi>.md
        └── ...
```

Nama file wajib mencantumkan nomor urut dan nama materi yang mudah dikenali. Dokumen di `prompt-audit/` adalah instruksi audit yang diminta untuk menjaga konsistensi kerja lintas sesi/LLM; dokumen tersebut bukan laporan hasil audit. Jangan membuat file laporan audit terpisah per bab atau laporan batch terpisah. Catatan audit, keputusan, dan materi hasil perbaikan dimasukkan ke dokumen bab; ringkasan batch masuk ke dokumen induk. Struktur SMP kelak menggunakan pola serupa di `materi matematika/smp/`.

### 30.6 Standar isi wajib untuk setiap dokumen materi final

Setiap dokumen bab wajib berdiri sendiri dan cukup lengkap untuk menjadi acuan utama guru serta dasar produksi materi turunan. Minimal memuat:

1. **Identitas dan status:** nomor dan nama materi singkat, jenjang, subbab sumber, versi dokumen, tanggal audit, status tiap gerbang QA.
2. **Batas kompetensi:** elemen/sub-elemen TKA, kompetensi, level kognitif yang mungkin, label inti TKA/prasyarat/pendukung/pengayaan, serta hal yang tidak termasuk.
3. **Peta sumber:** sumber resmi TKA (nomor/tahun/bagian/tautan), CP (fase/elemen/rumusan terkait), buku/referensi konsep (judul/edisi/halaman bila tersedia), dan sumber pedagogi. Jangan mengarang asal teknik.
4. **Tujuan dan parameter penguasaan:** perilaku yang dapat diamati, kondisi pengerjaan, kriteria jawaban, tingkat kemandirian, serta tes diagnostik/remediasi. Parameter harus terukur; hindari tujuan seperti “memahami pecahan” tanpa indikator.
5. **Prasyarat:** wajib master, perlu lancar, penguat, pengayaan; alasan, indikator, diagnostik singkat, dan remediasi.
6. **Konsep inti:** definisi, makna, notasi, sifat, rumus, syarat, contoh representasi konkret/visual/simbol, serta hubungan antarrepresentasi.
7. **Naskah penjelasan guru:** urutan mengajar yang dapat dibacakan/didemonstrasikan; pertanyaan pemantik; respons siswa yang diharapkan; penjelasan korektif jika respons salah.
8. **Metode penyelesaian:** metode dasar dan alternatif/efisien; kapan dipilih, alasan matematis, syarat, batas, kontra-contoh, dan cara memeriksa hasil.
9. **Contoh kerja langkah demi langkah:** jumlah langkah ditetapkan sesuai jenis soal, bukan dipaksa sama untuk semua soal. Setiap langkah wajib memiliki kolom/unsur: tindakan siswa; alasan; operasi/representasi; jawaban antara yang diharapkan; kesalahan yang perlu diwaspadai; dan pertanyaan cek guru. Langkah akhir memuat jawaban lengkap dengan satuan dan interpretasi. Jangan melompati transformasi penting.
10. **Target langkah dan efisiensi:** tuliskan jumlah langkah inti dan jumlah keputusan matematis untuk tiap tipe soal; bedakan langkah inti dari langkah memahami soal dan verifikasi. Klaim “lebih cepat” hanya boleh ditulis jika perbandingan setara telah diuji; jika belum, beri label kandidat strategi.
11. **Batas kompleksitas:** angka/jenis bilangan, banyak digit operand dan hasil antara, pembilang/penyebut, operasi berurutan, jumlah konsep, representasi, konteks, dan syarat domain. Bedakan limit eksplisit resmi, rentang desain sementara, dan pengayaan.
12. **Peta karakteristik soal TKA:** bentuk respons (PG/MCMA/kategori), soal tunggal/grup, stimulus, kompetensi, dan level kognitif dengan alasan per butir. Tidak semua bentuk harus dipaksakan pada setiap submateri.
13. **Contoh soal resmi:** gunakan hanya contoh yang benar-benar tersedia dari portal/dokumen resmi dan dapat ditelusuri. Catat judul/nomor soal, URL, bentuk, kunci, kompetensi, serta tanggal pemeriksaan. Periksa gambar/tabel/diagram asli; jangan memakai ekstraksi teks saja jika stimulus visual penting.
14. **Adaptasi dan simulasi Les Cadas:** beri label jelas sebagai adaptasi atau soal buatan. Simulasi harus mengikuti kompetensi, bentuk respons, level kognitif, dan batasan TKA yang relevan; tidak boleh diklaim sebagai soal yang pernah keluar.
15. **Pembahasan/kunci:** jawaban benar, jawaban antara, alasan tiap langkah, pemeriksaan independen, satuan/pembulatan/domain, dan alasan opsi salah atau miskonsepsi yang diwakilinya.
16. **Kisi-kisi:** elemen, sub-elemen, tujuan, indikator soal, materi, bentuk respons, level kognitif, stimulus, kompleksitas, dan nomor/ID soal.
17. **Miskonsepsi dan remediasi:** kesalahan yang mungkin, mengapa terjadi, cara mendiagnosis, respons guru, dan latihan pemulihan.
18. **Evaluasi penguasaan:** soal fondasi, aplikasi, penalaran/transfer sesuai cakupan; rubrik kriteria lulus; soal ulang atau pengayaan.
19. **Catatan audit dan keputusan:** bagian HTML yang dipertahankan/dikoreksi/dipindahkan/dihapus, alasan, bukti, serta gap yang belum terselesaikan.
20. **Riwayat revisi ringkas:** tanggal, perubahan substansial, dan commit. Riwayat ini berada di dalam dokumen bab, bukan changelog terpisah.

### 30.7 Standar format wajib untuk setiap penyelesaian soal

Gunakan tabel atau format konsisten berikut pada setiap contoh utama:

| Langkah | Tindakan siswa | Alasan/konsep | Jawaban antara yang diharapkan | Cek guru/miskonsepsi |
|---|---|---|---|---|
| 0. Memahami | Menandai informasi, yang ditanya, satuan, dan batas | Memastikan model masalah tepat | Daftar diketahui dan ditanya | Apakah semua informasi relevan terbaca? |
| 1. Memilih | Memilih gambar/tabel/operasi/rumus/strategi | Menjelaskan kecocokan strategi | Model atau rencana matematika | Mengapa bukan strategi lain? |
| 2…n. Menyelesaikan | Menjalankan operasi satu per satu | Menjelaskan setiap transformasi penting | Nilai/representasi antara yang benar | Periksa tanda, satuan, penyebut, domain, dan seterusnya |
| n+1. Memeriksa | Substitusi, operasi balik, estimasi, atau pemeriksaan visual | Menguji kewajaran dan kebenaran | Hasil konsisten | Apakah hasil memenuhi soal? |
| Jawaban | Menulis hasil dan interpretasi | Menghubungkan hasil dengan konteks | Jawaban akhir lengkap | Satuan dan bentuk jawaban tepat |

Tabel tersebut adalah format penjelasan, bukan kewajiban bahwa setiap soal memiliki jumlah langkah yang sama. Untuk tiap tipe soal, dokumen harus menyatakan **berapa langkah inti yang diperlukan pada contoh itu**, serta langkah mana yang dapat dipadatkan setelah siswa lancar. Jawaban antara tidak boleh dihilangkan dari penjelasan guru meskipun kelak ringkasan siswa lebih singkat.

### 30.8 Penggunaan target waktu dan klaim efektivitas

- Catatan historis pada baseline ini telah diperbarui: 2,5 menit merupakan rata-rata agregat profil operasional TKA 2026 (75 menit/30 butir), bukan waktu resmi per butir; 1/1,5/2 menit tetap benchmark editorial internal yang bukan standar universal atau target wajib semua siswa.
- Jangan masukkan angka waktu itu sebagai instruksi baku pada dokumen final bab sebelum durasi resmi, jumlah butir, dan format pelaksanaan TKA yang berlaku sudah diperiksa.
- Jangan menyebut suatu strategi paling cepat/terbaik/terbukti efektif berdasarkan analisis matematis atau demonstrasi pembuat materi saja.
- Status klaim strategi harus dipisah: **valid matematis**, **layak sebagai desain pengajaran**, **kandidat efisiensi**, dan **teruji pada siswa**.
- Uji siswa memerlukan soal setara, urutan latihan yang adil, catatan waktu dan akurasi, variasi, serta pengukuran transfer/retensi yang sesuai. Jangan mengubah target waktu menjadi tekanan sebelum penguasaan konsep.

### 30.9 Status otoritatif dokumen induk pada tanggal audit

| Area | Status saat ini | Batas klaim |
|---|---|---|
| Identitas dan struktur dokumen induk | VERIFIED setelah koreksi §30 | Menjadi acuan standar global dan indeks, bukan pengganti materi final per bab. |
| Kerangka/peraturan TKA SD dan SMP | VERIFIED sebagai acuan yang diperiksa | Perka 047/H/AN/2025 dan portal resmi SD diperiksa kembali 30 Desember 2026; wajib cek pembaruan pada setiap batch. |
| Matriks cakupan SD §18.1 | VERIFIED sebagai baseline | Tidak berarti 15 subbab materi sumber sudah lulus audit. |
| Matriks cakupan SMP §18.2 | VERIFIED sebagai baseline | Tidak berarti 17 subbab materi sumber sudah lulus audit. |
| CP 046/H/KR/2025 | DITETAPKAN SEBAGAI SUMBER PENDUKUNG | Perlu pemetaan fase/elemen/rumusan per bab; bukan pengganti matriks TKA. |
| Materi hasil revisi SD | IN_REVIEW | Perlu audit isi dan kelengkapan dokumen hasil revisi. |
| Materi hasil revisi SMP | IN_REVIEW | Perlu audit isi dan kelengkapan dokumen hasil revisi. |
| Audit matematis seluruh butir | NOT COMPLETE | Sampel dan temuan tersedia; belum seluruh contoh/opsi/jawaban diverifikasi satu per satu. |
| Audit pedagogi semua subbab | NOT COMPLETE | Kerangka dan matriks strategi tersedia; implementasi per bab belum dilakukan. |
| Uji efektivitas/waktu pada siswa | NOT TESTED | Tidak ada klaim metode tercepat atau paling efektif. |
| Materi bab SD 1.1–1.6 | DRAF REVISI AUDIT 1.0 — BELUM LULUS AUDIT DESAIN | Sembilan bab 1.1–1.6 dan 2.1–2.3 telah menerima pendalaman awal; audit rinci item-level masih berjalan. Lihat §30.15. |
| Prompt audit SD 1.1–1.6 | DIBUAT | Enam prompt khusus tersedia di `sd/prompt-audit/`; prompt bukan bukti bahwa audit sudah dilaksanakan. |
| Materi final SMP per bab | NOT STARTED | Dikerjakan setelah alur SD atau sesuai keputusan pengguna. |
| Bank soal final terintegrasi | NOT STARTED | Harus diturunkan dari dokumen final bab dan diverifikasi. |
| H5P/LMS | NOT STARTED | Tetap menunggu persetujuan terpisah. |
| Konsistensi dokumen hasil revisi | DINILAI LANGSUNG | Perbedaan dari HTML awal tidak perlu direkonsiliasi. |

### 30.9.1 Indeks batch awal SD — 1.1 sampai 1.3

| Subbab | Dokumen materi | Prompt audit | Status kerja |
|---|---|---|---|
| 1.1 Pecahan Senilai | [01-pecahan-senilai.md](sd/materi-final/01-pecahan-senilai.md) | [01-prompt-audit-pecahan-senilai.md](sd/prompt-audit/01-prompt-audit-pecahan-senilai.md) | DRAF + ADDENDUM §30.12; audit rinci belum dijalankan |
| 1.2 Perbandingan dan Pengurutan Pecahan | [02-perbandingan-dan-pengurutan-pecahan.md](sd/materi-final/02-perbandingan-dan-pengurutan-pecahan.md) | [02-prompt-audit-perbandingan-pengurutan-pecahan.md](sd/prompt-audit/02-prompt-audit-perbandingan-pengurutan-pecahan.md) | DRAF + ADDENDUM §30.12; audit rinci belum dijalankan |
| 1.3 Relasi Bentuk Pecahan | [03-relasi-bentuk-pecahan.md](sd/materi-final/03-relasi-bentuk-pecahan.md) | [03-prompt-audit-relasi-bentuk-pecahan.md](sd/prompt-audit/03-prompt-audit-relasi-bentuk-pecahan.md) | DRAF + ADDENDUM §30.12; audit rinci belum dijalankan |

**Ringkasan batch:** enam file dibuat pada branch main pada 30 Desember 2026. Ketiga dokumen materi berstatus draf, bukan materi final. Tiga prompt audit sudah disediakan untuk audit berikutnya. Portal resmi TKA SD diperiksa kembali pada tanggal tersebut dan masih menyebut pecahan senilai menggunakan gambar/simbol, perbandingan/pengurutan pecahan, serta relasi pecahan sederhana–desimal–persen. Contoh baru di dokumen bab merupakan materi/simulasi Les Cadas, bukan soal resmi.

**Gap batch:** (1) aset visual final belum dibuat/diverifikasi bila memang diperlukan; (2) audit isi per bab dengan prompt khusus belum dilaksanakan. Tidak ada HTML yang diubah, branch lain yang dibuat, atau deployment/H5P yang dilakukan.

### 30.9.2 Indeks batch kedua SD — 1.4 sampai 1.6

| Subbab | Dokumen materi | Prompt audit | Status kerja |
|---|---|---|---|
| 1.4 Operasi Bilangan Cacah | [04-operasi-bilangan-cacah.md](sd/materi-final/04-operasi-bilangan-cacah.md) | [04-prompt-audit-operasi-bilangan-cacah.md](sd/prompt-audit/04-prompt-audit-operasi-bilangan-cacah.md) | DRAF + ADDENDUM §30.12; audit rinci ditunda sesuai ritme batch |
| 1.5 Operasi Bilangan Pecahan | [05-operasi-bilangan-pecahan.md](sd/materi-final/05-operasi-bilangan-pecahan.md) | [05-prompt-audit-operasi-bilangan-pecahan.md](sd/prompt-audit/05-prompt-audit-operasi-bilangan-pecahan.md) | DRAF + ADDENDUM §30.12; audit rinci ditunda sesuai ritme batch |
| 1.6 KPK, FPB, dan Faktor | [06-kpk-fpb-dan-faktor.md](sd/materi-final/06-kpk-fpb-dan-faktor.md) | [06-prompt-audit-kpk-fpb-dan-faktor.md](sd/prompt-audit/06-prompt-audit-kpk-fpb-dan-faktor.md) | DRAF + ADDENDUM §30.12; audit rinci ditunda sesuai ritme batch |

**Riset dan keputusan batch:** Perka BSKAP 047/H/AN/2025 dan portal resmi TKA SD diperiksa kembali. Operasi empat hitung bilangan cacah serta kelipatan/faktor/KPK/FPB termasuk cakupan eksplisit. Operasi pecahan dibatasi pada tambah/kurang pecahan dan kali/bagi pecahan dengan bilangan asli; perkalian pecahan dengan pecahan dan pembagian pecahan dengan pecahan tidak dimasukkan ke materi inti. Contoh resmi portal yang relevan ditinjau: konteks kebutuhan dus buku untuk beberapa kelas (operasi gabungan), pembagian batang 320 cm menjadi potongan 15 cm (interpretasi sisa), dan jadwal tiga sekolah dengan interval 2, 3, 4 minggu (KPK 12 minggu). Contoh resmi diberi label sumber dan tidak diklaim sebagai soal buatan Les Cadas.

CP Matematika Fase C dari Kepka BSKAP 046/H/KR/2025 digunakan hanya sebagai pendukung kedalaman/prasyarat: number sense bilangan cacah sampai 1.000.000, operasi bilangan cacah sampai 100.000, KPK/FPB, penjumlahan/pengurangan pecahan, dan perkalian/pembagian pecahan dengan bilangan asli. Angka CP tidak dinyatakan sebagai batas maksimum soal TKA.

**Pedagogi yang dipakai:** representasi konkret/semi-konkret, bahasa matematika eksplisit, pemodelan masalah, contoh kerja dan analisis kesalahan. Rujukan IES/WWC 2021 mendukung instruksi sistematis, bahasa matematika, representasi, garis bilangan, dan pengajaran soal cerita. Rujukan ini mendukung cara mengajar, bukan menetapkan cakupan TKA.

**Gap batch:** (1) visual final belum dibuat/diverifikasi bila diperlukan; (2) audit isi per bab sengaja ditunda sampai drafting materi awal SD selesai. Tidak ada HTML yang diubah, branch selain main yang dibuat, atau deployment/H5P dilakukan.

### 30.10 Gerbang penerimaan dokumen induk dan dokumen final bab

**Dokumen induk dapat dinyatakan layak sebagai standar global** jika:
- aturan dokumen dan folder tidak saling bertentangan;
- hierarki TKA, CP, sumber konsep, dan referensi pendukung jelas;
- matriks SD/SMP cocok dengan sumber resmi;
- bentuk soal dan level kognitif dijelaskan dengan benar;
- kompleksitas dan waktu tidak diklaim sebagai limit resmi tanpa bukti;
- standar isi final bab, format langkah, kunci, kisi-kisi, dan QA telah ditetapkan;
- indeks dan status terbaru tersedia.

**Satu dokumen bab dapat dinyatakan MATERI FINAL** hanya jika seluruh hal berikut lulus:
1. cakupan dan kesesuaian acuan resmi;
2. konsep/definisi/rumus;
3. jawaban dan perhitungan;
4. prasyarat;
5. penjelasan guru dan langkah per langkah;
6. jawaban antara dan target penguasaan;
7. metode dasar/alternatif serta batas penggunaan;
8. contoh resmi atau simulasi berlabel benar;
9. kisi-kisi, bentuk soal, dan level kognitif;
10. variasi, miskonsepsi, remediasi, dan evaluasi;
11. editorial, notasi, visual, dan aksesibilitas;
12. semua gap kritis ditutup atau secara eksplisit dinyatakan sebagai blocker.

Satu dokumen bab yang gagal pada satu gerbang kritis tidak boleh diberi label final.

### 30.11 Keputusan operasional setelah audit acuan utama

1. Bagian §30 ini menjadi ketentuan terbaru dan **menggantikan aturan lama yang bertentangan** pada §1, §9–§10, §12, §27, dan §28.
2. Dokumen induk ini menjadi **LAYAK BERSYARAT sebagai standar global** setelah pembaruan ini; tidak boleh disebut bahwa semua materi SD/SMP telah final.
3. Dua batch awal SD 1.1–1.6 telah dibuat sebagai draf beserta enam prompt audit khusus. Sesuai ritme kerja yang dipilih pemilik materi, lanjutkan penyusunan batch materi berikutnya sebelum memulai audit rinci per bab.
4. Setiap file bab harus berupa materi final mandiri dengan audit terintegrasi, bukan hanya laporan temuan.
5. Tidak dibuat laporan batch terpisah; ringkasan batch, tautan, dan status ditambahkan ke dokumen induk.
6. HTML sumber tidak diubah; audit dan revisi dilakukan pada dokumen materi baru.
7. Setelah setiap batch, verifikasi dokumen final bab, perbarui indeks/status induk, dan pastikan seluruh pekerjaan tetap di branch `main`.



### 30.12 Standar wajib delapan pertanyaan untuk setiap materi dan prompt audit

Ketentuan ini berlaku untuk **seluruh bab SD dan SMP**, baik dokumen materi maupun prompt audit khusus. Ketentuan ini melengkapi dan memperketat gerbang penerimaan pada §30.10. Dokumen tidak dapat dinyatakan final hanya karena penjelasan konsep dan contoh hitungnya benar; seluruh dimensi berikut harus dapat ditelusuri.

#### 30.12.1 Delapan pertanyaan wajib

| Pertanyaan | Isi minimum yang wajib tercatat dalam dokumen materi | Instruksi wajib dalam prompt audit |
|---|---|---|
| 1. Acuannya dari mana? | Kerangka resmi TKA dan subkompetensi; CP/kurikulum yang relevan; referensi konsep matematika; sumber pedagogi atau sumber lain. Cantumkan judul/nomor/tahun, penerbit, URL atau identitas sumber, bagian yang digunakan, tanggal pemeriksaan bila dinamis, serta fungsi sumber. | Verifikasi sumber satu per satu; pastikan sumber resmi tidak dicampur dengan referensi pendukung; tandai klaim yang tidak memiliki dukungan. |
| 2. Apa yang perlu dikembangkan atau diperbaiki? | Identifikasi konsep, penjelasan, contoh, strategi, latihan, visual, atau pembahasan yang perlu ditambahkan, diperjelas, diperbaiki, atau disusun ulang agar dokumen hasil revisi lengkap dan tepat. | Nilai kebutuhan berdasarkan tujuan bab, acuan resmi/konsep, prasyarat, dan kualitas pedagogis. Tidak perlu mencocokkan unsur dengan HTML awal atau melacak perubahan dari sumber tersebut. |
| 3. Bagaimana menyelesaikannya? | Penyelesaian lengkap untuk setiap contoh utama: identifikasi informasi, model/representasi, pemilihan operasi/rumus, setiap langkah dan jawaban antara, alasan matematis, satuan, interpretasi, serta pemeriksaan hasil. | Hitung ulang secara independen; periksa semua langkah, alasan, satuan, pembulatan, opsi dan kunci. Jangan hanya memeriksa jawaban akhir. |
| 4. Apa prasyaratnya? | Pengetahuan dan keterampilan yang harus dikuasai sebelumnya; hubungan dengan bab sebelumnya; diagnostik singkat untuk mendeteksi prasyarat yang belum dikuasai. | Pastikan prasyarat benar-benar diperlukan, urutannya logis, dan materi tidak mengandaikan keterampilan yang belum diajarkan. |
| 5. Bagaimana menjelaskannya? | Penjelasan sederhana yang dapat langsung diucapkan guru kepada siswa; urutan konkret → gambar/model → simbol bila sesuai; pertanyaan pemandu; contoh kerja; miskonsepsi dan respons guru. | Uji keterbacaan, ketepatan bahasa, konsistensi istilah, kualitas representasi, dan apakah guru dapat menggunakannya tanpa harus menebak langkah yang hilang. |
| 6. Seberapa jauh batas soalnya? | Matriks kompleksitas: domain/topik, digit atau besar bilangan, banyak suku/operasi, pembilang/penyebut, tanda bilangan, koefisien, bentuk akar, jumlah bangun/informasi, panjang konteks, representasi, dan tuntutan kognitif—pilih dimensi yang relevan untuk bab. | Pisahkan secara eksplisit batas resmi TKA, batas kurikulum/CP, dan batas desain latihan Les Cadas. Verifikasi setiap klaim terhadap sumber. |
| 7. Apakah cara cepatnya sahih? | Untuk setiap trik/strategi cepat: dasar atau bukti matematis, syarat penggunaan, contoh valid, contoh ketika tidak berlaku, batas, metode alternatif yang lebih umum, dan cara memeriksa jawaban. | Uji validitas dan domain berlakunya; cari kasus batas/kontra-contoh; pastikan cara cepat tidak menggantikan pemahaman konsep atau dipakai di luar syaratnya. |
| 8. Apakah klaim pedagogis dapat dipertanggungjawabkan? | Tinjau koherensi desain pembelajaran berdasarkan konsep matematika, prasyarat, urutan penjelasan, representasi, contoh, variasi latihan, miskonsepsi, dan referensi pedagogi yang tersedia. Bedakan alasan desain berbasis sumber dari klaim empiris. | Periksa apakah setiap keputusan pedagogis memiliki alasan yang jelas dan sesuai jenjang. Audit desain ini tidak mensyaratkan pilot, pengumpulan data siswa, atau pengukuran efektivitas lapangan. Jangan membuat klaim empiris seperti “terbukti meningkatkan hasil”, “paling cepat”, atau “paling efektif” tanpa bukti yang memang mendukung klaim tersebut. |

#### 30.12.2 Aturan batas resmi versus batas desain latihan

1. **Batas resmi TKA** hanya boleh dinyatakan jika dokumen resmi yang relevan secara eksplisit menyebutkannya. Cantumkan sumber dan kutipan/parafrasa yang tepat.
2. Jika sumber resmi menyebut kompetensi tetapi tidak menyebut maksimum digit, penyebut, jumlah operasi, koefisien, atau kompleksitas konteks, tulis: **“Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa.”**
3. **Batas CP/kurikulum** dicatat terpisah. Jangan otomatis mengubah rentang bilangan dalam CP menjadi batas maksimum soal TKA.
4. **Batas desain latihan Les Cadas** boleh ditetapkan untuk mengatur progresi pembelajaran. Beri label “keputusan desain internal”, jelaskan alasan pedagogisnya, rentang inti dan pengayaan, serta contoh soal pada tiap tingkat.
5. Untuk setiap dimensi yang relevan, gunakan format minimal berikut:

| Dimensi | Pernyataan resmi TKA | Bukti/sumber resmi | Batas desain inti Les Cadas | Pengayaan/variasi | Alasan desain |
|---|---|---|---|---|---|

6. Jangan menetapkan angka universal untuk seluruh bab. Misalnya, perkalian 2 digit × 1 digit versus 2 digit × 2 digit, banyak digit pembilang/penyebut, kebutuhan KPK pada penyebut berbeda, kompleksitas koefisien/pecahan/bilangan negatif/bentuk akar, atau banyaknya bangun dan informasi pada geometri harus diputuskan per kompetensi berdasarkan bukti dan tujuan desain.
7. Jika tidak ada dasar yang cukup untuk menetapkan rentang latihan, tulis “perlu keputusan desain” alih-alih membuat angka seolah-olah sudah tervalidasi.

#### 30.12.3 Penggunaan HTML awal

HTML yang disediakan pengguna adalah bahan awal untuk memahami materi terdahulu. Pengguna memahami isinya dan telah meminta revisi/pengembangan; karena itu perbedaan antara HTML dan naskah hasil revisi memang dapat diharapkan. Auditor tidak perlu melakukan provenance tracking, peta asal materi, pencocokan item, penetapan status dipertahankan/direvisi, atau verifikasi raw byte. Audit hanya menilai dokumen hasil revisi dan sumber resmi/konsep yang diperlukan untuk memeriksa kebenaran serta kualitasnya.

#### 30.12.4 Ketentuan kelayakan desain dan batas klaim

- Audit materi berfokus pada kelayakan desain: kebenaran matematika, kesesuaian TKA/CP, kecukupan prasyarat, kejelasan pengajaran, mutu contoh/latihan, validitas strategi, dan konsistensi editorial.
- **Uji siswa, pilot kelas, pengukuran waktu/akurasi siswa, dan evaluasi efektivitas lapangan bukan bagian dari ruang lingkup atau gerbang penerimaan audit materi ini.** Itu merupakan kegiatan operasional manual Les Cadas dan tidak boleh dijadikan blocker, status tertunda, syarat prompt, atau prasyarat MATERI FINAL.
- Auditor boleh menilai koherensi dan kelayakan pedagogis melalui desk review, analisis matematis, acuan kurikulum, serta referensi pedagogi. Cukup nyatakan alasan desain dan batas bukti yang tersedia.
- Jangan membuat klaim empiris yang tidak didukung, seperti “terbukti meningkatkan hasil”, “paling cepat”, atau “paling efektif”. Ketiadaan klaim empiris bukan kekurangan materi dan tidak perlu diisi dengan rencana pilot.
- Hapus label operasional “BELUM DIUJI PADA SISWA”, “NOT TESTED”, “menunggu pilot”, dan rencana pengukuran siswa dari dokumen final dan prompt audit. Jika terdapat catatan historis, tandai sebagai catatan lama yang sudah tidak berlaku, bukan gap aktif.

#### 30.12.5 Format wajib untuk prompt audit per bab

Setiap prompt audit harus memerintahkan auditor untuk:
1. membaca dokumen induk dan sumber bab yang relevan;
2. memetakan semua delapan pertanyaan di atas terhadap isi bab;
3. membuat matriks batas resmi TKA vs CP/kurikulum vs desain latihan internal;
4. memeriksa kualitas contoh, latihan, tips, dan visual yang ada pada dokumen hasil revisi;
5. menghitung ulang contoh, latihan, opsi, dan kunci secara independen;
6. menguji validitas trik/cara cepat, syarat, batas, kontra-contoh, alternatif, dan pemeriksaan jawaban;
7. menilai kesiapan penjelasan guru dan prasyarat siswa;
8. memeriksa koherensi pedagogis melalui desk review dan referensi; uji siswa/pilot tidak termasuk audit dan bukan syarat penerimaan;
9. mengedit dokumen materi bab secara langsung dan mencatat hasil/gap di dokumen tersebut, bukan membuat laporan audit terpisah kecuali diminta;
10. menyatakan setiap gap sebagai PASS, PARTIAL, FAIL, atau BLOCKED beserta bukti dan tindakan lanjut.

#### 30.12.6 Gerbang penerimaan tambahan

Sebelum bab berstatus MATERI FINAL, seluruh delapan pertanyaan harus dijawab dan diverifikasi. Untuk setiap pertanyaan, statusnya harus PASS atau memiliki pengecualian yang secara eksplisit diterima pemilik materi. Penerimaan didasarkan pada mutu desain dan isi yang dapat diperiksa melalui desk review. Uji siswa/pilot dan rencana pengukuran lapangan bukan syarat penerimaan. Prompt audit harus memuat delapan dimensi tersebut secara eksplisit.


### 30.13 Acuan tambahan untuk pematangan materi SD/SMP

Acuan berikut ditambahkan setelah pemeriksaan sumber pada 30 Desember 2026. Fungsinya harus dipisahkan dari sumber normatif TKA.

| Sumber | Fungsi | Batas penggunaan |
|---|---|---|
| **Panduan Mata Pelajaran Matematika Fase A–F dan Fase F Tingkat Lanjut (Pusat Kurikulum dan Pembelajaran, 2025)** — https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf | Penjelasan implementasi CP, urutan konsep, pendekatan pembelajaran, representasi, dan contoh pedagogis. | Panduan implementasi kurikulum; bukan pengganti Perka Kerangka TKA dan bukan sumber batas maksimum angka soal TKA. |
| **IES/What Works Clearinghouse, Developing Effective Fractions Instruction for Kindergarten Through 8th Grade (2010)** — https://ies.ed.gov/ncee/WWC/PracticeGuide/15/Published | Referensi khusus pecahan: pecahan sebagai bilangan, garis bilangan, alasan prosedur operasi pecahan, dan perkembangan pemahaman. | Referensi pedagogi internasional; bukan standar kurikulum/TKA Indonesia. Gunakan terutama untuk bab 1.1–1.3 dan 1.5. |
| **IES/What Works Clearinghouse, Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades (2021)** — https://ies.ed.gov/ncee/wwc/PracticeGuide/26 | Instruksi sistematis, bahasa matematika, representasi konkret/semi-konkret, garis bilangan, dan pengajaran pemecahan masalah. | Rekomendasi intervensi/pedagogi, bukan batas materi TKA. |
| **Education Endowment Foundation, Improving Mathematics in Key Stages 2 and 3 (2022 update)** — https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/Maths-ks-2-3 | Asesmen untuk membangun pengetahuan awal, penggunaan manipulatif/representasi, strategi pemecahan masalah, worked examples, dan koneksi matematis. | Referensi pedagogi lintas jenjang; adaptasi harus mempertimbangkan konteks Indonesia dan kebutuhan murid. |
| **Siaran Pers Kemendikdasmen No. 520/sipers/A6/VI/2026 (23 Juni 2026)** — https://www.kemendikdasmen.go.id/download/file/1933 | Konfirmasi bahwa perubahan CP melalui Kepka BKPDM 020/2026 terbatas pada Agama dan Budi Pekerti; CP mata pelajaran lain tetap mengacu pada Kepka BSKAP 046/H/KR/2025. | Gunakan sebagai konfirmasi status CP; tetap periksa dokumen CP resmi 046/H/KR/2025 untuk rumusan Matematika. |

#### 30.13.1 Urutan otoritas sumber
1. Peraturan/kerangka asesmen TKA yang berlaku dan matriks resmi portal TKA untuk cakupan asesmen.
2. CP/kurikulum resmi untuk capaian pembelajaran, prasyarat, dan konteks jenjang; tidak otomatis menjadi batas TKA.
3. Panduan mata pelajaran resmi untuk implementasi dan pedagogi.
4. Referensi penelitian/pedagogi internasional untuk mendukung pilihan mengajar; bukan untuk mengubah cakupan resmi.
5. Materi dan simulasi Les Cadas sebagai desain internal yang harus ditandai dan diverifikasi.

#### 30.13.2 Penerapan pada batch SD 1.1–1.6
- Enam dokumen materi dan enam prompt audit sudah menerima addendum revisi §30.12 pada branch main.
- Addendum memuat pendalaman konsep dan penyelesaian, prasyarat, naskah guru, matriks batas resmi/CP/desain, serta validitas strategi cepat.
- Status semua bab tetap **DRAF REVISI — BELUM LULUS AUDIT DESAIN** sampai audit isi selesai.
- Penambahan rentang latihan dalam addendum merupakan **usulan desain internal awal**, belum disahkan sebagai standar final dan belum diuji pada siswa. Audit rinci harus menguji kesesuaian rentang dengan progresi pembelajaran dan beban kognitif.
- Ritme kerja: selesaikan drafting bab SD sesuai urutan, kemudian jalankan audit isi rinci menggunakan prompt khusus.



### 30.9.3 Indeks batch ketiga SD — 2.1 sampai 2.3

| Subbab | Dokumen materi | Prompt audit | Status kerja |
|---|---|---|---|
| 2.1 Bangun Datar | [07-bangun-datar.md](sd/materi-final/07-bangun-datar.md) | [07-prompt-audit-bangun-datar.md](sd/prompt-audit/07-prompt-audit-bangun-datar.md) | DRAF DIBUAT; audit rinci ditunda sampai drafting SD selesai |
| 2.2 Bangun Ruang dan Visualisasi | [08-bangun-ruang-dan-visualisasi.md](sd/materi-final/08-bangun-ruang-dan-visualisasi.md) | [08-prompt-audit-bangun-ruang-dan-visualisasi.md](sd/prompt-audit/08-prompt-audit-bangun-ruang-dan-visualisasi.md) | DRAF DIBUAT; audit rinci ditunda sampai drafting SD selesai |
| 2.3 Satuan Panjang | [09-satuan-panjang.md](sd/materi-final/09-satuan-panjang.md) | [09-prompt-audit-satuan-panjang.md](sd/prompt-audit/09-prompt-audit-satuan-panjang.md) | DRAF DIBUAT; audit rinci ditunda sampai drafting SD selesai |

**Riset dan keputusan batch:** Kerangka resmi TKA SD diperiksa kembali pada 30 Desember 2026. Bentuk bangun datar dibatasi pada segitiga, segiempat, dan segi banyak. Konstruksi/visualisasi bangun ruang meliputi kubus, balok, dan gabungannya dengan tampak depan, atas, dan samping. Pengukuran panjang memuat hubungan satuan mm, dm, cm, m, dam, hm, km. Urutan nilai dalam materi dinormalkan menjadi mm → cm → dm → m → dam → hm → km; ini koreksi urutan berdasarkan besaran satuan, bukan perubahan daftar kompetensi resmi.

**Keputusan isi:** (1) bab bangun datar menekankan klasifikasi berbasis sifat dan mencatat ambiguitas definisi trapesium; (2) bab bangun ruang menggeser fokus dari hafalan unsur kubus/balok dan bentuk lengkung ke konstruksi, kubus satuan, serta tiga tampak; (3) bab satuan panjang mengajarkan faktor konversi per langkah dan pemeriksaan kewajaran, bukan sekadar geser koma. Contoh dan latihan yang ditambahkan berlabel simulasi Les Cadas, bukan soal resmi.

**Blocker aktual batch:** visual final untuk tampak bangun ruang belum dibuat sebagai aset terpisah; audit desain rinci belum dijalankan sesuai ritme drafting batch; uji siswa belum dilakukan. Tidak ada pekerjaan provenance HTML yang diperlukan. Tidak ada branch selain main, deployment, cloud provisioning, atau H5P.




### 30.9.4 Indeks batch keempat SD — 2.4 sampai 2.6

| Subbab | Dokumen materi | Prompt audit | Status kerja |
|---|---|---|---|
| 2.4 Satuan Volume dan Berat | [10-satuan-volume-dan-berat.md](sd/materi-final/10-satuan-volume-dan-berat.md) | [10-prompt-audit-satuan-volume-dan-berat.md](sd/prompt-audit/10-prompt-audit-satuan-volume-dan-berat.md) | DRAF GENERASI 1.0; menunggu audit desain independen |
| 2.5 Waktu dan Kecepatan | [11-waktu-dan-kecepatan.md](sd/materi-final/11-waktu-dan-kecepatan.md) | [11-prompt-audit-waktu-dan-kecepatan.md](sd/prompt-audit/11-prompt-audit-waktu-dan-kecepatan.md) | DRAF GENERASI 1.0; menunggu audit desain independen |
| 2.6 Keliling, Luas, dan Volume | [12-keliling-luas-dan-volume.md](sd/materi-final/12-keliling-luas-dan-volume.md) | [12-prompt-audit-keliling-luas-dan-volume.md](sd/prompt-audit/12-prompt-audit-keliling-luas-dan-volume.md) | DRAF GENERASI 1.0; menunggu audit desain independen |

### 30.14 Keputusan operasional penggunaan HTML awal dan status batch SD

1. HTML awal merupakan bahan referensi untuk memahami materi terdahulu, bukan objek provenance audit.
2. Tidak ada kewajiban peta asal materi, pelacakan butir, pencocokan HTML dengan Markdown, raw-byte verification, checksum, atau rekonsiliasi perubahan.
3. Perbedaan antara HTML dan materi hasil revisi adalah wajar karena pengguna memang meminta revisi dan pengembangan. Jangan menandainya sebagai gap.
4. Status audit ditentukan hanya dari mutu dokumen hasil revisi: matematika, TKA/CP, kedalaman, prasyarat, penjelasan, latihan/kunci, strategi, visual, dan editorial.
5. Batch SD 1.1–1.6 telah mendapat pendalaman awal; batch SD 2.1–2.3 telah dibuat bersama prompt audit khusus. Audit rinci isi masih harus dilakukan sesuai prioritas.
6. Tidak ada branch selain main, H5P, cloud provisioning, atau deployment yang dilakukan.

## 30.15 Audit ulang substantif seluruh materi dan prompt SD 1.1–2.3 (30 Desember 2026)

### 30.15.1 Ruang lingkup dan metode

Audit ulang ini mencakup sembilan dokumen materi SD 1.1–1.6 dan 2.1–2.3 serta sembilan prompt audit pasangannya. Acuan utama dibaca ulang, khususnya §4, §6.1, §7–§10, §13, §18.1, §22–§25, §28, dan §30.5–§30.12. Penilaian difokuskan pada dokumen hasil revisi; tidak dilakukan provenance tracking atau rekonsiliasi HTML.

Audit dilakukan sebagai **desk review substantif dan revisi awal**, bukan sertifikasi akhir per butir. Setiap bab menerima pendalaman materi, temuan dan status audit delapan pertanyaan. Pemeriksaan aritmetika pada contoh/latihan tambahan dilakukan saat penyusunan; audit independen lengkap atas seluruh butir sumber, opsi, visual, dan kunci masih menjadi pekerjaan lanjutan. Tidak ada bab yang dinaikkan ke LULUS AUDIT DESAIN.

### 30.15.2 Koreksi penting hasil baca ulang acuan dan sumber

1. **Standar audit bukan hanya delapan pertanyaan.** §28.2 mewajibkan kartu audit 12 komponen; §30.12 mewajibkan delapan pertanyaan eksplisit. Keduanya berlaku bersama. Prompt lama batch 3 belum mengoperasionalkan keduanya secara memadai.
2. **Kedalaman materi.** Dokumen yang hanya berisi definisi ringkas, beberapa contoh, dan sekitar lima latihan belum memenuhi arsitektur materi final §30.6–§30.7. Materi perlu naskah guru, representasi, jawaban antara, alasan tiap langkah, variasi soal, pembahasan, diagnosis/remediasi, rubrik penguasaan, batas kompleksitas, kisi-kisi, dan spesifikasi visual.
3. **Pemetaan fase CP diperbaiki berdasarkan Panduan Matematika 2025.**
   - 2.1 Bangun Datar: pendeskripsian ciri segitiga, segiempat, segi banyak, dan komposisi/dekomposisi bangun datar dipetakan ke Fase B; bukan klaim khusus Fase C.
   - 2.2 Bangun Ruang dan Visualisasi: konstruksi/dekomposisi kubus, balok, gabungannya dan visualisasi depan/atas/samping dipetakan ke Fase C.
   - 2.3 Satuan Panjang: pengukuran panjang dan berat dengan satuan baku serta hubungan satuan dipetakan ke Fase B.
   - Tiga topik tersebut tetap dipetakan ke cakupan TKA SD sesuai matriks TKA; fase CP digunakan untuk kedalaman/prasyarat, bukan untuk mengubah batas TKA.
4. **Cakupan operasi pecahan 1.5 tetap dijaga:** inti hanya penjumlahan/pengurangan pecahan serta perkalian/pembagian pecahan dengan bilangan asli. Perkalian pecahan dengan pecahan dan pembagian pecahan dengan pecahan tidak boleh kembali masuk sebagai contoh inti.
5. **Visualisasi ruang:** tampak depan/samping adalah proyeksi profil; tinggi proyeksi menggunakan maksimum pada arah pandang yang sesuai, bukan menjumlahkan tampak. Denah tinggi harus memiliki orientasi dan legenda.
6. **Pengukuran panjang:** urutan satuan ditulis menurut nilai dari kecil ke besar (mm → cm → dm → m → dam → hm → km). Faktor konversi harus dijelaskan, bukan sekadar mnemonic geser koma.

### 30.15.3 Perubahan yang sudah diterapkan pada sembilan materi

| Bab | Pendalaman/revisi yang diterapkan | Temuan/gap yang masih terbuka |
|---|---|---|
| 1.1 Pecahan Senilai | Makna kesetaraan, invariant nilai, model pita/garis bilangan, penyederhanaan, penyebut target, missing number, contoh kesalahan, latihan fondasi–transfer. | Visual final, provenance per unsur HTML, audit independen semua butir. |
| 1.2 Perbandingan dan Pengurutan Pecahan | Pemilihan strategi berdasarkan struktur, benchmark, pecahan di atas 1, jarak ke 1, alasan perkalian silang, kontra-contoh pembulatan desimal. | Visual garis bilangan, audit seluruh urutan/opsi dan provenance per butir. |
| 1.3 Relasi Bentuk Pecahan | Nilai tempat, konversi dua arah, desimal berhingga/berulang, persen desimal, eksak vs pendekatan, konteks persentase. | Visual petak 100/nilai tempat, audit penuh contoh sumber dan batas pengayaan. |
| 1.4 Operasi Bilangan Cacah | Makna empat operasi, partitif vs kuotitif, algoritma nilai tempat, distributif, operasi kombinasi, sisa vs wadah minimum. | Audit penuh semua hitungan/opsi dan pemetaan setiap contoh HTML. |
| 1.5 Operasi Bilangan Pecahan | Makna unit pecahan, empat operasi yang diizinkan, hasil melewati satu, pembagian oleh bilangan asli positif, latihan penalaran. | Audit penuh seluruh butir; pastikan operasi di luar batas inti tetap terpisah. |
| 1.6 KPK, FPB, dan Faktor | Model faktor vs kelipatan, daftar/faktorisasi prima, identitas FPB×KPK untuk dua bilangan positif, jadwal dengan fase awal berbeda, paket identik. | Verifikasi seluruh soal/opsi dan stimulus resmi; provenance per unsur HTML. |
| 2.1 Bangun Datar | Koreksi fase B, keluarga bangun, klasifikasi bertingkat, data tidak cukup, sifat segitiga, trapesium dan visual yang dibutuhkan. | Diagram keluarga dan variasi orientasi belum menjadi aset; perlu cek istilah buku sekolah. |
| 2.2 Bangun Ruang dan Visualisasi | Koreksi fase C, orientasi depan-belakang, denah tinggi, proyeksi maksimum, konstruksi/dekomposisi, kubus tersembunyi, ambiguitas. | Aset tampak 3D/2D belum dibuat dan diuji; perlu audit visual penuh. |
| 2.3 Satuan Panjang | Koreksi fase B, faktor satuan, satuan campuran, multi-konversi, estimasi, ketelitian alat, presisi palsu. | Diagram ukur/penggaris dan audit seluruh soal sumber belum selesai. |

Pendalaman ditambahkan pada bagian akhir masing-masing dokumen materi (revisi 1.0) dan tidak mengganti HTML sumber.

### 30.15.4 Perubahan pada sembilan prompt audit

Sembilan prompt lama diganti menjadi prompt audit substantif khusus topik. Setiap prompt sekarang memerintahkan:
- membaca ulang bagian acuan induk dan seluruh dokumen bab;
- menjawab delapan pertanyaan §30.12 secara eksplisit;
- mengisi kartu audit 12 komponen §28.2 dengan PASS/PARTIAL/FAIL/BLOCKED dan bukti;
- menghitung ulang setiap contoh, latihan, opsi, jawaban antara, dan kunci;
- membuat matriks batas TKA vs CP vs desain internal;
- memeriksa prasyarat, naskah guru, visual, strategi, kontra-contoh, transfer, dan alasan pedagogis berbasis sumber;
- mengedit dokumen materi yang sama, bukan membuat laporan audit terpisah;
- tidak menjadikan uji siswa/pilot sebagai syarat atau blocker kelulusan audit desain.

Seluruh sembilan prompt diperiksa ulang dan path target masing-masing telah dikoreksi serta diverifikasi tepat terhadap nama dokumen materi:
- 01 prompt → 01-pecahan-senilai.md
- 02 prompt → 02-perbandingan-dan-pengurutan-pecahan.md
- 03 prompt → 03-relasi-bentuk-pecahan.md
- 04 prompt → 04-operasi-bilangan-cacah.md
- 05 prompt → 05-operasi-bilangan-pecahan.md
- 06 prompt → 06-kpk-fpb-dan-faktor.md
- 07 prompt → 07-bangun-datar.md
- 08 prompt → 08-bangun-ruang-dan-visualisasi.md
- 09 prompt → 09-satuan-panjang.md

### 30.15.5 Status audit gabungan

| Dimensi | Status keseluruhan | Alasan |
|---|---|---|
| Delapan pertanyaan §30.12 | PARTIAL pada seluruh sembilan bab | Sudah dibuat matriks dan tindakan pendalaman; sumber/provenance, seluruh penyelesaian, dan visual belum seluruhnya diverifikasi. |
| Kartu audit 12 komponen §28.2 | PARTIAL pada seluruh sembilan bab | Kartu awal tersedia; inventaris item-level dan variasi soal lengkap masih perlu dilanjutkan. |
| Kedalaman materi | DITINGKATKAN; BELUM FINAL | Setiap materi menerima pendalaman dan latihan bertingkat; naskah/visual dan pemeriksaan lengkap tetap perlu diperiksa. |
| Kebenaran hitungan | PARTIAL | Contoh dan latihan tambahan diperiksa saat penyusunan; belum ada audit independen menyeluruh terhadap semua butir sumber dan opsi. |
| Kesesuaian isi dan acuan | DIAUDIT LANGSUNG | Penilaian berdasarkan isi materi hasil revisi dan sumber resmi/konsep yang relevan. |
| Visual final | NOT COMPLETE | Spesifikasi visual ditulis; aset final belum dibuat/diverifikasi. |
| Kelayakan pedagogis/desain | DINILAI MELALUI DESK REVIEW | Tidak mensyaratkan pilot; klaim empiris yang tidak didukung tidak dibuat. |
| Prompt audit | REVISED 1.0 | Sembilan prompt diperkuat; prompt adalah instruksi audit, bukan bukti audit akhir sudah selesai. |
| Status materi | BELUM LULUS AUDIT DESAIN | Tidak ada bab dinyatakan final. |

### 30.15.6 Keputusan dan langkah berikutnya

1. Sembilan materi dan sembilan prompt telah direvisi pada branch `main`; HTML tidak diubah.
2. Semua materi tetap **DRAF REVISI AUDIT 1.0 — BELUM LULUS AUDIT DESAIN** sampai kekurangan isi, matematika, cakupan, visual, dan editorial ditutup. Status uji siswa tidak dicantumkan karena berada di luar ruang lingkup.
3. Lanjutkan audit rinci per batch maksimal tiga bab sesuai §28.7. Jalankan prompt 1.1–1.3 terlebih dahulu, kemudian 1.4–1.6, lalu 2.1–2.3; jangan menyatakan selesai hanya berdasarkan keberadaan prompt.
4. Audit rinci wajib memeriksa contoh, latihan, opsi, kunci, penjelasan, strategi, dan visual pada dokumen hasil revisi, lalu memperbaiki naskah sampai seluruh gerbang kritis tertutup.
5. Untuk bab geometri/pengukuran, buat dan periksa aset visual setelah spesifikasinya disetujui/tersedia; jangan mengklaim gambar telah diverifikasi sebelum ada aset.
6. Tidak ada pekerjaan provenance HTML atau rekonsiliasi sumber yang diperlukan.
7. Tidak ada branch lain, deployment, cloud provisioning, atau H5P yang dilakukan.


### 30.15.7 Verifikasi repositori setelah revisi

- Kesembilan dokumen materi dan kesembilan prompt berhasil di-fetch ulang dari branch `main`; tidak ada path yang gagal.
- Seluruh prompt memiliki delapan pertanyaan §30.12 dan kartu audit 12 komponen §28.2 secara eksplisit.
- Kesembilan path target prompt cocok persis dengan nama file materi pasangannya; tidak ada akhiran ganda `.md.md`.
- Pencarian branch repo hanya mengembalikan `main`.
- Dokumen induk terbaru telah di-fetch ulang setelah pembaruan; dokumen materi hasil revisi tetap menjadi objek audit.
- Verifikasi ini membuktikan keberadaan dan isi file pada `main`, bukan kelulusan audit matematis seluruh butir.


## 30.16 Keputusan pemilik materi: uji siswa bukan blocker finalisasi (30 Desember 2026)

Keputusan ini merupakan koreksi operasional yang mengikat dan **menggantikan semua ketentuan terdahulu yang bertentangan** di dokumen ini, termasuk catatan historis yang masih menyebut pilot/uji siswa sebagai blocker, rencana pengukuran wajib, atau gerbang penerimaan.

### 30.16.1 Batas ruang lingkup

1. Pekerjaan ChatGPT pada materi Les Cadas berakhir pada **LULUS AUDIT DESAIN**: isi benar, lengkap, sesuai acuan, dapat diajarkan, dan telah diverifikasi secara substantif.
2. Uji siswa, pilot kelas, pengumpulan data waktu/akurasi siswa, dan evaluasi efektivitas lapangan adalah urusan operasional manual Les Cadas di luar ruang lingkup finalisasi dokumen.
3. Tidak boleh menahan materi, prompt, roadmap, atau status MATERI FINAL karena kegiatan tersebut belum dilakukan, belum dijadwalkan, atau tidak memiliki data.
4. Tidak perlu menambahkan rencana pilot, instrumen uji siswa, metrik kelas, atau label NOT TESTED/BELUM DIUJI PADA SISWA ke materi dan prompt audit.
5. Tidak membuat klaim empiris tanpa bukti. Ini aturan integritas klaim, bukan kewajiban menjalankan penelitian lapangan.

### 30.16.2 Delapan pertanyaan audit yang berlaku

Pertanyaan kedelapan pada §30.12 dibaca sebagai **“Apakah klaim pedagogis dapat dipertanggungjawabkan?”** Auditor menilai koherensi rancangan berdasarkan matematika, prasyarat, urutan penjelasan, representasi, contoh, latihan, miskonsepsi, serta sumber pedagogi yang tersedia. Tidak diperlukan pembuktian melalui pilot siswa.

### 30.16.3 Gerbang penerimaan final yang berlaku

Materi dapat berstatus **LULUS AUDIT DESAIN / MATERI FINAL** apabila seluruh gerbang isi dan desain pada §28.2 dan §30.12 telah lulus atau pengecualian eksplisit telah diterima pemilik materi. Tidak ada gerbang uji siswa. Catatan historis yang masih menyebut NOT TESTED, BELUM DIUJI PADA SISWA, pilot, uji kelas, atau rencana pengukuran tidak boleh ditafsirkan sebagai blocker aktif dan harus dibersihkan dari dokumen materi/prompt ketika dokumen tersebut disentuh untuk revisi.

### 30.16.4 Status dan urutan prioritas

- Prioritas audit: kebenaran matematika → kesesuaian TKA/CP → kelengkapan konsep dan prosedur → penjelasan guru/siswa → latihan dan kunci → strategi dan batas → visual/stimulus → konsistensi editorial.
- Audit desain yang belum lengkap, kesalahan hitung, materi dangkal, cakupan keliru, visual yang diperlukan tetapi tidak tersedia/ambigu, atau prompt yang tidak memeriksa standar tetap merupakan gap nyata.
- Semua rujukan lama tentang uji siswa/pilot dan provenance HTML yang bertentangan dengan keputusan ini dianggap **SUPERSEDED BY §30.16–§30.17**.


## 30.17 Keputusan pemilik materi: provenance HTML dihapus dari pekerjaan (30 Desember 2026)

Keputusan ini melengkapi §19 dan menggantikan seluruh ketentuan terdahulu yang masih meminta atau menyebut provenance HTML sebagai pekerjaan audit.

1. Pengguna memahami isi HTML awal dan telah meminta revisi/pengembangan sejak awal. Perbedaan antara HTML dan materi hasil revisi merupakan hasil yang memang diharapkan dari instruksi tersebut.
2. Tidak ada provenance tracking, peta asal materi, pencocokan nomor soal, status dipertahankan/direvisi, pemeriksaan raw byte, checksum, rekonsiliasi, atau laporan selisih HTML.
3. HTML awal hanya boleh dipakai sebagai bahan pemahaman bila relevan. Tidak perlu menyebut atau memetakan asal isi di dokumen hasil revisi maupun prompt audit.
4. Tidak boleh menjadikan provenance, format/struktur HTML, kesamaan byte, atau ketersediaan file HTML sebagai status, gap, blocker, atau gerbang penerimaan.
5. Audit menilai langsung materi hasil revisi berdasarkan matematika, kesesuaian TKA/CP, kedalaman, urutan pengajaran, prasyarat, latihan dan kunci, strategi, visual, serta kualitas editorial.
6. Seluruh ketentuan lama yang meminta provenance HTML dianggap **SUPERSEDED BY §30.17**.


## 30.18 Riset dan generasi batch keempat SD 2.4–2.6 (30 Desember 2026)

### 30.18.1 Standar yang digunakan

Dokumen acuan utama dibaca ulang bersama dokumen materi terakhir 2.3 Satuan Panjang dan prompt audit terakhir 2.3. Struktur generasi mempertahankan pola materi mandiri, naskah guru, prasyarat/diagnostik, konsep, contoh langkah demi langkah, latihan bertingkat, kunci pembahasan, miskonsepsi/remediasi, strategi, batas kompleksitas, proses kognitif, visual, dan kartu audit. Prompt audit dibuat khusus per topik.

Materi dinilai langsung sebagai dokumen hasil pengembangan sesuai standar isi dan desain yang berlaku.

### 30.18.2 Riset sumber dan keputusan cakupan

1. **Kerangka TKA SD/MI — portal resmi Pusat Asesmen Pendidikan.** https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
   - Satuan volume TKA: mL, dL, cL, L, daL, hL, kL.
   - Satuan berat TKA: mg, dg, cg, g, dag, hg, kg.
   - Waktu: detik, menit, jam, hari, pekan, bulan, tahun.
   - Laju perubahan (kecepatan).
   - Keliling dan luas bangun datar: segitiga, segiempat, segi banyak.
   - Volume bangun ruang: kubus, balok, dan gabungannya.
2. **Kepka BSKAP 046/H/KR/2025 tentang CP.** https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
   - Fase B: pengukuran berat dengan satuan baku, hubungan g–kg, serta pengukuran/estimasi luas dan volume dengan satuan tidak baku dan satuan baku berupa bilangan cacah.
   - Fase C: menghitung durasi waktu; menentukan keliling dan luas segitiga, segiempat, segi banyak dan gabungannya; mengonstruksi/mengurai kubus, balok, dan gabungannya; serta penalaran proporsional/rasio satuan.
3. **Panduan Mata Pelajaran Matematika Fase A–F (2025).** https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
   - Bagian pengukuran Fase B menjelaskan alat dan satuan baku, hubungan g–kg, luas/volume dari satuan tidak baku menuju satuan baku, kubus satuan, dan liter.
   - Bagian Fase C menjelaskan keliling/luas bangun datar dan gabungan, penghitungan durasi waktu, serta hubungan laju perubahan: kecepatan sebagai jarak terhadap waktu tempuh.
4. **IES/WWC, Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades (2021).** https://ies.ed.gov/ncee/wwc/PracticeGuide/26
   - Mendukung penggunaan instruksi sistematis, bahasa matematis yang jelas, serta representasi konkret dan semi-konkret seperti tiles, kubus satuan, penggaris, benda geometri, dan wadah. Ini referensi pedagogi, bukan norma TKA.

**Koreksi penting tentang batas CP/TKA:** TKA menyebut daftar satuan volume/berat yang lebih luas daripada contoh hubungan satuan eksplisit pada CP Fase B. Materi karena itu mengajarkan semua daftar satuan TKA, tetapi tidak mengklaim seluruh daftar itu merupakan kutipan langsung CP Fase B. Kecepatan adalah cakupan eksplisit TKA; CP Fase C memberi fondasi durasi dan penalaran proporsional/rasio satuan, tetapi tidak boleh dikutip seolah rumusan CP menulis formula kecepatan secara verbatim. TKA menyebut volume kubus/balok/gabungan; luas permukaan bangun ruang dan bangun sisi lengkung tidak dimasukkan ke inti 2.6.

### 30.18.3 Materi dan prompt yang dibuat

| Bab | Fokus pengembangan | Status generasi |
|---|---|---|
| 2.4 Satuan Volume dan Berat | Pemilihan besaran/alat, kapasitas dan volume, tujuh satuan kapasitas, tujuh satuan berat, konversi faktor satuan, satuan campuran, hubungan cm³–mL dan dm³–L, estimasi, miskonsepsi. | DRAF GENERASI 1.0 |
| 2.5 Waktu dan Kecepatan | Saat vs durasi, konversi waktu non-desimal, kalender, garis waktu lintas tengah malam, kecepatan/jarak/waktu, konversi unit rate, rata-rata sederhana. | DRAF GENERASI 1.0 |
| 2.6 Keliling, Luas, dan Volume | Makna tepi/daerah/ruang, keliling dan luas segitiga/segiempat/poligon, bangun gabungan, kubus/balok/kombinasi, satuan persegi/kubik, batas luas permukaan. | DRAF GENERASI 1.0 |

Setiap bab berisi tujuan, prasyarat dan diagnostik, konsep, naskah guru, contoh kerja, 18–20 latihan bertingkat, kunci dan pembahasan, miskonsepsi/remediasi, strategi dan validitas, batas TKA/CP/desain internal, proses kognitif, spesifikasi visual, rubrik penguasaan, kartu audit desain, dan referensi. Setiap bab juga memiliki prompt audit substantif yang memerintahkan pemeriksaan dan revisi langsung pada dokumen target.

### 30.18.4 Pemeriksaan awal sebelum audit

- Enam file dibuat pada branch `main`: tiga materi dan tiga prompt audit.
- Ketiga materi dan ketiga prompt berhasil di-fetch ulang; setiap materi memuat matriks delapan pertanyaan dan kartu audit 12 komponen, sedangkan setiap prompt memerintahkan audit delapan pertanyaan dan kartu 12 komponen pada target yang tepat.
- Prompt audit dibersihkan agar hanya berisi standar substantif bab dan instruksi pengerjaan yang relevan.
- Setiap prompt memiliki target path yang cocok dengan materi pasangannya.
- Isi generasi masih berstatus DRAF GENERASI 1.0; pembuatan dokumen bukan bukti bahwa seluruh butir telah lulus audit independen.
- Audit berikutnya harus memeriksa seluruh contoh, latihan, opsi bila ada, kunci, rumus, satuan, batas kompetensi, dan spesifikasi visual; revisi dilakukan langsung pada dokumen materi.
- Tidak ada branch selain `main`, deployment, H5P, atau cloud provisioning.

### 30.18.5 Urutan pekerjaan berikutnya

1. Audit substantif 2.4–2.6 menggunakan tiga prompt yang baru dibuat; periksa setiap hitungan dan perbaiki kelemahan materi.
2. Lakukan kontrol mutu lintas bab untuk konsistensi istilah volume/kapasitas/berat, waktu/durasi/kecepatan, keliling/luas/volume, notasi, dan satuan.
3. Setelah batch 2.4–2.6 dituntaskan, lanjutkan 2.7 Sudut dan Penaksiran sesuai urutan indeks SD.
4. Status akhir tiap bab ditentukan oleh hasil audit desain substantif.


## 30.19 Riset dan generasi batch kelima SD 2.7, 3.1–3.2 (30 Desember 2026)

### 30.19.1 Standar dan sumber yang digunakan

Dokumen acuan utama dibaca ulang, termasuk standar struktur unit §9, standar isi §30.6–§30.7, audit bertahap dan kartu 12 komponen §28.1–§28.2, serta delapan pertanyaan wajib §30.12. Dokumen materi terakhir 2.6 Keliling, Luas, dan Volume serta prompt audit 2.6 dibaca sebagai contoh standar generasi terakhir. Pola yang dipertahankan: dokumen mandiri, batas TKA/CP/desain internal, tujuan terukur, prasyarat/diagnostik, konsep, naskah guru, contoh beralasan, latihan bertingkat, kunci, miskonsepsi/remediasi, strategi dan batas, spesifikasi visual, kisi-kisi, matriks delapan pertanyaan, kartu 12 komponen, referensi, dan prompt audit khusus.

Riset sumber:
1. **Portal resmi TKA Matematika SD/MI — Pusat Asesmen Pendidikan.** https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
   - Besar sudut dan penaksiran ukuran tercantum pada Geometri dan Pengukuran.
   - Penyajian data eksplisit mencakup gambar, piktogram, diagram batang, dan tabel frekuensi.
   - Pengambilan informasi dan penggunaan data merupakan kompetensi eksplisit pada elemen Data.
   - Kerangka juga mengukur pengetahuan/pemahaman, aplikasi, dan penalaran; contoh resmi pada portal menunjukkan stimulus diagram dan pernyataan Benar/Salah maupun pilihan ganda kompleks.
2. **Kepka BSKAP 046/H/KR/2025 tentang CP.** https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
   - Digunakan untuk konteks urutan pembelajaran/prasyarat, bukan untuk mengubah cakupan eksplisit TKA atau menciptakan batas maksimum angka yang tidak dinyatakan.
3. **Panduan Mata Pelajaran Matematika Fase A–F (2025).** https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
   - Digunakan sebagai konteks pembelajaran dan pengembangan representasi serta penalaran data/geometri.
4. **IES/WWC, Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades (2021).** https://ies.ed.gov/ncee/wwc/PracticeGuide/26
   - Mendukung instruksi sistematis, bahasa matematis yang jelas, pemilihan representasi konkret/semi-konkret secara sengaja, dan pembelajaran soal cerita. Sumber ini bukan standar kompetensi TKA.

### 30.19.2 Cakupan dan keputusan desain

- **2.7 Sudut dan Penaksiran:** besar sudut dan penaksiran ukuran merupakan kompetensi eksplisit TKA. Klasifikasi sudut, sudut acuan, dan pembacaan busur derajat digunakan sebagai struktur pengajaran pendukung. Tidak diklaim sebagai daftar limit resmi atau batas maksimum sudut.
- **3.1 Penyajian Data:** empat representasi yang disebut eksplisit—gambar, piktogram, diagram batang, tabel frekuensi—dibahas; fokus pada pembentukan data, kategori, frekuensi, legenda, skala, dan konsistensi total.
- **3.2 Interpretasi Data:** fokus pada pengambilan informasi dan penggunaan data: membaca, membandingkan, menghitung total/selisih/perubahan, memilih pernyataan yang didukung, dan membatasi kesimpulan. Statistik formal tingkat SMP tidak dimasukkan sebagai inti tanpa dasar.

### 30.19.3 File yang dibuat pada main

| Bab | Dokumen materi | Prompt audit | Status generasi |
|---|---|---|---|
| 2.7 Sudut dan Penaksiran | `sd/materi-final/13-sudut-dan-penaksiran.md` | `sd/prompt-audit/13-prompt-audit-sudut-dan-penaksiran.md` | DRAF GENERASI 1.0 |
| 3.1 Penyajian Data | `sd/materi-final/14-penyajian-data.md` | `sd/prompt-audit/14-prompt-audit-penyajian-data.md` | DRAF GENERASI 1.0 |
| 3.2 Interpretasi Data | `sd/materi-final/15-interpretasi-data.md` | `sd/prompt-audit/15-prompt-audit-interpretasi-data.md` | DRAF GENERASI 1.0 |

Setiap materi memiliki 18 latihan berjenjang (fondasi, aplikasi, penalaran/transfer), contoh kerja, kunci pembahasan, spesifikasi visual, matriks delapan pertanyaan dan kartu audit 12 komponen. Ketiga prompt mengarahkan audit item-level dan revisi langsung pada materi target.

### 30.19.4 Pemeriksaan awal dan status

- Enam file dibuat langsung pada branch `main`; tidak dibuat branch lain.
- Status seluruhnya **DRAF GENERASI 1.0 / BELUM DIAUDIT**. Pembuatan dan keberadaan prompt bukan bukti audit independen telah lulus.
- Visual diagram/busur/diagram data yang disebut dalam spesifikasi belum dianggap aset final sampai benar-benar dibuat dan diperiksa. Soal yang membutuhkan visual wajib memiliki stimulus nyata sebelum dinyatakan lulus.
- Langkah berikutnya: audit substantif tiga bab menggunakan prompt masing-masing; periksa setiap contoh, 18 latihan, jawaban, skala, satuan, dan visual; revisi langsung pada dokumen materi; lalu perbarui status di dokumen induk.
- Setelah batch ini, seluruh 15 subbab SD telah memiliki dokumen materi dan prompt audit generasi awal. Tahap berikutnya adalah audit desain, bukan menyatakan semua materi SD telah final.
- Tidak ada H5P, deployment, cloud provisioning, atau perubahan HTML sumber.


## 30.20 Riset dan generasi batch awal SMP 1.1–1.3 (30 Desember 2026)

### 30.20.1 Standar acuan yang dibaca ulang

Sebelum generasi, dokumen acuan utama dibaca ulang pada bagian:
- §9 dan §10: struktur unit materi dan standar bank soal;
- §26.4: matriks teknik tambahan 17 subbab SMP, khususnya SMP 1.1 Sifat Bilangan, SMP 1.2 Estimasi, dan SMP 1.3 Rasio;
- §28.1–§28.2: hierarki sumber dan kartu audit 12 komponen;
- §29.4: cakupan materi dan konteks SMP;
- §30.6–§30.7: standar isi materi final dan format penyelesaian;
- §30.12: delapan pertanyaan audit wajib.

Dokumen bab SD terakhir 3.2 Interpretasi Data dan prompt audit terakhir 3.2 dibaca ulang sebagai pola generasi terakhir. Struktur yang dipertahankan: dokumen mandiri; identitas dan status; cakupan TKA/CP/desain internal; sumber; tujuan terukur; prasyarat/diagnostik; konsep; naskah guru; contoh kerja dengan alasan; latihan fondasi/aplikasi/penalaran; kunci; miskonsepsi/remediasi; strategi dan batas; kisi-kisi; matriks delapan pertanyaan; kartu 12 komponen; dan prompt audit khusus.

### 30.20.2 Riset sumber dan keputusan cakupan

1. **Kerangka resmi TKA Matematika SMP — Pusat Asesmen Pendidikan.** https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
   - Elemen Bilangan, sub-elemen Bilangan Real, mencakup perbandingan dan sifat bilangan; operasi aritmetika; estimasi hasil perhitungan; faktorisasi prima; rasio (skala, proporsi, laju perubahan); serta perbandingan senilai dan berbalik nilai.
   - Catatan cakupan bilangan meliputi bilangan bulat, rasional, irasional, berpangkat bulat, bentuk akar, dan notasi ilmiah.
   - Tiga level kognitif adalah pengetahuan/pemahaman, aplikasi, dan penalaran. Halaman resmi juga memuat contoh soal untuk operasi, estimasi, faktorisasi, dan rasio.
2. **Perka BSKAP No. 047/H/AN/2025**, Kerangka Asesmen TKA SD/MI dan SMP/MTs, bagian Matematika SMP. https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
   - Acuan regulatif primer untuk muatan, kemampuan matematis, dan level kognitif.
3. **Kepka BSKAP No. 046/H/KR/2025**, CP Matematika Fase D, elemen Bilangan. https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
   - Fase D mencakup membaca/menulis/membandingkan bilangan bulat, rasional, irasional, desimal, pangkat bulat dan akar, notasi ilmiah; operasi aritmetika bilangan real; estimasi; dan rasio (skala, proporsi, laju perubahan).
   - CP memberi konteks pembelajaran Fase D, bukan angka maksimum universal TKA.
4. **Panduan Mata Pelajaran Matematika Fase A–F (2025)**, bagian Fase D/Bilangan. https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
   - Digunakan sebagai pendukung urutan konsep, representasi, dan pembelajaran bilangan.
5. **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students** (2015; revisi 2019). https://ies.ed.gov/ncee/wwc/practiceguide/20
   - Mendukung analisis contoh terselesaikan, perhatian pada struktur representasi aljabar, dan pemilihan strategi alternatif. Ini sumber pedagogi, bukan norma TKA.
6. **IES/REL Appalachia, Tools and Resources to Support Mathematics Learning — Solving Ratio Problems.** https://ies.ed.gov/rel-appalachia/2025/01/station-3-problem-solving-tools-and-resources
   - Memberi contoh representasi double number line untuk penalaran rasio. Ini dukungan pedagogi, bukan sumber cakupan TKA.

### 30.20.3 Keputusan desain per subbab

- **SMP 1.1 Sifat Bilangan:** mengembangkan perbandingan/jenis bilangan dan sifat komutatif, asosiatif, distributif, identitas/invers, kompensasi, pengelompokan faktor, dan faktorisasi sederhana. Sifat pengurangan/pembagian yang tidak komutatif/asosiatif diberi kontra-contoh. Semua jenis bilangan dalam batasan TKA harus tetap diperhatikan; contoh latihan disusun bertahap.
- **SMP 1.2 Estimasi:** membedakan hasil eksak, pembulatan, angka kompatibel, estimasi kasar/representatif, batas bawah/atas, dan tujuan estimasi termasuk anggaran. Tidak mengarang maksimum digit, toleransi galat, atau metode pembulatan resmi.
- **SMP 1.3 Rasio:** mengembangkan rasio bagian-ke-bagian/seluruh, rasio senilai, unit rate, tabel rasio, diagram pita, double number line, skala, laju perubahan, serta senilai/berbalik nilai. Perkalian silang ditempatkan sebagai algoritma lanjutan setelah siswa menguji apakah hubungan benar-benar proporsional. Model pekerja-waktu harus menyatakan asumsi produktivitas dan pekerjaan tetap.

### 30.20.4 File yang dibuat pada main

| Subbab | Dokumen materi | Prompt audit | Status |
|---|---|---|---|
| SMP 1.1 Sifat Bilangan | `smp/materi-final/01-sifat-bilangan.md` | `smp/prompt-audit/01-prompt-audit-sifat-bilangan.md` | DRAF GENERASI 1.0 |
| SMP 1.2 Estimasi | `smp/materi-final/02-estimasi.md` | `smp/prompt-audit/02-prompt-audit-estimasi.md` | DRAF GENERASI 1.0 |
| SMP 1.3 Rasio | `smp/materi-final/03-rasio.md` | `smp/prompt-audit/03-prompt-audit-rasio.md` | DRAF GENERASI 1.0 |

Setiap dokumen materi memuat 18 latihan berjenjang, contoh kerja, kunci pembahasan, prasyarat/diagnostik, strategi dan batas penggunaan, matriks batas TKA/CP/desain internal, kisi-kisi, matriks delapan pertanyaan, serta kartu audit 12 komponen. Setiap prompt khusus memerintahkan audit independen dan revisi langsung pada target yang sesuai.

### 30.20.5 Pemeriksaan awal dan status

- Enam file dibuat pada branch `main`; tidak dibuat branch lain.
- Ketiga materi dan prompt audit masih berstatus **DRAF GENERASI 1.0 / BELUM DIAUDIT**. Generasi tidak disamakan dengan kelulusan audit.
- Perlu audit item-level untuk seluruh contoh, 18 latihan per bab, kunci, sifat/domain, arah estimasi, asumsi rasio, konversi satuan, dan konsistensi editorial.
- Semua latihan merupakan soal buatan Les Cadas, bukan soal resmi TKA. Contoh resmi yang ditampilkan pada portal hanya menjadi referensi kompetensi dan karakteristik, bukan disalin sebagai bank soal.
- Langkah berikutnya mengikuti keputusan pengguna untuk menyelesaikan generasi seluruh bab TKA terlebih dahulu; audit tidak boleh dijadikan alasan menghentikan generasi bab berikutnya.
- Tidak ada H5P, deployment, cloud provisioning, atau perubahan HTML sumber.


---

## 30.21 — Standar pedagogis baru: Three-Step Solutive Learning (30 Desember 2026)

**Status:** Standar desain wajib untuk revisi seluruh materi SD dan SMP mulai batch ini. Standar ini menggantikan arahan lama yang menempatkan “cara cepat” sebagai salah satu strategi sejajar tanpa urutan penguasaan. Standar tidak mengubah HTML sumber.

### A. Filosofi dan janji belajar
Tujuan desain adalah mengurangi beban mental awal dan memberi siswa jalur mulai yang jelas. Materi harus membuat matematika terasa dapat dipelajari tanpa mengurangi kebenaran, kedalaman, atau tuntutan penalaran.

Janji editorial: **Pahami dahulu. Selesaikan dengan sederhana.** “Tiga langkah” adalah tiga tahap utama yang terlihat dan konsisten, bukan larangan terhadap sub-operasi, alasan, atau pemeriksaan yang memang diperlukan.

### B. Urutan wajib
1. **DITANYAKAN** — baca tuntutan soal lebih dahulu: apa yang harus ditemukan/diputuskan/dibuktikan?
2. **DIKETAHUI** — pilih data yang relevan, satuan, hubungan, dan informasi yang belum tersedia. Jangan memasukkan semua angka tanpa memahami fungsinya.
3. **TIGA LANGKAH DASAR** — modelkan dan selesaikan dengan prosedur konseptual yang paling mudah diikuti.
4. **GERBANG PASS** — pastikan siswa memahami konsep, dapat mengikuti prosedur, akurat, dan mampu mengerjakan variasi representatif. PASS adalah kriteria desain/penguasaan dalam materi, bukan klaim bahwa siswa nyata telah diuji.
5. **TIGA LANGKAH CEPAT** — baru setelah PASS, perkenalkan strategi lebih efisien. Jelaskan alasan, prasyarat, kondisi, batas, kontra-contoh, dan cara memeriksa.
6. **TRANSFER** — berikan variasi agar siswa memilih strategi sesuai struktur masalah, bukan menghafal satu pola.

Untuk soal non-kontekstual yang tidak mempunyai data cerita, “Ditanyakan” tetap berarti mengidentifikasi target matematis; “Diketahui” berarti mengenali ekspresi, relasi, atau informasi yang tersedia.

### C. Tiga langkah utama
Setiap tipe soal harus dikemas dalam tiga tahap utama:
- **Langkah 1 — Siapkan:** identifikasi relasi/model/representasi dan tentukan operasi atau strategi.
- **Langkah 2 — Kerjakan:** lakukan operasi inti; tampilkan jawaban antara yang diperlukan.
- **Langkah 3 — Selesaikan:** nyatakan jawaban, satuan/interpretasi, lalu lakukan cek ringkas.

Urutan ini dapat disesuaikan dengan struktur matematika bab, tetapi harus tetap tepat tiga tahap utama yang mudah dipindai. Jangan menyembunyikan sub-operasi penting demi memenuhi angka tiga.

### D. Pecah materi bila tiga langkah belum dapat dicapai
Jika satu subtopik memerlukan banyak kemampuan prasyarat atau siswa harus mengingat terlalu banyak prosedur, jangan memaksakan tiga langkah dengan menghapus penjelasan. Petakan rantai prasyarat, pecah menjadi subbab kecil yang masing-masing mempunyai tujuan, diagnostik, contoh, latihan, dan kriteria PASS. Subbab utama baru diajarkan setelah prasyarat yang diperlukan dikuasai.

Klasifikasi prasyarat:
- **Wajib:** tanpa ini siswa tidak dapat memahami atau menyelesaikan tugas.
- **Perlu lancar:** kemampuan yang harus cukup otomatis agar beban mental tidak berlebihan.
- **Penguat:** representasi/strategi yang membantu.
- **Pengayaan:** tidak menjadi penghalang untuk mempelajari inti.

### E. Gerbang PASS
PASS diberikan pada rancangan materi/indikator penguasaan jika bukti yang disediakan menunjukkan siswa dapat:
1. menyatakan apa yang ditanyakan dan memilih data relevan;
2. menjelaskan ide/representasi utama;
3. menyelesaikan contoh rutin dengan tiga tahap;
4. mempertahankan akurasi dan satuan;
5. menyelesaikan sekurang-kurangnya variasi penting dan menjelaskan alasan.

Materi harus menyediakan remediasi spesifik jika indikator belum tercapai. Jangan menulis bahwa siswa sudah PASS secara empiris tanpa data. Jangan meminta pilot atau pengujian siswa sebagai syarat audit desain.

### F. Riset strategi cepat dan head-to-head
AI auditor wajib melakukan riset eksternal yang relevan dan dapat diverifikasi, serta analisis matematis mandiri. Untuk tiap tipe soal penting:
1. petakan strategi standar dari materi;
2. temukan kandidat alternatif yang benar-benar relevan;
3. pilih soal yang sama dan selesaikan dengan metode setara;
4. bandingkan kebenaran, jumlah keputusan/langkah, beban kognitif perkiraan, kemudahan visual, prasyarat, risiko kesalahan, fleksibilitas, dan kecepatan struktural;
5. buktikan syarat/domain dan sediakan kontra-contoh/batas;
6. putuskan METODE UTAMA, METODE ALTERNATIF, TIPS TAMBAHAN, atau TIDAK DIREKOMENDASIKAN;
7. masukkan metode yang dipilih ke materi dalam tiga langkah cepat setelah PASS.

Jangan mengklaim teknik “paling cepat”, “paling mudah”, atau “paling efektif” secara empiris tanpa studi yang tepat. Perbandingan jumlah operasi/langkah boleh disebut efisiensi struktural, bukan hasil uji waktu. Jika tidak ada alternatif lebih baik, nyatakan demikian.

### G. Arsitektur setiap bab
1. pembukaan sederhana/analogi;
2. tujuan dan gambaran “apa yang akan bisa dilakukan”;
3. Ditanyakan → Diketahui;
4. peta prasyarat dan diagnostik;
5. konsep melalui konkret–representasi–abstrak sesuai kebutuhan;
6. metode dasar tiga langkah;
7. latihan dan kriteria PASS;
8. remediasi jika belum PASS;
9. riset/head-to-head dan metode cepat tiga langkah;
10. batas dan kontra-contoh;
11. latihan transfer dan pemilihan strategi;
12. kunci pembahasan, miskonsepsi, catatan guru, dan referensi.

### H. Standar prompt audit
Semua prompt audit harus:
- mengaudit urutan pedagogis dan keberhasilan tiga langkah, bukan sekadar keberadaan heading;
- memeriksa apakah pertanyaan dipahami sebelum data dipilih;
- menemukan prasyarat tersembunyi dan memecahnya jika diperlukan;
- melakukan riset strategi dan head-to-head pada soal yang sama;
- memeriksa bukti matematis, syarat, kontra-contoh, dan pemeriksaan;
- merevisi materi langsung;
- melaporkan keputusan per strategi dan bukti sumber;
- tidak menjadikan pilot/uji siswa sebagai syarat penerimaan;
- tidak menandai “BELUM DIUJI PADA SISWA” sebagai blocker atau status audit.

### I. Status dan kendali klaim
Gunakan status: DRAF GENERASI; ON PROGRESS; BELUM DIAUDIT; BELUM LULUS; LULUS AUDIT DESAIN. Status PASS dalam materi adalah target penguasaan/gerbang pedagogis, bukan status audit file. Audit desain tetap memerlukan verifikasi sumber, matematika, contoh, latihan, kunci, strategi, dan kejelasan penyajian.

### J. Batch revisi pertama
Revisi desain pertama mencakup SD 1.1 Pecahan Senilai, SD 1.2 Perbandingan dan Pengurutan Pecahan, SD 1.3 Relasi Bentuk Pecahan beserta prompt audit pasangannya. Tiga materi saling menjadi rantai: makna pecahan/prasyarat → pecahan senilai → perbandingan/pengurutan → relasi representasi. Periksa ketergantungan ini dan jangan mengulang penjelasan panjang tanpa alasan.


## 30.22 Audit prompt dan materi acuan regenerasi SD 1.1–1.3 (30 Desember 2026)

### 30.22.1 Urutan audit
Audit dilakukan dengan urutan yang ditetapkan pengguna: **audit prompt terlebih dahulu, lalu audit materi menggunakan prompt yang telah direvisi**. Ketiga prompt diganti menjadi prompt final yang konsisten dengan §30.21; addendum yang bertentangan tidak lagi menjadi instruksi aktif.

### 30.22.2 Pasangan dokumen acuan
| Subbab | Prompt audit acuan | Materi acuan | Status audit desain |
|---|---|---|---|
| SD 1.1 Pecahan Senilai | `materi matematika/sd/prompt-audit/01-prompt-audit-pecahan-senilai.md` | `materi matematika/sd/materi-final/01-pecahan-senilai.md` | BELUM LULUS — audit substantif dan metode dibandingkan; penyelarasan penuh urutan dan aset visual masih terbuka |
| SD 1.2 Perbandingan dan Pengurutan Pecahan | `materi matematika/sd/prompt-audit/02-prompt-audit-perbandingan-pengurutan-pecahan.md` | `materi matematika/sd/materi-final/02-perbandingan-dan-pengurutan-pecahan.md` | BELUM LULUS — audit substantif dan metode dibandingkan; penyelarasan penuh urutan dan aset visual masih terbuka |
| SD 1.3 Relasi Bentuk Pecahan | `materi matematika/sd/prompt-audit/03-prompt-audit-relasi-bentuk-pecahan.md` | `materi matematika/sd/materi-final/03-relasi-bentuk-pecahan.md` | BELUM LULUS — koreksi notasi ×100 diterapkan; penyelarasan penuh urutan dan aset visual masih terbuka |

### 30.22.3 Temuan audit penting
1. Ketiga prompt lama mengandung ketentuan uji siswa/pilot atau status “BELUM DIUJI PADA SISWA”; ketentuan tersebut dihapus dan diganti larangan menjadikan uji siswa sebagai acceptance criterion.
2. Ketiga prompt sekarang mensyaratkan urutan DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR → CEK → PASS → TIGA LANGKAH CEPAT → TRANSFER, pemecahan prasyarat, riset eksternal aktual, analisis matematis mandiri, dan head-to-head pada soal yang sama.
3. Materi 1.1: contoh dan latihan yang tersedia benar secara hitung. Metode batang/area menjadi fondasi; faktor sama menjadi prosedur simbolik; FPB digunakan setelah prasyarat siap; kali silang hanya pemeriksaan tambahan.
4. Materi 1.2: contoh dan latihan yang tersedia benar. Perkalian silang dibatasi pada penyebut positif; aturan pembilang/penyebut sama hanya untuk pecahan positif. Desimal berulang tidak boleh dipakai sebagai bukti eksak setelah pembulatan.
5. Materi 1.3: seluruh nilai contoh/latihan yang tersedia benar, tetapi ditemukan kesalahan notasi konversi: `0,35 × 100% = 35%` dan `0,4 × 100% = 40%`. Karena 100% bernilai 1, rumus konversi harus ditulis `nilai × 100`, lalu hasil diberi simbol persen. Koreksi ini diterapkan pada bentuk yang ditemukan dan dicatat sebagai aturan pemeriksaan menyeluruh.
6. Status “belum diuji pada siswa”, rencana pilot, dan provenance byte mentah bukan lagi blocker audit desain. Tidak ada klaim empiris tentang efektivitas atau waktu.

### 30.22.4 Standar penggunaan untuk regenerasi berikutnya
- Ketiga prompt final menjadi **template wajib** untuk membuat prompt audit subbab SD berikutnya: sesuaikan fokus matematika khusus bab, soal head-to-head, prasyarat, batas domain, dan contoh.
- Ketiga materi menjadi **benchmark struktur pedagogis**, bukan sumber untuk menyalin isi matematika lintas bab. Pertahankan urutan pertanyaan lebih dahulu, data relevan, tiga tahap utama, PASS/remediasi, metode cepat setelah PASS, transfer, dan keputusan strategi.
- Jangan menganggap ketiga materi sudah LULUS AUDIT DESAIN. Statusnya tetap BELUM LULUS sampai konsistensi seluruh contoh/latihan, arsitektur, remediasi, dan aset visual ditutup.
- Tidak ada kewajiban uji siswa, pilot, pengukuran efektivitas, atau provenance raw byte untuk menerima desain.
- Semua regenerasi berikutnya tetap di branch `main`; jangan mengubah HTML sumber, membuat H5P, deploy, atau provision cloud tanpa otorisasi terpisah.

### 30.22.5 Riset pedagogi yang dipakai
IES/WWC, *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades* (2021), Recommendation 1–4, mendukung instruksi sistematis, bahasa matematis yang jelas, representasi konkret/semi-konkret yang dipilih dengan sengaja, dan garis bilangan. Rekomendasi ini menjadi dukungan desain pedagogi, bukan standar cakupan TKA Indonesia: https://ies.ed.gov/ncee/wwc/PracticeGuide/26.

**Kesimpulan:** batch SD 1.1–1.3 telah menghasilkan tiga prompt audit final dan tiga materi audit desain versi 1.0 sebagai rujukan regenerasi. Statusnya adalah benchmark proses/desain yang masih memiliki gap terbuka, bukan materi final yang sudah lulus.


---

## 30.23 Audit lanjutan dan rekonsiliasi SD 1.1–1.3 (30 Desember 2026)

### 30.23.1 Pekerjaan yang diterapkan
Tiga dokumen materi diperbarui pada `main` dengan bagian §17 yang menyelaraskan contoh, pembahasan latihan, remediasi, dan spesifikasi aset visual:
- SD 1.1 Pecahan Senilai: penyelesaian 4 contoh dan 5 latihan dirumuskan ulang dengan Ditanyakan–Diketahui, tiga tahap utama, dan cek.
- SD 1.2 Perbandingan/Pengurutan: penyelesaian 5 contoh dan 5 latihan ditata dengan syarat domain yang relevan, benchmark, penyebut sama, serta pembatasan kali silang.
- SD 1.3 Relasi Bentuk Pecahan: penyelesaian 5 contoh dan 6 latihan ditata dengan Ditanyakan–Diketahui, ketepatan ×100, tanda =/≈, dan batas desimal berulang.
- Ketiga materi kini mempunyai remediasi operasional per indikator dan spesifikasi aset visual yang harus dibuat. Spesifikasi bukan bukti bahwa aset telah tersedia.

### 30.23.2 Riset pedagogi tambahan
IES/WWC (2021), *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades*, Recommendation 4, dibaca kembali. Panduan menyarankan penggunaan garis bilangan dan benchmark 0, 1/2, 1 untuk membangun pemahaman magnitude pecahan. Panel juga memperingatkan bahwa kali silang tidak membantu pemahaman pecahan yang bermakna dan tidak seharusnya menjadi strategi selama intervensi. Ini panduan pedagogi intervensi, bukan larangan normatif TKA. Sumber: https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/WWC2021006-Math-PG.pdf.

### 30.23.3 Status dan batas klaim
| Subbab | Status | Yang sudah diterapkan | Gap aktif |
|---|---|---|---|
| SD 1.1 | BELUM LULUS | Audit matematika contoh/latihan, pembahasan Ditanyakan–Diketahui, remediasi, spesifikasi visual | Belum menyunting seluruh badan utama agar setiap butir menampilkan label urutan secara langsung; aset visual belum dibuat |
| SD 1.2 | BELUM LULUS | Audit matematika contoh/latihan, batas domain, benchmark, remediasi, spesifikasi visual | Penyelarasan langsung badan utama dan aset visual belum selesai |
| SD 1.3 | BELUM LULUS | Audit nilai, koreksi notasi konversi, eksak vs pendekatan, remediasi, spesifikasi visual | Penyelarasan langsung badan utama dan aset visual belum selesai |
| Tiga prompt audit | SUDAH DIREVISI | Urutan pedagogis, riset, head-to-head, no pilot, revisi langsung | Fetch ulang final tetap dilakukan sebagai verifikasi berpasangan |

### 30.23.4 Catatan rekonsiliasi status historis
Status pada bagian lama seperti §10, §14, §15, atau tabel audit terdahulu merupakan rekaman versi sebelumnya. Status aktif ditentukan oleh bagian audit terbaru dalam tiap materi dan tabel §30.23.3. Label provenance mentah atau uji siswa tidak boleh dihidupkan kembali sebagai blocker. Sebaliknya, jangan menganggap penambahan §17 otomatis menutup kebutuhan penyuntingan langsung badan utama atau pembuatan aset visual.

### 30.23.5 Batas pekerjaan yang belum dilakukan
Belum ada aset gambar final, H5P, perubahan HTML sumber, deployment, cloud provisioning, atau branch baru. Ketiga materi tetap **BELUM LULUS** sampai urutan benar-benar konsisten di badan utama dan seluruh stimulus yang diperlukan tersedia serta diperiksa.


---

## 30.24 Audit progres berikutnya: penerapan langsung dan aset SVG (30 Desember 2026)

### 30.24.1 Penyuntingan langsung pada contoh utama
Label **DITANYAKAN**, **DIKETAHUI**, dan **TIGA LANGKAH DASAR** kini telah disisipkan langsung pada:
- SD 1.1: keempat contoh utama;
- SD 1.2: kelima contoh utama;
- SD 1.3: kelima contoh utama.
Bagian §17 tetap memuat rekonsiliasi lengkap latihan dan remediasi. Penyelarasan format setiap soal latihan pada badan utama masih perlu ditinjau; jangan menganggap penyisipan pada contoh utama menutup seluruh kebutuhan editorial.

### 30.24.2 Aset SVG dibuat pada main
| Aset | File | Isi |
|---|---|---|
| SD 1.1 | `materi matematika/sd/aset-visual/01-pecahan-senilai.svg` | Batang 3/4 dan 6/8 dengan panjang keseluruhan sama; titik pecahan pada garis bilangan |
| SD 1.2 | `materi matematika/sd/aset-visual/02-perbandingan-pecahan.svg` | Batang 2/5 dan 2/7; garis bilangan benchmark 1/2 untuk 3/8 dan 5/9 |
| SD 1.3 | `materi matematika/sd/aset-visual/03-relasi-bentuk-pecahan.svg` | Petak 10×10 dengan 25 dari 100 kotak diarsir; ringkasan nilai tempat |

Ketiga file dibuat pada branch main dan ditautkan dari materi masing-masing. Sumber SVG diperiksa secara tekstual. **Belum dilakukan pemeriksaan rendering lintas perangkat/browser**, sehingga status aset adalah dibuat dan terhubung, tetapi verifikasi visual final masih terbuka.

### 30.24.3 Koreksi tambahan dan status aktif
- Contoh 3/8 dibandingkan 5/9 pada SD 1.2 diperjelas: 5/9>1/2 karena 5/9+5/9=10/9>1. Penjelasan 4,5/9 yang dapat mengaburkan model bagian diskret tidak lagi dipakai pada contoh utama.
- SD 1.3 menggunakan bentuk konversi desimal ke persen: kalikan nilai dengan 100, kemudian tulis simbol %. Perkalian dengan 100% tidak digunakan sebagai prosedur konversi.
- Ketiga materi masih **ON PROGRESS / BELUM LULUS AUDIT DESAIN** sampai semua latihan pada badan utama konsisten, aset dirender dan diperiksa, dan pemeriksaan akhir selesai.

### 30.24.4 Pemeriksaan akhir yang masih diperlukan
1. Render ketiga SVG dan periksa proporsi, teks, keterbacaan, jumlah kotak, serta posisi titik.
2. Periksa seluruh latihan/opsi/kunci di badan utama; pastikan Ditanyakan–Diketahui terlihat sebelum solusi, bukan hanya pada lampiran rekonsiliasi.
3. Jalankan pemeriksaan lintas-file untuk notasi, status historis, referensi, dan tautan aset.
4. Fetch ulang seluruh tujuh dokumen dan tiga aset dari main sebelum memberi keputusan akhir.

Tidak ada uji siswa/pilot sebagai gerbang. Tidak ada perubahan HTML sumber, H5P, deployment, cloud provisioning, atau branch tambahan.


---

## 30.25 — Revisi substansi dan pengembalian nada pedagogis SD 1.1–1.3 (30 Desember 2026)

### 30.25.1 Arah koreksi
Pengguna mengarahkan agar pekerjaan tidak mengutamakan visual, melainkan kualitas materi dan prompt. Fokus audit dikembalikan ke acuan utama §30.21 dan janji editorial: **Pahami dahulu. Selesaikan dengan sederhana.** Label DITANYAKAN, DIKETAHUI, dan TIGA LANGKAH DASAR tidak boleh menjadi pengganti pemahaman, alasan, dan penjelasan konsep.

### 30.25.2 Prompt audit
Ketiga prompt audit SD 1.1–1.3 diperbarui dengan kendali mutu bahasa dan pengalaman belajar:
- bahasa siswa harus konkret, pendek, hangat, dan sesuai usia;
- konsep dan makna harus mendahului aturan/rumus;
- label membaca soal menjadi alat bantu, bukan tujuan belajar;
- bahasa audit/riset dipisahkan dari narasi siswa;
- pengulangan antarbagian harus dihapus/diintegrasikan;
- auditor wajib membaca alur siswa sebagai bahan ajar utuh, bukan hanya memeriksa heading dan checklist.

### 30.25.3 Revisi badan utama materi
Ketiga materi ditulis ulang menjadi satu alur ajar yang lebih utuh. Lapisan addendum dan versi revisi lama yang saling mengulang tidak lagi berada di badan file aktif.
- **SD 1.1 Pecahan Senilai:** makna pecahan → kesetaraan melalui pita → pembentukan pecahan senilai → penyederhanaan → contoh → latihan → remediasi → PASS → strategi lanjutan → transfer.
- **SD 1.2 Perbandingan dan Pengurutan Pecahan:** makna ukuran bagian → penyebut/pembilang sama → pecahan acuan → penyebut sama → contoh → latihan → remediasi → PASS → perkalian silang sebagai alternatif lanjutan → transfer.
- **SD 1.3 Relasi Bentuk Pecahan:** hubungan pecahan/desimal/persen → nilai tempat dan per seratus → konversi dua arah → eksak vs pendekatan → contoh → latihan → remediasi → PASS → pilihan cara → transfer.

### 30.25.4 Koreksi mutu dan batas klaim
- Contoh dan kunci pada ketiga materi diperiksa ulang secara aritmetis pada versi revisi.
- Perkalian silang tetap bukan fondasi konsep pecahan.
- Pembilang sama hanya digunakan sebagai aturan perbandingan untuk pecahan positif.
- Konversi desimal ke persen menggunakan nilai ×100, kemudian menulis simbol persen.
- Desimal berulang dibedakan dari pembulatan dengan tanda = dan ≈.
- Head-to-head disajikan sebagai perbandingan matematis/struktural, bukan klaim kecepatan atau efektivitas empiris.
- Catatan guru/audit dipisahkan dari bahasa utama untuk siswa.

### 30.25.5 Status dan batas pekerjaan
| Komponen | Status | Catatan |
|---|---|---|
| Prompt audit SD 1.1–1.3 | DIREVISI | Kendali editorial ditambahkan; perlu ditinjau manual pengguna. |
| Materi SD 1.1 | ON PROGRESS | Badan utama ditulis ulang; menunggu audit manual dan pemeriksaan akhir sumber. |
| Materi SD 1.2 | ON PROGRESS | Badan utama ditulis ulang; menunggu audit manual dan pemeriksaan akhir sumber. |
| Materi SD 1.3 | ON PROGRESS | Badan utama ditulis ulang; menunggu audit manual dan pemeriksaan akhir sumber. |
| Audit visual/SVG | DITUNDA | Bukan fokus sesi ini; aset yang sudah ada tidak menjadi dasar keputusan kualitas materi. |
| HTML sumber, H5P, deployment, cloud, branch tambahan | TIDAK DIUBAH | Tidak dilakukan pada sesi ini. |

**Catatan penerimaan:** pengguna akan melakukan audit manual pada satu bab dan satu prompt yang dipilih secara acak. Karena itu, ketiga pasangan tetap ON PROGRESS dan tidak boleh diberi status LULUS AUDIT DESAIN sebelum review manual serta penutupan gap substantif.



---

## 30.26 — Audit sumber pedagogi, strategi, dan rekonsiliasi CP SD 1.1–1.3 (30 Desember 2026)

### 30.26.1 Sumber normatif TKA dan CP

- Kerangka TKA Matematika SD/MI yang aktif pada halaman Pusmendik mencantumkan secara eksplisit: pecahan senilai menggunakan gambar dan simbol; perbandingan dan pengurutan pecahan; serta relasi pecahan sederhana, desimal, dan persen. Perka BSKAP 047/H/AN/2025, matriks SD hlm. 13, menguatkan cakupan yang sama. Sumber: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/ dan https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf.
- Keputusan Kepala BSKAP 046/H/KR/2025 tentang CP Matematika membedakan kedalaman fase. Fase B (umumnya kelas III–IV) memuat pecahan senilai, intuisi pecahan/desimal, pecahan sebagai desimal/persen, perbandingan pecahan berpembilang satu, serta pecahan berpenyebut sama. Fase C (umumnya kelas V–VI) memperluas ke berbagai pecahan termasuk campuran, operasi pecahan, perubahan berbagai bentuk, dan pengurutan desimal satu angka di belakang koma. CP dipakai untuk urutan/prasyarat, bukan sebagai batas maksimum TKA. Sumber salinan keputusan: https://www.usmart.id/assets/upload_file/CP%202025%20Keputusan%20Kepala%20BSKAP%20No%20046%20H%20KR%202025.pdf.
- Catatan pemetaan: 1.1 dan 1.3 memiliki pijakan fase B yang eksplisit. Materi 1.2 saat ini mengajarkan pecahan berbeda penyebut dan pengurutan lebih luas sebagai pengembangan fase C; bagian ini harus diberi penjenjangan yang jelas agar siswa tidak menganggap seluruh teknik sebagai prasyarat awal fase B. Ini bukan alasan menghapusnya dari persiapan TKA karena kerangka TKA mencantumkan perbandingan/pengurutan pecahan tanpa batasan numerik yang lebih rinci pada matriks tersebut.

### 30.26.2 Riset pedagogi yang benar-benar diperiksa

1. Fuchs dkk., IES/What Works Clearinghouse, *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades* (Maret 2021; WWC 2021006). Dibaca bagian Recommendation 1–4, terutama representasi (hlm. 21–28) dan garis bilangan (hlm. 29–39). Rekomendasi 4, hlm. 35, secara khusus menyarankan benchmark 0, 1/2, dan 1 untuk menilai magnitudo pecahan; hlm. 39 menyatakan perkalian silang tidak membantu pemahaman bermakna dan tidak seharusnya menjadi strategi selama intervensi. Ruang lingkupnya intervensi K–6 di AS, bukan regulasi kurikulum Indonesia. Tautan: https://ies.ed.gov/ncee/wwc/PracticeGuide/26 dan https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/WWC2021006-Math-PG.pdf.
2. Education Endowment Foundation, *Improving Mathematics in Key Stages 2 and 3* (pembaruan November 2022). Dibaca ringkasan rekomendasi hlm. 6, Recommendation 2–4 hlm. 10–17. Panduan menekankan representasi yang dipilih dengan tujuan, perbandingan beberapa pendekatan, worked examples, pengaitan konsep-prosedur, dan pemilihan strategi secara sadar. Ruang lingkupnya Inggris KS2–KS3 dan dipakai sebagai prinsip desain, bukan ketentuan TKA Indonesia. Tautan: https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/Maths-ks-2-3 dan https://d2tic4wvo1iusb.cloudfront.net/eef-guidance-reports/maths-ks-2-3/EEF-Improving-Mathematics-in-Key-Stages-2-and-3-2022-Update.pdf.
3. Tidak ada sumber yang diklaim membuktikan bahwa metode tertentu lebih cepat bagi seluruh siswa Les Cadas. Head-to-head dalam materi adalah analisis matematis/struktural, bukan eksperimen waktu atau klaim efektivitas empiris.

### 30.26.3 Keputusan strategi setelah telaah

- SD 1.1: model area/pita menjadi pengantar makna; faktor pengali sama menjadi metode utama; FPB menjadi cara ringkas setelah siswa menguasai faktor; hasil kali silang bukan alat utama memahami kesetaraan pecahan.
- SD 1.2: benchmark dan garis bilangan menjadi pusat penalaran; penyebut sama menjadi alternatif yang dapat ditelusuri; perkalian silang hanya alternatif simbolik setelah PASS, bukan metode utama atau remediasi. Prompt audit 1.2 dan materi 1.2 telah diperbarui agar membedakan penggunaan kelas umum setelah konsep dipahami dari konteks intervensi K–6 yang secara eksplisit tidak menganjurkan perkalian silang.
- SD 1.3: makna per seratus dan nilai tempat mendahului prosedur; penyebut 10/100 dan pembagian dibandingkan berdasarkan bentuk bilangan; desimal berulang dibedakan dari pendekatan.

### 30.26.4 Status aktif dan gap

| Komponen | Status | Pekerjaan aktif/gap |
|---|---|---|
| Materi SD 1.1 | ON PROGRESS / BELUM LULUS | Telaah sumber dan pemetaan pedagogi diperjelas; audit semua butir dan konsistensi jenjang fase masih perlu diselesaikan. |
| Materi SD 1.2 | ON PROGRESS / BELUM LULUS | Batas strategi kali silang diperbaiki; perlu pemetaan fase/prasyarat yang lebih jelas dan audit semua butir. |
| Materi SD 1.3 | ON PROGRESS / BELUM LULUS | Telaah sumber diperjelas; audit seluruh butir dan urutan nilai tempat masih perlu diselesaikan. |
| Prompt audit 1.2 | DIREVISI | Larangan menggunakan kali silang sebagai remediasi ditambahkan dengan konteks sumber WWC. |
| Prompt audit 1.1 dan 1.3 | DIREVISI | Kendali editorial dan standar audit tetap berlaku; belum ditinjau manual oleh pengguna. |
| Visual/SVG | DITUNDA | Tidak menjadi fokus sesi; jangan mengklaim verifikasi rendering visual telah selesai. |

### 30.26.5 Batas klaim dan langkah berikutnya

Audit sumber dan telaah pedagogi ini tidak otomatis meluluskan materi. Pemeriksaan contoh/latihan yang dicatat sebelumnya harus dibedakan dari verifikasi item-level formal atas setiap soal, seluruh opsi, kunci, alasan, dan stimulus. Tidak ada uji siswa/pilot sebagai gerbang. Tidak ada perubahan HTML sumber, H5P, deployment, cloud provisioning, atau branch selain main. Tahap berikutnya adalah audit item-level penuh, penjenjangan prasyarat fase B/C, pemeriksaan editorial final, dan fetch ulang seluruh file terkait dari main.


## 30.27 Finalisasi batch SD 1.1–1.3 — 30 Desember 2026

### Keputusan
Ketiga materi pecahan dan ketiga prompt audit telah diselaraskan dengan §30.21 dan §30.26, kemudian diverifikasi terhadap isi aktual pada branch `main`. Status audit desain ketiga materi: **LULUS AUDIT DESAIN**. Status ini menyatakan naskah dan desain pembelajaran memenuhi kriteria dokumen; bukan klaim efektivitas empiris atau hasil uji siswa.

### Verifikasi item-level
| Materi | Contoh | Latihan | Total butir | Hasil |
|---|---:|---:|---:|---|
| 1.1 Pecahan Senilai | 4 | 6 | 10 | 10/10 konsisten |
| 1.2 Perbandingan dan Pengurutan Pecahan | 5 | 6 | 11 | 11/11 konsisten |
| 1.3 Relasi Bentuk Pecahan | 5 | 7 | 12 | 12/12 konsisten |

Semua butir merupakan respons terbuka; tidak ada opsi pilihan ganda. Kunci dan alasan hitung yang tercantum diperiksa ulang. Tidak ditemukan kesalahan hitung/kunci pada item yang tercantum.

### Acuan dan penjenjangan
- Kerangka TKA SD/MI dan Perka BSKAP 047/H/AN/2025, matriks SD hlm. 13, secara eksplisit memuat pecahan senilai dengan gambar/simbol, perbandingan/pengurutan pecahan, serta relasi pecahan sederhana–desimal–persen. Sumber: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/ dan https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf.
- CP BSKAP 046/H/KR/2025 dipakai untuk penjenjangan, bukan sebagai batas maksimum TKA: Fase B menekankan pecahan senilai, intuisi pecahan/desimal, relasi desimal/persen, perbandingan pecahan berpembilang satu dan berpenyebut sama; Fase C memperluas perbandingan berbagai pecahan termasuk campuran dan konversi bentuk. Sumber: https://www.usmart.id/assets/upload_file/CP%202025%20Keputusan%20Kepala%20BSKAP%20No%20046%20H%20KR%202025.pdf.
- WWC/IES (2021) dan EEF (pembaruan 2022) dipakai sebagai dukungan desain pedagogi dengan batas konteks yang sudah dicatat pada §30.26; bukan standar normatif TKA.
- Urutan ketiga materi konsisten dengan DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR → CEK → PASS → TIGA LANGKAH CEPAT → TRANSFER. PASS adalah kriteria penguasaan yang dirancang, bukan hasil pengujian siswa.

### Status file
| File | Status |
|---|---|
| SD 1.1 Pecahan Senilai | LULUS AUDIT DESAIN |
| SD 1.2 Perbandingan dan Pengurutan Pecahan | LULUS AUDIT DESAIN |
| SD 1.3 Relasi Bentuk Pecahan | LULUS AUDIT DESAIN |
| Prompt audit 1.1, 1.2, 1.3 | FINAL — diterapkan dan diselaraskan |

Visual/SVG, H5P, dan produksi LMS tetap di luar cakupan finalisasi naskah dan ditunda sesuai keputusan pengguna. Tidak ada HTML sumber yang diubah, branch baru dibuat, deployment, atau cloud provisioning. Tidak ada gap desain kritis tersisa pada tiga naskah pecahan. Batch ditutup pada level audit desain dokumen.


---

## 30.28 Rekonsiliasi status historis dan indeks status aktif SD — 30 Desember 2026

### 30.28.1 Mengapa dokumen sebelumnya masih menampilkan status belum final
Dokumen acuan ini berkembang melalui beberapa batch. §30.9 dan §30.22–§30.26 memuat snapshot status pada tanggal/keadaan pekerjaan sebelumnya. Snapshot tersebut benar sebagai catatan sejarah pada saat ditulis, tetapi tidak otomatis berubah ketika file materi kemudian diperbarui. §30.27 merupakan keputusan finalisasi terbaru untuk SD 1.1–1.3. Karena itu, status lama pada tabel historis tidak boleh dibaca sebagai status aktif hari ini.

### 30.28.2 Indeks status aktif yang berlaku
| Area | Status aktif per 30 Desember 2026 | Catatan |
|---|---|---|
| SD 1.1 Pecahan Senilai | **LULUS AUDIT DESAIN** | Pedagogi dan struktur diterima; verifikasi presisi matematika tetap menjadi tanggung jawab audit internal, bukan beban pengguna. |
| SD 1.2 Perbandingan dan Pengurutan Pecahan | **LULUS AUDIT DESAIN** | Penjenjangan Fase B/C dan pembatasan strategi kali silang dicatat pada materi. |
| SD 1.3 Relasi Bentuk Pecahan | **LULUS AUDIT DESAIN** | Konversi, nilai tempat, desimal berulang, dan pembulatan tercakup. |
| Prompt audit SD 1.1–1.3 | **FINAL** | Prompt sudah diterapkan pada materi pasangannya; tidak perlu mengulang batch yang sama. |
| SD 1.4 Operasi Bilangan Cacah | **BELUM DIFINALKAN** | Di luar batch ini. |
| SD 1.5 Operasi Bilangan Pecahan | **BELUM DIFINALKAN** | Perlu audit cakupan inti: tambah/kurang pecahan; kali/bagi pecahan dengan bilangan asli. Operasi pecahan × pecahan dan pecahan ÷ pecahan harus dipisahkan sebagai pengayaan jika dipertahankan, bukan contoh inti eksplisit tanpa dasar tambahan. |
| SD 1.6 KPK, FPB, dan Faktor | **BELUM DIFINALKAN** | Di luar batch ini. |
| SD 2.1–2.7 dan SD 3.1–3.2 | **BELUM DIFINALKAN** | Temuan baseline §4 masih menjadi daftar audit; belum ada keputusan final per subbab. |
| Materi SMP | **BELUM DIFINALKAN** | Status global IN_REVIEW/NOT STARTED berlaku untuk cakupan SMP yang belum ditangani. |
| H5P, integrasi LMS, produksi | **BELUM DIMULAI / MENUNGGU OTORISASI** | Bukan blocker untuk finalisasi naskah SD 1.1–1.3. |

### 30.28.3 Rekonsiliasi tabel dan status serupa
- **§4 tabel cakupan SD:** kolom “status” adalah status baseline saat audit awal. Baris 1.1–1.3 telah ditindaklanjuti dan lulus audit desain menurut §30.27. Baris 1.5 dan subbab lainnya belum otomatis selesai.
- **§30.9 tabel status otoritatif:** pernyataan “materi hasil revisi SD IN_REVIEW” berlaku untuk keseluruhan kumpulan materi SD, bukan pembatalan status final tiga subbab yang sudah selesai. Entri “materi bab SD 1.1–1.6 belum lulus” adalah snapshot lama dan untuk 1.1–1.3 telah digantikan oleh §30.27.
- **§30.22.2–§30.22.4:** tabel BELUM LULUS dan kesimpulan benchmark proses merupakan snapshot sebelum revisi badan utama, penjenjangan fase, dan penutupan batch. Untuk status 1.1–1.3, gunakan §30.27.
- **§30.23.3–§30.23.5:** status BELUM LULUS dan gap penyuntingan badan utama adalah snapshot sebelum penulisan ulang. Untuk status 1.1–1.3, gunakan §30.27.
- **§30.24.3–§30.24.4:** kebutuhan render SVG dan pemeriksaan akhir visual tetap merupakan status visual yang ditunda, bukan status pedagogi/naskah. Visual tidak boleh dicampur dengan kelulusan desain materi.
- **§30.25.5 dan §30.26.4–§30.26.5:** status ON PROGRESS adalah snapshot sebelum finalisasi. Pernyataan bahwa pengguna harus memeriksa satu bab/prompt sebelum status lulus tidak lagi berlaku sebagai syarat status dokumen; pengguna telah menyampaikan penerimaan pedagogis untuk materi dan prompt. Presisi hitungan tetap tanggung jawab pemeriksaan internal.

### 30.28.4 Pemisahan dimensi penerimaan
Mulai bagian ini, jangan gabungkan semua pekerjaan ke satu status “final/belum final”. Laporkan secara terpisah:
1. **Pedagogi dan editorial:** diterima pengguna atau perlu revisi.
2. **Matematika dan kunci:** hasil verifikasi internal; jangan menganggap pengguna telah memeriksa presisi hitungan.
3. **Cakupan kurikulum:** selaras, parsial, atau belum diaudit terhadap kerangka aktif.
4. **Visual/aset:** dibuat, dirender, diverifikasi, atau ditunda.
5. **Produksi H5P/LMS:** belum dimulai atau menunggu otorisasi.

Penerimaan pedagogi oleh pengguna bukan pengganti pemeriksaan matematika. Sebaliknya, visual/H5P yang belum diproduksi bukan alasan menahan status final pedagogi dan desain naskah yang sudah diterima. Untuk batch SD 1.1–1.3, status desain tetap LULUS AUDIT DESAIN; jangan membuka ulang status tersebut kecuali ditemukan kesalahan substantif baru.

---

## 30.29 Finalisasi batch SD 1.4–1.6 dan pembaruan indeks aktif — 30 Desember 2026

### 30.29.1 Keputusan status
Dokumen materi SD 1.4, 1.5, dan 1.6 telah dirapikan menjadi satu naskah aktif per bab. Addendum revisi lama yang berulang dan saling membawa status DRAF/PARTIAL tidak lagi berada di badan dokumen materi aktif. Riwayat keputusan tetap tercatat dalam dokumen induk ini.

| Materi | File final mandiri | Status desain | Audit matematika internal |
|---|---|---|---|
| SD 1.4 Operasi Bilangan Cacah | `sd/materi-final/04-operasi-bilangan-cacah.md` | **LULUS AUDIT DESAIN** | 5 contoh + 7 latihan/kunci diperiksa |
| SD 1.5 Operasi Bilangan Pecahan | `sd/materi-final/05-operasi-bilangan-pecahan.md` | **LULUS AUDIT DESAIN** | 5 contoh + 20 latihan/kunci diperiksa |
| SD 1.6 KPK, FPB, dan Faktor | `sd/materi-final/06-kpk-fpb-dan-faktor.md` | **LULUS AUDIT DESAIN** | 5 contoh + 12 latihan/kunci diperiksa |

Tidak ditemukan kesalahan hitung/kunci pada butir yang tercantum dalam versi final yang diperiksa. Status ini adalah kelulusan desain naskah dan verifikasi matematika internal, bukan bukti efektivitas empiris atau hasil uji siswa.

### 30.29.2 Batas khusus SD 1.5
Batas §4.1 tetap mengikat dan tidak berubah:
- inti: penjumlahan pecahan;
- inti: pengurangan pecahan;
- inti: pecahan dikali bilangan asli;
- inti: pecahan dibagi bilangan asli positif.
- pecahan × pecahan dan pecahan ÷ pecahan bukan contoh inti eksplisit; bila kelak digunakan, harus ditempatkan sebagai pengayaan terpisah.

### 30.29.3 Rekonsiliasi status historis
- Status DRAF/PARTIAL/ON PROGRESS dalam badan lama ketiga file merupakan snapshot revisi terdahulu dan telah digantikan oleh naskah aktif versi 1.0.
- §4 tetap merupakan tabel audit baseline; bukan indeks status aktif.
- §30.28.2 merupakan indeks aktif sebelum penutupan batch ini. Untuk SD 1.4–1.6, pembaruan pada §30.29 ini yang berlaku.
- Status SD 1.1–1.3 tetap **LULUS AUDIT DESAIN** sesuai §30.27; tidak dibuka ulang.
- Jangan mencampur kelulusan desain naskah dengan status visual, H5P, atau produksi LMS.

### 30.29.4 Indeks status SD terkini
| Materi | Status desain aktif | Catatan |
|---|---|---|
| SD 1.1 Pecahan Senilai | **LULUS AUDIT DESAIN** | §30.27; tidak dibuka ulang tanpa kesalahan substantif baru |
| SD 1.2 Perbandingan dan Pengurutan Pecahan | **LULUS AUDIT DESAIN** | §30.27; tidak dibuka ulang tanpa kesalahan substantif baru |
| SD 1.3 Relasi Bentuk Pecahan | **LULUS AUDIT DESAIN** | §30.27; tidak dibuka ulang tanpa kesalahan substantif baru |
| SD 1.4 Operasi Bilangan Cacah | **LULUS AUDIT DESAIN** | §30.29 |
| SD 1.5 Operasi Bilangan Pecahan | **LULUS AUDIT DESAIN** | §30.29; batas kompetensi §4.1 dipertahankan |
| SD 1.6 KPK, FPB, dan Faktor | **LULUS AUDIT DESAIN** | §30.29 |
| SD 2.1–2.7 dan SD 3.1–3.2 | **BELUM DIFINALKAN** | Menunggu batch audit masing-masing |
| Materi SMP | **BELUM DIFINALKAN** | Menunggu audit cakupan dan naskah per subbab |
| Visual/aset SD 1.1–1.3 | **DITUNDA / BELUM VERIFIKASI RENDER** | Tidak menjadi blocker desain naskah |
| H5P dan produksi LMS | **BELUM DIMULAI / MENUNGGU OTORISASI** | Tidak dilakukan pada batch ini |

### 30.29.5 Batas dan provenance
- Ketiga file aktif telah disunting dan diverifikasi ulang pada branch `main`.
- HTML sumber tidak diubah. Kesamaan salinan teks internal dengan HTML mentah/orisinal belum disertifikasi; klaim provenance mentah tidak dibuat.
- Tidak ada uji siswa/pilot; karena itu tidak ada klaim peningkatan hasil belajar, waktu tercepat, atau efektivitas.
- Tidak ada H5P, deployment, cloud provisioning, atau branch tambahan.


---

## 30.30 Finalisasi batch SD 2.1–2.7 dan penyelarasan prompt audit — 30 Desember 2026

### 30.30.1 Keputusan dan status aktif
Tujuh materi SD 2.1–2.7 telah dibaca ulang bersama acuan utama, naskah materi sebelumnya, dan prompt audit per bab. Materi ditulis ulang menjadi satu naskah aktif per subbab; prompt audit lama diperbarui agar selaras dengan §30.12 dan standar Three-Step Solutive Learning §30.21.

| Subbab | Dokumen materi final | Prompt audit | Contoh kerja | Latihan + kunci | Status |
|---|---|---|---:|---:|---|
| 2.1 Bangun Datar | sd/materi-final/07-bangun-datar.md | sd/prompt-audit/07-prompt-audit-bangun-datar.md | 5 | 12 | **LULUS AUDIT DESAIN** |
| 2.2 Bangun Ruang dan Visualisasi | sd/materi-final/08-bangun-ruang-dan-visualisasi.md | sd/prompt-audit/08-prompt-audit-bangun-ruang-dan-visualisasi.md | 4 | 12 | **LULUS AUDIT DESAIN** |
| 2.3 Satuan Panjang | sd/materi-final/09-satuan-panjang.md | sd/prompt-audit/09-prompt-audit-satuan-panjang.md | 5 | 12 | **LULUS AUDIT DESAIN** |
| 2.4 Satuan Volume dan Berat | sd/materi-final/10-satuan-volume-dan-berat.md | sd/prompt-audit/10-prompt-audit-satuan-volume-dan-berat.md | 6 | 14 | **LULUS AUDIT DESAIN** |
| 2.5 Waktu dan Kecepatan | sd/materi-final/11-waktu-dan-kecepatan.md | sd/prompt-audit/11-prompt-audit-waktu-dan-kecepatan.md | 5 | 14 | **LULUS AUDIT DESAIN** |
| 2.6 Keliling, Luas, dan Volume | sd/materi-final/12-keliling-luas-dan-volume.md | sd/prompt-audit/12-prompt-audit-keliling-luas-dan-volume.md | 6 | 14 | **LULUS AUDIT DESAIN** |
| 2.7 Sudut dan Penaksiran | sd/materi-final/13-sudut-dan-penaksiran.md | sd/prompt-audit/13-prompt-audit-sudut-dan-penaksiran.md | 5 | 14 | **LULUS AUDIT DESAIN** |

Total: **36 contoh kerja dan 92 latihan beserta kunci** diperiksa ulang secara matematis. Seluruh soal latihan adalah simulasi Les Cadas, bukan soal resmi TKA. Tidak ditemukan kesalahan hitung/kunci pada butir yang tercantum dalam versi final yang diverifikasi.

### 30.30.2 Riset dan hierarki sumber
Riset cakupan dilakukan dengan membedakan fungsi sumber:

1. **Norma TKA:** portal resmi Pusmendik, Kerangka TKA Matematika SD/MI, elemen Geometri dan Pengukuran; serta Perka BSKAP 047/H/AN/2025. Matriks yang diperiksa memuat bentuk bangun datar; konstruksi/visualisasi kubus, balok, dan gabungannya dari depan, atas, samping; satuan panjang, volume, dan berat; waktu dan kecepatan; keliling/luas; volume kubus/balok/gabungan; besar sudut dan penaksiran ukuran.
2. **CP/urutan fase:** Kepka BSKAP 046/H/KR/2025 dan Panduan Mata Pelajaran Matematika Fase A–F (2025). Fase B memberi konteks ciri dan komposisi/dekomposisi bangun serta fondasi pengukuran; Fase C memberi konteks konstruksi/visualisasi kubus-balok, keliling/luas, durasi, dan sudut. CP digunakan untuk urutan/prasyarat, bukan untuk membuat batas maksimum TKA.
3. **Pedagogi:** IES/What Works Clearinghouse (2021), *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades*, Recommendation 1–3 (instruksi sistematis, bahasa matematika, representasi konkret/semi-konkret); dan Education Endowment Foundation (2022 update), *Improving Mathematics in Key Stages 2 and 3*, Recommendation 2–4 (representasi bertujuan, strategi pemecahan masalah/worked examples, koneksi konsep-prosedur). Kedua sumber merupakan dukungan desain pedagogi, bukan norma TKA Indonesia.

Tautan sumber:
- https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
- https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
- https://ies.ed.gov/ncee/wwc/PracticeGuide/26
- https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/Maths-ks-2-3

### 30.30.3 Keputusan substantif per subbab
- **2.1:** klasifikasi segitiga menurut sisi dipisahkan dari klasifikasi menurut sudut; keluarga segiempat ditata secara inklusif; persegi diposisikan sebagai kasus khusus persegi panjang dan belah ketupat; konvensi trapesium dinyatakan agar soal tidak ambigu.
- **2.2:** fokus dialihkan dari hafalan unsur bangun ruang ke konstruksi/dekomposisi dan tiga tampak. Denah tinggi lengkap dihitung dengan menjumlahkan semua tumpukan; tampak depan/samping dibentuk dengan mengambil tinggi maksimum sepanjang arah pandang. Informasi parsial tidak dipaksa menghasilkan satu susunan tunggal.
- **2.3:** urutan satuan ditata berdasarkan nilai dari kecil ke besar: mm → cm → dm → m → dam → hm → km. Tangga satuan dijelaskan sebagai faktor konversi; arah dan kewajaran hasil diperiksa.
- **2.4:** daftar satuan volume/kapasitas dan berat dilengkapi sesuai matriks TKA. Volume, kapasitas, dan massa dibedakan; 1 L tidak disamakan dengan 1 kg untuk semua zat. Hubungan 1 cm³=1 mL, 1 dm³=1 L, dan 1 m³=1.000 L dinyatakan secara tepat.
- **2.5:** durasi dipisahkan dari waktu kejadian; kalender tidak disederhanakan menjadi 30 hari per bulan; waktu lintas tengah malam diberi tanggal; kecepatan rata-rata dihitung dari total jarak dibagi total waktu yang didefinisikan.
- **2.6:** inti TKA dipertahankan pada keliling/luas segitiga, segiempat, segi banyak dan volume kubus, balok, gabungan. Luas permukaan serta bangun ruang lain tidak dijadikan kompetensi inti bab ini. Keliling luar, tinggi segitiga tegak lurus, dekomposisi/komplemen, satuan kuadrat/kubik, dan irisan volume diperjelas.
- **2.7:** sudut didefinisikan sebagai bukaan; pembacaan busur harus dimulai dari skala nol yang berimpit dengan kaki awal; estimasi harus menyebut pembanding dan tidak menuntut presisi dari gambar tak berskala.

### 30.30.4 Penerapan standar pedagogis §30.21
Seluruh tujuh materi kini memuat:
- urutan **DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR → GERBANG PASS → TIGA LANGKAH CEPAT → TRANSFER**;
- kriteria PASS sebagai target penguasaan desain, bukan klaim hasil empiris;
- head-to-head strategi pada soal yang sama, dengan keputusan metode utama/alternatif berdasarkan validitas dan efisiensi struktural, bukan klaim waktu tercepat;
- contoh kerja dengan alasan, jawaban antara, satuan/interpretasi, dan pemeriksaan;
- miskonsepsi, diagnostik, remediasi, batas kompleksitas, kisi-kisi, dan kartu audit 12 komponen.

Prompt audit 2.1–2.7 diperbarui untuk meminta delapan pertanyaan audit, kartu 12 komponen, riset strategi, head-to-head, dan penerapan Three-Step. Ketentuan lama yang bertentangan dengan §30.12.4—seperti menjadikan uji siswa/pilot sebagai syarat atau meminta peta provenance HTML—dihapus dari prompt aktif. Tidak ada klaim empiris efektivitas atau kecepatan.

### 30.30.5 Status aset dan produksi
- Stimulus tabel/kisi/uraian yang dipakai oleh contoh dan latihan tersedia langsung di dokumen materi dan menjadi dasar jawaban yang diaudit.
- Aset ilustrasi/SVG terpisah untuk produksi visual belum dibuat atau dirender. Status ini terpisah dari kelulusan desain naskah; sebelum produksi LMS/H5P, stimulus visual final tetap perlu dibuat dan diperiksa sesuai kebutuhan aktivitas.
- HTML sumber tidak diubah.
- Tidak ada H5P, integrasi LMS, deployment, cloud provisioning, atau branch tambahan.
- Tidak ada uji siswa/pilot sebagai gerbang audit desain, sesuai §30.12.4.

### 30.30.6 Indeks status SD aktif
| Area | Status aktif per 30 Desember 2026 |
|---|---|
| SD 1.1–1.3 | **LULUS AUDIT DESAIN** — §30.27 |
| SD 1.4–1.6 | **LULUS AUDIT DESAIN** — §30.29 |
| SD 2.1–2.7 | **LULUS AUDIT DESAIN** — §30.30 |
| SD 3.1–3.2 | **BELUM DIFINALKAN** |
| Materi SMP | **BELUM DIFINALKAN** |
| Aset visual terpisah SD 1.1–2.7 | **BELUM DIBUAT/RENDER FINAL**; bukan klaim telah tersedia |
| H5P dan produksi LMS | **BELUM DIMULAI / MENUNGGU OTORISASI** |

### 30.30.7 Verifikasi GitHub
Semua tujuh materi dan tujuh prompt audit diperbarui pada branch main, kemudian di-fetch ulang. Branch main terverifikasi; HEAD sebelum pembaruan dokumen induk adalah 3226154f6f28e1bf31e9f1fa2c2f44e40ce54b15. Tidak ada branch lain dibuat. Commit final dokumen induk akan menjadi HEAD setelah bagian ini disimpan.


---

## 30.31 Finalisasi batch SD 3.1–3.2 dan pembaruan indeks aktif — 30 Desember 2026

### 30.31.1 Keputusan dan status

Materi SD 3.1 Penyajian Data dan SD 3.2 Interpretasi Data telah dibaca ulang bersama dokumen acuan, materi/prompt batch sebelumnya, dan draf awal kedua bab. Keduanya ditulis ulang menjadi naskah aktif mandiri. Prompt audit 14 dan 15 diselaraskan dengan §30.12, §30.21, dan standar editorial yang berlaku.

| Subbab | Dokumen materi final | Prompt audit | Contoh kerja | Latihan + kunci | Status |
|---|---|---|---:|---:|---|
| SD 3.1 Penyajian Data | `sd/materi-final/14-penyajian-data.md` | `sd/prompt-audit/14-prompt-audit-penyajian-data.md` | 5 | 18 | **LULUS AUDIT DESAIN** |
| SD 3.2 Interpretasi Data | `sd/materi-final/15-interpretasi-data.md` | `sd/prompt-audit/15-prompt-audit-interpretasi-data.md` | 5 | 18 | **LULUS AUDIT DESAIN** |

Total batch: **10 contoh kerja dan 36 latihan beserta kunci** diperiksa ulang. Seluruh butir adalah simulasi Les Cadas, bukan soal resmi TKA. Tidak ditemukan kesalahan hitung/kunci atau ambiguitas cakupan kritis pada versi final yang diperiksa.

### 30.31.2 Riset dan hierarki sumber

1. **Norma TKA:** portal resmi Pusmendik, Kerangka TKA Matematika SD/MI, Elemen Data, sub-elemen Penyajian dan Penggunaan Data. Bentuk sajian yang disebut eksplisit: gambar, piktogram, diagram batang, dan tabel frekuensi; kompetensinya meliputi pengambilan informasi dan penggunaan data.
2. **CP/prasyarat:** Kepka BSKAP 046/H/KR/2025. Fase B mengurutkan, membandingkan, menyajikan, menganalisis, dan menginterpretasi data melalui tabel, diagram gambar, piktogram, dan diagram batang dengan skala satu satuan. Fase C mengembangkan data banyak benda dan hasil pengukuran dalam gambar, piktogram, diagram batang, dan tabel frekuensi untuk memperoleh informasi. CP memberi urutan perkembangan, bukan batas maksimum TKA.
3. **Panduan pembelajaran:** Panduan Mata Pelajaran Matematika Fase A–F (2025), bagian Analisis Data dan Peluang Fase B/C.
4. **Pedagogi:** IES/WWC (2021), *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades*, Recommendation 2–3 dan 5 (bahasa matematika, representasi konkret/semi-konkret, pemodelan soal cerita); IES/WWC (2007), *Organizing Instruction and Study to Improve Student Learning*, Recommendation 3–4 (menggabungkan grafik dengan deskripsi verbal dan menghubungkan representasi konkret-abstrak); IES/WWC (2012), *Effective Problem-Solving Instruction, Part 1: Visual Representations* (memilih tabel/diagram untuk mengorganisasi informasi dan mengidentifikasi informasi relevan). Sumber ini mendukung desain pedagogi, bukan norma TKA Indonesia.
5. **Verifikasi matematika:** seluruh frekuensi, nilai legenda, skala, total, selisih, rasio, satuan, periode, dan kesimpulan diperiksa secara independen.

Tautan:
- https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/
- https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
- https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
- https://ies.ed.gov/ncee/wwc/PracticeGuide/26
- https://ies.ed.gov/ncee/wwc/PracticeGuide/1
- https://ies.ed.gov/ncee/WWC/Docs/PracticeGuide/wwc_mps_pg_vr.pdf

### 30.31.3 Keputusan substantif

- **SD 3.1:** definisi data mentah, kategori, frekuensi, turus, tabel, piktogram, legenda, diagram batang, skala, dan pemilihan representasi diperjelas. Pemeriksaan total frekuensi wajib dilakukan. Diagram batang kategori memakai batang terpisah, interval konsisten, label/satuan, dan skala nol pada contoh inti. Tabel frekuensi dibandingkan langsung dengan diagram batang pada dataset yang sama.
- **SD 3.2:** membaca judul, periode, kategori, satuan, skala, dan legenda diwajibkan sebelum mengambil nilai. Nilai, terbesar/terkecil, selisih, total, perubahan, dan “berapa kali” dibedakan. Total kehadiran tidak disamakan otomatis dengan individu unik. Kesimpulan dibatasi pada periode/kelompok yang tercatat; hubungan tidak otomatis menjadi sebab-akibat; “tidak dapat ditentukan dari data yang tersedia” dipakai bila memang tidak ada informasinya.
- Mean, median, modus, jangkauan statistik, diagram garis/lingkaran, peluang, histogram, dan inferensi statistik formal tidak dijadikan kompetensi inti dua bab ini tanpa dasar eksplisit dalam matriks TKA yang diperiksa. Batas numerik/kompleksitas yang tidak dinyatakan sumber resmi diberi label keputusan desain internal, bukan aturan TKA.

### 30.31.4 Penerapan standar pedagogis §30.21

Kedua materi menerapkan urutan **DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR → GERBANG PASS → TIGA LANGKAH CEPAT → TRANSFER**, dengan:
- konsep dan bahasa siswa mendahului prosedur;
- naskah guru dan pertanyaan pemandu;
- prasyarat, diagnostik, miskonsepsi, dan remediasi;
- head-to-head strategi pada data yang sama;
- alasan, syarat, batas, kontra-contoh, dan pemeriksaan;
- tidak ada klaim efektivitas/kecepatan empiris.

Prompt audit 14–15 diperbarui agar memuat hierarki sumber, standar editorial, delapan pertanyaan audit, kartu 12 komponen, fokus khusus per bab, dan batas tindakan. Uji siswa/pilot tidak dijadikan gerbang, sesuai ketentuan acuan.

### 30.31.5 Status aset dan produksi

- Tabel dan data stimulus yang digunakan tersedia langsung dalam naskah; tidak ada pertanyaan yang bergantung pada diagram eksternal yang tidak disediakan.
- Aset SVG terpisah dan rendering lintas perangkat tidak dibuat dalam batch ini dan bukan blocker kelulusan desain naskah.
- HTML sumber tidak diubah.
- H5P, integrasi LMS, deployment, cloud provisioning, dan branch tambahan tidak dilakukan.

### 30.31.6 Indeks status SD aktif

| Area | Status aktif per 30 Desember 2026 |
|---|---|
| SD 1.1–1.3 | **LULUS AUDIT DESAIN** — §30.27 |
| SD 1.4–1.6 | **LULUS AUDIT DESAIN** — §30.29 |
| SD 2.1–2.7 | **LULUS AUDIT DESAIN** — §30.30 |
| SD 3.1 Penyajian Data | **LULUS AUDIT DESAIN** — §30.31 |
| SD 3.2 Interpretasi Data | **LULUS AUDIT DESAIN** — §30.31 |
| Materi SMP | **BELUM DIFINALKAN** |
| Aset visual terpisah SD | **BELUM DIBUAT/RENDER FINAL**; bukan blocker desain naskah |
| H5P dan produksi LMS | **BELUM DIMULAI / MENUNGGU OTORISASI** |

### 30.31.7 Verifikasi dan batas klaim

Keempat file materi/prompt diperbarui di branch `main` dan di-fetch ulang setelah commit. Dokumen acuan ini menjadi indeks aktif terbaru setelah pembaruan. Kelulusan berarti audit desain dokumen dan pemeriksaan matematika internal, bukan klaim hasil uji siswa atau efektivitas empiris. Tidak ada perubahan HTML sumber, branch lain, H5P, deployment, atau cloud provisioning.

---

## 30.32 Standar adaptif prasyarat SMP, diagnostik masuk, dan rencana Bab 2 — 30 Desember 2026

**Status:** Standar desain wajib untuk seluruh materi SMP berikutnya dan dasar revisi materi SMP 1.1–1.3. Bagian ini memperjelas penerapan §30.21.D–E. Tidak mengubah status audit materi yang sudah ada.

### 30.32.1 Prinsip utama: prasyarat tersedia, bukan beban wajib bagi semua siswa

Prinsip pembelajaran yang disetujui:

**Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru.**

Penerapannya harus adaptif. Siswa tidak diwajibkan menuntaskan seluruh paket prasyarat sebelum boleh belajar materi inti. Materi harus memetakan dan menyediakan pembelajaran prasyarat secara lengkap, tetapi keputusan apakah siswa perlu menempuhnya ditentukan melalui diagnostik singkat sebelum topik/unit yang relevan.

**Aturan inti: yang wajib adalah kesiapan kompetensi, bukan kewajiban mengulang semua materi prasyarat.**

Tujuan mekanisme ini adalah menghindari pengulangan yang tidak perlu, mencegah siswa melompati fondasi kritis, memberi remediasi tepat sasaran, dan membantu guru/aplikasi menentukan jalur belajar. Diagnostik adalah alat menentukan bantuan, bukan ujian untuk memberi label pintar/lemah.

### 30.32.2 Model diagnostik adaptif sebelum topik baru

Sebelum siswa memasuki setiap topik atau unit baru yang memiliki prasyarat, aplikasi/guru menjalankan **diagnostik masuk topik**. Diagnostik tidak harus menguji semua prasyarat yang tercantum di dokumen; hanya prasyarat yang benar-benar diperlukan untuk topik itu.

1. Petakan prasyarat kritis, alasan dibutuhkan, dan topik yang bergantung padanya.
2. Gunakan bukti penguasaan terbaru bila keterampilan dan tingkat kesulitannya sepadan; jangan mengulang tes tanpa tujuan.
3. Berikan pretest singkat. Rekomendasi desain awal: sekitar 5–10 butir atau 5–12 menit, disesuaikan dengan jumlah prasyarat dan usia siswa. Angka ini keputusan desain internal, bukan standar resmi atau klaim durasi empiris.
4. Kelompokkan hasil per keterampilan; jangan hanya memakai satu skor total yang dapat menyembunyikan prasyarat kritis yang belum dikuasai.
5. Siswa yang siap langsung masuk materi inti; siswa dengan celah kecil menerima micro-lesson/remediasi singkat; siswa yang belum menguasai prasyarat kritis diarahkan ke unit pematangan yang sesuai.
6. Setelah remediasi, berikan soal paralel. Jika lulus, siswa kembali ke materi inti tanpa harus mengulang prasyarat lain yang sudah dikuasai.

Diagnostik dilakukan di pintu masuk topik/unit baru, bukan otomatis setiap pertemuan atau setiap halaman. Pretest tidak boleh menjadi penghalang administratif tanpa penjelasan atau jalur bantuan.

### 30.32.3 Tiga jalur keputusan aplikasi/guru

| Hasil diagnostik | Keputusan | Pengalaman siswa |
|---|---|---|
| **SIAP** — seluruh prasyarat kritis terkonfirmasi | Lewati modul prasyarat yang sudah dikuasai; masuk materi inti | Tidak perlu mengulang materi yang sudah dikuasai |
| **HAMPIR SIAP** — konsep inti ada, tetapi ada celah lokal/nonkritis atau kelancaran belum cukup | Beri micro-lesson, satu contoh terbimbing, dan latihan singkat pada celah itu | Belajar bagian kecil yang dibutuhkan, lalu cek ulang |
| **PERLU PEMATANGAN** — satu atau lebih prasyarat kritis belum dikuasai | Arahkan ke unit prasyarat yang relevan; ajarkan dari konsep/representasi dasar hingga latihan | Mendapat jalur bantuan yang jelas, bukan sekadar pesan gagal |

Jangan memakai satu nilai agregat sebagai satu-satunya keputusan. Kesalahan pada prasyarat kritis harus ditindaklanjuti meskipun skor total tinggi. Kesalahan pada item pengayaan tidak boleh menghalangi akses ke materi inti.

### 30.32.4 Standar desain diagnostik dan PASS

Setiap materi SMP wajib menyediakan tabel diagnostik dengan kolom: prasyarat/kompetensi; alasan menjadi prasyarat; butir diagnostik atau bentuk tugas; bukti jawaban yang menunjukkan penguasaan; miskonsepsi yang dideteksi; jalur remediasi/unit rujukan; dan butir paralel untuk pemeriksaan ulang.

Kriteria PASS harus spesifik terhadap kompetensi, bukan sekadar nilai 80%. Untuk keterampilan kritis, siswa menunjukkan prosedur dan alasan yang benar pada tugas representatif; kesalahan konsep kritis tidak tertutup oleh skor total. Untuk kelancaran, gunakan beberapa butir singkat dengan variasi angka/konteks dan periksa konsistensi, bukan kecepatan semata. Untuk materi inti, periksa konsep, representasi, akurasi, penjelasan, dan transfer. Jika ambang angka dipakai, tandai sebagai ambang desain internal per kompetensi, bukan standar resmi TKA.

PASS pada satu unit hanya membuka topik yang bergantung pada unit tersebut. PASS bukan label permanen untuk semua kompetensi matematika. Bukti penguasaan dapat dipakai kembali lintas bab jika keterampilan dan tingkat kesulitannya sepadan; periksa ulang bila ada indikasi lupa atau tuntutan baru lebih tinggi.

### 30.32.5 Standar pengalaman siswa dan beban belajar

1. Tampilkan tujuan kecil dan manfaat prasyarat dengan bahasa sederhana.
2. Jangan tampilkan daftar panjang semua kekurangan siswa sekaligus.
3. Tunjukkan hanya satu jalur bantuan yang paling relevan pada satu waktu.
4. Hindari label gagal/lemah atau peringkat; gunakan bahasa seperti siap lanjut, perlu pemanasan, atau latihan singkat dulu.
5. Berikan contoh singkat, latihan dengan umpan balik, dan kesempatan mencoba kembali.
6. Jangan mengulang materi yang sudah dikuasai.
7. Setelah PASS, arahkan siswa kembali ke topik utama.
8. Sediakan guru untuk meninjau hasil pretest yang tidak konsisten dengan bukti belajar lain.

Sistem tidak boleh mengubah remediasi menjadi jalur panjang yang wajib ditempuh semua siswa. Materi prasyarat adalah sumber daya yang dipanggil sesuai kebutuhan.

### 30.32.6 Arsitektur dokumen SMP

Setiap materi inti SMP harus memuat: peta kompetensi TKA dan CP Fase D; peta dependensi prasyarat; diagnostik masuk topik dan aturan SIAP/HAMPIR SIAP/PERLU PEMATANGAN; rujukan unit prasyarat; konsep dari konkret/representasi ke simbolik; contoh kerja dengan alasan; DITANYAKAN dan DIKETAHUI; TIGA LANGKAH DASAR (Siapkan → Kerjakan → Selesaikan); latihan fondasi/aplikasi/penalaran/transfer; GERBANG PASS materi inti; TIGA LANGKAH CEPAT setelah PASS dengan syarat/domain/batas/kontra-contoh/cek; kunci, miskonsepsi, remediasi, naskah guru, kisi-kisi, dan audit delapan pertanyaan plus 12 komponen.

Jika prasyarat memerlukan penjelasan konseptual, representasi, contoh, latihan, dan PASS tersendiri, pecah menjadi unit mandiri. Jika cukup dengan pengantar atau micro-lesson, jangan menambah file/subbab hanya demi memperbanyak struktur.

### 30.32.7 Unit prasyarat bersama SMP

Daftar berikut adalah kandidat pustaka yang dapat digunakan ulang, bukan kewajiban agar semua siswa menuntaskan seluruh unit.

| ID | Unit prasyarat | Kemampuan utama | Digunakan oleh |
|---|---|---|---|
| P0 | Operasi bilangan bulat | Makna positif/negatif; tambah, kurang, kali, bagi; garis bilangan | Sifat bilangan, aljabar, persamaan, pertidaksamaan |
| P1 | Pecahan dan desimal | Pecahan senilai; operasi; konversi; makna bagian dan nilai | Sifat bilangan, estimasi, rasio, persamaan, SPLDV |
| P2 | Urutan operasi dan tanda kurung | Prioritas operasi, operasi campuran, tanda negatif | Sifat bilangan, bentuk aljabar, persamaan |
| P3 | Makna variabel dan substitusi | Variabel sebagai bilangan/kuantitas, substitusi, ekspresi sederhana | Bentuk aljabar, persamaan, fungsi, pola |
| P4 | Kesetaraan dan operasi invers | Makna sama dengan, menjaga kesetaraan, operasi invers | Persamaan linear, SPLDV |
| P5 | Koordinat dan pasangan berurutan | Sumbu, titik, pasangan nilai, pembacaan koordinat | Fungsi, grafik, SPLDV |
| P6 | Pola dan generalisasi | Aturan perubahan, beda, faktor pengali, aturan umum | Barisan/deret, fungsi, penalaran aljabar |

P0 dan P1 berpotensi menjadi unit mandiri karena cakupan dan ketergantungannya luas. P2–P6 dapat menjadi unit mandiri atau micro-lesson yang ditanam pada materi inti. Keputusan akhir diambil setelah audit dependensi dan beban belajar.

### 30.32.8 Rencana Bab 2 SMP — Aljabar

Rencana awal enam materi inti. Urutan pengajaran pedagogis dapat berbeda dari nomor dokumen agar dependensi dipenuhi. Sebelum generasi, auditor wajib mencocokkan nama, sub-elemen, dan batas tiap subbab dengan matriks resmi TKA SMP serta CP Fase D.

| Nomor TKA/dokumen | Materi | Prasyarat kritis utama | Keputusan urutan |
|---|---|---|---|
| 2.4 | Bentuk Aljabar | P0, P2, P3; P1 sesuai tipe pecahan | Diajarkan lebih awal sebagai fondasi simbolik |
| 2.1 | Persamaan Linear Satu Variabel | 2.4 dasar, P0, P3, P4; P1/P2 sesuai soal | Setelah makna variabel dan kesetaraan |
| 2.2 | Pertidaksamaan Linear Satu Variabel | 2.1, P0, P4, urutan bilangan | Setelah persamaan dan garis bilangan |
| 2.3 | Sistem Persamaan Linear Dua Variabel | 2.1, 2.4, P0, P3, P4, P5 | Setelah persamaan linear dan koordinat |
| 2.5 | Fungsi | P3, P5, operasi/substitusi aljabar | Dapat diriset/draf paralel; final setelah fondasi |
| 2.6 | Barisan dan Deret | P0, P2, P3, P6; rasio bila barisan geometri masuk cakupan | Bangun pola konkret sebelum rumus umum |

Peta ini merupakan rancangan dependensi internal, bukan pernyataan bahwa seluruh pengayaan adalah kompetensi eksplisit TKA.

### 30.32.9 Rencana generasi dan audit Bab 2

**Paket 0 — fondasi dan rekonsiliasi:** baca ulang acuan, SMP 1.1–1.3 dan prompt pasangannya; petakan prasyarat tersembunyi; rancang diagnostik adaptif; putuskan unit P0–P6 yang perlu dibuat mandiri; revisi materi/prompt lama setelah dependensi jelas. Status draf lama tidak berubah menjadi lulus otomatis.

**Paket 1 — fondasi aljabar dan 2.4:** riset dan buat unit prasyarat yang diperlukan; generate 2.4 Bentuk Aljabar beserta prompt audit; audit diagnostik, PASS, contoh, latihan, dan remediasi.

**Paket 2 — 2.1 dan 2.2:** generate persamaan dan pertidaksamaan linear; pastikan kesetaraan, operasi invers, dan pembalikan tanda akibat perkalian/pembagian bilangan negatif dipahami; audit dependensi ke unit prasyarat dan 2.4.

**Paket 3 — 2.3 SPLDV:** generate setelah spesifikasi prasyarat persamaan dan koordinat tersedia; audit grafik, substitusi, eliminasi, domain solusi, dan interpretasi konteks sesuai cakupan resmi.

**Paket 4 — 2.5 dan 2.6:** riset/draf fungsi serta barisan/deret dapat berjalan paralel; finalisasi setelah unit variabel, koordinat, pola, dan generalisasi siap; audit tabel, pasangan berurutan/grafik, pola, rumus, dan domain sesuai TKA/CP.

**Paket 5 — audit silang:** periksa istilah, simbol, operasi, contoh, prasyarat, diagnostik, PASS, dan remediasi lintas bab; pastikan siswa tidak dipaksa mengulang unit yang sudah lulus dan setiap jalur remediasi kembali ke topik utama.

**Paket 6 — pembaruan acuan:** catat file, sumber, status audit, commit, gap, dan keputusan urutan. Gunakan branch main saja. Tidak ada deployment, H5P, atau provisioning cloud tanpa otorisasi.

### 30.32.10 Standar prompt audit SMP yang diperbarui

Setiap prompt audit SMP wajib memerintahkan auditor untuk: (1) membaca ulang acuan, materi target, materi prasyarat terkait, dan prompt sebelumnya; (2) mencocokkan cakupan TKA dan CP secara terpisah; (3) memetakan prasyarat langsung/tersembunyi dan dependensi; (4) menentukan unit mandiri atau micro-lesson; (5) membuat diagnostik masuk topik yang singkat dan fokus pada kompetensi kritis; (6) menetapkan SIAP/HAMPIR SIAP/PERLU PEMATANGAN per kompetensi; (7) memastikan PASS tidak hanya bergantung pada skor total dan ambang internal tidak diklaim resmi; (8) menyediakan remediasi dan soal paralel untuk retest; (9) memeriksa pengalaman siswa agar tidak overload; (10) memverifikasi semua contoh, jawaban antara, latihan, kunci, rumus, domain, satuan, dan interpretasi; (11) melakukan riset strategi/head-to-head; (12) memastikan Three-Step diterapkan setelah prasyarat dan konsep dipahami; (13) merevisi langsung materi target dan prompt yang perlu; (14) melaporkan status yang benar tanpa mengklaim siswa nyata telah PASS.

### 30.32.11 Keputusan dan batas klaim

- Pretest adaptif adalah rekomendasi desain internal Les Cadas, bukan ketentuan TKA atau standar nasional.
- Durasi/jumlah butir pretest adalah titik awal desain; sesuaikan menurut kompetensi, kualitas item, dan pengalaman belajar.
- Tidak ada bukti empiris siswa Les Cadas yang diklaim pada tahap ini.
- Keberhasilan diagnostik dilihat per kompetensi kritis, bukan semata skor agregat.
- Pemetaan prasyarat tidak berarti semua unit harus dipelajari setiap siswa.
- Status materi SMP 1.1–1.3 tetap **DRAF GENERASI 1.0 — BELUM DIAUDIT** sampai audit langsung dan revisi selesai.
- Bab 2 belum digenerate dalam pembaruan ini; §30.32 menetapkan standar dan rencana, bukan laporan implementasi materi.

## 30.33 Generasi dan audit desain SMP 1.1–1.3 — 30 Desember 2026

**Status batch: SELESAI — 3/3 materi dan 3/3 prompt audit diperbarui pada `main`; ketiganya berstatus LULUS AUDIT DESAIN.** Status ini merupakan desk audit desain, bukan klaim telah diuji pada siswa.

### 30.33.1 Acuan yang dibaca dan keputusan cakupan

Sebelum generasi, dokumen induk ini dibaca kembali, terutama §3, §5, §6.2, §7, §30.12, §30.21, dan §30.32. Materi/prompt SD 3.1 Penyajian Data dan SD 3.2 Interpretasi Data juga dibaca untuk meniru pola naskah mandiri yang telah matang: tujuan, diagnostik, konsep, naskah guru, contoh tiga tahap, strategi setelah PASS, latihan bertingkat, kunci, miskonsepsi, batas kompleksitas, kisi-kisi, PASS, transfer, riset, audit, dan referensi.

Matriks resmi Pusmendik TKA Matematika SMP yang diperiksa pada 30 Desember 2026 menyebut sub-elemen Bilangan Real dengan cakupan:
- perbandingan dan sifat-sifat bilangan;
- operasi aritmetika;
- estimasi/perkiraan hasil perhitungan;
- faktorisasi prima bilangan asli;
- rasio (skala, proporsi, laju perubahan);
- perbandingan senilai dan berbalik nilai;
- cakupan bilangan: bulat, rasional, irasional, berpangkat bulat, bentuk akar, dan notasi ilmiah.

Sumber primer: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/ dan Perka BSKAP 047/H/AN/2025. CP Fase D dan Panduan Mata Pelajaran Matematika 2025 dipakai sebagai konteks kurikulum, bukan sebagai batas maksimum TKA. Pedagogi strategi cepat diperiksa melalui IES/WWC *Teaching Strategies for Improving Algebra Knowledge* (2015, revisi 2019), IES/WWC *Improving Mathematical Problem Solving Grades 4–8* (2012, revisi 2018), dan IES/REL Appalachia (2025) tentang alat representasi pemecahan masalah rasio.

### 30.33.2 Urutan tindakan

1. Membaca ulang acuan utama dan standar §30.21/§30.32.
2. Membaca materi final SD 3.1–3.2 dan prompt audit pasangannya untuk memahami pattern.
3. Membaca ketiga draf SMP 1.1–1.3 dan ketiga prompt audit lama.
4. Memperbarui tiga prompt audit terlebih dahulu agar sesuai §30.12, §30.21, dan §30.32.
5. Menulis ulang tiga materi SMP sebagai revisi 2.0.
6. Memeriksa contoh, latihan, opsi, kunci, syarat/domain, unit, dan klaim strategi.
7. Fetch ulang seluruh enam file dari branch `main` dan memeriksa keberadaan status, diagnostik, dan pola tiga langkah.

### 30.33.3 Hasil batch

| Subbab | Materi final | Prompt audit | Contoh | Latihan + kunci | Status |
|---|---|---|---:|---:|---|
| SMP 1.1 Sifat Bilangan | `smp/materi-final/01-sifat-bilangan.md` | `smp/prompt-audit/01-prompt-audit-sifat-bilangan.md` | 6 | 18 | **LULUS AUDIT DESAIN** |
| SMP 1.2 Estimasi | `smp/materi-final/02-estimasi.md` | `smp/prompt-audit/02-prompt-audit-estimasi.md` | 5 | 18 | **LULUS AUDIT DESAIN** |
| SMP 1.3 Rasio | `smp/materi-final/03-rasio.md` | `smp/prompt-audit/03-prompt-audit-rasio.md` | 6 | 18 | **LULUS AUDIT DESAIN** |

Setiap materi memuat diagnostik adaptif SIAP/HAMPIR SIAP/PERLU PEMATANGAN, remediasi spesifik dan retest paralel, DITANYAKAN → DIKETAHUI → TIGA LANGKAH DASAR, GERBANG PASS, strategi cepat setelah PASS, latihan fondasi/aplikasi/penalaran, transfer, kunci, miskonsepsi, batas TKA/CP/desain internal, riset, delapan pertanyaan audit, dan kartu 12 komponen.

### 30.33.4 Keputusan cara cepat dan hasil riset

| Materi | Strategi utama/alternatif | Batas penting |
|---|---|---|
| Sifat Bilangan | Distributif/kompensasi untuk angka dekat basis 10; pengelompokan faktor; faktorisasi prima; pengeluaran faktor kuadrat dari akar | Komutatif/asosiatif tidak berlaku umum untuk pengurangan/pembagian; akar tidak distributif atas penjumlahan; pangkat negatif mensyaratkan basis bukan nol |
| Estimasi | Angka kompatibel untuk perkiraan dekat; pembulatan terarah untuk keputusan; interval untuk batas | Arah batas harus dibuktikan dari domain/tanda dan monotonisitas; pembulatan kasar tidak otomatis memadai |
| Rasio | Diagram pita/tabel/garis bilangan ganda untuk pemahaman; unit rate sebagai metode utama pada konteks tarif; perkalian silang sebagai alternatif setelah proporsionalitas diketahui | Perkalian silang bukan bukti proporsionalitas; model senilai/invers perlu rasio/produk konstan dan asumsi konteks |

Perbandingan strategi dilakukan pada soal yang sama dan dilaporkan sebagai efisiensi struktural, bukan klaim bahwa suatu teknik paling cepat/efektif secara empiris.

### 30.33.5 Pemeriksaan matematika independen

Pemeriksaan sampel kunci yang mewakili seluruh kelompok:
- Sifat Bilangan: 84=2²×3×7; 540=2²×3³×5; 125×8=1.000; 99×27=2.673; √98=7√2; 2⁻³=1/8; 0,000072=7,2×10⁻⁵.
- Estimasi: 19,6×12.750=249.900; 23×12.500=287.500; 7×56.800=397.600; 10≤a≤12 dan 4≤b≤5 memberi 40≤ab≤60; 398×51=20.298.
- Rasio: 8:12=2:3; 5/12 untuk bagian-ke-keseluruhan pada kelompok 5 dan 7; 90 km/6 L=15 km/L; skala 6 cm pada 1:25.000=1,5 km; 8×15=12×10=120 pekerja-hari; pasangan (2,24),(3,16),(4,12) memiliki hasil kali 48.

Seluruh butir dalam ketiga materi juga diperiksa pada level perhitungan dan kesesuaian pembahasan. Tidak ada stimulus gambar eksternal yang dirujuk tetapi tidak tersedia; tabel/representasi dijelaskan langsung dalam teks. Semua latihan berlabel simulasi Les Cadas.

### 30.33.6 Audit prompt dan materi

- Ketiga prompt audit ditulis ulang menjadi versi 2.0 sebelum materi direvisi.
- Setiap prompt memuat hierarki sumber, standar adaptif, delapan pertanyaan, kartu 12 komponen, fokus matematika khusus, tindakan revisi langsung, dan larangan klaim empiris/pilot sebagai syarat penerimaan.
- Setiap materi mengisi delapan pertanyaan dengan PASS dan kartu 12 komponen dengan PASS berdasarkan desk review.
- Tidak ada klaim bahwa siswa nyata telah melewati gerbang PASS atau bahwa metode telah diuji lapangan.
- Tidak ada klaim batas maksimum digit/kompleksitas resmi yang tidak tertulis pada sumber.

### 30.33.7 Verifikasi repositori

Enam file materi/prompt di-fetch ulang dari branch `main`. Semua berisi struktur diagnostik dan standar tiga langkah yang diharapkan; ketiga materi menampilkan status LULUS AUDIT DESAIN.

**Commit batch (urutan perubahan):**
- Prompt SMP 1.1: `c221b538c2ce00463a0e5fa1ec5b5c609ade661a`
- Prompt SMP 1.2: `5299bbc2a4baa2e326a20041635f3a9dd165333e`
- Prompt SMP 1.3: `b96335b6e4e3c9c5c143dc5d729016076f53c0fa`
- Materi SMP 1.1: `d99403b59710fa3de28a9a91ba470519612b2523` (cakupan operasi aritmetika dilengkapi pada `76592a974c3b376763a6a2445bf2e5c06d6c43de`; notasi matematika dinormalisasi dan diverifikasi pada `ec38759755159929b36bd1bba7d550cd9414ff07`)
- Materi SMP 1.2: `8b1433633379840c9a040f1d0651274543826096`
- Materi SMP 1.3: `f781fa46c84c48b81393aa2bb2869c0f7bfe9c0d`

### 30.33.8 Batas dan tindak lanjut

- **Selesai:** generasi dan audit desain SMP 1.1–1.3 serta prompt audit masing-masing.
- **Belum dilakukan:** penyusunan aset SVG/ilustrasi terpisah, integrasi LMS/H5P, deployment, dan pengujian operasional. Semua itu berada di luar batch dan tidak dilakukan.
- **Berikutnya:** audit dan pematangan dependensi prasyarat lintas 1.1–1.3 sebelum melanjutkan ke materi berikutnya, atau lanjut sesuai urutan roadmap SMP yang telah disepakati. Materi 1.1–1.3 menjadi dasar prasyarat, bukan alasan untuk mewajibkan semua siswa mengulang semua modul.


## 30.34 Generasi dan audit desain SMP batch kedua — 2.4, 2.1, 2.2 (30 Desember 2026)

**Status batch: SELESAI — 3/3 materi dan 3/3 prompt audit dibuat, direvisi, dan diverifikasi pada branch `main`; ketiga materi berstatus LULUS AUDIT DESAIN.** Urutan pedagogis sengaja mengikuti §30.32.8: **2.4 Bentuk Aljabar → 2.1 Persamaan Linear Satu Variabel → 2.2 Pertidaksamaan Linear Satu Variabel**. Ini bukan perubahan nomor resmi subbab, melainkan urutan pembelajaran untuk memenuhi dependensi.

### 30.34.1 Acuan yang dibaca sebelum generasi

1. Dokumen acuan utama dibaca kembali, terutama §5–§9, §18.2, §26.4, §27.1–§27.10, §28, §30.21, dan §30.32.8–§30.32.11.
2. Materi final SD 3.1 Penyajian Data dan SD 3.2 Interpretasi Data beserta prompt audit terakhir dibaca sebagai pattern editorial: peta sumber, tujuan, diagnostik, penjelasan konsep, naskah guru, contoh tiga tahap, strategi setelah PASS, latihan berjenjang, kunci, miskonsepsi, batas, kisi-kisi, PASS, transfer, riset, audit 8 pertanyaan dan 12 komponen.
3. Materi SMP 1.1–1.3 beserta prompt auditnya dibaca sebagai konteks prasyarat dan kesinambungan alur adaptif.
4. HTML asli `rangkuman materi tka matematika SMP.html` dibaca pada bagian 2.1 Persamaan Linear, 2.2 Pertidaksamaan Linear, 2.3 SPLDV, dan 2.4 Operasi Aljabar. HTML dipakai sebagai bahan referensi awal; tidak diubah dan tidak dilakukan provenance/raw-byte audit sesuai §19.
5. Tiga prompt audit baru dibuat sebelum naskah materi final, lalu diperkuat dengan rubrik strategi §27.3 dan protokol variasi/kontra/transfer §27.6.

### 30.34.2 Rekonsiliasi TKA dan CP

Matriks resmi Pusmendik TKA Matematika SMP memuat empat elemen: Bilangan, Aljabar, Geometri dan Pengukuran, serta Data dan Peluang. Untuk batch ini, cakupan eksplisit yang relevan adalah:
- **Bentuk Aljabar:** bentuk aljabar dan sifat komutatif, asosiatif, distributif.
- **Persamaan dan Pertidaksamaan Linear:** persamaan linear satu variabel dan pertidaksamaan linear satu variabel.

Level kognitif meliputi Pengetahuan dan Pemahaman, Aplikasi, dan Penalaran. CP Fase D dipakai sebagai konteks perkembangan kompetensi dan pemodelan, bukan sebagai batas maksimum TKA. Sumber primer: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/ ; Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf ; CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf .

### 30.34.3 Hasil batch

| Urutan ajar | Nomor TKA | Materi final | Prompt audit | Contoh | Latihan + kunci | Status |
|---|---|---|---|---:|---:|---|
| 1 | 2.4 | `smp/materi-final/04-bentuk-aljabar.md` | `smp/prompt-audit/04-prompt-audit-bentuk-aljabar.md` | 6 | 18 | **LULUS AUDIT DESAIN** |
| 2 | 2.1 | `smp/materi-final/05-persamaan-linear-satu-variabel.md` | `smp/prompt-audit/05-prompt-audit-persamaan-linear-satu-variabel.md` | 6 | 18 | **LULUS AUDIT DESAIN** |
| 3 | 2.2 | `smp/materi-final/06-pertidaksamaan-linear-satu-variabel.md` | `smp/prompt-audit/06-prompt-audit-pertidaksamaan-linear-satu-variabel.md` | 6 | 18 | **LULUS AUDIT DESAIN** |

Total batch: **18 contoh kerja, 54 latihan dengan 54 kunci, 12 soal transfer dengan panduan jawaban, 3 diagnostik adaptif, dan 3 kartu audit materi.**

Semua bab memiliki diagnostik SIAP/HAMPIR SIAP/PERLU PEMATANGAN, remediasi spesifik, retest paralel, naskah guru, contoh DITANYAKAN/DIKETAHUI/Tiga Langkah Dasar, strategi cepat setelah PASS, latihan fondasi/aplikasi/penalaran, miskonsepsi, batas TKA/CP/desain internal, kisi-kisi, transfer, riset, delapan pertanyaan audit, dan kartu 12 komponen.

### 30.34.4 Keputusan prasyarat dan beban belajar

- **2.4 Bentuk Aljabar:** memakai P0 operasi bilangan bulat, P2 urutan operasi, P3 variabel/substitusi, serta distributif aritmetika. P0 sudah diperkuat dalam SMP 1.1; P2/P3 dipasang sebagai micro-lesson dan diagnostik pada bab ini.
- **2.1 Persamaan Linear Satu Variabel:** memakai 2.4 dasar, P0, P2, P3, P4 kesetaraan/operasi invers, serta pecahan sederhana sesuai tipe soal. P4 diperkenalkan melalui model timbangan dan operasi dua ruas; belum dibuat file mandiri terpisah.
- **2.2 Pertidaksamaan Linear Satu Variabel:** memakai 2.1, 2.4, P0, P4, urutan bilangan, dan interpretasi garis bilangan. Jalur remediasi dipanggil hanya untuk prasyarat yang gagal; siswa yang sudah siap tidak perlu mengulang semua materi.

P0/P1 tetap dapat dikembangkan menjadi pustaka prasyarat tersendiri bila audit dependensi batch selanjutnya menunjukkan kebutuhan pembelajaran mandiri. Tidak ada kewajiban seluruh siswa menyelesaikan P0–P6.

### 30.34.5 Riset cara cepat dan implementasi

Riset primer/pedagogi:
- Pusmendik TKA SMP dan Perka BSKAP 047/H/AN/2025 untuk cakupan/level asesmen.
- IES/WWC (2015, revisi 2019), *Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students*: https://ies.ed.gov/ncee/wwc/practiceguide/20 . Rekomendasi: gunakan soal terselesaikan untuk menganalisis penalaran; ajarkan struktur representasi aljabar; ajarkan pemilihan strategi alternatif. Panduan memberi rating bukti berbeda: minimal untuk dua rekomendasi pertama dan moderat untuk pemilihan strategi alternatif.
- IES/REL, *Toolkit to Support Evidence-Based Algebra Instruction*: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/ . Dipakai untuk contoh benar/salah, pertanyaan reflektif, dan bahasa operasi yang presisi.

| Bab | Cara cepat yang dipertahankan | Syarat dan risiko utama |
|---|---|---|
| 2.4 Bentuk Aljabar | Gabung suku sejenis; distributif; keluarkan faktor persekutuan; substitusi bertanda | Variabel/pangkat harus sejenis; semua suku menerima faktor; tanda negatif tidak boleh hilang |
| 2.1 Persamaan | Operasi invers pada kedua ruas; sederhanakan struktur lebih dulu; inspeksi kandidat terbatas | Kesetaraan harus terjaga; jangan membagi nol; inspeksi bukan metode umum bila kandidat tidak terbatas |
| 2.2 Pertidaksamaan | Operasi invers; cek tanda koefisien sebelum membagi; garis bilangan/titik uji; irisan domain konteks | Tanda dibalik hanya saat kedua ruas dikali/dibagi bilangan negatif; titik uji adalah pemeriksaan, bukan bukti seluruh interval |

### 30.34.6 Audit strategi menurut §27.3 dan §27.6

Skor 0–2 per dimensi (ketepatan, langkah, efisiensi struktural, jenjang, prasyarat, batas, cek, cakupan) merupakan **desk-review desain**, bukan data hasil siswa:
- 2.4: gabung suku sejenis 16/16; distributif 16/16; faktor persekutuan 16/16; substitusi bertanda 16/16.
- 2.1: operasi invers dua ruas 16/16; penyederhanaan struktur 16/16; inspeksi/penalaran balik 15/16 karena hanya cocok untuk kandidat terbatas.
- 2.2: operasi invers/pembalikan tanda 16/16; garis bilangan/titik uji 16/16; irisan domain konteks 16/16.

Butir rutin, variasi, kontra/batas, dan transfer dipetakan di setiap bab. Pemeriksaan hitung dan solusi dilakukan pada seluruh 54 latihan/kunci serta 18 contoh kerja. **Uji waktu, akurasi siswa, beban kognitif, transfer empiris, dan retensi belum dilakukan.** Karena itu status strategi adalah valid/layak secara desain berdasarkan desk review, bukan terbukti paling cepat atau efektif pada siswa.

### 30.34.7 Pemeriksaan matematika kunci

Pemeriksaan independen yang mewakili dan memeriksa kunci:
- Bentuk Aljabar: 7x+4−3x+6 = 4x+10; 5(2x−3)+x = 11x−15; 2(−2)²−3(3) = −1; 6x+18 = 6(x+3); keliling 2((3x−1)+(x+2)) = 8x+2.
- Persamaan: 5x−12=3x+4 menghasilkan x=8; 3(x+2)=2x+11 menghasilkan x=5; 2(x+3)=2x+6 adalah identitas; 4x+5=4x+9 tidak memiliki solusi; model umur d+(d+5)=25 menghasilkan d=10.
- Pertidaksamaan: −3x<12 menghasilkan x>−4; 4−2x≤10 menghasilkan x≥−3; 3≤2x+1<9 menghasilkan 1≤x<4; batas lift 180+35n≤600 menghasilkan n≤12; konteks lebar/panjang menghasilkan 0<x≤6.

Koreksi editorial yang dilakukan setelah audit: membetulkan teks uji x=5 pada contoh pertidaksamaan, memperjelas jawaban endpoint ≤, memperbaiki notasi simbol ≥/≤ yang sempat terkonversi, menambahkan kunci transfer, dan memperjelas data yang diketahui pada salah satu transfer bentuk aljabar.

### 30.34.8 Verifikasi repositori dan commit

Enam file materi/prompt di-fetch ulang dari branch `main`. Setiap materi memuat 6 contoh, 18 latihan, 18 kunci, panduan jawaban transfer, diagnostik adaptif, PASS, skor strategi, dan audit 8 pertanyaan/12 komponen. Tidak ditemukan token notasi `xge`, `xle`, `nle`, `nge` yang rusak pada verifikasi akhir.

Commit penting:
- Prompt 2.4: `da283f0b738636525caf9252093f6502f667b54f`
- Prompt 2.1: `5b7fdd781e33b54debc62e7b8a5f8d5a878d5514`
- Prompt 2.2: `3319507ab3f2e8b9d9a71d46d7bc763652ba2db8`
- Materi 2.4: `1158c7827419c74dcc95ac42cb614c8048a1feae`
- Materi 2.1: `eda4dcae0cff6f42ea01f94a8ab0704781d8de92`
- Materi 2.2: `549fe503a45ffe292cf63334b17ea4f023439010`

**Batas:** aset SVG terpisah, LMS/H5P, deployment, cloud provisioning, dan pilot siswa tidak dikerjakan. HTML sumber tidak diubah. Branch tambahan tidak dibuat.


## 30.35 Generasi dan audit desain SMP batch ketiga — 2.3 SPLDV (30 Desember 2026)

**Status batch: SELESAI — materi SMP 2.3 dan prompt audit substantif dibuat, direvisi, dan diverifikasi pada branch \`main\`; status materi LULUS AUDIT DESAIN.** Ini merupakan desk audit desain dan pemeriksaan matematis, bukan klaim telah diuji pada siswa.

### 30.35.1 Acuan yang dibaca dan rekonsiliasi

1. Dokumen acuan utama dibaca kembali, khususnya §5–§9, §18.2, §26.4, §27.1–§27.10, §28, §30.21, §30.32.8–§30.32.11, dan hasil batch §30.34.
2. Materi SMP 2.4 Bentuk Aljabar dan 2.1 Persamaan Linear Satu Variabel serta prompt auditnya dibaca sebagai prasyarat langsung; 2.2 Pertidaksamaan Linear Satu Variabel dibaca untuk kesinambungan alur kesetaraan/operasi.
3. HTML asli \`rangkuman materi tka matematika SMP.html\` dibaca pada bagian 2.3 SPLDV. HTML menjadi bahan awal, tidak diubah.
4. Matriks resmi Pusmendik TKA SMP diperiksa kembali pada 30 Desember 2026. Matriks secara eksplisit menempatkan **Sistem Persamaan Linear Dua Variabel** di sub-elemen Persamaan dan Pertidaksamaan Linier. Level kognitif mencakup pengetahuan/pemahaman, aplikasi, dan penalaran.
5. Panduan Mata Pelajaran Matematika Fase A–F (2025) digunakan sebagai konteks pedagogis/kurikulum. Catatan panduan menyebut SPLTV sebagai pendalaman SPLDV; karena matriks TKA yang dirujuk secara eksplisit menyebut SPLDV, SPLTV tidak dimasukkan ke materi inti dan hanya dicatat sebagai pengayaan/pendalaman terpisah.

Sumber utama:
- Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Panduan Matematika Fase A–F (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
- IES/WWC, *Teaching Strategies for Improving Algebra Knowledge*: https://ies.ed.gov/ncee/wwc/practiceguide/20
- IES/REL Algebra Toolkit: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/

### 30.35.2 Hasil generasi

| Materi | Prompt audit | Contoh | Latihan + kunci | Transfer | Status |
|---|---|---:|---:|---:|---|
| \`smp/materi-final/07-sistem-persamaan-linear-dua-variabel.md\` | \`smp/prompt-audit/07-prompt-audit-sistem-persamaan-linear-dua-variabel.md\` | 6 | 18 | 4 | **LULUS AUDIT DESAIN** |

Materi memuat diagnostik adaptif untuk 2.4, 2.1, P0, P3, P4, dan P5; tiga status SIAP/HAMPIR SIAP/PERLU PEMATANGAN; remediasi selektif dan retest; definisi pasangan solusi; tiga kemungkinan banyak solusi; eliminasi, substitusi, grafik; enam contoh kerja; 18 latihan beserta kunci; empat tugas transfer; naskah guru; miskonsepsi; batas kompleksitas; kisi-kisi; riset; audit delapan pertanyaan; dan kartu 12 komponen.

### 30.35.3 Keputusan pedagogis dan strategi

- **Eliminasi:** pilihan langsung saat koefisien salah satu variabel sama/berlawanan; jika belum sama, kalikan seluruh ruas secara sah.
- **Substitusi:** cocok saat variabel mudah diisolasi; gunakan tanda kurung saat memasukkan ekspresi.
- **Grafik:** dipakai untuk memahami titik potong dan hubungan dua garis; pembacaan visual dapat berupa perkiraan dan harus dikonfirmasi bila nilai eksak diperlukan.
- **Jumlah solusi:** satu titik potong berarti satu solusi; garis sejajar berbeda berarti tidak ada solusi; garis berimpit berarti tak hingga solusi.
- Strategi dibandingkan head-to-head pada sistem yang sama. Tidak ada klaim waktu tercepat atau efektivitas empiris.

### 30.35.4 Pemeriksaan matematis dan koreksi audit

- Contoh eliminasi: \`x+y=10\`, \`x−y=4\` menghasilkan (7,3), dan kedua persamaan benar.
- Contoh eliminasi koefisien sama: \`3x+2y=16\`, \`x+2y=8\` menghasilkan (4,2).
- Contoh substitusi: \`y=2x+1\`, \`x+y=10\` menghasilkan (3,7).
- Model tiket: \`2d+3a=39.000\`, \`d+2a=23.000\` menghasilkan dewasa Rp9.000 dan anak Rp7.000; kedua total diperiksa ulang.
- Contoh grafik: \`x+y=6\`, \`x−y=2\` menghasilkan titik potong (4,2).
- Sistem \`2x+4y=10\` dan \`x+2y=7\` tidak memiliki solusi; sistem \`2x+4y=10\` dan \`x+2y=5\` memiliki tak hingga solusi.
- Audit menemukan dua isu pada draf generasi pertama: perhitungan contoh tiket dan redaksi latihan analisis kesalahan. Keduanya direvisi sebelum status akhir; contoh tiket kini menghasilkan Rp9.000/Rp7.000 dengan verifikasi kedua total, dan latihan #15 kini menargetkan kesalahan tanda yang benar-benar salah.
- Seluruh 18 kunci dan empat panduan transfer diperiksa secara aritmetis/aljabar pada naskah final. Tidak ditemukan kesalahan kritis yang tersisa pada pemeriksaan ini.

### 30.35.5 Status strategi dan audit desain

| Strategi | Skor desk review | Status |
|---|---:|---|
| Eliminasi | 16/16 | Layak desain |
| Substitusi | 16/16 | Layak desain |
| Grafik/titik potong | 15/16 | Layak dengan batas pembacaan visual |

Skor 0–2 pada delapan dimensi §27.3/§27.6 menilai ketepatan, langkah, efisiensi struktural, jenjang, prasyarat, batas, pemeriksaan, dan cakupan. Skor bukan bukti efektivitas. Delapan pertanyaan audit dan kartu 12 komponen pada materi berstatus PASS berdasarkan desk review.

### 30.35.6 Verifikasi repositori dan commit

Semua file ditulis pada branch \`main\`; tidak ada branch tambahan.

- Prompt audit awal: \`082b6cfdb3bb26cdafc300a91f4b091aff0eb113\`
- Materi generasi awal: \`fe4c0e72c391351d0d85efad4c3c7d63d910f58b\`
- Revisi audit materi: \`d837f8f408b1916dbff9f1d4735d38689ae06ad1\`
- Blob materi final: \`a28a84154e60f2584829c28507ade0a4d79a2162\`

### 30.35.7 Batas dan tindak lanjut

- **Selesai:** materi inti SPLDV, prompt audit, desk audit matematis, dan pencatatan acuan.
- **Belum dilakukan:** pilot siswa, pengukuran waktu/akurasi/retensi/transfer empiris, aset SVG, integrasi LMS/H5P, deployment, dan provisioning cloud.
- HTML asli tidak diubah. Tidak ada branch tambahan.
- Berikutnya pada roadmap Bab 2 adalah 2.5 Fungsi; 2.6 Barisan dan Deret menyusul sesuai dependensi P3/P5/P6.


## 30.36 Generasi dan audit desain SMP batch keempat — 2.5 Fungsi dan 2.6 Barisan dan Deret (30 Desember 2026)

**Status batch: SELESAI — 2/2 materi dan 2/2 prompt audit dibuat, diperiksa, direvisi, dan diverifikasi dari branch \`main\`; kedua materi berstatus LULUS AUDIT DESAIN.** Ini adalah desk audit desain dan verifikasi matematis, bukan pilot atau validasi empiris pada siswa.

### 30.36.1 Acuan dan pattern yang dibaca sebelum generasi

1. Dokumen acuan utama dibaca kembali, termasuk §5–§9, §27.3, §27.6–§27.10, §28.2–§28.6, §30.12, §30.21, §30.32.8–§30.32.11, dan hasil batch §30.35.
2. Materi SMP 2.3 SPLDV dan prompt audit terakhir dibaca sebagai pattern SMP terbaru: peta sumber, tujuan, diagnostik adaptif, konsep/representasi, DITANYAKAN/DIKETAHUI/Tiga Langkah Dasar, PASS, strategi cepat setelah PASS, latihan/kunci, miskonsepsi, batas, kisi-kisi, transfer, riset, audit delapan pertanyaan dan kartu 12 komponen.
3. Materi SD 3.2 Interpretasi Data dan prompt audit terakhir dibaca untuk pola bahasa siswa, batas klaim, audit isi aktual, dan urutan Three-Step Solutive Learning.
4. Materi SMP 2.4 Bentuk Aljabar dan 2.1 Persamaan Linear Satu Variabel dibaca untuk kesinambungan P3 variabel/substitusi, P5 koordinat, dan operasi aljabar.
5. HTML asli \`rangkuman materi tka matematika SMP.html\` diperiksa pada bagian 2.5 dan 2.6. Kedua topik hanya muncul sebagai judul dalam daftar subbab; tidak ditemukan uraian materi, contoh, atau latihan. HTML sumber tidak diubah.
6. Prompt audit khusus fungsi dan barisan/deret dibuat sebelum materi, berisi batas cakupan, fokus matematis, delapan pertanyaan audit, rubrik strategi, kartu 12 komponen, dan gerbang tindakan.

### 30.36.2 Rekonsiliasi TKA dan CP

Matriks resmi Pusmendik TKA Matematika SMP diperiksa pada 30 Desember 2026:
- **Fungsi:** relasi dan fungsi (domain, kodomain, range), serta penyajiannya.
- **Barisan dan Deret:** barisan berhingga bilangan dan deret berhingga bilangan.

Level kognitif pada matriks mencakup pengetahuan/pemahaman, aplikasi, dan penalaran. CP Fase D (Kepka BSKAP 046/H/KR/2025) dipakai terpisah sebagai konteks pembelajaran:
- relasi/fungsi dapat disajikan melalui diagram panah, tabel, himpunan pasangan berurutan, dan grafik; CP juga menyebut pengenalan fungsi non-linear dan linear secara grafik;
- pola susunan benda dan bilangan dapat dikenali, diprediksi, dan digeneralisasi.

Batas desain:
- Bab fungsi memusatkan domain/kodomain/range, ketunggalan output, dan konversi representasi. Fungsi kuadrat, invers, komposisi, dan fungsi rasional tidak menjadi materi inti.
- Bab barisan/deret memusatkan pola berhingga, posisi suku, beda tetap sederhana, serta jumlah berhingga. Barisan/deret geometri formal, tak hingga, limit, dan sigma formal tidak menjadi materi inti.
- Batas angka/jumlah suku pada latihan adalah keputusan desain internal; matriks resmi yang diperiksa tidak menetapkan maksimum digit atau jumlah suku.

Sumber:
- Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Kepka BSKAP 046/H/KR/2025 dan Panduan Matematika Fase A–F (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
- IES/REL Algebra Toolkit: https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/intro
- Minnesota STEM Teacher Center, Patterns: https://stemtc.scimathmn.org/frameworks/221-patterns
- Carnegie Learning, Sequences Topic Overview: https://www.carnegielearning.com/shared/TX-SC/A1/A1_M01_T02_Topic_Overview_Final.pdf

### 30.36.3 Hasil generasi

| Subbab | Materi final | Prompt audit | Contoh | Latihan + kunci | Transfer | Status |
|---|---|---|---:|---:|---:|---|
| 2.5 Fungsi | \`smp/materi-final/08-fungsi.md\` | \`smp/prompt-audit/08-prompt-audit-fungsi.md\` | 6 | 18 | 4 | **LULUS AUDIT DESAIN** |
| 2.6 Barisan dan Deret | \`smp/materi-final/09-barisan-dan-deret.md\` | \`smp/prompt-audit/09-prompt-audit-barisan-dan-deret.md\` | 6 | 18 | 4 | **LULUS AUDIT DESAIN** |

Total batch: **12 contoh kerja, 36 latihan dengan 36 kunci, dan 8 tugas transfer dengan panduan jawaban.** Kedua materi memiliki diagnostik adaptif, naskah guru, pertanyaan pemandu, Three-Step, strategi cepat setelah PASS, miskonsepsi/remediasi, batas kompleksitas, kisi-kisi, riset, delapan pertanyaan audit, dan kartu 12 komponen.

### 30.36.4 Keputusan pedagogis dan strategi

**2.5 Fungsi**
- Mulai dari mesin input-output dan diagram panah; baru kemudian definisi relasi/fungsi dan notasi f(x).
- Domain adalah himpunan input, kodomain himpunan tujuan output, dan range output yang benar-benar muncul.
- Cek fungsi dilakukan per input: satu input tidak boleh memiliki dua output berbeda; output yang sama dari input berbeda tetap diperbolehkan.
- Diagram panah, tabel, pasangan berurutan, aturan, dan grafik harus saling konsisten.
- Uji garis vertikal dipakai sebagai pemeriksaan grafik, bukan sebagai pengganti definisi fungsi.
- Strategi cepat dibandingkan pada relasi yang sama: diagram panah, tabel/pasangan, dan grafik.

**2.6 Barisan dan Deret**
- Mulai dari pola konkret/visual dan selisih antar suku, lanjut ke tabel posisi-suku dan aturan simbolik.
- Bedakan nilai suku ke-n (\`aₙ\`) dari jumlah n suku pertama (\`Sₙ\`).
- Rumus \`aₙ=a₁+(n−1)d\` hanya dipakai setelah beda tetap terbukti.
- Rumus jumlah \`Sₙ=n(a₁+aₙ)/2\` hanya digunakan untuk deret aritmetika berhingga; penjumlahan langsung dan pengelompokan tetap menjadi alternatif.
- Jika pola tidak cukup menentukan satu kelanjutan, asumsi aturan harus dinyatakan.
- Head-to-head dilakukan pada deret yang sama: penjumlahan langsung, pengelompokan pasangan ujung, dan rumus.

Riset representasi:
- IES/REL menekankan perbandingan representasi dan pertanyaan yang membantu siswa menjelaskan struktur.
- Minnesota STEM Teacher Center menyarankan garis bilangan/tabel untuk menandai urutan, menemukan perubahan berulang, dan menuliskan aturan.
- Carnegie Learning menghubungkan pola visual, daftar suku, tabel, persamaan, dan grafik.
Riset tersebut mendukung pilihan desain/urutan, bukan bukti efektivitas materi Les Cadas.

### 30.36.5 Pemeriksaan matematis dan revisi

**Fungsi — pemeriksaan representatif**
- A={1,2,3}, B={2,4,6,8}, pemetaan 1→2, 2→4, 3→6 menghasilkan domain {1,2,3}, kodomain {2,4,6,8}, range {2,4,6}.
- \`{(1,3),(2,4),(3,5)}\` adalah fungsi; \`{(1,2),(1,3),(2,4)}\` bukan fungsi.
- \`{(1,5),(2,5),(3,7)}\` tetap fungsi walau output 5 berulang.
- \`f(x)=3x−2\` pada domain {0,1,2,3} menghasilkan −2,1,4,7.
- Biaya \`C(n)=2.000+4.000n\` untuk n={0,1,2,3} menghasilkan 2.000,6.000,10.000,14.000.
- Grafik dengan titik (1,2),(2,3),(3,3),(2,5) bukan fungsi y terhadap x karena garis x=2 memotong dua titik.
- Audit memperjelas kodomain pada contoh biaya dan menambahkan variasi grafik pada latihan analisis fungsi agar strategi uji garis vertikal memiliki variasi yang cukup.

**Barisan dan Deret — pemeriksaan representatif**
- 3,5,7,9 memiliki beda 2; dua suku berikutnya 11,13.
- 5,9,13,17 memiliki a₈=33.
- 30,25,20,15 memiliki a₇=0.
- 2+4+6+8+10=30.
- 3+7+11+15+19+23=78; pasangan ujung memberi 26+26+26.
- 1,3,7,13,21 memiliki beda 2,4,6,8; prediksi berikutnya 31 hanya di bawah asumsi beda berikutnya 10.
- Transfer kursi: a₈=33 dan S₈=180; transfer setoran: a₆=35.000 dan S₆=135.000.
- Audit memperjelas indeks n sebagai bilangan bulat positif dan menambahkan penjelasan bahwa pola terbatas dapat memiliki lebih dari satu aturan kelanjutan.

Semua 18 latihan/kunci pada setiap bab serta empat transfer diperiksa ulang secara aljabar/aritmetis. Tidak ditemukan kesalahan kritis yang tersisa pada pemeriksaan final.

### 30.36.6 Audit strategi

Skor 0–2 per dimensi (ketepatan, langkah, efisiensi struktural, jenjang, prasyarat, batas, cek, cakupan) adalah desk review, bukan hasil uji siswa.

| Materi | Strategi | Skor | Status |
|---|---|---:|---|
| Fungsi | Cek satu input satu output | 16/16 | Layak desain |
| Fungsi | Tabel/pasangan berurutan | 16/16 | Layak desain |
| Fungsi | Uji garis vertikal | 15/16 | Layak dengan batas |
| Barisan/Deret | Selisih berurutan | 16/16 | Layak desain |
| Barisan/Deret | Tabel posisi-suku | 16/16 | Layak desain |
| Barisan/Deret | Rumus suku ke-n | 16/16 | Layak desain |
| Barisan/Deret | Pasangan suku ujung | 16/16 | Layak desain |

Kedelapan pertanyaan audit dan kartu 12 komponen pada kedua materi berstatus PASS berdasarkan desk review. Waktu, akurasi siswa, retensi, dan transfer empiris **BELUM DIUJI**.

### 30.36.7 Verifikasi repositori dan commit

Semua file dibuat dan direvisi pada branch \`main\`; tidak ada branch tambahan.

**Prompt audit**
- Prompt 2.5 Fungsi: \`ee1bbe74cc6ca2293b364a04219312fc7bbf3ff2\`
- Prompt 2.6 Barisan dan Deret: \`2aba04a2fcddb4624e5012e698dd22ee194a463f\`

**Materi**
- Materi 2.5 awal: \`245647d45650232854cd30f4abe8e81d136753f5\`
- Revisi 2.5 akhir: \`dc13d4f2cc4a6493006fd69c6b24869aa3c2c2af\`
- Blob materi 2.5 final: \`7a76403cfb989594e31c56b2d0d75dfde379378d\`
- Materi 2.6 awal: \`165824aa2e046a7f7aa74e62dcf9cbfadb7c1a60\`
- Revisi 2.6 pola: \`9f62c86072ac1d2107dc1e30ad30c59bed41cda2\`
- Revisi 2.6 indeks: \`3af058fd8c4fd0d8b3168a6dae7d065b9a464cb7\`
- Blob materi 2.6 final: \`0d1c333fee23a71d7ac39def3a54c29eb91eee08\`

Blob prompt final:
- 2.5: \`57938c927202e9dd2a48970283361620ea3b3691\`
- 2.6: \`96aabadea60f11b30876d129f2110dfd9d683f19\`

### 30.36.8 Batas dan tindak lanjut

- **Selesai:** materi 2.5 dan 2.6, dua prompt audit, desk audit matematika, dan pembaruan acuan.
- **Belum dilakukan:** pilot siswa, pengukuran waktu/akurasi/retensi/transfer empiris, aset SVG terpisah, integrasi LMS/H5P, deployment, dan provisioning cloud.
- HTML sumber tidak diubah. Tidak ada branch tambahan.
- Bab 2.4, 2.1, 2.2, 2.3, 2.5, dan 2.6 kini sudah memiliki materi final dan prompt audit. Tindak lanjut yang masuk akal adalah audit silang seluruh Bab 2 untuk konsistensi istilah, dependensi, dan jalur diagnostik, bukan langsung mengklaim seluruh materi telah diuji di kelas.


## 30.37 Generasi dan audit desain SMP batch kelima — 3.1 Sudut, 3.2 Teorema Pythagoras, 3.3 Kekongruenan dan Kesebangunan (31 Desember 2026)

**Status batch: SELESAI — 3/3 materi dan 3/3 prompt audit dibuat, diperiksa, dan diverifikasi pada branch main.** Ketiga materi berstatus LULUS AUDIT DESAIN berdasarkan desk review dan pemeriksaan matematis; ini bukan pilot atau validasi empiris pada siswa.

### 30.37.1 Acuan dan rekonsiliasi sebelum generasi

1. Dokumen acuan utama dibaca kembali, termasuk standar sumber/cakupan, §27 strategi cepat, §28 audit 12 komponen, §30.12 audit delapan pertanyaan, §30.21, §30.32.8–§30.32.11, dan hasil batch §30.36.
2. Materi SMP 2.5 Fungsi dan 2.6 Barisan dan Deret beserta prompt audit dibaca sebagai pattern editorial dan audit terbaru: diagnostik adaptif SIAP/HAMPIR SIAP/PERLU PEMATANGAN, remediasi selektif, Three-Step, PASS, strategi cepat bersyarat, latihan, transfer, audit 8 pertanyaan, kartu 12 komponen.
3. HTML asli rangkuman materi TKA Matematika SMP diperiksa pada 3.1–3.3. Bagian 3.1 Sudut dan 3.2 Pythagoras memiliki materi awal dan contoh; 3.3 Kesebangunan hanya berupa judul tanpa uraian/contoh/latihan. Materi 3.1–3.2 diperluas dan dikoreksi secara editorial; 3.3 dibangun sebagai unit mandiri. HTML tidak diubah.
4. Matriks resmi Pusmendik TKA SMP diperiksa kembali pada 31 Desember 2026. Cakupan eksplisit:
   - 3.1: hubungan sudut pada dua garis berpotongan dan dua garis sejajar yang dipotong transversal, termasuk sudut dalam segitiga;
   - 3.2: Teorema Pythagoras;
   - 3.3: kekongruenan dan kesebangunan bangun datar.
   Kompetensi menuntut pemahaman, aplikasi, dan penalaran. Matriks juga menampilkan stimulus geometri visual/kontekstual, termasuk rangka jembatan dan penalaran kesebangunan segitiga.
5. CP Fase D dan Panduan Matematika Fase A–F digunakan sebagai konteks kurikulum secara terpisah dari cakupan eksplisit TKA. Keputusan jumlah latihan, bentuk diagnostik, dan batas angka adalah desain internal Les Cadas.

Sumber utama:
- Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- Perka BSKAP 047/H/AN/2025: https://pusmendik.kemendikdasmen.go.id/tka/page/download_file/700298_47
- Kepka BSKAP 046/H/KR/2025 dan Panduan Matematika Fase A–F (2025).
- Kemendiknas/Kemendikdasmen, Pembelajaran Kesebangunan di SMP: https://repositori.kemendikdasmen.go.id/15144/1/11.PEMBELAJARAN%20KESEBANGUNAN%20DI%20SMP.pdf

### 30.37.2 Hasil generasi

| Subbab | Materi final | Prompt audit | Contoh | Latihan + kunci | Transfer | Status |
|---|---|---|---:|---:|---:|---|
| 3.1 Sudut | smp/materi-final/10-sudut.md | smp/prompt-audit/10-prompt-audit-sudut.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |
| 3.2 Pythagoras | smp/materi-final/11-teorema-pythagoras.md | smp/prompt-audit/11-prompt-audit-teorema-pythagoras.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |
| 3.3 Kongruen dan Sebangun | smp/materi-final/12-kekongruenan-dan-kesebangunan.md | smp/prompt-audit/12-prompt-audit-kekongruenan-dan-kesebangunan.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |

Total batch: **18 contoh kerja, 54 latihan beserta 54 kunci, dan 12 tugas transfer dengan panduan jawaban.** Setiap materi memuat tujuan, prasyarat/diagnostik adaptif, naskah guru, pertanyaan pemandu, Three-Step, strategi cepat, miskonsepsi/remediasi, batas kompleksitas, kisi-kisi, PASS, riset/keputusan desain, audit delapan pertanyaan, dan kartu 12 komponen.

### 30.37.3 Keputusan cakupan dan pedagogi

**3.1 Sudut**
- Memisahkan relasi pada garis berpotongan dari sifat yang hanya sah jika garis sejajar.
- Meliputi bertolak belakang, berpelurus, sehadap, dalam/luar berseberangan, dalam/luar sepihak, dan jumlah sudut segitiga.
- Menegaskan bahwa tampilan gambar saja bukan bukti garis sejajar.
- Rantai penalaran harus menyebut alasan pada setiap langkah.

**3.2 Teorema Pythagoras**
- Teorema hanya digunakan pada segitiga siku-siku.
- Hipotenusa adalah sisi di depan sudut 90° dan merupakan sisi terpanjang.
- Memisahkan kuadrat panjang dari panjang sisi; setelah memperoleh c², ambil akar positif.
- Tripel Pythagoras dan kelipatannya merupakan strategi bantu yang diverifikasi, bukan pengganti pemahaman.
- Menyamakan satuan sebelum menghitung dan membedakan bentuk akar eksak dari desimal pendekatan.

**3.3 Kekongruenan dan Kesebangunan**
- Kongruen berarti bentuk dan ukuran sama; sebangun berarti bentuk sama dengan sisi bersesuaian sebanding.
- Urutan titik/korespondensi ditetapkan sebelum membandingkan sisi.
- Kriteria kongruen: SSS, SAS, ASA/AAS; SSA bukan kriteria umum.
- Kriteria kesebangunan: AA, SSS sebanding, SAS dengan sudut apit sama.
- AAA cukup untuk kesebangunan, bukan kongruensi.
- Faktor skala panjang k menghasilkan faktor skala luas k².

### 30.37.4 Pemeriksaan matematis dan auto-audit

Pemeriksaan representatif dan hitung ulang seluruh 18 latihan/kunci dan 4 panduan transfer per materi:
- Sudut: 180°−118°=62°; 180°−112°=68°; (2x+20)+(x+10)=180 memberi x=50; 2x+3x+60=180 memberi x=24; sudut bertolak belakang 4x−5=75 memberi x=20; hubungan sudut pada garis sejajar hanya digunakan jika sejajar diberikan.
- Pythagoras: 6-8-10; 5-12-13; tangga 5-3-4; diagonal 9-12-15; √74≈8,60; √97≈9,85; diagonal persegi panjang 8-15-17. Sisi 6,7,10 bukan tripel siku-siku karena 36+49≠100.
- Kongruensi/kesebangunan: faktor panjang 6/4=1,5; faktor luas untuk rasio 2:5 adalah 4:25; 81 cm² dengan faktor panjang 1/3 menjadi 9 cm²; persegi panjang 4×6 dan 6×9 sebangun dengan faktor 1,5; luas 20 cm² pada skala 2:3 menjadi 45 cm².

**Auto-audit struktur repositori:** keenam file di-fetch ulang dari main. Ketiga materi masing-masing berisi 6 contoh, 18 latihan, 18 kunci, dan 4 transfer. Ketiga prompt memuat hierarki sumber, batas cakupan, fokus matematis, audit delapan pertanyaan, rubrik strategi, kartu 12 komponen, dan gerbang tindakan. Cross-audit memeriksa kesinambungan: relasi sudut/segitiga mendukung prasyarat kesebangunan AA; Pythagoras dipertahankan sebagai kompetensi geometri terpisah; rasio menjadi prasyarat utama 3.3.

**Catatan:** skor strategi pada materi adalah desk-review desain (0–2 per dimensi, maksimum 16), bukan hasil pengukuran siswa. Waktu, akurasi, retensi, beban kognitif, dan transfer empiris **BELUM DIUJI**. Audit ini tidak menggantikan pilot siswa.

### 30.37.5 Skor strategi desk review

| Materi | Strategi | Skor | Status |
|---|---|---:|---|
| Sudut | Bertolak belakang/berpelurus | 16/16 | Layak desain |
| Sudut | Relasi garis sejajar | 16/16 | Layak desain |
| Sudut | Jumlah sudut segitiga | 16/16 | Layak desain |
| Sudut | Rantai relasi | 15/16 | Layak dengan tuntutan alasan |
| Pythagoras | Rumus langsung | 16/16 | Layak desain |
| Pythagoras | Tripel/kelipatan | 16/16 | Layak desain |
| Pythagoras | Selisih kuadrat | 16/16 | Layak desain |
| Pythagoras | Estimasi akar | 15/16 | Layak dengan batas aproksimasi |
| Kongruen/sebangun | Korespondensi | 16/16 | Layak desain |
| Kongruen/sebangun | Kriteria kongruensi | 15/16 | Layak dengan batas SSA |
| Kongruen/sebangun | Kriteria kesebangunan | 16/16 | Layak desain |
| Kongruen/sebangun | Rasio sisi/faktor skala | 16/16 | Layak desain |
| Kongruen/sebangun | Rasio luas k² | 16/16 | Layak desain |

### 30.37.6 Verifikasi repositori dan commit

Semua file dibuat pada branch main. Branch search mengembalikan hanya branch main; tidak ada branch tambahan.

**Prompt audit**
- 3.1 Sudut: commit d2e3978ba76d957101b7ce913e0108224e645851; blob final e633dbf4bf075fb89212006fd95b752f4670d89d.
- 3.2 Pythagoras: commit 87a06282bbe9388038a8eac45922c0bb189f9c5c; blob final f42457af99cff9f408c090c972dbcb42c5854ba0.
- 3.3 Kongruen/sebangun: commit 6e621fa7d1b17eb87610d9924c107a002bd1d086; blob final b438752fc4257aad4becf2002bb935cc3eb8bf76.

**Materi**
- 3.1 Sudut: commit e6adbdb989e77041db8277d34cb1514125dc5f6a; blob final 3e6b8809698517014edc81f079a9bfdc17e2206e.
- 3.2 Pythagoras: commit cd5891848aee1dec55a2e9bf897d0ba75bd4c08f; blob final 36a07771e3b87e5d965f1c32ff77f8769161d6a5.
- 3.3 Kongruen/sebangun: commit fe6f53fc8dcf2ec8a686f2898609705789b12fb8; blob final 9a77903350100437f655a1687dadc2b60f5da374.

### 30.37.7 Batas dan tindak lanjut

- **Selesai:** 3 materi, 3 prompt audit, desk audit matematis, auto-audit struktur, cross-audit, dan pembaruan acuan utama.
- **Belum dilakukan:** pilot siswa, pengukuran empiris waktu/akurasi/retensi/transfer, aset SVG/diagram terpisah, integrasi LMS/H5P, deployment, dan provisioning cloud.
- HTML sumber tidak diubah. Tidak ada branch tambahan.
- Batch berikutnya mengikuti urutan bab geometri pada acuan; sebelum generasi, periksa kembali matriks resmi dan sumber HTML serta pola materi/prompt terbaru.


## 30.38 Generasi dan auto-audit desain SMP batch keenam — 3.4 Bangun Ruang, 3.5 Transformasi Geometri, 3.6 Luas dan Volume Bangun Ruang (31 Desember 2026)

**Status batch: SELESAI — 3/3 materi dan 3/3 prompt audit dibuat, di-fetch ulang dari main, dan lolos auto-audit struktur serta desk audit matematis.** Status ini adalah audit desain, bukan validasi empiris siswa.

### 30.38.1 Acuan dan pemeriksaan sebelum generasi

1. Dokumen acuan utama dibaca terlebih dahulu, termasuk standar sumber/cakupan, §27 strategi cepat, §28 kartu audit 12 komponen, §30.12, §30.21, §30.32, dan hasil batch §30.36–§30.37.
2. Materi dan prompt terbaru 3.3 Kekongruenan dan Kesebangunan serta 3.2 Pythagoras dibaca sebagai pattern. Pola yang diterapkan: status/cakupan, diagnostik adaptif SIAP/HAMPIR SIAP/PERLU PEMATANGAN, remediasi selektif, naskah guru, Three-Step, strategi cepat setelah PASS, miskonsepsi, batas, kisi-kisi, transfer, riset, delapan pertanyaan audit, dan kartu 12 komponen.
3. HTML asli rangkuman materi TKA Matematika SMP diperiksa pada 3.4–3.6. Bagian 3.4 memuat unsur bangun ruang dan jaring-jaring secara singkat, tetapi menyatakan selimut kerucut selalu setengah lingkaran; dikoreksi menjadi juring lingkaran dengan panjang busur sama dengan keliling alas. Bagian 3.5 memuat translasi/refleksi/dilatasi tetapi belum memberi aturan rotasi yang lengkap; materi melengkapi pusat, sudut, arah, dan aturan koordinat. Bagian 3.6 memuat tabung, kerucut, bola; prioritas materi direkonsiliasi terhadap matriks TKA aktif. HTML tidak diubah.
4. Matriks resmi Pusmendik TKA SMP diperiksa kembali. Klasifikasi yang digunakan:
   - **3.4:** jaring-jaring prisma, tabung, limas, dan kerucut adalah muatan eksplisit TKA.
   - **3.5:** transformasi tunggal berupa refleksi, translasi, rotasi, dan dilatasi pada titik, garis, dan bangun datar adalah muatan eksplisit TKA.
   - **3.6:** volume prisma, limas, dan bola adalah muatan eksplisit TKA. Matriks yang diperiksa tidak menyebut luas permukaan bangun ruang atau volume tabung/kerucut sebagai butir eksplisit pada sub-elemen Pengukuran.
5. Panduan Matematika Fase A–F 2025 lebih luas: mencakup luas permukaan dan volume prisma, tabung, bola, limas, dan kerucut serta perubahan proporsional. Materi menandai cakupan CP/pendukung ini secara terpisah, tidak menyatakannya sebagai daftar inti eksplisit TKA.

Sumber:
- Pusmendik, Kerangka TKA Matematika SMP: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- Perka BSKAP Nomor 47 Tahun 2025, tabel elemen Geometri dan Pengukuran: https://pusmendik.kemendikdasmen.go.id/tka/page/download_file/700298_47
- Kepka BSKAP 046/H/KR/2025, Panduan Matematika Fase A–F 2025: https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
- Minnesota STEM Teacher Center, Geometric Transformations: https://stemtc.scimathmn.org/frameworks/433-geometric-transformations
- Fife et al., A Learning Progression for Geometric Transformations (2019): https://onlinelibrary.wiley.com/doi/full/10.1002/ets2.12236

### 30.38.2 Hasil generasi

| Subbab | Materi final | Prompt audit | Contoh | Latihan + kunci | Transfer | Status |
|---|---|---|---:|---:|---:|---|
| 3.4 Jaring-Jaring Bangun Ruang | smp/materi-final/13-jaring-jaring-bangun-ruang.md | smp/prompt-audit/13-prompt-audit-jaring-jaring-bangun-ruang.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |
| 3.5 Transformasi Geometri | smp/materi-final/14-transformasi-geometri.md | smp/prompt-audit/14-prompt-audit-transformasi-geometri.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |
| 3.6 Luas dan Volume Bangun Ruang | smp/materi-final/15-luas-dan-volume-bangun-ruang.md | smp/prompt-audit/15-prompt-audit-luas-dan-volume-bangun-ruang.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |

Total batch: **18 contoh kerja, 54 latihan dengan 54 kunci, dan 12 tugas transfer dengan panduan jawaban.** Setiap materi mempunyai diagnostik adaptif, naskah guru, Three-Step, strategi cepat bersyarat, miskonsepsi/remediasi, batas kompleksitas, kisi-kisi, gerbang PASS, riset/keputusan desain, delapan pertanyaan audit, dan kartu 12 komponen.

### 30.38.3 Keputusan cakupan dan pedagogi

**3.4 Jaring-jaring Bangun Ruang**
- Prisma: dua alas kongruen dan bidang sisi tegak sesuai jumlah sisi alas.
- Limas: satu alas dan segitiga sisi tegak sebanyak sisi alas.
- Tabung: dua lingkaran dan satu persegi panjang; panjang persegi panjang sama dengan keliling lingkaran alas.
- Kerucut: satu lingkaran dan satu juring; busur juring sama dengan keliling alas. Selimut tidak selalu setengah lingkaran.
- Jumlah komponen saja tidak cukup untuk membuktikan susunan merupakan jaring-jaring sah; pertemuan rusuk, celah, dan tumpang tindih harus diuji.

**3.5 Transformasi Geometri**
- Translasi menerapkan vektor sama pada semua titik.
- Refleksi membedakan sumbu-X, sumbu-Y, dan garis y=x.
- Rotasi harus menyebut pusat, sudut, dan arah; rumus pusat O tidak dipakai untuk pusat lain.
- Dilatasi harus menyebut pusat dan faktor k; panjang berubah dengan |k| dan luas dengan k².
- Transformasi tunggal menjadi inti; komposisi dan matriks merupakan pengayaan.

**3.6 Luas dan Volume Bangun Ruang**
- Prioritas eksplisit TKA: volume prisma (L_alas×tinggi tegak), limas (1/3×L_alas×tinggi tegak), dan bola (4/3πr³).
- Luas permukaan menggunakan satuan persegi; volume menggunakan satuan kubik.
- Diameter bola harus dibagi dua untuk memperoleh jari-jari.
- Luas permukaan serta volume tabung/kerucut dan luas permukaan bangun lain ditempatkan sebagai CP/pendukung, tidak disamakan dengan daftar volume eksplisit TKA.
- Perubahan semua ukuran linear dengan faktor k mengubah volume dengan faktor k³.

### 30.38.4 Pemeriksaan matematis dan auto-audit

**Pemeriksaan jaring-jaring**
- Prisma segitiga: 2 segitiga + 3 persegi panjang; prisma segienam: 2 segienam + 6 persegi panjang.
- Limas segitiga: 4 bidang; limas segiempat: 1 persegi + 4 segitiga.
- Tabung r=7 cm: keliling alas dan panjang selimut 44 cm; r=3 cm: panjang 6π cm.
- Kerucut r=3 cm, garis pelukis 5 cm: busur 6π cm dan sudut pusat 216°; bukan 180°.
- Jaring-jaring tabung dengan panjang selimut 30 cm dan keliling alas 31,4 cm tidak cocok.

**Pemeriksaan transformasi**
- Translasi T(−4,5) pada (3,−2) menghasilkan (−1,3).
- Refleksi sumbu-Y pada (−3,4) menghasilkan (3,4); refleksi y=x pada (2,−5) menghasilkan (−5,2).
- Rotasi 90° berlawanan arah jarum jam pada (4,1) menghasilkan (−1,4); rotasi 180° pada (−2,3) menghasilkan (2,−3).
- Dilatasi k=1/2 pada (−2,3) menghasilkan (−1,3/2); k=−1/2 pada (−4,2) menghasilkan (2,−1).
- Segitiga latihan dengan luas awal 2 satuan² dan k=3 memiliki luas bayangan 18 satuan².
- Seluruh 18 kunci transformasi diperiksa terhadap aturan dan parameter yang dinyatakan.

**Pemeriksaan volume**
- Prisma 24×10=240 cm³; prisma segitiga L_alas=24 cm² dan tinggi 12 cm menghasilkan 288 cm³.
- Limas 1/3×60×9=180 cm³; limas persegi 1/3×36×10=120 cm³.
- Bola r=3 cm menghasilkan 36π cm³; bola d=14 cm, r=7 cm menghasilkan 1372π/3 cm³ = 4312/3 cm³ jika π=22/7.
- Prisma segitiga latihan: L_alas=30 cm², tinggi 8 cm, volume 240 cm³.
- Limas alas persegi sisi 8 cm, tinggi 12 cm, volume 256 cm³.
- Bola r=5 cm: 500π/3 cm³ ≈ 523,33 cm³ untuk π=3,14.
- Rasio jari-jari bola 2:4 menghasilkan rasio volume 1:8; skala linear 3 menghasilkan volume 27 kali.
- Seluruh 18 kunci volume diperiksa; satuan luas/volume dibedakan.

**Auto-audit struktur:** keenam file di-fetch ulang dari branch main. Ketiga materi masing-masing terdeteksi memiliki tepat 6 contoh, 18 latihan, 18 kunci, dan 4 transfer. Semua materi memuat komponen diagnostik, naskah guru, strategi cepat, miskonsepsi, batas kompleksitas, kisi-kisi, PASS, riset, audit 8 pertanyaan, dan kartu 12 komponen. Ketiga prompt memuat hierarki sumber, cakupan, fokus audit matematis, delapan pertanyaan, rubrik strategi §27, kartu 12 komponen §28, dan gerbang larangan branch/HTML/H5P/deploy/cloud.

### 30.38.5 Skor strategi desk review

Skor 0–2 per dimensi (ketepatan, langkah, efisiensi, jenjang, prasyarat, batas, cek, cakupan; maksimum 16). Ini penilaian desain, bukan data hasil siswa.

| Materi | Strategi | Skor | Status |
|---|---|---:|---|
| Jaring-jaring | Hitung komponen | 16/16 | Layak desain |
| Jaring-jaring | Cocokkan keliling | 16/16 | Layak desain |
| Jaring-jaring | Uji lipatan/rusuk | 16/16 | Layak desain |
| Jaring-jaring | Visualisasi model | 15/16 | Layak dengan manipulatif |
| Transformasi | Translasi vektor | 16/16 | Layak desain |
| Transformasi | Refleksi | 16/16 | Layak desain |
| Transformasi | Rotasi pusat O | 15/16 | Layak dengan penegasan arah |
| Transformasi | Dilatasi pusat O | 16/16 | Layak desain |
| Volume | Prisma L_alas×t | 16/16 | Layak desain |
| Volume | Limas sepertiga prisma | 16/16 | Layak desain |
| Volume | Bola 4/3πr³ | 16/16 | Layak desain |
| Volume | Skala volume k³ | 16/16 | Layak desain |

### 30.38.6 Verifikasi repositori dan commit

Seluruh enam file dibuat pada branch main. Branch search setelah pembuatan hanya mengembalikan branch main.

**Materi**
- 3.4 Jaring-jaring: commit b5f14282e9a30e9846bad96eb4f292102fb51677; blob final ca6180a91ea41345f5b09697b88f7f942648ca95.
- 3.5 Transformasi: commit 4946857ee2868d215253df0c625e5ede89e24014; blob final 111384ecdb3e4ac81f0d16007e84e82c1a8db015.
- 3.6 Luas/Volume: commit 66b73acc7c76f8135ececb85102bda4c1975a1dc; blob final 69d67a86e676f70eb5a985c0ce42aec417ab59dc.

**Prompt audit**
- 3.4 Jaring-jaring: commit 6a048b33fc50180ddef3f5637d86ff4f76f59fbd; blob final 8615ad996d26f5da9181ec586b4ed0c3352af43f.
- 3.5 Transformasi: commit d562300aa64bbdeb3699aa5fbbdf7fddf95551ff; blob final 3e35c66fc5eaf41769a78f1e0491bdbc63782bf5.
- 3.6 Luas/Volume: commit 2ac9e409e1aa47307b502c2a0705fb2899501070; blob final bb7c78cc338766b279d8c0dcd7efb4b88393d9ec.

### 30.38.7 Batas dan tindak lanjut

- **Selesai:** 3 materi, 3 prompt audit, pemeriksaan matematis, auto-audit struktur, rekonsiliasi cakupan TKA/CP, dan pembaruan acuan utama.
- **Belum dilakukan:** pilot siswa, pengukuran empiris waktu/akurasi/retensi/transfer, validasi visual fisik oleh siswa/guru, aset SVG terpisah, integrasi LMS/H5P, deployment, dan provisioning cloud.
- HTML sumber tidak diubah. Tidak ada branch tambahan.
- Batch geometri 3.4–3.6 telah selesai pada tingkat desain. Sebelum aktivitas visual diproduksi untuk LMS, uji lipatan jaring-jaring dengan model fisik dan uji diagram koordinat/transformasi agar representasi tidak ambigu.


## 30.39 Generasi dan auto-audit desain SMP batch ketujuh — 4.1 Statistika dan 4.2 Peluang (31 Desember 2026)

**Status batch: SELESAI — 2/2 materi dan 2/2 prompt audit dibuat, di-fetch ulang dari main, dan lolos auto-audit struktur serta desk audit matematis.** Status ini bukan validasi empiris siswa.

### 30.39.1 Acuan dan pemeriksaan sebelum generasi

1. Dokumen acuan utama dibaca terlebih dahulu, khususnya §5–§10, §27 (standar validasi cara cepat), §28 (hierarki sumber dan audit), §30.12 (delapan pertanyaan), §30.21 (Three-Step Solutive Learning), §30.32 (diagnostik adaptif), dan §30.36–§30.38.
2. Materi dan prompt terakhir SMP 3.6 Luas dan Volume Bangun Ruang dibaca ulang sebagai pola generasi terbaru. Pola yang diterapkan: batas cakupan TKA/CP, tujuan terukur, diagnostik SIAP/HAMPIR SIAP/PERLU PEMATANGAN, remediasi selektif, naskah guru, Three-Step, gerbang PASS, strategi cepat hanya setelah PASS, contoh, latihan bertingkat, kunci, miskonsepsi, batas kompleksitas, kisi-kisi, transfer, riset, delapan pertanyaan audit, dan kartu 12 komponen.
3. HTML asli bagian 4.1 dan 4.2 diperiksa:
   - 4.1 sudah mengenalkan mean, median, modus, range, tetapi hanya contoh satu kelompok. Unit diperluas ke pembacaan tabel/diagram, frekuensi, perbandingan kelompok, pengaruh pencilan, dan interpretasi.
   - 4.2 sudah memuat ruang sampel, peluang teoretis, dan frekuensi harapan; frekuensi relatif/empiris belum dijelaskan. Unit memperluasnya dan membedakan model teoretis, hasil eksperimen, serta frekuensi harapan.
   - HTML asli tidak diubah.
4. Matriks resmi Pusmendik TKA Matematika SMP yang diperiksa memuat:
   - **Data:** perumusan pertanyaan untuk mendapatkan data; penyajian dan interpretasi; penentuan/penaksiran mean, median, modus, range; perbandingan ukuran pemusatan dan penyebaran beberapa kelompok. Penyajian meliputi tabel, diagram batang, diagram garis, dan diagram lingkaran.
   - **Peluang:** peluang dan frekuensi relatif dari kejadian tunggal.
   Kompetensi diukur pada level pengetahuan/pemahaman, aplikasi, dan penalaran.
5. Frekuensi harapan dipertahankan sebagai pendukung desain karena muncul pada HTML awal, tetapi tidak diklaim sebagai butir eksplisit terpisah dalam matriks TKA yang diperiksa. Peluang gabungan, permutasi/kombinasi, kuartil/IQR, simpangan baku, dan inferensi formal tidak dijadikan inti.

Sumber:
- Pusmendik, Kerangka TKA Matematika SMP (elemen Data dan Peluang): https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- Perka BSKAP Nomor 047/H/AN/2025, Kerangka Asesmen TKA SD/MI dan SMP/MTs: https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
- Pennsylvania Department of Education, Measures of Center and Spread: https://www.pdesas.org/ContentWeb/Content/Content/6142/Lesson
- Minnesota STEM Teacher Center, Probability Experiments: https://stemtc.scimathmn.org/frameworks/641b-probability-experiments
- New Brunswick Grade 7 Mathematics Curriculum Guide, theoretical and experimental probability: https://www2.gnb.ca/content/dam/gnb/Departments/ed/pdf/K12/curric/Math/Math-Grade7.pdf

### 30.39.2 Hasil generasi

| Subbab | Materi final | Prompt audit | Contoh | Latihan + kunci | Transfer | Status |
|---|---|---|---:|---:|---:|---|
| 4.1 Statistika | smp/materi-final/16-statistika-pengolahan-data.md | smp/prompt-audit/16-prompt-audit-statistika-pengolahan-data.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |
| 4.2 Peluang | smp/materi-final/17-peluang.md | smp/prompt-audit/17-prompt-audit-peluang.md | 6 | 18 | 4 | LULUS AUDIT DESAIN |

Total batch: **12 contoh kerja, 36 latihan dengan 36 kunci, dan 8 tugas transfer dengan panduan jawaban.** Kedua materi memiliki diagnostik adaptif, Three-Step, gerbang PASS, strategi cepat bersyarat, miskonsepsi/remediasi, batas kompleksitas, kisi-kisi, riset, audit delapan pertanyaan, dan kartu 12 komponen.

### 30.39.3 Keputusan cakupan dan strategi

**4.1 Statistika**
- Memperluas ukuran satu dataset menjadi pembacaan/interpretasi tabel dan diagram serta perbandingan dua kelompok.
- Menggunakan mean = total/n dan Σfx/Σf untuk tabel frekuensi diskret.
- Median selalu memerlukan pengurutan; pada tabel frekuensi, gunakan frekuensi kumulatif untuk menemukan posisi tengah.
- Modus adalah nilai/kategori dengan frekuensi tertinggi; dapat lebih dari satu atau tidak ada modus tunggal.
- Range = maksimum−minimum, tetapi tidak menggambarkan seluruh distribusi.
- Mean acuan sahih karena jika x_i=a+d_i, maka mean=a+(Σd_i)/n; penyimpangan harus bertanda.
- Nilai ekstrem dapat memengaruhi mean/range lebih kuat daripada median. Interpretasi harus dibatasi oleh data.

**4.2 Peluang**
- Rumus peluang teoretis n(A)/n(S) digunakan hanya bila hasil dasar sama mungkin.
- Peluang berada pada interval 0–1; komplemen memenuhi P(Aᶜ)=1−P(A).
- Frekuensi relatif empiris=f/n dengan penyebut total percobaan.
- Peluang teoretis, frekuensi relatif, dan frekuensi harapan dibedakan secara eksplisit.
- Frekuensi harapan n×p adalah perkiraan/rata-rata, bukan jaminan hasil aktual.
- Klaim kestabilan frekuensi relatif pada jumlah percobaan besar dijelaskan sebagai kecenderungan, bukan kepastian pada setiap rangkaian.

### 30.39.4 Pemeriksaan matematis dan auto-audit

**Statistika — hitung ulang representatif**
- Data 6,7,7,8,10: jumlah 38, mean 7,6, median 7, modus 7, range 4.
- Data 12,14,15,15,18,22: jumlah 96, mean 16, median 15, modus 15, range 10.
- Tabel nilai 60(f=2),70(f=3),80(f=4),90(f=1): n=10, Σfx=740, mean 74, median 75, modus 80.
- Kelompok A 6,7,7,8,9 dan B 6,7,7,8,20: mean 7,4 vs 9,6; median sama 7; range 3 vs 14.
- Mean lima nilai 80 berarti total 400; jika empat nilai berjumlah 320, nilai kelima 80.
- Latihan perbandingan: kelompok A mean/median 7 dan range 4; kelompok B mean/median 7 dan range 6.
- Data latihan 4,5,5,6,30 memiliki mean 10 dan median 5; pencilan menaikkan mean.
- Perbandingan latihan 17: A mean 8,8, median 9, modus 8 dan 9, range 2; B mean 8,8, median 9, tidak ada modus tunggal, range 13.
- Seluruh 18 kunci dan empat transfer diperiksa ulang. Diagram sumbu terpotong harus dibaca melalui label/skala, bukan tinggi visual semata.

**Peluang — hitung ulang representatif**
- Dadu genap: 3/6=1/2; bola biru dari 4 merah,3 biru,1 hijau: 3/8.
- Komplemen bukan kelipatan 5 pada kartu 1–10: 1−2/10=4/5.
- 18 rusak dari 200: frekuensi relatif 0,09 atau 9%.
- 48 angka dari 100 lemparan: frekuensi relatif 0,48, dibandingkan peluang teoretis koin 0,5 tanpa klaim harus sama.
- Peluang 1/6 dalam 120 percobaan: frekuensi harapan 20, bukan jumlah pasti.
- Latihan 24/80=0,3; 7/140=0,05; 36/240=0,15; p=0,2 pada 150 percobaan memberi frekuensi harapan 30.
- Peluang 2/5 dibanding frekuensi empiris 45/100=0,45 memiliki selisih 0,05.
- Peluang 3/10 pada 200 percobaan memberi harapan 60; aktual tidak harus tepat 60.
- Seluruh 18 kunci dan empat transfer diperiksa ulang; asumsi hasil sama mungkin, pembilang/penyebut, dan batas inferensi sampel ditandai.

**Auto-audit repositori:** keempat file di-fetch ulang dari main. Masing-masing materi terdeteksi memiliki tepat 6 contoh, 18 latihan, 18 kunci, dan 4 transfer. Kedua materi memuat diagnostik adaptif, Three-Step, strategi cepat, PASS, riset, delapan pertanyaan audit, dan kartu 12 komponen. Kedua prompt audit memuat hierarki sumber, cakupan, fokus matematis, delapan pertanyaan, rubrik §27, kartu §28, dan gerbang larangan branch/HTML/H5P/deploy/cloud. Branch search mengembalikan hanya main.

### 30.39.5 Skor strategi desk review

Skor 0–2 per dimensi (ketepatan, langkah, efisiensi, jenjang, prasyarat, batas, cek, cakupan; maksimum 16). Ini desk review desain, bukan data siswa.

| Materi | Strategi | Skor | Status |
|---|---|---:|---|
| Statistika | Mean total/frekuensi | 16/16 | Layak desain |
| Statistika | Mean nilai acuan | 16/16 | Layak dengan penyimpangan bertanda |
| Statistika | Median posisi/frekuensi kumulatif | 16/16 | Layak desain |
| Statistika | Modus frekuensi | 16/16 | Layak desain |
| Statistika | Banding pusat dan range | 15/16 | Layak dengan batas range |
| Peluang | Rasio hasil sama mungkin | 16/16 | Layak dengan syarat |
| Peluang | Komplemen | 16/16 | Layak desain |
| Peluang | Frekuensi relatif | 16/16 | Layak desain |
| Peluang | Frekuensi harapan | 15/16 | Layak sebagai perkiraan |
| Peluang | Perbandingan teori–empiris | 16/16 | Layak desain |

### 30.39.6 Verifikasi repositori dan commit

Semua file dibuat pada branch main.

**Materi**
- 4.1 Statistika: commit 401348f4ba2d66be419a85f3baf1c3d3982ace3e; blob final 376dcc225591eaba73f35cb66a82fe39a739166f.
- 4.2 Peluang: commit 2c8da0b26640637649fd4e4c4e5c459a6fa37427; blob final 7b618af67a7d1e12a676b2fe74d39ea9e03d7ca4.

**Prompt audit**
- 4.1 Statistika: commit 3f613e25868af8f9c704b7fda8194d6c1fff5436; blob final e41d900154195f933d64642f46c05b7e4974362f.
- 4.2 Peluang: commit 31214cc26f44c7e99b1d329607d66c1a400500a7; blob final dbc977b8773874a765f61e6130b634a3cf5697af.

### 30.39.7 Batas dan tindak lanjut

- **Selesai:** 2 materi, 2 prompt audit, pemeriksaan matematis, auto-audit struktur, riset cara cepat, rekonsiliasi TKA/CP, dan pembaruan acuan utama.
- **Belum dilakukan:** pilot siswa, pengukuran empiris waktu/akurasi/retensi, pengumpulan data kelas, visualisasi interaktif, integrasi LMS/H5P, deployment, dan provisioning cloud.
- HTML sumber tidak diubah. Tidak ada branch tambahan.
- Dengan selesainya 4.1 dan 4.2, seluruh subbab SMP pada urutan materi 1.1–4.2 telah memiliki unit materi dan prompt audit pada tingkat desain. Langkah selanjutnya yang tepat adalah audit silang seluruh SMP dan inventarisasi gap, bukan klaim bahwa materi telah tervalidasi melalui pilot.

- HTML sumber tidak diubah. Tidak ada branch tambahan.
- Dengan selesainya 4.1 dan 4.2, seluruh subbab SMP pada urutan materi 1.1–4.2 telah memiliki unit materi dan prompt audit pada tingkat desain. Langkah selanjutnya yang tepat adalah audit silang seluruh SMP dan inventarisasi gap, bukan klaim bahwa materi telah tervalidasi melalui pilot.

## 30.40 Audit substantif ulang SD 1.6 KPK, FPB, dan Faktor (31 Desember 2026)

Pemilik materi menjalankan ulang prompt audit substantif bab 1.6 atas naskah versi 1.0. Dua ketentuan lama yang masih tercantum pada prompt 1.6 — peta provenance per unsur HTML dan rancangan uji/pilot siswa — diperlakukan sebagai **SUPERSEDED oleh §30.12.4 dan §30.16–§30.17**: audit menilai langsung mutu naskah; catatan materi awal ringkas dicatat pada bagian Provenance dokumen bab mengikuti pola batch 2.1–2.7; tidak ada gate uji siswa.

### 30.40.1 Hasil
- `sd/materi-final/06-kpk-fpb-dan-faktor.md` diperdalam dari versi 1.0 (101 baris) menjadi **versi 2.0**: struktur Three-Step Solutive Learning §30.21, naskah guru dengan respons siswa yang diharapkan, prasyarat/diagnostik/remediasi empat tingkat, 7 contoh kerja (termasuk dua subtipe baru: fase awal jadwal berbeda dan identitas FPB×KPK dengan kontra-contoh tiga bilangan), 20 latihan bertingkat fondasi–aplikasi–penalaran–transfer dengan kunci dan pembahasan penuh, miskonsepsi dengan diagnosis dan latihan pemulihan, head-to-head strategi pada dua masalah, batas kompleksitas per dimensi, kisi-kisi per butir dengan bentuk respons resmi (PGK Kategori dan PGK MCMA), spesifikasi visual dengan cek anti-ambigu, matriks delapan pertanyaan, dan kartu audit 12 komponen.
- Verifikasi sumber: baris matriks “Kelipatan, faktor, KPK, dan FPB bilangan asli” beserta contoh resmi No Soal 17 (tiga sekolah berlatih setiap 2/3/4 minggu, PG, kunci C = 12 minggu) diperiksa langsung pada portal Pusmendik 31 Desember 2026; contoh tersebut kini dilabeli **adaptasi contoh resmi** pada dokumen bab, lengkap dengan analisis pengecoh. Unduhan ulang PDF Kepka 046/H/KR/2025 dan Perka 047 gagal karena waktu tunggu server pada sesi ini; CP tetap dipakai hanya sebagai pendukung melalui bacaan terdokumentasi §30.9.2 dan tidak menjadi dasar klaim cakupan apa pun.
- Verifikasi matematika: seluruh 7 contoh dan 20 latihan/opsi/kunci dihitung ulang independen; **tidak ditemukan kesalahan hitung/kunci pada versi 1.0**; jawaban fase awal (pertemuan pertama hari ke-18; jarak antar-pertemuan berikutnya 24 hari) diverifikasi dua cara (garis waktu dan uji habis dibagi).
- Status: **LULUS AUDIT DESAIN** (versi 2.0). Gap nonkritis yang tersisa: (1) aset visual terpisah belum dibuat — spesifikasi lengkap tersedia di dokumen bab; (2) verifikasi ulang PDF CP/Perka ditunda sampai server dapat diakses. Keduanya bukan blocker naskah.

### 30.40.2 Catatan tindak lanjut
- Prompt `sd/prompt-audit/06-prompt-audit-kpk-fpb-dan-faktor.md` masih memuat ketentuan lama yang bertentangan dengan §30.12.4 dan §30.16–§30.17 (peta provenance per unsur, catatan RAW BYTE sebagai kewajiban, rancangan pilot). Sesuai pola §30.30.4, prompt tersebut perlu diselaraskan saat disentuh berikutnya; tidak diubah pada batch ini.
- HTML sumber tidak diubah; tidak ada branch selain `main`; tidak ada H5P/deployment/cloud; tidak ada uji siswa sebagai gerbang audit.

## 30.41 Audit batch SD 2.2 — Bangun Ruang dan Visualisasi (31 Desember 2026)

### 30.41.1 Hasil audit dan keputusan
- Materi final: `materi matematika/sd/materi-final/08-bangun-ruang-dan-visualisasi.md`, versi 3.0.
- Status: **LULUS AUDIT DESAIN** berdasarkan desk review dan hitung ulang independen. Seluruh contoh, latihan, dan tugas transfer diperiksa melalui model denah–proyeksi–visibilitas; materi mencatat 57 pemeriksaan dan hasil lulus.
- Cakupan inti TKA dikunci pada konstruksi bangun ruang dan visualisasi spasial (tampak depan, atas, samping) untuk kubus, balok, dan gabungannya. Batas ukuran/tinggi internal dipisahkan dengan jelas dari batas resmi yang tidak dinyatakan eksplisit.
- Perbaikan substantif: soal tampak atas yang sebelumnya ambigu ditulis ulang menjadi dua bagian (jumlah minimum dan kecukupan informasi); denah lengkap, proyeksi maksimum, kubus terlihat/tersembunyi, serta syarat penjumlahan bagian gabungan diperjelas.
- Materi diperluas dengan diagnostik adaptif, naskah guru, enam contoh kerja, 18 latihan bertingkat beserta pembahasan, empat tugas transfer, head-to-head strategi, remediasi, delapan pertanyaan audit, dan kartu audit 12 komponen.
- Empat kekeliruan hitung pada draf revisi ditemukan dan dikoreksi sebelum finalisasi. Catatan proses audit sempat menyebut “57/56”; angka yang dipakai dalam materi final dan tabel audit adalah 57 pemeriksaan. Jangan menafsirkan notasi yang tidak konsisten itu sebagai hasil pemeriksaan tambahan.
- Verifikasi sumber: matriks TKA SD pada portal Pusmendik diperiksa langsung; IES/WWC diperiksa langsung; CP Fase C dikonfirmasi melalui salinan publik dokumen resmi. PDF Perka 047, Kepka 046, dan Panduan 2025 tidak dapat diambil ulang dari lingkungan audit karena timeout; pengecualian ini dicatat terbuka dan tidak digunakan untuk mengklaim pembacaan langsung.
- Aset ilustrasi terpisah belum dibuat; seluruh stimulus yang diperlukan untuk menjawab soal tersedia dalam tabel denah dan kisi pada naskah. Aset terpisah bukan blocker desain.
- Tidak ada HTML sumber, H5P, deployment, cloud provisioning, atau branch selain `main` yang diubah/dibuat pada batch ini.

### 30.41.2 Tindak lanjut
- Pertahankan status PASS desain untuk naskah 2.2 versi 3.0.
- Produksi aset visual SVG/H5P dapat dilakukan pada tahap produksi sesuai spesifikasi §18 materi; bukan prasyarat untuk kelulusan desain.
- Jika akses PDF resmi kembali tersedia, lakukan verifikasi ulang sebagai penguatan provenance, bukan mengubah status saat ini tanpa temuan substantif.



## 30.42 Audit SD 2.3 — Satuan Panjang (31 Desember 2026)

### 30.42.1 Hasil audit dan keputusan
- Materi final: `materi matematika/sd/materi-final/09-satuan-panjang.md`, versi 2.1; diperbarui pada branch `main` dan diverifikasi ulang setelah commit.
- Status: **LULUS AUDIT DESAIN** berdasarkan laporan audit eksternal yang diserahkan pemilik materi dan pemeriksaan konsistensi naskah. Laporan eksternal mencatat 23/23 pemeriksaan matematis dan 8/8 pertanyaan audit/kartu desain berstatus PASS.
- Perbaikan substantif: lima contoh kerja diberi struktur DITANYAKAN–DIKETAHUI–tiga langkah–Cek; gerbang PASS siswa diperjelas; ditambahkan cara cepat pasca-PASS beserta batas dan kontra-contoh; tiga tugas transfer beserta kunci ditambahkan; bagian provenance per unsur dihapus; batas cakupan TKA/CP dipertajam.
- Cakupan satuan panjang tetap memuat mm, cm, dm, m, dam, hm, km dan disusun menurut nilai dari kecil ke besar. Naskah menjelaskan bahwa urutan tersebut berbeda dari urutan penulisan daftar pada sumber resmi; kesetaraan dan faktor konversi dipertahankan.
- Pemeriksaan matematis yang dicatat dalam laporan mencakup tabel kesetaraan, lima contoh, 12 latihan, tiga tantangan transfer, dan kontra-contoh cara cepat. Kegagalan awal pada pemeriksaan desimal 2,8−2,6 diidentifikasi sebagai artefak floating-point dan dihitung ulang secara eksak menjadi 0,2.
- Gap nonkritis: aset visual terpisah belum dibuat. Naskah menyatakan stimulus penggaris dan skala secara lengkap dalam teks sehingga aset tersebut bukan blocker desain.
- Verifikasi sumber resmi, CP/panduan, serta riset pedagogi sebagaimana dilaporkan dalam audit eksternal dicatat pada materi final. Catatan ini tidak menyatakan bahwa sumber-sumber tersebut diunduh ulang secara independen dalam sesi pembaruan repositori ini.

### 30.42.2 Verifikasi repositori dan batas pekerjaan
- Materi versi 2.1 berhasil ditulis ke branch `main` dan di-fetch ulang; pemeriksaan isi mengonfirmasi lima contoh, 12 latihan, gerbang PASS, cara cepat, tantangan transfer, delapan pertanyaan audit, dan kartu 12 komponen.
- HTML sumber tidak diubah. Tidak ada branch tambahan, prompt audit terpisah, H5P, deployment, atau provisioning cloud yang dilakukan.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SD 2.3 versi 2.1. Aset visual terpisah dapat dipertimbangkan pada tahap produksi, bukan sebagai prasyarat kelulusan desain.


## 30.43 Audit SD 2.4 — Satuan Volume dan Berat (31 Desember 2026)

### 30.43.1 Hasil audit dan keputusan
- Materi final: `materi matematika/sd/materi-final/10-satuan-volume-dan-berat.md`, versi 3.0.
- Status: **LULUS AUDIT DESAIN** setelah penyesuaian konsistensi pada naskah. Materi memisahkan kapasitas/volume dari massa, mempertahankan cakupan 14 satuan pada matriks TKA, membatasi klaim 1 L ≈ 1 kg pada air, dan menghubungkan cm³/dm³/m³ dengan mL/L secara tepat.
- Naskah memuat sembilan contoh kerja, termasuk contoh portal No. 5 (berlabel contoh resmi) dan No. 13 (berlabel adaptasi karena satu pernyataan tidak ter-render), serta 23 latihan dengan kunci dan pembahasan.
- Koreksi konsistensi sebelum finalisasi: (1) semua sembilan contoh sekarang benar-benar menampilkan struktur DITANYAKAN–DIKETAHUI–Siapkan–Kerjakan–Selesaikan; (2) jumlah latihan diselaraskan menjadi 23 di bagian audit dan riwayat revisi, sesuai nomor 1–23; (3) matriks kompleksitas menyebut konversi berjenjang sebagai kL→L→mL dan m³→L→mL agar jumlah tahap tidak ambigu.
- Naskah mencatat 61 pemeriksaan matematis terprogram tanpa ketidakcocokan. Klaim angka pemeriksaan tersebut berasal dari catatan audit yang disertakan dalam materi; pembaruan repositori ini memverifikasi konsistensi isi dan bukan mengulang seluruh 61 pengujian secara independen.
- Pengecualian nonkritis tetap terbuka: pernyataan C pada contoh portal No. 13 tidak ter-render, sehingga tidak digunakan dalam adaptasi; unduhan langsung PDF CP/Perka/Panduan mengalami timeout dan dicatat secara transparan. Tidak ada gap desain kritis yang teridentifikasi dalam naskah.

### 30.43.2 Verifikasi repositori dan batas pekerjaan
- Materi versi 3.0 ditulis ke branch `main` dan di-fetch ulang. Verifikasi memastikan versi, sembilan contoh, 23 latihan, format tiga tahap pada Contoh 2–6, koreksi matriks kompleksitas, dan konsistensi hitungan audit.
- HTML sumber tidak diubah. Tidak ada branch tambahan, H5P, deployment, atau provisioning cloud.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SD 2.4 versi 3.0.


## 30.44 Audit SD 2.5 — Waktu dan Kecepatan (31 Desember 2026)

### 30.44.1 Hasil audit dan keputusan
- Materi final: `materi matematika/sd/materi-final/11-waktu-dan-kecepatan.md`, versi 2.1; diterapkan pada branch `main` dari revisi yang diserahkan pemilik materi.
- Status: **LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL** berdasarkan naskah revisi dan laporan audit substantif yang disertakan. Laporan tersebut mencatat 27 pemeriksaan aritmetika independen atas contoh, kunci, diagnostik, dan head-to-head tanpa kegagalan. Angka 27 dicatat sebagai hasil audit yang dilaporkan, bukan sebagai pengujian ulang terprogram oleh sesi pembaruan repositori ini.
- Perbaikan substantif versi 2.1: ditambahkan contoh kerja terstruktur DITANYAKAN–DIKETAHUI–Siapkan–Kerjakan–Selesaikan–Cek untuk durasi lintas tengah malam; Contoh 5 menjelaskan mengapa rata-rata aritmetika 60 dan 40 km/jam kebetulan sama dengan kecepatan rata-rata karena durasi kedua tahap sama; latihan 12 dan 14 diberi label transfer, latihan 13 diberi label penalaran; tabel audit diperbaiki.
- Pemeriksaan konsistensi isi: durasi 22.40–01.15 hari berikutnya = 2 jam 35 menit; jarak 12 km/jam selama 2,5 jam = 30 km; 150 km pada 50 km/jam = 3 jam; rata-rata perjalanan 60 km/1 jam dan 40 km/1 jam = 50 km/jam; bus 140 km selama 3,5 jam termasuk berhenti = 40 km/jam; 2,4 km dalam 0,5 jam = 4,8 km/jam. Tidak ditemukan ketidakcocokan pada pemeriksaan contoh dan kunci yang ditampilkan.
- Batas kalender dipertahankan: bulan memiliki 28/29/30/31 hari; 30 hari bukan kesetaraan kalender universal. Rumus jarak–kecepatan–waktu dibatasi pada laju tetap untuk tahap terkait; kecepatan rata-rata memakai total jarak dibagi total waktu yang didefinisikan, dengan perlakuan waktu berhenti dinyatakan.
- Kerangka TKA Pengukuran (waktu, hubungan satuan, laju perubahan/kecepatan) dilaporkan diverifikasi ulang langsung dalam audit eksternal. Klaim rinci Panduan Matematika Fase A–F tidak diverifikasi ulang langsung pada sesi audit tersebut karena dokumen penuh tidak terjangkau; keterbatasan dicatat pada materi.
- Status: **LULUS AUDIT DESAIN**. Tidak ada gap naskah kritis yang dilaporkan. Aset visual terpisah belum dibuat dan bukan gerbang kelulusan desain.

### 30.44.2 Verifikasi repositori dan batas pekerjaan
- Materi versi 2.1 berhasil ditulis ke branch `main` dan di-fetch ulang setelah commit; blob final `60a6c10217df9944ee3a9236b455fa2c8648d6c6`.
- HTML sumber tidak diubah. Tidak ada branch tambahan, H5P, deployment, provisioning cloud, atau uji siswa yang dilakukan.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SD 2.5 versi 2.1. Jangan menyatakan verifikasi ulang langsung Panduan Fase A–F; keterbatasan sumber tetap dicatat terbuka.


## 30.45 SD 2.6 — Keliling, Luas, dan Volume

### 30.45.1 Hasil audit dan revisi
- Naskah SD 2.6 versi 3.0 menggantikan versi 2.0 yang memiliki gap cakupan segi banyak: portal Kerangka TKA SD mencantumkan keliling dan luas segitiga, segiempat, dan segi banyak, sedangkan versi sebelumnya belum memberi contoh/latihan segi banyak.
- Versi 3.0 menambahkan contoh trapesium, latihan segi enam beraturan dan trapesium, tujuh contoh kerja dengan pola DITANYAKAN–DIKETAHUI–Siapkan/Kerjakan/Selesaikan, 21 latihan bertingkat, kunci, naskah guru, GERBANG PASS, TRANSFER, batas kompleksitas, dan peta klaim–sumber.
- Pemeriksaan matematis yang dilaporkan dalam audit eksternal: 104 identitas eksak dan 39 pemeriksaan butir, tanpa kegagalan. Angka tersebut dicatat sebagai hasil audit eksternal; bukan hasil eksekusi ulang skrip oleh sesi ini.
- Pemeriksaan independen sesi ini menemukan satu presisi geometri yang perlu diperjelas: dekomposisi trapesium menjadi persegi panjang ditambah satu segitiga hanya berlaku pada konfigurasi trapesium siku-siku yang dinyatakan. Naskah diperbaiki dengan memberi syarat trapesium siku-siku pada contoh dan latihan numerik terkait, serta mengganti pembuktian rumus umum trapesium dengan konstruksi dua trapesium kongruen menjadi jajargenjang.
- Rumus umum luas trapesium tetap berlaku untuk semua trapesium: setengah jumlah sisi sejajar dikalikan jarak tegak lurus antarsisi sejajar. Rumus ini tidak berlaku untuk segi empat sembarang.
- Aset visual terpisah belum dibuat. Hal tersebut bukan blocker desain karena seluruh stimulus latihan memuat ukuran yang diperlukan dalam teks; tidak ada klaim uji siswa atau efektivitas empiris.
- Keterbatasan sumber dicatat: PDF Perka BSKAP 047/H/AN/2025 dan Kepka BSKAP 046/H/KR/2025 tidak berhasil diunduh saat audit eksternal; klaim cakupan inti dilaporkan diverifikasi langsung pada portal Pusmendik, sedangkan rumusan CP dikorroborasi melalui salinan Lampiran II.

### 30.45.2 Status dan batas pekerjaan
- Status: **LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL**, setelah klarifikasi geometri trapesium di atas.
- Status ini merupakan desk review materi dan verifikasi hitungan; bukan hasil uji empiris/pilot siswa.
- Materi SD 2.6 dan bagian ini pada ACUAN diperbarui di branch `main` saja. Tidak dibuat branch tambahan; HTML sumber, H5P, deployment, dan cloud provisioning tidak diubah.


## 30.46 Audit substantif ulang SD 2.7 — Sudut dan Penaksiran (31 Desember 2026)

### 30.46.1 Hasil audit dan revisi
- Materi final: `materi matematika/sd/materi-final/13-sudut-dan-penaksiran.md`, versi 3.0, diterapkan pada branch `main`.
- Prompt audit `sd/prompt-audit/13-prompt-audit-sudut-dan-penaksiran.md` diperiksa pada `main`; mandat, delapan pertanyaan, kartu 12 komponen, batas audit, dan fokus khusus bab selaras dengan ketentuan ACUAN §30.12 dan §30.21.
- Versi 3.0 memperjelas dua butir cakupan TKA pada sub-elemen Pengukuran: “Besar sudut” dan “Penaksiran ukuran”. Naskah menyatakan dengan tegas bahwa portal tidak menampilkan contoh resmi soal sudut; butir sudut di bab ini merupakan simulasi Les Cadas. Contoh resmi penaksiran ukuran dirujuk secara terbatas karena nilai stimulus hasil ekstraksi terdistorsi.
- Pengembangan utama: hubungan sudut pada garis lurus dan sudut bertolak belakang (berbasis CP Fase C, bukan klaim rincian TKA), exemplar pembacaan busur dua skala, pertanyaan pemandu guru, tabel pembanding penaksiran ukuran, aturan 30° per angka jam dengan syarat dan kontra-contoh pukul 03.30, cek salah skala, head-to-head strategi, 21 latihan bertingkat dengan pembahasan, serta kisi-kisi dan batas kompleksitas.
- Laporan audit eksternal mencatat hitung ulang seluruh 5 contoh dan 14 latihan versi 2.0 serta pemeriksaan butir baru tanpa kesalahan hitung/kunci. Angka dan hasil tersebut dicatat sebagai laporan eksternal; bukan klaim bahwa seluruh skrip audit eksternal dieksekusi ulang pada sesi pembaruan repositori ini.
- Pemeriksaan independen sesi ini menemukan dua kekeliruan istilah geometri pada penjelasan dua garis berpotongan: “sudut bertolak belakang (berapit)” dan “saling berpelengkap” untuk pasangan yang berjumlah 180°. Keduanya dikoreksi menjadi “sudut bertolak belakang” dan “sudut berpelurus”. Hubungan matematis dan semua hasil hitung tetap benar.
- Aset visual terpisah belum dibuat; spesifikasi enam ilustrasi tersedia. Tidak ada klaim uji siswa atau efektivitas empiris. Keterbatasan verifikasi PDF CP yang dilaporkan audit eksternal tetap dicatat; CP digunakan sebagai konteks pendukung, bukan batas TKA.

### 30.46.2 Status dan batas pekerjaan
- Status: **LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL**, setelah koreksi terminologi geometri.
- Status ini merupakan desk review dan pemeriksaan konsistensi matematis; hasil 104/39 yang diklaim dalam laporan tidak diperlakukan sebagai pengujian ulang independen sesi ini.
- Materi dan ACUAN diperbarui pada branch `main` saja. Tidak dibuat branch lain; prompt audit dan HTML sumber tidak diubah; tidak ada H5P, deployment, cloud provisioning, atau uji siswa.


## 30.47 Audit SD 3.1 — Penyajian Data (31 Desember 2026)

### 30.47.1 Hasil audit dan keputusan
- Materi final: `materi matematika/sd/materi-final/14-penyajian-data.md`, versi 3.0; diterapkan pada branch `main` dari naskah revisi yang diserahkan pemilik materi.
- Prompt audit `materi matematika/sd/prompt-audit/14-prompt-audit-penyajian-data.md` diperiksa pada `main`; mandat, hierarki sumber, delapan pertanyaan, kartu 12 komponen, fokus khusus bab, dan batas tindakan selaras dengan standar audit aktif. Prompt tidak perlu diubah.
- Status: **LULUS AUDIT DESAIN**. Materi memuat enam contoh kerja dan 20 latihan beserta kunci; delapan pertanyaan audit dan 12 komponen kartu audit dinyatakan PASS dalam naskah. Klaim 30 pemeriksaan hitung berasal dari laporan audit eksternal yang diserahkan pemilik materi; sesi pembaruan repositori ini memeriksa konsistensi isi dan sampel aritmetika, bukan menjalankan ulang seluruh skrip pemeriksaan tersebut.
- Gap substantif versi 2.0 yang ditutup: representasi pola respons contoh resmi (PGK Kategori dan PGK MCMA) belum terwakili; batas bab belum memasukkan pembacaan sajian yang termasuk cakupan penyajian; kisi-kisi belum mencantumkan bentuk respons dan rujukan butir; pola cepat belum menyatakan alternatif dan batas pemakaian. Versi 3.0 menambahkan Contoh 6 dan Latihan 19–20 berlabel adaptasi pola resmi, memperjelas batas bab, memperbarui kisi-kisi, dan melengkapi strategi.
- Pemeriksaan isi sesi ini: aritmetika Contoh 1–6 dan kunci Latihan 1–20 yang tampil konsisten; termasuk total piktogram Contoh 6 (10+8+3=21), Latihan 19 (total 50; selisih 10), dan Latihan 20 (hanya pernyataan 1 dan 2 benar; total 28). Satu kekurangan editorial pada kalimat pembukaan murid diperbaiki saat penerapan: frasa tidak gramatikal “apa kalian, semua tercampur” diganti menjadi “yang masih tercampur”.

### 30.47.2 Sumber dan batas verifikasi
- **Perka BSKAP 047/H/AN/2025 dan portal TKA SD:** matriks Data serta contoh soal resmi diperiksa. Matriks mencantumkan “Penyajian data (gambar, piktogram, diagram batang, dan tabel frekuensi)” serta “Pengambilan informasi dan penggunaan data”. Portal memperlihatkan pola PGK Kategori (Benar/Salah per pernyataan) dan PGK MCMA (memilih semua pernyataan yang benar); contoh resmi yang diperiksa mencakup diagram batang, piktogram, dan tabel. <https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/>.
- **IES/WWC 2007:** Recommendation 3 (menggabungkan grafik dengan deskripsi verbal) dan Recommendation 4 (menghubungkan representasi abstrak dan konkret) sesuai dengan cara sumber digunakan dalam materi. <https://ies.ed.gov/ncee/wwc/PracticeGuide/1>.
- **IES/WWC 2021:** Recommendation 2–3 digunakan sebagai dukungan bahasa matematika dan representasi; bukan norma TKA Indonesia. <https://ies.ed.gov/ncee/wwc/PracticeGuide/26>.
- **CP Fase B/C dan Panduan 2025:** rumusan Fase B yang digunakan dalam naskah merujuk salinan resmi yang dicatat pada materi. Rumusan Fase C dipakai sebagai konteks perkembangan berdasarkan catatan terdokumentasi §30.31.2; unduhan ulang PDF Kepka 046 dan Panduan 2025 gagal pada audit ini. Karena CP/panduan tidak digunakan sebagai batas cakupan TKA, keterbatasan tersebut nonkritis dan dinyatakan terbuka.
- Aset visual terpisah belum dibuat; stimulus data/legenda/skala pada contoh dan latihan disediakan di dalam teks. Tidak ada klaim pilot siswa atau efektivitas empiris.

### 30.47.3 Verifikasi repositori dan batas pekerjaan
- Materi v3.0 diterapkan ke `main`; prompt audit 14 tetap tidak berubah karena sudah selaras.
- HTML sumber tidak diubah. Tidak dibuat branch lain; tidak ada H5P, deployment, cloud provisioning, atau uji siswa.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SD 3.1 versi 3.0. Aset visual terpisah dapat dibuat pada tahap produksi dan bukan prasyarat kelulusan desain naskah.


## 30.48 Audit SD 3.2 — Interpretasi Data (31 Desember 2026)

### 30.48.1 Hasil audit dan keputusan
- Materi final: `materi matematika/sd/materi-final/15-interpretasi-data.md`, versi 3.0; diterapkan pada branch `main` dari naskah revisi yang diserahkan pemilik materi.
- Prompt audit `materi matematika/sd/prompt-audit/15-prompt-audit-interpretasi-data.md` diperiksa pada `main`; hierarki sumber, standar editorial, alur Three-Step Solutive Learning, delapan pertanyaan audit, kartu 12 komponen, fokus khusus bab, dan batas tindakan selaras dengan standar aktif. Prompt tidak perlu diubah.
- Status: **LULUS AUDIT DESAIN**. Naskah memuat enam contoh, 21 latihan berkunci, empat tugas transfer, diagnostik adaptif, kisi-kisi bentuk respons, batas kompleksitas, dan audit desain 8 pertanyaan/12 komponen. Laporan audit eksternal menyatakan 76 pemeriksaan pada versi 3.0 lulus; hasil tersebut dicatat sebagai klaim laporan eksternal, bukan eksekusi ulang skrip oleh sesi pembaruan repositori ini.
- Pemeriksaan matematika sesi ini mencocokkan jawaban numerik utama: Contoh 1 (25−18=7), Contoh 2 (9 simbol × 3=27), Contoh 3 (total 60, bukan 50), Contoh 4 (nilai 15,25,20,30,10; total 100; selisih berurutan 10,5,10,20), Latihan 1–5, 7–15, 18–21, dan empat transfer. Tidak ditemukan salah hitung pada butir-butir tersebut.
- Dua klarifikasi dilakukan saat penerapan: (1) Latihan 7 sebelumnya menyebut “foto” tetapi tidak menyertakan gambar; stimulus diganti menjadi gambar simbol dua kelompok yang jelas terpisah agar tidak ada kemungkinan siswa terhitung dua kali. (2) Contoh 6 menyebut nilai tertinggi dari tiga hari sebagai “acuan konservatif”; istilah itu terlalu kuat karena catatan tiga hari tidak menjamin kebutuhan berikutnya tidak lebih tinggi. Redaksi diubah menjadi “acuan awal sementara” dan batas prediksinya ditegaskan.
- Klaim pada §16 tentang versi 2.0 diperjelas: 5 contoh dan 18 latihan versi 2.0 tidak memiliki kesalahan hitung; 76 pemeriksaan versi 3.0 dilaporkan oleh audit eksternal.

### 30.48.2 Sumber dan status verifikasi
- **Portal resmi Pusmendik Kerangka TKA SD/MI:** diperiksa langsung. Matriks Data mencantumkan gambar, piktogram, diagram batang, tabel frekuensi, serta pengambilan informasi dan penggunaan data. Contoh publik No. 6 dan No. 7 keduanya berformat PGK Kategori (Benar/Salah); No. 6 menggunakan diagram batang perpustakaan dengan pernyataan nilai/total/perubahan antarhari, sedangkan No. 7 menggunakan piktogram buku dan perbandingan jumlah. <https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/>.
- **Perka BSKAP 047/H/AN/2025:** audit awal melaporkan PDF timeout; pada verifikasi repositori ini PDF resmi berhasil dibuka. Lampiran bagian III.A, matriks SD/MI, secara eksplisit memuat gambar, piktogram, diagram batang, tabel frekuensi, serta pengambilan informasi dan penggunaan data. <https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf>.
- **CP Fase B/C dan Panduan Matematika 2025:** unduhan PDF resmi tidak berhasil pada audit yang dilaporkan. Rumusan fase digunakan sebagai konteks perkembangan berdasarkan rekonsiliasi terdokumentasi §30.31; tidak dijadikan batas maksimum TKA dan tidak diklaim sebagai kutipan baru yang diverifikasi langsung.
- **IES/WWC 2007:** Recommendation 3 adalah menggabungkan grafik dengan deskripsi verbal; Recommendation 4 adalah menghubungkan representasi abstrak dan konkret. Keduanya cocok dengan pemakaian sumber sebagai dukungan desain. <https://ies.ed.gov/ncee/wwc/PracticeGuide/1>.
- **IES/WWC 2021:** Recommendation 2 (Mathematical Language), 3 (Representations), dan 5 (Word Problems) sesuai dengan uraian materi; panduan ditujukan untuk K–6. <https://ies.ed.gov/ncee/wwc/PracticeGuide/26>.
- **IES/WWC 2012:** Recommendation 3 pada *Improving Mathematical Problem Solving in Grades 4 Through 8* memang berjudul “Teach students how to use visual representations”; panduan menyebut tabel, grafik, dan diagram. Ini dukungan pedagogi, bukan norma TKA Indonesia. <https://ies.ed.gov/ncee/wwc/PracticeGuide/16>.

### 30.48.3 Status dan batas pekerjaan
- Delapan pertanyaan audit dan 12 komponen kartu audit tetap PASS pada naskah, dengan pengecualian nonkritis akses PDF Perka/CP/Panduan yang dijelaskan terbuka.
- Stimulus visual terpisah belum diproduksi sebagai aset SVG; representasi simbol, piktogram, diagram batang blok, tabel, dan frekuensi tersedia langsung di naskah. Aset visual produksi bukan prasyarat kelulusan desain.
- HTML sumber tidak diubah. Tidak dibuat branch lain; tidak ada H5P, LMS, deployment, cloud provisioning, atau uji siswa/pilot.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SD 3.2 versi 3.0.

### 30.48.4 Verifikasi repositori
- Materi versi 3.0 dan catatan ini diterapkan pada branch `main`; prompt audit 15 tidak diubah karena sudah selaras.
- Verifikasi akhir dilakukan dengan fetch ulang ketiga file dari `main`; tidak ada branch tambahan.


## 30.49 Audit SMP 1.1 — Sifat Bilangan (31 Desember 2026)

### 30.49.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/01-sifat-bilangan.md`, versi 3.0; status **LULUS AUDIT DESAIN**.
- Cakupan inti dikunci pada sub-elemen Bilangan Real: perbandingan dan sifat bilangan, operasi aritmetika, faktorisasi prima, bilangan bulat/rasional/irasional, pangkat bulat, bentuk akar, dan notasi ilmiah. Estimasi dan rasio/perbandingan senilai–berbalik nilai dipetakan ke SMP 1.2 dan 1.3 agar tidak diduplikasi sebagai fokus unit ini.
- Versi 3.0 memuat enam contoh kerja, 18 latihan fondasi/aplikasi/penalaran, lima soal simulasi PG/PGK, empat tugas transfer, kunci/pembahasan, diagnostik adaptif enam prasyarat, strategi cepat dengan batas penggunaan, miskonsepsi/remediasi, kisi-kisi mini, gerbang PASS, serta delapan pertanyaan audit dan kartu 12 komponen.
- Materi mencatat 73 pemeriksaan hitung/alternatif independen pada proses auditnya. Catatan ini mempertahankan angka tersebut sebagai hasil yang dinyatakan di dokumen materi; pembaruan repositori ini melakukan desk review dan pemeriksaan konsistensi terarah, bukan mengklaim menjalankan ulang seluruh 73 pemeriksaan.
- Pemeriksaan terarah tidak menemukan kesalahan hitung pada contoh dan kunci yang ditinjau. Ditemukan satu salah ketik pada redaksi diagnostik nilai tempat (“pulu”); diperbaiki menjadi “empat koma tujuh dua” sebelum commit.
- Gap nonkritis: aset visual terpisah belum diproduksi; spesifikasi diagram himpunan, garis bilangan, dan perpindahan koma tersedia pada §4.7 materi. Verifikasi ulang unduhan PDF Perka/CP/Panduan tidak dilakukan dalam pembaruan ini; materi menyatakan keterbatasan akses dan merujuk pembacaan terdokumentasi sebelumnya.

### 30.49.2 Verifikasi repositori dan batas pekerjaan
- Materi versi 3.0 diterapkan pada branch `main` dan akan diverifikasi ulang melalui fetch setelah commit.
- Dokumen induk diperbarui dengan nomor §30.49 karena §30.43–§30.48 telah digunakan oleh catatan audit sebelumnya. Salinan ACUAN yang diunggah membawa penomoran §30.43 untuk SMP 1.1 yang bertabrakan dengan riwayat pada `main`; karena itu salinan tersebut tidak menggantikan dokumen induk di repositori.
- Prompt audit SMP 1.1 tidak diubah karena tidak termasuk berkas yang diunggah pada batch ini. HTML sumber tidak diubah; tidak ada branch tambahan, H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SMP 1.1 versi 3.0.


## 30.50 Audit SMP 1.2 — Estimasi (31 Desember 2026)

### 30.50.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/02-estimasi.md`, versi 2.1; diterapkan pada branch `main`.
- Status: **LULUS AUDIT DESAIN**. Naskah membedakan nilai eksak dan estimasi, empat tujuan estimasi, pembulatan, angka kompatibel, estimasi dua tingkat, batas bawah/atas untuk faktor positif, keputusan anggaran, diagnostik adaptif, lima contoh kerja, 18 latihan beserta kunci, empat tugas transfer beserta kunci, gerbang PASS, tiga strategi cepat setelah PASS, kisi-kisi mini, delapan pertanyaan audit, dan kartu 12 komponen.
- Prompt audit `materi matematika/smp/prompt-audit/02-prompt-audit-estimasi.md` diperiksa pada `main`; mandat, fokus khusus, urutan pedagogis, delapan pertanyaan, kartu 12 komponen, dan batas tindakan selaras. Prompt tidak diubah.
- Audit eksternal yang diserahkan pemilik materi menyatakan 28/28 pemeriksaan matematis lulus setelah hitung ulang eksak. Angka tersebut dicatat sebagai hasil laporan eksternal, bukan klaim bahwa seluruh 28 pemeriksaan dijalankan ulang dalam sesi pembaruan repositori ini.
- Pemeriksaan matematis terarah sesi ini mengonfirmasi antara lain: 398×21=8.358; 19,6×12.750=249.900; rentang 19×12.000 sampai 20×13.000 adalah 228.000–260.000; 23×12.500=287.500; 7×56.800=397.600; 29,8×198=5.900,4; 198÷14≈14,14; dan 6×49.800=298.800. Rumus batas perkalian ac≤xy≤bd sah untuk interval faktor positif yang ditulis dengan urutan batas konsisten.
- Dua klarifikasi substantif diterapkan sebelum commit:
  1. §4.2: pembulatan hasil setelah operasi eksak tidak disebut “nilai tak berubah”. Redaksi sekarang membedakan nilai eksak operasi dari angka tampilan yang berubah akibat pembulatan.
  2. §11 Cepat 3: estimasi konservatif yang batas atasnya melampaui anggaran tidak otomatis membuktikan dana tidak cukup. Redaksi sekarang menyatakan bahwa kecukupan terbukti bila batas atas biaya tidak melebihi anggaran; jika masih melampaui, estimasi perlu diperhalus atau nilai eksak dihitung.
- Catatan nonkritis: aset visual terpisah tidak diproduksi; stimulus dan strategi disediakan dalam naskah. Tidak ada klaim pilot siswa atau efektivitas empiris.

### 30.50.2 Sumber dan batas verifikasi
- Kerangka TKA Matematika SMP dan Perka BSKAP 047/H/AN/2025, matriks SMP hlm. 21, dicatat dalam materi sebagai sumber kompetensi “Estimasi/perkiraan hasil perhitungan”; kolom Batasan/Catatan tidak menetapkan batas numerik.
- CP Fase D dicatat sebagai konteks kurikulum melalui Panduan Mata Pelajaran Matematika Fase A–F (2025), yang memuat estimasi/perkiraan dalam penyelesaian masalah termasuk literasi finansial. PDF Kepka 046/H/KR/2025 tidak berhasil diunduh pada pemeriksaan eksternal dan keterbatasan itu tetap dinyatakan; tidak diklaim sebagai pembacaan langsung PDF.
- IES/WWC Practice Guide 16 (2012, revisi 2018) digunakan sebagai dukungan pedagogi untuk refleksi, representasi visual, dan beberapa strategi pemecahan masalah, bukan sebagai norma TKA Indonesia.
- Semua soal/konteks merupakan simulasi Les Cadas, bukan soal resmi TKA. Tidak ada toleransi atau maksimum digit resmi yang dikarang.

### 30.50.3 Verifikasi repositori dan batas pekerjaan
- Materi versi 2.1 dan catatan ini diterapkan pada `main`, kemudian di-fetch ulang untuk verifikasi isi.
- HTML sumber tidak diubah; tidak dibuat branch lain; tidak ada H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SMP 1.2 versi 2.1.


## 30.51 Audit SMP 1.3 — Rasio (31 Desember 2026)

### 30.51.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/03-rasio.md`, versi 3.0; diterapkan pada branch `main`.
- Status: **LULUS AUDIT DESAIN**. Materi memuat batas kompetensi, lima prasyarat dan diagnostik adaptif, konsep rasio/bagian-keseluruhan/rasio senilai/unit rate/skala/senilai/berbalik nilai, diagram pita dan garis bilangan ganda, tabel rasio, lima urutan naskah guru, sembilan contoh (termasuk contoh portal yang diberi label), 22 latihan dengan kunci, empat transfer berkunci, strategi head-to-head, PASS, remediasi, kisi-kisi, delapan pertanyaan audit, dan kartu 12 komponen.
- Prompt audit `materi matematika/smp/prompt-audit/03-prompt-audit-rasio.md` diperiksa pada `main`; mandat, hierarki sumber, standar pedagogis §30.21, adaptasi prasyarat §30.32, delapan pertanyaan §30.12, kartu 12 komponen, dan batas tindakan selaras. Prompt tidak diubah.
- Laporan audit eksternal yang diserahkan pemilik materi menyatakan 33 pemeriksaan terprogram untuk butir baru serta pemeriksaan manual ulang seluruh butir lama; angka tersebut dicatat sebagai hasil laporan eksternal, bukan klaim bahwa seluruh skrip eksternal dijalankan ulang pada sesi pembaruan repositori ini.
- Pemeriksaan matematis terarah sesi ini mencocokkan antara lain: 8:12=2:3 dan 8:20=2:5; 5 buku dari harga Rp42.500/5 = Rp8.500/buku; 3 L cat untuk 24 m² memberi 40 m² pada 5 L dengan daya tutup tetap; 6×10=12×5=60 pekerja-hari; 3,6 cm pada skala 1:50.000 = 1,8 km; campuran A:B=3:5 dengan B=2,5 L memberi total 4 L; 12×60=18×40=720 pekerja-hari; 0,5 kg seharga Rp35.000 berarti Rp70.000/kg dan simulasi 2,25 kg bernilai Rp157.500; 4,5 cm pada skala 1:200.000 = 9 km; Rp138.000/12×7 = Rp80.500; serta empat kunci transfer dan konversi satuannya.
- Tiga klarifikasi substantif dilakukan sebelum penerapan:
  1. §4.1: definisi tidak lagi membatasi semua perbandingan pada kuantitas sejenis. Materi membedakan perbandingan bagian/ukuran sejenis dari laju antarjenis yang satuannya harus dipertahankan, serta menjelaskan pekerja–hari melalui produk konstan.
  2. §4.5: diagram pita dan garis bilangan ganda kini benar-benar ditampilkan sebagai diagram teks dengan posisi/titik sepadan, bukan hanya dijelaskan secara verbal. Tabel rasio tetap dipertahankan.
  3. Contoh portal No. 5: berat pada stimulus gambar tidak ter-render. Berat 2,25 kg kini dinyatakan sebagai pilihan untuk simulasi adaptasi yang menghasilkan Rp157.500 (opsi B), bukan diklaim sebagai rekonstruksi pasti berat pada soal asli. Kunci B yang tampil di portal tetap dibedakan dari stimulus adaptasi.
- Tidak ditemukan salah hitung pada sampel contoh, latihan, dan transfer yang diperiksa. Aset visual produksi terpisah belum dibuat; diagram teks kini tersedia pada naskah. Tidak ada klaim pilot siswa atau efektivitas empiris.

### 30.51.2 Sumber dan batas verifikasi
- **Portal resmi Pusmendik, Kerangka TKA Matematika SMP:** matriks Bilangan Real secara eksplisit mencantumkan “Rasio (skala, proporsi, dan laju perubahan)” serta “Perbandingan senilai dan berbalik nilai”. Contoh publik No. 4 (rasio disinfektan A:B=3:5, B=2,5 L, kunci B=4,0 L) dan No. 6 (12 pekerja×60 hari, 18 pekerja, kunci B=40 hari) diperiksa langsung. Pada No. 5, berat cabai tampil sebagai gambar yang tidak ter-render pada ekstraksi yang diperiksa; kunci portal B=Rp157.500 terlihat, tetapi berat stimulus asli tidak dapat dipastikan. `https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/`.
- **Perka BSKAP 047/H/AN/2025:** unduhan PDF langsung timeout pada pemeriksaan yang dilaporkan; rujukan isi matriks untuk bab ini bersandar pada portal resmi dan bacaan terdokumentasi di master record, bukan klaim unduhan PDF baru.
- **CP Fase D:** digunakan sebagai konteks kurikulum berdasarkan bacaan terdokumentasi pada §30.33; PDF resmi tidak berhasil diunduh ulang pada pemeriksaan yang dilaporkan. CP tidak diperlakukan sebagai batas maksimum TKA.
- **IES/REL Appalachia, Handout 2c (2025):** sumber langsung memperlihatkan diagram pita untuk representasi kuantitatif dan garis bilangan ganda untuk rasio/laju, termasuk contoh pemetaan pasangan nilai. `https://ies.ed.gov/rel-appalachia/2025/01/station-3-problem-solving-tools-and-resources`.
- **IES/WWC, Improving Mathematical Problem Solving in Grades 4 Through 8 (2012; revisi 2018):** Recommendation 3 mendukung pengajaran representasi visual; Recommendation 4 mendukung paparan beberapa strategi pemecahan masalah. Sumber pedagogi, bukan norma TKA Indonesia. `https://ies.ed.gov/ncee/WWC/PracticeGuide/16`.

### 30.51.3 Verifikasi repositori dan batas pekerjaan
- Materi versi 3.0 diterapkan pada `main` dan di-fetch ulang setelah commit. Prompt audit tetap tidak diubah karena selaras.
- Catatan SMP 1.2 §30.50 dan seluruh catatan terdahulu dipertahankan.
- HTML sumber tidak diubah; tidak dibuat branch lain; tidak ada H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SMP 1.3 versi 3.0.

## 30.52 Audit SMP 2.4 — Bentuk Aljabar (31 Desember 2026)

### 30.52.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/04-bentuk-aljabar.md`, revisi 2.1; diterapkan langsung pada `main`.
- Status: **LULUS AUDIT DESAIN** setelah koreksi audit substantif dan pelengkapan pemetaan strategi. Materi mencakup bentuk aljabar, suku/koefisien/konstanta, suku sejenis, sifat komutatif/asosiatif/distributif, penyederhanaan, substitusi, enam contoh kerja, 20 latihan berkunci, lima transfer berkunci, remediasi, batas kompleksitas, kisi-kisi, PASS, dan kartu audit.
- Prompt `materi matematika/smp/prompt-audit/04-prompt-audit-bentuk-aljabar.md` diperiksa pada `main` dan dibiarkan tidak berubah. Mandat, hierarki sumber, delapan pertanyaan, kartu 12 komponen, audit strategi §27.3/§27.6/§27.7, dan batas tindakan selaras. Prompt mensyaratkan sekurang-kurangnya dua butir rutin, dua variasi, satu kontra/batas, dan satu transfer untuk setiap strategi.
- **Koreksi audit sesi ini:** pemetaan faktor persekutuan sebelumnya belum memenuhi jumlah butir minimum pada prompt. Ditambahkan latihan 19 (12x+18) dan 20 (15a+25), serta transfer 5 yang menafsirkan faktorisasi 6x+12=6(x+2) melalui luas persegi panjang. Pemetaan kini mencakup dua rutin, dua variasi, satu kontra, dan satu transfer. Substitusi bertanda menggunakan contoh 4 dan latihan 11 sebagai rutin, latihan 12 sebagai variasi, perbedaan (-3)^2 dan -3^2 sebagai kontra, serta transfer 1 sebagai penerapan substitusi pada konteks tarif.
- Kunci transfer 3 diperbaiki: 4(a+3)-a = 4a+12-a = 3a+12; substitusi a=1 menjadi pemeriksaan tambahan, bukan bukti tunggal kesetaraan.
- Perbaikan lain dari patch: notasi \\times yang rusak diperbaiki, heading audit duplikat dipecah menjadi §16.1/§16.2, head-to-head menjelaskan keputusan struktur tanpa mengklaim metode aljabar kedua yang berbeda secara material, dan transfer 2 diberi label pengayaan karena memerlukan penyelesaian persamaan.
- Laporan audit yang diserahkan menyatakan 42 pemeriksaan independen lulus. Angka tersebut dicatat sebagai klaim laporan eksternal dan **tidak diklaim dijalankan ulang** pada sesi penerapan ini. Pemeriksaan terarah sesi ini mencakup kunci baru: 12x+18=6(2x+3), 15a+25=5(3a+5), serta 6x+12=6(x+2) dan panjang (x+2) cm untuk lebar 6 cm.

### 30.52.2 Sumber dan batas verifikasi
- **Pusmendik, Kerangka TKA Matematika SMP:** cakupan inti Bentuk Aljabar pada sub-elemen bentuk aljabar dan sifat operasi (komutatif, asosiatif, distributif) sebagaimana dicatat dalam materi dan riwayat acuan. Portal kerangka: `https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/`.
- **CP Fase D dan Panduan Matematika Fase A–F (2025):** konteks kurikulum pendukung, bukan batas maksimum TKA. Teks penuh kedua dokumen tidak berhasil diverifikasi ulang dalam audit yang dilaporkan; materi secara eksplisit mencatat batas ini dan tidak menggunakannya untuk memperluas norma cakupan TKA.
- **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students (2015; revisi Januari 2019):** digunakan sebagai dukungan pedagogis untuk worked examples, struktur representasi, dan pemilihan strategi; rating bukti rekomendasi berbeda dan bukan bukti efektivitas materi Les Cadas.
- **IES/REL Algebra Toolkit:** digunakan sebagai dukungan implementasi pembelajaran aljabar, bukan standar TKA Indonesia.

### 30.52.3 Verifikasi repositori dan batas pekerjaan
- Materi dan catatan ini diterapkan pada `main`, lalu di-fetch ulang untuk verifikasi. Prompt audit tetap tidak diubah karena selaras.
- Catatan terdahulu §30.49–§30.51 dan bagian lain ACUAN dipertahankan.
- HTML sumber tidak diubah; tidak dibuat branch tambahan; tidak ada H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Pertahankan status **LULUS AUDIT DESAIN** untuk SMP 2.4 revisi 2.1.

## 30.53 Audit SMP 2.1 — Persamaan Linear Satu Variabel (31 Desember 2026)

### 30.53.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/05-persamaan-linear-satu-variabel.md`, revisi 3.1; diterapkan langsung pada `main`.
- Status: **LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL** berdasarkan naskah revisi dan laporan audit yang diserahkan. Klaim 70 pemeriksaan eksak/0 kegagalan berasal dari laporan audit eksternal; jumlah tersebut tidak dijalankan ulang secara penuh pada sesi penerapan repositori ini. Pemeriksaan terarah sesi ini dilakukan pada ketepatan operasi dua ruas, tiga kasus solusi, kunci transfer 2, bukti inspeksi, dan pemetaan strategi.
- HTML sumber `rangkuman materi tka matematika SMP.html` dibaca pada bagian 2.1. Naskah sumber memperkenalkan persamaan linear satu variabel, model timbangan, dan tiga contoh; namun menggunakan instruksi mekanis “pindahkan angka/variabel” dan tidak mengembangkan identitas/kontradiksi. HTML dipertahankan tanpa perubahan.
- Prompt `materi matematika/smp/prompt-audit/05-prompt-audit-persamaan-linear-satu-variabel.md` dibaca dan tetap tidak diubah. Target v3.1 memenuhi gerbang minimum 5 contoh dan 18 latihan (memiliki 7 contoh dan 20 latihan), diagnostik, transfer, delapan pertanyaan, kartu 12 komponen, pemetaan strategi, serta pemisahan validitas matematis/kelayakan desain/efektivitas siswa.
- Temuan v2.0 yang diperbaiki pada v3.0: heading §16 ganda; P1 pecahan tidak ada dalam diagnostik; tidak ada contoh kerja identitas/kontradiksi; pemetaan strategi §27.6 tidak ada; head-to-head belum membandingkan metode berbeda pada soal yang sama; daftar hitung ulang dan spesifikasi visual belum tersedia; beberapa pembahasan masih memakai “pindah ruas” secara mekanis.
- Revisi v3.0 menambahkan prasyarat P1 dan retest paralel, contoh identitas/kontradiksi, tiga kasus solusi dan larangan membagi koefisien nol, head-to-head, 20 latihan, lima transfer, pemetaan strategi, matriks batas enam dimensi, kisi-kisi, daftar hitung ulang, dan spesifikasi visual.
- **Koreksi audit v3.1:** alur belajar disusun eksplisit menjadi PASS kesiapan prasyarat → contoh DITANYAKAN/DIKETAHUI/Tiga Langkah Dasar → latihan → PASS akhir → strategi cepat → transfer. Perkalian kedua ruas kini dibatasi pada pengali bukan nol agar transformasi ekuivalen tidak kehilangan informasi. Klaim kasus identitas/kontradiksi diposisikan sebagai target desain penalaran internal, bukan rincian yang diklaim eksplisit dalam sumber TKA. Inspeksi satu kandidat dinyatakan hanya mengonfirmasi kandidat, bukan membuktikan keunikan; beberapa tebakan gagal tidak membuktikan kontradiksi. Kunci transfer 2 menurunkan panjang sisi dari keliling dibagi tiga secara eksplisit. Salah ketik dan spesifikasi diagram garis bilangan diperbaiki.
- Pemetaan strategi mengikuti §27.6: operasi invers dua ruas, penyederhanaan struktur, dan inspeksi/penalaran balik masing-masing memiliki butir rutin, variasi, kontra/batas, serta transfer/penalaran. Pada inspeksi, latihan 13 secara eksplisit mengajarkan bahwa tebakan yang gagal bukan bukti tidak ada solusi; reduksi 5=9 adalah bukti. Transfer 3 membedakan substitusi sebagai uji dugaan dari penyederhanaan sebagai pembuktian.
- Tingkat klaim tetap dipisahkan: valid secara matematis; layak secara desain; efektivitas pada siswa **BELUM DIUJI**. Tidak ada klaim bahwa strategi tertentu paling cepat atau paling efektif pada siswa.

### 30.53.2 Sumber dan batas verifikasi
- **Pusmendik, Kerangka TKA Matematika SMP:** secara eksplisit mencantumkan “Persamaan linear satu variabel” di elemen Aljabar, sub-elemen Persamaan dan Pertidaksamaan Linier; kompetensi mencakup memahami, mengaplikasikan, dan bernalar lebih tinggi. Bentuk soal resmi dicatat pada portal per contoh soal. https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students** (rilis April 2015, revisi Januari 2019): tiga rekomendasi terkonfirmasi; rekomendasi 1 dan 2 memiliki tingkat bukti minimal, rekomendasi 3 tingkat bukti moderat. Sumber pedagogi AS, bukan standar TKA Indonesia. https://ies.ed.gov/ncee/wwc/practiceguide/20
- **IES/REL, Toolkit to Support Evidence-Based Algebra Instruction:** Module 2 mendukung penggunaan bahasa matematika presisi, misalnya “subtract 5 from both sides”, dan membedakan bahasa “move over” yang berpotensi menyesatkan. Sumber pedagogi, bukan standar TKA Indonesia. https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/
- PDF Perka BSKAP 047/H/AN/2025 dan Kepka BSKAP 046/H/KR/2025 dilaporkan gagal diunduh pada audit yang diserahkan; batas ini dicatat. Cakupan inti diverifikasi melalui portal resmi Pusmendik. CP dan Panduan Matematika Fase A–F digunakan sebagai konteks kurikulum, bukan batas maksimum TKA.

### 30.53.3 Verifikasi repositori dan batas pekerjaan
- Materi v3.1 dan catatan ini diterapkan langsung pada `main`, lalu di-fetch ulang. Prompt audit tidak diubah karena selaras.
- §30.49–§30.52 dipertahankan; catatan ini menggunakan nomor §30.53 berikutnya.
- HTML sumber tidak diubah; tidak dibuat branch tambahan; tidak ada H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Status akhir **LULUS AUDIT DESAIN DAN AUDIT MATEMATIKA INTERNAL**, dengan catatan klaim 70 pemeriksaan berasal dari laporan eksternal dan tidak diulang penuh pada sesi penerapan ini.


## 30.54 Audit substantif ulang SMP 2.2 — Pertidaksamaan Linear Satu Variabel (31 Desember 2026)

### 30.54.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/06-pertidaksamaan-linear-satu-variabel.md`, revisi 3.0; diterapkan langsung pada branch `main`.
- Status: **LULUS AUDIT DESAIN** berdasarkan desk review materi, kesesuaian prompt, verifikasi sumber, dan pemeriksaan matematis terarah. Status ini bukan klaim uji siswa atau efektivitas empiris.
- Materi v3.0 memperluas v2.0 menjadi 8 contoh kerja, 26 latihan beserta kunci, 4 transfer berkunci, diagnostik adaptif 5 prasyarat × 7 kolom, remediasi, dua head-to-head, spesifikasi empat visual, kisi-kisi per butir, pemetaan strategi §27.6, skor desain §27.3, delapan pertanyaan audit, dan kartu 12 komponen.
- Temuan substantif yang ditangani dalam v3.0: kasus koefisien nol/variabel hilang (semua nilai atau tanpa solusi); larangan membagi dengan nol; peringatan transformasi yang melibatkan bentuk bertanda tak tentu melalui kontra-contoh `6/x > 2`; diagnostik P3 substitusi; naskah guru dengan respons diharapkan dan korektif; gerbang kesiapan awal PASS setelah pemahaman konsep; pembacaan garis bilangan dua arah; dan adaptasi contoh resmi No. 13 yang diberi label.
- **Pemeriksaan repositori ini:** contoh kerja dan kunci terarah diperiksa; seluruh perhitungan terprogram yang dijalankan pada sesi ini lulus, termasuk batas `x > 5`, pembalikan `-4x ≤ 12 ⇒ x ≥ -3`, geometri `0 < x < 4`, interval `1 ≤ x < 4`, variabel hilang (semua nilai/tanpa solusi), kapasitas lift (12 kotak), roti (5), pulsa (12 menit), saldo perjalanan (12), serta contoh tarif antar (7 km tepat; 8 km melebihi anggaran). Pemeriksaan ini bukan eksekusi ulang penuh skrip audit eksternal.
- Laporan audit eksternal yang diserahkan menyatakan 8 contoh, 26 latihan, dan 4 transfer dihitung ulang independen menggunakan skrip terpisah dan tidak ditemukan kesalahan hitung/kunci pada v2.0. Klaim tersebut dicatat sebagai hasil eksternal, bukan diklaim dijalankan ulang oleh sesi repositori ini.
- Koreksi editorial tambahan pada penerapan: istilah visual “dua garis berpotongan” diganti menjadi “irisan dua syarat pada satu garis bilangan”; salah ketik “mencerminikan” diperbaiki; pemetaan strategi §27.6 diselaraskan dengan butir transfer sebenarnya (T3 untuk operasi setara, T4 untuk garis bilangan, T1–T2 untuk domain konteks). Klaim bahwa contoh resmi No. 13 tidak meminta garis bilangan dibatasi pada contoh yang diperiksa, bukan digeneralisasi ke seluruh bank soal.
- Prompt audit `materi matematika/smp/prompt-audit/06-prompt-audit-pertidaksamaan-linear-satu-variabel.md` diperiksa pada `main`; mandat, hierarki sumber, diagnostik adaptif, delapan pertanyaan, kartu 12 komponen, rubrik strategi, dan larangan perubahan HTML/branch/H5P/deploy/cloud selaras. Prompt tidak diubah.

### 30.54.2 Sumber dan batas verifikasi
- **Pusmendik, Kerangka TKA Matematika SMP/MTs:** matriks Aljabar mencantumkan tiga butir pada sub-elemen “Persamaan dan Pertidaksamaan Linier”, termasuk pertidaksamaan linear satu variabel. Contoh resmi No. 13 berformat PGK MCMA; model tarif tetap Rp12.000 + Rp4.000/km dan anggaran tidak lebih dari Rp40.000; kunci resmi adalah pernyataan 1, 2, dan 3. Sumber diperiksa langsung: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students (2015; revisi 2019):** tiga rekomendasi terkonfirmasi; dua pertama berating bukti minimal dan rekomendasi ketiga moderat. Dipakai sebagai dukungan pedagogi, bukan standar TKA Indonesia. https://ies.ed.gov/ncee/wwc/practiceguide/20
- **IES/REL, Toolkit to Support Evidence-Based Algebra Instruction:** contoh bahasa matematis presisi “subtract 5 from both sides” dibanding “move the 5 over” diverifikasi. Ini dukungan pedagogi, bukan norma TKA Indonesia. https://ies.ed.gov/ncee/rel/algebra-middle-and-high-school/
- PDF Perka BSKAP 047 tidak dapat diambil ulang dari lingkungan audit pada sesi ini; verifikasi PDF pada tingkat repositori dirujuk sesuai catatan sebelumnya, tanpa klaim kutipan baru. CP Fase D dipakai berdasarkan pembacaan terdokumentasi dan tidak diperlakukan sebagai batas maksimum TKA. HTML sumber SMP bagian 2.2 dibaca: memuat aturan pembalikan tanda, tiga contoh, dan redaksi mekanis “pindahkan 5”; tidak memuat penggabungan domain `x > 0` pada contoh persegi panjang. HTML tetap tidak diubah.

### 30.54.3 Verifikasi repositori dan batas pekerjaan
- Materi v3.0 dan catatan ini diterapkan langsung ke `main`; prompt tidak diubah karena selaras.
- ACUAN di `main` dipertahankan sebagai sumber otoritatif. Salinan ACUAN yang diunggah memakai §30.50 untuk SMP 2.2, yang bertabrakan dengan catatan §30.50–§30.53 pada `main`; karena itu catatan baru menggunakan §30.54 dan tidak menimpa riwayat.
- Catatan patch yang menduga cacat editorial serupa pada materi 04/05 tidak dimasukkan sebagai temuan: hal tersebut di luar target batch ini dan tidak menjadi dasar perubahan file tersebut.
- HTML sumber tidak diubah; tidak dibuat branch tambahan; tidak ada H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Status akhir: **LULUS AUDIT DESAIN**, dengan aset visual terpisah belum diproduksi dan unduhan ulang PDF Perka 047 belum berhasil sebagai gap nonkritis.

## 30.55 Audit substantif SMP 2.3 — Sistem Persamaan Linear Dua Variabel (31 Desember 2026)

### 30.55.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/07-sistem-persamaan-linear-dua-variabel.md`, revisi 2.1; diterapkan langsung pada `main`.
- Status: **LULUS AUDIT DESAIN** setelah desk review, pemeriksaan sumber, dan verifikasi matematis terarah. Materi memuat 6 contoh kerja, 24 latihan berkunci (termasuk 5 simulasi PG/PGK), 4 transfer berkunci, metode eliminasi/substitusi/grafik, kasus satu/tidak ada/tak hingga solusi, diagnostik adaptif, strategi, kisi-kisi, dan kartu audit.
- **Koreksi sumber resmi:** contoh SPLDV pada portal Pusmendik yang diperiksa adalah **No. 14**, bukan No. 3. Bentuknya PGK Kategori, dengan solusi pasangan diketahui dan pernyataan tentang parameter dinilai Benar/Salah. Materi menghapus label level kognitif spesifik per butir yang tidak ditampilkan terpisah pada halaman yang diperiksa.
- Bagian 2.3 HTML sumber diperiksa ulang: berisi definisi SPLDV, eliminasi/substitusi, analogi harga barang, dan tiga contoh kerja. Materi mengambil pola eliminasi dan pemodelan harga sebagai pembanding, lalu memperluas ke grafik, tiga kemungkinan jumlah solusi, dan pemilihan strategi. HTML tidak diubah.
- Pemeriksaan sesi repositori: **21 pemeriksaan aritmetika terarah lulus**, mencakup solusi contoh dan latihan numerik, model tiket/harga, pemeriksaan kedua persamaan asal, dan pernyataan parameter. Laporan audit eksternal pada materi yang diserahkan menyatakan 57 pemeriksaan independen lulus; skrip eksternal tidak dijalankan ulang penuh dalam sesi ini.
- Prompt `materi matematika/smp/prompt-audit/07-prompt-audit-sistem-persamaan-linear-dua-variabel.md` diperiksa dan tetap tidak berubah karena selaras.

### 30.55.2 Sumber dan batas verifikasi
- **Pusmendik, Kerangka TKA Matematika SMP:** matriks Aljabar mencantumkan SPLDV dalam sub-elemen Persamaan dan Pertidaksamaan Linier. Contoh publik No. 14 menggunakan PGK Kategori; portal yang diperiksa menampilkan kunci A Benar, B Benar, C Salah. https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students** (2015; revisi 2019): tiga rekomendasi, dua pertama berating bukti minimal dan rekomendasi ketiga moderat. Sumber pedagogi, bukan standar TKA Indonesia. https://ies.ed.gov/ncee/wwc/practiceguide/20
- CP Fase D dan Panduan Matematika Fase A–F digunakan sebagai konteks berdasarkan rekonsiliasi terdokumentasi pada ACUAN; PDF tidak diambil ulang pada sesi ini.

### 30.55.3 Verifikasi repositori dan batas pekerjaan
- Materi revisi 2.1 dan catatan ini diterapkan serta di-fetch ulang dari `main`; prompt tetap.
- Tidak ada perubahan HTML, branch tambahan, H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Klaim 57 pemeriksaan berasal dari laporan audit eksternal; pemeriksaan repositori sesi ini terbatas pada 21 pemeriksaan terarah.

## 30.56 Audit substantif SMP 2.5 — Fungsi (31 Desember 2026)

### 30.56.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/08-fungsi.md`, revisi 2.1; diterapkan langsung pada `main`.
- Status: **LULUS AUDIT DESAIN** berdasarkan desk review, koreksi sumber, dan verifikasi matematis terarah. Materi memuat 6 contoh kerja, 23 latihan berkunci (18 bertingkat + 5 simulasi format TKA), 4 transfer, lima representasi, domain/kodomain/range, uji garis vertikal, diagnostik, strategi, dan audit delapan pertanyaan.
- **Koreksi sumber HTML:** bagian 2.5 ternyata berisi definisi fungsi, notasi f(x)/g(x), pengantar domain/range, dan tiga contoh (f(4) dari f(x)=3x−5; mencari a jika f(a)=9 pada f(x)=2x+1; serta h(−3) untuk h(x)=x²+2). Klaim lama bahwa HTML hanya memuat judul dihapus. Materi revisi memperluas konsep dan representasi; contoh kuadrat sumber tidak diposisikan sebagai kompetensi inti. HTML tidak diubah.
- Contoh resmi Fungsi pada portal Pusmendik adalah No. 15, bentuk PG, dengan konteks berat total batang logam sebagai fungsi banyak batang; D19 pada materi mensimulasikan substitusi input pada fungsi kontekstual. Formula dalam stimulus resmi tidak terbaca pada ekstraksi teks, sehingga tidak direkonstruksi.
- Pemeriksaan sesi repositori: **9 pemeriksaan matematis terarah lulus**, meliputi substitusi, range untuk domain terbatas, dan biaya kontekstual. Laporan audit eksternal menyatakan 75 pemeriksaan lulus; skrip eksternal tidak dijalankan ulang penuh.
- Pemetaan strategi uji garis vertikal dilengkapi dua butir rutin; jumlah strategi pada pertanyaan audit diselaraskan menjadi empat, sama dengan tabel §16.1.
- Prompt `materi matematika/smp/prompt-audit/08-prompt-audit-fungsi.md` diperiksa dan tetap tidak berubah karena selaras. Patch yang diserahkan memakai catatan ACUAN §30.36.9 yang sudah usang; keputusan dan hasil batch ini dicatat pada §30.56 tanpa menerapkan nomor lama tersebut.

### 30.56.2 Sumber dan batas verifikasi
- **Pusmendik, Kerangka TKA Matematika SMP:** sub-elemen Fungsi secara eksplisit mencantumkan relasi/fungsi (domain, kodomain, range) dan penyajiannya; contoh publik No. 15 berbentuk PG. https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students** (2015; revisi 2019): tiga rekomendasi pedagogi aljabar dan tingkat bukti yang berbeda; bukan standar TKA Indonesia. https://ies.ed.gov/ncee/wwc/practiceguide/20
- CP Fase D digunakan sebagai konteks representasi sesuai rekonsiliasi terdokumentasi pada ACUAN; PDF tidak diambil ulang pada sesi ini.

### 30.56.3 Verifikasi repositori dan batas pekerjaan
- Materi revisi 2.1 dan catatan ini diterapkan serta di-fetch ulang dari `main`; prompt tetap.
- Tidak ada perubahan HTML, branch tambahan, H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Klaim 75 pemeriksaan berasal dari laporan audit eksternal; pemeriksaan repositori sesi ini terbatas pada 9 pemeriksaan terarah.

## 30.57 Audit substantif SMP 2.6 — Barisan dan Deret (31 Desember 2026)

### 30.57.1 Hasil audit dan keputusan
- Materi final: `materi matematika/smp/materi-final/09-barisan-dan-deret.md`, revisi 2.1; diterapkan langsung pada `main`.
- Status: **LULUS AUDIT DESAIN** berdasarkan desk review dan verifikasi matematis terarah. Materi memuat 8 contoh, 28 latihan berkunci, 4 transfer, pola konkret, tabel posisi-suku, barisan aritmetika, masalah balik, deret berhingga, pola beda berubah, diagnostik, strategi, kisi-kisi, dan kartu audit.
- Contoh resmi portal yang relevan: No. 16 adalah pola titik segitiga dan menanyakan pola ke-6 (PG, kunci 21); No. 17 adalah potongan papan 240 cm yang berkurang 12 cm per potongan untuk 9 potongan (PGK Kategori, kunci Salah–Benar–Benar). Latihan 13 diberi label adaptasi Les Cadas atas pola titik No. 16.
- Pemetaan strategi §27.6 diperbaiki: selisih berurutan menggunakan transfer T3; rumus suku ke-n menggunakan transfer T1–T2; pasangan suku ujung tetap menggunakan T1–T2. Dengan demikian contoh/latihan masalah balik tidak menggantikan butir transfer dalam pemetaan.
- Pemeriksaan sesi repositori: **26 pemeriksaan matematis terarah lulus**, mencakup suku ke-n, beda negatif, jumlah deret, masalah balik, pola beda berubah, pilihan PG/PGK, dan empat transfer. Laporan audit eksternal pada materi yang diserahkan menyatakan 65 pemeriksaan independen lulus; skrip eksternal tidak dijalankan ulang penuh.
- Prompt `materi matematika/smp/prompt-audit/09-prompt-audit-barisan-dan-deret.md` diperiksa dan tetap tidak berubah karena selaras.

### 30.57.2 Sumber dan batas verifikasi
- **Pusmendik, Kerangka TKA Matematika SMP:** matriks Aljabar mencantumkan barisan berhingga bilangan dan deret berhingga bilangan. Contoh No. 16 (pola titik, PG) dan No. 17 (potongan papan, PGK Kategori) diperiksa pada portal. https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
- **IES/WWC, Teaching Strategies for Improving Algebra Knowledge in Middle and High School Students** (2015; revisi 2019): digunakan sebagai dukungan pedagogi aljabar umum, bukan bukti khusus untuk metode pengajaran barisan Les Cadas. https://ies.ed.gov/ncee/wwc/practiceguide/20
- Minnesota STEM Teacher Center dan Carnegie Learning dicatat sebagai dukungan pedagogi berdasarkan status pemeriksaan dalam materi; halaman penuh tidak diambil ulang pada sesi ini. IES/REL juga tidak diklaim sebagai sumber khusus barisan.

### 30.57.3 Verifikasi repositori dan batas pekerjaan
- Materi revisi 2.1 dan catatan ini diterapkan serta di-fetch ulang dari `main`; prompt tetap.
- Tidak ada perubahan HTML, branch tambahan, H5P, deployment, cloud provisioning, atau uji siswa/pilot.
- Klaim 65 pemeriksaan berasal dari laporan audit eksternal; pemeriksaan repositori sesi ini terbatas pada 26 pemeriksaan terarah.

## 30.58 Audit substantif ulang SMP 3.3 — Kekongruenan dan Kesebangunan (31 Desember 2026)

- Materi: `smp/materi-final/12-kekongruenan-dan-kesebangunan.md`, revisi 1.1, diterapkan pada `main`.
- Audit mencakup definisi kongruen/sebangun, korespondensi titik, SSS/SAS/ASA/AAS, AA/SSS/SAS untuk kesebangunan, batas SSA, faktor skala dan luas (k^2), serta head-to-head proporsi vs faktor skala.
- Materi memuat 6 contoh, 18 latihan berkunci, 4 transfer. Catatan patch/laporan yang diserahkan menyatakan 29 pemeriksaan matematis independen lulus; angka tersebut diatribusikan ke laporan pembuat patch, bukan klaim skrip dijalankan ulang penuh pada sesi ini.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.58. PDF modul kesebangunan tidak berhasil diverifikasi ulang dalam laporan sumber; status akses dipertahankan secara jujur.

## 30.59 Audit substantif ulang SMP 3.5 — Transformasi Geometri (31 Desember 2026)

- Materi: `smp/materi-final/14-transformasi-geometri.md`, revisi 2.1; basis substantif berasal dari materi/patch v2.0 yang diserahkan.
- Cakupan transformasi tunggal, pusat selain O melalui koordinat relatif, invariant gerak kaku/dilatasi, (k) negatif, luas (k^2), 8 contoh, 27 latihan berkunci, dan 4 transfer.
- Laporan patch menyatakan hitung ulang independen atas 8 contoh, 27 latihan, dan 4 transfer tanpa kesalahan hitung/kunci pada versi sebelumnya. Review LLM sesi ini membetulkan salah ketik koordinat pada pembahasan Latihan 19: bayangan yang benar adalah ((-4,6)), bukan ((-4,3)); (k=2) tetap benar.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.59. Tidak ada klaim pilot siswa atau efektivitas empiris.

## 30.60 Audit ulang SMP 3.1 — Sudut (31 Desember 2026)

- Materi: `smp/materi-final/10-sudut.md`, revisi 1.1.
- Pemeriksaan meliputi pasangan sudut pada garis berpotongan, relasi pada garis sejajar-transversal dengan syarat kesejajaran dinyatakan, jumlah sudut segitiga, 6 contoh, 18 latihan berkunci, dan 4 transfer.
- Nilai numerik pada contoh dan latihan yang ditinjau konsisten dengan relasi sudut yang dinyatakan. Status LULUS AUDIT DESAIN dipertahankan sebagai desk review; tidak ada klaim uji siswa.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.60.

## 30.61 Audit ulang SMP 3.2 — Teorema Pythagoras (31 Desember 2026)

- Materi: `smp/materi-final/11-teorema-pythagoras.md`, revisi 2.0.
- Cakupan dibatasi pada segitiga siku-siku, hipotenusa, pencarian sisi, tripel, diagonal/jarak, satuan, dan bentuk akar eksak. Materi memuat 6 contoh, 22 latihan berkunci, dan 4 transfer.
- Dokumen menyatakan seluruh hitungan contoh, latihan, dan transfer diperiksa ulang secara independen. Review sesi ini mengonfirmasi struktur cakupan dan kunci utama yang ditinjau; tidak mengklaim skrip lengkap dijalankan ulang.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.61.

## 30.62 Audit ulang SMP 3.4 — Jaring-Jaring Bangun Ruang (31 Desember 2026)

- Materi: `smp/materi-final/13-jaring-jaring-bangun-ruang.md`, revisi 2.0.
- Koreksi geometri utama dipertahankan: selimut kerucut berupa juring, bukan selalu setengah lingkaran; prisma segiempat tidak otomatis balok; dan jumlah bidang yang tepat belum cukup untuk menjamin susunan merupakan jaring-jaring sah.
- Materi memuat 6 contoh, 20 latihan berkunci, dan 4 transfer. Laporan materi menyatakan pemeriksaan manual serta 18 pemeriksaan eksak otomatis lulus; angka pemeriksaan otomatis diatribusikan pada laporan yang diserahkan.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.62.

## 30.63 Audit ulang SMP 3.6 — Luas dan Volume Bangun Ruang (31 Desember 2026)

- Materi: `smp/materi-final/15-luas-dan-volume-bangun-ruang.md`, revisi 2.1.
- Pemisahan cakupan dipertahankan: volume prisma, limas, dan bola sebagai inti eksplisit TKA; luas permukaan serta tabung/kerucut sebagai konteks pendukung CP.
- Materi memuat 6 contoh, 24 latihan berkunci, dan 4 transfer. Laporan audit yang diserahkan mencatat 46 pemeriksaan; tidak dinyatakan bahwa seluruh skrip eksternal dijalankan ulang pada sesi ini.
- Review LLM sesi ini memperjelas dua hal: (1) (V_{limas}=rac13 L_{alas}t) adalah hubungan volume dengan prisma sepadan, bukan klaim tiga limas sembarang selalu dapat disusun secara fisik menjadi prisma; (2) pada limas, rusuk sisi tegak/tinggi sisi tegak dibedakan dari tinggi tegak. Istilah garis pelukis tidak digunakan untuk rusuk limas; istilah itu dipertahankan untuk kerucut.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.63.

## 30.64 Audit ulang SMP 4.1 — Statistika (Pengolahan Data) (31 Desember 2026)

- Materi: `smp/materi-final/16-statistika-pengolahan-data.md`, revisi 2.1.
- Materi memuat 8 contoh, 25 latihan berkunci, dan 4 transfer; cakupan mencakup perumusan pertanyaan, empat representasi, mean/median/modus/range, tabel frekuensi, perbandingan kelompok, pencilan, serta mean terkonteks.
- Laporan audit yang diserahkan menyatakan 134 pemeriksaan matematis lulus. Review LLM sesi ini menemukan ketidakcocokan pada analisis pengecoh D20: uraian menyebut rata-rata kategori 6 sebagai opsi A, padahal opsi A bernilai 5. Stimulus D20 diperbaiki menjadi frekuensi 4×2, 6×5, 8×3; mean berbobot (62/10=6{,}2), sedangkan rata-rata kategori (6{,}0) kini menjadi pengecoh B. Kunci C dihitung ulang.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.64.

## 30.65 Audit ulang SMP 4.2 — Peluang (31 Desember 2026)

- Materi: `smp/materi-final/17-peluang.md`, revisi 2.0.
- Cakupan membedakan peluang teoretis, frekuensi relatif, dan frekuensi harapan; syarat hasil dasar sama mungkin; komplemen; batas inferensi sampel; dan alat tidak seimbang. Materi memuat 8 contoh, 27 latihan berkunci, dan 4 transfer.
- Laporan materi menyatakan 59 pemeriksaan independen lulus. Angka tersebut diatribusikan pada laporan yang diserahkan; skrip lengkap tidak dijalankan ulang pada sesi ini. Review LLM sesi ini tidak menemukan kesalahan hitung pada butir-butir utama yang ditinjau.
- Prompt audit diperbarui agar hasil dan gap dicatat pada §30.65.

## 30.66 Rekonsiliasi batch review LLM SMP 3.1–4.2 dan patch terkait (31 Desember 2026)

- Delapan materi SMP 3.1–4.2 diperbarui pada branch `main` dari berkas yang diserahkan; koreksi review sesi ini dicatat pada revisi materi terkait di §30.59, §30.63, dan §30.64.
- Prompt audit untuk SMP 3.1–4.2 disinkronkan ke nomor catatan aktif §30.58–§30.65. Prompt 2.3, 2.5, dan 2.6 juga disinkronkan ke §30.55–§30.57.
- Patch Fungsi v2.0 yang diserahkan tidak diterapkan ulang karena materi `08-fungsi.md` di `main` sudah berada pada revisi 2.1 dengan blob berbeda dari basis patch; tidak ada perubahan isi Fungsi pada batch ini.
- Patch 3.3 dan 3.5 tidak diterapkan mentah sebagai patch terpisah karena materi lengkap revisi yang diserahkan telah menjadi sumber pembaruan; catatan auditnya dinormalisasi menjadi §30.58 dan §30.59 agar tidak bertabrakan pada nomor §30.58.
- HTML sumber tidak diubah. Tidak dibuat branch lain, H5P, deployment, atau cloud provisioning. Uji siswa/pilot tidak menjadi gerbang audit desain.
- Verifikasi akhir wajib mencocokkan materi, prompt, dan catatan ini dari `main`; klaim angka pemeriksaan eksternal tetap dibedakan dari pemeriksaan yang dilakukan pada sesi ini.


## 30.67 Protokol audit silang lintas materi SMP 1.1–4.2 (31 Desember 2026)

### 30.67.1 Tujuan dan ruang lingkup
Audit silang memeriksa konsistensi antarmateri SMP 1.1–4.2 sebagai satu rangkaian belajar dan satu paket persiapan TKA. Audit ini tidak menggantikan audit substantif per bab, tidak otomatis menyatakan seluruh butir soal benar, dan tidak mengubah HTML sumber. Cakupan mencakup materi final, prompt audit yang relevan, kisi-kisi/pemetaan TKA, serta catatan keputusan dalam ACUAN ini.

### 30.67.2 Dimensi pemeriksaan wajib
1. **Konsistensi konsep dan istilah:** definisi, notasi, simbol, satuan, konvensi, syarat rumus, dan batas penerapan tidak saling bertentangan.
2. **Urutan prasyarat dan progresi:** konsep yang dipakai pada bab berikutnya telah diperkenalkan atau diberi pengantar yang memadai; tingkat formalitas dan kompleksitas meningkat secara wajar.
3. **Konsistensi representasi:** hubungan antara bahasa, simbol, tabel, diagram, grafik, gambar, dan model kontekstual dijelaskan dengan cara yang sejalan.
4. **Konsistensi prosedur:** algoritma, strategi, cara cepat, pembulatan, ketelitian, satuan, dan pemeriksaan jawaban menggunakan prinsip yang sama serta menyebutkan syaratnya.
5. **Kualitas soal dan kunci:** stimulus cukup, redaksi tidak multi-tafsir, opsi tunggal/jamak sesuai format, kunci dan pembahasan cocok, serta distraktor didukung alasan yang benar.
6. **Kesesuaian cakupan:** setiap topik diberi label inti TKA eksplisit, prasyarat/pendukung, atau pengayaan. CP dan dukungan pedagogis tidak diperlakukan sebagai bukti otomatis bahwa suatu topik adalah kisi-kisi eksplisit TKA.
7. **Konsistensi asesmen:** distribusi pengetahuan/pemahaman, aplikasi, dan penalaran serta format PG/PGK digunakan secara masuk akal; tidak ada klaim level atau format resmi yang tidak didukung sumber.
8. **Keterlacakan:** setiap temuan menunjuk file dan bagian/butir, bukti pembanding, dampak, rekomendasi, serta status penanganan.

### 30.67.3 Jalur pemeriksaan lintas bab
- **Bilangan dan estimasi (1.1–1.2):** operasi, sifat bilangan, faktorisasi, pangkat/akar, notasi ilmiah, pembulatan, estimasi, kewajaran hasil, dan konsistensi satuan sebagai dasar pemodelan.
- **Rasio (1.3) dengan aljabar (2.1–2.6):** rasio senilai/berbalik nilai, skala dan laju; transisi ke variabel, persamaan/pertidaksamaan, SPLDV, bentuk aljabar, fungsi, serta barisan/deret. Periksa agar istilah “rasio”, “laju”, “variabel”, “relasi”, “fungsi”, dan “pola” tidak dipakai dengan makna bergeser.
- **Geometri (3.1–3.6):** sudut → Pythagoras → kongruensi/kesebangunan → jaring-jaring → transformasi → luas/volume. Periksa korespondensi, ukuran/satuan, syarat bangun, hubungan 2D–3D, serta pemisahan tinggi tegak, tinggi sisi, rusuk, dan garis pelukis.
- **Data dan peluang (4.1–4.2):** konsistensi tabel/grafik, frekuensi, mean/median/modus/range, perbandingan kelompok, peluang teoretis/empiris, frekuensi relatif, dan frekuensi harapan. Pastikan kesimpulan tidak melampaui informasi atau ukuran sampel.
- **Lintas seluruh paket:** format instruksi, notasi, tingkat kesulitan, konteks, jumlah dan struktur latihan, label TKA/CP/pengayaan, serta pola pembahasan dan kunci.

### 30.67.4 Klasifikasi temuan dan aturan keputusan
Setiap temuan diberi satu status:
- **KONSISTEN:** tidak ditemukan konflik pada aspek yang dibandingkan.
- **PERLU KLARIFIKASI:** maksud mungkin benar, tetapi istilah, syarat, atau konteks belum cukup eksplisit.
- **KONFLIK:** dua atau lebih dokumen menyatakan hal yang tidak dapat sama-sama benar dalam konteks yang sama.
- **BELUM DAPAT DIVERIFIKASI:** bukti sumber, gambar, lampiran, atau perhitungan yang diperlukan belum tersedia/terbaca.

Tingkat risiko: **P0** (kesalahan konsep/kunci atau cakupan resmi yang berpotensi menyesatkan), **P1** (ketidakselarasan penting yang mengganggu pembelajaran/asesmen), **P2** (klarifikasi, konsistensi editorial, atau peningkatan kualitas). Perubahan hanya dilakukan setelah bukti dan konsekuensinya jelas. Bila bukti tidak cukup, catat gap; jangan menebak atau mengisi dari pengetahuan umum tanpa menandainya sebagai inferensi.

### 30.67.5 Format matriks hasil
Matriks audit silang minimal memuat: ID temuan; materi/file dan lokasi; materi/file pembanding; aspek; kutipan/rumusan yang dibandingkan; status; risiko; dasar bukti/sumber; rekomendasi; keputusan; file yang perlu diubah; verifikasi setelah perubahan. Temuan yang tidak memerlukan perubahan tetap dicatat sebagai konsisten atau keputusan dipertahankan.

### 30.67.6 Urutan pelaksanaan dan gerbang verifikasi
1. Inventarisasi seluruh 17 materi SMP 1.1–4.2, prompt audit terkait, dan indeks/status pada ACUAN; catat versi dan commit yang diperiksa.
2. Susun peta konsep/prasyarat serta kamus istilah, notasi, satuan, dan konvensi bersama.
3. Jalankan perbandingan berpasangan pada jalur lintas bab §30.67.3 dan pemeriksaan paket menyeluruh; tandai seluruh klaim yang memerlukan sumber resmi.
4. Audit ulang butir yang terdampak konflik, termasuk hitung independen untuk contoh/soal/kunci terkait. Jangan menyatakan seluruh bank soal tervalidasi hanya karena sampel atau skrip eksternal lulus.
5. Prioritaskan P0, kemudian P1, lalu P2. Ajukan atau terapkan koreksi terarah pada materi sumber dan selaraskan prompt bila referensi/mandatnya berubah.
6. Fetch ulang file yang berubah dari branch main, periksa diff, cocokkan materi–prompt–ACUAN, dan catat hasil serta batas pemeriksaan.

Gerbang akhir audit silang adalah: tidak ada temuan P0 terbuka; setiap P1 memiliki keputusan dan pemilik tindak lanjut; seluruh P2 tercatat; klaim sumber resmi dapat dilacak; dan semua perubahan terverifikasi pada main. Status “lulus audit silang” hanya boleh diberikan setelah gerbang ini dipenuhi.

### 30.67.7 Batasan operasional
Seluruh pekerjaan tetap pada branch `main`. Tidak membuat branch lain, tidak mengubah HTML sumber, tidak melakukan deployment, tidak memproduksi H5P, dan tidak melakukan provisioning cloud. Audit silang adalah review dokumen/konsep/soal; bukan uji empiris siswa atau validasi efektivitas pembelajaran.


## 30.68 Dokumen kerja cross-audit SMP 1.1–4.2 (31 Desember 2026)

- Dokumen kerja terperinci: [`materi matematika/cross-audit.md`](cross-audit.md). Dokumen ini memuat daftar wajib 17 materi dengan tautan, peta prasyarat awal, screening P0, matriks temuan, protokol pencatatan langsung pada bab, urutan paket, dan gerbang selesai.
- Status awal: rancangan dan screening; belum ada P0 yang dinyatakan terkonfirmasi. P0-SCR-01–11 adalah hipotesis pemeriksaan yang wajib diverifikasi terhadap isi materi.
- Setelah audit, setiap catatan konsistensi/temuan yang relevan harus dicatat langsung pada bab yang dikomentari dengan ID CA yang sama; dokumen cross-audit menjadi register induk dan menyediakan tautan/commit untuk tracking.
- Seluruh 17 materi SMP 1.1–4.2 adalah scope wajib. Pelaksanaan hanya pada branch `main`; larangan perubahan HTML, branch tambahan, H5P, deployment, dan cloud tetap berlaku.
