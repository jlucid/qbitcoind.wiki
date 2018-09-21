One requirement for any custodian provider is to be able to prove that they are in full control over their clients funds. For Bitcoin, this requires the custodian to have full cryptographic control over all assets, meaning they are in possession of the private keys associated with the addesses which hold funds. The core wallet provides a simple and eﬀecive way to provide this proof-ofownership through the use of digital signatures. In this case, a challenge message is signed using the private key associated with a given address which holds funds. The challenge message, signed message and public address can then be used to validate that the private key used in signing is valid. If the signature is valid then the signer has control over the funds held on the adddress. In the example below, a short challenge message containing the text ”Proof of Ownership”, is signed using the .bitcoind.signmessage function, and the signed message subsequently validated using the **.bitcoind.validatemessage** function. Validation can be performed independently.

```C++

```

