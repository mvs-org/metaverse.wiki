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
Account/Mining provided by metaverse.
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
  "default-address": "MKEPXppU2fcjoxuZp8MhYaPAvgydPY2Ung"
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
	"params":["accountname", "accountauth"]
}
```

##Error response message

Both Rest-API and Json-RPC get error will response this json format:
```json
{
	"error":"error message display here"
}
```

Login
-------------------------------------
If using HTTP-API only:

extension-commands, must post [$accountname] [$accountauth].

**no Account? please use "getnewaccount" to create a new account firstly**



All commands as below are extension-commands:
---------------------
[ ] for required parameters

( ) for optional parameters

* ***getnewaccount***
```
Desc: Create new account for "register" , support /English/中文/espania/日本語/any
Response: Json
params:  [$accountname] [$accountauth] (-l $language)
On success:
{
    "mnemonic":"待 节 源 别 吏 巴 缆 近 裕 畜 鞋 咱 恒 燃 吃 纳 建 根 袭 梅 宪 汪 币 运",
    "default-address":"MJ3mjUJqfLUbzZXWpDWiNqbUdbGeY2Y23b"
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
Desc: Get a new address from a account by mnemonic
Response: text 
params: [$accountname] [$accountauth]
On success:
1CqC5du4Mb1tHjEqfosoLNyY2h6XVgmP4t
```

* ***listaddresses***
```
Desc: list all addresses of this account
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
Desc: got total balance of this account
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
        {
            "balance": {
                "address": "MRRBw9sN6BjpnFEpKsz96rkwfNhYpCN1ad",
                "confirmed": "0",
                "received": "0",
                "unspent": "0"
            }
        },
        {
            "balance": {
                "address": "MCi9yQat7ES1hRv4e8fiDen7kGpj18bdJo",
                "confirmed": "10929119999000",
                "received": "10929149999000",
                "unspent": "10929119999000"
            }
        }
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
Desc: start solo mining with this account
params: [$accountname] [$accountauth]
Response: text
on success:
mining started.
```

* ***stop***
```
Desc: stop solo mining with this account
params: [$accountname] [$accountauth]
Response: text
on success:
mining stoped.
```
* ***createasset***
```
Desc: create asset at local, not issue yet
params: [$accountname] [$accountauth] [-s $asset_symbol] [-v $volume] (-d desc) (-t $type) (-i $issuer) 
Response: text
on success:
CHENHAO.CUP created at local, you can issue it.
```

* ***getasset***
```
Desc: qurey asset details
params: [$accountname] [$accountauth] 
Response: json
on success:
{
    "assets": {
        "asset": {
            "address": "",
            "status": "2",
            "quantity": "10000",
            "symbol": "CH",
            "maximum_supply": "10000",
            "asset_type": "0",
            "issuer": "chenhao",
            "detail address": "",
            "description": ""
        }
    }
}
```

* ***issuefrom***
```
Desc: issue the creadted asset from your account address
params: [$accountname] [$accountauth] [$address] [$asset_symbol] 
Response: text
on success:
{
    "transaction": {
        "hash": "81d97975828265085a99d36de5535b6d83e072715d9cd1b293361462be394a99",
        "inputs": [
            {
                "address": "tPXaFoN27kgAqJKQMMDUq18sRwZwB64RsB",
                "previous_output": {
                    "hash": "f03ba98fad2113d5acbd8100551eec14f8177c07594a72b2d2431a6c7071f8c3",
                    "index": "0"
                },
                "script": "[ 3045022100b19566d7507eb4b5950b076fcebbee66606461d33ffdc8177f031558fb87c9a9022044b7e8e2528419338ceb0497b3dac5d838b64ffabd56f22a0722200e6bce325101 ] [ 03cdc4a01e2fcc4a50567e713a2d04f7e12e05f267a6ba834e75629601c10c3804 ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "address": "tPXaFoN27kgAqJKQMMDUq18sRwZwB64RsB",
                "script": "dup hash160 [ b61f1313d8f56323d4515fec4745ed20ef4c07a3 ] equalverify checksig",
                "value": "999980000",
                "attachment": {
                    "symbol": "ERIC.WEIGHT.100",
                    "maximum_supply": "100000",
                    "asset_type": "0",
                    "issuer": "chenhao",
                    "address": "tPXaFoN27kgAqJKQMMDUq18sRwZwB64RsB",
                    "description": "for testing description"
                }
            }
        ],
        "version": "1"
    }
}
```

* ***sendassetfrom***
```
Desc: 
params: [$accountname] [$accountauth] 
Response: text
on success:
```



Not implement yet (in developing) as below:
------------------------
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
* ***lockaccount***
* ***setaccountinfo***
* ***getnewaddress***
* ***getaddress***
* ***getblock***
* ***signmessage***
* ***verifymessage***
* ***createmultisig***
* ***addmultisigaddress***
* ***validateaddress***
* ***getaddressbalance***
* ***getaccountbalance***
* ***listtxs***
* ***gettx***
* ***getaddresstx***
* ***getaccounttx***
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
{
    "balance": {
        "address": "MCi9yQat7ES1hRv4e8fiDen7kGpj18bdJo",
        "confirmed": "10965519999000",
        "received": "10965549999000",
        "unspent": "10965519999000"
    }
}
```

* ***fetch-utxo***
```
Desc: inquiry utxo by specified address
params: [$amount] [$address] 
Response: json
on success:
{
    "points": [
        {
            "hash": "98b466972edfc59b12b617924c2c3b2ef761035f00d366781645e25c58b37116",
            "index": "1"
        }
    ],
    "change": "19999000"
}
```

* ***fetch-tx***
```
Desc: inquiry specified tx
params: [$tx-hash] 
Response: json
on success:
{
    "transaction": {
        "hash": "98b466972edfc59b12b617924c2c3b2ef761035f00d366781645e25c58b37116",
        "inputs": [
            {
                "address": "MCi9yQat7ES1hRv4e8fiDen7kGpj18bdJo",
                "previous_output": {
                    "hash": "0ddac9a4e35f81b0dd36d6f56b372c30f7881eafa5a1f515972f151748cece34",
                    "index": "0"
                },
                "script": "[ 3044022060b91c66145e81dc6f5d534d9aaaa5bdc3bd4ce32b86ab915ef3a4a9c179bffb022076af557eb72e4af7b94bed94a8968f853ae876a46f37177861f2daa986f821c801 ] [ 02d5949f18fb9c817cd3cd5c7b356cc1baa373e89b203db447e3d7b3f8ac6d3e0b ]",
                "sequence": "4294967295"
            },
            {
                "address": "MCi9yQat7ES1hRv4e8fiDen7kGpj18bdJo",
                "previous_output": {
                    "hash": "45b9b4b7151d30e4674c7f5f6243416520fbd519dd91c66479c7268abe6e326c",
                    "index": "0"
                },
                "script": "[ 3045022100a6905f466cd045271393571efb4b15db42e3e06758b0a8733b4c13f073c8cee40220787370709495759060a7de524c059d26bb2da1e207a7252e1759989994a6208d01 ] [ 02d5949f18fb9c817cd3cd5c7b356cc1baa373e89b203db447e3d7b3f8ac6d3e0b ]",
                "sequence": "4294967295"
            },
            {
                "address": "MCi9yQat7ES1hRv4e8fiDen7kGpj18bdJo",
                "previous_output": {
                    "hash": "b6dbce3c7ea934704eb4cd949544d2027ccc8a5250ed2e29aabdf8ad8d37e222",
                    "index": "0"
                },
                "script": "[ 304402207c0e6ce7c1ad24e65b09335171350e3797fed8722c71a6bd6ced933a321fada5022067c5d0d1f30f035eb251f935088bcfdf32aaa0f489ff2bc6868a8acb0901fc9801 ] [ 02d5949f18fb9c817cd3cd5c7b356cc1baa373e89b203db447e3d7b3f8ac6d3e0b ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "address": "MAEnrKjeQH85cFw3FdeM4FeHNbt9V6vMLX",
                "script": "dup hash160 [ 19a6b90462ff1c65c6dd1aed592abb3e68efcb43 ] equalverify checksig",
                "value": "10000000"
            },
            {
                "address": "MCi9yQat7ES1hRv4e8fiDen7kGpj18bdJo",
                "script": "dup hash160 [ 34c3d64de5e544ab3a5bc13d7ecfe5bdbde1e830 ] equalverify checksig",
                "value": "19999000"
            }
        ],
        "version": "1"
    }
}
```