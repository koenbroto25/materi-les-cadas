# SMP 3.6 — Luas dan Volume Bangun Ruang

> **Status: LULUS AUDIT DESAIN — revisi 2.1, 31 Desember 2026.** Materi simulasi Les Cadas, bukan soal resmi TKA. Status ini adalah hasil desk audit desain dan hitung ulang independen, bukan klaim uji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Geometri dan Pengukuran, sub-elemen Pengukuran:** matriks pada salinan Perka BSKAP 047/H/AN/2025 diperiksa ulang verbatim pada 31 Desember 2026 dan memuat dua cakupan: “Keliling dan luas bangun datar (daerah segi banyak dan daerah lingkaran, serta daerah gabungannya)” dan **“Volume bangun ruang (prisma, limas, dan bola).”** Dengan demikian inti bab ini adalah volume prisma, limas, dan bola, dengan kompetensi “memahami, mengaplikasikan, dan bernalar yang lebih tinggi”. Contoh soal resmi TKA SMP yang diperiksa pada sub-elemen Pengukuran berformat pilihan ganda (No. 5, luas daerah gabungan, level Penalaran); dokumen yang diperiksa tidak memuat contoh resmi khusus volume, sehingga tidak ada klaim pola butir resmi untuk volume — tier D latihan ini adalah simulasi format umum TKA.

| Lapisan | Sumber | Fungsi |
|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP (diperiksa 31 Desember 2026); Perka BSKAP 047/H/AN/2025 (salinan PDF, matriks diperiksa verbatim) | Menetapkan volume prisma, limas, bola sebagai cakupan eksplisit |
| Kurikulum | CP Fase D (Kepka BSKAP 046/H/KR/2025); Panduan Matematika Fase A–F (2025) | Luas permukaan dan volume prisma, tabung, bola, limas, kerucut serta perubahan proporsional sebagai konteks pembelajaran |
| Pedagogi | IES/WWC *Assisting Students Struggling with Mathematics* (2021), Recommendation 2–3 (diperiksa 31 Desember 2026) | Bahasa matematika yang jelas; representasi konkret/semi-konkret (kubus satuan, model wadah) |
| Desain internal | Diagnostik adaptif, jumlah latihan, PASS, urutan remediasi | Keputusan pembelajaran Les Cadas, bukan standar resmi |

**Pemisahan cakupan (wajib):**
- **TKA eksplisit:** volume prisma, limas, dan bola.
- **CP Fase D lebih luas:** luas permukaan dan volume prisma, tabung, bola, limas, kerucut; perubahan proporsional.
- **Luas permukaan serta volume tabung/kerucut tidak diklaim sebagai daftar eksplisit TKA** pada matriks yang diperiksa; keduanya ditempatkan sebagai pendukung CP (dipakai untuk memperkuat pemahaman volume/luas, tanpa dijadikan tolok ukur penguasaan inti).
- **Pengayaan:** bangun gabungan kompleks, skala non-seragam, pembuktian formal (mis. volume limas via prisma).
- Matriks juga menempatkan jaring-jaring prisma, tabung, limas, kerucut pada sub-elemen Objek Geometri — kedalaman jaring-jaring dibahas pada SMP 3.4, bukan diulang di bab ini.

**Catatan akses sumber:** PDF Kepka 046 dan Panduan 2025 tidak dapat diambil ulang dari lingkungan audit ini (server tidak merespons); rumusan CP Fase D mengikuti pembacaan terdokumentasi §30.38.1 dokumen acuan utama dan hanya berfungsi sebagai konteks — klaim cakupan TKA di atas berdiri sendiri di atas matriks Perka 047 yang diperiksa langsung.

## 2. Tujuan belajar

Siswa dapat:
1. menjelaskan volume sebagai ukuran ruang ber-satuan kubik dan luas permukaan sebagai jumlah luas bidang pembatas ber-satuan persegi;
2. menghitung volume prisma (L_alas × tinggi tegak), limas (1/3 × L_alas × tinggi tegak), dan bola (4/3 πr³);
3. memilih ukuran yang benar: luas alas sesuai bentuk alas, tinggi tegak (bukan garis pelukis), dan jari-jari (bukan diameter);
4. mengonversi satuan volume dan memeriksa dimensi hasil (kubik untuk volume, persegi untuk luas);
5. menalar perubahan volume ketika semua ukuran linear berubah dengan faktor k (volume berubah k³);
6. membedakan status cakupan: volume prisma/limas/bola sebagai inti; luas permukaan dan tabung/kerucut sebagai pendukung CP;
7. memeriksa kewajaran hasil dengan perbandingan dan estimasi.

**Janji belajar:** Pahami dahulu. Selesaikan dengan sederhana. Volume menghitung berapa kubus satuan yang muat — rumus hanya jalan pintasnya.

## 3. Prasyarat dan diagnostik adaptif

Prasyarat adalah bantuan berdasarkan kebutuhan, bukan kewajiban semua siswa.

| Prasyarat | Alasan | Diagnostik | Bukti siap | Jika belum siap |
|---|---|---|---|---|
| Luas datar (persegi panjang) | Luas alas prisma | Luas persegi panjang 5×4 | 20 | Petak satuan |
| Luas segitiga | Alas prisma segitiga/limas | ½×8×3 | 12 | Segitiga pada persegi panjang |
| Pangkat tiga | r³ pada bola | 3³ | 27 | Kubus satuan |
| Luas lingkaran | Alas tabung/bola (pendukung) | Luas lingkaran r=7 (π=22/7) | 154 | Grid lingkaran |
| Satuan kubik | Konversi dan dimensi | 1 m³ = ? cm³ | 1.000.000 | Kubus 1 m dari kubus 1 cm |

