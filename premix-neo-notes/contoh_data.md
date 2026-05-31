# Contoh Data Input untuk Pengujian Kalkulator Premix Neo

Dataset ini mencakup berbagai skenario usia dan klasifikasi untuk menguji akurasi tabel kebutuhan cairan dan rumus elektrolit.

**Nilai Default yang Digunakan:**
- **Target Protein:** 1.5 g/kgBB (Dosis awal sesuai standar lampiran).
- **Target Lipid:** 1.0 g/kgBB (Dosis awal).
- **Sediaan Dextrose:** 10%.

---

| No   | Nama Bayi | BB (kg) | Usia (Hari) | Klasifikasi | Freq. Minum | Vol. Minum (cc) | Target Protein | Target Lipid | Dextrose (%) |
| :--- | :-------- | :------ | :---------- | :---------- | :---------- | :-------------- | :------------- | :----------- | :----------- |
| 1    | By. Ny. A | 3.0     | 4           | Aterm       | 8           | 30              | 1.5            | 1.0          | 10           |
| 2    | By. Ny. B | 1.5     | 1           | BBLR        | 12          | 2               | 1.5            | 1.0          | 10           |
| 3    | By. Ny. C | 2.2     | 7           | BBLR        | 8           | 20              | 2.5            | 2.0          | 10           |
| 4    | By. Ny. D | 3.5     | 2           | Aterm       | 8           | 10              | 1.5            | 1.0          | 10           |
| 5    | By. Ny. E | 1.2     | 10          | BBLR        | 12          | 15              | 3.0            | 2.5          | 10           |

---

### Rasionalisasi Skenario:
1. **By. Ny. A:** Kasus standar (sesuai contoh dokter), bayi cukup bulan usia 4 hari dengan asupan oral cukup besar.
2. **By. Ny. B:** Kasus BBLR hari pertama (fokus pada asupan cairan awal yang ketat, minum minimal/tropik feeding).
3. **By. Ny. C:** Bayi BBLR usia seminggu (kebutuhan cairan mulai naik, target protein ditingkatkan).
4. **By. Ny. D:** Bayi Aterm besar usia 2 hari (kebutuhan cairan 80cc/kg).
5. **By. Ny. E:** Bayi BBLR ekstrem usia 10 hari (kebutuhan cairan tinggi 170cc/kg, target nutrisi sudah mendekati maksimal).
