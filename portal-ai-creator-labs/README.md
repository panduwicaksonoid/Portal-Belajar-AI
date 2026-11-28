# Portal Belajar AI - AI Creator Labs

Situs statis satu halaman (tanpa build). File utama: `index.html`.

## Deploy ke Vercel

**Lewat dashboard (paling mudah)**
1. Buka vercel.com/new, pilih Add New > Project.
2. Unggah folder ini (atau push ke GitHub lalu impor repo-nya).
3. Framework Preset: Other. Build Command dan Output Directory dikosongkan.
4. Klik Deploy.

**Lewat CLI**
```
npm i -g vercel
cd portal-ai-creator-labs
vercel --prod
```

## Mengganti konten
Data resource, video, dan artikel ada di tiga array (`R`, `V`, `A`) di bagian `<script>` pada `index.html`.
