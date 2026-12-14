# Model Probabilistik Overfill Tangki Timbun BBM pada Operasi Manual

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/overfill-tbbm-montecarlo/blob/main/Overfill_TBBM_Monte_Carlo.ipynb)

**Tugas Pengganti UAS — Pemodelan Berbasis Python di Google Colab**
Cetra Palupi Rengganis · Magister Manajemen Keselamatan Proses · Universitas Indonesia

Model **first-principle** (kurva pompa–sistem + neraca massa tangki) yang dikopel dengan **simulasi Monte Carlo keandalan operator** untuk menghitung probabilitas *overfill* tangki timbun di Terminal BBM yang dioperasikan secara manual (API STD 2350 Kategori 0: tanpa ATG, tanpa alarm level).

---

## Daftar Isi
1. [Latar Belakang](#1-latar-belakang)
2. [Pendekatan Pemodelan](#2-pendekatan-pemodelan)
3. [Cara Menjalankan](#3-cara-menjalankan)
4. [Struktur Repositori](#4-struktur-repositori)
5. [Parameter Input](#5-parameter-input)
6. [Hasil Utama](#6-hasil-utama)
7. [Keterbatasan & Pengembangan](#7-keterbatasan--pengembangan)
8. [Referensi](#8-referensi)

---

## 1. Latar Belakang
*Overfill* tangki penyimpanan BBM dapat berkembang menjadi awan uap mudah terbakar dan ledakan besar, seperti pada insiden Buncefield (2005). API STD 2350 edisi ke-5 menetapkan *Levels of Concern* (CH, HH, MW) dan memperkenalkan **Kategori 0**, yaitu tangki yang dipantau hanya dengan pengukuran manual. Pada kondisi ini, satu-satunya *barrier* pencegah *overfill* adalah operator (*human barrier*), sehingga keandalannya perlu dikuantifikasi.

**Pertanyaan pemodelan:**
- Berapa probabilitas *overfill* per penerimaan produk dan frekuensinya per tahun?
- Kesalahan manusia mana yang paling dominan?
- Seberapa besar penurunan risiko bila ditambah perbaikan prosedural atau *barrier* teknis?

## 2. Pendekatan Pemodelan

```
 [Fisika]   pompa ──Q(h)──► tangki : A·dh/dt = Q(h)            (deterministik)
                                     ▲
 [Manusia]  dipping tiap Δt ──► keputusan stop ──► aksi stop    (probabilistik, HEP)
                                     ▼
 [Monte Carlo]  200.000 penerimaan ──► P(level puncak > CH)
```

| Komponen | Persamaan / metode |
|---|---|
| Titik operasi pompa–sistem | $H_0 - aQ^2 = \Delta z + h + KQ^2 \Rightarrow Q(h)=\sqrt{(C-h)/R}$ |
| Neraca massa tangki | $A\,dh/dt = Q(h)$ dengan solusi analitik $h(t) = C - \left(\sqrt{C-h_0} - t/(2A\sqrt{R})\right)^2$ |
| Verifikasi | Solusi analitik dibandingkan dengan `scipy.integrate.solve_ivp` (DOP853); galat < 1e-13 m |
| Keandalan manusia | HEP = NHEP × ΠPSF (struktur SPAR-H yang menjadi dasar Petro-HRA), 3 HFE: salah hitung *ullage*, *dipping* terlewat, aksi stop gagal |
| Perilaku operator | Penjadwalan *dipping* adaptif (10–60 menit), keterlambatan acak, waktu aksi lognormal |
| Ketidakpastian | Level awal, head pompa, resistansi pipa, galat baca *dip*, waktu aksi |
| Statistik | Probabilitas dengan selang kepercayaan 95 % Wilson; sensitivitas korelasi Spearman; *common random numbers* antar skenario |

Simulator ditulis **tervektorisasi dengan NumPy** (tanpa *loop* per sampel): 200.000 penerimaan selesai dalam < 1 detik.

## 3. Cara Menjalankan

**Google Colab (disarankan)**
1. Klik tombol **Open in Colab** di atas.
2. Pilih menu **Runtime → Run all**.
3. Seluruh notebook selesai dalam ±10 detik. Hasil tersimpan di folder `outputs/` (lihat panel *Files* di kiri Colab).

Tidak perlu mengunggah file apa pun dan tidak perlu `pip install`: semua pustaka (`numpy`, `scipy`, `pandas`, `matplotlib`) sudah tersedia di Colab.

**Lokal (opsional)**
```bash
git clone https://github.com/USERNAME/overfill-tbbm-montecarlo.git
cd overfill-tbbm-montecarlo
pip install -r requirements.txt
jupyter notebook Overfill_TBBM_Monte_Carlo.ipynb
```

**Reproducibility:** seluruh bilangan acak memakai `numpy.random.default_rng(SEED)` dengan `SEED = 2026`, sehingga hasil identik setiap kali dijalankan.

## 4. Struktur Repositori

```
overfill-tbbm-montecarlo/
├── Overfill_TBBM_Monte_Carlo.ipynb   # notebook utama (sudah berisi output)
├── README.md                         # dokumen ini
├── requirements.txt                  # daftar pustaka
├── LICENSE                           # lisensi MIT
├── data/
│   └── parameter_input.csv           # daftar parameter input kasus dasar
└── outputs/                          # dibuat ulang otomatis saat notebook dijalankan
    ├── 01_kurva_pompa_sistem.png
    ├── 02_verifikasi_analitik_numerik.png
    ├── 03_contoh_satu_penerimaan.png
    ├── 04_konvergensi.png
    ├── 05_histogram_level_puncak.png
    ├── 06_atribusi_penyebab.png
    ├── 07_sensitivitas_spearman.png
    ├── 08_perbandingan_skenario.png
    ├── parameter_input.csv
    ├── hep_per_profil.csv
    ├── atribusi_penyebab.csv
    ├── sensitivitas_spearman.csv
    ├── perbandingan_skenario.csv
    └── sampel_hasil_kasus_dasar.csv   # 5.000 sampel acak dari hasil Monte Carlo
```

## 5. Parameter Input

Parameter didefinisikan di **Bagian 2** notebook (kelas `Tangki`, `Pompa`, `Operasi`) dan didokumentasikan di [`data/parameter_input.csv`](data/parameter_input.csv). Ringkasan kasus dasar:

| Parameter | Nilai |
|---|---|
| Diameter tangki | 24 m (A = 452 m²) |
| CH / HH / MW | 13,50 / 13,10 / 12,80 m |
| Debit desain pompa | 900 m³/jam (turun ke ±790 m³/jam pada level CH) |
| Titik stop operator | MW − 0,40 m |
| Interval *dipping* | adaptif 10–60 menit, terlambat s.d. 50 % |
| Waktu aksi stop | lognormal, median 5 menit |
| HEP kasus dasar | salah rencana 0,01 · *dipping* terlewat 0,02 · aksi gagal 0,002 |
| Penerimaan per tahun | 50 per tangki |

> ⚠️ Semua nilai adalah **ilustratif** untuk keperluan akademik. Ganti dengan data lapangan dan hasil penilaian PSF sebelum dipakai untuk keputusan.

## 6. Hasil Utama

| Skenario | P(overfill) per penerimaan | 95 % CI | Frekuensi /tahun | Perubahan vs dasar |
|---|---|---|---|---|
| A. Kasus dasar (Kategori 0) | 9,3 × 10⁻³ | 8,9–9,7 × 10⁻³ | 0,46 | — |
| B. PSF buruk | 1,2 × 10⁻¹ | 1,21–1,24 × 10⁻¹ | 6,1 | 13 × lebih tinggi |
| C. PSF baik | 3,5 × 10⁻³ | 3,2–3,8 × 10⁻³ | 0,17 | −62 % |
| D. Verifikasi *ullage* oleh orang kedua | 3,8 × 10⁻³ | 3,5–4,1 × 10⁻³ | 0,19 | −59 % |
| E. + Alarm HH independen | 1,1 × 10⁻³ | 1,0–1,3 × 10⁻³ | 0,06 | −88 % |
| F. + Alarm HH terlalu dekat CH (13,40 m) | 7,3 × 10⁻³ | 6,9–7,7 × 10⁻³ | 0,37 | −21 % |

![Perbandingan skenario](outputs/08_perbandingan_skenario.png)

**Temuan:**
1. Pada operasi manual, **salah hitung *ullage*** menjadi penyebab dominan (±57 % kejadian *overfill*), disusul ***dipping* terlewat** (±30 %).
2. Kualitas faktor manusia sangat menentukan: kondisi PSF buruk menaikkan risiko ±13 kali.
3. Alarm HH independen memberi reduksi terbesar (−88 %), **tetapi hanya bila posisinya memberi waktu respons cukup**. HH yang hanya 100 mm di bawah CH (±3 menit waktu respons) kehilangan sebagian besar manfaatnya, sejalan dengan prinsip waktu respons API 2350.

| Distribusi level puncak | Kontribusi penyebab |
|---|---|
| ![](outputs/05_histogram_level_puncak.png) | ![](outputs/06_atribusi_penyebab.png) |

## 7. Keterbatasan & Pengembangan

**Keterbatasan**
- Parameter dan pengali PSF belum dikalibrasi dengan data lapangan.
- Kegagalan operator antar ronde dianggap independen (belum ada model *dependency*).
- Tidak memodelkan aliran keluar, *drain-in* pipa setelah valve ditutup, dan ekspansi termal.
- Analisis berhenti pada kejadian *overfill* dan volume luapan; konsekuensi (dispersi uap, kebakaran) tidak dimodelkan.

**Pengembangan**
- Kalibrasi PSF melalui tahap kualitatif Petro-HRA (analisis tugas, wawancara, observasi).
- Model ketergantungan THERP antar ronde *dipping*.
- Integrasi ke Bayesian Network (mis. GeNIe) untuk pembaruan risiko berbasis bukti.
- Kopling volume luapan ke model dispersi uap / *pool fire*.

## 8. Referensi
1. American Petroleum Institute. (2020). *API Standard 2350: Overfill Prevention for Storage Tanks in Petroleum Facilities* (5th ed.).
2. Bye, A., et al. (2017). *The Petro-HRA Guideline* (IFE/HR/F-2017/001). Institute for Energy Technology.
3. Gertman, D., Blackman, H., Marble, J., Byers, J., & Smith, C. (2005). *The SPAR-H Human Reliability Analysis Method* (NUREG/CR-6883). U.S. NRC.
4. Whaley, A. M., Kelly, D. L., Boring, R. L., & Galyean, W. J. (2011). *SPAR-H Step-by-Step Guidance* (INL/EXT-10-18533). Idaho National Laboratory.
5. Process Safety Leadership Group. (2009). *Safety and Environmental Standards for Fuel Storage Sites — Final Report*. HSE UK.
6. CCPS. (2001). *Layer of Protection Analysis: Simplified Process Risk Assessment*. AIChE.
7. Karassik, I. J., Messina, J. P., Cooper, P., & Heald, C. C. (2008). *Pump Handbook* (4th ed.). McGraw-Hill.
8. Rubinstein, R. Y., & Kroese, D. P. (2016). *Simulation and the Monte Carlo Method* (3rd ed.). Wiley.
9. Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. *JASA*, 22(158), 209–212.
10. Virtanen, P., et al. (2020). SciPy 1.0. *Nature Methods*, 17, 261–272.
11. Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.

---
*Lisensi: MIT — lihat [LICENSE](LICENSE).*
