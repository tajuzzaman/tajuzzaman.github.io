# tajuzzaman.github.io

Laman profil & portfolio peribadi Tajuzzaman — live di **https://tajuzzaman.github.io**.

Satu fail `index.html` (Tailwind CSS CDN + JavaScript biasa). Tak ada build step: apa yang ada dalam branch `main` terus jadi website.

## Fail

| Fail | Untuk apa |
|------|-----------|
| `index.html` | Seluruh laman: isi, gaya (kelas Tailwind) dan skrip |
| `assets/` | Gambar profil: `assets/tajuzzaman.jpg` |
| `favicon.svg` | Ikon kecil kat tab browser |
| `.nojekyll` | Suruh GitHub Pages serve fail terus tanpa Jekyll |

## Ciri-ciri

- Responsive, dengan menu mobile
- Tukar bahasa EN / BM
- Butang **Save My Contact**: muat turun vCard (`Tajuzzaman.vcf`)
- Butang WhatsApp & email
- QR code ke profil + butang **Share** (salin link kalau browser tak support share)
- Bar contact melekat kat bawah skrin phone
- `?source=nfc` atau `?source=qr` dalam URL untuk bezakan pelawat dari kad NFC / QR

## Cara edit

- **Gambar profil:** upload gambar segi empat sama (800×800px atau lebih, JPG) sebagai `assets/tajuzzaman.jpg`. Laman akan tunjuk gambar tu sendiri; kalau tak ada, keluar huruf "T".
- **Contact (telefon, email, syarikat):** ubah objek `PROFILE` kat bahagian bawah `index.html`. Kalau nombor telefon bertukar, tukar juga link `wa.me/...` dalam seksyen Contact dan bar contact mobile.
- **Teks BM:** elemen yang ada `data-en` / `data-ms` akan bertukar bila tekan butang EN / BM. Tambah dua atribut tu untuk terjemah bahagian lain.
- Commit & push ke `main`, tunggu 1–2 minit, refresh website.

## Nota

- Tailwind, ikon Lucide (versi dikunci 1.94.0), font Inter dan QRCode.js dimuat dari CDN.
- Kalau ikon atau QR code gagal dimuat, laman tetap keluar — bahagian tu je yang hilang.
- LinkedIn sengaja tak dipaparkan sampai ada URL profil.
- Ilustrasi projek tu abstrak; boleh ganti dengan screenshot sebenar nanti.
