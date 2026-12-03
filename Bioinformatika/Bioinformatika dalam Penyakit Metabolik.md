# Bioinformatika dalam Penyakit Metabolik

## 1. Dasar Genetika, Variasi, dan Nutrisi 🧬

### Gen dan DNA

- **Gen** adalah urutan DNA yang mengode protein.
- Informasi DNA tersimpan dalam empat basa kimia: adenine (A), guanine (G), cytosine (C), dan thymine (T).
- DNA manusia terdiri dari sekitar **3 miliar basa**; lebih dari **99,9%** basa tersebut sama pada semua orang.
- Kita mewarisi dua salinan sebagian besar gen, satu dari masing-masing orang tua.

### Variasi Genetik dan SNP

- Gen tersusun atas nukleotida A, C, G, dan T. Perbedaan nukleotida menghasilkan varian genetik.
- **Single nucleotide polymorphism (SNP)** adalah variasi dalam urutan DNA yang melibatkan satu pasangan basa. SNP mencakup lebih dari **80% variasi genetik manusia**.
- Setiap orang umumnya memiliki dua alel untuk suatu gen. Contoh genotipe: **AA, AG, GG**.
  - **Homozygous**: dua alel sama (AA atau GG).
  - **Heterozygous**: dua alel berbeda (AG).
- Mutasi missense mengganti satu nukleotida dan dapat mengubah asam amino. Asam amino yang keliru dapat menghasilkan protein yang tidak berfungsi dengan baik.
- Varian umum ditemukan pada setidaknya **1% populasi**.

### Nutrigenetika dan Nutrigenomika

- **Nutrigenetika** mempelajari variasi genetik (misalnya SNP) dan pengaruhnya terhadap respons terhadap makanan atau zat gizi.
- **Nutrigenomika** mempelajari peran zat gizi dalam mengatur ekspresi gen.
- Hubungan gen dan zat gizi dapat memengaruhi toleransi serta kebutuhan zat gizi, pemanfaatan zat gizi, penyerapan nutrien, dan risiko penyakit.
- Respons terhadap nutrien dapat berbeda menurut genotipe: dapat **membaik**, **tidak berubah**, atau **memburuk**.
- Satu pola makan tidak cocok untuk semua orang. Namun, nutrisi personal bukan berarti membuat resep yang sepenuhnya unik bagi setiap orang. Tujuannya dapat berupa pengelompokan orang ke dalam subkelompok berdasarkan biomarker metabolik, lalu menyesuaikan rekomendasi untuk tiap kelompok.
- Rekomendasi kesehatan masyarakat tetap penting; data individu dapat membantu menentukan intervensi yang lebih sesuai.

💡 **Tips menghafal:** *Nutrigenetika = gen memengaruhi respons terhadap nutrisi; nutrigenomika = nutrisi memengaruhi ekspresi gen.*

### Kedokteran Presisi dan Nutrisi Personal

- **Kedokteran presisi** menggunakan diagnostik molekuler untuk menentukan terapi yang ditargetkan.
- **Kedokteran personal** mengelola perawatan pasien secara lebih menyeluruh berdasarkan lingkungan, gaya hidup, dan gen.
- Nutrisi presisi mempertimbangkan mutu dan perilaku makan, nutrigenomik, mikrobiota usus, komposisi tubuh, fenotipe adipositas, metabolomik, serta pengeluaran energi.
- Tujuan akhirnya mencakup kehilangan lemak viseral/ektopik, kesehatan metabolik, pencegahan penyakit, dan perilaku sehat.
- Perencanaan nutrisi presisi mencakup kebutuhan gizi individual, pengukuran asupan yang akurat, berbagai dimensi intervensi diet, serta penerapan temuan dari tingkat individu ke populasi.

## 2. Bioinformatika dan Multi-Omics 🔬

### Apa Itu Penyakit Metabolik?

Penyakit metabolik adalah kelompok gangguan yang memengaruhi jalur metabolik, termasuk diabetes tipe 2, obesitas, dan penyakit kardiovaskular. Penyakit ini sering bersifat multifaktorial, dengan interaksi faktor genetik, lingkungan, dan gaya hidup.

