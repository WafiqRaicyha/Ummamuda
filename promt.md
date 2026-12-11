# Panduan Prompt Pengembangan (`promt.md`) — Umma Muda Indonesia

Dokumen ini berisi kumpulan prompt terstruktur untuk digunakan bersama AI coding assistant (atau pengembang) dalam memahami, membangun ulang, memelihara, maupun mengembangkan fitur baru pada website **Umma Muda Indonesia** agar tetap konsisten dengan [PRD.md](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/PRD.md) dan [desain.md](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/desain.md).

---

## 1. System / Context Prompt (Wajib Disertakan di Awal Sesi)

Gunakan prompt ini untuk memberi konteks proyek secara cepat sebelum meminta perubahan kode:

```text
Kamu adalah Frontend Engineer yang mengerjakan website resmi Umma Muda Indonesia.
Konteks proyek:
- Stack: Static HTML5 (index.html), Tailwind CSS via CDN dengan konfigurasi tema custom (primary #4b0138/#cc0096, accent #fc00b9/#ff33cc, offwhite #f9fafb), Custom CSS (style.css), Vanilla JS (script.js), FontAwesome 6.4.0, dan Leaflet.js 1.9.4 + OpenStreetMap.
- Bahasa: Bilingual penuh Bahasa Indonesia (default, 'id') dan Bahasa Inggris ('en') menggunakan atribut `data-i18n` serta objek `translations` di `script.js` yang tersimpan di `localStorage` (`selectedLang`).
- Referensi spesifikasi: Baca `PRD.md` dan `desain.md` di root proyek sebelum mengubah kode.
- Aturan wajib:
  1. Setiap teks UI baru atau yang diubah wajib memiliki kunci `data-i18n` di `index.html` dan pasangan terjemahan `id` + `en` di `translations` (`script.js`).
  2. Pertahankan responsivitas mobile-first, aksesibilitas (`aria-label`, dukungan tombol Escape pada modal), dan efek `.reveal`.
  3. Untuk perubahan pada `#map-modal`, pertahankan pemanggilan `modalMap.invalidateSize()` serta pembaruan bahasa popup via `window.updateMapLanguage(lang)`.
```

---

## 2. Master Prompt (Membangun Ulang / Mengembangkan Arsitektur Utama)

Gunakan prompt ini apabila ingin membangun versi lengkap halaman dari nol sesuai spesifikasi proyek saat ini:

```text
Buatkan landing page single-page responsif untuk organisasi sosial "Umma Muda Indonesia" dengan tagline "Aksi Dari Timur Indonesia" menggunakan HTML5, Tailwind CSS, Custom CSS, Vanilla JavaScript, FontAwesome, dan Leaflet.js.

