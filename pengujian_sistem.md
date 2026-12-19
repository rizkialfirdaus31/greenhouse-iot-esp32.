# HASIL SIMULASI DAN PENGUJIAN KONSEP SISTEM GREENHOUSE IoT BERBASIS ESP32

> **Status dokumen: DATA SIMULASI**
>
> Data dalam dokumen ini merupakan contoh simulasi berdasarkan parameter dan logika kontrol yang dirancang. Data bukan hasil pengukuran langsung dari perangkat.

## 1. Tujuan Simulasi

Simulasi dilakukan untuk menggambarkan cara kerja sistem Greenhouse IoT berbasis ESP32 dalam membaca sensor, memproses data, dan mengendalikan aktuator secara otomatis.

Simulasi meliputi sensor DHT22, sensor LDR, kipas, pompa air, lampu, relay, serta dashboard monitoring.

## 2. Konfigurasi Sistem

| Komponen | Fungsi |
|---|---|
| ESP32 DOIT DevKit V1 | Pusat pemrosesan sistem |
| DHT22 | Membaca suhu dan kelembapan udara |
| LDR | Mendeteksi intensitas cahaya |
| Relay 5 Channel | Mengendalikan aktuator |
| Kipas 12V | Membantu sirkulasi udara |
| Pompa air 12V | Mengalirkan air |
| Lampu | Penerangan greenhouse |
| Dashboard Web | Monitoring dan kontrol sistem |

## 3. Parameter dan Logika Kontrol

| Komponen | Kondisi ON | Kondisi OFF |
|---|---|---|
| Kipas | Suhu ≥ 30°C | Suhu ≤ 28°C |
| Pompa | Kelembapan udara ≤ 40% | Kelembapan udara ≥ 60% |
| Lampu | ADC LDR ≤ 1800 | ADC LDR > 1800 |

**Logika histeresis:**
- Kipas mempertahankan status sebelumnya ketika suhu berada di atas 28°C dan di bawah 30°C.
- Pompa mempertahankan status sebelumnya ketika kelembapan udara berada di atas 40% dan di bawah 60%.
- Lampu mengikuti batas ADC LDR yang telah ditentukan.

## 4. Simulasi Pembacaan Sensor DHT22

| No. | Suhu | Kelembapan Udara | Kipas | Pompa |
|---|---:|---:|---|---|
| 1 | 26°C | 65% | OFF | OFF |
| 2 | 28°C | 55% | OFF | OFF |
| 3 | 30°C | 40% | ON | ON |
| 4 | 32°C | 35% | ON | ON |
| 5 | 34°C | 30% | ON | ON |
| 6 | 29°C | 50% | ON | ON |
| 7 | 28°C | 60% | OFF | OFF |
| 8 | 27°C | 65% | OFF | OFF |

**Analisis:**

Pada skenario tersebut, kipas menyala ketika suhu mencapai 30°C. Ketika suhu turun menjadi 29°C, kipas tetap menyala karena belum mencapai batas OFF, yaitu 28°C. Setelah suhu mencapai 28°C, kipas mati.

Pompa menyala ketika kelembapan udara mencapai 40% atau kurang. Ketika kelembapan naik menjadi 50%, pompa tetap menyala karena belum mencapai batas OFF, yaitu 60%. Setelah kelembapan mencapai 60%, pompa mati.

## 5. Simulasi Pembacaan Sensor LDR

| No. | Kondisi Cahaya | Nilai ADC | Status Lampu |
|---|---|---:|---|
| 1 | Sangat terang | 3800 | OFF |
| 2 | Terang | 3500 | OFF |
| 3 | Sedang | 2200 | OFF |
| 4 | Redup | 1500 | ON |
| 5 | Gelap | 800 | ON |
| 6 | Sangat gelap | 300 | ON |

**Analisis:**

Dalam simulasi ini, nilai ADC yang semakin kecil menunjukkan kondisi cahaya yang semakin gelap. Lampu menyala ketika nilai ADC mencapai 1800 atau lebih rendah dan mati ketika nilai ADC lebih besar dari 1800.

## 6. Simulasi Pengendalian Aktuator

### 6.1 Kipas

| No. | Suhu | Respons Kipas |
|---|---:|---|
| 1 | 26°C | OFF |
| 2 | 29°C | Tetap OFF |
| 3 | 30°C | ON |
| 4 | 32°C | Tetap ON |
| 5 | 29°C | Tetap ON |
| 6 | 28°C | OFF |

**Analisis:** Kipas menggunakan kontrol histeresis untuk menjaga agar statusnya tidak berubah secara terus-menerus ketika suhu berada di sekitar ambang kontrol.

### 6.2 Pompa Air

