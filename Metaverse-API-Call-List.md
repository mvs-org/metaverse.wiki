## JSON RPC API Description
***
* ## Endpoint
```sh
http://localhost:8820/rpc
```
* ## Request
```js
{"jsonrpc":"2.0", "id":1, "method":"getmininginfo", "params":[]}
```

* ## Response: 
```js
{
    "id":1,
    "jsonrpc":"2.0",
    "result": {
        "status": "false",
        "height": "648078",
        "rate": "0",
        "difficulty": "22551405875953"
    }
}
```

* ## Error Response
```js
{"jsonrpc":"2.0", "id":1, "error": {"code": -10000, "message": "Method not found"}}
```
## API Methods
* **`Wallet`**
  * [changepasswd](#changepasswd)
  * [deleteaccount](#deleteaccount)
  * [deposit](#deposit)
  * [exportaccountasfile](#exportaccountasfile)
  * [getaccount](#getaccount)
  * [getbalance](#getbalance)
  * [getnewaccount](#getnewaccount)
  * [getnewaddress](#getnewaddress)
  * [importaccount](#importaccount)
  * [importaccountfromfile](#importaccountfromfile)
  * [listaddresses](#listaddresses)
  * [listbalances](#listbalances)
  * [send](#send)
  * [sendfrom](#sendfrom)
  * [sendmore](#sendmore)
  * [validateaddress](#validateaddress)
* **`Mining`**
  * [getmininginfo](#getmininginfo)
  * [getwork](#getwork)
  * [setminingaccount](#setminingaccount)
  * [start](#start)
  * [stop](#stop)
  * [stopall](#stopall)
  * [submitwork](#submitwork)
* **`Blockchain`**
  * [fetchheaderext](#fetchheaderext)
  * [getbestblockhash](#getbestblockhash)
  * [getbestblockheader](#getbestblockheader)
  * [getblock](#getblock)
  * [getmemorypool](#getmemorypool)
  * [getpeerinfo](#getpeerinfo)
  * [getpublickey](#getpublickey)
  * [gettransaction](#gettransaction)
  * [listtxs](#listtxs)
  * [xfetchbalance](#xfetchbalance)
  * [xfetchutxo](#xfetchutxo)
* **`Assets`**
  * [createasset](#createasset)
  * [deleteunissuedasset](#deleteunissuedasset)
  * [getaccountasset](#getaccountasset)
  * [getaddressasset](#getaddressasset)
  * [getasset](#getasset)
  * [issue](#issue)
  * [issuefrom](#issuefrom)
  * [listassets](#listassets)
  * [sendasset](#sendasset)
  * [sendassetfrom](#sendassetfrom)
* **`MultiSign`**
  * [createmultisigtx](#createmultisigtx)
  * [deletemultisig](#deletemultisig)
  * [getnewmultisig](#getnewmultisig)
  * [listmultisig](#listmultisig)
  * [signmultisigtx](#signmultisigtx)
## JSON RPC API Reference
***
>## `Wallet`
* # `changepasswd`
    changepasswd
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `NEWPASSWD` New password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "NEWPASSWD"
    ]
     ```
    ##### Returns
    `Object` - sucess or not

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"changepasswd","params":["test", "123456"],"id":1}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 1, 
        "error": {
            "message": "the option 'NEWPASSWD' is required but missing", 
            "code": 1021
        }
    }
    ```
    
    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"changepasswd","params":["test", "123456", "--password", "test123456"],"id":1}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 1, 
        "result": true
    }
    ```
    ***
* # `deleteaccount`
    deleteaccount
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `LASTWORD` The last word of your private-key phrase.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "LASTWORD"
    ]
     ```
    ##### Returns
    `String` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"deleteaccount","params":["test", "123456", "word"],"id":2}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 2, 
        "result": "delete successfully!"
    }
    ```
    ***
* # `deposit`
    Deposit some etp, then get reward for frozen some etp.
    ##### Parameters (optional)
    1. `-a` or `[--address]` The deposit target address.
    2. `-d` or `[--deposit]` Deposits support [7, 30, 90, 182, 365] days. defaluts to 7 days
    3. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `AMOUNT` How many you will deposit.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "AMOUNT"
    ]
     ```
    ##### Returns
    `Object` - deposit transaction to be send.

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"deposit","params":["test", "123456", "100000000000"],"id":3}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 3, 
        "result": {
            "transaction": {
                "inputs": [
                    {
                        "previous_output": {
                            "index": "1", 
                            "hash": "95766456282830e9d527dae3875546b6602f3d6b394fd375c0c611e3a4323512"
                        }, 
                        "script": "[ 3045022100abc4ba4cd5cdf7aeff93b94e1f5810186a2ca4652cad1466b1069c97702b3ac80220395e12d2d1f29decef0c386531dfc391544c2ae7883c90ed3029c66d386895c501 ] [ 02733174564d4f6e721081f2caedb97612140c59de8ee2be43257924438b09d80b ]", 
                        "sequence": "4294967295", 
                        "address": "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
                    }
                ], 
                "lock_time": "0", 
                "version": "2", 
                "hash": "02cc2fb73a35c5b1b1d15d76e34a674d39702973d2d0d94aa28c7aea8b45b0f3", 
                "outputs": [
                    {
                        "index": "0", 
                        "script": "[ 7062 ] numequalverify dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                        "attachment": {
                            "type": "etp"
                        }, 
                        "value": "100000000000", 
                        "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                    }, 
                    {
                        "index": "1", 
                        "script": "dup hash160 [ 4aa9e07c613f9dde2aae258d5ff3bd7bbbf98348 ] equalverify checksig", 
                        "attachment": {
                            "type": "etp"
                        }, 
                        "value": "4999800299950000", 
                        "address": "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
                    }
                ]
            }
        }
    }
    ```
    ***
* # `exportaccountasfile`
    export account as file
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `LASTWORD` The last word of your master private-key phrase.
    4. `DESTINATION` account info storage file path
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "LASTWORD", 
        "DESTINATION"
    ]
     ```
    ##### Returns
    `String` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"exportaccountasfile","params":["test", "123456", "word", "~/.metaverse/"],"id":4}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 4, 
        "result": "success"
    }
    ```
    ***
* # `getaccount`
    Show account details
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `LASTWORD` The last word of your master private-key phrase.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "LASTWORD"
    ]
     ```
    ##### Returns
    `Object` - 
    1. `name` - account name
    2. `mnemonic-key` - master private key
    3. `address-count` - addresses created
    4. `user-status` - 0:locked, 2: normal

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getaccount","params":["test", "123456", "word"],"id":5}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 5, 
        "result": {
            "user-status": "2", 
            "name": "test", 
            "mnemonic-key": "mother ride despair impose degree truck pet scrub mind art brain galaxy sadness cover crater waste arrest invest hip crush loan brisk pave cheap", 
            "address-count": "2"
        }
    }
    ```
    ***
* # `getbalance`
    Show total balance details of this account.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - balance summaries
    1. `total-confirmed` - total confirmed(unspent) etp amount
    2. `total-received` - total received etp amount
    3. `total-unspent` - total unspent etp amount
    4. `total-available` - total available etp amount
    5. `total-frozen` - total frozen etp amount

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getbalance","params":["test", "123456"],"id":6}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 6, 
        "result": {
            "total-received": "5000000600000000", 
            "total-available": "5000000300000000", 
            "total-confirmed": "600000000", 
            "total-frozen": "300000000", 
            "total-unspent": "5000000600000000"
        }
    }
    ```
    ***
* # `getnewaccount`
    Generate a new account from this wallet.
    ##### Parameters (optional)
    1. `-l` or `[--language]` Options are 'en', 'es', 'ja', 'zh_Hans', 'zh_Hant' and 'any', defaults to 'en'.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - 
    1. `mnemonic` - the master private key of your account
    2. `default-address` - address of the account

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getnewaccount","params":["-l", "en", "test", "123456"],"id":7}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 7, 
        "result": {
            "mnemonic": "actor slam shove essence person between lucky harsh myself hole tomorrow sausage buddy young kitten motor traffic rare wisdom month payment drill vanish oval", 
            "default-address": "MDtdyESeZB73RCYR1G4b7443ModzGwYWrF"
        }
    }
    ```
    ***
* # `getnewaddress`
    Generate new address for this account.
    ##### Parameters (optional)
    1. `-n` or `[--number]` The address count.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Array` - return a list of new address

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getnewaddress","params":["-n", "2", "test", "123456"],"id":8}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 8, 
        "result": [
            "MM6VxRZ9b1GzbapkVCnWwqo3gbe5sDgf9G", 
            "MDuwgNWVp4rHGLcDRro7joees9Z75s9o9X"
        ]
    }
    ```
    ***
* # `importaccount`
    importaccount
    ##### Parameters (optional)
    1. `-i` or `[--hd_index]` Teh HD index for the account.
    2. `-l` or `[--language]` The language identifier of the dictionary of the mnemonic. Options are 'en', 'es', 'ja', 'zh_Hans', 'zh_Hant' and 'any', defaults to 'any'.
    3. `-n` or `[--accoutname]` Account name.
    4. `-p` or `[--password]` Account password.
    ##### Parameters (positional)
    1. `WORD` The set of words that that make up the mnemonic. If not specified the words are read from STDIN.
    ```js
    params:[
        "WORD"
    ]
     ```
    ##### Returns
    `Object` - 
    1. `name` - account name.
    2. `mnemonic` - master private key
    3. `hd_index` - how many addresses generated.
    4. `address` - address list

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"importaccount","params":["-i", "3", "-l", "en", "-n", "test", "-p", "123456", "--WORD", "mother ride despair impose degree truck pet scrub mind art brain galaxy sadness cover crater waste arrest invest hip crush loan brisk pave cheap"],"id":9}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 9, 
        "result": {
            "mnemonic": "mother ride despair impose degree truck pet scrub mind art brain galaxy sadness cover crater waste arrest invest hip crush loan brisk pave cheap", 
            "addresses": [
                "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV", 
                "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2", 
                "MS9m8zpVPkDYAXhmeHmhE3TgJugP3zHtAL"
            ], 
            "name": "test", 
            "hd_index": "3"
        }
    }
    ```
    ***
* # `importaccountfromfile`
    importaccountfromfile
    ##### Parameters (positional)
    1. `FILE` account info file
    2. `PASSWORD` password used to dencrypt account info file
    ```js
    params:[
        "FILE", 
        "PASSWORD"
    ]
     ```
    ##### Returns
    `Object` - 
    1. `name` - account name
    2. `address-count` - address count generated
    3. `unissued-asset-count` - unissued asset count

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"importaccountfromfile","params":["~/.metaverse/test", "123456"],"id":10}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 10, 
        "result": {
            "unissued-asset-count": "0", 
            "name": "test", 
            "address-count": "2"
        }
    }
    ```
    ***
* # `listaddresses`
    List available addresses of this account.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Array` - return the list of generated address

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"listaddresses","params":["test", "123456"],"id":11}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 11, 
        "result": [
            "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV", 
            "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
        ]
    }
    ```
    ***
* # `listbalances`
    List all balance details of each address of this account.
    ##### Parameters (optional)
    1. `-n` or `[--nozero]` List non-zero upsent records.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Array` - return balance of each address
    1. `confirmed` - the address confirmed(unspent) etp amount
    2. `received` - the address received etp amount
    3. `unspent` - the address unspent etp amount
    4. `available` - the address available etp amount
    5. `frozen` - the address frozen etp amount

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"listbalances","params":["test", "123456"],"id":12}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 12, 
        "result": [
            {
                "unspent": "5000000600000000", 
                "received": "5000000600000000", 
                "confirmed": "5000000600000000", 
                "frozen": "300000000", 
                "available": "5000000300000000", 
                "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
            }, 
            {
                "unspent": "0", 
                "received": "0", 
                "confirmed": "0", 
                "frozen": "0", 
                "available": "0", 
                "address": "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
            }
        ]
    }
    ```
    ***
* # `send`
    send etp to a targert address, mychange goes to another existed address of this account.
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    2. `-m` or `[--memo]` The memo to descript transaction
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `TOADDRESS` Send to this address
    4. `AMOUNT` How many you will spend
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "TOADDRESS", 
        "AMOUNT"
    ]
     ```
    ##### Returns
    `Object` - return the transaction

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"send","params":["test", "123456", "MCH7xHbfVD8viUcZ3xgDdSJANhS7DQDJAi", "100000000000"],"id":13}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 13, 
        "result": {
            "inputs": [
                {
                    "previous_output": {
                        "index": "2", 
                        "hash": "ccaa270fbcc55583cfcb911a35a4a4aa92f68c311ecdd62790c63f2c8119c4eb"
                    }, 
                    "script": "[ 3045022100c490ca97e4100a956c70da14b3a3d882a54fa7b3b103c55871ec7c71fbeb1f4702201c2ab0e68ff4cd7175145cb5fca3941179dfa1f53a99e9c4b8c32af55f55d64101 ] [ 0240bc01ddeed51ee13363348b1f992a0e34c9657a1bae91ee4927fb319bdbe8b8 ]", 
                    "sequence": "4294967295", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ], 
            "lock_time": "0", 
            "version": "2", 
            "hash": "ef0f1ba4e7e10f084aa4287d952699e832b77c4c87abbea3e1ba088604c4f745", 
            "outputs": [
                {
                    "index": "0", 
                    "script": "dup hash160 [ 3007c09fdedeebcd243e23ff59ede328c2da5c9f ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "100000000000", 
                    "address": "MCH7xHbfVD8viUcZ3xgDdSJANhS7DQDJAi"
                }, 
                {
                    "index": "1", 
                    "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "4999700299970000", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ]
        }
    }
    ```
    ***
* # `sendfrom`
    send etp from a specified address of this account to target address, mychange goes to from_address.
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    2. `-m` or `[--memo]` The memo to descript transaction
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `FROMADDRESS` Send from this address
    4. `TOADDRESS` Send to this address
    5. `AMOUNT` How many you will spend
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "FROMADDRESS", 
        "TOADDRESS", 
        "AMOUNT"
    ]
     ```
    ##### Returns
    `Object` - return the transaction

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"sendfrom","params":["test", "123456", "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV", "MCH7xHbfVD8viUcZ3xgDdSJANhS7DQDJAi", "100000000000"],"id":14}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 14, 
        "result": {
            "inputs": [
                {
                    "previous_output": {
                        "index": "1", 
                        "hash": "730bc3cd92eb60168a7b30a29246d61ef7670e559c4f256a485e79286da4bba9"
                    }, 
                    "script": "[ 304402205a5b6edde3f00295b0132cca443c68f270205e66be1e4423f6529c1a53de226d022036ba0fe32697813a3e59008611b3a7e21402eaa1674d0a45a3c061c8b4c2f32301 ] [ 0240bc01ddeed51ee13363348b1f992a0e34c9657a1bae91ee4927fb319bdbe8b8 ]", 
                    "sequence": "4294967295", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ], 
            "lock_time": "0", 
            "version": "2", 
            "hash": "c0097c2f729e6745e71f02aa534fd8f9c09f528c016fa6cd3e1501d6f70266d0", 
            "outputs": [
                {
                    "index": "0", 
                    "script": "dup hash160 [ 3007c09fdedeebcd243e23ff59ede328c2da5c9f ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "100000000000", 
                    "address": "MCH7xHbfVD8viUcZ3xgDdSJANhS7DQDJAi"
                }, 
                {
                    "index": "1", 
                    "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "4999500299950000", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ]
        }
    }
    ```
    ***
* # `sendmore`
    send etp to multi target addresses, must specify mychange address.
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    2. `-m` or `[--mychange]` Mychange to this address
    3. `-r` or `[--receivers]` Send to [address:amount]
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - return the transaction

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"sendmore","params":["test", "123456", "-r", "MDqwRYEBqQXVxDQnUGpXJoTsH2RuxmXrrs:100000000000", "-r", "MShZjQLzrYCtwTvNfjgcL2fWGH4GKVZXGT:100000000000"],"id":15}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 15, 
        "result": {
            "inputs": [
                {
                    "previous_output": {
                        "index": "1", 
                        "hash": "ef065f9614e6dbc16f19d8237b75db6e8f5d46cd235dc78039b4be02f3fad736"
                    }, 
                    "script": "[ 3045022100d4ff3269bf374136054edeab0d75fb49e47ca21a81db231378edc97e50fc679102203f7c33579bdbd0db42c8b11034422d75c98427709b965bd310acd127b34bc83201 ] [ 0240bc01ddeed51ee13363348b1f992a0e34c9657a1bae91ee4927fb319bdbe8b8 ]", 
                    "sequence": "4294967295", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ], 
            "lock_time": "0", 
            "version": "2", 
            "hash": "9057283e0996aac98af902fe3139e57435ac3f6bfe9351f226caa01b36007722", 
            "outputs": [
                {
                    "index": "0", 
                    "script": "dup hash160 [ 4134d099f4b24b31c65ac2ca7ff9d561ecc0f7af ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "100000000000", 
                    "address": "MDqwRYEBqQXVxDQnUGpXJoTsH2RuxmXrrs"
                }, 
                {
                    "index": "1", 
                    "script": "dup hash160 [ ce3903c855a170afafa524fbe67b32de63aa1ed6 ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "100000000000", 
                    "address": "MShZjQLzrYCtwTvNfjgcL2fWGH4GKVZXGT"
                }, 
                {
                    "index": "2", 
                    "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "4999200299930000", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ]
        }
    }
    ```
    ***
* # `validateaddress`
    validate address
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `ADDRESS` address
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "ADDRESS"
    ]
     ```
    ##### Returns
    `Boolean` - the address is valid or not

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"validateaddress","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":16}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 16, 
        "result": "valid address MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
    }
    ```
    ***
>## `Mining`
* # `getmininginfo`
    getmining info
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - mining info
    1. `status` - mining or not.
    2. `rate` - hashs/s
    3. `difficulty` - difficulty
    4. `height` - block height

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getmininginfo","params":["test", "123456"],"id":17}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 17, 
        "result": {
            "mining-info": {
                "status": "false", 
                "difficulty": "22811760", 
                "rate": "0", 
                "height": "821"
            }
        }
    }
    ```
    ***
* # `getwork`
    getwork to get mining info
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getwork","params":[],"id":18}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 18, 
        "result": {
            "jsonrpc": "1.0", 
            "id": "1", 
            "result": [
                "0x3581eb99481009c9e42bb667a64658c37422b01c6282b0cbdcdfc821f84b4edb", 
                "0xcdf42a47e552f9b4eb01d44a7b6a2b057fbfa1070f3148fd8e7f937a417ffdc1", 
                "0x00000000000c53b59ac4c124c18bb4cf4b25a146809abce70efd33c1607921dc"
            ]
        }
    }
    ```
    ***
* # `setminingaccount`
    setmining account when pool mining.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `PAYMENT_ADDRESS` the payment address of this account.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "PAYMENT_ADDRESS"
    ]
     ```
    ##### Returns
    `String` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"setminingaccount","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":19}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 19, 
        "result": "setting address [MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2] successfully."
    }
    ```
    ***
* # `start`
    start solo mining.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `String` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"start","params":["test", "123456"],"id":20}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 20, 
        "result": "solo mining started at MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2."
    }
    ```
    ***
* # `stop`
    stop solo mining.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `String` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"stop","params":["test", "123456"],"id":21}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 21, 
        "result": "mining stoped."
    }
    ```
    ***
* # `stopall`
    stop mvsd.
    ##### Parameters (positional)
    1. `ADMINNAME` admin name.
    2. `ADMINAUTH` admin password/authorization.
    ```js
    params:[
        "ADMINNAME", 
        "ADMINAUTH"
    ]
     ```
    ##### Returns
    `String` - mvs server stoped.

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"stopall","params":["administrator", "administrator"],"id":22}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 22, 
        "result": "mvs server stoped."
    }
    ```
    ***
* # `submitwork`
    submitwork to submit mining result.
    ##### Parameters (positional)
    1. `NOUNCE` nounce.
    2. `HEADERHASH` header hash.
    3. `MIXHASH` mix hash.
    ```js
    params:[
        "NOUNCE", 
        "HEADERHASH", 
        "MIXHASH"
    ]
     ```
    ##### Returns
    `Boolean` - return submit success or not

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"submitwork","params":["510e97b19fd66cc1", "3581eb99481009c9e42bb667a64658c37422b01c6282b0cbdcdfc821f84b4edb", "84466639954022912678747341235003283994844539402926174863653111473524386000443"],"id":23}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 23, 
        "result": true
    }
    ```
    ***
>## `Blockchain`
* # `fetchheaderext`
    fetchheaderext
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `NUMBER` Block number, or earliest, latest or pending
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "NUMBER"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"fetchheaderext","params":["test", "123456", "0"],"id":24}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 24, 
        "result": {
            "nonce": "0", 
            "hash": "e1925937802ddd4cf4863ae4a1a33338877dccee1d3a0bbccc6d75b8c240675f", 
            "bits": "1", 
            "previous_block_hash": "0000000000000000000000000000000000000000000000000000000000000000", 
            "number": "0", 
            "transaction_count": "0", 
            "version": "1", 
            "mixhash": "0", 
            "time_stamp": "1508986440", 
            "merkle_tree_hash": "3aa85dd716bd94cab771a93ea8d0ae15df63f11ba01b298ac7091f07cc2da880"
        }
    }
    ```
    ***
* # `getbestblockhash`
    get best blockhash
    ##### Returns
    `String` - best block hash

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getbestblockhash","params":[],"id":25}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 25, 
        "result": "633b3268ede12736e81d151cc344bff8d26b7ade4d80a69db27c6c581a8e1d01"
    }
    ```
    ***
* # `getbestblockheader`
    get best blockheader
    ##### Returns
    `Object` - best block header

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getbestblockheader","params":[],"id":26}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 26, 
        "result": {
            "nonce": "7722496578557022359", 
            "hash": "fa26311f98371f83b737c07cc05d615e0c7b716188c64d24b6df23e17e01d691", 
            "bits": "1", 
            "previous_block_hash": "e1925937802ddd4cf4863ae4a1a33338877dccee1d3a0bbccc6d75b8c240675f", 
            "number": "1", 
            "transaction_count": "0", 
            "version": "1", 
            "mixhash": "47597797143417045886903555345346333109819709284889931755188005936950690907038", 
            "time_stamp": "1509096803", 
            "merkle_tree_hash": "f91fcae5d3223441175735e7adb318004a6e7400eb01b6f3df13fa4b1e3feab9"
        }
    }
    ```
    ***
* # `getblock`
    Get sepcified block header from wallet.
    ##### Parameters (positional)
    1. `HASH` block hash.
    2. `JSON` use json format or not, default is false
    ```js
    params:[
        "HASH", 
        "JSON"
    ]
     ```
    ##### Returns
    `Object` - block detail

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getblock","params":["2e308fbcd08623f67c2057c19b53e82512388c354729eef86aba923dc9d162e6", "--json", "true"],"id":27}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 27, 
        "result": {
            "header": {
                "result": {
                    "nonce": "1187693506412349803", 
                    "hash": "2e308fbcd08623f67c2057c19b53e82512388c354729eef86aba923dc9d162e6", 
                    "bits": "1", 
                    "number": "2", 
                    "transaction_count": "1", 
                    "mixhash": "102715073292893923628290858396344150009889387711784906893245729235330861356261", 
                    "version": "1", 
                    "previous_block_hash": "9b5c9a2d71b40d61a28729ad290a82d059e303bb2a18ef3c5e4c541c786ea3bf", 
                    "time_stamp": "1509342591", 
                    "merkle_tree_hash": "1b101da51413938f75ccaa5608a9885a3ae2a5fb523caf3ca74bc284302dfc09"
                }
            }, 
            "txs": {
                "transactions": [
                    {
                        "inputs": [
                            {
                                "previous_output": {
                                    "index": "4294967295", 
                                    "hash": "0000000000000000000000000000000000000000000000000000000000000000"
                                }, 
                                "sequence": "0", 
                                "script": "[ 0102 ]"
                            }
                        ], 
                        "lock_time": "0", 
                        "version": "1", 
                        "hash": "1b101da51413938f75ccaa5608a9885a3ae2a5fb523caf3ca74bc284302dfc09", 
                        "outputs": [
                            {
                                "index": "0", 
                                "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                                "attachment": {
                                    "type": "etp"
                                }, 
                                "value": "300000000", 
                                "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                            }
                        ]
                    }
                ]
            }
        }
    }
    ```
    ***
* # `getmemorypool`
    Returns all transactions in memory pool.
    ##### Returns
    `Array` - list of transactions

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getmemorypool","params":[],"id":28}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 28, 
        "result": [
            {
                "inputs": [
                    {
                        "previous_output": {
                            "index": "2", 
                            "hash": "ccaa270fbcc55583cfcb911a35a4a4aa92f68c311ecdd62790c63f2c8119c4eb"
                        }, 
                        "script": "[ 3045022100c490ca97e4100a956c70da14b3a3d882a54fa7b3b103c55871ec7c71fbeb1f4702201c2ab0e68ff4cd7175145cb5fca3941179dfa1f53a99e9c4b8c32af55f55d64101 ] [ 0240bc01ddeed51ee13363348b1f992a0e34c9657a1bae91ee4927fb319bdbe8b8 ]", 
                        "sequence": "4294967295", 
                        "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                    }
                ], 
                "lock_time": "0", 
                "version": "2", 
                "hash": "ef0f1ba4e7e10f084aa4287d952699e832b77c4c87abbea3e1ba088604c4f745", 
                "outputs": [
                    {
                        "index": "0", 
                        "script": "dup hash160 [ 3007c09fdedeebcd243e23ff59ede328c2da5c9f ] equalverify checksig", 
                        "attachment": {
                            "type": "etp"
                        }, 
                        "value": "100000000000", 
                        "address": "MCH7xHbfVD8viUcZ3xgDdSJANhS7DQDJAi"
                    }, 
                    {
                        "index": "1", 
                        "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                        "attachment": {
                            "type": "etp"
                        }, 
                        "value": "4999700299970000", 
                        "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                    }
                ]
            }
        ]
    }
    ```
    ***
* # `getpeerinfo`
    get peer info
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Array` - list of peers

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getpeerinfo","params":["test", "123456"],"id":29}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 29, 
        "result": [
            "138.68.15.134:5251", 
            "198.199.84.199:5251", 
            "178.62.83.250:5251"
        ]
    }
    ```
    ***
* # `getpublickey`
    getpublickey
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `ADDRESS` Address.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "ADDRESS"
    ]
     ```
    ##### Returns
    `Object` - return the public key

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getpublickey","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":30}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 30, 
        "result": {
            "public-key": "02733174564d4f6e721081f2caedb97612140c59de8ee2be43257924438b09d80b", 
            "address": "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
        }
    }
    ```
    ***
* # `gettransaction`
    gettransaction
    ##### Parameters (positional)
    1. `HASH` The Base16 transaction hash of the transaction to get. If not specified the transaction hash is read from STDIN.
    ```js
    params:[
        "HASH"
    ]
     ```
    ##### Returns
    `Object` - get the transaction

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"gettransaction","params":["7cd20505a86400120c82be4f56d3c07a81007d51976dfc5e952296fce95afbad"],"id":31}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 31, 
        "result": {
            "inputs": [
                {
                    "previous_output": {
                        "index": "2", 
                        "hash": "9057283e0996aac98af902fe3139e57435ac3f6bfe9351f226caa01b36007722"
                    }, 
                    "script": "[ 304402202b0ea05973fd39a1f335bf951732520fbb65619893048ba3454c3b84c5a28ccf0220694e69f0d7aae622fe99fa3eac423dfb6b74d9fab9b0f9e3fe518a03db4ab93b01 ] [ 0240bc01ddeed51ee13363348b1f992a0e34c9657a1bae91ee4927fb319bdbe8b8 ]", 
                    "sequence": "4294967295", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ], 
            "lock_time": "0", 
            "hash": "7cd20505a86400120c82be4f56d3c07a81007d51976dfc5e952296fce95afbad", 
            "outputs": [
                {
                    "index": "0", 
                    "script": "dup hash160 [ 4134d099f4b24b31c65ac2ca7ff9d561ecc0f7af ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "100000000000", 
                    "address": "MDqwRYEBqQXVxDQnUGpXJoTsH2RuxmXrrs"
                }, 
                {
                    "index": "1", 
                    "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                    "attachment": {
                        "type": "etp"
                    }, 
                    "value": "4999100299920000", 
                    "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                }
            ], 
            "height": "0", 
            "version": "2"
        }
    }
    ```
    ***
* # `listtxs`
    List transactions details of this account.
    ##### Parameters (optional)
    1. `-a` or `[--address]` Address.
    2. `-e` or `[--height]` Get tx according height. eg: -e start-height:end-height will return tx between [start-height, end-height)
    3. `-i` or `[--index]` Page index.
    4. `-l` or `[--limit]` Transaction count per page.
    5. `-s` or `[--symbol]` Asset symbol.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - return transactions

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"listtxs","params":["test", "123456"],"id":32}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 32, 
        "result": {
            "current_page": "1", 
            "transaction_count": "3", 
            "total_page": "1", 
            "transactions": [
                {
                    "inputs": [
                        {
                            "script": "[ 0102 ]", 
                            "address": ""
                        }
                    ], 
                    "direction": "receive", 
                    "hash": "1b101da51413938f75ccaa5608a9885a3ae2a5fb523caf3ca74bc284302dfc09", 
                    "timestamp": "1509342591", 
                    "height": "2", 
                    "outputs": [
                        {
                            "etp-value": "300000000", 
                            "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                            "own": "true", 
                            "attachment": {
                                "type": "etp"
                            }, 
                            "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                        }
                    ]
                }, 
                {
                    "inputs": [
                        {
                            "script": "[ 0101 ]", 
                            "address": ""
                        }
                    ], 
                    "direction": "receive", 
                    "hash": "12704aff83538708690c5e231b6d35cbb211a1bcab164d94da0357034089832d", 
                    "timestamp": "1509339103", 
                    "height": "1", 
                    "outputs": [
                        {
                            "etp-value": "300000000", 
                            "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                            "own": "true", 
                            "attachment": {
                                "type": "etp"
                            }, 
                            "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                        }
                    ]
                }, 
                {
                    "inputs": [
                        {
                            "script": "[ 36653634633230393862383462303461306439663631613630643562633866356638306633376531396633616439633339626665343139646234323262333363 ]", 
                            "address": ""
                        }
                    ], 
                    "direction": "receive", 
                    "hash": "3aa85dd716bd94cab771a93ea8d0ae15df63f11ba01b298ac7091f07cc2da880", 
                    "timestamp": "1508986440", 
                    "height": "0", 
                    "outputs": [
                        {
                            "etp-value": "5000000000000000", 
                            "script": "dup hash160 [ 2759a0422370c52ac7bc57f6b3a082877bf40400 ] equalverify checksig", 
                            "own": "true", 
                            "attachment": {
                                "type": "etp"
                            }, 
                            "address": "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV"
                        }
                    ]
                }
            ]
        }
    }
    ```
    ***
* # `xfetchbalance`
    xfetchbalance
    ##### Parameters (positional)
    1. `ADDRESS` Address.
    ```js
    params:[
        "ADDRESS"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"xfetchbalance","params":["MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":33}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 33, 
        "result": {
            "balance": {
                "frozen": "0", 
                "received": "0", 
                "confirmed": "0", 
                "unspent": "0", 
                "address": "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"
            }
        }
    }
    ```
    ***
* # `xfetchutxo`
    xfetchutxo
    ##### Parameters (positional)
    1. `AMOUNT` Amount.
    2. `ADDRESS` Address.
    ```js
    params:[
        "AMOUNT", 
        "ADDRESS"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"xfetchutxo","params":["0", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":34}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 34, 
        "result": {
            "points": [
                {
                    "index": "1", 
                    "hash": "7cd20505a86400120c82be4f56d3c07a81007d51976dfc5e952296fce95afbad"
                }
            ], 
            "change": "4999100299920000"
        }
    }
    ```
    ***
>## `Assets`
* # `createasset`
    createasset
    ##### Parameters (optional)
    1. `-d` or `[--description]` The asset description.
    2. `-i` or `[--issuer]` The asset issuer.defaults to account name.
    3. `-n` or `[--decimalnumber]` The asset amount decimal number.
    4. `-s` or `[--symbol]` The asset symbol/name. Global unique.
    5. `-v` or `[--volume]` The asset maximum supply volume.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"createasset","params":["test", "123456"],"id":35}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 35, 
        "error": {
            "message": "the option '--symbol' is required but missing", 
            "code": 1021
        }
    }
    ```
    ***
* # `deleteunissuedasset`
    deleteunissuedasset
    ##### Parameters (optional)
    1. `-s` or `[--symbol]` The asset symbol/name. Global unique.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"deleteunissuedasset","params":["test", "123456"],"id":36}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 36, 
        "error": {
            "message": "the option '--symbol' is required but missing", 
            "code": 1021
        }
    }
    ```
    ***
* # `getaccountasset`
    getaccountasset
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `SYMBOL` Asset symbol.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "SYMBOL"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getaccountasset","params":["test", "123456", "ZGC"],"id":37}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 37, 
        "result": {
            "assets": ""
        }
    }
    ```
    ***
* # `getaddressasset`
    getaddressasset
    ##### Parameters (positional)
    1. `ADDRESS` address
    ```js
    params:[
        "ADDRESS"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getaddressasset","params":["MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":38}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 38, 
        "result": {
            "assets": ""
        }
    }
    ```
    ***
* # `getasset`
    getasset
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `SYMBOL` Asset symbol.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "SYMBOL"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getasset","params":["test", "123456", "ZGC"],"id":39}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 39, 
        "result": {
            "assets": [
                {
                    "status": "issued", 
                    "description": "zgc", 
                    "symbol": "ZGC", 
                    "decimal_number": "0", 
                    "maximum_supply": "100000", 
                    "address": "MWUPQtCw2inJo1fmo8VnKGkedsgFZDkQf3", 
                    "issuer": "18390871195"
                }
            ]
        }
    }
    ```
    ***
* # `issue`
    issue
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 10 etp
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `SYMBOL` issued asset symbol
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "SYMBOL"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"issue","params":["test", "123456", "ZGC"],"id":40}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 40, 
        "error": {
            "message": "asset symbol is already exist in blockchain", 
            "code": 5009
        }
    }
    ```
    ***
* # `issuefrom`
    issuefrom
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 10 etp
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `ADDRESS` target address
    4. `SYMBOL` issued asset symbol
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "ADDRESS", 
        "SYMBOL"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"issuefrom","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2", "ZGC"],"id":41}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 41, 
        "error": {
            "message": "asset symbol is already exist in blockchain", 
            "code": 5009
        }
    }
    ```
    ***
* # `listassets`
    list assets details.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"listassets","params":["test", "123456"],"id":42}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 42, 
        "result": {
            "assets": ""
        }
    }
    ```
    ***
* # `sendasset`
    sendasset
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `ADDRESS` Asset receiver.
    4. `SYMBOL` Asset symbol/name.
    5. `AMOUNT` Asset count.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "ADDRESS", 
        "SYMBOL", 
        "AMOUNT"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"sendasset","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2", "ZGC", "100000000000"],"id":43}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 43, 
        "error": {
            "message": "not enough etp in from address or you are't own from address!", 
            "code": 5302
        }
    }
    ```
    ***
* # `sendassetfrom`
    sendassetfrom
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `FROMADDRESS` from address
    4. `TOADDRESS` target address
    5. `SYMBOL` asset symbol
    6. `AMOUNT` The asset amount shares
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "FROMADDRESS", 
        "TOADDRESS", 
        "SYMBOL", 
        "AMOUNT"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"sendassetfrom","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2", "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV", "ZGC", "100000000000"],"id":44}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 44, 
        "error": {
            "message": "not enough etp in from address or you are't own from address!", 
            "code": 5302
        }
    }
    ```
    ***
>## `MultiSign`
* # `createmultisigtx`
    createmultisigtx
    ##### Parameters (optional)
    1. `-f` or `[--fee]` The fee of tx. default_value 0.0001 etp
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `FROMADDRESS` Send from this address
    4. `TOADDRESS` Send to this address
    5. `AMOUNT` How many you will spend
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "FROMADDRESS", 
        "TOADDRESS", 
        "AMOUNT"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"createmultisigtx","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2", "MBVDxEdhpyA1SvAnFhRxuUmsh5TsaURieV", "100000000000"],"id":45}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 45, 
        "error": {
            "message": "from address is not script address.", 
            "code": 4015
        }
    }
    ```
    ***
* # `deletemultisig`
    deletemultisig
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `ADDRESS` The multisig script corresponding address.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "ADDRESS"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"deletemultisig","params":["test", "123456", "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2"],"id":46}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 46, 
        "error": {
            "message": "MEhwjsxeqVwPzWFqxzAPcFqnh3HSdgUuS2 multisig record not found.", 
            "code": 5203
        }
    }
    ```
    ***
* # `getnewmultisig`
    getnewmultisig
    ##### Parameters (optional)
    1. `-d` or `[--description]` multisig record description.
    2. `-k` or `[--publickey]` cosigner public key used for multisig
    3. `-m` or `[--signaturenum]` Account multisig signature number.
    4. `-n` or `[--publickeynum]` Account multisig public key number.
    5. `-s` or `[--selfpublickey]` the public key belongs to this account.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"getnewmultisig","params":["test", "123456"],"id":47}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 47, 
        "error": {
            "message": "the option '--publickeynum' is required but missing", 
            "code": 1021
        }
    }
    ```
    ***
* # `listmultisig`
    listmultisig
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"listmultisig","params":["test", "123456"],"id":48}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 48, 
        "result": {
            "multisig": ""
        }
    }
    ```
    ***
* # `signmultisigtx`
    signmultisigtx
    ##### Parameters (optional)
    1. `-b` or `[--broadcast]` Broadcast the tx if it is fullly signed.
    ##### Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `TRANSACTION` The input Base16 transaction to sign.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH", 
        "TRANSACTION"
    ]
     ```
    ##### Returns
    `Object` - 

    ##### Example
    ```js
    // Request
    curl -X POST --data '{"jsonrpc":"2.0","method":"signmultisigtx","params":["test", "123456", "TRANSACTION"],"id":49}'

    // Response
    {
        "jsonrpc": "2.0", 
        "id": 49, 
        "error": {
            "message": "the argument ('TRANSACTION') for option '--TRANSACTION' is invalid", 
            "code": 1021
        }
    }
    ```
    ***
