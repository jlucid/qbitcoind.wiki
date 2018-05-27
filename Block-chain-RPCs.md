# Supported Functions

* [getbestblockhash](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-best-block-hash)
* [getblock](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-block)

## Get Best Block Hash

Spec: [getbestblockhash](https://bitcoin.org/en/developer-reference#getbestblockhash)

Args: None

Example:
```C++
  q).bitcoind.getbestblockhash[]
  result| "0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2"
  error | 0n
  id    | 0f
```

## Get Block

Spec: [getblock](https://bitcoin.org/en/developer-reference#getblock)

Args: <br/>1. Block hash (String)<br/>2. Verbose (Int) 1,2 or 3

Example:
```C++
  q)B:.bitcoind.getblock["0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2";2]
  q)B[`result]
  hash             | "0000000000000000001fab587ab4749b57769cd8c4904e120ba4e5694..
  confirmations    | 1f
  strippedsize     | 809763f
  size             | 1064357f
  weight           | 3493646f
  height           | 524651f
  version          | 5.368709e+08
  versionHex       | "20000000"
  merkleroot       | "159a72b589414dc868c983fa5ce411b3cd922718f8b8246a866ca0585..
  tx               | +`txid`hash`version`size`vsize`locktime`vin`vout`hex!(("a6..
  time             | 1.527426e+09
  mediantime       | 1.527422e+09
  nonce            | 3.212746e+09
  bits             | "17415a49"
  difficulty       | 4.30695e+12
  chainwork        | "000000000000000000000000000000000000000001dc6f2f8140340b3..
  previousblockhash| "000000000000000000221dc1f5ec6906f8b4fd0491926a52a2bfeb852..
```