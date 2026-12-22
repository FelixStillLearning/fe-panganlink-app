# PanganLink - Frontend Application

Platform web yang menghubungkan petani secara langsung dengan pembeli untuk ekosistem pangan yang lebih baik. Repositori ini merupakan aplikasi frontend **PanganLink** yang menyediakan antarmuka untuk peran **Petani**, **Pembeli**, dan **Admin**.

---

## Fitur Utama

- **Landing & Autentikasi**: Halaman beranda, login, dan registrasi (`src/features/landing`, `src/features/auth`).
- **Portal Petani** (`src/features/petani`): Dashboard, manajemen produk, pesanan masuk, riwayat transaksi, rekomendasi harga/komoditas, profil, pengaturan, dan bantuan.
- **Portal Pembeli** (`src/features/pembeli`): Dashboard, jelajah produk (`PembeliBrowsePage`), keranjang belanja (`CartContext`), pesanan, riwayat, profil, dan bantuan.
- **Portal Admin** (`src/features/admin`): Dashboard, manajemen pengguna, kelola komoditas, moderasi produk, harga pasar, tren harga (Chart.js), dan pengaturan.

---

## Teknologi

- **React 18** + **TypeScript 5** + **Vite 5**
- **Tailwind CSS 3**
- **React Router DOM 6**
- **Chart.js** + `react-chartjs-2`
- **Docker** + **Nginx** (`Dockerfile`, `nginx.conf`)
- **GitHub Actions** (`.github/workflows/ci.yml`, `deploy.yml`)

---

## Dokumentasi Terkait

- [API Documentation](./API_DOCUMENTATION.md) — Daftar integrasi endpoint dari frontend.
- Layanan terkait:
  - `be-panganlink-data-handler` (Backend Go API)
  - `be-panganlink-ai-service` (Layanan prediksi harga Python/FastAPI)

---

## Setup & Instalasi

### Persyaratan
- **Node.js** 20+
- **npm** 10+

### Langkah-langkah
1. Salin file environment:
   ```bash
   cp .env.example .env
   ```
2. Sesuaikan variabel di `.env` (`VITE_API_URL`, serta opsional Azure Storage & `VITE_MIDTRANS_CLIENT_KEY`).
3. Instal dependensi:
   ```bash
   npm install
   ```
4. Jalankan development server:
   ```bash
   npm run dev
   ```
   Akses aplikasi di `http://localhost:5173`.

### Build & Lint
```bash
npm run lint
npm run build
npm run preview
```

### Docker
```bash
docker build \
  --build-arg VITE_API_URL=http://localhost:8080/api/v1 \
  -t fe-panganlink-app .
docker run -p 8080:80 fe-panganlink-app
```

---

## Tim Pengembang

Proyek tugas mata kuliah Komputasi Awan oleh:
Ghinova Klarisa Irawadi, Felix Angga Resky, Parisan Apro, Raelqiansyah Putranta Dibrata, Difie Anggely.
