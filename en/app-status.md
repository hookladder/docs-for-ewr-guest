<p class="eyebrow">East Winds × Hook + Ladder · Web Team</p>

# App Status

**Last check:** 15 December 2026 · **Status:** ✅ Operational, no issues found

<div class="band">
  <div><b>Property</b><span>guest.eastwinds.com · guest app</span></div>
  <div><b>Window</b><span>Dec 2 – Dec 15, 2026</span></div>
  <div><b>Stack</b><span>WordPress 7.2 · Elementor Pro · JetEngine · EW Stay Access</span></div>
  <div><b>Hosting</b><span>Cloudways EWR Server · Cloudflare · Redis object cache · WP Rocket</span></div>
</div>

## Overview

The app runs on its permanent Hook + Ladder server under the Full Care plan. This cycle I brought WordPress to **7.2** and **8 plugins** to their current versions, including a **JetEngine security fix**, then checked security, site health, speed and every guest screen. The vulnerability scan is clean, Site Health is **Good**, the home holds **grade A on GTmetrix (98%)** and the app has been online **100%** of the last 30 days.

<div class="cards">
  <div class="card good">
    <h5>GTmetrix · Home</h5>
    <div class="big">98% <small>A · 97% structure</small></div>
    <span class="delta up">▲ LCP 978 → 941 ms</span>
    <p>TBT 7 ms · CLS 0</p>
  </div>
  <div class="card good">
    <h5>PageSpeed</h5>
    <div class="big">94 <small>desktop · 86 mobile</small></div>
    <span class="delta up">▲ Mobile 66 → 86 since Dec 2</span>
    <p>Best Practices 100 · CLS 0.001</p>
  </div>
  <div class="card good">
    <h5>Security scan</h5>
    <div class="big">19 / 19 <small>secure</small></div>
    <span class="delta up">▲ JetEngine vulnerability fixed</span>
    <p>Core, themes and plugins · Patchstack</p>
  </div>
  <div class="card good">
    <h5>Uptime</h5>
    <div class="big">100% <small>30 days</small></div>
    <span class="delta up">0 incidents</span>
    <p>Checked every 5 minutes · UptimeRobot</p>
  </div>
</div>

### At a glance

| Area | Result |
|---|---|
| WordPress core | 7.1.5 → **7.2** · security releases install automatically |
| Plugins | **8** updated · 14 active, all current |
| Vulnerabilities | **0** open · JetEngine 3.9.2 issue closed with 3.9.3 |
| Site Health | **Good** · 38 tests passed |
| Guest screens | **7 / 7** load correctly · 0 errors |
| Backups | Daily, off-site, kept 3 weeks · latest **Dec 15, 2026** |
| Uptime | **100%** over 30 days · 0 incidents |

> PageSpeed lab scores are simulated (slow 4G on mobile) and vary a few points between runs. The app is private and hidden from search engines by design, so its SEO score is not a target.

## Maintenance log

| # | Task | Result |
|---|---|---|
| 1 | WordPress and plugin updates | WordPress **7.2** · **8** plugins updated |
| 2 | Vulnerability scan | **19 / 19** components secure |
| 3 | Security review | Firewall, login, editors, accounts and headers as configured |
| 4 | Site Health review | **Good** · cache, PHP and background updates healthy |
| 5 | Speed check | GTmetrix **A** · PageSpeed desktop **94**, mobile **86** |
| 6 | Guest screens as Team Preview | **7 / 7** fine |
| 7 | Backups and uptime | Latest backup Dec 15 · **100%** uptime |

### 1. Updates

| Component | From | To |
|---|---|---|
| WordPress | 7.1.5 | **7.2** |
| Elementor / Elementor Pro | 4.4.2 / 4.4.2 | **4.4.3 / 4.4.3** |
| JetEngine | 3.9.2 | **3.9.3** (security fix) |
| JetPopup | 2.2.3.5 | **2.2.4** |
| JetSmartFilters | 3.8.8 | **3.9.1** |
| WP Rocket | 3.24.3 | **3.24.4** |
| Simple History | 5.37.1 | **5.38.0** |
| WPS Hide Login | 1.9.20 | **1.9.22** |

WordPress 7.2 also installs **Ipsum**, its new default theme. It stays inactive as a fallback; the app keeps running on Hello Elementor.

### 2. Security

| Check | Result |
|---|---|
| Vulnerability scan (Patchstack) | **19 / 19 secure** · JetEngine 3.9.2 was flagged on Dec 14 and fixed by 3.9.3 |
| Server firewall (Imunify360) | Active · screens bots before they reach WordPress |
| Staff login | Private login address; signed-out visits to `/wp-admin` and `/wp-login.php` are refused |
| Code editors in wp-admin | Disabled · access attempts are refused and logged |
| Accounts | **2** administrators (Hook + Ladder) · **3** Resort Managers · no other roles |
| Developer tools | AI and developer tools are inactive on the live app |
| HTTPS and headers | Active HTTPS · HSTS, X-Frame-Options, nosniff, Referrer-Policy and Permissions-Policy sent |
| Guest privacy | Stays and user lists are not public · search engines discouraged |
| Activity log | Simple History records every sign-in, update and setting change |

<div class="shots single">
  <figure class="shot">
    <a href="assets/img/status-patchstack.webp" target="_blank" rel="noopener"><img src="assets/img/status-patchstack.webp" alt="Patchstack vulnerability scan: every component secure"></a>
    <figcaption><b>Patchstack</b> Scan of Dec 15 · core, themes and plugins secure</figcaption>
  </figure>
