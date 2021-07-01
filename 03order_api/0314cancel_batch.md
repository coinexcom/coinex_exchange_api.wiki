# Cancel Multiple Orders

* Request description: cancel multiple orders in the same market, limit up to 100. 
* Request type: DELETE
* Signature required: Yes
* Rate limit: 100/10s
* Request Header:
  authorization:"xxxx" (32-digit capital letters, see generating methos in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/pending/batch](https://api.coinex.com/v1/order/pending/batch?batch_ids=123,234,345&market=BTCBCH&tonce=1513746038205&access_id=BFFA64957AA240F6BBEA26F4E07EC0D9
)
* Request parameter: 
  
  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | batch_ids | String | Yes | Unexecuted multiple order Nos string |
  | market | String | Yes | See <API invocation description·market> |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds since Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |
  | account_id | Integer | No | main account ID: 0, margin account ID: See < Inquire Margin Account Market Info >, future account ID: See < Inquire Future Account Market Info > |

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
  | status | String | cancel: unexecuted;<br>part\_deal: partly executed;<br>done: executed; |
  | taker\_fee\_rate | String | taker fee |
  | type | String | sell: sell order;<br>buy: buy order;|
  | client_id | String | order client id |

* Example:

```
# Request
DELETE https://api.coinex.com/v1/order/pending/batch?batch_ids=123,234,345&market=BTCBCH&tonce=1513746038205&access_id=BFFA64957AA240F6BBEA26F4E07EC0D9

# Response
{
  "code": 0,
  "data": [
      {
        "code": 0,
        "data": {
            "amount": "56.5",              # order count
            "asset_fee": "0.01",            # asset fee       
            "avg_price": "11641.3",        # average order price
            "create_time": 1496798479,     # order placing time 
            "deal_amount": "56.5",         # deal amount
            "deal_fee": "1315.4669122",    # transaction fee
            "deal_money": "657733.4561",   # executed value
            "fee_asset": "BCH",            # fee asset
            "fee_discount": "0.01",        # fee discount
            "id": 300032,                  # order no.
            "left": "0",                   # unexecuted amount
            "maker_fee_rate": "0.001",     # maker rate
            "market": "BTCBCH",            # market
            "money_fee": "0.01",           # money fee
            "order_type": "limit",         # order type: limit: limit order;market: market order;
            "price": "10",                 # order price
            "source_id": "123",            # user-defined no.
            "status": "done",              # order status: done:executed;part_deal:partly executed;not_deal:unexecuted;
            "taker_fee_rate": "0.002",     # taker rate
            "type": "sell",                # order type: sell: sell;buy: buy;
            "client_id": "xxx",            # client_id: return what you give
          },
        "message": "",
      },
  ......
  ]
  "message": "Ok"
}
```
