Transaction IDs (txid) are identification numbers associated with transactions on the Bitcoin
blockchain. They are always 32 bytes long and encoded in hexidecimal format. In Section -
Broadcast Transaction, a sample txid is returned when a new transaction is broadcast to the
Bitcoin network from the full node using the .bitcoind.sendrawtransaction function. To perform
a lookup against the local copy of the blockchain for this particular txid, we can use the .bitcoind.getrawtransaction
or .bitcoind.gettransaction functions, as shown below.

```diff
+ this will be highlighted in green
- this will be highlighted in red
```


```C++
// Arguments :
// 1. " txid " (string , required ) The transaction id
// 2. verbose (bool , optional , default = false )
// If false , return string , else json object
// 3. " blockhash " (string , optional ) The block in which
// to look for the transaction

t :" 78889 f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0 "
q ) optionalArgs :( enlist `verbose )!( enlist 1)
q ). bitcoind . getrawtransaction [ t ; optionalArgs ][` result ]
txid | " 78889 f97c5d105b5b5a13807d10438bab700db08cb885 ..."
hash | " 8208 dc54d4a44d2d972a51246fcc61d38912f81015215 ..."
version | 2 f
size | 192 f
vsize | 110 f
locktime | 0 f
// Arguments :
// 1. " txid " (string , required ) The transaction id
// 2. " include_watchonly " (bool , optional , default = false ) Whether to
// include watch - only addresses in balance calculation and details []
q ) optionalArgs :( enlist ` include_watchonly )!( enlist 1 b )
q ). bitcoind . gettransaction [ t ; optionalArgs ][` result ]
amount | -0.01071
fee | -2.73 e -06
confirmations | 3540 f
blockhash | " 0000000000000000002732151191 c6f43487f591 ..."
blockindex | 2825 f
blocktime | 1.532991 e +09
txid | " 78889 f97c5d105b5b5a13807d10438bab700db08 ..."
walletconflicts | ()
time | 1.532988 e +09
timereceived | 1.532988 e +09
bip125 - replaceable | "no"


```