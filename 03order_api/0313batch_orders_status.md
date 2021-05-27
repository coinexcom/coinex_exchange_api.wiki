# Acquire Multiple Orders

* Request description: acquire multiple orders status in the same market, limit up to 100. 
* Request type: GET 
* Signature required: Yes
* Rate limit: 100/10s
* Request Header:
  <br>
  authorization:"xxxx" (32-digit capital letters, see generating methos in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/status/batch](https://api.coinex.com/v1/order/status/batch?batch_ids=300021,300022,300033&access_id=F0160AD40BAE4519A3836BFB057BD682&market=BTCBCH)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes |access_id|
  | batch_ids | String | Yes | multiple order nos string |
  | market | String | Yes | See <API invocation description·market> |
  | tonce | Interger | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |
  
* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | amount | String | order count |
  | avg\_price | String | average price |
  | create\_time | Interger | time when placing order |
  | deal\_amount | String | count |
  | deal\_fee | String | transaction fee |
  | deal\_money | String | executed value |
  | finished\_time | Interger | complete time |
  | id | Interger | Order No. |
  | maker\_fee\_rate | String | maker fee |
  | market | String | See <API invocation description·market>|
  | order\_type | String | limit:limit order;<br>market:market order;|
  | price | String | order price |
  | status | String | not\_deal: unexecuted;<br>part\_deal: partly executed;<br>done: executed;<br>cancel: cancelled;<br>To guarantee server performance, all cancelled unexecuted orders will be deleted. |
  | taker\_fee\_rate | String | taker fee |
  | type | String | sell: sell order;<br>buy: buy order;|

* Example: 

```
# Request
GET https://api.coinex.com/v1/order/status/batch?batch_ids=300021,300022,300033&access_id=F0160AD40BAE4519A3836BFB057BD682&market=BTCBCH&tonce=1513746038205

# Response
{
  "code": 0,
  "data":                           # order data
  [
    {
      "code": 0,
      "data": {
        "amount": "1000",                 # order count
        "avg_price": "11782.28",          # average executed price
        "create_time": 1496761108,        # order placing time
        "deal_amount": "1000",            # executed amount
        "deal_fee": "23564.5798468",      # transaction fee
        "stock_fee": "111",               # stock transaction fee
        "money_fee": "222",               # money transaction fee
        "asset_fee": "222",               # asset transaction fee
        "deal_money": "11782289.9234",    # executed value
        "id": 300021,                     # order no.
        "left": "9.4",                    # unexecuted amount
        "maker_fee_rate": "0.001",        # maker fee
        "market": "BTCBCH",               # market
        "order_type": "limit",            # order type
        "price": "7000",                  # order price
        "status": "done",                 # order status
        "taker_fee_rate": "0.002",        # taker fee
        "type": "sell"                    # order type
        },
      "message": "",
     },
    ......
  ]
  "message": "Ok"
}
```
