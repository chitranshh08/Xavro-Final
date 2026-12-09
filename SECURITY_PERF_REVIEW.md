# XAVRO — Security & Performance Review

Not deployed (excluded by `.vercelignore`). Measured with Playwright Chromium, 1440×900,
software rendering (a stand-in for a weak GPU). Benchmarks were run before and after on the same machine.

## Architecture (as found)
Static single page on Vercel, no build step: `index.html` + `css/styles.css` + `js/main.js`
(one rAF engine driving a fixed "stage": SVG ribbon veil, 5 cards, atmosphere layers).
Three render paths: **full** (desktop Chrome/Edge/Firefox), **Safari desktop** (filter-free veil),
**LITE** (touch devices: veil hidden, cards only). Headers/CSP in `vercel.json`.

## Security / exposure findings

| # | Finding | Severity | Status |
|---|---------|----------|--------|
| 1 | **Whole repo was deployed as public static files** (confirmed live on xavro.co). Netlify published the repo root, so `client-business-details.md` (client brief), `CLAUDE.md`, review docs, `qa/` scripts, ~500 MB of screenshots/reference images, `mac issue.mp4` and `node_modules/` were all downloadable at `https://<site>/<path>`. | High | **Fixed** — `netlify.toml` publishes an allow-listed `dist/` (also `.vercelignore` for Vercel): only `index.html`, `css/`, `js/`, `fonts/`, `robots.txt`, `vercel.json`). |
| 2 | **GitHub repo is public** and contains the client brief and internal docs (and they stay in git history). | High | **Owner action** — make the repo private (GitHub → Settings → Danger Zone → Change visibility). |
| 3 | `canonical`, `og:url`, `og:image`, `twitter:image` pointed at `https://YOUR-DOMAIN.com`, a **real third-party site**. Google was told the page's canonical copy lives on a stranger's domain, and link previews fetched images from their server. | Medium | **Fixed** — removed. Re-add with the real domain (template comment left in `index.html`). |
| 4 | `node_modules/` committed to git; `playwright` listed as a runtime dependency, so Vercel may try to install it on deploy. | Low | **Fixed** — untracked + `.gitignore`; moved to `devDependencies`; `"private": true`. |
| 5 | Headers: CSP/HSTS/nosniff/frame-deny were already good. Added `Cross-Origin-Opener-Policy: same-origin`, `X-Permitted-Cross-Domain-Policies: none`, `payment=()`/`usb=()` in Permissions-Policy. | Low | **Fixed** — verified: no CSP violations, fonts load, zero console errors under the real headers. |
| 6 | JS: no `innerHTML`/`eval`, text only via `textContent`, external CTA has `rel="noopener noreferrer"`, no secrets anywhere in git history. | — | OK |

### ROOT CAUSE of the "security stoppage": invalid TLS certificate on xavro.co  (Critical)
Live setup (checked 2026-12-09): DNS is at **Cloudflare** (DNS-only), hosting is **Netlify**
(site `xavro.netlify.app`). `https://xavro.co` and `https://www.xavro.co` present Netlify's
default certificate `CN=*.netlify.app`, which does not cover xavro.co. Every browser shows
**"Your connection is not private" (NET::ERR_CERT_COMMON_NAME_INVALID)** before the site loads.

Why: Cloudflare has fixed A records `13.52.188.95`, `52.52.192.191` for `@` and `www`. Those
aren't Netlify's apex load balancer (`75.2.60.5`) or a CNAME to `xavro.netlify.app`, so
Netlify's DNS verification fails and it never provisions the Let's Encrypt cert for xavro.co.

**Fix (owner, ~10 min + propagation):**
1. Cloudflare → xavro.co → DNS: delete the `A @` and `A www` records.
2. Add `CNAME @ → xavro.netlify.app` and `CNAME www → xavro.netlify.app`, both **DNS only (grey cloud)**.
   Cloudflare flattens the apex CNAME automatically. Leave the Google TXT/MX records alone.
3. Netlify → site → Domain management: make sure `xavro.co` (primary) and `www.xavro.co` are listed.
   Then HTTPS → **Verify DNS configuration** → **Provision certificate**.
4. Verify: `https://xavro.co` loads with a padlock, and the certificate is issued to xavro.co (Let's Encrypt).
5. If the Cloudflare proxy (orange cloud) is ever turned on: SSL/TLS mode **Full (strict)**,
   and add the proxy only after Netlify has issued its certificate.

### Hosting config
- Netlify ignores `vercel.json` / `.vercelignore`, so the live site had **no CSP or security headers**
  and served the whole repo (`/client-business-details.md` and `/CLAUDE.md` returned 200).
  **Fixed** with `netlify.toml`: publishes an allow-listed `dist/` (5 files) and sets the headers.
  This only takes effect if the Netlify site deploys from this GitHub repo. If it was a drag-and-drop
  deploy, upload just `index.html`, `robots.txt`, `css/`, `js/`, `fonts/`.
- The Vercel project is gone (all `*.vercel.app` URLs return `DEPLOYMENT_NOT_FOUND`). `vercel.json`
  and `.vercelignore` are kept only in case the site moves back.

## Performance: "lags on my device, fine on others"
Root cause: the **full** desktop path repainted heavy GPU effects **every frame, forever**,
even with no scrolling. Strong GPUs absorb it. Integrated GPUs, 4K/5K screens, battery-saver
or hardware-acceleration-off browsers can't. Ablation (idle fps, software raster):
full 3.2 → no veil glow blur 10.3 → no veil 13.7 → filter-free set 26.8.

Fixes:
1. `.veil__glow` `filter: blur(46px)` removed. The ~2400px layer moved every frame, so it was re-blurred every frame. The radial gradient already fades out, so there's no visible change (PSNR 32–44 dB vs before).
2. SVG glow-stroke opacity no longer pulses per frame (that re-ran both `feGaussianBlur` filters every idle frame).
3. `--scroll` was written to `:root` every frame (restyles the entire document). Now it's written to the stage, only when scroll changes.
4. Card and section custom properties are only written when their value changes.
5. Connector-line rects are read before any style writes (forced layouts while scrolling: 148 → 37).
6. Scroll easing is now **frame-rate independent**. Before, 30 fps also meant 2× slower catch-up, so slow devices felt doubly laggy.
7. **Adaptive LOWFX mode.** A frame-rate governor: if a desktop averages < 45 fps for 2 s after the loader,
   it adds `html.is-lowfx` (Safari-style filter-free veil, no grain or animated blurs, frozen idle breathe).
   This is remembered for the browser session. Force with `?fx=lite` / `?fx=full`. `?debug=1` shows the state.

| | idle fps | scroll fps |
|---|---|---|
| before | 3.4 | 3.2 |
| after, full FX | 11.5 | 10.4 |
| after, LOWFX (auto on slow devices) | **60.0** | 29.7 |

(Software rendering. Real GPUs are much faster, but the ratios hold.)

## Not changed (noted)
- iPhone: in the System section, the meta row ("04 / SYSTEM …") slides under the fixed XAVRO wordmark.
  This is a pre-existing mobile layout issue.
- Google Fonts are third-party (an IP disclosure to Google, which matters for GDPR). Self-hosting would remove two CSP origins.
- `.git` is ~470 MB, mostly `qa-screenshots/`. Consider moving screenshots out of the repo.
