## ID verification 

* #### **用户登录**

```
#example

#Request
{
  "method":"server.sign",
  "params": {
    "access_id": String,
    "authorization": String, sign data, see <<API Invocation Instruction **must read**>>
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

