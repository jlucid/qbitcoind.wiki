# Supported Functions

* [addnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#add-or-remove-a-node)
* [clearbanned](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#clear-banned-nodes)
* [disconnectnode](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#disconnect-node)
* [getaddednodeinfo](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-added-node-info)
* [getconnectioncount](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-connection-count)
* [getnettotals](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-network-totals)
* [getnetworkinfo](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-network-info)
* [getpeerinfo](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#get-peer-info)
* [listbanned](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#list-banned-nodes)
* [ping](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#ping)
* [setban](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#set-ban)
* [setnetworkactive](https://github.com/jlucid/qbitcoind/wiki/Network-RPCs#set-network-active)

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

Example:  Only nodes which have been manually added using the addnode RPC will have their information displayed.
```C++
  q).bitcoind.getaddednodeinfo["87.106.250.8:8333"]
  result| ()
  error | 0n
  id    | 0f
```

## Get Connection Count

Spec: [getconnectioncount](https://bitcoin.org/en/developer-reference#getconnectioncount)

Args: None

Example:
```C++
  q).bitcoind.getconnectioncount[]
  result| 117
  error |
  id    | 0
```

## Get Network Totals

Spec: [getnettotals](https://bitcoin.org/en/developer-reference#getnettotals)

Args: None

Example:
```C++
  q).bitcoind.getnettotals[][`result]
  totalbytesrecv| 1.707557e+10
  totalbytessent| 1.002102e+12
  timemillis    | 1.527503e+12
  uploadtarget  | `timeframe`target`target_reached`serve_historical_blocks`bytes_left_in_cycle`time_left_in_cycle!(86400f;0f;0b;1b;0f;0f)
```



## Get Network Info

Spec: [getnetworkinfo](https://bitcoin.org/en/developer-reference#getnetworkinfo)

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

## Get Peer Info

Spec: [getpeerinfo](https://bitcoin.org/en/developer-reference#getpeerinfo)

Args: None

Example:
```C++
  q).bitcoind.getpeerinfo[][`result]
  `id`addr`addrbind`services`relaytxes`lastsend`lastrecv`bytessent`bytesrecv`conntime`timeoffset`pingtime`minping`version`subver`inbound`addnode`startingheight`banscore`synced_headers`synced_blocks`inflight`whitelisted`bytessent_per_msg`bytesrecv_per_msg!(0f;"18.196.59.30:58335";"87.106.250.8:8333";"0000000000000008";0b;1.527501e+09;1.527501e+09;2.343378e+09;1154974f;1.523913e+09;29f;0.004501;0.003919;70015f;"/ViaBTC:bitpeer.0.2.0/";1b;0b;0f;0f;524713f;-1f;();0b;`addr`block`feefilter`getdata`headers`inv`ping`sendcmpct`sendheaders`verack`version!1374270 2.340383e+09 32 61 662606 610 956640 66 24 24 126;`getdata`getheaders`headers`pong`sendheaders`verack`version!164883 93 33178 956640 24 24 132f)
  `id`addr`addrlocal`addrbind`services`relaytxes`lastsend`lastrecv`bytessent`bytesrecv`conntime`timeoffset`pingtime`minping`version`subver`inbound`addnode`startingheight`banscore`synced_headers`synced_blocks`inflight`whitelisted`bytessent_per_msg`bytesrecv_per_msg!(3f;"173.212.242.100:8333";"87.106.250.8:46218";"87.106.250.8:46218";"000000000000000d";1b;1.527501e+09;1.527501e+09;4.482684e+08;4.237052e+08;1.523913e+09;0f;0.012919;0.008904;70015f;"/Satoshi:0.15.1/";0b;0b;518518f;0f;524763f;524763f;();0b;`addr`blocktxn`cmpctblock`feefilter`getaddr`getblocktxn`getdata`getheaders`headers`inv`notfound`ping`pong`reject`sendcmpct`sendheaders`tx`verack`version!1326530 500691 1.632137e+07 32 24 296 2.244998e+07 1021 402058 2.342692e+08 73409 956608 956704 17855 264 24 1.709921e+08 24 126;`addr`blocktxn`cmpctblock`feefilter`getblocktxn`getdata`getheaders`headers`inv`notfound`ping`pong`reject`sendcmpct`sendheaders`tx`verack`version!1365067 145830 2567739 32 2358 1.52955e+07 1021 67310 1.111959e+08 21867 956704 956608 18777 1551 24 2.911087e+08 24 126)
```

## List Banned Nodes

Spec: [listbanned](https://bitcoin.org/en/developer-reference#listbanned)

Args: None

Example:
```C++
  q).bitcoind.listbanned[]
  result| ()
  error | 0n
  id    | 0f
```

## Ping

Spec: [ping](https://bitcoin.org/en/developer-reference#ping-rpc)

Args: None

Example:
```C++
  q).bitcoind.ping[]
  result|
  error |
  id    | 0
  q)10#{ (x[`addr]; x[`bytessent_per_msg][`ping])   } each .bitcoind.getpeerinfo[][`result]
  "18.196.59.30:58335"           957536f
  "173.212.242.100:8333"         957504f
  "47.91.91.128:8333"            957504f
  "[2a00:1398:4:2a00::a1]:49181" 953056f
  "[2a00:1398:4:2a00::a5]:43113" 953024f
  "62.138.8.199:8333"            917952f
  "62.210.76.14:8333"            869344f
  "129.13.252.47:40919"          711968f
  "129.13.252.36:58825"          711936f
  "173.249.5.70:51298"           677184f
```

## Set Ban

Spec: [setban](https://bitcoin.org/en/developer-reference#setban)

Args: <br/>1. Subnet (String) <br/>2. command (String) <br/>3. Bantime (Int) <br/>4. Absolute (Boolean)

Example:
```C++
  q).bitcoind.setban["192.168.0.6";"add";86400;1b]
  result|
  error |
  id    | 0
```

## Set Network Active

Spec: [setnetworkactive](https://bitcoin.org/en/developer-reference#setnetworkactive)

Args: State (Boolean)

Example:
```C++
  q).bitcoind.setnetworkactive[1b]
  result|
  error |
  id    | 0
```