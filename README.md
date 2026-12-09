# Kalkulator Nilai & Deskripsi TP e-Rapor SMK

![Header](img.jpg)

Aplikasi web mandiri (*single-file web application*) berbasis HTML, CSS, dan Vanilla JavaScript untuk membantu guru SMK mengolah nilai **Formatif (Harian)**, **Sumatif (Lingkup Materi & ASAS)**, serta **Kehadiran Semester** pada Versi Penuh menjadi nilai akhir dan nilai bulat siap input ke **e-Rapor SMK**. Aplikasi ini juga dilengkapi pemetaan otomatis **Tujuan Pembelajaran (TP)**, generator deskripsi capaian kompetensi, rekapitulasi siswa, dan ekspor langsung ke file **Microsoft Excel (`.xlsx`)**.

---

## Fitur Utama

### 1. Dua Mode Penggunaan Fleksibel

- **Versi Biasa (Mode Cepat):** Tampilan ringkas untuk menghitung nilai akhir dari nilai Formatif dan Sumatif, melihat status ketuntasan KKTP, serta menyalin nilai bulat siap input e-Rapor. Mode ini tetap menggunakan perhitungan bobot Formatif dan Sumatif tanpa komponen kehadiran.
- **Versi Penuh (Lengkap + TP):** Dilengkapi pengaturan identitas mata pelajaran, kelas/fase, tahun pelajaran, manajemen Tujuan Pembelajaran (TP), pemetaan capaian TP per siswa, pratinjau deskripsi kompetensi otomatis, dan perhitungan nilai kehadiran selama satu semester.
- Perpindahan antara *Landing Page*, **Versi Biasa**, dan **Versi Penuh** dapat dilakukan melalui navigasi aplikasi.

### 2. Pengaturan Bobot & KKTP Dinamis

- Tersedia preset perbandingan bobot Formatif dan Sumatif (`60:40`, `50:50`, `70:30`) maupun pengaturan bobot secara manual.
- **Versi Biasa:** Bobot Formatif dan Sumatif berjumlah 100%.
- **Versi Penuh:** Bobot Kehadiran secara bawaan sebesar **10%** dan dapat diubah. Sisa bobot dibagi kepada Formatif dan Sumatif mengikuti perbandingan preset atau perbandingan yang diatur secara manual.
- Contoh: dengan bobot Kehadiran 10% dan preset Formatif:Sumatif `60:40`, bobot efektif menjadi Formatif **54%**, Sumatif **36%**, dan Kehadiran **10%**.
- Aplikasi memvalidasi total bobot. Pada Versi Penuh, bobot Formatif, Sumatif, dan Kehadiran disesuaikan agar berjumlah 100%.
- Penentuan otomatis status **Tuntas / Remedial** berdasarkan batas **KKTP**, serta predikat **Sangat Baik**, **Baik**, **Cukup**, atau **Perlu Bimbingan**.

### 3. Input Multi-Nilai Praktis

- Mendukung input beberapa nilai sekaligus untuk Formatif, Sumatif Lingkup Materi, dan ASAS.
- Nilai dapat dipisahkan dengan koma, spasi, atau titik koma. Contoh: `80, 85, 78`.
- Rata-rata nilai diperbarui secara *real-time* saat data dimasukkan.
- Rata-rata Sumatif dihitung dari gabungan seluruh nilai Sumatif Lingkup Materi (jika diisi) dan nilai ASAS.

### 4. Perhitungan Kehadiran Semester (Khusus Versi Penuh)

- Pengguna mengisi **Total Pertemuan** dan **Jumlah Hadir** setiap siswa selama satu semester.
- Nilai kehadiran dihitung otomatis dengan rumus:

  ```text
  Nilai Kehadiran = (Jumlah Hadir / Total Pertemuan) x 100
  ```

- Data kehadiran harus berupa bilangan bulat. Total pertemuan harus lebih dari 0 dan jumlah hadir tidak boleh kurang dari 0 atau melebihi total pertemuan.
- Nilai kehadiran ikut diperhitungkan dalam nilai akhir sesuai bobot Kehadiran yang ditetapkan.
- Total pertemuan, jumlah hadir, dan nilai kehadiran ditampilkan dalam rekapitulasi serta disertakan pada ekspor Excel dan salin tabel Versi Penuh.

