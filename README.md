# Sistem Pendukung Keputusan Sinyal Trading USD/IDR Menggunakan Metode Fuzzy Tsukamoto

Repositori ini berisi kode sumber (Python/Google Colab) dan dataset historis untuk penelitian ilmiah yang berjudul:
> **"Sistem Pendukung Keputusan Sinyal Trading USD/IDR Menggunakan Metode Fuzzy Tsukamoto dengan Input Indikator Relative Strength Index (RSI) dan Volatilitas Harian"**

## Tim Penulis
1. **Muhamad Faris Abdillah** — Program Studi Informatika, UIN K.H. Abdurrahman Wahid Pekalongan
2. **Muhammad Rofi’ Ihsan** — Program Studi Informatika, UIN K.H. Abdurrahman Wahid Pekalongan
3. **Muhammad Rikzam Kamal** — Program Studi Informatika, UIN K.H. Abdurrahman Wahid Pekalongan

## Ringkasan Metode
Sistem ini dirancang untuk menghasilkan rekomendasi sinyal transaksi (**Buy**, **Hold**, dan **Sell**) pada pasangan mata uang **USD/IDR** secara objektif menggunakan logika **Fuzzy Tsukamoto**:

* **Dataset:** Data historis nilai tukar harian USD/IDR dari Investing.com periode **31 Oktober 2025 – 30 Oktober 2026**.
* **Variabel Input (Fuzzifikasi):**
  1. **RSI-14:** *Oversold*, *Netral*, dan *Overbought*.
  2. **Volatilitas Harian:** *Rendah*, *Sedang*, dan *Tinggi*.
* **Basis Aturan (*Rule Base*):** Terdiri dari **9 aturan inferensi (R1–R9)** yang mengombinasikan kondisi momentum RSI-14 dan tingkat volatilitas harian.
* **Defuzzifikasi:** Menggunakan metode rata-rata terbobot (*weighted average*) untuk menghasilkan nilai tegas (*crisp output*) sinyal keputusan.

## Struktur Repositori
```text
├── data/
│   └── usdidr_investing_2025_2026.csv   # Dataset historis USD/IDR
├── fuzzy_tsukamoto_usdidr.ipynb       # Notebook utama pengolahan & simulasi
├── requirements.txt                   # Daftar pustaka Python yang digunakan
└── README.md                          # Dokumentasi repositori
