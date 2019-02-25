## Market depth API

* Acquire market depth,Not support mulit-market in websocket subscription.
 See request count and merge constraint here [Acquire market depth](https://github.com/qccex/exchange_api/wiki/022depth)
````
#Example

#Request
{
  "method":"depth.query",
  "params":[
    "BTCBCH",           #1.market: See<API invocation description·market> 
    20,                 #2.limit: Count limit, Integer
    "0.01"                 #3.interval: Merge，String
  ],
  "id":15
}

#Response
{
  "error": null, 
  "result": {
    "bids": [          #Depth of Buy
      [
        "12.25",       #Buy in price
        "0.0588"       #Buy in count
      ]
    ],
    "asks": [          #Depth of Sell
      [
        "12.94",       #Sell out price
        "0.1524"       #Sell out count
      ]
    ]
  },
  "id": 15
 }
````
* Subscribe market depth
````
#Example

#Request

{
  "method":"depth.subscribe",
  "params":[
    "BTCBCH",               #1.market: See<API invocation description·market> 
    5,                      #2.limit: Count limit
    "0"                     #3.interval: Merge，String
  ],
  "id":15
}

#notify
{
  "method": "depth.update", 
  "params": [
    false,                  #Boolean, true: for complete result，false: for update based on latest retrun result
    {                       #Update info
      "bids": [             #Depth of Buy
        [
          "12.25",          #Buy in price
          "0.0588"          #Buy in count
        ]
      ],
      "asks": [             #Depth of Sell
        [
          "12.94",          #Sell out price
          "0.1524"          #Sell out count
        ]
      ]
    }
  ], 
  "id": null
}
````