# Product Requirements Document (PRD) — Website Resmi Umma Muda Indonesia

| Atribut | Detail |
| :--- | :--- |
| **Nama Produk** | Website Profil & Dokumentasi Umma Muda Indonesia |
| **Domain Target** | `https://ummamuda.id/` (tercantum pada metadata Open Graph) |
| **Status Dokumen** | Baseline v1.0 (Dokumentasi Kondisi Terimplementasi & Rencana Pengembangan) |
| **Bahasa Antarmuka** | Bilingual — Bahasa Indonesia (`id`, default) & Bahasa Inggris (`en`) |
| **Arsitektur** | Static Single-Page Application (HTML5, Tailwind CSS CDN, Custom CSS, Vanilla JS, Leaflet.js) |

---

## 1. Ringkasan Eksekutif & Latar Belakang

**Umma Muda Indonesia** adalah sebuah inisiatif sosial dari Perempuan Muda Indonesia yang berfokus pada pemenuhan hak-hak dasar masyarakat di wilayah 3T (Tertinggal, Terdepan, dan Terluar) serta pelosok Indonesia, khususnya Indonesia Timur.

Website ini berfungsi sebagai **etalase publik digital (digital presence)** untuk memperkenalkan misi organisasi, memetakan 4 pilar program utama, menampilkan jangkauan 6 wilayah intervensi melalui peta interaktif, mendokumentasikan kegiatan lapangan melalui integrasi kurasi Instagram `@ummamudaindonesia`, menampilkan jejaring mitra strategis, serta menyediakan kanal kontak resmi dan daftar sekretariat daerah.

---

## 2. Tujuan Produk & Metrik Keberhasilan

### 2.1 Tujuan Bisnis & Sosial
1. **Kredibilitas & Transparansi Publik:** Menyajikan profil organisasi, mitra strategis, dan rekam jejak kegiatan secara terstruktur untuk membangun kepercayaan donor, mitra internasional, pemerintah daerah, dan masyarakat sipil.
2. **Edukasi & Advokasi Berbasis Data:** Memvisualisasikan urgensi intervensi di wilayah sasaran (seperti data prevalensi stunting dari BPS & SSGI Kemenkes 2022) melalui peta interaktif.
3. **Aksesibilitas Informasi Lintas Negara:** Mendukung audiens nasional dan mitra global melalui fitur alih bahasa instan Indonesia–Inggris.
4. **Konversi Komunikasi:** Memudahkan calon mitra, relawan, dan pemangku kepentingan menghubungi sekretariat atau tim pusat melalui Email dan WhatsApp.

### 2.2 Metrik Keberhasilan (KPI) yang Disarankan
- **Engagement:** Rasio klik kartu wilayah untuk membuka peta interaktif (`#map-modal`) dan rasio klik keluar ke postingan Instagram (`#galeri`).
- **Lead/Kontak:** Jumlah interaksi pada tautan `mailto:` dan `https://wa.me/6282198950801`.
- **Pengalaman Pengguna:** Tingkat penggunaan pengalih bahasa (`ID`/`EN`) dan waktu muat halaman (*First Contentful Paint* / *Largest Contentful Paint*).

---

## 3. Target Pengguna (User Personas)

1. **Mitra Strategis & Donor Internasional/Lokal** *(mis. lembaga filantropi, kedutaan, NGO internasional)*
   - **Kebutuhan:** Memahami fokus program, wilayah operasi, kredibilitas mitra yang sudah bergabung, dan kemudahan menghubungi tim dalam bahasa Inggris maupun Indonesia.
2. **Pemerintah Daerah & Pemangku Kepentingan Lokal**
   - **Kebutuhan:** Melihat keselarasan program (air bersih, sanitasi, gizi/stunting, inklusi disabilitas) dan lokasi sekretariat daerah terdekat.
3. **Publik Umum, Komunitas & Relawan**
   - **Kebutuhan:** Melihat dokumentasi aksi nyata di lapangan dan terhubung ke media sosial resmi (`@ummamudaindonesia`).

---

## 4. Lingkup Fitur & Spesifikasi Fungsional (Kondisi Saat Ini / v1.0)

Seluruh fitur berikut telah diimplementasikan pada berkas [index.html](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/index.html), [style.css](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/style.css), dan [script.js](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/script.js).

