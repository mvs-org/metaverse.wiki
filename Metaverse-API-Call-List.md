#Metaverse HTTP-API/Json-RPC Call List
##Overview
Metaverse support all [Libbbitcoin original commands](https://github.com/libbitcoin/libbitcoin-explorer/wiki).

Examples: 
* "seed" to genarate one random number
* "fetch-balance" to inquiry balance for mvs addresses

However, MVS has *extended* friend-commands like as how satoshi-bitcoin provide to users.
* "getnewaccount" to create a new account with name/authority for mnemnic-seed
* "gewnewaddress" with a account name, MVS will give you one address based on BIP32/BIP39

##Websocket 
MVS support websocket communication for command-line.
Actually Users don't need to call mvs-cli right now.

(示意图)

MVS will support flush blockchain data run-time via websocket in future.

##Restful-API
Now MVS doesn't support Restful-API because of MVS compatiblity for Bitcoin APIs ('getaddress' is not Restful).

However, MVS support [**GET/ POST/ DELETE/ PUT**] methods, It will move to Restful-API in future aslo.
So, We recommend to use POST method for all commands in present.

All HTTP-API must use URI **"api"** at front.
#### Json-Response Instance:
1. if we use mvs-cli will be
```shell
mvs-cli getnewaccount accountname accountauth
```
2. Now we use http request on "***api/getnewaccount***"
Request Header must be:
```http
Content-Type:application/x-www-form-urlencoded; charset=UTF-8
```
use jQuery-ajax:
```javascript
url: '/api/getnewaccount',
type: 'POST',
dataType: 'json',
data: { params: $('#paramsinput').val() },
```
to post x-www-form-urlencoded:
```
params=accountname accountauth
```

Response:
```json
{
  "mnemonic": "end indicate drama sail sell visit great race setup street bomb island opinion bracket panther scan chief squeeze retire meat park begin tongue frozen",
  "publickey": "xpub661MyMwAqRbcGcB68kBJE9HfTgQj6XAY1GHigwR56XAvNgMWFXenaZ1qLJMZkkMt1thF5HGhKnveLgQk7zzge9ctynEzf2ukDiLdZxdrgkV"
}
```

#### Text-Response Instance:
Request Header must be:
```http
Content-Type:application/x-www-form-urlencoded; charset=UTF-8
```
use jQuery-ajax:
```javascript
url: '/api/ec-new',
type: 'POST',
dataType: 'text',
data: { params: $('#paramsinput').val() },
```
to post x-www-form-urlencoded:
```
params=c4e21a62c14736909f0240271907d6c796ec41f23bd023964924cde6bd941616
```
Response using **text, not Json**:
```
18f8ec52dae35800e5f69de662b738f846c9897220b6e304f0d445fce8d45b97
```
Post-man executing graph:
(示意图)

##Json-RPC 
All Json-RPC must use URI **"rpc"** at front.
Actually Json-RPC is similar with Rest-API
You will work on "/rpc/" URI always, then post json
```json
{
	"method":"getnewaccount",
	"params":"accountname accountauth"
}
```

##Call List

Both Rest-API and Json-RPC get error will response this json format:
```json
{
	"error":"error message display here"
}
```

* ***getnewaccount***
create new account
Json response
params: 
```
[$accountname] [$accountauth]
```
on success:
```json
{
    "mnemonic":"xxx",
    "publickey":"xxx"
}
```

* ***getnewaddress***

get a new address from a account
text respone
params:
```
[$accountname]
```
on error: format same as  getnewaccount
on success:
```
1CqC5du4Mb1tHjEqfosoLNyY2h6XVgmP4t
```

* ***sendfrom***

For ETP
params:
```
[$accountname] [$accountauth] [$address]
```
* ***creasteasset***

For create asset at local
```
[$accountname]
```
* ***issuefrom***

For register asset on mvs blockchain
```
[$accountname] [$accountauth] [$address]
```
* ***sendassetfrom***

For send to someone your asset
```
[$accountname] [$accountauth] [$address]
```

* ***getaccount***

get account info
```
[$accountname]
```
```json
{
	"name":"xxx",
    "balance":"xxx"
}
```


##Original commands
See [Libbbitcoin original commands](https://github.com/libbitcoin/libbitcoin-explorer/wiki).