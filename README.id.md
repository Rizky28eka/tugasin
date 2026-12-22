<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Tugasin: daftar tugas dengan Riverpod dan SQLite

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Riverpod](https://img.shields.io/badge/Riverpod-0B7285?style=flat-square)](#tech-stack)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#tech-stack)

Tugasin adalah aplikasi to-do yang menyimpan tugas di SQLite. Tugas punya judul, kategori, tanggal, waktu, dan catatan, tampil per tanggal di beranda, dan bisa ditandai selesai atau dihapus.

**Bentuk produk:** aplikasi seluler Android dan iOS yang berjalan offline. Ini proyek belajar.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Proyek ini melatih aplikasi Flutter berlapis, dengan data source, repository, dan provider Riverpod, di atas domain to-do yang sederhana. go_router mengurus navigasi dan flex_color_scheme mengurus tema.

## Fitur

**Tugas**
- Buat tugas dengan judul, kategori, tanggal, waktu, dan catatan.
- Beranda dikelompokkan menurut tanggal terpilih.
- Tandai tugas selesai atau hapus, dengan konfirmasi.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter<br/>go_router"]
    S --> P["Provider Riverpod"]
    P --> R["Repository tugas"]
    R --> Q[("SQLite di ponsel")]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Manajemen state | Riverpod |
| Navigasi | go_router |
| Penyimpanan di perangkat | sqflite (SQLite) |
| Model data | Equatable |
| Antarmuka | flex_color_scheme, Google Fonts, intl |

## Pengujian

Belum ada tes proyek.

## Status

Proyek belajar yang berjalan offline. Belum ada pengingat atau sinkronisasi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/tugasin.git
cd tugasin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
