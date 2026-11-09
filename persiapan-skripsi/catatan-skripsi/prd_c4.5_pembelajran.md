# Product Requirement Document (PRD)

**Nama Produk:** Simulator & Playground Kalkulator C4.5 Interaktif (*C4.5 Interactive Learning Tool*)  
**Tujuan Utama:** Media belajar mandiri untuk memahami alur kalkulasi matematis algoritma C4.5 secara visual, *step-by-step*, dan interaktif.  
**Platform:** Web-based Application (Single Page Application / Localhost)  
**Dokumen Version:** 1.0 (Personal Edition)  
**Tanggal:** 11 Agustus 2026  

---

## 1. Executive Summary & Objective

### 1.1 Latar Belakang (Problem Statement)
* **Keterbatasan Pemahaman Konseptual:** Perhitungan matematis C4.5 (*Entropy*, *Information Gain*, *Split Info*, dan *Gain Ratio*) sering kali terasa abstrak jika hanya dipelajari lewat rumus teks atau *library machine learning* siap pakai (*black-box*).
* **Kebutuhan Alat Visual:** Belum ada media simulasi lokal yang menampilkan pecahan rumus beserta data yang terisi (*plugged-in numbers*) secara runtut untuk pembuktian hitungan manual.

### 1.2 Tujuan Utama (Objectives)
* **Visualisasi Perhitungan Runtut:** Menampilkan setiap tahapan rumus C4.5 beserta angka perhitungannya dari sampel data yang dimasukkan pengguna.
* **Verifikasi Hitungan Manual:** Menjadi *checker* otomatis saat berlatih menghitung C4.5 di kertas.
* **Simulator Pohon Keputusan:** Menghasilkan grafik Pohon Keputusan (*Decision Tree*) dan Aturan *IF-THEN* secara otomatis yang dapat diuji coba dengan data pasien/kasus baru.

---

## 2. Target Pengguna & Tech Stack

### 2.1 Target Pengguna
* **Pengembang Mandiri (Mahasiswa):** Sebagai media belajar logika algoritma sebelum diimplementasikan penuh pada proyek skripsi utama.

### 2.2 Rekomendasi Stack Teknologi (Ringan & Cepat)
* **Option A (Rekomendasi Utama - Pure Web):** HTML5, Tailwind CSS, JavaScript (Vanilla JS / Vue.js / React). Tidak membutuhkan *server/backend*, dapat dijalankan langsung dengan klik ganda berkas `index.html`.
* **Option B (Python Desktop/Web):** Python dengan *Streamlit* atau *Gradio* (sangat cepat dibuat dengan baris kode minimal).

---

## 3. Functional Requirements (Fitur-Fitur Utama)

### FR-01: Modul Input Data & Dataset Preset
* **Deskripsi:** Fasilitas pengisian data sampel untuk diuji oleh algoritma.
* **Fitur Kunci:**
  * **Preset Dataset bawaan:** Sediakan tombol pemicu data contoh cepat (misal: *Dataset Kasus Gizi Pasien (6 data)*, *Dataset Cuaca/Play Tennis (14 data)*).
  * **Input Tabel Manual:** Pengguna dapat menambah, mengedit, atau menghapus baris/kolom atribut secara interaktif.
  * **Impor Data:** Fasilitas *upload* file `.csv` atau `.xlsx` berukuran kecil.
  * **Penetapan Target Class:** Dropdown untuk memilih kolom mana yang menjadi kunci jawaban (*Target Label*).

### FR-02: Engine Kalkulasi Step-by-Step (Core Feature)
* **Deskripsi:** Menampilkan rincian matematis dari setiap langkah pembentukan node.
* **Fitur Kunci:**
  * **Step 1 - Total Entropy Display:** Menampilkan rumus $\text{Entropy}(S)$ lengkap dengan pecahan angka proporsinya ($p_i$).
  * **Step 2 - Breakdown Entropy Atribut:** Menampilkan tabel perhitungan $\text{Entropy}_A(S)$ untuk setiap variabel/fitur.
  * **Step 3 - Information Gain Comparison:** Menampilkan selisih nilai $\text{Gain}(S, A) = \text{Entropy}(S) - \text{Entropy}_A(S)$.
  * **Step 4 - Penalty Split Info & Gain Ratio:** Menampilkan perhitungan $\text{SplitInfo}_A(S)$ dan $\text{Gain Ratio}(S, A)$.
  * **Penanda Pemenang (Highlight Winner):** Memberikan warna/pemberitahuan khusus pada atribut dengan nilai **Gain Ratio Tertinggi** yang terpilih menjadi *Node* pemisah.

