```
  SHIP: 47
  Title: Full Nodes and Light Nodes - Pruned History, Node Type Signalling and Bounded Main-Database Growth
  Authors: TechnoLog <technolog@smartholdem.io> / <SeZLuyhhYf2qxs4ArPJ71oEu3x8EsVw51C@sth>
  Status: Active
  Discussions-To: https://github.com/smartholdem/SHIPs/issues
  Type: Standards Track
  Category: Core / Networking / Interface
  Created: 2026-12-10
  Last Update: 2026-12-14
  Requires: 4, 35, 44
```

## Abstract

SHIP-47 defines two node types of the SmartHoldem PQ Core:

- **Full node** (default): stores the whole chain from genesis and serves any block, transaction or round to the API
  and to peers.
- **Light node** (optional, `storage.light: true`): keeps only the newest `light_keep_blocks` blocks (default
  1 000 000 ≈ 3 months) together with their transaction index, round snapshots and missed-slot records, and deletes
  everything deeper. The wallet / vote / token / sObject **state is complete**, so a light node validates, relays and
  forges exactly like a full node. The mode does not depend on forging: it is available to relays and delegates alike.

It also specifies how a node announces its type to peers (iroh `GetStatus`, legacy `getStatus` marker plugin), how
catch-up sync picks full peers for old ranges, and a cleanup of [SHIP-35.md](SHIP-35.md) finality certificates that bounds main-database
growth on **every** node. No consensus rule changes.

## Motivation

On mainnet (height ≈ 12.8 M) a node used ≈ 2.2 GB: ≈ 1.5 GB of compressed history in the cold store ([SHIP-4.md](SHIP-4.md) storage:
`blocks.zst`, block-id and transaction-index segments) and ≈ 680 MB of main sled database. Small VPS delegates and
relays do not need three years of history: consensus, forging, rollback (`UNDO_DEPTH` = 1 000) and the mempool only use
recent blocks; replay protection relies on nonces (only v2 / PQ transactions are accepted).

`sth-core db-stats` (0.29.4) showed where the main database went:

| prefix | records | data before compression | share |
|---|---|---|---|
| `fc:` SHIP-35 finality certificates | 258 481 | 838.7 MB | 86.9% |
| `rd:` round snapshots | 47 617 (after light pruning) | 103.8 MB | 10.8% |
| `undo:` | 16 416 | 11.7 MB | 1.2% |
| `w:` wallets | 56 391 | 7.5 MB | 1.0% |

Finality certificates were stored for every finalized height and never deleted, although only the latest certificate
is ever read. This affected full nodes too: ≈ 1 GB of growth per 300 000 blocks.

## Specification

### 1. Configuration (`node.yaml`)

```yaml
storage:
  light: false               # true = light node (relay or delegate)
  light_keep_blocks: 1000000 # newest blocks kept; minimum 10 000 (LIGHT_MIN_KEEP)
```

- `storage.light: true` requires `cold_blocks.enabled: true` and `history.enabled: true`; the node refuses to start
  otherwise.
- `delegate.light` / `delegate.light_keep_blocks` (0.29.0) are a deprecated alias: honoured, logged as a warning, not
  written to new configs. If both keys are set with different values, the node refuses to start.
- Pruning is **irreversible**. With `light` switched off, a pruned database keeps working and is never pruned again,
  but its type stays `light`. A full history requires a resync from scratch.

### 2. What a light node deletes

Let `tip` be the local height and `floor = tip − light_keep_blocks`.

1. **Transaction index first.** In light mode the history archiver moves the hot transaction index below `floor` into
   the flat files regardless of `history.hot_window`. Pruning never goes past the archiver cursor + 1, so sled never
   keeps an index record of a deleted block.
2. **Blocks and indexes, chunk-aligned.** The first kept height `first` is the start of the cold chunk that contains
   `min(floor, cursor + 1)`. A prune runs only when `first ≥ current_first + 50 000` (`LIGHT_PRUNE_STEP`), so the kept
   part is rewritten at most every ≈ 4.6 days.
3. **Rounds and missed slots.** `rd:` snapshots are deleted below `round(first) − 2`, and `mb:` records below `first`.
   Missed totals per delegate (`ms:`) are kept. This runs in batches of 10 000.

Safety of the switch (no in-place edits):

- The kept tail of `blocks.zst`, `blocks.zix` and `txs.dat` is copied **byte for byte** into new generation files
  (`blocks-<n>.zst`, `blocks-<n>.zix`, `txs-<n>.dat`) plus new filtered segments. Each copy is fsynced and compared with
  its source.
- One manifest write (`meta:cold`, new optional fields `datFile`, `idxFile`, `prunedBelow`, `tx.base`, `tx.datFile`)
  switches to the new files. Then the in-memory handles are swapped under the chunk-list and manifest locks; readers
  hold those locks for the duration of a read.
- Files of earlier generations are swept at the next start. A crash before the manifest write leaves the old files in
  use; a crash after it leaves only stale files to sweep.
- Transaction ordinals keep counting: `tx.base` is the ordinal of the first record still in `txs-<n>.dat`.

### 3. Serving pruned data

A light node answers honestly that the data is missing and never hands out a gap:

| surface | below the floor |
|---|---|
| REST API (blocks, transactions, wallet history, `/api/rounds/:round/delegates`) | `404` / empty list |
| legacy P2P `getBlocks`, iroh `GetBlocks` with a start height below the floor | empty list |
| `audit-all`, `audit-wallet`, `snapshot dump` | refused with a clear error (they need the whole chain) |

### 4. Node type signalling

