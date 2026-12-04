# BreatheSync · Uji Tiupan Tanpa Alat

Source statis untuk `breathesync-uji-tiup.vercel.app`, dibuat ulang persis dari versi live dengan tambahan navigasi ke tiga situs BreatheSync.

## Peran situs ini

- Satu-satunya halaman untuk **tiupan virtual**.
- Saklar ON/OFF dan tiupan dikirim ke API dashboard yang sama dengan perangkat fisik.
- Hasil langsung muncul di `smartspirometry.vercel.app`.
- Tidak memuat profil alat, metode pengujian, atau diagnosa — semua itu ada di `profilesmartspirometry.vercel.app` dan dashboard.

## API

Secara default halaman memakai:

```text
https://smartspirometry.vercel.app
```

Endpoint yang dipakai:

- `GET /api/session/active`
- `GET /api/device/status?device_id=...`
- `POST /api/device/heartbeat`
- `POST /api/data`

Untuk pengujian lokal, base URL bisa diganti lewat query:

```text
http://localhost:5173/?api=http://localhost:3000
```

## Deploy

Proyek ini statis, tanpa build step. Di Vercel:

- Framework preset: **Other**
- Root directory: folder ini
- Build command: kosong
- Output directory: `.`
- Domain: `breathesync-uji-tiup.vercel.app`
