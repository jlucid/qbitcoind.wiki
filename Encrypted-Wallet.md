In addition to cold storage, one of the main security features of the Bitcoin core wallet is the ability to encrypt the wallet.dat ﬁle which contains the key pairs for each address, account information, transaction information and more. When the wallet is encrypted then the private keys cannot be viewed or used to create a transaction, even by someone with physical access to the machine. Only when the wallet is decrypted can private keys be viewed and transactions generated. The wallet.dat ﬁle can be encrypted using a pass phrase, as shown below. Note this will not protect against keylogging hardware or software.

```C++
//encryptwallet "passphrase"

//Encrypts the wallet with 'passphrase'. This is for first time encryption.
//After this, any calls that interact with private keys such as sending or signing
//will require the passphrase to be set prior the making these calls.
//Use the walletpassphrase call for this, and then walletlock call.
//If the wallet is already encrypted, use the walletpassphrasechange call.
//Note that this will shutdown the server.

//Arguments:
//1. "passphrase"    (string) The pass phrase to encrypt the wallet with. It must be at least 1 character, but should be //long.

q).bitcoind.encryptwallet["My Encrypt Pass Phrase"]
```

Once the wallet is encrypted, a user with physical access is still unable to view the private key of any address without entering the correct decrypt pass phrase. To illustrate, below an attempt is made to display the private key associated with a particular wallet address which is unsuccessful

```C++
//dumpprivkey "address"

//Reveals the private key corresponding to 'address'.
//Then the importprivkey can be used with this output

//Arguments:
//1. "address"   (string, required) The bitcoin address for the private key

//Result:
//"key"                (string) The private key

q)R:.bitcoind.dumpprivkey["3JtpCVqn8cXseSCXLEYdYwvxziSYQSabGd"]
q)R[`error][`message]
"Error:Please enter the wallet passphrase with walletpassphrase first"
```

To minimise risk while the wallet is decrypted, a timer can be set at the time of decryption allowing the wallet to be accessed for a brief period of time. Below, the wallet is decrypted for a period of 30 seconds using the **.bitcoind.walletpassphase** function.

```C++
//walletpassphrase "passphrase" timeout

//Stores the wallet decryption key in memory for 'timeout' seconds.
//This is needed prior to performing transactions related to private keys such as sending bitcoins

//Arguments:
//1. "passphrase"     (string, required) The wallet passphrase
//2. timeout            (numeric, required) The time to keep the decryption key in seconds; capped at 100000000 (~3 //years).

//Note:
//Issuing the walletpassphrase command while the wallet is already unlocked will set a new unlock
//time that overrides the old one.

q).bitcoind.walletpassphrase["My Encrypt Pass Phrase";30]
```

If after entering the wallet pass phrase the transaction task is completed prior to the timeout time being reached, the wallet can be locked again immediately and the encryption key removed from memory using the **.bitcoind.walletlock** function.

```C++
//walletlock

//Removes the wallet encryption key from memory, locking the wallet.
//After calling this method, you will need to call walletpassphrase again
//before being able to call any methods which require the wallet to be unlocked.

q).bitcoind.walletlock[]
```


