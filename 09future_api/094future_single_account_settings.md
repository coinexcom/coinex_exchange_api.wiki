# Acquire Future Account Settings of A Currency

* Request description: Get all information of the future trading account of a specific coin, including the maximum loan amount, and maximum leverage. 
* Request type: GET  
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/future/config](https://api.coinex.com/v1/future/config)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | account_id | Integer | market account ID, See <  Inquire Future Account Market Info> |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | amount | String | maximum loan amount |
  | leverage | Integer | maximum leverage |

* Example: 

```
# Request
GET https://api.coinex.com/v1/future/config？access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205&account_id=10001
# Response
{
 "code": 0,
 "data": {
   "market": "F-BTCUSDT",
   "F-BTC": {
     "amount": "1.0",
     "leverage": 5,
   },
   "USDT": {
     "amount": "500.0",
     "leverage": 5,
   },
 },
 "message": "Ok"
}
```



