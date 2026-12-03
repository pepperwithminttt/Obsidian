# Pengantar Data Biologis

Dalam bioinformatika, **data biologis** adalah **berbagai jenis data yang berasal dari sistem biologis dan digunakan untuk memahami struktur, fungsi, evolusi, atau interaksinya**. Bioinformatika menerapkan metode komputasi untuk menganalisis dan menafsirkan data tersebut.

Untuk mulai belajar bioinformatika klinis, tidak perlu menguasai setiap basis data. Yang penting adalah memahami pertanyaan klinis atau penelitian dan memilih sumber yang tepat. 🔎

# Jenis Data Genomik 🧬

**Data genomik** adalah informasi **urutan DNA lengkap** suatu organisme, mencakup **gen, elemen regulator, dan wilayah non-coding**.

- ***Whole Genome Sequence (WGS)***: seluruh rangkaian DNA organisme. Genom manusia memiliki sekitar **3,2 miliar basa**.
- ***Exome Sequence (WES)***: hanya wilayah **pengkode**, yaitu **ekson**. Contoh penggunaan: pemeriksaan ekson untuk penyakit langka.
- ***Single Nucleotide Polymorphisms (SNPs)* dan varian**: polimorfisme nukleotida tunggal atau varian struktural. Contoh: rsID di dbSNP.
- **Anotasi genomik:** fitur yang diberi label pada genom, seperti awal/akhir gen, promoter, dan intron.


> [!NOTE] Keterangan💡
> - **Polimorfisme nukleotida tunggal (SNP)** adalah perbedaan pada satu “huruf” DNA di posisi tertentu antarindividu. DNA tersusun dari huruf A, C, G, dan T. Misalnya, pada satu posisi sebagian orang memiliki **C**, sementara yang lain memiliki **T**. Istilah _polimorfisme_ biasanya dipakai untuk variasi yang cukup umum di populasi.
> - **Varian** adalah istilah umum untuk perbedaan urutan DNA. Perubahannya bisa satu huruf, beberapa huruf, atau bagian DNA yang lebih besar. Jadi, SNP adalah salah satu jenis varian.
> - **rsID** adalah nomor pengenal untuk suatu lokasi atau varian genetik dalam basis data dbSNP. Contohnya, `rs9939609`.
> - **dbSNP** adalah basis data publik NCBI yang mengumpulkan informasi tentang variasi kecil pada DNA, termasuk SNP, beserta nomor rsID-nya.

## Basis Data DNA Genomik

Basis data DNA genomik **menyimpan dan mengatur data** pada tingkat DNA, dari penanda genetik kecil hingga fragmen genom besar. Data ini membantu mempelajari struktur gen, lokasi kromosom, dan variasi genetik antarorganisme.

| Tipe                                        | Makna                                                                 | Kegunaan                                                                                     | Disimpan di               |
| ------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------- |
| **STS (Sequence-Tagged Sites)**             | “*Landmark*” genomik berupa urutan yang diketahui, sekitar **500 bp** | Posisi peta diketahui; berguna untuk pemetaan dan studi linkage                              | Probe Database (NCBI)     |
| **GSS (Genome Survey Sequences)**           | Fragmen genomik **acak**                                              | Data genomik (bukan cDNA), termasuk ujung BAC/YAC, sekuens exon-trapped, dan fragmen Alu-PCR | GenBank **GSS** Division  |
| **HTGS (High-Throughput Genomic Sequence)** | Data genom awal atau belum selesai                                    | Dirilis cepat oleh pusat sekuensing (misalnya DDBJ, EMBL, GenBank) agar dapat segera diakses | GenBank **HTGS** Division |


