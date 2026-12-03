# Plan: Halaman "Countdown Habis" (Mode Selesai)

Branch: `feat/countdown-finished`
Basis: `chore/cleanup-countdown` (Countdown sudah punya `isReached` + warna pink)

## Ringkasan Permintaan

Saat waktu countdown mencapai **0 (0 hari, 0 jam, 0 menit, 0 detik)**:

1. Teks countdown tetap tampil sebagai `0-Hari, 0-jam, 0-menit, 0-detik`.
2. Teks bawah "**Mohon ditunggu yaa sayangkuuuu :D**" berubah menjadi "**Silahkan dibuka!**".
3. Di bawah teks itu muncul **pita (ribbon) berwarna ungu** (tanpa label/teks).
4. Saat pita **diklik**:
   - animasi pita **terpotong** (terbelah jadi dua bagian),
   - lalu **fade-to-black** satu layar penuh,
   - lalu **navigasi ke `/isi`** (untuk sementara: halaman kosong hitam).

Tujuan tahap ini: **struktur + interaksi dulu**, isi halaman berikutnya dikosongkan (hitam) sampai desainnya ditentukan.

---

## Keputusan (dikonfirmasi)

| # | Topik | Keputusan |
|---|---|---|
| 1 | Label pita | **Tanpa label** (polos) |
| 2 | Path tujuan | **`/isi`** |
| 3 | Halaman `/isi` | **Desain berbeda** dari halaman utama — tidak memakai `NightSky`/`HeartBorder`. Untuk sementara hitam kosong. |
| 4 | Overlay fade | Dibuat **di dalam komponen** (Opsi A) |

---

## Perilaku Data (State)

- `isReached` saat ini baru `true` ketika `diff <= 0`. Countdown memanggil `updateCountdown()` tiap detik, jadi bisa aktif di detik 0.
- **Masalah penting:** `getTargetDate()` melakukan rollover ke tahun depan begitu `now > target`. Artinya jendela `diff <= 0` **hanya sepersekian detik** dan mode selesai hampir tak pernah terlihat.
- **Perbaikan yang direncanakan:** buat jendela "selesai" yang jelas. Saat tanggal target tahun berjalan sudah lewat (dalam **hari yang sama** dengan tanggal target, mis. sepanjang 5 Desember), `isReached = true`. Rollover ke tahun depan baru dilakukan setelah hari itu berakhir.
  - Implementasi (di `Countdown.vue` / helper tanggal):
    - Hitung `target` (hari ini s.d. sampai target).
    - Jika `now` dalam rentang `[target, target + 1 hari)`, tampilkan 0 & `isReached = true`.
    - Jika `now` >= `target + 1 hari`, geser target ke tahun berikutnya (perilaku lama).
- Teks countdown **tidak berubah** (tetap format `X-Hari, ...` dengan angka `0`), bukan diganti "Hari ini waktunya!".
  - Perubahan: hapus blok `v-else` "Hari ini waktunya! 🎉" di template, `<h1>` countdown selalu tampil.
- Pesan bawah:
  - `!isReached` → "Mohon ditunggu yaa sayangkuuuu :D"
  - `isReached` → "**Silahkan dibuka!**"

---

## Komponen Baru: `PurpleRibbon.vue`

**File:** `src/components/PurpleRibbon.vue`

Tanggung jawab: pita ungu yang bisa diklik dan mengelola urutan animasi klik + fade.

### Tampilan (default)
- **Pita panjang** membentang horizontal (batang kiri & kanan) dengan **simpul bow di tengah** — mengikuti referensi gambar (tali seperti pita hadiah, bukan potongan pendek).
- Ungu: gradasi `purple-500 → purple-700 → purple-900`, kelopak bow `violet-600`.
- Simpul bow di tengah, plus simpul tengah yang menyusut saat animasi.
- State hover: batang sedikit terangkat; `cursor: pointer`.
- **Tanpa label** dan **tanpa ikon**.

### Interaksi klik → urutan animasi (GSAP)
1. **Klik** → kunci input (cegah double trigger).
2. **Terpotong**: pita terbelah jadi dua bagian (kiri & kanan) bergeser ke luar + rotasi sedikit, disertai flash garis "gunting" tipis di tengah. ±0.5s.
3. **Fade to black**: overlay hitam fullscreen (`fixed inset-0 z-[100]`), `opacity 0 → 1`, ±0.6s.
4. **Navigasi**: setelah fade selesai, `window.location.href = '/isi'`.

