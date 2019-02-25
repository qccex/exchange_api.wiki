# Cancel Order
* Request description: Cancel unexecuted order.
* Request type: GET
* Signature required: Yes
  Request Header: authorization:"xxxx" (32-digit capital letters, see generating methos in <API invocation instruction>)
* Request Url: https://api.api.qccex.io/orders/cancel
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
<td align="left">apikey</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">apikey</td>
</tr>
<tr>
<td align="left">time</td>
<td align="left">Integer</td>
<td align="left">Yes</td>
<td align="left">time is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between `time` and server time can not exceed plus or minus 60s</td>
</tr>
<tr>
<td align="left">market</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">See  </td>
</tr>
<tr>
<td align="left">order_id</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">order no</td>
</tr>
</tbody>
</table>

* Return value description:


* Example:
````````
# Request
Get https://api.api.qccex.io/orders/cancel?order_id=249&market=ETHUSDT&tonce=1513746038&apikey=d9da98eace514a408460de2309c36174

# Response
{
  "status":0,
  "data":{
    "id":249,
    "market":"ETHUSDT",
    "source":"api",
    "type":"limit",
    "side":"buy",
    "user":3,
    "ctime":1535029941.3026,
    "mtime":1535029941.3026,
    "price":"32",
    "amount":"1",
    "left":"1",
    "deal_stock":"0",
    "deal_money":"0",
    "deal_fee":"0"
   }
}