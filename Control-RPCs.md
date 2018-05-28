# Supported Functions

* [help](https://github.com/jlucid/qbitcoind/wiki/Control-RPCs#help)
* [stop](https://github.com/jlucid/qbitcoind/wiki/Control-RPCs#stop)

## Help

Spec: [help](https://bitcoin.org/en/developer-reference#help)

Args: Command (String)

Example:
```C++
  q).bitcoind.help["addwitnessaddress"][`result]
  "addwitnessaddress \"address\" ( p2sh )\n\nDEPRECATED: set the address_type argument of getnewaddress, or option -addresstype=[bech32|p2sh-segwit] instead.\nAdd a witness address for a script (with pubkey or redeemscript known). Requires a new wallet backup.\nIt returns the witness script.\n\nArguments:\n1. \"address\"       (string, required) An address known to the wallet\n2. p2sh            (bool, optional, default=true) Embed inside P2SH\n\nResult:\n\"witnessaddress\",  (string) The value of the new address (P2SH or BIP173).\n}\n"
```

## Stop

Spec: [stop](https://bitcoin.org/en/developer-reference#stop)

Args: None

Example:
```C++
  .bitcoind.stop[]
```