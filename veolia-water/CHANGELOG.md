## 0.3.1

- Fix every run failing with `hour must be in 0..23` since 1 November: the
  DST fall-back day has 25 hourly readings. DST days are now mapped correctly.

## 0.3.0

- Veolia retired the plain CSV usage export entirely (`GET .../HOURLY/csv` ->
  404 for every date, confirmed via the 0.2.9 diagnostics: `status=404` on
  every candidate including the bill-end fallback). Replaced with the portal's
  actual current endpoint, found by watching the real "Water Usage" page's
  network traffic while logged in: `POST /cp-vna-suez-water-usage/data/
  <account_number>/<start>/<end>/HOURLY/false?_wrapper_format=drupal_ajax`,
  returning a Drupal-AJAX JSON command array instead of CSV text.
- This isn't just a URL change -- the new endpoint only returns true HOURLY
  buckets for a single-day range (start == end); a wider range silently
  downgrades to DAILY (confirmed live: a ~30-day request came back `period:
  "DAILY"`, 30 rows). So usage is now fetched one day at a time
  (`fetch_usage_day`/`fetch_usage_range`) instead of one call per window.
- Added `state.json` (`last_imported_day`) so steady-state runs only re-pull
  the last ~2 days (1-day overlap for anything that lands late) instead of
  re-fetching the whole `days_back` window every run now that each day is its
  own request. First run / after a gap still backfills `days_back` days.
- `account_number` (a required option since day one but never actually used
  in a request until now) needs to be the short form, e.g. `9522121741` --
  confirmed this matches what's already configured on the live add-on.

## 0.2.9

- `fetch_usage_csv` now logs the actual HTTP status/redirect/final-URL/body
  snippet for every rejected candidate range, not just the byte count. Every
  candidate (including the bill-end fallback, previously assumed always safe)
  started coming back non-CSV again -- "CSV fetch returned non-CSV for all
  candidate ranges" -- and the old log line (byte length only) wasn't enough
  to tell a session/auth redirect apart from an empty-data response. Next
  failure will show exactly what the portal is actually returning.

## 0.2.8

- Pin `patchright==1.60.1` (was unversioned). The add-on started failing every
  run with "Cloudflare challenge did not clear within 45s" / login form never
  appearing, even though the portal was reachable fine from a plain browser on
  the same network. Root cause: `requirements.txt` left patchright unpinned,
  and Docker layer caching means the image kept whatever patchright/Chromium
  build was fetched at the *last actual rebuild* -- it had gone stale relative
  to Cloudflare's current bot detection. A fresh `pip install patchright`
  (1.60.1) cleared the same challenge in ~4s. Pinning forces a real reinstall
  on the next build instead of silently reusing a cached, aging browser build.

## 0.2.7

- Fix `AttributeError: 'int' object has no attribute 'replace'` in
  `last_sum_before()`: HA's `recorder/statistics_during_period` now returns each
  bucket's `start` as epoch milliseconds (int/float), not an ISO string. New
  `_stat_start_dt()` helper parses both the numeric and legacy-string forms, so
  the baseline lookup (and every hourly usage/cost import) works again.

## 0.2.4

- Fix statistics double-counting: `last_sum_before()` was reading the import
  window's own first bucket as the baseline (day-period boundary off-by-one),
  so the cumulative sum (and the Energy water/cost totals) ratcheted up by the
  first period's value on every hourly run. Now queries hourly and keeps only
  buckets that start strictly before the window. Re-imports are idempotent.

# Changelog

## 0.2.3

- Dismiss the EU cookie-consent banner (privacy-preserving / decline) before
  interacting with the login form — on a fresh profile it overlaid the form and
  intercepted the Sign In click, timing out login.

## 0.2.2

- Replace `xvfb-run` with a manual `Xvfb :99` start (via run.sh) + `DISPLAY=:99`,
  removing the `xauth` dependency that crash-looped the add-on.

## 0.2.1

- Fix: install `xauth` alongside `xvfb` (xvfb-run needs it; without it the add-on
  crash-looped with "xauth command not found").

## 0.2.0

- **Cloudflare bypass:** switch from Playwright to **patchright** and run a
  headed Chromium under **Xvfb** — plain Playwright (headless or headed, Chromium
  or real Chrome) gets stuck on the portal's Turnstile; patchright headed clears
  it in seconds. Uses a persistent profile (`/data/chrome-profile`) so the
  Cloudflare clearance + login session survive across runs (login/OTP only on
  expiry).
- **Email-OTP login** via Gmail IMAP, with robust waits (waits for the post-OTP
  page to settle instead of closing mid-load).
- **Hourly usage** imported as `veolia:water_consumption` (finest resolution the
  portal exposes; HA rolls it up to daily/monthly for the Energy dashboard).
- **Monthly bill cost** imported as `veolia:water_cost` from the statement
  history.
- **Billing sensors:** `sensor.veolia_water_balance_due`,
  `sensor.veolia_water_due_date`, `sensor.veolia_water_last_bill`.
- **Leak helper:** `sensor.veolia_water_last_hour` (latest hourly gallons +
  last-24h list + recent overnight-min) for leak-detection automations.
- Service window now derived from the account-summary statement dates (the CSV
  endpoint serves HTML for out-of-range requests).

## 0.1.2

- Robust navigation: drop `networkidle` (the portal's analytics/New Relic sockets
  never go idle) in favor of `domcontentloaded`, and retry transient container
  network errors (`ERR_NETWORK_CHANGED` etc.) instead of failing the run.
- On a failed run, retry up to 3× and then re-attempt in ≤1h rather than sleeping
  the full 24h interval.
- Chromium launched with background-networking/sync/translate disabled.

## 0.1.1

- Fix add-on build: hardcode the Debian/glibc base image (`python:3.12-slim-bookworm`)
  in the Dockerfile instead of relying on `BUILD_FROM`/`build.yaml`, which
  Supervisor was not applying — the build fell back to the Alpine base (no `pip`,
  can't run Chromium). Removed the unused `build.yaml`.

## 0.1.0

- Initial release. Headless-Chromium scraper for the Veolia (ex-SUEZ) NJ portal
  with session reuse, email-OTP login via Gmail IMAP, daily-CSV pull, and import
  into HA long-term statistics (`veolia:water_consumption`).
- `dry_run` option to validate scraping before writing to HA.
