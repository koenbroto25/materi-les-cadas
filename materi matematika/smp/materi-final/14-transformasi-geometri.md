# SMP 3.5 — Transformasi Geometri

> **Status: LULUS AUDIT DESAIN — revisi 2.1, 31 Desember 2026.** Seluruh butir latihan merupakan simulasi Les Cadas; butir format TKA pada bagian D mengikuti pola dua contoh resmi portal dan dilabeli demikian. Status ini adalah desk audit desain dan hitung ulang independen, bukan klaim uji pada siswa.

## 1. Batas kompetensi dan peta sumber

**Inti eksplisit TKA — Elemen Geometri dan Pengukuran, sub-elemen “Transformasi Geometri”** (matriks Pusmendik, diperiksa langsung 31 Desember 2026; kolom batasan/catatan pada baris ini kosong): *“Transformasi tunggal (refleksi, translasi, rotasi, dan dilatasi) terhadap titik, garis, dan bangun datar pada bidang”* — di bawah deskripsi kompetensi “Memahami, mengaplikasikan, dan bernalar yang lebih tinggi untuk menyelesaikan permasalahan terkait cakupan sub-elemen berikut”. Unit ini mengajarkan keempat transformasi tunggal pada ketiga objek (titik, garis, bangun datar), lengkap dengan parameter yang wajib disebut (vektor, garis cermin, pusat-sudut-arah, pusat-faktor skala).

