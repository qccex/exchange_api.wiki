# Inquire Account Balance
* Request description: Inquire account asset constructure.
* Request type: GET
* Signature required: Yes
* Request Header:
  authorization:"xxxx"(32-digit capital letters, see generating method in <API invocation instruction>)
* Request Url: https://api.api.qccex.io/account/balance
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
<td align="left">appkey</td>
</tr>
<tr>
<td align="left">time</td>
<td align="left">Integer</td>
<td align="left">Yes</td>
<td align="left">time is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between `time` and server time can not exceed plus or minus 60s</td>
</tr>
</tbody>
</table>

* Return value description:
<table>
<thead>
<tr>
<th align="left">name</th>
<th align="left">description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">frozen</td>
<td align="left">frozen amount</td>
</tr>
<tr>
<td align="left">available</td>
<td align="left">available amount</td>
</tr>
</tbody>
</table>

* Example:
````````
# Request
GET https://api.api.qccex.io/account/balance?apikey=d9da98eace514a408460de2309c36174&time=1513746038
# Response
{
 "status": 0,
 "data": {
   "USDT": {                     # USDTaccount
     "available": "13.60109",   # Available USDT
     "frozen": "0.00000"        # Frozen USDT
   },
   "BTC": {                     # BTC account
     "available": "32590.16",   # Available BTC
     "frozen": "7000.00"        # Frozen BTC
   },
   "ETH": {                     # ETH account
     "available": "5.06000",    # Available ETH
     "frozen": "0.00000"        # Frozen ETH
   }
 },
 "msg": "ok"
}