# Rencana Implementasi Section (Foto&Surat, Musik, QNA, ASCII)

Branch: `feat/countdown-finished`
Status: **RENCANA — belum diimplementasi.**

Struktur `/isi` (urut): Hero (Three.js + typing) → Foto dan Surat → Musik → QNA → *transisi* → ASCII #1 → ASCII #2.
Palet: Ghost White `#F8F8FF`, Amethyst `#9966CC`, hitam `#050508`.

## Keputusan dari pemilik (dikonfirmasi)
1. **Surat berisi teks + foto**, semuanya **di dalam modal**.
2. **Modal musik**: posisi sesuai referensi — cover + piringan di tengah, play/pause ala Spotify di bawah, list musik di samping kanan.
3. **QNA**: dropdown, default tertutup, sesuai penjelasan.

---

## 0) Arsitektur & fondasi bersama

- [ ] **Komponen modal generik** `Modal.vue`: overlay + panel + tombol X, `role="dialog"`, `aria-modal`, focus trap, tutup via X / Esc / klik backdrop.
- [ ] **Scroll lock** saat modal terbuka (karena halaman scroll panjang). Perhatian: halaman `/isi` memakai ScrollTrigger — kunci scroll tanpa merusak ScrollTrigger (mis. `document.body.style.overflow` + `ScrollTrigger.refresh()` setelah tutup, atau overlay `position:fixed`).
- [ ] Modal di-`Teleport` ke `body` agar tidak terpengaruh transform/z-index section.
- [ ] Konsistensi gaya: warna panel (Ghost White / Amethyst), sudut, shadow.
- [ ] Diletakkan sebagai komponen Vue dan di-mount ke section via island (`client:visible` agar ringan, hanya hydrate saat terlihat).

**Struktur folder usulan:**
```
src/components/isi/
  Modal.vue
  MailLetter.vue
  MusicModal.vue
  QnaList.vue
  LavenderAscii.vue
```

---

## 1) Foto dan Surat — Mail + Modal (Letter berisi teks + foto)

### Perilaku
- [ ] Tampil sebuah **amplop** (SVG) dengan animasi mengambang/hover.
- [ ] Klik → **flap amplop membuka** (rotasi) → lalu **modal surat** muncul (teks + **foto-foto** di dalam modal).
- [ ] Tombol **X** di kanan atas modal → modal **fade-out perlahan** → **amplop menutup** kembali (animasi terlihat).

### Implementasi
- [ ] `MailLetter.vue`: SVG amplop + state buka/tutup + animasi flap (GSAP/CSS) + trigger modal.
- [ ] `Modal.vue`: wadah surat; isi = paragraf surat + galeri **foto**.
- [ ] Foto: `loading="lazy"`, layout grid/flex + keterangan opsional; klik foto → lightbox (opsional).
- [ ] Urutan animasi buka: flap up → panel modal fade/scale-in. Tutup: panel fade-out → flap down.
- [ ] A11y: fokus ke modal saat buka, kembali ke amplop saat tutup.

### Butuh dari pemilik (BLOCKER)
- [ ] **Teks surat** (final).
- [ ] **Foto** untuk di dalam modal → taruh di `public/letter/` (mis. `foto-01.jpg`), sebutkan caption bila ada.

---

## 2) Musik — Modal Player (layout sesuai referensi)

### Perilaku
- [ ] Teks: **"Music that make me remember you:"**
- [ ] Tombol: **"See the lists"** → buka modal lebar.

### Layout modal (3 area, sesuai referensi)
```
┌───────────────────────────────┬───────────────┐
│   [cover + piringan berputar] │  list musik   │
│            (tengah)           │  (kanan)      │
├───────────────────────────────┴───────────────┤
│          play/pause (style Spotify)           │
└───────────────────────────────────────────────┘
```
- [ ] **Tengah**: cover album + **piringan hitam berputar** (foto lagu di tengah piringan, CSS `rotate` infinite, pause saat tidak play).
- [ ] **Bawah**: tombol **play/pause** ala Spotify (ikon + progress bar opsional).
- [ ] **Kanan**: **list lagu**; klik item → ganti cover & piringan, ganti lagu.
- [ ] Audio: `<audio>`; autoplay diblokir → mulai setelah klik play.

### Implementasi
- [ ] `MusicModal.vue` + data lagu di `src/lib/tracks.ts`.
- [ ] State: track aktif, playing/paused. Piringan berputar hanya saat playing.
- [ ] Responsif: di mobile, list pindah ke bawah/atas piringan.

### Butuh dari pemilik (BLOCKER)
- [ ] **Daftar lagu** (judul, artis).
- [ ] **File lagu** (mp3) → `public/music/…` (mis. `lagu-01.mp3`).
- [ ] **Cover** per lagu → `public/music/covers/…` (mis. `cover-01.jpg`).

---

## 3) QNA — Dropdown (accordion)

### Perilaku
- [ ] Daftar pertanyaan berbentuk **dropdown**, **default tertutup**.
- [ ] Klik pertanyaan → expand jawaban (animasi tinggi/rotate ikon); klik lagi → tutup.
- [ ] Keputusan: **satu terbuka sekaligus** (accordion) — default asumsi ini.

### Implementasi
- [ ] `QnaList.vue`: data Q&A, state `openIndex`.
- [ ] Animasi expand (height auto via GSAP/`grid-template-rows`), ikon chevron berputar.
- [ ] A11y: `button` + `aria-expanded`, `aria-controls`.

### Butuh dari pemilik (BLOCKER)
- [ ] **Daftar pertanyaan + jawaban**.

---

## 4) ASCII — Lavender Interaktif

### Perilaku
- [ ] Art **ASCII lavender** berwarna **ungu**, di latar **hitam**.
- [ ] Bunga **bergoyang/mengikuti** posisi kursor user (tangkai melengkung ke arah kursor, kelopak berayun halus).

### Implementasi
- [ ] `LavenderAscii.vue`: render ASCII sebagai baris teks (monospace ungu) atau grid karakter; animasi berbasis `requestAnimationFrame`.
- [ ] Interaksi: hitung vektor kursor relatif terhadap bunga → terapkan skew/offset pada baris tangkai & kelopak (pendulum halus dengan damping).
- [ ] `prefers-reduced-motion`: statis.
- [ ] Mobile: interaksi sentuh; fallback diam.

### Butuh dari pemilik
- [ ] Silakan pilih: (a) saya buat draf ASCII lavender, atau (b) Anda beri art ASCII sendiri.
- [ ] Intensitas interaksi (halus/sedang).

---

## Urutan eksekusi usulan
1. Fondasi: `Modal.vue` + scroll lock + struktur `components/isi/`.
2. **Foto dan Surat** (amplop + modal surat + foto).
3. **Musik** (modal player + data lagu).
4. **QNA** (accordion).
5. **ASCII lavender** (interaktif).

## Catatan & risiko
- **ScrollTrigger vs modal**: saat modal buka, kunci scroll halaman; setelah tutup, `ScrollTrigger.refresh()` agar animasi tidak kacau.
- **Aset** adalah blocker utama (surat/foto, lagu/cover, QNA). UI bisa dibangun dengan placeholder lebih dulu.
- **Performa**: island `client:visible` agar modal/animasi hanya aktif saat section terlihat.
- Semua komponen di `src/components/isi/` dan di-mount ke section di `src/pages/isi.astro`.
