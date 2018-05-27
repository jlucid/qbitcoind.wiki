# Supported Functions

* [getbestblockhash](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-best-block-hash)
* [getblock](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-block)
* [getblockchaininfo](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-block-chain-info)
* [getblockcount](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-block-count)
* [getblockhash](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-block-hash)
* [getblockheader](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-block-header)
* [getchaintips](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-chain-tips)
* [getdifficulty](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-difficulty)
* [getmempoolancestors](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-memory-pool-ancestors)
* [getmempooldescendents](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-memory-pool-descendants)
* [getmempoolentry](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-memory-pool-entry)
* [getmempoolinfo](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-memory-pool-information)
* [getrawmempool](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-raw-memory-pool-info)
* [gettxout](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-transaction-output-information)
* [gettxoutproof](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-transaction-output-proof)
* [gettxoutsetinfo](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#get-statistics-about-unspent-transactions-utxos)
* [preciousblock](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#precious-block)
* [pruneblockchain](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#prune-blockchain)
* [verifychain](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#verify-local-block-chain)
* [verifytxoutproof](https://github.com/jlucid/qbitcoind/wiki/Block-chain-RPCs#verify-proof-corresponds-to-transaction-in-a-block)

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

## Get Block Chain info

Spec: [getblockchaininfo](https://bitcoin.org/en/developer-reference#getblockchaininfo)

Args: None

Example:
```C++
  q).bitcoind.getblockchaininfo[][`result]
  chain               | "main"
  blocks              | 524651f
  headers             | 524651f
  bestblockhash       | "0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2"
  difficulty          | 4.30695e+12
  mediantime          | 1.527422e+09
  verificationprogress| 0.9999923
  initialblockdownload| 0b
  chainwork           | "000000000000000000000000000000000000000001dc6f2f8140340b3c7a06b0"
  size_on_disk        | 1.932931e+11
  pruned              | 0b
  softforks           | +`id`version`reject!(("bip34";"bip66";"bip65");2 3 4f;((,`status)!,1b;(,`status)!,1b;(,`status)!,1b))
  bip9_softforks      | `csv`segwit!+`status`startTime`timeout`since!(("active";"active");1.462061e+09 
  1.479168e+09;1.493597e+09 1.510704e+09;419328 481824f)
  warnings            | ""
```

## Get Block Count

Spec: [getblockcount](https://bitcoin.org/en/developer-reference#getblockcount)

Args: None

Example:
```C++
  q).bitcoind.getblockcount[] 
  result| 524651
  error |
  id    | 0
```

## Get Block hash

Spec: [getblockhash](https://bitcoin.org/en/developer-reference#getblockhash)

Args: Height (Int)

Example:
```C++
  q).bitcoind.getblockhash[524651]
  result| "0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2"
  error | 0n
  id    | 0f
```

## Get Block Header

Spec: [getblockheader](https://bitcoin.org/en/developer-reference#getblockheader)

Args: <br/>1. Hash (String) <br/>2. Verbose (Boolean)

Example:
```C++
  q).bitcoind.getblockheader["0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2";0b]
  result| "000000202b8d582f85ebbfa2526a929104fdb4f80669ecf5c11d220000000000000000002e168b5e58a06c866a24b8f8182792cdb311e45cfa83c968c84d4189b5729a1582ab0a5b495a4117c49d7ebf"
  error | 0n
  id    | 0f
  q).bitcoind.getblockheader["0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2";1b]
  result| `hash`confirmations`height`version`versionHex`merkleroot`time`mediantime`nonce`bits`difficulty`chainwork`previousblockhash`nextblockhash!("0000000000000000001fab587ab4749b57769cd8c4904e120ba4e56948d48db2";3f;524651f;5.368709e+08;"20000000";"159a72b589414dc868c983fa5ce411b3cd922718f8b8246a866ca0585e8b162e";1.527426e+09;1.527422e+09;3.212746e+09;"17415a49";4.30695e+12;"000000000000000000000000000000000000000001dc6f2f8140340b3c7a06b0";"000000000000000000221dc1f5ec6906f8b4fd0491926a52a2bfeb852f588d2b";"000000000000000000043d770b5ddce8a3648be3019a0d1764fd53546d29fd63")
  error | 0n
  id    | 0f
