<div align="center">

# 📊 Data Warehouse — UNIPDU Jombang

### Praktikum Data Warehouse Berbasis Firebase & Cloud Firestore

**S1 Sistem Informasi · Fakultas Sains dan Teknologi · Universitas Pesantren Tinggi Darul 'Ulum**

[![Firebase](https://img.shields.io/badge/Firebase-Cloud%20Firestore-FFCA28?logo=firebase&logoColor=222)](https://firebase.google.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-Static%20Web-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Firebase Hosting](https://img.shields.io/badge/Hosting-Firebase-FFCA28?logo=firebase&logoColor=222)](https://firebase.google.com/products/hosting)

**Satu portal untuk dokumentasi dan simulator praktikum Data Warehouse.**

[🌐 Buka Portal Praktikum](https://dwh-unipdu-4124031.web.app/) ·
[📁 Lihat Source Code](https://github.com/HusainAziz2308/dwh-unipdu-4124031/)

</div>

---

## 📖 Tentang Project

Repository ini berisi kumpulan aplikasi web dan simulator praktikum mata kuliah **Data Warehouse (41PP19002)** di Program Studi S1 Sistem Informasi, UNIPDU Jombang.

Project dikembangkan menggunakan HTML, CSS, dan JavaScript yang terhubung dengan **Cloud Firestore**. Aplikasi berjalan langsung melalui browser dan dipublikasikan menggunakan **Firebase Hosting**, sehingga praktikum dapat dilakukan tanpa harus memasang server database atau platform BI lokal.

Setiap praktikum ditempatkan pada direktori tersendiri di dalam `public/`, tetapi tetap menggunakan satu project Firebase dan satu domain Hosting.

### 🎯 Tujuan

- Mempraktikkan alur pengolahan data dari data mentah hingga informasi siap analisis.
- Memahami konsep Data Warehouse melalui simulasi yang dapat dijalankan langsung di browser.
- Menerapkan transformasi, pengujian kualitas data, pemantauan pipeline, dan analisis multidimensi.
- Mendokumentasikan proses praktikum serta hasil eksperimen dalam satu repository.

---

## 🧭 Daftar Praktikum

| Pertemuan | Topik | Fokus Pembelajaran | Aplikasi |
|:--:|---|---|---|
| **Minggu 5** | Milestone 1 — Fondasi Data Warehouse | Pengumpulan data awal, landing zone, transformasi, dan penyimpanan hasil di Firestore. | [Buka Praktikum 5](https://dwh-unipdu-4124031.web.app/praktikum5/) |
| **Minggu 6** | Modern Data Transformation dengan Simulator dbt | Model staging, intermediate, marts, `ref()`, materialization, automated tests, dan lineage DAG. | [Buka Praktikum 6](https://dwh-unipdu-4124031.web.app/praktikum6/) |
| **Minggu 7** | Data Quality & DataOps | Generic dan singular tests, CI/CD zero-defect, sandbox, circuit breaker, observability, serta data catalog. | [Buka Praktikum 7](https://dwh-unipdu-4124031.web.app/praktikum7/) |
| **Minggu 8** | Ujian Tengah Semester | Audit Kualitas Data, Automated Testing, CI/CD Gate & Observability. | [Buka UTS](https://dwh-unipdu-4124031.web.app/uts/) |
| **Minggu 9** | Lakehouse Medallion Architecture | Bronze, Silver, Gold, multi-dialect ingestion, schema enforcement/evolution, Delta Log, time travel, dan atomic rollback. | [Buka Praktikum 9](https://dwh-unipdu-4124031.web.app/praktikum9/) |
| **Minggu 10** | Semantic Layer & Modern BI | Centralized metric catalog, HOLAP, OLAP, Slice, Dice, Roll-up, Drill-down, Pivot, dan FinOps reads. | [Buka Praktikum 10](https://dwh-unipdu-4124031.web.app/praktikum10/) |

> **Catatan:** Tautan aplikasi mengarah ke direktori Firebase Hosting yang disiapkan untuk setiap pertemuan. Ketersediaan halaman mengikuti file yang sudah dipublikasikan pada Hosting.

---

## 🏗️ Arsitektur Project

Project menggunakan satu project Firebase dengan beberapa aplikasi praktikum yang terpisah berdasarkan direktori.

```text
dwh-unipdu-4124031/
│
├── firebase.json
├── .firebaserc
├── README.md
│
└── public/
    ├── index.html
    ├── 404.html
    │
    ├── assets/
    │
    ├── praktikum5/
    │   └── index.html
    ├── praktikum6/
    │   └── index.html
    ├── praktikum7/
    │   └── index.html
    ├── uts/
    │   └── index.html
    ├── praktikum9/
    │   └── index.html
    └── praktikum10/
        └── index.html
```

### Alur data

```text
Sumber Data
    │
    ▼
Landing Zone / Raw Data
    │
    ▼
Staging & Data Transformation
    │
    ▼
Intermediate Models
    │
    ▼
Data Marts / Lakehouse Silver
    │
    ▼
Gold Layer
    │
    ▼
Semantic Layer & Executive BI
```

Struktur ini menggambarkan alur konseptual lintas praktikum. Tidak semua tahap dijalankan oleh satu pipeline otomatis; beberapa tahap merupakan simulator terpisah untuk mempelajari konsep tertentu.

---

## 🧰 Teknologi yang Digunakan

| Teknologi | Peran |
|---|---|
| **HTML5** | Struktur halaman aplikasi praktikum. |
| **CSS3** | Tampilan antarmuka yang responsif. |
| **JavaScript** | Logika simulator, transformasi, pengujian, dan visualisasi interaktif. |
| **Cloud Firestore** | Penyimpanan data sumber, staging, mart, log, snapshot, dan katalog. |
| **Firebase Hosting** | Publikasi aplikasi web melalui satu domain. |
| **Firestore REST API** | Komunikasi aplikasi browser dengan Firestore. |
| **Chart.js** | Visualisasi grafik pada portal BI Minggu 10. |
| **Git & GitHub** | Version control dan dokumentasi source code. |

---

## Contoh alamat aplikasi:

```text
https://dwh-unipdu-4124031.web.app/praktikum5/
https://dwh-unipdu-4124031.web.app/praktikum6/
https://dwh-unipdu-4124031.web.app/praktikum7/
https://dwh-unipdu-4124031.web.app/uts/
https://dwh-unipdu-4124031.web.app/praktikum9/
https://dwh-unipdu-4124031.web.app/praktikum10/
```

---

## 🗃️ Gambaran Koleksi Firestore

Berikut beberapa koleksi yang digunakan dalam rangkaian praktikum:

| Prefix / Koleksi | Kegunaan |
|---|---|
| `landing_zone_raw` | Menampung data transaksi hasil proses awal. |
| `fakta_penjualan` | Menyimpan hasil transformasi fakta penjualan. |
| `dbt_*` | Menyimpan seed, dimensi, fakta, dan mart simulator Minggu 6. |
| `_dbt_*` | Menyimpan metadata view, run, dan manifest simulator dbt. |
| `stg_orders` | Sumber data uji kualitas pada Minggu 7. |
| `dim_customers` | Dimensi pelanggan untuk pengujian relasi. |
| `_pipeline` | Status gerbang CI/CD. |
| `_obs_runs` | Riwayat snapshot observability. |
| `_catalog` | Katalog metadata dan kualitas data. |
| `lakehouse_bronze_*` | Data mentah append-only pada Minggu 9. |
| `lakehouse_silver_*` | Data hasil pembersihan dan deduplikasi. |
| `lakehouse_gold_*` | Data agregat dan KPI untuk analisis. |
| `_lakehouse_*` | Log transaksi, snapshot, dan metadata Lakehouse. |
| `_semantic_metrics_catalog` | Definisi metrik terpusat pada Minggu 10. |

Koleksi yang terbentuk bergantung pada tahap praktikum dan perintah simulator yang telah dijalankan.

---

## 🔐 Catatan Keamanan

Beberapa simulasi praktikum menggunakan Firestore Security Rules yang mengizinkan akses baca dan tulis secara terbuka. Konfigurasi tersebut hanya ditujukan untuk lingkungan pembelajaran.

- Jangan gunakan Rules terbuka pada aplikasi produksi.
- Jangan menyimpan password, private key, service account JSON, atau kredensial sensitif di repository.
- Jangan memasukkan data pribadi atau data penting ke project praktikum.
- Setelah praktikum selesai, tutup akses sementara dengan Rules yang sesuai, misalnya:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

---

## 👨‍🎓 Informasi Akademik

| Informasi | Keterangan |
|---|---|
| Mata Kuliah | Data Warehouse |
| Kode Mata Kuliah | 41PP19002 |
| Program Studi | S1 Sistem Informasi |
| Fakultas | Sains dan Teknologi |
| Institusi | Universitas Pesantren Tinggi Darul 'Ulum (UNIPDU) Jombang |
| Dosen Pengampu | Nufan Balafif, S.Kom., MM. |
| Platform | Firebase & Cloud Firestore |

## 👨‍💻 Pengembang

**Husain Aziz Al Rosyid**  
Mahasiswa S1 Sistem Informasi — UNIPDU Jombang

- GitHub: [@HusainAziz2308](https://github.com/HusainAziz2308)
- Repository: [dwh-unipdu-4124031](https://github.com/HusainAziz2308/dwh-unipdu-4124031)
- Portal: [dwh-unipdu-4124031.web.app](https://dwh-unipdu-4124031.web.app/)

---

<div align="center">

**Built for Learning · Data Warehouse Practicum · UNIPDU Jombang**

*Belajar memahami data, membangun pipeline, menjaga kualitas, dan menghasilkan insight.*

</div>
