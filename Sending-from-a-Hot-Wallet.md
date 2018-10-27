In the case where the private keys associated with funds are already
present in the wallet of the online running node, then it is possible to perform a
more straight forward transaction using the **.bitcoind.sendtoadddress**
function. This performs the create transaction, sign transaction and broadcast
transaction steps in one convenient action. At a minimum, this function needs only the 
receiving address and the amount to send. Below is shown this function being
used to send bitcoin to a regular address and to a multiSignature address.

* [.bitcoind.sendtoaddress](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#sendtoaddress)

```C++
q)ToAddr:"bc1q9sldykvtnt2grrq44qyfaxe8p6lwmrewjk7yqj"
q).bitcoind.sendtoaddress[ToAddr;0.01070][`result]
"67e5a14dcac0d7243a6c21b25b15f9520d28864dbca337d3e97138d3df8e393e"

q)multiSig:"bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn"
q).bitcoind.sendtoaddress[multiSig;0.0107][`result]
"702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"
```

To list the balances across received addresses, use the **.bitcoind.listreceivedbyaddress** function.

```C++
//listreceivedbyaddress ( minconf include_empty include_watchonly)

//List balances by receiving address.

//Arguments:
//1. minconf           (numeric, optional, default=1) The minimum number of confirmations before payments are included.
//2. include_empty     (bool, optional, default=false) Whether to include addresses that haven't received any payments.
//3. include_watchonly (bool, optional, default=false) Whether to include watch-only addresses (see 'importaddress').

//Result:
//[
//  {
//    "involvesWatchonly" : true,        (bool) Only returned if imported addresses were involved in transaction
//    "address" : "receivingaddress",  (string) The receiving address
//    "account" : "accountname",       (string) DEPRECATED. The account of the receiving address. The default account is //"".
//    "amount" : x.xxx,                  (numeric) The total amount in BTC received by the address
//    "confirmations" : n,               (numeric) The number of confirmations of the most recent transaction included
//    "label" : "label",               (string) A comment for the address/transaction, if any
//    "txids": [
//       "txid",                         (string) The ids of transactions received with the address
//       ...
//    ]
//  }
//  ,...
//]

q)first .bitcoind.listreceivedbyaddress[][`result]
address|"bc1qvadv2tzue3nvxg7u2lmfg9mrevrd2jjq7pa7afkscuvjl2j2xnhqcqq4qn"
account| "multiSig2"
amount | 0.0107
confir | 160f
label  | "multiSig2"
txids  | "702fff1422873842207e1612ec3cb350cebe9fcc644d928f2461e95932f1398b"
```