## Supported Functions

* [addnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#add-or-remove-a-node)
* [clearbanned](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#clear-banned-nodes)

# Add or Remove a Node

Spec: [addnode](https://bitcoin.org/en/developer-reference#addnode)

Args: <br/>1.Host and Port (String) e.g. "<IP address>:<port>" <br/>2. Command (String) [add,remove,onetry]

Example:
```C++
   
```

# Clear banned nodes

Spec: [clearbanned](https://bitcoin.org/en/developer-reference#clearbanned)

Args: None

Example:
```C++
  q).bitcoind.clearbanned[]
  result|
  error |
  id    | 0
```
