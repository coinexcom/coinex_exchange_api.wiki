# Acquire Market Data

* Request description: Acquire real-time market data
* Request type: GET 
* Signature required: No
* Request Url:[https://api.coinex.com/v1/market/list](https://api.coinex.com/v1/market/list)  
* Request parameter：

 None 

* Return value description：
  
  
* Example：

```
# Request
GET https://api.coinex.com/v1/market/list
# Response
{
    "code": 0,
    "data": [
        "BTCBCH",
        "LTCBCH",
        "ETHBCH",
        "ZECBCH",
        "DASHBCH"
    ],
    "message": "Ok"
}
```



