# FlexiLearn

> **Tagline Resmi:** *Flexible Learning, Equal Opportunities.*  
> **Target Pengguna:** Anak usia SD (**6–12 tahun / kelas 1–6**), termasuk anak dengan disleksia, ADHD, dan autisme.  
> **Peran Pengguna:** **Student saja** — tanpa akun guru, dashboard guru, maupun pengelolaan kelas.

## Status Proyek: Lengkap Seluruh 10 Kategori & PWA Ready

- **10 Kategori Belajar Aktif (23 sub-sesi, 128 item):** *Alphabet (A–Z & a–z murni)*, *Numbers (1–20)*, *Colors*, *Fruits*, *Animals*, *Daily Activities (Pagi–Malam)*, *My Body*, *Family*, *Things at School*, dan *Greetings*.
- **Alphabet Tracing & Uppercase/Lowercase Lab:** Canvas sentuh/mouse dengan huruf garis putus-putus, panah urutan goresan, **animasi demo menulis (`▶ Lihat Contoh`)**, **mode `Tulis Mandiri` (tanpa titik-titik)**, deteksi *overlap* ramah, *Clear / Try Again / Next Letter*, serta latihan *Cocokkan A–a, Pilih Pasangan, Kelompokkan, & Evaluasi Mini*.
- **Mini Game:** 5 game inti (*Match, Listen & Choose, Word Quiz, Drag & Drop + Tap-to-Place, Find the Word*) + **2 game khas kategori** (*Count the Objects* untuk Numbers & *Order My Day* untuk Daily Activities), dengan diferensiasi kesulitan **Kelas 1–6 SD** dan efek suara umpan balik kuis + confetti.
- **Profil Wajib + Edit Profil / Naik Kelas:** Nama panggilan dan kelas 1–6 wajib diisi, dilengkapi tombol **Edit Profil** (progres tetap aman) dan hapus 2 langkah.
- **Aksesibilitas & Privasi:** 4 tema terverifikasi **WCAG 2.1 AA**, drawer 4 tab & *focus trap*, `ArrowLeft/ArrowRight` di seluruh tablist, audio *Normal (1.0×)* vs *Lambat (0.55×)*, ilustrasi SVG konsisten (avatar, ikon kategori, badge), *100% bebas iklan*, nol pelacak pihak ketiga.
- **Siap Offline (PWA) & GitHub Pages Ready:** `index.html`, `manifest.webmanifest`, `service-worker.js`, `.nojekyll`, dan `_headers` langsung berada di root proyek.

## Struktur Proyek

```text
flexilearn/
├── index.html             # Aplikasi utama langsung di folder luar (siap GitHub Pages!)
├── manifest.webmanifest
├── service-worker.js
├── _headers
├── .nojekyll
├── .github/workflows/     # deploy-pages.yml (opsional GitHub Actions)
├── assets/                # logo, app-icon.svg, panduan drop-in fonts/ & audio/
├── css/                   # tokens.css & app.css
├── js/                    # data-bundle, storage, sounds, effects, difficulty, alphabet-strokes, audio, a11y, illustrations, app, views/
├── backend/               # Rancangan backend post-MVP (student-only, OpenAPI 3.0.3, SQL)
├── data/                  # Sumber data tunggal JSON (10 kategori, 128 item)
├── docs/                  # Dokumentasi perencanaan, desain, hardening, audit & deployment
└── scripts/               # validate-content.ps1, build-data-bundle.ps1, audit-mvp.ps1, serve-local.ps1
```

## Validasi & Pratinjau

```powershell
# Validasi seluruh konten, ARIA, privasi, dan fitur
powershell -ExecutionPolicy Bypass -File .\scripts\audit-mvp.ps1

# Regenerasi js/data-bundle.js setelah mengubah data/*.json
powershell -ExecutionPolicy Bypass -File .\scripts\build-data-bundle.ps1

# Jalankan pratinjau lokal (termasuk dukungan PWA & Service Worker)
powershell -ExecutionPolicy Bypass -File .\scripts\serve-local.ps1 -Port 8765
```
