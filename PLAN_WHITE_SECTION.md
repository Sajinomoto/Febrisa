# Plan: Section Putih Slide-Up + Zoom-Out Scene Three.js

Branch kerja: `feat/countdown-finished`
Halaman target: `src/pages/isi.astro`

## Tujuan

Setelah halaman `/isi` (scene Three.js + teks mengetik), ada **section baru berwarna putih** yang terpisah. Ketika user scroll ke bawah:

1. Section putih **slide ke atas** (naik menutupi layar).
2. Scene Three.js **mengecil secara perlahan (zoom-out)** bersamaan.
3. Saat section putih menutupi scene, transisi selesai → konten section putih terlihat.

## Kondisi saat ini (hasil cek `isi.astro`)

- `html, body { overflow: hidden }` → halaman saat ini **tidak bisa di-scroll**.
- `.scene-layer` = `fixed inset-0 z-0` berisi `IsiPage` (Three.js).
- `.text-layer` = `fixed inset-0 z-50` (teks mengetik + hint).
- Scroll hint "[ Scroll down to continue ]" sudah ada tapi belum ada aksi scroll.
- `IsiPage`/`OceanNight` = canvas WebGL fullscreen, tanpa transform.

---

## Keputusan desain yang perlu konfirmasi

1. **Trigger animasi**: scroll (wheel/touch/drag) — konfirmasi. Alternatif: klik hint. Default: **scroll**.
2. **Pinned scroll**: gunakan scroll "pin" (halaman diam, animasi dikendalikan progress scroll) atau section putih benar-benar di-scroll normal? Default: **pin** (scene tetap, section putih slide menimpa).
3. **Isi section putih**: kosong dulu / placeholder, atau langsung isi teks? Default: **placeholder** (judul + ruang untuk konten berikutnya).
4. **Lama animasi**: progress scroll sepanjang 100vh; durasi visual mengikuti scroll. Default: **1 layar scroll** (100vh).
5. **Zoom-out scene**: skala 1 → ~0.8 (perlahan). Default: **1 → 0.82**.
6. **Setelah section putih menutupi**: user bisa scroll lagi ke konten section putih (normal scroll) — atau cukup berhenti. Default: **bisa scroll normal di dalam section putih**.
7. **Mobile**: dukung touch; hindari konflik dengan Lenis (halaman `/isi` tidak memakai Lenis — cek).

---

## Pendekatan teknis (rekomendasi)

**Opsi A — CSS scroll-driven animation (`animation-timeline: scroll()`)** ⚠️
- Ringan tanpa JS, tapi dukungan browser belum merata (Safari belum). Tidak dipilih sebagai utama.

**Opsi B — JS scroll progress + `requestAnimationFrame`/`IntersectionObserver`** ✅ (rekomendasi)
- Struktur:
  ```
  <div id="stage">                     ← tinggi 200vh (pin area)
    <main class="scene-layer">         ← fixed, diskalakan via transform
    <div class="text-layer">           ← fixed (bisa memudar saat mulai)
    <section class="white-section">    ← translateY, slide dari bawah
  </div>
  ```
- Scroll dalam `#stage` menggerakkan:
  - `.white-section`: `translateY` dari `100vh` → `0`.
  - `.scene-layer`: `transform: scale(1 → 0.82)` + `opacity` turun pelan.
  - `.text-layer`: `opacity` turun saat progress naik.
- `progress = clamp(scrollY / windowInnerHeight, 0, 1)`.
- Setelah `progress = 1`, section putih mengambil alih; konten section putih scrollable.
- Bisa pakai `position: sticky` untuk scene agar tetap selama perlengkapan.

**Opsi C — GSAP ScrollTrigger** ✅ (alternatif, sudah ada dependensi `gsap`)
- Lebih halus & kontrol easing. Karena `gsap` sudah terpasang, ini pilihan kuat.
- Deliverable: `ScrollTrigger` dengan `scrub: true` untuk sinkron scroll.

**Rekomendasi:** **Opsi B** (tanpa dependensi baru, ringan, cukup untuk 2 efek) kecuali Anda ingin sangat halus → **Opsi C (GSAP)**.

---

## Langkah kerja (Opsi B)

- [ ] Ubah `overflow: hidden` → atur per-layer agar scroll pin bekerja (body boleh scroll, tapi scene & teks `fixed`).
- [ ] Tambah `#stage` (tinggi `200vh`) sebagai ruang scroll.
- [ ] Tambah `<section class="white-section">` (posisi `fixed` bawah layar, `translateY(100%)`, isi putih).
- [ ] Script scroll (vanilla, seperti script typing): hitung `progress`, set:
  - `white-section.style.transform = translateY(...)`
  - `scene-layer.style.transform = scale(...)`
  - `text-layer.style.opacity = ...`
- [ ] `passive: true` listener scroll & `resize`.
- [ ] `prefers-reduced-motion`: langsung tampilkan (tanpa animasi, section putih di posisi akhir saat scroll).
- [ ] Pastikan hint "[ Scroll down to continue ]" tetap sinkron (muncul setelah typing; bisa menghilang saat mulai scroll).

---

## File yang akan disentuh

| File | Aksi |
|---|---|
| `src/pages/isi.astro` | Struktur `#stage`, `.white-section`, CSS animasi, script scroll |
| (opsional) `src/components/OceanNight.vue` | Tidak perlu diubah (zoom via CSS transform pada `.scene-layer`) |

---

## Verifikasi

- [ ] Scroll → section putih naik menutupi scene dengan mulus.
- [ ] Scene Three.js mengecil (zoom-out) bersamaan, perlahan.
- [ ] Scene tetap beranimasi (tidak freeze) selama transisi.
- [ ] Setelah putih penuh, konten putih terlihat & bisa di-scroll (jika ada isi).
- [ ] Mobile touch bekerja.
- [ ] `prefers-reduced-motion` aman.
- [ ] Tidak ada konflik dengan teks mengetik.
- [ ] Build sukses.
