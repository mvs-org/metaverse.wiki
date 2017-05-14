## Examples

** please replace '$some' with your own parameter as below. **
* all rpc-call access localhost:port is '127.0.0.1:8820' *

if we use
```bash
./mvs-cli $command $param1 $param2
```
that should be equal as below in RPC-CALL case:
```json
{
	"method":"$command",
	"params":["$param1", "$param2"]
}
```