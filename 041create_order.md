# Create Order
* Request description:create order.
* Request type: GET
* Signature required: Yes
* Request Header:
  authorization:"xxxx" (32-digit capital letters, see generating methos in <API invocation instruction>)
* Request Url: https://api.api.qccex.io/orders/create_order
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
<td align="left">See &lt;API invocation description·market&gt;</td>
</tr>
<tr>
<td align="left">side</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">buy|sell</td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">limit|market</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">String</td>
<td align="left">No</td>
<td align="left">order amount, accurate to 8 decimal places. market order not need price.</td>
</tr>
<tr>
<td align="left">amount</td>
<td align="left">String</td>
<td align="left">Yes</td>
<td align="left">order amount, min. 0.001, accurate to 8 decimal places</td>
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
<td align="left">source</td>
<td align="left">String</td>
<td align="left">api|web</td>
</tr>
</tbody>
</table>


* Example:
``````````
# Request
GET https://api.api.qccex.io/orders/create_order?apikey=d9da98eace514a408460de2309c36174&amount=1&price=32&side=buy&type=limit&market=ETHUSDT&time=1513746038
# Response
{
  "status":0,
  "data":{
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
  }
}