### 4.1 Navigasi & Header (`#navbar`)
- **Sticky Glassmorphic Navbar:** Menempel di atas layar (`sticky top-0 z-50`) dengan efek blur (`.glass-nav`) dan bayangan dinamis saat halaman digulir (`scrollY > 10`).
- **Menu Desktop:** Logo organisasi + 6 tautan anchor (`Beranda`, `Program`, `Fokus Wilayah`, `Galeri`, `Mitra`, `Kontak`) + tombol CTA `Kontak Kami` + tombol alih bahasa.
- **Scrollspy Aktif:** Menyorot tautan navigasi sesuai seksi yang sedang berada di viewport.
- **Menu Mobile (`< md`):** Tombol hamburger (`#mobile-menu-btn`) yang membuka/menutup drawer menu (`#mobile-menu`) serta menutup otomatis saat salah satu tautan diklik.
- **Smooth Scrolling:** Gulir halus menuju masing-masing bagian halaman saat tautan `#` diklik.

### 4.2 Hero Section (`#beranda`)
- **Visual:** Latar belakang foto anak-anak Papua (`anak_papua.webp` dengan fallback `anak_papua.jpg`), dual gradient scrim overlay (`primary-900`), dan ambient glow.
- **Konten:**
  - Live pill badge (`UMMA MUDA INDONESIA`) dengan indikator titik hijau beranimasi ping.
  - Headline utama: *"Aksi Dari Timur Indonesia — Langkah kecil untuk hidup yang lebih layak"*.
  - Deskripsi misi di wilayah 3T.
  - Dual CTA: *"Lihat Dokumentasi"* (ke `#galeri`) dan *"Lihat Program"* (ke `#program`).

### 4.3 Strip Statistik Dampak (Impact Statistics Strip)
Kartu melayang (`-mt-10 sm:-mt-12`) berisi 4 metrik ringkas:
- **6** — Wilayah Fokus
- **4** — Pilar Utama
- **5.000+** — Keluarga Terbantu
- **2** — Mitra Global

### 4.4 Bagian 4 Pilar Program Utama (`#program`)
Grid responsif 2 kolom menampilkan 4 kartu intervensi bernomor `01`–`04`:
1. **01 — Air Bersih:** Pembangunan instalasi air bersih dan teknologi filtrasi sederhana berbasis masyarakat.
2. **02 — Sanitasi Kemanusiaan:** Pengadaan fasilitas MCK layak dan edukasi Perilaku Hidup Bersih dan Sehat (PHBS).
3. **03 — Gizi & Tumbuh Kembang:** Intervensi gizi terpadu, pemantauan kesehatan ibu & anak, serta pencegahan stunting.
4. **04 — Inklusi Disabilitas:** Pemberdayaan ekonomi, penyediaan alat bantu aksesibilitas, dan advokasi hak dasar penyandang disabilitas di daerah terpencil.

### 4.5 Wilayah Intervensi Fokus & Peta Interaktif (`#wilayah` & `#map-modal`)
- **6 Kartu Wilayah (`region-card`):**
  1. **Papua** (`Titik Perintis`) — Koordinat `[-4.2699, 138.0803]`, zoom `6`, gambar `wilayah_papua.jpg`
  2. **Nusa Tenggara Barat / NTB** (`Intervensi Gizi`) — Koordinat `[-8.6529, 117.3616]`, zoom `7`, gambar `wilayah_ntb.jpg`
  3. **Nusa Tenggara Timur / NTT** (`Sanitasi Komunal`) — Koordinat `[-8.6500, 121.0833]`, zoom `7`, gambar `wilayah_ntt.jpg`
  4. **Sulawesi** (`Infrastruktur Pesisir`) — Koordinat `[-4.8500, 119.6500]`, zoom `7`, gambar `wilayah_sulawesi.jpg`
  5. **Bali** (`Inklusi Berbasis Komunitas`) — Koordinat `[-8.4095, 115.1889]`, zoom `9`, gambar `wilayah_bali.jpg`
  6. **Maluku** (`Filtrasi Kepulauan`) — Koordinat `[-3.6547, 128.1906]`, zoom `7`, gambar `wilayah_maluku.jpg`
- **Modal Peta Interaktif (Leaflet.js + OpenStreetMap):**
  - Mengklik kartu wilayah membuka modal `#map-modal`, mengunci scroll latar (`overflow-hidden` pada `body`), dan melakukan `invalidateSize()` setelah delay `100ms` agar tile peta tidak abu-abu.
  - Menampilkan custom marker berikon pin pink (`#cc0096`) dengan popup berisi foto wilayah, sumber data (*BPS & SSGI Kemenkes 2022*), serta ringkasan kondisi Gizi/Stunting, Air & Sanitasi, dan Disabilitas/Sekretariat.
  - Modal dapat ditutup melalui tombol `×` (`#close-map-modal`), klik di luar area konten modal, atau tombol keyboard `Escape`.

