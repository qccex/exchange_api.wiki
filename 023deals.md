# Acquire Latest Transaction Data
* Request description: Acquire latest transaction data，return up to 1000
* Request type: GET
* Signature required: No
* Request Url: https://api.api.qcc977.com/market/deals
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
<td align="left">limit</td>
<td align="left">Interger</td>
<td align="left">No</td>
<td align="left">limit number, max 100</td>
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
<td align="left">id</td>
<td align="left">Interger</td>
<td align="left">Transaction No</td>
</tr>
<tr>
<td align="left">time</td>
<td align="left">Interger</td>
<td align="left">Transaction time(ms)</td>
</tr>
<tr>
<td align="left">amount</td>
<td align="left">String</td>
<td align="left">Transaction amount</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">String</td>
<td align="left">Transaction price</td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">String</td>
<td align="left">buy|sell</td>
</tr>
</tbody>
</table>

* Example:
``````
# Request
GET https://api.api.qccex.io/market/deals?market=ETHUSDT&limit=20
# Response
{
  "status": 0,
  "data": [
    {
      "amount": "0.0001",       # Transaction amount 
      "date": 1494214689,       # Transaction time(s) 
      "time": 1494214689.0067,  # Transaction time(ms)
      "id": 5,                  # Transaction No
      "price": "10.00",         # Transaction price
      "type": "buy"             # Transaction type: buy, sell
    }
  ],
  "msg": "Ok"
}

````````