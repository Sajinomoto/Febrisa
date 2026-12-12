# Plan: Teks di Halaman `/isi` (Ucapan + Efek Mengetik)

Branch kerja: `feat/countdown-finished`

## Acuan (dari brief fitur poin 8)

> Ada ucapan untuknya pada halaman pertama setelah halaman countdown. Halaman dimuat dengan Three.js berisi bulan indah di lautan, lalu muncul tulisan:
>
> **"Under all the stars, the moon is still the one my eyes find first."**
>
> dengan efek mengetik seperti di komputer.

Palet: putih / pink / ungu / hitam.

---

## Kondisi saat ini

- `/isi` = `OceanNight` (Three.js: bulan, bintang, laut). **Belum ada teks apa pun.**
- Fade-in scene sudah ada (`REVEAL_DURATION = 2.5s`, delay 0.15s).
- Belum ada komponen teks / efek mengetik.
- Font yang tersedia di `public/fonts/`: `Romance Delighter` (script), `Onigiri Squishy`. Font monospace sistem tersedia via CSS.

---

## Keputusan yang perlu dikonfirmasi

1. **Teks = satu baris kalimat itu saja**, atau ada baris tambahan (sapaan/ucapan selamat dari Poin 1)?
2. **Posisi**: tengah layar (di atas laut), atau bawah-tengah (di atas air), atau atas?
3. **Gaya mengetik**:
   - a) muncul huruf demi huruf dengan **kursor berkedip** (|) — paling "seperti komputer".
   - b) muncul huruf demi huruf tanpa kursor.
4. **Kecepatan**: ms per huruf (default ~70ms), total ±4 detik untuk kalimat tersebut.
5. **Setelah selesai mengetik**: diam, kursor hilang, lalu (opsional) pindah ke bagian berikutnya (foto/QnA) atau cukup diam.
6. **Setelah selesai mengetik**, ada **scroll hint** ("scroll ke bawah") atau tidak?
7. **Font**: monospace sistem (terminal) atau `Onigiri Squishy` (lucu) — default monospace agar terasa "komputer".
8. **Warna teks**: putih dengan glow pink/ungu tipis — sesuai? 
9. **Timer**: mulai mengetik **setelah fade-in scene selesai** (2.5s) atau bersamaan? Default: setelah fade-in.

---

## Rencana Implementasi

### 1. Komponen `TypingText.vue`
- Props:
  - `text: string` — kalimat yang diketik.
  - `speed?: number` — ms per karakter (default 70).
  - `startDelay?: number` — jeda sebelum mulai (default 0).
  - `showCaret?: boolean` — kursor berkedip (default true).
  - `class?` — kelas styling dari parent.
- Perilaku:
  - Mengetik karakter per karakter (termasuk jeda kecil di tanda baca, opsional).
  - Kursor `|` berkedip selama mengetik; hilang setelah selesai (prop opsional untuk tetap ada).
  - Emit `done` saat selesai.
  - Cleanup timer di `onBeforeUnmount`.
  - Hormati `prefers-reduced-motion`: langsung tampilkan teks penuh.

### 2. Integrasi ke halaman `/isi`
- [ ] Tambah elemen teks **di atas** canvas Three.js (overlay HTML, `pointer-events-none`), posisi sesuai keputusan.
- [ ] Teks mulai **setelah fade-in scene selesai** (pakai waktu `REVEAL_DURATION` + `REVEAL_DELAY`).
- [ ] Styling: warna putih, glow tipis pink/ungu (text-shadow), responsif (ukuran di mobile).
- [ ] Kontras tetap terbaca di atas scene gelap (bisa diberi backdrop-blur ringan bila perlu).

### 3. Opsi lanjutan (opsional, di luar scope minimal)
- [ ] Pindah otomatis ke konten berikutnya setelah teks selesai (butuh struktur halaman/scroll).
- [ ] Scroll hint muncul setelah teks selesai.

---

## Struktur file yang akan disentuh

| File | Aksi |
|---|---|
| `src/components/TypingText.vue` | **Baru** — komponen efek mengetik |
| `src/pages/isi.astro` | Tambah wrapper overlay teks di atas `<OceanNight />` |
| (opsional) `src/components/OceanNight.vue` | Emit `ready` saat fade-in selesai, agar timing teks akurat |

---

## Verifikasi

- [ ] Teks muncul dengan efek mengetik setelah scene ter-fade-in.
- [ ] Kursor berkedip & hilang setelah selesai.
- [ ] Ukuran terbaca baik di mobile & desktop.
- [ ] `prefers-reduced-motion`: teks langsung tampil.
- [ ] Tidak mengganggu interaksi/animasi scene.
- [ ] Build sukses.
