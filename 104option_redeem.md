# Redeem Option Contract 

* Request description: Redeem Option Contract 
* Request type: POST 
* Signature required: YES 
* Request Url:[https://api.coinex.com/v1/option/redeem](https://api.coinex.com/v1/option/redeem)
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | market_type | String | Yes |market type |
  | amount | String | Yes | contract amount to redeem |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description:

* Example: 
```
# Request
POST https://api.coinex.com/v1/option/redeem?access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205
# Response
{
 "code": 0,
 "data": {
 },
 "message": "Ok"
}
```

* Request description: Acquire Redeem option contract 
* Request type: GET 
* Signature required: YES 
* Request Url:[https://api.coinex.com/v1/option/redeem](https://api.coinex.com/v1/option/redeem)
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | market_type | String | Yes |market type |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |


* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | avai_amount | String | available amount |
  | position_amount | String | available for redeem|

* Example: 
```
# Request
GET https://api.coinex.com/v1/option/redeem?access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205
# Response
{
 "code": 0,
 "data": {
     "avai_amount": "100",
     "position_amount": "100",
 },
 "message": "Ok"
}
```