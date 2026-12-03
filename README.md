# Kotak Tanpa Tutup dengan Volume Maksimum

Project Kalkulus (materi turunan): mencari ukuran potongan pojok x pada selembar kertas
supaya kotak tanpa tutup yang dilipat dari kertas itu punya volume terbesar.

## Rumus yang dipakai

- V(x) = (P - 2x)(L - 2x)(x) = 4x^3 - 2(P+L)x^2 + PLx
- V'(x) = 12x^2 - 4(P+L)x + PL, lalu V'(x) = 0 diselesaikan dengan rumus ABC
- Akar dipilih yang memenuhi 0 < x < L/2
- Uji turunan kedua: V''(x) = 24x - 4(P+L) harus negatif

## Fitur

- Hitung langkah demi langkah untuk ukuran kertas apa saja (A4, A3, A5, atau isi sendiri)
- Tabel volume untuk beberapa nilai x
- Grafik V(x)
- Uji x pembanding (pengganti percobaan beras)
- Perbandingan dua ukuran kertas
- Unduh hasil sebagai file .txt

## Cara menjalankan

Buka `index.html` di browser. Tidak perlu instalasi.
