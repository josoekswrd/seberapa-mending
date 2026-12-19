[README (1).md](https://github.com/user-attachments/files/36590919/README.1.md)
# Seberapa Mending? 🤔

Web app untuk membandingkan dirimu dengan orang Indonesia lain: gaji, tinggi, berat, pendidikan, rokok, olahraga, tidur, rumah, sampai IQ. Hasilnya bisa dibagikan sebagai gambar Story atau teks ke X, Threads, dan WhatsApp.

Demo: https://seberapa-mending.vercel.app

> Untuk hiburan, bukan nasihat keuangan, kesehatan, atau psikologi. Semua angka adalah perkiraan.

## Privasi

Semua hitungan berjalan di browser. Aplikasi ini tidak menyimpan dan tidak mengirim data pribadimu ke server mana pun. Teks ringkasan baru keluar dari halaman kalau kamu sendiri menekan tombol bagikan atau salin.

## Kartu yang tersedia

| Kelompok | Kartu |
|---|---|
| 💰 Cuan | Gaji, gaji di provinsi, jam kerja, perjalanan kerja, rumah, kendaraan |
| 💪 Badan | Tinggi, berat (IMT), rokok, olahraga, jam tidur |
| 🌱 Hidup | Pendidikan, status, jumlah anak, screen time, IQ |

Tiap kartu punya bagian "Tahukah kamu?" berisi fakta singkat.

## Sumber data

- **Gaji:** BPS, Sakernas Agustus 2026, rata-rata upah menurut umur dan jenis kelamin.
- **Gaji provinsi:** BPS, Sakernas Mei 2026 (dirangkum KarirAman); UMP 2026 dan 2027 dari pemberitaan, cek keputusan gubernur untuk angka resmi.
- **Jam kerja:** BPS, Sakernas Agustus 2025.
- **Perjalanan kerja:** BPS, Survei Komuter Jabodetabek 2023 (hanya Jabodetabek).
- **Rumah dan kendaraan:** BPS, Susenas Maret 2025 dan Maret 2026 (per rumah tangga).
- **Pendidikan, status, jumlah anak:** BPS, Sensus Penduduk 2020 Long Form (jumlah anak hanya untuk perempuan).
- **Rokok:** BPS 2025, disesuaikan jenis kelamin dengan Survei Kesehatan Indonesia 2023.
- **Tinggi dan IMT:** perkiraan distribusi dari survei kesehatan nasional.
- **Jam tidur:** survei online YouGov, Desember 2023 (bukan data resmi).
- **Screen time:** survei APJII 2026, lama akses internet (bukan catatan HP).
- **IQ:** memakai skala standar tes (rata-rata 100, simpangan baku 15), bukan data penduduk Indonesia.

Rincian cara hitung ada di bagian "Sumber data & cara hitung" di dalam aplikasi.

## Keterbatasan

- Posisi persen untuk gaji, tinggi, dan berat adalah **estimasi** dari distribusi statistik, bukan peringkat sebenarnya.
- Data rumah dan kendaraan dihitung per rumah tangga, bukan per orang.
- Kartu perjalanan hanya mewakili komuter Jabodetabek.
- Angka beberapa kartu berasal dari survei yang berbeda tahun dan metode.

## Menjalankan

Satu file HTML tanpa build dan tanpa dependensi. Buka `index.html` di browser, atau deploy sebagai situs statis (Vercel, Netlify, GitHub Pages). Di Vercel, pilih Framework Preset **Other** dan kosongkan semua perintah build.

Font Baloo 2 dan Plus Jakarta Sans dimuat dari Google Fonts.

## Struktur

```
index.html   # seluruh aplikasi (HTML, CSS, JS)
README.md
```
