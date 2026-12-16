# PRD — Distribusi Susu QC

## 1. Latar Belakang & Tujuan
Setiap bulan, tim QC menerima jatah susu dari kantor dalam satuan **kotak** (1 kotak = 20 pcs) dengan 3 varian rasa: **Coklat**, **Putih**, dan **Stroberi**.  
Alat ini dibuat untuk menggantikan pencatatan manual saat:
1. Mendata stok susu masuk per rasa.
2. Mencatat siapa saja anggota QC yang request beserta pilihan rasanya.
3. Menghitung pembagian susu secara adil dan otomatis.
4. Memandu proses **packing** secara berurutan agar cepat, akurat, dan bebas salah hitung.

## 2. Pengguna Target
- Koordinator / PIC Packing & Distribusi Susu Divisi QC.

## 3. Fitur Utama & Alur Halaman

### Halaman 1: Stok & Ringkasan
- Pilih **Periode Bulan** (`YYYY-MM`).
- Input jumlah stok per rasa dalam satuan **kotak** (`@20 pcs`): Coklat, Putih, Stroberi.
- Konversi otomatis ke satuan **pcs**.
- Ringkasan: Total Stok (`pcs` & `kotak`), Jumlah Anggota Request, Total Terbagi (`pcs`), Sisa Stok (`pcs`), dan Progress Packing (`%`).
- Tombol **Reset Bulan Ini** untuk membersihkan request dan checklist packing periode sebelumnya.

### Halaman 2: Request Anggota
- Tambah anggota baru (Nama, Departemen/Bagian QC).
- Pencarian anggota berdasarkan nama atau departemen.
- Pilihan **Request Rasa** per anggota: `Tidak Request`, `Coklat`, `Putih`, atau `Stroberi`.
- Hapus anggota dari daftar.

### Halaman 3: Data Pembagian (Otomatis)
- Tabel terpisah yang **terisi otomatis** setiap kali stok atau request berubah.
- Kolom: No, Nama, Departemen, Status Request, **Coklat (pcs)**, **Putih (pcs)**, **Stroberi (pcs)**, dan **Total (pcs)**.
- Algoritma pembagian:
  - Membagi rata stok tiap rasa ke anggota yang memilih rasa tersebut.
  - Jika stok rasa tertentu habis sementara rasa lain masih tersisa, anggota yang belum kebagian dialihkan otomatis ke rasa yang masih tersedia dengan catatan transparan.
- Dukungan **Cetak / Print**.

### Halaman 4: Produksi (Packing)
- Tampilan **berurutan satu per satu** (stepper) untuk fokus saat packing.
- Menampilkan: Urutan (`1 dari N`), Nama, Departemen, Status Request, rincian **3 kotak rasa** (`Coklat`, `Putih`, `Stroberi`), dan tombol **Tandai Selesai & Lanjut**.
- Navigasi cepat:
  - Tombol **Sebelumnya / Berikutnya** dan keyboard `ArrowLeft` / `ArrowRight`.
  - `Space` / `Enter` untuk menandai selesai dipacking dan otomatis lanjut ke orang berikutnya.
  - `Cmd+F` / `/` untuk mencari nama dan langsung lompat ke kartu anggota tersebut.
  - Daftar antrean di bagian bawah untuk lompat ke urutan tertentu.

## 4. Penyimpanan Data
- Disimpan secara lokal di browser (`localStorage`) agar ringan, instan, dan dapat di-hosting sebagai static web app (GitHub Pages / Cloudflare Pages / Netlify).
