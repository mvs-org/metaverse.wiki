## SPECIFICATION

*please replace '$some' with your own parameter as below.*

**all Json-rpc call access localhost:port which is '127.0.0.1:8820'** with HTTP-POST method.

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
Obviously, you can use help command for all commands.
```bash
# see all commands
./mvs-cli help
# see help message of this command
./mvs-cli help $command
```

## CALL LIST

### Account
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

### Address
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


### Balances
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
                "address": "tA9gWjofgvKrB9kkKaewjAQVYtij6R8u1C",
                "confirmed": "0",
                "received": "0",
                "unspent": "0",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tA56jx4ZkC23ARR2TSGjVzNGHG79t9Lah1",
                "confirmed": "394639990000",
                "received": "394639990000",
                "unspent": "394639990000",
                "frozen": "0"
            }
        },
        {
            "balance": {
                "address": "tERYkpJmvEyfSv7BdpYt2RdXcXfJ4WuQu4",
                "confirmed": "0",
                "received": "0",
                "unspent": "0",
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
        },
        {
            "balance": {
                "address": "tUop3B6TJMHUSVM4jxyGgaf2rJ8wENiGtQ",
                "confirmed": "0",
                "received": "0",
                "unspent": "0",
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