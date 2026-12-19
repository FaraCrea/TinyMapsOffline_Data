# TinyMaps Offline: data publik

Repo ini berisi data yang diunduh aplikasi TinyMaps Offline, dan bahan yang menurut lisensinya harus tetap terbuka untuk umum. Aplikasinya sendiri (APK) tidak ada di sini.

## Isi
- **Rilis `data`:** indeks cari per wilayah (`<wilayah>.tmix`, dari peta OpenStreetMap, ODbL 1.0), indeks tempat (`<wilayah>-tempat.tmix`, dari Overture Maps Places), tarif tol (`tol.txt`), dan Tempat bersama (`tempat-bersama.tmix`, ODbL 1.0). Dibuat ulang otomatis oleh workflow di `.github/workflows`.
- **`relink/`:** paket relink Mapsforge (LGPL-3.0) untuk tiap versi aplikasi.
- **`suara/`:** paket suara panduan English (Kokoro, Apache 2.0).
- **`tempat-bersama/`:** cara kerja Tempat bersama dan file kiriman tambahan.
- **`tools/`:** alat pembuat data (indeks, tempat Overture, tarif tol, Tempat bersama).
- **`PRIVASI.md`:** kebijakan privasi aplikasi.

## Lisensi data
- Data peta dan turunannya: © OpenStreetMap contributors, ODbL 1.0.
- Tempat Overture: Overture Maps Foundation; sumber Meta, Microsoft dan lainnya (CDLA Permissive 2.0), Foursquare (Apache 2.0), AllThePlaces (CC0 1.0).
- Tarif tol: angka tarif resmi, sumber tiap ruas di `tools/tol/SUMBER.md`.

Pertanyaan dan laporan: halaman Issues repo ini.
