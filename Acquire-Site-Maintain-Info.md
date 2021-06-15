# Acquire Site Maintain Info

* Request description: Acquire Site Maintain Info (Within thirty minutes)
* Request type: GET 
* Signature required: No
* Request Url:[https://api.coinex.com/v1/common/maintain/info](https://api.coinex.com/v1/common/maintain/info)  
* Request parameter: 
  None
  
  Example:

# Request
GET https://api.coinex.com/v1/common/maintain/info
# Response

## Not in Maintain Mode (Within thirty minutes) 
``` json
{
  "code": 0,
  "data": {
    
  },
  "message": "Success"
}
```
## to be Maintain Mode Within thirty minutes
``` json
{
    "code": 0,
    "data": {
        "end_time": 0,
        "start_time": 1623726060,
        "url": "announcement_url"
    },
    "message": "Success"
}
```
## in Maintain Mode
```json
{
    "code": 5000,
    "data": {
        "end_time": 0,
        "start_time": 1623726060,
        "url": "announcement_url"
    },
    "message": "in maintain mode"
}
```

  