# Codex Custom Endpoint Guide

Panduan konfigurasi endpoint AI kustom untuk OpenAI Codex menggunakan `config.toml`.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Codex](https://img.shields.io/badge/OpenAI-Codex-412991)](https://developers.openai.com/codex/)

## Arsitektur konfigurasi

Konfigurasi pengguna memilih provider dan memasok key melalui environment.

```mermaid
flowchart LR
  C[Codex client] --> T[User config.toml]
  T --> P[Custom provider]
  E[Environment API key] --> P
  P --> R[Responses API endpoint]
```

## Isi panduan

- [Persyaratan](#persyaratan)
- [Konfigurasi](#konfigurasi)
- [Windows PowerShell](#windows-powershell)
- [macOS dan Linux](#macos-dan-linux)
- [Pemecahan masalah](#pemecahan-masalah)
- [Keamanan](#keamanan)

## Persyaratan

- Codex CLI atau aplikasi Codex yang mendukung konfigurasi provider.
- Endpoint tepercaya yang kompatibel dengan **Responses API**, termasuk streaming dan tool calls yang dibutuhkan Codex.
- API key dan ID model yang diberikan oleh penyedia.

Endpoint yang hanya menyediakan Chat Completions belum tentu kompatibel. Periksa dukungan Responses API dengan penyedia terlebih dahulu.

## Konfigurasi

1. Buka file konfigurasi pengguna.
   - Windows: `%USERPROFILE%\.codex\config.toml`
   - macOS/Linux: `~/.codex/config.toml`
2. Cadangkan konfigurasi yang sudah ada. Gabungkan pengaturan berikut dengan konfigurasi Anda dan hindari menduplikasi key TOML.
3. Ganti URL dan ID model sesuai dokumentasi penyedia.

```toml
model = "YOUR_MODEL_ID"
model_provider = "custom"

[model_providers.custom]
name = "Custom provider"
base_url = "https://api.example.com/v1"
env_key = "CODEX_PROVIDER_API_KEY"
wire_api = "responses"
requires_openai_auth = false
```

Contoh siap disalin tersedia di [examples/config.toml](examples/config.toml). Codex membaca konfigurasi provider dari tingkat pengguna. Pengaturan provider dalam `.codex/config.toml` milik proyek dapat diabaikan.

## Windows PowerShell

Buka PowerShell, lalu buat direktori jika belum ada.

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex" | Out-Null
notepad "$HOME\.codex\config.toml"
```

Simpan konfigurasi di atas. Masukkan API key untuk sesi terminal tanpa menuliskannya ke riwayat perintah.

```powershell
$secureKey = Read-Host "API key provider" -AsSecureString
$env:CODEX_PROVIDER_API_KEY = [System.Net.NetworkCredential]::new("", $secureKey).Password
codex
```

Untuk menghapus variabel dari sesi setelah selesai, jalankan `Remove-Item Env:CODEX_PROVIDER_API_KEY`. Aplikasi desktop yang sudah berjalan mungkin tidak menerima variabel dari terminal ini. Pastikan proses Codex menerima environment yang sesuai dan mulai ulang aplikasi bila diperlukan.

## macOS dan Linux

```bash
mkdir -p ~/.codex
${EDITOR:-nano} ~/.codex/config.toml
```

Pada Bash, masukkan key secara interaktif lalu jalankan Codex.

```bash
read -r -s -p "API key provider: " CODEX_PROVIDER_API_KEY
echo
export CODEX_PROVIDER_API_KEY
codex
unset CODEX_PROVIDER_API_KEY
```

## Pemecahan masalah

| Gejala | Pemeriksaan |
| --- | --- |
| API key tidak ditemukan | Pastikan nama `env_key` cocok dengan variabel yang diterima proses Codex. |
| HTTP 401 atau 403 | Periksa key, izin model, dan kebijakan penyedia. |
| HTTP 404 | Periksa URL dasar dan dukungan rute `/responses`. |
| Model tidak ditemukan | Gunakan ID model persis seperti yang disediakan provider. |
| Streaming atau tool gagal | Konfirmasikan dukungan Responses streaming dan tool calls. |
| Konfigurasi tidak terbaca | Periksa lokasi file pengguna, sintaks TOML, dan mulai ulang Codex. |

## Keamanan

- Simpan key di environment atau pengelola rahasia yang tepercaya.
- Jangan commit API key, file autentikasi Codex, atau file `.env`.
- Gunakan HTTPS dan penyedia yang Anda percayai. Prompt dan konteks kerja dapat dikirim ke endpoint tersebut.
- Periksa kebijakan privasi, biaya, dan retensi data penyedia.

## Referensi

- [Codex configuration reference](https://developers.openai.com/codex/config-reference/)
- [Codex configuration basics](https://developers.openai.com/codex/config-basic/)

Panduan komunitas ini tidak berafiliasi dengan OpenAI. Contoh menggunakan domain dan model placeholder yang perlu diganti.

## Lisensi

[MIT](LICENSE)