| No. | Kelembapan Udara | Respons Pompa |
|---|---:|---|
| 1 | 65% | OFF |
| 2 | 50% | Tetap OFF |
| 3 | 40% | ON |
| 4 | 35% | Tetap ON |
| 5 | 50% | Tetap ON |
| 6 | 60% | OFF |

**Analisis:** Pompa menyala ketika kelembapan udara mencapai 40% atau kurang dan mati ketika kelembapan udara mencapai 60% atau lebih.

**Catatan:** Pengendalian pompa menggunakan kelembapan udara dari DHT22 sebagai parameter simulasi. Sensor ini tidak mengukur kelembapan tanah.

### 6.3 Lampu

| No. | Nilai ADC LDR | Respons Lampu |
|---|---:|---|
| 1 | 3500 | OFF |
| 2 | 2200 | OFF |
| 3 | 1800 | ON |
| 4 | 1500 | ON |
| 5 | 800 | ON |
| 6 | 300 | ON |

**Analisis:** Lampu menyala ketika kondisi lingkungan semakin gelap sesuai ambang ADC yang ditentukan dalam simulasi.

## 7. Simulasi Mode AUTO dan MANUAL

| No. | Mode | Skenario | Respons yang Diharapkan |
|---|---|---|---|
| 1 | AUTO | Suhu mencapai 30°C | Kipas ON |
| 2 | AUTO | Suhu turun hingga 28°C | Kipas OFF |
| 3 | AUTO | Kelembapan udara mencapai 40% | Pompa ON |
| 4 | AUTO | Kelembapan udara mencapai 60% | Pompa OFF |
| 5 | AUTO | Nilai ADC LDR 1500 | Lampu ON |
| 6 | MANUAL | Pengguna mengaktifkan kipas | Kipas ON |
| 7 | MANUAL | Pengguna menonaktifkan pompa | Pompa OFF |
| 8 | MANUAL | Pengguna mengaktifkan lampu | Lampu ON |

Pada mode AUTO, aktuator mengikuti aturan kontrol berdasarkan sensor. Pada mode MANUAL, aktuator mengikuti perintah pengguna melalui dashboard sesuai implementasi program.

## 8. Simulasi Dashboard Monitoring

| No. | Fitur | Fungsi yang Dirancang |
|---|---|---|
| 1 | Monitoring suhu | Menampilkan suhu dari DHT22 |
| 2 | Monitoring kelembapan | Menampilkan kelembapan udara |
| 3 | Monitoring cahaya | Menampilkan nilai ADC LDR |
| 4 | Status kipas | Menampilkan kondisi ON/OFF |
| 5 | Status pompa | Menampilkan kondisi ON/OFF |
| 6 | Status lampu | Menampilkan kondisi ON/OFF |
| 7 | Mode AUTO | Mengaktifkan kontrol otomatis |
| 8 | Mode MANUAL | Memberikan kontrol kepada pengguna |

## 9. Analisis Keseluruhan

Berdasarkan skenario simulasi, sistem Greenhouse IoT menggunakan ESP32 sebagai pusat pemrosesan data sensor dan pengendalian aktuator.

Sensor DHT22 digunakan untuk membaca suhu dan kelembapan udara. Data suhu menjadi parameter pengendalian kipas, sedangkan kelembapan udara digunakan sebagai parameter pengendalian pompa.

Sensor LDR digunakan untuk mendeteksi intensitas cahaya. Nilai ADC dari sensor tersebut diproses ESP32 untuk menentukan kondisi lampu.

Kontrol histeresis diterapkan pada kipas dan pompa dengan menggunakan dua batas kondisi ON dan OFF. Penerapan dua batas tersebut bertujuan mengurangi perubahan status aktuator yang terlalu sering ketika nilai sensor berada di sekitar ambang batas.

Dashboard digunakan sebagai media pemantauan kondisi sensor dan pengendalian aktuator melalui mode AUTO maupun MANUAL.

## 10. Kesimpulan

Berdasarkan simulasi konsep kerja, sistem Greenhouse IoT berbasis ESP32 dirancang untuk melakukan monitoring suhu, kelembapan udara, dan intensitas cahaya serta mengendalikan kipas, pompa air, dan lampu.

Logika kontrol histeresis pada kipas dan pompa memungkinkan aktuator mempertahankan status ketika nilai sensor berada di antara batas ON dan OFF.

Simulasi ini memberikan gambaran mengenai alur kerja sistem sebelum dilakukan pengujian langsung pada perangkat. Pengujian perangkat sebenarnya tetap diperlukan untuk memastikan kesesuaian antara rancangan, program, dan kondisi kerja alat.

**Status akhir: DATA SIMULASI KONSEP KERJA, BUKAN HASIL PENGUKURAN LANGSUNG.**