**Contoh resmi yang diperiksa (pola, bukan reproduksi):** portal TKA SMP menampilkan dua contoh soal resmi pada sub-elemen ini — **No Soal 23** (robot pembersih digerakkan dengan translasi \(T(4,-2)\); ditanya posisi baru; bentuk **PG**, kunci C; stimulus berupa gambar grid yang tidak dapat direproduksi dari ekstraksi teks) dan **No Soal 24** (memilih transformasi tunggal yang paling tepat mengubah segitiga \(ABC\) menjadi \(A'B'C'\) dari opsi translasi/refleksi/rotasi; bentuk **PG**, kunci C; sebagian teks opsi terdistorsi pada ekstraksi). Keduanya menegaskan pola resmi: menerapkan satu transformasi dan mengidentifikasi transformasi tunggal dari efeknya. Butir simulasi bagian D mengikuti kedua pola itu dan diberi label; tidak ada butir yang diklaim sebagai salinan soal resmi.

Yang tidak termasuk inti: komposisi beberapa transformasi, matriks transformasi, pembuktian formal, refleksi/rotasi terhadap obyek selain sumbu, \(y=x\), dan pusat yang dinyatakan (semua pengayaan atau desain internal bertanda).

| Lapisan | Isi yang dipakai | Fungsi |
|---|---|---|
| Primer TKA | Pusmendik, Kerangka TKA Matematika SMP, matriks Transformasi Geometri + contoh No Soal 23–24 (diperiksa langsung 31 Desember 2026); Perka BSKAP 047/H/AN/2025 | Cakupan transformasi tunggal, bentuk respons, level kognitif |
| Kurikulum | CP Fase D, Kepka BSKAP 046/H/KR/2025; Panduan Matematika Fase A–F (2025) | Konteks perkembangan transformasi dan koordinat; bukan batas maksimum TKA |
| Pedagogi | Minnesota STEM Teacher Center, *Geometric Transformations* (diperiksa langsung 31 Desember 2026); Fife, James & Bauer, *A Learning Progression for Geometric Transformations*, ETS RR-19-01 (abstrak resmi ETS diperiksa langsung 31 Desember 2026) | Manipulatif/gerak fisik, prediksi hasil, CRA, progresi pemahaman |
| Keputusan internal | Aturan koordinat pusat O sebagai basis, pusat lain sebagai perluasan terkendali | Mengoperasionalkan kompetensi; bukan batas resmi |

**Status verifikasi sumber:** portal Pusmendik diperiksa langsung pada sesi audit ini. PDF Perka 047 tidak dapat diambil ulang dari lingkungan audit (waktu tunggu server); dirujuk sesuai verifikasi repositori yang sudah tercatat pada dokumen induk — tidak ada klaim kutipan baru dari PDF pada sesi ini. CP Fase D dipakai sesuai pembacaan terdokumentasi. Laporan lengkap Fife et al. (16 halaman) tidak diambil sesi ini; hanya abstrak resmi ETS yang diperiksa.

## 2. Tujuan belajar dan kriteria penguasaan

Siswa dapat:
1. membedakan empat transformasi tunggal beserta parameter wajibnya (vektor; garis cermin; pusat–sudut–arah; pusat–faktor skala);
2. menentukan bayangan titik, garis (dua titiknya), dan bangun datar (semua titik sudutnya) di bawah satu transformasi;
3. memakai aturan koordinat refleksi (sumbu-X, sumbu-Y, \(y=x\)), rotasi pusat O (90° kedua arah, 180°), dan dilatasi pusat O;
4. menangani pusat/obyek selain O dengan cara koordinat-relatif-pusat, bukan memaksa aturan pusat O;
5. menafsirkan \(k\) negatif pada dilatasi dengan tepat (panjang berubah faktor \(|k|\), bayangan berlawanan arah melalui pusat);
6. menyatakan sifat yang tetap dan yang berubah per jenis transformasi (gerak kaku vs dilatasi), dan memeriksa jawaban dengan sifat itu serta titik uji.

**Kriteria penguasaan (desain internal):** tanpa bantuan, siswa menjawab benar seluruh fondasi, sekurang-kurangnya 7 dari 10 aplikasi, dan 5 dari 8 penalaran/simulasi; dapat menjelaskan parameter wajib satu transformasi; dan pada soal bangun, memetakan seluruh titik sudut. Kesalahan tanda-arah, tukar sumbu refleksi, atau memakai aturan pusat O pada pusat lain diremediasi khusus meskipun skor total tinggi (dibaca per kompetensi).

## 3. Prasyarat dan diagnostik masuk adaptif

| Prasyarat | Mengapa dibutuhkan | Butir diagnostik | Bukti siap | Miskonsepsi terdeteksi | Jalur remediasi | Butir paralel retest |
|---|---|---|---|---|---|---|
| Koordinat Kartesius (P5) | Semua aturan bekerja pada pasangan \((x,y)\) | Titik \((-2,3)\): nilai x dan y? | \(x=-2\), \(y=3\) | Menyebut y dulu; tanda hilang | Micro-lesson grid + label sumbu (SMP 2.5/P5) | Titik \((4,-1)\): x dan y? |
| Bilangan negatif (P0) | Translasi/rotasi/dilatasi memuat tanda minus | Hitung \(-4+7\) dan \(3+(-5)\) | 3 dan −2 | \(-4+7=-11\) (tanda salah) | Garis bilangan P0 | Hitung \(-3+5\) dan \(-2-6\) |
| Urutan pasangan | \((x,y)\) dan \((y,x)\) adalah titik berbeda | Mana yang benar untuk “x=4, y=−2”? | \((4,-2)\) | \((-2,4)\) | Kartu koordinat berlabel | “x=−1, y=5” → \((-1,5)\) |
| Perkalian pecahan/tanda | Dilatasi \(k=1/2\), \(k=-1/2\) mengalikan koordinat | \(2\times(3,-1)\)? dan \(-\tfrac12\times(-4)\)? | \((6,-2)\); 2 | Tanda hasil salah | Micro-lesson perkalian bilangan bertanda | \(3\times(2,1)\)? \(-\tfrac12\times 6\)? |
| Sudut dan arah putaran | Rotasi 90°/180° dan arah jarum jam | Separuh dan seperempat putaran = berapa derajat? Arah berlawanan jarum jam seperti apa? | 180°; 90°; arah kiri-atas | Arah tertukar | Busur/putar kertas bertanda panah | Putaran penuh dan 3/4 putaran; tunjuk arah searah jarum jam |

**Jalur adaptif (§30.32):** hasil dibaca per baris, bukan skor total. **SIAP** — lanjut ke Alur. **HAMPIR SIAP** — micro-lesson pada baris yang gagal lalu retest paralel. **PERLU PEMATANGAN** — unit terkait (P0/P5) hanya untuk baris kritis, lalu retest. Kesalahan koordinat/tanda (kritis bagi semua aturan) ditindaklanjuti meskipun baris lain benar.

## Alur Three-Step Solutive Learning

**DITANYAKAN:** bayangan apa yang dicari — titik, garis (kedua ujungnya), atau bangun (semua titik sudutnya)? Transformasi jenis apa dan parameter apa yang diberikan?
**DIKETAHUI:** koordinat obyek; parameter transformasi (vektor \((a,b)\); garis cermin; pusat–sudut–arah; pusat–\(k\)); obyek selain titik harus dipecah menjadi titik-titiknya.
**TIGA LANGKAH DASAR:** (1) **Siapkan** tulis aturan/parameter yang berlaku — untuk pusat selain O, gunakan koordinat relatif pusat; (2) **Kerjakan** terapkan aturan yang sama ke setiap titik, tampilkan hasil antara per titik; (3) **Selesaikan** susun kembali bayangan, lalu cek sifat invariant dan uji satu titik.
**GERBANG PASS:** siswa menyebut parameter wajib, memetakan seluruh titik bangun, dan memeriksa sifat tetap.
**TIGA LANGKAH CEPAT setelah PASS:** (1) refleksi sumbu: ubah tanda koordinat yang tegak lurus sumbu; (2) rotasi 90° pusat O: tukar x-y lalu atur tanda sesuai arah — uji dengan \((1,0)\); (3) dilatasi pusat O: kalikan kedua koordinat — pusat lain: koordinat relatif dulu.
**TRANSFER:** obyek nyata (denah, logo, roda, ikon), identifikasi transformasi dari efeknya (pola contoh resmi No 24), dan penalaran invariant.

### Contoh kerja dalam format tiga tahap (exemplar)
| Tahap | Tindakan dan alasan | Jawaban antara/cek |
|---|---|---|
| DITANYAKAN | Bayangan titik \((4,-2)\) oleh translasi \(T(-1,5)\) | Satu titik |
| DIKETAHUI | Vektor \((-1,5)\); translasi menambah vektor yang sama ke setiap titik | \(x: 4+(-1)\); \(y: -2+5\) |
| 1. Siapkan | Tulis aturan translasi \((x,y)\to(x+a,y+b)\) | \(a=-1\), \(b=5\) |
| 2. Kerjakan | Tambahkan per koordinat | \(x=3\); \(y=3\) |
| 3. Selesaikan | Tulis bayangan | \((3,3)\) |
| Cek | Selisih tiap koordinat = vektor; panjang tak berubah (gerak kaku) | \((3,3)-(4,-2)=(-1,5)\) ✓ |

## 4. Memahami empat transformasi

### 4.1 Translasi (geser)
Semua titik bergeser dengan **vektor yang sama** \((a,b)\): \( (x,y)\to(x+a,\,y+b) \). Jarak antar titik, panjang sisi, besar sudut, dan orientasi (urutan searah jarum jam) tetap; posisi berubah. Cek: selisih bayangan–asal setiap titik harus sama persis.

### 4.2 Refleksi (cermin)
Titik dicerminkan terhadap garis cermin. Aturan koordinat:
- sumbu-X: \( (x,y)\to(x,-y) \) — y berubah tanda, x tetap;
- sumbu-Y: \( (x,y)\to(-x,y) \) — x berubah tanda, y tetap;
- garis \(y=x\): \( (x,y)\to(y,x) \) — koordinat bertukar.
Jarak titik ke garis cermin dan jarak titik–bayangan sama (cermin adalah titik tengahnya); titik pada garis cermin tidak berpindah. Panjang dan sudut tetap; **orientasi terbalik** (pola kiri–kanan jabangan berubah). Pengayaan terbatas: garis \(y=-x\): \( (x,y)\to(-y,-x) \).

### 4.3 Rotasi (putar)
Rotasi **wajib** menyebut pusat, besar sudut, dan arah. Untuk pusat \(O(0,0)\):
- 90° berlawanan arah jarum jam: \( (x,y)\to(-y,x) \);
- 90° searah jarum jam: \( (x,y)\to(y,-x) \);
- 180° (kedua arah sama): \( (x,y)\to(-x,-y) \).

Cara mengingat yang aman — uji dengan titik \((1,0)\): diputar 90° berlawanan arah jarum jam dari sumbu-X positif jatuh di sumbu-Y positif, jadi \((1,0)\to(0,1)\); cocokkan dengan aturan \((-y,x)\). Jarak setiap titik ke pusat tetap. **Aturan ini hanya untuk pusat O**: untuk pusat \(P(a,b)\), hitung koordinat relatif \((x-a,\,y-b)\), putar dengan aturan pusat O, lalu tambahkan kembali \((a,b)\) (Contoh 7). Rotasi adalah gerak kaku: panjang, sudut, dan orientasi tetap.

### 4.4 Dilatasi (ubah skala)
Untuk pusat \(O\) dan faktor \(k\): \( (x,y)\to(kx,\,ky) \). Untuk pusat \(C(a,b)\): \( (x',y')=(a+k(x-a),\,b+k(y-b)) \) — sama dengan “koordinat relatif dikali \(k\)”.

Interpretasi \(k\):
- \(k>1\): diperbesar; \(0<k<1\): diperkecil; \(k=1\): tetap.
- \(k<0\): bayangan berada di **arah berlawanan melalui pusat** (berputar setengah + diskala \(|k|\)). Panjang berubah faktor \(|k|\); luas berubah faktor \(k^2\); **sudut tetap**; titik pusat tidak berpindah.
- Kasus istimewa \(k=-1\) pusat O: \( (x,y)\to(-x,-y) \) — sama dengan rotasi 180° (dilatasi adalah **bukan** gerak kaku).

### 4.5 Sifat tetap dan berubah — ringkasan invariant

| Transformasi | Panjang sisi | Besar sudut | Orientasi | Kolinearitas |
|---|---|---|---|---|
| Translasi | tetap | tetap | tetap | tetap |
| Refleksi | tetap | tetap | **terbalik** | tetap |
| Rotasi | tetap | tetap | tetap | tetap |
| Dilatasi \(k\) | berubah \(\times |k|\) | tetap | tetap (kecuali \(k<0\): berlawanan) | tetap |

Jangan menyamakan semua transformasi sebagai “mempertahankan ukuran”: hanya translasi, refleksi, dan rotasi (gerak kaku) yang mempertahankan ukuran; dilatasi mengubah panjang dan luas. Semua transformasi memetakan garis ke garis dan mempertahankan kolinearitas.

### 4.6 Spesifikasi visual dan representasi

Aset visual terpisah: **BELUM DIPRODUKSI.** Spesifikasi deskriptif (wajib lolos cek anti-ambigu, dapat dibaca hitam-putih):
1. *Grid translasi* — satu titik dan vektor panah bertanda \((a,b)\); posisi asal dan bayangan berlabel; pola contoh resmi No 23 sebagai rujukan tampilan.
2. *Cermin refleksi* — garis cermin diberi label dan arsir pola; titik asal, bayangan, dan ruas penghubung tegak lurus cermin dengan tanda dua jarak sama.
3. *Rotasi* — pusat diberi tanda silang, panah lengkung arah, sudut 90°/180° berlabel; satu titik uji \((1,0)\) diperlihatkan.
4. *Dilatasi \(k=2\) dan \(k=-1/2\)* — pusat, sinar melalui titik asal dan bayangan, jarak berlabel \(r\) dan \(|k|\,r\); untuk \(k<0\), bayangan di sinar berlawanan.
5. *Segitiga sebelum–sesudah* — semua titik sudut berlabel \(A,B,C\) dan \(A',B',C'\); pasangan bersesuaian diberi warna/ikon berbeda (pola contoh resmi No 24).

## 5. Naskah guru dan pertanyaan pemandu

“Empat kata kunci: **geser, cermin, putar, zoom**. Translasi menggeser semua titik dengan vektor yang sama. Refleksi mencerminkan terhadap garis. Rotasi memutar terhadap pusat — pusat, sudut, dan arah wajib disebut. Dilatasi mengubah jarak dari pusat dengan faktor \(k\). Untuk bangun, jangan berhenti pada satu titik: petakan semua titik sudutnya dengan aturan yang sama.”

Urutan representasi: gerak fisik (kertas digeser/dibalik/diputar; karet ditarik) → gambar pada grid dengan label → aturan koordinat. Minta siswa **memprediksi** bayangan sebelum menghitung, lalu bandingkan (dukungan Minnesota STEM).

Pertanyaan pemandu, respons diharapkan, dan respons korektif:
- “Titik \((3,-2)\) dicerminkan terhadap sumbu-X. Koordinat mana yang berubah?” *(Diharapkan: y, karena sumbu-X adalah garis y=0; bayangan \((3,2)\).)* Jika menjawab x: minta memeriksa jarak titik ke sumbu-X (2 satuan ke bawah → bayangan 2 satuan ke atas).
- “Rotasi 90° — yang mana, searah atau berlawanan jarum jam? Berapa pusatnya?” *(Diharapkan: soal wajib menyebut keduanya; tanpa itu rotasi belum tertentu.)* Jika siswa langsung memakai \((-y,x)\): uji dengan \((1,0)\) — aturan itu untuk 90° berlawanan arah jarum jam pusat O.
- “\((5,3)\) diputar 90° berlawanan arah jarum jam terhadap \((2,1)\). Boleh langsung \((-y,x)\)?” *(Diharapkan: tidak — pusatnya bukan O; gunakan koordinat relatif \((3,2)\), putar, kembalikan.)* Jika ragu: tunjukkan bahwa aturan pusat O mengabaikan \((2,1)\) sehingga pusat “hilang” dari jawaban.
- “Dilatasi \(k=-\tfrac12\) pada \((-4,2)\). Apakah panjangnya menjadi negatif?” *(Diharapkan: tidak; panjang berubah faktor \(|-\tfrac12|=\tfrac12\), bayangan \((2,-1)\) berada di arah berlawanan melalui pusat.)*
- “Kapan hasil ini tidak mungkin benar?” *(Diharapkan: cek invariant — translasi yang mengubah panjang sisi; refleksi yang tidak membalik orientasi; rotasi yang mengubah jarak ke pusat; dilatasi yang mengubah sudut — semuanya mustahil.)*

## 6. Contoh kerja — DITANYAKAN, DIKETAHUI, Tiga Langkah Dasar

### Contoh 1 — Translasi titik
**Ditanyakan:** bayangan \(A(3,-2)\) oleh \(T(-4,5)\). **Diketahui:** vektor translasi.
1. **Siapkan:** aturan \((x,y)\to(x+a,y+b)\) dengan \((a,b)=(-4,5)\).
2. **Kerjakan:** \(x'=3+(-4)=-1\); \(y'=-2+5=3\).
3. **Selesaikan:** \(A'=(-1,3)\). Cek: selisih \((-4,5)\) tepat vektornya; jarak \(A\) ke \(A'\) sesuai vektor.

### Contoh 2 — Refleksi sumbu-Y
**Ditanyakan:** bayangan \(B(-3,4)\) terhadap sumbu-Y. **Diketahui:** garis cermin sumbu-Y (\(x=0\)).
1. **Siapkan:** aturan sumbu-Y: x berubah tanda, y tetap.
2. **Kerjakan:** \(x'=-(-3)=3\); \(y'=4\).
3. **Selesaikan:** \(B'=(3,4)\). Cek: jarak \(B\) dan \(B'\) ke sumbu-Y sama (3); segmen \(BB'\) tegak lurus sumbu-Y.

### Contoh 3 — Refleksi garis \(y=x\)
**Ditanyakan:** bayangan \(C(2,-5)\) terhadap \(y=x\). **Diketahui:** garis cermin.
1. **Siapkan:** aturan \(y=x\): koordinat bertukar.
2. **Kerjakan:** \(C'=(-5,2)\).
3. **Selesaikan:** \(C'=(-5,2)\). Cek: \(C\) dan \(C'\) berjarak sama ke \(y=x\); segmen \(CC'\) tegak lurus \(y=x\).

### Contoh 4 — Rotasi 90° berlawanan arah jarum jam, pusat O
**Ditanyakan:** bayangan \(D(4,1)\). **Diketahui:** pusat O, 90°, arah berlawanan jarum jam.
1. **Siapkan:** aturan \((x,y)\to(-y,x)\).
2. **Kerjakan:** \(D'=(-1,4)\).
3. **Selesaikan:** \(D'=(-1,4)\). Cek: jarak ke O tetap \(\sqrt{4^2+1^2}=\sqrt{17}\); uji arah dengan \((1,0)\to(0,1)\).

### Contoh 5 — Rotasi 180°, pusat O
**Ditanyakan:** bayangan \(E(-2,3)\). **Diketahui:** pusat O, 180°.
1. **Siapkan:** aturan \((x,y)\to(-x,-y)\).
2. **Kerjakan:** \(E'=(2,-3)\).
3. **Selesaikan:** \(E'=(2,-3)\). Cek: \(O\) adalah titik tengah \(E\) dan \(E'\); jarak ke O tetap \(\sqrt{13}\).

### Contoh 6 — Dilatasi \(k=\tfrac12\), pusat O
**Ditanyakan:** bayangan \(F(-2,3)\). **Diketahui:** pusat O, \(k=\tfrac12\).
1. **Siapkan:** aturan \((x,y)\to(kx,ky)\).
2. **Kerjakan:** \(F'=(-1,\tfrac32)\).
3. **Selesaikan:** \(F'=(-1,\tfrac32)\). Cek: jarak ke O menjadi setengah (\(2\sqrt{13}\to\sqrt{13}\)); sudut arah tetap (kuadran sama).

### Contoh 7 — Rotasi dengan pusat bukan O (baru)
**Ditanyakan:** bayangan \((5,3)\) oleh rotasi 90° berlawanan arah jarum jam dengan pusat \(P(2,1)\). **Diketahui:** pusat \(P\), sudut 90°, arah.
1. **Siapkan:** hitung koordinat relatif terhadap P: \((5-2,\,3-1)=(3,2)\).
2. **Kerjakan:** putar relatif dengan aturan pusat O: \((-2,3)\); tambahkan kembali pusat: \((2+(-2),\,1+3)=(0,4)\).
3. **Selesaikan:** bayangan \((0,4)\). Cek: jarak \((5,3)\)–P = \(\sqrt{9+4}=\sqrt{13}\); jarak \((0,4)\)–P = \(\sqrt{4+9}=\sqrt{13}\) — tetap. Kontra: aturan pusat O \((-y,x)\) langsung memberi \((-3,5)\) — berbeda dan salah karena mengabaikan pusat.

### Contoh 8 — Dilatasi dengan pusat bukan O (baru)
**Ditanyakan:** bayangan \((2,3)\) oleh dilatasi pusat \(C(1,1)\), \(k=3\). **Diketahui:** pusat C, faktor 3.
1. **Siapkan:** koordinat relatif: \((2-1,\,3-1)=(1,2)\).
2. **Kerjakan:** kalikan relatif dengan \(k\): \((3,6)\); tambahkan pusat: \((1+3,\,1+6)=(4,7)\). (Bentuk umum: \((x',y')=(1+3(2-1),\,1+3(3-1))\).)
3. **Selesaikan:** \((4,7)\). Cek: jarak relatif memanjang tepat 3 kali; \(C\) sendiri tetap \((1,1)\).

## 7. Strategi cepat setelah PASS

| Strategi | Dasar matematis | Kapan berguna | Batas/kontra-contoh | Cek |
|---|---|---|---|---|
| Translasi: tambahkan vektor | Definisi translasi | Semua soal translasi | Vektor harus sama untuk semua titik; vektor berbeda bukan translasi tunggal (Latihan 20) | Selisih bayangan–asal = vektor |
| Refleksi sumbu: ubah tanda koordinat tegak lurus sumbu | Jarak ke garis sama | Cermin sumbu-X/sumbu-Y | Sumbu X dan Y tertukar — uji dengan satu titik mana yang berubah | Jarak titik dan bayangan ke cermin sama |
| Refleksi \(y=x\): tukar koordinat | Garis identitas | Cermin \(y=x\) | Jangan dipakai untuk \(y=-x\) (aturan \((-y,-x)\), pengayaan) | Titik pada \(y=x\) tetap |
| Rotasi 90° pusat O: tukar lalu atur tanda | Putaran seperempat lingkaran | Pusat O saja | Untuk pusat lain gunakan koordinat relatif (Contoh 7); jangan pakai \((-y,x)\) langsung | Uji \((1,0)\to(0,1)\); jarak ke pusat tetap |
| Dilatasi pusat O: kalikan kedua koordinat | Definisi dilatasi | Pusat O | Pusat lain: rumus relatif pusat; \(k\) negatif: tanda dan arah, bukan panjang negatif | Rasio jarak bayangan–pusat terhadap asal–pusat \(=|k|\) |

**Kontra-contoh penting:** \((4,0)\) diputar 90° berlawanan arah jarum jam terhadap \((2,0)\). Aturan pusat O langsung memberi \((0,4)\) — salah, karena pusat \((2,0)\) hilang dari perhitungan. Cara benar: relatif \((2,0)\to(0,2)\to\) absolut \((2,2)\). Aturan ringkas hanya berlaku pada pusat yang tertulis di aturannya.

**Head-to-head 1 — refleksi sumbu-X pada bangun \(A(2,3),B(5,3),C(3,5)\):**
- *Aturan tanda per titik:* y berubah tanda pada tiga titik → \((2,-3),(5,-3),(3,-5)\). Tiga kali satu keputusan tanda.
- *Gambar cermin + ukur:* gambar cermin, ukur jarak tegak lurus per titik, tempatkan di seberang. Menuntun intuisi, tetapi menambah kerja ukur dan risiko salah baca skala.
- **Keputusan:** keduanya sah; aturan tanda lebih ringkas secara struktural setelah siswa melewati fase gambar (pola CRA Minnesota STEM).

**Head-to-head 2 — dilatasi pusat \(C(1,1)\), \(k=3\), pada \((2,3)\):**
- *Rumus langsung:* \((1+3(2-1),\,1+3(3-1))=(4,7)\) — satu langkah per koordinat.
- *Koordinat relatif:* relatif \((1,2)\to\times3\to(3,6)\to+\,(1,1)\to(4,7)\) — langkah lebih banyak tetapi setiap langkah kecil dan bisa dicek.
- **Keputusan:** hasil sama; relatif lebih aman bagi siswa yang mudah salah tanda; rumus langsung lebih ringkas bagi yang lancar. Perbandingan ini struktural, bukan hasil pengukuran waktu.

## 8. Latihan bertingkat

### A. Fondasi
1. \(A(2,3)\) ditranslasi \(T(4,-1)\). Tentukan \(A'\).
2. \(B(-5,2)\) direfleksikan terhadap sumbu-X. Tentukan \(B'\).
3. \(C(3,-4)\) direfleksikan terhadap sumbu-Y. Tentukan \(C'\).
4. \(D(2,7)\) direfleksikan terhadap \(y=x\). Tentukan \(D'\).
5. \(E(1,3)\) diputar 180° terhadap \(O\). Tentukan \(E'\).
6. \(F(4,-2)\) didilatasi berpusat \(O\) dengan \(k=2\). Tentukan \(F'\).

### B. Aplikasi
7. Segitiga \(A(1,1)\), \(B(3,1)\), \(C(2,4)\) ditranslasi \(T(-2,3)\). Tentukan ketiga bayangan.
8. \(P(-3,5)\) diputar 90° berlawanan arah jarum jam terhadap \(O\). Tentukan \(P'\).
9. \(Q(2,-6)\) diputar 90° searah jarum jam terhadap \(O\). Tentukan \(Q'\).
10. \(R(-4,2)\) didilatasi terhadap \(O\) dengan \(k=-\tfrac12\). Tentukan \(R'\) dan jelaskan arti tanda minus.
11. Garis melalui \(A(1,2)\) dan \(B(4,2)\) direfleksikan terhadap sumbu-X. Tentukan \(A'\) dan \(B'\).
12. \(S(5,-1)\) direfleksikan terhadap \(y=x\). Tentukan \(S'\).
13. \((5,3)\) diputar 90° berlawanan arah jarum jam terhadap pusat \(P(2,1)\). Tentukan bayangannya.
14. \((2,3)\) didilatasi dengan pusat \(C(1,1)\) dan \(k=3\). Tentukan bayangannya.

### C. Penalaran dan transfer
15. Seorang siswa menyatakan translasi \(T(2,-3)\) mengubah panjang sisi bangun. Evaluasi pernyataan itu.
16. Titik \((3,-2)\) dicerminkan terhadap sumbu-X dan terhadap sumbu-Y. Bandingkan kedua bayangan; apakah keduanya juga berhubungan oleh suatu transformasi lain yang sudah dipelajari?
17. Sebuah titik \((2,1)\) diputar 90° terhadap \(O\) dan hasilnya \((1,-2)\). Apakah itu benar untuk arah berlawanan jarum jam? Jelaskan.
18. Segitiga \((1,0)\), \((3,0)\), \((1,2)\) didilatasi \(k=3\) berpusat \(O\). Tentukan luas awal dan luas bayangan, serta jelaskan hubungannya.
19. Bayangan \(A'(-4,6)\) berasal dari \(A(-2,3)\) melalui dilatasi berpusat \(O\). Tentukan faktor \(k\) dan jelaskan.
20. Dua titik pada sebuah bangun digeser dengan vektor yang berbeda. Apakah hasilnya translasi tunggal bangun itu? Jelaskan.
21. **(PGK MCMA — pilih semua yang benar.)** Manakah pernyataan yang benar? (1) Translasi mempertahankan panjang setiap sisi. (2) Refleksi mempertahankan besar setiap sudut. (3) Dilatasi dengan \(k=2\) mempertahankan panjang sisi. (4) Rotasi mempertahankan jarak setiap titik ke pusat rotasi.
22. Seorang siswa memutar \((4,0)\) sejauh 90° berlawanan arah jarum jam terhadap pusat \((2,0)\) dan menjawab \((0,4)\) dengan langsung memakai aturan \((x,y)\to(-y,x)\). Jelaskan kesalahan dan tentukan jawaban benar.

### D. Simulasi format TKA (PG/PGK) — mengikuti pola contoh resmi No Soal 23–24
23. **(PG)** Sebuah titik pada grid berada di \((5,1)\). Titik itu digeser dengan translasi \(T(-3,2)\). Posisi barunya adalah … A. \((2,3)\)  B. \((8,-1)\)  C. \((2,-1)\)  D. \((5,1)\)
24. **(PG)** Segitiga \(A(2,3)\), \(B(5,3)\), \(C(3,5)\) berubah menjadi \(A'(2,-3)\), \(B'(5,-3)\), \(C'(3,-5)\). Transformasi tunggal yang paling tepat adalah … A. translasi \(T(0,-6)\)  B. refleksi terhadap sumbu-X  C. refleksi terhadap sumbu-Y  D. rotasi 180° terhadap \(O\)
25. **(PG)** Titik \((-4,-6)\) diputar 90° searah jarum jam terhadap \(O\). Bayangannya … A. \((-6,4)\)  B. \((6,-4)\)  C. \((4,6)\)  D. \((-6,-4)\)
26. **(PG)** Titik \((1,1)\) didilatasi berpusat \(O\) dengan \(k=-2\). Bayangannya … A. \((-2,-2)\)  B. \((2,2)\)  C. \((2,-2)\)  D. \((-\tfrac12,-\tfrac12)\)
27. **(PGK MCMA)** Segitiga \(P(1,1)\), \(Q(3,1)\), \(R(2,3)\) berubah menjadi \(P'(-1,-1)\), \(Q'(-3,-1)\), \(R'(-2,-3)\). Pernyataan yang benar: (1) dapat dihasilkan rotasi 180° terhadap \(O\); (2) dapat dihasilkan translasi \(T(-2,-2)\); (3) dapat dihasilkan dilatasi berpusat \(O\) dengan \(k=-1\); (4) dapat dihasilkan refleksi terhadap \(y=x\).

## 9. Kunci dan pembahasan

1. \((6,2)\) — \(2+4=6\), \(3+(-1)=2\). Cek: selisih \((4,-1)\) = vektor.
2. \((-5,-2)\) — sumbu-X: y berubah tanda. Cek: jarak ke sumbu-X (2) tetap.
3. \((-3,-4)\) — sumbu-Y: x berubah tanda.
4. \((7,2)\) — \(y=x\): koordinat bertukar.
5. \((-1,-3)\) — 180°: kedua tanda berubah; \(O\) titik tengah \(E\) dan \(E'\).
6. \((8,-4)\) — \(k=2\): kedua koordinat dikali 2. Cek: jarak ke O berubah tepat 2 kali.
7. \(A'(-1,4)\), \(B'(1,4)\), \(C'(0,7)\) — per titik: \((1-2,1+3)\), \((3-2,1+3)\), \((2-2,4+3)\). Cek: selisih tiap titik \(=(-2,3)\) sama; bentuk dan luas tetap.
8. \((-5,-3)\) — \((-y,x)\). Cek: jarak ke O: \(\sqrt{34}\) tetap.
9. \((-6,-2)\) — \((y,-x)\). Cek: jarak ke O \(\sqrt{40}\) tetap.
10. \((2,-1)\) — \(k\,x=-\tfrac12(-4)=2\), \(k\,y=-\tfrac12(2)=-1\). Tanda minus berarti bayangan berada di arah **berlawanan melalui pusat**; panjang menjadi \(\tfrac12\) kali, bukan negatif. Cek: jarak \(R\)–O \(=\sqrt{20}\), jarak \(R'\)–O \(=\sqrt5=\tfrac12\sqrt{20}\) ✓.
11. \(A'(1,-2)\), \(B'(4,-2)\) — garis \(y=2\) dipetakan ke \(y=-2\); garis tetap sejajar sumbu-X.
12. \((-1,5)\) — tukar koordinat. Cek: \(S\) pada jarak sama ke \(y=x\) dengan \(S'\).
13. \((0,4)\) — relatif \((3,2)\to(-2,3)\to\) absolut \((2-2,1+3)\). Cek: jarak ke \(P\): \(\sqrt{13}\) dan \(\sqrt{13}\) tetap.
14. \((4,7)\) — \((1+3(1),\,1+3(2))\). Cek: relatif \((1,2)\to(3,6)\), tepat 3 kali; pusat \(C\) tetap.
15. **Salah.** Translasi adalah gerak kaku: setiap titik mendapat vektor yang sama sehingga panjang sisi dan sudut tetap; yang berubah hanya posisi.
16. Sumbu-X: \((3,2)\); sumbu-Y: \((-3,-2)\). Kedua bayangan juga berhubungan oleh **rotasi 180° terhadap \(O\)** (\((3,2)\to(-3,-2)\)) — refleksi dua sumbu tegak bersilang komposisinya sama dengan rotasi 180° (pengayaan: komposisi).
17. **Tidak** — 90° berlawanan jarum jam memberi \((-y,x)=(-1,2)\); \((1,-2)\) adalah hasil 90° **searah** jarum jam.
18. Luas awal \(=\tfrac12\cdot 2\cdot 2=2\) satuan². Titik bayangan \((3,0),(9,0),(3,6)\); luas \(=\tfrac12\cdot 6\cdot 6=18\) satuan². Hubungan: luas berubah faktor \(k^2=9\) (panjang sisi \(\times 3\), luas \(\times 3^2\)).
19. \(k=2\) — bayangan \((-4,6)\) cocok per koordinat: \(-4=2(-2)\), \(6=2(3)\) ✓.
20. **Tidak.** Translasi tunggal menggeser setiap titik dengan vektor yang sama; vektor berbeda dapat mengubah bentuk (panjang sisi berubah) sehingga hasilnya bukan translasi bangun itu.
21. **Pernyataan 1, 2, dan 4.** (1) benar — translasi gerak kaku; (2) benar — refleksi mempertahankan besar sudut; (3) **salah** — panjang berubah faktor \(|k|=2\); (4) benar — rotasi mempertahankan jarak ke pusat.
22. Kesalahan: memakai aturan pusat \(O\) padahal pusatnya \((2,0)\) — pusat hilang dari perhitungan. Benar: relatif \((4-2,0-0)=(2,0)\to(-0,2)=(0,2)\to\) absolut \((2+0,0+2)=(2,2)\). Cek: jarak \((4,0)\) ke \((2,0)\) = 2; jarak \((2,2)\) ke \((2,0)\) = 2 ✓.
23. **A** — \((5-3,\,1+2)=(2,3)\). Pengecoh: B tanda vektor terbalik; C tanda y salah; D tidak digeser.
24. **B** — sumbu-X membalik y pada ketiga titik: \((2,-3),(5,-3),(3,-5)\) ✓. Pengecoh: A hanya cocok untuk \(A\) dan \(B\) tetapi gagal pada \(C\) (\(C\to(3,-1)\neq(3,-5)\)) — alasan bangun harus diperiksa seluruh titiknya; C dan D memberi \((-2,3)\) dan \((-2,-3)\) untuk \(A\).
25. **A** — \((y,-x)=(-6,4)\). Pengecoh: B adalah 90° berlawanan jarum jam; C rotasi 180°; D refleksi \(y=x\).
26. **A** — \(k=-2\): \((-2,-2)\), arah berlawanan melalui pusat, panjang 2 kali. Pengecoh: B lupa tanda; C salah satu koordinat; D mengalikan dengan \(1/k\).
27. **Pernyataan 1 dan 3.** Rotasi 180°: \((-x,-y)\) memberi \((-1,-1),(-3,-1),(-2,-3)\) ✓; dilatasi \(k=-1\): \((-x,-y)\) — sama ✓. (2) salah: \(T(-2,-2)\) hanya cocok untuk \(P\) (\(Q\to(1,-1)\neq(-3,-1)\)); (4) salah: refleksi \(y=x\) memetakan \(P(1,1)\to(1,1)\), bukan \((-1,-1)\).

## 10. Miskonsepsi dan remediasi

| Miskonsepsi | Diagnosis | Respons guru | Latihan pemulihan |
|---|---|---|---|
| Aturan pusat O dipakai untuk pusat apa pun | Pusat tidak diperhitungkan | Bandingkan jawaban langsung vs koordinat relatif (Contoh 7) | Latihan 13, 22 |
| Refleksi sumbu X dan Y tertukar | Tidak tahu koordinat mana yang berubah | Tandai garis cermin; koordinat yang namanya sama dengan sumbu tetap | Latihan 2–3, 16; D24 |
| Rotasi 90° selalu \((-y,x)\) | Arah dan pusat diabaikan | Uji dengan \((1,0)\) tiap arah; tulis pusat-sudut-arah | Latihan 8–9, 17, 25 |
| \(k\) negatif berarti panjang negatif | Tanda dikira ukuran | Panjang memakai \(|k|\); tanda menentukan arah melalui pusat | Latihan 10, 26 |
| Dilatasi mengubah besar sudut | Skala dikira merusak bentuk | Ukur sudut sebelum-sesudah; sudut tetap | Latihan 18, 21(2) |
| Semua transformasi mempertahankan ukuran | Gerak kaku dan dilatasi tercampur | Tabel invariant §4.5; dilatasi mengubah panjang/luas | Latihan 21, 24 |
| Hanya satu titik bangun dipetakan | Bayangan bangun tidak lengkap | Petakan semua titik sudut; sisi mengikuti pasangan titik | Latihan 7, 11, 24 |
| Translasi “memutar” arah | Kata geser dipahami bebas | Bandingkan vektor perpindahan tiap titik — harus sama | Latihan 15, 20 |

## 11. Batas kompleksitas

| Dimensi | Inti TKA eksplisit | CP Fase D | Desain inti Les Cadas | Pengayaan | Status batas |
|---|---|---|---|---|---|
| Jenis transformasi | Transformasi tunggal keempat jenis pada titik/garis/bangun datar | Transformasi dan koordinat sebagai konteks perkembangan | Keempat jenis, satu transformasi per soal, obyek titik/garis/segitiga-segiempat | Komposisi dua transformasi; matriks; pembuktian | Sesuai matriks; komposisi bukan inti |
| Parameter | Matriks tidak merinci (kolom batasan kosong) | — | Vektor bilangan bulat; sudut 90°/180°; \(k\in\{\pm2,\pm\tfrac12,\pm3,3\}\); pusat O didominasikan | Sudut 45°/270°; \(k\) pecahan kompleks; refleksi garis lain (\(y=-x\), \(x=h\)) | Keputusan desain internal |
| Pusat rotasi/dilatasi | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | — | O sebagai basis + pusat lain dinyatakan eksplisit (2 contoh, 2 latihan) | Pusat bukan titik lattice | Desain internal terkendali |
| Obyek | Titik, garis, bangun datar | — | Titik; garis lewat 2 titik; segitiga (3 titik) | Bangun >4 titik; kurva | Sesuai matriks |
| Koordinat/angka | Tidak ditetapkan secara eksplisit dalam sumber resmi yang diperiksa | — | Bilangan bulat kecil dan pecahan sederhana (\(\tfrac12,\tfrac13\)) | Desimal; koordinat besar | Keputusan desain sementara |

## 12. Kisi-kisi mini

| Indikator | Stimulus | Bentuk respons | Level kognitif (alasan) | Butir |
|---|---|---|---|---|
| Menentukan bayangan titik (translasi/refleksi/rotasi/dilatasi) | Koordinat + parameter | Isian | L1/L2 (prosedur langsung) | 1–6, 8–10, 12 |
| Mentransformasi bangun seluruh titik | Segitiga/garis | Isian | L2 (penerapan aturan berulang konsisten) | 7, 11 |
| Pusat selain O (koordinat relatif) | Pusat dinyatakan | Isian | L2 (prosedur majemuk) | 13, 14 |
| Menafsirkan \(k\) negatif | Dilatasi | Isian/uraian | L2/L3 | 10, 26 |
| Analisis invariant | Pernyataan sifat | **PGK MCMA (resmi)** | L3 (evaluasi tiap pernyataan) | 21 |
| Analisis kesalahan prosedur | Jawaban siswa | Uraian | L3 (diagnosis + koreksi) | 15, 17, 20, 22 |
| Mengidentifikasi transformasi tunggal dari efeknya | Bangun asal–bayangan | **PG (pola contoh resmi No 24)** | L2/L3 (menalar balik) | 24, 27 |
| Menerapkan translasi pada posisi grid | Titik + vektor | **PG (pola contoh resmi No 23)** | L1/L2 | 23, 25, 26 |
| Hubungan luas–\(k^2\), kesebangunan hasil dilatasi | Segitiga + \(k\) | Uraian | L3 (koneksi ke 3.3) | 18, 19 |

Catatan bentuk: dua contoh resmi sub-elemen ini berbentuk PG dengan stimulus visual; butir 23–27 melatih pola tersebut tanpa mengklaim mereproduksi gambar resmi. Butir lain isian/uraian agar proses terlihat saat pembelajaran.

## 13. GERBANG PASS

Siswa lulus gerbang desain unit ini jika dapat: (1) menyebut parameter wajib tiap jenis transformasi; (2) menentukan bayangan titik pada keempat jenis dengan aturan benar; (3) memetakan seluruh titik bangun dan memeriksa selisih/vektor konsisten; (4) menangani pusat selain O dengan koordinat relatif; (5) menafsirkan \(k\) negatif dan \(k^2\) pada luas; (6) membedakan sifat tetap/berubah per jenis dan memakainya sebagai cek. Kesalahan tanda-arah, tukar sumbu, atau aturan pusat O pada pusat lain diremediasi khusus meski skor total tinggi. Kriteria ini desain internal, bukan standar resmi TKA.

## 14. TRANSFER dan panduan jawaban

1. **Peta denah:** posisi loket \((2,3)\) bergeser 4 satuan kanan, 1 ke bawah: \((2+4,3-1)=(6,2)\). Cek: vektor \((4,-1)\) konsisten.
2. **Logo cermin:** titik \((-2,4)\) dicerminkan terhadap sumbu-Y menjadi \((2,4)\); jarak logo ke sumbu tetap 2.
3. **Roda putar:** titik \((3,1)\) pada roda diputar 90° searah jarum jam terhadap pusat roda \(O\): \((y,-x)=(1,-3)\).
4. **Perbesar ikon:** titik \((2,-1)\) didilatasi \(k=3\) pusat \(O\) menjadi \((6,-3)\); semua panjang menjadi 3 kali, luas menjadi 9 kali.

### 14.1 Catatan pengayaan transfer (opsional)
Rotasi 180° terhadap \(O\) dan dilatasi \(k=-1\) pusat \(O\) menghasilkan pemetaan yang sama \((x,y)\to(-x,-y)\) — dua transformasi berbeda dapat berbagi efek (lihat Latihan 27). Komposisi dua refleksi sumbu tegak bersilang = rotasi 180° (Latihan 16) — hanya sebagai jendela pengayaan, bukan target inti.

## 15. Riset pedagogi dan keputusan desain

- **Minnesota STEM Teacher Center, *Geometric Transformations* (standar kelas 4 Minnesota; diperiksa langsung 31 Desember 2026).** Menyarankan manipulatif (pattern blocks, bentuk kertas), gerak tubuh (slides-flips-turns), **prediksi hasil transformasi sebelum melakukannya**, dukungan kosakata untuk arah searah/berlawanan jarum jam, dan urutan CRA. Diterapkan pada unit ini: urutan gerak fisik → grid → aturan koordinat; pertanyaan pemandu meminta prediksi; fokus kata arah. Sumber kelas 4 (bukan norma TKA Indonesia) — dipakai sebagai dukungan pedagogi.
- **Fife, James & Bauer, *A Learning Progression for Geometric Transformations* (ETS RR-19-01, 2019).** Abstrak resmi (diperiksa langsung 31 Desember 2026) menyatakan progresi 5 level memandang **transformasi sebagai fungsi bidang**, selaras CCSSM. Dukungan desain: penekanan korespondensi titik-ke-titik (setiap titik punya tepat satu bayangan) daripada kesan bentuk menyeluruh — tercermin pada penekanan “petakan semua titik sudut” dan cek per titik. Isi lengkap laporan tidak diambil sesi ini; tidak ada klaim melebihi abstrak.
- **Keputusan desain internal:** aturan koordinat pusat O sebagai basis operasional; pusat lain sebagai perluasan terkendali; komposisi/matriks tidak diajarkan. Semua keputusan ini desain pembelajaran berbasis sumber di atas, bukan bukti efektivitas lokal; tidak ada klaim uji siswa.

## 16. Audit desain — delapan pertanyaan dan kartu 12 komponen

### 16.1 Audit strategi menurut §27.3 dan §27.6

Skor desk-review desain (0–2 per dimensi; maksimum 16) — bukan data siswa.

| Strategi | Benar | Langkah | Efisiensi | Jenjang | Prasyarat | Batas | Cek | Cakupan | Total | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Translasi vektor sama | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Refleksi: tanda koordinat per sumbu; tukar untuk \(y=x\) | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Rotasi 90° pusat O (tukar + tanda per arah) | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Dilatasi pusat O (kali \(k\)) | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 16/16 | Layak desain |
| Koordinat relatif pusat (rotasi/dilatasi pusat \(\ne O\)) | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 15/16 | Layak desain |
| Aturan pusat O dipakai untuk pusat lain | 0 | — | — | — | — | 0 | 0 | — | gagal kritis | **DITOLAK** |

Catatan skor: (1) translasi — syarat eksplisit “vektor sama semua titik” + kontra Latihan 20; cek selisih per titik. (2) refleksi — batas per garis cermin + kontra tukar sumbu; cek jarak ke cermin. (3) rotasi — dasar uji \((1,0)\); batas “hanya pusat O” + kontra Latihan 22; cek jarak ke pusat. (4) dilatasi — interpretasi \(k<0\) eksplisit; cek rasio jarak \(=|k|\). (5) koordinat relatif — sah untuk pusat apa pun; efisiensi 1 karena lebih banyak langkah daripada aturan langsung pusat O (perbandingan head-to-head 2). (6) strategi “aturan pusat O untuk pusat lain” gagal kritis §27.3 — menghasilkan jawaban salah (Latihan 22: \((0,4)\) vs benar \((2,2)\)); ditampilkan sebagai kontra-contoh larangan.

**Pemetaan butir §27.6 (min 2 rutin, 2 variasi, 1 kontra/batas, 1 transfer per strategi; seluruh hitungan diverifikasi independen):**
- Translasi: rutin 1, 7, 23; variasi garis/bangun 7, 11; kontra 15, 20 (vektor beda); transfer T1.
- Refleksi: rutin 2–4, 12; variasi 16 (dua cermin), 24 (bangun); kontra distraktor C/D pada 24; transfer T2.
- Rotasi: rutin 5, 8–9; variasi 13 (pusat lain), 17 (analisis arah); kontra 22 (aturan O salah tempat), 25 distraktor B; transfer T3.
- Dilatasi: rutin 6, 10; variasi 14 (pusat C), 26 (\(k<0\)); kontra 21(3) dan invariant 21/24; transfer T4, 27 (ekuivalensi \(k=-1\)).
- Koordinat relatif: rutin 13, 14; kontra 22; transfer 27.

**Tingkat klaim §27.7:** seluruh strategi layak berstatus **valid secara matematis** dan **layak secara desain** (desk review). Efektivitas empiris pada siswa tidak diklaim — belum ada pilot; bukan gerbang audit desain.

### 16.2 Delapan pertanyaan §30.12

| Pertanyaan | Status | Bukti |
|---|---|---|
| 1. Cakupan TKA/CP terpisah | PASS | Matriks dikutip verbatim (transformasi tunggal, 4 jenis, 3 obyek; kolom batasan kosong — diperiksa langsung 31 Des 2026); dua contoh resmi No 23–24 didokumentasikan sebagai pola (stimulus visual tidak dapat direproduksi); komposisi/matriks dipisah sebagai pengayaan; CP sebagai pendukung. |
| 2. Empat transformasi didefinisikan tepat | PASS | §4.1–4.5: parameter wajib, aturan, interpretasi \(k\), tabel invariant; klaim “semua mempertahankan ukuran” tidak ada. |
| 3. Parameter dan aturan koordinat benar | PASS | Seluruh aturan diverifikasi dengan titik uji \((1,0)\)/\((0,1)\) dan jarak-ke-pusat; aturan pusat lain lewat koordinat relatif dengan kontra-contoh numerik. |
| 4. Semua contoh/kunci/transfer benar | PASS | 8 contoh, 27 latihan, 4 transfer dihitung ulang independen (skrip verifikasi terpisah), termasuk invariant (\(|k|\), \(k^2\)) dan ekuivalensi rotasi 180° = \(k=-1\). Tidak ditemukan kesalahan hitung/kunci pada v1.0. |
| 5. Prasyarat dan diagnostik relevan | PASS | 5 baris × 7 kolom §30.32.4 (P5 koordinat, P0 negatif, urutan pasangan, perkalian bertanda, sudut/arah) + retest paralel + jalur adaptif. |
| 6. Invariant dan skala dibedakan | PASS | Tabel §4.5 per jenis; latihan 15/18/21/24; dilatasi dinyatakan bukan gerak kaku; luas \(\times k^2\). |
| 7. Strategi cepat bersyarat | PASS | §7 + §16.1: skor, batas, kontra-contoh (pusat O salah tempat; tukar sumbu; \(k\) negatif), dua head-to-head, cek per strategi. |
| 8. Riset proporsional tanpa klaim lokal | PASS | Minnesota STEM (diperiksa langsung) dan Fife et al. (abstrak ETS diperiksa langsung) dipakai sebagai dukungan desain; status pemeriksaan dicatat jujur; tanpa klaim empiris lokal. |

### 16.3 Kartu audit 12 komponen §28.2

| Komponen | Status | Bukti |
|---|---|---|
| 1. Identitas/cakupan | PASS | Sub-elemen dikutip verbatim; dua contoh resmi didokumentasikan sebagai pola; pengayaan dipisah. |
| 2. Peta sumber | PASS | Empat lapisan dengan status verifikasi dan tanggal; Perka/CP dengan batas akses jujur. |
| 3. Kelengkapan | PASS | 8 contoh, 27 latihan + kunci penuh, 4 transfer, 5 simulasi format resmi, PASS, remediasi. |
| 4. Definisi/notasi | PASS | Parameter wajib per jenis; notasi koordinat \( \) konsisten; \(k\) dan \(|k|\) dipisah. |
| 5. Prosedur | PASS | Setiap contoh DITANYAKAN/DIKETAHUI/tiga langkah + cek; exemplar tabel. |
| 6. Prasyarat/diagnostik | PASS | 5 baris × 7 kolom + retest paralel. |
| 7. Naskah guru | PASS | Pertanyaan pemandu dengan respons diharapkan dan korektif; urutan CRA. |
| 8. Batas kompleksitas | PASS | §11 lima dimensi; TKA/CP/desain/pengayaan dipisah; “tidak ditetapkan eksplisit” dipakai tepat. |
| 9. Strategi/alternatif | PASS | §7 + §16.1: skor + catatan, kontra-contoh, 2 head-to-head, 1 DITOLAK. |
| 10. Variasi | PASS | Rutin, bangun utuh, pusat lain, \(k\) negatif, invariant, identifikasi transformasi dari efek (pola resmi), analisis kesalahan. |
| 11. Keputusan revisi | PASS | Dirinci pada Riwayat revisi 2.0. |
| 12. Status/gap | PASS | Gap nonkritis: aset visual belum diproduksi (spesifikasi §4.6); PDF Perka/CP + teks lengkap Fife tidak diambil sesi ini. Tidak ada gap kritis naskah. |

## 17. Catatan batas dan status

- Seluruh butir latihan adalah simulasi Les Cadas; butir D mengikuti **pola** dua contoh resmi portal (No Soal 23–24) dan tidak mengklaim mereproduksi soal/gambar resmi.
- Batas sudut, pusat, koordinat, dan faktor skala tidak diklaim sebagai batas resmi; yang tidak tertulis pada sumber resmi dinyatakan “tidak ditetapkan eksplisit”.
- Revisi 2.0 diverifikasi dengan hitung ulang independen seluruh butir; uji siswa bukan bagian gerbang audit desain.
- Unit membutuhkan kelancaran koordinat dan bilangan bertanda; siswa yang lulus diagnostik tidak perlu mengulang prasyarat.
- HTML sumber tidak diubah; tidak ada H5P, deployment, cloud provisioning, atau branch tambahan.

## 18. Referensi

1. Pusmendik, Kerangka TKA Matematika SMP/MTs, matriks Transformasi Geometri + contoh No Soal 23–24 — diperiksa langsung 31 Desember 2026: https://pusmendik.kemendikdasmen.go.id/tka/kerangka/smp/
2. BSKAP, Perka 047/H/AN/2025 (verifikasi PDF pada tingkat repositori terdokumentasi): https://pusmendik.kemendikdasmen.go.id/uploads/regulasi/6023_Salinan%20Perkaban%20Nomor%2047%20Tahun%202025%20tentang%20Kerangka%20Asesmen%20TKA_SD_MI%20dan%20SMP_MTs.pdf
3. BSKAP, Kepka 046/H/KR/2025, CP Fase D: https://kurikulum.kemendikdasmen.go.id/file/1753929861_manage_file.pdf
4. BSKAP, *Panduan Mata Pelajaran Matematika Fase A–F* (2025): https://repositori.kemendikdasmen.go.id/33608/1/5.%20Final%20Panduan%20Mata%20Pelajaran%20Matematika_12_09_2025_Revisi%203.pdf
5. Minnesota STEM Teacher Center, *Geometric Transformations* — diperiksa langsung 31 Desember 2026: https://stemtc.scimathmn.org/frameworks/433-geometric-transformations
6. Fife, J. H., James, K., & Bauer, M. (2019), *A Learning Progression for Geometric Transformations*, ETS Research Report RR-19-01 — abstrak resmi diperiksa langsung 31 Desember 2026: https://www.ets.org/research/policy_research_reports/publications/report/2019/jzwr.html (DOI 10.1002/ets2.12236)
7. Verifikasi hitungan: skrip pengecekan independen atas seluruh contoh, latihan, opsi, kunci, dan invariant pada naskah ini (31 Desember 2026).

## Riwayat revisi
- 1.0 (31 Desember 2026): materi HTML diperluas menjadi unit mandiri batch §30.38 — rotasi, parameter, aturan koordinat, 6 contoh, 18 latihan, transfer, dan audit ditambahkan.
- 2.1 (31 Desember 2026): salah ketik koordinat pada pembahasan Latihan 19 diperbaiki menjadi \((-4,6)\), sesuai stimulus dan verifikasi faktor \(k=2\).
- 2.0 (31 Desember 2026): audit substantif ulang. Koreksi klaim: “semua simulasi” diprecision — dua **contoh resmi** sub-elemen ini (No Soal 23 translasi robot, PG kunci C; No Soal 24 pilih transformasi tunggal, PG kunci C) didokumentasikan sebagai pola; bagian D mengikuti pola tersebut dengan label. Penambahan: dua contoh pusat-bukan-O (rotasi koordinat relatif; dilatasi rumus pusat) sesuai fokus prompt bahwa aturan pusat O tidak boleh dipakai untuk pusat lain; kontra-contoh numerik aturan-salah-pusat (Latihan 22); tabel invariant §4.5 (gerak kaku vs dilatasi; klaim “semua mempertahankan ukuran” ditolak eksplisit); interpretasi \(k<0\) dan luas \(k^2\) dengan butir; diagnostik diperluas ke 5 baris × 7 kolom §30.32.4 dengan retest paralel; respons siswa diharapkan pada naskah guru; exemplar tiga tahap; spesifikasi visual §4.6; latihan 18 → 27 (MCMA invariant, analisis kesalahan, 5 simulasi format resmi PG/PGK dengan analisis pengecoh, ekuivalensi rotasi 180° = dilatasi \(k=-1\)); dua head-to-head; audit strategi §27.3 dengan catatan bukti + pemetaan butir §27.6 + satu strategi DITOLAK gagal kritis; batas kompleksitas per dimensi; kisi-kisi per butir dengan bentuk respons; riset dengan status pemeriksaan jujur (Minnesota STEM langsung; Fife abstrak ETS langsung). Verifikasi: seluruh 8 contoh + 27 latihan + 4 transfer dihitung ulang independen; tidak ditemukan kesalahan hitung/kunci pada 1.0. HTML sumber tidak diubah; pekerjaan pada branch `main`.

### Cross-audit CA-002 — Konsistensi jalur konsep lintas materi (31 Desember 2026)
- **Status:** KONSISTEN
- **Risiko:** P2 (tidak ditemukan konflik substansi pada sambungan yang diperiksa).
- **Materi pembanding:** SMP 3.3 Kekongruenan dan Kesebangunan; SMP 3.6 Luas dan Volume Bangun Ruang.
- **Lokasi yang diperiksa:** §4.5 invariant transformasi; dilatasi; latihan luas.
- **Bukti dan analisis:** Translasi, refleksi, dan rotasi diperlakukan sebagai isometri; dilatasi mengubah panjang menurut |k| dan luas menurut k². Ini konsisten dengan rasio sisi/luas pada kesebangunan dan pembedaan faktor luas/volume pada pengukuran.
- **Keputusan:** Pertahankan pemisahan isometri dan dilatasi; luas berubah k² hanya untuk dilatasi/sebangun, bukan semua transformasi.
- **Tindakan/revisi:** tidak ada perubahan substansi; catatan audit ditambahkan agar sambungan konsep dan batas cakupan dapat ditelusuri.
- **Verifikasi:** pembacaan silang definisi, syarat, notasi, dan contoh representatif pada dokumen materi final di branch `main`; tidak mengklaim menjalankan ulang seluruh skrip hitung eksternal.
- **Commit:** dicatat pada log pusat `cross-audit.md`.


### Pemeriksaan siklus lanjutan — 31 Desember 2026
- **Status:** PEMERIKSAAN TERARAH / PARTIAL — bukan acceptance final.
- Contoh 1–8 diperiksa terarah: translasi, refleksi, rotasi, dilatasi pusat O/non-O; latihan 7–22 dan PG/PGK 23–27 diperiksa pada koordinat bayangan, arah rotasi, dan invariansi. Hasil yang diperiksa konsisten; belum merupakan penghitungan ulang menyeluruh setiap butir.
- **Batas:** butir yang tidak disebut eksplisit belum boleh dianggap dihitung ulang pada siklus ini. Acceptance akhir bab tetap terbuka sampai daftar item-level lengkap direkonsiliasi.


### Acceptance konten item-level — 31 Desember 2026
- **Ledger:** `materi matematika/ledger-item-level-17-materi.md`.
- **Inventaris bab:** 9 contoh kerja; 27 latihan dengan 27 entri kunci; 4 PG; 2 PGK; 4 soal transfer.
- **Pemeriksaan:** nomor latihan dan kunci cocok 1–27; perhitungan contoh/latihan diperiksa dari data soal; opsi PG/PGK (jika ada) dan stimulus diperiksa; soal transfer ditinjau sesuai domain, asumsi, satuan, dan kriteria jawaban terbuka.
- **Hasil:** tidak ditemukan mismatch aritmetika/kunci pada bab ini. **CONTENT DESK ACCEPTANCE: PASS.** Ini bukan klaim uji siswa, rendering, atau CI.
- **Batas visual:** aset pendukung yang dinyatakan belum diproduksi tetap berstatus aset produksi; butir yang ada dapat dijawab dari data teks pada naskah.
