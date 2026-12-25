# Vanguard

One of the app's features lets you select Vanguard ETFs in the Watchlist and aggregate their holdings to see how often each ticker appears across the selected funds. Repeated holdings make overlapping exposure visible: the more selected funds include a ticker, the greater its potential influence on the portfolio; gains in that holding may help, while declines may hurt, and actual impact also depends on each fund's position size.  Another feature makes it faster and easier to find funds with stronger growth over different periods, higher dividend yields or distributions, greater Total Return (price performance plus dividends), and other key performance metrics. A single-file client-side tool that reads the generated `./api/vanguard` static feed (official Vanguard fund metrics and holdings, official NAV/premium-discount history merged by date with Yahoo Finance for OHLC/volume and distributions, SEC EDGAR N-PORT-P as fallback) into a searchable ETF/asset-class catalog with per-fund tabs, watchlist aggregation, ticker copy and CSV/TXT export - the same look, feel, columns and business logic as the sibling applications.

## Using Bun

```bash
bunx degit daggerok/Vanguard#main ./12345 && cd $_
bun install
bun run serve
open http://localhost:1234
```

The published application is available at <https://daggerok.github.io/Vanguard/>.

### Column types and filters

Every column of the ETF catalog and of the Watchlist, Holdings, History and Distributions tabs has a type: text (`ABC`), number (`123`), percentage (`%`), money (`$`), date (`D`), date and time (`DT`) or time of day (`T`). The type is detected from the texts the column shows (80% of the filled cells must agree, otherwise text) and is written in the badge next to the column title: click it to cycle the type, Shift+click to return to auto-detection. Dates are read as `2024-06-15`, `6/15/2024`, `15.06.2024`, `Jun 15, 2024` or `15-Jun-2024`, date and time as `2024-06-15T09:30:00Z` or `2024-06-15 09:30`, time as `09:30`, `16:00:00` or `9:30 PM`

A row of filter inputs sits under the column headers (the `Filters` button hides it; `Clear Filters`, a button above the table while something narrows it, empties these filters and the search). Filters of different columns are combined with AND, the search box applies on top, and Copy Tickers and the exports use the filtered rows. Filters and type overrides are remembered in the browser. `Sticky #` (next to `Filters`, off by default, remembered in the browser) numbers the rows by their rank in the table sorted by the current column before the column filters, so a filtered fund keeps its rank and the numbers keep gaps; the sort, the search and the category and blacklist choices rank again. The catalog starts sorted by Net Assets, largest first, unavailable values sort last in both directions, and every export starts with the `#` column. The action buttons (Copy Tickers, Upload / Drop N-PORT XML, Export .csv, Export .txt, Clear, Blacklist) sit in the `☰ Actions` menu at the right end of the toolbar: `Enter`, `Space` or the down arrow opens it, the arrows move between the items, `Esc` or a click outside closes it. The 📖 button right before ☰ opens the Guide: how the page works and a reference of every column with its type badge and header tooltip, found by one search; ✕, `Esc` or a click on the dim page closes it. The red `Clear` item opens a dialog that lists what can be reset (the selection, searches, sort order, open tab, shown columns, column filters, remembered table views and the blacklist), all ticked the first time and afterwards as they were left at the last OK; `Enter` confirms, `Esc` or a click outside cancels, the theme is always kept, so the page looks like a first visit (also after a reload)

Inside one filter: a space means AND, a comma means OR, a leading `!` means NOT, `?` matches an empty or unavailable value and `!?` a value that is there; a value that is unavailable matches only `?` and negated conditions. An unquoted space ends the value, so quote values that contain one (`>="2024-06-15 09:30"`)

| Type | Examples |
| --- | --- |
| Text | `bank` contains, `"two words"`, `!bank`, `=exact`, `^starts`, `ends$`, `/regex/`, `tech, health` |
| Number, percentage, money | `>10`, `>=10 <50`, `=22` (matches what rounds to 22), `!=22`, `10..50`, `..50`, `10..`, `>1B` and `K` `M` `B` `T` suffixes, an optional `$` or `%` |
| Date, date and time | `>2024-06-01`, `2024` (the whole year), `2024-06` (the whole month), `2024-01..2024-06`, `today`, `yesterday`, `-7d..` (the last 7 days), `+2w`, `-3m`, `-1y` |
| Time | `>09:30`, `09:30..16:00`, `=12:00` (the whole minute) |

The `Columns` menu next to `Filters` lists every column of the ETF table from the first to the last, all of them shown by default, with a search box and the `All`, `Clear`, `Toggle` and `Reset` buttons. `Use` and `Ticker` are listed but locked. Hiding a column only removes it from the table: the filters, the sorting, the exports and Copy Tickers still use it. The choice is remembered in the browser (localStorage, never the data) and the menu is shown on the ETF catalog only

