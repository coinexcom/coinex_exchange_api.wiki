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
        "USDT_to_USD": "1.00003078",
        "USDC_to_USD": "1",
        "TUSD_to_USD": "1",
        "PAX_to_USD": "1",
        "BTC_to_USD": "34934.26524358",
        "BCH_to_USD": "525.72618135",
        "ETH_to_USD": "2128.28550661",
        "CET_to_USD": "0.05444967"
    },
    "message": "Success"
}
```