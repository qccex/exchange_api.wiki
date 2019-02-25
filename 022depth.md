# Acquire Market Depth
* Request description: Acquire buy/sell statistics，return up to 20
* Request type: GET
* Signature required: No
* Request Url: https://api.api.qccex.io/market/depth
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
<tr>
<td align="left">level</td>
<td align="left">Interger</td>
<td align="left">No(Default20)</td>
<td align="left">Return amount，range: 5/10/20</td>
</tr>
<tr>
<td align="left">merge</td>
<td align="left">String</td>
<td align="left">NO(default'0')</td>
<td align="left">'0', '0.1', '0.01', '0.001', '0.0001', '0.00001', '0.000001', '0.0000001', '0.00000001</td>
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
<td align="left">asks</td>
<td align="left">Array</td>
<td align="left">Seller depth</td>
</tr>
<tr>
<td align="left">asks[0][0]</td>
<td align="left">String</td>
<td align="left">Order price</td>
</tr>
<tr>
<td align="left">asks[0][1]</td>
<td align="left">String</td>
<td align="left">Order amount</td>
</tr>
<tr>
<td align="left">bids</td>
<td align="left">Array</td>
<td align="left">Buyer depth</td>
</tr>
<tr>
<td align="left">bids[0][0]</td>
<td align="left">String</td>
<td align="left">Order price</td>
</tr>
<tr>
<td align="left">bids[0][1]</td>
<td align="left">String</td>
<td align="left">Order amount</td>
</tr>
</tbody>
</table>

* Example:
````````
# Request
GET https://api.api.qccex.io/market/depth?market=ETHUSDT&level=20&merge=0.01
# Response
{
  "code": 0,
  "data": {
    "asks": [      # Sell Depth
      [
        "10.00",   # Order price
        "0.9999"   # Order amount
      ]
    ],
    "bids": [      # Buy Depth
      [
        "10.00",   # Order price
        "1.0000"   # Order amount
      ]
    ]
  },
}
````````