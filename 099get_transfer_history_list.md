# Inquire Transfer History List

* Request description: Inquire Transfer History list. 
* Request type: GET  
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/contract/transfer/history](https://api.coinex.com/v1/contract/transfer/history)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | transfer_type | String | Yes | choices is one of transfer_in or transfer_out. |
  | coin_type | String | No | Coin type, e.g. BCH.  Filter its withdrawal list when the parameter is passed. |
  | start_time | String | No | YY-mm-dd hh:MM for query time start. |
  | end_time | String | No | YY-mm-dd hh:MM for query time end. |
  | page | Interger | No | Page, start from 1 |
  | Limit | Interger | No | Amount per page(1-100) |

* Return value description:

  | name | description |
  | :--- | :--- |
  | amount | operate amount |
  | coin_type | operate coin type |
  | transfer_type | transfer_in or transfer_out |
  | created_at | timestamp of created |
  
* Example: 

```
# Request
GET https://api.coinex.com/v1/contract/transfer/history?access_id=4DA36FFC61334695A66F8D29020EB589&coin_type=BCH
# Response
{
    "code": 0,
    "data": [
        {
        "amount": "0.1",
        "coin_type": "BTC",
        "transfer_type": "transfer_in",
        "created_at": 1624860657
      }
    ],
    "message": "Ok"
}
```