The asset classes are one `Asset classes` multi-select next to the `All ETFs` pill instead of one tab per class: every class is selected by default (= all ETFs), `Only` or unchecking narrows the table, and the `All ETFs` pill is lit only while nothing narrows it (all or none of the classes checked); clicking the pill clears the selection. The choice is remembered in the browser (localStorage, never the data)

## Updating the static Vanguard data

Run the updater with Bun:

```bash
bun test
bun scripts/update-data.ts
```

Run `bun scripts/update-data.ts -h` (or `--help`) to print every control with its default and usage examples.

Defaults live in `scripts/update-data.config.json` (every control as a string). The **Update Vanguard ETF data** GitHub Actions workflow and the command line use the same `resolveControls` function from `scripts/update-data.ts`. Precedence: file defaults < `advanced` JSON < nonblank workflow inputs < environment variable (`SEC_UA`: the repository secret in the workflow). A blank workflow input inherits the file value, and scheduled runs use the file defaults as-is. Controls without an individual workflow input are set through the `advanced` JSON object, e.g. `{"AUM": "10B:", "HISTORY_RANGE": "5y"}`. All supplied filters use **AND** logic.

### Data sources

| Block | Source |
| --- | --- |
| Catalog (all US Vanguard ETFs) | Fund list embedded in the updater (`FUNDS_SEED`), checked against `https://investor.vanguard.com/etf/list` and `https://api.vanguard.com/rs/gre/gra/1.7.0/datasets/auw-holdings` (official API) |
| Holdings per fund | `https://investor.vanguard.com/irr/funds/profile/{TICKER}-AdditionalFundData` (the data behind the profile page holdings table) |
| Daily NAV/market-price/premium-discount history | Same `AdditionalFundData` response's `historicalPrice` + `premiumDiscountDetails` blocks (official, merged by date; ~21 months of daily premium/discount, longer month-end-only NAV) |
| Daily OHLC/volume; distributions; history fallback | Yahoo Finance chart API - the only source for Open/High/Low/Volume and for dividend/split events, and for any date the official blocks above don't cover |
| Fallback | SEC EDGAR N-PORT-P for holdings fallback |

### Metrics and caveats

The feed has exactly the same layout as the sibling ETF repositories, so one shared app can sort and search every brand the same way:

