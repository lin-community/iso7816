# iso7816

[English](README.md) | 简体中文

纯 Lin、严格合规的 ISO 7816-3/4 智能卡协议核心库，提供 APDU 编解码器、ATR 解析器、BER-TLV 编解码器、面向操作系统读卡器后端（如 PC/SC）的依赖倒置 `CardTransport` 抽象、具备有界分片续传/自动重试与 PIN 缓冲清零的高层 `CardSession`，以及 NIST SP 800-73 PIV 公开对象读取器。

- 最低要求：**Lin `>=0.22.0-rc.1`**（[`github.com/linlang-dev/lin`](https://github.com/linlang-dev/lin)）
- 纯 Lin 实现：零 `unsafe`、零 `std.ffi`、零 `@Extern`/`@Link`
- 直接复用 `lin-community/asn1`（X.509 证书解析）与 `lin-community/bytes`（大端整数、Hex、UTF-8 与字节切片工具）
- 全目标通过校验：`native`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi`、`js-none`

## 合规与授权范围声明

本库**仅实现严格遵循国际标准的智能卡客户端合规协议**：

- ISO/IEC 7816-3 ATR 解析与 TCK 异或校验和验证
- ISO/IEC 7816-4 APDU 编解码（`Case 1` 至 `Case 4E`）、状态字分类、`SELECT`、`READ BINARY`、`GET DATA`、`GET RESPONSE` 分片续传与经授权的 `VERIFY` PIN 校验
- ISO/IEC 7816-4 / EMV 安全子集 BER-TLV 编解码
- NIST SP 800-73 PIV 公开凭据读取（CHUID、Printed Information 与 X.509 证书）
- 仅用于协议单元测试/集成测试的确定性内存 `MockCardTransport`

本库**绝不提供**任何卡片破解、密钥或 PIN 暴力猜测、访问控制绕过，以及未经授权的卡片克隆或硬件模拟能力。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/iso7816" = "^0.1.2"
```

## 快速上手

### 读取 PIV 公开对象与授权 PIN 校验

```lin
import bytes
import iso7816

// 通过任意 CardTransport 实现连接（例如 PC/SC 后端或测试用 MockCardTransport）
var session = iso7816.CardSession[iso7816.MockCardTransport].New(
	iso7816.MockCardTransport.NewPivCard(),
)

// 1. 解析并校验智能卡 ISO 7816-3 ATR
let atr = match session.Atr() {
	.Ok(a) => a
	.Err(e) => panic e.ToString()
}
let _ = atr.SupportsT1()

// 2. 选择 NIST SP 800-73 PIV 应用
let _ = match session.SelectPiv() {
	.Ok(r) => r
	.Err(e) => panic e.ToString()
}

// 3. 读取公开 CHUID 与 X.509 PIV 认证证书（通过 asn1 解析摘要）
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

// 4. 执行授权 PIN 校验（内部 PIN 与 APDU 线协议缓冲在返回前自动清零）
let pin = bytes.FromStringBytes("123456")
let _ = session.VerifyPivPin(pin.AsSlice())
iso7816.ZeroizeBytes(pin)
```

### 为硬件后端实现 `CardTransport`

```lin
import iso7816

pub trait CardTransport {
	pub fun Transmit(var self, apdu: Slice[U8]) -> List[U8] ! CardError
	pub fun Atr(self) -> List[U8] ! CardError
	pub fun Reset(var self) -> Unit ! CardError
}
```

## API 概览

| 模块 | 主要导出 |
| --- | --- |
| `errors.lin` | `CardErrorKind`（`InvalidApdu`、`InvalidAtr`、`InvalidTlv`、`LimitExceeded`、`TransportError`、`StatusError`、`PinInvalid`、`PinBlocked`、`Asn1Error`、`Unsupported`）、`CardError` |
| `transport.lin` | `CardTransport` 依赖倒置契约（`Transmit`、`Atr`、`Reset`） |
| `apdu.lin` | `ApduCase`（`Case1`..`Case4E`）、`CommandApdu`（`New`、`WithData`、`WithLe`、`WithDataAndLe`、`Case`、`Encode`、`Decode`）、`ResponseApdu`（`Decode`、`Encode`、`Sw`、`Status`、`IsOk`）、`StatusWord`、`ClassifyStatusWord`、`INS_*` |
| `atr.lin` | `AtrConvention`（`Direct`、`Inverse`）、`AtrInterfaceBytes`、`Atr`（`SupportsProtocol`、`SupportsT0`、`SupportsT1`、`ToHex`）、`ParseAtr`、`ComputeAtrTck` |
| `ber_tlv.lin` | `MAX_TLV_DEPTH`（`16`）、`MAX_TLV_NODES`、`BerTlvLimits`、`TagClass`、`TlvNode`（`Primitive`、`Constructed`、`Raw`、`FindChild`、`FindDescendant`）、`ParseBerTlv`、`ParseBerTlvWithLimits`、`ParseBerTlvSingle`、`ParseBerTlvFlat`、`EncodeBerTlv`、`EncodeBerTlvList`、`FindByTag`、`FindAllByTag` |
| `session.lin` | `SessionConfig`、`PinStatus`、`ZeroizeBytes`、`CardSession[T]`（`Atr`、`RawAtr`、`Reset`、`TransmitRaw`、`Transmit`、`SelectByAid`、`ReadBinary`、`GetData`、`GetDataObject`、`QueryPinStatus`、`VerifyPin`、`VerifyPinPadded`） |
| `piv.lin` | `PivAid`、`PIV_OBJ_*`、`PIV_PIN_REF_*`、`PivChuid`、`PivPrintedInfo`、`PivCertificate`、`ParsePivChuid`、`ParsePivPrintedInfo`、`ParsePivCertificate`、`CardSession[T]` PIV 方法（`SelectPiv`、`VerifyPivPin`、`ReadPivObject`、`ReadPivChuid`、`ReadPivPrintedInfo`、`ReadPivCertificate`） |
| `mock.lin` | `MockFaultMode`、`MockCardTransport`（`NewPivCard`）、`DefaultMockPivAtr`、`BuildMockPivCertDer` |

## 安全与防畸形保证

- **严格 APDU / ATR 校验**：完整覆盖 ISO 7816-4 全部 7 种 APDU 形态，拒收截断/尾随/溢出 `Lc`/`Le`；拒收畸形或超长（> 33 字节）ATR，并在包含非 `T=0` 协议时强制校验 ISO 7816-3 TCK 异或校验和。
- **防炸弹 BER-TLV 硬预算**：拒收不定长编码（`0x80`）、超长长度字段（> 4 字节）与非最短长度编码，强制执行 `MAX_TLV_DEPTH = 16`、`MAX_TLV_NODES = 4096` 与 `MAX_TLV_BYTES = 1 MiB`。
- **有界续传与重试**：`CardSession.Transmit` 对 `0x61xx`（`GET RESPONSE`）续传设置分片与总字节上限（`DEFAULT_MAX_CHAIN_CHUNKS = 64`、`DEFAULT_MAX_RESPONSE_BYTES = 256 KiB`，且空分片立即中止），并对 `0x6Cxx`（`WrongLe`）自动重试设置上限（`DEFAULT_MAX_LE_RETRIES = 2`）。
- **PIN 缓冲区安全清零**：`VerifyPin` 与 `VerifyPinPadded` 通过 `defer` 无条件调用 `ZeroizeBytes`（native/WASI 下使用 `std.crypto.Zeroize` 易失写）清零临时 PIN 缓冲与编码后的 APDU 线协议缓冲。

## 性能基准

在 `lin bench --opt speed --samples 5 --time 200ms .`（`Lin 0.22.0-rc.1`，`aarch64-macos`）下实测：

| 基准测试 | 优化前（`0.1.1`） | 优化后（`0.1.2`） | 加速比 | 吞吐量 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchApduEncodeDecode` | 707.6 ns (4a) | 544.6 ns (3a) | 1.30x | - | 276 B | 3 |
| `BenchAtrParse` | 1.2 us (8a) | 965.1 ns (8a) | 1.24x | 9.9 MB/s | 389 B | 8 |
| `BenchBerTlvParse` | 4.9 us (34a) | 3.7 us (29a) | 1.32x | 98.8 MB/s | 2.4 KB | 29 |

## 验证命令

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

## 已知限制

- Gzip 压缩格式的 PIV 证书（`CertInfo` 位 0 置位）返回 `CardErrorKind.Unsupported`；如需解压可调用 `ReadPivObject` 获取原始字节后交由解压库处理。
- `ReadBinary` 使用标准 ISO 7816-4 15 位短偏移寻址（`0..=32767`）。
- 硬件 PC/SC 读卡器绑定位于独立的传输层包中，通过实现 `CardTransport` 与本核心库对接。

## 许可证

Apache-2.0
