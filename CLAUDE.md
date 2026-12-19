# Langit Malam — Modul Kardiovaskular

- Situs statis untuk GitHub Pages, tanpa build step. Jangan tambahkan npm, bundler, atau framework.
- `index.html` bertema terang yang teduh, tanpa putih murni: latar gading `--ink:#ecebe4` < wadah `--card:#f3f2ed` < kertas baca `--paper:#f8f7f3` (soal, slide), kotak pembahasan `--sunk`, isian `--ash`; teks hitam hangat `--moon:#2a2823` dengan bobot 400; theme-color `#ecebe4`; tanpa gambar langit malam. Putih `#fff` hanya untuk latar gambar slide. Jaga kontras teks ≥ 4.5:1. `latihan.html` dan halaman rangkuman masih bertema gelap. Jangan ganti tema tanpa diminta.
- Semua teks paragraf wajib `text-align: justify`.
- Sumatif Anatomi (`#sumatif-anatomi`): pocket book "Anatomi Kardiovaskular" (`anatomi.json`, gambar `p/an1/<lembar>.jpg`, 4 slide per file, diperbesar lewat lightbox `data-zoom="an1|N"`) dan "Latihan Spot Anatomi" (`latanat.json`, skor di localStorage).
- Jangan ubah key localStorage lama (`lm-*`, `lm-*-txt`, `lp-*`, `lp-mode`). Data baru memakai key baru.
- Uji lokal dengan `python3 -m http.server` (JSON dimuat lewat `fetch`, tidak bisa dibuka sebagai `file://`).
