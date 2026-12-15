# Jawaban Brief Exercise No. 4 — DSF 56.0 Day 2

**Pertanyaan:** Bagian mana di landing page-mu yang sebaiknya diambil dari API, dan kenapa?

**Jawaban:** Bagian **Projects** sebaiknya diambil dari GitHub API (`/users/<username>/repos`), karena daftar proyek saya terus bertambah dan setiap repo sudah punya `name`, `description`, `language`, dan `html_url` yang tinggal dipetakan ke `renderCard()`. Dengan begitu portofolio otomatis mutakhir tanpa mengedit `index.html` tiap ada proyek baru. Bagian Hero, About, dan Skills jarang berubah dan berisi cerita personal yang tidak ada di GitHub, jadi lebih tepat tetap statis.
