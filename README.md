# crdt

English | [简体中文](README.zh-CN.md)

Pure-Lin Conflict-Free Replicated Data Types (CRDT) library for collaborative editors, whiteboards, and distributed state sync. 100% pure safe Lin (zero `unsafe`, zero FFI).

## Installation

```toml
[dependencies]
"lin-community/crdt" = "0.1.0"
```

Requires Lin `>=0.22.0`. Depends on `lin-community/text-rope` and `lin-community/bytes`.

## Features

- **RGA/YATA Text CRDT bound to `text-rope` (`src/text_doc.lin`)**:
  - Deterministic `(clock, peerId)` tie-breaking with causal out-of-order buffering (`pendingInserts` & `pendingDeletes`).
  - Live UTF-8 safe projection backed directly by `text_rope.TextRope` (`Text()`, `ByteLen()`, `LineCount()`, `SliceBytes()`, `Find()`, `ContentHash64()`).
  - `O(sqrt N)` block-indexed visible byte offset mapping, snapshots (`CreateSnapshot` / `FromSnapshot`), and tombstone GC compaction (`CompactTombstones`).
- **State & Operation CRDTs (`src/clock.lin`, `src/lww.lin`, `src/orset.lin`)**:
  - `VectorClock` (`Increment`, `Merge`, `HappensBefore`, `Concurrent`).
  - `LwwRegister` and `LwwMap` with deterministic `(timestamp, peerId)` resolution and tombstone compaction.
  - `OrSet` (Observed-Remove Set) with Add-Wins concurrent semantics and tombstone compaction.
- **Compact Binary Delta & Snapshot Codec (`src/codec.lin`)**:
  - LEB128 varint framing built on `bytes` with magic/version checks, strict UTF-8 validation, item/size caps, truncation guards, and trailing-byte rejection.
- **Transport DIP & Deterministic Chaos Mesh (`src/transport.lin`)**:
  - `pub trait CrdtTransport` (`PeerId`, `Broadcast`, `SendTo`, `PollInbox`).
  - `MemoryMeshTransport` simulating out-of-order delivery, duplicate delivery, and bidirectional network partition/heal cycles.
- **Strong Eventual Consistency Proof (`src/crdt_test.lin`)**:
  - 10,000-op 5-peer randomized concurrent simulation with out-of-order + duplicate deltas + network partitions verifying 100% byte-identical SEC across `TextDoc`, `LwwMap`, and `OrSet`.

## Quick Example

```lin
import crdt

var p1 = try crdt.TextDoc.New(1u64)
var p2 = try crdt.TextDoc.New(2u64)
let delta = try p1.Insert(0, "Hello 世界🚀")
let wire = crdt.EncodeTextDelta(delta)
try p2.ApplyDelta(try crdt.DecodeTextDelta(wire))
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
