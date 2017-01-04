#Metaverse HTTP-API/Json-RPC Call List
##Overview
Metaverse support all [Libbbitcoin original commands](https://github.com/libbitcoin/libbitcoin-explorer/wiki).

Examples: 
* "seed" to genarate one random number
* "fetch-balance" to inquiry balance for mvs addresses

However, MVS has *extended* friend-commands like as how satoshi-bitcoin provide to users.
* "getnewaccount" create new account with name/password, mvs give a mnemonic seed for HD account.
* "gewnewaddress" create new address under this account, based on BIP32/BIP39.

Now, we have 2 classes for command interfaces:
* extension-command
support Account, Mining provided by bitcoin.
* original-command
no Account/Mining support provided by libbitcoin.

If use extension-command, must post authorization(account name/account password) to MVS.

##Command-line on websocket
MVS support websocket communication for command-line.
Actually Users don't need to call mvs-cli right now.

(示意图)

MVS will support flush blockchain data run-time via websocket in future.

##Restful-API
Now MVS doesn't support Restful-API because of compatibility for Bitcoin APIs ('getaddress' is not Restful).

However, MVS support [**GET/ POST/ DELETE/ PUT**] methods, It will move to Restful-API in future.
So, We recommend to use POST method for all commands in present.

All HTTP-API must use **"api"** as beginer of URI.
#### Json-Response Instance:
1. if we use mvs-cli will be
```shell
mvs-cli getnewaccount accountname accountauth
```
2. Now we post http request on "***/api/getnewaccount***"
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
  "main-address": "1KEPXppU2fcjoxuZp8MhYaPAvgydPY2Ung"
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
All Json-RPC must use URI **"rpc"** as the front of URI.

Actually Json-RPC is similar with HTTP-API

You will work on "/rpc" URI always, then post json
```json
{
	"method":"getnewaccount",
	"params":"accountname accountauth"
}
```

**All Json-RPC call must add accountname,accountauth in HTTP header.**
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

**Must login first, then post APIs, posting [$accountname] [$accountauth] is unnecessary, excepting "getnewaccount"**
If use command-line with extension-commands, must post [$accountname] [$accountauth]

All commands as below are extension-commands:
---------------------

"params" is always the key
There are space between each paramters in value.

[ ] for required parameters

( ) for optional parameters

* ***getnewaccount***
```
Desc: Create new account for "register" function, must post [$accountname] [$accountauth]
Response: Json
params:  [$accountname] [$accountauth]
On success:
{
    "mnemonic":"xxx",
    "main-address":"xxx"
}
```

* ***getaccount***
```
Desc: get account info
Response: 
params: [$accountname] [$accountauth]
On success:
{
	"name":"x1",
    "mnemonic":"forum super bench parrot duty cliff cannon clump gossip panda other truth cable blossom toast ski thrive violin blood response card mass race corn",
	"hd_index":14,
	"priority":1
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

* ***getaddress***
```
Desc: list all address from this account
Response: 
params: [$accountname] [$accountauth]
Response: json
on success:
{
    "addresses": [
        "1A1pdan1QgE6mASWtPdNdmRNiXGbLtd6st",
        "1MzpeCbAYKXaEjGLcLSqQJSjvRxTQCLdQ6"
    ]
}
```

* ***getbalance***
```
Desc: got total balance from this account
params: [$accountname] [$accountauth]
Response: json
on success:
{
    "total-confirmed": "2320000000000",
    "total-received": "2375000000000",
    "total-unspent": "2320000000000"
}
```

* ***listbalances***
```
Desc: list balance of each address of this account
params: [$accountname] [$accountauth]
Response: json
on success:
{
    "balances": [
        "{\n    \"balance\": {\n        \"address\": \"1A1pdan1QgE6mASWtPdNdmRNiXGbLtd6st\",\n        \"confirmed\": \"0\",\n        \"received\": \"0\",\n        \"unspent\": \"0\"\n    }\n}\n",
        "{\n    \"balance\": {\n        \"address\": \"1MzpeCbAYKXaEjGLcLSqQJSjvRxTQCLdQ6\",\n        \"confirmed\": \"1975000000000\",\n        \"received\": \"1985000000000\",\n        \"unspent\": \"1975000000000\"\n    }\n}\n"
    ]
}
```

* ***send***
```
Desc: send ETP to other account
params: [$accountname] [$accountauth] [$target_address] [$satoshi_amount] ( -f $fee )
Response: json
on success:
{
    "transaction": {
        "hash": "9486cb52db428c267854dd197495263676e0f3c5f122633f78ef39960c7523e0",
        "inputs": [
            {
                "address": "1NyoThWXCRL7ykfN5bYRADtHdi9shAmHtK",
                "previous_output": {
                    "hash": "e87ad5eb94a6936dcb2c86fe97ac219fc2d940f7dcf8658b5fd63f8ec451119d",
                    "index": "0"
                },
                "script": "[ 30450221008c8a6cca1eb51055ea64a1a8ef3aea41cc0637ca50276d1a85a44182be0682c502204172a15a924cc17583a0d0853e0a76493636064b45f62e78f336a3249b93df9d01 ] [ 027dd78b5199d67956dfbeedd7bfc562f87199125ff2c44fd7a6d5df331fa89536 ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "address": "1GRheH1GgrfPc7Dr9DbrqjwG4auj4KSrE3",
                "script": "dup hash160 [ a935cbf118340293e7e8ed4a7a9c6f765ad72ad2 ] equalverify checksig",
                "value": "123123456"
            }
        ],
        "version": "1"
    }
}
```
* ***sendmore***
```
Desc: sendmore ETP to other accounts
params: [$accountname] [$accountauth] [-r $target_address:$satoshi_amount]... ( -f $fee )
Response: json
on success:
{
    "transaction": {
        "hash": "9486cb52db428c267854dd197495263676e0f3c5f122633f78ef39960c7523e0",
        "inputs": [
            {
                "address": "1NyoThWXCRL7ykfN5bYRADtHdi9shAmHtK",
                "previous_output": {
                    "hash": "e87ad5eb94a6936dcb2c86fe97ac219fc2d940f7dcf8658b5fd63f8ec451119d",
                    "index": "0"
                },
                "script": "[ 30450221008c8a6cca1eb51055ea64a1a8ef3aea41cc0637ca50276d1a85a44182be0682c502204172a15a924cc17583a0d0853e0a76493636064b45f62e78f336a3249b93df9d01 ] [ 027dd78b5199d67956dfbeedd7bfc562f87199125ff2c44fd7a6d5df331fa89536 ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "address": "1GRheH1GgrfPc7Dr9DbrqjwG4auj4KSrE3",
                "script": "dup hash160 [ a935cbf118340293e7e8ed4a7a9c6f765ad72ad2 ] equalverify checksig",
                "value": "123123456"
            }
        ],
        "version": "1"
    }
}
```

* ***start***
```
Desc: list balance of each address of this account
params: [$accountname] [$accountauth]
Response: text
on success:
mining started.
```

* ***stop***
```
Desc: list balance of each address of this account
params: [$accountname] [$accountauth]
Response: text
on success:
mining stoped.
```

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

**No [$accountname] [$accountauth] required for original commands.**

* ***fetch-balance***
```
Desc: inquiry specified address balance 
params: [$address] 
Response: json
on success:
```
* ***fetch-tx***
```
Desc: inquiry specified tx
params: [$tx-hash] 
Response: json
on success:
```