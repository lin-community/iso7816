# iso7816

English | [简体中文](README.zh-CN.md)

Pure-Lin, strictly compliant ISO 7816-3/4 smart card protocol core library providing the APDU codec, ATR parser, BER-TLV codec, dependency-inversion `CardTransport` trait (for OS reader backends such as PC/SC), high-level `CardSession` with bounded chaining/retry and zeroized PIN verification, and a NIST SP 800-73 PIV public object reader.

- Requires **Lin `>=0.22.0-rc.1`** ([`github.com/linlang-dev/lin`](https://github.com/linlang-dev/lin))
- Pure Lin: zero `unsafe`, zero `std.ffi`, zero `@Extern`/`@Link`
- Reuses `lin-community/asn1` (X.509 certificate parsing) and `lin-community/bytes` (big-endian, hex, UTF-8, slice utilities)
- Cross-target clean: `native`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`, and `js-none`

## Compliance & Authorized Scope

This package implements **strictly standard-compliant smart card client protocols only**:

- ISO/IEC 7816-3 ATR parsing and TCK checksum verification
- ISO/IEC 7816-4 APDU framing (`Case 1` through `Case 4E`), status-word classification, `SELECT`, `READ BINARY`, `GET DATA`, `GET RESPONSE` chaining, and authorized `VERIFY` PIN verification
- ISO/IEC 7816-4 / EMV-safe BER-TLV encoding and decoding
- NIST SP 800-73 PIV public credential reading (CHUID, Printed Information, and X.509 certificates)
- Deterministic in-memory `MockCardTransport` for protocol unit/integration testing

It deliberately provides **no** card cracking, **no** key or PIN brute-forcing, **no** access-control bypass, and **no** unauthorized card cloning or hardware emulation.

## Installation

Add `iso7816` to `lin.toml`:

```toml
[dependencies]
"lin-community/iso7816" = "^0.1.2"
```

## Quick Start

### Reading Public PIV Objects & Authorized PIN Verification

```lin
import bytes
import iso7816

// Connect via any CardTransport implementation (e.g., PC/SC backend or MockCardTransport)
var session = iso7816.CardSession[iso7816.MockCardTransport].New(
	iso7816.MockCardTransport.NewPivCard(),
)

// 1. Parse and validate the card's ISO 7816-3 ATR
let atr = match session.Atr() {
	.Ok(a) => a
	.Err(e) => panic e.ToString()
}
let _ = atr.SupportsT1()

// 2. Select the NIST SP 800-73 PIV applet
let _ = match session.SelectPiv() {
	.Ok(r) => r
	.Err(e) => panic e.ToString()
}

// 3. Read public CHUID and X.509 PIV Authentication Certificate (parsed via asn1)
let chuid = match session.ReadPivChuid() {
	.Ok(c) => c
	.Err(e) => panic e.ToString()
}
let _ = chuid.guidHex

let cert = match session.ReadPivCertificate(iso7816.PIV_OBJ_CERT_AUTH) {
	.Ok(c) => c
	.Err(e) => panic e.ToString()
}
let _ = cert.summary.subjectCn

// 4. Perform authorized PIN verification (internal PIN & APDU buffers are zeroized)
let pin = bytes.FromStringBytes("123456")
let _ = session.VerifyPivPin(pin.AsSlice())
iso7816.ZeroizeBytes(pin)
```

### Implementing `CardTransport` for Hardware Backends

```lin
import iso7816

pub trait CardTransport {
	pub fun Transmit(var self, apdu: Slice[U8]) -> List[U8] ! CardError
	pub fun Atr(self) -> List[U8] ! CardError
	pub fun Reset(var self) -> Unit ! CardError
}
```

## API Overview

| Module | Key Exports |
| --- | --- |
| `errors.lin` | `CardErrorKind` (`InvalidApdu`, `InvalidAtr`, `InvalidTlv`, `LimitExceeded`, `TransportError`, `StatusError`, `PinInvalid`, `PinBlocked`, `Asn1Error`, `Unsupported`), `CardError` |
| `transport.lin` | `CardTransport` DIP trait (`Transmit`, `Atr`, `Reset`) |
| `apdu.lin` | `ApduCase` (`Case1`..`Case4E`), `CommandApdu` (`New`, `WithData`, `WithLe`, `WithDataAndLe`, `Case`, `Encode`, `Decode`), `ResponseApdu` (`Decode`, `Encode`, `Sw`, `Status`, `IsOk`), `StatusWord`, `ClassifyStatusWord`, `INS_*` |
| `atr.lin` | `AtrConvention` (`Direct`, `Inverse`), `AtrInterfaceBytes`, `Atr` (`SupportsProtocol`, `SupportsT0`, `SupportsT1`, `ToHex`), `ParseAtr`, `ComputeAtrTck` |
| `ber_tlv.lin` | `MAX_TLV_DEPTH` (`16`), `MAX_TLV_NODES`, `BerTlvLimits`, `TagClass`, `TlvNode` (`Primitive`, `Constructed`, `Raw`, `FindChild`, `FindDescendant`), `ParseBerTlv`, `ParseBerTlvWithLimits`, `ParseBerTlvSingle`, `ParseBerTlvFlat`, `EncodeBerTlv`, `EncodeBerTlvList`, `FindByTag`, `FindAllByTag` |
| `session.lin` | `SessionConfig`, `PinStatus`, `ZeroizeBytes`, `CardSession[T]` (`Atr`, `RawAtr`, `Reset`, `TransmitRaw`, `Transmit`, `SelectByAid`, `ReadBinary`, `GetData`, `GetDataObject`, `QueryPinStatus`, `VerifyPin`, `VerifyPinPadded`) |
| `piv.lin` | `PivAid`, `PIV_OBJ_*`, `PIV_PIN_REF_*`, `PivChuid`, `PivPrintedInfo`, `PivCertificate`, `ParsePivChuid`, `ParsePivPrintedInfo`, `ParsePivCertificate`, `CardSession[T]` PIV methods (`SelectPiv`, `VerifyPivPin`, `ReadPivObject`, `ReadPivChuid`, `ReadPivPrintedInfo`, `ReadPivCertificate`) |
| `mock.lin` | `MockFaultMode`, `MockCardTransport` (`NewPivCard`), `DefaultMockPivAtr`, `BuildMockPivCertDer` |

## Security & Safety Guarantees

- **Strict APDU & ATR validation**: enforces all 7 ISO 7816-4 APDU cases, rejects truncated/trailing/overflowing `Lc`/`Le`, rejects malformed or oversized (> 33 bytes) ATRs, and verifies the ISO 7816-3 TCK XOR checksum whenever any non-`T=0` protocol is advertised.
- **Anti-bomb BER-TLV budgets**: rejects indefinite lengths (`0x80`), oversized (> 4 length octets) or non-minimal lengths, and enforces `MAX_TLV_DEPTH = 16`, `MAX_TLV_NODES = 4096`, and `MAX_TLV_BYTES = 1 MiB`.
- **Bounded chaining & retries**: `CardSession.Transmit` bounds `0x61xx` (`GET RESPONSE`) chaining (`DEFAULT_MAX_CHAIN_CHUNKS = 64`, `DEFAULT_MAX_RESPONSE_BYTES = 256 KiB`, plus immediate abort on empty `0x61xx` chunks) and `0x6Cxx` (`WrongLe`) retries (`DEFAULT_MAX_LE_RETRIES = 2`).
- **PIN buffer zeroization**: `VerifyPin` and `VerifyPinPadded` unconditionally zeroize both the temporary PIN buffer and the encoded APDU wire buffer via `ZeroizeBytes` (`std.crypto.Zeroize` volatile stores on native/WASI) using `defer`.

## Performance Baselines

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.1`) | After (`0.1.2`) | Speedup | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchApduEncodeDecode` | 707.6 ns (4a) | 544.6 ns (3a) | 1.30x | - | 276 B | 3 |
| `BenchAtrParse` | 1.2 us (8a) | 965.1 ns (8a) | 1.24x | 9.9 MB/s | 389 B | 8 |
| `BenchBerTlvParse` | 4.9 us (34a) | 3.7 us (29a) | 1.32x | 98.8 MB/s | 2.4 KB | 29 |

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --deny-warnings --target x86_64-linux .
lin check --deny-warnings --target wasm32-wasi .
lin check --deny-warnings --target js-none .
lin test --no-cache -v .
lin test --no-cache --opt size .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin bench --no-cache --opt speed --samples 3 --time 150ms .
```

## Known Limitations

- Gzip-compressed PIV certificates (`CertInfo` bit 0 set) return `CardErrorKind.Unsupported`; callers requiring decompression may inspect raw `ReadPivObject` bytes with a dedicated decompression library.
- `ReadBinary` uses standard 15-bit ISO 7816-4 short offsets (`0..=32767`).
- Hardware PC/SC reader bindings live in a separate transport package implementing `CardTransport`.

## License

Apache-2.0