### API komponen
- Props: `href` (default `/isi`).
- Emit: tidak perlu (navigasi ditangani sendiri di dalam komponen) — atau emit `open` bila ingin `Countdown.vue` yang mengontrol. **Default plan:** navigasi di dalam komponen, tanpa emit.
- Overlay fade adalah elemen di dalam komponen (Opsi A).

### Accessibility
- Dirender sebagai `<button type="button">` dengan `aria-label="Buka halaman selanjutnya"` (label visual tetap kosong).
- Hormati `prefers-reduced-motion`: gunakan fade singkat tanpa animasi potong.

---

## Alur Fade & Navigasi

**Opsi A (dipakai):** overlay fade di dalam `PurpleRibbon.vue`.
- `<div class="fixed inset-0 z-[100] bg-black opacity-0 pointer-events-none">`
- GSAP tween `opacity → 1`, lalu `window.location.href = props.href`.
- Keluarnya dari halaman utama menutup animasi; halaman `/isi` sendiri hitam sehingga transisi terasa mulus.
- Aman terhadap Lenis (`pointer-events` diatur, overlay menutup seluruh layar saat fade).

---

## Halaman Tujuan: `src/pages/isi.astro`

- **Desain berbeda** — tidak memakai `NightSky`, `HeartBorder`, ribbon, atau `Countdown`.
- Untuk sementara: halaman **hitam kosong**.
- Minimal HTML: `<html lang="id"><body class="bg-black min-h-screen">` (tidak memakai `Layout.astro` bila Layout membawa elemen dekoratif; Layout saat ini hanya metatag + script Lenis, jadi boleh dipakai asal body di-override `bg-black`, tetapi **tanpa** slot dekoratif). **Default plan:** halaman mandiri tanpa `Layout` agar benar-benar terpisah.
- Nanti akan diisi ucapan/surat/galeri dengan desain baru.

---

## Perubahan Berkas

| File | Aksi |
|---|---|
| `src/components/Countdown.vue` | Ubah state `isReached` (hapus blok "Hari ini waktunya!", pesan bawah jadi "Silahkan dibuka!"), perbaiki logika jendela selesai, render `<PurpleRibbon>` saat reached |
| `src/components/PurpleRibbon.vue` | **Baru** — pita ungu polos + animasi potong + fade + navigasi ke `/isi` |
| `src/pages/isi.astro` | **Baru** — halaman hitam mandiri |

---

## Urutan Eksekusi

- [x] **Langkah 1** — `Countdown.vue`: rapikan state `isReached` (countdown selalu tampil `0`, pesan bawah "Silahkan dibuka!"), perbaiki jendela "selesai" (sepanjang hari target tetap selesai, rollover sesudahnya).
- [x] **Langkah 2** — Buat `PurpleRibbon.vue` (tampilan pita polos + hover + button a11y).
- [x] **Langkah 3** — Animasi: bow terlepas (kelopak jatuh + simpul menyusut) → batang pita melar menjauh → fade-to-black → navigasi ke `/isi`.
- [x] **Langkah 4** — Tampilkan `PurpleRibbon` hanya saat `isReached` di `Countdown.vue`.
- [x] **Langkah 5** — Buat `src/pages/isi.astro` (hitam kosong, mandiri).
- [x] **Langkah 6** — Build & cek visual (`bun run build` sukses, 2 page).

## Verifikasi

- [ ] Saat `isReached` true → countdown menampilkan `0-Hari, 0-jam, 0-menit, 0-detik`.
- [ ] Pesan bawah menjadi "Silahkan dibuka!".
- [ ] Pita ungu polos tampil hanya saat selesai.
- [ ] Klik pita → potong (terbelah) → fade hitam → pindah ke `/isi` (halaman hitam).
- [ ] Klik ganda tidak memicu navigasi dua kali.
- [ ] Jendela "selesai" bertahan sepanjang hari target (bukan sepersekian detik).
- [ ] `bun run build` sukses.

---

## Opsional (belum diimplementasi, perlu keputusan)

- **Debug preview** `?finished=1`: ✅ **sudah dipasang** — memaksa `isReached` true untuk mencoba tampilan tanpa menunggu tanggal. Pakai `/?finished=1`. Bisa dihapus sebelum deploy akhir.
- **Isi halaman `/isi`**: desain baru (ucapan, surat, galeri).
- **Warna pita**: default ungu; bisa digelapkan (`purple-700`) bila terlalu terang.
