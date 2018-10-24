[Supported Functions](https://github.com/jlucid/qbitcoind/wiki/Supported-Functions)

# Introduction

Bitcoin is a peer-to-peer, globally distributed and decentralised payments network where each participant
computer in the network runs a software which implements the Bitcoin protocol. This
protocol is used to control the issuance and secure transfer of bitcoin (BTC) tokens, the native currency
of the network. In the original Satoshi whitepaper [[1]](https://bitcoin.org/bitcoin.pdf), Bitcoin is presented as an ”electronic
cash” which can be used in a permission-less way and transacted with across the internet without
requiring a trusted third party. As a new form of money, not issued by a government or central
authority, Bitcoin has often been accessed by its ability to perform the three traditional functions
of money: store of value, medium of exchange and unit of account.


Of these functions, the store of value proposition is one of the most interesting. Historically,
stores of value have been associated with scarce tangible commodities like gold, however, while
intangible, bitcoin shares with gold the property of scarcity, albeit digital. Specifically, the rules
of the Bitcoin software ensure that bitcoin tokens exhibit a strict digital scarcity, with a maximum
total cap and disinflationary supply schedule which is mathematically regulated, predictable and
unchangable. Regardless of demand from investors and exchanges, new bitcoin supply remains
inelastic, in that the number of bitcoins mined into existence, roughly ever ten minutes, is independent
of demand. Even the ever increasing growth of the bitcoin mining industry, together with
technological advancements in bitcoin mining, cannot increase supply beyond what the protocol
rules permit. This strict adherence to a dis-inflationary monetary policy has likened Bitcoin to a
’digital-gold’, or ’hard money’ in monetary economics. In addition, the property of being purely
digital, and software driven, in turn makes Bitcoin highly extensible, meaning it can evolve and be
improved upon over time. Today, this extensibility can be clearly seen in the continued development
taking place on both the base protocol and layer-two protocols, such as the lightening network [[2]](https://lightning.network/lightning-network-paper.pdf).

While exposure and usage of Bitcoin is increasing for both retail and institutional investors, still
many have expressed concern about how best to store this digital asset in a way which is secure
and legally compliant. Although many secure and user-friendly options such as hardware-wallets
are available for retail investors, enabling self custody, suitable third party Custodian services for
institutions are less further developed. In response to demand, specialised ’Crypto-Custodian’ services
are currently being developed by BitGo, Nomura and Ledger, Xapo, Gemini and Coinbase. For such
Custodians, some of the major challenges include

* How best to safeguard such assets from a cyber security aspect. For example, making use of
cold storage solutions and multi-signature wallets.
*  The technological infastructure required for maximum privacy and trust, notably full nodes
and wallet software.
*  The end-to-end process of receiving funds, implementing access-control, managing funds and
providing auditable proof of ownership

One of the most essential and core tools for addressing these challenges are Bitcoin full nodes. 
The following sections of this wiki will explore some of the general key
concepts and best practice methodologies with regards to Bitcoin security and full nodes. It will
demonstrate usage of the **qbitcoind** library, a q library designed to interact with the
Bitcoin Core full node and wallet implementations. 
