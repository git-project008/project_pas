# Dokumentasi Penjelasan Proyek: Website Company Profile "Mentari Resort & Villas"

Dokumen ini disusun untuk menjelaskan arsitektur, pilihan teknologi, skema desain, serta kesesuaian proyek website **Mentari Resort & Villas** terhadap lembar penilaian tugas akhir semester kelas sepuluh program studi **Rekayasa Perangkat Lunak dan Gim (PPLG) - SMK Letris Indonesia 2**.

---

## 1. Deskripsi Umum Proyek

**Mentari Resort & Villas** adalah sebuah website *company profile* bertema resort tropis mewah tepi pantai. Website ini dirancang khusus sebagai media kampanye, pengiklanan, dan informasi produk/layanan tanpa sistem reservasi yang rumit, menjadikannya ringan dan cepat diakses. 

Website ini dibangun menggunakan teknologi **murni HTML5 dan CSS3** tanpa bantuan JavaScript maupun framework eksternal (seperti Tailwind CSS atau Bootstrap). Hal ini bertujuan untuk memenuhi batasan ketat tugas sekolah (*no over-engineering*), melatih pemahaman mendasar layouting, dan menghasilkan performa loading halaman yang optimal.

### Struktur Berkas Proyek:
```text
c:\uhuythor\folder_web\
├── index.html          # Halaman Utama (Beranda Resort, Promosi, & Testimonial)
├── about.html          # Halaman Tentang Kami (Sejarah, Visi, Misi, & Eco-Philosophy)
├── facilities.html     # Halaman Fasilitas (Daftar Kamar Vila & Layanan Spa Wellness)
├── contact.html        # Halaman Kontak (Informasi Layanan Tamu, Form Kirim Pesan, & FAQ)
├── style.css           # Lembar Gaya CSS Sentral (Shared Stylesheet)
├── dokumentasi.md      # Berkas dokumentasi penjelasan proyek (berkas ini)
└── assets/             # Direktori aset media resort
    ├── logo.svg        # Aset Logo Vektor Ringan (SVG)
    ├── resort-hero.png # Gambar Utama Beranda (Vila Tepi Pantai)
    ├── resort-about.png# Gambar Utama Tentang Kami (Jalur Kebun Tropis)
    ├── villa-ocean.png # Gambar Kamar Oceanfront Pool Villa
    ├── villa-garden.png# Gambar Kamar Garden Sanctuary Suite
    └── spa-wellness.png# Gambar Fasilitas Pijat Relaksasi Tepi Pantai
```

---

## 2. Kesesuaian Kriteria Penilaian Tugas (Bobot Nilai: 100)

### A. Menerapkan Semantic HTML (Bobot: 15)
Seluruh halaman HTML dibangun menggunakan tag-tag struktural modern sesuai fungsinya demi aksesibilitas dan SEO:
- `<header>`: Membakar identitas logo resort dan navigasi atas.
- `<nav>`: Mengelompokkan tautan navigasi utama agar dikenali oleh mesin pencari.
- `<main>`: Membungkus seluruh isi konten inti halaman yang unik.
- `<section>`: Membagi blok-blok logika konten (Hero, Keunggulan/Features, Kampanye Promo, Testimoni, Visi & Misi, FAQ).
- `<article>`: Digunakan pada kartu keunggulan individu di Beranda dan kartu tipe kamar/fasilitas di halaman Fasilitas.
- `<details>` & `<summary>`: Digunakan di halaman Kontak untuk menyusun daftar FAQ interaktif yang sangat semantic dan ramah pembaca layar (*screen readers*).
- `<footer>`: Memuat hak cipta, menu navigasi sekunder, dan rincian kontak operasional resort.

### B. Code Organization (Bobot: 15)
- **Struktur Rapi**: Penulisan kode diindentasi secara konsisten dengan jarak spasi yang teratur untuk mempermudah pembacaan kode.
- **Komentar Ringkas**: Di dalam berkas HTML dan CSS telah diberikan komentar singkat berbahasa Indonesia untuk memisahkan dan menjelaskan fungsi masing-masing blok kode (misalnya: `/* ========================================== HOME PAGE: HERO SECTION ========================================== */` pada CSS).

