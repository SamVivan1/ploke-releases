# Rilis Ploke Desktop

Repo ini hanya berisi aset rilis publik Ploke Desktop untuk Windows 64-bit.
Kode sumber tidak dipublikasikan di sini.

## Pasang

Jalankan di PowerShell:

```powershell
irm https://github.com/SamVivan1/ploke-releases/releases/latest/download/install.ps1 | iex
```

Script mengunduh rilis terbaru, memeriksa SHA-256, memasang aplikasi ke
`%LOCALAPPDATA%\Programs\Ploke\ploke-desktop.exe`, lalu membuat shortcut
Desktop dan Start Menu.

## Unduh manual

Ambil dari halaman rilis terbaru:

- `ploke-desktop-windows-x64.exe`
- `ploke-desktop-windows-x64.exe.sha256`

Cocokkan hash sebelum menjalankan:

```powershell
Get-FileHash .\ploke-desktop-windows-x64.exe -Algorithm SHA256
Get-Content .\ploke-desktop-windows-x64.exe.sha256
```

## Pembaruan otomatis

Aplikasi memeriksa rilis baru 3 detik setelah dibuka lalu tiap 6 jam. Jika ada
versi lebih baru, muncul toast dan dialog berisi catatan rilis. Tombol
"Perbarui sekarang" mengunduh pembaruan, memverifikasi SHA-256, mengganti exe
lama, dan membuka ulang aplikasi. Pemeriksaan otomatis bisa dimatikan di
Pengaturan > Pembaruan.