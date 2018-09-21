The ﬁrst step in receiving funds securely is to generate a new valid bitcoin address using either an oﬄine hardware wallet, or by running the bitcoin core wallet completely oﬄine and using the command below, as previously described in Section - Address Generation.

```C++

```

Next, import this generated address into the online full node so that ingoing and outgoing funds can be monitored, see Section - Watch Only Wallet

```C++

```
Conﬁrm that the address has been assigned to the correct account using the **.bitcoind.getaccount** function

```C++

```
