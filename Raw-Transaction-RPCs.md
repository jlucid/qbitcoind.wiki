# Supported Functions

* [createrawtransaction](https://github.com/jlucid/qbitcoind/wiki/Raw-Transaction-RPCs#create-raw-transaction)
* [fundrawtransaction](Not Supported)
* [decoderawtransaction](https://github.com/jlucid/qbitcoind/wiki/Raw-Transaction-RPCs#decode-raw-transaction)
* [decodescript](https://github.com/jlucid/qbitcoind/wiki/Raw-Transaction-RPCs#decode-script)

## Create Raw Transaction

Spec: [createrawtransaction](https://bitcoin.org/en/developer-reference#createrawtransaction)

Args: <br/>1. Inputs <br/>2. Outputs <br/>3. locktime (Int) <br/>4. replaceable (Boolean)

Example:
```C++
  q).bitcoind.createrawtransaction
```

## Decode Raw Transaction

Spec: [decoderawtransaction](https://bitcoin.org/en/developer-reference#decoderawtransaction)

Args: <br/>1. HexString (String)<br/>2.  iswitness (Boolean)

Example:
```C++
  q)a:.bitcoind.decoderawtransaction["01000000010000000000000000000000000000000000000000000000000000000000000000ffffffff4103400d0302ef02062f503253482f522cfabe6d6dd90d39663d10f8fd25ec88338295d4c6ce1c90d4aeb368d8bdbadcc1da3b635801000000000000000474073e03ffffffff013c25cf2d01000000434104b0bd634234abbb1ba1e986e884185c61cf43e001f9137f23c2c409273eb16e6537a576782eba668a7ef8bd3b3cfb1edb7117ab65129b8a2e681f3c1e0908ef7bac00000000";0b]
  q)a[`result]
  txid    | "dbaf14e1c476e76ea05a8b71921a46d6b06f0a950f17c5f9f1a03b8fae467f10"
  hash    | "dbaf14e1c476e76ea05a8b71921a46d6b06f0a950f17c5f9f1a03b8fae467f10"
  version | 1f
  size    | 192f
  vsize   | 192f
  locktime| 0f
  vin     | +`coinbase`sequence!(,"03400d0302ef02062f503253482f522cfabe6d6dd90d39663d10f8fd25ec88338295d4c6ce1c90d4aeb368d8bdbadcc1da3b635801000000000000000474073e03";,4.294967e+09)
  vout    | +`value`n`scriptPubKey!(,50.63517;,0f;,`asm`hex`reqSigs`type`addresses!("04b0bd634234abbb1ba1e986e884185c61cf43e001f9137f23c2c409273eb16e6537a576782eba668a7ef8bd3b3cfb1edb7117ab65129b8a2e681f3c1e0908ef7b OP_CHECKSIG";"4104b0bd634234abbb1ba1e986e884185c61cf43e001f9137f23c2c409273eb16e6537a576782eba668a7ef8bd3b3cfb1edb7117ab65129b8a2e681f3c1e0908ef7bac";1f;"pubkey";,"1MdYC22Gmjp2ejVPCxyYjFyWbQCYTGhGq8"))
```

## Decode Script

Spec: [decodescript](https://bitcoin.org/en/developer-reference#decodescript)

Args: HexString (String)

Example:
```C++
  q)a:.bitcoind.decodescript "4830450221009a51e00ec3524a7389592bc27bea4af5104a59510f5f0cfafa64bbd5c164ca2e02206c2a8bbb47eabdeed52f17d7df668d521600286406930426e3a9415fe10ed592012102e6e1423f7abde8b70bca3e78a7d030e5efabd3eb35c19302542b5fe7879c1a16"
  q)a[`result]
  asm | "30450221009a51e00ec3524a7389592bc27bea4af5104a59510f5f0cfafa64bbd5c164ca2e02206c2a8bbb47eabdeed52f17d7df668d521600286406930426e3a9415fe10ed59201 02e6e1423f7abde8b70bca3e78a7d030e5efabd3eb35c19302542b5fe7879c1a16"
  type| "nonstandard"
  p2sh| "34MVMHWu4J2a5jjGZ8Z72nkAKC8oaw6BQD"
```

