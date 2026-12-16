# Reference
<details><summary><code>client.<a href="/src/Client.ts">getLatestRates</a>({ ...params }) -> CurrencyfreaksApi.LatestRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the latest exchange rates of all supported currencies, or only the currencies listed in `symbols`. The base is USD unless `base` is given.

**Available on:** all plans. Changing `base` needs a paid plan.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getLatestRates({
    apikey: "YOUR_API_KEY",
    base: "EUR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetLatestRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">convertLatest</a>({ ...params }) -> CurrencyfreaksApi.ConversionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Converts an amount from one currency to another using the latest rate.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.convertLatest({
    apikey: "YOUR_API_KEY",
    from: "USD",
    to: "PKR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.ConvertLatestRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getHistoricalRates</a>({ ...params }) -> CurrencyfreaksApi.HistoricalRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the exchange rates of one past date. Major fiat currencies go back to 1984-11-28. Newer currencies and crypto start from their own listing date, which `/v2.0/historical-data-limits` returns per currency.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getHistoricalRates({
    apikey: "YOUR_API_KEY",
    date: "2026-08-20",
    base: "EUR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetHistoricalRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">convertHistorical</a>({ ...params }) -> CurrencyfreaksApi.ConversionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Converts an amount from one currency to another using the rate of a past date.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.convertHistorical({
    apikey: "YOUR_API_KEY",
    date: "2026-08-20",
    from: "USD",
    to: "PKR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.ConvertHistoricalRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getTimeSeries</a>({ ...params }) -> CurrencyfreaksApi.TimeSeriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the daily historical rates of every day between `startDate` and `endDate`.

**Available on:** Professional plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getTimeSeries({
    apikey: "YOUR_API_KEY",
    startDate: "2026-07-01",
    endDate: "2026-07-07",
    base: "EUR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetTimeSeriesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getOhlcRates</a>({ ...params }) -> CurrencyfreaksApi.OhlcResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the open, high, low and close rate of each currency for one finished day (00:01 to 00:00 UTC), so `close` equals that date's historical rate. Data starts on 2020-04-19.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getOhlcRates({
    apikey: "YOUR_API_KEY",
    date: "2026-11-27",
    base: "EUR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetOhlcRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getFluctuation</a>({ ...params }) -> CurrencyfreaksApi.FluctuationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the start rate, end rate, absolute change and percentage change of each currency between `startDate` and `endDate`.

**Available on:** Professional plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getFluctuation({
    apikey: "YOUR_API_KEY",
    startDate: "2026-07-01",
    endDate: "2026-07-07",
    base: "EUR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetFluctuationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getAverageRates</a>({ ...params }) -> CurrencyfreaksApi.AverageRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the average, minimum and maximum daily rate of each currency between two dates, grouped by month, quarter, year or the whole range. The range can be at most 5 years.

**Available on:** Growth plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getAverageRates({
    apikey: "YOUR_API_KEY",
    startDate: "2026-09-01",
    endDate: "2026-07-07",
    base: "EUR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetAverageRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">convertToIpCurrency</a>({ ...params }) -> CurrencyfreaksApi.IpToCurrencyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds the country of an IPv4 or IPv6 address and converts an amount from `from` into that country's currency at the latest rate. The target currency comes back in the `to` field.

**Available on:** Growth plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.convertToIpCurrency({
    apikey: "YOUR_API_KEY",
    from: "USD",
    ip: "182.186.18.9"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.ConvertToIpCurrencyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getSupportedCurrencies</a>() -> CurrencyfreaksApi.SupportedCurrenciesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every supported currency with its name, country, status, data availability dates and flag icon. Crypto currencies have `countryCode` `Crypto` and metals have `Metal`; both have `countryName` `Global`. No API key needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getSupportedCurrencies();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getCurrencySymbols</a>() -> CurrencyfreaksApi.CurrencySymbolsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the code and full name of every available currency. No API key needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getCurrencySymbols();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getHistoricalDataLimits</a>() -> CurrencyfreaksApi.HistoricalDataLimitsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns, for each currency, the first and last date for which rates exist. Use it to check how far back historical, time series and conversion requests can go. No API key needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getHistoricalDataLimits();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="/src/Client.ts">getOpenRates</a>({ ...params }) -> CurrencyfreaksApi.OpenRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Free daily reference rates for about 170 currencies, blended from 127 central banks and official sources. No signup, no API key, open CORS. Rates are JSON numbers. These are daily rates, not intraday.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.getOpenRates({
    base: "EUR",
    date: "2026-01-15"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CurrencyfreaksApi.GetOpenRatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CurrencyfreaksApiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

