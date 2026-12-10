# NovaBit (NVB) Core

**NovaBit (NVB)** is an open-source, SHA-256 Proof-of-Work cryptocurrency built from Block 0 with a strict **11,000,000 NVB** hard cap, zero pre-mine, and long-term emission schedule.

## Mainnet Specifications

| Parameter | Value |
|---|---|
| **Ticker** | `NVB` |
| **Consensus Algorithm** | SHA-256d Proof-of-Work |
| **Maximum Supply Cap** | `11,000,000 NVB` |
| **Initial Block Reward** | `25 NVB` |
| **Halving Interval** | `220,000 blocks` |
| **Block Target Time** | `10 minutes` |
| **P2P Default Port** | `19333` |
| **Bech32 Address Prefix** | `nvb` (`nvb1...`) |
| **Genesis Timestamp** | `1765296001` (`09/Dec/2026`) |
| **Genesis Nonce** | `1393748072` |
| **Genesis Block Hash** | `00000000b662b664c46b2d5b020d21897abe7dd5d533deb342fd43baaf1e342c` |
| **Genesis Merkle Root** | `8c6d3e1026968b8d6b68371fd35eac03d229baaf9d75dba753c4a8247712fab6` |

## Genesis Coinbase Message

> `09/Dec/2026 - Built from Block 0 for a quantum-safe, decentralized future.`

## Building from Source (Ubuntu / Debian)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake pkgconf libevent-dev libboost-dev libsqlite3-dev libssl-dev
cmake -B build -DBUILD_GUI=OFF -DBUILD_TESTS=OFF -DBUILD_BENCH=OFF
cmake --build build -j$(nproc)
```

## License

NovaBit Core is released under the terms of the MIT License. See [COPYING](COPYING) for details.
