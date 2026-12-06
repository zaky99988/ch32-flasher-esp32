# ch32flash.exe

Upload program ke CH32V003 dari Windows lewat ESP32 CH32-Flasher (kabel USB).
Tidak perlu instal apa pun (Windows 10/11).

## Cara pakai
1. Colok ESP32 (yang sudah berisi firmware CH32-Flasher) ke USB PC.
2. **Klik dua kali `ch32flash.exe`**. Status ESP32 tampil di atas (hijau = terhubung).
3. Klik **Pilih file...** → pilih file `.hex` (di folder `obj` project MounRiver).
   Atau seret file `.hex` ke jendela / ke ikon `ch32flash.exe`.
4. Tekan tombol hijau **UPLOAD**. Selesai kalau muncul **Selesai ✔**.

File terakhir dan pilihan diingat, jadi lain kali cukup buka lalu tekan **UPLOAD**.

### Upload otomatis setiap Build
Centang **"Upload otomatis setiap selesai Build"** dan biarkan jendela terbuka.
Setiap kali Anda menekan Build di MounRiver Studio, program langsung terupload ke chip.

### Tombol lain
- **Cek chip**: cek kabel / chip terdeteksi
- **Reset chip**: restart chip
- **Buka kunci flash**: untuk chip yang terkunci (isi flash terhapus)
- **Hapus seluruh flash dulu** / **Kunci flash setelah upload**: pilihan sebelum upload

Tutup Serial Monitor Arduino dulu (satu port USB hanya bisa dipakai satu program).

## Command line (opsional, untuk script)
```
ch32flash -u firmware.hex [-p COM5] [-e] [-l] [--no-verify]
ch32flash --check | --reset | --lock | --unlock [-p COM5]
```
Dari Command Prompt pakai `start /wait ch32flash -u firmware.hex` supaya menunggu sampai selesai.