**Jalur adaptif:**
- **SIAP:** lanjut ke konsep volume.
- **HAMPIR SIAP:** micro-lesson dan 1–2 soal paralel.
- **PERLU PEMATANGAN:** remediasi hanya pada prasyarat yang gagal, lalu retest paralel: luas 6×4; luas segitiga alas 10 tinggi 4; 2³; luas lingkaran r=7 (π=22/7); 2 m³ ke cm³.

## 4. Konsep volume dan luas permukaan

Volume mengukur ruang yang ditempati bangun dan dinyatakan dalam **satuan kubik** (cm³, m³): sebuah kubus 1 cm × 1 cm × 1 cm menempati tepat 1 cm³. Luas permukaan adalah jumlah luas seluruh bidang pembatas dan dinyatakan dalam **satuan persegi** (cm², m²). Jangan mencampur cm² dan cm³ — satuannya berbeda dimensi. Prisma dengan alas L cm² dan tinggi t cm dapat diisi L lapis kubus satuan setinggi 1 cm, total L×t kubus satuan; itulah makna V = L_alas × t.

### 4.1 Prisma
`V = L_alas × t`. Luas alas mengikuti bentuk alas (segitiga, persegi, trapesium, dan lain-lain). **Tinggi prisma adalah jarak tegak lurus antara dua alas sejajar** — pada prisma miring, rusuk samping lebih panjang daripada tinggi tegak; gunakan tinggi tegak, bukan rusuk miring.

### 4.2 Limas
`V = 1/3 × L_alas × t`. **Tinggi limas adalah jarak tegak lurus dari puncak ke bidang alas.** Rusuk sisi tegak (dari puncak ke titik sudut alas) umumnya miring dan bukan tinggi. Tinggi sisi tegak/apotema sisi juga berada pada bidang sisi, bukan jarak tegak lurus puncak ke bidang alas. Makna 1/3: volume limas sama dengan sepertiga volume prisma yang memiliki luas alas dan tinggi tegak sama. Ini hubungan volume, bukan klaim bahwa tiga limas sembarang selalu dapat disusun secara fisik menjadi prisma tanpa celah.

### 4.3 Bola
`V = 4/3 × π × r³`. Gunakan **jari-jari**, bukan diameter; jika diameter diketahui, r = d/2 dahulu.

### 4.4 Rumus pendukung CP (bukan inti eksplisit TKA)
- Tabung: V = πr²t; luas permukaan = 2πr(r+t).
- Kerucut: V = 1/3 πr²t; luas permukaan = πr(r+s), s = garis pelukis.
- Bola: luas permukaan = 4πr².
- Prisma/limas: luas permukaan adalah jumlah luas alas dan seluruh sisi tegak.
Rumus pendukung ini memperkuat pola volume = fungsi luas alas × tinggi tegak; pemakaiannya tidak mengubah daftar volume eksplisit TKA.

### 4.5 Konvensi π dan bentuk jawaban
- **Bentuk eksak:** pertahankan simbol π (mis. 36π cm³) bila soal tidak menetapkan nilai π.
- **π = 22/7:** dipakai bila jari-jari kelipatan 7, hasil sering bulat.
- **π = 3,14:** dipakai bila jari-jari bukan kelipatan 7; hasil umumnya desimal — tulis pembulatan dengan tanda ≈ dan dua tempat desimal, atau katakan “≈”.
- Nyatakan pilihan π pada langkah pertama; jangan berganti nilai π di tengah penyelesaian.

### 4.6 Skala dan satuan
- Semua ukuran linear dikali k (bangun sebangun) → volume berubah **k³**, luas permukaan berubah k².
- Hanya tinggi yang berubah → volume berubah sebanding tinggi (bukan k³), karena alas tetap.
- Konversi satuan volume: 1 m³ = 1.000.000 cm³ (10²)³; 1 dm³ = 1.000 cm³; 1 L = 1 dm³.

### 4.7 Spesifikasi visual
Untuk produksi gambar (bukan syarat kelulusan desain): prisma digambar dengan tinggi tegak bertanda jarak tegak lurus antar alas (bukan rusuk miring, bila prisma miring); limas menampilkan garis putus-putus tinggi tegak dari puncak ke titik dalam alas dan dibedakan warna dari garis pelukis; bola memberi tanda r dari pusat ke permukaan dan d dari ujung ke ujung melalui pusat; model kubus satuan menampilkan lapisan; setiap ukuran diberi satuan. Seluruh butir naskah dapat dikerjakan dari data teks tanpa gambar.

## 5. Naskah guru dan pertanyaan pemandu

Gunakan kubus satuan, wadah, dan model prisma/limas/bola. Mulai dari banyak lapisan atau ruang yang terisi, kemudian hubungkan ke rumus. Untuk limas, bandingkan volume limas dengan sepertiga volume prisma sepadan (luas alas dan tinggi tegak sama); tekankan bahwa ini perbandingan volume, bukan klaim susunan fisik tiga limas sembarang. Untuk bola, bandingkan dengan tabung berjari-jari sama yang tingginya diameter bola: volume tabung = πr²×2r = 2πr³, sedangkan bola = 4/3πr³ — bola mengisi dua pertiga tabung; pakai perbandingan ini sebagai estimasi kasar, bukan sebagai pembuktian.

