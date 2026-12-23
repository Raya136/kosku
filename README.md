# KosKu — Patungan, Piket, dan Stok Kos

KosKu adalah aplikasi web kecil untuk satu kos (rumah kos/boarding house):
mencatat tagihan bersama dan membaginya secara adil, mengatur giliran piket
mingguan, dan memantau stok barang bersama — dalam satu halaman, tanpa akun
dan tanpa server.

Dibuat untuk **Cosmo Hacks 2026, divisi College+**.

## Fitur

- **Beranda** — ringkasan satu layar: tagihan bulan ini, siapa yang belum
  lunas, piket minggu ini, stok yang menipis, dan jatuh tempo terdekat.
- **Patungan** — catat tagihan bersama (siapa yang menalangi, siapa saja
  pesertanya), bagi rata atau nominal per orang. Uang selalu rupiah bulat;
  kalau nominal tidak habis dibagi, sisa pembagiannya diberikan satu rupiah
  per orang mulai dari peserta paling awal, jadi bagian tiap orang selalu
  berjumlah persis nominal tagihan. Saldo bersih semua anggota selalu
  berjumlah nol.
- **Penyelesaian ringkas** — saldo dirapikan dari yang terbesar dulu menjadi
  transfer yang jelas, paling banyak *n−1* transfer untuk *n* anggota yang
  saldonya tidak nol. Transfer bisa ditandai sudah dibayar dan masuk
  riwayat pembayaran.
- **Piket** — tugas berputar otomatis tiap minggu antaranggota, jadi dalam
  satu putaran penuh setiap orang kebagian setiap tugas sama banyak. Tugas
  bisa ditandai selesai atau gilirannya ditukar; keduanya tercatat di
  riwayat. Tugas bisa ditambah dan dihapus.
- **Stok** — barang bersama dengan ambang minimum. Barang yang jumlahnya
  mencapai atau di bawah ambang otomatis masuk daftar belanja. Setelah
  dibeli, pembelian dicatat di aplikasi: stok bertambah dan biayanya
  langsung menjadi tagihan patungan semua anggota.
- **Pengaturan** — kelola anggota kos, jatuh tempo berkala (sewa, internet,
  dan sebagainya) dengan hitung mundur di Beranda, bahasa antarmuka
  Indonesia/Inggris, serta ekspor/impor JSON.
- **Animasi** — Fade Up dan Stagger saat konten masuk layar, dan transisi
  Shared Axis saat berpindah halaman mengikuti urutan menu. Semua animasi
  menghormati pengaturan *prefers-reduced-motion*.

## Menjalankan secara lokal

Tidak ada build step. Cukup buka `index.html` di browser, atau jalankan
server statis sederhana dari folder ini:

```sh
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Situs ini juga bisa di-host apa adanya di layanan hosting statis mana pun
(misalnya GitHub Pages) karena hanya terdiri dari file statis.

## Teknologi

- Satu file `index.html`: HTML, CSS, dan JavaScript vanilla (tanpa
  framework, tanpa bundler), plus satu gambar latar hero Beranda di
  `assets/hero-kos.webp` (ilustrasi kos yang dibuat dengan bantuan AI).
- Font Public Sans dan Source Serif 4 dimuat dari Google Fonts, dengan
  fallback font sistem bila tidak ada koneksi.
- Tidak ada backend, database, atau akun.

## Data

- Semua data hanya tersimpan di `localStorage` browser yang dipakai.
  Tidak ada data yang dikirim ke server mana pun.
- Saat pertama dibuka, KosKu menampilkan **data contoh** (anggota dan angka
  fiktif) yang diberi label jelas "DATA CONTOH" / "SAMPLE DATA", supaya
  hitungannya bisa langsung dicoba. Data contoh bisa direset, atau mulai
  dari kosong, lewat Pengaturan.
- Karena data hanya ada di browser, gunakan **Ekspor JSON** di Pengaturan
  untuk membuat cadangan, dan **Impor JSON** untuk memulihkannya di browser
  atau perangkat lain.

## Pengungkapan penggunaan AI

Proyek ini dibangun dengan bantuan AI (Muse) untuk penulisan dan
penyempurnaan kode, diarahkan dan ditinjau oleh penulis. Keputusan produk,
pengujian, dan isi data contoh adalah tanggung jawab penulis.

## Lisensi

[MIT](LICENSE) © 2026 Rayesh Putra Nugraha

---

*English summary: KosKu is a small, serverless web app for one boarding
house — shared-bill splitting in whole rupiah (balances always sum to
zero, settlement in at most n−1 transfers), fair weekly chore rotation,
and shared-stock tracking with an automatic shopping list. It runs from a
static `index.html` (plus one AI-generated hero image in `assets/`),
stores data only in the browser's
`localStorage`, and ships with clearly labeled sample data. Built for
Cosmo Hacks 2026 (College+ division) with AI assistance, as disclosed
above.*
