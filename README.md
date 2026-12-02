# CapCut winget Releases

Repo publik ini menjalankan **GitHub Actions** pada `windows-latest` untuk mengunduh installer CapCut dari sumber resmi melalui:

```powershell
winget download --id ByteDance.CapCut -e
```

Installer kemudian diterbitkan ke **GitHub Releases** dengan nama aset tetap, sehingga tersedia tautan langsung yang stabil.

## Direct download

**Selalu mengarah ke rilis terbaru:**

https://github.com/pistislitae/capcut-winget-releases/releases/latest/download/CapCut-Setup.exe

**Halaman rilis terbaru:**

https://github.com/pistislitae/capcut-winget-releases/releases/latest

Setiap rilis juga menyertakan `SHA256SUMS.txt` dan `metadata.json`.

## Menjalankan secara manual

1. Buka tab **Actions**.
2. Pilih **Download and release CapCut**.
3. Klik **Run workflow**.
4. Setelah selesai, direct link dan checksum tampil di ringkasan workflow serta halaman release.

Workflow juga berjalan otomatis setiap Senin pukul 02:23 UTC. Jika versi winget belum berubah, aset pada rilis versi yang sama akan diperbarui/ditimpa.

## Verifikasi checksum di Windows

```powershell
Get-FileHash .\CapCut-Setup.exe -Algorithm SHA256
```

Bandingkan hasilnya dengan `SHA256SUMS.txt` pada rilis yang sama.

## Catatan

CapCut merupakan produk ByteDance. Repo ini hanya mengotomatiskan pengambilan installer dari sumber paket winget dan tidak mengubah installer. Penggunaan serta redistribusi installer tetap tunduk pada lisensi dan ketentuan dari pemilik produk.
