# Metaverse Json-RPC Call List
## Overview
Metaverse commands are inherited from [Libbbitcoin original commands](https://github.com/libbitcoin/libbitcoin-explorer/wiki).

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

If use extension-command, mostly account name/password required.

##Json-RPC CALL USEAGE
MVS accept POST method for all commands in present for rpc-call.
All Json-RPC must use URI **"rpc"** as the front of URI: "***/rpc/***"

#### Example for generate new account:
if we use mvs-cli, it would be
```bash
./mvs-cli getnewaccount $accountname $accountauth
```

if we post json to /rpc/:
```json
{
	"method":"getnewaccount",
	"params":["$accountname", "$accountauth"]
}
```

MVSD Response:
```json
{
  "mnemonic": "end indicate drama sail sell visit great race setup street bomb island opinion bracket panther scan chief squeeze retire meat park begin tongue frozen",
  "default-address": "MKEPXppU2fcjoxuZp8MhYaPAvgydPY2Ung"
}
```

the value of mnemonic is you master key's mnemonic phase, which used be 24 words.

##Error response message

Both Rest-API and Json-RPC get error will response this json format:
```json
{
	"error":"error message display here"
}
```

See [JSON-RPC CALL LIST](https://github.com/mvs-live/metaverse/wiki/Metaverse-API-Call-List), or see aslo: [metaverse api documents](http://mvs.live/api-list/).(updating)