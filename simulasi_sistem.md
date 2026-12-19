# Simulasi Sistem Greenhouse IoT Berbasis ESP32

## 1. Tujuan Simulasi
Simulasi dilakukan untuk menggambarkan cara kerja sistem Greenhouse IoT dalam membaca sensor dan mengendalikan aktuator secara otomatis.

## 2. Parameter Simulasi

- Sensor DHT22: membaca suhu dan kelembapan udara.
- Sensor LDR: membaca intensitas cahaya.
- ESP32: memproses data sensor.
- Relay: mengendalikan kipas, pompa air, dan lampu.

## 3. Data Simulasi DHT22

| Suhu | Kelembapan Udara | Kondisi Kipas |
|---|---:|---|
| 26°C | 65% | OFF |
| 28°C | 55% | OFF |
| 30°C | 40% | ON |
| 32°C | 35% | ON |
| 34°C | 30% | ON |

Catatan: Kipas ON pada suhu ≥ 30°C dan OFF pada suhu ≤ 28°C. Nilai di antaranya mempertahankan kondisi sebelumnya.

## 4. Data Simulasi LDR

| Kondisi Cahaya | Nilai ADC | Lampu |
|---|---:|---|
| Terang | 3500 | OFF |
| Sedang | 2200 | OFF |
| Redup | 1500 | ON REDUP |
| Gelap | 800 | ON |
| Sangat Gelap | 300 | ON |

Catatan: Data ini menggunakan asumsi nilai ADC semakin kecil berarti semakin gelap. Ambang sebenarnya perlu disesuaikan dengan hasil pembacaan sensor.

## 5. Simulasi Pompa Air

| Kelembapan Udara DHT22 | Kondisi Pompa |
|---|---|
| 35% | ON |
| 40% | ON |
| 50% | Mempertahankan kondisi sebelumnya |
| 60% | OFF |
| 65% | OFF |

Catatan: Pompa dikendalikan berdasarkan kelembapan udara, bukan kelembapan tanah.

## 6. Kesimpulan
Berdasarkan data simulasi, ESP32 dapat memproses pembacaan sensor DHT22 dan LDR untuk menentukan kondisi aktuator. Simulasi ini merupakan gambaran perilaku sistem dan belum menjadi bukti hasil pengujian perangkat secara langsung.

**Status data: SIMULASI/hasil pengukuran nyata.**
