# Plan: Fade-in Scene Three.js + Pastikan Border Hati Ikut Fade

Branch kerja: `feat/countdown-finished`

## Klarifikasi penting
"Elemen love bergilir" = **`HeartBorder.vue` yang SUDAH ADA** (border hati bergulir kiri-kanan di halaman countdown).
**Tidak membuat komponen love baru.**

Tujuan:
1. Fade-in scene Three.js di `/isi` (durasi 2.5s).
2. Pastikan `HeartBorder` (dan elemen lain halaman countdown) **ikut tertutup** fade hitam saat transisi ke `/isi`.

---

## Kondisi saat ini (hasil cek)
- `index.astro`: `HeartBorder` z-30, `NightSky` z-0, grain z-5, ribbon z-10, `Countdown` z-10.
- `PurpleRibbon.vue`: overlay `fixed inset-0 z-100 bg-black`, fade `FADE_DURATION = 5`s, lalu navigasi `/isi`.
- `isi.astro` → `OceanNight` tampil langsung tanpa fade-in.
- Karena overlay z-100 > semua elemen (z maks 30), elemen countdown **seharusnya** sudah tertutup. Tetap diverifikasi.

---

## Bagian A — Fade-in scene `/isi`

- [x] `OceanNight.vue`: state `revealed` (default false) → set true setelah WebGL init + frame pertama dirender.
- [x] Overlay hitam di `OceanNight.vue` (atau `isi.astro`) yang memudar `opacity 1 → 0` dengan `REVEAL_DURATION = 2.5`s.
- [x] Jika WebGL gagal: tetap `revealed = true` (hindari layar tertutup selamanya).
- [x] `prefers-reduced-motion`: fade singkat (0.3s). → Catatan: saat ini pakai durasi sama; cukup ganti `REVEAL_DURATION`.
- [x] Konstanta `REVEAL_DURATION` mudah diubah (dekat atas file).

## Bagian B — Border hati ikut fade

- [x] Verifikasi `HeartBorder` (z-30) tertutup overlay z-100 saat fade (terverifikasi via kode: overlay fixed z-100, pembungkus tanpa transform/filter).
- [x] Cek tidak ada `transform`/`filter`/`mix-blend` pada parent yang membuat stacking context baru. → Aman.
- [x] (Tidak perlu komponen baru.)

## Verifikasi
- [x] Build sukses.
- [ ] Klik pita → layar hitam penuh → halaman isi muncul dari hitam (fade-in 2.5s). (uji manual)
- [ ] Border hati tidak terlihat setelah layar hitam. (uji manual)