- **iroh `GetStatus` response** gains `light: bool` and `prunedBelow: u64`. Both are omitted when `false` / `0`, so the
  wire format of a full node is unchanged. A missing field means a full node, since nodes before 0.29.0 are always full.
- **legacy `getStatus`**: a light node adds the marker plugin `@smartholdem/core-light` to `config.plugins` (port = API
  port, `enabled: true`), next to `@smartholdem/core-pq`. TS core 3 nodes are always full.
- **`/api/node/status`** gains `nodeType: "full" | "light"` and
  `light: { enabled, keepBlocks, prunedBelow, prunedTxs }`. A database that was pruned stays `light`.
- **`/api/node/peers`** (sth-core peer table) gains `nodeType` per peer (`full` / `light` / `null` = not probed yet)
  and `prunedBelow`, plus `meta.fullPeers` / `meta.lightPeers`. The `/status` page shows a *type* column.

### 5. Sync source selection

Catch-up download (a range `[from, need]` with `from = need − 400`):

- An iroh light peer is a candidate only when `from ≥ prunedBelow`. Candidates are ordered full peers first, then by
  latency.
- A legacy light peer is a candidate only when `peer.height − from < LIGHT_MIN_KEEP` (every light node keeps at least
  that much), and it is always ranked after full peers.
- Tip following (live blocks) is unchanged.

As a result, a node syncing from genesis downloads history only from full nodes.

### 6. Finality certificate retention (all nodes)

- Every node keeps [SHIP-35.md](SHIP-35.md) certificates from `latest − FINALITY_KEEP` (2 000 = twice the rollback window) and deletes
  older ones in the background archiver. Deletion runs only once ≥ 1 000 certificates are due (not per block), in sled
  batches of 10 000. The latest certificate is never deleted.
- Finality semantics are unchanged: the finality floor, hard-mode rollback refusal, `GetFinality` and the API use only
  the latest certificate, and a rollback never goes deeper than `UNDO_DEPTH`.

### 7. Main-database compaction

sled never shortens its file in place. Records deleted under §2.3 and §6 are added to `moved_since_rebuild` in the cold
manifest. Once the existing threshold (100 000) is reached, the main database is rebuilt at the **next start** by the
same verified copy used since [SHIP-4.md](SHIP-4.md), and the `db` file shrinks.

`sth-core db-stats [--json]` (read-only, node stopped) reports records and bytes per key prefix and sled's on-disk size.

## Rationale

- **Chunk-aligned, step-wise pruning.** Copying the kept compressed chunks as raw bytes avoids recompression and
  rewrites ≈ 110 MB at most every 50 000 blocks. Deleting per block would rewrite files constantly.
- **Generation files and a single manifest switch** keep the crash-safety model of the cold store: one durable
  write is the only commit point.
- **Index before blocks.** Gating pruning on the archiver cursor guarantees that no hot index record ever points to a
  deleted block.
- **Empty instead of partial answers.** A peer that receives a list starting above its request would see a gap.
  An empty answer makes it try another peer.
- **Finality certificates on all nodes.** Old certificates are unread data, and keeping them is unbounded growth,
  not history.

## Backwards Compatibility

- Full nodes are unaffected: no file layout, manifest or reader changes until a prune happens. The new manifest fields
  are optional with defaults.
- Older nodes ignore the new `GetStatus` fields and the extra legacy plugin. Newer nodes treat their absence as a
  full node.
- A pruned database opened by an older binary fails loudly (block file missing / shorter than recorded) instead of
  reading wrong data.
- Finality certificate cleanup changes no observable behaviour except `finality_cert(height)` for heights more than
  2 000 below the latest certificate. That lookup has no caller in the core.

## Reference Implementation

SmartHoldem PQ Core (`sth-core`) 0.29.0 – 0.29.5:

- `src/storage/light.rs`: prune, generation sweep, round / missed-slot cleanup, node type.
- `src/storage/cold.rs`, `src/storage/history.rs`: generation file names, `tx.base`, locked reads.
- `src/storage.rs`: `prune_finality_certs`, `get_blocks_from` floor, audit refusals.
- `src/storage/stats.rs`: `db-stats`.
- `src/node_config.rs`: `storage.light*` and the alias.
- `src/p2p_iroh/{proto,rpc,peers}.rs`, `src/p2p_legacy/{server,health,follow}.rs`: signalling and source selection.
- `src/api/{node.rs,status.html}`: node type and peer map.
- Tests: `tests/light_node.rs` covers prune, reopen, sweep, second generation, mode off, P2P, config and
  finality cleanup.
- Operator guide: `docs/LIGHT-NODE_RU.md`.

## Security Considerations

- **History availability.** If most nodes turn light, new nodes may find few sync sources. Operators should keep full
  nodes, and the peer map makes the full / light ratio visible.
- **Replay protection** does not depend on the pruned transaction index: the pool accepts only v2 / PQ transactions,
  which carry a nonce.
- **Rollback and finality**: the light window (≥ 10 000) and the certificate window (2 000) both exceed `UNDO_DEPTH`
  (1 000).
- **Slashing proofs ([SHIP-35.md](SHIP-35.md))** are only accepted within a short window behind the tip. The round snapshots kept by a
  light node cover it.
- **Lying peers**: a peer may falsely claim to be full. It then returns an empty list or invalid blocks and is
  penalised by the existing parking / scoring. Claims are never trusted over the blocks themselves.

## Future Work

- `sth-core compact`: an immediate main-database rebuild without waiting for a restart.
- State snapshots signed by a finality quorum ([SHIP-38.md](SHIP-38.md)), so that a light node can bootstrap without replaying from
  genesis.
- A `/status` warning when fewer than three full peers are reachable.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
