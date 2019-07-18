# Inquire Margin Account Market Info

* Request description: Inquire margin market ID map info. 
* Request type: GET  
* Signature required: No
* Request Url:[https://api.coinex.com/v1/margin/market](https://api.coinex.com/v1/margin/market)

* Request parameter: 

* Return value description:

* Example: 

```
# Request
GET https://api.coinex.com/v1/margin/market
# Response
{
 "code": 0,
 "data": {
   "BTCUSDT": "1",    # BTCUSDT:market, 1:account ID
   "BCHUSDT": "2",
   ......
 },
 "message": "Ok"
}
```



