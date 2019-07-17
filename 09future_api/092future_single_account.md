# Inquire Future Account of A Currency

* Request description: Inquire future account asset constructure for a currency. 
* Request type: GET  
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/future/account](https://api.coinex.com/v1/future/account)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | account_id | Integer | market account ID, See < Inquire Future Account Market Info> |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | account_id | Integer | market account ID, See < Inquire Future Account Market Info> |
  | leverage |Integer | maximum leverage |
  | market_type | String | <API invocation description·market> |
  | trading_name | String | trading coin name |
  | pricing_name | String | pricing coin name |
  | future_name | String | future coin name |
  | balance | Object | amount available |
  | frozen | Object | amount frozen(not available) |
  | loan | Object | amount loaned info |
  | can_transfer | String | available transfer amount |
  | warn_rate | String | warn rate |

* Example: 

```
# Request
GET https://api.coinex.com/v1/future/account?access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205&account_id=10001
# Response
{
 "code": 0,
 "data": {
  "F-BTCUSDT": {
   "account_id": 1,
   "leverage": 5,
   "market_type": "F-BTCUSDT",
   "trading_name": "F-BTC",
   "pricing_name": "USDT",
   "future_name": "F-BTC",
   "balance": {                 
     "trading": "13.60109",   
     "pricing": "2590.16"
   },
   "frozen": {                 
     "trading": "0",   
     "pricing": "90.01"
   },
   "loan": {                    # loaned amount info
     "trading": "3.60109",    # trading coin loaned amount
     "pricing": "590.16"       # pricing coin loaned amount
   },
   "can_transfer": "0",
   "warn_rate": "1.21",
  },
 },
 "message": "Ok"
}
```



