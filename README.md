# CurrencyFreaks Node.js SDK

[![npm](https://img.shields.io/npm/v/@currencyfreaks/sdk)](https://www.npmjs.com/package/@currencyfreaks/sdk)

The official Node.js / TypeScript SDK for the [CurrencyFreaks API](https://currencyfreaks.com): latest and historical exchange rates for 1000+ fiat currencies, cryptocurrencies and metals, plus currency conversion, time series, fluctuation, OHLC, average rates and IP to currency.

- Every request and response is typed
- Works in Node.js 18+ with ESM or CommonJS, and has no runtime dependencies
- Retries, timeouts and typed errors come built in
- Includes the free [Open Rates API](https://currencyfreaks.com/open-rates-api)

## Install

```sh
npm install @currencyfreaks/sdk
```

## Quick start

Sign up at [currencyfreaks.com](https://currencyfreaks.com/signup) to get an API key, then:

```ts
import { CurrencyfreaksApiClient } from "@currencyfreaks/sdk";

const client = new CurrencyfreaksApiClient();
const apikey = process.env.CURRENCYFREAKS_API_KEY!;

const latest = await client.getLatestRates({ apikey, symbols: ["EUR", "GBP", "PKR"] });
console.log(latest.rates); // { EUR: '0.932662', GBP: '0.782197', PKR: '276.028723' }

const conversion = await client.convertLatest({ apikey, from: "USD", to: "PKR", amount: 100 });
console.log(conversion.convertedAmount); // 27602.872
```

Pass the API key as `apikey` on each call. The client holds no key. Keep the key on your server, and never ship it in browser or mobile code.

## Methods

| Method | What it returns | API key |
|---|---|---|
| `getLatestRates({ apikey, base?, symbols? })` | Latest rates of all currencies, or only `symbols` | yes |
| `getHistoricalRates({ apikey, date, base?, symbols? })` | Rates on a past date | yes |
| `getTimeSeries({ apikey, startDate, endDate?, base?, symbols? })` | Daily rates between two dates (up to 1 year) | yes |
| `getOhlcRates({ apikey, date, base?, symbols? })` | Open, high, low and close on a date | yes |
| `getFluctuation({ apikey, startDate, endDate?, base?, symbols? })` | Start rate, end rate and change between two dates | yes |
| `getAverageRates({ apikey, startDate, endDate?, base?, symbols?, period? })` | Average, min and max rate per `month`, `quarter`, `year` or `total` | yes |
| `convertLatest({ apikey, from, to, amount? })` | An amount converted at the latest rate | yes |
| `convertHistorical({ apikey, date, from, to, amount? })` | An amount converted at a past date's rate | yes |
| `convertToIpCurrency({ apikey, from, ip?, amount? })` | An amount converted to the currency of an IP address (the caller's IP if `ip` is left out) | yes |
| `getSupportedCurrencies()` | Every currency with its name, country, status and date range | no |
| `getCurrencySymbols()` | Currency code to name | no |
| `getHistoricalDataLimits()` | The first and last date with data for each currency | no |
| `getOpenRates({ base?, date? })` | Free daily reference rates from the Open Rates API | no |

- `base` defaults to USD. `symbols` takes an array (`["EUR", "GBP"]`) or a comma-separated string (`"EUR,GBP"`).
- Dates are `YYYY-MM-DD` strings in UTC.
- Some endpoints and parameters need a higher plan. A call your plan does not cover throws `PaymentRequiredError`.

[reference.md](./reference.md) documents every method, parameter and response type.

## Rates are strings

Rates and amounts from `api.currencyfreaks.com` are decimal strings such as `"276.0373896666667"`, so no precision is lost. Convert them when you need numbers:

```ts
const pkr = Number(latest.rates.PKR);
```

Use a decimal library such as `decimal.js` for money math. The Open Rates API returns plain numbers.

## More examples

```ts
// Rates on a past date, with EUR as the base
const past = await client.getHistoricalRates({ apikey, date: "2026-12-01", base: "EUR", symbols: "USD,GBP" });

// Daily rates for a week
const series = await client.getTimeSeries({ apikey, startDate: "2026-12-01", endDate: "2026-12-07", symbols: "PKR" });
for (const day of series.historicalRatesList) console.log(day.date, day.rates.PKR);

// Monthly average, min and max
const avg = await client.getAverageRates({ apikey, startDate: "2026-09-01", endDate: "2026-11-30", symbols: "PKR", period: "month" });
console.log(avg.averageRatesList[0].rates.PKR); // { averageRate: "...", minRate: "...", maxRate: "...", days: 30 }

// The visitor's local currency from their IP
const local = await client.convertToIpCurrency({ apikey, from: "USD", ip: "85.214.132.117", amount: 10 });
console.log(local.to, local.convertedAmount); // EUR 9.3266

// Free Open Rates API
const open = await client.getOpenRates({ base: "EUR" });
console.log(open.date, open.rates.USD);
```

## Types

All request and response types live under the `CurrencyfreaksApi` namespace:

```ts
import { CurrencyfreaksApi } from "@currencyfreaks/sdk";

const request: CurrencyfreaksApi.GetLatestRatesRequest = { apikey, symbols: ["EUR"] };
const response: CurrencyfreaksApi.LatestRatesResponse = await client.getLatestRates(request);
```

## Errors

An error response from the API throws a subclass of `CurrencyfreaksApiError`. `body` holds the API's error object.

```ts
import { CurrencyfreaksApi, CurrencyfreaksApiError, CurrencyfreaksApiTimeoutError } from "@currencyfreaks/sdk";

try {
    await client.getLatestRates({ apikey, symbols: "EUR" });
} catch (error) {
    if (error instanceof CurrencyfreaksApi.UnauthorizedError) {
        console.log("Check your API key");
    } else if (error instanceof CurrencyfreaksApi.PaymentRequiredError) {
        console.log("Your plan does not include this endpoint");
    } else if (error instanceof CurrencyfreaksApiTimeoutError) {
        console.log("Request timed out");
    } else if (error instanceof CurrencyfreaksApiError) {
        console.log(error.statusCode, error.body);
    }
}
```

| Status | Error class | Typical cause |
|---|---|---|
| 400 | `BadRequestError` | Missing API key, wrong date format, invalid IP, a range longer than allowed |
| 401 | `UnauthorizedError` | Invalid API key |
| 402 | `PaymentRequiredError` | The endpoint or parameter needs a higher plan |
| 404 | `NotFoundError` | Unknown currency, or no data for that date |
| 429 | `TooManyRequestsError` | Rate limit or request quota reached |
| other | `CurrencyfreaksApiError` | Any other error status, including 5xx |

Network failures and aborted requests also throw `CurrencyfreaksApiError`. Timeouts throw `CurrencyfreaksApiTimeoutError`.

## Retries and timeouts

Requests that fail with 408, 429 or 5xx are retried twice with exponential backoff. Requests time out after 60 seconds. You can change either for the whole client or for one call:

```ts
const client = new CurrencyfreaksApiClient({ maxRetries: 0, timeoutInSeconds: 10 });

await client.getLatestRates({ apikey }, { maxRetries: 3, timeoutInSeconds: 30 });
```

To cancel a request, pass `abortSignal` in the same options object.

## Raw response

```ts
const { data, rawResponse } = await client.getLatestRates({ apikey }).withRawResponse();
console.log(rawResponse.status, rawResponse.headers.get("content-type"));
```

## Links

- [API documentation](https://currencyfreaks.com/documentation)
- [Get an API key](https://currencyfreaks.com/signup)
- [Python SDK](https://github.com/CurrencyFreaks/cf-python-sdk)

This SDK is generated with [Fern](https://buildwithfern.com) from the CurrencyFreaks OpenAPI spec. Please report problems as [issues](https://github.com/CurrencyFreaks/cf-typescript-sdk/issues). Do not open pull requests that change the generated code, because the next generation overwrites it.
