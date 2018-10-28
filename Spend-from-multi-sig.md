Previously, the below multi-sig address was generated and bitcoin was sent to it.
Below shows how this bitcoin can now be spent by transferring to another address.


* [.bitcoind.listreceivedbyaddress](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#listreceivedbyaddress)

```C++
q).bitcoind.listreceivedbyaddress[][`result]
address                                                          account       amount  confirmations label         txids
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
"bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn" "multiSig2"   0.0107  5539          "multiSig2"   "702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"
```

* [.bitcoind.listunspent](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#listunspent)

```C++

q).bitcoind.listunspent[][`result]
txid                                                               vout address                                                          label       scriptPubKey                                                           amount confirmations spendable solvable safe
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
"702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b" 0    "bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn" "multiSig2" "0020675ac52c5ccc66c323dc57f6941763cb06d54a40f07beea6d0c7192faa4a34ee" 0.0107 5675          1         1        1


The redeemScript will also be required to send a transaction, see [Create Multi Sig Address](https://github.com/jlucid/qbitcoind/wiki/Multi-Signature-Wallet)

```

The first step is to use the *.bitcoind.createrawtransaction* function

* [.bitcoind.createrawtransaction](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#createrawtransaction)

```C++
q)txid:"702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"
q)sendToAddr:"bc1qzzm5gchyp85047c30m95fnme0nufl3aldmw3j8"
q)inputs:enlist `txid`vout!(txid;0)
q)outputs:(enlist sendToAddr)!enlist 0.01069
q)optionalArgs:`locktime`replaceable!(0;1b)
q).bitcoind.createrawtransaction[inputs;outputs;optionalArgs]
result| "02000000018b39f13259e961248f924d64cc9fbece50b33cec12167e204238872214ff2f700000000000fdffffff01c84f10000000000016001410b74462e409e8fafb117ecb44cf797cf89fc7bf00000000"
error | 0n
id    | 0f
```


* [.bitcoind.signrawtransactionwithkey](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#signrawtransactionwithkey)

```C++
q)hexstring:"02000000018b39f13259e961248f924d64cc9fbece50b33cec12167e204238872214ff2f700000000000fdffffff01c84f10000000000016001410b74462e409e8fafb117ecb44cf797cf89fc7bf00000000"
q)scriptPubKey:"0020675ac52c5ccc66c323dc57f6941763cb06d54a40f07beea6d0c7192faa4a34ee"
q)txid:"702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"

q).bitcoind.dumpprivkey["bc1q8j05t0m04lv7gkn2crkeq7g5gq9xn0alk6p5lu"]
result| "First private key"
error | 0n
id    | 0f
q).bitcoind.dumpprivkey["bc1qmaadgvjrqj45u758rc8grfppdaedwshz38l46a"]
result| "Second private key"
error | 0n
id    | 0f
q).bitcoind.dumpprivkey["bc1qgkvxclhgf2yw2snh0pw0sf9yutug9pxhjl304z"]
result| "Third private key"
error | 0n
id    | 0f

q)privkeys:("First private key";"Second Private key";"Third private key")
q)redeemScript:"5221030030f8b96f11da696e5d1cbfb13b7bf1055dee22e7eee523179a192446f6d77121022fd014adef186d4e1a3df09146d9fc0da653fba5d42ae31233aa388be9e53fac21027c0a88252ac7b4345b7351e3daccf1965da3ea214fda6fa6ecceb5c45a5986e453ae"
q)prevtxsValues:(txid;0f;scriptPubKey;0.0107;redeemScript)
q)prevtxs:enlist `txid`vout`scriptPubKey`amount`redeemScript!prevtxsValues
q)optionalArgs:(enlist `prevtxs)!(enlist prevtxs)
q).bitcoind.signrawtransactionwithkey[hexstring;privkeys;optionalArgs]
result| `hex`complete!("020000000001018b39f13259e961248f924d64cc9fbece50b33cec12167e204238872214ff2f700000000000fdffffff01c84f10000000000016001410b74462e409e8fafb117ecb44cf797cf89fc7bf040047304402202bf1661f8b0728ca1405de366674d691633d85929231f9f8b316d1c40c7475a1022004e3c619de89014d1dafea73c8f81f76b26eed09125aea4bf2cd1752da2747160147304402202a8f8e0448f42e9d2d8fcc7d9ed33af215f27abd81ba7758a251b20b7fa7c32d0220712e44eb2e5bd786ab6fb6e5377263f4681000cbd6e994036a87d3d2f51adbd801695221030030f8b96f11da696e5d1cbfb13b7bf1055dee22e7eee523179a192446f6d77121022fd014adef186d4e1a3df09146d9fc0da653fba5d42ae31233aa388be9e53fac21027c0a88252ac7b4345b7351e3daccf1965da3ea214fda6fa6ecceb5c45a5986e453ae00000000";1b)
error | 0n
id    | 0f
```

* [.bitcoind.decoderawtransaction](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#decoderawtransaction)

```C++
q).bitcoind.decoderawtransaction["020000000001018b39f13259e961248f924d64cc9fbece50b33cec12167e204238872214ff2f700000000000fdffffff01c84f10000000000016001410b74462e409e8fafb117ecb44cf797cf89fc7bf040047304402202bf1661f8b0728ca1405de366674d691633d85929231f9f8b316d1c40c7475a1022004e3c619de89014d1dafea73c8f81f76b26eed09125aea4bf2cd1752da2747160147304402202a8f8e0448f42e9d2d8fcc7d9ed33af215f27abd81ba7758a251b20b7fa7c32d0220712e44eb2e5bd786ab6fb6e5377263f4681000cbd6e994036a87d3d2f51adbd801695221030030f8b96f11da696e5d1cbfb13b7bf1055dee22e7eee523179a192446f6d77121022fd014adef186d4e1a3df09146d9fc0da653fba5d42ae31233aa388be9e53fac21027c0a88252ac7b4345b7351e3daccf1965da3ea214fda6fa6ecceb5c45a5986e453ae00000000"][`result]
txid    | "358aafe348b13cbf5636e74b868e85ea26b4d2fdb8e7dbc09f6465ca1caf778a"
hash    | "bead7f5d2baf0bff85fe72bb62ff7e5960fb9b13cd2e460fae8901ab814d215a"
version | 2f
size    | 336f
vsize   | 146f
weight  | 582f
locktime| 0f
vin     | +`txid`vout`scriptSig`txinwitness`sequence!(,"702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b";,0f;,`asm`hex!("";"");,("";"304402202bf1661f8b0728ca1405de366674d691633d85929231f9f8b316d1c40c7475a1022004e3c619de89014d1dafea73c8f81f76b26eed09125aea4bf2cd1752da27471601";"304402202a8f8e0448f42e9d2d8fcc7d9ed33af215f27abd81ba7758a251b20b7fa7c32d0220712e44eb2e5bd786ab6fb6e5377263f4681000cbd6e994036a87d3d2f51adbd801";"5221030030f8b96f11da696e5d1cbfb13b7bf1055dee22e7eee523179a192446f6d77121022fd014adef186d4e1a3df09146d9fc0da653fba5d42ae31233aa388be9e53fac21027c0a88252ac7b4345b7351e3daccf1965da3ea214fda6fa6ecceb5c45a5986e453ae");,4.294967e+09)
vout    | +`value`n`scriptPubKey!(,0.01069;,0f;,`asm`hex`reqSigs`type`addresses!("0 10b74462e409e8fafb117ecb44cf797cf89fc7bf";"001410b74462e409e8fafb117ecb44cf797cf89fc7bf";1f;"witness_v0_keyhash";,"bc1qzzm5gchyp85047c30m95fnme0nufl3aldmw3j8"))
```


* [.bitcoind.sendrawtransaction](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#sendrawtransaction)

```C++
q).bitcoind.sendrawtransaction["020000000001018b39f13259e961248f924d64cc9fbece50b33cec12167e204238872214ff2f700000000000fdffffff01c84f10000000000016001410b74462e409e8fafb117ecb44cf797cf89fc7bf040047304402202bf1661f8b0728ca1405de366674d691633d85929231f9f8b316d1c40c7475a1022004e3c619de89014d1dafea73c8f81f76b26eed09125aea4bf2cd1752da2747160147304402202a8f8e0448f42e9d2d8fcc7d9ed33af215f27abd81ba7758a251b20b7fa7c32d0220712e44eb2e5bd786ab6fb6e5377263f4681000cbd6e994036a87d3d2f51adbd801695221030030f8b96f11da696e5d1cbfb13b7bf1055dee22e7eee523179a192446f6d77121022fd014adef186d4e1a3df09146d9fc0da653fba5d42ae31233aa388be9e53fac21027c0a88252ac7b4345b7351e3daccf1965da3ea214fda6fa6ecceb5c45a5986e453ae00000000"]
result| "358aafe348b13cbf5636e74b868e85ea26b4d2fdb8e7dbc09f6465ca1caf778a"
error | 0n
id    | 0f
```