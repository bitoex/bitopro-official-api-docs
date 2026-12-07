# Get Ticker Data

The ticker provides a high-level overview of the state of the market. It displays the last traded price, along with the trading volume, the highest and lowest prices, and how much the price has moved over the last 24 hours.

> If you require real-time updates or a high-frequency trading environment, we recommend using the websocket ticker data api. For more details, please refer to this [link](../../../ws/public/ticker_stream.md).

# Api Request

**`GET` /tickers or /tickers/{pair}**

Request `/tickers` for the tickers of all trading pairs, or `/tickers/{pair}` for the ticker of the specified pair.

**Parameters:**

| Header | Path | Query | Type   | Required | Description                                                                                                                  | Default | Range | Example   |
| :----- | :--- | :---- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------------- | :------ | :---- | :-------- |
|        | pair |       | string | No       | The trading pair in format {BASE}_{QUOTE}, Please follow the [link](https://www.bitopro.com/ns/fees) to check the pair list. |         |       | btc\_twd |

# Api Response

The type of `data` depends on whether `pair` is specified:

| Request | Type of `data` | Content |
| :--- | :--- | :--- |
| `GET /tickers/{pair}` | object | The ticker of the specified pair |
| `GET /tickers` | array | The tickers of all trading pairs |

**Response Example (`GET /tickers/btc_twd`):**
```javascript
{
  "data": {
    "pair": "btc_twd",
    "lastPrice": "1596722.00000000",
    "isBuyer": true,
    "priceChange24hr": "9.18",
    "volume24hr": "31.23953550",
    "high24hr": "1680000.00000000",
    "low24hr": "1455000.00000000"
  }
}
```

**Response Example (`GET /tickers`):**
```javascript
{
  "data": [
    {
      "pair": "btc_twd",
      "lastPrice": "1596722.00000000",
      "isBuyer": true,
      "priceChange24hr": "9.18",
      "volume24hr": "31.23953550",
      "high24hr": "1680000.00000000",
      "low24hr": "1455000.00000000"
    },
    {
      "pair": "eth_twd",
      "lastPrice": "49142.00000000",
      "isBuyer": false,
      "priceChange24hr": "5.6",
      "volume24hr": "568.08591604",
      "high24hr": "49646.00000000",
      "low24hr": "42500.00000000"
    }
  ]
}
```

**Response Fields:**

Fields of a ticker, which is `data` for `GET /tickers/{pair}` and each element of `data` for `GET /tickers`.

| Field | Type | Description |
| :--- | :--- | :--- |
| pair | string | The trading pair in lowercase, e.g. `btc_twd` |
| lastPrice | string | The price of the latest trade |
| isBuyer | boolean | `true` if the taker of the latest trade is the buyer, `false` if the taker is the seller |
| priceChange24hr | string | The price change over the last 24 hours, in percent. e.g. `9.18` means +9.18% and `-0.7` means -0.7% |
| volume24hr | string | The trading volume in the base currency over the last 24 hours. Both the buy side and the sell side of each trade are counted, so the value is twice the amount traded. The `volume` in [List OHLC Data](./get_ohlc_data.md) counts each trade once |
| high24hr | string | The highest trade price over the last 24 hours |
| low24hr | string | The lowest trade price over the last 24 hours |

[Back](../summary.md)