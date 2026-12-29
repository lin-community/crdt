# crdt

[English](README.md) | 简体中文

纯 Lin 无冲突复制数据类型（CRDT）库，适用于多人协同文本编辑、白板与分布式状态同步。100% 纯安全 Lin（零 `unsafe`、零 FFI）。

## 安装

```toml
[dependencies]
"lin-community/crdt" = "0.1.0"
```

需要 Lin `>=0.22.0`，依赖 `lin-community/text-rope` 与 `lin-community/bytes`。

## 核心特性

- **直连 `text-rope` 的 RGA/YATA 协同文本 CRDT（`src/text_doc.lin`）**：
  - 确定性 `(clock, peerId)` 决胜序与乱序因果缓冲（`pendingInserts` / `pendingDeletes`）。
  - 直接绑定 `text_rope.TextRope` 维护实时 UTF-8 文本投影（`Text()`、`ByteLen()`、`LineCount()`、`SliceBytes()`、`Find()`、`ContentHash64()`）。
  - `O(sqrt N)` 分块可见字节偏移映射、全量快照（`CreateSnapshot` / `FromSnapshot`）以及墓碑 GC 压缩（`CompactTombstones`）。
- **状态与操作型 CRDT（`src/clock.lin`、`src/lww.lin`、`src/orset.lin`）**：
  - `VectorClock`（`Increment`、`Merge`、`HappensBefore`、`Concurrent`）。
  - `LwwRegister` 与 `LwwMap`，采用 `(timestamp, peerId)` 确定性决胜与墓碑压缩。
  - `OrSet`（Observed-Remove Set），保证并发 Add-Wins 语义并支持墓碑回收。
- **紧凑二进制 Delta / 快照编解码器（`src/codec.lin`）**：
  - 复用 `bytes` LEB128 变长编码，内置魔数/版本头校验、严格 UTF-8 校验、长度上限保护、截断防护与尾随字节拒绝。
- **传输层依赖倒置与确定性仿真网（`src/transport.lin`）**：
  - `pub trait CrdtTransport`（`PeerId`、`Broadcast`、`SendTo`、`PollInbox`）。
  - `MemoryMeshTransport` 支持乱序投递、重复包投递与双向网络分区/恢复仿真。
- **强最终一致性（SEC）数学验证（`src/crdt_test.lin`）**：
  - 5 节点 10,000 次随机并发操作仿真（含乱序、重复包与网络分区/自愈），验证 `TextDoc`、`LwwMap` 与 `OrSet` 100% 字节级一致收敛。

## 快速示例

```lin
import crdt

var p1 = try crdt.TextDoc.New(1u64)
var p2 = try crdt.TextDoc.New(2u64)
let delta = try p1.Insert(0, "Hello 世界🚀")
let wire = crdt.EncodeTextDelta(delta)
try p2.ApplyDelta(try crdt.DecodeTextDelta(wire))
```

## 许可证

采用 Apache-2.0 许可证，详见 [LICENSE](LICENSE)。
