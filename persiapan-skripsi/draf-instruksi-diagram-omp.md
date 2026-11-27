# Instruksi Prompt OMP: Rancangan UML & Diagram (Konteks Nyata Puskesmas Pragaan)

> Penyesuaian Fakta Lapangan:  
> 1. SDM di Puskesmas Pragaan hanya ada **1 Ahli Gizi (Nutrisionis)** dan **Juru Masak**.  
> 2. Data rekam medis pasien berasal dari **RME Administrasi / SIMPUS** yang menyatu dengan poli dokter.  
> 3. Ahli gizi mengakses sistem untuk memonitor data pasien rawat inap dari SIMPUS, lalu menjalankan klasifikasi C4.5 dan penyeleksian menu bersama juru masak.  
> 4. Standar: Bebas kata klise AI, tanpa em dash, siap tempel di draw.io (PlantUML / Mermaid).

---

## 1. Prompt untuk Use Case Diagram (Subbab 3.6.2)

Salin teks berikut ke OMP:

```text
Buatkan kode PlantUML untuk Use Case Diagram Sistem Informasi Penyeleksi Menu Gizi (NutriCare) Puskesmas Pragaan. Format harus valid dan siap ditempel langsung ke draw.io (Insert > Advanced > PlantUML).

Konteks Nyata Faskes:
Di Puskesmas Pragaan hanya ada 1 Ahli Gizi dan Juru Masak. Data rekam medis pasien rawat inap bersumber dari sistem RME/SIMPUS Puskesmas.

Spesifikasi UML:
1. Batasan sistem (rectangle): Sistem Informasi NutriCare Puskesmas Pragaan
2. Aktor Manusia:
   - Ahli Gizi (Aktor Utama di sisi kiri: monitoring pasien, klasifikasi C4.5, validasi menu)
   - Juru Masak (Aktor Pelaksana di sisi kanan: melihat jadwal menu, cetak etiket nampan)
3. Aktor Sistem Eksternal:
   - <<System>> RME / SIMPUS Puskesmas (di sisi kiri/atas: penyedia data rekam medis pasien)
4. Daftar Use Case:
   - Autentikasi Pengguna
   - Monitoring Data Rekam Medis Pasien Rawat Inap (terhubung ke RME/SIMPUS)
   - Proses Klasifikasi Kelas Diet C4.5
   - Seleksi Menu Berbasis Konstrain Medis
     * <<include>> Hitung Kebutuhan Kalori Harris Benedict
     * <<include>> Cek Pantangan Alergi Pasien
   - Verifikasi dan Konfirmasi Menu Saji
   - Cetak Label Etiket Nampan Makanan Bangsal
   - Kelola Master Menu dan Stok Bahan Makanan
5. Hubungan Asosiasi:
   - RME / SIMPUS terhubung ke: Monitoring Data Rekam Medis Pasien
   - Ahli Gizi terhubung ke: Autentikasi, Monitoring Data Rekam Medis, Klasifikasi C4.5, Seleksi Menu, Verifikasi Menu, Kelola Master Menu, Cetak Label Etiket
   - Juru Masak terhubung ke: Autentikasi, Cetak Label Etiket Nampan Makanan, Lihat Jadwal Menu Saji

Gaya visual monokrom rapi standar skripsi. Keluarkan langsung blok kode @startuml sampai @enduml.
```

---

## 2. Prompt untuk Activity Diagram (Subbab 3.6.2)

Salin teks berikut ke OMP:

```text
Buatkan kode PlantUML Activity Diagram dengan swimlane (partisi 3 kolom) untuk alur penyeleksian menu gizi dan pencetakan etiket di Puskesmas Pragaan. Siap ditempel ke draw.io (Insert > Advanced > PlantUML).

Partisi 3 Swimlane:
- Kolom 1: Ahli Gizi (Nutrisionis)
- Kolom 2: Sistem Web NutriCare (Monitoring & Mesin C4.5)
- Kolom 3: Juru Masak Bangsal

Urutan alur operasional:
1. Ahli Gizi login dan membuka modul monitoring pasien rawat inap.
2. Sistem menyajikan data rekam medis pasien yang disinkronkan dari RME/SIMPUS.
3. Ahli Gizi memilih pasien dan menjalankan proses inferensi diet C4.5.
4. Sistem mengklasifikasikan kelas diet (DM, Rendah Garam, Rendah Protein, ETPT, Lambung, Reguler).
5. Sistem mengeksekusi lapis 2: menghitung kalori Harris Benedict dan menyaring kandidat menu yang aman.
6. Sistem menyajikan rekomendasi menu ke layar.
7. Ahli Gizi memeriksa dan menyetujui rekomendasi menu saji.
8. Sistem menyimpan jadwal sajian dan meneruskan data etiket ke bagian dapur.
9. Juru Masak membuka antrean menu yang telah disetujui.
10. Juru Masak mencetak fisik kertas label etiket nampan saji.
11. Juru Masak menyiapkan porsi masakan dan menempelkan etiket pada baki saji pasien, lalu selesai.

Gunakan notasi PlantUML modern (|Swimlane|, start, stop). Keluarkan langsung blok kode @startuml sampai @enduml.
```

---

## 3. Prompt untuk Flowchart Alur Penelitian (Subbab 3.1 - Gambar 3.1)

Salin teks berikut ke OMP:

```text
Buatkan kode Mermaid.js flowchart alur metode penelitian skripsi yang valid untuk draw.io (Insert > Advanced > Mermaid).
Judul: Gambar 3.1 Alur Tahapan Penelitian Sistem Informasi Penyeleksi Menu Gizi Puskesmas Pragaan

Rincian 8 Tahap:
1. Mulai
2. Tahap 1: Identifikasi Masalah & Studi Literatur (Observasi keterbatasan 1 tenaga gizi, risiko salah saji etiket manual, dan integrasi data RME)
3. Tahap 2: Pengumpulan Data & Perizinan (Izin Puskesmas Pragaan & penarikan data sekunder rekam medis bangsal)
4. Tahap 3: Pra-pemrosesan Data (Cleaning, imputasi nilai hilang, dan binning variabel Usia, TD, GDA, IMT)
5. Tahap 4: Pemodelan Klasifikasi C4.5 Lapis 1 (Hitung Entropy, Gain Ratio, pembuatan Decision Tree, pruning, dan aturan IF-THEN)
6. Tahap 5: Perancangan Mesin Konstrain Lapis 2 (Filtering menu berdasarkan kelas diet, formula Harris Benedict, dan alergi)
7. Tahap 6: Rancang Bangun Sistem Informasi Web (Pemodelan UML, modul monitoring RME, mesin seleksi menu, dan cetak etiket nampan)
8. Tahap 7: Pengujian Sistem & Validasi Model (Black-Box Testing, 10-Fold Cross-Validation, dan blind test persetujuan ahli gizi)
9. Tahap 8: Analisis Hasil & Penarikan Kesimpulan
10. Selesai

Format graph TD monokrom akademik. Keluarkan langsung blok kode Mermaid tanpa penjelasan.
```
