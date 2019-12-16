## Market depth API

* #### Acquire market depth.

See request count and merge constraint here [Acquire market depth](022depth)
* result: checksum is a signed integer (32 bit) of full depth data and is for verify the accuracy of depth data, the checksum 
string will be bid1_price:bid1_amount:bid2_price:bid2_amount:ask1_price:ask1_amount:...
if there is no bids, the checksum string will be ask1_price:ask1_amount:ask2_price:ask2_amount...

```
#Example

#Request
{
  "method":"depth.query",
  "params":[
    "BTCBCH",           #1.market: See<API invocation description·market> 
    20,                 #2.limit: Count limit, Integer
    "0"                 #3.interval: Merge，String
  ],
  "id":15
}

#Response
{
  "error": null, 
  "result": {
    "bids": [          #Depth of Buy
      [
        "12.25",       #Buy in price
        "0.0588"       #Buy in count
      ]
    ],
    "asks": [          #Depth of Sell
      [
        "12.94",       #Sell out price
        "0.1524"       #Sell out count
      ]
    ],
    "checksum": 21658179
  },
  "id": 15
 }
```

* #### Subscribe market depth, "depth.subscribe" does not support multi-market in websocket subscription, but "depth.subscribe_multi" support.


```
#Example

#Request

{
  "method":"depth.subscribe",
  "params":[
    "BTCBCH",               #1.market: See<API invocation description·market> 
    5,                      #2.limit: Count limit
    "0"                     #3.interval: Merge，String
  ],
  "id":15
}

#notify
{
  "method": "depth.update", 
  "params": [
    false,                  #Boolean, true: for complete result，false: for update based on latest retrun result
    {                       #Update info
      "bids": [             #Depth of Buy
        [
          "12.25",          #Buy in price
          "0.0588"          #Buy in count
        ]
      ],
      "asks": [             #Depth of Sell
        [
          "12.94",          #Sell out price
          "0.1524"          #Sell out count
        ]
      ],
      "checksum": 21658179
    }
  ], 
  "id": null
}
```


* ### Subscribe market depth, support multi-market in websocket subscription


```
#Example

#Request

{
  "method":"depth.subscribe_multi",
  "params":
  [
    [
      "BTCBCH",               #1.market: See<API invocation description·market> 
      5,                      #2.limit: Count limit
      "0"                     #3.interval: Merge，String
    ],
    [
      "BTCUSDT",              
      5,                      
      "0"                     
    ],
    [
      ...
    ]
  ]
  "id":15
}

#notify
{
  "method": "depth.update", 
  "params": [
    false,                  #Boolean, true: for complete result，false: for update based on latest retrun result
    {                       #Update info
      "bids": [             #Depth of Buy
        [
          "12.25",          #Buy in price
          "0.0588"          #Buy in count
        ]
      ],
      "asks": [             #Depth of Sell
        [
          "12.94",          #Sell out price
          "0.1524"          #Sell out count
        ]
      ],
      "checksum": 21658179
    }
  ], 
  "id": null
}
```

* ### Subscribe full market depth, support full depth data of market in websocket subscription

```
#Example

#Request
{
  "method":"depth.subscribe_full",
  "params":[
    "BTCBCH",           #1.market: See<API invocation description·market> 
    20,                 #2.limit: Count limit, Integer
    "0"                 #3.interval: Merge，String
  ],
  "id":15
}

##notify

[
    true,
    {
        "asks": [
            ["10000.00", "10.00000000"], ["10001.00", "10.00000000"]
        ],
        "bids": [
            ["9999.00", "1.50000000"], 
            ["9998.00", "1.50000000"], 
            ["9997.00", "8.00000000"], 
            ["9996.00", "135.00000000"]
        ],
        "last": "0.10",
        "time": 1574838026364,
        "checksum": 216578179
    },
    "BTCUSDT"],
    "id": null
    },
    "BTCUSDT"
]
```