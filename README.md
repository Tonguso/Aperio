<p align="center">
  <img src="assets/aperio-128.png" alt="Aperio icon" width="88" height="88">
</p>

<h1 align="center">Aperio</h1>

<p align="center">
  <strong>Clean article reading, ad &amp; promo cleanup, and zero-flash cookie-banner dismissal for Chromium browsers.</strong>
</p>

<p align="center">
  <a href="https://github.com/Tonguso/Aperio/releases/download/v3.1.3/aperio-3.1.3.zip"><strong>Download ZIP (v3.1.3)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Tonguso/Aperio/releases/download/v3.1.3/aperio-3.1.3.crx">Download Signed CRX</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Tonguso/Aperio/releases/latest">Release Notes</a>
</p>

---

## What Aperio Does

*Aperio* (Latin: "to open, uncover") is a Manifest V3 extension for **Microsoft Edge, Google Chrome, Brave, and mobile Chromium browsers (such as Quetta)**. It focuses on three things:

1. **Readable articles across 29 publications (+ any Substack)** — Restores gated articles inline on the original publisher URL whenever an eligible native copy, verified syndicated public copy, or identity-checked public archive is available. Every fallback checks article identity before rendering so unrelated or incomplete snapshots are never injected. Includes embedded Financial Times video playback and clean reading typography.
2. **Sitewide cookie & consent auto-dismissal (new in v3.0.0)** — Runs statically at `document_start` across all HTTP/HTTPS sites and subframes (no MV3 service-worker cold-start race). Pre-hides ~30 major Consent Management Platforms at zero opacity to eliminate popup flicker, pierces open and closed Shadow DOM as well as cross-origin CMP iframes, prefers **Reject All / Essential Only** (including silent 2-step *Manage → Save* flows, with an *Accept / Dismiss* fallback on accept-only bars), unlocks page scroll traps, and uses a guarded heuristic for custom banners without touching logins or forms.
3. **Ad & subscription-clutter collapse** — Removes reserved ad wrappers, sticky subscription ribbons, and promo overlays at `document_start` without leaving blank vertical gaps or hiding real editorial content.

Open the **Aperio** toolbar popup on any supported site to inspect live per-tab recovery diagnostics and full site coverage.

---

## Supported Publications (29 Sites + Substack Wildcard)

Article recovery availability varies by publisher and individual article. Aperio tries methods in order (stopping as soon as a verified copy is found): **Request handling → Native page content / Publisher source → Syndicated public copy → Identity-checked public archive fallback**.

### Financial & Markets

| Publication | Domain | Recovery & Cleanup |
| :--- | :--- | :--- |
| **Barron's** | `barrons.com` | Native content, syndicated public copy, archive fallback, ad collapse |
| **Bloomberg** | `bloomberg.com` | Request handling, native content, archive fallback, leaderboard/box ad collapse |
| **Business Insider** | `businessinsider.com` | Request handling, native content, archive fallback, ad collapse |
| **Financial Times** | `ft.com` | Native content, publisher source, archive fallback, embedded FT video, Georgia reading typography |
| **Harvard Business Review** | `hbr.org` | Native content, archive fallback, subscription banner & modal cleanup |
| **Investors' Chronicle** | `investorschronicle.co.uk` | Publisher source, archive fallback |
| **MarketWatch** | `marketwatch.com` | Request handling, native content, syndicated public copy, archive fallback |
| **Seeking Alpha** | `seekingalpha.com` | Archive fallback (`/article/*` and `/news/*`) |
| **The Wall Street Journal** | `wsj.com` | Request handling, syndicated public copy, archive fallback, ad collapse |
| **ZeroHedge** | `zerohedge.com` | Archive fallback |

### Global News & Policy

| Publication | Domain | Recovery & Cleanup |
| :--- | :--- | :--- |
| **Axios** | `axios.com` | Request handling, native content, archive fallback, ad collapse |
| **Foreign Affairs** | `foreignaffairs.com` | Native content, archive fallback, ad & newsletter overlay cleanup |
| **Foreign Policy** | `foreignpolicy.com` | Request handling, native content, archive fallback |
| **Nikkei Asia** | `asia.nikkei.com` | Native content, archive fallback, sticky ribbon cleanup |
| **Reuters** | `reuters.com` | Request handling, ad-label collapse |
| **Semafor** | `semafor.com` | Native content, archive fallback |
| **South China Morning Post** | `scmp.com` | Native content, archive fallback |
| **The Economist** | `economist.com` | Archive fallback |
| **The New York Times** | `nytimes.com` | Request handling, native content, syndicated public copy, archive fallback, ad collapse |
| **The Washington Post** | `washingtonpost.com` | Request handling, archive fallback, ad collapse |

