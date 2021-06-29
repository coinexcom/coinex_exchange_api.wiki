# Get deposit address
> Example:  

```json
{"code":0,
"data":{"coin_address":"0xe2a7a56c420a6fd754b51199b3777d02016ca2ae",
        "create_time":1544791199,
        "deposit_address_id":534363,
        "is_bitcoin_cash":false,
        "status":"pass"},
"message":"\u6210\u529f"}
```

- `GET /balance/deposit/address/<string:coin_type>`
- Need a signature：Yes
- Enquire deposit address

- Request parameters notes

    | Name | Type | Required | Description |
    | :--- | :--- | :--- | :--- |
    | access_id | String | Yes | access_id |
    | tonce | Integer | Yes | Millisecond timestamp with an acceptable error range of ± 60s from server time |
    | smart_contract_name | Integer | No | If there are multiple chains for a coin, it needs to be specified. |
    | is_split | Integer | No | Use Non-zero value to get a splited format |

    > Currently, the multi-chain coin is USDT, smart_contract_name can be selected as Omni, ERC20, TRC20

    > BTC, smart_contract_name can be selected as CoinExChain, BTC

    > BCH, smart_contract_name can be selected as CoinExChain, BCH

    > USDH, smart_contract_name can be selected as CoinExChain, SLP

    > CET, smart_contract_name can be selected as CoinExChain, ERC20