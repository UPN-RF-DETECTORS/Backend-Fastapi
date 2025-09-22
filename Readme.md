RF-Detector Backend Development
---
# 🚀 RF-Detector Backend Development

## 📌 Overview
RF-Detector Backend Development merupakan salah satu bagian dari **RF-Detector Ripeness Palm Oil Fruit** yang berfungsi sebagai penyedia **RESTful API** menggunakan framework **FastAPI**.  
Backend ini dirancang agar mudah dikembangkan, cepat, dan scalable.


## Contribute
Terima kasih sudah tertarik untuk berkontribusi di **RF-Detector Backend Development** 🎉

### 🔧 Setup Environment

1. Clone repository ini:
   ```bash
   git clone https://github.com/<username>/rf-detector-backend.git
   cd rf-detector-backend
   ```
2. Buat virtual environment:
   ```bash
    python -m venv venv
    source venv/bin/activate   # Linux/Mac
    venv\Scripts\activate      # Windows
   ```

3. Install Dependencies:
```
pip install -r requirements.txt
```
4. Copy file .env.local.example ke .env.local lalu sesuaikan konfigurasi database:
```.env
DATABASE_DEV_URL=postgresql+psycopg2://postgres:postgres@127.0.0.1:5432/mydb
```

### Running Server
```bash
uvicorn src.main:app --reload
```
Backend/
├── src/
│   ├── main.py           # Entry point FastAPI
│   ├── settings/         # Config & database
│   ├── users/            # User models, routes, schemas
│   └── __init__.py
├── test/                 # Unit tests
├── venv/                 # Virtual environment
├── requirements.txt
├── pyproject.toml
└── .env.local

### Struktur Folder
```bash
Backend/
├── src/
│   ├── main.py           # Entry point FastAPI
│   ├── settings/         # Config & database
│   ├── users/            # User models, routes, schemas
    ├── detection/            # User models, routes, schemas
    ├── report/            # User models, routes, schemas
│   └── __init__.py
    └── main.py
├── test/                 # Unit tests
├── venv/                 # Virtual environment
├── requirements.txt
├── pyproject.toml
└── .env.local
```

### 📜 Contribution Guide
*   Gunakan branch baru untuk fitur/bugfix:
```bash
git checkout -b feature/<nama-fitur>
```

* Lakukan commit dengan pesan sesuai dengan git convention commits:
```bash
git commit -m "feat: menambahkan endpoint user login"
```

* Push branch:
```
git push origin feature/<nama-fitur>
```
* Buat Pull Request (PR) ke branch main.
