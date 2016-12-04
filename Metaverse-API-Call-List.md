#Metaverse HTTP-API/Json-RPC Call List
##Overview
Metaverse support all [Libbbitcoin original commands](https://github.com/libbitcoin/libbitcoin-explorer/wiki).

Examples: 
* "seed" to genarate one random number
* "fetch-balance" to inquiry balance for mvs addresses

However, MVS has *extended* friend-commands like as how satoshi-bitcoin provide to users.
* "getnewaccount" to create a new account with name/authority for mnemnic-seed
* "gewnewaddress" with a account name, MVS will give you one address based on BIP32/BIP39

But MVS does not support the conception "Account" in original commands.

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
You will work on "/rpc" URI always, then post json
```json
{
	"method":"getnewaccount",
	"params":"accountname accountauth"
}
```

**All Json-RPC call must add accountname,accountauth in HTTP header. **
```
accountname=xxx
accountauth=xxx
```

##Call List

Both Rest-API and Json-RPC get error will response this json format:
```json
{
	"error":"error message display here"
}
```

Authorized with cookie, do not need to post **[$accountname]** field.

* ***getnewaccount***
```
Desc: Create new account
Response: Json
Params:  [$accountname] [$accountauth]
On success:
{
    "mnemonic":"xxx",
    "publickey":"xxx"
}
```

* ***getnewaddress***
```
Desc: Get a new address from a account
Response: text 
params: [$accountname] [$accountauth]
On success:
1CqC5du4Mb1tHjEqfosoLNyY2h6XVgmP4t
```

* ***sendfrom***
```
Desc: For ETP
Response: 
params: [$accountname] [$accountauth] [$address]
```

* ***creasteasset***
```
Desc: For create asset at local
Response: 
params: [$accountname]
```

* ***issuefrom***
```
Desc: For register asset on mvs blockchain
Response:
params: [$address]
```

* ***sendassetfrom***
```
Desc: For send to someone your asset
Response: 
params: [$address]
```

* ***getaccount***
```
Desc: get account info
Response: 
params: [$accountname]
On success:
{
	"name":"xxx",
    "balance":"xxx"
}
```

* ***stop***
* ***start***
* ***setadmin***
* ***getinfo***
* ***getpeerinfo***
* ***ping***
* ***addnode***
* ***getmininginfo***
* ***backupwallet***
* ***importwallet***
* ***lockwallet***
* ***backupaccount***
* ***importaccount***
* ***switchaccount***
* ***listaccounts***
* ***getnewaccount***
* ***getaccount***
* ***lockaccount***
* ***setaccountinfo***
* ***listaddresses***
* ***getnewaddress***
* ***getaddress***
* ***getblock***
* ***signmessage***
* ***verifymessage***
* ***createmultisig***
* ***addmultisigaddress***
* ***validateaddress***
* ***listbalances***
* ***getbalance***
* ***getaddressbalance***
* ***getaccountbalance***
* ***listtxs***
* ***gettx***
* ***getaddresstx***
* ***getaccounttx***
* ***send***
* ***sendmore***
* ***sendfrom***
* ***sendwithmsg***
* ***sendwithmsgfrom***
* ***listassets***
* ***getasset***
* ***getaddressasset***
* ***getaccountasset***
* ***createasset***
* ***issue***
* ***issuefrom***
* ***issuemore***
* ***issuemorefrom***
* ***sendasset***
* ***sendassetfrom***
* ***getdid***
* ***setdid***
* ***sendwithdid***
* ***settxfee***


##Original commands
See [Libbbitcoin original commands](https://github.com/libbitcoin/libbitcoin-explorer/wiki).