### 4.6 Galeri Kegiatan (`#galeri`)
- Menampilkan badge dan tautan profil Instagram `@ummamudaindonesia`.
- Grid 6 kartu postingan (`3` kolom desktop, `2` kolom tablet, `1` kolom mobile) yang mengarah langsung ke URL postingan Instagram terkait (`target="_blank" rel="noopener noreferrer"`):
  1. *Hentikan Perkawinan Anak, Lindungi Masa Depan* (`ig_post_1.jpg`)
  2. *Kolaborasi Sistem Kesehatan Global yang Inklusif* (`ig_post_2.jpg`)
  3. *Sesi Kolaborasi & Pembelajaran Digital* (`ig_post_6.jpg`)
  4. *Kick-Off Inclusive Seed Fund (ISF) 2026* (`ig_post_5.jpg`)
  5. *Dukungan Tumbuh Tanpa Membatasi* (`ig_post_4.jpg`)
  6. *Aktivitas Harian Adalah Hak Semua Orang* (`ig_post_3.jpg`)

### 4.7 Mitra & Pendukung (`#mitra`)
Menampilkan kartu *Strategic / Program Partner* berisi 4 logo mitra:
1. Nathan's Foundation (`logo_nathansfoundation.png`)
2. Australian Government (`logo_kedutaan_australian.png`)
3. Pemerintah Kabupaten Teluk Bintuni (`logo_kabupaten_teluk_bintuni.png`)
4. Plan International (`logo_plan.png`)

### 4.8 Footer, Kontak & Daftar Sekretariat (`#kontak`)
Terbagi menjadi 4 kolom pada desktop:
1. **Branding & Media Sosial:** Nama organisasi, sub-judul inisiatif, deskripsi singkat, dan tautan ikon Instagram.
2. **Navigasi:** Tautan cepat kembali ke masing-masing seksi.
3. **Kontak Resmi:**
   - Email: `ummamudaindo@gmail.com` (`mailto:`)
   - No. HP / WhatsApp: `+62 821-9895-0801` (`https://wa.me/6282198950801`)
4. **Daftar Sekretariat:**
   - **Pangkep, Maros & Gowa** (Sulawesi Selatan)
   - **Kupang** (Nusa Tenggara Timur)
   - **Teluk Bintuni & Manokwari** (Papua Barat)
   - **Sorong** (Papua Barat Daya)
- **Bottom Bar:** Copyright (`© 2024 Umma Muda Indonesia`) serta tautan *Kebijakan Privasi* dan *Syarat & Ketentuan*.

### 4.9 Sistem Multi-Bahasa (`ID` / `EN`) & Animasi UI
- **Mekanisme i18n:** Elemen ber-atribut `data-i18n` diterjemahkan secara dinamis menggunakan kamus `translations` di `script.js`.
- **Persistensi:** Preferensi bahasa disimpan di `localStorage` dengan kunci `selectedLang`.
- **Sinkronisasi:** Mengubah `<html lang>`, label tombol pengalih bahasa, `aria-label`, dan isi popup peta Leaflet secara langsung (`window.updateMapLanguage`).
- **Animasi & Utilitas:** Efek `.reveal` berbasis `IntersectionObserver` saat elemen masuk viewport, serta tombol melayang *Back to Top* (`#back-to-top`) yang muncul saat `scrollY > 400`.

---

## 5. Arsitektur Teknis & Inventaris Aset

### 5.1 Ketergantungan Eksternal (CDN)
- **Tailwind CSS:** `https://cdn.tailwindcss.com` (dengan inline `tailwind.config`)
- **Google Fonts:** `Inter` (300–700) & `Playfair Display` (600–700)
- **FontAwesome:** `v6.4.0` via Cloudflare CDNJS
- **Leaflet.js & CSS:** `v1.9.4` via UNPKG + Tile Server OpenStreetMap

### 5.2 Struktur Berkas Proyek
| Berkas | Peran |
| :--- | :--- |
| `index.html` | Struktur semantik halaman tunggal, konfigurasi Tailwind, dan konten utama |
| `style.css` | Custom scrollbar, glassmorphism, transisi `.reveal`, styling popup Leaflet, tombol `#back-to-top` |
| `script.js` | Kamus terjemahan ID/EN, state `localStorage`, logika modal & peta Leaflet, scrollspy, mobile menu |
| `logo_umma_muda_indonesia.png` | Logo navbar & favicon |
| `anak_papua.webp`, `anak_papua.jpg` | Aset latar Hero Section |
| `wilayah_*.jpg` (6 berkas) | Foto kartu wilayah & thumbnail popup peta |
| `ig_post_1.jpg` – `ig_post_6.jpg` | Gambar kurasi galeri Instagram |
| `logo_*.png` (4 berkas mitra) | Logo mitra strategis di seksi `#mitra` |

---

## 6. Persyaratan Non-Fungsional

