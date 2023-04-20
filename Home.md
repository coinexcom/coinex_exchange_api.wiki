# CoinEx Quantitative Trading API Introduction

Please kindly be noted that this document is no longer applicable. For the latest version, please visit our website through the link ‘[coinex_api_doc](https://viabtc.github.io/coinex_api_en_doc/)’.
With the open and simple CoinEx API, you can now build your own trading tools to achieve a more effective trading strategy.
We appreciate your attention and hope that our updated document provides you with better help and guidance. If you have any questions, please don’t hesitate to email our CS Team at [support@coinex.com](mailto:support@coinex.com).


Open and simple, CoinEx API makes sure that you can build your own trading tools to achieve a more effective trading strategy. CoinEx API is now available for these features:

## Perpetual API documentation

[Perpetual HTTP API documentation](https://github.com/coinexcom/coinex_perpetual_api/blob/master/perpetual_http_api.md)

[Perpetual WebSocket API documentation](https://github.com/coinexcom/coinex_perpetual_api/blob/master/perpetual_websocket_api.md)

### HTTP API Introduction
* [API Invocation Description (**Must Read**)](012security_authorization)<br>
* [Code Error Description](013error_code)<br>

**Common API**
* [Acquire Currency Rate](070currency_rate)<br>
* [Acquire Asset Config](071asset_config)<br>
* [Acquire Site Maintain Info](https://github.com/coinexcom/coinex_exchange_api/wiki/Acquire-Site-Maintain-Info)<br>

**Market API**
* [Acquire Market List](020market)<br>
* [Acquire Market Statistics](021ticker)<br>
* [Acquire Market Depth](022depth)<br>
* [Acquire Latest Transaction Data](023deals)<br>
* [Acquire K-Line Data](024kline)<br>
* [Acquire Market Information](025marketinfo)<br>
* [Acquire Single Market Information](026market_single_info)<br>
* [Acquire AMM Market List](092amm_market_list)<br>

**Account API**
* [Inquire Account Info](060balance)<br>
* [Inquire Margin Account Market Info](067margin_account)<br>
* [Inquire Withdraw List](061get_withdraw_list)<br>
* [Inquire Market Fee](069market_fee)<br>
* [Submit A Withdrawal Order](062submit_withdraw)<br>
* [Cancel Withdraw](064cancel_withdraw)<br>
* [Inquire Deposit List](065get_deposit_list)<br>
* [Transfer between main account and sub account](066sub_account)<br>
* [Transfer between main account and margin account](068margin_transfer)<br>
* [Get deposit address](072get_deposit_address)<br>
* [Generate deposit address](073generate_new_deposit_address)<br>
* [Inquire Sub Account Balance](074sub_account_balance)<br>
* [Inquire Sub Account Balance History](074sub_account_balance_history)<br>
* [Acquire Credit Account Info](100acquire_credit_account_info)<br>
* [Inquire Perpetual Transfer History](099get_transfer_history_list)<br>
* [Inquire Margin Transfer History](0101margin_transfer_history_list)<br>
* [Inquire Investment Transfer History](0102investment_transfer_history_list)<br>

**Trading API**
* [Place Limit Order](031limit_order)<br>
* [Place Multiple Limit Orders](0312limit_batch_orders)<br>
* [Place Market Order](032market_order)<br>
* [Place Stop Limit Order](03111stop_limit_order)<br>
* [Place IOC Order](033IOC_order)<br>
* [Acquire Unexecuted Order List](034pending)<br>
* [Acquire Unexecuted Stop Order List](041stop_pending)<br>
* [Acquire Executed Order List](036finished)<br>
* [Acquire Executed Stop Order List](040stop_finished)<br>
* [Acquire Order Status](037order_status)<br>
* [Acquire Multiple Orders Status](0313batch_orders_status)<br>
* [Acquire Executed Order Detail](0311order_deals)<br>
* [Acquire User Deals](039user_deals)<br>
* [Cancel Order](035cancel)<br>
* [Cancel Multiple Orders](0314cancel_batch)<br>
* [Cancel All Orders](0315cancel_all)<br>


**Margin API**
* [Inquire Margin Account Info](081margin_account)<br>
* [Inquire Margin Account of A Currency](082margin_single_account)<br>
* [Acquire Margin Account Settings](083margin_account_settings)<br>
* [Acquire Margin Account Settings of A Currency](084margin_single_account_settings)<br>
* [Acquire Loan List](085margin_loan_history)<br>
* [Place Loan](086margin_loan)<br>
* [Place Flat](087margin_flat)<br>

**Contract API**
* [Balance Transfer](091balance_transfer)<br>


### WebSocket API Introduction
* [API Invocation Description (**Must Read**)](041request_description)<br>
* [Code Error Description](042error_code)<br>

**System API**
* [Ping](048ping)<br>
* [System Time](049time)<br>

**Market API**
* [Market Status API](053state)<br>
* [Market Depth API](044depth)<br>
* [Latest Transaction API](045deals)<br>
* [K-Line Data API](046kline)<br>

**Trading API**
* [ID Verification API](050id_verification)<br>
* [Asset API](051asset)<br>
* [Order API](052order)<br>

***

If any problems occur when using API, please contact us: support@coinex.com

