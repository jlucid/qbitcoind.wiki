Once the watch-only address has been added to the ”Watch Only Address” account then the **.bitcoind.listaccounts** function can be used to conﬁrm the total balance of bitcoin on that account. The function takes two optional arguments, the ﬁrst being the minimum number of conﬁrmations (minconf) a transaction must have in order for its balance to be counted, and the second being a boolean ﬂag indicating whether to include watch-only addresses in the result. The number of conﬁrmations is a measure of how many blocks deep the transaction is on the blockchain, the higher the number the more conﬁdent you can be in the transactions ﬁnalisation. Most merchants opt for 6 conﬁrmations to be received before deeming funds conﬁrmed. In the example below, we can see that for an incoming transaction with just one conﬁrmation in real-time the listaccounts function shows a positive balance for a minconf of 1, but a zero balance for a minconf value of 6.

```C++
//listaccounts ( minconf include_watchonly)

//DEPRECATED. Returns Object that has account names as keys, account balances as values.

//Arguments:
//1. minconf             (numeric, optional, default=1) Only include transactions with at least this many confirmations
//2. include_watchonly   (bool, optional, default=false) Include balances in watch-only addresses (see 'importaddress')

//Result:
//{                      (json object where keys are account names, and values are numeric balances
//  "account": x.xxx,  (numeric) The property name is the account name, and the value is the total balance for the //account.
//  ...
//}

q)optionalArgs:`minconf`include_watchonly!(1;1b)
q).bitcoind.listaccounts[optionalArgs][`result]
Watch Only Address | 0.01071273

q)optionalArgs:`minconf`include_watchonly!(6;1b)
q).bitcoind.listaccounts[optionalArgs][`result]
Watch Only Address | 0f
```

Once funds have been conﬁrmed the **.bitcoind.listunspent** function can be used to display the amount of unspent funds held on a given address together with some important transactional information such as the transaction identiﬁer, txid. The function takes 3 arguments, the minimum and maximum number of conﬁrmations and the list of addresses to ﬁlter. Below the spendable ﬂag returns a value of 0b, which indicates the wallet does not have the private key to spend the output, because it is stored safely on the oﬄine computer.

```C++
//listunspent ( minconf maxconf  ["addresses",...] [include_unsafe] [query_options])

//Returns array of unspent transaction outputs
//with between minconf and maxconf (inclusive) confirmations.
//Optionally filter to only include txouts paid to specified addresses.

//Arguments:
//1. minconf          (numeric, optional, default=1) The minimum confirmations to filter
//2. maxconf          (numeric, optional, default=9999999) The maximum confirmations to filter
//3. "addresses"      (string) A json array of bitcoin addresses to filter
//    [
//      "address"     (string) bitcoin address
//      ,...
//    ]
//4. include_unsafe (bool, optional, default=true) Include outputs that are not safe to spend
//                  See description of "safe" attribute below.
//5. query_options    (json, optional) JSON with query options
//    {
//      "minimumAmount"    (numeric or string, default=0) Minimum value of each UTXO in BTC
//      "maximumAmount"    (numeric or string, default=unlimited) Maximum value of each UTXO in BTC
//      "maximumCount"     (numeric or string, default=unlimited) Maximum number of UTXOs
//      "minimumSumAmount" (numeric or string, default=unlimited) Minimum sum value of all UTXOs in BTC
//    }

q)optionalArgs:`minconf`maxconf`addresses!(1;100000;())
q)flip .bitcoind.listunspent[optionalArgs][`result]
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

