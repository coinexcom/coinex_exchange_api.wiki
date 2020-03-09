# Balance Transfer History

* Request description: Get Balance History Between Sub Account And Main Account
* Request type: GET 
* Signature required: YES 
* Request Url:[https://api.coinex.com/v1/sub_account/balance/history](https://api.coinex.com/v1/sub_account/balance/history)
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | sub_user_id | Integer | Yes | sub account id |
  | asset | String | Yes | coin type |
  | page | Integer | Option | default 1 |
  | limit | Integer | Option | default 10 |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description:

* Example: 
```
# Request
GET https://api.coinex.com/v1/sub_account/balance/history
# Request.Params
{
  "sub_user_id": 1121,
  "asset": "BTC",
  "page": 1,
  "limit": 10,
  "access_id": "BFFA64957AA240F6BBEA26F4E07EC0D9",
  "tonce": 1513746038205,
}
# Response
{
    "code": 0, 
    "data": [
        {
            "amount": "10", // transfer amount
            "status": "success", // created, deducted, failed, success
            "time": 1583507279,  // unix timestamp, default order by field
            "transfer_side": "in" // in: from main account to sub account, out: from main account to sub account
        }, 
        {
            "amount": "15", 
            "status": "success", 
            "time": 1583507177, 
            "transfer_side": "in"
        }, 
        ...
    ], 
    "message": "Ok"
}
```
