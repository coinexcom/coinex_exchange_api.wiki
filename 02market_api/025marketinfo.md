# Acquire Market Information

* Request description: Acquire market detail information
* Request type: GET
* Signature required: No
* Request Url:[https://api.coinex.com/v1/market/info ](https://api.coinex.com/v1/market/info)

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- | 
  | name | String | market name |
  | taker\_fee_rate | String | taker fee |
  | maker\_fee_rate | String | maker fee |
  | min_amount | String | Min. amount of transaction |
  | trading_name | String | tradiing coin type |
  | trading_decimal | Integer | decimal of tradiing coin |
  | pricing_name | String | pricing coin type |
  | pricing_decimal | Integer | decimal of pricing coin |

* Example: 

```
# Request
GET https://api.coinex.com/v1/market/info
# Response
{
  "code": 0,
  "message": "Ok",
  "data":
  {
    "XRPBTC": 
    {
      "taker_fee_rate": "0.001",
      "pricing_name": "BTC",
      "trading_name": "XRP",
      "min_amount": "0.001",
      "name": "XRPBTC",
      "trading_decimal": 8,
      "maker_fee_rate": "0.001",
      "pricing_decimal": 8
    },
    "CETUSDC": 
    {
      "taker_fee_rate": "0.001",
      "pricing_name": "USDC",
      "trading_name": "CET",
      "min_amount": "0.001",
      "name": "CETUSDC",
      "trading_decimal": 8,
      "maker_fee_rate": "0.001",
      "pricing_decimal": 8
    }
  }
}
```
