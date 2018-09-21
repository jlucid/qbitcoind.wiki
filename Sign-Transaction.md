Signing a transaction is the next important step in which the private keys associated with the spending addresses are required. The function which can be used to perform the signing action is called **.bitcoind.signrawtransaction**, and its argument list is given below. Note, this step should be performed on an oﬄine computer for increased security. Below, the scriptPubKey value is again taken from the output of the function **.bitcoind.listunspent**.

```C++

```

Note that the previous two steps of creating a transaction and signing a transactions can also be performed on the Trezor hardware wallet using the ”Sign without Sending” option, and will produce a similar hex value as shown in the example above.