Metode penelitian tradisional kesulitan menganalisis data gen, protein, metabolit, dan faktor lain dalam skala besar. **Bioinformatika** menyediakan alat komputasi untuk mengelola, menganalisis, dan menafsirkan data tersebut.

### Bidang Omics

Istilah *omics* mencakup teknologi dan disiplin yang mengkaji keseluruhan kelompok molekul dalam organisme.

| Bidang | Fokus utama | Contoh data |
|---|---|---|
| **Genomik** | Seluruh gen (genom) | Urutan DNA, varian genetik, GWAS |
| **Transkriptomik** | Seluruh molekul RNA (transkriptom) | Ekspresi mRNA, RNA non-coding, alternative splicing |
| **Proteomik** | Seluruh protein (proteom) | Kelimpahan, struktur, modifikasi, dan interaksi protein |
| **Metabolomik** | Molekul kecil (metabolom) yang terlibat dalam metabolisme | Profil metabolit, lipidomik, jalur metabolik |
| **Fen omik** | Keseluruhan karakteristik yang dapat diamati (fenotipe) | Ciri klinis, parameter fisiologis, pencitraan, perilaku |

Omics berbeda dari pendekatan tradisional yang berfokus pada satu gen atau satu molekul. Pendekatan omics mengkaji keseluruhan kelompok molekul dan interaksinya. **Multi-omics** menggabungkan beberapa lapisan data agar jejaring dan jalur biologis dapat dipahami secara lebih menyeluruh.

### Alur Analisis Multi-Omics

1. **Pengumpulan sampel dan data**: darah, urine, jaringan, data klinis, gaya hidup, atau sampel biologis lain.
2. **Pembuatan data omics**: misalnya sequencing, RNA-seq, microarray, dan spektrometri massa.
3. **Pemrosesan data**: kendali mutu (*quality control*), normalisasi, ekstraksi fitur.
4. **Analisis perbedaan**: mencari gen, protein, atau metabolit yang berbeda secara bermakna.
5. **Integrasi multi-omics dan analisis jalur**: mengaitkan fitur dengan jalur biologis dan jejaring.
6. **Pemodelan prediktif**: pembelajaran mesin (*machine learning*) dapat membangun dan memvalidasi tanda tangan biomarker.
7. **Validasi dan penerapan**: biomarker atau target memerlukan validasi biologis dan klinis sebelum digunakan.

Fungsi bioinformatika meliputi penyimpanan dan pengambilan data skala besar, analisis statistik, pemodelan, visualisasi jejaring biologis, serta pembelajaran mesin untuk memprediksi risiko, mengelompokkan subtipe, dan mendukung kedokteran presisi.

### Contoh Alur Biomarker Diabetes Tipe 2

Bioinformatika dapat mengintegrasikan data genomik, transkriptomik, proteomik, dan metabolomik untuk mengenali biomarker diagnosis dan prognosis, memprediksi keparahan penyakit, memahami mekanisme metabolik, serta merancang penanganan personal. Contoh ilustrasi pada materi menggunakan tanda tangan metabolit darah yang meningkat pada individu yang kelak mengalami penyakit untuk membantu prediksi risiko sebelum gejala klinis muncul.

Biomarker dapat diuji sebagai penanda diagnostik atau prediktif. Contoh kurva ROC pada slide menunjukkan AUC **0,88**, **0,82**, dan **0,79** untuk tiga kandidat berbeda; angka tersebut merupakan ilustrasi analisis, bukan nilai universal.

### Kegunaan Multi-Omics dalam Penyakit Metabolik

- Menemukan biomarker diagnosis, prognosis, serta respons terapi.
- Memperkirakan risiko, progresi, dan tingkat keparahan penyakit.
- Mengungkap mekanisme dan jalur molekuler.
- Mengelompokkan pasien dan menemukan target terapi.
- Mendukung pencegahan dini, intervensi gaya hidup, terapi nutrisi, terapi terarah, dan prediksi respons obat.