</div>

### 3. Site Health

| Check | Result |
|---|---|
| Overall | **Good** · 38 tests passed |
| PHP | 8.3.37, recommended version, all required modules |
| Caching | Redis object cache connected · OPcache enabled · page cache detected, server response good |
| Updates | Background updates working · WordPress.org reachable |
| Database | Up to date · autoloaded options within limits |

The three notes Site Health lists are expected for this app: the developer tools stay installed but inactive, the app is hidden from search engines on purpose, and WP Rocket's cache preload runs on the next visit when it finds no traffic.

<div class="shots single">
  <figure class="shot">
    <a href="assets/img/status-site-health.webp" target="_blank" rel="noopener"><img src="assets/img/status-site-health.webp" alt="WordPress Site Health: Good"></a>
    <figcaption><b>Site Health</b> Good · three expected notes</figcaption>
  </figure>
</div>

### 4. Speed

| Test (home) | Before | After |
|---|---|---|
| GTmetrix | A · 98% · LCP 978 ms | **A · 98% · LCP 941 ms** |
| PageSpeed desktop | 97 · CLS 0.001 | **94 · CLS 0.001** |
| PageSpeed mobile | 85 · LCP 4.1 s | **86 · LCP 3.8 s** |

Both runs are from Dec 15, before and after the updates. Desktop moves within the normal run-to-run range.

<div class="shots single">
  <figure class="shot">
    <a href="assets/img/status-gtmetrix.webp" target="_blank" rel="noopener"><img src="assets/img/status-gtmetrix.webp" alt="GTmetrix grade A for the guest app"></a>
    <figcaption><b>GTmetrix</b> A · 98% · LCP 941 ms · CLS 0</figcaption>
  </figure>
</div>

<div class="shots">
  <figure class="shot">
    <a href="assets/img/status-psi-desktop.webp" target="_blank" rel="noopener"><img src="assets/img/status-psi-desktop.webp" alt="PageSpeed desktop scores"></a>
    <figcaption><b>PageSpeed desktop</b> 94 · 93 · 100</figcaption>
  </figure>
  <figure class="shot">
    <a href="assets/img/status-psi-mobile.webp" target="_blank" rel="noopener"><img src="assets/img/status-psi-mobile.webp" alt="PageSpeed mobile scores"></a>
    <figcaption><b>PageSpeed mobile</b> 86 · 93 · 100 · slow 4G</figcaption>
  </figure>
</div>

### 5. Guest screens

I opened every screen as the Team Preview stay after the updates.

| Screen | Status | Load |
|---|---|---|
| Today | ✅ | 1.2 s |
| Explore | ✅ | 4.1 s |
| Book | ✅ | 3.5 s |
| My Stay | ✅ | 1.1 s |
| Resort | ✅ | 1.7 s |
| Hosts | ✅ | 1.0 s |
| Menu | ✅ | 0.9 s |

Times are full server builds with no page cache, as guest pages are personal. The installable app (manifest and offline support) responds normally.

### 6. Backups and uptime

| Check | Result |
|---|---|
| Daily backup | Every day at 07:06 UTC, off-site, kept 3 weeks |
| Latest backup | **Dec 15, 2026, 20:21 UTC** |
| Uptime | **100%** over 24 hours, 7 days and 30 days · 0 incidents |

<div class="shots">
  <figure class="shot">
    <a href="assets/img/status-uptime.webp" target="_blank" rel="noopener"><img src="assets/img/status-uptime.webp" alt="UptimeRobot monitor for the guest app"></a>
    <figcaption><b>UptimeRobot</b> 100% · checked every 5 minutes</figcaption>
  </figure>
  <figure class="shot">
    <a href="assets/img/status-backups.webp" target="_blank" rel="noopener"><img src="assets/img/status-backups.webp" alt="Cloudways daily backup settings"></a>
    <figcaption><b>Cloudways</b> Daily off-site backups · 3 weeks</figcaption>
  </figure>
</div>

## Monthly routine

| # | Check | Where |
|---|---|---|
| 1 | Latest daily backup present, retention 3 weeks | Cloudways → EWR Server → Backups |
| 2 | Pending updates applied on request | WordPress → Updates |
| 3 | Vulnerability scan | Cloudways → guestapp → Application Security |
| 4 | Security review: firewall, login, editors, accounts, headers | Cloudways · WordPress · Simple History |
| 5 | Site Health and PHP error log | WordPress → Tools → Site Health · Cloudways logs |
| 6 | GTmetrix and PageSpeed on the home | gtmetrix.com · pagespeed.web.dev |
| 7 | Guest screens as Team Preview | Team Preview private link |
| 8 | Uptime and incidents of the month | UptimeRobot → EWR - Guest App |
| 9 | Update this page and send the monthly care note | This manual |

## Previous checks

**2 December 2026.** Full Care set up: daily off-site backups, UptimeRobot monitoring and the vulnerability scan confirmed; WordPress switched to automatic security releases only. GTmetrix A (97%), PageSpeed desktop 95 and mobile 66, every component secure.

**23 November 2026.** After the plugin updates and the move from PHP 8.4 to PHP 8.3 (a security precaution), the app was checked end to end: no PHP errors, all guest screens, security rules and the installable app working normally. The server code cache (OPcache) was enlarged to 256 MB, making Today, My Stay and Resort about 40% faster.
