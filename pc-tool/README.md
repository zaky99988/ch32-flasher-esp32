# ch32flash.exe

Upload program `.hex` / `.bin` ke CH32V003 dari Windows lewat ESP32 CH32-Flasher (kabel USB).
Tidak perlu instal apa pun (Windows 10/11).

**Paling mudah:** drag & drop file `.hex` ke `ch32flash.exe`.

```
ch32flash firmware.hex            upload (port ESP32 dicari otomatis)
ch32flash -p COM5 firmware.hex    pakai port tertentu
ch32flash -e firmware.hex         hapus seluruh flash dulu
ch32flash -l firmware.hex         kunci flash (read-protect) setelah upload
ch32flash --no-verify file.hex    tanpa verifikasi akhir
ch32flash --check                 cek koneksi chip
ch32flash --reset                 reset chip
ch32flash --lock / --unlock       kunci / buka kunci flash (unlock menghapus isi flash)
```
- File hasil build MounRiver Studio ada di `obj\<nama project>.hex`.
- Tutup Serial Monitor dulu (satu port hanya bisa dipakai satu program).
- Hasil akhir: **BERHASIL** atau **GAGAL** + alasannya (exit code 0 / 1).