### Tantangan, Etika, dan Validasi

- **Volume dan kompleksitas data**: dataset besar, berdimensi tinggi, beragam, serta sulit diintegrasikan; dibutuhkan infrastruktur dan alat analitik seperti AI/ML.
- **Validasi**: prediksi komputasi perlu diuji pada studi *in vitro/in vivo*, kohort independen, dan penelitian klinis. Reproduksibilitas, kegunaan klinis, dan efektivitas di dunia nyata perlu dinilai.
- **Privasi dan persetujuan**: lindungi data pribadi/genetik, peroleh persetujuan yang diinformasikan, dan gunakan data secara transparan.
- **Pembagian data dan keadilan**: dorong pembagian data yang bertanggung jawab dan akses yang setara; cegah diskriminasi genetik serta penyalahgunaan informasi.

## 3. Biomarker Penyakit Metabolik 🩸

### Pengertian dan Fungsi

**Biomarker** adalah indikator terukur dari keadaan atau kondisi biologis. Biomarker digunakan untuk menilai proses biologis normal, proses patogenik, atau respons terhadap intervensi terapeutik. Sampel dapat berasal dari darah, urine, saliva, atau jaringan lunak.

Biomarker membantu diagnosis, penilaian risiko, pemantauan progresi penyakit, prognosis, pengukuran respons terapi, dan kedokteran personal.

### Jenis dan Contoh Biomarker

- **Fisiologis**: tekanan darah, suhu tubuh.
- **Biokimia**: glukosa darah, LDL, trigliserida, asam urat, CRP.
- **Pencitraan**: temuan X-ray, misalnya kelainan paru atau perubahan tulang.
- **Genetik**: mutasi, misalnya pada gen *PIK3CA*.

Dalam konteks metabolik, contoh penanda yang dibahas mencakup:

- **Glukosa darah**: diagnosis dan pemantauan kontrol glikemik.
- **HbA1c**: diagnosis dan pemantauan kontrol glikemik.
- **Profil lipid** (kolesterol, LDL, trigliserida): penilaian risiko kardiovaskular dan progresi penyakit.
- **Asam urat**: hiperurisemia dan gout.
- **Troponin**: prognosis penyakit kardiovaskular akut.

### Biomarker Dini dan Komplikasi Diabetes

Perubahan biomarker dapat muncul pada tahap subklinis, sebelum penyakit tampak secara klinis. Sampel darah, urine, atau jaringan adiposa dapat menunjukkan perubahan ekspresi gen, protein yang tidak teratur, tanda tangan metabolit yang khas, inflamasi derajat rendah, dan resistensi insulin.

Contoh yang dibahas:

- **Diabetes tipe 1 (T1D)**: miRNA sirkulasi tertentu dapat membedakan subkelompok T1D onset baru. Peningkatan DNA insulin yang terdemetilasi dalam darah memberi sinyal kematian sel beta dan dapat terlihat sebelum hiperglikemia.
- **Prediabetes/T2D**: peningkatan asam amino rantai cabang (**BCAA**: leucine, isoleucine, valine) dan beberapa asam amino aromatik berhubungan dengan risiko T2D lebih tinggi. Kadar glycine yang lebih rendah berhubungan dengan prediabetes.
- Panel gabungan **IL-1RA, IGFBP-2, sE-selectin, adiponectin, HDL cholesterol, dan decorin** menunjukkan potensi untuk meningkatkan prediksi T2D.
- **COL1A1** sedang diteliti sebagai biomarker dan target terapi potensial pada T2D.
- **Pentraxin-3 (PTX3)**: kadar serum yang meningkat berhubungan dengan perkembangan dan keparahan retinopati diabetik; mencerminkan inflamasi vaskular, disfungsi endotel, dan neovaskularisasi retina.
- **Alpha-1 microglobulin (A1M)** dalam urine dapat menjadi indikator awal cedera tubulus pada pasien T2D. Kadarnya dapat meningkat sebelum albuminuria bermakna atau penurunan eGFR.
- Biomarker untuk komplikasi kardiovaskular dan NAFLD/MAFLD mencakup adipokine (adiponectin, leptin), penanda inflamasi (IL-1RA, CRP), metabolit asam amino dan lipid, serta penanda genetik/fibrosis seperti COL1A1.

