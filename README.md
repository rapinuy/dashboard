# Production Line Live Monitoring — Mini MES Dashboard

Dashboard web *real-time* berbasis HTML, CSS, Vanilla JavaScript, dan Node.js untuk memantau status operasional mesin produksi (`RUNNING`, `IDLE`, `DOWN`, `OFFLINE`), jumlah *output*, *reject*, serta suhu motor secara langsung.

## Fitur Utama

* **Live Auto-Refresh (4 Detik):** Mengambil data terbaru secara berkala dari endpoint `GET /api/machines` tanpa perlu memuat ulang halaman.
* **Priority Sorting & Visual Alert:** Otomatis memprioritaskan mesin dengan status `DOWN` di urutan teratas lengkap dengan animasi peringatan visual dan banner penyebab gangguan (misalnya `OVERHEAT` atau `MANUAL_FAULT`).
* **Offline Detection:** Otomatis mengubah status mesin menjadi `OFFLINE` apabila perangkat tidak mengirimkan telemetri lebih dari 15 detik.
* **Smart Demo Mode Fallback:** Jika server lokal tidak aktif (misalnya saat dibuka melalui GitHub Pages), dashboard otomatis beralih ke *Demo Mode* dengan simulasi data *real-time*.

## Struktur File

* `index.html` — Antarmuka web dashboard (layout grid responsif, indikator warna status, dan logika *auto-sync*).
* `server.js` — Server HTTP ringan berbasis Node.js murni (tanpa dependensi eksternal) untuk menyajikan halaman dashboard serta menyediakan API `GET /api/machines` dan `POST /api/ingest`.

## Cara Menjalankan Secara Lokal

1. **Pastikan Node.js sudah terpasang** di komputer Anda.
2. **Jalankan server lokal** melalui terminal di dalam folder proyek:
   ```bash
   node server.js
