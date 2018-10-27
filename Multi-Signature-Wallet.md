Multi-Signature wallet addresses are one of the best known ways to secure crypto-assets. These are addresses which require a number of private keys to be used together to move funds. The multiple private keys can be stored across diﬀerent physical locations and by multiple individuals, minimising the risk of funds being stolen should a single private key be compromised. Below, the **.bitcoind.addmultisigaddress** function is used to generate a multi-sig address requiring two private keys to perform a transaction

* [.bitcoind.addmultisigaddress](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#addmultisigaddress)

```C++
q).bitcoind.getnewaddress["MSig Acc";"bech32"]
result| "bc1q8j05t0m04lv7gkn2crkeq7g5gq9xn0alk6p5lu"
q).bitcoind.getnewaddress["MSig Acc";"bech32"]
result| "bc1qmaadgvjrqj45u758rc8grfppdaedwshz38l46a"
q).bitcoind.getnewaddress["MSig Acc";"bech32"]
result| "bc1qgkvxclhgf2yw2snh0pw0sf9yutug9pxhjl304z"

q)addressOne:"bc1q8j05t0m04lv7gkn2crkeq7g5gq9xn0alk6p5lu"
q)addressTwo:"bc1qmaadgvjrqj45u758rc8grfppdaedwshz38l46a"
q)addressThree:"bc1qgkvxclhgf2yw2snh0pw0sf9yutug9pxhjl304z"
q)Keys:(addressOne;addressTwo;addressThree)

q)optionalArgs:`label`address_type!("multiSig";"bech32")
q).bitcoind.addmultisigaddress[2;Keys;optionalArgs][`result]
address | "bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn"
redeemScript| "5221030030f8b96f11da696e5d1cbfb13b7bf1055dee22e7eee523179a192446f6d77121022fd014adef186d4e1a3df09146d9fc0da653fba5d42ae31233aa388be9e53fac21027c0a88252ac7b4345b7351e3daccf1965da3ea214fda6fa6ecceb5c45a5986e453ae"
```
