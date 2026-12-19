# Greenhouse IoT Berbasis ESP32

Sistem monitoring dan kontrol greenhouse otomatis berbasis ESP32 DOIT DevKit V1 menggunakan sensor DHT22 dan LDR.

## Deskripsi Proyek

Proyek ini dibuat untuk memantau dan mengendalikan kondisi lingkungan greenhouse secara otomatis. Sistem menggunakan ESP32 sebagai pusat kendali, DHT22 untuk membaca suhu dan kelembapan udara, serta LDR untuk mendeteksi intensitas cahaya.

Data sensor dapat dipantau melalui dashboard berbasis web menggunakan jaringan Wi-Fi.

## Tujuan

- Memantau suhu dan kelembapan udara greenhouse.
- Memantau intensitas cahaya.
- Mengendalikan kipas secara otomatis berdasarkan suhu.
- Mengendalikan pompa berdasarkan kelembapan udara.
- Mengendalikan lampu berdasarkan intensitas cahaya.
- Menyediakan kontrol AUTO dan MANUAL melalui dashboard web.

## Komponen yang Digunakan

| No. | Komponen | Jumlah |
|---|---|---|
| 1 | ESP32 DOIT DevKit V1 | 1 |
| 2 | Sensor DHT22 | 1 |
| 3 | Sensor LDR | 1 |
| 4 | Modul Relay 5 Channel | 5 |
| 5 | Kipas DC 12V | 2 |
| 6 | Pompa Air DC 12V | 1 |
| 7 | Lampu | 1 |
| 8 | Breadboard dan kabel jumper | Secukupnya |

## Konfigurasi Pin

| Komponen | Pin ESP32 |
|---|---|
| DHT22 DATA | GPIO 15 |
| LDR | GPIO 34 |
| Relay Pompa | GPIO 4 |
| Relay Kipas | GPIO 16 |
| Relay Lampu | GPIO 17 |
| Relay 4 | GPIO 18 |
| Relay 5 | GPIO 19 |

## Cara Kerja Sistem

### 1. Monitoring Suhu dan Kelembapan

DHT22 membaca suhu dan kelembapan udara di dalam greenhouse.

### 2. Kontrol Pompa Otomatis

Pompa dikendalikan berdasarkan persentase kelembapan udara yang dibaca DHT22. Penggunaan kelembapan udara sebagai indikator tidak sama dengan pengukuran kelembapan tanah.

### 3. Kontrol Kipas Otomatis

Kipas bekerja berdasarkan batas suhu yang telah ditentukan.

### 4. Kontrol Lampu Otomatis

Lampu dikendalikan berdasarkan pembacaan intensitas cahaya dari sensor LDR.

### 5. Dashboard Web

ESP32 menyediakan dashboard web untuk melihat data sensor dan mengatur sistem melalui jaringan Wi-Fi.

## Library yang Digunakan

- WiFi
- WebServer
- DHT sensor library
- Adafruit Unified Sensor

WiFi dan WebServer tersedia melalui paket board ESP32.

## Cara Menggunakan

1. Instal Arduino IDE.
2. Instal board ESP32.
3. Instal library DHT.
4. Buka file `greenhouse_esp32.ino`.
5. Sesuaikan nama dan password Wi-Fi.
6. Pilih board DOIT ESP32 DEVKIT V1.
7. Upload program ke ESP32.
8. Buka Serial Monitor dengan baud rate 115200.
9. Akses alamat IP ESP32 melalui browser pada jaringan Wi-Fi yang sama.

## Pengembangan Selanjutnya

- Penambahan sensor kelembapan tanah.
- Penyimpanan data monitoring.
- Pengembangan dashboard.
- Pengujian kestabilan sistem kontrol.

## Catatan

Sistem pompa menggunakan kelembapan udara dari DHT22, bukan sensor kelembapan tanah. Oleh karena itu, kontrol pompa perlu diuji dan disesuaikan dengan kondisi tanaman.

## Lisensi

Proyek ini dibagikan untuk tujuan pembelajaran, penelitian, dan pengembangan sistem Internet of Things (IoT).

## Wiring Diagram

Berikut merupakan skematik rangkaian
Greenhouse IoT yang dirancang menggunakan EasyEDA.

![Wiring Diagram](wiring_diagram.png)

## Dokumentasi Dashboard Monitoring

### 1. Tampilan Utama
![Dashboard Utama](dashboard_01.png)

### 2. Monitoring Sensor
![Monitoring Sensor](dashboard_02.png)

### 3. Status Aktuator
![Status Aktuator](dashboard_03.png)

### 4. Pengaturan Sistem
![Pengaturan Sistem](dashboard_04.png)

### 5. Pengaturan Sistem
![Pengaturan Sistem](dashboard_05.png)