💡 **Tips menghafal biomarker komplikasi:** *PTX3 → retina; A1M → tubulus ginjal.*

### Bioinformatika untuk Menemukan Jalur dan Target

Analisis multi-omics dapat mengidentifikasi fitur yang berbeda, memetakan fitur ke basis data jalur seperti **KEGG** dan **Reactome**, lalu menjalankan analisis pengayaan dan membangun jejaring interaksi gen/protein. Perangkat seperti **Cytoscape** dan **STRING** dapat membantu mengidentifikasi modul serta gen/protein hub.

Pada sindrom metabolik, integrasi multi-omics dapat menunjukkan gangguan jalur sinyal insulin dan mengidentifikasi molekul kunci, misalnya **IRS1, PI3K, AKT, dan GLUT4**. Temuan jalur serta jejaring dapat membantu menemukan biomarker dan target terapi untuk deteksi dan intervensi dini.

Skrining *in silico* dan pemodelan molekuler juga dapat membantu memprioritaskan senyawa obat berdasarkan interaksi dengan target seperti PI3K, AKT, atau PPARγ. Kandidat komputasi tetap memerlukan validasi eksperimental dan klinis.

## 4. Metabolomik dan Nutrisi Presisi 🥗

### Apa yang Diukur Metabolomik?

**Metabolomik** mengukur profil molekul kecil atau metabolit dalam sel, jaringan, atau cairan tubuh. Profil ini dapat menggambarkan hubungan metabolisme dengan kondisi kesehatan serta membantu menilai dampak diet terhadap metabolisme.

Gen mengode mRNA, mRNA mengode protein, dan protein bersama faktor lingkungan—misalnya diet—berkontribusi pada kumpulan metabolit. Metabolit juga dapat mengatur ekspresi gen, aktivitas enzim, dan fungsi protein. Karena itu, metabolomik memberi informasi tentang fenotipe metabolik yang dipengaruhi oleh gen dan lingkungan.

### Analisis dan Spektrometri Massa

- Analisis metabolit dapat bersifat **targeted/kuantitatif** untuk kelompok yang sudah ditentukan atau **untargeted/profiling** untuk melihat pola yang lebih luas.
- Spektrometri massa (MS) digunakan dalam analisis metabolomik dan proteomik, skrining bayi baru lahir, endokrinologi, dan toksikologi.
- Platform LC-MS/GC-MS dapat mengukur berbagai kelas molekul, antara lain asam amino, asam lemak, acylcarnitine, vitamin, hormon, dan asam organik.
- Panel asam amino dan acylcarnitine dapat membantu interpretasi lebih dari **50 penyakit** bawaan metabolisme serta status nutrisi. Salah satu contoh mengukur **19 asam amino** langsung dari serum atau dried blood spot tanpa derivatisasi.
- Leucine dan isoleucine memiliki sifat yang sangat mirip; contoh panel menunjukkan pemisahan kromatografi yang baik dapat membedakan keduanya.

### Metabolomik untuk Nutrisi Presisi

Metabolic profiling membantu menyusun rencana nutrisi personal berdasarkan metabolisme individu. Biomarker metabolomik dapat mencerminkan asupan zat gizi dan kesehatan metabolik, serta membantu mengenali pola makan dan respons terhadap intervensi.

Contoh biomarker asupan:

1. **Glukosa dan HbA1c**: pemantauan asupan karbohidrat dan sensitivitas insulin.
2. **Polifenol**: mencerminkan konsumsi buah dan sayur serta perannya dalam pertahanan antioksidan.
3. **Asam lemak omega-3**: mengindikasikan konsumsi ikan atau minyak ikan dan kaitannya dengan inflamasi serta kesehatan kardiovaskular.
4. **Vitamin D**: biomarker paparan sinar matahari dan konsumsi makanan fortifikasi atau suplemen.

