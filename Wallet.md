# Import a private key

```C++
  q).bitcoind.importprivkey["KzFmgZFdq1ZumR5au77CC4XSGNPhg9HKWQRkGY4chnNvXYz3Wf2D";"";0b]
  result|
  error |
  id    | 0
```

# List all addresses associated with an account

```C++
  q)return:.bitcoind.getaddressesbyaccount[""]
  q)return[`result]
  "15WSQ9RUxAtbmTqmyJ5VMudzSyzPLQmevw"
```

# Get the account name for given bitcoin address
```C++
   q).bitcoind.getaccount["15WSQ9RUxAtbmTqmyJ5VMudzSyzPLQmevw"]
   result| ""
   error | 0n
   id    | 0f
```