### C. Konsistensi Desain (Bobot: 20)
Website ini menggunakan satu stylesheet terpusat (`style.css`) yang membagi variabel desain di tingkat `:root` sehingga visual tampak seragam di seluruh halaman:
- **Tipografi**: Menggunakan kombinasi Google Font modern `'Playfair Display', serif` untuk judul/headings agar terasa mewah & klasik-modern, serta `'Outfit', sans-serif` untuk teks isi/body agar bersih dan mudah dibaca.
- **Palet Warna Cerah & Bersih (Bright & Luxury Tone)**:
  - `Background`: `#FCFBF9` (Alabaster cream lembut yang cerah dan hangat)
  - `Text Dark`: `#1A2B27` (Deep Spruce/Charcoal kontras tinggi dan mudah dibaca)
  - `Primary Accent`: `#D4A373` (Warna pasir pantai keemasan hangat sebagai aksen utama)
  - `Secondary Accent`: `#2E5A56` (Warna air laguna tropis/teal yang menenangkan)
  - `Light Mist`: `#F0F4F3` (Warna abu-abu kebiruan lembut untuk background section)
  - `Card Background`: `#FFFFFF` (Putih bersih yang kontras terhadap background utama)

### D. Interaktivitas dan Efek Visual (Bobot: 20)
Memberikan pengalaman interaksi premium dan hidup dengan animasi CSS murni tanpa JavaScript:
- **Tautan Navigasi Aktif**: Terdapat indikator garis bawah transisi warna gold pada tautan menu navigasi saat kursor menunjuk (*hover*) maupun ketika sedang berada di halaman tersebut (kelas `.active`).
- **Efek Hover Kartu & Tombol**:
  - Kartu akomodasi dan kartu keunggulan akan sedikit terangkat ke atas (`translateY`) dan bayangannya menjadi lebih lembut/lebar (`box-shadow`) saat disorot kursor.
  - Gambar kamar akan melakukan zoom lambat (`scale`) di dalam bingkainya saat kartu akomodasi di-hover.
  - Tombol aksi memiliki transisi warna background dan bayangan yang halus saat di-hover.
- **Animasi Fade-in lembut**: Menggunakan `@keyframes fadeInUp` dengan kurva transisi *cubic-bezier* sehingga konten halaman memudar naik secara elegan ketika halaman dimuat.
- **FAQ Accordion Interaktif**: Memanfaatkan tag `<details>` dan `<summary>` yang didesain secara visual menggunakan CSS murni (tanda `+` berubah menjadi `−` dan konten bergeser membuka dengan animasi fade-in yang halus).

### E. Optimasi Aset (Bobot: 10)
- **Aset Vektor Ringan**: Logo resort menggunakan berkas `logo.svg` yang dibangun murni dari bentuk vektor dengan ukuran file kurang dari 2 KB, sehingga tetap tajam tanpa pecah di berbagai resolusi layar.
- **Kompresi Aset Gambar**: Seluruh gambar ilustrasi berformat `.png` dioptimalkan kompresinya agar ringan dimuat, namun tetap terlihat memukau, terang, dan bersih.

### F. Responsive Layout (Bobot: 20)
Menggunakan **CSS Flexbox** dan **CSS Grid** secara fleksibel:
- **CSS Grid pada Kamar**: Daftar kartu akomodasi tersusun otomatis menggunakan properti `repeat(auto-fit, minmax(350px, 1fr))`. Di layar monitor desktop lebar akan muncul berdampingan, di layar tablet muncul 2 kolom, dan di layar handphone otomatis menyesuaikan menjadi 1 kolom penuh.
- **Flexbox Responsif**: Layout 2-kolom pada Hero dan halaman Tentang Kami otomatis berputar arah menjadi tumpukan vertikal 1-kolom pada ukuran layar di bawah `768px` menggunakan aturan Media Queries.
- **Responsivitas Menu Navigasi**: Menu navigasi atas akan melipat secara rapi di bawah logo secara simetris di ponsel pintar agar tidak memakan ruang lebar.

---

## 3. Cara Menjalankan Website

1. **Buka Berkas**: Cukup masuk ke folder `c:\uhuythor\folder_web\`.
2. **Jalankan**: Klik ganda (Double-click) pada berkas `index.html`. Berkas akan otomatis terbuka di peramban web modern Anda (seperti Google Chrome, Microsoft Edge, Safari, atau Firefox).
3. **Navigasi**: Gunakan menu navigasi di bagian atas header (Beranda, Tentang Kami, Fasilitas, Kontak) untuk beralih halaman secara instan.
4. **Uji Responsif**: Tekan tombol `F12` pada keyboard Anda di dalam browser, klik ikon *Device Toggle* (tampilan mobile) untuk menguji keindahan tampilan responsif pada perangkat ponsel atau tablet.