```

## Get Chain Tips

Spec: [getchaintips](https://bitcoin.org/en/developer-reference#getchaintips)

Args: None

Example:
```C++
  q).bitcoind.getchaintips[]
  result| +`height`hash`branchlen`status!(,524653f;,"00000000000000000025b07b0a366388764daccd29a4331810401b2a7ee0ab0e";,0f;,"active")
  error | 0n
  id    | 0f
```

## Get Difficulty

Spec: [getdifficulty](https://bitcoin.org/en/developer-reference#getdifficulty) 

Args: None

Example:
```C++
  q).bitcoind.getdifficulty[] 
  result| 4.30695e+12
  error |
  id    | 0
```

## Get Memory Pool Ancestors

Spec: [getmempoolancestors](https://bitcoin.org/en/developer-reference#getmempoolancestors)

Args: <br/>1. Transaction ID (String) 2. Verbose (Boolean)

Example:
```C++
  q).bitcoind.getmempoolancestors["43885bc8d47937d4dcaf6c50ce55e34cdee75a8048153d8442a754fe03a26111";0b]
  result| ,"7083d43c5947c177b24ecf547c4e711203a4920b067e2d20df0fe6113bcd4c28"
  error | 0n
  id    | 0f
  q).bitcoind.getmempoolancestors["43885bc8d47937d4dcaf6c50ce55e34cdee75a8048153d8442a754fe03a26111";1b][`result]
                                                                | size fee      modifiedfee time         height descendantcount descendantsize descendantfees ancestorcount ancestorsize ancestorfees wtxid                                                              depends
----------------------------------------------------------------| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
7083d43c5947c177b24ecf547c4e711203a4920b067e2d20df0fe6113bcd4c28| 5570 0.005582 0.005582    1.527428e+09 524654 2               5759           560460         1             5570         558200       "7083d43c5947c177b24ecf547c4e711203a4920b067e2d20df0fe6113bcd4c28"
```

## Get Memory Pool Descendants

Spec: [getmempooldescendants](https://bitcoin.org/en/developer-reference#getmempooldescendants)

Args: <br/>1. Transaction ID (String) 2. Verbose (Boolean)

Example:
```C++
  q).bitcoind.getmempooldescendants["061324a996e1ce925f753e6d2404470dd38c8c251a1118f8f8fe5a6b6b01852e";0b]
  result| 0n
  error | `code`message!(-5f;"Transaction not in mempool")
  id    | 0f
```

## Get Memory Pool Entry

Spec: [getmempoolentry](https://bitcoin.org/en/developer-reference#getmempoolentry)

Args: Transaction ID (String)

Example:
```C++
  q).bitcoind.getmempoolentry["04eec6394686146bd2cdcad9487bb37674411686ee0476f6d45f9fcba70e9353"][`result]
  size           | 258f
  fee            | 1.13e-05
  modifiedfee    | 1.13e-05
  time           | 1.527429e+09
  height         | 524655f
  descendantcount| 1f
  descendantsize | 258f
  descendantfees | 1130f
  ancestorcount  | 2f
  ancestorsize   | 1238f
  ancestorfees   | 22422f
  wtxid          | "04eec6394686146bd2cdcad9487bb37674411686ee0476f6d45f9fcba70e9353"
  depends        | ,"747edc8ff9cb4a8c08baea0977084feaed0bf0ecae6334caa21e236c7f07aabe"
```

## Get Memory Pool Information

Spec: [getmempoolinfo](https://bitcoin.org/en/developer-reference#getmempoolinfo)

Args: None

Example:
```C++
  q).bitcoind.getmempoolinfo[][`result]
  size         | 722
  bytes        | 269077
  usage        | 1152304
  maxmempool   | 3e+08
  mempoolminfee| 1e-05
  minrelaytxfee| 1e-05
```

## Get Raw Memory Pool Info

Spec: [getrawmempool](https://bitcoin.org/en/developer-reference#getrawmempool)

Args: None

Example:
```C++
  q).bitcoind.getrawmempool[][`result]
  "97246321f2ab79b09cb150d301134a91cd9c14160682a59ad3f96017b8cb9fa6"
  "edd8d64d05b23663663c0c1de87b516020ce554c9e11f20cbd7b16f66ad66ed0"
  "fa3381a636726e33766dd656e2476e216a8005b13b64613d975e0ed57d70fe8b"
  "63360840f06cc0235748b4d9db8775b96dbdf22beb0544472429b2be5c326b50"
  "c9b6d99e745e8c7a817b1fc2677c907907b5b69746bbbc24931027f858f973d2"
  "bb699882d65f7591f3e58615cbab88287fb86eb0616dd7714ddc7346f519d852"
  "b0b9dd0cb25cf48db87619ce54409a94fcc6bafa96d32d5bea9f88c43b0f3951"
  "9074d30da006e3bb880e03b869e62c4d8a299c37b059f9d13ce39f5867fd9104"
  "3bf1c09fc2a7f4e46379281de93360830400848ad71107bf07146314532ee4db"
```

## Get Transaction Output information

Spec: [gettxout](https://bitcoin.org/en/developer-reference#gettxout)

Args: <br/>1. Transaction ID (String)<br/>2. Index number (Int)

Example:
```C++
  q).bitcoind.gettxout["6b9722adbda2f87736442e9cac9600cf3dcfb8ed74d33fceac388e87e77644c3";0][`result]
  bestblock    | "000000000000000000109a2f982ce3dc7d9630e0a17dc25e420563c103a3ac40"
  confirmations| 4f
  value        | 0.111456
  scriptPubKey | `asm`hex`reqSigs`type`addresses!("OP_DUP OP_HASH160 6aba431c1eef0a0af052094121a4c47f2d661b4d OP_EQUALVERIFY 
  OP_CHECKSIG";"76a9146aba431c1eef0a0af052094121a4c47f2d661b4d88ac";1f;"pubkeyhash";,"1AjKm4BpTMDSEZ3XJ46vwagqLGp1W3fqc7")
coinbase     | 0b
```

## Get Transaction Output Proof

Spec: [gettxoutproof](https://bitcoin.org/en/developer-reference#gettxoutproof)

Args: <br/>1. Transaction IDs (List of Strings)<br/>2. Header Hash of Block (String)

Example:
```C++
  q).bitcoind.gettxoutproof[enlist "6b9722adbda2f87736442e9cac9600cf3dcfb8ed74d33fceac388e87e77644c3";"00000000000000000025b07b0a366388764daccd29a4331810401b2a7ee0ab0e"][`result]
"0000002063fd296d5453fd64170d9a01e38b64a3e8dc5d0b773d04000000000000000000cb6c553bddcd5364b73e15fe89c24e66d8136967d0306756a5089926265c8e6108b00a5b495a41172932d6fdd00300000b8a3bce2ed731d1c4e096c2ccce17689689417ea180f33ed0ea2713e00c1b496cc34476e7878e38acce3fd374edb8cf3dcf0096ac9c2e443677f8a2bdad22976b82b42643bfd5b8549ad044c25072ec1510241a9dc9866a8d450e56b6e72e651b2f17105bae5c1810ce933e82f9a28bb38bbc3d0bb41ff86637f39d0199c747d23241c3fbc455833be43ea6fbe0d760450cb42fe5c93f7645f2df1d0fd430d914a88f46b6c3237436093b01dcb0cabac9d2e53fc28c3f7255eacc5a02bbd31ad3c2388b4ef044402d2063f21b172b71f45cf40cde13696eafcacedb50f4849f790972c33fb6e874c6eae124caa08d470698b741f0f16926014c355d60097b09b40c18d5bcc07139a1ca69835b85a5b81be1f9810d686f42559fd8d942e245c284756a03462cd0a6249091b3c7d02981d02ece5b2fdbc57360e8a6085da73d0bdbdb4f0d3eca82ad05048d4166ac686429a6c46df265ba2e463594124e90f91a0303ff0e00"
```

## Get statistics about unspent transactions (UTXOs)

Spec: [gettxoutsetinfo](https://bitcoin.org/en/developer-reference#gettxoutsetinfo)

Args: None

Example:
```C++
  q).bitcoind.gettxoutsetinfo[][`result]
  height           | 524663f
  bestblock        | "0000000000000000001506b08461d6b5221e842bcaa7e23ef8ac7c320fb1d869"
  transactions     | 2.451677e+07
  txouts           | 5.180572e+07
  bogosize         | 3.897047e+09 
  hash_serialized_2| "d672764d3c8647e732f412ff3d289318da16e3d3ba5836d86c6f580592e69fbb"
  disk_size        | 2.96054e+09
  total_amount     | 1.705812e+07
```

## Precious Block
Spec: [preciousblock](https://bitcoin.org/en/developer-reference#preciousblock)

Args: Block Hash (String)

Example:
```C++
   q).bitcoind.preciousblock["invalidblockhash"]
   result| 0n
   error | `code`message!(-5f;"Block not found")
   id    | 0f
```

## Prune Blockchain

Spec: [pruneblockchain](https://bitcoin.org/en/developer-reference#pruneblockchain)

Args: Height (Int)

Example:
```C++
  q).bitcoind.pruneblockchain[10]
  result| 0n
  error | `code`message!(-1f;"Cannot prune blocks because node is not in prune mode.")
  id    | 0f
```

## Verify local block chain

Spec: [verifychain](https://bitcoin.org/en/developer-reference#verifychain)

Args: <br/>1. Check Level (Int)  <br/>2. Number of Blocks (Int)

Example:
```C++
  q).bitcoind.verifychain[3;4]
  result| 1b
  error | 0n
  id    | 0f
