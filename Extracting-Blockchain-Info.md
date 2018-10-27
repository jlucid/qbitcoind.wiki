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


q).bitcoind.getblock["0000000000000000016a0dcb23a4012ac27f90062178b21791954d5465209573";(enlist `verbosity)!(enlist 2)][`result]
hash             | "0000000000000000016a0dcb23a4012ac27f90062178b21791954d5465209573"
confirmations    | 116292f
strippedsize     | 745665f
size             | 745665f
weight           | 2982660f
height           | 431232f
version          | 5.368709e+08
versionHex       | "20000000"
merkleroot       | "c84e4ebb8d9d8ab983152e6ec8f1574f239ab32464132ef711a22f5350acbaa8"
tx               | +`txid`hash`version`size`vsize`weight`locktime`vin`vout`hex!(("6e84c978a87b254d48d43204641da8b6bbe207de65cbe8d3907a7b6ad603590a";"cea004058d647037463d135b82a49b2ce49512a4dce4cca8beb6a702b432aa7e";"6c9e7239edd702eec404a5c20cde80e6c2c46d573c0646ef59e3e500668c7d4d";"e74861512c92ac8ddde21f2ea74a02fb5d2c4def518deb57451bea77216def36";"a1753b0e43aba8b5611dd8b2d09b7e5308427446b69fb3fe16e3cc43162378e2";"5e3cdbe61c111cb335999b8f62f26c4a05f43a46f17279518c82bb150451a2d4";"c9da33b68a92a59b86fc16f5e678e2a36f1f9658599d775c6e47cced570d4281";"b4f7afbf687c54cdc45522a46d10f65fd41add1cbb81ffbc49c8af4754cc1723";"dabb1e22b1beeec7d426825c33d7accdd190ee6fea658be77fce4b640bd6b3d1";"ba50c953f49c42cd4845fedd5c619b1e81c4da6ef06d1956b5dbe5bcf0ff1bc1";"299afdd52b61c8a57b3e285002630fb62f1d361c5ad297e2435e77e9cd973db8";"99e37311081fe84147dd1dcf58028dc0a5d36dd4ccd2dedd657dc7be8650ad3c";"66e59fb74686b9e52bc36a1077c5ba20f59b221ab360d579cba95110056f4c0b";"e0e381f69474427283b1493e2b43c0ff933761bda7dcb2cdbb8dc4c61ddb3a13";"9c1e8b0443a32604ba2387bbdd54673a95d780275dc273a6f5a9908480c9db54";"f6608d7b2b5044bf6f65017bbe9f46f6cfd6ed9e0cff61bf7d077a7f2b6b8cc2";"8513e8d4a880baa4833ad3d5ac6998e8aa0749f86f14e03b856b7416b0e3dbc1";"ba8b6235e475eb1e94baaab27def6d8716618304e538a593a4a363eb1e14dd22";"02089af32ec090668e85184f3cb90f34ff31553c18cc791ea9c69bc4b9a0dd6e";"78d946493e536bab55ca07679063ab2abf45e06b19d58dc641c2b39f8df35be3";"347913d47cf64a3a7ca2d9fdb7aea83365aebde981604836cd8aa93c04e2cc78";"bce1e25df429eb8d8e2d9beba4d0fd2617cc5491e6ee35ff74649cdc2bb3c263";"e3ea1f59af822dc799cd6431d521e1857d54199bdc6a316e82e6764f6b0631b7";"564d3e5f0d74b000226bef52d82e3a00fe2c60b8369add820cd761266afdfe86";"1a68d5e804822b113b9147147831ca752dbeaaa7f1000a2a6826d9265f56f65a";"7983acd060d2da105c7f9a148daf4a5d1218600eddf6fc9995f7b8732395f14e";"c2922fb70904cddab117178aeda072c7f3e20878f63d5d437cde168ac3358718";"7d7ed6cd04a9815a5643b38412bb7dc009f4762be8b693741ab792c5d457160a";"8afe6e6a5b2e38fe7b36a419c4699c8656a4686..
time             | 1.474714e+09
mediantime       | 1.474712e+09
nonce            | 1.887556e+09
bits             | "1804de5e"
difficulty       | 2.258329e+11
chainwork        | "00000000000000000000000000000000000000000027c1694e449a15d7367ade"
nTx              | 297f
previousblockhash| "0000000000000000026629ba3fa3f230d816dcd9779d045f3c521970b00660ff"
nextblockhash    | "0000000000000000031877cb8ea2958698fece9abfc06c54580f11e762da539d"
```


