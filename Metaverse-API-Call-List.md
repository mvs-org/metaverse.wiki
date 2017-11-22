# SPECIFICATION

*please replace '$some' with your own parameter as below.*

**All Json-rpc call POST HTTP request to '127.0.0.1:8820'**.

if we use
```bash
./mvs-cli $command $param1 $param2 ...
```
that should be equal as below in RPC-CALL case:

Build Json, then POST to 'http://127.0.0.1:8820/rpc'
```json
{
	"method":"$command",
	"params":["$param1", "$param2", ...]
}
```
Obviously, you should use help command for all commands.
```bash
# see all commands
./mvs-cli help
# see help message of this command
./mvs-cli help $command
```
Check here for the instance of source codes: <https://github.com/ViewBTC/mvs-exchange-tools> (keep updating).

Some [Documentation For Server Setup](http://blog.mvs.live/metaverse-setup-guide-for-service/) in Chinese.

# CALL LIST
## >>> Blocks
```bash
# Inquiry the block hash, specify height
./mvs-cli fetch-header -t  $block_height
# Inquiry the block structure, specify block header and block data.
./mvs-cli getblock  $block_hash --json=true
# Inquiry the block structure, specify block header and block data.
./mvs-cli getbestblockhash
./mvs-cli getbestblockheader
```

## >>> Account
MVS Account is based on [Hierarchical Deterministic, BIP32](https://bitcoin.org/en/glossary/hd-protocol).

It's unnecessary to reserve your random-private-keys, only one master-key that is mnemonic for 24 words needs to be backed up.

**It's extremely crucial and important to backup your master-key's mnemonic phrase. If you ever lose it, all assets will be gone.**

### getnewaccount:
generate new account from MVS. Consider accountname/password as your master key's alias.
```
./mvs-cli getnewaccount testaccount testaccount
```
```json
{
    "mnemonic": "grass proud sight meat normal quarter diagram explain slush mansion dawn gravity catalog task survey kiss major brick suit tenant version symptom lecture trial",
    "default-address": "tVXYCvbGxqgKFhhfBp6KpqH7wfoYvSwbPr"
}
```

### getaccount
Show some existed account. Please see help message for details.
```
./mvs-cli getaccount testaccount testaccount trial
```
```json
{
    "name": "testaccount",
    "mnemonic-key": "grass proud sight meat normal quarter diagram explain slush mansion dawn gravity catalog task survey kiss major brick suit tenant version symptom lecture trial",
    "address-count": "1",
    "user-status": "2"
}
```

### importaccount
```
./mvs-cli importaccount -n importaccount -p importaccountpasswd -i 10 grass proud sight meat normal quarter diagram explain slush mansion dawn gravity catalog task survey kiss major brick suit tenant version symptom lecture trial
```
```json
{
    "name": "importaccount",
    "mnemonic": "grass proud sight meat normal quarter diagram explain slush mansion dawn gravity catalog task survey kiss major brick suit tenant version symptom lecture trial",
    "hd_index": "10",
    "addresses": [
        "tVXYCvbGxqgKFhhfBp6KpqH7wfoYvSwbPr",
        "tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w",
        "tK4bRgUT42MGXFTnRgSnz3KfByPz6fvfsG",
        "tHnWqhZP2mn8iib9LtisjiKzkTBjsek67s",
        "tCExdKzkiQX4YgkCV4YPqQdSqNVqRyGibt",
        "tRxqhHcd3jjb53LRUt3do46xpaJm8n9haF",
        "tFC4cgNbf5YhmezpPQaRw6jiURn2dZmWom",
        "tFQEpwNCLZ1HBGDotcV9GwB96YeqdsVBqo",
        "tPi2ELoUcetnripJezMR7EtGmSuJzNuHX4",
        "tH51xDR4WTQvhfHD9wc393YnvkQZVMywDS"
    ]
}
```

### changepasswd
```bash
./mvs-cli changepasswd testaccount testaccount -p newpassword
```

## >>> Address
generate new address from specified account.
* **main-net address begin as 'M': MSCc2y6fyu31fkX4dAwp2qsAPuurcc86rM**
* **test-net address begin as 't': tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w**

We show examples here with testnet address.

### getnewaddress
```bash
./mvs-cli getnewaddress -n 2 testaccount testaccount
{
    "addresses": [
        "tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w",
        "tVXYCvbGxqgKFhhfBp6KpqH7wfoYvSwbPr"
    ]
}
```

### listaddresses
```bash
./mvs-cli listaddresses testaccount testaccount
```
```json
{
    "addresses": [
        "tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w",
        "tVXYCvbGxqgKFhhfBp6KpqH7wfoYvSwbPr"
    ]
}
```


## >>> Balances
We display amount with integer bits in metaverse command-line/RPC call case.

Example:
ETP bits (8 times 0)
```
{
    "total-confirmed": "200000001", // 2.0000001 ETP
    "total-received": "1000000000", // 10 ETP
    "total-unspent": "112345678", // 1.12345678 ETP
    "total-frozen": "0"
}
```
MVS.ZDC bits (6 times 0)
```
{
    "total-confirmed": "200000001", // 200.000001 MVS.ZDC
    "total-received": "1000000000", // 1000 MVS.ZDC
    "total-unspent": "112345678", // 112.345678 MVS.ZD
    "total-frozen": "0"
}
```

### getbalance
Show total-balance of this account.
```
./mvs-cli getbalance chenhao chenhao
```
```json
{
    "total-confirmed": "6059875918900",
    "total-received": "6181075918900",
    "total-unspent": "6059875918900",
    "total-frozen": "0"
}
```

### listbalances
list balance of each address of this account.
```bash
./mvs-cli listbalances chenhao chenhao
```
```json
{
    "balances": [
        {
            "balance": {
                "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp",
                "confirmed": "318060000000",
                "received": "318060000000",
                "unspent": "318060000000",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tDufUbYv2Ga8ReRYmqjvsM7u56br3XTqcr",
                "confirmed": "3803175000000",
                "received": "3803175000000",
                "unspent": "3803175000000",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tCYULUfAkFixcnWWRrpEx7uEUX7HiveXyf",
                "confirmed": "1411200000000",
                "received": "1411200000000",
                "unspent": "1411200000000",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tMHMVgcc1FPLcLeXVkzL4zQpuEdJSn3MGp",
                "confirmed": "1000958900",
                "received": "1000958900",
                "unspent": "1000958900",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tMe7kzY2riAPh7cNDgr97choBkbNnQPu1y",
                "confirmed": "499980000",
                "received": "499980000",
                "unspent": "499980000",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tVfAVefMQ2xifDyW5fNqRbH7qSxpuUDypt",
                "confirmed": "131299990000",
                "received": "252499990000",
                "unspent": "131299990000",
                "frozen": "0"
            }
        }
    ]
}
```

### fetch-balance
see balance of any address of whole network.
```bash
./mvs-cli fetch-balance tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp
```
```json
{
    "balance": {
        "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp",
        "confirmed": "318060000000",
        "received": "318060000000",
        "unspent": "318060000000"
    }
}
```

## >>> Transaction

### fetch-tx/gettransaction 
see transaction of specified hash.
```bash
./mvs-cli fetch-tx/gettransaction 6f2ee246af04f226dbf598749db885e44830eac61f065069dfd8d790fc58d7c0
```
```json
{
    "transaction": {
        "hash": "90085d2fbc39290220548bb2c719c1863714507395175c8ea8e622359410ac72",
        "inputs": [
            {
                "previous_output": {
                    "hash": "0000000000000000000000000000000000000000000000000000000000000000",
                    "index": "4294967295"
                },
                "script": "[ 03396301 ]",
                "sequence": "0"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp",
                "script": "dup hash160 [ b955ec8cc2a3521c429118dc381950392810a8da ] equalverify checksig",
                "value": "285000000",
                "attachment": {
                    "type": "etp"
                }
            }
        ],
        "version": "1"
    }
}
```

### fetch-history
see transactions of any address.
```bash
./mvs-cli fetch-history tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp
```
```json
{
    "transfers": [
        {
            "received": {
                "hash": "90085d2fbc39290220548bb2c719c1863714507395175c8ea8e622359410ac72",
                "height": "90937",
                "index": "0"
            },
            "value": "285000000"
        },
        {
            "received": {
                "hash": "b8b877f647c4394a0efca7d86b40e1c0ee04f064782b00c4008a11f5aa4d667b",
                "height": "89822",
                "index": "0"
            },
            "value": "285000000"
        }
    ]
}
```

### listtxs
see transactions that related my account.Old version wallet has no transaction history paging fuction.
```bash
./mvs-cli listtxs -a tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp chenhao chenhao
```
```json
{
    "transactions": [
        {
            "hash": "b8b877f647c4394a0efca7d86b40e1c0ee04f064782b00c4008a11f5aa4d667b",
            "height": "89822",
            "timestamp": "1494563846",
            "direction": "receive",
            "inputs": [
                {
                    "address": ""
                }
            ],
            "outputs": [
                {
                    "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp",
                    "etp-value": "285000000",
                    "attachment": {
                        "type": "etp"
                    }
                }
            ]
        },
        {
            "hash": "90085d2fbc39290220548bb2c719c1863714507395175c8ea8e622359410ac72",
            "height": "90937",
            "timestamp": "1494603096",
            "direction": "receive",
            "inputs": [
                {
                    "address": ""
                }
            ],
            "outputs": [
                {
                    "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp",
                    "etp-value": "285000000",
                    "attachment": {
                        "type": "etp"
                    }
                }
            ]
        }
    ]
}
```
Version 0.7.0 wallet has transactions paging fuction
```bash
./mvs-cli listtxs -a tDm2xzMJQPWeCEoRVCwMEezfyRZTQW7VSu test4 123456 -i 1 -l 2
```

```json
{
    "total_page": "1498",
    "current_page": "1",
    "transaction_count": "2",
    "transactions": [
        {
            "hash": "7642013435f7eb86579f16ecf26f73740a28be3320928e207a60246a553c45a9",
            "height": "160152",
            "timestamp": "1504781975",
            "direction": "receive",
            "inputs": [
                {
                    "address": "",
                    "script": "[ 03987102 ]"
                }
            ],
            "outputs": [
                {
                    "own": "true",
                    "address": "tDm2xzMJQPWeCEoRVCwMEezfyRZTQW7VSu",
                    "script": "dup hash160 [ 4af9854d20c06026e7c86cb94ae009da17f58e5b ] equalverify checksig",
                    "etp-value": "257212499",
                    "attachment": {
                        "type": "etp"
                    }
                }
            ]
        },
        {
            "hash": "57619fde7971c636ebabbfbddc701040003c15569b4bba09e0ba9ea2e34e2f4d",
            "height": "160151",
            "timestamp": "1504781972",
            "direction": "receive",
            "inputs": [
                {
                    "address": "",
                    "script": "[ 03977102 ]"
                }
            ],
            "outputs": [
                {
                    "own": "true",
                    "address": "tDm2xzMJQPWeCEoRVCwMEezfyRZTQW7VSu",
                    "script": "dup hash160 [ 4af9854d20c06026e7c86cb94ae009da17f58e5b ] equalverify checksig",
                    "etp-value": "257212499",
                    "attachment": {
                        "type": "etp"
                    }
                }
            ]
        }
    ]
}

```


### sendfrom
This is a sample command that will send transaction specifically.

**My change will goes to my sender address.**
```bash
./mvs-cli sendfrom chenhao chenhao tVfAVefMQ2xifDyW5fNqRbH7qSxpuUDypt tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ 100000000
```
```json
{
    "transaction": {
        "hash": "deea7cb817ca27936d5c77178b6b1fffcde4ca83a5e5f6ce0d764319f756618c",
        "inputs": [
            {
                "address": "tVfAVefMQ2xifDyW5fNqRbH7qSxpuUDypt",
                "previous_output": {
                    "hash": "de4688477aaa30eb3e45f7f78561c9d306b60235749f8065b44af275eab6ec3b",
                    "index": "1"
                },
                "script": "[ 3044022028d44bb4d3cc37db59aaa0415bd62e04f972dc92019531bdcae39f56f545b46e022024851d8a04125c1d20f7f8db5f45f9313e145b77aae47900a7be51624fcc75fe01 ] [ 023eae2ac21e34929345d1323f81d29668688a61aaa91527fc4f8a71ac090b72b0 ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ",
                "script": "dup hash160 [ f009dd1d8e5fed1bf95afb7f1e208e963b6ee430 ] equalverify checksig",
                "value": "100000000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "1",
                "address": "tVfAVefMQ2xifDyW5fNqRbH7qSxpuUDypt", // mychange here
                "script": "dup hash160 [ f95f5272a1d8219035fadd48c06561c56026da35 ] equalverify checksig",
                "value": "99980000",
                "attachment": {
                    "type": "etp"
                }
            }
        ],
        "version": "1"
    }
}
```

### send
**My change goes to one random existed address of my account.**
```bash
./mvs-cli send chenhao chenhao  tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ 100000000
```
```json
{
    "transaction": {
        "hash": "f1dfefd3c7d515700fbec92f86cf0194377e2c872021310f985b6381562dc910",
        "inputs": [
            {
                "address": "tMe7kzY2riAPh7cNDgr97choBkbNnQPu1y",
                "previous_output": {
                    "hash": "e32a01a71d764c595f6113e603dc4bc9dca666702265345d4deb09d4dd09ae11",
                    "index": "1"
                },
                "script": "[ 3044022021b1a11570a1a3f6a4137f13f8ecddf0c0cdbab94183b2d7c5c7e0d96b794793022068888553d0ca8b61ce731f8b7f43e2c42766fece81f9ed8da73fae83ffcfcdcb01 ] [ 03369e1179a441c27651349af19aaec7384b4793fe3740fcb94dab955c0c2954b5 ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ",
                "script": "dup hash160 [ f009dd1d8e5fed1bf95afb7f1e208e963b6ee430 ] equalverify checksig",
                "value": "100000000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "1",
                "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp", // mychange here
                "script": "dup hash160 [ b955ec8cc2a3521c429118dc381950392810a8da ] equalverify checksig",
                "value": "99980000",
                "attachment": {
                    "type": "etp"
                }
            }
        ],
        "version": "1"
    }
}
```

### sendmore
send to multi-receivers.

**My change goes to one existed random address of my account, but you can also specify a address which option --mychange.**
```bash
./mvs-cli sendmore chenhao chenhao  -r tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ:100000000 -m tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp
```
```json
{
    "transaction": {
        "hash": "2546f9890c807cb7836836af6bad5bcc2eca31959ce436e799c77b03f2af03fa",
        "inputs": [
            {
                "address": "tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ",
                "previous_output": {
                    "hash": "f1dfefd3c7d515700fbec92f86cf0194377e2c872021310f985b6381562dc910",
                    "index": "0"
                },
                "script": "[ 3045022100d6953369049c5779c5b61e1d9dafa723e93ef49d9dd98537af7aec3b6db0b8fe0220570ab848c3ad41098770ee2e6e55657c0d1d779bf69f7fef331cbe8e0dd41d8d01 ] [ 03b7810a12b300f1246778648ea57bd63edd260bac8016dde3175d613f5740b644 ]",
                "sequence": "4294967295"
            },
            {
                "address": "tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ",
                "previous_output": {
                    "hash": "deea7cb817ca27936d5c77178b6b1fffcde4ca83a5e5f6ce0d764319f756618c",
                    "index": "0"
                },
                "script": "[ 30440220210d84a37928c1fdad1b25a5ffac4be9f6674a3d2e149e1dfce089a2b3469f0302201a019411f1654c73ddc7ff9157faa21adefe2040374e9febaceaff83bb15c72501 ] [ 03b7810a12b300f1246778648ea57bd63edd260bac8016dde3175d613f5740b644 ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tPpZzPL99rLqYZpfn4ZdCXHinzDg8ZY3Kp", // mychange here
                "script": "dup hash160 [ b955ec8cc2a3521c429118dc381950392810a8da ] equalverify checksig",
                "value": "99990000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "1",
                "address": "tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ",
                "script": "dup hash160 [ f009dd1d8e5fed1bf95afb7f1e208e963b6ee430 ] equalverify checksig",
                "value": "100000000",
                "attachment": {
                    "type": "etp"
                }
            }
        ],
        "version": "1"
    }
}
```

## >>> Assets (updating)
Assets is a token which is attached on ETP UTXO.

### listassets
list entire network assets if without specify account.
```bash
./mvs-cli listassets
```
```json
{
    "assets": [
        {
            "symbol": "GLORY",
            "maximum_supply": "81",
            "decimal_number": "0",
            "issuer": "jym",
            "address": "tSuXGYwk5SiUE1JnidGrLeXqvzvyb2ycTD",
            "description": "9*9",
            "status": "issued",
            "height": "929"
        },
        {
            "symbol": "LCN",
            "maximum_supply": "100000000",
            "decimal_number": "0",
            "issuer": "leo",
            "address": "tASg3uES813NkxpT6VxNBe6ZpVzTCTswdK",
            "description": "LEO COIN",
            "status": "issued",
            "height": "9120"
        }
    ]
}
```
### getaccountasset 
Old version
```bash
./mvs-cli getaccountasset chenhao chenhao
```
```json
{
    "assets": [
        {
            "symbol": "CHENHAO.T5",
            "quantity": "9999989976999990",
            "decimal_number": "8",
            "status": "unspent"
        },
        {
            "symbol": "BTC.SUN",
            "quantity": "11",
            "decimal_number": "10",
            "status": "unspent"
        },
        {
            "symbol": "REALSTEEL",
            "quantity": "2",
            "decimal_number": "0",
            "status": "unspent"
        }
    ]
}
```

Version 0.7.0
```bash
./mvs-cli getaccountasset chenhao chenhao
```
```json
./mvs-cli getaccountasset test4 123456
{
    "assets": [
        {
            "symbol": "SUN",
            "address": "tDm2xzMJQPWeCEoRVCwMEezfyRZTQW7VSu",
            "quantity": "1000",
            "status": "unspent"
        },
        {
            "symbol": "SUN",
            "address": "",
            "quantity": "1000",
            "decimal_number": "1",
            "status": "unissued"
        }
    ]
}
```

### createasset
Create asset at local, will be pushed to metaverse blockchain by command 'issue'.
```bash
./mvs-cli createasset chenhao chenhao -d "chenhao test6" -s CHENHAO.T6 -v 10000000 -n 0
```
```json
{
    "asset": {
        "symbol": "CHENHAO.T6",
        "maximum-supply": "10000000",
        "decimal_number": "0",
        "issuer": "chenhao",
        "address": "",
        "description": "chenhao test6"
    }
}
```
### issue
Publish asset to the blockchain.
```bash
./mvs-cli issue chenhao chenhao CHENHAO.T6
```
```json
{
    "transaction": {
        "hash": "679d25fc97797e37da5f58a624399c61c77db39662b375a2f2b2a6e277c9106a",
        "inputs": [
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "d7a02a444efa18886d3eb4c1690ba30ba8d3ada21e9f98861ad7d051bc6c882f",
                    "index": "0"
                },
                "script": "[ 304402204164ff4e70febab54acdada9b53f097455f4888aa202a083818b5433783a06c102204b7da7f3e99d0b6681a5b0f6412f29d1a3653441e0f23b3eb1293363102155bb01 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            },
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "868ed1eabb458358544d6466f45e7d340e0dd0bf733af43fcc25720c4c8aad62",
                    "index": "0"
                },
                "script": "[ 304402201d209a3941d9564ae76370d168ac875e1eb09f98a53c69dd222a2137794e36c60220746e5d51e40d63279a59bab6d1143a0529b3906509907f1f32f44e67258f739201 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            },
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "a755818c754fdcfc17948ac3ec4aae72f058f7d17f185433620388dd6fed1d0b",
                    "index": "0"
                },
                "script": "[ 30450221008e61b5cede1b4a17c9a1265cb3b3cd7c5eccd67f87f2961caca526544a460367022078a95d929bc3893bbeb06d8cd61d139859066785bae50fc1e7f6bb381d41ccb101 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            },
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "7ebca3c84a7c25ca0c97accda3b369d63415520905a95a493223323517bba91d",
                    "index": "0"
                },
                "script": "[ 3045022100d0828ea5ef5896bcdd8d07bb77d37debbbd840fa84eb51a00a1c70aca4dbf5bf022021282ee544625585578c44b2e992ade8ef56b4bdfa8cf9023666b506e5ed8d0f01 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "script": "dup hash160 [ 451defdf3adbac10ac55e611048649fc832797de ] equalverify checksig",
                "value": "0",
                "attachment": {
                    "type": "asset-issue",
                    "symbol": "CHENHAO.T6",
                    "quantity": "10000000",
                    "decimal_number": "0",
                    "issuer": "chenhao",
                    "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                    "description": "chenhao test6"
                }
            },
            {
                "index": "1",
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "script": "dup hash160 [ 451defdf3adbac10ac55e611048649fc832797de ] equalverify checksig",
                "value": "200000000",
                "attachment": {
                    "type": "etp"
                }
            }
        ],
        "version": "2"
    }
}
```
### getaddressasset
non-account command.
```bash
./mvs-cli getaddressasset tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4 
```
```json
{
    "assets": [
        {
            "symbol": "CHENHAO.T5",
            "quantity": "9999989976999990",
            "decimal_number": "8",
            "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
            "status": "unspent"
        },
        {
            "symbol": "CHENHAO.T6",
            "quantity": "10000000",
            "decimal_number": "0",
            "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
            "status": "unspent"
        }
    ]
}
```

### sendasset
```bash
./mvs-cli sendasset chenhao chenhao tCtwTim6PWGd9KjSnoKLW5MYtCH4JnT72m CHENHAO.T6 10
```
```json
{
    "transaction": {
        "hash": "71385ffe6d878fc586def553ceb6c9ae65e868289525f7133630d80dbe1e60e4",
        "inputs": [
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "487feae9ba68ca4e915a475d909442b427bae401eeb5d6cdd51a30a0c3e05253",
                    "index": "0"
                },
                "script": "[ 3045022100f9b23047e684a82f62a01563c91fa323ebf76e0dc66f838d77a5cf2887cb900502205e389d54e4d4d38f226461b07edf3479777915ca9cb1841010e6133e3f6c1f1b01 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            },
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "679d25fc97797e37da5f58a624399c61c77db39662b375a2f2b2a6e277c9106a",
                    "index": "0"
                },
                "script": "[ 30450221009917ef5e7807ba5f55fdc084792fbf967b83d079994afbdb4caf33fb7c069a4202200826d61e42eb189a592d909840f269d03fc1965484feb2aea3f00f00874af3cf01 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tCtwTim6PWGd9KjSnoKLW5MYtCH4JnT72m",
                "script": "dup hash160 [ 418020a92bffb15b7c0564c43aafeea6b21b8ac8 ] equalverify checksig",
                "value": "0",
                "attachment": {
                    "type": "asset-transfer",
                    "symbol": "CHENHAO.T6",
                    "quantity": "10"
                }
            },
            {
                "index": "1",
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "script": "dup hash160 [ 451defdf3adbac10ac55e611048649fc832797de ] equalverify checksig",
                "value": "299990000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "2",
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "script": "dup hash160 [ 451defdf3adbac10ac55e611048649fc832797de ] equalverify checksig",
                "value": "0",
                "attachment": {
                    "type": "asset-transfer",
                    "symbol": "CHENHAO.T6",
                    "quantity": "9999990"
                }
            }
        ],
        "version": "2"
    }
}
```

Check balance of this asset with this account:
```bash
./mvs-cli listassets chenhao chenhao
```
```json
{
    "assets": [
        {
            "symbol": "CHENHAO.T6",
            "quantity": "9999990",
            "decimal_number": "0",
            "status": "unspent"
        },
        {
            "symbol": "CHENHAO.T5",
            "quantity": "9999989976999990",
            "decimal_number": "8",
            "status": "unspent"
        },
        {
            "symbol": "BTC.SUN",
            "quantity": "11",
            "decimal_number": "10",
            "status": "unspent"
        },
        {
            "symbol": "REALSTEEL",
            "quantity": "2",
            "decimal_number": "0",
            "status": "unspent"
        }
    ]
}
```

### issuefrom
### sendassetfrom
```bash
./mvs-cli sendassetfrom mvs_test1 123456 t7h5b9svF5yXS8jPU7SzeRjDtsw8nAEA5N tCYBVEZPvRcPfiTGycY161kssPamedUDTR WANDASHEN1 10
```
```json
{
    "transaction": {
        "hash": "370a1d2b6e92eeaaa24750208bd8eba2cb73120ae300469872b326457ccfaa20",
        "inputs": [
            {
                "address": "t7h5b9svF5yXS8jPU7SzeRjDtsw8nAEA5N",
                "previous_output": {
                    "hash": "af734e17fc4beecdc31ab037948946700769e2c9678ff592ec3e87db7e5cd415",
                    "index": "1"
                },
                "script": "[ 3045022100a787741a729b331c15a071d8595205db6eaa8fcef87e0b82ae2d35c8e566c138022068176587307a6e8a4aa7f30bc2a52b7fcccfc80315e95b9b112f79a4d1b58b4001 ] [ 03553cdc1bd80ec14f91e5c50e8e0ed92e421c828786dd1f9c5021f3a22096eeee ]",
                "sequence": "4294967295"
            },
            {
                "address": "t7h5b9svF5yXS8jPU7SzeRjDtsw8nAEA5N",
                "previous_output": {
                    "hash": "21586c36cd20d33671a494ed71de5d603c11d23d0c349f8c18427f0cb1439836",
                    "index": "0"
                },
                "script": "[ 30440220665b15a7d5a330ca8502b17cfb1fa3f4de5489b27f577c654aa13a72d5612e8402203202cc1dae832a5d1e8722bdd3cbdade01e73b4be0b710c4b5625d326739272701 ] [ 03553cdc1bd80ec14f91e5c50e8e0ed92e421c828786dd1f9c5021f3a22096eeee ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tCYBVEZPvRcPfiTGycY161kssPamedUDTR",
                "script": "dup hash160 [ 3d9319ccd7f58814ae674501e9c861407fc7e803 ] equalverify checksig",
                "value": "0",
                "attachment": {
                    "type": "asset-transfer",
                    "symbol": "WANDASHEN1",
                    "quantity": "10"
                }
            },
            {
                "index": "1",
                "address": "t7h5b9svF5yXS8jPU7SzeRjDtsw8nAEA5N",
                "script": "dup hash160 [ 08694acb45263f8b38ebdb28b42aba982bb1ce3a ] equalverify checksig",
                "value": "229960000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "2",
                "address": "t7h5b9svF5yXS8jPU7SzeRjDtsw8nAEA5N",
                "script": "dup hash160 [ 08694acb45263f8b38ebdb28b42aba982bb1ce3a ] equalverify checksig",
                "value": "0",
                "attachment": {
                    "type": "asset-transfer",
                    "symbol": "WANDASHEN1",
                    "quantity": "2290"
                }
            }
        ],
        "version": "2"
    }
}
```

### createrawtx
version 0.7.2 support

create not signed raw etp/asset transfer transaction from multiple addresses to multiple target addresses.
```bash
./mvs-cli createrawtx -t 0 -s tKisXQbtwZgC9vXbLa8Wngt2jxJKhSAxFo -s tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey -r tV8kVAX2gjXnsqZHUzU4xvespTCb2YsYtJ:20000000000 -r tLWixVH8zJGcJpJPjo549q75WcyqrudL9d:50000000000 -m tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey -i "etp transfer from multi addr to multi target"
```
```json
{
    "hex": "020000000b1cb0d02058f2ef5d924720f1d76ccae49d1ea07c766f730517b8345e49a6fc730100000000ffffffff7cd3132bae432d49a9af997c3d530ca9f0e847d7092abe0ccae656497ee3547c0000000000ffffffffabf134504c7d82c751f19c79ac576d3a9a6bf0353784b37032fd5b4c0092678d0000000000ffffffffc343e3c3b414d65d70d1a8dac5d718f7af982b00a3c66252a0cd589abd400c580000000000ffffffff9f6bbaefd50249e06894ff92b727cf5c92b83867df6bd0d5a1467e8ebde131370000000000ffffffffd98920a8d96de3d713043208a967ef1f5f2a0de9f49359a5061802eaaaf2ac870000000000ffffffff65e47a9fb41f16fb5774721cba34799dadd7bc037ff7fb05f9e151a7598dfecb0000000000ffffffff828126f33f9f105eefeb750c4fefbb7192a8107b4e4f78b28994bde8612db8f70000000000ffffffffe2b2b938a6fb1a089d319d7ddd268cceffafc7986fd27de3d188604f048f258f0000000000ffffffff743065d9b5640ea0f3d37bb1da2e594458d64f75d5af256dce408da220f0d41a0000000000ffffffff5cb628825de73fa62d3d7566a1c06e5645e345cfe871f735271d84546669558b0000000000ffffffff0400c817a8040000001976a914f39ecd520ccb8a5e8e4ea7c41a5ec8215e3f77f288ac010000000000000000743ba40b0000001976a914950d8b7cbec7fdf1f9780cbd00870378b3b8eb0488ac0100000000000000d06bf505000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac010000000000000000000000000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac01000000030000002c657470207472616e736665722066726f6d206d756c7469206164647220746f206d756c74692074617267657400000000"
}

```

### signrawtx
version 0.7.2 support

sign raw transaction created by createrawtx command
```bash
./mvs-cli signrawtx chenhao chenhao 020000000b1cb0d02058f2ef5d924720f1d76ccae49d1ea07c766f730517b8345e49a6fc730100000000ffffffff7cd3132bae432d49a9af997c3d530ca9f0e847d7092abe0ccae656497ee3547c0000000000ffffffffabf134504c7d82c751f19c79ac576d3a9a6bf0353784b37032fd5b4c0092678d0000000000ffffffffc343e3c3b414d65d70d1a8dac5d718f7af982b00a3c66252a0cd589abd400c580000000000ffffffff9f6bbaefd50249e06894ff92b727cf5c92b83867df6bd0d5a1467e8ebde131370000000000ffffffffd98920a8d96de3d713043208a967ef1f5f2a0de9f49359a5061802eaaaf2ac870000000000ffffffff65e47a9fb41f16fb5774721cba34799dadd7bc037ff7fb05f9e151a7598dfecb0000000000ffffffff828126f33f9f105eefeb750c4fefbb7192a8107b4e4f78b28994bde8612db8f70000000000ffffffffe2b2b938a6fb1a089d319d7ddd268cceffafc7986fd27de3d188604f048f258f0000000000ffffffff743065d9b5640ea0f3d37bb1da2e594458d64f75d5af256dce408da220f0d41a0000000000ffffffff5cb628825de73fa62d3d7566a1c06e5645e345cfe871f735271d84546669558b0000000000ffffffff0400c817a8040000001976a914f39ecd520ccb8a5e8e4ea7c41a5ec8215e3f77f288ac010000000000000000743ba40b0000001976a914950d8b7cbec7fdf1f9780cbd00870378b3b8eb0488ac0100000000000000d06bf505000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac010000000000000000000000000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac01000000030000002c657470207472616e736665722066726f6d206d756c7469206164647220746f206d756c74692074617267657400000000
```
```json
{
    "hash": "f50bdff56a1626ff487c96ffac6415986bbef4239379c0893126c446e2e95274",
    "hex": "020000000b1cb0d02058f2ef5d924720f1d76ccae49d1ea07c766f730517b8345e49a6fc73010000006b483045022100fa159ef3916755b82db886e3d114ff1e49315c563c3c77c3491980db029dc3680220699c5da9264ba9585db1540b02979ebb7197d090b352d292185137af4747886a01210319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9ffffffff7cd3132bae432d49a9af997c3d530ca9f0e847d7092abe0ccae656497ee3547c000000006a47304402204b06cceb63bf49cf57b7442a53d110d3b1665d2197f0596bde380fd82a835bf702202578e26511d8b2fc563a65c55ee3953ec5926127df132cc13491f9a8a2adc08801210319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9ffffffffabf134504c7d82c751f19c79ac576d3a9a6bf0353784b37032fd5b4c0092678d000000006b4830450221008d88d9529bc0eadbe9bb1a900ea1e7d11b1f7761bc1a89103d567a9e6f5148bf0220440980e6c7ed4ad3b717d93baf9e760e895e3c1f591f39097d793b01ae484109012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffc343e3c3b414d65d70d1a8dac5d718f7af982b00a3c66252a0cd589abd400c58000000006b483045022100811687f0523f50bc034c409c09e3c09d2d76a0c2557aa9f7dd8b424433c708b602206ab1b4f7b3fb2dc27892efe9355f0009e8d0c2ce95bd38775191ee66f014b8ab012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff9f6bbaefd50249e06894ff92b727cf5c92b83867df6bd0d5a1467e8ebde13137000000006a473044022014628bd060de43faf2397efb38a589e824916143655a963a61c26af7461af73f02206ecd4d925b9bfc44d29f7b02bbb2032c2acc58583c9efb18b02d2529538c75aa012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffd98920a8d96de3d713043208a967ef1f5f2a0de9f49359a5061802eaaaf2ac87000000006a473044022026fb6d6a560527048a0b3ec80708c7fad7e93b5d99199615e89281f03400dbdc02205b2847862140bd9d6cceeb35b6bcc9a1f84f6e15dba493e4c13d57897cb18395012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff65e47a9fb41f16fb5774721cba34799dadd7bc037ff7fb05f9e151a7598dfecb000000006a4730440220236b5d8da9c03635d26c560485bcf1f756655ff2d8e048e98e6012a06b0e35a802207223625463d40e659b9383e05622944b25279f25bccc4eadbac957d0bcaa2755012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff828126f33f9f105eefeb750c4fefbb7192a8107b4e4f78b28994bde8612db8f7000000006a473044022008e6a2ebbbf90c810add89325e8f1ef9887f871a0ce2a9bda11244923c6442730220331118a49eb3fd5ed5cd35365fb689f0c60c08def480f485b4819a3d10235753012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffe2b2b938a6fb1a089d319d7ddd268cceffafc7986fd27de3d188604f048f258f000000006b483045022100de2c90f781d80f7a7d9ce57a5fb71a88ab08dce7282743947c90d531e7b031d30220357ae413aa82bf35911ca9c9902e0fe16401099ef5871b9691d84304d0c600b7012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff743065d9b5640ea0f3d37bb1da2e594458d64f75d5af256dce408da220f0d41a000000006b483045022100eb2d93898e36792b3a9c920e638dde786d532e9f49b2b5c4b7ff881be105ad3802205f5b49cad3787689f1ebbf188fecaaf6e76b1f2923700695c140203acc748e72012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff5cb628825de73fa62d3d7566a1c06e5645e345cfe871f735271d84546669558b000000006a47304402205b9fbe1a2175c566dd4d498552158ce9427889c7a669b417ba047bfcdb97e93702200b513cd5df33f9ca1e4f3836e262788a5207b7cebaf0471f11bd68113abe69f7012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff0400c817a8040000001976a914f39ecd520ccb8a5e8e4ea7c41a5ec8215e3f77f288ac010000000000000000743ba40b0000001976a914950d8b7cbec7fdf1f9780cbd00870378b3b8eb0488ac0100000000000000d06bf505000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac010000000000000000000000000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac01000000030000002c657470207472616e736665722066726f6d206d756c7469206164647220746f206d756c74692074617267657400000000"
}
```

### decoderawtx
version 0.7.2 supported

decode signed or not raw transactoin to json output
```bash
./mvs-cli decoderawtx 020000000b1cb0d02058f2ef5d924720f1d76ccae49d1ea07c766f730517b8345e49a6fc73010000006b483045022100fa159ef3916755b82db886e3d114ff1e49315c563c3c77c3491980db029dc3680220699c5da9264ba9585db1540b02979ebb7197d090b352d292185137af4747886a01210319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9ffffffff7cd3132bae432d49a9af997c3d530ca9f0e847d7092abe0ccae656497ee3547c000000006a47304402204b06cceb63bf49cf57b7442a53d110d3b1665d2197f0596bde380fd82a835bf702202578e26511d8b2fc563a65c55ee3953ec5926127df132cc13491f9a8a2adc08801210319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9ffffffffabf134504c7d82c751f19c79ac576d3a9a6bf0353784b37032fd5b4c0092678d000000006b4830450221008d88d9529bc0eadbe9bb1a900ea1e7d11b1f7761bc1a89103d567a9e6f5148bf0220440980e6c7ed4ad3b717d93baf9e760e895e3c1f591f39097d793b01ae484109012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffc343e3c3b414d65d70d1a8dac5d718f7af982b00a3c66252a0cd589abd400c58000000006b483045022100811687f0523f50bc034c409c09e3c09d2d76a0c2557aa9f7dd8b424433c708b602206ab1b4f7b3fb2dc27892efe9355f0009e8d0c2ce95bd38775191ee66f014b8ab012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff9f6bbaefd50249e06894ff92b727cf5c92b83867df6bd0d5a1467e8ebde13137000000006a473044022014628bd060de43faf2397efb38a589e824916143655a963a61c26af7461af73f02206ecd4d925b9bfc44d29f7b02bbb2032c2acc58583c9efb18b02d2529538c75aa012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffd98920a8d96de3d713043208a967ef1f5f2a0de9f49359a5061802eaaaf2ac87000000006a473044022026fb6d6a560527048a0b3ec80708c7fad7e93b5d99199615e89281f03400dbdc02205b2847862140bd9d6cceeb35b6bcc9a1f84f6e15dba493e4c13d57897cb18395012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff65e47a9fb41f16fb5774721cba34799dadd7bc037ff7fb05f9e151a7598dfecb000000006a4730440220236b5d8da9c03635d26c560485bcf1f756655ff2d8e048e98e6012a06b0e35a802207223625463d40e659b9383e05622944b25279f25bccc4eadbac957d0bcaa2755012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff828126f33f9f105eefeb750c4fefbb7192a8107b4e4f78b28994bde8612db8f7000000006a473044022008e6a2ebbbf90c810add89325e8f1ef9887f871a0ce2a9bda11244923c6442730220331118a49eb3fd5ed5cd35365fb689f0c60c08def480f485b4819a3d10235753012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffe2b2b938a6fb1a089d319d7ddd268cceffafc7986fd27de3d188604f048f258f000000006b483045022100de2c90f781d80f7a7d9ce57a5fb71a88ab08dce7282743947c90d531e7b031d30220357ae413aa82bf35911ca9c9902e0fe16401099ef5871b9691d84304d0c600b7012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff743065d9b5640ea0f3d37bb1da2e594458d64f75d5af256dce408da220f0d41a000000006b483045022100eb2d93898e36792b3a9c920e638dde786d532e9f49b2b5c4b7ff881be105ad3802205f5b49cad3787689f1ebbf188fecaaf6e76b1f2923700695c140203acc748e72012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff5cb628825de73fa62d3d7566a1c06e5645e345cfe871f735271d84546669558b000000006a47304402205b9fbe1a2175c566dd4d498552158ce9427889c7a669b417ba047bfcdb97e93702200b513cd5df33f9ca1e4f3836e262788a5207b7cebaf0471f11bd68113abe69f7012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff0400c817a8040000001976a914f39ecd520ccb8a5e8e4ea7c41a5ec8215e3f77f288ac010000000000000000743ba40b0000001976a914950d8b7cbec7fdf1f9780cbd00870378b3b8eb0488ac0100000000000000d06bf505000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac010000000000000000000000000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac01000000030000002c657470207472616e736665722066726f6d206d756c7469206164647220746f206d756c74692074617267657400000000
```
```json
{
    "transaction": {
        "hash": "f50bdff56a1626ff487c96ffac6415986bbef4239379c0893126c446e2e95274",
        "inputs": [
            {
                "address": "tKisXQbtwZgC9vXbLa8Wngt2jxJKhSAxFo",
                "previous_output": {
                    "hash": "73fca6495e34b81705736f767ca01e9de4ca6cd7f12047925deff25820d0b01c",
                    "index": "1"
                },
                "script": "[ 3045022100fa159ef3916755b82db886e3d114ff1e49315c563c3c77c3491980db029dc3680220699c5da9264ba9585db1540b02979ebb7197d090b352d292185137af4747886a01 ] [ 0319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9 ]",
                "sequence": "4294967295"
            },
            {
                "address": "tKisXQbtwZgC9vXbLa8Wngt2jxJKhSAxFo",
                "previous_output": {
                    "hash": "7c54e37e4956e6ca0cbe2a09d747e8f0a90c533d7c99afa9492d43ae2b13d37c",
                    "index": "0"
                },
                "script": "[ 304402204b06cceb63bf49cf57b7442a53d110d3b1665d2197f0596bde380fd82a835bf702202578e26511d8b2fc563a65c55ee3953ec5926127df132cc13491f9a8a2adc08801 ] [ 0319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9 ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "8d6792004c5bfd3270b3843735f06b9a3a6d57ac799cf151c7827d4c5034f1ab",
                    "index": "0"
                },
                "script": "[ 30450221008d88d9529bc0eadbe9bb1a900ea1e7d11b1f7761bc1a89103d567a9e6f5148bf0220440980e6c7ed4ad3b717d93baf9e760e895e3c1f591f39097d793b01ae48410901 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "580c40bd9a58cda05262c6a3002b98aff718d7c5daa8d1705dd614b4c3e343c3",
                    "index": "0"
                },
                "script": "[ 3045022100811687f0523f50bc034c409c09e3c09d2d76a0c2557aa9f7dd8b424433c708b602206ab1b4f7b3fb2dc27892efe9355f0009e8d0c2ce95bd38775191ee66f014b8ab01 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "3731e1bd8e7e46a1d5d06bdf6738b8925ccf27b792ff9468e04902d5efba6b9f",
                    "index": "0"
                },
                "script": "[ 3044022014628bd060de43faf2397efb38a589e824916143655a963a61c26af7461af73f02206ecd4d925b9bfc44d29f7b02bbb2032c2acc58583c9efb18b02d2529538c75aa01 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "87acf2aaea021806a55993f4e90d2a5f1fef67a908320413d7e36dd9a82089d9",
                    "index": "0"
                },
                "script": "[ 3044022026fb6d6a560527048a0b3ec80708c7fad7e93b5d99199615e89281f03400dbdc02205b2847862140bd9d6cceeb35b6bcc9a1f84f6e15dba493e4c13d57897cb1839501 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "cbfe8d59a751e1f905fbf77f03bcd7ad9d7934ba1c727457fb161fb49f7ae465",
                    "index": "0"
                },
                "script": "[ 30440220236b5d8da9c03635d26c560485bcf1f756655ff2d8e048e98e6012a06b0e35a802207223625463d40e659b9383e05622944b25279f25bccc4eadbac957d0bcaa275501 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "f7b82d61e8bd9489b2784f4e7b10a89271bbef4f0c75ebef5e109f3ff3268182",
                    "index": "0"
                },
                "script": "[ 3044022008e6a2ebbbf90c810add89325e8f1ef9887f871a0ce2a9bda11244923c6442730220331118a49eb3fd5ed5cd35365fb689f0c60c08def480f485b4819a3d1023575301 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "8f258f044f6088d1e37dd26f98c7afffce8c26dd7d9d319d081afba638b9b2e2",
                    "index": "0"
                },
                "script": "[ 3045022100de2c90f781d80f7a7d9ce57a5fb71a88ab08dce7282743947c90d531e7b031d30220357ae413aa82bf35911ca9c9902e0fe16401099ef5871b9691d84304d0c600b701 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "1ad4f020a28d40ce6d25afd5754fd65844592edab17bd3f3a00e64b5d9653074",
                    "index": "0"
                },
                "script": "[ 3045022100eb2d93898e36792b3a9c920e638dde786d532e9f49b2b5c4b7ff881be105ad3802205f5b49cad3787689f1ebbf188fecaaf6e76b1f2923700695c140203acc748e7201 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            },
            {
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "previous_output": {
                    "hash": "8b55696654841d2735f771e8cf45e345566ec0a166753d2da63fe75d8228b65c",
                    "index": "0"
                },
                "script": "[ 304402205b9fbe1a2175c566dd4d498552158ce9427889c7a669b417ba047bfcdb97e93702200b513cd5df33f9ca1e4f3836e262788a5207b7cebaf0471f11bd68113abe69f701 ] [ 03fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaaf ]",
                "sequence": "4294967295"
            }
        ],
        "lock_time": "0",
        "outputs": [
            {
                "index": "0",
                "address": "tV8kVAX2gjXnsqZHUzU4xvespTCb2YsYtJ",
                "script": "dup hash160 [ f39ecd520ccb8a5e8e4ea7c41a5ec8215e3f77f2 ] equalverify checksig",
                "locked_height_range": "0",
                "value": "20000000000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "1",
                "address": "tLWixVH8zJGcJpJPjo549q75WcyqrudL9d",
                "script": "dup hash160 [ 950d8b7cbec7fdf1f9780cbd00870378b3b8eb04 ] equalverify checksig",
                "locked_height_range": "0",
                "value": "50000000000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "2",
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "script": "dup hash160 [ 754329f4e57be1787e9f500b7b4b558add38e5e4 ] equalverify checksig",
                "locked_height_range": "0",
                "value": "99970000",
                "attachment": {
                    "type": "etp"
                }
            },
            {
                "index": "3",
                "address": "tHcdZs73L9Ck9UFxLbj1Hquu1wPmEbkJey",
                "script": "dup hash160 [ 754329f4e57be1787e9f500b7b4b558add38e5e4 ] equalverify checksig",
                "locked_height_range": "0",
                "value": "0",
                "attachment": {
                    "type": "message",
                    "content": "etp transfer from multi addr to multi target"
                }
            }
        ],
        "version": "2"
    }
}

```

### sendrawtx
version 0.7.2 supported

send signed raw transaction to network. it will fail if the transaction not pass validation check
```bash
./mvs-cli sendrawtx 020000000b1cb0d02058f2ef5d924720f1d76ccae49d1ea07c766f730517b8345e49a6fc73010000006b483045022100fa159ef3916755b82db886e3d114ff1e49315c563c3c77c3491980db029dc3680220699c5da9264ba9585db1540b02979ebb7197d090b352d292185137af4747886a01210319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9ffffffff7cd3132bae432d49a9af997c3d530ca9f0e847d7092abe0ccae656497ee3547c000000006a47304402204b06cceb63bf49cf57b7442a53d110d3b1665d2197f0596bde380fd82a835bf702202578e26511d8b2fc563a65c55ee3953ec5926127df132cc13491f9a8a2adc08801210319115972ebfd7a16f63dac39dbb996e7968706dbac19bde34157ca37eabb99b9ffffffffabf134504c7d82c751f19c79ac576d3a9a6bf0353784b37032fd5b4c0092678d000000006b4830450221008d88d9529bc0eadbe9bb1a900ea1e7d11b1f7761bc1a89103d567a9e6f5148bf0220440980e6c7ed4ad3b717d93baf9e760e895e3c1f591f39097d793b01ae484109012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffc343e3c3b414d65d70d1a8dac5d718f7af982b00a3c66252a0cd589abd400c58000000006b483045022100811687f0523f50bc034c409c09e3c09d2d76a0c2557aa9f7dd8b424433c708b602206ab1b4f7b3fb2dc27892efe9355f0009e8d0c2ce95bd38775191ee66f014b8ab012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff9f6bbaefd50249e06894ff92b727cf5c92b83867df6bd0d5a1467e8ebde13137000000006a473044022014628bd060de43faf2397efb38a589e824916143655a963a61c26af7461af73f02206ecd4d925b9bfc44d29f7b02bbb2032c2acc58583c9efb18b02d2529538c75aa012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffd98920a8d96de3d713043208a967ef1f5f2a0de9f49359a5061802eaaaf2ac87000000006a473044022026fb6d6a560527048a0b3ec80708c7fad7e93b5d99199615e89281f03400dbdc02205b2847862140bd9d6cceeb35b6bcc9a1f84f6e15dba493e4c13d57897cb18395012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff65e47a9fb41f16fb5774721cba34799dadd7bc037ff7fb05f9e151a7598dfecb000000006a4730440220236b5d8da9c03635d26c560485bcf1f756655ff2d8e048e98e6012a06b0e35a802207223625463d40e659b9383e05622944b25279f25bccc4eadbac957d0bcaa2755012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff828126f33f9f105eefeb750c4fefbb7192a8107b4e4f78b28994bde8612db8f7000000006a473044022008e6a2ebbbf90c810add89325e8f1ef9887f871a0ce2a9bda11244923c6442730220331118a49eb3fd5ed5cd35365fb689f0c60c08def480f485b4819a3d10235753012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffffe2b2b938a6fb1a089d319d7ddd268cceffafc7986fd27de3d188604f048f258f000000006b483045022100de2c90f781d80f7a7d9ce57a5fb71a88ab08dce7282743947c90d531e7b031d30220357ae413aa82bf35911ca9c9902e0fe16401099ef5871b9691d84304d0c600b7012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff743065d9b5640ea0f3d37bb1da2e594458d64f75d5af256dce408da220f0d41a000000006b483045022100eb2d93898e36792b3a9c920e638dde786d532e9f49b2b5c4b7ff881be105ad3802205f5b49cad3787689f1ebbf188fecaaf6e76b1f2923700695c140203acc748e72012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff5cb628825de73fa62d3d7566a1c06e5645e345cfe871f735271d84546669558b000000006a47304402205b9fbe1a2175c566dd4d498552158ce9427889c7a669b417ba047bfcdb97e93702200b513cd5df33f9ca1e4f3836e262788a5207b7cebaf0471f11bd68113abe69f7012103fa92707a9b45d9d23c09e0c30cad6ea7258e4f9d1431594910d3dc083d0ccaafffffffff0400c817a8040000001976a914f39ecd520ccb8a5e8e4ea7c41a5ec8215e3f77f288ac010000000000000000743ba40b0000001976a914950d8b7cbec7fdf1f9780cbd00870378b3b8eb0488ac0100000000000000d06bf505000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac010000000000000000000000000000001976a914754329f4e57be1787e9f500b7b4b558add38e5e488ac01000000030000002c657470207472616e736665722066726f6d206d756c7469206164647220746f206d756c74692074617267657400000000
```
```json
{
    "hash": "f50bdff56a1626ff487c96ffac6415986bbef4239379c0893126c446e2e95274"
}
```
