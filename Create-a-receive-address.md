The ﬁrst step in receiving funds securely is to generate a new valid bitcoin address using either an oﬄine hardware wallet, or by running the bitcoin core wallet completely oﬄine and using the command below, as previously described in Section - [Address Generation](https://github.com/jlucid/qbitcoind/wiki/Address-Generation).

```C++
// Offline wallet
q)optionalArgs:`account`address_type!("TestAddr";"bech32")
q).bitcoind.getnewaddress[optionalArgs]
result | bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh
```

Next, import this generated address into the online full node so that ingoing and outgoing funds can be monitored, see Section - [Watch Only Wallet](https://github.com/jlucid/qbitcoind/wiki/Watch-Only-Addresses)

```C++
// Online Full node
q)receiveAddress:"bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh"
q)Keys:`label`rescan`p2sh
q)Values:("Watch Only Address";0b;0b)
q)optionalArgs:Keys!Values
q).bitcoind.importaddress[receiveAddress;optionalArgs]
result|
error |
id    | 0
```
Conﬁrm that the address has been assigned to the correct account using the **.bitcoind.getaccount** function

```C++
// Arguments:
// 1. "address" (string, required) 
//  The bitcoin address for account lookup.

q).bitcoind.getaccount["bc1qkmp5q4v8vzkcke8dxryv2qa2uarytx4t4srrgh"]
result| "Watch Only Address"
error | 0n
id    | 0f
```
