# Inquire Future Account Market Info

* Request description: Inquire future market ID map info. 
* Request type: GET  
* Signature required: Yes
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
   "10001": "F-BTCUSDT",    # 1:account_id, F-BTCUSDT:market
   "10002": "F-DOTUSDT",
   ......
 },
 "message": "Ok"
}
```

