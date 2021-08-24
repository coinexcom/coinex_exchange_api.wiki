# Acquire Site Maintain Info

* Request description: Acquire Site Maintain Info
* Request type: GET 
* Signature required: No
* Request Url:[https://api.coinex.com/v1/common/maintain/info](https://api.coinex.com/v1/common/maintain/info)  
* Request parameter: 
  None
  
  Example:

# Request
GET https://api.coinex.com/v1/common/maintain/info
# Response

## No scheduled maintenance within 30 mins
``` json
{
  "code": 0,
  "data": {
    
  },
  "message": "Success"
}
```
## Scheduled maintenance within 30 mins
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
## Under maintenance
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

  