Struktur halaman dan fitur yang harus ada:
1. Sticky Glassmorphic Navbar (`#navbar`) dengan logo `logo_umma_muda_indonesia.png`, menu navigasi (`#beranda`, `#program`, `#wilayah`, `#galeri`, `#mitra`, `#kontak`), tombol CTA Kontak, active scrollspy, mobile drawer menu (`#mobile-menu`), dan tombol pengalih bahasa `ID`/`EN` yang persisten di `localStorage`.
2. Hero Section (`#beranda`) berlatar foto `anak_papua.webp` (fallback `anak_papua.jpg`) dengan dual gradient scrim `#4b0138`, live badge beranimasi ping, headline 2 baris dengan aksen teks gradien, deskripsi misi 3T, serta 2 tombol CTA ("Lihat Dokumentasi" dan "Lihat Program").
3. Impact Statistics Strip melayang (`-mt-10 sm:-mt-12`) menampilkan 4 metrik: 6 Wilayah Fokus, 4 Pilar Utama, 5.000+ Keluarga Terbantu, dan 2 Mitra Global.
4. Seksi 4 Pilar Program Utama (`#program`) dalam grid 2 kolom: Air Bersih, Sanitasi Kemanusiaan, Gizi & Tumbuh Kembang, dan Inklusi Disabilitas, lengkap dengan nomor watermark `01`–`04` dan ikon bergradien.
5. Seksi Wilayah Intervensi Fokus (`#wilayah`) dengan latar `primary-900` dan 6 kartu wilayah (`papua`, `ntb`, `ntt`, `sulawesi`, `bali`, `maluku`). Mengklik kartu membuka Modal Peta Leaflet (`#map-modal`) dengan custom marker `#cc0096` dan popup bilingual berisi foto wilayah, sumber data BPS & SSGI Kemenkes (2022), serta ringkasan Gizi/Air & Sanitasi/Disabilitas.
6. Seksi Galeri Kegiatan (`#galeri`) menampilkan 6 kartu postingan Instagram `@ummamudaindonesia` dalam grid 3 kolom desktop (`aspect-square`, hover overlay & badge Instagram).
7. Seksi Mitra & Pendukung (`#mitra`) menampilkan 4 logo mitra strategis (Nathan's Foundation, Australian Government, Pemerintah Kabupaten Teluk Bintuni, Plan International).
8. Footer (`#kontak`) dengan 4 kolom: Branding & Instagram, Navigasi, Kontak (Email `ummamudaindo@gmail.com` & WhatsApp `+62 821-9895-0801`), dan Daftar Sekretariat (Pangkep/Maros/Gowa, Kupang, Teluk Bintuni/Manokwari, Sorong), ditambah tombol floating Back-to-Top (`#back-to-top`).
```

---

## 3. Prompt Modular untuk Pemeliharaan & Penambahan Fitur

### 3.1 Menambah Wilayah Intervensi Baru
```text
Tambahkan wilayah intervensi baru pada seksi `#wilayah` di `index.html` dan objek `locations` di `script.js`:
- Nama Wilayah: [Isi Nama Provinsi/Daerah]
- Key `data-region`: [isi-slug-huruf-kecil]
- Koordinat & Zoom Leaflet: [lat, lng], zoom [angka]
- File Gambar: [nama_file.jpg]
- Tag Fokus (ID / EN): [Tag ID] / [Tag EN]
- Ringkasan Kartu (ID / EN): [Deskripsi singkat]
- Data Popup Modal (ID / EN) — Gizi/Stunting, Air & Sanitasi, Disabilitas/Sekretariat: [Isi poin]

Pastikan seluruh teks baru memakai atribut `data-i18n` dan terjemahan `id`/`en` di `script.js`, serta kartu baru tetap memicu `openMapModal(region)`.
```

### 3.2 Menambah / Memperbarui Postingan Galeri Instagram
```text
Perbarui kartu galeri pada seksi `#galeri` di `index.html` dan kamus `translations` di `script.js`:
- Posisi kartu (Post 1–6 atau tambah kartu baru): [nomor]
- URL Postingan Instagram: [https://www.instagram.com/p/.../]
- File Gambar: [ig_post_X.jpg]
- Kategori Tag (ID / EN): [Tag ID] / [Tag EN]
- Judul (ID / EN): [Judul maksimal 2 baris]
- Deskripsi (ID / EN): [Deskripsi maksimal 2 baris]

Pertahankan struktur `aspect-square`, badge Instagram, `line-clamp-2`, dan efek `.reveal`.
```

### 3.3 Menambah Logo Mitra Baru
```text
Tambahkan logo mitra baru ke dalam grid di seksi `#mitra` pada `index.html`:
- Nama Mitra (untuk atribut `alt`): [Nama Organisasi]
- File Logo: [logo_mitra.png]

Sesuaikan kelas grid jika jumlah logo melebihi 4 agar tetap simetris di mobile (`grid-cols-2`) maupun desktop (`md:grid-cols-...`), dan periksa apakah metrik jumlah mitra pada Impact Statistics Strip perlu diperbarui.
```

### 3.4 Audit & Perbaikan Teknis (Sesuai Roadmap PRD)
```text
Lakukan perbaikan teknis berikut pada proyek Web_Umma_Muda_indonesia:
1. Perbaiki referensi case-sensitive `logo_umma_muda_indonesia.PNG` pada favicon, `og:image`, dan `twitter:image` di `index.html` agar sesuai dengan nama file aktual `logo_umma_muda_indonesia.png`.
2. Sinkronkan angka statistik mitra di Impact Statistics Strip dengan jumlah mitra aktual di `#mitra`.
3. Implementasikan modal atau halaman untuk tautan "Kebijakan Privasi" dan "Syarat & Ketentuan" di footer agar tidak lagi menggunakan `href="#"`, serta perbarui tahun copyright.
4. Bersihkan kunci `translations` di `script.js` yang sudah tidak digunakan di `index.html` (seperti `contact_hq`, `contact_hq_desc` dengan alamat placeholder, `mitra_hosted`, `mitra_organized`).

Verifikasi setelah perubahan: pastikan tombol bahasa ID/EN berfungsi di seluruh elemen dan tidak ada error di console browser.
```

### 3.5 Migrasi Data Statis ke JSON / CMS Ringan
```text
Refaktor data wilayah (`locations`) dan daftar kartu galeri Instagram agar dimuat secara dinamis dari berkas JSON lokal (misalnya `data/regions.json` dan `data/gallery.json`), sambil tetap mempertahankan dukungan bilingual `id`/`en`, animasi `.reveal`, dan inisialisasi event listener modal peta Leaflet tanpa regresi UX.
```

---

## 4. Checklist Verifikasi Setelah Eksekusi Prompt

Setiap kali prompt dijalankan untuk memodifikasi proyek, pastikan hal-hal berikut diperiksa:
- [ ] Semua teks baru tampil benar saat toggle **ID** maupun **EN**, termasuk setelah halaman di-refresh (`localStorage`).
- [ ] Popup peta Leaflet ikut berubah bahasa saat tombol bahasa ditekan ketika modal peta sedang terbuka.
- [ ] Peta Leaflet merender tile secara penuh (tidak abu-abu) saat kartu wilayah diklik pada ukuran layar desktop dan mobile.
- [ ] Menu navigasi mobile terbuka/tertutup normal dan menutup otomatis setelah tautan diklik.
- [ ] Tidak ada gambar pecah (*broken image*) atau path berkas yang salah huruf besar/kecil.
