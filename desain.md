# Design System & Spesifikasi UI/UX (`desain.md`) — Umma Muda Indonesia

Dokumen ini mendefinisikan sistem desain, identitas visual, tipografi, tata letak, komponen antarmuka, dan pola interaksi yang digunakan pada website **Umma Muda Indonesia** berdasarkan implementasi pada [index.html](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/index.html), [style.css](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/style.css), dan [script.js](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/script.js).

---

## 1. Filosofi & Karakter Visual

- **Tema Utama:** *Warm Human-Centric Impact* — memadukan warna khas organisasi berbasis magenta/plum yang tegas dengan ruang putih bersih (`#f9fafb`), fotografi lapangan yang humanis, serta aksen kaca (*glassmorphism*) yang modern.
- **Kesan yang Dibangun:** Kredibel di mata mitra/donor internasional, inklusif, optimistis, dan mudah diakses di perangkat seluler dengan koneksi terbatas di wilayah 3T.

---

## 2. Palet Warna (Color Tokens)

Dikonfigurasi pada `tailwind.config` di [index.html](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/index.html#L39-L63) dan helper CSS di [style.css](file:///D:/Web-Dev/Web_Umma_Muda_indonesia/style.css):

### 2.1 Warna Merek (Brand Colors)
| Token | Hex | Penggunaan Utama |
| :--- | :--- | :--- |
| `primary-50` | `#fdf2f9` | Latar hover menu mobile, badge lembut |
| `primary-100` | `#fce4f4` | Teks subjudul pada latar gelap, aksen blob lembut |
| `primary-600` | `#cc0096` | CTA utama, link aktif scrollspy, marker peta Leaflet, thumb scrollbar |
| `primary-800` | `#5c0948` | Latar kartu wilayah (`bg-primary-800/90`), tombol back-to-top, hover scrollbar |
| `primary-900` | `#4b0138` | Latar Hero & Seksi Wilayah Intervensi, judul heading utama |
| `accent-400` | `#ff33cc` | Teks gradien hero, highlight hover kartu wilayah, ikon footer |
| `accent-500` | `#fc00b9` | Gradien tombol CTA hero, garis pembatas footer, aksen badge |
| `accent-600` | `#cc0096` | Gradien tombol back-to-top, ikon mitra |
| `lang-switcher` | `#D91B5C` | Ikon globe, border hover, dan focus ring tombol pengalih bahasa |

### 2.2 Warna Netral & Latar
| Token / Nilai | Hex / Kelas | Penggunaan |
| :--- | :--- | :--- |
| `offwhite` | `#f9fafb` | Latar utama `<body>` dan seksi `#program` |
| Surface Putih | `#ffffff` | Kartu pilar, kartu statistik, kartu mitra, modal peta |
| Scrollbar Track | `#f8fafc` | Jalur scrollbar kustom |
| Teks Utama | `gray-800` / `gray-900` | Teks tubuh & judul kartu terang |
| Teks Sekunder | `gray-500` / `gray-600` | Deskripsi paragraf & label statistik |
| Footer Dark | `gray-950` (`#030712`) | Latar `#kontak` (footer) |

### 2.3 Warna Semantik Pilar Program (`#program`)
- **Pilar 01 — Air Bersih:** Gradien `from-cyan-600 to-blue-500` (ikon & aksen garis)
- **Pilar 02 — Sanitasi Kemanusiaan:** Gradien `from-emerald-600 to-teal-500`
- **Pilar 03 — Gizi & Tumbuh Kembang:** Gradien `from-amber-500 to-orange-500`
- **Pilar 04 — Inklusi Disabilitas:** Gradien `from-primary-600 to-pink-500`
- **Indikator Status Hidup (Hero Badge):** `emerald-400` / `emerald-500` (dot animasi `animate-ping`)

---

## 3. Tipografi

Menggunakan Google Fonts (`Inter` dan `Playfair Display`):

- **Font Display / Serif (`font-serif`):** `'Playfair Display', serif` (weight `600`, `700`)
  - Dipakai untuk: Hero `<h1>`, judul seksi `<h2>`, angka statistik dampak, nomor watermark pilar (`01`–`04`), judul kartu pilar & wilayah, judul modal peta, dan judul brand di footer.
- **Font UI / Sans (`font-sans`):** `'Inter', sans-serif` (weight `300`, `400`, `500`, `600`, `700`)
  - Dipakai untuk: Navigasi, badge, deskripsi paragraf, label tombol, daftar sekretariat, dan popup peta.

### Skala Tipografi Responsif
| Elemen | Kelas Tailwind |
| :--- | :--- |
| Hero `<h1>` | `text-4xl sm:text-5xl lg:text-6xl font-bold leading-tight` |
| Section `<h2>` | `text-3xl md:text-4xl` (`#program`, `#wilayah`) atau `text-3xl md:text-5xl` (`#galeri`, `#mitra`) |
| Card `<h3>` | `text-2xl font-bold font-serif` |
| Body Copy | `text-sm sm:text-base` hingga `text-base sm:text-lg leading-relaxed` |
| Pill Badge / Tag | `text-[11px]` – `text-xs font-semibold/bold uppercase tracking-wider` |

---

## 4. Tata Letak, Grid & Spasi

- **Lebar Kontainer Standar:** `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- **Kontainer Terfokus:**
  - Hero teks: `max-w-4xl`
  - Strip statistik & kartu mitra: `max-w-5xl`
  - Modal peta: `max-w-4xl`
- **Offset Navigasi Sticky:** Setiap `<section>` dan `<footer>` bertarget anchor memiliki `scroll-mt-24` untuk mengimbangi tinggi navbar (`h-20` = `80px`).
- **Pola Grid Responsif:**
  - **Statistik Dampak:** `grid-cols-2 lg:grid-cols-4`
  - **4 Pilar Program:** `grid-cols-1 md:grid-cols-2 gap-8 lg:gap-10`
  - **Wilayah Fokus:** `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8`
  - **Galeri Instagram:** `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-7`
  - **Logo Mitra:** `grid-cols-2 md:grid-cols-4 gap-4 sm:gap-6 md:gap-8`
  - **Footer:** `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 lg:gap-10`

---

## 5. Spesifikasi Komponen UI

### 5.1 Navbar & Language Switcher (`#navbar`)
- **Glassmorphism:** Kelas `.glass-nav` (`rgba(255, 255, 255, 0.88)`, `backdrop-filter: blur(12px)`).
- **Nav Link:** `text-sm font-medium`, berubah menjadi `text-primary-600 font-semibold` saat aktif oleh scrollspy.
- **Tombol Bahasa (`.lang-switcher-btn`):** Bentuk pill (`rounded-full`), ikon globe `#D91B5C`, label kode `ID` / `EN` tebal (`tracking-wider`), hover naik tipis (`translateY(-1px) scale(1.03)`), dan ring fokus `2px solid #D91B5C`.

### 5.2 Hero Section (`#beranda`)
- Gambar latar penuh dengan `object-cover` dan `scale-105`.
- **Dual Scrim:** `bg-gradient-to-b from-primary-900/90 via-primary-900/80 to-primary-900/95` + `backdrop-blur-[1px]` + glow tengah `bg-pink-500/15 blur-3xl` agar kontras teks putih tetap terjaga.
- Tombol CTA primer (gradien `from-accent-500 to-pink-600`) dan CTA sekunder (*frosted glass* `bg-white/10 border-white/40`).

### 5.3 Kartu Pilar (`#program`)
- Sudut sangat membulat (`rounded-3xl`), padding `p-8 sm:p-10`, watermark angka `01`–`04` di pojok kanan atas (`text-5xl sm:text-6xl font-black text-gray-100`).
- Ikon dalam kotak `w-16 h-16 rounded-2xl` yang membesar (`group-hover:scale-110`) dan garis aksen bawah yang memanjang (`w-12` → `group-hover:w-20`).

### 5.4 Kartu Wilayah & Modal Peta (`#wilayah` & `#map-modal`)
- **Kartu Wilayah (`.region-card`):** Latar `bg-primary-800/90`, gambar `h-52` dengan overlay gradien `from-primary-900`, badge tag di kiri atas, ikon peta bulat di kanan atas, dan teks *"Buka Peta Interaktif →"* di bawah deskripsi.
- **Modal Peta:** Backdrop `bg-black/80 backdrop-blur-md`, kontainer `rounded-3xl`, area peta `#modal-map` setinggi `h-[460px] sm:h-[520px]`.
- **Popup Leaflet Kustom:** Diatur di `style.css` (`.leaflet-popup-content-wrapper`: `border-radius: 16px`, `padding: 0`, bayangan dalam) berisi foto `height: 120px`, judul provinsi, sumber data *BPS & SSGI Kemenkes (2022)*, dan 3 poin berikon FontAwesome.

### 5.5 Kartu Galeri Instagram (`#galeri`)
- Rasio kotak `aspect-square`, gambar zoom `group-hover:scale-110 duration-700`, badge Instagram di pojok kanan atas yang berubah menjadi gradien Instagram (`amber-500` → `pink-500` → `purple-600`) saat hover.
- Teks diletakkan di bagian bawah di atas scrim `from-black/90 via-black/40 to-transparent` dengan batas `line-clamp-2`.

### 5.6 Kartu Mitra (`#mitra`) & Footer (`#kontak`)
- **Mitra:** Wadah putih `rounded-3xl`, masing-masing logo berada di kotak `bg-gray-50/70 rounded-2xl h-24 sm:h-28` dengan `object-contain` agar proporsi logo beragam tetap seimbang.
- **Footer:** Garis aksen atas `h-1.5` bergradien `from-primary-800 via-accent-500 to-primary-700`, ikon kontak dalam kotak `w-8 h-8 rounded-lg bg-primary-950 border-primary-800`, serta tombol melayang `#back-to-top` (`w-12 h-12 rounded-full`) di kanan bawah (`bottom: 24px; right: 24px`).

---

## 6. Animasi, Gerak & Interaksi

1. **Scroll Reveal (`.reveal`):**
   - Kondisi awal: `opacity: 0; transform: translateY(24px)`.
   - Kondisi aktif (`.active`): `opacity: 1; transform: translateY(0)` dengan transisi `0.7s cubic-bezier(0.16, 1, 0.3, 1)`.
   - Variasi jeda bertahap: `.delay-100`, `.delay-200`, `.delay-300`, `.delay-400`.
2. **Micro-Interactions:**
   - Hover kartu mengangkat elemen (`hover:-translate-y-1.5` atau `hover:-translate-y-2`).
   - Animasi shimmer (`.animate-shimmer`) tersedia di `style.css` untuk elemen highlight opsional.
   - Custom scrollbar vertikal lebar `10px` dengan gradien `#cc0096` → `#4b0138`.

---

## 7. Panduan Aset & Konsistensi Desain

- **Format Gambar:** Gunakan `.webp` untuk foto besar (seperti `anak_papua.webp` dengan fallback `anak_papua.jpg`), `.jpg` untuk foto wilayah & galeri, dan `.png` transparan untuk logo organisasi/mitra.
- **Konsistensi Teks Bilingual:** Setiap elemen teks baru wajib menjaga panjang kalimat yang seimbang antara versi `id` dan `en` agar tidak merusak tinggi kartu (khususnya pada kartu galeri `line-clamp-2` dan kartu wilayah).
- **Kontras & Fokus:** Pertahankan indikator `:focus-visible` yang jelas pada elemen interaktif dan kontras teks minimal AA pada overlay gelap.