### 5. Manajemen & Pemetaan Tujuan Pembelajaran (TP)

- Tambah, ubah kode/deskripsi, dan hapus daftar TP sesuai mata pelajaran.
- Pemetaan capaian TP otomatis menyesuaikan nilai akhir terhadap KKTP.
- Status capaian TP tetap dapat diubah secara manual (**Tercapai / Perlu Bimbingan**).
- Generator menyusun deskripsi capaian kompetensi untuk e-Rapor berdasarkan pemetaan TP. Deskripsi dapat disunting sebelum data siswa disimpan.

### 6. Ekspor Microsoft Excel (`.xlsx`) & Penyimpanan Otomatis

- Generator file `.xlsx` langsung di browser menggunakan JavaScript tanpa pustaka atau CDN eksternal.
- **Ekspor Versi Biasa:** Menghasilkan rekap nilai ringkas.
- **Ekspor Versi Penuh:** Menyertakan identitas mata pelajaran, kelas/fase, tahun pelajaran, bobot penilaian, daftar TP, nilai Formatif dan Sumatif, data kehadiran, nilai akhir, nilai e-Rapor, status KKTP, predikat, serta deskripsi capaian TP.
- Mendukung salin tabel ke clipboard dalam format TSV untuk langsung di-*paste* (`Ctrl+V`) ke Microsoft Excel atau Google Sheets.
- Identitas mata pelajaran, pengaturan bobot, batas KKTP, daftar TP, dan rekap nilai siswa tersimpan otomatis di `localStorage` browser.
- Aplikasi dapat berjalan secara lokal tanpa koneksi internet setelah file HTML tersedia.

---

## Rumus Perhitungan Nilai

### 1. Nilai Kehadiran (Khusus Versi Penuh)

\[
\text{Nilai Kehadiran} = \frac{\text{Jumlah Hadir}}{\text{Total Pertemuan}} \times 100
\]

### 2. Nilai Akhir Versi Penuh

\[
\text{Nilai Akhir} = \frac{(\overline{F} \times B_F) + (\overline{S} \times B_S) + (K \times B_K)}{100}
\]

Keterangan:

- \(\overline{F}\) = rata-rata nilai Formatif.
- \(\overline{S}\) = rata-rata gabungan nilai Sumatif Lingkup Materi dan ASAS.
- \(K\) = nilai Kehadiran.
- \(B_F\) = bobot Formatif dalam persen.
- \(B_S\) = bobot Sumatif dalam persen.
- \(B_K\) = bobot Kehadiran dalam persen.
- Total \(B_F + B_S + B_K = 100\%\).

### 3. Nilai Akhir Versi Biasa

\[
\text{Nilai Akhir} = \frac{(\overline{F} \times B_F) + (\overline{S} \times B_S)}{100}
\]

Pada Versi Biasa, bobot Formatif dan Sumatif berjumlah 100% dan tidak ada komponen kehadiran.

### 4. Pembulatan dan Ketuntasan

- Nilai akhir asli ditampilkan hingga dua angka desimal.
- **Nilai e-Rapor** dibulatkan ke bilangan bulat terdekat menggunakan `Math.round()`.
- Status **Tuntas / Remedial** ditentukan dengan membandingkan nilai akhir yang telah dibulatkan terhadap batas KKTP.
- Predikat ditentukan berdasarkan nilai akhir yang telah dibulatkan: `90–100` Sangat Baik, `80–89` Baik, `75–79` Cukup, dan di bawah `75` Perlu Bimbingan.

**Contoh:** Nilai Formatif 80, Sumatif 85, kehadiran 36 dari 40 pertemuan (nilai kehadiran 90), dengan bobot 54% : 36% : 10% menghasilkan nilai akhir asli **82,80** dan nilai e-Rapor **83**.

---

## Teknologi yang Digunakan

- **HTML5 & CSS3** — tampilan responsif menggunakan Flexbox dan CSS Grid tanpa framework eksternal.
- **Vanilla JavaScript (ES6+)** — kalkulasi *real-time*, pengelolaan data `localStorage`, pemetaan TP, serta generator OpenXML Spreadsheet (`.xlsx`) dan ZIP CRC32.

---

## Lisensi

Proyek ini bebas digunakan, dimodifikasi, dan dibagikan untuk keperluan administrasi pendidikan dan penilaian guru SMK.
