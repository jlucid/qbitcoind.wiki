The API can be used to extract block information from the running node by
making use of the following functions

1. [.bitcoind.getblockhash](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#getblockhash)
2. [.bitcoind.getblock](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#getblock)


The *.bitcoind.getblockhash* function takes a single required argument, the block height.
It returns the hash associated with that block.

```C++
q).bitcoind.getblockhash
{[args]
  requiredArgs:`height;
  optionalArgs:();
  input:parseArgs[args;requiredArgs;optionalArgs];
  if[`error~input;:()];
  body:.bitcoind.defaultPayload[];
  body[`method]:"getblockhash";
  body[`params]:input;
  .bitcoind.request[body]
  }enlist

q).bitcoind.getblockhash[431232]
result| "0000000000000000016a0dcb23a4012ac27f90062178b21791954d5465209573"
error | 0n
id    | 0f
```

Using this block hash value, we can then extract all information relating to that
block using the *.bitcoind.getblock* function. This function takes a single required
argument, the block hash, and a single optional argument called verbosity which controls
how much information is returned. A value of 2 returns the maximum amount of information.


```C++
{[args]
  requiredArgs:`blockhash;
  optionalArgs:`verbosity;
  input:parseArgs[args;requiredArgs;optionalArgs];
  if[`error~input;:()];
  body:.bitcoind.defaultPayload[];
  body[`method]:"getblock";
  body[`params]:input;
  .bitcoind.request[body]
  }enlist


q).bitcoind.getblock["0000000000000000016a0dcb23a4012ac27f90062178b21791954d5465209573";(enlist `verbosity)!(enlist 2)]
result| `hash`confirmations`strippedsize`size`weight`height`version`versionHe..
error | 0n
id    | 0f
```