> [!NOTE] Catatan💡
> - *Landmark* = Penanda.
> - **Bp** = pasangan basa (_base pairs_). Pasangan basa adalah dua “huruf” DNA yang berpasangan: **A dengan T**, atau **C dengan G**.
> - Studi **linkage** adalah penelitian yang melacak gen atau penanda DNA yang diwariskan bersama karena letaknya berdekatan pada kromosom.
> - **cDNA** (_complementary DNA_) adalah DNA yang dibuat dari RNA, biasanya untuk mewakili gen yang sedang diekspresikan dan tidak mencakup intron.
> - **Ujung BAC/YAC** adalah bagian ujung DNA sisipan pada BAC atau YAC.
> - **BAC** (_bacterial artificial chromosome_) dan **YAC** (_yeast artificial chromosome_) adalah alat laboratorium untuk membawa, menyimpan, dan memperbanyak potongan DNA genomik dari organisme yang diteliti—misalnya fragmen DNA manusia yang berisi satu atau beberapa gen—di dalam sel bakteri (BAC) atau ragi (YAC).
> - **Sekuens exon-trapped** adalah potongan DNA yang diidentifikasi karena mengandung ekson. Disebut **exon-trapped** karena metode ini “menjebak” atau mengidentifikasi bagian DNA yang mengandung **ekson**. Fragmen DNA dimasukkan ke konstruksi uji; jika ada ekson, sel dapat memprosesnya menjadi RNA yang menunjukkan bahwa ekson tersebut ada.
> - **Fragmen Alu-PCR** adalah potongan DNA yang diperbanyak dengan PCR menggunakan urutan Alu sebagai penanda; Alu adalah elemen DNA berulang yang banyak ditemukan pada genom manusia.
> - **HTGS (High-Throughput Genomic Sequence)** adalah data genom yang dihasilkan melalui sekuensing berskala besar dan cepat (*high throughput*). Karena skalanya besar jadi proses sequencing-nya cenderung memakan waktu, oleh karena itu, data awalnya dirilis lebih cepat agar peneliti bisa mulai mengaksesnya sambil proses penyusunan genom dilanjutkan.

# Mengapa Populasi Penting?

Frekuensi alel dapat berbeda antar populasi. Basis data referensi masih didominasi data Eropa, sehingga varian yang umum pada orang Indonesia dapat tampak “langka” dan keliru disebut patogenik. Hasil [**VUS**]{**VUS** (_Variant of Uncertain Significance_) adalah varian DNA yang belum cukup bukti untuk dinilai sebagai penyebab penyakit atau sebagai varian yang tidak berbahaya. Artinya, dampaknya **belum diketahui**.} juga lebih sering muncul pada populasi yang kurang terwakili. Selalu periksa frekuensi alel pada populasi yang sesuai, misalnya di **gnomAD** atau **GenomeAsia**. 🌏

Contoh perbedaan populasi:

- Sekitar **13%** orang Asia Timur memiliki  alel **CYP2C19 *poor metabolizers***, sedangkan pada orang Eropa hanya sekitar **2%**.
- **HLA-B 15:02** umum di Asia Tenggara dan berkaitan dengan risiko **SJS/TEN akibat carbamazepine**; alel ini jarang pada orang Eropa.

## BGSi Indonesia

**Biomedical & Genome Science Initiative (BGSi)** adalah program genomik nasional Indonesia yang diluncurkan Kementerian Kesehatan pada **14 Agustus 2022**. Program ini melakukan *whole genome sequencing* pada genom manusia dan patogen.

Fokusnya meliputi kanker, penyakit infeksi, penyakit otak dan neurodegeneratif, gangguan metabolik, kelainan genetik, serta penuaan. Program ini memiliki hub di rumah sakit rujukan nasional, seperti RSCM, RS Sardjito, dan RS Kanker Dharmais, serta membangun referensi untuk pengobatan presisi Indonesia.

# Memilih Basis Data dan Mengakses Data