### Metabotyping dan Intervensi Personal

**Metabotyping** mengelompokkan individu dengan profil metabolik serupa agar intervensi dapat disesuaikan, misalnya menurut fenotipe resistensi insulin. Data multi-omics, mikrobiota, metabolomik, perilaku makan, aktivitas fisik, dan fenotipe mendukung penentuan nutrisi presisi.

Intervensi dapat mencakup pola makan dan pilihan makanan sehat, pengaturan asupan lemak, protein, folat, vitamin D, polifenol, serta makanan fungsional atau nutraceutical. Sasaran akhirnya adalah nutrien yang tepat, dosis yang tepat, waktu yang tepat, untuk individu yang tepat.

Contoh komponen pangan yang dibahas:

- **Cyanidin-3-O-glucoside** berpotensi memengaruhi parameter diabetes seperti glukosa, trigliserida, asam lemak bebas, dan gliserol. Mekanisme potensial mencakup penundaan absorpsi disakarida, pengurangan ROS mitokondria, penurunan stres ER dan kematian sel beta, serta peningkatan insulin/IGF2 dan aktivitas AMPK.
- **Asam lemak omega-3**: variasi genetik dapat memodulasi respons lipid melalui jalur biokimia, enzim, dan reseptor. Polimorfisme *FADS* berkontribusi terhadap konsentrasi PUFA.
- Respons suplementasi dapat bervariasi menurut genotipe. Contoh dalam uji yang dirangkum: varian *CD36*, *PPARG*, dan *NOS3* berhubungan dengan respons profil lipid terhadap omega-3; varian *MTHFR/MTRR* dengan efektivitas folat pada hiperhomosisteinemia; varian *VDR* atau *RXRA* dengan respons vitamin D.
- Pengaruh diet dapat berinteraksi dengan genotipe; contoh pada slide membahas perbedaan respons HDL terhadap asupan PUFA menurut genotipe *APOA1*, serta kehilangan massa lemak menurut genotipe *FTO* dan diet protein.

### Nutrisi Personal dan Penyakit Kardiovaskular

Obesitas dan penyakit kardiovaskular melibatkan interaksi kompleks faktor genetik dan lingkungan. Diet adalah faktor lingkungan yang dapat dimodifikasi. Pola makan yang dipersonalisasi dapat menargetkan profil lipid dan inflamasi; intervensi gizi dan aktivitas fisik pada contoh tabel berkaitan dengan perubahan beberapa indeks risiko kardiovaskular.

Faktor genetik dan contoh hubungannya dengan risiko kardiovaskular:

| Gen/varian yang disebut | Hubungan yang dibahas |
|---|---|
| *ANRIL* | Risiko infark miokard |
| *SORT1* | Kadar kolesterol plasma |
| *APOA5* | Kadar trigliserida plasma |
| *FTO* | BMI, risiko T2D, dan infark miokard |
| *TCF7L2* | Risiko T2D |
| *APOE* | Kadar kolesterol plasma |
| *MC4R* | Nilai BMI |
| *CYP1A2* | Metabolisme/konsumsi kafein; contoh interaksi genotipe dan risiko infark miokard menurut asupan kopi |

### Mikrobioma dan Nutrisi Presisi

Integrasi data klinis, diet, genomik, transkriptomik, metagenomik, metabolomik, mikrobioma, obat, dan gaya hidup dapat digunakan untuk memprediksi respons terhadap intervensi nutrisi. Profil mikrobioma mencakup komposisi, diversitas, kelimpahan, fungsi, jalur metabolik, serta metabolit kunci seperti SCFA, TMAO, dan asam empedu.

Strategi dapat mencakup modifikasi diet (makronutrien, serat, polifenol, makanan utuh), prebiotik/probiotik/sinbiotik, serta postbiotik dan metabolit bioaktif. Hasil yang dituju meliputi integritas sawar usus, kesehatan metabolik, inflamasi sistemik, regulasi imun, dan luaran klinis.

