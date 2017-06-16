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
There as some source codes instance: <https://github.com/ViewBTC/mvs-exchange-tools> (keep updating).

Some [Documentation For Server Setup](http://blog.mvs.live/metaverse-setup-guide-for-service/) in Chinese.

# CALL LIST
## >>> Blocks
```bash
# Inquiry the block hash, specify height
./mvs-cli fetch-header -t  $block_height
# Inquiry the block structure, specify block hash.
./mvs-cli getblock  $block_hash --json=true
```

## >>> Account
MVS Account is based on [Hierarchical Deterministic, BIP32](https://bitcoin.org/en/glossary/hd-protocol).

It's unnecessary to protect a lot of your random-private-keys, only one master-key which is mnemonic for 24 words.

**It's very important to backup your master-key's mnemonic phrase. If you lost it, all assets gone.**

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
We show examples in testnet.

### getnewaddress
```bash
./mvs-cli getnewaddress testaccount testaccount
tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w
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

### fetch-tx
see transaction of specified hash.
```bash
./mvs-cli fetch-tx 90085d2fbc39290220548bb2c719c1863714507395175c8ea8e622359410ac72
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
see transactions that related my account.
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
list whole network assets if without specify account.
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
```bash
./mvs-cli getaccountasset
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

### createasset
Create asset at local, will be pushed to metaverse blockchain by command 'issue'.
```bash
./mvs-cli createasset chenhao1 chenhao1 -d "chenhao test" -s CHENHAO -v 10000000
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
### issuefrom


### sendasset
```bash
./mvs-cli sendasset chenhao1 chenhao1 tCtwTim6PWGd9KjSnoKLW5MYtCH4JnT72m CHENHAO.T5 10
```
```json
{
    "transaction": {
        "hash": "99e941461fe115310115e61513999d8ef2379b47616cfe9c07534509e75027db",
        "inputs": [
            {
                "address": "tDE4Y5zjBb9m63ZuDfzGa2Qs5jMNeqW5e4",
                "previous_output": {
                    "hash": "1aa5782462486c07c5cee3cbb7626c9f83a521ed14a9ae525a63b1a03088988a",
                    "index": "0"
                },
                "script": "[ 3045022100e6fb3df2066234bf6adde83fd619b551faf5e0af1a980f1ecb883639f59a9f0c02201a3927275fd36f569b3de34b93c53aaa3f86e9abf765edecac4f5249717722ab01 ] [ 0330e6a6df5dd73273f4af26cd858864b447bf8f04c900969334a005f52a6d060f ]",
                "sequence": "4294967295"
            },
            {
                "address": "tNUL6KNSm43XoZrcUzY3wfKMGqgxvzKTXx",
                "previous_output": {
                    "hash": "5a226967dd1a46030b048def21c61d609e62fc34d495ef7cf8162111790308eb",
                    "index": "2"
                },
                "script": "[ 3045022100cdb9d609eb4a251de2801c8bf6cd725ebc851865cb6132c258cfce3a164f96c2022047201cc7ebfd667a2aba12ed2eb0cadecf3f7ea2d1f18fba3eeb396783c57eb701 ] [ 032264f3409f54a324829beaea6eb3d7cb9a47bc21d8f06b3a7f78722e464732aa ]",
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
                    "symbol": "CHENHAO.T5",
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
                    "symbol": "CHENHAO.T5",
                    "quantity": "9999989976999990"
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
            "symbol": "CHENHAO.T5",
            "quantity": "9999989977000000",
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

### sendassetfrom