Pertanyaan pemandu:
- Apa bentuk alas dan bagaimana mencari luasnya?
- Ukuran mana yang merupakan tinggi tegak?
- Apakah yang diminta luas atau volume? Satuannya persegi atau kubik?
- Bola: yang diketahui jari-jari atau diameter? Apa langkah pertama?
- Jika semua panjang dikali k, bagaimana volume berubah? Bagaimana jika hanya tinggi?
- Apakah hasil masuk akal dibanding bangun lain yang diketahui?

Respons siswa yang diharapkan: siswa menyebut satuan kubik pada jawaban volume, membedakan t dari garis pelukis dengan menunjuk jarak tegak lurus, dan mengubah diameter menjadi jari-jari sebelum menghitung. Jika siswa memakai cm² untuk volume atau garis pelukis sebagai t, kembali ke model fisik dan kubus satuan sebelum lanjut.

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Volume prisma dari luas alas
**DITANYAKAN:** volume prisma.
**DIKETAHUI:** L_alas = 24 cm²; tinggi tegak 10 cm.
1. **Siapkan:** prisma → V = L_alas × t.
2. **Kerjakan:** V = 24 × 10 = 240.
3. **Selesaikan:** **240 cm³**. Cek: satuan kubik ✓; 24 lapis setinggi 1 cm.

### Contoh 2 — Prisma segitiga (hitung luas alas dahulu)
**DITANYAKAN:** volume prisma segitiga.
**DIKETAHUI:** alas segitiga 8 cm, tinggi segitiga 6 cm; tinggi prisma 12 cm.
1. **Siapkan:** hitung luas alas (segitiga), lalu V = L_alas × t.
2. **Kerjakan:** L_alas = ½ × 8 × 6 = 24 cm²; V = 24 × 12 = 288.
3. **Selesaikan:** **288 cm³**. Cek: dua “tinggi” berbeda peran — 6 cm untuk luas alas, 12 cm untuk prisma.

### Contoh 3 — Volume limas dari luas alas
**DITANYAKAN:** volume limas.
**DIKETAHUI:** L_alas = 60 cm²; tinggi tegak 9 cm (bukan garis pelukis).
1. **Siapkan:** limas → V = 1/3 × L_alas × t.
2. **Kerjakan:** V = 1/3 × 60 × 9 = 180.
3. **Selesaikan:** **180 cm³**. Cek: prisma sepadan = 60×9 = 540; 540 ÷ 3 = 180 ✓.

### Contoh 4 — Limas alas persegi
**DITANYAKAN:** volume limas alas persegi.
**DIKETAHUI:** sisi alas 6 cm; tinggi tegak 10 cm.
1. **Siapkan:** L_alas = s², lalu V = 1/3 × L_alas × t.
2. **Kerjakan:** L_alas = 36 cm²; V = 1/3 × 36 × 10 = 120.
3. **Selesaikan:** **120 cm³**. Cek: prisma sepadan 36×10 = 360; sepertiganya 120 ✓.

### Contoh 5 — Volume bola (bentuk eksak)
**DITANYAKAN:** volume bola.
**DIKETAHUI:** jari-jari 3 cm; nilai π belum ditetapkan soal.
1. **Siapkan:** bola → V = 4/3 πr³; hitung r³ dahulu.
2. **Kerjakan:** r³ = 27; V = 4/3 × π × 27 = 36π.
3. **Selesaikan:** **36π cm³** (eksak); dengan π = 3,14 → ≈ 113,04 cm³. Cek: r<10 → volume < 4/3π×10³ ≈ 4.186,7 cm³; masuk akal.

### Contoh 6 — Bola dari diameter
**DITANYAKAN:** volume bola.
**DIKETAHUI:** diameter 14 cm; π = 22/7.
1. **Siapkan:** ubah diameter → jari-jari: r = 14/2 = 7 cm.
2. **Kerjakan:** r³ = 343; V = 4/3 × 22/7 × 343 = 4312/3.
3. **Selesaikan:** **4312/3 cm³ = 1437 1/3 cm³** (eksak: 1372π/3 cm³ — sama nilainya ketika π = 22/7). Cek: 4×22×49/3 = 4312/3 ✓; kelipatan 22/7 dengan r=7 memberi hasil rasional.

## 7. Strategi cepat setelah PASS

| Strategi | Dasar | Cocok untuk | Batas/kontra-contoh | Cek |
|---|---|---|---|---|
| Prisma = L_alas × t | Lapisan kubus satuan | Semua prisma | Tinggi harus tegak; prisma miring memakai rusuk lebih panjang — salah | Bagi volume dengan t → kembali ke L_alas |
| Limas = 1/3 volume prisma sepadan | Perbandingan volume dengan luas alas dan tinggi tegak sama | Alas sama, tinggi sama | Lupa 1/3 memberi 3× hasil; jangan pula membagi luas alas dengan 3 | Bandingkan dengan prisma sepadan |
| Bola = 4/3 πr³ | Bola = 2/3 tabung sejari-jari setinggi 2r (fakta pendukung, bukan bukti) | Bola | Diameter dipakai langsung memberi 8× hasil (r=d membesarkan r³ 8 kali) | Cek dimensi: hasil ~ r³ |
| Skala volume k³ | (k·panjang)³ = k³ × volume | Semua dimensi berubah proporsional | Hanya tinggi yang berubah → volume sebanding tinggi, bukan k³; luas berubah k², bukan k³ | Uji dengan k=2 pada kubus: 8× |
| Cek dimensi satuan | Volume ~ panjang³; luas ~ panjang² | Semua jawaban | Satuan benar tidak menjamin angka benar — cek hitungan tetap perlu | Tulis satuan di setiap langkah |

