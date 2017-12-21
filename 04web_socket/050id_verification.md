## ID verification 

* #### Server Sign 

```
#example

#Request
{
  "method":"server.sign",
  "params": {
    "access_id": "4DA36FFC61334695A66F8D29020EB589",
    "authorization": "C6F0DDA352101C2258F992A277397F4A", #sign data
    "tonce": 1513746038205  #for milliseconds spent from Unix epoch to current time and error between tonce and server time can not exceed plus or minus 60s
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

