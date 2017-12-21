## Price API

* #### **Acquire latest order price**

```
#example

#Request
{
  "method":"price.query",
  "params":[
    "BTCBCH"               #1.market: See<API invocation description·market> 

  "id":15
}

#Response
{
  "error": null,
  "result": "12.67",  #latest order price
  "id": 15
}
```

* #### **Subscribe latest order price**

```
#example

#Request
{
  "method":"price.subscribe",
  "params":[
    "BTCBCH"               #1.market list:See<API invocation description·market> , subscription for multiple markets is available.
  ],
  "id":15
}

#Notify
{
  "method": "price.update", 
  "params": [
    "BTCBCH",              #1.market: See<API invocation description·market> 
    "12.67"             #2.Latest order price
  ], 
  "id": null
}
```