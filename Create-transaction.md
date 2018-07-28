# Create a wallet address in off line mode

Start bitcoind on an offline computer with the following arguments

```C++
  $bitcoind -connect=0
```

# Double check that it has formed no connections with the network

```C++
  $bitcoin-cli getnetworkinfo
{
  "version": 160100,
  "subversion": "/Satoshi:0.16.1/",
  "protocolversion": 70015,
  "localservices": "000000000000040d",
  "localrelay": true,
  "timeoffset": 0,
  "networkactive": true,
  "connections": 0,
```


# Instruct the wallet to generate a new address (bech32)

