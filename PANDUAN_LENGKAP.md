# 📘 Panduan Lengkap: Intel NPU LLM Server

> **Versi Dokumentasi**: 1.0  
> **Tanggal**: 18 April 2026  
> **Bahasa**: Indonesia  
> **Sistem Operasi**: Windows 11

---

## 📑 Daftar Isi

1. [Gambaran Umum Sistem](#-gambaran-umum-sistem)
2. [Arsitektur Sistem](#-arsitektur-sistem)
3. [Persyaratan Sistem](#-persyaratan-sistem)
4. [Instalasi Langkah demi Langkah](#-instalasi-langkah-demi-langkah)
5. [Menjalankan Server](#-menjalankan-server)
6. [Menggunakan Chat UI Bawaan](#-menggunakan-chat-ui-bawaan)
7. [Daftar Model yang Didukung](#-daftar-model-yang-didukung)
8. [Konfigurasi Lanjutan](#-konfigurasi-lanjutan)
9. [Integrasi dengan Aplikasi Lain](#-integrasi-dengan-aplikasi-lain)
10. [Manajemen Penyimpanan & Cache](#-manajemen-penyimpanan--cache)
11. [Pemecahan Masalah (Troubleshooting)](#-pemecahan-masalah-troubleshooting)
12. [Hasil Audit & Analisis Kode](#-hasil-audit--analisis-kode)
13. [API Reference](#-api-reference)
14. [FAQ (Pertanyaan Umum)](#-faq-pertanyaan-umum)

---

## 🎯 Gambaran Umum Sistem

**Intel NPU LLM Server** adalah server AI lokal yang menjalankan Large Language Model (LLM) menggunakan **Neural Processing Unit (NPU)** pada prosesor Intel Core Ultra. Sistem ini menyediakan API yang kompatibel dengan OpenAI sehingga dapat digunakan oleh berbagai aplikasi klien.

### Keunggulan Utama

| Fitur | Deskripsi |
|-------|-----------|
| 🔒 **Privasi Total** | Seluruh proses inferensi berjalan di perangkat lokal — tidak ada data yang dikirim keluar |
| ⚡ **Akselerasi NPU** | Menggunakan unit NPU yang hemat daya (3-5x lebih hemat dari CPU) |
| 🔌 **Kompatibel OpenAI** | Bisa digunakan dengan Open WebUI, LangChain, N8N, dan klien OpenAI lainnya |
| 🎨 **UI Chat Bawaan** | Antarmuka chat dark-mode langsung di browser tanpa perlu Docker |
| 🤖 **Multi-Model** | Muat dan ganti beberapa model sekaligus dari UI |
| 🛠️ **Tool Calling** | Dukungan function calling untuk membangun AI agent |
| 📊 **Monitoring Real-time** | Pantau status NPU, penggunaan memori, dan telemetri sistem |

---

## 🏗️ Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                    PENGGUNA (Browser)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ Chat UI      │  │ Open WebUI   │  │ N8N / LangChain   │  │
│  │ (port 8090)  │  │ (port 3030)  │  │ (klien eksternal) │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬──────────┘  │
│         │                 │                    │             │
└─────────┼─────────────────┼────────────────────┼─────────────┘
          │                 │                    │
          ▼                 ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│              NPU LLM Server (FastAPI + Uvicorn)             │
│                      Port 8090                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Endpoint API:                                        │   │
│  │  • GET  /              → Chat UI (index.html)        │   │
│  │  • POST /v1/chat/completions → Chat API (streaming)  │   │
│  │  • POST /v1/responses  → Responses API (N8N)         │   │
│  │  • GET  /v1/models     → Daftar model                │   │
│  │  • GET  /v1/system/status → Telemetri sistem         │   │
│  │  • GET  /health        → Health check                │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Model Manager:                                       │   │
│  │  • Muat model dari HuggingFace                       │   │
│  │  • Konversi & cache model NPU (INT4)                 │   │
│  │  • Fallback otomatis ke model default                │   │
│  │  • Resource lock (satu generasi pada satu waktu)     │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                   │
└──────────────────────────┼───────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Intel NPU Hardware                          │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ ipex-llm    │  │ NPU Driver   │  │ Torch 2.1.2      │   │
│  │ (NPU SDK)   │  │ ≥ v32.0.100  │  │ + Transformers   │   │
│  └─────────────┘  └──────────────┘  └──────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Struktur File Proyek

```
npu-windows/
├── start_backend.bat          # Script startup otomatis (deteksi CPU, aktivasi conda)
├── README.md                  # Dokumentasi utama (Bahasa Inggris)
├── QUICKSTART.md              # Panduan cepat 10 menit
├── MCP_WALKTHROUGH.md         # Panduan koneksi MCP (Model Context Protocol)
├── PANDUAN_LENGKAP.md         # 📌 DOKUMEN INI
├── .gitignore                 # Konfigurasi file yang diabaikan Git
│
└── intel-npu-llm/             # Direktori utama server
    ├── npu_server.py          # Server utama (FastAPI, 929 baris)
    ├── index.html             # UI Chat bawaan (dark-mode, 584 baris)
    ├── models.json            # Registry model yang tersedia (18 model)
    ├── requirements.txt       # Dependensi Python
    ├── .env.example           # Template konfigurasi environment
    ├── docker-compose.yml     # Konfigurasi Docker untuk Open WebUI
    └── npu_model_cache/       # Cache model NPU terkompilasi (auto-generated)
```

---

## 💻 Persyaratan Sistem

### Hardware (Wajib)

| Komponen | Persyaratan |
|----------|-------------|
| **Prosesor** | Intel Core Ultra (Meteor Lake, Arrow Lake, atau Lunar Lake) |
| **RAM** | Minimal 8 GB (disarankan 16 GB untuk model 7B+) |
| **Penyimpanan** | Minimal 10 GB ruang kosong (untuk model & cache) |
| **NPU Driver** | Versi 32.0.100.3104 atau yang lebih baru |

### Cara Cek NPU di Perangkat

1. Buka **Device Manager** (klik kanan Start → Device Manager)
2. Cari bagian **Neural processors**
3. Harus terlihat **"Intel(R) AI Boost"**

> ⚠️ Jika tidak muncul, update driver NPU dari situs Intel atau Windows Update.

### Jenis Prosesor yang Didukung

| Seri Prosesor | Contoh | Konfigurasi Tambahan |
|---------------|--------|----------------------|
| **Core Ultra Series 1** (Meteor Lake) | Ultra 5 125H, Ultra 7 155H, Ultra 9 185H | Perlu `IPEX_LLM_NPU_MTL=1` (otomatis oleh script) |
| **Core Ultra Series 2** (Arrow Lake) | Ultra 5 225K, Ultra 7 265K | Tidak perlu konfigurasi khusus |
| **Core Ultra** (Lunar Lake) | Ultra 5 226V, Ultra 7 258V | Tidak perlu konfigurasi khusus |

### Software (Wajib)

| Software | Versi | Kegunaan |
|----------|-------|----------|
| **Windows 11** | Terbaru | Sistem operasi |
| **Miniconda** | Terbaru | Manajemen Python environment |
| **Python** | 3.11 (via Conda) | Runtime |

### Software (Opsional)

| Software | Versi | Kegunaan |
|----------|-------|----------|
| **Docker Desktop** | Terbaru | Hanya jika ingin pakai Open WebUI |
| **Node.js** | LTS | Hanya jika ingin pakai MCP tools |
| **Git** | Terbaru | Untuk clone repository |

---

## 🚀 Instalasi Langkah demi Langkah

### Langkah 1: Install Miniconda

Buka **PowerShell** sebagai Administrator, lalu jalankan:

```powershell
winget install Anaconda.Miniconda3
```

> ⚠️ **Setelah install, tutup dan buka ulang PowerShell** agar conda terdeteksi.

### Langkah 2: Buat Python Environment

```powershell
# Buat environment baru bernama "ipex-npu" dengan Python 3.11
conda create -n ipex-npu python=3.11 -y

# Aktifkan environment
conda activate ipex-npu
```

> 💡 Setiap kali buka terminal baru, perlu menjalankan `conda activate ipex-npu` kembali.

### Langkah 3: Install Library NPU

```powershell
# Install ipex-llm dengan dukungan NPU
pip install --pre --upgrade ipex-llm[npu]
```

> ⏳ Proses ini membutuhkan waktu beberapa menit dan akan mengunduh ~2-5 GB data.

### Langkah 4: Install Dependensi Server

```powershell
# Masuk ke direktori proyek
cd d:\Tools\npu-windows

# Install dependensi
pip install -r intel-npu-llm/requirements.txt
```

#### Daftar Dependensi Utama

| Paket | Versi | Fungsi |
|-------|-------|--------|
| `fastapi` | ≥0.100.0 | Web framework untuk API |
| `uvicorn` | ≥0.22.0 | ASGI server |
| `pydantic` | ≥2.0.0 | Validasi data request/response |
| `torch` | 2.1.2 (pin) | Framework machine learning |
| `transformers` | 4.40.0 (pin) | Library model HuggingFace |
| `python-dotenv` | ≥1.0.0 | Membaca file .env |
| `psutil` | ≥5.9.0 | Monitoring sistem |

> ⚠️ **PENTING**: Jangan upgrade `torch` atau `transformers` secara manual! Versi ini di-pin oleh `ipex-llm` untuk kompatibilitas kernel NPU.

### Langkah 5: (Opsional) Setup Token HuggingFace

Token HuggingFace **hanya diperlukan** untuk model Llama (Llama 2, Llama 3, Llama 3.2).
Model lain (Qwen, DeepSeek, MiniCPM, GLM-Edge, Baichuan2) **tidak perlu token**.

```powershell
# 1. Buat akun di https://huggingface.co
# 2. Setujui lisensi model di halaman model (contoh: meta-llama/Llama-3.2-3B-Instruct)
# 3. Generate token di https://huggingface.co/settings/tokens
# 4. Buat file .env:

'HF_TOKEN=hf_token_anda_disini' | Out-File -FilePath d:\Tools\npu-windows\.env -Encoding utf8
```

> ⚠️ **Wajib pakai `-Encoding utf8`!** PowerShell secara default menyimpan file dengan encoding UTF-16 yang akan menyebabkan error `ValueError: embedded null character`.

---

## ▶️ Menjalankan Server

### Metode 1: Menggunakan Script Otomatis (Direkomendasikan)

```powershell
cd d:\Tools\npu-windows

# Jalankan dengan model default (qwen1.5-1.8b)
.\start_backend.bat
```

**Apa yang dilakukan `start_backend.bat`:**

1. ✅ Mendeteksi jenis prosesor Intel Core Ultra secara otomatis
2. ✅ Mengatur variabel `IPEX_LLM_NPU_MTL=1` jika Meteor Lake
3. ✅ Mencari dan mengaktifkan instalasi Conda
4. ✅ Mengaktifkan environment `ipex-npu`
5. ✅ Memeriksa dan menginstal dependensi yang hilang
6. ✅ Menjalankan server NPU

### Metode 2: Menjalankan Manual

```powershell
# 1. Set environment variable (hanya untuk Meteor Lake)
$env:IPEX_LLM_NPU_MTL = "1"

# 2. Aktifkan conda
conda activate ipex-npu

# 3. Masuk ke direktori server
cd d:\Tools\npu-windows\intel-npu-llm

# 4. Jalankan server
python npu_server.py
```

### Opsi Command Line

```powershell
# Muat model tertentu
.\start_backend.bat --models "qwen2.5-3b"

# Muat beberapa model sekaligus
.\start_backend.bat --models "qwen1.5-1.8b,qwen2.5-3b,deepseek-1.5b"

# Ganti port (default: 8090)
.\start_backend.bat --port 8001

# Kombinasi beberapa opsi
.\start_backend.bat --models "qwen2.5-7b" --port 8080

# Lihat daftar semua model yang tersedia
.\start_backend.bat --list
```

### Tanda Server Berhasil Berjalan

Jika berhasil, Anda akan melihat output seperti ini:

```
========================================
  Intel NPU LLM Backend Server
========================================

Detected CPU: Intel Core Ultra 7 155H
Processor: Intel Core Ultra Series 1 - Meteor Lake
NPU Config: IPEX_LLM_NPU_MTL=1 - required for Meteor Lake

Conda: C:\Users\nama\miniconda3 [ipex-npu]

Loading 'qwen1.5-1.8b' (Qwen/Qwen1.5-1.8B-Chat) for Intel NPU...
 ✓ 'qwen1.5-1.8b' ready on Intel NPU!

Server starting! Visit: http://localhost:8090
```

> ⏳ **Catatan**: Pada perjalanan pertama, model akan diunduh dan dikompilasi ke format NPU. Proses ini membutuhkan 1-3 menit per model. Setelah itu, pemuatan berikutnya akan instan dari cache.

---

## 💬 Menggunakan Chat UI Bawaan

Setelah server berjalan, buka browser dan akses:

### **http://localhost:8090**

### Fitur UI Chat

| Fitur | Deskripsi |
|-------|-----------|
| 🟢 **Status NPU Real-time** | Indikator animasi: Connecting → Idle → Busy |
| 📊 **Penggunaan RAM** | Ditampilkan di header sebagai persentase |
| 💾 **Penggunaan Disk** | Total ukuran cache model (NPU + HuggingFace) |
| 🔄 **Pemilih Model** | Dropdown untuk memilih model yang sudah dimuat |
| 📝 **Riwayat Percakapan** | Konteks multi-turn (model mengingat percakapan) |
| 📑 **Rendering Markdown** | Code blocks, list, bold/italic, heading |
| 🗑️ **Hapus Percakapan** | Tombol clear atau `Ctrl+L` |
| 🔢 **Penghitung Token** | Total token yang digunakan selama sesi |

### Shortcut Keyboard

| Shortcut | Fungsi |
|----------|--------|
| `Enter` | Kirim pesan |
| `Shift + Enter` | Baris baru (tanpa mengirim) |
| `Ctrl + L` | Hapus seluruh percakapan |

### Contoh Penggunaan

1. Buka `http://localhost:8090`
2. Tunggu hingga status NPU berubah menjadi "NPU Idle" (hijau)
3. Pilih model dari dropdown (jika ada beberapa model)
4. Ketik pesan atau klik salah satu saran yang tersedia
5. Tekan `Enter` untuk mengirim
6. Tunggu respons — pesan akan muncul secara streaming

---

## 🤖 Daftar Model yang Didukung

### Seri Qwen (Rekomendasi Utama)

| Model ID | Ukuran | Kecepatan NPU | Catatan |
|----------|--------|----------------|---------|
| `qwen1.5-1.8b` | 1.8B | ~8 tok/s | ✅ **Default** — stabil dan cepat |
| `qwen1.5-4b` | 4B | ~5 tok/s | Kualitas lebih baik |
| `qwen1.5-7b` | 7B | ~3 tok/s | Terbaik Qwen 1.5 |
| `qwen2-1.5b` | 1.5B | ~10 tok/s | Resmi terverifikasi NPU |
| `qwen2-7b` | 7B | ~3 tok/s | Resmi terverifikasi NPU |
| `qwen2.5-3b` | 3B | ~8 tok/s | 🔥 **Terbaik keseimbangan kualitas/kecepatan** |
| `qwen2.5-7b` | 7B | ~3 tok/s | 🔥 Kualitas tertinggi Qwen |

### Seri Llama (Perlu Token HuggingFace)

| Model ID | Ukuran | Kecepatan NPU | Catatan |
|----------|--------|----------------|---------|
| `llama2-7b` | 7B | ~3 tok/s | Klasik |
| `llama3-8b` | 8B | ~2 tok/s | Powerful |
| `llama3.2-1b` | 1B | ~15 tok/s | ⚡ **Tercepat** |
| `llama3.2-3b` | 3B | ~10 tok/s | Cepat & mampu |

### DeepSeek R1 (Penalaran/Reasoning)

| Model ID | Ukuran | Kecepatan NPU | Catatan |
|----------|--------|----------------|---------|
| `deepseek-1.5b` | 1.5B | ~10 tok/s | Penalaran cepat |
| `deepseek-7b` | 7B | ~3 tok/s | Penalaran terbaik |

### Model Lainnya

| Model ID | Ukuran | Kecepatan NPU | Catatan |
|----------|--------|----------------|---------|
| `glm-edge-1.5b` | 1.5B | ~10 tok/s | Bilingual China/Inggris |
| `glm-edge-4b` | 4B | ~5 tok/s | Bilingual lebih besar |
| `minicpm-1b` | 1B | ~15 tok/s | Ultra-kompak |
| `minicpm-2b` | 2B | ~10 tok/s | Kecil tapi mampu |
| `baichuan2-7b` | 7B | ~3 tok/s | Fokus Bahasa China |

### Rekomendasi Berdasarkan Kebutuhan

| Kebutuhan | Model yang Disarankan | Alasan |
|-----------|----------------------|--------|
| **Baru mulai coba** | `qwen1.5-1.8b` | Cepat, stabil, tidak perlu token |
| **Kualitas terbaik** | `qwen2.5-7b` | Kualitas tinggi, perlu RAM lebih |
| **Kecepatan maksimal** | `llama3.2-1b` atau `minicpm-1b` | ~15 tok/s |
| **Penalaran/logika** | `deepseek-1.5b` | Dioptimalkan untuk penalaran |
| **Tool calling/Agent** | `qwen2.5-7b` atau `qwen2.5-3b` | Model 3B+ bekerja lebih baik |
| **Bilingual (China)** | `glm-edge-1.5b` | Dukungan China/Inggris |

---

## ⚙️ Konfigurasi Lanjutan

### Environment Variables

| Variabel | Nilai | Fungsi |
|----------|-------|--------|
| `IPEX_LLM_NPU_MTL` | `1` | **Wajib** untuk Meteor Lake (Core Ultra Series 1) |
| `HF_TOKEN` | `hf_xxx...` | Token HuggingFace untuk model gated (Llama) |
| `HF_HOME` | `D:\models\hf` | Lokasi kustom cache HuggingFace |
| `PORT` | `8001` | Port alternatif untuk server |

### File `.env`

Buat file `.env` di root proyek (`d:\Tools\npu-windows\.env`) atau di dalam folder `intel-npu-llm/`:

```env
# Token HuggingFace (untuk model Llama)
HF_TOKEN=hf_xxxxxxxxxxxx

# Lokasi cache HuggingFace (opsional, berguna jika drive C penuh)
HF_HOME=D:\models\huggingface
```

Server akan otomatis mencari file `.env` di dua lokasi:
1. `intel-npu-llm/.env`
2. `npu-windows/.env` (root proyek)

### Parameter Model NPU

Berikut konfigurasi model NPU yang digunakan server (set saat kompilasi):

| Parameter | Nilai | Penjelasan |
|-----------|-------|------------|
| `max_context_len` | 1024 token | Panjang konteks maksimal (input + output) |
| `max_prompt_len` | 512 token | Panjang input/prompt maksimal |
| `load_in_low_bit` | `sym_int4` | Kuantisasi 4-bit simetris untuk efisiensi NPU |
| `optimize_model` | `True` | Optimasi model untuk NPU |
| `attn_implementation` | `eager` | Mode attention |

---

## 🔗 Integrasi dengan Aplikasi Lain

### 1. Open WebUI (Docker)

Open WebUI memberikan antarmuka chat yang lebih lengkap dengan fitur plugin dan manajemen pengguna.

```powershell
# Masuk ke folder server
cd d:\Tools\npu-windows\intel-npu-llm

# Jalankan Open WebUI via Docker
docker compose up -d
```

Akses Open WebUI di: **http://localhost:3030**

> ⚠️ Pastikan server NPU (`start_backend.bat`) sudah berjalan terlebih dahulu!

### 2. Koneksi dari Komputer Lain (Remote)

Jika Open WebUI atau klien lain berjalan di komputer berbeda:

1. **Cari IP Windows Anda**: Jalankan `ipconfig` di PowerShell
2. **Konfigurasi klien**:
   - **API Base URL**: `http://<IP-ANDA>:8090/v1`
   - **API Key**: `sk-dummy` (server tidak memvalidasi key)
3. **Buka firewall**: Izinkan port 8090 melalui Windows Firewall

```powershell
# Buka port 8090 di firewall (jalankan sebagai Administrator)
New-NetFirewallRule -DisplayName "Intel NPU LLM Server" -Direction Inbound -Port 8090 -Protocol TCP -Action Allow
```

### 3. Integrasi N8N

1. Di N8N, tambahkan node **OpenAI**
2. Konfigurasi credentials:
   - **API Key**: `sk-dummy`
   - **Base URL**: `http://<IP-ANDA>:8090/v1`
3. Pilih model: gunakan salah satu model ID (contoh: `qwen1.5-1.8b`)

> N8N menggunakan endpoint `/v1/responses` yang sudah didukung penuh.

### 4. Integrasi LangChain (Python)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8090/v1",
    api_key="sk-dummy"  # Tidak divalidasi
)

response = client.chat.completions.create(
    model="qwen2.5-3b",
    messages=[
        {"role": "user", "content": "Halo, apa kabar?"}
    ]
)

print(response.choices[0].message.content)
```

### 5. Tool Calling (Function Calling)

Server mendukung function calling gaya OpenAI untuk membangun AI agent:

```python
response = client.chat.completions.create(
    model="qwen2.5-7b",
    messages=[{"role": "user", "content": "Bagaimana cuaca di Jakarta?"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "dapatkan_cuaca",
            "description": "Dapatkan informasi cuaca untuk suatu lokasi",
            "parameters": {
                "type": "object",
                "properties": {
                    "lokasi": {"type": "string", "description": "Nama kota"}
                },
                "required": ["lokasi"]
            }
        }
    }],
    tool_choice="auto"
)
```

| Opsi `tool_choice` | Perilaku |
|---------------------|----------|
| `"auto"` | Model memutuskan kapan menggunakan tool (default) |
| `"none"` | Nonaktifkan tool calling |
| `"required"` | Paksa model untuk memanggil minimal satu tool |
| `{"type": "function", ...}` | Paksa tool tertentu |

---

## 💾 Manajemen Penyimpanan & Cache

### Lokasi Penyimpanan Model

| Lokasi | Isi | Path |
|--------|-----|------|
| **Cache HuggingFace** | Model asli yang diunduh | `%USERPROFILE%\.cache\huggingface\hub\` |
| **Cache NPU** | Model terkompilasi NPU (INT4) | `intel-npu-llm\npu_model_cache\` |

### Perkiraan Penggunaan Disk

| Ukuran Model | Cache HF | Cache NPU | Total |
|-------------|----------|-----------|-------|
| 1-2B parameter | ~2-4 GB | ~1-2 GB | ~3-6 GB |
| 3-4B parameter | ~6-8 GB | ~2-4 GB | ~8-12 GB |
| 7-8B parameter | ~14-16 GB | ~4-8 GB | ~18-24 GB |

### Perintah Manajemen Cache

#### Cek Penggunaan Disk
```powershell
# Ukuran cache NPU
"{0:N2} GB" -f ((Get-ChildItem -Recurse .\intel-npu-llm\npu_model_cache\ -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1GB)

# Ukuran cache HuggingFace
"{0:N2} GB" -f ((Get-ChildItem -Recurse "$env:USERPROFILE\.cache\huggingface\hub\" -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1GB)

# Total gabungan
$npu = (Get-ChildItem -Recurse .\intel-npu-llm\npu_model_cache\ -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1GB
$hf  = (Get-ChildItem -Recurse "$env:USERPROFILE\.cache\huggingface\hub\" -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1GB
"NPU cache: {0:N2} GB  |  HF cache: {1:N2} GB  |  Total: {2:N2} GB" -f $npu, $hf, ($npu + $hf)
```

#### Hapus Cache NPU (Aman — Akan Dikompilasi Ulang)
```powershell
# Hapus semua model terkompilasi
Remove-Item -Recurse -Force .\intel-npu-llm\npu_model_cache\

# Hapus satu model saja (contoh: Qwen2.5-7B)
Remove-Item -Recurse -Force ".\intel-npu-llm\npu_model_cache\Qwen_Qwen2.5-7B-Instruct\"

# Lihat daftar model di cache NPU
Get-ChildItem .\intel-npu-llm\npu_model_cache\
```

#### Hapus Cache HuggingFace (Akan Perlu Download Ulang!)
```powershell
# ⚠️ Hati-hati — model harus diunduh ulang!
Remove-Item -Recurse -Force "$env:USERPROFILE\.cache\huggingface\hub\"
```

#### Pindahkan Cache ke Drive Lain
Tambahkan di file `.env`:
```
HF_HOME=D:\models\huggingface
```

---

## 🐛 Pemecahan Masalah (Troubleshooting)

### 1. NPU Tidak Terdeteksi

**Gejala**: Pesan "WARNING: Intel Core Ultra processor not detected"

**Solusi**:
- Buka **Device Manager** → **Neural processors** → harus ada "Intel(R) AI Boost"
- Update NPU driver ke versi terbaru
- Untuk Meteor Lake: pastikan `IPEX_LLM_NPU_MTL=1` sudah di-set

### 2. Generasi Lambat / Hang di Awal

**Gejala**: Respons pertama membutuhkan waktu sangat lama

**Penyebab**: NPU perlu waktu warmup 1-3 menit pada generasi pertama

**Solusi**: Tunggu saja. Generasi berikutnya akan jauh lebih cepat (~1 detik).

### 3. Port Sudah Digunakan

**Gejala**: `[ERROR] Address already in use`

**Solusi**:
```powershell
# Opsi 1: Gunakan port lain
.\start_backend.bat --port 8001

# Opsi 2: Matikan proses Python yang berjalan
Get-Process python* | Stop-Process -Force
```

### 4. Error `.env` — `ValueError: embedded null character`

**Penyebab**: File `.env` disimpan dengan encoding UTF-16 (default PowerShell `>`)

**Solusi**:
```powershell
# Buat ulang dengan encoding UTF-8
'HF_TOKEN=hf_your_token_here' | Out-File -FilePath .env -Encoding utf8
```
Atau buka file di Notepad → **File > Save As** → Encoding: **UTF-8**.

### 5. Conda Tidak Ditemukan

**Gejala**: `ERROR: Conda installation not found`

**Solusi**:
```powershell
# Install Miniconda
winget install Anaconda.Miniconda3

# Tutup dan buka ulang PowerShell
# Kemudian buat environment
conda create -n ipex-npu python=3.11 -y
```

### 6. Model Gagal Diunduh (Gated Model)

**Gejala**: Error terkait autentikasi saat mengunduh model Llama

**Solusi**:
1. Buat akun di [huggingface.co](https://huggingface.co)
2. Terima lisensi model di halaman model tersebut
3. Buat token di [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)
4. Simpan token di file `.env`

### 7. RAM Tidak Cukup

**Gejala**: Error out of memory atau sistem menjadi lambat

**Solusi**: Gunakan model yang lebih kecil:
```powershell
# Model hemat RAM
.\start_backend.bat --models "qwen1.5-1.8b"  # Hanya ~2-4 GB
```

---

## 🔍 Hasil Audit & Analisis Kode

### Ringkasan Audit

| Aspek | Nilai | Catatan |
|-------|-------|---------|
| **Fungsionalitas** | ✅ Baik | Server berfungsi penuh dengan streaming, tool calling, multi-model |
| **Keamanan** | ⚠️ Sedang | Tidak ada autentikasi API (sesuai desain — server lokal) |
| **Kualitas Kode** | ✅ Baik | Terstruktur rapi, logging memadai, error handling baik |
| **Dokumentasi** | ✅ Baik | README lengkap, QUICKSTART tersedia |
| **Performa** | ✅ Baik | Resource lock mencegah konflik, async generation |
| **UI/UX** | ✅ Baik | Dark mode modern, responsif, real-time monitoring |

### Detail Analisis Kode

#### `npu_server.py` (929 baris)

**Komponen Utama:**

1. **Model Loading & Caching** (baris 194-269)
   - ✅ Konversi model ke format NPU INT4 dengan cache otomatis
   - ✅ Fallback mechanism: exact match → default → first available
   - ✅ Cache persisten — model hanya dikompilasi sekali

2. **Tool Calling** (baris 271-468)
   - ✅ Parsing tool call dari 3 strategi: JSON array, individual object, code block
   - ✅ Deduplikasi untuk mencegah tool call ganda
   - ✅ Validasi terhadap daftar tool yang tersedia
   - ✅ Retry logic (max 2 kali) untuk tool call yang malformed
   - ⚠️ Deteksi incomplete tool call sederhana (berdasarkan brace counting)

3. **Chat Completions API** (baris 472-727)
   - ✅ Streaming dengan Server-Sent Events (SSE)
   - ✅ Non-streaming dengan retry logic
   - ✅ Truncation otomatis jika prompt melebihi batas
   - ✅ Usage tracking (prompt_tokens, completion_tokens)
   - ✅ `stream_options.include_usage` support

4. **Responses API** (baris 729-815)
   - ✅ Kompatibel dengan N8N
   - ✅ Mendukung input string dan list of messages
   - ✅ Instructions/system prompt support

5. **System Telemetry** (baris 857-890)
   - ✅ Monitoring RAM, CPU, NPU busy state
   - ✅ Disk usage tracking (NPU cache + HF cache)

6. **Concurrency** (baris 95-96)
   - ✅ `asyncio.Lock()` untuk mencegah generasi paralel di NPU
   - ✅ Flag `is_generating` untuk tracking status

#### `index.html` (584 baris)

- ✅ Single-file UI tanpa dependensi eksternal (kecuali Google Fonts)
- ✅ CSS Design System dengan variabel CSS
- ✅ Markdown renderer bawaan (code blocks, lists, headers, bold, italic)
- ✅ Status polling setiap 1 detik
- ✅ Auto-resize textarea
- ✅ Stream rendering real-time

#### `models.json` (93 baris)

- ✅ 18 model terdaftar dari 6 keluarga model
- ✅ Terstruktur: `hf_id`, `name`, `description`
- ✅ Mudah ditambahkan model baru

#### `start_backend.bat` (107 baris)

- ✅ Auto-deteksi prosesor Intel Core Ultra
- ✅ Auto-detect Miniconda/Anaconda
- ✅ Auto-install dependensi
- ✅ Support argumen `--models`, `--port`, `--list`

### Temuan & Rekomendasi

| # | Temuan | Tingkat | Rekomendasi |
|---|--------|---------|-------------|
| 1 | Tidak ada API key validation | Info | Sesuai desain (server lokal). Jika ingin ekspos ke internet, tambahkan middleware auth. |
| 2 | Context window terbatas 1024 token | Info | Batasan hardware NPU. Untuk percakapan panjang, pertimbangkan summarization. |
| 3 | Tidak ada rate limiting | Rendah | Untuk penggunaan lokal tidak masalah. Jika multi-user, tambahkan `slowapi`. |
| 4 | Tidak ada CORS configuration | Rendah | FastAPI default mengizinkan semua origin. Untuk produksi, batasi origin. |
| 5 | Single-threaded NPU access | Info | Sesuai desain — NPU hanya bisa satu generasi. Lock mechanism sudah benar. |
| 6 | Cache model tidak ada expiry | Info | Model cache persisten tanpa auto-cleanup. Manajemen manual via perintah PowerShell. |
| 7 | Health endpoint sederhana | Rendah | Bisa ditingkatkan dengan pengecekan model readiness. |
| 8 | Torch/Transformers version pinned | Critical (Jangan Diubah) | Versi ini terkait erat dengan kernel NPU. Mengubah akan menyebabkan crash. |

---

## 📋 API Reference

### `GET /` — Chat UI
Menampilkan antarmuka chat bawaan.

### `POST /v1/chat/completions` — OpenAI Chat API
Format request standar OpenAI.

**Request:**
```json
{
    "model": "qwen2.5-3b",
    "messages": [
        {"role": "system", "content": "Kamu adalah asisten yang membantu"},
        {"role": "user", "content": "Halo!"}
    ],
    "max_tokens": 512,
    "temperature": 0.7,
    "stream": true,
    "stream_options": {"include_usage": true}
}
```

**Response (non-streaming):**
```json
{
    "id": "chatcmpl-xxx",
    "object": "chat.completion",
    "created": 1713456789,
    "model": "qwen2.5-3b",
    "choices": [{
        "index": 0,
        "message": {"role": "assistant", "content": "Halo! Ada yang bisa saya bantu?"},
        "finish_reason": "stop"
    }],
    "usage": {
        "prompt_tokens": 25,
        "completion_tokens": 15,
        "total_tokens": 40
    }
}
```

### `POST /v1/responses` — OpenAI Responses API (N8N)

**Request:**
```json
{
    "model": "qwen2.5-3b",
    "input": "Jelaskan AI secara singkat",
    "instructions": "Jawab dalam bahasa Indonesia",
    "max_output_tokens": 256
}
```

### `GET /v1/models` — Daftar Model
Mengembalikan daftar model yang sudah dimuat.

### `GET /v1/system/status` — Telemetri Sistem
Mengembalikan info memori, CPU, NPU, dan penggunaan disk.

### `GET /health` — Health Check
Mengembalikan status server dan jumlah model yang dimuat.

---

## ❓ FAQ (Pertanyaan Umum)

### Q: Apakah sistem ini memerlukan koneksi internet?
**A:** Hanya pada saat pertama kali mengunduh model dari HuggingFace. Setelah model di-cache, seluruh sistem berjalan **100% offline**.

### Q: Berapa kecepatan rata-rata generasi?
**A:** Tergantung ukuran model:
- Model 1-2B: **8-15 token/detik**
- Model 3-4B: **5-8 token/detik**
- Model 7-8B: **2-3 token/detik**

### Q: Apakah bisa digunakan oleh beberapa orang sekaligus?
**A:** Server mendukung multiple connection, namun generasi NPU dilakukan satu per satu (serial) menggunakan resource lock. Request kedua akan menunggu yang pertama selesai.

### Q: Apakah aman untuk diekspos ke internet?
**A:** **Tidak direkomendasikan** tanpa modifikasi. Server ini dirancang untuk penggunaan lokal/jaringan internal tanpa autentikasi. Jika harus diekspos, tambahkan:
- Reverse proxy (Nginx/Caddy) dengan HTTPS
- API key validation
- Rate limiting

### Q: Bisakah saya menambahkan model baru?
**A:** Ya! Edit file `intel-npu-llm/models.json` dan tambahkan entry baru:
```json
{
    "model-baru": {
        "hf_id": "vendor/NamaModel-Instruct",
        "name": "Nama Tampilan",
        "description": "Deskripsi singkat"
    }
}
```
Model baru harus didukung oleh `ipex-llm` untuk format NPU.

### Q: Apa perbedaan NPU vs CPU vs GPU?

| Metrik | NPU | CPU | iGPU |
|--------|-----|-----|------|
| Konsumsi Daya | ~5-10W | 15-45W | 20-35W |
| TOPS (INT8) | 11 TOPS | ~2-3 TOPS | ~8 TOPS |
| Daya Tahan Baterai | Berjam-jam | ~1 jam | ~2 jam |
| Cocok Untuk | Efisiensi | Fallback | Model lebih besar |

### Q: Bagaimana cara menghentikan server?
**A:** Tekan `Ctrl + C` di terminal tempat server berjalan. Atau:
```powershell
Get-Process python* | Stop-Process -Force
```

---

## 📞 Referensi & Link Berguna

| Sumber | Link |
|--------|------|
| Repository GitHub | Folder proyek ini |
| Intel ipex-llm | [intel-analytics/ipex-llm](https://github.com/intel-analytics/ipex-llm) |
| HuggingFace | [huggingface.co](https://huggingface.co) |
| Open WebUI | [open-webui.com](https://open-webui.com) |
| Video Demo Singkat | [YouTube](https://youtu.be/00RTemT1Bbs) |
| Video Tutorial Lengkap | [YouTube](https://youtu.be/6F6LbR2Xjcg) |

---

> 📌 **Dokumentasi ini dibuat berdasarkan audit menyeluruh terhadap kode sumber pada 18 April 2026.**  
> Jika ada pertanyaan atau masalah, periksa bagian Troubleshooting atau buat issue di repository.
