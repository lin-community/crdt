# crdt Architecture (`v0.1.4`)

## 1. Position in the Lin Ecosystem DAG

`crdt` is a **Tier 2 Data / Compute** library providing 100% safe pure-Lin Conflict-Free Replicated Data Types (zero `unsafe`, zero FFI, `Lin >= 0.22.0`) for collaborative text editing, offline-first state sync, and local-first apps.

```text
Application / Sync Layer (collaborative editors, local-first workspaces, WS/QUIC relays)
  └── crdt (100% safe pure Lin)
        ├── Layer 1 · Identity, Clocks & Errors: src/error.lin, src/clock.lin (ItemId, ItemIdIndex, VectorClock)
        ├── Layer 2 · State & Op CRDTs: src/lww.lin (LwwRegister, LwwMap), src/orset.lin (OrSet)
        ├── Layer 3 · RGA/YATA Text CRDT: src/text_doc_rga.lin, src/text_doc.lin -> lin-community/text-rope
        ├── Layer 4 · Binary Framing Codec: src/codec.lin -> lin-community/bytes
        └── Layer 5 · Transport DIP & Chaos Mesh: src/transport.lin, src/crdt.lin (facade)
```

## 2. Core Contracts & State Machines

- **Strong Eventual Consistency (SEC)**:
  - `TextDoc` implements RGA/YATA collaborative text editing with deterministic `(clock, peerId)` tie-breaking, causal out-of-order buffering (`pendingInserts` and `pendingDeletes`), and live UTF-8-safe projection directly onto `text_rope.TextRope` (`Text()`, `ByteLen()`, `LineCount()`, `SliceBytes()`, `Find()`, `ContentHash64()`).
  - Visible byte offset translation uses an `O(sqrt N)` block index for fast interactive cursor inserts/deletes.
  - `VectorClock` (`Increment`, `Merge`, `HappensBefore`, `Concurrent`) tracks causal delivery horizons across peers.
  - `LwwRegister` and `LwwMap` resolve concurrent writes deterministically by `(timestamp, peerId)` with tombstone compaction.
  - `OrSet` enforces Observed-Remove Add-Wins semantics under concurrent add/remove operations.
- **Compact Binary Delta & Snapshot Codec (`src/codec.lin`)**:
  - Uses LEB128 varint framing on top of `lin-community/bytes` with magic/version validation, strict UTF-8 checking, and explicit decode guards (`MAX_DECODE_ITEMS = 1_048_576`, `MAX_DECODE_STRING_BYTES = 4_194_304`).
- **Transport Dependency Inversion (`CrdtTransport`)**:
  - `pub trait CrdtTransport` (`PeerId`, `Broadcast`, `SendTo`, `PollInbox`) decouples CRDT state convergence from concrete network transports (WebSocket, QUIC, NATS, etc.).
  - `MemoryMeshTransport` provides deterministic chaos simulation (out-of-order delivery, duplicate frames, and bidirectional partition/heal cycles).

## 3. Failure Modes & Degradation

| Failure Mode | Handling / Degradation |
| :--- | :--- |
| Out-of-order or duplicate deltas over lossy links | Buffered causally in `pendingInserts`/`pendingDeletes` and idempotently deduplicated by `ItemId`; applied automatically once causal predecessors arrive. |
| Malformed, truncated, oversized, or trailing-garbage wire frame | Rejected fail-closed by `Decode*` with `CrdtError` before mutating local replica state; bounded by `MAX_DECODE_ITEMS` and `MAX_DECODE_STRING_BYTES`. |
| Unbounded tombstone growth in long-lived documents | Reclaimed via explicit `CompactTombstones` once all participating peers have observed the causal frontier, or replaced via `CreateSnapshot` / `FromSnapshot`. |
| Invalid UTF-8 or out-of-bounds text offsets | Rejected with structured `CrdtError` without corrupting the underlying `TextRope`. |

## 4. Explicit Non-Goals

- **No built-in TCP/WebSocket/QUIC server or auth layer**: Network framing and authorization belong to transport adapters implementing `CrdtTransport`.
- **No automatic peer membership / Raft consensus**: Causal GC frontier coordination across dynamic peer sets is the caller's responsibility.
- **No rich-text formatting / tree-CRDT / JSON-CRDT yet**: `v0.1.x` focuses on plain UTF-8 `TextDoc`, `LwwRegister`, `LwwMap`, `OrSet`, and `VectorClock`.