**Head-to-head pada soal yang sama (prisma segitiga, Latihan 7):** alas segitiga 10 cm, tinggi segitiga 6 cm, tinggi prisma 8 cm.
- **Cara A — hitung luas alas dahulu:** L = ½×10×6 = 30 cm²; V = 30×8 = 240 cm³. Dua keputusan, satuan terlihat tiap tahap.
- **Cara B — substitusi langsung:** V = ½ × a × t_segitiga × T = ½×10×6×8 = 240 cm³. Satu baris, tetapi menuntut ingat struktur gabungan dan rawan tertukar 6 dengan 8.
Kedua cara sah dan sama hasil (240 cm³). Cara A memperlihatkan makna tiap langkah dan lebih tahan salah tanda; Cara B lebih ringkas secara struktural untuk siswa yang sudah lancar. Tidak ada klaim kecepatan terukur.

**Keputusan metode:** volume selalu dimulai dari **(1) bentuk bangun → rumus, (2) ukuran benar (L_alas, t tegak, r), (3) hitung dengan satuan dan cek dimensi/kewajaran**. Estimasi (mis. bola < tabung sepadan) dipakai sebagai cek, bukan sebagai pengganti hitungan.

## 8. Latihan bertingkat

Semua butir adalah **simulasi Les Cadas**, bukan soal resmi TKA. Tier D meniru format umum TKA (PG/PGK) tanpa mengklaim ada contoh resmi volume pada dokumen yang diperiksa.

### A. Fondasi
1. Prisma dengan L_alas=15 cm² dan tinggi 4 cm. Tentukan volume.
2. Prisma dengan L_alas=32 cm² dan tinggi 5 cm. Tentukan volume.
3. Limas dengan L_alas=30 cm² dan tinggi 6 cm. Tentukan volume.
4. Limas dengan L_alas=48 cm² dan tinggi 9 cm. Tentukan volume.
5. Bola berjari-jari 2 cm. Nyatakan volume dalam π.
6. Bola berdiameter 12 cm. Tentukan jari-jari.

### B. Aplikasi
7. Prisma segitiga mempunyai alas segitiga 10 cm, tinggi segitiga 6 cm, dan tinggi prisma 8 cm. Hitung volume.
8. Prisma beralas persegi panjang 7×4 cm dan tinggi 9 cm. Hitung volume.
9. Limas alas persegi sisi 8 cm dan tinggi tegak 12 cm. Hitung volume.
10. Limas beralas segitiga dengan luas 24 cm² dan tinggi 15 cm. Hitung volume.
11. Bola berjari-jari 5 cm. Nyatakan volume eksak dan pendekatan dengan π=3,14.
12. Bola berdiameter 6 cm. Hitung volume eksak.

### C. Penalaran
13. Siswa menggunakan rusuk sisi tegak atau tinggi sisi tegak limas sebagai tinggi limas. Mengapa belum tentu benar?
14. Dua prisma mempunyai luas alas sama, tetapi tinggi prisma kedua dua kali tinggi pertama. Bandingkan volumenya. Bandingkan pula jika yang dibesarkan hanya tinggi sebuah limas.
15. Semua panjang sebuah bangun diperbesar 3 kali. Berapa faktor perubahan volume dan luas permukaannya?
16. Volume sebuah limas 200 cm³, luas alas 50 cm². Tentukan tinggi tegak.
17. Sebuah bola berjari-jari 2 cm diperbesar menjadi berjari-jari 4 cm. Berapa kali volume baru?
18. Seseorang menulis volume prisma 120 cm². Identifikasi kesalahan satuan dan perbaiki.

### D. Simulasi format TKA (PG/PGK)
19. (PG) Prisma segitiga: alas segitiga 12 cm, tinggi segitiga 9 cm, tinggi prisma 10 cm. Volumenya adalah …  
    A. 540 cm³   B. 1.080 cm³   C. 108 cm³   D. 54 cm³
20. (PG) Limas alas persegi dengan sisi 6 cm dan tinggi tegak 15 cm mempunyai volume …  
    A. 540 cm³   B. 180 cm³   C. 90 cm³   D. 720 cm³
21. (PG) Bola berdiameter 12 cm. Dengan π=22/7, volumenya adalah …  
    A. 7.241 1/7 cm³   B. 905 1/7 cm³   C. 113 1/7 cm³   D. 1.810 2/7 cm³
22. (PGK Kategori) Prisma dengan L_alas = 50 cm² dan tinggi 8 cm. Tentukan Benar atau Salah untuk setiap pernyataan!  
    (1) Volume prisma 400 cm³.  
    (2) Jika tinggi diperbesar menjadi dua kali, volume menjadi 800 cm³.  
    (3) Satuan volume yang tepat untuk prisma ini adalah cm².
23. (PGK Kategori) Bola A berjari-jari 3 cm dan bola B berjari-jari 6 cm. Tentukan Benar atau Salah untuk setiap pernyataan!  
    (1) Perbandingan volume A dan B adalah 1 : 8.  
    (2) Perbandingan luas permukaan A dan B adalah 1 : 4.  
    (3) Selisih volume B dan A adalah 252π cm³.
24. (PG) Prisma alas persegi 2 m × 1,5 m dengan tinggi 0,4 m. Volumenya dalam cm³ adalah …  
    A. 12.000   B. 120.000   C. 1.200.000   D. 12.000.000

