Bitcoin transactions involve inputs and outputs, inputs are bitcoins you can combine together to use in a transaction (like the coins in your pocket), and outputs are the amounts of bitcoin sent to new addresses as part of the transaction. In the example below, a transaction is created to spend the funds associated with the watch-only address in the previous section. To create a new transaction, we use the **.bitcoind.createrawtransaction** function which takes as a ﬁrst argument a dictionary containing the transaction ID (txid) and vout of the input to the transaction. This information was already presented in the previous section, and is contained in the output of the **.bitcoind.listunspent** function. The second argument, the outputs variable, is again a dictionary containing as key the addresses to send bitcoin to and the associated amount. In this case, we have one input and one output, so we are moving bitcoin from one address to another. The ﬁnal two arguments are optional and correspond to the locktime and replacable values which are out of the scope of this document.

```C++
//createrawtransaction [{"txid":"id","vout":n},...] {"address":amount,"data":"hex",...} ( locktime ) ( replaceable )

//Create a transaction spending the given inputs and creating new outputs.
//Outputs can be addresses or data.
//Returns hex-encoded raw transaction.
//Note that the transaction's inputs are not signed, and
//it is not stored in the wallet or transmitted to the network.

//Arguments:
//1. "inputs"                (array, required) A json array of json objects
//     [
//       {
//         "txid":"id",    (string, required) The transaction id
//         "vout":n,         (numeric, required) The output number
//         "sequence":n      (numeric, optional) The sequence number
//       }
//       ,...
//     ]
//2. "outputs"               (object, required) a json object with outputs
//    {
//      "address": x.xxx,    (numeric or string, required) The key is the bitcoin address, the numeric value (can be //string) is the BTC amount
//      "data": "hex"      (string, required) The key is "data", the value is hex encoded data
//      ,...
//    }
//3. locktime                  (numeric, optional, default=0) Raw locktime. Non-0 value also locktime-activates inputs
//4. replaceable               (boolean, optional, default=false) Marks this transaction as BIP125 replaceable.
//                             Allows this transaction to be replaced by a transaction with higher fees. If provided, it //is an error if explicit sequence numbers are incompatible.

//Result:
//"transaction"              (string) hex string of the transaction

q)txid:"ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa"
q)sendToAddr:`bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j
q)inputs:enlist `txid`vout!(txid;0)
q)outputs:(enlist sendToAddr)!enlist 0.01071
q)optionalArgs:`locktime`replaceable!(0;1b)
q).bitcoind.createrawtransaction[inputs;outputs;optionalArgs]
result|"0200000001fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff01985710000000000016001414111059a51c4a7d00babfac805ee918605b87b400000000"]
error | 0n
id    | 0f
```

To double check that the hex string created corresponds to the desired input, use the **bitcoind.decoderawtransaction** function to transform back to a dictionary

```C++
//decoderawtransaction "hexstring" ( iswitness )

//Return a JSON object representing the serialized, hex-encoded transaction.

//Arguments:
//1. "hexstring"      (string, required) The transaction hex string
//2. iswitness          (boolean, optional) Whether the transaction hex is a serialized witness transaction
//                         If iswitness is not present, heuristic tests will be used in decoding

q).bitcoind.decoderawtransaction["0200000001fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff01985710000000000016001414111059a51c4a7d00babfac805ee918605b87b400000000"][`result]
txid    | "78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
hash    | "78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
version | 2f
size    | 82f
vsize   | 82f
locktime| 0f
vin     | +`txid`vout`scriptSig`sequence!(,"ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa";,0f;,`asm`hex!("";"");,4.294967e+09)
vout    | +`value`n`scriptPubKey!(,0.01071;,0f;,`asm`hex`reqSigs`type`addresses!("0 14111059a51c4a7d00babfac805ee918605b87b4";"001414111059a51c4a7d00babfac805ee918605b87b4";1f;"witness_v0_keyhash";,"bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j"))
```




The above step of creating a transaction can be performed on either and online or oﬄine computer. The output result, however, needs to transferred to the oﬄine wallet for private key signing, described in the next session.

