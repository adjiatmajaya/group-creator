# Group Creator (Pengacak Kelompok, Piket & Upacara)

Web app statis berbasis HTML, CSS, dan JavaScript murni untuk membagi kelompok belajar (lengkap dengan ketua otomatis & pembagian tugas), jadwal piket mingguan, serta susunan petugas upacara secara adil tanpa pengulangan berlebih, siap dibagikan ke WhatsApp atau disimpan sebagai PDF.

## Fitur

- **Pemilih Mode di Atas:** pilih mode **Kelompok**, **Piket mingguan**, atau **Upacara** langsung di bawah subjudul sebelum mengisi data.
- **Mode Kelompok:**
  - Bagi berdasarkan jumlah kelompok atau jumlah anggota per kelompok.
  - **Ketua Kelompok Otomatis:** dipilih secara acak dan adil (riwayat ketua dicatat lokal agar semua anggota kebagian kesempatan), ditandai dengan stabilo + badge **Ketua**, dan ditempatkan di urutan paling atas.
  - **Daftar Tugas Opsional:** bagi tugas secara merata ke anggota yang hadir.
- **Mode Piket Mingguan:** pilih hari piket (Senin–Minggu) dan tambahkan daftar tugas opsional untuk dibagi merata.
- **Mode Upacara:**
  - **Pemisahan Kolom Cowo & Cewe:** memastikan pembagian petugas akurat sesuai ketentuan (Protokol & Drigen wajib cewe; Doa, Pancasila & Pemimpin Upacara wajib cowo; UUD & Janji Pelajar bebas).
  - **Aturan Pleton 1, 2 & 3:** pilih bebas antara **Campur**, **Full Cowo**, atau **Full Cewe**.
  - **Tampilan Bersih & Kapitalisasi Otomatis:** kolom *Judul* dan *Jangan disatukan* otomatis disembunyikan pada mode Upacara, serta huruf depan nama otomatis dirapikan menjadi kapital.
  - **Info Tambahan Opsional:** *Kelas*, *Tanggal Upacara*, *Pembina Upacara* (manual), *Lagu Wajib Nasional*, dan *Link / URL Lagu* (otomatis dilampirkan di bagian akhir teks WhatsApp).
- **Anti Pasangan & Peran Berulang:** riwayat pasangan, kelompok utuh, tugas, dan ketua dicatat saat menekan **Kunci hasil**.
- **Siswa Tidak Hadir & Alasan Izin:** siswa tidak hadir tetap masuk hitungan pada mode Kelompok/Piket dengan penanda miring/abu-abu, tetapi tidak diberi tugas, tidak dipilih sebagai ketua, dan tidak dicatat ke riwayat. Mendukung format `"kutip"`, `(kurung)`, maupun ` - `.
- **Aturan Jangan Disatukan:** pisahkan pasangan nama tertentu secara otomatis pada mode Kelompok & Piket (contoh: `Andi, Budi`).
- **Siap Bagikan (WhatsApp & PDF):** **Salin untuk WhatsApp**, **Kirim ke WhatsApp**, dan **Simpan PDF** dengan tata letak cetak A4 rapi.
- **Proteksi Anti-Spam & Toast Notification:** jeda 4 detik pada setiap tombol aksi (tombol **Acak** dan **Kunci hasil** saling mengunci) serta notifikasi toast di bagian atas layar.
- **Modal Panduan & Back to Top:** pop up buku panduan penggunaan dan tombol kembali ke atas halaman.
- **Responsif (Dark Mode):** tema *Midnight Navy & Teal* yang nyaman dibuka di desktop maupun HP.

## Struktur File

```text
pengacak-kelompok-dan-piket-kelas/
├── index.html   # Struktur halaman, navbar, hero header, mode switcher, form/hasil, modal panduan, dan footer
├── style.css    # Styling tema Midnight Navy & Teal, badge ketua, kartu upacara, modal, toast, responsif HP, dan cetak A4
├── script.js    # Algoritma pengacakan, riwayat localStorage, mode Upacara, cooldown, WhatsApp/PDF, dan modal panduan
└── README.md    # Dokumentasi proyek
```

## Cara Pakai

1. Buka file `index.html` di browser (atau akses melalui GitHub Pages di `https://adjiatmajaya.github.io/pengacak-kelompok-dan-piket-kelas/`).
2. Pilih mode **Kelompok**, **Piket mingguan**, atau **Upacara** di bawah subjudul.
3. Isi daftar nama dan pengaturan sesuai mode yang dipilih.
4. Klik **Acak** untuk melihat pratinjau hasil.
5. Klik **Kunci hasil** agar susunan tersimpan ke riwayat, lalu gunakan **Salin untuk WhatsApp**, **Kirim ke WhatsApp**, atau **Simpan PDF**.
6. Klik tombol **Panduan** di bagian kanan atas jika membutuhkan ringkasan langkah penggunaan.

## Teknologi

- **HTML5, CSS3, dan Vanilla JavaScript** (tanpa framework & tanpa CDN font/ikon eksternal)
- **Web API:**
  - `localStorage` (penyimpanan pengaturan & riwayat)
  - Web Crypto API (`crypto.getRandomValues` untuk pengacakan yang lebih merata)
  - Clipboard API (`navigator.clipboard.writeText`) & Print API (`window.print()`)
- **Ikon:** Inline SVG untuk ikon buku pada tombol **Panduan**

## Catatan Keamanan & Penyimpanan

- Aplikasi berjalan **100% client-side** tanpa backend, database, maupun API key.
- Semua data (daftar nama, pengaturan, dan riwayat putaran) disimpan secara lokal di browser masing-masing pengguna menggunakan `localStorage` dengan key `pengacak-kelas-v1` dan tidak dikirim ke server mana pun.

## Kredit

Dibuat oleh **Muhamad Adji Atmajaya** — © 2026 Muhamad Adji Atmajaya | Graphic Design & Tech Enthusiast