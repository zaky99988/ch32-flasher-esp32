# CH32-Flasher-ESP32

**Upload program ke CH32V003 tanpa WCH-LinkE, cukup pakai ESP32 DevKit biasa.**
Upload dari **PC (kabel USB)** atau dari **HP Android (Bluetooth)**.

*English: an ESP32 DevKit becomes a single-wire (SWIO) programmer for the WCH CH32V003.
Flash `.hex`/`.bin` files from Windows over USB (`ch32flash.exe`) or from Android over BLE.
Also supports read-protect lock/unlock and an optional target power switch.*

> Bukan produk resmi WCH. Untuk CH32V003 / keluarga CH32V00x dengan SWIO satu kabel.

### Kenapa project ini?
Programmer CH32V003 berbasis ESP32 yang sudah ada kebanyakan butuh **ESP32-S2/S3** (USB asli).
Project ini memakai **ESP32 klasik (DevKit WROOM-32)**, yang paling banyak dimiliki orang:
- jalan lewat chip USB-serial biasa di board (CP2102 / CH340), cukup drag & drop `.hex` ke `ch32flash.exe`
- bisa **tanpa PC**: upload dari HP Android lewat Bluetooth
- timing SWIO dikalibrasi otomatis untuk ESP32 klasik, dan Bluetooth dijeda selama menulis supaya stabil
- kunci/buka kunci flash (read-protect), saklar supply & reset target, LED indikator

## Isi repo
| Folder | Isi |
|---|---|
| [`esp32-firmware`](esp32-firmware) | Firmware ESP32 siap flash (`.bin`) + dokumentasi pin & rangkaian |
| [`pc-tool`](pc-tool) | `ch32flash.exe`: program Windows untuk upload `.hex` lewat ESP32 |
| [`android-app`](android-app) | Aplikasi Android siap pasang (APK): upload via Bluetooth (ESP32) atau USB OTG (WCH-LinkE) |
| [`licenses`](licenses) | Lisensi kode pihak ketiga |

File siap pakai (firmware ESP32 `.bin`, `ch32flash.exe`, `.apk`) ada di halaman **[Releases](../../releases)**.
APK Android juga bisa langsung diunduh dari folder [`android-app`](android-app).

---

## 1. Yang dibutuhkan
- ESP32 DevKit (ESP32-WROOM-32 / "ESP32 Dev Module", 30 atau 38 pin)
- Resistor **470 Ω** dan **10 kΩ**
- Kabel ke chip CH32V003: **PD1 / SWIO**, GND, VDD

## 2. Rangkaian minimal
```
ESP32 GPIO15 (D15) ──┬── 470 Ω ──── PD1 / SWIO  CH32V003
ESP32 GPIO18 (D18) ──┘ 10 kΩ        (pull-up SWIO)
ESP32 GND ───────────────────────── GND  CH32V003
ESP32 3V3 ───────────────────────── VDD  CH32V003   (kalau chip tidak punya supply sendiri)
```
- Resistor 10 kΩ: satu kaki ke **GPIO18**, kaki lain ke titik pertemuan GPIO15 dan 470 Ω.
- GND **wajib** tersambung.
- Chip dengan supply sendiri (mis. 5 V): **jangan** sambung 3V3 ke VDD, cukup SWIO + GND.

Opsional (detail di [`esp32-firmware/README.md`](esp32-firmware/README.md)):
LED indikator (GPIO2 Bluetooth, GPIO4 chip, GPIO16 busy) dan saklar VCC target lewat
transistor NPN + MOSFET P-channel di GPIO17 (untuk tombol Supply / Reset).

## 3. Flash firmware ke ESP32 (sekali saja)
**Lewat browser (Chrome / Edge):**
1. Download `CH32-Flasher-ESP32-v1.13.bin` dari folder [`esp32-firmware`](esp32-firmware) atau [Releases](../../releases), colok ESP32 ke PC.
2. Buka **https://espressif.github.io/esptool-js/**, baud 921600, klik **Connect**, pilih port ESP32.
3. Flash Address **0x0**, pilih file `.bin`, klik **Program**. Setelah selesai tekan tombol **EN/RST**.

Kalau ESP32 tidak terdeteksi: tahan tombol **BOOT** saat Connect.
Driver USB: CP210x (Silicon Labs) atau CH340, tergantung board.

## 4. Upload program CH32V003 dari PC
1. Build project di MounRiver Studio, hasilnya `obj\<nama project>.hex`.
2. **Drag & drop file `.hex` ke `ch32flash.exe`**, selesai. Atau lewat Command Prompt:
   ```
   ch32flash firmware.hex            upload (port ESP32 dicari otomatis)
   ch32flash -p COM5 firmware.hex    pakai port tertentu
   ch32flash -e firmware.hex         hapus seluruh flash dulu
   ch32flash -l firmware.hex         kunci flash (read-protect) setelah upload
   ch32flash --check                 cek koneksi chip
   ch32flash --reset                 reset chip
   ch32flash --unlock                buka kunci flash (isi flash terhapus)
   ```
- Tutup Serial Monitor Arduino dulu (satu port hanya bisa dipakai satu program).
- `ch32flash.exe` ada di folder [`pc-tool`](pc-tool) atau [Releases](../../releases).

## 5. Upload dari HP Android (Bluetooth)
1. Install APK dari folder [`android-app`](android-app) atau [Releases](../../releases) (izinkan "sumber tidak dikenal").
2. Pilih mode **Bluetooth (ESP32)**, tekan **Cari ESP32**, lalu pilih **CH32-Flasher**.
3. **Pilih file…** (.hex/.bin), lalu tekan **UPLOAD**.

Aplikasi juga bisa memakai **WCH-LinkE lewat USB OTG** (mode USB).

## 6. Kalau ada masalah
| Gejala | Coba |
|---|---|
| "Chip tidak terdeteksi" | Cek kabel SWIO/GND, resistor 470 Ω & 10 kΩ, chip mendapat daya |
| "ESP32 CH32-Flasher tidak ditemukan" | Firmware ESP32 belum di-flash, Serial Monitor masih terbuka, atau coba `-p COMx` |
| "Flash terkunci" | `ch32flash --unlock` (isi flash terhapus), lalu upload lagi |
| Verifikasi gagal berulang | Kabel SWIO terlalu panjang, usahakan < 30 cm |

## Kredit & lisensi
Lisensi **MIT**, © 2026 ANT LED PROJECT (lihat [LICENSE](LICENSE)).
- Protokol SWIO: [ch32fun / minichlink](https://github.com/cnlohr/ch32fun) (MIT)
- Protokol WCH-LinkE & stub flash: [wlink](https://github.com/ch32-rs/wlink) (MIT / Apache-2.0)
