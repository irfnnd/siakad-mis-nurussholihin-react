# SIA MIS Nurush Sholihin

![React](https://img.shields.io/badge/React-19-149eca?logo=react)
![Vite](https://img.shields.io/badge/Vite-6-646cff?logo=vite)
![Material UI](https://img.shields.io/badge/Material%20UI-7-007fff?logo=mui)
![License](https://img.shields.io/badge/License-MIT-green.svg)

Sistem Informasi Akademik (SIA) untuk membantu MIS Nurush Sholihin mengelola data sekolah dan kegiatan akademik melalui satu aplikasi web. Repositori ini berisi aplikasi frontend React; layanan API dikonfigurasi terpisah.

## Tangkapan layar

### Dashboard

![Dashboard admin SIA MIS Nurush Sholihin](docs/screenshots/dashboard.png)

### Modul akademik

<p align="center">
  <img src="docs/screenshots/nilai.png" alt="Halaman nilai siswa" width="49%" />
  <img src="docs/screenshots/rapor.png" alt="Halaman rapor siswa" width="49%" />
</p>

![Proses pembuatan jadwal](docs/screenshots/rapor-generate.png)

### Modul lainnya

#### Absensi siswa

![Halaman absensi siswa](docs/screenshots/absensi.png)

#### Data siswa dan pegawai

<p align="center">
  <img src="docs/screenshots/siswa.png" alt="Halaman data siswa" width="49%" />
  <img src="docs/screenshots/pegawai.png" alt="Halaman data pegawai" width="49%" />
</p>

#### Kurikulum

<p align="center">
  <img src="docs/screenshots/kelas.png" alt="Halaman data kelas" width="49%" />
  <img src="docs/screenshots/mapel.png" alt="Halaman mata pelajaran" width="49%" />
</p>

<p align="center">
  <img src="docs/screenshots/tahun-semester.png" alt="Halaman tahun ajaran dan semester" width="49%" />
  <img src="docs/screenshots/jadwal.png" alt="Halaman jadwal pelajaran" width="49%" />
</p>

![Proses pembuatan jadwal](docs/screenshots/jadwal-generate.png)

#### Manajemen pengguna

![Halaman manajemen pengguna](docs/screenshots/user.png)

> Screenshot dashboard menampilkan kondisi tanpa data API. Screenshot modul lain menggunakan data contoh.

## Fitur

- Dashboard dengan ringkasan siswa, pegawai, kelas, dan pengguna.
- Manajemen data siswa, pegawai, dan akun pengguna.
- Pengelolaan kelas, mata pelajaran, tahun ajaran, dan semester.
- Pengaturan jadwal pelajaran.
- Pencatatan absensi siswa.
- Input dan rekap nilai siswa, termasuk pengaturan bobot penilaian.
- Pengelolaan rapor dan ekspor dokumen PDF.
- Hak akses berbasis peran admin dan guru.

## Teknologi

- React 19 dan Vite 6
- Material UI (MUI) 7 dan MUI X Data Grid
- React Router
- Axios
- Recharts dan ApexCharts
- jsPDF dan jsPDF AutoTable

## Menjalankan secara lokal

### Prasyarat

- Node.js 18 atau lebih baru
- Yarn 4 (direkomendasikan; proyek menggunakan Yarn melalui `packageManager`)
- Akses ke backend API SIA

### Langkah

1. Clone repositori dan masuk ke folder proyek:

   ```bash
   git clone https://github.com/irfnnd/siakad-mis-nurussholihin-react.git
   cd siakad-mis-nurussholihin-react
   ```

2. Pasang dependensi:

   ```bash
   yarn install
   ```

3. (Opsional) Atur URL API di file `.env` pada root proyek. Jika variabel ini tidak diatur, aplikasi menggunakan URL API bawaan:

   ```env
   VITE_APP_API_URL=https://siakad-misns-api-express-js.vercel.app/api
   ```

4. Jalankan server pengembangan:

   ```bash
   yarn dev
   ```

   Buka URL lokal yang ditampilkan Vite di terminal (umumnya `http://localhost:3001`).

### Perintah lainnya

```bash
yarn build    # Membuat build produksi di folder dist
yarn preview  # Menjalankan preview build produksi
yarn lint     # Menjalankan ESLint pada source
```

## Struktur proyek

```text
.
├── public/                 # Aset publik
├── src/
│   ├── components/         # Komponen UI yang digunakan kembali
│   ├── layouts/            # Layout aplikasi
│   ├── routes/             # Rute dan pengaturan akses
│   ├── services/           # Klien API dan autentikasi
│   ├── themes/             # Tema Material UI
│   └── views/              # Dashboard dan halaman fitur
├── docs/screenshots/       # Tangkapan layar aplikasi
└── package.json
```

## Lisensi

Proyek ini menggunakan lisensi MIT. Lihat file [LICENSE](LICENSE).
