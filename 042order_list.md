# Acquire Order List
* Request description: Acquire Unexecuted Order List.
* Request type: GET
* Signature required: Yes
* Request Header: 
  authorization:"xxxx" (32-digit capital letters, see generating methos in <API invocation instruction>)
* Request Url: https://api.api.qccex.io/orders/list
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
<td align="left">See </td>
</tr>
<tr>
<td align="left">states</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">submitted:<br/>filled:</td>
</tr>
<tr>
<td align="left">offset</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">offset, offset = (page - 1) * limit</td>
</tr>
<tr>
<td align="left">limit</td>
<td align="left">String</td>
<td align="left">No</td>
<td align="left">Amount per page(1-100)</td>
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
<td align="left">amount</td>
<td align="left">String</td>
<td align="left">order count</td>
</tr>
<tr>
<td align="left">ctime</td>
<td align="left">Interger</td>
<td align="left">time when placing order</td>
</tr>
<tr>
<td align="left">deal_stock</td>
<td align="left">String</td>
<td align="left">count</td>
</tr>
<tr>
<td align="left">deal_amount</td>
<td align="left">String</td>
<td align="left">count</td>
</tr>
<tr>
<td align="left">deal_fee</td>
<td align="left">String</td>
<td align="left">transaction fee</td>
</tr>
<tr>
<td align="left">deal_money</td>
<td align="left">String</td>
<td align="left">amount</td>
</tr>
<tr>
<td align="left">left</td>
<td align="left">String</td>
<td align="left">left amount</td>
</tr>
<tr>
<td align="left">mtime</td>
<td align="left">Interger</td>
<td align="left">complete time</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">Interger</td>
<td align="left">Order No.</td>
</tr>
<tr>
<td align="left">market</td>
<td align="left">String</td>
<td align="left">See &lt;API invocation description·market&gt;</td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">String</td>
<td align="left">limit:limit order;<br>market:market order;</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">String</td>
<td align="left">order price</td>
</tr>
<tr>
<td align="left">side</td>
<td align="left">String</td>
<td align="left">sell: sell order;<br>buy: buy order;</td>
</tr>
<tr>
<td align="left">state</td>
<td align="left">String</td>
<td align="left">submitted,filled,partial_filled,canceled</td>
</tr>
<tr>
<td align="left">source</td>
<td align="left">String</td>
<td align="left">api|web</td>
</tr>
</tbody>
</table>

* Example:
````````
# Request
GET https://api.api.qccex.io/orders/list?apikey=d9da98eace514a408460de2309c36174&market=ETHUSDT&states=submitted&offset=0&limit=20&time=1513746038

# Response
{
  "status":0,
  "data":[{
	"id":206,
	"market":"ETHUSDT",
	"type":"limit",
	"side":"buy",
	"user":3,
	"ctime":1534927873.5524,
	"mtime":1534927873.5524,
	"price":"32",
	"amount":"1",
	"left":"1",
	"deal_stock":"0",
	"deal_money":"0",
	"deal_fee":"0"
        "state":"submitted",   # order state:  submitted,filled,partial_filled,canceled
  }]
}
