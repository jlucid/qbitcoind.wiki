Bitcoin transactions involve inputs and outputs, inputs are bitcoins you can combine together to use in a transaction (like the coins in your pocket), and outputs are the amounts of bitcoin sent to new addresses as part of the transaction. In the example below, a transaction is created to spend the funds associated with the watch-only address in the previous section. To create a new transaction, we use the **.bitcoind.createrawtransaction** function which takes as a ﬁrst argument a dictionary containing the transaction ID (txid) and vout of the input to the transaction. This information was already presented in the previous section, and is contained in the output of the **.bitcoind.listunspent** function. The second argument, the outputs variable, is again a dictionary containing as key the addresses to send bitcoin to and the associated amount. In this case, we have one input and one output, so we are moving bitcoin from one address to another. The ﬁnal two arguments are optional and correspond to the locktime and replacable values which are out of the scope of this document.

```C++
q)txid:"ee9abf639bf459aea85fdf353a362b8f99db1d6c048fe55b69935b89b4c490fa"
q)sendToAddr:`bc1qzsg3qkd9r3986q96h7kgqhhfrps9hpa5a2yn8j
q)inputs:enlist `txid`vout!(txid;0)
q)outputs:(enlist sendToAddr)!enlist 0.01071
q)optionalArgs:`locktime`replaceable!(0;1b)
q).bitcoind.createrawtransaction[inputs;outputs;optionalArgs]
result|"0200000001fa90c4b4895b93695be58f046c1ddb998f2b363a35df5fa8ae59f49b63bf9aee0000000000fdffffff0198571000000000001601414111059a51c4a7d00babfac805ee918605b87b400000000"
error | 0n
id    | 0f
```

The above step of creating a transaction can be performed on either and online or oﬄine computer. The output result, however, needs to transferred to the oﬄine wallet for private key signing, described in detail below.

