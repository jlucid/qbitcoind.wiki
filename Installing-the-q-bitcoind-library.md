To load the qbitcoind library follow the instructions given on Github. The library can be loaded
using two methods, either by using the standard library loading package qutil, or by simply loading
the load.q script in the lib folder, \l load.q. Once loaded into a q session, this library can be
used to communicate directly with the node running on the localhost. Connections will only be
accepted after the rpc username and password values have been set. To set these credentials use the
.bitcoind.initPass function, as shown below, and ensure the values match those in the bitcoin.conf
file. To confirm authentication with the node is working correctly, run a simple command like
.bitcoind.getblockcount to retrieve the current block height.

```C++
q).utl. require"qbitcoind" // or q)\l / path /to/ bitcoind / lib/ load .q
q).bitcoind.initPass["MyUserName";"MyPassword"]
q).bitcoind.getblockcount []
result | 522825
error |
id | 0
```