### Technology & Culture

| Publication | Domain | Recovery & Cleanup |
| :--- | :--- | :--- |
| **MIT Technology Review** | `technologyreview.com` | Request handling, native content, archive fallback |
| **The Atlantic** | `theatlantic.com` | Request handling, native content, archive fallback |
| **The Information** | `theinformation.com` | Native content, archive fallback |
| **WIRED** | `wired.com` | Native content, archive fallback |

### Newsletters & Independent Research

| Publication | Domain | Recovery & Cleanup |
| :--- | :--- | :--- |
| **Doomberg** | `newsletter.doomberg.com` | Native content, archive fallback |
| **Fabricated Knowledge** | `www.fabricatedknowledge.com` | Native content, archive fallback |
| **SemiAnalysis** | `newsletter.semianalysis.com` | Native content, archive fallback |
| **Stratechery** | `stratechery.com` | Native content, archive fallback |
| **Substack** | `*.substack.com` | Wildcard support across any Substack publication (native content, archive fallback) |

> Plus site-specific ad/prompt cleanup on **AP News** (`apnews.com`) and generic ad/promo collapse across the web.

---

## Sitewide Cookie-Banner Coverage (All HTTP/HTTPS Websites)

Unlike extensions that rely on huge, stale per-domain CSS tables, Aperio targets the underlying consent platforms directly—running inside both top-level pages and cross-origin CMP iframes:

- **Major CMP engines (~30 platforms):** OneTrust, Cookiebot, Sourcepoint, Didomi, Usercentrics (open & closed Shadow DOM), Quantcast Choice, Google Funding Choices, TrustArc / TrustE, CookieYes, Complianz, CookieLawInfo / WebToffee, WordPress Cookie Notice, Osano / CookieConsent, Klaro, Borlabs Cookie, Civic CookieControl, Iubenda, Transcend, Ketch, Consentmanager.net, HubSpot, Shopify Privacy, CookieScript, Tarteaucitron, CookieFirst, Axeptio, Commanders Act, Cookie Information, Evidon.
- **Major site consent walls:** Google & YouTube (`consent.google.*` / `consent.youtube.*` language-independent reject), Yahoo / AOL / TechCrunch (`consent.yahoo.com`), Reddit, Bing / Microsoft, Amazon, LinkedIn, Stack Overflow / Stack Exchange.
- **Custom banners:** Guarded heuristic fallback for hand-rolled fixed/modal cookie bars, explicitly skipping login, signup, search, newsletter, and checkout dialogs.
- **Stealth exclusions:** Anti-bot/CAPTCHA frames (`datadome.co`, `captcha-delivery.com`, `challenges.cloudflare.com`, `hcaptcha.com`, `recaptcha.net`, `arkoselabs.com`) and Dow Jones stealth-isolated origins (`barrons.com`, `wsj.com`, `marketwatch.com`) are excluded from global DOM-mutating scripts.

---

## Download & Installation

Use **`aperio-3.1.3.zip`** for desktop unpacked installation, or **`aperio-3.1.3.crx`** for browsers that accept signed local CRX packages.

> **Note:** GitHub's automatic *"Source code (zip/tar.gz)"* archives contain this documentation only. Always download the built packages from the [latest release](https://github.com/Tonguso/Aperio/releases/latest).

### Desktop — Install from ZIP (Chrome / Edge / Brave)

1. Download [`aperio-3.1.3.zip`](https://github.com/Tonguso/Aperio/releases/download/v3.1.3/aperio-3.1.3.zip) and extract it to a permanent folder on your machine.
2. Open `edge://extensions` (Edge) or `chrome://extensions` (Chrome / Brave).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the extracted folder containing `manifest.json`.

### Desktop or Mobile — Install from CRX (Edge / Quetta / Chromium)

1. Download [`aperio-3.1.3.crx`](https://github.com/Tonguso/Aperio/releases/download/v3.1.3/aperio-3.1.3.crx).
2. On desktop browsers that permit local CRX installation, drag the `.crx` file onto the extensions page and confirm. (If your browser blocks local CRX files, use the ZIP method above.)
3. On mobile browsers with extension support (such as **Quetta**), import `aperio-3.1.3.crx` or `aperio-3.1.3.zip` directly from the browser's Extensions menu.

---

## Permissions & Privacy

- **Zero telemetry or analytics:** Aperio runs entirely locally in your browser and never sends browsing history or usage metrics to any developer server.
- **Minimum Chrome/Edge version:** Chromium 120+ (Manifest V3).
- **Permissions used:** `declarativeNetRequest` (publisher request policies), `scripting` (inline restoration on supported articles), and `webNavigation` (navigation-scoped restoration & fallback tab tracking).
