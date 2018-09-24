The Bitcoin Core software contains a secure digital wallet which can be used to generate wallet
addresses, store private keys, and create valid transactions. Running the bitcoin core wallet in an
offline mode is a highly recommended and necessary step to help mitigate the risk of cyber attacks,
malicous software, and help keep funds secure. This approach, also known as cold storage, involves
running the wallet software and storing the recovery wallet file (wallet.dat) in a secured place that
is not connected to the internet. This security step is followed by Custodians such as the Swiss
Crypto Vault, Xapo and multiple cryptocurrency exchanges. To run a bitcoin core wallet in offline
mode, instruct it to connect to the localhost, as shown below.

```C++
$bitcoind -connect =0
```

As in the previous case, when the node was run in an on-line mode, the same queries can be
used to confirm the blockchain had not been downloaded, nor any connections made with other
nodes.

```C++
q).utl.require "qbitcoind"
q).bitcoind.initPass["MyUserName";"MyPassword"]
q).bitcoind.getblockcount[]
  result| 0
  error |
  id    | 0
q).bitcoind.getnetworkinfo[][`result]
  version        | 160000f
  subversion     | "/Satoshi:0.16.0/"
  protocolversion| 70015f
  localservices  | "000000000000040d"
  localrelay     | 1b
  timeoffset     | 0f
  networkactive  | 1b
  connections    | 0f
```