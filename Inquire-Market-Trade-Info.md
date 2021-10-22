* Request description: Inquire Market Trade Info
* Request type: GET  
* Signature required: No

* Request Url:[https://api.coinex.com/v1/order/market/trade/info](https://api.coinex.com/v1/order/market/trade/info)

* Return value description:

  | name | description |
  | :--- | :--- |
  | depths | param merges, list, e.g. ["1", "0.1"] |
  | is_amm_market | amm market or not amm market |
  | maker_fee_rate | maker fee rate, string, e.g. "0.002" |
  | taker_fee_rate | taker fee rate, string, e.g. "0.002" |


* Example: 

```
# Request
GET https://api.coinex.com/v1/order/market/trade/info?access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205
# Response
{
    "code": 0,
    "data": {
        "ZENUSDT": {
            "depths": [
                "1",
                "0.1",
                "0.01",
                "0.001",
                "0.0001"
            ],
            "is_amm_market": false,
            "maker_fee_rate": "0.002",
            "taker_fee_rate": "0.002"
        }
    },
    "message": "Ok"
}
```