# Balance Transfer 

* Request description: Balance Transfer between contract and spot account
* Request type: POST 
* Signature required: YES 
* Request Url:[https://api.coinex.com/v1/contract/balance/transfer](https://api.coinex.com/v1/contract/balance/transfer)
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | transfer_side | String | Yes |in or out |
  | coin_type | String | Yes |contract market type |
  | amount | String | Yes | coin amount |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description:

* Example: 
```
# Request
POST https://api.coinex.com/v1/contract/balance/transfer
# Request.Body
{
  "access_id":" BFFA64957AA240F6BBEA26F4E07EC0D9",
  "tonce": 1513746038205,
  "transfer_side": "in",  # in or out
  "coin_type":"BTC",  # coin type
  "amount": "10",
}
# Response
{
 "code": 0,
 "data": {
 },
 "message": "Ok"
}
```
