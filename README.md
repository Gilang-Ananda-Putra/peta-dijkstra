<div align="center">

# 🗺️ Peta Bobot Jarak Dijkstra

**Gombong ➜ Kebumen · Proyek Matematika Diskrit**

![HTML](https://img.shields.io/badge/HTML-CSS-JS-0f766e)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900)
![Gratis](https://img.shields.io/badge/API%20key-tidak%20perlu-e0a100)

</div>

## ✨ Fitur

| | Fitur |
|---|---|
| 📍 | Tambah node (A, B, C, ...) dengan mengetuk peta |
| 🔗 | Hubungkan node secara bebas dan bercabang |
| 🛣️ | Ruas mengikuti bentuk jalan, jarak dalam km |
| 📊 | Tabel bobot, bisa diedit atau dihapus |
| 🧮 | Rute terpendek dengan algoritma Dijkstra |
| 💾 | Simpan/buka proyek (.json) dan ekspor CSV |
| 🔎 | Cari tempat, atau tempel koordinat / link panjang Google Maps |
| 📱 | Bisa dipakai di HP dan desktop |

## 🚀 Hosting di GitHub Pages

1. Unggah `index.html` dan `README.md` ke repository **Public**.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch → main → / (root) → Save**.
4. Buka `https://USERNAME.github.io/NAMA-REPO/`.

## 🧭 Cara Pakai

1. **＋ Node**: ketuk peta.
2. **Hubungkan**: ketuk dua node.
3. **Geser**: pindahkan node.
4. Tab **Rute**: pilih asal dan tujuan, lalu hitung.

## 🧠 Cara Kerja

Persimpangan menjadi **simpul**, jalan menjadi **sisi**, dan jarak menjadi **bobot**. Dijkstra memilih simpul dengan jarak sementara terkecil, memperbarui tetangganya, lalu mengulang sampai tujuan tercapai.

## ⚠️ Catatan

- Perlu internet untuk peta dan rute (server publik gratis, ada batas pemakaian wajar).
- Graf dianggap **tak berarah**.
- Garis putus-putus berarti jarak garis lurus karena server rute gagal.

<div align="center">

Peta © OpenStreetMap contributors · Rute: OSRM · Pustaka: Leaflet

</div>
