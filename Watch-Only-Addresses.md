When the Bitcoin Core full node software is running online it is continuously validating transactions
and blocks, but it also has fully in-built wallet functionality allowing the user to create receive
addresses and manage funds. There are, however, security concerns to consider when using the
wallet functionality while the node is online. In particular, it is not recommended to generate or
store bitcoin private keys on an online computer as this greatly increases the risk of cyber theft.
A much better solution is to either generate the addresses on an offline hardware wallet device, or
run another instance of the bitcoind software on a completely offline computer, so as to securely
generate valid bitcoin addresses and sign transactions using the wallet functionality. To see how to
do this, go to Section - [Offline Wallet](https://github.com/jlucid/qbitcoind/wiki/Running-Bitcoin-Core-Wallet-in-Offline-Mode).

The online node can then be used, in conjunction, to monitor those addresses for incoming and
outgoing transactions, and to broadcast transactions which were signed offline. While this practice
will be explained in more detail in coming sections, for now we will focus on using the online full node
for creating watch-only wallets. Wallet addresses generated offline can be imported into the online
bitcoin node while keeping the private keeps on the offline wallet. Below the **.bitcoind.importaddress**
function is used to load an address into an account called ”Watch Only Addr One”.

* [.bitcoind.importaddress](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#importaddress)

```C++
//importaddress "address" ( "label" rescan p2sh )

//Adds a script (in hex) or address that can be watched as if it were in your wallet but cannot be used to spend. Requires //a new wallet backup.

//Arguments:
//1. "script"           (string, required) The hex-encoded script (or address)
//2. "label"            (string, optional, default="") An optional label
//3. rescan               (boolean, optional, default=true) Rescan the wallet for transactions
//4. p2sh                 (boolean, optional, default=false) Add the P2SH version of the script as well

q) Address:"37cCd24chWjXSi7xmQahTzyGjbJauTp9xq"
q) optionalArgs:(`label`rescan)!("Watch Only Addr One";0b);
q).bitcoind.importaddress[Address;optionalArgs]
```