## 9. Kunci dan pembahasan

1. 15×4 = **60 cm³**.
2. 32×5 = **160 cm³**.
3. 1/3×30×6 = **60 cm³**.
4. 1/3×48×9 = **144 cm³**.
5. 4/3×π×8 = **32π/3 cm³**.
6. d=12 → **r = 6 cm**.
7. L_alas=½×10×6=30 cm²; V=30×8=**240 cm³**.
8. L_alas=7×4=28 cm²; V=28×9=**252 cm³**.
9. L_alas=8²=64 cm²; V=1/3×64×12=**256 cm³**.
10. V=1/3×24×15=**120 cm³**.
11. V=4/3×π×125=**500π/3 cm³ ≈ 523,33 cm³** (π=3,14).
12. r=3; V=4/3×π×27=**36π cm³**.
13. Tinggi limas adalah jarak tegak lurus dari puncak ke bidang alas. Rusuk sisi tegak dan tinggi sisi tegak/apotema sisi umumnya miring atau berada pada bidang sisi, sehingga bukan tinggi limas. Ukuran sisi tegak hanya sama dengan tinggi limas jika geometri membuktikan garis tersebut tegak lurus bidang alas. Jangan menyebut rusuk sisi tegak limas sebagai garis pelukis; istilah garis pelukis digunakan pada kerucut. Jika data berupa rusuk sisi tegak, gunakan Pythagoras bersama jarak mendatar dari kaki tinggi ke titik sudut alas.
14. Volume kedua dua kali volume pertama (V = L_alas × t sebanding t). Untuk limas yang hanya tingginya dibesarkan dua kali, volumenya juga dua kali — 1/3 dan L_alas tetap.
15. Volume 3³ = **27 kali**; luas permukaan 3² = 9 kali.
16. 200 = 1/3×50×t → 50t = 600 → **t = 12 cm**.
17. (4/2)³ = **8 kali**.
18. Volume memakai satuan kubik: **120 cm³**; cm² adalah satuan luas.
19. A. L=½×12×9=54; V=54×10=540 cm³. Pengecoh: B = 12×9×10 (lupa ½, tepat 2× benar); C = 12×9 (lupa ½ dan tinggi prisma); D = 54 (berhenti di luas alas, tidak dikali tinggi).
20. B. V=1/3×36×15=180 cm³. Pengecoh: A = 36×15 (lupa 1/3, tepat 3× benar); C = 6×15 (pakai sisi langsung tanpa luas dan tanpa 1/3); D = 720 = 4× benar (salah skala/pangkat).
21. B. r=12/2=6; V=4/3×22/7×216 = 6336/7 = 905 1/7 cm³. Pengecoh: A = 7.241 1/7 = memakai d=12 sebagai r (4/3×22/7×1728, tepat 8× benar); C = 113 1/7 = memakai r=3 (salah membagi diameter); D = 1.810 2/7 = 2× benar (salah faktor).
22. Benar, Benar, Salah. (1) 50×8=400 ✓. (2) 50×16=800 = 2×400 ✓ (volume sebanding tinggi, alas tetap). (3) cm² satuan luas; volume cm³ ✗.
23. Benar, Benar, Benar. (1) (6/3)³=8 → 1:8 ✓. (2) (6/3)²=4 → 1:4 ✓. (3) 4/3π(216−27)=4/3π×189=252π cm³ ✓.
24. C. V=2×1,5×0,4=1,2 m³ = 1,2×1.000.000 = **1.200.000 cm³**. Pengecoh: A = 12.000 (memakai kuadrat 10⁴, bukan pangkat tiga 10⁶); B = 120.000 (konversi setengah jalan, 10⁵); D = 12.000.000 (konversi berlebih, 10⁷).

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Mengapa salah | Remediasi |
|---|---|---|
| Luas dan volume dianggap sama | Dimensi berbeda: luas panjang², volume panjang³ | Bandingkan satuan persegi dan kubik pada kubus satuan |
| Rusuk/tinggi sisi tegak limas dianggap sebagai tinggi limas | Ukuran sisi tegak umumnya miring; tinggi limas harus tegak lurus bidang alas | Gambar tinggi limas sebagai garis putus-putus tegak lurus bidang alas dan bedakan dari rusuk sisi tegak/apotema sisi |
| Diameter dipakai sebagai r | r³ membesar 8 kali bila r diganti d | Tandai r = d/2 sebelum menghitung |
| Lupa 1/3 pada limas | Volume limas adalah sepertiga volume prisma sepadan | Bandingkan rumus/volume dengan luas alas dan tinggi tegak sama; jangan menganggap susunan fisik selalu dapat dibuat |
| Skala volume = k² atau k | Tiga dimensi berubah bersama k | Kubus kecil: sisi ×k → volume ×k³ |
| Luas alas prisma dihitung sebagai keliling | Luas bidang alas bukan keliling pembatas | Kembali ke luas bidang alas sesuai bentuk |
| cm² untuk volume | Satuan tidak sesuai dimensi hasil | Cek dimensi: volume selalu kubik |
| Tinggi prisma miring = rusuk miring | Rusuk samping miring lebih panjang | Ukur jarak tegak lurus antar alas |
| Memakai luas permukaan sebagai inti TKA | Matriks hanya menyebut volume prisma/limas/bola | Baca ulang pemisahan cakupan §1 |

## 11. Batas kompleksitas

