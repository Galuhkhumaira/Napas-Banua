# Napas Banua

Aplikasi web prototipe interaktif bertema pemantauan kualitas udara (ISPU), edukasi & panduan ISPA, chatbot keluhan awal, serta peta & rujukan rumah sakit/puskesmas di wilayah Kalimantan Selatan (menggunakan data simulasi).

## Fitur & Alur Utama
* **Autentikasi & Profil Pengguna (`01b_-_Auth.html` & `02_-_Beranda.html`):** Alur masuk/daftar pengguna serta ringkasan kondisi wilayah dan kelompok rentan.
* **Informasi & Panduan ISPA (`03_-_Info_ISPA.html` & `Panduan_-_*.html`):** Panduan edukasi ISPA dan informasi per wilayah kabupaten/kota di Kalimantan Selatan.
* **Chatbot & Diary Gejala Offline (`05_-_Chatbot.html`, `07_-_Gejala_berlanjut.html`, `24_-_Chatbot_-_rekomendasi.html`):** Pencatatan keluhan awal secara lokal di browser (`localStorage`) tanpa mengirim data pribadi ke server eksternal, serta panduan lanjutan atau bantuan darurat (`06_-_Bantuan_darurat.html`).
* **Peta Skematis, Rujukan & Booking Periksa Offline (`04_-_Peta_&_rumah_sakit.html`, `16_-_Daftar_rumah_sakit.html`, `Wilayah_-_*.html`):** Tampilan peta skematis wilayah, daftar fasilitas kesehatan, serta form booking pemeriksaan offline yang dapat melampirkan ringkasan riwayat keluhan dari chatbot.
* **Mode Tambahan & Admin:** Mode tanpa jaringan/ringan (`10_-_Tanpa_jaringan.html`, `11_-_Mode_ringan.html`), kuis edukasi (`08_-_Fakta_atau_mitos.html`), serta halaman alur admin (`17_-_Masuk_admin.html` – `19_-_Kelola_layanan.html`, `26_-_Perubahan_layanan_tersimpan.html`).

## Struktur Folder
* `index.html` — Titik masuk utama prototipe.
* `css/main.css` — Styling pendukung.
* `napas_banua_html/` — Kumpulan halaman HTML hasil ekspor/revisi antarmuka (`01` s.d. `26`, halaman wilayah, dan panduan).

## Cara Menjalankan Lokal
1. Clone atau unduh repository ini ke komputer Anda.
2. Buka `index.html` langsung di browser, atau jalankan menggunakan ekstensi **Live Server** di VS Code.

> **Catatan:** Seluruh data ISPU, lokasi/nomor layanan, dan simulasi alur pada prototipe ini bersifat simulasi/edukasi dan bukan alat diagnosis medis maupun pemantauan resmi *real-time*.
