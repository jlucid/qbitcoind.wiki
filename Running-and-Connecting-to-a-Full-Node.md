The most popular and trusted implementation of full nodes is called Bitcoin Core, and its latest
release can be found on [Github](https://github.com/bitcoin/bitcoin/releases). To install and run a Bitcoin Core full node (**bitcoind**) follow the
instructions as described on the following webpage, [Install]({https://bitcoin.org/en/full-node). Upon startup the full node will connect
to multiple peers and begin downloading and validating the Bitcoin blockchain. In this paper, the
node will be used to perform the following tasks.

* Creating watch-only wallets, allowing address balances to be monitored without compromising
security
* Confirming the settlement of incoming funds and viewing transactional information on the
Bitcoin blockchain
* Creating and broadcasting transactions which were signed off-line