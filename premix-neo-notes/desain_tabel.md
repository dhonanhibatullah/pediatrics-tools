# Desain Struktur Kolom Excel Premix Neo

Dokumen ini merancang nama-nama kolom untuk file `premix-neo.xlsx`. Formula akan ditambahkan setelah struktur kolom disepakati.

---

## 1. Sheet: Input
Sheet ini digunakan untuk memasukkan data klinis pasien dan target terapi harian.

| No   | Nama Kolom              | Keterangan                                       |
| :--- | :---------------------- | :----------------------------------------------- |
| 1    | No                      | Nomor urut                                       |
| 2    | Nama Bayi               | Identitas pasien                                 |
| 3    | Berat Badan (kg)        | Berat badan saat ini                             |
| 4    | Usia (Hari)             | Digunakan untuk menentukan TKR (Tabel Kebutuhan) |
| 5    | Klasifikasi             | Dropdown: [Aterm / BBLR]                         |
| 6    | Frekuensi Minum         | Jumlah pemberian minum per hari                  |
| 7    | Volume Minum (cc)       | Volume per satu kali pemberian minum             |
| 8    | Target Protein (g/kgBB) | Target harian (misal: 1.5 - 4)                   |
| 9    | Target Lipid (g/kgBB)   | Target harian (misal: 1 - 3.5)                   |
| 10   | Sediaan Dextrose (%)    | Standar: 10%                                     |

---

## 2. Sheet: Hasil (Output)
Data pada sheet ini dimulai pada **Baris 3**. Header berada di Baris 1 & 2.
Referensi di bawah mengasumsikan data baris pertama pasien berada di `Input!A2`.

| Cell    | Nama Kolom                | Formula (untuk Baris 3)                                                                                                                                                                                                                                            | Keterangan            |
| :------ | :------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------- |
| **A3**  | **No**                    | `=Input!A2`                                                                                                                                                                                                                                                        | Copy dari Input       |
| **B3**  | **Nama Bayi**             | `=Input!B2`                                                                                                                                                                                                                                                        | Copy dari Input       |
| **[A]** | **Volume Dasar**          |                                                                                                                                                                                                                                                                    |                       |
| **C3**  | Total Kebutuhan Cairan    | `=Input!$C2 * IF(Input!$E2="BBLR", IF(Input!$D2>=14, 200, CHOOSE(Input!$D2, 80, 100, 120, 130, 135, 140, 150, 160, 165, 170, 175, 180, 190, 200)), IF(Input!$D2>=14, 200, CHOOSE(Input!$D2, 60, 80, 100, 120, 130, 140, 150, 160, 165, 170, 175, 180, 190, 200)))` | Tabel TKR x BB        |
| **D3**  | Total Minum Oral          | `=Input!$F2 * Input!$G2`                                                                                                                                                                                                                                           | Freq * Vol            |
| **E3**  | Total IVFD (Parenteral)   | `=C3 - D3`                                                                                                                                                                                                                                                         | Cairan Sisa           |
| **F3**  | Kecepatan Infus (ml/jam)  | `=E3 / 24`                                                                                                                                                                                                                                                         | Untuk Syringe Pump    |
| **[B]** | **Volume Sediaan (ml)**   |                                                                                                                                                                                                                                                                    |                       |
| **G3**  | Natrium (NS 3%)           | `=(4 * Input!$C2) * 0.5`                                                                                                                                                                                                                                           | Target 4mmol/kg       |
| **H3**  | Kalium (KCl)              | `=(2 * Input!$C2) * 1`                                                                                                                                                                                                                                             | Target 2mmol/kg       |
| **I3**  | Kalsium (Ca Gluconas)     | `=5 * Input!$C2`                                                                                                                                                                                                                                                   | Target 5ml/kg         |
| **J3**  | Fosfat                    | `=1 * Input!$C2`                                                                                                                                                                                                                                                   | Target 1ml/kg         |
| **K3**  | Protein (Amino Steril 6%) | `=(Input!$H2 * Input!$C2) / 0.06`                                                                                                                                                                                                                                  | Konf: 6%              |
| **L3**  | Lipid (20%)               | `=(Input!$I2 * Input!$C2) / 0.2`                                                                                                                                                                                                                                   | Konf: 20%             |
| **M3**  | Sisa Dextrose             | `=E3 - SUM(G3:L3)`                                                                                                                                                                                                                                                 | Pengisi volume sisa   |
| **[C]** | **Keamanan & Labeling**   |                                                                                                                                                                                                                                                                    |                       |
| **N3**  | Dextrose Rate (%)         | `=(M3 * Input!$J2) / E3`                                                                                                                                                                                                                                           | Konsentrasi Campuran  |
| **O3** | GIR | `=(0.167 * N3 * F3) / Input!$C2` | Glucose Infusion Rate |
| **P3** | LABEL INSTRUKSI | `=IF(M3<=0, "VOLUME OVERLOAD/ERROR", "D" & Input!$J2 & "% " & ROUND(M3,1) & " cc + NS 3% " & ROUND(G3,1) & " cc + Ca Gluconas " & ROUND(I3,1) & " cc + KCl " & ROUND(H3,1) & " cc (Dx " & ROUND(N3,1) & "% GIR " & ROUND(O3,2) & ")")` | Teks Label Otomatis |
| **Q3** | STATUS | `=IF(E3<=0, "FULL ORAL", IF(M3<=0, "WARNING: ADITIF > TOTAL IVFD", "OK"))` | Deteksi Error Klinis |


