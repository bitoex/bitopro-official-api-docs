# Get OTC Price
Get otc currency buy and sell price

# Api Request

**`GET` /price/otc/{currency}**

**Parameters:**

| Header | Path | Query | Type   | Required | Description | Default | Range | Example |
| :----- | :--- | :---- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------------- | :------ | :---- | :-------- |
|        | currency |      | string | Yes   |  |  | | btc |

# Api Response

**Response Example:**
```javascript
{
    "currency": "btc",
    "buySwapQuotation": {
        "twd": {
            "pricingCurrency": "twd",
            "exchangeRate": "1130752.513945"
        }
    },
    "sellSwapQuotation": {
        "twd": {
            "pricingCurrency": "twd",
            "exchangeRate": "1107699.219"
        }
    }
}
```
[Back](../summary.md)