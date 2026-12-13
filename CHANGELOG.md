# Catatan Perubahan

Riwayat perubahan per commit beserta daftar berkas yang berubah di repositori ini (terbaru di atas).

Keterangan status: `A` Ditambahkan · `M` Diubah · `D` Dihapus · `R` Diganti nama

## Daftar Isi

- [2026-12-13: Menghapus pustaka mapclassify dan impor numpy yang tidak terpakai](#2026-12-13-menghapus-pustaka-mapclassify-dan-impor-numpy-yang-tidak-terpakai)
- [`e2e1ba1` (2026-12-12): Memisahkan inferensi Moran global dan eksplorasi LISA](#e2e1ba1-2026-12-12-memisahkan-inferensi-moran-global-dan-eksplorasi-lisa)
- [`5458385` · 2026-12-07 — Memperbarui catatan perubahan dengan daftar isi dan penjelasan berkas](#5458385-2026-12-07-memperbarui-catatan-perubahan-dengan-daftar-isi-dan-penjelasan-berkas)
- [`903f0f1` · 2026-12-06 — Menambahkan catatan perubahan bahasa Indonesia dan menautkannya dari README](#903f0f1-2026-12-06-menambahkan-catatan-perubahan-bahasa-indonesia-dan-menautkannya-dari-readme)
- [`2d7b267` · 2026-11-22 — Menyimpan ulang output sel eksekusi pada Praktikum_Geospasial.ipynb](#2d7b267-2026-11-22-menyimpan-ulang-output-sel-eksekusi-pada-praktikum_geospasialipynb)
- [`c39d175` · 2026-11-22 — Memperbarui tautan README dan menyederhanakan tabel modul](#c39d175-2026-11-22-memperbarui-tautan-readme-dan-menyederhanakan-tabel-modul)
- [`c7af5b8` · 2026-11-22 — Membersihkan output sel tersimpan di Praktikum_Geospasial.ipynb](#c7af5b8-2026-11-22-membersihkan-output-sel-tersimpan-di-praktikum_geospasialipynb)
- [`5f0bd35` · 2026-11-22 — Menyimpan pembaruan notebook dari Google Colab](#5f0bd35-2026-11-22-menyimpan-pembaruan-notebook-dari-google-colab)
- [`c7513e3` · 2026-11-21 — Menyederhanakan judul bagian pada Praktikum_Geospasial.ipynb](#c7513e3-2026-11-21-menyederhanakan-judul-bagian-pada-praktikum_geospasialipynb)
- [`a8b9bf8` · 2026-11-21 — Menghapus sel ringkasan jadwal di awal Praktikum_Geospasial.ipynb](#a8b9bf8-2026-11-21-menghapus-sel-ringkasan-jadwal-di-awal-praktikum_geospasialipynb)
- [`af38d3a` · 2026-11-21 — Mengganti nama berkas notebook menjadi Praktikum_Geospasial.ipynb](#af38d3a-2026-11-21-mengganti-nama-berkas-notebook-menjadi-praktikum_geospasialipynb)
- [`7fa6469` · 2026-11-21 — Mengganti nama notebook solusi menjadi Praktikum Geospasial.ipynb](#7fa6469-2026-11-21-mengganti-nama-notebook-solusi-menjadi-praktikum-geospasialipynb)
- [`3eb04c6` · 2026-11-20 — Memperbaiki tautan repositori dan menambahkan .gitignore](#3eb04c6-2026-11-20-memperbaiki-tautan-repositori-dan-menambahkan-gitignore)
- [`7fe2d93` · 2026-11-20 — Unggahan awal materi dan dataset praktikum geospasial](#7fe2d93-2026-11-20-unggahan-awal-materi-dan-dataset-praktikum-geospasial)

## 2026-12-13: Menghapus pustaka mapclassify dan impor numpy yang tidak terpakai

Audit kode menemukan bahwa notebook memasang dan mengimpor `mapclassify` tanpa pernah memakainya (peta dibuat dengan `folium` dan matplotlib tanpa `scheme=`), dan `scripts/prep_data.py` mengimpor `numpy` tanpa memakainya. Keduanya dihapus agar instalasi lebih ringan; hasil analisis tidak berubah.

### Ringkasan perubahan

- **Dependensi notebook (`Praktikum_Geospasial.ipynb`):** sel persiapan tidak lagi mengimpor dan memasang `mapclassify`; `folium`, `libpysal`, dan `esda` tetap dipasang karena dipakai.
- **Daftar paket (`requirements.txt`):** baris `mapclassify` dihapus.
- **Skrip data (`scripts/prep_data.py`):** impor `numpy` yang tidak dipakai dihapus.

### Berkas berubah (4)

- `M` `CHANGELOG.md` — Mencatat pembersihan ini dan mengisi hash commit sebelumnya.
- `M` `Praktikum_Geospasial.ipynb` — Menghapus impor dan pemasangan mapclassify yang tidak dipakai.
- `M` `requirements.txt` — Menghapus mapclassify.
- `M` `scripts/prep_data.py` — Menghapus impor numpy yang tidak dipakai.

## `e2e1ba1` (2026-12-12): Memisahkan inferensi Moran global dan eksplorasi LISA

Uji global belum memberi cukup bukti autokorelasi. Bukti lokal perlu dibaca bersama koreksi pengujian berganda.

### Ringkasan perubahan

- **Metode (`Praktikum_Geospasial.ipynb`)** Melaporkan probabilitas mentah dan terkoreksi untuk 38 pengujian.
- **Interpretasi (`docs/PANDUAN_PRAKTIKUM.md`)** Memisahkan sensitivitas pilihan k dari hipotesis penyebab yang belum diuji.

### Berkas berubah (3)

- `M` `CHANGELOG.md` — Mencatat revisi ini dan menautkan commit sebelumnya.
- `M` `Praktikum_Geospasial.ipynb` — Melaporkan probabilitas mentah dan terkoreksi untuk 38 pengujian.
- `M` `docs/PANDUAN_PRAKTIKUM.md` — Memisahkan sensitivitas pilihan k dari hipotesis penyebab yang belum diuji.

## `5458385` (2026-12-07): Memperbarui catatan perubahan dengan daftar isi dan penjelasan berkas

Merombak catatan perubahan berbahasa Indonesia ini untuk mengisi commit `903f0f1` dan `2d7b267` yang belum tercatat, menambahkan daftar isi yang dapat diklik, memperluas penjelasan setiap commit dengan ringkasan naratif dan poin perubahan, serta memberi keterangan pada tiap berkas.

### Ringkasan perubahan

- **Pengisian riwayat commit (`CHANGELOG.md`):** Menambahkan entri `903f0f1` (`2026-12-06`) dan `2d7b267` (`2026-11-22`) beserta seluruh commit sebelumnya secara berurutan dari terbaru.
- **Navigasi dan anotasi terstruktur (`CHANGELOG.md`):** Menambahkan bagian `## Daftar Isi` dengan anchor bertanda hubung tunggal yang kompatibel dengan GitHub, ringkasan naratif, poin `### Ringkasan perubahan` untuk commit substantif, dan keterangan status `A`/`M`/`D`/`R` pada setiap berkas.

### Berkas berubah (1)

- `M` `CHANGELOG.md` — Menulis ulang catatan perubahan dengan daftar isi, pengisian commit `903f0f1` dan `2d7b267`, ringkasan naratif, dan penjelasan berkas

## `903f0f1` (2026-12-06): Menambahkan catatan perubahan bahasa Indonesia dan menautkannya dari README

Menambahkan berkas catatan perubahan awal per commit dalam bahasa Indonesia serta mencantumkan dan menautkannya pada `README.md`.

### Ringkasan perubahan

- **Catatan perubahan awal (`CHANGELOG.md`):** Membuat catatan riwayat commit berbahasa Indonesia mulai dari unggahan awal `7fe2d93`.
- **Navigasi di README (`README.md`):** Mencantumkan `CHANGELOG.md` pada diagram struktur repo dan menambahkan tautan di bawahnya.

### Berkas berubah (2)

- `A` `CHANGELOG.md` — Menambahkan catatan perubahan awal per commit dalam bahasa Indonesia
- `M` `README.md` — Mencantumkan dan menautkan `CHANGELOG.md` pada bagian struktur repo

## `2d7b267` (2026-11-22): Menyimpan ulang output sel eksekusi pada Praktikum_Geospasial.ipynb

Menyimpan kembali hasil eksekusi seluruh 26 sel keluaran ke dalam `Praktikum_Geospasial.ipynb` agar pembaca dapat langsung meninjau peta, tabel, dan hasil perhitungan tanpa harus menjalankan ulang notebook.

### Berkas berubah (1)

- `M` `Praktikum_Geospasial.ipynb` — Menyimpan output eksekusi lengkap untuk 26 sel keluaran pada notebook praktikum

## `c39d175` (2026-11-22): Memperbarui tautan README dan menyederhanakan tabel modul

Memperbarui tautan lencana Colab dan perintah menjalankan di komputer lokal pada `README.md` agar mengarah ke `Praktikum_Geospasial.ipynb`, sekaligus menghapus kolom durasi menit dari tabel modul.

### Berkas berubah (1)

- `M` `README.md` — Memperbarui tautan Colab, perintah Jupyter lokal, struktur repo ke `Praktikum_Geospasial.ipynb`, dan menyederhanakan tabel modul

## `c7af5b8` (2026-11-22): Membersihkan output sel tersimpan di Praktikum_Geospasial.ipynb

Membersihkan seluruh 26 output sel yang tersimpan pada `Praktikum_Geospasial.ipynb` melalui Google Colab menjelang sesi eksekusi bersih.

### Berkas berubah (1)

- `M` `Praktikum_Geospasial.ipynb` — Menghapus seluruh output sel tersimpan di notebook melalui Google Colab

## `5f0bd35` (2026-11-22): Menyimpan pembaruan notebook dari Google Colab

Memperbarui isi dan struktur sel pada `Praktikum_Geospasial.ipynb` langsung dari Google Colab untuk menyesuaikan materi sebelum pelaksanaan praktikum.

### Berkas berubah (1)

- `M` `Praktikum_Geospasial.ipynb` — Menyimpan revisi sel kode, narasi, dan keluaran notebook dari Google Colab

## `c7513e3` (2026-11-21): Menyederhanakan judul bagian pada Praktikum_Geospasial.ipynb

Menghapus keterangan durasi menit dan kode referensi ToR dari judul subbagian modul di `Praktikum_Geospasial.ipynb` agar alur pembacaan lebih ringkas.

### Berkas berubah (1)

- `M` `Praktikum_Geospasial.ipynb` — Menghapus label durasi menit dan kode ToR pada judul bagian modul

## `a8b9bf8` (2026-11-21): Menghapus sel ringkasan jadwal di awal Praktikum_Geospasial.ipynb

Menghapus sel pembuka berisi tabel jadwal menit dan awalan `M0`–`M8` dari judul bagian agar peserta langsung memulai praktikum dari bagian Persiapan.

### Berkas berubah (1)

- `M` `Praktikum_Geospasial.ipynb` — Menghapus sel pembuka tabel jadwal dan awalan kode modul pada judul bagian

## `af38d3a` (2026-11-21): Mengganti nama berkas notebook menjadi Praktikum_Geospasial.ipynb

Mengganti nama berkas `Praktikum Geospasial.ipynb` menjadi `Praktikum_Geospasial.ipynb` agar tidak mengandung spasi pada jalur URL dan perintah terminal.

### Berkas berubah (1)

- `R` `Praktikum Geospasial.ipynb` -> `Praktikum_Geospasial.ipynb` — Mengganti spasi dengan garis bawah pada nama berkas notebook

## `7fa6469` (2026-11-21): Mengganti nama notebook solusi menjadi Praktikum Geospasial.ipynb

Mengganti nama `Praktikum_Geospasial_SOLUSI.ipynb` menjadi `Praktikum Geospasial.ipynb` agar menjadi berkas utama praktikum.

### Berkas berubah (1)

- `R` `Praktikum_Geospasial_SOLUSI.ipynb` -> `Praktikum Geospasial.ipynb` — Mengganti nama berkas notebook solusi menjadi nama praktikum umum

## `3eb04c6` (2026-11-20): Memperbaiki tautan repositori dan menambahkan .gitignore

Menambahkan berkas `.gitignore` untuk mengabaikan folder keluaran sementara serta mengganti URL templat GitHub dengan alamat repositori `Febrianggi/praktikum-geospasial-fokasi`.

### Ringkasan perubahan

- **Aturan abaikan Git (`.gitignore`):** Mengabaikan folder `output/` hasil eksekusi notebook, `.ipynb_checkpoints/`, `__pycache__/`, `*.pyc`, `.DS_Store`, dan `Thumbs.db`.
- **Tautan repositori (`README.md`, `Praktikum_Geospasial_SOLUSI.ipynb`):** Mengganti placeholder `NAMA_PENGGUNA/praktikum-geospasial-fokasi-2026` dengan `Febrianggi/praktikum-geospasial-fokasi` pada lencana Colab, perintah `git clone`, dan `URL_DATA`.

### Berkas berubah (3)

- `A` `.gitignore` — Menambahkan aturan abaikan untuk `output/` dan berkas sementara Python/Jupyter
- `M` `Praktikum_Geospasial_SOLUSI.ipynb` — Memperbarui `URL_DATA` unduhan `data_praktikum.zip` ke repositori `Febrianggi/praktikum-geospasial-fokasi`
- `M` `README.md` — Memperbarui tautan Colab dan perintah `git clone` ke repositori resmi

## `7fe2d93` (2026-11-20): Unggahan awal materi dan dataset praktikum geospasial

Mengunggah materi lengkap praktikum data geospasial Python FOKASI 2.0 2026, mencakup notebook praktikum, skrip persiapan data, dataset sumber dan olahan 38 provinsi serta katalog gempa USGS, paket Colab, panduan pemateri, dan `README.md`.

### Ringkasan perubahan

- **Notebook dan panduan (`Praktikum_Geospasial_SOLUSI.ipynb`, `docs/PANDUAN_PRAKTIKUM.md`, `README.md`, `requirements.txt`):** Mengunggah notebook lengkap modul M0–M8, panduan jadwal dan tanya jawab pemateri, daftar dependensi Python, serta dokumentasi utama.
- **Data mentah, olahan, dan skrip persiapan (`data/`, `data_praktikum.zip`, `scripts/prep_data.py`):** Mengunggah batas 38 provinsi GeoJSON, data ketahanan bangunan BPS SLHI 2025 Tabel 2.5.14, katalog gempa USGS M ≥ 4,5 2026, templat GPS, dan skrip pembentuk dataset olahan.

<details>
<summary>Berkas berubah (16)</summary>

- `A` `Praktikum_Geospasial_SOLUSI.ipynb` — Menambahkan notebook praktikum lengkap dengan modul M0–M8 dan keluaran awal
- `A` `README.md` — Menambahkan dokumentasi awal cara menjalankan, daftar modul, dan sumber data
- `A` `data/olahan/batas_38_provinsi.geojson` — Menambahkan GeoJSON batas 38 provinsi hasil pembersihan untuk notebook
- `A` `data/olahan/bps_tabel_2_5_14_ketahanan_bangunan.csv` — Menambahkan CSV bersih persentase ketahanan bangunan per provinsi 2024
- `A` `data/olahan/episentrum_dikeluarkan.csv` — Menambahkan daftar episentrum gempa yang tersaring saat validasi
- `A` `data/olahan/episentrum_valid.csv` — Menambahkan katalog episentrum gempa USGS valid untuk analisis spasial
- `A` `data/olahan/ringkasan_validasi.json` — Menambahkan ringkasan JSON jumlah titik valid dan dikeluarkan saat persiapan data
- `A` `data/sumber/batas_38_provinsi_denyherianto.geojson` — Menambahkan GeoJSON mentah batas 38 provinsi Indonesia
- `A` `data/sumber/bps_slhi2025_hlm288.txt` — Menambahkan salinan teks halaman 288 publikasi BPS SLHI 2025
- `A` `data/sumber/bps_tabel_2_5_14_hlm262.png` — Menambahkan gambar tangkapan tabel BPS Tabel 2.5.14
- `A` `data/sumber/usgs_gempa_2026_M4.5.csv` — Menambahkan CSV mentah katalog gempa USGS M ≥ 4,5 tahun 2026
- `A` `data/templat_pencatatan_gps.csv` — Menambahkan templat CSV kosong untuk pencatatan koordinat GPS lapangan
- `A` `data_praktikum.zip` — Menambahkan arsip ZIP berisi folder `data/` untuk unduhan otomatis di Google Colab
- `A` `docs/PANDUAN_PRAKTIKUM.md` — Menambahkan panduan jadwal, alur demo, dan tanya jawab untuk pemateri
- `A` `requirements.txt` — Menambahkan daftar pustaka Python yang diperlukan untuk menjalankan praktikum lokal
- `A` `scripts/prep_data.py` — Menambahkan skrip Python untuk menghasilkan `data/olahan/` dari `data/sumber/`

</details>
