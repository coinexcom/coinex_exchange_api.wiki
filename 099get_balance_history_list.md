# Inquire Balance History List

* Request description: Inquire Balance History list. 
* Request type: GET  
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/balance/coin/withdraw](https://api.coinex.com/v1/balance/coin/withdraw)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | business_type | String | Yes | choices is one of spot or perpetual. |
  | coin_type | String | No | Coin type, e.g. BCH.  Filter its withdrawal list when the parameter is passed. |
  | start_time | Integer | No | Timestamp for query time start. |
  | end_time | Integer | No | Timestamp for query time end. |
  | page | Interger | No | Page, start from 1 |
  | Limit | Interger | No | Amount per page(1-100) |

* Return value description:

  | name | description |
  | :--- | :--- |
  | time | operate time |
  | asset | operate coin type |
  | business | business desc |
  | change | operate numbers |
  
* Example: 

```
# Request
GET https://api.coinex.com/v1/balance/history/?access_id=4DA36FFC61334695A66F8D29020EB589&coin_type=BCH
# Response
{
    "code": 0,
    "data": [
        {
        "user": 1370,
        "account": 0,
        "time": "1629339343.1427331",
        "asset": "BTC",
        "business": "margin_transfer",
        "change": "-100",
        "balance": "7440.99577283",
        "detail": {
          "remark": "margin for transfer",
          "id": 2415
        },
        "display": "Margin Transfer",
        "market": ""
      }
    ],
    "message": "Ok"
}
```



