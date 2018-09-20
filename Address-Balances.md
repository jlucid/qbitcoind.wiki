Once the previous watch-only address has been loaded, the wallet will continue to track all ingoing
and outgoing transactions to this address and keep track of the total balance. The balance can be
viewed using the .bitcoind.getbalance function, which takes three optional argument: the account
name, the minimum number of confirmations a transaction should have to be included, and whether
to include watch only addresses or not. In this case, we can specify the same wallet account name
as above, a minimum number of confirmations of 6 and a boolean value of 1b to include watch
only addresses. The balance on the address is reported in the results field. By using the node to
determine address balances, multiple accounts (whose private keys are kept in cold storage) can be
kept track of securely and without requiring a third party.

```C++
// Arguments :
// 1. account (string , optional , default ="") The acount name
// 2. minconf (int , optional , default ="") Min number of confirmations
// 3. include_watchonly ( boolean , optional , default =0b)
q) Keys :(`account`minconf`include_watchonly)
q) Values:("Watch Only Addr One";6;1b)
q)optionalArgs:Keys!Values
q).bitcoind.getbalance[optionalArgs]
result | 0.1245
error  |
id     | 0
```