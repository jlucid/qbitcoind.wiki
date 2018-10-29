To load the qbitcoind library follow the instructions given on [Github](https://github.com/jlucid/qbitcoind). The library can be loaded
using two methods, either by using the standard library loading package [qutil](https://github.com/nugend/qutil), or by simply loading
the load.q script in the lib folder, \l load.q. Once loaded into a q session, this library can be
used to communicate directly with the node running on the localhost. Connections will only be
accepted after the rpc username and password values have been set. To set these credentials use the
**.bitcoind.initPass** function, as shown below, and ensure the values match those in the **bitcoin.conf**
file. To confirm authentication with the node is working correctly, run a simple command like
**.bitcoind.getblockcount** to retrieve the current block height.

```C++
q).utl.require "qbitcoind"  // or  q)\l /path/to/bitcoind/lib/load.q
q).bitcoind.initPass["MyUserName";"MyPassword"]
```

Return the number of blocks in the longest chain

* [.bitcoind.getblockcount](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#getblockcount)

```C++
q).bitcoind.getblockcount[]
  result| 522825
  error |
  id    | 0
```

To confirm the node has indeed made connections to other nodes on the network, call the
**.bitcoind.getnetworkinfo** function with no arguments. Below is shown a typical output of this
function, highlighting that 80 connections have been created with other network peers.

* [.bitcoind.getnetworkinfo](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#getnetworkinfo)

```C++
q).bitcoind.getnetworkinfo[][`result]
version        | 160300f
subversion     | "/Satoshi:0.16.3/"
protocolversion| 70015f
localservices  | "000000000000040d"
localrelay     | 1b
timeoffset     | 0f
networkactive  | 1b
connections    | 59f
```
