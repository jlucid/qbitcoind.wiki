# Supported Functions

* [addnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#add-or-remove-a-node)
* [clearbanned](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#clear-banned-nodes)
* [disconnectnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#disconnect-node)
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

## Get Network Info

Spec: [getnetworkinfo](https://bitcoin.org/en/developer-reference#getnetworkinfo)

Args: None

Example:
```C++
  getnetworkinfo[][`resut]
  version        | 0n
  subversion     | ""
  protocolversion| 0n
  localservices  | ""
  localrelay     | 0b
  timeoffset     | 0n
  networkactive  | 0b
  connections    | 0n
  networks       | +`name`limited`reachable`proxy`proxy_randomize_credentials!(();`boolean$();`boolean$();();`boolean$())
  relayfee       | 0n
  incrementalfee | 0n
  localaddresses | +`address`port`score!(();`float$();`float$())
```
