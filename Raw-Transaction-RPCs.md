# Supported Functions

* [createrawtransaction](https://github.com/jlucid/qbitcoind/wiki/Raw-Transaction-RPCs#create-raw-transaction)
* [fundrawtransaction](Not Supported)



## Create Raw Transaction

Spec: [createrawtransaction](https://bitcoin.org/en/developer-reference#createrawtransaction)

Args: <br/>1. Inputs <br/>2. Outputs <br/>3. locktime (Int) <br/>4. replaceable (Boolean)

Example:
```C++
  q).bitcoind.createrawtransaction
```