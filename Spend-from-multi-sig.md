Previously, the below multi-sig address was generated and bitcoin was sent to it.
Below shows how this bitcoin can now be spent by transferring to another address.


```C++
q).bitcoind.listreceivedbyaddress[][`result]
address                                                          account       amount  confirmations label         txids
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
"bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn" "multiSig2"   0.0107  5539          "multiSig2"   "702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"
```



```C++

q).bitcoind.listunspent[][`result]
txid                                                               vout address                                                          label       scriptPubKey                                                           amount confirmations spendable solvable safe
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
"702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b" 0    "bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn" "multiSig2" "0020675ac52c5ccc66c323dc57f6941763cb06d54a40f07beea6d0c7192faa4a34ee" 0.0107 5675          1         1        1

```

The first step is to use the *.bitcoind.createrawtransaction* function
