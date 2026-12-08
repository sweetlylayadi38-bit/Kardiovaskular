# Langit Malam — Modul Kardiovaskular

Web belajar Modul Kardiovaskular: slide kuliah beserta penjelasan tiap slide.

- **Sumatif 1** — Kuliah K1–K8, ditambah K9 dan K10 · Antiaritmia (`kuliah.json`; gambar memakai `p/k9`, `p/k10a` lewat field `img`)
- **Sumatif 2** — Kuliah K9–K19 (`kuliah2.json`)
- **Sumatif Integrasi** — Materi praktikum PA, Histologi, Patologi Klinik, Fisiologi (`integrasi.json`)
- **Sitasi Integrasi** — Soal praktikum integrasi 2018–2023 dengan jawaban dan slide pendukung (`sitasi.json`, gambar di `u/si/`)

Kuliah Sumatif 1 dan 2 punya **mode latihan** (tombol "Mode latihan" di tiap kuliah): penjelasan disembunyikan, pengguna menulis penjelasannya sendiri, lalu dinilai otomatis dengan mencocokkan konsep kunci penjelasan (fungsi `grade` di `index.html`). Progres disimpan di `localStorage` (`lp-<id kuliah>`).

**Latihan Berwaktu** (`latihan.html`, tautan "Latihan Berwaktu" di menu) — simulasi ujian dengan timer untuk seluruh soal Ujian Sumatif 2 2023–2018 (`ujian2.json`) dan pernyataan Benar/Salah Formatif 2023 (`peta2f.json`). Bisa memilih sumber, tahun, jumlah soal, urutan (per tahun atau acak) dan waktu (default 30 menit). Jawaban dikoreksi setelah selesai; jika waktu habis semua soal dibuka beserta kunci dan pembahasannya, lalu bisa latihan ulang soal yang salah dan kosong. Sesi yang belum selesai disimpan di `localStorage` (`lat-s2-sesi`).

Buka `index.html` lewat server statis (mis. GitHub Pages atau `python3 -m http.server`); file JSON dimuat dengan `fetch`, jadi tidak bisa dibuka langsung sebagai `file://`.

Gambar slide ada di `p/<id>/<n>.jpg`, tiap file berisi 4 slide bertumpuk.
