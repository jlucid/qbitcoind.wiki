
## List banned nodes

```C++
  q).bitcoind.listbanned[][`result]
  address                                    banned_until ban_created  ban_reason
  ---------------------------------------------------------------------------------------
  "46.4.101.162/32"                          1.526504e+09 1.526417e+09 "node misbehaving"
```

# getnetworkinfo

```C++
  q).bitcoind.getnetworkinfo[][`result]
  version        | 160000f
  subversion     | "/Satoshi:0.16.0/"
  protocolversion| 70015f
  localservices  | "000000000000040d"
  localrelay     | 1b
  timeoffset     | 0f
  networkactive  | 1b
  connections    | 80f
  networks       | +`name`limited`reachable`proxy`proxy_randomize_credentials!(..
  relayfee       | 1e-05
  incrementalfee | 1e-05
  localaddresses | +`address`port`score!((
  warnings       | ""
```


# getpeerinfo

q).bitcoind.getpeerinfo[][`result]
`id`addr`addrbind`services`relaytxes`lastsend`lastrecv`bytessent`bytesrecv`co..
`id`addr`addrlocal`addrbind`services`relaytxes`lastsend`lastrecv`bytessent`by..
`id`addr`addrlocal`addrbind`services`relaytxes`lastsend`lastrecv`bytessent`by..
...