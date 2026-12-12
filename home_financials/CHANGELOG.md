# Changelog

All notable changes to Home Financials are documented here.

## v1.3.9 - 2026-12-12

### Added
- **Confirm sold on Holdings**: When your latest Positions file shows 0 shares of a fund but its Lots still add up to more than 0, the holding now shows one red "Sold out?" warning instead of Stale Lot file and Stale position warnings, and the advice no longer asks you to upload a Lot file. Open its row on Holdings to **Confirm sold**. It stays Stale until you do, is never a Harvest candidate, and no longer appears in Today's "Re-upload first" list.
- **File freshness on Holdings**: With one Account selected, Holdings' Files tile shows the latest upload date and its source (for example "Dec 12 · Companion"), or "No files yet". It turns red when the files need a look and links to the Account page. If the only problem is a holding that looks sold, it says so ("VTI looks sold: confirm it below") and opens that holding.

### Changed
- **The Account page is now the Account's files page**: From the top, it shows the Account's facts with a Cash tile linking to Holdings, a compact Upload button (you can also drop files anywhere on the page), Last uploads for every file kind your broker offers (upload time, file date and source, or "Not uploaded yet"), Re-read history, and How to export from your broker, which is collapsed once the Account has uploads. Holdings and Confirm sold now live on Holdings. Old links to a fund on the Account page open that fund on Holdings.
- **Browser Companion Needs attention links**: A fund that looks sold opens Holdings with that fund open, where you can Confirm sold. File problems, including failed files, open the Account page. Reload the Browser Companion extension to pick up its new links.

### Fixed
- **Missing sales off by a cent**: Taxes no longer flags a fully reported sale as a Missing sale when the Realized file's Proceeds, rounded to the cent separately for each Closed Lot, add up to a cent or so less than the Transaction history. A Closed Lot that's actually missing is still flagged.

## v1.3.8 - 2026-12-05

### Added
- **Fund names on phones and touch screens**: Tapping a ticker symbol on a touch device now shows its fund name right away; tap elsewhere, scroll, or tap another ticker to close it. Rows you tap to expand or open still work as before, and on phone-sized screens the fund name now appears inside expanded Holdings, Below cost, Taxes Sales, and Wash sale calendar details, and under each fund in the Taxes Breakdown.

## v1.3.7 - 2026-11-30

### Added
- **Richer backend activity logs**: App startup counts, Browser Companion pull-plan and sync summaries, Tiingo fund-name lookups, Account and Strategy updates, and failing HTTP responses (`4xx`/`5xx`) now log timestamped entries so you can follow backend activity in the Home Assistant app log.

### Changed
- **Evenly spaced price checks**: The morning price update now runs at `08:30` in your Household timezone and intraday checks run at `13:45` and `15:45 America/New_York` on open NYSE days (`08:30`, `10:45`, and `12:45` Pacific), keeping runs roughly two hours apart while capturing near-close quotes before the market bell.
- **Intraday EOD reuse**: Intraday runs now skip repeating per-ticker daily close requests when closing prices for that trading day have already been fetched cleanly earlier, calling only the batch intraday quote endpoint.
- **Quieter, timestamped server logs**: Routine HTTP `200`/`304` access logs are suppressed (`WARNING` and above only), and web server warning/error/startup logs now use the same `YYYY-MM-DD HH:MM:SS` timestamp format as the rest of the app.

### Fixed
- **Tiingo rate-limit (`HTTP 429`) handling**: A rate-limit response from Tiingo now stops the current fetch immediately instead of issuing further ticker or intraday requests, and logs redacted rate-limit details and headers to help diagnose quota limits without exposing credentials.

## v1.3.6 - 2026-11-29

### Added
- **Recent loss sales on the Wash sale calendar**: Today's calendar now marks each sale at a loss in the last 30 days on its sale date (with its shares), and a taxable sale whose Realized gain/loss file isn't uploaded yet as "realized file pending". Each fund or Identical group sold at a loss gets a "no buys until" bar through 30 days after its latest sale, so funds you harvested stay visible as blocked after the trades are imported, matching what investment planning already skips.

## v1.3.5 - 2026-11-29

### Added
- **Re-read history from the Account page**: request a Transaction history re-read from any past date (defaulting to Jan 1 of the prior year) in the **Last uploads** section, with a pending badge on the Account page and in the Browser Companion popup's pull plan until a covering sync or manual upload lands.
- **Automatic Schwab history re-read on update**: updating schedules a one-time Schwab Transaction history re-read from Jan 1 of the prior year (unless a manual Schwab Transaction history upload landed after v1.3.4) so past RSU vest deliveries are picked up on your next Browser Companion sync.

### Changed
- **Schwab online history limit**: Browser Companion clamps Schwab Transaction history pulls to 4 years with a notice when an older start date is requested.

### Fixed
- **Batched and older Schwab Journaled Shares deliveries**: deliveries now link to unclaimed vest Lots of any prior age (including batched transfers combining multiple vests) and use each matched Lot's vest date rather than the journal date for the 30-day Wash sale and blocking windows. Updating automatically recomputes stored Wash sales to clear any earlier false positives.

## v1.3.4 - 2026-11-29

### Added
- **Prices for funds you don't hold yet**: the daily and intraday price updates also fetch every Primary and Replacement fund in your strategy, so plans and replacement buys that open a new position show its price and approximate shares. A missing price for one of these funds never marks anything Stale or shows an error.
- **RSU vests count as purchases for Wash sales**: Schwab "Journaled Shares" deliveries (vests journaled in from the equity-award account) are now imported as purchases on the journal date and linked to the vest's Lot. A loss sale within 30 days of a vest is flagged as a Wash sale, and a vest blocks its Identical group for 30 days. Re-import your Schwab Brokerage transaction history (Jan 1 of last year through today) once after updating so past vests are picked up.

