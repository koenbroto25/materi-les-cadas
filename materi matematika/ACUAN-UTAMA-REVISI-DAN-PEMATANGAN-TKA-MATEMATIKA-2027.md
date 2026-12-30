# ACUAN UTAMA REVISI DAN PEMATANGAN MATERI TKA MATEMATIKA SD & SMP 2027

> **ATURAN DOKUMEN — WAJIB DIPATUHI:** Untuk saat ini hanya boleh ada **SATU DOKUMEN ACUAN**, kecuali ada izin eksplisit dari pengguna. Dokumen ini adalah satu-satunya dokumen acuan. Semua analisis, temuan, gap, keputusan, roadmap, koreksi, status pekerjaan, dan hasil QA wajib dicatat dengan memperbarui dokumen ini. Jangan membuat README, roadmap terpisah, changelog terpisah, dokumen mapping, QA report, checklist, spesifikasi H5P, issue, maupun dokumen lain tanpa izin. Dua file HTML yang diunggah pengguna adalah **file sumber materi**, bukan dokumen acuan tambahan, dan harus tetap disimpan apa adanya. Jangan mengubah HTML, membuat H5P, menambah file lain, memecah materi, membuat branch lain, atau melakukan deployment tanpa izin pengguna.
>
> **Kaidah repo:** gunakan satu branch `main`; folder semua materi ini adalah `materi matematika/`; jangan pisahkan SD dan SMP ke folder tingkat atas berbeda. Satu dokumen acuan ini adalah sumber status/keputusan untuk seluruh pekerjaan berikutnya.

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

| Subbab sumber SD | Status awal | Temuan dan arahan |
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

## 19. Erratum integritas berkas HTML di GitHub — wajib ditangani sebelum revisi konten

Pemeriksaan ulang terhadap berkas unggahan asli dan berkas di GitHub menemukan bahwa berkas yang saat ini bernama `.html` di repository **bukan salinan byte-for-byte HTML asli**. Pada proses commit awal, isi yang masuk berasal dari teks hasil ekstraksi Files, bukan raw bytes HTML. Akibatnya, markup, CSS, dan struktur dokumen asli tidak terpelihara sebagai salinan asli.

| File | Ukuran unggahan asli | SHA-256 unggahan asli | Ukuran blob GitHub saat diperiksa | Status |
|---|---:|---|---:|---|
| SD HTML | 68.191 byte | `9f6846181d053097e1daec736a8753407f51fa4085c83f2fa561288d0a6a697d` | 29.815 byte | **BLOCKED — bukan salinan asli** |
| SMP HTML | 71.015 byte | `5ff7368a364c47667604f38d2a1a811163ef9c1294e503dafab96f9e5cbea3aa` | 31.568 byte | **BLOCKED — bukan salinan asli** |

Bukti pemeriksaan:
- File asli tersedia sebagai raw upload dan sudah diperiksa secara lokal.
- Repo HTML saat ini diawali teks hasil ekstraksi, bukan struktur dokumen HTML (misalnya `<!DOCTYPE html>`, elemen `html/head/body`).
- Ukuran GitHub yang tercatat pada tree tidak sama dengan ukuran unggahan asli.
- Karena itu, pernyataan sebelumnya bahwa HTML sudah tersimpan identik harus dianggap **dikoreksi dan dicabut**.

Tindakan wajib:
1. Jangan gunakan HTML GitHub yang sekarang sebagai master sumber untuk produksi atau edit.
2. Jangan menghapus atau menimpa sumber asli yang tersedia di percakapan/arsip kerja.
3. Ganti kedua file di GitHub dengan raw HTML asli hanya melalui mekanisme transfer file mentah yang mempertahankan byte asli; setelah penggantian, verifikasi ukuran dan SHA-256 sama dengan tabel di atas.
4. Jika konektor GitHub tidak mendukung transfer raw file dari attachment, tandai sebagai blocker dan minta pengguna melakukan satu kali upload melalui GitHub UI atau push dari komputer lokal. Jangan mengklaim sudah diperbaiki.
5. Jangan membuat file perantara/backup tambahan di repo karena aturan satu dokumen acuan dan dua HTML sumber tetap berlaku.
6. Dokumen acuan ini harus menjadi tempat pencatatan status pemulihan integritas sumber.

## 20. Status setelah rekonsiliasi ulang

