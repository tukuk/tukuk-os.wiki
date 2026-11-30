# Dokumentasi Rasmi: Tukuk & Tukuk-OS

Selamat datang ke halaman Wiki bagi ekosistem **Tukuk** dan **Tukuk-OS**. Dokumentasi ini merangkumi gambaran keseluruhan seni bina, ciri utama, panduan penggunaan, serta struktur pembangunan projek.

---

## Jadual Kandungan
1. [Pengenalan](#1-pengenalan)
2. [Tukuk (Enjin Teras & Utiliti Web)](#2-tukuk-enjin-teras--utiliti-web)
3. [Tukuk-OS (Antaramuka Sistem Operasi Web)](#3-tukuk-os-antaramuka-sistem-operasi-web)
4. [Perbandingan Ringkas](#4-perbandingan-ringkas)
5. [Struktur & Komponen Utama](#5-struktur--komponen-utama)
6. [Panduan Pemasangan & Akses](#6-panduan-pemasangan--akses)
7. [Pelan Hala Tuju (Roadmap)](#7-pelan-hala-tuju-roadmap)
8. [Sumbangan & Sokongan](#8-sumbangan--sokongan)

---

## 1. Pengenalan

Ekosistem ini dibina untuk menggabungkan kelajuan carian web ringan dengan pengalaman penggunaan seakan-akan telefon pintar terus di dalam pelayar (*browser*). Tanpa memerlukan proses pendaftaran akaun yang rumit, pengguna boleh mengakses pelbagai alatan harian, pembantu AI, dan aplikasi web dari satu tempat.

---

## 2. Tukuk (Enjin Teras & Utiliti Web)

**Tukuk** bertindak sebagai lapisan asas (*core layer*) yang mengendalikan carian pantas, privasi pengguna, dan modul utiliti web ringan.

### Ciri-Ciri Utama Tukuk
* **Carian Pantas & Ringan:** Direka untuk memaparkan hasil carian dengan masa muat yang minimum serta penggunaan data yang rendah.
* **Mesra Privasi:** Mengurangkan kebergantungan kepada penjejakan (*tracking*) berlebihan dan membolehkan penggunaan segera tanpa log masuk wajib.
* **Alatan Web Bersepadu:** Menyediakan akses terus kepada fungsi asas seperti kamus, penterjemah, penukar unit, dan kalkulator terus daripada hasil carian.
* **Reka Bentuk Responsif:** Boleh digunakan dengan lancar pada pelayar komputer meja (*desktop*) mahupun peranti mudah alih.

---

## 3. Tukuk-OS (Antaramuka Sistem Operasi Web)

**Tukuk-OS** (`tukuk.org/os`) ialah lapisan antaramuka visual berbentuk *"web phone"* atau sistem operasi berasaskan pelayar yang menyusun kesemua aplikasi dan perkhidmatan Tukuk dalam satu persekitaran interaktif.

### Ciri-Ciri Utama Tukuk-OS
* **Antaramuka Telefon Pintar:**
  * Skrin kunci (*Lock Screen*) dengan paparan masa, tarikh, dan pintasan pantas.
  * Skrin utama (*Home Screen*) berasaskan grid ikon aplikasi yang boleh disusun.
  * Panel tetapan pantas (*Quick Tiles*) untuk kawalan tema, bunyi, dan paparan.
* **Aplikasi Terbina Dalam (*Built-in Apps*):**
  * **Pembantu AI & Sembang:** Ruangan interaksi pintar untuk menjawab soalan, menjana teks, dan membantu tugasan harian.
  * **Utiliti & Produktiviti:** Nota, dokumen ringkas, cuaca, peta, kalendar, serta penterjemah bahasa.
  * **Hiburan & Media:** Permainan web ringan, suapan berita, dan pemain media.
* **Penyesuaian (*Customization*):**
  * Sokongan tema gelap/cerah (*Dark / Light Mode*), penukaran kertas dinding (*wallpaper*), dan susun atur ikon.
* **Sokongan PWA & Mudah Alih:**
  * Boleh dipasang sebagai *Progressive Web App* (PWA) pada skrin utama telefon atau komputer untuk pengalaman seakan aplikasi natif.

---

## 4. Perbandingan Ringkas

| Aspek | Tukuk | Tukuk-OS |
| :--- | :--- | :--- |
| **Peranan** | Enjin carian & teras utiliti web | Antaramuka sistem operasi berasaskan web (*Web OS*) |
| **Fokus Utama** | Kelajuan carian, akses maklumat & privasi | Pengalaman aplikasi bersepadu & aliran kerja visual |
| **Antaramuka** | Halaman carian minimalis | Skrin utama, ikon aplikasi, panel tetapan & skrin kunci |
| **Keperluan Akaun** | Tidak wajib | Tidak wajib (tetapan disimpan secara tempatan / pelayar) |

---

## 5. Struktur & Komponen Utama

Jika repositori ini digunakan untuk pembangunan atau penjejakan kod, struktur asasnya boleh dibahagikan seperti berikut:

```text
├── core/               # Logik carian utama & pengurusan API Tukuk
├── os-ui/              # Komponen antaramuka Tukuk-OS (skrin utama, dock, status bar)
├── apps/               # Modul aplikasi terbina dalam (AI chat, cuaca, nota, permainan)
├── themes/             # Konfigurasi tema, ikon, dan wallpaper
└── docs/               # Dokumentasi tambahan & nota keluaran