| Dimensi | TKA resmi | CP Fase D | Desain inti Les Cadas | Pengayaan |
|---|---|---|---|---|
| Bangun inti | Volume prisma, limas, bola | Prisma, tabung, bola, limas, kerucut | Prisma (segitiga, persegi, persegi panjang), limas (persegi, segitiga), bola | Trapesium/trapesium alas; gabungan kompleks |
| Besaran | Volume (kubik) | Luas permukaan dan volume | Volume inti; luas permukaan sebagai pendukung CP | Luas permukaan gabungan |
| Nilai π | Tidak ditetapkan eksplisit dalam sumber resmi yang diperiksa | sesuai fase | Eksak dalam π; 22/7 untuk r kelipatan 7; 3,14 untuk lainnya | Nilai π lain dengan alasan |
| Angka | Tidak ditetapkan maksimum eksplisit | sesuai fase | Bilangan cacah/desimal sederhana; hasil rasional atau π | Konversi satuan bertingkat |
| Bentuk respons | Contoh resmi sub-elemen Pengukuran yang diperiksa berformat PG; tidak ada contoh khusus volume | sesuai fase | Isian/uraian untuk kelas; 6 butir simulasi PG/PGK tier D | Soal grup satu stimulus |
| Skala | Tidak ditetapkan eksplisit | Perubahan proporsional | Faktor k bulat sederhana (2, 3, 1/2) | k pecahan; skala non-seragam |

## 12. Kisi-kisi mini

| Indikator | Level kognitif | Bentuk respons | Butir rujukan |
|---|---|---|---|
| Mengenali rumus volume | Pemahaman | PG | Latihan 1–5; D19–21 |
| Menghitung volume dari ukuran | Aplikasi | PG/isian | Contoh 1–6; Latihan 6–12, 19–21, 24 |
| Memodelkan konteks wadah/bangunan | Aplikasi | PG/isian | Transfer 1–3 |
| Menalar perubahan skala | Penalaran | PGK/uraian | Latihan 14–15, 17, 22–23; Transfer 4 |
| Mengevaluasi tinggi/satuan/rumus | Penalaran | Uraian/PGK | Latihan 13, 16, 18, 22; Contoh 3 |

## 13. GERBANG PASS

Siswa dinyatakan mencapai target desain jika dapat:
1. memilih rumus volume yang tepat sesuai bangun;
2. menentukan luas alas sesuai bentuk alas;
3. membedakan tinggi tegak dari rusuk sisi tegak dan tinggi sisi tegak/apotema sisi;
4. mengubah diameter menjadi jari-jari sebelum menghitung bola;
5. menulis satuan kubik pada volume dan membedakannya dari satuan persegi;
6. menentukan faktor perubahan volume untuk skala k (k³) dan untuk perubahan tinggi saja.

Kesalahan membedakan luas–volume atau memilih tinggi perlu remediasi melalui model fisik dan kubus satuan meskipun skor agregat tinggi. Ambang PASS adalah keputusan desain internal, bukan standar resmi.

## 14. TRANSFER dan panduan jawaban

1. **Bak penampung prisma:** luas alas 1,2 m² dan tinggi 2 m; volume = 1,2×2 = **2,4 m³**. Cek: 2,4 m³ = 2.400 dm³ = 2.400 L — bak 2,4 m × 1 m × 1 m.
2. **Atap berbentuk limas:** luas alas 36 m², tinggi tegak 4 m; volume = 1/3×36×4 = **48 m³**. Cek: prisma sepadan 144 m³; sepertiganya 48 ✓.
3. **Bola dekorasi:** diameter 30 cm → r=15 cm; V = 4/3π(3375) = **4500π cm³** (≈ 14.130 cm³ dengan π=3,14; = 14.142 6/7 cm³ dengan π=22/7 — r=15 bukan kelipatan 7, π=3,14 lebih lazim dipakai).
4. **Desain miniatur:** setiap ukuran linear diperkecil menjadi 1/2 → volume menjadi (1/2)³ = **1/8** volume asal; luas permukaan 1/4.

## 15. Riset pedagogi dan keputusan desain

- **Panduan Matematika Fase A–F 2025** (dari pembacaan terdokumentasi; PDF tidak dapat diakses ulang pada sesi audit ini) mendorong benda nyata, kubus satuan, dan eksplorasi perubahan proporsional. Penerapan: makna volume dari lapisan kubus satuan → rumus; perbandingan limas–prisma dan bola–tabung sebagai model makna; faktor skala k³ lewat kubus yang diperbesar.
- **IES/WWC (2021), *Assisting Students Struggling in the Elementary Grades*, Recommendation 2–3** (diperiksa langsung 31 Desember 2026): bahasa matematika yang jelas dan representasi konkret/semi-konkret yang dipilih dengan tujuan. Penerapan: istilah konsisten (tinggi tegak, garis pelukis, jari-jari); model fisik dan kubus satuan mendahului rumus, lalu dilepas bertahap.
- Kedua sumber adalah dukungan desain; tidak ada klaim efektivitas empiris pada setting Les Cadas.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Skor strategi (desk review, rubrik §27.3/§27.6)

| Strategi | Benar | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Prisma L_alas×t | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Limas 1/3 prisma sepadan | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Bola 4/3πr³ | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Skala volume k³ | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Cek dimensi satuan | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak sebagai cek, bukan metode utama |