- `api/vanguard/index.json` - `generatedAt`, `source`, `counts` (funds, holdings, history rows) and `funds`, one row per ETF: `ticker`, `name`, `category`, `fundPage`, `dataFile`, `cusip`, `isin`, `ter`/`terValue`, `nav`/`navValue`, `aum`/`aumValue`, `asOfDate`, `inceptionDate`, `exchange`, `closePrice`, `premiumDiscount`, `distributions`, `returns`, `metrics`, `holdings` and `history` row counts
- `api/vanguard/funds/<TICKER>/meta.json` - the same fields in detail: `source`, `providerIds` (fund page, advisor page, `portId`), `identifiers`, `expenseRatio`, `nav`, `marketPrice`, `premiumDiscount`, `aum` (with `totalFundNetAssets`), `yields`, `returns`, `distributions`, plus the manifests of the paginated `holdings/` and `history/` pages
- holdings pages use the standard headers `Name`, `Ticker`, `Identifier`, `Weight`, `Market Value`, `Shares Held`, `Asset Category` followed by `Sector`, `Exchange`, `Location`, `CUSIP`, `ISIN`, `Currency` (and `Coupon`, `Maturity` for bonds from N-PORT-P); a bond row has Ticker `—` (Vanguard gives every Treasury AT&T's `T`, so debt stays keyed by its CUSIP)
- `Weight` is Vanguard's percent of net assets. Vanguard rounds it to two decimals and leaves it out for tiny positions (BND summed to 83.49%), so a weight below 0.10% or a missing one is recomputed from the row's market value with four decimals, using the factor weight / market value of the rows of at least 0.10% (a levered fund keeps its own total); a sheet with fewer than three such rows is kept as published
- dates published as text (`Oct 01 2026`, `October 1, 2026`, `10/01/2026`) are read as plain calendar text, never through the machine's timezone, so a run gives the same output in any timezone

Each row carries a `metrics` object that powers the catalog columns and the metric filters. Percent numbers, `null` when unavailable, never 0:

- `ytd` and `tr1y` - cumulative YTD and 1-year total return: the figure Vanguard publishes when there is one, else derived from Yahoo adjusted closes. Vanguard's 1-year figure is as of the month end, so it is used only when its date equals the YTD date, else 1-year is derived
- `tr3y`, `tr5y`, `tr10y` - cumulative total return over 3, 5 and 10 years, `(1 + CAGR)^n - 1`
- `cagr3y`, `cagr5y`, `cagr10y` - annualized return over 3, 5 and 10 years, derived from Yahoo adjusted market-price closes (not NAV)
- `siAnn` - always `null`: Vanguard publishes no since-inception figure in these sources
- `dividendYield` and `secYield` (with `...Text`) - the distribution yield and the 30-day SEC yield published by Vanguard; `null` where Vanguard publishes none (several newer funds)
- `dividendYieldBasis` - code for the definition behind `dividendYield`, `null` exactly when `dividendYield` is `null`:

  | Code | Meaning for Vanguard |
  | --- | --- |
  | `official-other` | the distribution yield Vanguard publishes (its definition is not stated in the API); the only code this feed emits |
  | `official-trailing-12m`, `official-distribution-rate`, `computed-trailing-12m`, `indicated` | part of the shared vocabulary, never produced here |

- Swing metrics (shared `swing` block, the formulas of the Stocks feed) from the daily `Close` column of the published history (the split-adjusted, not dividend-adjusted Yahoo close, Vanguard's official market price where it publishes one; NAV-only rows have no `Close` and are skipped), with the last close as the price; `null` (never `0`) when the history is too short:
  - `pctFrom52wHigh` - last close against the highest close of the last 52 weeks, in percent
  - `athPrice`, `athDate`, `athBasis` - highest close of the whole history, its date and the history it covers (`daily closes since <first date>`)
  - `pctFromAth` - last close against `athPrice`, in percent
  - `volatility1y` - annualized volatility of the last 252 daily log returns, in percent (needs 253 closes)
  - `sigmaFromMean60d` - distance of the last close from the mean of the last 60 closes, in sample standard deviations
  - `high60d`, `low60d` - highest and lowest of the last 60 closes
- Dividend metrics (shared `dividends` block, the formulas of the Stocks feed) from the Yahoo Finance dividend events of the daily chart since listing (split adjusted; the published distribution table is not), one request per fund the run updates; a failed or truncated chart keeps the published values; `null` (never `0`) when unknown:
  - `dividendRate` - the last N regular distributions (N 52, 12, 4, 2, 1 by `payFrequency`) counted back from the newest while it is within 1.5 periods of the last bar, else the regular ones of the last 12 calendar months; a special distribution (more than 3 times the usual one) is left out, a cut of a quarterly or slower payer counts at its new level
  - `dividendGrowth`, `dividendGrowth3y`, `dividendGrowth5y` - last complete calendar year against 1, 3, 5 years earlier (3 and 5 as a yearly rate), the listing year is never a base
  - `dividendStreak` - complete calendar years in a row with a higher sum
  - `dividendCut10y` - `true` when a year of the last 10 paid more than 20% less than its base year and the next year did not come back
  - `paymentsPerYear` - the regular distributions summed in `dividendRate`
  - `payFrequency` - `weekly`, `monthly`, `quarterly`, `semiannual`, `annual` or `irregular` from the calendar months of the distributions with ex-dates in the last 12 months; `null` for a fund under a year old that is not visibly monthly
- Benchmark metrics (shared `benchmark` block) against SPY and QQQ from the same Yahoo daily chart (`close` for price metrics, `adjclose` for total-return metrics), read from the same Yahoo request as the dividend metrics, plus one SPY and one QQQ chart per run; horizons start on the calendar date 1, 3, 5 or 10 years before the last bar; a failed or incomplete chart keeps the published values; `null` (never `0`) for a fund younger than the horizon:
  - `perf1y`, `perf3y`, `perf5y`, `perf10y`, `perfSi` - price return over the horizon and since listing (split adjusted, dividends not included), in percent
  - `maxDrawdown1y`, `maxDrawdown3y`, `maxDrawdown5y`, `maxDrawdown10y` - deepest fall from a running peak of the adjusted close, in percent
  - `vsSpy1y` ... `vsSpy10y`, `vsQqq1y` ... `vsQqq10y` - total-return CAGR minus the benchmark's over the same dates, in percentage points a year
  - `beta1ySpy`, `corr1ySpy`, `beta1yQqq`, `corr1yQqq` - beta and correlation of the last 252 daily log returns against the benchmark
  - `upCapture3ySpy`, `downCapture3ySpy`, `upCapture3yQqq`, `downCapture3yQqq` - upside and downside capture over the last 36 complete months, in percent
  - `relStrength3mSpy`, `relStrength3mQqq` - 3-month price return minus the benchmark's, in percentage points
  - `stressReturnSpy`, `stressBasisSpy`, `stressReturnQqq`, `stressBasisQqq` - total return during the benchmark's latest fall of 10% or more in the last 5 years, and that episode (`SPY -19% 2025-02-19 to 2025-04-08`)
  - `benchmarkAsOf` - last date the fund and SPY (else QQQ) have in common
- Price ranges (shared `price-ranges` block, the rules of the Stocks feed and of the workspace pattern `price-ranges-feed`) in `api/vanguard/ranges.json`, not in `index.json`: per fund the lowest and highest daily close (split adjusted, not dividend adjusted) of nine windows `1W`, `1M`, `1Q`, `6M`, `1Y`, `2Y`, `3Y`, `5Y`, `10Y`, with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A window starts 7 days (1W) or 1 to 120 calendar months before the last close and includes that day; a window the fund is too young for is `null` in `low` and `high` (never a range since listing). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a range moved
- Candles (shared `candles` block, the rules of the Stocks feed and of the workspace pattern `candles-feed`) in `api/vanguard/candles.json`, not in `index.json`: per fund the last three candles (the one before the previous, the previous, the current) of `D`, `W`, `M`, `Q`, `Y` by daily closes (split adjusted, not dividend adjusted; a candle is `[start, low, high, close]`, a week starts on Monday, `null` for a period without bars) and the highest close before the previous and before the current month (`ath`), with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a candle moved
- `returnsBasis` - plain-text label of where this fund's returns come from (official Vanguard figures, derived from Yahoo, or both)
- `performanceAsOf` - ISO date the returns are as of: the date Vanguard attached to its figures, else the last Yahoo close used. It is not the NAV date

Caveats:

- A 3, 5 or 10-year figure needs a price history that starts at or before the start of the period, so funds younger than the period get `null` there instead of a since-launch return passed off as a period return
- A fund younger than one year (calendar anniversary of its inception, inclusive) publishes no 1-year return, and no 3, 5 or 10-year one before those anniversaries, official or derived
- `returns.monthEnd` holds the same values as `metrics` in the shape the shared app reads; `returns.quarterEnd` is empty because Vanguard publishes no separate quarter-end series
- `nav` is Vanguard's official NAV, `closePrice` its official market price (the last Yahoo close when none is published) and `premiumDiscount` the value Vanguard published for the price day, never computed across days; `aum` is the ETF share class net assets as Vanguard rounds them (`$29.0B`), so `aumValue` is only as precise as that text
- `cusip`, `inceptionDate` and `exchange` come from the Vanguard workplace fundDetails API (`inceptionDate` is the fund's inception, not the ETF share class); `isin` is derived from the CUSIP (`US` + CUSIP + check digit). When the API is unreachable the previously published values are kept
- Yahoo history is requested as daily bars with an explicit `period1`/`period2` window (`range=max` makes Yahoo return monthly bars). Every fund is either fully refreshed or fully kept: if the official profile, the Vanguard AdditionalFundData or the Yahoo chart fails for a fund that already has published data, none of its files are rewritten, and the run exits with an error only when every selected fund failed. The run stops taking new funds after 25 minutes and still writes the index
- Official NAV, market price and premium/discount come from Vanguard; Open/High/Low/Volume, distributions and every derived return come from Yahoo Finance and are not official fund data
- Each holdings sheet records its as-of date and source, and SEC N-PORT-P is used only when the Vanguard feed has no holdings, the filing names the fund's own series and its report period is strictly newer than the published holdings (the newest report period first, `primary_doc.xml` from the trust's own EDGAR folder). N-PORT identifiers are the position's own (a derivative never takes its reference security's CUSIP or ticker), a ticker is set only for a U.S. equity traded in USD and never on two different securities, and a missing number is `—`, never `0`
- `NEW FUNDS: ...` is printed (and added to the step summary) when a fund is published for the first time, also when its first read failed and a later run succeeds; `NEW FUNDS (not published yet): ...` names new funds whose first read failed

### Update controls

Every control is read from the environment under its plain name or as `VANGUARD_<NAME>` (for example `VANGUARD_CONCURRENCY=8`); when both are set the plain name wins, and an explicitly set empty value counts like any other. `HISTORICAL_PAGE_SIZE` stays accepted as an alias of `HISTORY_PAGE_SIZE`. Invalid values are errors under every name.

| Environment variable | Default | Meaning |
| --- | --: | --- |
| `MAX_FETCHES` | `0` | `0` updates every selected fund; a positive value updates that many funds per run and resumes after the saved cursor (`api/vanguard/update-state.json`) on the next run, wrapping to the start after the last fund. |
| `REQUEST_SLEEP` | `0` | Seconds between request starts in each worker's own request lane (nonnegative number). |
| `CONCURRENCY` | `4` | Number of parallel fund update workers (integer >= 1). |
| `AUM` | `:` | Fund net assets in dollars, `min:max`; amounts accept `K`/`M`/`B`/`T` suffixes or the `nano`/`micro`/`small`/`mid`/`large` presets. Funds without the value are skipped. |
| `TER` | `:` | Expense ratio percent, `min:max`. Funds without the value are skipped. |
| `DIVIDEND_YIELD` | `:` | Vanguard distribution yield percent (`metrics.dividendYield`), `min:max`. Funds without the value are skipped. |
| `SEC_YIELD` | `:` | 30-day SEC yield percent, `min:max`. Funds without the value are skipped. |
| `TICKERS` | all | Space-, comma- or semicolon-separated ticker allowlist, e.g. `VTI VOO BND VUG`; empty updates every fund. A ticker that is neither in the built-in fund list nor a published fund is an error before any request (nothing is written). |
| `CATEGORY` | empty | Keep funds whose catalog category contains this text, case-insensitive (`Bond`, `US Equity`, `Sector`, `International Equity`, `Global Equity`, `Real Estate`). |
| `HOLDINGS_PAGE_SIZE` | `250` | Rows in each generated current-holdings JSON page (integer >= 1). |
| `HISTORY_PAGE_SIZE` | `1000` | Rows in each generated daily-history JSON page (integer >= 1). |
| `MAX_RETRIES` | `2` | Retries after the initial request of every source (integer 1-5, anything else is an error). Network errors, timeouts (45 s) and HTTP 408/425/429/5xx are retried, with exponential backoff. |
| `HISTORY_RANGE` | `max` | `max` or `Ny` (e.g. `5y`): limits the Yahoo request window; the older published history and distributions are kept (rescaled by the overlapping days), and a window that does not join them keeps the fund as published. |
| `SEC_UA` | the line of `~/.config/daggerok/sec-ua` | SEC User-Agent with your contact (`<your name> <your email>`); SEC policy requires automated tools to declare one. Sent to `sec.gov` only: Vanguard answers 403 to a User-Agent with an email address, so every other site gets the plain name `daggerok ETF feed`. Never in a repo file. Order: the environment variable `SEC_UA` (your shell; in the workflow the repository secret `SEC_UA`, masked, passed only to the updater step, never a workflow input), else the one line of `~/.config/daggerok/sec-ua` (outside every repo: the first run of `investments/scripts/update-data.sh` asks for it once and saves it there), else blank: no request reaches SEC EDGAR, the EDGAR fallback is skipped with one `[ notice    ]` line and the published data is kept. Redacted in logs |
| `SKIP_YAHOO` | `false` | Do not request Yahoo Finance; previously published history rows and distributions are kept (`true`/`false`). |
| `EDGAR_FALLBACK` | `true` | Use SEC N-PORT-P holdings when the Vanguard feed has none (`true`/`false`). A filing is used only when it names the fund's own series and its report period is strictly newer than the holdings already published for the fund (an unknown published date keeps them). |
| `VERBOSE` | `false` | Print per-fund retry and fallback notices (`true`/`false`). |
| `USE_SYSTEM_CA` | `auto` | TLS trust store: `auto` restarts the updater once with Bun's `--use-system-ca` when a request fails with an untrusted-certificate error; `true` always uses the system CA store; `false` never restarts. Not an individual workflow input: use `advanced`, the config file or the CLI environment. |
| `PERFORMANCE_YTD` | `:` | Annualized return percent for the period, `min:max`, read from the standard metrics: YTD is `ytd` and 1Y is `tr1y` (Vanguard figure with a Yahoo fallback), 3Y, 5Y and 10Y are `cagr3y`, `cagr5y` and `cagr10y`. Funds with no value for the period pass. |
| `PERFORMANCE_1Y` | `:` | See `PERFORMANCE_YTD`. |
| `PERFORMANCE_3Y` | `:` | See `PERFORMANCE_YTD`. |
| `PERFORMANCE_5Y` | `:` | See `PERFORMANCE_YTD`. |
| `PERFORMANCE_10Y` | `:` | See `PERFORMANCE_YTD`. |
| `TOTAL_RETURN_YTD` | `:` | Cumulative total return percent for the period, `min:max`, read from the standard metrics: `ytd`, `tr1y`, `tr3y`, `tr5y`, `tr10y`. Funds with no value for the period pass. |
| `TOTAL_RETURN_1Y` | `:` | See `TOTAL_RETURN_YTD`. |
| `TOTAL_RETURN_3Y` | `:` | See `TOTAL_RETURN_YTD`. |
| `TOTAL_RETURN_5Y` | `:` | See `TOTAL_RETURN_YTD`. |
| `TOTAL_RETURN_10Y` | `:` | See `TOTAL_RETURN_YTD`. |

Filters take `min:max` with exactly one colon (an empty side is unbounded) and are combined with AND. Filter values are the standard `metrics`, `aumValue` and `terValue` of the freshly fetched fund, falling back to its last published metadata. A fund that fails the filters, fails to update, is not selected by `TICKERS`/`CATEGORY`, or falls outside the current `MAX_FETCHES` batch keeps its previously published data and catalog row. Invalid values fail the run before any request. The raw-download setting `STORE_RAW_DOWNLOADS` is not offered because the updater downloads no source files.

The data commit of the workflow (and of `investments/scripts/update-data.sh`) is the shared `scripts/data-commit.ts`: a run whose values did not change commits nothing (our own `generatedAt`-like stamps are ignored, issuer dates such as `asOf` are data), every data commit is `chore(data): update data`, and 10 or more data commits in a row at the tip of `main` become one commit (`--force-with-lease`, the files stay the same and no other commit is rewritten; repository variable `SQUASH_AFTER`, `0` = never).

The data schedule of the workflow: it starts every workday at 8:20, 10:10, 12:22, 14:20, 16:34, 19:21 and 22:25, and on Saturday at 8:20 New York time, minutes computed for this repo from measured run times so that the data apps sharing a source start one after another instead of all at once. `scripts/slot-guard.ts` lets one successful run serve a slot (from one planned start to the next, read from the workflow's own cron lines): a late or second automatic start (the schedule, or a dispatch with `advanced` `{"starter":"..."}`) ends green in seconds, a manual run always runs.

### Examples

```bash
./scripts/update-data.ts -l 3   # for tests: 3 funds, same as MAX_FETCHES=3
TICKERS="VTI VOO BND VUG" bun scripts/update-data.ts
CONCURRENCY=2 REQUEST_SLEEP=1 bun scripts/update-data.ts
VERBOSE=true TICKERS=VOO bun scripts/update-data.ts
AUM="10B:" TER=":0.1" CATEGORY=Bond bun scripts/update-data.ts
MAX_FETCHES=20 HISTORY_RANGE=5y bun scripts/update-data.ts
```

## TypeScript and verification

The browser app is built with Parcel and Tailwind v4: `src/index.html` carries the markup, `src/index.css` the styles and `src/main.tsx` is the TypeScript app. `bun run serve` starts the Parcel dev server (it copies `api/` to `dist/api`), `bun run build` writes `./dist` and `bun run build-github-pages` does the same with the `/Vanguard/` public URL used by the GitHub Pages workflow. No `tsconfig.json` is needed, Bun runs the updater TypeScript out of the box.

Verification before every publish:

```bash
bun install --frozen-lockfile
bun test
bun build --target=bun scripts/update-data.ts --outfile=/dev/null
git diff --check
```

## Brands table

| Brand | Where to get the data |
| --- | --- |
| **AAM** | [aamlive.com](https://www.aamlive.com/ETF) \| [AAM](https://daggerok.github.io/AAM/) |
| **abrdn (Aberdeen)** | [aberdeeninvestments.com](https://www.aberdeeninvestments.com/en-us/investor/funds/etfs) \| [aberdeen](https://daggerok.github.io/aberdeen/) |
| **Amplify** | [amplifyetfs.com](https://amplifyetfs.com/) \| [Amplify](https://daggerok.github.io/Amplify/) |
| **ARK Invest** | [ark-funds.com](https://www.ark-funds.com/our-etfs/) \| [ARK](https://daggerok.github.io/ARK/) |
| **Capital Group** | [capitalgroup.com](https://www.capitalgroup.com/advisor/investments/exchange-traded-funds.html) \| [Capital-Group](https://daggerok.github.io/Capital-Group/) |
| **Fidelity** | [fidelity.com](https://www.fidelity.com/etfs) \| [Fidelity](https://daggerok.github.io/Fidelity/) |
| **First Trust** | [ftportfolios.com](https://www.ftportfolios.com/Retail/etf/etflist.aspx) \| [First-Trust](https://daggerok.github.io/First-Trust/) |
| **Franklin Templeton** | [franklintempleton.com](https://www.franklintempleton.com/investments/options/exchange-traded-funds) \| [Franklin](https://daggerok.github.io/Franklin/) |
| **Global X** | [globalxetfs.com/explore](https://www.globalxetfs.com/explore) \| [Global-X](https://daggerok.github.io/Global-X/) |
| **Goldman Sachs** | [am.gs.com](https://am.gs.com/en-us/individual/funds?locale=en-us&audience=individual&sf=funds&filters=funds%7CETF&limit=100) \| [Goldman-Sachs](https://daggerok.github.io/Goldman-Sachs/) |
| **Invesco** | [invesco.com](https://www.invesco.com/us/en/financial-products/etfs.html) \| [Invesco](https://daggerok.github.io/Invesco/) |
| **iShares** | [ishares.com](https://www.ishares.com/) \| [iShares](https://daggerok.github.io/iShares/) |
| **JPMorgan** | [am.jpmorgan.com](https://am.jpmorgan.com/us/en/asset-management/adv/products/fund-explorer/etf) \| [JPMorgan](https://daggerok.github.io/JPMorgan/) |
| **NEOS** | [neosfunds.com](https://neosfunds.com/#explore-etfs) \| [Neos](https://daggerok.github.io/Neos/) |
| **Northern Trust** | [etfs.ntam.northerntrust.com](https://etfs.ntam.northerntrust.com/us/en/individual/funds) \| [Northern-Trust](https://daggerok.github.io/Northern-Trust/) |
| **Pacer ETFs** | [paceretfs.com](https://www.paceretfs.com/products/) \| [Pacer](https://daggerok.github.io/Pacer/) |
| **Parametric** | [eatonvance.com](https://www.eatonvance.com/products/etfs.html) \| [Parametric](https://daggerok.github.io/Parametric/) |
| **ProShares** | [proshares.com](https://www.proshares.com/our-etfs/find-proshares-etfs) \| [ProShares](https://daggerok.github.io/ProShares/) |
| **Schwab** | [schwabassetmanagement.com](https://www.schwabassetmanagement.com/products) \| [Schwab](https://daggerok.github.io/Schwab/) |
| **SP Funds** | [sp-funds.com](https://www.sp-funds.com/) \| [SP-Funds](https://daggerok.github.io/SP-Funds/) |
| **SPDR** | [ssga.com](https://www.ssga.com/us/en/intermediary/etfs/fund-finder) \| [SPDR](https://daggerok.github.io/SPDR/) |
| **Sprott ETFs** | [sprottetfs.com](https://sprottetfs.com/) \| [Sprott](https://daggerok.github.io/Sprott/) |
| **Tema ETFs** | [temaetfs.com](https://temaetfs.com/funds) \| [Tema](https://daggerok.github.io/Tema/) |
| **Themes ETFs** | [themesetfs.com/etfs](https://themesetfs.com/etfs) \| [Themes](https://daggerok.github.io/Themes/) |
| **VanEck** | [vaneck.com](https://www.vaneck.com/us/en/etf-mutual-fund-finder/) \| [VanEck](https://daggerok.github.io/VanEck/) |
| **Vanguard** | [investor.vanguard.com](https://investor.vanguard.com/etf/list) \| [Vanguard](https://daggerok.github.io/Vanguard/) |
| **VictoryShares** | [vcm.com VictoryShares ETFs](https://www.vcm.com/products/victoryshares-etfs/victoryshares-etfs-list) \| [VictoryShares](https://daggerok.github.io/VictoryShares/) |
| **WisdomTree** | [wisdomtree.com](https://www.wisdomtree.com/investments) \| [WisdomTree](https://daggerok.github.io/WisdomTree/) |
| **Xtrackers** | [etf.dws.com](https://etf.dws.com/en-us/etf-products/) \| [Xtrackers](https://daggerok.github.io/Xtrackers/) |

## Sibling applications

| Application | Data provider | Repository |
| --- | --- | --- |
| AAM | Official AAM catalog/detail HTML + full holdings XLS + SEC N-PORT holdings fallback + Yahoo market history/dividends | [AAM](https://github.com/daggerok/AAM) |
| abrdn (Aberdeen) | Official Aberdeen gateway + SEC N-PORT holdings fallback + Yahoo history/dividends | [aberdeen](https://github.com/daggerok/aberdeen) |
| Amplify | Amplify ETFs Firestore data feed + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Amplify](https://github.com/daggerok/Amplify) |
| ARK Invest | ark-funds.com fund pages + overview/NAV-history/performance JSON + official daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance distributions/history fallback | [ARK](https://github.com/daggerok/ARK) |
| Capital Group | Official Capital Group fund data + SEC N-PORT holdings fallback + Yahoo history fallback | [Capital-Group](https://github.com/daggerok/Capital-Group) |
| Fidelity | SEC EDGAR N-PORT-P + Yahoo Finance | [Fidelity](https://github.com/daggerok/Fidelity) |
| First Trust | ftportfolios.com official ETF list + fund summary, holdings, distribution and price-history export pages + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history fallback | [First-Trust](https://github.com/daggerok/First-Trust) |
| Franklin Templeton | franklintempleton.com ETF listings + product pages + SEC EDGAR N-PORT-P | [Franklin](https://github.com/daggerok/Franklin) |
| Global X | globalxetfs.com Next.js catalog and fund pages + dated full-holdings CSV | [Global-X](https://github.com/daggerok/Global-X) |
| Goldman Sachs | am.gs.com fund data API (catalog, fund details, daily full holdings) + SEC EDGAR N-PORT-P holdings fallback | [Goldman-Sachs](https://github.com/daggerok/Goldman-Sachs) |
| Invesco | invesco.com fund pages and sitemap + official Invesco fund API (monthly returns, NAV, AUM, yields, daily holdings, expense ratio) + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Invesco](https://github.com/daggerok/Invesco) |
| iShares | iShares (BlackRock) product workbooks | [iShares](https://github.com/daggerok/iShares) |
| JPMorgan | am.jpmorgan.com fund explorer + product-data JSON | [JPMorgan](https://github.com/daggerok/JPMorgan) |
| NEOS | neosfunds.com lineup table + official fund pages + daily holdings CSV | [Neos](https://github.com/daggerok/Neos) |
| Northern Trust | etfs.ntam.northerntrust.com funds list + per-fund CSV/JSON downloads | [Northern-Trust](https://github.com/daggerok/Northern-Trust) |
| Pacer ETFs | paceretfs.com product catalog and fund pages (Cloudflare WAF; r.jina.ai proxy fallback) + SEC EDGAR N-PORT-P (Pacer Funds Trust) + Yahoo Finance history/dividends | [Pacer](https://github.com/daggerok/Pacer) |
| Parametric | eatonvance.com ETF catalog and Parametric product pages + SEC EDGAR N-PORT-P holdings + Yahoo Finance history/dividends | [Parametric](https://github.com/daggerok/Parametric) |
| ProShares | proshares.com ETF finder + fund pages + official data host | [ProShares](https://github.com/daggerok/ProShares) |
| Schwab | schwabassetmanagement.com product pages + CSV exports | [Schwab](https://github.com/daggerok/Schwab) |
| SP Funds | sp-funds.com homepage catalog, fund pages and daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [SP-Funds](https://github.com/daggerok/SP-Funds) |
| SPDR | SSGA / State Street public feeds | [SPDR](https://github.com/daggerok/SPDR) |
| Sprott ETFs | sprottetfs.com fund pages + SEC EDGAR N-PORT-P (Sprott Funds Trust) + Yahoo Finance history/dividends | [Sprott](https://github.com/daggerok/Sprott) |
| Tema ETFs | Tema official fund pages + dated daily holdings CSV; SEC EDGAR N-PORT-P holdings fallback only + Yahoo Finance price/history/dividend fallback | [Tema](https://github.com/daggerok/Tema) |
| Themes ETFs | themesetfs.com catalog + daily holdings CSV + Yahoo Finance history/dividends + SEC N-PORT-P holdings fallback | [Themes](https://github.com/daggerok/Themes) |
| VanEck | vaneck.com ETF finder + product pages | [VanEck](https://github.com/daggerok/VanEck) |
| Vanguard | Vanguard product pages + SEC EDGAR N-PORT-P | [Vanguard](https://github.com/daggerok/Vanguard) |
| VictoryShares | VCM VictoryShares catalog and product JSON + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance adjusted-market-price history | [VictoryShares](https://github.com/daggerok/VictoryShares) |
| WisdomTree | WisdomTree product table + SEC EDGAR N-PORT-P + Yahoo Finance | [WisdomTree](https://github.com/daggerok/WisdomTree) |
| Xtrackers | Official DWS catalog/US sitemap + PDP/XLSX + SEC N-PORT-P holdings fallback + Yahoo Finance daily prices/history/dividends | [Xtrackers](https://github.com/daggerok/Xtrackers) |

## License

[MIT - same as all sibling ETF repositories.](./LICENSE)

Vanguard® and the fund names/tickers referenced here are trademarks of The Vanguard Group, Inc. This is an independent, unofficial tool; it is not affiliated with, endorsed by, or sponsored by Vanguard. All data is reproduced from Vanguard's own public fund pages, public SEC EDGAR filings and Yahoo Finance for research purposes. All other trademarks, including index names, are the property of their respective owners.
