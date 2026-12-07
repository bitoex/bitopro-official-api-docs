# Get Trading Pair Info

Get a list of pairs available for trade.

# Api Request

**`GET` /provisioning/trading-pairs**

# Api Response

**Response Example:**

```javascript
{
  "data": [
    {
      "pair": "btc_twd",
      "base": "btc",
      "quote": "twd",
      "basePrecision": "8",
      "quotePrecision": "0",
      "minLimitBaseAmount": "0.0001",
      "maxLimitBaseAmount": "100000000",
      "minMarketBuyQuoteAmount": "190",
      "orderOpenLimit": "200",
      "maintain": false,
      "orderBookQuotePrecision": "0",
      "orderBookQuoteScaleLevel": "5",
      "amountPrecision": "4"
    },
    {
      "pair": "ape_usdt",
      "base": "ape",
      "quote": "usdt",
      "basePrecision": "8",
      "quotePrecision": "4",
      "minLimitBaseAmount": "1",
      "maxLimitBaseAmount": "10000000",
      "minMarketBuyQuoteAmount": "5",
      "orderOpenLimit": "200",
      "maintain": false,
      "orderBookQuotePrecision": "4",
      "orderBookQuoteScaleLevel": "4",
      "amountPrecision": "4"
    }
  ]
}
```
[Back](../summary.md)