# Kelompok 08 — Perbandingan Kinerja Tesseract OCR dan PaddleOCR untuk Pembacaan Tanggal Kedaluwarsa pada Kemasan Produk

## Deskripsi

Repository ini berisi kode eksperimen yang digunakan dalam penelitian mengenai perbandingan kinerja Tesseract OCR dan PaddleOCR dalam membaca tanggal kedaluwarsa pada kemasan produk serta analisis pengaruh preprocessing citra menggunakan Median Filter terhadap hasil pengenalan teks.

Penelitian menggunakan ExpDate Dataset – Products-Real, yang terdiri atas 1.102 citra Train dan 665 citra Evaluation. Anotasi bounding box digunakan untuk mengekstraksi Region of Interest (ROI) yang berisi tanggal kedaluwarsa.

Eksperimen meliputi pengujian baseline, screening berbagai metode preprocessing, serta evaluasi akhir menggunakan citra original dan Median Filter pada kedua mesin OCR.

## Dataset

Dataset yang digunakan adalah ExpDate Dataset – Products-Real, yaitu dataset citra kemasan produk yang dilengkapi anotasi teks dan bounding box tanggal kedaluwarsa.

Dataset terdiri atas:
- Data Train: 1.102 citra, dengan 922 ROI terpilih.
- Data Evaluation: 665 citra, dengan 525 ROI terpilih.

Dataset yang telah dipersiapkan untuk eksperimen dapat diunduh melalui Google Drive berikut:

- [Download Dataset ExpDate (Google Drive)](https://drive.google.com/drive/folders/1mtBG_tVg25kextGR-_VnpWCPBrf51NMJ?usp=sharing)

Dataset asli dapat diakses melalui sumber berikut:

- [ExpDate Dataset – Official Website](https://felizang.github.io/expdate/index_dataset.html)

## Panduan Menjalankan

### 1. Clone repository atau unduh repository ini

```bash
git clone https://github.com/elyatasidjawa/Kelompok_08_Perbandingan_OCR_Tanggal_Kedaluwarsa.git
```

### 2. Buka folder repository menggunakan Visual Studio Code

### 3. Pastikan Python dan ekstensi Jupyter telah terpasang di VS Code

### 4. Unduh dataset dari Google Drive dan susun folder dataset sesuai struktur berikut:

```bash
data/
├── train/
│   ├── images/
│   └── annotations.json
└── evaluation/
    ├── images/
    └── annotations.json
```

### 5. Install dependensi yang dibutuhkan melalui terminal VS Code

```bash
python -m pip install numpy pandas matplotlib opencv-python pytesseract paddleocr pillow
```

Pastikan Tesseract OCR telah terinstal pada perangkat dan dapat diakses oleh Python.

### 6. Buka file notebook berikut

`code/eksperimen_pcd.ipynb`

### 7. Pilih Python Interpreter atau Kernel yang telah terpasang dependensi, kemudian jalankan setiap cell notebook secara berurutan menggunakan VS Code
