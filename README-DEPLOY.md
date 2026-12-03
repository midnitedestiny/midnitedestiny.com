## v2 — Dec 3, 2026 (Elizabeth confirmed)

- Decor Vendor 2.30 -> **2.32 live** (Dec 3, 2026). No new changelog invented.
- MountMoniker 1.04 -> **1.05 live** (Dec 3, 2026) — Retail 12.1.7 emote fix, best-effort.
- TwilightUI 1.04 -> **Live** (Dec 3, 2026) — "not yet live" wording removed.
- TikTok added: https://www.tiktok.com/@midnitedestiny (@midnitedestiny, confirmed Dec 3).
- No other version changes: RankSwap 1.03, Forever Map Levels 1.01, SimpleTarget 1.00, AFK Chibis 1.05.
- DNS correction (see below): DNS now lives at Cloudflare, not Porkbun.

## Corrections — Dec 2, 2026 (checked live on CurseForge before deploying)

This copy fixes four things that were wrong or unconfirmed in the Dec 2 build. The
original `files/` folder is untouched — deploy from THIS folder instead, or copy
these changed files over it.

1. **Simple Target is LIVE.** The project exists at
   https://www.curseforge.com/wow/addons/simple-target — page updated
   2026-11-28T23:18:41Z, description matches v1.00 (dead detection, skull, partial
   names, minimize, Forever-only). `simpletarget.html` and the home card now say
   Live v1.00 with a download button. (Muse's records had it as "project not
   created yet" — Elizabeth evidently created it Nov 28.)
2. **TwilightUI link found.** The project is at
   https://www.curseforge.com/wow/addons/twilight-ui ("Twilight UI", updated
   2026-12-01T16:10:16Z). `twilightui.html` and the home card now link it. The
   [Superseded Dec 3, 2026 (v2): Elizabeth confirmed 1.04 is live and has been;
   the badge now says Live — v1.04.]
3. **AFK Chibis rename is DONE on CurseForge.** The page is now titled AFK Chibis
   ("Formerly known as Xal'atath Vision"), updated 2026-11-30T16:49:31Z. It still
   lives at the old slug `xalatath-vision`, so the download link is unchanged.
   Open question: the page updated Nov 30, right after the 1.06 upload steps were
   given — did 1.06 go live then? This copy still says v1.05; bump it to 1.06
   only if she confirms.
4. **Buy Me A Coffee CONFIRMED: https://www.buymeacoffee.com/midnitedestiny**
   It is printed in the Support section of her own live CurseForge pages (AFK
   Chibis, Simple Target — checked Dec 2, 2026). Wired into `index.html`,
   `support.html`, and the support note on all 7 addon pages. TikTok is still
   unconfirmed — still not linked anywhere.

Still open (not changed here): AFK Chibis 1.06 is unconfirmed — the site still
says 1.05; bump it only if she confirms. Decor Vendor 2.30.1 is GitHub-only so
far (site now says 2.32 live on CurseForge).

# midnitedestiny.com — deploy guide

Plain HTML/CSS site, no build step, no JavaScript framework, no database.
The same files deploy to **both** hosts, byte for byte.

- **Domain:** midnitedestiny.com — bought Dec 2, 2026 at Porkbun, $11.81/year, renewal $11.81/year.
- **DNS now lives at Cloudflare.** The domain was onboarded to Cloudflare Dec 2, 2026 (Free $0 plan): nameservers in Porkbun changed to elle.ns.cloudflare.com + peter.ns.cloudflare.com, and Cloudflare went Active. Domain ownership and renewal ($11.81/yr) are still at Porkbun — only the DNS hosting moved.
- **Primary host:** Cloudflare Worker (free, $0) — the live site is a Cloudflare Worker at midnitedestiny.lizbella123.workers.dev, not the Pages flow described in the older steps below. Redeploy by re-uploading to the Worker project `midnitedestiny` (see Deploy 1).
- **Backup host:** GitHub Pages (free, $0).
- **Total running cost:** $11.81/year (domain only).

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | Home: hero, all 7 addons, latest updates, socials, support |
| `decor-vendor.html` | Decor Vendor — v2.32 live |
| `rankswap.html` | RankSwap — v1.03 live |
| `forever-map-levels.html` | Forever Map Levels — v1.01 live |
| `mountmoniker.html` | MountMoniker — v1.05 live |
| `twilightui.html` | TwilightUI — v1.04 live |
| `simpletarget.html` | Simple Target — v1.00 live on CurseForge |
| `afk-chibis.html` | AFK Chibis — v1.05 live (page renamed to AFK Chibis, still at the xalatath-vision address) |
| `about.html`, `contact.html`, `privacy.html`, `support.html` | About, Contact, Privacy (AdSense-ready), Support |
| `style.css` | Shared theme: midnight-blue / purple / gold |
| `404.html` | Not-found page |
| `CNAME` | Contains `midnitedestiny.com` — GitHub Pages reads this. Cloudflare Pages ignores it. |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll. Leave it in. |
| `robots.txt`, `sitemap.xml` | Search-engine files, already pointing at midnitedestiny.com |
| `README-DEPLOY.md` | This file. Not linked from the site. |

## Deploy 1 — Cloudflare Worker (PRIMARY — already live, redeploy here)

