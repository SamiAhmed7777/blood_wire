# blood_wire

The Bitcoin-style P2P wire protocol in pure Blood: the 24-byte message envelope, CompactSize
varints, and the `version`, `verack`, `ping`, `pong`, `getheaders`, `headers`, `inv` and `getdata`
payloads a node needs to negotiate with a peer and sync headers.

Everything is pure — no `needs`, no `ffi` — so the codecs are testable without a network. The
framing is pinned to bytes captured live from a real Bitcoin mainnet node.

## Install

```sh
blood pkg add github:SamiAhmed7777/blood_wire@v0.1.0
```

## API

```blood
// envelope
blood_wire.encode_message(magic: [u8; 4], command: str, payload: [u8]) -> Vec<u8> fails { Error }
blood_wire.decode_message(magic: [u8; 4], buf: [u8]) -> Message fails { Error }
blood_wire.checksum(payload: [u8]) -> [u8; 4]

// CompactSize
blood_wire.read_varint(buf: [u8], at: u64) -> VarInt fails { Error }
blood_wire.push_varint(mut out: Vec<u8>, n: u64)
blood_wire.push_varbytes(mut out: Vec<u8>, bytes: [u8])
blood_wire.read_varbytes(buf: [u8], at: u64) -> Vec<u8> fails { Error }

// payloads
blood_wire.encode_version(v: Version) -> Vec<u8>
blood_wire.decode_version(payload: [u8]) -> Version fails { Error }
blood_wire.encode_getheaders(version: u32, locator: [[u8; 32]], stop: [u8; 32]) -> Vec<u8>
blood_wire.decode_getheaders(payload: [u8]) -> GetHeaders fails { Error }
blood_wire.encode_headers(headers: [[u8; 80]]) -> Vec<u8>
blood_wire.decode_headers(payload: [u8]) -> Vec<[u8; 80]> fails { Error }
blood_wire.encode_inv(items: [InvItem]) -> Vec<u8>
blood_wire.decode_inv(payload: [u8]) -> Vec<InvItem> fails { Error }
blood_wire.encode_nonce(nonce: u64) -> Vec<u8>      // ping / pong
blood_wire.encode_verack() -> Vec<u8>

// little/big-endian readers and writers
blood_wire.read_u16_le / read_u32_le / read_u64_le / read_u16_be
blood_wire.push_u16_le / push_u32_le / push_u64_le / push_u16_be
blood_wire.push_net_addr / read_net_addr

pub const MAINNET_MAGIC / TESTNET_MAGIC / REGTEST_MAGIC / PROTOCOL_VERSION / HEADER_LEN
pub enum Error { Truncated { at }, BadMagic, BadChecksum, BadCommand, TooLarge { len },
                 UnexpectedTxCount { count } }
pub struct Message { command: str, payload: Vec<u8>, consumed: u64 }
pub struct Version { version, services, timestamp, addr_recv, addr_send, nonce,
                     user_agent, start_height, relay }
```

`decode_message` returns `consumed`, the number of input bytes the message took, so a caller can
reslice a stream buffer. Hash fields are in the internal (little-endian) byte order the wire uses.

## Tests

```sh
blood test    # 9 passed, 0 failed
blood check   # ok
blood lint    # 0 findings
```

- **Real captured mainnet bytes**: a `version` message from a live Bitcoin node (protocol 70016,
  user agent `/Satoshi:25.1.0/`, start height 982287) and a `verack`, both decoded field by field
  and checksummed.
- CompactSize vectors: the spec's canonical byte patterns (`fc`, `fdfd00`, `fe00000100`) and a
  full round-trip table from 0 to `2^64 - 1`, including values that need the 9-byte form.
- Round-trips: message framing with checksum, `getheaders` with real locator hashes, a `headers`
  payload built from the real genesis and block 1 headers, and `inv` with both plain and witness
  kinds.
- Refusals: wrong magic, a flipped payload byte (checksum), a truncated buffer, and a `headers`
  payload whose transaction count is not zero.

## Limits

- Pre-alpha, unaudited. These are codecs: no sockets, no state machine, no peer management. The
  network layer that drives them is a separate package.
- Not every message: `addr`, `feefilter`, `sendheaders`, `sendcmpct`, `getaddr`, `mempool`, block
  and transaction payloads, and BIP-133/BIP-339 are not covered yet.
- `decode_version` treats `services` and `timestamp` as unsigned (they are `i64`/`u64` on the wire;
  the bit pattern is identical).

## Related

- [blood_spv](https://github.com/SamiAhmed7777/blood_spv) — header and merkle proof verification
  for the headers this protocol moves
- [blood_daemon](https://github.com/SamiAhmed7777/blood_daemon) — the chain core

MIT licensed.
