## Create a wallet address in off line mode

Start bitcoind on an offline computer with the following arguments

```C++
  $bitcoind -connect=0
```

## Double check that it has formed no connections with the network

```C++
  $bitcoin-cli getnetworkinfo
{
  "version": 160100,
  "subversion": "/Satoshi:0.16.1/",
  "protocolversion": 70015,
  "localservices": "000000000000040d",
  "localrelay": true,
  "timeoffset": 0,
  "networkactive": true,
  "connections": 0,
```


## Instruct the offline wallet to generate a new address (bech32)

```C++
  q).bitcoind.getnewaddress["TestAddr";"bech32"]
  result | bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh
```

## Add this address as a watch-only address on the bitcoin full node

```C++
  q).bitcoind.importaddress["bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh";"Watch Only Address";0b;0b]
  result|
  error |
  id    | 0
  q).bitcoind.getaccount["bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh"]
  result| "Watch Only Address"
  error | 0n
  id    | 0f
```

## If you are expecting a bitcoin to be received on this address you can check the balance

```C++
Check if one confirmation was received
q).bitcoind.listaccounts[1;1b][`result][`$"Watch Only Address"]
0.01071273
Check if 6 confirmations were received
q).bitcoind.listaccounts[6;1b][`result][`$"Watch Only Address"]
0f
```

## Further information

Below the spendable flag is false, meaning this wallet does not have the private key to spend the UTXO. This is e.g. the case for watch-only addresses.

```C++
q)flip .bitcoind.listunspent[1;100000;()][`result]
txid         | "ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa"
vout         | 0
address      | "bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh"
account      | "Watch Only Address"
scriptPubKey | "0014b6c340558760ad8b64ed30c8c503aae746459aab"
amount       | 0.01071273
confirmations| 1
spendable    | 0
solvable     | 0
safe         | 1
```

## Create a raw transaction

```C++
  q)inputs:enlist `txid`vout`sequence!("ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa";1;1b)
  q)outputs:(enlist `bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j)!(enlist 0.01071272);
  q)inputs:enlist `txid`vout`sequence!("ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa";0;1b)
  q)outputs:(enlist `bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j)!(enlist 0.01071272);
  q).bitcoind.createrawtransaction[inputs;outputs;0;1b]
    result| 
  
 "0200000001fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff01a85810000000000016001414111059a51c4a7d00babfac805ee918605b87b400000000"
  error | 0n
  id    | 0f
```

## Sign the transaction off line


