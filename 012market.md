# Acquire Market List
* Request description: Acquire real-time market data
* Request type: GET
* Signature required: No
* Request Url:https://api.qcc977.com/public/markets
* Example:
``````
# Request
GET https://api.qcc977.com/public/markets
# Response
{
    "status": 0,
    "data": [
        "BTCUSDT",
        "ETHUSDT"
    ]
}
``````