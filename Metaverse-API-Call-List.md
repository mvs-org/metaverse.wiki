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
It's unnecessary to protected a lot of your random-private-keys, only one master-key which is mnemonic for 24 words.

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

### Address
