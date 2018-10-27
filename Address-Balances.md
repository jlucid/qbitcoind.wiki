Once the previous watch-only address has been loaded, the wallet will continue to track all ingoing
and outgoing transactions to this address and keep track of the total balance. The balance can be
viewed using the **.bitcoind.getbalance** function, which takes three optional argument: the account
name, the minimum number of confirmations a transaction should have to be included, and whether
to include watch only addresses or not. Note that the account option should no longer be used
but is maintained for backward compatibility. See link below for further details.
In this case, we can specify a minimum number of confirmations of 6 and a boolean value of 1b to include watch
only addresses.

* [.bitcoind.getbalance](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#getbalance)

```C++
q)Keys:(`minconf`include_watchonly)
q)Values:(6;1b)
q)optionalArgs:Keys!Values
q).bitcoind.getbalance[optionalArgs] 
  result| 0.1245
  error |
  id    | 0
```

To get the balance received per address use the function below

* [.bitcoind.listreceivedbyaddress](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#listreceivedbyaddress)

```C++

q).bitcoind.listreceivedbyaddress[][`result]
address                                                          account       amount  confirmations label         txids
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
"bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn" "multiSig2"   0.0107  5539          "multiSig2"   "702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"
"bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j"                     ""            0.01071 13076         ""            "78889f97c5d105b5b5a13807d10438bab700db08cb88581a1f8bb3c10ad368e0"
"bc1q9sldykvtnt2grrq44qyfaxe8p6lwmrewjk7yqj"                     "Account Two" 0.0107  6675          "Account Two" "67e5a14dcac0d7243a6c21b25b15f9520d28864dbca337d3e97138d3df8e393e"
q).bitcoind.listreceivedbyaddress[(enlist `address_filter)!(enlist "bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn")][`result]
address                                                          account     amount confirmations label       txids
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
"bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn" "multiSig2" 0.0107 5539          "multiSig2" "702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"

```