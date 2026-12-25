# 🎛️ C4DashboardTool (Beta Edition)

A standalone Windows application for monitoring and controlling your **Control4** smart home system via the Director API. Professional Setup installer, browser-based first-run configuration, and a PIN-protected installer console — no manual file editing required.

> **🔐 BETA NOTICE:** Runs freely until **April 4, 2027** (DateGuard). After this date, a per-machine license key is required.

> **🆕 New in v261222:** Setup installer (Inno Setup) · First-run `/setup` wizard (installer creates the PIN) · Protected config store with DPAPI-encrypted credentials · Salted PIN hash with lockout · `/manage` installer console (localhost-only) with two-stage Test Connection and live reconnect · Friendly-name + IP address display · Faster startup.

---

## 📦 What's Included

| Item | Purpose |
|------|---------|
| `C4DashboardTool-v261222-Setup.exe` | The installer (app, embedded UI and public key inside one sealed binary) |
| After install: `C:\Program Files\C4DashboardTool\` | The application |
| After install: `%LOCALAPPDATA%\C4DashboardTool\` | `settings.json`, `credentials.dat` (DPAPI-encrypted), `installer_pin.dat` (salted hash), `dashboard_config.json` (widgets), `status.json` |
| Optional `.env` next to the exe | **License key only** (post-beta). No credentials needed there anymore. |

---

## 🚀 Quick Start

1. **Install:** Run `C4DashboardTool-v261222-Setup.exe`. No credentials are requested during installation.
2. **First launch:** The browser opens and redirects to the **first-run wizard**: create your **Installer PIN** (min. 4 characters) → enter Control4 username/password → controller IP → port (use **🎲 Suggest free port** if unsure) → **Save & Start**.
3. **Use:** The dashboard loads. Hand the URL shown in the installer console (friendly name or IP) to your end users.
4. **Manage:** Start Menu → **Installer Console** (or the ⚙️ gear on the server machine, or `http://127.0.0.1:<port>/manage`).

**Upgrading from v260923:** run the installer; the wizard appears once; your existing widgets are migrated automatically.

---

## ⚙️ Licensing & Beta Status

- Open Beta until **April 4, 2027** — footer shows `v261222 | License valid till Apr 04, 2027`.
- **🛡️ Check License** (Setup Mode) validates on demand; the `.env` is re-read live — paste a key and click, **no restart**. The Access Denied screen has **🔄 Re-check License**.
- **🔑 Request License** copies your Hardware IDs (OS GUID / CPU / MAC) to send to the developer.
- License is **per machine** (2-of-3 hardware match): changing the controller IP or credentials never requires a new key; unlimited instances on one machine.
- Post-beta: paste `LICENSE_KEY="..."` into a `.env` file next to the exe and click 🛡️ Check License.

---

## 🛠️ Installer Console (`/manage`)

Accessible **only from the server itself** (backend-enforced), unlocked with the Installer PIN (30-minute sliding session):

- **Server status:** version, license state, cloud session vs. controller probe, dashboard URLs (friendly name + detected LAN/VPN IPs) with copy buttons.
- **Connection & settings:** change controller IP/credentials with **live reconnect (no restart)**; polling interval; auto-open browser; GUI port.
- **🧪 Test Connection:** two honest stages — Step 1 validates cloud credentials at `apis.control4.com`; Step 2 sends a real Director API request to the controller IP, so a wrong IP can never report false success.
- **🔒 Change PIN**, **⏻ Shutdown**.
- **Port changes** take effect on the **next application start**: Save → Shutdown → launch again (the *Installer Console* shortcut always finds the current port automatically).

---

## 🔒 Security Model

| Layer | Protection |
|-------|------------|
| Credentials | DPAPI-encrypted per Windows user in `%LOCALAPPDATA%\C4DashboardTool\credentials.dat` |
| Installer PIN | Chosen at first run; stored as salted PBKDF2-SHA256 hash; **5 wrong attempts → 5-minute lockout**; guards Shutdown, Setup Mode and `/manage` |
| `/manage` | Localhost-only at the backend; remote requests get 403 |
| Lost PIN | Uninstall + reinstall: credentials and PIN are wiped, **widgets, settings and license survive** |

---

## 🛠️ Using the Dashboard

1. **Enter Setup Mode** (PIN) → **➕ Add Widget** → wizard: type → device(s) → command (📱 From Device / 📚 From Library / ✏️ Custom) → parameters, Filter Patterns, Color Rules → label & room.
2. Widget types: **Button**, **Textbox**, **Combo-Button**, **⚡ MACRO** (parallel rows, serial timeline, delays up to 60 s), **🔍 API Explorer**.
3. **Filter Patterns:** `"name"` · `'Temp: ' & "TEMPERATURE"` · `"name", "song"` · `"name"|||` · `"name" & "song"`.
4. Rooms, tabs, drag & drop (⋮ handle), masonry layout, dynamic color rules, enhanced test modal with copy button.
5. Mobile: setup/shutdown hidden; PIN still protects Desktop-view bypass.

---

## ⚠️ Important Notes

- **One instance per port.** Check with PowerShell:
  ```powershell
  Get-NetTCPConnection -LocalPort 65003 -ErrorAction SilentlyContinue |
    ForEach-Object { $p = Get-Process -Id $_.OwningProcess -EA SilentlyContinue;
      [PSCustomObject]@{Port=$_.LocalPort;State=$_.State;PID=$_.OwningProcess;Name=$p.ProcessName} } | Format-Table
