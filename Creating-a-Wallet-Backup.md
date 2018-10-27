To mitigate the risk of data loss due to either computer failures or human mistakes, additional recovery wallet ﬁles can be created at any time and stored oﬄine across multiple physical locations
so there is no single point of failure to prevent recovery. Below, the **.bitcoind.backupwallet** function is used to write a new wallet.dat ﬁle to a backup directory.

* [.bitcoind.backupwallet](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#backupwallet)

```C++
//backupwallet "destination"

//Safely copies current wallet file to destination, which can be a directory or a path with filename.

//Arguments:
//1. "destination"   (string) The destination directory or file

q).bitcoind.backupwallet["/home/btc/mybackup/backupDir/"]
```