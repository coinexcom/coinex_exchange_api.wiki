# Place Flat

* Request description: Repay coins in a future account. 
* Request type: POST  
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/future/flat](https://api.coinex.com/v1/future/flat)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |
  | account_id | Integer | market account ID, See <  Inquire Future Account Market Info> |
  | coin_type | String | Yes | Coin type, e.g. BCH |
  | amount | String | Yes | repay amount |
  | loan_id | Integer | No | borrow ID . all borrowed token under this market will be repay if the field is left blank |

* Return value description:

* Example: 

```
# Request
POST https://api.coinex.com/v1/future/flat?access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205
# Response
{
 "code": 0,
 "data": {
 },
 "message": "Ok"
}
```