Contoh riset menggunakan data mikrobioma untuk memprediksi respons glikemik setelah makan. Model *machine learning* yang memasukkan data mikrobioma dilaporkan lebih akurat daripada model tanpa data tersebut; intervensi berbasis algoritma diet personal menunjukkan potensi memperbaiki kontrol glikemik dibanding panduan standar. Implementasi klinis memerlukan validasi lintas populasi, standardisasi laboratorium, model yang dapat ditafsirkan, dan integrasi faktor klinis, diet, metabolik, genetik, serta gaya hidup.

## 5. Genetika Obesitas dan Diabetes Tipe 2 🧪

### Obesitas: Monogenik dan Poligenik

- **Obesitas monogenik**: disebabkan mutasi pada satu gen; jarang, dapat menimbulkan obesitas berat dan onset dini.
- **Obesitas poligenik**: melibatkan banyak varian gen, masing-masing dengan efek kecil yang terakumulasi; lebih umum.
- Materi menyebut obesitas monogenik mencakup kurang dari **5%** kasus dan poligenik lebih dari **95%**.
- Predisposisi genetik dapat diperkuat oleh diet, aktivitas fisik, tidur, dan mikrobioma usus.

Contoh gen terkait obesitas:

- *FTO*: berkaitan dengan asupan makanan, adipositas, dan risiko T2D. SNP pada intron pertama *FTO* dapat meningkatkan asupan makanan tanpa meningkatkan pengeluaran energi; hubungan dengan T2D dijelaskan melalui efek pada adipositas.
- *FABP2*: transport dan absorpsi asam lemak di usus.
- *IRS1*: sinyal insulin dan metabolisme glukosa.
- *MC4R* dan *POMC*: regulasi nafsu makan dan homeostasis energi.
- *ADRB3*, *UCP*, *PLIN*, *ADIPOQ* dan gen lain: metabolisme lipid, pengeluaran energi, adipogenesis, atau resistensi insulin.

### Mekanisme Obesitas Menuju T2D

Obesitas atau resistensi insulin dapat meningkatkan kebutuhan fungsi dan pertumbuhan sel beta pankreas. Kompensasinya dapat berupa hiperinsulinemia, sehingga toleransi glukosa awalnya tetap normal. Pada individu yang rentan, disfungsi atau apoptosis sel beta menyebabkan toleransi glukosa terganggu dan kemudian T2D.

Faktor lingkungan yang disebut termasuk diet tinggi lemak/kalori dan kurang aktivitas fisik. Faktor gen yang berhubungan dengan resistensi insulin atau obesitas mencakup *LEP*, reseptor leptin, *POMC*, *MC4R*, *KCNJ11*, *TCF7L2*, reseptor insulin, dan *PPARγ*. Disfungsi sel beta melibatkan gen seperti *HNF1A* dan *HNF4A*.

### Diabetes Monogenik dan Poligenik

Spektrum diabetes mencakup fenotipe monogenik hingga T2D poligenik. Diabetes monogenik melibatkan mutasi satu gen dengan penetransi tinggi, misalnya gen yang berhubungan dengan MODY atau diabetes neonatal. T2D dewasa umumnya memiliki latar poligenik, dengan banyak varian yang memodulasi risiko.

### GWAS (Genome-Wide Association Studies)

GWAS memeriksa banyak SNP umum pada individu untuk mengetahui apakah suatu varian berasosiasi dengan sifat atau penyakit. Studi biasanya membandingkan DNA dua kelompok: **kasus** dan **kontrol**. Frekuensi alel tiap SNP dibandingkan secara statistik, misalnya dengan uji chi-square.

Hasil GWAS T2D telah menunjukkan ratusan ribu penanda dan banyak lokus risiko. Contoh gen yang sering dibahas: *TCF7L2, SLC30A8, HHEX, CDKAL1, CDKN2A/B, IGF2BP2, FTO, KCNQ1,* dan *MTNR1B*.

