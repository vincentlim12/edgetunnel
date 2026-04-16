# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**edgetunnel** is a Cloudflare Workers/Pages-based service that converts VLESS proxy configurations into multiple subscription formats (Clash, Singbox, v2rayN, etc.). It operates as a subscription generation and proxy relay service, enabling users to share VLESS proxy configurations across different proxy clients.

### Key Features
- VLESS protocol support with WebSocket tunneling
- Multi-format subscription conversion (Clash, Singbox, Base64, adaptive)
- Configurable proxy IP and SOCKS5 support
- Telegram notifications for subscription access
- Cloudflare API integration for usage tracking
- Fork sync automation with upstream repository

## Repository Structure

The project is intentionally minimal with a single-file worker architecture:

- **`_worker.js`** (1737 lines) - Main Cloudflare Worker entry point containing all application logic
- **`worker.zip`** - Auto-packaged deployment artifact (generated via GitHub Actions)
- **`README.md`** - Deployment instructions and configuration guide (in Chinese)
- **`.github/workflows/`** - CI/CD automation:
  - `package-worker.yml` - Automatically zips `_worker.js` into `worker.zip` on changes
  - `sync.yml` - Daily sync with upstream `cmliu/edgetunnel` repository

## Architecture & Key Concepts

### Single File Design
The entire application is contained in `_worker.js`. This is intentional for Cloudflare Workers deployment simplicity. The file serves both:
1. **HTTP handler** - Responds to subscription requests and configuration generation
2. **WebSocket handler** - Relays VLESS proxy traffic

### Core Request Flows

#### HTTP Subscription Requests
- **Root path (`/`)** - Returns CloudFlare request metadata (for debugging) or redirects to configured URL
- **`/{userID}`** - Generates VLESS subscription with header: `Subscription-Userinfo` containing upload/download/total/expire
- **`/{fakeUserID}`** - Test endpoint with obfuscated UUID for privacy
- **Query parameters** for format selection:
  - `?sub=` - Override subscription converter backend
  - `?clash` - Clash-format subscription
  - `?sb` - Singbox-format subscription
  - `?sub` - Base64 subscription format
  - `?notls` - No-TLS variant

#### WebSocket Tunnel (VLESS over WS)
When upgrade header equals `Upgrade: websocket`, the worker:
1. Creates bidirectional WebSocket connection
2. Parses VLESS protocol header to extract destination address/port
3. Connects to remote server using Cloudflare's native `connect()` API
4. Relays traffic between client and remote server
5. Special handling for UDP port 53 (DNS)

### Configuration via Environment Variables

Environment variables (set in CF Pages/Workers console or `worker.js` defaults):

| Variable | Type | Purpose |
|----------|------|---------|
| `UUID` | string | User's unique identifier (required for subscription generation) |
| `SUB` | string | Custom subscription converter address (overrides built-in ADD* variables) |
| `SUBAPI` | string | Subscription format converter backend (default: SUBAPI.fxxk.dedyn.io) |
| `SUBCONFIG` | URL | ACL4SSR configuration file for clash conversion |
| `PROXYIP` | string | Proxy IP/domain for Cloudflare CDP access (comma/newline separated) |
| `SOCKS5` | string | SOCKS5 proxy address (overrides PROXYIP if set) |
| `ADD` | string | Local TLS domain/IP list |
| `ADDAPI` | URL | API endpoint returning TLS domain/IP list |
| `ADDNOTLS` | string | Local non-TLS domain/IP list |
| `ADDNOTLSAPI` | URL | API endpoint returning non-TLS domain/IP list |
| `ADDCSV` | URL | Speed test results in CSV format |
| `DLS` | number | Minimum speed threshold for address filtering |
| `TGTOKEN` | string | Telegram bot token for access notifications |
| `TGID` | string | Telegram chat ID for receiving notifications |
| `SUBNAME` | string | Custom subscription file name |
| `URL` | URL | Homepage masquerading URL |
| `URL302` | URL | Homepage redirect URL (302) |
| `CFEMAIL` & `CFKEY` | string | Cloudflare account credentials for usage stats |
| `RPROXYIP` | boolean | Force use of subscription backend's proxy IP |

### Key Global State

