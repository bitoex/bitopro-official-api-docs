# Ticker Data Stream
Ticker pushed 24hr rollwing window statistics when updated.

# Ws Request
**`GET` wss://stream.bitopro.com:443/ws/v1/pub/tickers/{pair}**

**Request:**

| Path | Query | Type   | Description                                                                            |
| :--- | :---- | :----- | :------------------------------------------------------------------------------------- |
| pair |       | string | Uppercase string literal of a pair. e.g. `BTC_TWD`                                     |
|      | pairs | string | The same with `pair`, multi pairs are comma-delimited. e.g. `BTC_TWD,ETH_TWD,BITO_USDT` |

# Ws Response

**Response:**

| Field           | Type         | Description                                                           |
| :-------------- | :----------- | :-------------------------------------------------------------------- |
| event           | string       | String literal for event name                                         |
| eventID         | string  | event id for debug usage |
| pair            | string       | Uppercase string underscore-delimited literal of a pair of currencies |
| lastPrice       | string       | The price of the latest trade                                         |
| lastPriceUSD    | string       | The price of the latest trade converted to USD, with 4 decimal places. For reference only |
| lastPriceTWD    | string       | The price of the latest trade converted to TWD, with no decimal places. For reference only |
| isBuyer         | boolean      | `true` if the taker of the latest trade is the buyer, `false` if the taker is the seller |
| priceChange24hr | string       | The price change over the last 24 hours, in percent. e.g. `9.18` means +9.18% and `-0.7` means -0.7% |
| volume24hr      | string       | The trading volume in the base currency over the last 24 hours. Both the buy side and the sell side of each trade are counted, so the value is twice the amount traded. The `volume` in [List OHLC Data](../../api/v3/public/get_ohlc_data.md) counts each trade once |
| volume24hrUSD   | string       | `volume24hr` valued in USD, with 4 decimal places. For reference only |
| volume24hrTWD   | string       | `volume24hr` valued in TWD, with no decimal places. For reference only |
| high24hr        | string       | The highest trade price over the last 24 hours                        |
| low24hr         | string       | The lowest trade price over the last 24 hours                         |
| timestamp       | long integer | Unix Timestamp in milliseconds (seconds * 1000)                       |
| datetime        | string       | ISO8601 datetime string with milliseconds, in UTC+8. It ends with `Z` but is not UTC time, so use `timestamp` to get the exact time |

`lastPriceUSD` and `lastPriceTWD` can be `0` for low-priced pairs because of their decimal places. Use `lastPrice` and `volume24hr` for calculations.

The first message of each pair after subscribing may show `high24hr` and `low24hr` equal to `lastPrice`. The following messages show the highest and lowest prices over the last 24 hours. To get them at subscription time, use [Get Ticker Data](../../api/v3/public/get_ticker_data.md).

**Response Example with Pair:**
```javascript
GET wss://stream.bitopro.com:443/ws/v1/pub/tickers/BTC_TWD

{
  "event": "TICKER",
  "eventID": "dadf4ac1-665a-4f39-a139-ab95da102374",
  "pair": "BTC_TWD",
  "lastPrice": "1",
  "lastPriceUSD": "1",
  "lastPriceTWD": "1",
  "isBuyer": true,
  "priceChange24hr": "1",
  "volume24hr": "1",
  "volume24hrUSD": "1",
  "volume24hrTWD": "1",
  "high24hr": "1",
  "low24hr": "1",
  "timestamp": 1136185445000,
  "datetime": "2006-01-02T15:04:05.700Z"
}
```

**Response Example with Multiple Pair:**
```javascript
GET wss://stream.bitopro.com:443/ws/v1/pub/tickers?pairs=BTC_TWD,BITO_USDT

{
    "event": "TICKER",
    "eventID": "dadf4ac1-665a-4f39-a139-ab95da102374",
    "pair": "BTC_TWD",
    "lastPrice": "1",
    "lastPriceUSD": "1",
    "lastPriceTWD": "1",
    "isBuyer": true,
    "priceChange24hr": "1",
    "volume24hr": "1",
    "volume24hrUSD": "1",
    "volume24hrTWD": "1",
    "high24hr": "1",
    "low24hr": "1",
    "timestamp": 1136185445000,
    "datetime": "2006-01-02T15:04:05.700Z"
  },
  {
    "event": "TICKER",
    "eventID": "88038887-1de1-4521-b411-93440156cb41",
    "pair": "BITO_USDT",
    "lastPrice": "1",
    "lastPriceUSD": "1",
    "lastPriceTWD": "1",
    "isBuyer": true,
    "priceChange24hr": "1",
    "volume24hr": "1",
    "volume24hrUSD": "1",
    "volume24hrTWD": "1",
    "high24hr": "1",
    "low24hr": "1",
    "timestamp": 1136185445000,
    "datetime": "2006-01-02T15:04:05.700Z"
  }
```
[Back](../summary.md)
