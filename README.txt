# Bateri Hub PWA

## Kandungan
- `index.html` — aplikasi Bateri Hub yang telah dikemas kini dari segi UI/UX.
- `manifest.webmanifest` — metadata pemasangan aplikasi.
- `sw.js` — cache app shell untuk penggunaan offline.
- `icons/` — ikon aplikasi.

## Cara jalankan / deploy
PWA memerlukan HTTPS (atau localhost untuk ujian). Muat naik keseluruhan kandungan folder ini ke hosting statik yang menyokong HTTPS, contohnya GitHub Pages, Netlify atau Cloudflare Pages. Pastikan `index.html`, `manifest.webmanifest`, `sw.js` dan folder `icons` berada pada direktori yang sama.

Buka URL HTTPS menggunakan Chrome/Edge pada telefon, kemudian pilih Install app / Add to Home screen. Kali pertama perlu online supaya app shell boleh dicache.

## Nota data
Stok, kereta custom dan log kekal menggunakan localStorage pada peranti/pelayar yang sama. Data tidak disegerakkan automatik antara peranti. Jangan clear data pelayar tanpa eksport/backup log jika rekod itu penting.

## Nota teknikal
Kandungan rujukan dan logik carian asal dikekalkan; perubahan ini fokus pada lapisan UI dan PWA. Semak sendiri keserasian kod bateri dengan katalog pengeluar/kenderaan sebelum digunakan untuk keputusan pemasangan.
