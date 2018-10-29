In order for a user to receive and store bitcoin payments, a valid bitcoin address needs to be created by the wallet and associated with a given account. Multiple addresses can be used to segregate the funds of a given user, and separate users. Below the [.bitcoind.getnewaddress](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#getnewaddress) function is used to generate a new valid address and associate it with the label  ”Account One”.


```C++
q)optionalArgs:`label`address_type!("Account One";"bech32")
q).bitcoind.getnewaddress[optionalArgs]
result| "bc1qxuhlv9kpq9zz07xm0at2w44ene6la7qm2ew6un"
error | 0n
id    | 0f
```
