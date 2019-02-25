# Acquire Order Status
* Request description: Acquire order status.
* Request type: GET
* Signature required: Yes
* Request Header: 
  authorization:"xxxx" (32-digit capital letters, see generating methos in <API invocation instruction>)
* Request Url: https://api.api.qccex.io/orders/order_detail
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
<td align="left">See <API invocation description·market> </td>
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
<td align="left">id</td>
<td align="left">Interger</td>
<td align="left">Yes</td>
<td align="left">order no</td>
</tr>
<tr>
<td align="left">ctime</td>
<td align="left">Interger</td>
<td align="left">Yes</td>
<td align="left">time when placing order</td>
</tr>
<tr>
<td align="left">ftime</td>
<td align="left">Interger</td>
<td align="left">Yes</td>
<td align="left">time when filled order</td>
</tr>
<tr>
<td align="left">market</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">See <API invocation description·market></td>
</tr>
<tr>
<td align="left">source</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">api|web</td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">limit:limit order;<br/>market:market order;</td>
</tr>
<tr>
<td align="left">side</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">sell: sell order;<br/>buy: buy order;</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">order price</td>
</tr>
<tr>
<td align="left">amount</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">order count</td>
</tr>
<tr>
<td align="left">deal_stock</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">count</td>
</tr>
<tr>
<td align="left">deal_money</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">executed value</td>
</tr>
<tr>
<td align="left">deal_fee</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">transaction fee</td>
</tr>
<tr>
<td align="left">state</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">submitted: unexecuted;<br/>partial_filled: partly executed;<br/>filled: executed;<br/>
To guarantee server performance, all cancelled unexecuted orders will be deleted.</td>
</tr>
</tbody>
</table>

* Example:
````````
# Request
GET https://api.api.qccex.io/orders/order_detail?apikey=d9da98eace514a408460de2309c36174&market=BTCUSDT&order_id=11&time=1513746038

# Response
{
  "status":0,
  "data":{
     "id":11,
     "ctime":1534587745.3841,
     "ftime":1534588468.4087,
     "user":3,
     "market":"BTCUSDT",
      "source":"api",
      "type":"limit",
      "side":"buy",
      "price":"1000",
      "amount":"0.2", 
      "deal_stock":"0.011",
      "deal_money":"11",
      "deal_fee":"0.000011",
      "state":"filled"
  }
}