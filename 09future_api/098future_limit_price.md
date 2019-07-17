# Inquire Future Limit Price

* Request description: Inquire future limit price during Call Auction.
* Request type: GET 
* Signature required: No
* Request Url:[https://api.coinex.com/v1/future/limitprice](https://api.coinex.com/v1/future/limitprice)  

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | account_id | Integer | market account ID, See <  Inquire Future Account Market Info> |
  
* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | pricing_price | String | max buy price |
  | trading_price | String | min sell price |
  
* Example: 

```
# Request
GET https://api.coinex.com/v1/future/limitprice?account_id=10001
# Response
{
    "code": 0,
    "data": {
        "pricing_price": "11.02",
        "trading_price": "0.07",
    },
    "message": "Ok"
}
```
