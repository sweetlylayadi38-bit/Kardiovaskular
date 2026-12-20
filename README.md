# Langit Malam — Modul Kardiovaskular

Web belajar Modul Kardiovaskular: slide kuliah beserta penjelasan tiap slide.

- **Sumatif 1** — Kuliah K1–K8, ditambah K9 dan K10 · Antiaritmia (`kuliah.json`; gambar memakai `p/k9`, `p/k10a` lewat field `img`)
- **Sumatif 2** — Kuliah K9–K19 (`kuliah2.json`)
- **Formatif 2 2024** — 105 soal Benar/Salah dengan kunci EMAS, pembahasan, sumber pustaka (pedoman, jurnal, buku teks), slide kuliah pendukung (`sl`), dan soal Sumatif 2018–2023 yang sama/satu konsep (`formatif2-2024.json`; dirender oleh `petaF` di `index.html`)
- **Soal ulangan Sumatif 2** — Soal yang keluar lebih dari sekali (sama persis atau inti konsep dan jawabannya sama) hanya tampil sekali. Di `ujian2.json`: `rp` = ulangan dari [ujian, no] (disembunyikan, bisa dimunculkan lewat saringan "Termasuk soal ulangan", tidak masuk skor), `kl` = semua kemunculan soal yang tampil (label "Keluar n×"), `bd` = versi lain yang jawabannya berbeda (tetap tampil). Tautan soal sumatif di `formatif2-2024.json` dan `peta2f.json` sudah diringkas ke soal yang tampil (`k` = semua kemunculan); soal Formatif 2023 yang sama dengan Formatif 2 2024 dan kuncinya sama ditandai `f24` dan hanya tampil di daftar 2024. Di daftar Formatif 2 2024 dan Formatif 2023, tiap soal sumatif hanya ditulis lengkap sekali, di soal formatif pertama yang menautkannya (urut no. 2024 lalu 2023); soal formatif berikutnya cukup menunjuk nomornya (dihitung di `index.html`: `firstAt`, `f.mw`/`f.mo`). Latihan berwaktu mengambil tiap soal ulangan sekali per sesi; bila Formatif 2 2024 dan Formatif 2023 sama-sama dipilih, soal 2023 yang ditandai `f24` dengan kunci sama diganti versi 2024.
- **Sumatif Integrasi** — Materi praktikum PA, Histologi, Patologi Klinik, Fisiologi (`integrasi.json`)
- **Sitasi Integrasi** — Soal praktikum integrasi 2018–2023 dengan jawaban dan slide pendukung (`sitasi.json`, gambar di `u/si/`)

Kuliah Sumatif 1 dan 2 punya **mode latihan** (tombol "Mode latihan" di tiap kuliah): penjelasan disembunyikan, pengguna menulis penjelasannya sendiri, lalu dinilai otomatis dengan mencocokkan konsep kunci penjelasan (fungsi `grade` di `index.html`). Progres disimpan di `localStorage` (`lp-<id kuliah>`).

**Latihan Berwaktu** (`latihan.html`, menu "Latihan Berwaktu" dan tombol "Mode latihan berwaktu" di tiap bagian soal) — simulasi ujian dengan timer (default 30 menit) untuk tiga modul, dipilih lewat tab atau hash: `#sumatif-2` (Ujian Sumatif 2 2023–2018 dari `ujian2.json` + Benar/Salah Formatif 2 2024 dari `formatif2-2024.json` dan Formatif 2023 dari `peta2f.json`; soal ulangan dan soal Formatif 2023 yang sama dengan Formatif 2 2024 diambil sekali per sesi), `#anatomi` (latihan spot isian dari `latanat.json`, dinilai dengan aturan yang sama seperti `isRight` di `index.html`), dan `#integrasi` (Sitasi Integrasi dari `sitasi.json`; pilihan ganda otomatis, esai dinilai sendiri setelah selesai). Jawaban dikoreksi setelah selesai; jika waktu habis semua soal dibuka beserta kunci dan pembahasan, lalu bisa latihan ulang soal yang salah dan kosong. Sesi yang belum selesai disimpan di `localStorage` (`lat-s2-sesi`, `lat-an-sesi`, `lat-si-sesi`).

Buka `index.html` lewat server statis (mis. GitHub Pages atau `python3 -m http.server`); file JSON dimuat dengan `fetch`, jadi tidak bisa dibuka langsung sebagai `file://`.

Gambar slide ada di `p/<id>/<n>.jpg`, tiap file berisi 4 slide bertumpuk.
