# Acquire Market Statistics
* Request description: Acquire real-time market data
* Request type: GET
* Signature required: No
* Request Url: https://api.qcc977.com/market/ticker?market=BTCUSDT
* Request parameter:
<table>
<thead>
<tr>
<th align="left">name</th>
<th align="left">type</th>
<th align="left">required</th>
<th align="left">description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">market</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">See&lt;API invocation description·market&gt;</td>
</tr>
</tbody>
</table>

* Return value description:
<table>
<thead>
<tr>
<th align="left">name</th>
<th align="left">type</th>
<th align="left">description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">period</td>
<td align="left">int</td>
<td align="left">period</td>
</tr>
<tr>
<td align="left">last</td>
<td align="left">String</td>
<td align="left">latest price</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">String</td>
<td align="left">24H open price</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">String</td>
<td align="left">24H close price</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">String</td>
<td align="left">24H highest price</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">String</td>
<td align="left">24H lowest price</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">String</td>
<td align="left">24H volume</td>
</tr>
<tr>
<td align="left">deal</td>
<td align="left">String</td>
<td align="left">24H deal</td>
</tr>
</tbody>
</table>

* Example:
````````
# Request
GET https://api.qcc977.com/market/ticker?market=BTCUSDT
# Response
{
  "status": 0,
  "data": {
     "period":86400,
     "last":"0",
     "open":"0",
     "close":"0",
     "high":"0",
     "low":"0",
     "volume":"0",
     "deal":"0"
  },
}
````````