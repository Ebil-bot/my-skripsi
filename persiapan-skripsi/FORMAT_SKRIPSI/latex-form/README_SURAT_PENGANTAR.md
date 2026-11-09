# Petunjuk Penggunaan Template LaTeX Formulir Surat Pengantar FST UNIBA Madura

Berkas: `form_surat_pengantar.tex`  
Kompilasi: `pdflatex form_surat_pengantar.tex`

Template ini merupakan adaptasi resmi dari berkas dokumen `Form Surat Pengantar KP-skripsi.docx` Fakultas Sains dan Teknologi Universitas Bahaudin Mudhary Madura.

---

## 1. Fitur Utama

- **Kop Resmi FST UNIBA Madura**: Menyertakan logo UNIBA Madura (`kop.png`), nama kementerian terbaru (*Kementerian Pendidikan Tinggi, Sains, dan Teknologi*), universitas, fakultas, serta `PROGRAM STUDI INFORMATIKA` tanpa garis bawah sesuai standar resmi.
- **Dua Mode Penggunaan**:
  1. **Mode Ketik / Digital (Default)**: Langsung mengisi data mahasiswa, dosen pembimbing, instansi tujuan, judul, dan jangka waktu pada baris variabel di atas file `.tex`. Sesuai dengan Catatan *** (*"Form ini diketik bukan tulis tangan"*).
  2. **Mode Blanko Kosong**: Cukup mengaktifkan opsi `\formkosongtrue` untuk mencetak formulir kosong bertitik-titik/placeholder persis seperti format dokumen aslinya.
- **Fleksibel Individu atau Kelompok (KP)**: Jika pengajuan individu (seperti Skripsi atau KP mandiri), cukup kosongkan `\namaMhsDua{}` dan formulir otomatis menyesuaikan kolom identitas dan tanda tangan menjadi 1 mahasiswa secara rapi.
- **Daftar Surat Pengantar Standar**: Menampilkan daftar jenis pengantar bernomor (1 s.d. 4) tanpa checklist box persis sesuai dokumen asli.
- **Pemilihan Koordinator Otomatis**:
  - `1` = Koordinator Kerja Praktek
  - `2` = Koordinator Skripsi
  - `0` = Koordinator Kerja Praktek / Skripsi (gabungan)
- **Ukuran Pas Tepat 1 Halaman A4**: Seluruh layout dirancang dengan presisi agar tidak tumpah ke halaman 2.

---

## 2. Cara Mengisi Data

Buka berkas [form_surat_pengantar.tex](file:///home/ebil-nyell/FORMAT_SKRIPSI/latex-form/form_surat_pengantar.tex), lalu sesuaikan variabel pada bagian:

```latex
% --- Data Mahasiswa 1 (Pemohon Utama) ---
\newcommand{\namaMhsSatu}{Nabil Muflih Hanan}
\newcommand{\nimMhsSatu}{2302310134}
\newcommand{\prodiMhsSatu}{Informatika}

% --- Data Mahasiswa 2 (Kosongkan {} jika pengajuan individu) ---
\newcommand{\namaMhsDua}{}
\newcommand{\nimMhsDua}{}
\newcommand{\prodiMhsDua}{}

% --- Dosen Pembimbing ---
\newcommand{\dosenPembimbing}{Akhmad Tajuddin Tholaby MS, S.Kom., M.Kom.}

% --- Pilihan Jenis Surat Pengantar ---
% 1 = Pengantar Kerja Praktek, 2 = Pengantar Skripsi, 
% 3 = Pengantar Dosen Pembimbing Skripsi, 4 = Pengantar Magang Berdampak
\newcommand{\pilihanPengantar}{2}

% --- Instansi / Perusahaan Tujuan ---
\newcommand{\instansiPerusahaan}{Puskesmas Pragaan}

% --- Isian Khusus Pengantar KP / Skripsi ---
\newcommand{\judulPenelitian}{IMPLEMENTASI SISTEM INFORMASI PENYELEKSI KEBUTUHAN MENU GIZI PASIEN RAWAT INAP PUSKESMAS PRAGAAN}
\newcommand{\jangkaWaktu}{3 November 2026 - 31 Januari 2027}
\newcommand{\identitasSuratBalasan}{}

% --- Tanggal & Pengesahan ---
\newcommand{\kotaTanggal}{Sumenep, 2 November 2026}

% --- Koordinator (1 = KP, 2 = Skripsi, 0 = gabungan) ---
\newcommand{\pilihanKoordinator}{2}
\newcommand{\namaKoordinator}{Zeinor Rahman, S.Pd., M.Pd.}
\newcommand{\nikKoordinator}{19960306.202108.1.061}
```

---

## 3. Kompilasi ke PDF

Jalankan perintah berikut di terminal:

```bash
cd /home/ebil-nyell/FORMAT_SKRIPSI/latex-form
pdflatex form_surat_pengantar.tex
```

Berkas keluaran PDF yang siap dicetak/dikirim:
`latex-form/form_surat_pengantar.pdf`
