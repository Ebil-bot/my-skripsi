# Referensi Jurnal Terdahulu
Judul: IMPLEMENTASI SISTEM INFORMASI PENYELEKSI KEBUTUHAN MENU GIZI PASIEN RAWAT INAP PUSKESMAS PRAGAAN
Dibuat: 2026-10-17 (dudunk)

## Posisi penelitian (biar nggak jadi "project SI biasa")

| Layer | Isi | Status |
|---|---|---|
| Domain | Pelayanan gizi rawat inap puskesmas (SKBM/PAGT, diet medis) | teori Bab 2 |
| Metode seleksi | Algoritma yang milih/mengurutkan menu sesuai kebutuhan gizi pasien | inti Bab 3 |
| Evaluasi | Akurasi / perbandingan metode / uji penerimaan ahli gizi | nilai tambah Bab 4-5 |

Fondasi lokal yang sudah ada: NutriCare (engine C4.5, label nampan, diet DM/RG/RP/ETPT, pantangan alergi).

## Jurnal & sumber terverifikasi (hasil pencarian 2026-10-17)

### Kelompok A — Sistem pendukung keputusan / rekomendasi menu pasien
1. **Sulistianingsih, I.** — *Sistem Pendukung Keputusan Penentuan Menu Makanan Sehat untuk Pasien Rawat Inap* (RS Adam Malik Medan). Input: penyakit, bahan makanan, aturan media. Cited by 6.
   - via GARUDA Kemdikbud: http://download.garuda.kemdikbud.go.id/article.php?article=1054637&val=15787
2. **Latriwulansuci, L. & Muhimmah, I.** (UII) — *Sistem Rekomendasi Menu Diet Harian untuk Pasien Rawat Jalan Penderita Diabetes Mellitus Tipe 2 dengan Obesitas Berbasis Mobile Web*, SNIMed.
   - https://journal.uii.ac.id/snimed/article/view/11879 (PDF: .../11879/pdf)
3. **Mansur, N.E.** — *Perancangan Sistem Informasi dalam Perencanaan dan Pengadaan Menu Makanan di Instalasi Gizi Rumah Sakit*, JUTEKDISI (2026, cited by 2).
   - https://ojsiibn1.indobarunasional.ac.id/JUTEKDISI/article/view/1302/585
4. **Nadziroh, S.** — *Sistem Pendukung Keputusan Pemilihan Menu Makanan Terbaik Bagi Penderita Gastroesophageal Reflux Disease Dengan Metode TOPSIS*, VII(2).

### Kelompok B — Metode seleksi/pembobotan (buat Bab 3)
5. **Sari, W.E.** (2021, cited by 38) — *Perbandingan Metode SAW dan TOPSIS pada Sistem Pendukung Keputusan*.
   - http://jurnal.atmaluhur.ac.id/index.php/sisfokom/article/view/1027
6. **Arifin, N.** (2023, cited by 6) — *Sistem Pendukung Keputusan* (SAW vs TOPSIS), Jurnal Polgan.
   - https://jurnal.polgan.ac.id/index.php/jmp/article/view/12344
7. **JATI ITN** — *SPK untuk menentukan prioritas keparahan pasien dengan TOPSIS*.
   - https://ejournal.itn.ac.id/jati/article/download/16344/8501
8. **Jacka (Unimal)** — *Diet Recommendation Application for Diabetes Patients Using...* (rekomendasi diet + ML).
   - https://ojs.unimal.ac.id/jacka/article/view/17810/pdf

### Kelompok C — Standar domain gizi klinis (Bab 2, biar berbobot regulasi)
9. **Kemenkes** — *Standar Profesi Dietisien* (area pengelolaan masalah & pelayanan gizi-dietetik, penyelenggaraan makanan diet di fasyankes).
   - https://repositori-ditjen-nakes.kemkes.go.id/534/2/Buku%20Digital%20Standar%20Profesi%20Dietesien.pdf
10. **Laporan Magang Gizi Klinik (UNAIR)** — contoh PAGT: asesmen → diagnosis gizi → terapi diet → monitoring-evaluasi; rekap intervensi energi/protein/lemak/karbo per hari.
    - https://repository.unair.ac.id/131119/1/54.%20101611233024%2C%20101611233031%2C%20101611233037.pdf

Catatan verifikasi: judul+abstrak dicek via search/extract tanggal di atas. Nomor penulis/tahun sebagian perlu dikonfirmasi ulang pas unduh PDF (link .edu Indonesia kadang timeout dari terminal).

## Gap yang bisa kamu klaim (research gap)
- Kebanyakan studi = RS besar; **puskesmas rawat inap** jarang → novelty kontekstual.
- Kebanyakan hanya *rekomendasi*; sedikit yang **menyeleksi menu against kebutuhan kalori + pantangan alergi sekaligus**, lalu dievaluasi akurasinya → novelty metodologis.
- Belum ada yang bandingkan engine rule-based vs decision-tree (C4.5) untuk seleksi diet pasien rawat inap → ruang eksperimen Bab 4.

## Kandidat metode untuk Bab 3
- **C4.5** (lanjutkan NutriCare) → klasifikasi kategori diet medis dari gejala/diagnosis.
- **SAW / TOPSIS** → ranking menu mana yang paling memenuhi target gizi & pantangan.
- **Constraint filtering** → buang menu yang melanggar alergi/natrium sebelum ranking.
- Kombinasi kuat: C4.5 tentukan DIET → TOPSIS urutkan MENU dalam diet itu.

## Langkah berikutnya
1. Unduh 5 PDF prioritas (No. 1, 2, 5, 9, 10) → simpan folder `refs/`.
2. Matriks perbandingan 4 kolom: [Penulis/Tahun | Metode | Objek | Hasil/Celah].
3. Draft 3 rumusan masalah dari gap di atas.