```


## Verify Proof corresponds to transaction in a Block

Spec: [verifytxoutproof](https://bitcoin.org/en/developer-reference#verifytxoutproof)

Args: Proof (String)

Example:
```C++  q).bitcoind.verifytxoutproof["0000002063fd296d5453fd64170d9a01e38b64a3e8dc5d0b773d04000000000000000000cb6c553bddcd5364b73e15fe89c24e66d8136967d0306756a5089926265c8e6108b00a5b495a41172932d6fdd00300000b8a3bce2ed731d1c4e096c2ccce17689689417ea180f33ed0ea2713e00c1b496cc34476e7878e38acce3fd374edb8cf3dcf0096ac9c2e443677f8a2bdad22976b82b42643bfd5b8549ad044c25072ec1510241a9dc9866a8d450e56b6e72e651b2f17105bae5c1810ce933e82f9a28bb38bbc3d0bb41ff86637f39d0199c747d23241c3fbc455833be43ea6fbe0d760450cb42fe5c93f7645f2df1d0fd430d914a88f46b6c3237436093b01dcb0cabac9d2e53fc28c3f7255eacc5a02bbd31ad3c2388b4ef044402d2063f21b172b71f45cf40cde13696eafcacedb50f4849f790972c33fb6e874c6eae124caa08d470698b741f0f16926014c355d60097b09b40c18d5bcc07139a1ca69835b85a5b81be1f9810d686f42559fd8d942e245c284756a03462cd0a6249091b3c7d02981d02ece5b2fdbc57360e8a6085da73d0bdbdb4f0d3eca82ad05048d4166ac686429a6c46df265ba2e463594124e90f91a0303ff0e00"]
  result| ,"6b9722adbda2f87736442e9cac9600cf3dcfb8ed74d33fceac388e87e77644c3"
  error | 0n
  id    | 0f
```


