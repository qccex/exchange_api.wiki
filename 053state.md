## Market status API

* Acquire market status
````
#Example

#Request
{
  "method":"state.query",
  "params":[
    "BTCUSDT",          #1.market: See<API invocation description·market> 
    86400               #2. cycle period，Integer, e.g. 86400 for last 24 hours
  ],
  "id":15
}

#Response
{
  "error": null, 
  "result": {
     "period":86400,  #cycle period
     "last":"430.33", #latest price
     "open":"434.11", #open price
     "close":"430.33", #close price
     "high":"445.68", #highest price
     "low":"420.32",  #lowest price
     "volume":"3624.85992531", #volume
     "deal":"1574489.5181782117"  #value
  },
  "id": 15
 }
````

* Subscribe market 24H status

````
#Example

#Request

{
  "method":"state.subscribe",
  "params":[
    "ETHUSDT"               #1.empty for subscribe all, market: See<API invocation description·market> 
  ],
  "id":15
}

#notify
{
  "method": "state.update", 
  "params": [
       {
        "ETHUSDT": {
           "period":86400,  #cycle period
           "last":"430.33", #latest price
           "open":"434.11", #open price
           "close":"430.33", #close price
           "high":"445.68", #highest price
           "low":"420.32",  #lowest price
           "volume":"3624.85992531" #volume,
           "deal":"1574489.5181782117"  #value
        },
    }
  ], 
  "id": 15
}
````