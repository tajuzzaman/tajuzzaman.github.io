# tajuzzaman.github.io

Laman profil & portfolio peribadi Tajuzzaman — live di **https://tajuzzaman.github.io**.

HTML, CSS dan JavaScript biasa, ditulis sendiri. Tak ada framework, tak ada build step: apa yang ada dalam branch `main` terus jadi website.

Gaya laman ikut **lukisan teknikal / blueprint**: kertas grid, kotak tajuk (title block) di hero, nombor seksyen §0–§7, garis merah "redline" pada *overengineering* dan *unnecessary complexity*, dan senarai bahan (bill of materials) untuk tech stack. Mode gelap automatik ikut tetapan sistem (rupa cyanotype biru).

## Fail

| Fail | Untuk apa |
|------|-----------|
| `index.html` | Isi laman dan skrip |
| `style.css` | Semua gaya. Warna dan font ada dalam pemboleh ubah `:root` di atas fail |
| `assets/` | Gambar profil: `assets/tajuzzaman.jpg` |
| `favicon.svg` | Ikon kecil kat tab browser |
| `.nojekyll` | Suruh GitHub Pages serve fail terus tanpa Jekyll |

## Ciri-ciri

- Responsive: di phone, menu jadi baris kedua yang boleh scroll
- Mode cerah / gelap ikut tetapan sistem
- Tukar bahasa EN / BM
- Butang **Save My Contact**: muat turun vCard (`Tajuzzaman.vcf`)
- Butang WhatsApp & email
- QR code ke profil + butang **Share** (salin link kalau browser tak support share)
- Bar contact melekat kat bawah skrin phone
- `?source=nfc` atau `?source=qr` dalam URL untuk bezakan pelawat dari kad NFC / QR

## Cara edit

- **Gambar profil:** upload gambar segi empat sama (400×400px atau lebih, JPG) sebagai `assets/tajuzzaman.jpg`. Laman akan tunjuk gambar tu sendiri; kalau tak ada, keluar huruf "T".
- **Contact (telefon, email, syarikat):** ubah objek `PROFILE` kat bahagian bawah `index.html`. Kalau nombor telefon bertukar, tukar juga link `wa.me/...` dalam seksyen Contact dan bar contact mobile.
- **Teks BM:** elemen yang ada `data-en` / `data-ms` akan bertukar bila tekan butang EN / BM. Letak dua atribut tu hanya pada elemen yang isinya teks biasa (tak ada tag lain di dalam).
- **Warna:** tukar pemboleh ubah dalam `:root` (cerah) dan blok `prefers-color-scheme: dark` (gelap) dalam `style.css`.
- Commit & push ke `main`, tunggu 1–2 minit, refresh website.

## Nota

- Font IBM Plex (Sans, Sans Condensed, Mono) dimuat dari Google Fonts, dan QRCode.js dari cdnjs. Kalau gagal dimuat, laman tetap keluar guna font sistem; cuma QR code yang hilang.
- LinkedIn sengaja tak dipaparkan sampai ada URL profil.
