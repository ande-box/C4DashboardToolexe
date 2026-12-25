# 🎛️ C4DashboardTool (Beta Edition) — v261222

A standalone Windows application for monitoring and controlling your **Control4** smart-home system via the Director API. Professional Setup installer, browser-based first-run wizard, and a PIN-protected installer console — no manual file editing, ever.

> **🔐 BETA NOTICE:** runs freely until **April 4, 2027**. After that, a per-machine license key is required (pasted in the GUI — see Licensing).

---

## 📦 What's Included

| Item | Purpose |
|------|---------|
| `C4DashboardTool-v261222-Setup.exe` | The installer (app + embedded UI + public key in one sealed binary) |
| `C:\Program Files\C4DashboardTool\` | The installed application |
| `%LOCALAPPDATA%\C4DashboardTool\` | `settings.json`, `credentials.dat` (DPAPI-encrypted), `installer_pin.dat` (salted hash), `dashboard_config.json` (your widgets), `status.json` |

No `.env` file is needed on Windows. Everything is configured in the browser.

---

## 🚀 Quick Start

1. Run the Setup installer (no credentials asked during installation).
2. First launch opens the browser at the **first-run wizard**: create your **Installer PIN** (min. 4 chars, keep it private) → Control4 username/password → controller IP → port (**🎲 Suggest free port** if unsure) → **Save & Start**.
3. The dashboard loads. Hand the URL shown in the Installer Console (friendly name or IP) to your end users.
4. Manage everything later via **Start Menu → Installer Console** (or the ⚙️ gear on the server machine, or `http://127.0.0.1:<port>/manage`).

---

## 🛠️ Installer Console (`/manage`)

Localhost-only, unlocked with your Installer PIN (30-minute session):

- **Server status:** version, license state, cloud session vs. controller probe.
- **Dashboard addresses:** friendly name + detected LAN/VPN IPs, with copy buttons — give these to the customer.
- **Connection & settings:** change controller IP/credentials with **live reconnect (no restart)**; polling interval; auto-open browser; GUI port.
- **🧪 Test Connection:** Step 1 validates cloud credentials; Step 2 sends a real request to the controller IP — a wrong IP can never report false success.
- **🔑 License Key:** paste a key and click **Save & Activate** — validated and stored instantly, no restart.
- **🔒 Change PIN** and **⏻ Shutdown**.
- **Port changes** take effect on the **next application start**: Save → Shutdown → launch again. The *Installer Console* shortcut always finds the current port automatically.

---

## ⚙️ Licensing

- **Beta:** free until **Apr 04, 2027** — footer shows `v261222 | License valid till Apr 04, 2027`.
- **Post-beta:** paste your key in `/manage` → **License Key**, or **directly on the "Access Denied" screen**. The key is bound to this machine's hardware (OS GUID / CPU / MAC, 2-of-3), stored in the protected local store, and activates immediately — **no restart, no `.env` file**.
- **🔑 Request License** (Setup Mode) copies your Hardware IDs to send to the developer. **🛡️ Check License** re-validates on demand.
- License is **per machine**: changing controller IP/credentials never requires a new key; unlimited instances on one machine.

---

## 🔒 Security & Recovery

- Credentials are **DPAPI-encrypted** per Windows user; the PIN is stored as a **salted PBKDF2-SHA256 hash** with **5-attempt lockout (5 min)**.
- **Lost PIN?** Uninstall → reinstall: credentials and PIN are wiped (re-enter via the wizard), while **widgets, settings and license survive**.
- `/manage` rejects remote access at the backend — management happens on the server only.

---

## ⚠️ Important Notes

- **One instance per port.** Check occupancy: `Get-NetTCPConnection -LocalPort 65003 -State Listen` (PowerShell).
- **Tokens renew automatically** in the background; startup warm-up makes the first page load fast.
- **LAN/VPN access:** phones/tablets open `http://<IP-or-name>:<port>/` ("Add to Home screen" works). Setup/Shutdown are hidden on mobile and PIN-gated in Desktop view.
- **HTTP by design** on LAN/VPN (the browser's "Not secure" badge is normal for local apps). For internet exposure use a reverse proxy or Cloudflare Tunnel — never port-forward directly.

---

## 🛠️ Troubleshooting

| Issue | Fix |
|-------|-----|
| Redirected to `/setup` unexpectedly | Store missing/wiped (reinstall recovery) — complete the wizard again. |
| "Incorrect PIN" / `LOCKED_OUT (300s)` | Wait out the lockout, or reinstall to reset the PIN (widgets survive). |
| Test Connection: Step 1 ✅ / Step 2 ❌ | Credentials fine, **controller IP wrong or unreachable** — fix the IP. |
| `/manage` 403 from phone/laptop | By design — management is localhost-only. |
| Port changed but dashboard on old port | Expected: port changes apply on next start (Shutdown → launch again). |
| "Access Denied" screen | Beta ended or key invalid — paste your key right on that screen and click **Activate**. |
| Widgets show "ERR" | Controller unreachable — verify with Test Connection. |
| Cannot connect from phone | Same Wi-Fi; allow the app through Windows Firewall (Private). |

---

## 💻 Requirements

Windows 10/11 (64-bit) · LAN access to the Control4 controller · any modern browser.

---

## ⚖️ Disclaimer & Credits

Unofficial; not affiliated with Control4/Snap One. Inspired by lawtancool's pyControl4. Built with AI assistance under human supervision.

💡 **Docker alternative:** [andebox/c4dashboardtoolexp](https://hub.docker.com/r/andebox/c4dashboardtoolexp) (tag `1.4-secured` = v261222; configured via environment variables).

## 📄 License

Free during Beta (until Apr 04, 2027); per-machine licensing afterwards.
