# Acquire Margin Account Settings

* Request description: Get all information of the margin trading coin, including the general maximum loan amount, interest rate. 
* Request type: GET  
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/margin/config](https://api.coinex.com/v1/margin/config)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |
  ｜ market |  String | No | Market Name, It will return single market data | 

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | amount | String | maximum loan amount |
  | day_rate | String | daily interest rate |
  | leverage | Integer | maximum leverage |
   

* Example: 

```
# Request
GET https://api.coinex.com/v1/margin/config?access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205
# Response
{
 "code": 0,
 "data": [
   {
   "market": "BTCUSDT",
   "BTC": {
     "amount": "1.0",
     "day_rate": "0.0001",
     "leverage": 5,
   },
   "USDT": {
     "amount": "500.0",
     "day_rate": "0.0001",
     "leverage": 5,
   },
   ...
 ]
 "message": "Ok"
}
```



