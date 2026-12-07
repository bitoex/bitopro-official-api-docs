# Trade Stream
Trade pushed full data when updated.

# Ws Request
**`GET` wss://stream.bitopro.com:443/ws/v1/pub/trades/{pair}**

**Request**

| Path | Query | Type   | Description                                                                            |
| :--- | :---- | :----- | :------------------------------------------------------------------------------------- |
| pair |       | string | Uppercase string literal of a pair. e.g. `BTC_TWD`                                     |
|      | pairs | string | The same with `pair`, multi pairs are comma-delimited. e.g. `BTC_TWD,ETH_TWD,BITO_USDT` |

# Ws Response

**Response**

| \#   | Field     | Type         | Description                                                           |
| :--- | :-------- | :----------- | :-------------------------------------------------------------------- |
| 0    | event     | string       | String literal for event name                                         |
| 0    | eventID   | string       | event id for debug usage |
| 0    | pair      | string       | Uppercase string underscore-delimited literal of a pair of currencies |
| 0    | timestamp | long integer | Unix Timestamp in milliseconds (seconds * 1000)                       |
| 0    | datetime  | string       | ISO8601 datetime string with milliseconds, in UTC+8. It ends with `Z` but is not UTC time, so use `timestamp` to get the exact time |
| 0    | data      | object array | The latest trades of the pair, up to 100, from the newest             |
| 1    | timestamp | long integer | The time of the trade, as a Unix timestamp in seconds                 |
| 1    | price     | string       | The price of the trade                                                |
| 1    | amount    | string       | The amount of the trade in the base currency, rounded to the decimal places of `amountPrecision` in [Get Trading Pair Info](../../api/v3/public/get_trading_pair_info.md). [Get Trades Data](../../api/v3/public/get_trades_data.md) returns the amount with 8 decimal places |
| 1    | isBuyer   | boolean      | `true` if the taker of the trade is the buyer, `false` if the taker is the seller |



**Response Example with Pair:**

```javascript
GET wss://stream.bitopro.com:443/ws/v1/pub/trades/BTC_TWD

{
  "event": "TRADE",
  "eventID": "dadf4ac1-665a-4f39-a139-ab95da102374",
  "pair": "BTC_TWD",
  "timestamp": 1136185445000,
  "datetime": "2006-01-02T15:04:05.700Z",
  "data": [
    {
      "timestamp": 1136185445,
      "price": "1",
      "amount": "1",
      "isBuyer": false
    },
    {
      "timestamp": 1136185445,
      "price": "1",
      "amount": "1",
      "isBuyer": true
    }
    ...
  ]
}
```

**Response Example with Multiple Pairs:**

```javascript
GET wss://stream.bitopro.com:443/ws/v1/pub/trades?pairs=BTC_TWD,BITO_USDT

{
    "event": "TRADE",
    "eventID": "dadf4ac1-665a-4f39-a139-ab95da102374",
    "pair": "BTC_TWD",
    "timestamp": 1136185445000,
    "datetime": "2006-01-02T15:04:05.700Z",
    "data": [
      {
        "timestamp": 1136185445,
        "price": "1",
        "amount": "1",
        "isBuyer": false
      },
      {
        "timestamp": 1136185445,
        "price": "1",
        "amount": "1",
        "isBuyer": true
      }
      ...
    ]
  },
  {
    "event": "TRADE",
    "eventID": "88038887-1de1-4521-b411-93440156cb41",
    "pair": "BITO_USDT",
    "timestamp": 1136185445000,
    "datetime": "2006-01-02T15:04:05.700Z",
    "data": [
      {
        "timestamp": 1136185445,
        "price": "1",
        "amount": "1",
        "isBuyer": false
      },
      {
        "timestamp": 1136185445,
        "price": "1",
        "amount": "1",
        "isBuyer": true
      }
      ...
    ]
  }
```
[Back](../summary.md)