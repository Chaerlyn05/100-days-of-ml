# Environment Setup (Windows / PowerShell)

Panduan singkat menyiapkan lingkungan lokal Python & Jupyter Lab untuk repo `100-days-of-ml`.

## 1. Check Python / Cek Instalasi Python
```powershell
python --version
```
Jika belum ada, install Python 3.12 lewat `winget`:
```powershell
winget install --id Python.Python.3.12
```
Setelah install, tutup dan buka kembali PowerShell (atau segarkan `PATH`) lalu jalankan `python --version` lagi.

## 2. Create Virtual Environment / Buat `.venv`
Jalankan dari folder root repo `100-days-of-ml`:
```powershell
python -m venv .venv
```

## 3. Activate Virtual Environment / Aktifkan `.venv`
```powershell
.\.venv\Scripts\Activate.ps1
```
Jika berhasil, prefix `(.venv)` akan muncul di awal baris PowerShell.

## 4. Install Dependencies
```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 5. Run Jupyter Lab or Notebook
```powershell
# Jupyter Lab (disarankan)
jupyter lab

# atau Jupyter Notebook klasik
jupyter notebook
```
Buka folder `day-001/` lalu klik `day-001.ipynb`. Tekan `Ctrl+C` di terminal saat selesai untuk menghentikan server Jupyter.

## 6. Common Errors / Penanganan Error Umum

- **ExecutionPolicy memblokir `Activate.ps1`:**
  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  ```
  Setelah itu jalankan ulang `.\.venv\Scripts\Activate.ps1`.
- **`python` tidak ditemukan setelah install:**
  Tutup lalu buka terminal PowerShell baru, atau segarkan `PATH` di sesi saat ini:
  ```powershell
  $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
  ```
- **Pastikan kernel yang dipakai berasal dari `.venv`:**
  Selalu aktifkan `.\.venv\Scripts\Activate.ps1` sebelum menjalankan `jupyter lab` agar semua library di `requirements.txt` terbaca.

---
Kembali ke [README utama](README.md) · Mulai dari [Day 001](day-001/README.md).
