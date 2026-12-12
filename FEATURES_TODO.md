# Ceklist Fitur — Poin 1 & 2

Status saat ini: **belum dibuat sama sekali** (diperiksa pada branch `feat/countdown-finished`).
Aset di `public/` saat ini hanya: `moon.png`, `pixel-moon*.png/jpg`, `ribbon-divider-pink.png`, `lovemailicon.svg`, `favicon.ico`, folder `fonts/`.

---

## Poin 1 — Ucapan selamat ("demis", selamat sudah menjalani hubungan, dll.)

Tujuan: pembuka setelah halaman countdown yang menyambut & merayakan perjalanan hubungan.

### 1.1 Keputusan desain & struktur
- [ ] Tentukan lokasi: bagian atas halaman `/isi` (overlay di atas scene Three.js) atau **halaman terpisah** `/sambutan`.
- [ ] Tentukan format: judul besar + paragraf ucapan, animasi masuk (fade/typing).
- [ ] Tentukan apakah ucapan muncul **sebelum** atau **setelah** teks "Under all the stars…" (Poin 8).
- [ ] Gunakan palet: putih / pink / ungu di atas hitam.

### 1.2 Isi teks (perlu dikonfirmasi pemilik)
- [ ] Judul/heading pembuka (isi teks final).
- [ ] Isi paragraf ucapan (isi teks final).
- [ ] Nama panggilan/nama penerima (sekarang tercantum "Febri Santi Wulandari" di countdown — tetap dipakai?).
- [ ] Nada bahasa: hangat personal, atau formal?
- [ ] Typo di brief: "demis" — konfirmasi maksud (mungkin "dennis"/"demis" nama? atau "selamat").

### 1.3 Implementasi
- [ ] Buat komponen `src/components/Greeting.vue` (teks + animasi masuk).
- [ ] Pasang di halaman terpilih.
- [ ] Animasi masuk (fade atau typing bila diminta).
- [ ] Responsif mobile & desktop.
- [ ] Hormati `prefers-reduced-motion`.

### 1.4 Verifikasi
- [ ] Tampil rapi di mobile & desktop.
- [ ] Tidak menutupi/menimpa scene bulan-laut secara mengganggu.
- [ ] Build sukses.
- [ ] Review visual oleh pemilik.

---

## Poin 2 — Foto bersama & kenangan

Tujuan: galeri kenangan dengan foto-foto berdua + keterangan.

### 2.1 Aset (perlu disiapkan pemilik) ⚠️ BLOCKER
- [ ] Kumpulkan foto → simpan ke `public/photos/` (mis. `public/photos/01.jpg`).
- [ ] Beri nama file rapi & konsisten.
- [ ] Sertakan **keterangan** per foto (judul/tanggal/cerita singkat) dalam format yang disepakati (lihat 2.2).
- [ ] Optimasi foto (ukuran wajar, mis. < 500KB, lebar maks ~1600px) — saya bisa bantu kompres.
- [ ] Jika ada foto sensitif/privasi, konfirmasi boleh dipakai.

### 2.2 Struktur data
- [ ] Tentukan bentuk data kenangan, contoh:
  ```ts
  interface Memory {
    src: string;      // /photos/01.jpg
    title: string;    // "Kencan pertama"
    date?: string;    // "2025-03-14"
    note?: string;    // cerita singkat
  }
  ```
- [ ] Simpan sebagai array di `src/lib/memories.ts` (mudah diedit tanpa sentuh komponen).
- [ ] Keputusan: chronological atau urutan kurasi manual?

### 2.3 Desain & UX
- [ ] Layout: grid galeri, slideshow/carousel, atau kolase scroll?
- [ ] Efek: hover zoom, parallax, atau klik untuk perbesar (lightbox).
- [ ] Gaya bingkai/tepi sesuai palet (putih/pink/ungu).
- [ ] Placeholder bila foto belum tersedia (agar bisa dikerjakan sebelum aset lengkap).
- [ ] Empty state / loading state.

### 2.4 Implementasi
- [ ] Komponen `src/components/MemoryGallery.vue`.
- [ ] (Opsional) lightbox komponen terpisah.
- [ ] Responsif & lazy-load gambar (`loading="lazy"`).
- [ ] A11y: alt text per foto, navigasi keyboard di lightbox.

### 2.5 Verifikasi
- [ ] Foto tampil tajam & tidak terdistorsi.
- [ ] Performa tetap baik dengan banyak foto.
- [ ] Mobile: scroll/tap bekerja.
- [ ] Build sukses.
- [ ] Review visual oleh pemilik.

---

## Catatan bersama untuk Poin 1 & 2
- Keduanya butuh **keputusan struktur navigasi**: dalam `/isi` (satu halaman) atau halaman terpisah. Menentukan "halaman terpisah" dulu lebih baik.
- Palet & gaya harus seragam dengan poin lain (3–8) — sebaiknya dibuat **token warna** lebih dulu.
- Konten teks (ucapan) dan aset (foto) adalah **blocker** — implementasi UI bisa paralel pakai placeholder.
