# Inquire Future Account Market Info

* Request description: Inquire future market ID map info. 
* Request type: GET  
* Signature required: No
* Request Url:[https://api.coinex.com/v1/future/market](https://api.coinex.com/v1/future/market)

* Request parameter: 

* Return value description:

* Example: 

```
# Request
GET https://api.coinex.com/v1/future/market
# Response
{
 "code": 0,
 "data": {
   "F-BTCUSDT": "10001",    # F-BTCUSDT:market, 1:account ID 
   "F-DOTUSDT": "10002",
   ......
 },
 "message": "Ok"
}
```