1. **Responsivitas:** Layout wajib tampil rapi di mobile (`< 640px`), tablet (`640px–1023px`), dan desktop (`≥ 1024px`).
2. **Aksesibilitas (a11y):** Tombol interaktif memiliki `aria-label` (menu mobile, pengalih bahasa, tombol tutup modal, back-to-top), modal mendukung penutupan dengan tombol `Escape`, dan gambar memiliki atribut `alt`.
3. **SEO & Social Sharing:** Dilengkapi meta `description`, `keywords`, Open Graph (`og:*`), dan Twitter Card (`twitter:*`).
4. **Ketahanan Browser:** Pengecekan `localStorage` dibungkus `try/catch`, dan animasi `.reveal` memiliki fallback langsung tampil bila `IntersectionObserver` tidak tersedia.

---

## 7. Temuan Teknis & Rekomendasi Pengembangan (Roadmap)

Berdasarkan audit kode sumber saat ini, berikut poin perbaikan dan pengembangan yang direkomendasikan untuk iterasi berikutnya:

### 7.1 Perbaikan Prioritas Tinggi (Bug & Konsistensi Saat Ini)
1. **Case-Sensitivity Nama Berkas Logo pada Meta & Favicon:**
   - Di `index.html` (baris 11, 18, 24), tag `<link rel="icon">`, `og:image`, dan `twitter:image` merujuk `logo_umma_muda_indonesia.PNG` (ekstensi huruf kapital), sedangkan berkas aktual bernama `logo_umma_muda_indonesia.png`. Pada hosting berbasis Linux (case-sensitive), hal ini akan gagal dimuat. Perlu diseragamkan ke `.png` serta menggunakan URL absolut pada `og:image` dan `twitter:image`.
2. **Konsistensi Angka Statistik Mitra:**
   - Strip statistik menampilkan `2 Mitra Global`, sedangkan bagian `#mitra` menampilkan 4 logo (*Nathan's Foundation*, *Australian Government*, *Pemerintah Kabupaten Teluk Bintuni*, *Plan International*). Disarankan memperjelas label atau menyinkronkan jumlah mitra yang ditampilkan.
3. **Tautan Legal Placeholder & Tahun Copyright:**
   - Tautan *Kebijakan Privasi* dan *Syarat & Ketentuan* di footer masih mengarah ke `href="#"`. Perlu dibuatkan modal atau halaman khusus agar tidak menjadi dead link.
   - Tahun copyright tertulis `2024`, sedangkan salah satu konten galeri menyebut `ISF 2026`. Disarankan memperbarui tahun secara dinamis atau menyesuaikan ke tahun berjalan.
4. **Pembersihan Kunci i18n yang Tidak Terpakai:**
   - Di `script.js` terdapat kunci `contact_hq`, `contact_hq_desc` (berisi alamat placeholder `"Jl. Contoh Alamat No. 123, Banda Aceh"`), `contact_email`, `contact_phone`, `mitra_hosted`, `mitra_organized`, dan `footer_item_loc` yang tidak digunakan di `index.html`. Sebaiknya dibersihkan agar kamus terjemahan tetap ramping dan bebas data dummy.

### 7.2 Pengembangan Jangka Menengah (v1.1 – v2.0)
1. **Build Tailwind CSS Produksi & Optimasi Gambar:**
   - Mengganti `cdn.tailwindcss.com` (yang ditujukan untuk development) dengan Tailwind CLI / PostCSS build agar CSS terkompresi dan lebih cepat, serta mengonversi gambar `.jpg`/`.png` ke format `.webp` dengan `loading="lazy"` pada gambar di bawah lipatan (*below-the-fold*).
2. **Manajemen Konten Galeri & Data Wilayah (CMS / JSON):**
   - Memisahkan data wilayah (`locations`) dan daftar galeri Instagram ke berkas JSON eksternal atau headless CMS ringan agar tim non-teknis dapat memperbarui kegiatan tanpa menyunting HTML/JS.
3. **Peningkatan Peta Interaktif:**
   - Menambahkan peta ikhtisar nasional yang menampilkan seluruh 6 titik intervensi sekaligus beserta titik 7 lokasi sekretariat, bukan hanya satu marker per modal.
4. **Halaman/Bagian Laporan Dampak & Formulir Kolaborasi:**
   - Menambahkan formulir kontak/kemitraan (misalnya terintegrasi ke Formspree/EmailJS/backend) serta opsi unduh laporan tahunan atau profil organisasi (PDF).
5. **Analitik Web:**
   - Menambahkan pelacakan privasi-ramah (mis. Google Analytics / Plausible / Umami) untuk mengukur interaksi peta wilayah, tombol kontak, dan preferensi bahasa.