---

## 3. Desain Versi Single Input
Versi ini didesain untuk fokus pada satu pasien dengan tampilan vertikal.

### A. Sheet: Input_Single
Data dimasukkan pada **Kolom B**.

| Baris | Nama Parameter | Sel Input | Keterangan |
| :--- | :--- | :--- | :--- |
| 1 | Berat Badan (kg) | **B1** | Masukkan angka |
| 2 | Usia (Hari) | **B2** | Masukkan angka |
| 3 | Klasifikasi | **B3** | Dropdown: [Aterm / BBLR] |
| 4 | Frekuensi Minum | **B4** | Kali per hari |
| 5 | Volume Minum (cc) | **B5** | cc per pemberian |
| 6 | Target Protein (g/kgBB) | **B6** | Standar: 1.5 |
| 7 | Target Lipid (g/kgBB) | **B7** | Standar: 1.0 |
| 8 | Sediaan Dextrose (%) | **B8** | Standar: 10 |

### B. Sheet: Hasil_Single
Hasil ditampilkan pada **Kolom C**.

| Baris | Nama Parameter (Output) | Formula (pada Sel C) |
| :--- | :--- | :--- |
| **[A]** | **Volume Dasar** | |
| 1 | Total Kebutuhan Cairan | `=Input_Single!B1 * IF(Input_Single!B3="BBLR", IF(Input_Single!B2>=14, 200, CHOOSE(Input_Single!B2, 80, 100, 120, 130, 135, 140, 150, 160, 165, 170, 175, 180, 190, 200)), IF(Input_Single!B2>=14, 200, CHOOSE(Input_Single!B2, 60, 80, 100, 120, 130, 140, 150, 160, 165, 170, 175, 180, 190, 200)))` |
| 2 | Total Minum Oral | `=Input_Single!B4 * Input_Single!B5` |
| 3 | Total IVFD (Parenteral) | `=C1 - C2` |
| 4 | Kecepatan Infus (ml/jam) | `=C3 / 24` |
| **[B]** | **Volume Sediaan (ml)** | |
| 5 | Natrium (NS 3%) | `=(4 * Input_Single!B1) * 0.5` |
| 6 | Kalium (KCl) | `=(2 * Input_Single!B1) * 1` |
| 7 | Kalsium (Ca Gluconas) | `=5 * Input_Single!B1` |
| 8 | Fosfat | `=1 * Input_Single!B1` |
| 9 | Protein (Amino Steril 6%) | `=(Input_Single!B6 * Input_Single!B1) / 0.06` |
| 10 | Lipid (20%) | `=(Input_Single!B7 * Input_Single!B1) / 0.2` |
| 11 | Sisa Dextrose | `=C3 - SUM(C5:C10)` |
| **[C]** | **Keamanan & Labeling** | |
| 12 | Dextrose Rate (%) | `=(C11 * Input_Single!B8) / C3` |
| 13 | GIR | `=(0.167 * C12 * C4) / Input_Single!B1` |
| 14 | LABEL INSTRUKSI | `=IF(C11<=0, "VOLUME OVERLOAD/ERROR", "D" & Input_Single!B8 & "% " & ROUND(C11,1) & " cc + NS 3% " & ROUND(C5,1) & " cc + Ca Gluconas " & ROUND(C7,1) & " cc + KCl " & ROUND(C6,1) & " cc (Dx " & ROUND(C12,1) & "% GIR " & ROUND(C13,2) & ")")` |
| 15 | STATUS | `=IF(C3<=0, "FULL ORAL", IF(C11<=0, "WARNING: ADITIF > TOTAL IVFD", "OK"))` |

*Catatan: Semua referensi sel (B1, B2, dst) pada Sheet Hasil_Single merujuk langsung ke sel di Sheet Input_Single.*
