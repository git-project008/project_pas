# Dokumentasi Penjelasan Proyek: Website Company Profile "Mentari Kopi"

Dokumen ini disusun untuk menjelaskan arsitektur, pilihan teknologi, skema desain, serta kesesuaian proyek website **Mentari Kopi** terhadap lembar penilaian tugas akhir semester kelas sepuluh program studi **Rekayasa Perangkat Lunak dan Gim (PPLG) - SMK Letris Indonesia 2**.

---

## 1. Deskripsi Umum Proyek

**Mentari Kopi** adalah sebuah website *company profile* sederhana berjumlah **tepat 3 halaman** (tidak lebih dan tidak kurang) yang dirancang khusus untuk sebuah kedai kopi kecil bernuansa hangat, cerah, dan modern. 

Website ini dibangun menggunakan teknologi **murni HTML5 dan CSS3** tanpa bantuan JavaScript maupun framework eksternal seperti Tailwind CSS. Hal ini bertujuan untuk memenuhi batasan ketat tugas sekolah (*no over-engineering*) sekaligus menghasilkan performa memuat halaman yang sangat instan.

### Struktur Berkas Proyek:
```text
c:\uhuythor\folder_web\
├── index.html          # Halaman Utama (Beranda)
├── about.html          # Halaman Tentang Kami (Kisah, Visi, Misi)
├── menu.html           # Halaman Menu (Galeri Kopi & Camilan)
├── style.css           # Lembar Gaya CSS Sentral (Shared Stylesheet)
├── dokumentasi.md      # Berkas dokumentasi penjelasan (berkas ini)
└── assets/             # Direktori aset media kafe
    ├── logo.svg        # Aset Logo Vektor Ringan (SVG)
    ├── hero.png        # Gambar Utama Beranda
    ├── about.png       # Gambar Utama Tentang Kami
    ├── menu-1.png      # Gambar Seduhan Kopi Dingin
    ├── menu-2.png      # Gambar Seduhan Kopi Hangat
    └── menu-3.png      # Gambar Camilan/Pastry
```

---

## 2. Kesesuaian Kriteria Penilaian Tugas (Bobot Nilai: 100)

### A. Menerapkan Semantic HTML (Bobot: 15)
Seluruh halaman HTML dibangun menggunakan tag-tag struktural modern yang mematuhi standar kegunaan aksesibilitas dan SEO:
- `<header>`: Membakar identitas logo kafe dan elemen navigasi utama.
- `<nav>`: Mengelompokkan tautan navigasi utama agar dikenali oleh mesin pencari (*search engines*).
- `<main>`: Membungkus seluruh isi konten inti halaman yang unik.
- `<section>`: Membagi blok-blok logika konten (Hero, Keunggulan/Features, Lokasi, Visi & Misi, Galeri Menu).
- `<article>`: Digunakan pada kartu keunggulan individu di Beranda, kartu visi-misi di Tentang Kami, dan kartu menu makanan/minuman di halaman Menu.
- `<footer>`: Memuat hak cipta, menu navigasi sekunder, dan rincian kontak operasional.

### B. Code Organization (Bobot: 15)
- **Struktur Rapi**: Penulisan kode diindentasi secara konsisten dengan jarak spasi yang teratur untuk mempermudah pembacaan kode.
- **Komentar Ringkas**: Di dalam berkas `index.html`, `about.html`, `menu.html`, dan `style.css` telah diberikan komentar (dokumentasi program) singkat bahasa Indonesia untuk memisahkan dan menjelaskan fungsi masing-masing blok kode (misalnya: `/* 3. SEMANTIC HEADER & NAVIGATION */` pada CSS).

### C. Konsistensi Desain (Bobot: 20)
Website ini menggunakan satu stylesheet terpusat (`style.css`) yang membagi variabel desain di tingkat `:root` sehingga visual tampak seragam di seluruh halaman:
- **Tipografi**: Menggunakan Google Font modern `'Outfit', sans-serif` yang diimpor secara langsung di bagian paling atas CSS.
- **Palet Warna Cerah & Bersih**:
  - `Background`: `#FAF8F5` (Cream lembut, hangat dan cerah)
  - `Text Dark`: `#2C1A11` (Espresso gelap, kontras tinggi dan mudah dibaca)
  - `Primary Accent`: `#E67E22` (Kuning Mentari / Orange hangat yang menjadi aksen utama)
  - `Secondary Accent`: `#5C3D2E` (Cokelat Kopi hangat)
  - `Card Background`: `#FFFFFF` (Putih bersih yang kontras terhadap background utama)

