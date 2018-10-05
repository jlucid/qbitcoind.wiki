Transaction IDs (txid) are identification numbers associated with transactions on the Bitcoin
blockchain. They are always 32 bytes long and encoded in hexidecimal format. In Section -
[Broadcast Transaction](https://github.com/jlucid/qbitcoind/wiki/Broadcast-Transaction), a sample txid is returned when a new transaction is broadcast to the
Bitcoin network from the full node using the **.bitcoind.sendrawtransaction** function. To perform
a lookup against the local copy of the blockchain for this particular txid, we can use the **.bitcoind.getrawtransaction**
or **.bitcoind.gettransaction** functions, as shown below.


```C++
//getrawtransaction "txid" ( verbose "blockhash" )

//NOTE: By default this function only works for mempool transactions. If the -txindex option is
//enabled, it also works for blockchain transactions. If the block which contains the transaction
//is known, its hash can be provided even for nodes without -txindex. Note that if a blockhash is
//provided, only that block will be searched and if the transaction is in the mempool or other
//blocks, or if this node does not have the given block available, the transaction will not be found.
//DEPRECATED: for now, it also works for transactions with unspent outputs.

//Return the raw transaction data.

//If verbose is 'true', returns an Object with information about 'txid'.
//If verbose is 'false' or omitted, returns a string that is serialized, hex-encoded data for 'txid'.

//Arguments:
//1. "txid"      (string, required) The transaction id
//2. verbose     (bool, optional, default=false) If false, return a string, otherwise return a json object
//3. "blockhash" (string, optional) The block in which to look for the transaction

//Result (if verbose is not set or set to false):
//"data"      (string) The serialized, hex-encoded data for 'txid'

txid:"78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
q)optionalArgs:( enlist `verbose )!(enlist 1)
q).bitcoind.getrawtransaction[txid;optionalArgs][`result]
txid         | "78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
hash         | "8208dc54d4a44d2d972a51246fcc61d38912f810152158dcb07fb56c7a8c5457"
version      | 2f
size         | 192f
vsize        | 110f
locktime     | 0f
vin          | +`txid`vout`scriptSig`txinwitness`sequence!(,"ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa";,0f;,`asm`hex!("";"");,("3045022100d3e2280040f91fe0c1e406939fe80c2bfcdefed04e8d2b03a9917dd2de816688022057797d8a6c2aba35493497acd432dfa3f55fe5961bef00132f71fade682b272c01";"02151bb45c833330cc0dde7ae5870496e1f5ea03c5a8edbaf60ed9d1e4634788b1");,4.294967e+09)
vout         | +`value`n`scriptPubKey!(,0.01071;,0f;,`asm`hex`reqSigs`type`addresses!("0 14111059a51c4a7d00babfac805ee918605b87b4";"001414111059a51c4a7d00babfac805ee918605b87b4";1f;"witness_v0_keyhash";,"bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j"))
hex          | "02000000000101fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff01985710000000000016001414111059a51c4a7d00babfac805ee918605b87b402483045022100d3e2280040f91fe0c1e406939fe80c2bfcdefed04e8d2b03a9917dd2de816688022057797d8a6c2aba35493497acd432dfa3f55fe5961bef00132f71fade682b272c012102151bb45c833330cc0dde7ae5870496e1f5ea03c5a8edbaf60ed9d1e4634788b100000000"
blockhash    | "0000000000000000002732151191c6f43487f591f69f4ee7fd767c547301cb5a"
confirmations| 8436f
time         | 1.532991e+09
blocktime    | 1.532991e+09
```

Example of using **.bitcoind.gettransaction** with the same txid

```C++
//gettransaction "txid" ( include_watchonly )

//Get detailed information about in-wallet transaction <txid>

//Arguments:
//1. "txid"                  (string, required) The transaction id
//2. "include_watchonly"     (bool, optional, default=false) Whether to include watch-only addresses in balance //calculation and details[]

q)optionalArgs:(enlist `include_watchonly)!(enlist 1b)
q).bitcoind.gettransaction[txid;optionalArgs][`result]
amount            | 0.01071
confirmations     | 8436f
blockhash         | "0000000000000000002732151191c6f43487f591f69f4ee7fd767c547301cb5a"
blockindex        | 2825f
blocktime         | 1.532991e+09
txid              | "78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
walletconflicts   | ()
time              | 1.532991e+09
timereceived      | 1.536616e+09
bip125-replaceable| "no"
details           | +`account`address`category`amount`label`vout!(,"";,"bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j";,"receive";,0.01071;,"";,0f)
hex               | "02000000000101fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff01985710000000000016001414111059a51c4a7d00babfac805ee918605b87b402483045022100d3e2280040f91fe0c1e406939fe80c2bfcdefed04e8d2b03a9917dd2de816688022057797d8a6c2aba35493497acd432dfa3f55fe5961bef00132f71fade682b272c012102151bb45c833330cc0dde7ae5870496e1f5ea03c5a8edbaf60ed9d1e4634788b100000000"

```