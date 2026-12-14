# SIMPro-ProyekKita

**SIMPro-ProyekKita** adalah sistem informasi manajemen proyek (*Project Management Information System*) berbasis **Odoo 19.0** dan **PostgreSQL 15** yang dijalankan menggunakan **Docker Compose**. Proyek ini dirancang untuk mempermudah pengelolaan proyek, kolaborasi tim, penjadwalan tugas, serta pemantauan progres pekerjaan secara terpusat.

---

## Teknologi yang Digunakan

- **Platform ERP / Aplikasi:** Odoo `19.0`
- **Database:** PostgreSQL `15`
- **Containerization:** Docker & Docker Compose

---

## Struktur Direktori

```text
SIMPro-ProyekKita/
├── addons/              # Modul kustom Odoo (custom addons)
├── config/              # File konfigurasi tambahan (misalnya odoo.conf)
├── dokumentasi/         # Dokumentasi teknis, panduan pengguna, dan laporan proyek
├── docker-compose.yml   # Konfigurasi container Docker untuk Odoo 19.0 dan PostgreSQL 15
├── .gitignore           # Daftar file dan folder yang diabaikan oleh Git
└── README.md            # Dokumentasi utama repositori
```

---

## Prasyarat

Sebelum menjalankan aplikasi, pastikan perangkat sudah terpasang:
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) atau Docker Engine
- Docker Compose (sudah termasuk dalam Docker Desktop terbaru)
- Git

---

## Cara Menjalankan Aplikasi

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/username/SIMPro-ProyekKita.git
   cd SIMPro-ProyekKita
   ```

2. **Jalankan container menggunakan Docker Compose:**
   ```bash
   docker compose up -d
   ```

3. **Akses aplikasi melalui browser:**
   Buka `http://localhost:8069` untuk masuk ke antarmuka awal Odoo dan membuat *database* baru.

4. **Menghentikan layanan (tanpa menghapus data/container):**
   ```bash
   docker compose stop
   ```

---

## Informasi Container Default

| Service | Nama Container | Image | Port | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| `odoo` | `simpro_odoo` | `odoo:19.0` | `8069:8069` | Layanan utama aplikasi Odoo |
| `db` | `simpro_database` | `postgres:15` | Internal | Database PostgreSQL untuk Odoo |

> **Catatan Keamanan:** Kredensial bawaan di dalam `docker-compose.yml` (`odoo_local_only`) ditujukan khusus untuk lingkungan pengembangan lokal (*local development*). Segera ubah kata sandi sebelum melakukan *deployment* ke server produksi.