### Changed
- **Money display**: tables and lists of rows show exact amounts with cents; headlines and cards show whole dollars. Per-share prices always show cents, and Treasury bills are priced per $100 of face value.
- **Price labels** say where each price comes from: the close of a day, an intraday quote time, or a Positions file's date. Copy order copies the exact amount.

### Fixed
- **Household timezone**: the add-on now receives Home Assistant's environment, so it uses your Home Assistant timezone instead of UTC. The daily job runs at 9:00 local time and "today" no longer jumps a day ahead in the evening.
- **Local date everywhere**: Investment planning, Taxes (default tax year) and broker history reach-back use the Household's local date.
- **"Closing prices of" date**: Holdings and Account holdings take this date from public closing prices only, so a weekend Positions file no longer shows a Saturday. Accounts priced only from Positions files show each holding's own date instead.

## v1.3.3 - 2026-11-28

### Added
- **Optional open lots for Reserve-pool Taxable accounts**: Browser Companion now syncs available open Lots for Reserve-pool Taxable accounts (Fidelity, Schwab, and Vanguard) and skips gracefully when the broker reports lots unavailable, while keeping missing-lot warnings suppressed for Reserve pools.

### Fixed
- **Derived unit price when quote is missing**: Fidelity CSV uploads and Fidelity/Schwab Browser Companion Positions syncs now derive a per-unit price from current value and quantity when a holding omits its last-price quote, keeping holdings without live quote coverage (such as Treasury bills) accurately priced.

## v1.3.2 - 2026-11-28

### Added
- **Per-account Money market funds**: Configure comma-separated money market tickers per Account under **Settings → Accounts** (for Fidelity, Schwab, or Vanguard) so future Positions and Transaction history imports treat them as cash.
- **Irrecoverable transaction recharacterization**: Adding cash tickers to an existing Account prompts with an irrecoverable-change confirmation before converting matching stored transactions to cash and recomputing Wash sales.

### Fixed
- Normalized pre-`v1.3.1` Fidelity `FCASH` history rows to cash during database migration so **Taxes** no longer reports legacy `FCASH` core-account redemptions as missing realized data.

## v1.3.1 - 2026-11-28

### Fixed
- Treated Fidelity `FCASH` and core-account sweep/reinvestment rows as cash rather than fund trades or dividend reinvestments, preventing false reinvestment warnings.
- Chunked multi-year Fidelity history fetches into 365-day windows to satisfy Fidelity's date-range limit.

## v1.3.0 - 2026-11-28

### Added
- **Browser Companion API & pairing**: Opt-in `8100/tcp` Companion API port in add-on network configuration, token pairing and last-sync summary under **Settings → Browser Companion**, and `Companion` / `Manual` badges in **Last uploads** on Account screens.
- **Vanguard broker support**: Add Vanguard accounts with a configurable **Settlement fund** (default `VMFXX`) and upload multi-section Vanguard `OfxDownload.csv` exports (automatically skipping 401(k) sections), plus open-lot sync support for non-Reserve Taxable accounts.
- **Confirm sold for omitted holdings**: Positions absent from a newer snapshot remain marked **Stale** until confirmed sold on the Account screen or opted into during upload preview.

### Changed
- **Snapshot precedence**: Uploading a Positions or Lot file with a file date on or before the stored snapshot now requires explicit override confirmation in Preview.
- **Reserve-pool Taxable accounts**: Lot files are optional for Reserve-pool Taxable accounts, Reserve-pool notices explain that they are excluded from harvesting, and reinvestment warnings are suppressed for Reserve-pool accounts and securities matching a Reserve holding's Identical group.
- **Holding deep-links**: Linking to an Account screen with a symbol filter scrolls to and highlights the matching holding row.

## v1.2.0 - 2026-11-27

### Added
- Morning price updates in your Home Assistant household timezone (09:00 local) plus intraday quotes at 12:30 and 15:30 ET on open NYSE market days, with screens and alerts distinguishing closing prices from intraday timestamps.
- Timestamped application logging to standard output for startup configuration, scheduled and catch-up job runs, price fetches, confirmed uploads, and Telegram alert decisions (with API keys and tokens redacted).
- Versioned release notes published to GitHub Releases and the Home Assistant add-on Changelog tab.

### Changed
- Redesigned the Strategy screen with URL-backed `Classes`, `Targets`, `Funds`, and `Groups` tabs, a strategy readiness summary, deep-links from Today, Holdings, Plan, and Setup, fund search and reserve/unheld filters, and inline fund editing.
- Consolidated Today, Holdings, Taxes, Plan, and top-bar reads into single screen-shaped requests for faster loading.

### Fixed
- Decided missing realized sales by Proceeds (falling back to shares when history lacks proceeds), eliminating false warnings caused by 2-decimal share rounding in Schwab Realized files.
- Aligned Wash sale blocking with Closed Lot basis adjustments and Proceeds coverage so covered gain sales no longer falsely block replacement buys while basis-adjusted losses and partial coverages still block.
- Counted Reserve-pool holdings without a Composition in a **Held in a Reserve pool** Drift row without triggering missing-composition warnings, matching the Asset classes total to headline Invested.
- Marked only closing prices older than the latest closes as Stale so Positions-file fallback prices (such as T-bills) are shown as dated instead.
- Fixed dark-mode contrast for subtle and light ink buttons and reorder controls.
