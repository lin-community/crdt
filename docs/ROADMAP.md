# crdt Roadmap

## Current Status (`v0.1.4` — Grade `A`)

- **Toolchain**: Verified on `Lin 0.22.0`, 100% pure safe Lin (`0 unsafe`, `0 FFI`).
- **Verification**: 10,000-op 5-peer randomized concurrent SEC simulation with out-of-order + duplicate deltas + partition/heal cycles verifying 100% byte-identical convergence across `TextDoc`, `LwwMap`, and `OrSet`.
- **Benchmarks (`Lin 0.22.0-rc.1` baseline in README)**: `BenchCrdtDeltaEncodeDecode` `17.3 us` (`22.8 MB/s`, `5.6 KB / 60 allocs`), `BenchCrdtApply10kOps` `11.9 ms` (`4.8 MB / 329 allocs`).

## Evolution Stages & Dependency Prerequisites

| Stage | Target Scope | Dependency Prerequisites |
| :--- | :--- | :--- |
| **Stage 1 (Done · `0.1.x`)** | RGA/YATA `TextDoc` on `text-rope`, `VectorClock`, `LwwRegister`, `LwwMap`, `OrSet`, LEB128 binary codec, `CompactTombstones`, `CrdtTransport` DIP + `MemoryMeshTransport` | `lin-community/text-rope >= 0.1.0`, `lin-community/bytes >= 0.3.0`, `Lin >= 0.22.0` |
| **Stage 2 (Next · `0.2.0`)** | State-vector anti-entropy sync protocol (`DiffSince(VectorClock)`), `PnCounter` / `MvRegister`, incremental snapshot checkpoints, optional `ws` / `nats` transport adapter examples | Stable `codec.lin` wire version negotiation; `semver-check 0 breaking` for `0.1.x` |
| **Stage 3 (Pre-1.0 · `0.3.x`)** | Rich-text / inline attribute marks on `TextDoc` and movable tree CRDT for structured document outlines | `text-rope` attribute/span extensions |

## Quality Tier Exit Criteria (S / A / B / C)

- **Grade C (Prototype)**: Basic CRDT types compile and pass unit tests; no randomized convergence testing.
- **Grade B (Usable)**: Binary codec, `MemoryMeshTransport`, and multi-peer convergence tests pass; may lack full CI matrix or Tier 2 docs.
- **Grade A (Current · `0.1.4`)**: `0 unsafe`, `0 FFI`, all non-test `.lin <= 600L`, `fmt`/`check --deny-warnings --include-tests`/`test` (def/`--opt speed`/`--race`) pass, `semver-check 0 breaking`, `publish --dry-run` pass, Tier 2 four-piece docs complete.
- **Grade S (Flagship Target)**: All Grade A criteria plus >=60s multi-peer concurrent fuzz/partition soak with corrupted-delta fault injection and 0 divergence/errors/leaks, plus refreshed `Lin 0.22.0` GA benchmark numbers.