**Initialization on each request** (in `fetch()` handler):
- `fakeUserID` - MD5-based obfuscated UUID (changes daily, protects actual UUID)
- `fakeHostName` - Obfuscated hostname derived from fake UUID
- `proxyIPs`, `socks5s` - Parsed proxy lists from environment
- `addresses`, `addressesapi`, `addressesnotls`, `addressesnotlsapi` - Domain/IP pools for configuration

## Development Workflow

### Local Development/Testing
- No build system or package.json - the project runs as-is on Cloudflare Workers
- To test locally, use Cloudflare's `wrangler` CLI:
  ```bash
  wrangler dev _worker.js
  ```
- Modify `_worker.js` directly; no compilation step needed

### Deployment

#### Via GitHub + Cloudflare Pages (Recommended)
1. Fork this repository
2. In CF Pages console: **Connect to Git** → select repository
3. Set build environment variable `UUID` (your UUID value)
4. Pages automatically deploys from `main` branch
5. Access subscription at: `https://{pages-url}/{UUID}`

#### Manual Upload to CF Pages
1. Upload `worker.zip` to CF Pages assets
2. Set `UUID` environment variable in Pages console

#### Direct Workers Deployment
1. Copy `_worker.js` content into CF Worker editor
2. Modify line 7 `userID` variable with your UUID
3. Publish and access: `https://{worker-url}/{UUID}`

### CI/CD Automation
- **`package-worker.yml`** runs on any `_worker.js` change:
  - Creates `worker.zip` containing `_worker.js`
  - Auto-commits to repository (requires `GH_TOKEN` secret)
- **`sync.yml`** runs daily:
  - Syncs fork with upstream `cmliu/edgetunnel:main`
  - Fails gracefully if upstream workflow changed

## Making Changes

### Adding Features
- All code lives in `_worker.js`
- New HTTP routes: Add `case` statement in the URL pathname switch (lines 115-187)
- New environment variables: Define in top-level scope, read in `fetch()` handler (lines 53-112)
- WebSocket logic changes: Modify `vlessOverWSHandler()` function (lines 230+)

### Configuration Changes
- Edit defaults in first 45 lines (e.g., default `sub`, `subconverter`, etc.)
- These can be overridden by environment variables at runtime

### Testing Subscription Generation
```
# Get default subscription (uses fakeUserID)
curl https://{worker-url}/{fakeUserID}

# Get real subscription (uses actual userID)
curl https://{worker-url}/{UUID}

# Get Clash-format subscription
curl https://{worker-url}/{UUID}?clash

# Get with custom converter
curl "https://{worker-url}/{UUID}?sub=custom.converter.com"
```

## Important Patterns & Conventions

### Error Handling
- Try-catch wraps the entire `fetch()` handler (lines 53-222)
- Caught errors return `new Response(e.toString())`
- VLESS protocol parsing errors throw synchronously to fail gracefully

### Async Operations
- Config fetching via `getVLESSConfig()` uses async/await
- API calls (CloudFlare account API, Telegram) are async
- WebSocket streams use `.pipeTo()` for backpressure-aware piping

### Security Considerations
- **UUID obfuscation** - Daily-rotating `fakeUserID` protects actual UUID from logs
- **Request headers validation** - User-Agent and IP source checks for subscription delivery
- **SOCKS5 parsing** - Validates and parses user credentials carefully
- **No hardcoded secrets** - Credentials loaded only from environment variables

### Performance Considerations
- Single request handler processes all routing
- Proxy IP selection uses random choice from pre-parsed lists
- DNS queries (UDP port 53) have special handling to avoid timeouts
- Subscription requests cached via Cloudflare's CDN (6-hour Profile-Update-Interval header)

## Debugging & Logs

- Worker logs accessible via CF console or `wrangler tail`
- Key log points:
  - Line 65: `虚假UUID: ${fakeUserID}` - Shows daily obfuscated UUID
  - Line 244: Connection logs in `vlessOverWSHandler` with format `[address:port] info event`
  - Telegram notifications logged on subscription access (line 128)

## Related Projects
- **[WorkerVless2sub](https://github.com/cmliu/WorkerVless2sub)** - Referenced subscription converter backend
- **[ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)** - Clash configuration templates

## Deployment Notes
- This project is forked from and syncs with `cmliu/edgetunnel`
- The upstream sync runs daily via GitHub Actions
- Always test configuration changes in a Pages preview before production
- Cloudflare Workers free tier: 100,000 requests/day; Pages: higher limits
