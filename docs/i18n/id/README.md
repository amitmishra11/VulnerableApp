---
layout: default
title: Bahasa Indonesia
parent: Locale
---

[English](https://github.com/SasanLabs/VulnerableApp/blob/master/docs/index.md) | [Русский](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/ru/README.md) | [简体中文](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/zh-CN/README.md) | [हिन्दी](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/hi/README.md) | [ਪੰਜਾਬੀ](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/pu/README.md) | [한국어](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/ko/README.md) | [Português (Brasil)](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/pt-BR/README.md) | [Français](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/fr/README.md) | [Bahasa Indonesia](https://github.com/SasanLabs/VulnerableApp/tree/master/docs/i18n/id/README.md)

# ![OWASP VulnerableApp](https://raw.githubusercontent.com/SasanLabs/VulnerableApp/master/docs/logos/Coloured/iconColoured.png) OWASP VulnerableApp

![OWASP Incubator](https://img.shields.io/badge/owasp-incubator-blue.svg) ![](https://img.shields.io/github/v/release/SasanLabs/VulnerableApp?style=flat) [![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) ![Java CI with Gradle](https://github.com/SasanLabs/VulnerableApp/workflows/Java%20CI%20with%20Gradle/badge.svg) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com) [![Docker Pulls](https://badgen.net/docker/pulls/sasanlabs/owasp-vulnerableapp?icon=docker&label=pulls)](https://hub.docker.com/r/sasanlabs/owasp-vulnerableapp/) [![codecov](https://codecov.io/gh/SasanLabs/VulnerableApp/graph/badge.svg?token=DTS3PA8WXZ)](https://codecov.io/gh/SasanLabs/VulnerableApp)

## Putuskan. Pindai. Reproduksi. Uji bandwidth. Perbaiki.

OWASP VulnerableApp adalah aplikasi web yang sengaja dibuat rentan, dirancang terutama untuk memvalidasi dan membenchmark alat keamanan melalui skenario uji yang dapat direproduksi, sambil tetap mendukung pembelajaran dan eksperimen.

### 🔍 Yang membedakannya
Berbeda dengan aplikasi rentan tradisional, VulnerableApp dirancang sebagai ekosistem keamanan yang dapat diuji, bukan aplikasi latihan statis.

### Ini memungkinkan:

- 🔬 Benchmarking pemindai seperti Burp Suite, OWASP ZAP, dan mesin DAST khusus
- 🧩 Desain kerentanan modular yang memungkinkan skenario baru tanpa mengubah layanan inti
- 📊 Pengujian regresi keamanan di berbagai rilis dan lingkungan
- 🎯 Simulasi permukaan serangan yang realistis untuk pola aplikasi web modern
- 🧪 Perilaku kerentanan yang deterministik untuk hasil pemindaian yang dapat diulang
- 🧠 Dibuat untuk insinyur keamanan, peneliti, dan pendidik

![Seluruh tumpukan arsitektur](../../logos/Sasanlabs/english.png)


### VulnerableApp membantu Anda:

- Memvalidasi bagaimana alat keamanan berperilaku di berbagai pola kerentanan yang diketahui
- Membangun lingkungan yang terkontrol untuk eksperimen keamanan
- Memperluas cakupan kerentanan saat teknik serangan baru muncul
- Menjalankan pipeline pengujian keamanan yang konsisten dan dapat diulang

### ⚙️ Mengapa ini penting

Sebagian besar aplikasi rentan adalah:
- Statis
- Sulit diperluas
- Dirancang hanya untuk pembelajaran manual

### VulnerableApp dibuat untuk:
automatisasi, reproduksibilitas, dan evolusi

## Antarmuka Pengguna
#### Mode Tantangan
![Challenge Mode](../../gifs/challenge-mode.gif)

#### Beralih Mode (Challenge & Scanner)
![Switching Modes](../../gifs/scanner-mode.gif)

#### Endpoint Mode Pemindai (DAST & SAST)
![Scanner Mode](../../gifs/scanner-mode1.gif)

#### Pembanding Benchmark Mode Pemindai
![Scanner Benchmark](../../gifs/scanner-benchmark.gif)

### Menjalankan proyek
Ada 2 cara untuk menjalankan proyek:
1. Cara paling sederhana adalah menggunakan kontainer Docker yang akan menjalankan VulnerableApplication lengkap dengan semua komponen. Untuk menjalankan aplikasi sebagai aplikasi Docker, ikuti langkah berikut:
    1. Unduh dan instal [Docker Compose](https://docs.docker.com/compose/install/)
    2. Kloning repositori GitHub ini
    3. Buka terminal dan arahkan ke direktori akar proyek
    4. Jalankan perintah ```docker-compose pull && docker-compose up```
    5. Buka browser dan kunjungi `http://localhost`, lalu Anda akan melihat antarmuka pengguna VulnerableApp.
    6. Mailpit juga tersedia di `http://localhost/mailpit/` untuk melihat email yang ditangkap oleh server SMTP lokal.

    **Catatan**: Langkah di atas akan menjalankan versi VulnerableApp terbaru yang belum dirilis. Jika Anda ingin menjalankan versi rilis terbaru, gunakan tag Docker **latest**.
2. Cara lain untuk menjalankan VulnerableApp adalah sebagai aplikasi rentan mandiri:
    1. Arahkan ke [bagian Releases](https://github.com/SasanLabs/VulnerableApp/releases) di GitHub dan unduh JAR untuk versi rilis terbaru
    2. Pindahkan JAR yang diunduh ke direktori akar proyek, lalu buka terminal di direktori tersebut
    3. Jalankan perintah ```java -jar VulnerableApp-*```
    4. Buka browser dan kunjungi `http://localhost:9090/VulnerableApp`. Ini akan menampilkan Antarmuka Pengguna Lawas (Legacy UI) VulnerableApp.

## Membangun proyek
Ada 2 cara untuk membangun dan menggunakan proyek ini:
1. Sebagai aplikasi Docker yang akan membantu menjalankan VulnerableApplication yang lengkap. Untuk menjalankan aplikasi sebagai Docker, ikuti langkah berikut:
    1. Bangun image Docker dengan menjalankan `./gradlew jibDockerBuild` (tag `sasanlabs/owasp-vulnerableapp:unreleased`)
    2. Jalankan `docker-compose -f docker-compose.local.yml up` di direktori akar proyek
    3. Buka browser dan kunjungi `http://localhost`, lalu Anda akan melihat antarmuka pengguna VulnerableApp.

    **Catatan**: `docker-compose.local.yml` tidak mendefinisikan layanan JSP atau PHP, sehingga layanan tersebut tidak dapat diuji dengan tumpukan ini.
2. Sebagai aplikasi Spring Boot, yang akan berjalan dengan Legacy UI atau REST API, namun memberi manfaat debugging dan pemecahan masalah. Ini adalah cara paling sederhana:
    1. Impor proyek ke IDE pilihan Anda dan jalankan
    2. Buka browser dan kunjungi `http://localhost:9090/VulnerableApp` untuk menggunakan Legacy UI VulnerableApp guna debugging dan pengujian.

## Berkontribusi pada proyek

Ada beberapa cara untuk berkontribusi pada proyek:
1. Jika Anda seorang developer dan baru memulai di proyek ini, kami sarankan untuk melihat daftar [issue](https://github.com/SasanLabs/VulnerableApp/issues) dengan label `good first issue`, yang dapat menjadi titik awal yang baik.
2. Jika Anda seorang developer atau profesional keamanan yang ingin menambahkan jenis kerentanan baru, Anda dapat membuat Sample Vulnerability dengan menjalankan `./gradlew GenerateSampleVulnerability`. Perintah ini akan menghasilkan template Sample Vulnerability yang berisi placeholder dan komentar. File yang dimodifikasi dapat dilihat di log perintah atau riwayat GitHub. Anda dapat membuka file tersebut, mengisi placeholder, lalu membangun proyek untuk melihat efek perubahan.
3. Jika Anda ingin berkontribusi pada proyek dengan mempromosikannya atau membantu pertumbuhannya, jangan ragu untuk membagikan ide Anda di bagian diskusi atau issue, dan kami akan membahasnya bersama.

## Menguji dengan UI modern
VulnerableApp-facade menyediakan UI modern untuk VulnerableApp. Untuk menguji perubahan lokal Anda dengan UI modern:

1. **Prasyarat**: Pastikan Docker dan Docker-Compose sudah terinstal.
2. **Jalankan script pengujian**:
   - Di Windows: `./scripts/testWithModernUI.bat`
   - Di Linux/Mac: `./scripts/testWithModernUI.sh`

Script ini akan membangun perubahan lokal Anda menjadi image Docker (`sasanlabs/owasp-vulnerableapp:unreleased`) dan menjalankan stack lengkap (termasuk facade, jsp, dan php services) menggunakan `docker-compose.local.yml`.

3. **Akses UI**: Buka browser dan kunjungi `http://localhost` untuk melihat UI modern dengan perubahan Anda.

4. **Akses Mailpit**: Buka browser dan kunjungi `http://localhost/mailpit/` untuk melihat email yang ditangkap oleh server SMTP lokal.

## Teknologi yang digunakan
- Java17
- Spring Boot
- ReactJS
- Javascript/TypeScript

### Menghubungkan ke database H2 bawaan
Untuk mengakses database dari browser, kunjungi: `http://localhost:9090/VulnerableApp/h2`

Properti koneksi database:
```properties
JDBC Url: jdbc:h2:mem:testdb
User Name: admin
Password: hacker
```

## Jenis kerentanan yang saat ini ditangani

1. [JWT Vulnerability](https://github.com/SasanLabs/VulnerableApp/blob/master/src/main/java/org/sasanlabs/service/vulnerability/jwt/)
2. [Command Injection](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/commandInjection)
3. [Cryptography Failures](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/cryptographicFailures)
4. [File Upload Vulnerability](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/fileupload)
5. [Path Traversal Vulnerability](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/pathTraversal)
6. [SQL Injection](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/sqlInjection)
    1. [Error Based SQLi](https://github.com/SasanLabs/VulnerableApp/blob/master/src/main/java/org/sasanlabs/service/vulnerability/sqlInjection/ErrorBasedSQLInjectionVulnerability.java)
    2. [Union Based SQLi](https://github.com/SasanLabs/VulnerableApp/blob/master/src/main/java/org/sasanlabs/service/vulnerability/sqlInjection/UnionBasedSQLInjectionVulnerability.java)
    3. [Blind SQLi](https://github.com/SasanLabs/VulnerableApp/blob/master/src/main/java/org/sasanlabs/service/vulnerability/sqlInjection/BlindSQLInjectionVulnerability.java)
7. [XSS](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/xss)
    1. [Persistent XSS](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/xss/persistent)
    2. [Reflected XSS](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/xss/reflected)
8. [XXE](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/xxe)
9. [Open Redirect](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/openRedirect)
    1. [Http 3xx Status code based](https://github.com/SasanLabs/VulnerableApp/blob/master/src/main/java/org/sasanlabs/service/vulnerability/urlRedirection/Http3xxStatusCodeBasedInjection.java)
10. [SSRF](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/ssrf)
11. [IDOR](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/idor)
12. [Clickjacking](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/clickjacking)
13. [LDAP Injection](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/ldapInjection)
14. [Authentication Vulnerability](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/authentication)
15. [Password Reset Vulnerability](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/passwordReset)
16. [Insecure Deserialisation](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/deserialization)
17. [Session Management](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/sessionManagement)
18. [OTP Based Vulnerability](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/otp)
19. [Cache Poisoning](https://github.com/SasanLabs/VulnerableApp/tree/master/src/main/java/org/sasanlabs/service/vulnerability/cachePoisoning)

> **Baru mengenal keamanan?** Untuk mempelajari apa itu kerentanan ini, lihat
> [daftar kerentanan OWASP](https://community.owasp.org/vulnerabilities/)
> dan [daftar Top N CWE](https://cwe.mitre.org/scoring/index.html#top_n_lists).

## Benchmarking pemindai Anda

VulnerableApp dilengkapi comparator yang menilai temuan pemindai terhadap
ground truth bawaan proyek dan menulis laporan coverage / missed / unmatched.
Baik DAST maupun SAST didukung melalui endpoint yang sama:

![Scanner Benchmark](../../gifs/scanner-benchmark.gif)

- Endpoint: `POST http://<baseurl>/VulnerableApp/scanner/benchmark`
- Body permintaan — pilih bentuk yang sesuai dengan pemindai Anda:
  - DAST: `{ tool, scanType: "DAST", findings: [ { url, type, cwe, wascId } ] }` (`scanType` opsional dan default ke `DAST`; `type`/`cwe`/`wascId` masing-masing opsional — cukup satu sumbu yang cocok)
  - SAST: `{ tool, scanType: "SAST", findings: [ { filePath, line, cwe, type } ] }`
- Body respons dan `benchmarks/<tool>-results.json` di disk: laporan coverage
- Ground truth: `GET http://<baseurl>/VulnerableApp/scanner/dast` untuk DAST dan `GET http://<baseurl>/VulnerableApp/scanner/sast` untuk SAST. Path `/scanner` dasar sudah usang dan tetap ada sampai 30 Sep 2027.

Menjalankan pemindai itu sendiri di luar cakupan — Anda yang menyediakan JSON. Lihat
[`benchmarks/README.md`](https://github.com/SasanLabs/VulnerableApp/blob/master/benchmarks/README.md) untuk skema input/output lengkap,
aturan pencocokan, kosakata tipe kerentanan kanonis, dan contoh `curl`.

## Kontak
Jika Anda mengalami kendala saat mengikuti langkah atau memahami sesuatu yang berkaitan dengan proyek dan tujuannya, baca [Kebijakan Keamanan](../../SECURITY.md). Jika tetap belum teratasi, silakan kirim email ke karan.sasan@owasp.org atau buka [issue](https://github.com/SasanLabs/VulnerableApp/issues), dan kami akan mencoba yang terbaik untuk membantu.

## Penggunaan Eksternal, Penelitian & Integrasi

OWASP VulnerableApp digunakan dan dirujuk dalam penelitian keamanan independen, evaluasi pemindai, pengujian keamanan berbasis AI, pendidikan keamanan, dan integrasi dengan proyek OWASP lainnya.

Lihat [halaman Penggunaan Eksternal, Penelitian & Integrasi](../../docs/Usage.md) untuk tautan ke makalah penelitian, benchmark pemindai, pengujian keamanan AI, integrasi OWASP, dan referensi publik lainnya.

## Dokumentasi Proyek & Sumber Daya

1. [OWASP VulnerableApp overview — OWASP Spotlight](https://www.youtube.com/watch?v=hoCxzQQugZc&list=PLUKo5k_oSrfOTl27gUmk2o-NBKvkTGw0T)
2. [OWASP Spotlight overview video](https://www.youtube.com/watch?v=HRRTrnRgMjs)
3. [Project documentation](https://sasanlabs.github.io/VulnerableApp)
4. [Design documentation](https://sasanlabs.github.io/VulnerableApp/DesignDocumentation.html)
5. [OWASP project page](https://owasp.org/projects/vulnerableapp)
6. [OWASP VulnerableApp overview video](https://www.youtube.com/watch?v=AjL4B-WwrrA&ab_channel=OwaspVulnerableApp)
7. [Scanner benchmarking documentation](https://github.com/SasanLabs/VulnerableApp/blob/master/benchmarks/README.md)

### Blog
1. [Overview of Owasp-VulnerableApp - Medium article](https://hussaina-begum.medium.com/an-extensible-vulnerable-application-for-testing-the-vulnerability-scanning-tools-cc98f0d94dbc)
2. [Overview of Owasp-VulnerableApp - Blogspot post](https://hussaina-begum.blogspot.com/2020/10/an-extensible-vulnerable-application.html)
3. [Introduction to Owasp VulnerableApp by Kenji Nakajima](https://jpn.nec.com/cybersecurity/blog/220520/index.html)
4. [Gen AI based platform Shannon exploiting VulnerableApp](https://qiita.com/fiord/items/9351bcff6d646862f181)
5. [I Built the OWASP ZAP File Upload Addon. Here’s Why VulnerableApp-Facade Had to Exist First](https://medium.com/p/52c4f2226ed3)

### Referensi pemecahan masalah
1. [Reddit exploiting SQL Injection Vulnerability](https://www.reddit.com/r/hacking/comments/11wtf17/owasp_vulnerableappfacade_sql_injection/)