| Kebutuhan                         | Sumber yang sesuai                                                                                                                                                                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Genom umum dan gen                | **NCBI GenBank** — ncbi.nlm.nih.gov/nuccore                                                                                                                                                                                                             |
| Genom beranotasi                  | **Ensembl** — ensembl.org                                                                                                                                                                                                                               |
| Visualisasi genom                 | **[UCSC]{**UCSC** adalah singkatan dari **University of California, Santa Cruz**. **UCSC Genome Browser** adalah situs untuk melihat peta genom secara visual—misalnya lokasi gen, ekson, dan varian pada kromosom.} Genome Browser** — genome.ucsc.edu |
| Variasi genetik manusia           | **1000 Genomes Project** — internationalgenome.org                                                                                                                                                                                                      |
| Genom virus                       | **GISAID** — gisaid.org                                                                                                                                                                                                                                 |
| Varian klinis                     | **ClinVar**                                                                                                                                                                                                                                             |
| Farmakogenomik dan pedoman terapi | **PharmGKB**, **CPIC**                                                                                                                                                                                                                                  |
| Literatur                         | **PubMed**                                                                                                                                                                                                                                              |
| Uji klinis                        | **ClinicalTrials.gov**                                                                                                                                                                                                                                  |
| Penyakit genetik                  | **OMIM**, **GeneCards**, **DisGeNET**                                                                                                                                                                                                                   |
| Mikrobioma dan genom patogen      | **NCBI**, **KEGG**, **GISAID**                                                                                                                                                                                                                          |
| Varian dan SNP                    | **dbSNP**, **gnomAD**, **HGMD**                                                                                                                                                                                                                         |
| Protein                           | **UniProt**, **Protein Data Bank (PDB)**                                                                                                                                                                                                                |

#Ingat tabel di atas!

Pencarian data dapat dimulai dengan **nama gen** (misalnya BRCA1), **nomor accession** (misalnya NM_007294), atau **nama organisme** (misalnya *Homo sapiens*). Pilih format sesuai kebutuhan. Data dapat diunduh dan proses pencarian/unduh dapat diotomatisasi dengan **NCBI EDirect**, **Biopython (Python)**, atau **Bioconductor (R)**.

## Web-Based dan Command-Line Tools

| **Web-based tools (“point-and-click”)**                                  | **Command-line tools**                                                                                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Diakses lewat browser, tidak perlu coding atau Linux                     | Memerlukan Linux/Unix atau Terminal Mac                                                                 |
| Cocok untuk pemula dan **dataset kecil**; akses mudah, visualisasi cepat | Lebih fleksibel, reproduktif, dan scalable; penting untuk **dataset besar** seperti NGS dan multi-omics |
| Contoh: NCBI, Ensembl, UCSC Genome Browser, EBI                          | Mendukung scripting dan otomatisasi dengan Python, R, Bash. Contoh: BLAST+, GATK, Bioconductor, Bowtie  |

# Format File Genomik yang Umum Digunakan

| Format               | Isi                                            | Penggunaan umum                     |
| -------------------- | ---------------------------------------------- | ----------------------------------- |
| **FASTA (.fa)**      | Urutan saja (DNA atau protein)                 | BLAST, alignment                    |
| **GenBank (.gb)**    | Urutan + anotasi                               | Fitur gen, CDS, ekson               |
| **FASTQ (.fq)**      | Raw reads + skor kualitas (**Phred**)          | Keluaran langsung sequencer NGS     |
| **SAM / BAM / CRAM** | Reads yang disejajarkan dengan genom referensi | Variant calling; dilihat dengan IGV |
| **VCF (.vcf)**       | Varian: kromosom, posisi, REF, ALT, genotipe   | Laporan klinis, gnomAD, ClinVar     |
| **GFF / GTF**        | Koordinat gen, ekson, transkrip                | Anotasi genom                       |

#Ingat tabel di atas!

💡 **Periksa genome build saat membaca koordinat varian.** GRCh37 (hg19) dan GRCh38 (hg38) dapat memberi koordinat berbeda untuk varian yang sama. **T2T-CHM13 (2022)** adalah genom manusia pertama yang bebas celah.


