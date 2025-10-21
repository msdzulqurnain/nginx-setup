# 🚀 Instalasi Nginx + FastAPI di VPS Linux

Panduan ini membantu kamu menjalankan **FastAPI** di VPS Linux di belakang **Nginx**.
Semuanya dijalankan tetap ringan, fleksibel, dan mudah dikelola 💪

---

## 🧩 Arsitektur Sederhana
```
Internet 🌍 → Nginx (Port 80/443) → FastAPI (Uvicorn: 127.0.0.1:8000)
```
- Nginx bertugas sebagai **reverse proxy**
- FastAPI dijalankan langsung
- Dijalankan dalam sesi `screen` agar tetap hidup di background

---

## ⚙️ Prasyarat

| Komponen | Diperlukan | Cek cepat |
|-----------|-------------|------------|
| Python 3.8+ | ✅ | `python3 --version` |
| pip | ✅ | `pip3 --version` |
| Nginx | ✅ | `nginx -v` |
| screen | ✅ | `screen --version` |

<details><summary><h2>
🐍 Instalasi FastAPI + Uvicorn</summary></h2>

```bash
sudo pip3 install fastapi uvicorn
```
> Gunakan `sudo` agar instalasi berlaku sistem-wide karena kita tidak memakai virtual environment.

**Cek instalasi:**
```bash
python3 -m fastapi --version  # harus sukses
python3 -m uvicorn --version
```

---

## 📦 Membuat Aplikasi FastAPI

Buat file `/home/ubuntu/app.py` (atau lokasi lain sesuai selera):

```bash
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def hello():
    return {"message": "Hello from FastAPI on VPS 🚀"}

@app.get("/health")
def health():
    return {"status": "ok"}
```

---

## 💡 Jalankan FastAPI di Background via screen

Buka sesi baru:
```bash
screen -S fastapi
```

Jalankan aplikasi `(development)`:
```bash
uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

Jalankan aplikasi `(production)`:
```bash
uvicorn app:app --host 127.0.0.1 --port 8000
```

Untuk keluar dari screen (tanpa menghentikan server):
```bash
Ctrl + A + D
```

Untuk kembali ke screen:
```bash
screen -r fastapi
```

Untuk melihat daftar sesi aktif:
```bash
screen -ls
```
---
</details>


**Jika belum terinstal:**
## 1. Update sistem dulu
```bash
sudo apt update && sudo apt upgrade -y
```
Pastikan sistem terupdate dengan sempurna.

## 2. Install Nginx
```bash
sudo apt install nginx -y
```
Install `nginx` dulu, jika sudah cek statusnya:
```bash
sudo systemctl status nginx
```
Kalau aktif muncul `active (running)`.
Tes di browser:
```bash
http://<IP_VPS_KAMU>
```
Muncul halaman `“Welcome to Nginx!”` — artinya Nginx sudah jalan 🚀

## 3. Hapus Konfigurasi default nginx
```bash
sudo rm etc/nginx/sites-available/default && sudo rm etc/nginx/sites-enabled/default
```

## 4. Pointing domain/subdomain ke IP VPS
- Masuk ke penyedia domain
- Add record (DNS Management)

| Type | Name | IPv4/Record | TTL |
|------|------|-------------|-----|
| A | <NAMA_PROJECT> | <IPv4_VPS> | 14400/Auto |

- Cek di [DNS Propagation](https://www.whatsmydns.net) masukan `domain` dan `type A`
Tunggu hingga domain ter-pointing pada VPS

## 5. Buat konfigurasi nginx pakai domain
```bash
sudo nano /etc/nginx/sites-available/<NAMA_PROJECT>.conf
```
Isi dengan:
```bash
server {
    listen: 80;
    server_name: <YOUR-DOMAIN>;

    location / {
        proxy_pass http://127.0.0.1:8000;
    }
}
```

Lalu buat simbolic link nya:
```bash
sudo ln -s /etc/nginx/sites-available/<nama_project>.conf /etc/nginx/sites-enabled/
```

Cek konfigurasi nginx:
```bash
sudo nginx -t
```

Jika aman tidak ada yang error `(restart nginx)`:
```bash
sudo systemctl reload nginx
```

## 6. 🔒 Secure HTTPS via Let's Encrypt
Install certbot & plugin:
```bash
sudo apt install -y certbot python3-certbot-nginx
```

Tambahkan SSL:
```bash
sudo certbot --nginx -d "<YOUR_DOMAIN>"
```

## 7. Auto-renew SSL
Cek cron job auto-renew:
```bash
sudo systemctl list-timers | grep certbot
```
Tes manual:
```bash
sudo certbot renew --dry-run
```
> Kalau sukses → sistem kamu aman, SSL akan diperpanjang otomatis setiap 2 bulan.

---



## ✅ Checklist Keberhasilan

| Tes | Hasil Ideal |
|------|---------------|
| `curl -I http://127.0.0.1` | 200 OK |
| `curl -s http://127.0.0.1/health` | {"status":"ok"} |
| Nginx log | Tidak ada error |
| Browser | Aplikasi tampil sempurna |
| HTTPS aktif | 🔒 muncul di browser |


## 🔥 Kesimpulan

🎉 Kamu kini punya setup FastAPI + Nginx yang:  
- Simpel banget (tanpa systemd/venv)  
- Tetap berjalan lewat `screen`  
- Aman dan siap diservis publik 🌐  
- Mudah dipantau & di-restart  

Selamat, VPS kamu resmi jadi rumah untuk API hebatmu 🚀🔥  
