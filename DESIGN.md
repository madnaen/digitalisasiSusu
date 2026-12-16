# DESIGN.md — Distribusi Susu QC

## 1. Identitas & Kepribadian
- **Karakter**: Utilitarian, tenang, presisi, dan bebas distraksi (alat kerja operasional).
- **Bahasa Visual**: Bersih, terstruktur, kontras tinggi untuk keterbacaan cepat saat packing di lapangan/kantor.
- **Anti-Slop**:
  - **Tanpa emoji** di seluruh antarmuka (R-04).
  - **Tanpa gradien dekoratif, glow, atau glassmorphism** (R-01, R-10, R-13).
  - **Tanpa kartu seragam yang menumpuk** — setiap halaman hanya menampilkan komponen yang dibutuhkan tugasnya (C-3).

## 2. Palet Warna
- **Latar Utama (`--bg`)**: `#fafafa` (putih hangat netral)
- **Permukaan Kartu (`--surface`)**: `#ffffff` dengan border tipis `#e4e4e7`
- **Teks Utama (`--text`)**: `#18181b`
- **Teks Sekunder (`--muted`)**: `#71717a`
- **Aksen Utama (`--accent`)**: `#18181b` (monokrom tegas untuk navigasi aktif & CTA utama)
- **Aksen Fungsional**:
  - **Sukses / Sudah Dipacking**: `#16a34a` / latar `#f0fdf4`
  - **Coklat**: `#b45309` / latar `#fef3c7`
  - **Stroberi**: `#be185d` / latar `#fce7f3`
  - **Putih**: `#18181b` / latar `#f4f4f5`

## 3. Tipografi & Hierarki
- **Font**: System sans-serif (`-apple-system, BlinkMacSystemFont, "Inter", "Segoe UI", Roboto, sans-serif`).
- **Judul Halaman**: `24px`, `700`, tracking `-0.02em`.
- **Angka Utama (Stok / Qty Packing)**: `24px–28px`, `700` agar terbaca sekilas dari jarak meja packing.
- **Label**: `12px`, `600`, uppercase ringan (`0.04em`) untuk membedakan metadata dari nilai.

## 4. Tata Letak & Navigasi
- **Sidebar Kiri (Desktop) / Top Bar (Mobile)**:
  - 4 halaman terpisah agar tidak penuh sesak:
    1. `Stok & Ringkasan`
    2. `Request Anggota`
    3. `Data Pembagian`
    4. `Produksi (Packing)`
- **Mode Produksi**:
  - Menggunakan pola **Stepper Fokus** (1 kartu besar di tengah + tombol kiri/kanan + antrean ringkas di bawah) agar operator packing tidak salah melihat baris.
  - Mendukung penuh navigasi keyboard (`ArrowLeft`, `ArrowRight`, `Space`, `Enter`, `Cmd+F`, `/`).