The live site is a Cloudflare Worker, project `midnitedestiny`, at
https://midnitedestiny.lizbella123.workers.dev/ and at https://midnitedestiny.com/
(custom domain already connected, www already works too). It was deployed Dec 2,
2026 via the dashboard's "Upload your static files" flow — NOT via the legacy
Pages flow. To redeploy with updated files:

1. In the Cloudflare dashboard, go to the Worker project `midnitedestiny`.
2. Start a **New deployment** / upload, and drag in **the contents of this folder** — all the `.html`, `.css`, `.xml`, `.txt` files, plus `CNAME` and `.nojekyll`. Do not drag the folder itself in as a single folder; the files must land at the project root.
3. Click **Deploy**. Check https://midnitedestiny.lizbella123.workers.dev/ and then https://midnitedestiny.com/ (home page + one addon page).
4. The custom domain is already connected (root domain, subdomain box left empty, Production). Do not re-add it unless it is missing.

Note: the older Pages instructions below the v2 header are outdated for this
project — the site is a Worker, and the domain is already a Cloudflare zone,
so there is no Porkbun CNAME step. Do NOT move the nameservers back to Porkbun.

## Deploy 2 — GitHub Pages (BACKUP, same files)

You already have a GitHub account (`midnitedestiny`).

1. On GitHub, create a **new public repository** named `midnitedestiny.com`.
2. Upload **the exact same files** from this folder to the repository root (main branch), including `CNAME` and `.nojekyll`.
3. Go to the repo → **Settings** → **Pages** → under “Build and deployment”, set Source to **Deploy from a branch**, Branch to **main**, Folder to **/(root)** → Save.
4. GitHub reads the `CNAME` file and serves the site at `https://midnitedestiny.com` — but only once the DNS points at GitHub (see Failover below). While Cloudflare is primary, check the backup copy at its plain GitHub address, `https://midnitedestiny.github.io/midnitedestiny.com/`, and confirm it renders.
5. Leave the backup deployed. Do not point the domain at it while Cloudflare is primary.

## Keeping the two in sync

Every time the site changes, update **both** hosts with the same files:

- Cloudflare Worker `midnitedestiny`: re-upload the changed files in the dashboard (New deployment).
- GitHub Pages: push / upload the same changed files to the repo.

If only one host is updated, the backup is stale — check both after any update.

## Manual failover (if the primary host is down)

CORRECTED Dec 3, 2026: DNS no longer lives at Porkbun. The domain was onboarded
to Cloudflare Dec 2, 2026 (nameservers elle.ns.cloudflare.com +
peter.ns.cloudflare.com, zone Active). Domain ownership and renewal ($11.81/yr)
are still at Porkbun, but DNS records are now changed in the **Cloudflare
dashboard**, not in Porkbun. Nothing is automatic.

1. In the Cloudflare dashboard, go to the `midnitedestiny.com` zone → **DNS**.
2. Find the DNS record for `midnitedestiny.com` that points at the Cloudflare Worker.
3. Change it to point at GitHub Pages instead: `midnitedestiny.github.io` (GitHub's Pages address for the backup repo). Set TTL as low as Cloudflare allows.
4. Wait a few minutes. The site is now served from GitHub Pages.
5. When Cloudflare is back, change the record back to the Worker.

## Ads (later, not now)

- There is **no AdSense code on the site yet**, and no AdSense client ID anywhere in these files. Do not add one until Google approves the site.
- AdSense placeholder comments (`<!-- ADSENSE TODO ... -->`) mark where ad code goes on the home and addon pages.
- Before applying: the site must be live at midnitedestiny.com, with the real About, Contact, and Privacy pages in place (all three are in this folder). Google publishes no minimum traffic for approval, but it does require original content and those policy pages.

## TODOs for Elizabeth (links not guessed)

Done in this copy (Dec 2 audit — no longer TODOs): Buy Me A Coffee is wired in everywhere; TwilightUI and Simple Target CurseForge links are in; AFK Chibis rename is done on CurseForge. Still open:

- **Contact email** — no email address is listed on the site. Porkbun includes free email forwarding (up to 20 addresses). If she wants one, turn on forwarding for a contact address in Porkbun first, then add the address to `contact.html`.

Done in v2 (Dec 3, 2026): TikTok is linked (@midnitedestiny) on `index.html` and `about.html`; MountMoniker 1.05 is live.

## Verified links used on the site

- Decor Vendor: https://www.curseforge.com/wow/addons/decor-vendor
- RankSwap: https://www.curseforge.com/wow/addons/rankswap
- Forever Map Levels: https://www.curseforge.com/wow/addons/forever-map-levels
- MountMoniker: https://www.curseforge.com/wow/addons/mount-moniker (verified live Nov 23, 2026)
- TwilightUI: https://www.curseforge.com/wow/addons/twilight-ui (found Dec 2, 2026)
- Simple Target: https://www.curseforge.com/wow/addons/simple-target (live since Nov 28, 2026)
- AFK Chibis (current listing): https://www.curseforge.com/wow/addons/xalatath-vision
- Instagram: https://www.instagram.com/midnitedestiny
- YouTube: https://www.youtube.com/@MidniteDestiny
- PayPal: https://paypal.me/midnitedestiny
- Buy Me A Coffee: https://www.buymeacoffee.com/midnitedestiny (confirmed from her live CurseForge pages, Dec 2, 2026)
- TikTok: https://www.tiktok.com/@midnitedestiny (@midnitedestiny, confirmed by Elizabeth Dec 3, 2026)
