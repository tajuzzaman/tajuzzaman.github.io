# tajuzzaman.github.io

Laman portfolio peribadi, live di **https://tajuzzaman.github.io**.

Laman ni HTML + CSS biasa — tak ada build step. Apa yang ada dalam branch `main` terus jadi website.

## Fail

| Fail | Untuk apa |
|------|-----------|
| `index.html` | Semua isi laman (nama, about, skill, projek, contact) |
| `style.css` | Rupa: warna, saiz, susun atur. Tukar warna utama kat `--accent` |
| `favicon.svg` | Ikon kecil kat tab browser |
| `.nojekyll` | Suruh GitHub Pages terus serve fail tanpa Jekyll |

## Cara edit

1. Buka `index.html`, cari komen `<!-- EDIT: ... -->` — semua tempat yang patut kau tukar ada tanda tu.
2. Nak tambah projek: copy satu blok `<article class="card"> ... </article>` dan ubah isinya.
3. Nak letak gambar: upload `photo.jpg` ke repo, tukar `<div class="avatar">T</div>` jadi
   `<div class="avatar"><img src="photo.jpg" alt="Tajuzzaman"></div>`.
4. Commit & push ke `main`. Tunggu 1–2 minit, refresh website.

Boleh edit terus kat github.com juga: buka fail → ikon pensel → **Commit changes**.
