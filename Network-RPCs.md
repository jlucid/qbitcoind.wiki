# Supported Functions

* [addnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#add-or-remove-a-node)
* [clearbanned](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#clear-banned-nodes)
* [disconnectnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#disconnect-node)
* [getaddednodeinfo](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-added-node-info)
* [getnetworkinfo](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-network-info)

## Add or Remove a Node

Spec: [addnode](https://bitcoin.org/en/developer-reference#addnode)

Args: <br/>1.Host and Port (String) e.g. address:port <br/>2. Command (String) [add,remove,onetry]

Example:  
```C++
  q).bitcoind.addnode["192.168.0.6:8333";"remove"]
  result| 0n
  error | `code`message!(-24f;"Error: Node has not been added.")
  id    | 0f 
```

## Clear banned nodes

Spec: [clearbanned](https://bitcoin.org/en/developer-reference#clearbanned)

Args: None

Example:
```C++
  q).bitcoind.clearbanned[]
  result|
  error |
  id    | 0
```

## Disconnect Node

Spec: [disconnectnode](https://bitcoin.org/en/developer-reference#disconnectnode)

Args: Host and Port (String)

Example:
```C++
  q).bitcoind.disconnectnode["192.168.0.6:8333"]
  result| 0n
  error | `code`message!(-29f;"Node not found in connected nodes")
  id    | 0f
```

## Get added Node Info

Spec: [getaddednodeinfo](https://bitcoin.org/en/developer-reference#getaddednodeinfo)

Args: None

Example:
```C++
  q).bitcoind.getnetworkinfo[][`result]
  version        | 160000f
  subversion     | "/Satoshi:0.16.0/"
  protocolversion| 70015f
  localservices  | "000000000000040d"
  localrelay     | 1b
  timeoffset     | 0f
  networkactive  | 1b
  connections    | 116f
  networks       | +`name`limited`reachable`proxy`proxy_randomize_credentials!(("ipv4";"ipv6";"onion");001b;110b;("";"";"");000b)
  relayfee       | 1e-05
  incrementalfee | 1e-05
  localaddresses | +`address`port`score!(("";"");8333 8333f;96854 40844f)
```


## Get Network Info

Spec: [getnetworkinfo](https://bitcoin.org/en/developer-reference#getnetworkinfo)

Args: None

Example:
```C++

```
