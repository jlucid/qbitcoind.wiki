Signing a transaction is the next important step in which the private keys associated with the spending addresses are required. The function which can be used to perform the signing action is called **.bitcoind.signrawtransaction**, and its argument list is given below. Note, this step should be performed on an oﬄine computer for increased security. Below, the scriptPubKey value is again taken from the output of the function **.bitcoind.listunspent**.

```C++
//signrawtransaction "hexstring" ( [{"txid":"id","vout":n,"scriptPubKey":"hex","redeemScript":"hex"},...] //["privatekey1",...] sighashtype )

//Sign inputs for raw transaction (serialized, hex-encoded).
//The second optional argument (may be null) is an array of previous transaction outputs that
//this transaction depends on but may not yet be in the block chain.
//The third optional argument (may be null) is an array of base58-encoded private
//keys that, if given, will be the only keys used to sign the transaction.


//Arguments:
//1. "hexstring"     (string, required) The transaction hex string
//2. "prevtxs"       (string, optional) An json array of previous dependent transaction outputs
//     [               (json array of json objects, or 'null' if none provided)
//       {
//         "txid":"id",             (string, required) The transaction id
//         "vout":n,                  (numeric, required) The output number
//         "scriptPubKey": "hex",   (string, required) script key
//         "redeemScript": "hex",   (string, required for P2SH or P2WSH) redeem script
//         "amount": value            (numeric, required) The amount spent
//       }
//       ,...
//    ]
//3. "privkeys"     (string, optional) A json array of base58-encoded private keys for signing
//    [                  (json array of strings, or 'null' if none provided)
//      "privatekey"   (string) private key in base58-encoding
//      ,...
//    ]
//4. "sighashtype"     (string, optional, default=ALL) The signature hash type. Must be one of
//       "ALL"
//       "NONE"
//       "SINGLE"
//       "ALL|ANYONECANPAY"
//       "NONE|ANYONECANPAY"
//       "SINGLE|ANYONECANPAY"

q)hexstring:"0200000001fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff01985710000000000016001414111059a51c4a7d00babfac805ee918605b87b400000000"
q)txid:"ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa"
q)scriptPubKey:"0014b6c340558760ad8b64ed30c8c503aae746459aab"
q)prevtxsValues:(txid;0f;scriptPubKey;0.01071273)
q)prevtxs:enlist `txid`vout`scriptPubKey`amount!prevtxsValues
q)privkeys:enlist "Private Key Goes Here"
q)optionalArgs::`prevtxs`privkeys!(prevtxs;privkeys)
q).bitcoind.signrawtransaction[hexstring;optionalArgs]
result| `hex`complete!("02000000000101fa9...";1b)
error | 0n
id    | 0f
```

Note that the previous two steps of creating a transaction and signing a transactions can also be performed on the Trezor hardware wallet using the ”[Sign without Sending](https://freedomnode.com/blog/96/four-hidden-features-in-bitcoin-trezor-you-may-not-know-about)” option, and will produce a similar hex value as shown in the example above.

