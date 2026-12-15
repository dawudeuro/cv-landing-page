# Jawaban Brief Exercise No. 4 — DSF 56.0 Day 2

**Pertanyaan:** Bagian mana di landing page-mu yang sebaiknya diambil dari API, dan kenapa?

**Jawaban:** Bagian **Projects** sebaiknya diambil dari GitHub API (`/users/<username>/repos`), karena daftar proyek saya terus bertambah dan setiap repo sudah punya `name`, `description`, `language`, dan `html_url` yang tinggal dipetakan ke `renderCard()`. Dengan begitu portofolio otomatis mutakhir tanpa mengedit `index.html` tiap ada proyek baru. Bagian Hero, About, dan Skills jarang berubah dan berisi cerita personal yang tidak ada di GitHub, jadi lebih tepat tetap statis.

## Hasil intip API (15 Des 2026)

`https://api.github.com/users/dawudeuro/repos` → saat ini 1 repo. Field yang dicari:

| Field API | Isi | Dipetakan ke `projects` |
|---|---|---|
| `name` | `cv-landing-page` | `judul` |
| `description` | Landing page CV interaktif (HTML, CSS, JS murni) … | `deskripsi` |
| `language` | `HTML` | `tech` (cuma 1 bahasa utama, bukan array) |
| `html_url` | `https://github.com/dawudeuro/cv-landing-page` | `link` |

Catatan: `language` hanya berisi satu bahasa utama, sedangkan kartu saya memakai array `tech`. Di Day 3, `tech` perlu diubah jadi `[repo.language]` atau diambil dari endpoint `/languages` tiap repo.
