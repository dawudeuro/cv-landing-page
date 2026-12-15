# Rencana (PRD) — Landing Page CV Dawud Euro

**Tujuan:** satu halaman yang dibaca rekruter dalam 30 detik: siapa Dawud, mau jadi apa, bisa apa, sudah bikin apa, cara menghubungi.

## Section
1. **Hero** — nama, role target (Calon AI Engineer), tagline transisi bengkel → kode, 2 tombol CTA (Lihat Proyek, Hubungi).
2. **About** — 3 kalimat latar belakang + garis waktu singkat (OJC → magang Pahala Diesel → Python 28 bab → ML).
3. **Skills** — tag per kategori (Python & Web, Data & ML, Tools & Kreatif, Bengkel). Tanpa progress bar.
4. **Projects** — 3 kartu dari `array of objects` + `renderCard()`.
5. **Contact** — form nama + pesan → WhatsApp, plus tombol LinkedIn.

## Urutan pengerjaan (1 fitur per langkah)
1. Kerangka HTML + CSS + data asli.
2. Interaksi 1: Dark mode toggle + `localStorage`.
3. Interaksi 2: Form → WhatsApp (`encodeURIComponent`) + smooth scroll navbar.
4. Rapikan data proyek jadi array + `renderCard()`.
5. QA: 375 px & 1280 px, Console nol error.

## Kriteria selesai
- [x] 1 file `index.html`, vanilla, tanpa library luar
- [x] 4+ section data asli
- [x] 2+ interaksi JS
- [x] Responsif (3 kolom → 1 kolom)
- [x] Tidak ada API key / password / alamat rumah di kode
