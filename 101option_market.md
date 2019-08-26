# Acquire Option Market List

* Request description: Acquire Option Market List 
* Request type: GET  
* Signature required: No 
* Request Url:[https://api.coinex.com/v1/option/market](https://api.coinex.com/v1/option/market)

* Example: 

```
# Request
GET https://api.coinex.com/v1/option/market
# Response
{
    "code": 0,
    "data": [
        "BTCUSDT190808C3000",
        "BTCUSDT190808C4000",
        "ETHUSDT190808C40",
        "BSVUSDT190808P160"
    ],
    "message": "Ok"
}
```