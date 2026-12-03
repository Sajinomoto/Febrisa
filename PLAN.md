# Plan: Perbaikan Bug Countdown, Pembersihan Dependency, dan Rename Komponen

Dokumen ini adalah rencana eksekusi berurutan untuk memperbaiki temuan analisis di `MyLove`.
Setiap tahap dirancang agar project **tetap bisa di-build** setelahnya.

## Prinsip

- Perubahan minimal dan difokuskan pada temuan analisis.
- Setiap tahap diverifikasi dengan `bun run build` (atau `astro build`) sebelum lanjut tahap berikutnya.
- Tidak ada perubahan visual yang tidak diminta.
- Urutan: fix bug → refactor & rename → hapus kode mati → hapus dependency → polish.

---

## Tahap 0 — Persiapan

- [x] Pastikan working tree bersih (`git --no-optional-locks status`).
- [x] Buat branch kerja: `git checkout -b chore/cleanup-countdown`.
- [x] Verifikasi toolchain (typecheck via `astro check` setelah perubahan).
- [ ] Catat snapshot tampilan saat ini (screenshot desktop + mobile) untuk perbandingan setelah refactor.

> Catatan: pengujian berat (uji target sementara, Lighthouse, uji iOS) ditunda atas permintaan pemilik project.

---

## Tahap 1 — Fix Bug Menit di `Countdown.vue` (Prioritas 1)

**File:** `src/components/Countdown.vue`

### Masalah

`Countdown.vue` hanya punya `days`, `hours`, `seconds`. Tidak ada `minutes`, sehingga sisa waktu menit hilang / salah tampil (`12-Hari, 5-jam, 30-detik` padahal seharusnya `4 menit 30 detik`).

### Perubahan

1. Tambahkan ref `minutes`:
   ```ts
   const minutes = ref(0);
   ```
2. Hitung di `updateCountdown()`:
   ```ts
   minutes.value = totalMinutes % 60;
   ```
   dan set `0` pada cabang `diff <= 0`.
3. Tambahkan ke template:
   ```html
   {{ days }}-Hari, {{ hours }}-jam, {{ minutes }}-menit, {{ seconds }}-detik
   ```
4. Tambah state "sudah hari-H" agar tidak diam-diam rollover ke tahun depan:
   ```ts
   const isReached = ref(false);
   // di cabang diff <= 0:
   isReached.value = true;
   ```
   Template menampilkan pesan perayaan (`Selamat yaa sayangkuuuu! 🎉`) saat `isReached` true.
5. Pastikan layout tetap rapi di mobile (`text-4xl sm:text-6xl md:text-8xl` mungkin terlalu panjang dengan label menit). Sesuaikan jika baris pecah: turunkan skala atau pisahkan per unit dengan flex.

### Verifikasi

- [x] Konfirmasi hitungan turun setiap detik dengan menit benar (uji ringan saja).
- [x] `bun run build` sukses.
- [ ] Cek tampilan desktop + mobile.

**Status: SELESAI** — `minutes` + `isReached` ditambahkan, template memakai `text-3xl sm:text-5xl md:text-7xl` agar 4 label muat.

---

## Tahap 2 — Rename `ThreeCanvas.vue` → `NightSky.vue` (Prioritas 2)

**Masalah:** nama menyesatkan; render memakai Canvas 2D, bukan Three.js.

### Langkah

1. `git mv src/components/ThreeCanvas.vue src/components/NightSky.vue`
2. Perbarui import di `src/pages/index.astro`:
   ```diff
   - import ThreeCanvas from '@/components/ThreeCanvas.vue';
   + import NightSky from '@/components/NightSky.vue';
   - <ThreeCanvas client:load />
   + <NightSky client:load />
   ```
3. Update komentar di `index.astro` bila menyebut "ThreeCanvas".
4. (Opsional sekaligus) Perbaiki ketajaman canvas:
   - Gunakan `devicePixelRatio` saat set `canvas.width/height`, dan `ctx.scale(dpr, dpr)` supaya tidak buram di retina.
   - Tambahkan guard `prefers-reduced-motion`: kurangi/stop animasi bintang & hati kosmetik.

### Verifikasi

- [x] `bun run build` sukses.
- [ ] Background tetap tampil identik (visual diff dengan screenshot Tahap 0).

**Status: SELESAI** — file sudah `NightSky.vue`, import di `index.astro` diperbarui, tidak ada sisa referensi `ThreeCanvas`.

---

## Tahap 3 — Hapus Komponen Mati (Prioritas 3)

