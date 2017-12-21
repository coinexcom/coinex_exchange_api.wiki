## ID verification 

* #### Server Sign 

```
#example

#Request
{
  "method":"server.sign",
  "params": {
    "access_id": String,
    "authorization": String, sign data
    "tonce":for milliseconds spent from Unix epoch to current time and error between tonce and server time can not exceed plus or minus 60s
  },
  "id": 15,
 }

#Response
{
  "error": null,
  "result": {
    "status": "success"
  },
  "id": 15
}
```