> [!NOTE] Catatan💡
> - **CDS** (_coding sequence_) adalah bagian urutan DNA atau RNA yang berisi instruksi untuk membuat protein.
> - **Sequencer NGS** adalah alat yang membaca urutan DNA dalam jumlah besar secara cepat. NGS (_next-generation sequencing_) menghasilkan data urutan mentah yang biasanya disimpan dalam format **FASTQ**.
> - **FASTA** = nama format untuk menyimpan urutan DNA atau protein.
> - **FASTQ** = nama format untuk menyimpan urutan beserta skor kualitasnya.
> - **SAM** = _Sequence Alignment/Map_.
> - **BAM** = _Binary Alignment/Map_; versi biner SAM.
> - **CRAM** = format terkompresi untuk data alignment.
> - **VCF** = _Variant Call Format_.
> - **GFF** = _General Feature Format_.
> - **GTF** = _Gene Transfer Format_.

Alur sederhananya:

**FASTQ** = _raw reads_ (urutan DNA mentah + skor kualitas) → **BAM** = _aligned reads_ (reads yang sudah dicocokkan ke genom referensi) → **VCF** = varian yang terdeteksi → **Laporan** = varian yang sudah diberi anotasi dan diklasifikasikan.

![gh](https://raw.githubusercontent.com/pepperwithminttt/Obsidian/main/ImagesDump/SiklusHidup/1796319768000jyl55s.png)

# Membaca dan Menafsirkan Laporan Varian

Alur praktis untuk menafsirkan laporan genetik:

1. Baca gen dan notasi HGVS atau star allele.
2. Periksa frekuensi pada gnomAD dan populasi yang sesuai.
3. Klasifikasikan varian: periksa ClinVar, review stars, dan tier ACMG.
4. Cari pedoman yang relevan: CPIC, PharmGKB, atau NCCN.
5. Terapkan, dokumentasikan, dan komunikasikan hasil serta risikonya; lakukan konseling bila perlu.

## Contoh Farmakogenomik: CYP2C19 dan Clopidogrel

Clopidogrel adalah **prodrug** yang harus diaktifkan di hati oleh enzim **CYP2C19**. Pada metabolizer buruk (CYP2C19 *poor metabolizer*), jumlah clopidogrel yang diubah ke bentuk aktif kurang sehingga stent dapat mengalami pembekuan darah.

| Genotipe CYP2C19 | Fenotipe | Aktivasi clopidogrel | Rekomendasi |
|---|---|---|---|
| *1/*1 | Metabolizer normal | Normal | Dosis standar |
| *1/*2 | Metabolizer intermediate | Berkurang | Hindari; gunakan prasugrel atau ticagrelor |
| *2/*2 atau *2/*3 | Metabolizer buruk | Sangat rendah | Hindari clopidogrel; gunakan prasugrel atau ticagrelor |
| *1/*17 atau *17/*17 | Metabolizer cepat/ultracepat | Meningkat | Dosis standar |

Untuk memahami hasil, gunakan **PharmGKB** untuk ringkasan varian, efek fungsional, dan obat terkait; **CPIC** untuk pedoman farmakogenetik klinis yang dapat ditindaklanjuti; **ClinVar** untuk signifikansi klinis dan bukti; serta **Ensembl** untuk lokasi gen, alel, dan frekuensi populasi.

## Notasi HGVS: BRCA1 c.5266dupC (p.Gln1756Profs*74)

- **BRCA1:** simbol gen (HGNC).
- **c.5266dupC:** pada posisi 5266 DNA pengkode, satu basa C terduplikasi. Penomoran dimulai dari A pada kodon start ATG dalam transkrip referensi **NM_007294.4**.
- **p.Gln1756Profs*74:** perubahan protein yang diprediksi: glutamin pada posisi 1756 menjadi prolin, terjadi frameshift (fs), lalu kodon stop baru 74 kodon kemudian; hasilnya protein terpotong.
- Awalan lain: **g.** genomik, **m.** mitokondria, **r.** RNA, **n.** non-coding.
- Nama lama varian ini: **5382insC**. Farmakogen menggunakan star alleles seperti *1, *2, *17; lihat **PharmVar**.

## Klasifikasi Varian ACMG/AMP

Ada lima tier klasifikasi:

1. **Patogenik**
2. **Kemungkinan patogenik**
3. **Signifikansi tidak pasti (VUS)**
4. **Kemungkinan benign**
5. **Benign**

Varian patogenik/kemungkinan patogenik dapat memengaruhi tata laksana, skrining, dan cascade testing pada keluarga. Varian kemungkinan benign/benign diperlakukan sebagai varian normal. **VUS bukan hasil yang dapat langsung ditindaklanjuti**; evaluasi kembali kemudian.

Bukti klasifikasi meliputi frekuensi populasi (gnomAD), jenis varian (nonsense, frameshift, missense), prediksi komputasional, studi fungsional, segregasi dalam keluarga, dan kejadian de novo. Kata **“likely” berarti kepastian >90%**.

Review stars ClinVar:

- ★★★★ Pedoman praktik
- ★★★ Panel ahli
- ★★ Beberapa pengirim, tanpa konflik
- ★ atau tanpa bintang: satu pengirim atau hasil bertentangan

## Contoh Farmakogenomik: CYP2C19 dan Escitalopram

| Genotipe | Fenotipe | Respons escitalopram | Rekomendasi |
|---|---|---|---|
| *1/*1 | Metabolizer normal | Metabolisme normal | Dosis standar |
| *1/*2 atau *1/*3 | Metabolizer intermediate | Metabolisme lebih lambat | Mulai standar; titrasi lebih lambat |
| *2/*2 atau *2/*3 | Metabolizer buruk | Metabolisme sangat berkurang | Utamakan obat non-CYP2C19 atau dosis sekitar **50% lebih rendah** |
| *1/*17 | Metabolizer cepat | Metabolisme lebih cepat | Mulai standar; titrasi jika tidak ada respons |
| *17/*17 | Metabolizer ultracepat | Eliminasi sangat cepat | Utamakan obat non-CYP2C19 |

## Contoh DTC: APOE, FTO, dan MTHFR

Contoh hasil tes langsung ke konsumen (DTC): APOE ε3/ε4, FTO rs9939609 A/A, dan MTHFR C677T heterozigot (C/T).

| Gen | Fungsi dan relevansi |
|---|---|
| **APOE** | Mengkode apolipoprotein E yang membantu mengangkut lipid dalam darah dan otak. Alel ε4 berkaitan dengan risiko Alzheimer dan respons LDL yang lebih buruk terhadap lemak jenuh. |
| **FTO** | Gen fat mass and obesity-associated; memengaruhi regulasi nafsu makan. Genotipe A/A dapat meningkatkan risiko obesitas bila pola makan tinggi kalori. |
| **MTHFR** | Mengubah folat menjadi bentuk aktif (5-MTHF). C/T mengurangi aktivitas enzim secara ringan dan dapat memengaruhi kadar homosistein. |

| Hasil | Makna dan tindakan klinis |
|---|---|
| **APOE ε3/ε4** | Risiko Alzheimer sekitar **3×** dibanding ε3/ε3, tetapi bukan diagnosis; banyak pembawa alel tidak pernah mengalami demensia. Hasil hanya disampaikan dengan konseling genetik; tidak ada pemeriksaan prediktif rutin. Tata laksana LDL seperti biasa. |
| **FTO rs9939609 A/A** | Efek kecil: rata-rata berat badan sekitar **3 kg** lebih tinggi; efeknya berkurang dengan aktivitas fisik. Berikan saran gaya hidup seperti untuk pasien lain dengan BMI 28. |
| **MTHFR C677T C/T** | Sangat umum; efek minimal pada homosistein. ACMG tidak menganjurkan pemeriksaan MTHFR. Jangan mengubah folat atau tata laksana berdasarkan hasil ini. |

**LDL 160 mg/dL dan BMI 28 lebih dapat ditindaklanjuti daripada genotipe pasien.** Tes DTC bukan pemeriksaan klinis; konfirmasi di laboratorium terakreditasi sebelum mengambil tindakan dan diskusikan privasi data.

# Etika, Privasi, dan Tata Kelola Data

## Informed Consent

- Jelaskan tujuan, pembagian data, dan pengembalian hasil.
- Terangkan hak untuk menarik persetujuan serta perbedaan persetujuan luas dan spesifik.
- Rencanakan penanganan temuan insidental/sekunder (ACMG SF list).

## Privasi dan Identifikasi Ulang

- Genom bersifat unik dan juga berbagi informasi dengan kerabat.
- Data “anonim” masih dapat diidentifikasi kembali.
- Contoh yang dibahas: kebocoran data 23andMe (2023) dan penjualan data pelanggan dalam proses kebangkrutan (2025).

## Hukum dan Akses Data di Indonesia

- **UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (PDP):** data genetik dan kesehatan termasuk “data pribadi spesifik” sehingga perlindungannya lebih ketat.
- Persetujuan etik diperlukan; gunakan **MTA** untuk pengiriman sampel/data ke luar negeri.
- **Open access:** data agregat, misalnya ClinVar, gnomAD, dan 1000 Genomes.
- **Controlled access:** data tingkat individu, misalnya dbGaP dan EGA; memerlukan persetujuan Data Access Committee.
- Prinsip **FAIR:** Findable, Accessible, Interoperable, Reusable.

# Rangkuman untuk Dihafal 🧠

- **WGS** = seluruh genom; **WES** = ekson/wilayah pengkode saja.
- Genom manusia ≈ **3,2 miliar basa**; STS ≈ **500 bp**.
- **FASTQ** = raw reads + kualitas; **BAM** = reads yang disejajarkan; **VCF** = varian; **FASTA** = urutan saja; **GFF/GTF** = koordinat fitur genom.
- Selalu cocokkan **genome build**: GRCh37 (hg19) berbeda koordinat dari GRCh38 (hg38). T2T-CHM13 (2022) adalah genom pertama yang bebas celah.
- Populasi penting: sekitar **13%** populasi Asia Timur membawa HLA-B*15:02; alel CYP2C19 metabolizer buruk umum di Asia Tenggara. Periksa frekuensi pada populasi yang sesuai.
- Pada varian, ingat alur **Baca → Frekuensi → Klasifikasi → Pedoman → Tindakan & komunikasi**.
- **VUS bukan diagnosis dan bukan dasar tindakan klinis langsung.** “Likely” berarti **>90%** kepastian.
- Clopidogrel perlu diaktifkan oleh CYP2C19; metabolizer buruk (*2/*2 atau *2/*3) sebaiknya menghindari clopidogrel dan menggunakan prasugrel/ticagrelor sesuai pedoman.
- Pada escitalopram, CYP2C19 *2/*2 atau *2/*3: pertimbangkan obat non-CYP2C19 atau sekitar **50% dosis lebih rendah**.
- APOE ε3/ε4: sekitar **3×** risiko Alzheimer dibanding ε3/ε3, tetapi bukan diagnosis. FTO A/A: efek rata-rata sekitar **3 kg**. MTHFR C/T: jangan ubah tata laksana berdasarkan hasil saja.
- Di Indonesia, data genetik dan kesehatan adalah **data pribadi spesifik** menurut UU PDP No. **27/2022**.

## Tips Menghafal

- Urutan format: **“FASTA hanya huruf; FASTQ huruf + quality; BAM sudah dipetakan; VCF variasi.”**
- Alur interpretasi varian: **B-F-K-P-T** — **B**aca gen/HGVS, cek **F**rekuensi, **K**lasifikasikan, cari **P**edoman, lakukan **T**indakan dan komunikasi.
- Bedakan database dengan pertanyaannya: **ClinVar = signifikansi klinis; gnomAD = frekuensi populasi; CPIC = rekomendasi terapi; Ensembl = lokasi/struktur gen; PharmGKB = ringkasan farmakogenomik.**
- Untuk data populasi, ingat: **“frekuensi yang cocok, interpretasi yang tepat.”**
