One requirement for any custodian provider is to be able to prove that they are in full control over their clients funds. For Bitcoin, this requires the custodian to have full cryptographic control over all assets, meaning they are in possession of the private keys associated with the addesses which hold funds. The core wallet provides a simple and eﬀective way to provide this proof-of-ownership through the use of digital signatures. In this case, a challenge message is signed using the private key associated with a given address which holds funds. The challenge message, signed message and public address can then be used to validate that the private key used in signing is valid. If the signature is valid then the signer has control over the funds held on the adddress. In the example below, a short challenge message containing the text ”Proof of Ownership”, is signed using the **.bitcoind.signmessage** function, and the signed message subsequently validated using the **.bitcoind.validatemessage** function. Validation can be performed independently.


* [.bitcoind.signmessage](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#signmessage)

```C++
// Arguments:
// 1. "address" (string,required) 
//     The bitcoin address to use for the private key.
// 2. "message" (string,required) 
//     The message to create a signature of.

// Sign Challenge Message with Private Key
q)walletAddr:"1CzqfiNq6u3aF2CPq9LRKQ6pFJFV5tDVrG"
q)challengeMsg:"Proof of Ownership"
q).bitcoind.signmessage[walletAddr;challengeMsg] 
result| "H0Pz8ndn+HFZNNHUHahXZhfBRPuNi29tJWfb4XEoos9TE3riI5K..."   
error | 0n
id    | 0f
```

* [.bitcoind.verifymessage](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions#verifymessage)

```C++
// Arguments:
// 1. "address"  (string,required) 
//       The bitcoin address to use for the signature.
// 2. "signature"(string,required) The signature provided 
//     by the signer in base 64 encoding (see signmessage).
// 3. "message"  (string, required) The message that was signed.

// Verify Signed Message
q)signedMsg:.bitcoind.signmessage[walletAddr;challengeMsg][`result]
q).bitcoind.verifymessage[walletAddr;signedMsg;challengeMsg]
result| 1b
error | 0n
id    | 0f
```

