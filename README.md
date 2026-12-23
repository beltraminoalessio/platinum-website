# Platinum+ Optimizer — Website

<p align="center">
  <a href="https://platinum.optimizer.workers.dev"><img src="https://img.shields.io/badge/Website-platinum.optimizer.workers.dev-161616?style=flat-square&labelColor=0c0c0c" alt="Live Website"></a>
  <a href="https://platinum.optimizer.workers.dev"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fplatinum.optimizer.workers.dev%2Fstats%2Fvisits%2Fbadge&style=flat-square&color=161616&labelColor=0c0c0c" alt="Website Visits"></a>
  <a href="https://platinum.optimizer.workers.dev"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fplatinum.optimizer.workers.dev%2Fstats%2Fbadge&style=flat-square&color=161616&labelColor=0c0c0c" alt="Direct and iex Downloads"></a>
  <a href="https://sourceforge.net/projects/platinum-optimizer/"><img src="https://img.shields.io/sourceforge/dt/platinum-optimizer?style=flat-square&logo=sourceforge&logoColor=c4c4c4&label=SourceForge%20Downloads&color=161616&labelColor=0c0c0c" alt="SourceForge Downloads"></a>
  <a href="https://discord.com/invite/rMZPgAJvPF"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FrMZPgAJvPF%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord%20Channel&logo=discord&logoColor=c4c4c4&color=161616&labelColor=0c0c0c&style=flat-square" alt="Discord Channel"></a>
</p>

<p align="center">
  <img src="https://i.ibb.co/Kx2KjRyj/site-1-hero-4k.jpg" alt="Platinum+ Optimizer Website Hero" width="840">
</p>

Official landing page and edge delivery endpoint for **Platinum+ Optimizer v10.0 & Toolbox v2.0**. Built as a zero-framework, fully self-hosted static site deployed on **Cloudflare Workers Static Assets**, paired with a lightweight Worker (`src/worker.js`) that serves `PLATINUM.ps1` and tracks anonymous visit and download counts using a SQLite-backed Durable Object.

---

## Official Links

