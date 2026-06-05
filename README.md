> **Fork of [ottoxgam/easy_wg_mikrotik](https://github.com/ottoxgam/easy_wg_mikrotik)**
> Fixes: `register_peer` no longer passes client metadata fields directly to RouterOS API (caused `unknown parameter client-allowed-address` error).

Web UI for managing WireGuard peers on MikroTik routers.  
Talks directly to RouterOS API, generates client configs and QR codes.

## Requirements

- Python 3.10+
- MikroTik router running RouterOS v7+ with WireGuard

---

## Setup — Docker (recommended)

```bash
git clone https://github.com/Orlovmails/easy_wg_mikrotik.git
cd easy_wg_mikrotik
docker compose up -d --build
```

Open `http://localhost:5000`.

To update later:

```bash
git pull origin fix/register-peer-extra-params
docker compose up -d --build
```

---

## Setup — Plain Python

```bash
git clone https://github.com/Orlovmails/easy_wg_mikrotik.git
cd easy_wg_mikrotik

python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

python app.py
```

Open `http://localhost:5000`.

---

## Configuration

No `.env` file is required.  
A secret key is auto-generated and saved to `.secret_key` on first run.  
See `.env.example` for optional overrides (pre-filling the login form, changing the port, etc.).

## Changes vs upstream

| File | Change |
|------|--------|
| `services/mikrotik_api.py` | `register_peer`: filter `extra` params — only valid RouterOS fields go to API, client metadata packed into `comment` |
| `Dockerfile` | Added |
| `docker-compose.yml` | Added |
| `.dockerignore` | Added |
