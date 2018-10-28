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
