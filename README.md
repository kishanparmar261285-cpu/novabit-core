# NovaBit (NVB) Core

**NovaBit (NVB)** is an open-source, SHA-256 Proof-of-Work cryptocurrency built from Block 0 with a strict **11,000,000 NVB** hard cap, zero pre-mine, and long-term emission schedule.

## Why NovaBit?

Just as the physical world doesn't rely on a single currency, the digital economy shouldn't depend on just one network. NovaBit is an independent, open-source SHA-256 peer-to-peer currency built to give people a transparent, accessible alternative alongside Bitcoin—focused on choice, decentralization, and community participation.

## Downloads (`v1.0.0`)

Download the latest compiled binaries from the **Releases** section of this repository:
- **Linux (x86_64):** `novabit-core-linux-x86_64.zip`
- **Windows (64-bit):** `novabit-core-win64.zip`

### SHA-256 Checksums (`v1.0.0`)
- `novabit-core-linux-x86_64.zip`: `1958543d0a0fae19cd4e6a75fd6a1f2b4751b64b55a3041482ebdaee49ac627c`
- `novabit-core-win64.zip`: `ab47cc52b7b37e127bb5799615f890c038b33bdb38ea1e814304b5cf3ff85519`

## Quick Start

### Linux / Ubuntu
```bash
unzip novabit-core-linux-x86_64.zip
chmod +x novabitd novabit-cli
./novabitd -daemon
./novabit-cli createwallet "mywallet"
```

### Windows
1. Extract `novabit-core-win64.zip`.
2. Run `novabit-qt.exe` to launch the NovaBit Core GUI wallet.

## Security & Trust Notice
Because `v1.0.0` binaries are newly compiled and do not yet carry a paid Code Signing Certificate, Chrome Safe Browsing or Windows SmartScreen / Smart App Control may display a false-positive warning. All release binaries are built transparently via GitHub Actions directly from this open-source repository. Users can verify the SHA-256 checksums above or compile directly from source.

## Mainnet Specifications

| **Parameter** | **Value** |
| ----- | ----- |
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

```
09/Dec/2026 - Built from Block 0 for a quantum-safe, decentralized future.
```

## Building from Source (Ubuntu / Debian)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake pkgconf libevent-dev libboost-dev libsqlite3-dev libssl-dev
cmake -B build -DBUILD_GUI=OFF -DBUILD_TESTS=OFF -DBUILD_BENCH=OFF
cmake --build build -j $(nproc)
```

## License

NovaBit Core is released under the terms of the MIT License. See [COPYING](COPYING) for details.
