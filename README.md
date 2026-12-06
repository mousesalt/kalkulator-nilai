# Kalkulator Nilai & Deskripsi TP e-Rapor SMK
![Header](img.jpg)
Aplikasi web mandiri (*single-file web application*) berbasis HTML, CSS, dan Vanilla JavaScript untuk membantu guru SMK mengolah nilai **Formatif (Harian)** dan **Sumatif (Lingkup Materi & ASAS)** menjadi nilai bulat siap input ke **e-Rapor SMK**, lengkap dengan pemetaan otomatis **Tujuan Pembelajaran (TP)** serta ekspor langsung ke file **Microsoft Excel (`.xlsx`)**.

---

## Fitur Utama

1. **Dua Mode Penggunaan Fleksibel**
   - **Versi Biasa (Mode Cepat):** Tampilan ringkas dan fokus untuk menghitung nilai akhir dengan cepat, melihat status ketuntasan KKTP, serta menyalin nilai bulat siap input e-Rapor.
   - **Versi Penuh (Lengkap + TP):** Dilengkapi pengaturan identitas mata pelajaran, kelas/fase, tahun pelajaran, manajemen Tujuan Pembelajaran (TP), pemetaan capaian TP per siswa, pratinjau deskripsi kompetensi otomatis, serta rekapitulasi kelas.
   - Perpindahan antara *Landing Page*, *Versi Biasa*, dan *Versi Penuh* dapat dilakukan secara instan tanpa kehilangan data yang sedang dikerjakan.

2. **Pengaturan Bobot & KKTP Dinamis**
   - Tersedia preset bobot populer (`60:40`, `50:50`, `70:30`) maupun input bobot kustom.
   - Validasi otomatis apabila total persentase bobot Formatif + Sumatif tidak sama dengan `100%`.
   - Penentuan otomatis status **Tuntas / Remedial** dan **Predikat** (*Sangat Baik*, *Baik*, *Cukup*, *Perlu Bimbingan*) berdasarkan batas **KKTP**.

3. **Input Multi-Nilai Praktis**
   - Mendukung input banyak nilai sekaligus (dipisahkan dengan koma, spasi, atau titik koma, misalnya: `80, 85, 78`) untuk menghitung rata-rata Formatif dan Sumatif secara *real-time*.

4. **Manajemen & Pemetaan Tujuan Pembelajaran (TP)**
   - Tambah, ubah kode/deskripsi, dan hapus daftar TP sesuai mata pelajaran.
   - Pemetaan capaian TP otomatis menyesuaikan nilai akhir terhadap KKTP, namun tetap dapat diklik manual (*Tercapai* / *Perlu Bimbingan*) untuk menghasilkan kalimat deskripsi capaian kompetensi e-Rapor.

5. **Ekspor Microsoft Excel (`.xlsx`) & Penyimpanan Otomatis**
   - Generator file `.xlsx` asli langsung di browser **tanpa memerlukan koneksi internet atau pustaka/CDN eksternal**.
   - Mendukung salin tabel ke clipboard (format TSV) untuk langsung di-*paste* (`Ctrl+V`) ke Excel atau Google Sheets.
   - Data identitas, daftar TP, dan rekap nilai siswa tersimpan otomatis di `localStorage` browser.

---

## Rumus Perhitungan Nilai

$$\text{Nilai Akhir} = \frac{(\overline{\text{Nilai Formatif}} \times \text{Bobot Formatif}) + (\overline{\text{Nilai Sumatif}} \times \text{Bobot Sumatif})}{100}$$

- **Nilai e-Rapor** dibulatkan ke bilangan bulat terdekat (`Math.round`) sesuai standar pengisian nilai rapor SMK.
- **Rata-rata Sumatif** dihitung dari gabungan nilai *Sumatif Lingkup Materi* (jika diisi) dan nilai *ASAS*.

---

## Teknologi yang Digunakan

- **HTML5 & CSS3** (Responsive Flexbox & CSS Grid, tanpa framework eksternal)
- **Vanilla JavaScript (ES6+)** (Kalkulasi *real-time*, manajemen state `localStorage`, dan generator OpenXML `.xlsx` + ZIP CRC32 murni)

---

## Lisensi

Proyek ini bebas digunakan, dimodifikasi, dan dibagikan untuk keperluan administrasi pendidikan dan penilaian guru SMK.