- **Live Website:** [platinum.optimizer.workers.dev](https://platinum.optimizer.workers.dev)
- **Script Endpoint:** [platinum.optimizer.workers.dev/install](https://platinum.optimizer.workers.dev/install) ([Direct Download](https://platinum.optimizer.workers.dev/install?download=1))
- **Optimizer Repo:** [github.com/beltraminoalessio/platinum-optimizer](https://github.com/beltraminoalessio/platinum-optimizer)
- **SourceForge Mirror:** [Platinum+ Optimizer](https://sourceforge.net/projects/platinum-optimizer/)
- **Community & Support:** [Discord](https://discord.com/invite/rMZPgAJvPF) | [Telegram Group](https://t.me/+ZFaJNGzQDQ0wYjY0)
- **Email:** [platinumoptimizerhelp@gmail.com](mailto:platinumoptimizerhelp@gmail.com)
- **Donations:** [PayPal](https://paypal.me/PlatinumOptimizer) | Ko-fi ([Aledect](https://ko-fi.com/aledect) · [STEFANO83223](https://ko-fi.com/stefano_rtx_4060_laptop))
- **YouTube:** [Aledect](https://www.youtube.com/@aledect) · [STEFANO83223](https://www.youtube.com/@STEFANO_MOR_MUSIC4452)
- **Authors:** [@Aledect](https://t.me/Aledect) (Web Developer) · [@STEFANO83223](https://t.me/STEFANO83223) (Owner & Tweak Dev)

---

## Screenshots

### Overview Bento Grid
<p align="center">
  <img src="https://i.ibb.co/vvVSZV35/site-2-overview-4k.png" alt="Platinum+ Optimizer Website Overview Bento Grid" width="840">
</p>

### One-Command Installation Panel
<p align="center">
  <img src="https://i.ibb.co/k2kSrm2Y/site-3-installation-4k.png" alt="Platinum+ Optimizer Website Installation Section" width="840">
</p>

### Verified Safety & Integrity Report
<p align="center">
  <img src="https://i.ibb.co/Lh9PtKjM/site-4-security-4k.png" alt="Platinum+ Optimizer Website Security Report" width="840">
</p>

### Interactive 5-Step Showcase
<p align="center">
  <img src="https://i.ibb.co/dstqg6qy/site-5-preview-4k.jpg" alt="Platinum+ Optimizer Website Showcase Preview" width="840">
</p>

---

## Architecture & Features

- **Zero external requests on initial load:** `Inter` variable fonts (`fonts/inter-*.woff2`), compiled Tailwind CSS (`tailwind.min.css`), custom styles (`style.css`), inline SVG icons, and `GSAP` + `ScrollTrigger` (`vendor/gsap/`) are all self-hosted.
- **Visual engine:** Custom WebGL background shader (`#webgl` canvas) paired with a radial CSS grid mask and scroll-driven GSAP animations.
- **106-language switcher:** Italian and English are translated 100% locally via `data-i18n` dictionaries inside `script.js`. All other languages load Google Translate on demand only after explicit consent via a Garante-compliant equal-button dialog (`#modal-translate-consent`), managed anytime through `#modal-cookie-prefs`.
- **Interactive installer & hash verification:** Copy-to-clipboard command panel (`irm platinum.optimizer.workers.dev/install | iex`), one-click MD5/SHA-256 copy rows, and a 5-step sticky scroll showcase (`#preview`).
- **Complete legal pages:** Dedicated `privacy-policy.html`, `cookie-policy.html`, and `disclaimer.html` pages (plus inline modal previews on the homepage).
- **Hardened HTTP headers (`_headers`):** HSTS preload, strict CSP (`default-src 'self'`, `frame-ancestors 'none'`, `object-src 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Permissions-Policy`.

---

## Edge Worker Endpoints (`src/worker.js`)

| Route | Method | Behavior | Cache |
|---|---|---|---|
| `/` and `/index.html` | `GET` / `HEAD` | Serves homepage via `env.ASSETS` and increments the anonymous `visits` counter on browser document navigations (skips `HEAD` and prefetch) | Asset default |
| `/install`, `/install/`, `/platinum.ps1` | `GET` / `HEAD` | Streams `PLATINUM.ps1` inline (`irm ... \| iex`), strips UTF-8 BOM for PowerShell 5.1 `iex` compatibility, enforces `301` HTTPS redirect, increments `inline` counter | `max-age=0, must-revalidate` |
| `/install?download=1` | `GET` / `HEAD` | Serves exact original `PLATINUM.ps1` bytes as an attachment (`Content-Disposition: attachment`) matching the published SHA-256 & VirusTotal report, increments `download` counter | `max-age=0, must-revalidate` |
| `/stats` | `GET` / `HEAD` | Returns `{ total, inline, download, visits }` JSON (CORS `*`) | `public, max-age=60` |
| `/stats/badge` | `GET` / `HEAD` | Returns Shields.io v1 endpoint JSON for `Direct / iex` downloads | `public, max-age=300` |
| `/stats/visits/badge` | `GET` / `HEAD` | Returns Shields.io v1 endpoint JSON for `Website Visits` | `public, max-age=300` |

> [!NOTE]
> Counters live in a SQLite-backed Cloudflare **Durable Object** (`DownloadCounter`, free tier) and store strictly three anonymous integers (`inline`, `download`, `visits`) — zero IP addresses, zero cookies, and zero personal data.

---

## Project Structure

```text
.
├── index.html            # Main landing page
├── privacy-policy.html   # GDPR Privacy Policy (IT / EN)
├── cookie-policy.html    # Cookie & Storage Policy (IT / EN)
├── disclaimer.html       # Legal Disclaimer (IT / EN)
├── style.css             # Custom layout, glassmorphism & modal styles
├── tailwind.min.css      # Compiled Tailwind CSS utilities
├── script.js             # WebGL shader, GSAP, i18n, modals & showcase logic
├── legal-page.js         # Language toggle & consent handling for legal pages
├── platinum.ps1          # Unified Platinum+ Optimizer v10.0 & Toolbox v2.0 script
├── _headers              # Cloudflare security headers (CSP, HSTS, etc.)
├── .assetsignore         # Excludes config/source files from public static assets
├── wrangler.jsonc        # Cloudflare Workers & Durable Object configuration
├── src/
│   └── worker.js         # /install delivery, BOM stripper & DownloadCounter DO
├── fonts/                # Self-hosted Inter woff2 fonts
├── vendor/gsap/          # Self-hosted GSAP + ScrollTrigger
└── image/                # Logo, favicon, VirusTotal scan & TUI previews
```

---

## Local Development & Deployment

Preview the static site locally:

```bash
python -m http.server 4173 --bind 127.0.0.1
```

Test the Worker and Durable Object locally with Wrangler:

```bash
npx wrangler dev
```

Deploy to Cloudflare Workers:

```bash
npx wrangler deploy
```

> [!TIP]
> After deploying, test `/stats`, `/stats/badge`, and `/stats/visits/badge` in your browser before adding the live Shields.io endpoint badges to this README.

---

## Hosted Script Verification (`PLATINUM.ps1` — December 23, 2026)

<p align="center">
  <a href="https://www.virustotal.com/gui/file/545178ae169e21edfcb5d14c9b81bfec151126aa248fd67da3cd758ae08706fa" target="_blank">
    <img src="https://platinum.optimizer.workers.dev/image/virustotal.png?v=20261223b" alt="VirusTotal Scan Report for PLATINUM.ps1" width="760">
  </a>
</p>

- **Release:** Platinum+ Optimizer v10.0 & Toolbox v2.0 (Hardware & OS-Adaptive update — 51 Toolbox modules, dedicated Fix Network/Ethernet/Code 56, BSOD/Black-Screen/Start-Menu/Lite-ISO fixes)
- **VirusTotal:** **2 / 62** heuristic detections (~2.01 MB) — [View Full Scan Report](https://www.virustotal.com/gui/file/545178ae169e21edfcb5d14c9b81bfec151126aa248fd67da3cd758ae08706fa)
- **MD5:** `f77d9980f71413f89b9132222a717d58`
- **SHA-1:** `f0e2c1ddce0d53a2b153dd6c10df0ce0379e12f1`
- **SHA-256:** `545178ae169e21edfcb5d14c9b81bfec151126aa248fd67da3cd758ae08706fa`

---

## Disclaimer

- Website and script are provided "as is", without any warranty.
- Windows is a registered trademark of Microsoft Corporation. Platinum+ Optimizer is an independent, non-commercial open-source project and is not affiliated with Microsoft.