### FR-03: Visualisasi Pohon Keputusan & Aturan IF-THEN
* **Deskripsi:** Mengubah hasil perhitungan matriks menjadi bentuk grafis dan kalimat logika.
* **Fitur Kunci:**
  * **Tree Rendering:** Menampilkan diagram pohon interaktif menggunakan perpustakaan visualisasi (misal: *Mermaid.js*, *Vis.js*, atau *D3.js*).
  * **Rule Extraction:** Mengonversi cabang pohon menjadi sekumpulan aturan teks *IF-THEN* (contoh: `IF Gula Darah = Tinggi THEN Diet DM`).

### FR-04: Modul Pengujian & Playground (Interactive Test)
* **Deskripsi:** Fitur simulasi untuk menguji logika pohon keputusan yang telah terbentuk.
* **Fitur Kunci:**
  * Form input 1 data uji baru (misal: *Pilih Gula Darah = Normal, Hipertensi = Ya*).
  * **Pathway Highlight:** Meng-highlight baris percabangan pada pohon keputusan yang dilewati oleh data uji tersebut hingga keluar hasil prediksinya.

---

## 4. Landasan Matematika yang Diimplementasikan

Aplikasi ini wajib menerapkan 4 fungsi matematika dasar secara transparan pada kode program:

1. **Entropy Total:**
   $$\text{Entropy}(S) = \sum_{i=1}^{k} -p_i \log_2(p_i)$$

2. **Entropy Atribut:**
   $$\text{Entropy}_A(S) = \sum_{v \in \text{Values}(A)} \frac{\vert{}S_v\vert{}}{\vert{}S\vert{}} \cdot \text{Entropy}(S_v)$$

3. **Information Gain:**
   $$\text{Gain}(S, A) = \text{Entropy}(S) - \text{Entropy}_A(S)$$

4. **Split Info & Gain Ratio:**
   $$\text{SplitInfo}_A(S) = -\sum_{v \in \text{Values}(A)} \frac{\vert{}S_v\vert{}}{\vert{}S\vert{}} \log_2\left(\frac{\vert{}S_v\vert{}}{\vert{}S\vert{}}\right)$$
   $$\text{Gain Ratio}(S, A) = \frac{\text{Gain}(S, A)}{\text{SplitInfo}_A(S)}$$

---

## 5. Alur Tampilan Aplikasi (UI/UX Layout Concept)

```text
+-----------------------------------------------------------------------+
|                    SIMULATOR KELAS & KALKULATOR C4.5                  |
+-----------------------------------------------------------------------+
| [1. TABEL DATASET]                                                    |
| Button: [ Load Sample Data Gizi ] [ + Tambah Baris ] [ Import CSV ]   |
| (Tabel Data Pasien & Target Label)                                    |
+-----------------------------------------------------------------------+
| [2. STEP-BY-STEP CALCULATION ENGINE]                                  |
|  ├─ Card 1: Entropy Total (S) = 1.0                                   |
|  ├─ Card 2: Perhitungan Atribut "Gula Darah"                          |
|  │    ├─ Gain = 1.0 | SplitInfo = 1.0 | Gain Ratio = 1.0 (PEMENANG!) |
|  └─ Card 3: Perhitungan Atribut "Hipertensi"                          |
|       └─ Gain = 0.0 | SplitInfo = 0.9 | Gain Ratio = 0.0              |
+-----------------------------------------------------------------------+
| [3. POHON KEPUTUSAN & ATURAN LOGIKA]                                  |
|  (Diagram Pohon Interaktif)    | (Aturan Teks IF-THEN)                |
+-----------------------------------------------------------------------+
| [4. SIMULASI SIMPLIFIED TEST]                                         |
|  Form Input Data Baru ──► [ Jalankan Prediksi ] ──► Hasil: Diet DM    |
+-----------------------------------------------------------------------+