# ⛽ Gas Tracker — Mini → Volvo V60

Dashboard: https://hlash99.github.io/gas-tracker/

Did switching the daily driver from the 2013 Mini Cooper S to the 2023 Volvo V60 T8 (arrived Aug 24 2026) cut gas use?
Fill-ups come from Monarch; each is converted to estimated gallons using EIA's weekly San Francisco premium
price, which removes the 2026 price spike and tank-size differences.

- `fills.json` — source of truth, kept in the repo only as encrypted `fills.enc.json`. To add a fill:
  `python3 scripts/vault.py open`, edit `fills.json` (date, station, amount, car), `python3 scripts/vault.py seal`,
  then commit `fills.enc.json`.
  Optional per fill: `ppg` (pump price per gallon) or `gallons` from the receipt. When present (or when the
  note says e.g. "at $6.40/gal") the real figure is used instead of the EIA estimate, and the page reports
  how the prices paid compare with EIA's average. An unknown `car` label fails the build instead of being
  silently dropped.
  If the gallons are unknown and shouldn't be estimated, set `"gallons": null`: the dollars still count, the
  gallons stay blank, and the Volvo's gallons-per-30-days rate leaves out that fill and the days it covers.
- `scripts/update.py` — fetches EIA prices, computes gallons and the summary, and writes `data.json`.
- `.github/workflows/refresh.yml` — runs Tuesday to Thursday and whenever `fills.enc.json` changes.

The same data is on the "Gas: Mini vs V60" tab of the Car Stuff Google Sheet.

## How the numbers are made
- Gallons = amount ÷ EIA San Francisco weekly price for the car's grade (premium; regular for the Civic),
  interpolated between the Monday readings either side of the fill date.
- Checks on the headline: the Mini's last six months before the Volvo as a range (weekend fills then could be
  either car), every similar-length Mini stretch measured the same fill-to-fill way, and all cars together
  (no tagging assumptions, actual dollars).
- Fills estimated above the car's tank size are flagged in the log.
- Prices come from EIA's history page, with EIA's API as the backup (a warning on the run says when it was used).
  The API uses the public `DEMO_KEY`; add an `EIA_API_KEY` repo secret to use a free personal key.
- If neither works, the build uses the prices already in `data.json` and still publishes; the page says so
  (`eia_stale`) once a newer week is due. The run fails only when the newest price is over 9 days old.
