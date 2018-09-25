In the case where the private keys associated with funds are already
present in the wallet of the online running node, then it is possible to perform a
more straight forward transaction using the **.bitcoind.sendtoadddress**
function. This performs the create transaction, sign transaction and broadcast
transaction steps in one convenient action. At a minimum, this function needs only the 
receiving address and the amount to send. Below is shown this function being
used to send bitcoin to a regular address and to a multiSignature address.


```C++
//sendtoaddress "address" amount ( "comment" "comment_to" subtractfeefromamount replaceable conf_target "estimate_mode")

//Send an amount to a given address.

//Arguments:
//1. "address"            (string, required) The bitcoin address to send to.
//2. "amount"             (numeric or string, required) The amount in BTC to send. eg 0.1
//3. "comment"            (string, optional) A comment used to store what the transaction is for.
//                             This is not part of the transaction, just kept in your wallet.
//4. "comment_to"         (string, optional) A comment to store the name of the person or organization
//                             to which you're sending the transaction. This is not part of the
//                             transaction, just kept in your wallet.
//5. subtractfeefromamount  (boolean, optional, default=false) The fee will be deducted from the amount being sent.
//                             The recipient will receive less bitcoins than you enter in the amount field.
//6. replaceable            (boolean, optional) Allow this transaction to be replaced by a transaction with higher fees //via BIP 125
//7. conf_target            (numeric, optional) Confirmation target (in blocks)
//8. "estimate_mode"      (string, optional, default=UNSET) The fee estimate mode, must be one of:
//       "UNSET"
//       "ECONOMICAL"
//       "CONSERVATIVE"

//Result:
//"txid"                  (string) The transaction id.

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