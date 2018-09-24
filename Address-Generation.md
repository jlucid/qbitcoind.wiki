In order for a user to receive and store bitcoin payments, a valid bitcoin address needs to be created by the wallet and associated with a given account. Multiple addresses can be used to segregate the funds of a given user, and separate users. Below the **.bitcoind.getnewaddress** function is used to generate a new valid address and associate it with the account ”Account One”.


```C++
//getnewaddress ( "account" "address_type" )

//Returns a new Bitcoin address for receiving payments.
//If 'account' is specified (DEPRECATED), it is added to the address book
//so payments received with the address will be credited to 'account'.

//Arguments:
//1. "account"        (string, optional) DEPRECATED. The account name for the address to be linked to. If not provided, //the default account "" is used. It can also be set to the empty string "" to represent the default account. The account //does not need to exist, it will be created if there is no account by the given name.
//2. "address_type"   (string, optional) The address type to use. Options are "legacy", "p2sh-segwit", and "bech32". //Default is set by -addresstype.

//Result:
//"address"    (string) The new bitcoin address

q)optionalArgs:`account`address_type!("Account One";"bech32")
q).bitcoind.getnewaddress[optionalArgs]
result| "bc1qxuhlv9kpq9zz07xm0at2w44ene6la7qm2ew6un"
error | 0n
id    | 0f
```
