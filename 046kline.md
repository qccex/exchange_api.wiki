## K line data API

* Acquire K line data
````

#Request
{
  "method":"kline.query",
  "params":[
    "BTCBCH",         #1.market: See<API invocation description·market>
    1535356380,       #2.start time
    1535376380,       #3.end time
    60                #4.second for each cycle now supports: 1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,1day,3day,1week.
  ],
  "id": 5
}
#Response
{
  "error": null, 
  "result": [
    [
      1496458500, #time 
      "16.65", #opening
      "11.57", #closing
      "17.65", #highest
      "10.57", #lowest
      "1862" #volume
    ]
  ],
  "id": 5
}
````
* Subscribe K line data
````
#Example

#Request
{
  "method":"kline.subscribe",
  "params":[
    "BTCBCH",      #1.market: See<API invocation description·market> 
    60             #2.second for each cycle now supports: 1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,1day,3day,1week.
  ],
  "id": 5
}
#Notify
{
  "method": "kline.update", 
  "params":[
    [
      1496458500, #time 
      "16.65", #opening
      "11.57", #closing
      "17.65", #highest
      "10.57", #lowest
      "862" #volume
    ]
  ],
  "id": null
}
````