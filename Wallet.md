# Supported Functions

* [abandontransaction](https://github.com/jlucid/qbitcoind/wiki/Wallet#abandon-transaction)
* [addwitneddaddress](https://github.com/jlucid/qbitcoind/wiki/Wallet#add-a-witness-address-deprecated-as-shown-below)
* [addmultisigaddress](https://github.com/jlucid/qbitcoind/wiki/Wallet#add-a-multi-signature-wallet-address)
* [backupwallet](https://github.com/jlucid/qbitcoind/wiki/Wallet#backup-wallet)
* [bumpfee](https://github.com/jlucid/qbitcoind/wiki/Wallet#bump-fee)
* [dumpprivkey](https://github.com/jlucid/qbitcoind/wiki/Wallet#dump-private-key)
* [encryptwallet](https://github.com/jlucid/qbitcoind/wiki/Wallet#encrypt-wallet)
* [dumpwallet](https://github.com/jlucid/qbitcoind/wiki/Wallet#dump-wallet-file)
* [getaccount](https://github.com/jlucid/qbitcoind/wiki/Wallet#list-all-addresses-associated-with-an-account)
* [getaddressesbyaccount](https://github.com/jlucid/qbitcoind/wiki/Wallet#list-all-addresses-associated-with-an-account)
* [getbalance](https://github.com/jlucid/qbitcoind/wiki/Wallet#get-account-balance)
* [getnewaddress](https://github.com/jlucid/qbitcoind/wiki/Wallet#create-a-new-bitcoin-address)
* [getrawchangeaddress](https://github.com/jlucid/qbitcoind/wiki/Wallet#get-raw-change-address)
* [getwalletinfo](https://github.com/jlucid/qbitcoind/wiki/Wallet#get-wallet-info)
* [signmessage](https://github.com/jlucid/qbitcoind/wiki/Wallet#sign-message-with-private-key)
* [importaddress](https://github.com/jlucid/qbitcoind/wiki/Wallet#import-address--watch-only-address-)
* [importprivatekey](https://github.com/jlucid/qbitcoind/wiki/Wallet#import-a-private-key)
* [listaccounts](https://github.com/jlucid/qbitcoind/wiki/Wallet#list-accounts)
* [listunspent](https://github.com/jlucid/qbitcoind/wiki/Wallet#list-unspent-transactions-outputs)
* [verifymessage](https://github.com/jlucid/qbitcoind/wiki/Wallet#verify-signed-message)
* [walletpassphrase](https://github.com/jlucid/qbitcoind/wiki/Wallet#wallet-pass-phrase---unlock-encrypted-wallet)

## Abandon transaction

Spec: [abandontransaction](https://bitcoin.org/en/developer-reference#abandontransaction)

Args: transaction ID (String)

Example:
```C++
  q).bitcoind.abandontransaction["yourtxid"]
  result| 0n
  error | `code`message!(-5f;"Invalid or non-wallet transaction id")
  id    | 0f
```

## Add a witness address [Deprecated as shown below]

Spec: [addwitnessaddress](https://bitcoin.org/en/developer-reference#addwitnessaddress)

Args: Witness Address (String)

Example:
```C++
  q).bitcoind.addwitnessaddress["3FGzp7ZSZohJa4isqPvV4K28n8hwS6Wn1S"] 
  result| 0n
  error | `code`message!(-32f;"addwitnessaddress is deprecated and will be fully removed in v0.17. To use 
  addwitnessaddress in v0.16, restart bitcoind with -deprecatedrpc=addwitnessaddress.\nProjects should transition to using 
  the address_type argument of getnewaddress, or option -addresstype=[bech32|p2sh-segwit] instead.\n")
  id    | 0f
```

## Add a Multi Signature Wallet address

Spec: [addmultisigaddress](https://bitcoin.org/en/developer-reference#addmultisigaddress)

Args: <br/>1. nrequired (Int)<br/>2. Public Keys (List of Strings)<br/>3. Account Name (String)<br/>4. address_type (String)

Example:
```C++
 q)A:.bitcoind.addmultisigaddress[2;("3BBsELU7zA8sUZfkz7Fs33uLZQH5FKTWFM";"3JtpCVqn8cXseSCXLEYdYwvxziSYQSabGd");"MyAccountOne"]
 q)A[`result]
address     | "3MZeBC1WwQKTQnVSWm8oqGP2JAfmpNjCFB"
redeemScript| "522103d355105777aa9f41bcf37dc31e99a8010965b7074f650b3f541f1325e2f400c221022f87cf950a6606a7267dedff57dff34cfe0f6727db96ecb4d32de524f15ba83052ae"
```


## Backup wallet  

Spec: [backupwallet](https://bitcoin.org/en/developer-reference#backupwallet)

Args: destination (String) - Folder or filename where wallet.dat file will be written to.

Example:
```C++
  q).bitcoind.backupwallet["/home/btc/mybackup/backupDir/"]
  result|
  error |
  id    | 0
```

## Bump Fee

Spec: [bumpfee](https://bitcoin.org/en/developer-reference#bumpfee)

Args: Transaction ID (String)

Example:
```C++
  q).bitcoind.bumpfee["txid waiting in the mempool" ]
  result| 0n
  error | `code`message!(-5f;"Invalid or non-wallet transaction id")
  id    | 0f
```

## Dump Private Key

Spec: [dumpprivkey](https://bitcoin.org/en/developer-reference#dumpprivkey)

Args: Address (String)

Example:
```C++
  q).bitcoind.dumpprivkey["3EZU1Mw5cQ1LdiLrWkaRpCTfGsu5qZ2roM"]
  result| "Kxj62uhgRQZfJ99tD3TdjsPRWgx5eL8nSLAhR6g3uNqzx1CHJGMb"
  error | 0n
  id    | 0f
```

## Dump Wallet File

Spec: [dumpwallet](https://bitcoin.org/en/developer-reference#dumpwallet)

Args: Filename (String)

Example:
```C++
  q).bitcoind.dumpwallet["/home/btc/mywalletKeys.dat"]
  result| (,`filename)!,"/home/btc/mywalletKeys.dat"
  error | 0n
  id    | 0f
```

## Encrypt Wallet

Spec: [encryptwallet](https://bitcoin.org/en/developer-reference#encryptwallet)

Args: Passphrase (String)

Example:
```C++
  q).bitcoind.encryptwallet["My Encrypt Pass Phrase"]
  result| "wallet encrypted; Bitcoin server stopping, restart to run with encry..
  error | 0n
  id    | 0f
```

## Get the account name for given bitcoin address

Spec: [getaccount](https://bitcoin.org/en/developer-reference#getaccount)

Args: Bitcoin Adddress (String)

Example:
```C++
   q).bitcoind.getaccount["15WSQ9RUxAtbmTqmyJ5VMudzSyzPLQmevw"]
   result| ""
   error | 0n
   id    | 0f
```


## List all addresses associated with an account

Spec: [getaddressesbyaccount](https://bitcoin.org/en/developer-reference#getaddressesbyaccount)

Args: Account (String)

Example:
```C++
   q).bitcoind.getaddressesbyaccount["MyAccountOne"]
   result| ,"3EZU1Mw5cQ1LdiLrWkaRpCTfGsu5qZ2roM"
   error | 0n
   id    | 0f
```

## Get Account Balance

Spec: [getbalance](https://bitcoin.org/en/developer-reference#getbalance)

Args: Account name (String)

Example:
```C++
  q).bitcoind.getbalance["MyAccountOne"] 
  result| 0
  error |
  id    | 0
```

## Create a new bitcoin address

Spec: [getnewaddress](https://bitcoin.org/en/developer-reference#getnewaddress)

Args: <br/>1. Account Name (String) <br/>2. Address type (String)  Options are "legacy", "p2sh-segwit", and "bech32".


Example:
```C++
  q).bitcoind.getnewaddress["J1";"bech32"]
  result| "bc1qxuhlv9kpq9zz07xm0at2w44ene6la7qm2ew6un"
  error | 0n
  id    | 0f
 }
```


## Get Raw Change Address

Spec: [getrawchangeaddress](https://bitcoin.org/en/developer-reference#getrawchangeaddress)

Args: Address type (String)

Example:
```C++
  q).bitcoind.getrawchangeaddress["bech32"]
  result| "bc1qt85y2txw7q2hdhyg3lfhzt48s3xvkvz2lc7yfx"
  error | 0n
  id    | 0f
```

## Get wallet info

Spec: [getwalletinfo](https://bitcoin.org/en/developer-reference#getwalletinfo)

Args: None

Example:
```C++
   q).bitcoind.getwalletinfo[][`result]
   walletname             | "wallet.dat"
   walletversion          | 159900f
   balance                | 0f
   unconfirmed_balance    | 0f
   immature_balance       | 0f
   txcount                | 0f
   keypoololdest          | 1.523656e+09
   keypoolsize            | 999f
   keypoolsize_hd_internal| 1000f
   paytxfee               | 0f
   hdmasterkeyid          | "2b4a84ebe2016b1b2651968e2c849fb8cdf54ad2"
```

## Sign Message with Private Key

Spec: [signmessage](https://bitcoin.org/en/developer-reference#signmessage)

Args: <br/>1.Address (String)<br/>2. Message (String)

Example:
```C++
  q).bitcoind.getrawchangeaddress["legacy"]   // Generate a new address/private key
  result| "1CzqfiNq6u3aF2CPq9LRKQ6pFJFV5tDVrG"
  error | 0n
  id    | 0f
  q).bitcoind.walletpassphrase["My Encrypt Pass Phrase";30]  // Decrypt the wallet for 30 seconds
  result|
  error |
  id    | 0
  q).bitcoind.signmessage["1CzqfiNq6u3aF2CPq9LRKQ6pFJFV5tDVrG";"Proof of Ownership"] // Sign a message with private key
  result| "H0Pz8ndn+HFZNNHUHahXZhfBRPuNi29tJWfb4XEoos9TE3riI5KvMI2bqhQ6bkTI7Y0iDjWtM+aAWT68TSxDPkU="   
  error | 0n
  id    | 0f
```

## Import Address ( Watch only address )

Spec: [importaddress](https://bitcoin.org/en/developer-reference#importaddress)

Args: <br/>1. Address (String)<br/>2. label (String)<br/>3. Rescan (Boolean)<br/>4. p2sh (Boolean)

Example:
```C++
q).bitcoind.importaddress["37cCd24chWjXSi7xmQahTzyGjbJauTp9xq";"Watch Only Addr One";0b;0b]
  result|
  error |
  id    | 0
q).bitcoind.getaddressesbyaccount["Watch Only Addr One"]
  result| ,"37cCd24chWjXSi7xmQahTzyGjbJauTp9xq"
  error | 0n
  id    | 0f
```

## Import a private key

Spec: [importprivatekey](https://bitcoin.org/en/developer-reference#importprivkey)

Args: <br/>1. Private Key (String)<br/>2. Account Name (String)<br/>3. Re-scan (Boolean)

Example:
```C++
   q).bitcoind.importprivkey["KzFmgZFdq1ZumR5au77CC4XSGNPhg9HKWQRkGY4chnNvXYz3Wf2D";"";0b]
   result|
   error |
   id    | 0
```

## List Accounts

Spec: [listaccounts](https://bitcoin.org/en/developer-reference#listaccounts)

Args: <br/>1. minconf (Int)<br/>2. include_watchonly (Boolean)

Example:
```C++
q).bitcoind.listaccounts[10;0b]
  result| ``MyAccountOne!0 0f
  error | 0n
  id    | 0f
```

## List Unspent transactions outputs

Spec: [listunspent](https://bitcoin.org/en/developer-reference#listunspent)

Args: <br/>1. minconf (Int)<br/>2. maxconf (Int) <br/>3. Addresses (Array of strings or ())

Example:
```C++
q).bitcoind.listunspent[6;999999999;()]
result| ()
error | 0n
id    | 0f
```


## Verify Signed Message

Spec: [verifymessage](https://bitcoin.org/en/developer-reference#verifymessage)

Args: <br/>1. Address (String)<br/>2. Signature (String)<br/>3. Message (String)

Example:
```C++
  q).bitcoind.verifymessage["1CzqfiNq6u3aF2CPq9LRKQ6pFJFV5tDVrG";"H0Pz8ndn+HFZNNHUHahXZhfBRPuNi29tJWfb4XEoos9TE3riI5KvMI2bqhQ6bkTI7Y0iDjWtM+aAWT68TSxDPkU=";"Proof of Ownership"]
  result| 1b
  error | 0n
  id    | 0f
```

## Wallet Pass Phrase - Unlock encrypted Wallet

Spec: [walletpassphrase](https://bitcoin.org/en/developer-reference#walletpassphrase)

Args: <br/>1. Passphrase (String)<br/>2. Timeout (Int)

Example:
```C++
  q).bitcoind.walletpassphrase["My Encrypt Pass Phrase";30]
  result|
  error |
  id    | 0
```

