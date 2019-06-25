# Inquire Margin Account Market Info

* Request description: Inquire margin market ID map info. 
* Request type: GET  
* Signature required: Yes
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
   "1": "BTCUSDT",    # 1:account_id, BTCUSDT:market
   "2": "BCHUSDT",
   ......
 },
 "message": "Ok"
}
```



