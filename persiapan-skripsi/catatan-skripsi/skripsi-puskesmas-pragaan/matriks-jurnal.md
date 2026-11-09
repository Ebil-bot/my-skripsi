# Matriks Perbandingan Jurnal Terdahulu
Judul skripsi: IMPLEMENTASI SISTEM INFORMASI PENYELEKSI KEBUTUHAN MENU GIZI PASIEN RAWAT INAP PUSKESMAS PRAGAAN
Dibuat: 2026-10-17 (dudunk)

Kolom: Penulis/Tahun | Metode | Objek/Setting | Hasil | Celah (gap buat penelitianku)

| # | Penulis / Tahun | Metode | Objek & Setting | Hasil | Celah yang bisa aku isi |
|---|---|---|---|---|---|
| 1 | Sulistianingsih, I. (cited 6x) | SPK (rule/aturan: penyakit + bahan makanan) | Penentuan menu makanan sehat pasien rawat inap, RS Adam Malik Medan | Sistem mampu memilih menu sesuai penyakit & aturan bahan | Setting RS besar, bukan puskesmas; tidak ada perhitungan kalori eksplisit; tanpa uji akurasi metode |
| 2 | Latriwulansuci & Muhimmah (UII, SNIMed) | Sistem rekomendasi (mobile web) | Pasien rawat jalan DM tipe 2 + obesitas | Rekomendasi menu harian + resep sesuai asupan kalori per waktu makan | Rawat JALAN (bukan inap); fokus DM saja; tidak bandingkan algoritma seleksi |
| 3 | Mansur, N.E. (2026, JUTEKDISI, cited 2x) | Perancangan sistem informasi | Perencanaan & pengadaan menu di instalasi gizi RS | Rancang bangun sistem manajemen menu | Baru tahap perancangan; belum ada engine penyeleksi otomatis berbasis kebutuhan gizi pasien |
| 4 | Nadziroh, S. (VII(2)) | TOPSIS | Pemilihan menu makanan terbaik penderita GERD | Ranking menu via kriteria TOPSIS | Penyakit tunggal (GERD); tidak gabungkan alergi/pantangan; tidak ada klasifikasi diet dari diagnosis |
| 5 | Sari, W.E. (2021, cited 38x) | Komparasi SAW vs TOPSIS | Studi kasus SPK umum | Perbandingan kinerja dua metode pembobotan | Bukan domain gizi; jadi rujukan METODE untuk Bab 3, bukan objek |
| 6 | Arifin, N. (2023, JMP Polgan, cited 6x) | SAW (bobot kriteria) | SPK penentuan prioritas | SAW efektif menghitung skor total kriteria | Non-medis; dipakai sebagai dasar rumus Bobot×Rating |
| 7 | JATI ITN (TOPSIS) | TOPSIS | Prioritas keparahan pasien | Urutan preferensi kondisi pasien | Seleksi pasien, bukan menu; inspirasi cara normalisasi keputusan |
| 8 | Jacka Unimal (ojs.unimal) | Aplikasi rekomendasi diet (ML/rule) | Pasien diabetes | Rekomendasi diet via aplikasi | Domain serupa tapi beda kanal; cek full text utk presisi klaim |
| 9 | Kemenkes — Standar Profesi Dietisien | Regulasi/standar kompetensi | Pelayanan gizi & dietetik fasyankes | Definisi area kompetensi (asuhan gizi, penyelenggaraan makanan diet) | Bukan penelitian; jadi LANDASAN teori/regulasi Bab 2 |
| 10 | UNAIR — Laporan Magang Gizi Klinik | PAGT (asesmen→dx→terapi→monitoring) | Pasien rawat inap RS Husada Utama | Bukti kesenjangan kebutuhan vs diet RS (mis. 2000 kkal target vs 1620 kkal tercapai) | Bukan SI; tapi kasih DATA masalah nyata → kuat buat Latar Belakang Bab 1 |

## Sintesis celah (research gap untuk skripsi ku)
1. **Konteks**: mayoritas di RS besar / rawat jalan → belum ada di **puskesmas rawat inap** (#1,#2,#3).
2. **Metode**: kebanyakan satu metode saja atau hanya rekomendasi → belum ada yang **gabungkan klasifikasi diet (C4.5) + ranking menu (TOPSIS/SAW)** dalam satu pipeline (#4,#5,#6).
3. **Pantangan ganda**: jarang yang selesaikan **kebutuhan kalori SEKALIGUS alergi/natrium** sekaligus (#1,#4).
4. **Evaluasi kuantitatif**: minim uji akurasi/recall dibanding standar ahli gizi (#3,#9).

## Posisi NutriCare (fondasi lokal ku)
Engine C4.5 sudah menghasilkan kategori diet (DM, RG, RP, ETPT) + label nampan + pantangan alergi. Skripsi = naikkan jadi riset dengan menambah fase SELEKSI/RANKING menu & EVALUASI akurasi.

## Rumusan masalah kandidat (dari gap)
- RM1: Bagaimana mengklasifikasikan kategori diet medis pasien rawat inap Puskesmas Pragaan dari data diagnosis/gejala menggunakan algoritma C4.5?
- RM2: Bagaimana menyeleksi dan mengurutkan menu yang memenuhi kebutuhan kalori-protein sekaligus mematuhi pantangan alergi/natrium menggunakan TOPSIS (atau SAW)?
- RM3: Seberapa akurat pipeline C4.5 + TOPSIS dibandingkan keputusan manual ahli gizi (ukuran: accuracy/agreement/Kappa)?

## Next
Langkah 3: unduh PDF prioritas (#1,#2,#5,#9,#10) → folder refs/, lalu tulis draft Bab 1 pakai gap di atas.
