## Market depth API

* #### Acquire market depth.

See request count and merge constraint here [Acquire market depth](022depth)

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
    ]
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
      ]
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
      ]
    }
  ], 
  "id": null
}
```