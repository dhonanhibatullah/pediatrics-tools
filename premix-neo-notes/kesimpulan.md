# Dokumentasi Utama Proyek Kalkulator Premix Neonatus

Dokumen ini berfungsi sebagai sumber kebenaran tunggal (*Single Source of Truth*) untuk pengembangan alat bantu hitung dosis parenteral neonatus menggunakan Excel. Seluruh parameter dan logika perhitungan di bawah ini didasarkan pada instruksi klinis spesifik dari Dr. [Nama Dokter] dan standar neonatologi yang dilampirkan.

---

## 1. Tujuan Proyek
Membangun sistem perhitungan otomatis di Microsoft Excel yang akurat untuk menentukan komposisi cairan intravena (Premix) pada bayi baru lahir (neonatus), dengan mempertimbangkan asupan oral, kebutuhan nutrisi parenteral (protein/lipid), dan keseimbangan elektrolit.

---

## 2. Parameter Input (Variabel Bebas)
Input yang harus disediakan oleh pengguna dalam Excel:
- **Identitas:** Nama Bayi & Nomor RM.
- **Data Klinis Dasar:**
    - Berat Badan (kg).
    - Usia (dalam hari).
    - Status Kelahiran: `BBLR` (Berat Bayi Lahir Rendah) atau `Aterm` (Cukup Bulan).
- **Asupan Cairan:**
    - Frekuensi Minum (misal: 8x sehari).
    - Volume per Minum (cc).
- **Kebutuhan Nutrisi (Opsional/DPJP):**
    - Target Protein (gram/kgBB/hari).
    - Target Lipid (gram/kgBB/hari).
- **Sediaan Cairan:** Persentase Dextrose yang digunakan (Standar: D10%).

---

## 3. Tabel Referensi Kebutuhan Cairan (TKR)
Berdasarkan tabel standar `kebutuhan_cairan_pada_neonatus.jpeg`, volume total cairan (cc/kgBB/hari) ditentukan oleh usia dan berat lahir:

| Usia (Hari) | BBLR (cc/kgBB) | Aterm (cc/kgBB) |
| :---------- | :------------- | :-------------- |
| 1           | 80             | 60              |
| 2           | 100            | 80              |
| 3           | 120            | 100             |
| 4           | 130            | 120             |
| 5           | 135            | 130             |
| 6           | 140            | 140             |
| 7           | 150            | 150             |
| 8           | 160            | 160             |
| 9           | 165            | 165             |
| 10          | 170            | 170             |
| 11          | 175            | 175             |
| 12          | 180            | 180             |
| 13          | 190            | 190             |
| 14          | 200            | 200             |
| > 14        | 200            | 200             |

*Catatan: Jika terjadi diare akut, gunakan referensi dehidrasi (Ringan-Sedang: 150 cc/kgBB; Berat: 190 cc/kgBB).*

---

## 4. Logika & Rumus Perhitungan

### A. Total Volume & Cairan Sisa (IVFD)
1. **Total Kebutuhan Cairan (TCC):** `BB * Volume Tabel Usia`
2. **Total Minum (Oral):** `Frekuensi * Volume per Minum`
3. **Total Cairan Parenteral (Sisa):** `TCC - Total Minum`

### B. Elektrolit & Makronutrien
| Komponen         | Target Dosis         | Sediaan Standard | Rumus Volume (ml)                 |
| :--------------- | :------------------- | :--------------- | :-------------------------------- |
| **Natrium (Na)** | 4 mmol/kgBB/hari     | NaCl 3% (NS 3%)  | `(4 * BB) * 0.5`                  |
| **Kalium (K)**   | 2 mmol/kgBB/hari     | KCl (7.46%)      | `(2 * BB) * 1`                    |
| **Kalsium (Ca)** | 5 ml/kgBB/hari       | Ca Gluconas 10%  | `5 * BB`                          |
| **Fosfat (P)**   | 0.8 - 1 ml/kgBB/hari | Sesuai sediaan   | `1 * BB`                          |
| **Protein**      | 1.5 - 4 g/kgBB/hari  | Amino Steril     | `(Target * BB) / (Konsentrasi %)` |

### C. Komposisi Dextrose (Sisa Cairan)
Volume Dextrose (D10%) adalah sisa dari cairan parenteral setelah dikurangi volume elektrolit dan protein/lipid:
`Volume D10% = Total Cairan Parenteral - (Vol Na + Vol K + Vol Ca + Vol P + Vol Protein)`

### D. Glucose Infusion Rate (GIR) & Dextrose Rate
Parameter ini penting untuk memantau asupan gula bayi agar tidak terjadi hipo/hiperglikemia.

1. **Dextrose Rate (%)**:
   `Dextrose Rate = (Volume Dextrose * Persentase Sediaan) / Total Cairan Parenteral`
   *Contoh: Jika menggunakan D10% sebanyak 123cc dalam total parenteral 150cc, maka (123 * 10) / 150 = 8.2%*

2. **Glucose Infusion Rate (GIR)** (mg/kgBB/menit):
   `GIR = (0.167 * Dextrose Rate * Kecepatan Infus (ml/jam)) / BB`
   *Dimana Kecepatan Infus = Total Cairan Parenteral / 24 jam.*

---

## 5. Standar Penulisan Output (Labeling)
Output yang dihasilkan Excel harus mengikuti format medis standar agar mudah dibaca oleh perawat:

**Format:**
`[Jenis Dextrose] [Volume] cc + NS 3% [Volume] cc + Ca Gluconas [Volume] cc + KCl [Volume] cc (Dx [Rate]% GIR [Value])`

---

## 6. Jadwal Eskalasi (Peningkatan Bertahap)
Berdasarkan `jenis_cairan_ivfd.jpeg`:
- **Hari 1:** Fokus pada Dextrose (GIR 6-8) & Ca Gluconas.
- **Hari 3:** Mulai penambahan Natrium dan Kalium (setelah ada diuresis).
- **Protein/Lipid:** Mulai 1-1.5 g/kgBB/hari pada 24 jam pertama, dinaikkan bertahap 0.5-1 g/hari hingga batas maksimal.

---

*Terakhir Diperbarui: 31 Mei 2026*
