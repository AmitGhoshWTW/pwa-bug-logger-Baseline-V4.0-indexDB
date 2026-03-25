# BLT — Bug Logging Tool

> Enterprise Progressive Web Application for standardised bug reporting with offline-first capability, cross-browser sync, and zero-friction JIRA integration.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [BLT Agent](#blt-agent)
- [Authentication & RBAC](#authentication--rbac)
- [Sync Engine](#sync-engine)
- [PWA Version Update System](#pwa-version-update-system)
- [JIRA Integration](#jira-integration)
- [Deployment](#deployment)
- [Environment Variables](#environment-variables)
- [Scripts Reference](#scripts-reference)
- [Troubleshooting](#troubleshooting)

---

## Overview

BLT is an offline-first Progressive Web Application targeting 5,000+ enterprise users. It enables standardised bug reporting with screenshot capture, log file collection, and direct JIRA export — all working seamlessly without a network connection.

**Key capabilities:**

- Works fully offline — reports, screenshots, and log files persist locally via IndexedDB
- Cross-browser sync on the same workstation — Chrome and Edge share data via the BLT Agent
- Azure AD SSO with four RBAC roles
- One-click JIRA export with attachments
- Electron desktop app support
- Robust PWA version update system with auto cache busting

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  User Workstation (VPN)              │
│                                                      │
│  ┌──────────────┐        ┌──────────────────────┐   │
│  │  Chrome PWA  │◄──────►│                      │   │
│  └──────────────┘  sync  │    BLT Agent         │   │
│                   10s    │    .NET 9             │   │
│  ┌──────────────┐        │    Windows Service    │   │
│  │   Edge PWA   │◄──────►│    localhost:42080    │   │
│  └──────────────┘        │    SQLite sync.db     │   │
│                          └──────────┬───────────┘   │
└─────────────────────────────────────┼───────────────┘
                                      │ HTTPS (VPN)
              ┌───────────────────────▼───────────────┐
              │           Azure (Corporate VPN)        │
              │                                        │
              │  ┌─────────────┐  ┌─────────────────┐ │
              │  │  React PWA  │  │  BLT JIRA Svc   │ │
              │  │  App Svc    │  │  .NET 10         │ │
              │  │  (static)   │  │  App Service     │ │
              │  └─────────────┘  └────────┬────────┘ │
              │                            │           │
              │  ┌─────────────┐           │           │
              │  │  Azure AD   │           │           │
              │  │  SSO / MSAL │      JIRA Cloud       │
              │  └─────────────┘           │           │
              └────────────────────────────┴───────────┘
```

**Data flow:**

- React PWA ↔ Dexie.js (IndexedDB) — offline-first local storage
- Dexie.js ↔ BLT Agent SQLite — cross-browser delta sync every 10 seconds
- BLT Agent → BLT JIRA Service → JIRA Cloud — report export with attachments
- No JIRA credentials stored on workstations

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 5, Tailwind CSS |
| Offline storage | Dexie.js (IndexedDB) |
| Auth | Azure AD, MSAL React 3.x |
| Desktop | Electron |
| Agent | .NET 9, ASP.NET Core, EF Core, SQLite |
| JIRA Service | .NET Core 10, Azure App Service |
| Hosting | Azure App Service (Linux/Windows) |
| Identity | Azure AD, OAuth 2.0 |

---

## Project Structure

```
blt-pwa/
├── public/
│   ├── sw.js                  # Service Worker — cache strategy + update detection
│   ├── version.json           # Build manifest — version, buildId, forceReload flag
│   ├── manifest.json          # PWA manifest
│   └── icons/                 # App icons
│
├── scripts/
│   └── generate-version.cjs   # Auto-increments version + writes version.json
│
├── src/
│   ├── components/
│   │   ├── UpdateNotification.jsx   # Update banner with forceReload countdown
│   │   ├── ReporterForm.jsx         # Bug report form with dynamic templates
│   │   ├── QueueView.jsx            # Report queue with RBAC visibility
│   │   ├── ScreenshotManager.jsx    # Screenshot capture + annotation
│   │   ├── SyncIndicator.jsx        # Live sync status badge
│   │   └── ...
│   │
│   ├── services/
│   │   ├── versionManager.js    # version.json polling, forceReload, applyUpdate
│   │   ├── updateManager.js     # Service Worker lifecycle management
│   │   ├── syncManager.js       # Push/pull delta sync to BLT Agent
│   │   ├── backendClient.js     # Log collection via BLT Agent (port 42080)
│   │   ├── pouchdbService.js    # Dexie.js database layer
│   │   └── jiraService.js       # JIRA export via centralised service
│   │
│   ├── hooks/
│   │   ├── useAuth.js           # Azure AD auth state
│   │   └── useSyncStatus.js     # Live sync status hook
│   │
│   ├── contexts/
│   │   └── AuthContext.jsx      # MSAL provider + role extraction
│   │
│   ├── config/
│   │   └── authConfig.js        # MSAL configuration
│   │
│   ├── App.jsx                  # Root component + RBAC gate
│   └── main.jsx                 # App initialisation + SW registration
│
├── electron/
│   ├── main.cjs                 # Electron main process
│   └── preload.cjs              # Preload script
│
├── jira-sync/                   # BLT JIRA Service (Node.js, to be rewritten .NET 10)
├── vite.config.js               # Build config + SW injection plugin
├── package.json                 # Dependencies + build scripts
└── Install-BLTAgent.ps1         # BLT Agent installer (PowerShell, run as Admin)
```

---

## Getting Started

### Prerequisites

- Node.js 20 LTS
- .NET 9 SDK (for BLT Agent)
- Windows 10/11 workstation (for Agent install)
- Azure AD tenant with app registration

### Install dependencies

```bash
npm install
```

### Run in development

```bash
npm run dev
# Opens at http://localhost:5173
```

### Build for production

```bash
npm run build
# Auto-increments patch version in package.json
# Injects cache key into sw.js
# Generates dist/version.json with buildId + deployedAt
```

### Preview production build locally

```bash
npx serve dist -l 3000
# Must use 'dist' explicitly — never serve project root
```

---

## BLT Agent

The BLT Agent is a .NET 9 Windows Service running on `localhost:42080`. It provides:

- Cross-browser sync (Chrome + Edge on the same workstation share data)
- Log file collection from configured workstation paths
- Screen capture relay
- Bearer token authentication on all sync endpoints

### Install

```powershell
# Run as Administrator from BLT.Agent-v2 folder
.\Install-BLTAgent.ps1
```

The installer:
1. Scaffolds a clean .NET 9 project at `C:\BLTBuild\`
2. Patches `.csproj` for self-contained `win-x64` publish (no runtime dependency)
3. Builds and publishes
4. Installs as Windows Service with `LocalSystem` account
5. Grants HTTP port ACL for `localhost:42080`
6. Creates `C:\ProgramData\BLT\` with correct permissions
7. Starts the service and verifies via `/health`

### Uninstall

```powershell
.\Install-BLTAgent.ps1 -Uninstall
```

### Data location

```
C:\ProgramData\BLT\
  └── sync.db          # SQLite — all sync records, browser registry, changelog
```

### Key endpoints

| Endpoint | Auth | Description |
|---|---|---|
| `GET /health` | None | Liveness check |
| `GET /api/token` | localhost only | Fetch Bearer token |
| `POST /api/sync/register` | Bearer | Register browser with agent |
| `POST /api/sync/push` | Bearer | Push records from browser to agent |
| `POST /api/sync/pull` | Bearer | Pull new records since last seq |
| `GET /api/sync/browsers` | Bearer | List registered browsers |
| `GET /api/sync/changelog` | Bearer | Audit log of all sync activity |
| `GET /api/log-paths` | Bearer | List watched log directories |
| `GET /api/collect-logs` | Bearer | Trigger immediate log collection |

### Monitor live sync activity

```powershell
$token = (Invoke-RestMethod http://localhost:42080/api/token).token
$lastSeen = 0
while ($true) {
    $log = Invoke-RestMethod "http://localhost:42080/api/sync/changelog?since=$lastSeen&limit=10" `
           -Headers @{ Authorization = "Bearer $token" }
    if ($log.rows.Count -gt 0) {
        $log.rows | ForEach-Object {
            Write-Host "[$($_.timestamp)] $($_.operation.ToUpper().PadRight(8)) browser=$($_.browserId)"
        }
        $lastSeen = ($log.rows | Measure-Object seq -Maximum).Maximum
    }
    Start-Sleep -Seconds 3
}
```

---

## Authentication & RBAC

BLT uses Azure AD SSO via MSAL. Four roles control feature visibility:

| Role | Permissions |
|---|---|
| `User` | Create reports, view own reports |
| `PowerUser` | + Export to JIRA, delete own reports |
| `ITSupport` | + View all users' reports |
| `Admin` | + Manage templates, clear data, full access |

Configure in `src/config/authConfig.js`:

```javascript
export const msalConfig = {
  auth: {
    clientId:    'YOUR_CLIENT_ID',
    authority:   'https://login.microsoftonline.com/YOUR_TENANT_ID',
    redirectUri: window.location.origin
  }
};
```

### Disable auth for local testing

Replace `AuthContext.jsx` with a mock user — see `DISABLE_AUTH_FOR_TESTING.md`.

---

## Sync Engine

The sync engine (`syncManager.js`) implements a custom delta push/pull protocol between the PWA and BLT Agent. It is **not** PouchDB/CouchDB sync — it is a lightweight JSON protocol over HTTP.

### How it works

```
PWA (Dexie.js IndexedDB)
      ↓ POST /api/sync/push  { browserId, records[] }
BLT Agent (SQLite sync.db)
      ↑ POST /api/sync/pull  { browserId, sinceSeq }
```

- Push: sends pending local records (reports, screenshots, log files) to agent
- Pull: fetches all records with `seq > sinceSeq` — delta only, never full sync
- Conflict resolution: Last-Write-Wins based on `updatedAt` timestamp
- Interval: every 10 seconds, with exponential backoff on failure (5s → 60s)
- Max failures: 5 consecutive failures triggers a 2-minute pause

### Token authentication

The agent generates a random token on startup. The PWA fetches it from `/api/token` (localhost-only endpoint) and caches it in memory. On any 401 response the token is cleared and re-fetched automatically — handles agent restarts transparently.

---

## PWA Version Update System

BLT implements a six-layer cache busting strategy ensuring no workstation silently runs a stale version.

### How a version update flows

```
1. Developer runs: npm run build
      ↓
2. generate-version.cjs auto-bumps patch version in package.json
   1.0.4 → 1.0.5 (no manual edit required)
      ↓
3. vite.config.js plugin:
   - Injects blt-cache-1.0.5-{timestamp} into dist/sw.js
   - Generates dist/version.json with version, buildId, deployedAt
      ↓
4. CI/CD deploys dist/ to Azure App Service
   web.config / staticwebapp.config.json ensures:
   - index.html, sw.js, version.json → Cache-Control: no-store
   - /assets/* → Cache-Control: immutable, max-age=31536000
      ↓
5. User's browser detects update via two parallel paths:
   Path A — updateManager polls sw.js every 5 min (SW byte change)
   Path B — versionManager polls version.json every 5 min (buildId mismatch)
      ↓
6. Update banner appears → user clicks "Update Now"
   OR forceReload: true → 30-second countdown → auto reload
      ↓
7. SW unregistered + all caches cleared + window.location.reload()
   Fresh load → new SW registered → new blt-cache-1.0.5-xxx created
```

### Force-reload all 5,000 sessions (ops)

No redeployment needed. Edit `dist/version.json` on App Service:

```json
{
  "forceReload": true
}
```

All active sessions auto-reload within 5 minutes.

### Build commands

| Command | Effect |
|---|---|
| `npm run build` | Patch bump: `1.0.4 → 1.0.5` |
| `npm run build:minor` | Minor bump: `1.0.5 → 1.1.0` |
| `npm run build:major` | Major bump: `1.1.0 → 2.0.0` |
| `npm run build:force` | Patch bump + `forceReload: true` |

### Debug in browser console

```javascript
// Check current version state
window.__BLT_DEBUG__.versionManager.getCurrentVersion()
window.__BLT_DEBUG__.versionManager.getLatestVersion()
window.__BLT_DEBUG__.versionManager.isUpdateAvailable()

// Force check right now
await window.__BLT_DEBUG__.checkForUpdates()

// Force update (clears SW + caches + reloads)
await window.__BLT_DEBUG__.forceUpdate()

// Check cache status
await window.__BLT_DEBUG__.getCacheStatus()
```

---

## JIRA Integration

JIRA credentials are stored centrally in the BLT JIRA Service (Azure App Service). No JIRA credentials touch user workstations.

### Export flow

```
User selects report → clicks "Export to JIRA"
      ↓
BLT Agent packages report + screenshots + log files
      ↓
POST https://<jira-service>/api/export
  Authorization: Bearer <Azure AD token>
  Body: { report, attachments[] }
      ↓
BLT JIRA Service → JIRA Cloud REST API
  Creates ticket + uploads attachments
      ↓
Returns JIRA issue key → displayed in PWA
```

---

## Deployment

### Azure App Service (React PWA)

**Linux App Service with Node.js:**

```javascript
// server.js — Express static server
const express = require('express');
const path    = require('path');
const app     = express();

const NO_CACHE = ['/', '/index.html', '/sw.js', '/version.json', '/manifest.json'];

app.use((req, res, next) => {
  if (NO_CACHE.some(p => req.path === p)) {
    res.setHeader('Cache-Control', 'no-store, no-cache, must-revalidate');
  } else if (req.path.startsWith('/assets/')) {
    res.setHeader('Cache-Control', 'public, max-age=31536000, immutable');
  }
  next();
});

app.use(express.static(path.join(__dirname, 'dist')));
app.get('*', (req, res) =>
  res.sendFile(path.join(__dirname, 'dist', 'index.html'))
);

app.listen(process.env.PORT || 3000);
```

**Azure Static Web Apps — use `staticwebapp.config.json`:**

```json
{
  "routes": [
    { "route": "/index.html",  "headers": { "Cache-Control": "no-store" } },
    { "route": "/sw.js",       "headers": { "Cache-Control": "no-store" } },
    { "route": "/version.json","headers": { "Cache-Control": "no-store" } },
    { "route": "/assets/*",    "headers": { "Cache-Control": "public, max-age=31536000, immutable" } },
    { "route": "/*",           "rewrite": "/index.html" }
  ]
}
```

**Windows App Service + IIS — use `public/web.config`** (already included in repo).

### Azure DevOps Pipeline

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: '20.x'

  - script: npm ci
    displayName: 'Install dependencies'

  - script: node scripts/generate-version.cjs --notes "$(Build.SourceVersionMessage)"
    displayName: 'Auto-bump version'

  - script: npm run build
    displayName: 'Build PWA'
    env:
      NODE_ENV: production

  - script: |
      git config user.email "devops@company.com"
      git config user.name "Azure DevOps"
      git add package.json public/version.json
      git diff --staged --quiet || git commit -m "chore: auto-bump to $(node -p "require('./package.json').version")"
      git push
    displayName: 'Commit version bump'

  - task: AzureWebApp@1
    inputs:
      azureSubscription: '<service-connection>'
      appName: '<app-service-name>'
      package: 'dist/'
```

---

## Environment Variables

Create `.env.local` in the project root:

```env
# Azure AD
VITE_AAD_CLIENT_ID=your-client-id
VITE_AAD_TENANT_ID=your-tenant-id

# BLT JIRA Service
VITE_JIRA_SERVICE_URL=https://your-jira-service.azurewebsites.net

# Remote sync (leave blank — agent handles sync on localhost:42080)
VITE_COUCHDB_URL=
```

---

## Scripts Reference

| Script | Description |
|---|---|
| `npm run dev` | Start Vite dev server on port 5173 |
| `npm run build` | Production build with auto patch bump |
| `npm run build:minor` | Production build with minor version bump |
| `npm run build:major` | Production build with major version bump |
| `npm run build:force` | Production build + forceReload flag set |
| `npm run preview` | Preview production build |
| `npm run electron` | Launch Electron desktop app |
| `npm run electron:dev` | Dev mode with Electron + Vite HMR |
| `npm run electron:build` | Build Electron installer |

---

## Troubleshooting

### BLT Agent service fails to start

```powershell
# Check the real error
Get-EventLog -LogName Application -Source ".NET Runtime" -Newest 5 | Format-List Message

# Most common fix — ensure self-contained publish
# Re-run: .\Install-BLTAgent.ps1
```

Common causes:
- **Framework-dependent publish** — installer now builds self-contained `win-x64` automatically
- **Port ACL missing** — installer runs `netsh http add urlacl url=http://+:42080/`
- **Working directory** — agent sets working dir to exe location on startup

### PWA shows stale version after deployment

```javascript
// Force full reset in browser console
const regs = await navigator.serviceWorker.getRegistrations();
await Promise.all(regs.map(r => r.unregister()));
const keys = await caches.keys();
await Promise.all(keys.map(k => caches.delete(k)));
location.reload();
```

### Sync returns 401 Unauthorized

The agent token rotated (service restarted). The sync engine auto-retries once — if still failing:

```javascript
// Verify token endpoint is reachable
const r = await fetch('http://localhost:42080/api/token');
console.log(await r.json());
```

### `__SW_CACHE_VERSION__` still showing in Cache Storage

The `serve` command is pointing at the project root instead of `dist/`:

```bash
# Wrong
npx serve -l 3000

# Correct
npx serve dist -l 3000
```

Also verify `vite.config.js` uses `replaceAll` not `replace`:

```javascript
swContent = swContent.replaceAll('__SW_CACHE_VERSION__', CACHE_KEY);
```

### CORS errors from localhost:3001

`backendClient.js` has been redirected to BLT Agent on `localhost:42080`. Ensure you are using the updated `backendClient.js` and rebuild.