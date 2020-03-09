# Balance Transfer 

* Request description: Get Sub Account Balance
* Request type: GET 
* Signature required: YES 
* Request Url:[https://api.coinex.com/v1/sub_account/balance](https://api.coinex.com/v1/sub_account/balance)
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description:

* Example: 
```
# Request
GET https://api.coinex.com/v1/sub_account/balance
# Request.Params
{
  "access_id":" BFFA64957AA240F6BBEA26F4E07EC0D9",
  "tonce": 1513746038205,
}
# Response
{
    "code": 0, 
    "data": [
        {
            "941": {
                "BTC": {
                    "available": "35.00000000", 
                    "frozen": "0.00000000"
                }, 
                "CET": {
                    "available": "0.00000000", 
                    "frozen": "0.00000000"
                }, 
                ...
            }
        }
    ], 
    "message": "Ok"
}
```
