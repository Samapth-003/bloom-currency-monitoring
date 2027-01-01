# Bloom Currency Monitoring

Function 14 of Bloom, a set of separate tools for Indian markets. This one works entirely on its own.

The rupee against major currencies, the true cost of sending or receiving money, and cover for importers and exporters.

## What it does

- Rupee rates with daily to yearly changes, range and volatility, and rates between foreign currencies
- Converter between any two currencies
- Full cost of sending money abroad or receiving it: bank margin, GST on money changing, fees and tax collected at source
- Fair forward rate from the two interest rates
- Number of NSE futures lots needed to cover a payment, with results at different rates

## Use it

**On a phone, tablet or computer.** Serve this folder from any web host, GitHub Pages included, and open `index.html`. Your browser can install it to the home screen, and it keeps working offline. Files you load stay on your device.

**On your own computer.** With Node 22.13 or newer and nothing to install:

```sh
npm start        # opens a local server and prints its address
npm test
node cli.js src/sample.json
```

Opening `index.html` by double-clicking does not work, because browsers block script modules on `file://` pages. Use `npm start`.

**From code.**

```js
import { run } from "./src/index.js";
const { summary, records, notes } = run(input);
```

`input` is `{ quotes }`, function 01 records for `FX:USDINR`, `FX:EURINR`, `FX:GBPINR` and `FX:JPYINR`. The yen is quoted for 100 units. `convert`, `forward`, `transfer`, `gstOnExchange`, `tcs` and `hedge` can be imported on their own.

## Data

The page opens with sample data: invented companies, prices and events, always labelled. Load daily rates as CSV.

## Rules and rates

`src/rules.js` holds lot sizes, the GST slabs, the tax collected at source by purpose and date, and starting interest rates.

## Files

| Path | Holds |
|---|---|
| `src/index.js` | The calculations. No network, storage or clock |
| `src/rules.js` | Dated rates and contract terms, each with its source |
| `src/page.js` | The page |
| `src/lib.js`, `src/kit.js`, `src/kit.css` | File reading, statistics, forms and charts |
| `shared/` | Unmodified copies of the Bloom contract files |
| `server.js` | Optional server for the Bloom dashboard (`POST /v2/run`) |
| `test/` | Tests, including published worked examples where there are any |

For study and record keeping. Not investment or tax advice. It places no orders.
