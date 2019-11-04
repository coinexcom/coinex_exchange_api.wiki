## Order API

* #### Acquire Order

```
#Example

#Request
{
  "method":"order.query",
  "params":[
    "BTCBCH",  # market
    0,         # side, 0 no limit, 1 sell, 2 buy
    0,         # ofsset
    10         # limit
    ],
  "id":15
}

#Response
{
  "error": null, 
  "result": {
    "limit": 10,
    "offset": 0,
    "total": 1,
    "records": [
      {
        "amount": "1",
        "ctime":1513735851.478356,     # create time
        "deal_fee": "0.0001",
        "deal_money": "3.04",
        "deal_stock": "0.03", 
        "id": 51880,
        "left": "0.97",
        "maker_fee": "0",
        "market": "BTCBCH",
        "mtime": 1513735851.478364,   # modify time
        "price": "9",
        "side": 2,                    # 1 sell, 2 buy.
        "source": "api.v1",
        "taker_fee": "0.001", 
        "type": 1,                    # 1 limit order, 2 market order.
        "user":5                   # user id,
        
      }
    ]
  },
  "id": 15
 }
 ```
 
* #### Subscribe Order

```
#Example

#Request

{
  "method":"order.subscribe",
  "params":["BTCBCH"], # market list
  "id":15
}

#notify
{
  "method": "order.update", 
  "params": [
   3,      #event: event type，Integer, 1: PUT, 2: UPDATE, 3: FINISH
   [{
        "amount": "1",
        "ctime":1513735851.478356,
        "deal_fee": "0.0001",
        "deal_money": "3.04",
        "deal_stock": "0.03",
        "ftime":1513735851.478364,
        "id": 51880,
        "left": "0.97",
        "maker_fee": "0",
        "market": "BTCBCH",
        "mtime": 1513735851.478364,
        "price": "9",
        "side": 2,  # 1 sell, 2 buy.
        "source": "api.v1",
        "taker_fee": "0.001", 
        "type": 1, # 1 limit order, 2 market order.
        "user":5, 
        "last_deal_amount": "0",      # last amount of order deal
        "last_deal_price": "0"        # last price of order deal
      }]
  ], 
  "id": null
}
```