# Acquire Option Market Information

* Request description: Acquire option market detail information
* Request type: GET
* Signature required: No
* Request Url:[https://api.coinex.com/v1/option/detail](https://api.coinex.com/v1/option/detail)

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | area_type| String | area type |
  | contract_percent | String | contract percent |
  | exercise_price | String | exercise price |
  | leaset_amount | String | trading least amount |
  | margin_coin_type | String | pricing coin name |
  | option_position | String | future coin name |
  | option_type | String | option direction |
  | market_type | String | market type |
  | margin_percent | String | margin percent|


```
# Request
GET https://api.coinex.com/v1/option/detail
# Response
{
    "code": 0,
    "data": [
        {"area_type":"BTCUSDT",
         "contract_percent":"1",
         "exercise_price":"3000",
         "least_amount":"0.0001",
         "margin_coin_type":"BTC",
         "option_position":"11",
         "option_type":"up",
         "market_type": "BTCUSDT190808C3000",
         "margin_percent": "1"
         },
         ...
    ],
    "message": "Ok"
}
```