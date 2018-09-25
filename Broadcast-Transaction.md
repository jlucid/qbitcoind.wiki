The output hex string from the signing action can now be broadcast to the bitcoin network from the online full node by using the **.bitcoind.sendrawtransaction** function. If successful, the result value contains a transaction ID which can be used to track the state of the transaction on the blockchain.

```C++
//sendrawtransaction "hexstring" ( allowhighfees )

//Submits raw transaction (serialized, hex-encoded) to local node and network.

//Also see createrawtransaction and signrawtransaction calls.

//Arguments:
//1. "hexstring"    (string, required) The hex string of the raw transaction)
//2. allowhighfees    (boolean, optional, default=false) Allow high fees

//Result:
//"hex"             (string) The transaction hash in hex

q)optionalArgs:(enlist `allowhighfees)!(enlist 1b)
q).bitcoind.sendrawtransaction["020000000...";optionalArgs][`result]
"78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
```