### D. Interaktivitas dan Efek Visual (Bobot: 20)
Memberikan pengalaman interaksi premium dan hidup dengan animasi CSS murni:
- **Tautan Navigasi Aktif**: Terdapat indikator garis bawah transisi warna orange pada tautan menu navigasi saat kursor menunjuk (*hover*) maupun ketika sedang berada di halaman tersebut (kelas `.active`).
- **Efek Hover Kartu & Tombol**:
  - Kartu menu dan kartu keunggulan akan sedikit terangkat ke atas (`translateY(-5px)`) dan bayangannya menjadi lebih lembut/lebar (`box-shadow`) saat disorot kursor.
  - Gambar menu akan melakukan zoom lambat (`scale(1.08)`) di dalam bingkainya saat kartu menu di-hover.
  - Tombol aksi memiliki transisi warna background dan bayangan yang halus.
- **Animasi Fade-in lembut**: Menggunakan `@keyframes fadeInUp` dengan kurva transisi *cubic-bezier* sehingga konten halaman memudar naik secara elegan seberat 0.8 detik ketika halaman pertama kali dimuat.

### E. Optimasi Aset (Bobot: 10)
- **Aset Vektor Ringan**: Logo kafe menggunakan berkas `logo.svg` yang dibangun murni dari matematika bentuk (vektor) dengan ukuran file kurang dari 2 KB, sehingga tetap tajam tanpa pecah di berbagai resolusi layar.
- **Kompresi Aset Gambar**: Seluruh gambar ilustrasi berformat `.png` dioptimalkan kompresinya agar ringan dimuat, namun tetap terlihat memukau, terang, dan bersih.
- **Gaya Re-use Gambar**: Halaman menu menyajikan 6 pilihan menu tetapi hanya mengunduh 3 gambar unik (`menu-1.png`, `menu-2.png`, `menu-3.png`) dengan teknik daur ulang (*re-use*) dengan penyesuaian teks deskripsi. Hal ini menghemat penggunaan data jaringan hingga 50%.

### F. Responsive Layout (Bobot: 20)
Menggunakan **CSS Flexbox** dan **CSS Grid** secara fleksibel tanpa JavaScript:
- **CSS Grid pada Menu**: Daftar kartu menu tersusun otomatis menggunakan properti `repeat(auto-fit, minmax(320px, 1fr))`. Di layar monitor desktop lebar akan muncul 3 kolom, di layar tablet muncul 2 kolom, dan di layar handphone lebar otomatis menyesuaikan menjadi 1 kolom penuh.
- **Flexbox Responsif**: Layout 2-kolom pada Hero dan halaman Tentang Kami otomatis berputar arah menjadi tumpukan vertikal 1-kolom pada ukuran layar di bawah `768px` menggunakan aturan Media Queries sederhana.
- **Responsivitas Menu Navigasi**: Menu navigasi atas akan melipat secara rapi di bawah logo secara simetris di ponsel pintar agar tidak memakan ruang lebar.

---

## 3. Cara Menjalankan Website

Karena website ini dibangun menggunakan HTML dan CSS statis murni tanpa ketergantungan server khusus atau JavaScript, Anda dapat menjalankannya dengan sangat mudah:

1. **Buka Berkas**: Cukup masuk ke folder `c:\uhuythor\folder_web\`.
2. **Jalankan**: Klik ganda (Double-click) pada berkas `index.html`. Berkas akan otomatis terbuka di peramban web modern Anda (seperti Google Chrome, Microsoft Edge, Safari, atau Firefox).
3. **Navigasi**: Gunakan menu navigasi di bagian atas header (Beranda, Tentang Kami, Menu) untuk beralih halaman dengan instan.
4. **Uji Responsif**: Tekan tombol `F12` pada keyboard Anda di dalam browser, klik ikon *Device Toggle* (tampilan mobile) untuk menguji keindahan tampilan responsif pada perangkat ponsel atau tablet.
