# App Status

**Last check:** 2 December 2026 · **Status:** ✅ Operational, no issues found

The app runs on its permanent Hook + Ladder server under the Full Care plan. Each month I check backups, updates, uptime, security, speed and the key guest flows, and record the results here.

## Maintenance: December 2026

| Area | Result |
|---|---|
| Hosting | Live app (`guest.eastwinds.com`) and test copy both on the dedicated EWR Server (Cloudways), PHP 8.3 |
| Backups | Automatic off-site server backup every day at 07:06 UTC, kept for 3 weeks; latest app backup 2 December 2026 |
| Updates | WordPress 7.1.5, theme and all 16 plugins up to date. WordPress applies security releases on its own; other updates are applied on request, on the test copy first |
| Uptime | Monitored every 5 minutes by UptimeRobot, with email alerts to the H+L team. 100% uptime, no incidents |
| Security | Patchstack vulnerability scan: core, theme and every plugin **Secure**. Server malware protection (Imunify360) active. WordPress Site Health: **Good** |
| Speed | GTmetrix **A** (97% performance, 99% structure). PageSpeed desktop **95**, mobile **66**, no layout shift |
| Guest flows | Today, Explore, Book, My Stay, Resort, Hosts and every Menu load correctly, with no errors, as the Team Preview stay |
| Bookings | 43 requests since go-live: 40 confirmed, 2 declined with a reason, 1 pending. 60 stays created |

### Speed

| Test (home) | Performance | Accessibility | Best Practices | SEO | LCP | CLS |
|---|---|---|---|---|---|---|
| PageSpeed mobile | 66 | 93 | **100** | 61 | 6.8 s | **0** |
| PageSpeed desktop | **95** | 93 | **100** | 61 | 1.5 s | **0.001** |
| GTmetrix (Seattle) | **97%** | — | 99% structure | — | **1.0 s** | **0** |

PageSpeed mobile simulates a slow 4G phone, so its score is always lower than real use on the resort Wi-Fi; GTmetrix and desktop reflect the real server speed. SEO reads 61 because the app is deliberately hidden from search engines: guest pages are private.

<figure><img src="assets/img/status-gtmetrix.webp" alt="GTmetrix report for the guest app: grade A"><figcaption>GTmetrix: grade A, page ready in about one second.</figcaption></figure>

<figure><img src="assets/img/status-psi-desktop.webp" alt="PageSpeed Insights desktop scores"><figcaption>PageSpeed desktop.</figcaption></figure>

<figure><img src="assets/img/status-psi-mobile.webp" alt="PageSpeed Insights mobile scores"><figcaption>PageSpeed mobile (slow 4G simulation).</figcaption></figure>

### Backups, uptime and security

<figure><img src="assets/img/status-backups.webp" alt="Cloudways daily backup settings"><figcaption>Daily off-site backups, kept for 3 weeks.</figcaption></figure>

<figure><img src="assets/img/status-uptime.webp" alt="UptimeRobot monitor for the guest app"><figcaption>UptimeRobot: checked every 5 minutes, alerts by email.</figcaption></figure>

<figure><img src="assets/img/status-patchstack.webp" alt="Patchstack vulnerability scan, every component secure"><figcaption>Patchstack scan: every component secure.</figcaption></figure>

<figure><img src="assets/img/status-site-health.webp" alt="WordPress Site Health: Good"><figcaption>Site Health: Good. The three suggestions are intentional: Novamira stays inactive on the live app, no spare default theme is kept, and the app is hidden from search engines.</figcaption></figure>

### Change applied

| Change | Why |
|---|---|
| WordPress automatic updates set to security releases only | Major WordPress versions go through the test copy before the live app |

## Monthly routine

| # | Check | Where |
|---|---|---|
| 1 | Latest daily backup present, retention 3 weeks | Cloudways → EWR Server → Backups |
| 2 | Pending updates listed; applied on request, test copy first, then live | WordPress → Updates |
| 3 | Uptime and incidents of the month | UptimeRobot → EWR - Guest App |
| 4 | Vulnerability scan and malware status | Cloudways → guestapp → Application Security |
| 5 | Site Health and PHP error log | WordPress → Tools → Site Health · Cloudways logs |
| 6 | GTmetrix and PageSpeed on the home | gtmetrix.com · pagespeed.web.dev |
| 7 | Guest flows as Team Preview: Today, Explore, Book, My Stay, Resort, Menu | Team Preview private link |
| 8 | Bookings and stays of the month | WordPress → Exc. Bookings · Stays |
| 9 | Content and image requests from the resort | Requests to the H+L team |
| 10 | Update this page and send the monthly care note | This manual |

## Previous checks

**23 November 2026.** After the plugin updates and the move from PHP 8.4 to PHP 8.3 (a security precaution), the app was checked end to end: no PHP errors, all guest screens, security rules and the installable app working normally. The server code cache (OPcache) was enlarged to 256 MB, making Today, My Stay and Resort about 40% faster.
