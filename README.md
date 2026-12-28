# 🎛️ C4DashboardTool (Beta Edition)

A standalone Windows application for monitoring and controlling your **Control4** smart-home system via the Director API. Professional Setup installer, browser-based first-run wizard, and a PIN-protected installer console — **no manual file editing, ever**.

**Version v261222**

> **🔐 BETA NOTICE:** runs freely until **April 4, 2027**. After that, a per-machine license key is required — pasted straight into the GUI (see Licensing). No `.env` file is needed on Windows at any point.

---

## ⬇️ Download & Install

Grab **`C4DashboardTool-v261222-Setup.exe`** from this repo's **Releases** page and run it. No credentials are requested during installation.

| After install | Location |
|---|---|
| Application | `C:\Program Files\C4DashboardTool\` |
| Your settings & secrets | `%LOCALAPPDATA%\C4DashboardTool\` — `settings.json`, `credentials.dat` (DPAPI-encrypted), `installer_pin.dat` (salted hash), `dashboard_config.json` (widgets), `status.json` |

## 🚀 Quick Start

1. **Install** and launch. The browser opens at the **first-run wizard**.
2. **Wizard:** create your **Installer PIN** (min. 4 characters — keep it private) → Control4 username/password → controller IP → port (**🎲 Suggest free port** if unsure) → **Save & Start**.
3. **Use:** the dashboard loads. Hand the URL shown in the Installer Console (friendly name or IP) to your end users.
4. **Manage:** Start Menu → **Installer Console**, or the ⚙️ gear on the server machine, or `http://127.0.0.1:<port>/manage`.

**Upgrading from v260923?** Run the installer; the wizard appears once and your existing widgets are migrated automatically.

---

## 🛠️ Installer Console (`/manage`)

Accessible **only from the server itself**, unlocked with your Installer PIN (30-minute session):

- **Server status** — version, license state, cloud session vs. controller probe.
- **Dashboard addresses** — friendly name + detected LAN/VPN IPs, with copy buttons.
- **Connection & settings** — controller IP/credentials with **live reconnect (no restart)**; polling interval; auto-open browser; GUI port.
- **🧪 Test Connection** — Step 1 validates cloud credentials; Step 2 sends a real Director API request to the controller IP, so a wrong IP can never report false success.
- **🔑 License Key** — paste a key, **Save & Activate**: validated and stored instantly, no restart.
- **🔒 Change PIN** · **⏻ Shutdown**.
- **Port changes take effect on the next application start** (Save → Shutdown → launch again). The *Installer Console* shortcut always finds the current port automatically.

---

## ⚙️ Licensing & Activation

- **Beta:** free until **Apr 04, 2027**. The footer reads `v261222 | Beta period valid till Apr 04, 2027` while no key is stored, and `v261222 | License valid till <date>` once a key is active.
- **Post-beta:** paste your key in `/manage` → **License Key**, or **directly on the "Access Denied" screen**. It is stored in the protected local store and activates immediately — no restart, no `.env`.
- **🔑 Request License** (Setup Mode) copies your Hardware IDs (OS GUID / CPU / MAC) to send to the developer. **🛡️ Check License** re-validates on demand.
- License is **per machine** (2-of-3 hardware match): changing the controller IP or credentials never requires a new key; unlimited instances on one machine.

## 🔒 Security & Recovery

- Credentials are **DPAPI-encrypted** per Windows user; the PIN is a **salted PBKDF2-SHA256 hash** with **5 wrong attempts → 5-minute lockout**.
- `/manage` rejects remote access at the backend — management happens on the server only.
- **Lost PIN?** Uninstall → reinstall: credentials and PIN are wiped (re-enter via the wizard) while **widgets, settings and license survive**.

---

## 🎛️ Using the Dashboard

1. **Enter Setup Mode** (PIN) → **➕ Add Widget**: Button, Textbox, Combo-Button, ⚡ MACRO (parallel rows + serial timeline, delays up to 60 s), or 🔍 API Explorer.
2. Command sources: 📱 From Device / 📚 From Library / ✏️ Custom; parameters, **Filter Patterns** (`"name"`, `'Temp: ' & "TEMPERATURE"`, `"name"|||`, …) and **Dynamic Color Rules**.
3. Rooms & tabs, drag & drop (⋮ handle), masonry layout, full-size Test modal with copy button.
4. **Mobile:** setup/shutdown hidden; PIN still protects Desktop-view bypass. "Add to Home screen" makes it a full-screen app.

## ⚠️ Good to Know

- **One instance per port.** Check: `Get-NetTCPConnection -LocalPort 65003 -State Listen` (PowerShell).
- **Tokens renew automatically** in the background; startup warm-up makes the first page load fast.
- **LAN/VPN access:** phones/tablets open `http://<IP-or-name>:<port>/`.
- **HTTP by design** on LAN/VPN (the browser's "Not secure" badge is normal for local apps). For internet exposure use a reverse proxy or Cloudflare Tunnel — never port-forward directly.

## 🛠️ Troubleshooting

| Issue | Fix |
|-------|-----|
| Redirected to `/setup` unexpectedly | Store missing/wiped (reinstall recovery) — complete the wizard again. |
| "Incorrect PIN" / `LOCKED_OUT (300s)` | Wait out the lockout, or reinstall to reset the PIN (widgets survive). |
| Test Connection: Step 1 ✅ / Step 2 ❌ | Credentials fine; **controller IP wrong or unreachable** — fix the IP. |
| `/manage` 403 from phone/laptop | By design — management is localhost-only. |
| Port changed but dashboard on old port | Expected — port changes apply on next start (Shutdown → launch again). |
| "Access Denied" screen | Beta ended or key invalid — paste your key right on that screen → **Activate**. |
| Widgets show "ERR" | Controller unreachable — verify with Test Connection. |
| Phone can't connect | Same Wi-Fi; allow the app through Windows Firewall (Private). |

## 💻 Requirements
Windows 10/11 (64-bit) · LAN access to the Control4 controller · any modern browser.

## ⚖️ Disclaimer & Credits
Unofficial; not affiliated with, endorsed by, or supported by Control4/Snap One. Inspired by lawtancool's pyControl4; built with FastAPI and SortableJS. Built with AI assistance under human supervision.

## 🐳 Docker alternative
Prefer a NAS/server? See [andebox/c4dashboardtoolexp](https://hub.docker.com/r/andebox/c4dashboardtoolexp) — tag **`1.4-secured`** matches v261222 (configured via environment variables).

## 📄 License
Free for personal and professional use during the Beta (until **Apr 04, 2027**); per-machine licensing afterwards.