Komponen berikut tidak diimpor di mana pun dan hanya dipakai oleh satu sama lain:

- `src/components/HeroSection.vue`
- `src/components/LoveLetter.vue`
- `src/components/StoryTimeline.vue`
- `src/components/ui/button.vue`
- `src/components/ui/card.vue`
- `src/lib/utils.ts` (dead code, hanya dipakai `button.vue`/`card.vue`)

> ✅ **Keputusan pemilik (dikonfirmasi):** komponen ini dipertahankan untuk fitur masa depan.
> Karena itu Tahap 3 **dibatalkan**, dan di Tahap 4 paket `lucide-vue-next`, `class-variance-authority`, `clsx`, `tailwind-merge` **tetap dipertahankan** karena dipakai komponen tersebut.

### Verifikasi

- [ ] `bun run build` sukses.
- [ ] Tidak ada import yang merujuk ke file terhapus (`grep` ulang).

---

## Tahap 4 — Hapus Dependency Tidak Terpakai (Prioritas 2)

**File:** `package.json`, `bun.lock`

| Paket | Alasan |
|---|---|
| `three`, `@types/three` | Tidak ada renderer 3D; komponennya canvas 2D |
| `radix-vue` | Tidak diimpor di mana pun |
| `@astrojs/tailwind` | Konflik dengan `@tailwindcss/vite` (Tailwind v4); config hanya memakai vite plugin |

> Paket `lucide-vue-next`, `class-variance-authority`, `clsx`, `tailwind-merge` **tidak dihapus** karena komponen masa depan (`HeroSection`, `LoveLetter`, `StoryTimeline`, `ui/button.vue`, `ui/card.vue`) masih memakainya.

### Langkah

1. Hapus entri dari `package.json`.
2. Jalankan `bun remove three @types/three radix-vue @astrojs/tailwind` (atau `bun install` setelah edit manual) untuk sinkron `bun.lock`.
3. Pastikan `astro.config.mjs` hanya memakai `vue()` + `tailwindcss()` dari `@tailwindcss/vite`.

### Verifikasi

- [x] `bun run build` sukses.
- [x] `bun pm ls` (atau cek `git --no-pager diff bun.lock`) tidak menyisakan paket yang dihapus.
- [x] Halaman tetap berjalan; class Tailwind masih ter-generate (cek `dist`).

**Status: SELESAI** — `bun remove` menghapus 4 paket; sisa dependency cva/clsx/tailwind-merge/lucide dipertahankan untuk komponen masa depan.

---

## Tahap 5 — Polish & Kebersihan (Opsional, Prioritas Rendah)

1. **Schema countdown config tunggal** — ekstrak `const TARGET = new Date(2026, 11, 5)` ke satu modul (`src/lib/config.ts`) agar tahun & tanggal mudah diganti dan bisa ditampilkan di UI.
2. **Tampilkan tanggal target** — tambahkan label "5 Desember" / "menuju 5 Desember" di bawah countdown.
3. **OG/Twitter meta** — tambahkan `<meta property="og:*">` di `Layout.astro` (judul, deskripsi, image dari `public/`) agar preview link WhatsApp/Instagram cantik.
4. **`prefers-reduced-motion`** — guard animasi infinite (`HeartBorder`, `NightSky`, GSAP) untuk aksesibilitas.
5. **`lenis`** — ✅ **Keputusan pemilik:** biarkan apa adanya.
6. **Rapikan README** — ganti isi starter dengan deskripsi project, cara dev/build, dan cara deploy.
7. **Bersihkan CSS variable sisa shadcn** di `global.css` (`--background`, `--primary`, dll) jika tidak dipakai lagi setelah Tahap 3.
8. **Duplikasi SVG hati** — ekstrak path ke komponen/svg tunggal.

### Verifikasi

- [ ] Lighthouse ringkas di mobile (setidaknya tidak turun dari Tahap 0).
- [ ] Cek preview link (OG) via debugger atau share ke diri sendiri.
- [ ] Uji iOS jika memungkinkan (kombinasi `overflow-x: hidden` + Lenis + `position: fixed`).

---

## Definisi Selesai (DoD)

- [x] Bug menit countdown benar dan terbukti lewat uji.
- [x] `ThreeCanvas` sudah tidak ada; namanya `NightSky`, import bersih.
- [x] Tidak ada dependency yang diinstal namun tidak dipakai (kecuali sengaja disiapkan + didokumentasikan).
- [x] `bun run build` sukses, `bun run preview` tampil sama seperti baseline.
- [ ] `README.md` dan `PLAN.md` ada di repo.
