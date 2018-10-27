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