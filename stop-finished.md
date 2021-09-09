# Acquire Unexecuted Plan Order List

* Request description: Acquire Executed Plan Order List. 
* Request type: GET 
* Signature required: Yes
* Rate limit: 100/10s
* Request Header:
  <br>
  authorization:"xxxx" (32-digit capital letters, see generating methods in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/stop/finished](https://api.coinex.com/v1/order/stop/finished)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | market | String | Yes | See <API invocation description·market> |
  | page | Interger | Yes | Page, start from 1|
  | limit | Interger | Yes | Amount per page(1-100) |
  | account_id | Integer | no | main account ID: 0, margin account ID: See < Inquire Margin Account Market Info >, future account ID: See < Inquire Future Account Market Info > |

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | amount | String | order count |
  | order_id| Interger | order no |
  | create\_time | Interger | time when placing order |
  | price | String | order price |
  | stop\_price | String | stop price |
  | fee\_asset| String | fee asset |
  | fee\_discount| String | fee discount |
  | market | String | See <API invocation description·market>|
  | order\_type | String | limit:limit order;<br>market:market order;|
  | type | String | sell: sell order;<br>buy: buy order;|
  | status | String | not\_deal: unexecuted;<br>part\_deal: partly executed;<br>done: executed; |

* Example:

```
# Request
GET https://api.coinex.com/v1/order/stop/finished?page=1&limit=1&market=BTCBCH&access_id=BFFA64957AA240F6BBEA26F4E07EC0D9
# Response
{
  "code": 0,
  "data": {
    "data": [
      {
        "account_id": 0,
        "order_id": 35318105,
        "create_time": 1631153498,
        "amount": "10",               # order count
        "price": "0.52",
        "stop_price": "0.5162",
        "fee_asset": "",
        "fee_discount": "1",
        "market": "CETUSDT",
        "order_type": "limit",
        "type": "sell",
        "status": "active"
      }
    ],
    "curr_page": 1,          # current page rows
    "has_next": false,       # current page
    "count": 1  },           # return in reverse of order time with latest order on top
  "message": "Succeeded"
}
```


