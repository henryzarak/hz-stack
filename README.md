# hz-stack

How I run 18+ brands from a 2-server home lab.

This is the real architecture. No marketing fluff, no aspirational diagrams. This is what runs in production.

## Hardware

| Device | Role | OS | Specs |
|---|---|---|---|
| **Dell** | Hermes Core (primary) | Arch Linux 7.x | Tailscale: 100.82.214.38 |
| **Lenovo** | App Server | Arch Linux | Tailscale: 100.117.85.53 |
| **MacBook Pro M1** | Daily driver | macOS | Tailscale: 100.68.204.26 |
| **PC** | Gaming + secondary | Windows | Tailscale: 100.79.151.64 |

Mesh: [Tailscale](https://tailscale.com) — every device sees every other, no port forwarding.

## Network

```
Internet
  │
  ▼
Cloudflare (DNS + Tunnel for public)
  │
  ▼
AdGuard Home :8088 (DNS + ad-block, host network)
  │
  ├── *.hlabs.home → 100.82.214.38 (Dell)
  │
  ▼
Caddy (reverse proxy, auto-HTTPS via Cloudflare)
  │
  ├── mission-control.hlabs.home :9119
  ├── dashboard.hlabs.home :8090
  ├── orixen.hlabs.home :8110
  └── ... 8+ more services
```

## Services (Docker, mostly host-net for DNS)

| Service | Port | Purpose |
|---|---|---|
| **Caddy** | 80, 443 | Reverse proxy |
| **AdGuard** | 8088, 53 | DNS + ad-block |
| **Portainer** | 9000 | Container management |
| **n8n** | 5678 | Workflow automation |
| **Uptime Kuma** | 3001 | Monitoring |
| **Ondeska Control** | 9119 | Holding dashboard |
| **Mission Control** | 8095 | Sprint board |
| **Brand Dashboard** | 8093 | Per-brand metrics |

## Code Structure

```
~/HLabs/                       # All active projects
├── orixen-dashboard/          # ORIXEN ops dashboard
├── mission-control/           # Sprint + task board
├── hz-holding-dashboard/      # Unified holding view
├── brand-dashboard/           # Generic brand metrics
├── brand-data/                # Brand assets + JSON
├── outreach-cmd/              # WhatsApp lead gen
├── lead-scraper/              # Lead pipeline
├── content-command/           # IG caption generator
├── crypto-brains/             # Crypto content hub
├── portfolio/                 # Public portfolio site
├── hub/                       # Multi-app hub
├── expand-grow-landing/       # Agency landing
├── swapital-landing/          # Education landing
└── ... 6 more
```

## Stack by layer

### Frontend
- **Next.js 15** for dashboards (TypeScript, Tailwind)
- **Vanilla HTML/CSS** for landing pages (B&W aesthetic)
- **Vite + React** for SPAs (phoenix-squad-ranking)

### Backend
- **FastAPI** for HTTP APIs
- **Python 3.14** for scripts, automation, data processing
- **Node.js** for Next.js apps

### Data
- **SQLite** for app databases (mission-control, hz-holding-dashboard)
- **JSON** in Obsidian vault for canonical brand data
- **No cloud DB** — everything local, synced via Syncthing

### Automation
- **Cron** for scheduled jobs (nightly git-sync, daily briefs)
- **n8n** for visual workflows (lead routing, content)
- **Custom Python** for one-off scripts

### Deploy
- **Vercel** for public landing pages
- **Cloudflare Tunnel** for public homelab services
- **Direct Tailscale IP** for personal access

## Principles

1. **80% marketing/sales, 20% code** — software serves revenue
2. **All in-house** — no SaaS for critical infra
3. **B&W aesthetic** — design consistency across all brands
4. **Hecho > Perfecto** — ship, learn, iterate
5. **Local first** — build → preview → feedback → deploy

## Notable projects

- [@henryzarak/hz-holding-dashboard](https://github.com/henryzarak/hz-holding-dashboard) — Next.js 15 holding view
- [@henryzarak/mission-control](https://github.com/henryzarak/mission-control) — Task + sprint board with auto-execution
- [@henryzarak/orixen-dashboard](https://github.com/henryzarak/orixen-dashboard) — Coffee brand ops
- [@henryzarak/outreach-cmd](https://github.com/henryzarak/outreach-cmd) — WhatsApp outreach pipeline
- [@henryzarak/brands](https://github.com/henryzarak/brands) — Brand catalog

## License

MIT — copy what you want, attribution appreciated.
