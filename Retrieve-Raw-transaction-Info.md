To extract the raw transaction data for a single transaction ID use the *getrawtransaction* function below.

```C++
q).bitcoind.getrawtransaction[(txid1);(enlist `verbose)!(enlist 1b)][`result]
txid         | "5739748ca69d1c86cf79bcdffee2ab38644b4f9897697f0fb83bdff03b30877c"
hash         | "5739748ca69d1c86cf79bcdffee2ab38644b4f9897697f0fb83bdff03b30877c"
version      | 1f
size         | 259f
vsize        | 259f
weight       | 1036f
locktime     | 0f
vin          | +`txid`vout`scriptSig`sequence!(,"c621aaabce5f898e28130d465d910d31eacb696dcd8fa2a2477f259d07352deb";,1f;,`asm`hex!("3046022100b834a837c69a49d958f686884b54719d6d6b0ab3bc7f474cf4fa825fc7077349022100ce5304f70fcc1d8dfb184e786ff84f8e0a2f65f5815b0a4e0b92776c343161a8[ALL] 044058bd73c10a0d6a2ab643dbb9ea8f88dc7363babadf3f02d081f10c4780980c1972ed22e87481bd0d04abc5d7b4f4fd8de94a0404e235d8de91a7505a340c16";"493046022100b834a837c69a49d958f686884b54719d6d6b0ab3bc7f474cf4fa825fc7077349022100ce5304f70fcc1d8dfb184e786ff84f8e0a2f65f5815b0a4e0b92776c343161a80141044058bd73c10a0d6a2ab643dbb9ea8f88dc7363babadf3f02d081f10c4780980c1972ed22e87481bd0d04abc5d7b4f4fd8de94a0404e235d8de91a7505a340c16");,4.294967e+09)
vout         | +`value`n`scriptPubKey!(0.28 17.37199;0 1f;(`asm`hex`reqSigs`type`addresses!("OP_DUP OP_HASH160 c33527fedb3877f94132670cd139a21ab951eb0d OP_EQUALVERIFY OP_CHECKSIG";"76a914c33527fedb3877f94132670cd139a21ab951eb0d88ac";1f;"pubkeyhash";,"1JoASmUEwLcBtAhBjmCSq5hC47dJDvBJcS");`asm`hex`reqSigs`type`addresses!("OP_DUP OP_HASH160 91c39d8b2fef5989250bc69823b646a9910fa88a OP_EQUALVERIFY OP_CHECKSIG";"76a91491c39d8b2fef5989250bc69823b646a9910fa88a88ac";1f;"pubkeyhash";,"1EHjKQu5UDgLhtmauBd45YCm2sEhsH6tuG")))
hex          | "0100000001eb2d35079d257f47a2a28fcd6d69cbea310d915d460d13288e895fceabaa21c6010000008c493046022100b834a837c69a49d958f686884b54719d6d6b0ab3bc7f474cf4fa825fc7077349022100ce5304f70fcc1d8dfb184e786ff84f8e0a2f65f5815b0a4e0b92776c343161a80141044058bd73c10a0d6a2ab643dbb9ea8f88dc7363babadf3f02d081f10c4780980c1972ed22e87481bd0d04abc5d7b4f4fd8de94a0404e235d8de91a7505a340c16ffffffff02003fab01000000001976a914c33527fedb3877f94132670cd139a21ab951eb0d88ac038d8b67000000001976a91491c39d8b2fef5989250bc69823b646a9910fa88a88ac00000000"
blockhash    | "00000000000000001aa3f8c36e400492b780df508289724a8a0eb6e5be6534b4"
confirmations| 222656f
time         | 1.412858e+09
blocktime    | 1.412858e+09
```


To extract the same info for a large list of transaction IDs, you can use the batch_getrawtransaction function

```C++
q).bitcoind.batch_getrawtransactions
{[args]
  requiredArgs:`txids;
  optionalArgs:`verbose`blockhash;
  input:parseArgs[args;requiredArgs;optionalArgs];
  if[`error~input;:()];
  body:{[tx;version;verbose]
    body:.bitcoind.defaultPayload[];
    body[`id]:version;body[`method]:"getrawtransaction";
    body[`params]:`txid`verbose!(tx;verbose);
    body
  }'[input[`txids];til count input[`txids];(count input[`txids])#$[`verbose i..
  .bitcoind.request[body]
  }enlist
q)txid1:"5739748ca69d1c86cf79bcdffee2ab38644b4f9897697f0fb83bdff03b30877c"
q)txid2:"8495129dc814b5c155895c992b308a54133cdf5e8a7c56d2f972cb8efc73142f"
q)txid3:"550f0467b6e7fa8e4014c9306af0aa4048145b521f44131fa0d054f5c117c0a1"
q).bitcoind.batch_getrawtransactions[(txid1;txid2;txid3);(enlist `verbose)!(enlist 1)]
result                                                                       ..
-----------------------------------------------------------------------------..
`txid`hash`version`size`vsize`weight`locktime`vin`vout`hex`blockhash`confirma..
`txid`hash`version`size`vsize`weight`locktime`vin`vout`hex`blockhash`confirma..
`txid`hash`version`size`vsize`weight`locktime`vin`vout`hex`blockhash`confirma..
```