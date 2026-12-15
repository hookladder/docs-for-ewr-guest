# East Winds Resort — Guest App: Project Context

**Client:** East Winds Resort, St Lucia · **Built by:** Hook & Ladder, inc. (H&L Digital)
**Status:** Live and in daily use by the resort team (stays from 12 November, guests from the 18 November arrivals); Phase 1 synced to live; on the dedicated EWR Server since 24 November; Full Care maintenance since December 2026 · **Last updated:** 9 December 2026
**Staging (this work):** `https://wordpress-1039631-6803761.cloudwaysapps.com` (Cloudways app 6803761 on the EWR Server, since 24 November 2026)
**Production (live):** `https://guest.eastwinds.com` (Cloudways app 6803748 `guestapp` on the EWR Server; Novamira is switched off there)
**Staff manual:** <https://staffdocs.eastwinds.com> (this repository, `hookladder/docs-for-ewr-guest`)

This document is the starting point for anyone (person or AI agent) picking up the project. It explains why the app exists, how guests and staff use it, how it is built, and the constraints that are easy to miss. It deliberately stays at product and architecture level; implementation detail lives in the docblocks of each file referenced below.

---

## 1. Why the app exists

East Winds is a small, intimate all-inclusive resort. Before the app, everything a guest needed during a stay (the day's activities, menus, excursion bookings, housekeeping requests, information about the resort and the island) lived on paper, at reception, or in emails. The app replaces that with one place on the guest's phone.

Goals that shaped every decision:

1. **No accounts, no passwords.** A guest receives a private link and is in. Nobody registers or logs in.
2. **Feels like a native app.** Installable on the home screen (PWA), full screen, bottom tab bar, smooth screen changes, no hover effects on touch.
3. **Always current.** Menus, activities and availability change daily, so content is never served stale from a cache.
4. **Run by resort staff, not developers.** Everything guests see is edited in WordPress (custom post types and a settings page), and requests arrive in the admin with clear queues and counters.
5. **Requests, not transactions.** Excursions and spa treatments are *requested* in the app and *approved* by the front desk. Payment, when there is any, is settled at the resort; the app never takes money.

---

## 2. How guests use it

### 2.1 Getting in
- The front desk creates a **Stay** in WordPress (guest name, room, dates, party size). A unique token is generated automatically.
- The guest receives the **private link** `…/my-stay/{token}/` (by email or at check-in).
- Opening the link starts a session (signed cookie). If the cookie is lost (private browsing, iOS home-screen app, aggressive cache), the token travels in the URL as `?ews=<token>` and is threaded onto every internal link, so the session self-heals.

### 2.2 Guest states
The app adapts to three states, computed **from the stay dates** (never from a manual flag):

| State | When | What the guest sees |
|---|---|---|
| **Pre-arrival** | Before check-in date | Welcome screen, check-in date, limited content |
| **On property** | Check-in → check-out | The full app; bookings enabled |
| **No stay** | No valid session | Neutral welcome asking for the personal link |

### 2.3 Check-in and consent
On the first visit while on property, a **blocking check-in gate** collects contact email, a few opt-ins (travel agent, Family Foundation interest, water-sports waiver, privacy notice) and records the consent with a timestamp and version. Until it is completed, the rest of the app (and the install button) stays locked.

### 2.4 The tabs

| Tab | Content |
|---|---|
| **Today** | Greeting, weather, today's menus (the meal for the current time is highlighted), today's activities, offers and alerts |
| **Explore** | *Dining* (meal times and menus), *Experiences* (all activities and spa treatments, filterable by date, type and category), *Island* (editorial guide cards) |
| **Book** | The guest's own bookings with live status, and the bookable catalogue |
| **My Stay** | Stay summary, check-in summary, housekeeping preferences (two-way synced with the admin), install-the-app button |
| **Resort** | Hosts, services, map, guest directory and documents, opening hours, feedback, messages to the front desk |

### 2.5 Booking
- **Weekly activities** (yoga, pilates, cocktails, tours…) show their *next* session date, which is recalculated daily from a weekly timetable.
- **Standing / by-request activities** (water sports, pool, spa) have no fixed date and are always requestable.
- **Spa treatments** are individual items grouped in sub-categories; a guest may request the same treatment more than once per stay, for up to 4 people. The spa team contacts the guest to confirm the time before approving.
- After requesting, the guest sees *Requested → Confirmed / Not available*. A decline always carries a reason, which the guest sees in **My Bookings**.

### 2.6 Installing the app
- **Android / Chrome:** the "Get East Winds on your device" button (My Stay, after check-in) opens the native install prompt.
- **iPhone / iPad (Safari):** the same button shows *Share → Add to Home Screen* instructions and pins the session to the URL first. This matters because iOS home-screen apps do not share Safari's cookies. Recommended browsers: **Safari on iOS, Chrome on Android**.

---

## 3. How staff use it (wp-admin)

| Area | Purpose |
|---|---|
| **Stays** | Create and edit guest stays; the private link is derived from the token |
| **Rooms** | Room types and numbers used by stays |
| **Excursions** | Activities and spa treatments: schedule (weekly / one-off / by request), spots (*Spots Available*), price, meet point, image, category |
| **Exc. Bookings** | Booking queue. Sidebar bubble = pending requests. Row actions *Approve* / *Decline* (decline opens a dialog requiring a reason). A **Spa** view isolates spa requests |
| **Desk Messages** | Messages from guests ("Say hello", "Message the desk", "Plan this with us"). Sidebar bubble = unread; opening a message marks it read |
| **Daily Content** | Menus per date and meal (breakfast / lunch / afternoon tea / dinner). The title is internal (restaurant and meal); guests see the meal and its dishes. No Preview: menus are checked in the app |
| **Offers / Alerts** | Promotions and operational notices shown in the app |
| **Resort Settings** | One options page for resort-wide content: hosts, services, hours, map, directory, feedback links, **Island guide cards** |
| **PWA WP Router** | App name, icon, colours and install-button styling |
| **Role-GenX** | Admin sidebar order and custom roles |

**Resort Manager role** (Role-GenX): sees only the resort's content types, Media and Resort Settings, with the URL guard blocking everything else. Anyone who cannot install plugins is also treated as staff by `dev-tools-guard.php`, which hides the Novamira switch and refuses its actions. The resort staff share one Resort Manager account (Resort Managers); managers who need traceability have personal accounts. Simple History therefore records staff actions under the shared account. An H&L test Manager account is used for the manual's screenshots. Usernames and passwords are never written in this repository, which is public.

**Staff manual:** <https://staffdocs.eastwinds.com>, in English and Saint Lucian Kwéyòl (draft, pending native review). Docsify site published by GitHub Pages from `main` of this repository; work goes to `new-version-incoming` and reaches `main` through a reviewed pull request. Commits are authored by Ali Leon only (no AI co-author line), so a person stays accountable at handover. See the root `README.md` for editing and publishing.

**Island guide cards** (Resort Settings → *Island things to do*): title, image, a description that accepts a tiny markdown subset (blank line = new paragraph, `**bold**`, `- ` bullet) and a **Blog post URL**. Order in the repeater is the order in the app. With a URL, the card ends with an outbound *Read the full guide* button (`ew_outbound_link_button`); without one, with *Plan this with us*, a pre-filled message to the front desk. Current order (9 December 2026): *Excursions & Things to Do in St Lucia* (links to `/blog/best-st-lucia-excursions/`), then Honeymoon, Christmas & New Year's, and October & November. A new card follows the existing ones: a short intro, one **bold** line and 4–6 bullets in British English, written from the guest's point of view, with an image uploaded to the app's own Media Library.

Notifications for new booking requests and guest messages are emailed to the front desk, so nothing waits unseen in the admin.

---

## 4. Architecture

### 4.1 Stack
- **WordPress** (7.x) with the **Hello Elementor** theme, **Elementor + Elementor Pro** (v3 widgets and v4 atomic elements coexist).
- **Crocoblock suite:** JetEngine (CPTs, meta boxes, options page, Query Builder, listings), JetSmartFilters, JetTabs, JetElements, JetPopup.
- **WP Rocket** for page caching and asset optimisation.
- **Novamira (+ Pro):** MCP bridge used by AI agents to operate the site.
- Three in-house plugins carry all custom behaviour (below). No custom theme code.

### 4.2 Custom plugins

| Plugin | Role | Notes |
|---|---|---|
| **EW Stay Access** | The guest app's core: identity and sessions, state gating, check-in, booking engine, all app shortcodes, date logic, Explore/Book/Resort support, page transition, and the single app stylesheet `assets/ew-app.css` | Lives only in production. Each `includes/*.php` opens with a docblock explaining its responsibility; read those first |
| **PWA WP Router** (H&L) | Installable PWA: dynamic manifest, session-safe service worker, install button, kill switch | Generic and reusable. Source of truth is the H&L local copy with its README and e2e suite |
| **Role-GenX** (H&L) | Global admin-menu order and whitelisted custom roles, enforced on direct URLs and on `options.php` posts | Generic and reusable. H&L local copy with README and e2e suite |

### 4.3 EW Stay Access modules (`includes/`)

| File | Responsibility |
|---|---|
| `identity.php` | Stay token, signed cookie, `ew_get_current_stay()`, state helpers, Elementor dynamic tags, "Update Stay" form action (form field ID = stay meta key) and two-way preference prefill |
| `session-token.php` | Token-first session (`?ews=`), link threading, no-cache headers for guest pages, PWA start-URL pinning |
| `checkin-gate.php` | Consent gate, check-in summary, `[ew_checked_in]` wrapper |
| `booking-engine.php` | Booking CPT, capacity, request handler, approve/decline (with reasons), spa rules, admin queue (columns, bubble, Spa view) |
| `excursion-recurrence.php` | Weekly timetable → derived next `schedule_date`, recalculated daily |
| `queries.php` | Date-aware Query Builder filters (Explore and Today), listing macros, ordering of standing activities and spa |
| `explore.php` | Explore support: nested-template CSS, category filter pills and card category data |
| `book.php` | My Bookings (status and decline reason) |
| `resort.php` | Resort page sections and Island guide cards, all from Resort Settings |
| `hosts.php` | Hosts page, "Say hello" messaging, Desk Messages unread tracking |
| `offer.php`, `shortcodes-extra.php` | Offers, menus (one row per section, line breaks kept), the back button, small app shortcodes |
| `weather.php` | One cached Open-Meteo forecast (+ Marine) feeds the Today badge and the weather modal: now, next 12 hours, 5 days, sunrise and sunset, sea. Metric in the data, °F/°C chosen by the guest and remembered on the phone. On failure it shows the last good result, never invented numbers |
| `alerts.php` | `[ew_alerts]` on Today: active alerts inside their window, at most three, urgent first, one tone per type (urgent, weather, information, event), as a swipeable carousel |
| `page-transition.php` | Skeleton of the destination screen while the next page loads (the tab bar stays on top), one navigation per back-button tap (a fast double tap used to skip a screen), and Speculation Rules prefetch on touch |
| `migrations.php` | One-time database changes applied on the first admin load after a file sync (see 6.6) |
| `admin-tweaks.php` | Removes Preview / View (button, permalink box, row action, admin-bar item) for menus, alerts and offers, which have no page of their own and are only shown inside other app screens |
| `dev-tools-guard.php` | Treats anyone without `install_plugins` as staff. Hides the Novamira admin-bar switch, refuses Novamira's admin-post / AJAX actions, and refuses staff REST writes to developer tools: Novamira, MCP and the core Abilities API (which run PHP), AI proxies, the JetEngine builder, `/wp/v2/settings`, and Elementor or plugin settings. Role-GenX leaves admin-post, AJAX and REST alone, so this file covers them |
| `security.php` | Answers signed-out visits to `/wp-admin` and `/wp-login.php` with WordPress's plain "Access denied" (403) instead of an app page; keeps stays unlisted (out of REST, search and sitemaps; an old stay slug never redirects to a rotated token), hides usernames from visitors (REST users, author archives), sends Referrer-Policy, nosniff, X-Frame-Options and HSTS, and disables the file editors |

### 4.4 Data model (JetEngine)
- **CPTs:** `stay`, `room`, `excursion`, `ew_exc_booking` (private), `ew_desk_message` (private), `daily-content`, `offer`, `alert` (its `urgency` meta is shown to staff as **Type**: `urgent`, `routine` = Information, `weather`, `event`).
- **Taxonomy:** `excursion_category`, **hierarchical**. *Spa & Wellness* has the treatment sub-categories; being in one of those children is what makes an item a "spa treatment".
- **Options page:** `resort-settings` (all resort-wide content).
- **Key meta:** stay dates, token and `staff_preview` (switcher; added to the JetEngine meta box from code, see `booking-engine.php`) on `stay`; `is_preview` on bookings and desk messages that come from a preview stay; `recurrence_mode`, `schedule_date`, `spots_available` (the capacity staff edit; legacy hidden `capacity` is only a fallback), `price`, `excursion_type` on `excursion`; `status`, `guests_count`, `decline_reason` on bookings; `content_date`, `meal` on daily content (`breakfast`, `lunch`, `island_bites`, `afternoon_tea`, `dinner`; labels and service windows in `ew_meals()` / `ew_meals_now()` in `shortcodes-extra.php`). One menu per meal per day; Afternoon Tea shows from 11:00 alongside lunch and is served at the time set in Resort Settings. **Island Bites** (the casual all-day menu, 23 November 2026) is its own meal, shown next to lunch from 11:30 to 17:00 with the fixed label *11:30am – 5pm*; it is still dated like the other menus, so staff re-date it daily. Menus are written one repeater row per section (*Dish Name* = section, *Description* = one dish per line); each line of a description is shown as a bulleted dish and the Today card shows the first dish of each section (`ew_menu_lines()`, `ew_menu_highlights()`); a description with a blank line, or a single sentence, is a note shown as typed. Menus support a featured image (added in code: JetEngine registers the type with a title only).

### 4.5 Front-end composition
- Pages: Today (front page), Explore, Book, My Stay, Resort, Menu, Hosts.
- Content is assembled from **Elementor templates** (state-specific My Stay templates, Explore tab templates, listing items) plus **shortcodes from EW Stay Access**. Shortcode markup is styled by `ew-app.css`, because Elementor never compiles Global Class CSS for PHP-echoed markup.
- Experiences filters run **client-side** (no reload), reading hidden data carriers on each card.

---

## 5. Engineering conventions (non-obvious)

1. **A stay URL is a key.** Tokens are 16 random characters; stays must never appear in REST, search, sitemaps or any listing, and a rotated token must stop working (no old-slug redirect). See `security.php`.
2. **Guest pages are never page-cached.** Any response with a session sends `no-store` + `DONOTCACHEPAGE`; per-guest data must never reach a shared cache.
3. **Use the plugin that owns the data.** Content types, fields and the options page belong to JetEngine. Don't register CPTs, taxonomies or meta in PHP for content JetEngine models.
4. **Nested Elementor templates need their CSS enqueued manually** (JetTabs panels, `[elementor-template]`); see `explore.php` and `book.php`.
5. **Elementor Pro popups don't fire on this site** (they conflict with JetPopup). Modals are hand-rolled.
6. **No hover, focus or tap colour change on any button.** Hello Elementor's reset paints buttons pink on hover; a dedicated block at the end of `ew-app.css` pins every button's states to its base colours. Keyboard `:focus-visible` outlines stay for accessibility.
7. **Re-date, don't duplicate.** To keep menus or stays current, move existing items to new dates and trash what is past. Daily content holds only today onwards, one item per meal and day, alternating two menu sets.
8. **Backups before edits.** Production files and settings are backed up into non-autoloaded `ew_backup_*` options (never as `.bak` files in the web root, which would expose source).
9. **Language:** code comments and H&L documentation in English; guest-facing copy in British English.

---

## 6. Operations

### 6.1 Hosting and security (Cloudways)
- **Server (since 24 November 2026): EWR Server**, the resort's dedicated Cloudways server (192.241.148.223, New York, 8 GB), shared only with eastwinds.com and its staging. The app was cloned there from HNL S2 (159.203.61.99), where the old live (6637015) and old staging (6643085) are kept as a fallback until they are deleted. Rollback = point the `guest` DNS record back to 159.203.61.99.
- **DNS and TLS:** `guest.eastwinds.com` is an A record in Cloudflare, proxied, to 192.241.148.223. Cloudflare SSL mode is **Flexible** (Cloudflare → origin over HTTP; no certificate on the app). Recommended: a Let's Encrypt certificate on the app, then **Full (strict)**.
- **Staging specifics:** Cloudways password protection is off (Novamira and Team Preview need direct access). Novamira and Novamira Pro were activated through the REST API with the H&L application password; the Pro licence must be activated for the new staging domain (memories are a Pro ability). **Database syncs flip Novamira:** a live → staging refresh leaves it off on staging (switch it back on), and a staging → live sync that includes the database switches it on in production (switch it off at once). Both happened on 8–9 December 2026.
- **Full Care maintenance (since December 2026):** Cloudways server backups every day at 07:06 UTC, off-site, kept 3 weeks; UptimeRobot monitor *EWR - Guest App* every 5 minutes with email alerts; Patchstack vulnerability scan in Cloudways; WordPress core updates itself for security releases only (set 2 December), plugin auto-updates are off and updates are applied on request, staging first. Results and the monthly routine live on the manual's *App Status* page.
- **PHP 8.3** (rolled back from 8.4 on 23 November 2026 after a reported vulnerability). After the switch the OPcache filled up (0 MB free, 3 out-of-memory restarts, 69% hit rate); it was raised to **256 MB** at server level (95% hit rate). The EWR Server had 64 MB and was also raised to 256 MB on 24 November. Keep it at 256 MB or more after any PHP version change. There is no persistent object cache (Redis would help the admin and the heavier screens).
- **Imunify360 Bot Protection** is active. It blocks automation (the Novamira MCP) from IPs that are not whitelisted, and its JavaScript challenge **drops the private-link path on redirect**, so a guest opening their link for the first time from a non-whitelisted network can land without a session. Recommendation: **disable Bot Protection for this app**, or have Cloudways exclude the app's routes and `/wp-json/mcp/novamira`. On the EWR Server the challenge ("One moment, please…") is answered by every first visit to the live app, eastwinds.com and staging. Cloudflare **Rocket Loader** broke it into an endless loop (the challenge script never ran) and was turned off on 25 November 2026. PageSpeed and GTmetrix pass the challenge; curl, UptimeRobot's HTTP check and the Novamira MCP from a non-whitelisted IP do not.
- **Hardening (27 October 2026):** search engines are discouraged (Settings > Reading, plus `noindex` on every page), sitemaps and the REST users endpoint are off for visitors, security headers are set, and the old `.bak` copies inside the plugin were removed (they were downloadable as source; their content is kept in the non-autoloaded option `ew_backup_bak_files_20261027`).
- **Login:** WPS Hide Login moves the login to `/903ewr-staff-login/`; signed out, `/wp-login.php` and `/wp-admin` return WordPress's plain "Access denied" (403, from `security.php`), never an app page. By decision (27 October 2026) the team address is published in the manual (`https://guest.eastwinds.com/903ewr-staff-login/`), so the live site must use the same slug. Novamira is unaffected (it authenticates through REST).
- **Manual gate:** only `resortmanager@eastwinds.com` and `dev-admin@hldigital.ca` pass the courtesy form of the staff manual (stored as SHA-256 fingerprints). It is not access control: the manual's files are public.
- **Activity log:** Simple History records sign-ins and changes, visible to administrators only.
- **Desk messages:** only a guest with a valid stay session can send one, at most 10 per hour, so the form cannot be used to spam the front desk mailbox.
- **WP-Cron** runs on page loads (~150 times per hour). Recommendation: a server cron every 5 minutes in Cloudways, then `DISABLE_WP_CRON`.

### 6.2 Caching layers
- **WP Rocket:** page cache for anonymous pages only. Guest pages bypass it.
- **Service worker (PWA WP Router):** cache-first for static assets, network-first for HTML and REST. The cache version bumps automatically on Rocket purges, Elementor saves and settings saves, so devices refresh silently.
- `ew-app.css` is versioned by file modification time.

### 6.3 Working on the site with an AI agent
- The site is operated through **Novamira**: either the MCP (stdio proxy `@automattic/mcp-wordpress-remote`, credentials as environment variables only) or the **Novamira CLI** (`novamira --site east-winds …`, OAuth login approved in the browser).
- If the MCP connects with **0 tools**, or the CLI reports *"OAuth metadata is malformed or unavailable"*, Imunify is blocking the current public IP (the site answers with its "One moment, please…" challenge page). Whitelist that IP in Cloudways (preferably the whole /24) and retry. Never send bursts of parallel requests: they trigger a hard block.
- **When the MCP is blocked**, an agent driving a browser that is signed in to staging can call the same abilities through REST: `POST /wp-json/wp-abilities/v1/abilities/novamira/execute-php/run` with the `X-WP-Nonce` header and `{"input":{"code":…},"review":{"attention":0–10,"summary":"…"}}`. Reads run at once; calls Novamira judges sensitive (downloads, file writes) wait until a person approves them in **Novamira → AI Activity**, and every later call waits behind them.
- Novamira keeps a **memory** inside WordPress with project notes, product rules and open items. Agents should read it at the start of a session.

### 6.4 Launch checklist (live app on `guest.eastwinds.com`)
The live version is a different Cloudways app from this staging site, so nothing configured here carries over by itself. Before the team or any guest uses it, check that the live app has:
- **EW Stay Access** at the staging version, including `security.php`, `dev-tools-guard.php` and `admin-tweaks.php`, and no `.bak` files inside the plugin.
- **Settings > Reading:** search engines discouraged; no sitemap, no `/wp/v2/stay` and no `/wp/v2/users` for visitors.
- **WPS Hide Login** with the slug `903ewr-staff-login` (the manual publishes `https://guest.eastwinds.com/903ewr-staff-login/`), and `/wp-login.php` returning 404.
- **Simple History** active; Role-GenX roles and menu order as on staging; the PWA settings and icons.
- **Real stays only:** create them on the live app (16-character tokens); the staging test stays and their links never move to production.
- **Imunify Bot Protection** reviewed for the new domain (it drops the private-link path on a first visit), and WP-Cron moved to a server cron.
- A final check with the manual's test flow: open a stay link, complete check-in, request a booking, approve and decline it as a Manager.

### 6.5 Staff preview and test data on staging
- **Staff preview:** a stay with the *Staff preview* switcher on lets the team use the app as a guest on their own phones. Its booking requests and desk messages are titled `[Preview]`, send no email to the front desk, and requests take no spots; they still reach the admin queues so the team can practise. On staging, **Team Preview** runs until 31 December 2027 (create the same on the live app; never copy links between sites).
- **Test stays:** Judith Tester, Mario Balbas and Ali Leon are kept for testing and were re-dated to 3–10 November 2026; *Judith Milne* is a stay created by the resort team. **Team Preview** is the stay the staff install on their phones to check the UI. Menus follow the resort's real entries. Re-date rather than duplicate (convention 7). The H&L administrator account used before 15 October was replaced by a new H&L team account on that date.

- **Staging holds real guest data** since the 23 November refresh from live (22 real stays, menus, bookings). Never test bookings or desk messages with those stays: emails would reach the front desk and the guests. Use *Team Preview* or the test stays.

### 6.6 Deploying to the live app
Development happens on staging; Ali deploys with a Cloudways **file** sync (staging → live, *Web Application Files* only, never the database, which would overwrite the resort's real content). So every change must live in the plugin's files. Whatever a feature needs in the database (a JetEngine field, an Elementor template edit) is written as a one-time migration in `migrations.php`: it runs on the first admin page load after the sync, backs up what it changes (`ew_backup_migration_*`), is idempotent, and is recorded in `ew_migrations_done`. Current migrations: the Excursion Single back button (template 183), the alert **Type** field, the Today alert grid replaced by `[ew_alerts]` (template 234), the Island cards' **Blog post URL** field plus the three launch articles (filled only where empty), the **Island Bites** meal option (any Lunch menu titled “Island Bites…” is re-filed to it; backup `ew_backup_migration_daily_content_details`), and the **excursions Island card** (`2026-12-09-island-excursions-card`: puts *Excursions & Things to Do in St Lucia* first, replacing the beaches card added by mistake on 8 December; its image ships as `assets/img/island-excursions.webp` and is imported once, tagged `_ew_source = island-excursions`; backup `ew_backup_migration_island_excursions`). The `staff_preview` stay field is added the same way from `booking-engine.php`. Images a migration needs travel inside the plugin, because the live app receives only files. A file sync adds and overwrites files but does **not delete** files removed on staging.

---

## 7. Known limitations and open items

| Item | Impact | Suggested direction |
|---|---|---|
| Capacity counts **all-time** bookings, not per session | Weekly activities gradually show as full (staff can raise *Spots Available*, which since 13 October is the field the booking engine reads) | Count only bookings for the next session date |
| *Today* / *This week* filters hide by-request items (incl. spa) | Standing activities only appear under *All upcoming* | Always show standing items, or label them separately |
| Card meta line starts with "·" on items without a time | Cosmetic | Skip the separator when the time is empty |
| My Stay renders empty after check-out | Past guests see a blank screen | Add a post-stay state |
| Island cards edited inside Resort Settings | No drafts, scheduling or revisions | Optional move to an "Island Guide" CPT |
| Resort Manager role keeps `manage_options` **by decision** (the Manager runs the whole app) | Plugin AJAX handlers that check only that capability, and any plugin installed later, are reachable by staff | Known developer routes are refused in `dev-tools-guard.php`; check every new plugin's AJAX and REST routes against the Manager role before installing it |
| No 2FA and no login-attempt limit | The login address is published in the manual, so only passwords and Imunify stop password guessing | Add a login limiter or 2FA before the public launch |
| Guest email on decline | On stand-by (not discarded) | Reuse the decline-reason text when it comes back |
| Staging on a temporary Cloudways domain | Private links, and the QR codes East Winds prints in welcome letters, change when the live app opens on `guest.eastwinds.com` | No welcome letters for real guests until launch; then run the launch checklist (6.4) |
| Staff preview switched on for real guests (found on 23 November 2026: 10 of 22 live stays) | Fixed on the live app by 24 November: only *Team Preview* has it on | The manual warns about it (Stays); check it whenever reviewing live data |
| Explore and Book take about 4 s to generate | Each visit builds 330+ KB of HTML from several JetEngine listings; guest pages are never page-cached | Profile the listings and nested templates; add Redis |
| *Light Bites* row still in Resort Settings → Dining (1pm–5pm, old PDF) | It is the old name of Island Bites, with different hours | Clear it in Resort Settings or stop rendering it |
| Leftovers of the beaches card (8 December 2026) on the live app | `assets/img/island-beaches.webp` in the plugin and attachment 827 in Media, both unused | Delete them by SFTP and from Media |
| No analytics on the app | No GA4, GTM or pixels; usage is read from the admin (bookings, stays) | Add GA4 only if the resort asks, together with the check-in privacy notice |
| Media placeholders still in use | Some items share demo photos; the lunch and dinner menus still use placeholders 317 and 320, and the Afternoon Tea menu has no photo | Replace with real photography (menus now have a Featured Image box) |

### 7.1 Scope: V1 and V2 (agreed 16 October 2026)

After the resort's first round of feedback (Judith, 16 October), the line between the current version and the next phase is:

| Request | Where it lands | Notes |
|---|---|---|
| Rename menus to *Bird of Paradise Restaurant*; remove the confusing Preview | **V1, done** | `admin-tweaks.php`; titles are internal |
| *Afternoon Tea* as a meal | **V1, done** | Shows 11:00–17:00; time read from Resort Settings |
| QR code for each stay | **Client side** | East Winds turns the stay permalink into a QR code with any generator |
| Welcome letter | **Client side** | Built by hand by East Winds |
| Team training | **Manual only** | No live session; support by email |
| Reply to desk messages inside the app | **V2, development** | Together with guest emails, including the decline email on stand-by |
| Printable daily sheet of spa and excursion bookings | **V2, separate plugin** | A booking-management (CRM-type) feature |
| Guest instruction card, Spa & Excursion flyers, generated welcome letter with QR | **V2, design team** | Needs a designed template plus a printable-format build |

The commercial line for V1 is not closed yet; anything outside the V1 rows needs a proposal before work starts.


### 7.2 Phase 1 (from the prioritization matrix, 3–4 November 2026)

| Item | Status | Where |
|---|---|---|
| Interactive weather modal (now, 12 hours, 5 days, sun, sea; °F/°C) | **Done on staging** | `weather.php` |
| Skeleton transitions between screens, prefetch on touch | **Done on staging** | `page-transition.php` |
| Alerts by type and tone (replaces the standalone announcement banner) | **Done on staging** | `alerts.php`, migrations |
| Back button skipping a screen on a fast double tap (bug) | **Fixed on staging** | `page-transition.php`, migration for template 183 |
| Staff preview stay (Team Preview) | **Done on staging** | `booking-engine.php`, `hosts.php` |
| Menus: bullets per dish, Today highlights, menu photos | **Done on staging** | `shortcodes-extra.php` |
| Island cards link to their blog post | **Done on staging** | `resort.php`, migrations |
| Smart PWA install prompt | **Pending** | PWA WP Router (H&L plugin) |
| Branded HTML emails | **Later** | Needs a reliable SMTP first; pairs with the V2 in-app replies and the decline email |

**Phase 1, Island Bites and the excursions Island card are on the live app** (migrations recorded there, up to `2026-12-09-island-excursions-card`; 8 in all). Live and staging were checked 1:1 on 9 December 2026 (Island cards, plugin assets, plugin versions, bookings and stays); nothing is pending sync.

---

## 8. Where to look next
- **EW Stay Access:** the docblock at the top of each `includes/*.php`, and the comment sections in `assets/ew-app.css`.
- **PWA WP Router / Role-GenX:** their `README.md` (installation, configuration, security model, tests, changelog).
- **Novamira memory** in WordPress: the current product rules and open items.
- **Staff manual** source: `en/` and `kw/` in this repository; the root `README.md` explains how to edit and publish it.
