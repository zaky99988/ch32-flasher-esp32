# Firmware ESP32 CH32-Flasher

File: **`CH32-Flasher-ESP32-v1.13.bin`** (juga ada di [Releases](https://github.com/zaky99988/ch32-flasher-esp32/releases)).
Untuk **ESP32 klasik** (ESP32-WROOM-32 / "ESP32 Dev Module", flash 4 MB).

## Flash ke ESP32 (sekali saja)
1. Colok ESP32 ke PC, buka **https://espressif.github.io/esptool-js/** (Chrome / Edge).
2. Baud rate 921600, klik **Connect**, pilih port ESP32
   (kalau tidak terdeteksi: tahan tombol **BOOT** saat Connect).
3. Flash Address **0x0**, pilih file `.bin`, klik **Program**.
4. Setelah selesai tekan tombol **EN/RST**. Serial Monitor (115200) menampilkan
   `CH32-Flasher siap, SWIO di GPIO15`.

Driver USB board: CP210x (Silicon Labs) atau CH340.

## Pin (tetap, sudah diatur di firmware)
| Fungsi | Pin ESP32 | Wajib? |
|---|---|---|
| SWIO data | **GPIO15 (D15)** → 470 Ω → PD1 / SWIO CH32V003 | wajib |
| Pull-up SWIO | **GPIO18 (D18)** → 10 kΩ → titik GPIO15 / 470 Ω | wajib |
| GND | GND → GND CH32V003 | wajib |
| LED Bluetooth | GPIO2 (D2, juga LED biru bawaan board) | opsional |
| LED chip terdeteksi | GPIO4 (D4) | opsional |
| LED busy / write | GPIO16 (RX2) | opsional |
| Saklar supply target | GPIO17 (TX2), aktif **HIGH** lewat transistor NPN | opsional |

```
GPIO18 (D18) ── 10k ──┐                 pull-up: 3,3 V saat supply target ON, lepas saat OFF
GPIO15 (D15) ─────────┴── 470 Ω ── SWIO / PD1 CH32V003
GND ────────────────────────────── GND
3V3 ────────────────────────────── VDD   (hanya kalau chip tidak punya supply sendiri)
```
Jalur SWIO tidak pernah lebih dari 3,3 V, jadi aman juga untuk chip yang jalan di 5 V
(cukup SWIO + GND, VDD dari supply chip sendiri).

### LED indikator (opsional)
Tiap LED: pin ESP32 → resistor 220–330 Ω → kaki panjang LED, kaki pendek ke GND.

| LED | Arti |
|---|---|
| Bluetooth (GPIO2) | nyala = aplikasi terhubung, kedip lambat = menunggu, mati = Bluetooth dijeda saat menulis chip |
| Chip (GPIO4) | nyala = CH32 terdeteksi di SWIO (dicek tiap 1,5 detik) |
| Busy (GPIO16) | nyala = sedang memproses perintah, berkedip = hapus/tulis/verifikasi, kedip cepat ±4 detik = proses terakhir gagal |

### Saklar supply target (opsional)
Untuk tombol **Supply ON/OFF** dan **Reset** (VCC dimatikan sebentar lalu dinyalakan).
Firmware memakai logika **aktif HIGH**, jadi **wajib lewat transistor NPN**:
```
VCC ──┬──────────── Source (P-MOSFET logic-level, mis. AO3401 / SI2301)
      10k (gate → source, MOSFET mati saat ESP32 boot)
      ├──────────── Gate
      │             Drain ─── VDD CH32V003 (+100 nF ke GND)
      Collector (NPN, mis. 2N3904 / BC547 / S8050)
GPIO17 ── 1k–4,7k ── Base
                     Emitter ── GND
```
- GPIO17 HIGH → NPN on → gate ditarik ke GND → MOSFET on → chip dapat VCC.
- VCC di Source boleh 3,3 V atau 5 V.
- Chip yang terkunci (read-protect) otomatis di-power-cycle setelah proses, supaya programnya jalan normal.
- Tanpa rangkaian ini firmware tetap jalan; hanya Supply/Reset yang tidak berpengaruh.

## Serial Monitor (115200), untuk diagnosa
| Ketik | Fungsi |
|---|---|
| `c` | Cek koneksi chip |
| `d` | Diagnosa kabel SWIO (level pin, durasi bit, uji timing) |
| `o` | Baca option byte / status kunci flash |
| `p` | Reset chip (power-cycle) |

Tutup Serial Monitor sebelum memakai `ch32flash.exe` (satu port hanya untuk satu program).

## Catatan
- Timing SWIO dikalibrasi otomatis saat terhubung.
- Bluetooth radio ESP32 mengganggu sinyal SWIO, karena itu saat menulis chip
  Bluetooth dijeda sebentar. Aplikasi Android otomatis menyambung ulang dan mengambil hasilnya.

## Kredit
Protokol SWIO berbasis [ch32fun / minichlink](https://github.com/cnlohr/ch32fun) (MIT),
lihat [`licenses/LICENSE-ch32fun.txt`](../licenses/LICENSE-ch32fun.txt).
