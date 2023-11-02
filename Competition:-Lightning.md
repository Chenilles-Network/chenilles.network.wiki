# Lightning Network

The [Bitcoin Lightning Network](https://lightning.network).

See 2015 Whitepaper, [Wikipedia article](https://en.wikipedia.org/wiki/Lightning_Network), etc.

4 implementations: LDK, Eclair, LND, Core-Lightning.

## Pros
- It's the original state channel network.
- 100% self-custodial, holding assets on the most secure chain.
- It has the most liquidity, the most activity, or all known state channel networks.

## Cons
- It is Bitcoin-to-Bitcoin only.
- Heavily limited by the limitations of Bitcoin Script 
- Worst-case confirmation delay is very large (over one week), making cross-currency transfers unaffordable (too much volatility).
- Conversely, it's not clear to me just how fast you have to react uncensored to get out of an adversarial challenge, but that part looks less than perfectly safe.
- Issues such as [CVE-2023-40231 (to 40234)](https://lists.linuxfoundation.org/pipermail/bitcoin-dev/2023-October/021999.html)
