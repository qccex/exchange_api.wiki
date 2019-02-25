# API Invocation Instruction
1. All requests based on the Https protocol should set the request header information Content-Type as:'application/json’.
1. All input and output data are in JSON format.
1. Visit Root URL: https://api.bddfinex.com
1. Signature is required for Account API and Order API related interfaces. The signature data is placed in the authorization header of the HTTP header and authorization is the signature result string. No signature is required for market API related interfaces.
1. Request submission frequency: 20 times per second per IP (for Order and Account API); no limit on Market API
## Acquire apikey/apisecret
Sign in to Bdd before invoking API and get Acquire apikey/apisecret in Account > Setting -> Api.
> apikey: To mark identity of API invoker<br/>
> apisecret: Key to sign the request parameters<br/>

**Note: apikey/apisecretis equivalent to your account/password. For your asset security, please keep it safe and change it regularly. Once lost, please sign in to Bdd for reset.**

## Generate String To Sign
Request parameters should include apikey and all parameters need to be signed.<br/><br/>
**1. Sort all parameters in alphabetic order.**<br/>
E.g. Relevant parameters of a request are as follows:<br/>
_POST:<br/>_
``````
{
    "apikey": "d9da98eace514a408460de2309c36174",
    "market": "BTCUSDT",
    "side" : "buy",
    "type" : "limit",
    "price": "10",
    "amount": "1.0",
    "time": 1513746038
}; 
``````
_GET:_
``````
apikey=d9da98eace514a408460de2309c36174&market=BTCUSDT&side=buy&type=limit&price=10&amount=1.0&time=1513746038
``````
Sort field names alphabetically as follows: <br/>
_POST:_
````````
{
    "apikey": "d9da98eace514a408460de2309c36174",
    "amount": "1.0",
    "market": "BTCUSDT",
    "price": "10",
    "side" : "buy",
    "time": 1513746038,
    "type: "limit"
}; 
``````````
_GET:_
``````````
amount=1.0&apikey=d9da98eace514a408460de2309c36174&market=BTCUSDT&price=10&side=buy&time=1513746038&type=limit
``````````
 **2. Generate String To Sign**<br/>
Use & match the sorted parameters as follows:
````````
amount=1.0&apikey=d9da98eace514a408460de2309c36174&market=BTCUSDT&price=680&side=buy&time=1513746038&type=limit
````````
Add apisecret to the last string to sign, supposing this is a apisecret: 76fa6ebc2bdb4cacbc8d37d066cec3ee:
````````
amount=1.0&apikey=d9da98eace514a408460de2309c36174&market=BTCUSDT&price=10&side=buy&time=1513746038&type=limit&apisecret=76fa6ebc2bdb4cacbc8d37d066cec3ee
````````
## Use 32-bit MD5 Algorithm Signature
Use MD5 algorithm to encrypt the signature string, convert encrypted result to uppercase, get signature data and put signature data in HTTP Header - authorization:
``````````
authorization: 200875d687145b8e1589fb1562a6a992
``````````

