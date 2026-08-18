BERKAH JAWA PREMIUM V2 — PWA
================================

Entry point:
index.html

Isi:
- index.html : file BERKAH JAWA sumber yang dibungkus sebagai PWA
- manifest.json
- sw.js
- offline.html
- icons/

CARA MENJALANKAN:
1. Upload seluruh isi folder ke hosting HTTPS.
2. Buka alamat folder tersebut.
3. Browser akan mendaftarkan service worker.
4. Gunakan menu Install pada browser jika tersedia.

PENTING:
- Jangan menjalankan PWA dengan double-click file://.
- Untuk pengujian lokal gunakan server HTTP lokal.
- Service worker membutuhkan secure context (HTTPS atau localhost).
- Fungsi inti aplikasi yang sudah tertanam di index.html tidak memerlukan backend.

VERSI CACHE:
berkah-jawa-premium-v2.0.0
