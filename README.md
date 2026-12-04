# Geopark Teksas Wonocolo

Website profil wisata **Geopark Teksas Wonocolo**, Bojonegoro, yang dijuluki "Grand Canyon-nya Jawa Timur": bekas penambangan minyak tradisional yang menjadi destinasi geowisata.

## Isi halaman

- Hero section dengan tagline destinasi
- Bagian **Mengenal Geopark**: geologi unik, sejarah tambang minyak sejak era kolonial, dan keindahan alam
- **Virtual tour** dalam bentuk video
- Footer berisi alamat lokasi

## Teknologi

HTML5 dan CSS3 (tanpa framework, tanpa build step).

## Struktur

```
├── index.html
├── css/style.css
├── images/          # Ikon dan foto
└── videos/          # Video virtual tour (~93 MB)
```

## Step to reproduce

1. Clone repository (ukuran unduhan sekitar 95 MB karena ada video):

   ```bash
   git clone https://github.com/alfareza1902/geopark-wonocolo.git
   cd geopark-wonocolo
   ```

2. Buka `index.html` langsung di browser (klik dua kali file-nya), **atau** jalankan server lokal sederhana:

   ```bash
   python -m http.server 8000
   ```

   lalu buka http://localhost:8000.

3. (Opsional) Deploy gratis lewat **GitHub Pages**: Settings → Pages → Source: `main` / root.