Sebagian besar SNP risiko T2D memengaruhi fungsi sel beta, seperti sekresi insulin terstimulasi glukosa, sensitivitas atau sekresi incretin, konversi proinsulin, dan sekresi insulin. Resistensi insulin lebih banyak dipengaruhi faktor lingkungan. SNP risiko dapat bertindak secara aditif dan, dalam materi, dikaitkan dengan peningkatan risiko hingga **4 kali lipat**.

Walaupun demikian, kombinasi gen tersebut belum memberi prediksi penyakit yang jauh lebih baik dibanding faktor risiko klinis seperti BMI, usia, jenis kelamin, riwayat keluarga diabetes, glukosa puasa, tekanan darah, dan trigliserida; faktor tersebut juga belum menjelaskan seluruh heritabilitas T2D.

### Gen, Gaya Hidup, dan Terapi

Mengetahui genotipe seseorang yang berisiko dapat membantu menawarkan intervensi gaya hidup yang disesuaikan untuk mencegah atau memperlambat onset T2D. Interaksi antara gen risiko dengan diet (nutrigenomik) dan olahraga (fisiogenomik) dapat dipelajari. Intervensi perilaku dapat mengurangi atau bahkan menghapus risiko diabetes yang terkait dengan varian tertentu; aktivitas fisik juga dilaporkan menurunkan risiko pada pembawa alel risiko *PPARG*.

Farmakogenomik berpotensi membantu memilih obat yang lebih sesuai dan mengurangi penggunaan obat yang tidak efektif pada genotipe tertentu, sehingga efek samping yang tidak perlu dapat dihindari.

## 6. Ringkasan Hafalan Penting 🧠

### Angka yang Perlu Diingat

- **3 miliar**: kira-kira jumlah basa DNA manusia.
- **>99,9%**: bagian basa DNA yang sama pada semua orang.
- **>80%**: variasi genetik manusia yang diwakili SNP.
- **1%**: ambang frekuensi populasi untuk varian umum.
- **<5% vs >95%**: obesitas monogenik vs poligenik dalam pembagian yang ditampilkan.
- **Hingga 4 kali lipat**: peningkatan risiko T2D yang dapat dikaitkan dengan SNP risiko secara aditif pada contoh materi.
- **19 asam amino**: dapat diukur langsung dari serum/dried blood spot tanpa derivatisasi pada contoh panel.
- **>50 penyakit**: dapat dibantu interpretasinya oleh panel asam amino dan acylcarnitine pada contoh yang dibahas.

### Pasangan Konsep

- **Genomik = DNA/gen**; **transkriptomik = RNA/ekspresi gen**; **proteomik = protein**; **metabolomik = metabolit**; **fenomik = ciri yang teramati**.
- **Nutrigenetika**: gen → respons terhadap diet. **Nutrigenomika**: nutrisi → ekspresi gen.
- **Monogenik**: satu gen, efek besar, jarang. **Poligenik**: banyak varian, efek kecil yang terakumulasi, umum.
- **GWAS**: membandingkan frekuensi SNP antara kasus dan kontrol.
- **PTX3**: retinopati diabetik. **A1M**: cedera tubulus ginjal.
- **BCAA**: leucine, isoleucine, valine; kadar tinggi berkaitan dengan risiko T2D lebih tinggi.
- **Multi-omics**: gabungkan lapisan data untuk menemukan pola, jalur, biomarker, dan target terapi.

### Tips Menghafal

- Urutan biologis sederhana: **DNA → RNA → protein → metabolit → fenotipe**.
- Ingat pasangan nutrisi dengan kalimat: **“Gen mengubah respons, nutrisi mengubah ekspresi.”**
- Untuk alur bioinformatika: **kumpulkan → bersihkan → bandingkan → integrasikan → modelkan → validasi**.
- Untuk biomarker komplikasi: **P**TX3 = **P**englihatan/retina; **A1M** = **A**lat ginjal (tubulus).
- Ingat penyebab T2D sebagai gabungan **gen + lingkungan + gaya hidup**; gen memberi kerentanan, sementara intervensi diet dan aktivitas fisik dapat mengubah luaran.
