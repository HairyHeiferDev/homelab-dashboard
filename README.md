# Homelab Dashboard

A personal dashboard for monitoring a home server: live CPU, memory, and disk metrics, Docker container status, and a browser terminal, behind a simple login.

Built by Josh Harvey, a Software Engineering Technology student at Conestoga College, as a hands-on full-stack and home-lab project.

## Tech stack

- **Backend:** Python, FastAPI, WebSockets, psutil, Docker SDK
- **Frontend:** React, Vite, Tailwind CSS, xterm.js
- **Also in this repo:** Pi-hole and WAF Docker Compose files under `homelab/` (runtime data and certificates are not committed)

## Project structure

```text
.
├── main.py            # FastAPI backend (login, metrics, Docker, terminal)
├── requirements.txt   # Python dependencies
├── .env.example       # Required environment variables (copy to .env)
├── Frontend/          # React + Vite frontend
└── homelab/           # Pi-hole and WAF configs
```

## Prerequisites

- Python 3 with `venv` and `pip`
- Node.js with `pnpm` (frontend)
- Docker (optional, for the Pi-hole and WAF compose files under `homelab/`)

## Setup

### Backend

```bash
git clone https://github.com/HairyHeiferDev/homelab-dashboard.git
cd homelab-dashboard
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env   # then fill in your own values
uvicorn main:app --host 127.0.0.1 --port 8000
```

The backend then runs at http://localhost:8000.

### Frontend

```bash
cd Frontend
pnpm install
pnpm dev
```

The frontend then runs at http://localhost:5173. This project uses pnpm (see `Frontend/pnpm-lock.yaml`), not npm.

## Environment variables

Set these in a local `.env` file (see `.env.example`). Never commit a real `.env` file.

| Variable | Purpose |
| --- | --- |
| `SECRET_TOKEN` | API key the frontend sends with each request |
| `ADMIN_USERNAME` | Dashboard login username |
| `ADMIN_PASSWORD` | Dashboard login password |
| `PIHOLE_WEBPASSWORD` | Pi-hole admin password, set in the environment for `homelab/pihole/docker-compose.yml` (not in `.env.example`) |

## API

| Endpoint | Description |
| --- | --- |
| `POST /api/login` | Log in and receive the API token |
| `GET /api/metrics` | CPU, memory, and disk usage |
| `GET /api/docker/containers` | Docker containers with status and ports |
| `WS /ws/terminal` | Browser terminal over WebSocket |

## Security note

This is a personal home-lab tool. The terminal endpoint gives shell access to the host, so run it only on a trusted local network, use a strong unique password and token, and do not expose it directly to the internet.
