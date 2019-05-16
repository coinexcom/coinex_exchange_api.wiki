# Acquire Currency Rate

* Request description: acquire currency rate
* Request type: GET 
* Signature required: No
* Request Url:[https://api.coinex.com/v1/common/currency/rate](https://api.coinex.com/v1/common/currency/rate)  
* Request parameter: 
  None
  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | rate | String | currency rate |


* Example: 

```
# Request
GET https://api.coinex.com/v1/common/currency/rate
# Response
{
    "code": 0,
    "data": {
        "BCH_to_USD": {
            "rate": "1557.83670906"
        },
        "BTC_to_USD": {
            "rate": "9342.2889664"
        },
        "CET_to_USD": {
            "rate": "0.08061917"
        },
        "ETH_to_USD": {
            "rate": "139.52287566"
        },
        "GUSD_to_USD": {
            "rate": "1"
        },
        "PAX_to_USD": {
            "rate": "1"
        },
        "TUSD_to_USD": {
            "rate": "1"
        },
        "USDC_to_USD": {
            "rate": "1"
        },
        "USDT_to_USD": {
            "rate": "1.00239152"
        }
    },
    "message": "Ok"
}
```