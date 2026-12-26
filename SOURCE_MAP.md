# AWS SBG Study Jam — Agentic Scaffold (Source Map)

Dokumen ini merangkum **semua source/file, bagian, path, dan workflow** repo ini.

## 1) Identitas & Lokasi
- **Nama repo (folder):** `aws-sbg-studyjam-agentic-scaffold`
- **Path lokal:** `/home/kar98k/aws-sbg-studyjam-agentic-scaffold`
- **Remote origin (fork/user):** `https://github.com/adityaagustiawan/aws-sbg-studyjam-agentic-scaffold.git`
- **Remote upstream (sumber):** `https://github.com/aws-sbg-amikom-university/aws-sbg-studyjam-agentic-scaffold.git`
- **Branch aktif:** `main` (tracking `origin/main`, upstream `upstream/main`)

## 2) Struktur File (source repo, tanpa .venv/.git)
```
/home/kar98k/aws-sbg-studyjam-agentic-scaffold/
├── .gitignore          # ignore .venv dan cache Python
├── README.md           # panduan setup environment (uv / vanilla venv)
├── requirements.txt    # lock dependency (pinned) untuk seminar/praktikum
└── SOURCE_MAP.md       # (dokumen ini) peta source & workflow
```

Catatan:
- `.venv/` ada di lokal (environment Python), tapi **di-ignore** oleh git (bukan source repo).
- `.git/` adalah metadata git (history/remotes), bukan source aplikasi.

## 3) Deskripsi Tiap Bagian

### 3.1 `README.md` (panduan setup)
- **Path:** `/home/kar98k/aws-sbg-studyjam-agentic-scaffold/README.md`
- **Fungsi:** instruksi install paket Python sebelum seminar/praktikum agar cepat (pakai cache).
- **Prasyarat:** Python 3.13 atau lebih lama (wajib untuk `.venv` bawaan; `uv` bisa unduh 3.13 otomatis), ~100 MB unduhan, ~1 GB disk.
- **Opsi install:**
  - Opsi 1 (direkomendasikan) `uv`: `uv venv --python 3.13 .venv` lalu `uv pip install --python .venv/bin/python -r requirements.txt` (Linux/macOS) / ` .venv\Scripts\python.exe` (Windows).
  - Opsi 2 vanilla: `python3.13 -m venv .venv` lalu `.venv/bin/python -m pip install -r requirements.txt`.
- **Verifikasi (offline):** `.venv/bin/python -c "import strands, litellm, pypdf; print('OK')"`
- **Catatan kompatibilitas:** `litellm==1.91.5` dikunci (rilis murni Python) agar Windows 11 Smart App Control tidak blokir `_rust`; butuh Python <=3.13 (jangan pakai 3.14 / jangan upgrade litellm).

### 3.2 `requirements.txt` (dependency lock)
- **Path:** `/home/kar98k/aws-sbg-studyjam-agentic-scaffold/requirements.txt`
- **Fungsi:** versi exact (pinned) yang dites untuk Windows/macOS/Linux; dipasang oleh setup uv/venv.
- **Dependensi langsung (inti):** `strands-agents[litellm]`, `litellm`, `pypdf`.
- **Dependensi penting lain (transitif, dipin):** `boto3/botocore` (AWS SDK), `mcp` (Model Context Protocol), `openai`, `httpx`, `pydantic`, `opentelemetry-*`, dll.
- **Pin khusus:** `litellm==1.91.5` (kompatibilitas Smart App Control + Python 3.13); `cryptography` punya varian per platform (Intel Mac vs lainnya).

### 3.3 `.gitignore`
- **Path:** `/home/kar98k/aws-sbg-studyjam-agentic-scaffold/.gitignore`
- **Fungsi:** mencegah `.venv/` dan cache Python masuk git.

### 3.4 `.venv/` (lokal, bukan source)
- **Path:** `/home/kar98k/aws-sbg-studyjam-agentic-scaffold/.venv/`
- **Fungsi:** virtual environment Python berisi paket ter-install (termasuk CLI seperti `litellm`, `mcp`, `hf`, dll). Diabaikan git.

## 4) Workflow

### 4.1 Workflow setup (user)
1. Masuk folder repo.
2. Buat venv Python 3.13 (`uv venv ...` atau `python3.13 -m venv .venv`).
3. Install deps dari `requirements.txt`.
4. Verifikasi import `strands, litellm, pypdf` -> `OK`.
5. Saat repo seminar/praktikum dibagikan, jalankan perintah yang sama di folder baru (install cepat karena cache lokal).

### 4.2 Workflow git / sync
- Kerja di branch `main`.
- `origin` = fork pribadi (`adityaagustiawan/...`), `upstream` = repo resmi (`aws-sbg-amikom-university/...`).
- Perubahan lokal bisa di-commit lalu push ke `origin main`.

### 4.3 Workflow autosave (lokal, di luar repo)
- **Script:** `/home/kar98k/.local/bin/aws-studyjam-autosave.py`
- **Fungsi:** memantau folder repo dengan `watchdog`; jika ada perubahan (debounce 3 detik), otomatis `git add -A` -> `git commit -m "autosave: <timestamp>"` -> `git push origin main`.
- **Yang diabaikan watcher:** `.git`, `.venv`, `__pycache__`.
- **Interpreter:** memakai Python dari `/home/kar98k/aws-sbg-studyjam-agentic-scaffold/.venv/bin/python`.
- **Efek:** edit di repo ini bisa otomatis ter-commit & ter-push ke `origin main` (terlihat dari riwayat commit `autosave: ...`).

## 5) Riwayat Git (ringkas)
- `230789f` git: init
- `bb5e643` Add .gitignore for local venv and caches
- `336a2dc` / `68adfc7` autosave commits (menunjukkan autosave watcher aktif)

## 6) Catatan "Notion"
- Di mesin ini ada app Notion desktop (`/home/kar98k/.var/app/com.notion.app.desktop.notion`), tapi **tidak ada integrasi Notion MCP/tool** di environment agent ini, jadi agent tidak bisa menulis langsung ke halaman Notion.
- Untuk memasukkan ke Notion: salin isi dokumen ini (`SOURCE_MAP.md`) atau file-file source (`README.md`, `requirements.txt`, `.gitignore`) ke halaman Notion.
