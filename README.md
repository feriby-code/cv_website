# CV Personal — Ananda Feri Setyawan

Website CV statis (HTML + CSS + JS murni, tanpa build tools/framework).

## Struktur

```
.
├── index.html
├── assets/
│   └── profile.jpg
└── README.md
```

## Menjalankan di lokal

Cukup buka `index.html` langsung di browser, atau pakai server lokal sederhana:

```bash
python3 -m http.server 8000
```

lalu buka `http://localhost:8000`.

## Hosting gratis via GitHub Pages

1. Buat repository baru di GitHub, misalnya `cv-ananda-feri-setyawan`.
2. Upload semua isi folder ini (`index.html`, folder `assets/`) ke repo tersebut.
   - Bisa lewat web (tombol **Add file → Upload files**), atau lewat git:
     ```bash
     git init
     git add .
     git commit -m "Initial commit: website CV"
     git branch -M main
     git remote add origin https://github.com/USERNAME/cv-ananda-feri-setyawan.git
     git push -u origin main
     ```
3. Di repo GitHub, buka **Settings → Pages**.
4. Pada **Branch**, pilih `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit, GitHub akan memberi URL seperti:
   `https://USERNAME.github.io/cv-ananda-feri-setyawan/`

Situs akan otomatis ter-update setiap kali kamu push perubahan baru ke branch `main`.

## Kustomisasi cepat

- **Ganti foto**: timpa file `assets/profile.jpg` dengan foto baru (rasio 4:5 paling pas dengan bingkai yang ada).
- **Nomor WhatsApp / email**: cari bagian `id="kontak"` di `index.html`, ubah link `wa.me`, `tel:`, dan `mailto:`.
- **Warna**: semua warna diatur lewat CSS variable di bagian `:root` paling atas file `index.html` (`--paper`, `--ink`, `--indigo`, `--brass`, dst).
- **Tambah proyek**: duplikasi salah satu blok `<div class="project">...</div>` di section `id="proyek"`.