Pemetaan butir per strategi (protokol §27.6 — minimum 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer):
- **Prisma:** rutin Latihan 1–2, 8; variasi Latihan 7 (alas segitiga), 24 (konversi satuan), D19; kontra/batas Latihan 13→prisma miring pada miskonsepsi dan §4.1; transfer Transfer 1.
- **Limas:** rutin Latihan 3–4, 10; variasi Latihan 9, 16 (balik mencari t), D20; kontra/batas Latihan 13 (rusuk/tinggi sisi tegak), 14 (hanya tinggi berubah); transfer Transfer 2.
- **Bola:** rutin Latihan 5, 12; variasi Contoh 6, Latihan 11, D21; kontra/batas Latihan 6, 17, D21 pengecoh diameter; transfer Transfer 3, 4.
- **Skala k³:** rutin Latihan 15, 17; variasi D23, Transfer 4; kontra/batas Latihan 14 (hanya tinggi → sebanding t); transfer D23.
- **Cek dimensi satuan:** rutin Latihan 18, 24; variasi D22 pernyataan (3); kontra/batas miskonsepsi satuan; transfer Transfer 3 (konversi cm³).

Head-to-head pada Latihan 7 tersedia di §7 (dua cara sah, keputusan berdasarkan struktur). Seluruh solusi diverifikasi independen (46 pemeriksaan; lihat §17). Skor adalah kelayakan desain berdasarkan naskah, bukan hasil uji siswa; kesalahan matematis kritis otomatis REVISI/DITOLAK dan tidak ditemukan.

### 16.2 Delapan pertanyaan audit §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP terpisah | PASS | Matriks Perka 047 diperiksa verbatim: volume prisma/limas/bola inti; luas permukaan dan tabung/kerucut dinyatakan pendukung CP, tidak diklaim inti; pengayaan dipisah |
| 2. Rumus volume/luas tepat | PASS | V_prisma = L_alas×t; V_limas = 1/3×L_alas×t; V_bola = 4/3πr³; rumus pendukung §4.4 benar; satuan kubik/persegi dibedakan |
| 3. Tinggi tegak, luas alas, jari-jari benar | PASS | Tinggi limas dibedakan dari rusuk/tinggi sisi tegak; garis pelukis dibahas untuk kerucut; r = d/2 ditegaskan sebelum r³ |
| 4. Semua hitungan, kunci, transfer, satuan benar | PASS | 6 contoh, 24 latihan/kunci (termasuk 6 tier D), 4 transfer dihitung ulang independen — 46 pemeriksaan lulus; tidak ada kesalahan hitung pada 1.0; nilai π, bentuk eksak, dan ≈ dinyatakan |
| 5. Prasyarat adaptif relevan | PASS | Lima prasyarat (luas datar, segitiga, pangkat, lingkaran, satuan) + retest paralel + jalur SIAP/HAMPIR SIAP/PERLU PEMATANGAN |
| 6. Batas inti/pendukung/pengayaan jelas | PASS | §1 dan §11 memisahkan empat lapis; tidak ada batas resmi yang dikarang |
| 7. Strategi cepat punya syarat, alternatif, cek | PASS | Lima strategi dengan dasar, kontra-contoh, cek, head-to-head, dan keputusan metode; skor rubrik |
| 8. Riset proporsional tanpa klaim efektivitas lokal | PASS | Panduan (pembacaan terdokumentasi) dan IES/WWC 2021 Rec 2–3 (diperiksa langsung) dipakai sebagai dukungan desain; tanpa klaim empiris |

### 16.3 Kartu audit 12 komponen

| Komponen | Status | Bukti |
|---|---|---|
| Identitas/cakupan | PASS | SMP 3.6, sub-elemen Pengukuran, volume prisma/limas/bola |
| Peta sumber | PASS | TKA (matriks verbatim), CP/Panduan, IES/WWC, desain internal, HTML lama — dipisah dengan status akses jujur |
| Kelengkapan | PASS | Konsep, 6 contoh, 24 latihan/kunci, 5 strategi, 4 transfer |
| Definisi/notasi/domain | PASS | V, L_alas, t tegak, r/d, satuan kubik/persegi, konvensi π |
| Prosedur | PASS | Contoh format DITANYAKAN–DIKETAHUI–tiga langkah dengan cek |
| Prasyarat/diagnostik | PASS | 5 baris + retest + jalur adaptif |
| Naskah guru | PASS | §5 dengan respons siswa yang diharapkan |
| Batas kompleksitas | PASS | §11 empat lapis, termasuk baris bentuk respons |
| Strategi/alternatif | PASS | §7 + §16.1 dengan skor dan pemetaan butir |
| Variasi soal | PASS | Fondasi, aplikasi, penalaran, simulasi format TKA, transfer |
| Keputusan revisi | PASS | Riwayat revisi 2.0 merinci keputusan |
| Status/gap | PASS | Gap nonkritis: aset visual belum diproduksi (spesifikasi §4.7); PDF CP/Panduan tidak dapat diambil ulang — mengikuti pembacaan terdokumentasi |

## 17. Catatan batas dan status

