## SPECIFICATION

*please replace '$some' with your own parameter as below.*

**all Json-rpc call access localhost:port which is '127.0.0.1:8820'** with HTTP-POST method.

There as some source codes instance: <https://github.com/ViewBTC/mvs-exchange-tools> (keep updating).
Some [Documentation](http://blog.mvs.live/metaverse-setup-guide-for-service/) in Chinese.

if we use
```bash
./mvs-cli $command $param1 $param2
```
that should be equal as below in RPC-CALL case:
POST to http://127.0.0.1:8820/rpc
```json
{
	"method":"$command",
	"params":["$param1", "$param2"]
}
```
Obviously, you should use help command for all commands.
```bash
# see all commands
./mvs-cli help
# see help message of this command
./mvs-cli help $command
```

## CALL LIST

### >>> Account
MVS Accounts are based on [Hierarchical Deterministic, BIP32](https://bitcoin.org/en/glossary/hd-protocol).

It's unnecessary to protect a lot of your random-private-keys, only one master-key which is mnemonic for 24 words.

#### getnewaccount:
generate new account from MVS.
```
./mvs-cli getnewaccount testaccount testaccount
```
```json
{
    "mnemonic": "grass proud sight meat normal quarter diagram explain slush mansion dawn gravity catalog task survey kiss major brick suit tenant version symptom lecture trial",
    "default-address": "tVXYCvbGxqgKFhhfBp6KpqH7wfoYvSwbPr"
}
```
#### getaccount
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

#### importaccount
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

### >>> Address
generate new address from specified account.
**Main-net address begin as 'M': MSCc2y6fyu31fkX4dAwp2qsAPuurcc86rM**
**test-new address begin as 't': tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w**

#### getnewaddress
```bash
./mvs-cli getnewaddress testaccount testaccount
tDFbSYVpNsAkQ4aG84HZhtAGHWJq75r39w
```

#### listaddresses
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


### >>> Balances
#### getbalance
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

#### listbalances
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

#### fetch-balance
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

### >>> Transaction

#### fetch-history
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

#### listtxs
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

#### sendfrom
This is a sample command that will send transaction specifically.
**My change will goes to your sender address.**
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
                "address": "tVfAVefMQ2xifDyW5fNqRbH7qSxpuUDypt",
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