| Area | Status | Catatan |
|---|---|---|
| Matriks resmi TKA SD | VERIFIED (framework) | Cakupan dirinci ulang di §18.1 |
| Matriks resmi TKA SMP | VERIFIED (framework) | Cakupan dirinci ulang di §18.2 |
| Audit isi HTML SD | IN_REVIEW | Materi dibaca dari raw unggahan; belum seluruh butir QA |
| Audit isi HTML SMP | IN_REVIEW | Materi dibaca dari raw unggahan; belum seluruh butir QA |
| Integritas HTML di GitHub | BLOCKED | File repo saat ini hasil ekstraksi teks, bukan raw HTML |
| Koreksi materi SD | REVISION_REQUIRED | Jangan ubah HTML sebelum izin |
| Koreksi materi SMP | REVISION_REQUIRED | Jangan ubah HTML sebelum izin |
| Produksi H5P/LMS | NOT_STARTED | Menunggu materi induk dan persetujuan |

## 21. Catatan perubahan dokumen

- **30 Desember 2026 — Phase 1 framework reconciliation:** matriks SD dan SMP dirinci ulang dari halaman resmi Pusmendik dan Buletin Asesmen Vol. 27. Dikoreksi status transformasi SMP menjadi cakupan inti; volume SMP dibatasi ke prisma, limas, bola; data SD dipertegas tanpa mean/median/modus sebagai sub-elemen eksplisit.
- **30 Desember 2026 — Integrity erratum:** ditemukan file HTML GitHub sebelumnya merupakan hasil ekstraksi teks, bukan raw HTML unggahan. Status integritas diturunkan menjadi BLOCKED; ukuran dan SHA-256 asli dicatat. Tidak ada perubahan pada HTML atau produksi H5P yang dilakukan.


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
| Revisi dua HTML | BLOCKED / menunggu izin | Sumber tidak diubah |
| Validasi efektivitas strategi | NOT TESTED | Perlu uji diagnostik/pilot dan analisis hasil siswa |
| Integritas raw HTML GitHub | BLOCKED | Tetap mengikuti erratum §19; jangan menganggap blob repo saat ini sebagai sumber raw asli |


## 24. Phase 4 — Target kecepatan penyelesaian soal dan kalibrasi tingkat kesulitan subjektif (30 Desember 2026)

### 24.1 Prinsip baru: cara cepat harus sahih sekaligus memenuhi target waktu

Audit cara cepat tidak boleh berhenti pada pertanyaan “apakah prosedurnya benar?”. Untuk simulasi TKA, strategi juga harus dinilai dari apakah siswa yang telah menguasai prasyarat dapat menyelesaikan soal secara akurat dalam target waktu. Metode yang benar tetapi secara konsisten terlalu lambat bukan strategi ujian yang optimal.

Gunakan angka operasional awal yang diajukan dalam rancangan simulasi:
- anggaran rata-rata: **2,5 menit per soal**;
- target soal yang dirasakan mudah: sekitar **1 menit**;
- target soal yang dirasakan sedang: sekitar **1,5 menit**;
- target soal yang dirasakan sulit: sekitar **2 menit**;
- sisa anggaran dipertahankan sebagai cadangan untuk soal yang ternyata memerlukan waktu lebih panjang, perpindahan strategi, dan pemeriksaan ulang.

Angka tersebut adalah **target latihan/simulasi yang diusulkan**, bukan klaim bahwa semua soal TKA resmi mempunyai batas waktu individual yang sama. Anggaran aktual harus dihitung dari durasi dan jumlah soal pada paket/sesi TKA resmi yang sedang digunakan. Jika anggaran 2,5 menit merupakan rata-rata sesi, jangan mengartikannya sebagai batas keras setiap butir. Target 1/1,5/2 menit menyediakan ruang cadangan terhadap rata-rata 2,5 menit.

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

### 24.8 Status Phase 4

| Area | Status | Catatan |
|---|---|---|
| Model waktu 2,5 menit rata-rata | PROPOSED BASELINE | Angka operasional dari rancangan simulasi; perlu dicocokkan dengan durasi dan jumlah soal paket aktual |
| Target mudah/sedang/sulit 1/1,5/2 menit | PROPOSED BASELINE | Kategori subjektif siswa; perlu validasi pilot |
| Pembedaan persepsi dan kinerja aktual | DEFINED | Wajib catat persepsi, waktu, ketepatan, kesalahan, keyakinan |
| Rubrik kelulusan metode cepat | DEFINED | Akurasi, pemahaman, kecocokan, penghematan waktu |
| Pengukuran empiris metode SD/SMP | NOT TESTED | Belum ada sampel waktu/akurasi siswa sasaran |
| Klaim keunggulan metode tertentu | NOT APPROVED | Tidak boleh menyebut metode tercepat/terbaik sebelum uji yang adil |