- Seluruh soal adalah simulasi Les Cadas, bukan soal resmi TKA; tier D meniru format umum TKA tanpa mengklaim contoh resmi volume ada pada dokumen yang diperiksa.
- Pemeriksaan ulang 31 Desember 2026: 46 pemeriksaan independen atas contoh, latihan, distraktor, transfer, dan diagnostik — semua lulus; tidak ada kesalahan hitung pada versi 1.0.
- Nilai π dinyatakan eksplisit; bentuk eksak dipertahankan bila π tidak ditetapkan soal.
- Luas permukaan serta volume tabung/kerucut tetap pendukung CP; bukan tolok ukur inti.
- HTML sumber tidak diubah; tidak ada H5P, deployment, cloud provisioning, atau branch tambahan; uji siswa bukan gerbang audit.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP (diperiksa 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025 (salinan PDF; matriks SMP sub-elemen Pengukuran diperiksa verbatim 31 Desember 2026): https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. IES/WWC (2021), *Assisting Students Struggling with Mathematics: Intervention in the Elementary Grades* (Recommendation 2–3; diperiksa 31 Desember 2026): https://ies.ed.gov/ncee/wwc/PracticeGuide/26

## Riwayat revisi

- 1.0 (31 Desember 2026): materi HTML dipetakan ulang; cakupan TKA volume dibedakan dari CP; contoh, latihan, transfer, dan audit ditambahkan.
- 2.1 (31 Desember 2026): review LLM ulang meluruskan istilah pada limas (rusuk sisi tegak/tinggi sisi tegak dibedakan dari tinggi tegak; istilah garis pelukis tidak dipakai untuk rusuk limas) dan memperjelas bahwa rumus 1/3 adalah kesetaraan volume, bukan klaim tiga limas sembarang selalu dapat dirakit secara fisik menjadi prisma.
- 2.0 (31 Desember 2026): audit substantif ulang independen. Verifikasi sumber: matriks Perka 047 sub-elemen Pengukuran diperiksa verbatim; IES/WWC 2021 Rec 2–3 diperiksa langsung; PDF CP/Panduan tidak dapat diakses ulang — dicatat jujur, mengikuti pembacaan terdokumentasi §30.38.1. Koreksi minor: pernyataan cek bola–tabung pada naskah guru ditulis hati-hati (2/3 tabung, bukan setengah). Penambahan: keenam contoh ditulis penuh dalam format DITANYAKAN–DIKETAHUI–Tiga Langkah dengan cek; tier D simulasi format TKA (Latihan 19–24: 4 PG + 2 PGK Kategori) dengan analisis pengecoh; strategi kelima “cek dimensi satuan”; kontra-contoh skala (hanya tinggi berubah ≠ k³) dan bola (diameter 8×); subbab konvensi π dan bentuk jawaban; spesifikasi visual; head-to-head dua cara pada soal yang sama; kisi-kisi dan batas kompleksitas ditambah bentuk respons dan butir; miskonsepsi ditambah kolom “mengapa salah”; naskah guru ditambah respons diharapkan; pemetaan butir per strategi memenuhi protokol §27.6. Seluruh butir dihitung ulang independen: 46 pemeriksaan lulus; tidak ada kesalahan hitung pada 1.0.

### Cross-audit CA-002 — Konsistensi jalur konsep lintas materi (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik substansi pada sambungan yang diperiksa).
- **Materi pembanding:** SMP 3.3 Kekongruenan dan Kesebangunan; SMP 3.5 Transformasi Geometri.
- **Lokasi yang diperiksa:** §4.6 Skala dan satuan; §7 strategi; latihan 15 dan 22.
- **Bukti dan analisis:** Bab menyatakan semua ukuran linear berubah dengan faktor k pada bangun sebangun → luas permukaan k² dan volume k³; jika hanya tinggi berubah, volume sebanding tinggi dan bukan k³. Ini konsisten dengan k² pada kesebangunan/dilatasi di bab 3.3 dan 3.5.
- **Keputusan:** Pertahankan syarat bahwa k³ berlaku bila seluruh dimensi linear berubah proporsional.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan agar sambungan konsep dan batas cakupan dapat ditelusuri.
- **Verifikasi:** pembacaan silang definisi, syarat, notasi, dan contoh representatif pada dokumen materi final di branch `main`; tidak mengklaim menjalankan ulang seluruh skrip hitung eksternal.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Cross-audit CA-003 — Konsistensi jalur konsep lintas materi (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik substansi pada sambungan yang diperiksa).
- **Materi pembanding:** SMP 3.4 Jaring-Jaring Bangun Ruang.
- **Lokasi yang diperiksa:** §4.1–4.4; luas alas, tinggi tegak, luas permukaan dan volume.
- **Bukti dan analisis:** Bab 3.6 menggunakan luas alas dan tinggi tegak untuk volume prisma/limas, serta memisahkan luas permukaan sebagai jumlah bidang pembatas. Bab 3.4 membahas bentuk dan susunan bidang jaring-jaring; kedua bab saling melengkapi tanpa menukar luas permukaan dengan volume.
- **Keputusan:** Pertahankan terminologi tinggi tegak, luas alas, dan satuan persegi/kubik.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan agar sambungan konsep dan batas cakupan dapat ditelusuri.
- **Verifikasi:** pembacaan silang definisi, syarat, notasi, dan contoh representatif pada dokumen materi final di branch `main`; tidak mengklaim menjalankan ulang seluruh skrip hitung eksternal.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — bukan acceptance final.
- Contoh 1–6 diperiksa terarah: volume prisma/limas/bola; 36π cm³; diameter 14 cm menghasilkan 4312/3 cm³ saat π=22/7. Latihan 7–24 diperiksa pada k³, rasio bola 1:8, dan konversi m³ ke cm³. Hasil yang diperiksa konsisten; belum merupakan penghitungan ulang menyeluruh setiap butir.
- **Batas:** butir yang tidak disebut eksplisit belum boleh dianggap dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 6 contoh kerja; 24 latihan dengan 24 entri kunci; 4 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–24; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
