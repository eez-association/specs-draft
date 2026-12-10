# Appendix A. Rollup0 Specification Differences

This appendix is informative. It lists the material differences between the
[Rollup0 specification](../rollup0-spec/index.md) and two implementations:

- **`eez-rollup0`** at commit `ca459e6b`, with its EEZ Core gitlink pinned to `143d87e`; and
- **`rollupX`** at commit `8ca0bf23`, with its EEZ Core gitlink pinned to `84a5b52`.

The comparison was made on 2026-12-10 by reading source code, tests, deployment scripts, and
committed genesis files. Nothing was built or executed. Paths are relative to each repository's
root. Paths that start with `core@<commit>:` are inside `eez-core-protocol` at that commit.
The first version of this appendix (2026-10-06) checked `eez-rollup0` at `6ff63ec` and
`rollupX` at `3b96266`.

Cosmetic differences, such as internal type names, are omitted unless they change behavior.
Chapter and section numbers refer to the Rollup0 specification.

## A.1 Summary

A check mark (✓) means the implementation conforms to the specification on that point.

| Area | Rollup0 specification | `eez-rollup0` | `rollupX` |
|---|---|---|---|
| EEZ Core version | One pinned version (Appendix D) | `143d87e` | `84a5b52`; contract sources identical to `143d87e` |
| `EEZL2` predeploy | Fixed bytecode at `0xee50…0000`; hardfork to change (3.2) | Immutable at `0x4200…0007` | Upgradeable proxy at `0x4B27…402C` |
| Inbound transaction | Unsigned type `0x45` with `version`, `sourceHash`, `gasLimit`; no nonce (3.3, F) | Type `0x45`, no nonce, no `version`; different `sourceHash` | Same as `eez-rollup0` |
| `SYSTEM_ADDRESS` | `0xffff…fffe` | ✓ | ✓ |
| Inbound gas limit | `min(remaining, 16,777,216)` | ✓ | ✓ |
| Inbound value credit, zero fee | Required | ✓ | Zero fee ✓; credits the sum of every incoming call value in the table |
| `EEZL2` balance neutrality | Checked per protocol transaction | Not checked | Not checked; pooled value allowed |
| Protocol balance clearing | None | None ✓ | Zeroes `EEZL2` and `SYSTEM_ADDRESS` after each execution group and at block end |
| Base fee | Credited to `FEE_COLLECTOR` (11.1) | ✓ when `feeCollector` is set; burned if absent | ✓ credit; the committed genesis sets an owned `FeeVault` contract as the collector |
| EIP-1559 parameters | Elasticity 2, denominator 50 | 2 / 8 | ✓ |
| `prevRandao` | `P(T).prevRandao`, every interval | Always zero | Seed from an imported L1 block at or before `T`, applied from `T + 6` in the committed profile; update optional |
| Genesis RANDAO reference | `P(Tgenesis)`: the latest L1 block strictly before genesis; it must be finalized | None | At least one Sync interval before genesis; root `genesis.json` uses L1 block 0 |
| EIP-4788 and EL requests | Disabled; empty `requestsHash` enforced | ✓ | ✓ |
| Block grid and timestamps | Consensus rule from genesis | Operational only | ✓ (genesis checked only against the L1 reference; root `genesis.json` is off the Ethereum slot grid) |
| Fixed header fields | Enforced on import | Built correctly; import enforces a zero `parentBeaconBlockRoot` but allows the stock gas-limit drift | ✓ |
| L2 blob transactions | Rejected | ✓ | ✓ |
| EIP-7702 triggers | Permitted | Rejected at ingress only | Rejected or misclassified |
| Later hardforks | Adopted at mainnet timestamps | Rejected by code | Rejected by code |
| Ordinary genesis balances | None | 22 prefunded accounts | ✓ (production base) |
| Data availability | Blobs, empty `callData` | Calldata by default; blobs opt-in | ✓ |
| V0 payload | Appendix D grammar | ✓ (tests cover all seven vectors) | Writes version `0x01`; different count encoding; rejects Vectors 1 and 2 |
| Action profile | Inbound only, flat, terminal failure | Outbound and inbound; no failures | Outbound, nested, static, revert spans; non-terminal failures |
| One action per L1 transaction | Enforced | No | No |
| Blob-carrying triggers | Forbidden | Rejected at ingress only; no L1 guard | Rejected at ingress only; no L1 guard; the composer reserves blob capacity for them |
| `blockNumber` / `customData` | `2^64 - 1`; nine-field domain | `2^64 - 1` with two fields on posts that carry actions; `0` otherwise | `2^64 - 1` or an L1 block number; two fields |
| Wrapper, `lastSettlementBlock` | Required | Absent | Absent |
| Transient prefix counts | `1` / `0`, wrapper-enforced | `1 + outbound` / `0` | `1 + outbound` / `0` |
| `crossProofSystemInteractions` | Must be zero | Field does not exist | Field does not exist |
| Validator threshold | `N = floor(2M / 3) + 1` signatures | Manager threshold, not read for a single attester; no formula check | Manager threshold, not read without `EEZ_PROVERS`; no formula check |
| Parent and L1 context binding | Validators bind to canonical settlement | L1 parent and time on posts that carry actions; only the stateful backend checks the parent settlement against its L1-derived safe block | L1 parent and time, or a historical block hash; parent settlement left to the on-chain root check |
| `H[0]` | Sync block after its pure-L2 prefix | Sync block before any transaction | ✓ |
| Prefix bundles | Should be offered | Full bundle only | Full bundle only |
| Public-mempool fallback | Should not be used (7.4) | Sends the `postBatch` only | ✓ (none) |
| Validator transport | Encrypted and authenticated | Plaintext | ✓ mTLS; plaintext only on loopback |
| Follower input | Blobs via settlement wrapper | Calldata or blobs; reads wrapper-routed posts | Blobs; the outer transaction must decode as `postAndVerifyBatch` |
| Unsafe-block distribution | Gossip with producer signature | Gossip with an EIP-712 signed head, one signer | Polls one RPC |
| Bootstrap | From the finalized EEZ hash via `eth`, then `snap` or full execution (10.3) | ✓ From peers to the L1-finalized EEZ root, full execution | Full replay |
| Finalized view on reorg | Never retreats | Can retreat | Can retreat |

## A.2 EEZ Core Dependency

**Specification.** Appendix D requires one complete EEZ Core wire and digest version to be pinned.
Section 8.3 and Appendix D.1 require `crossProofSystemInteractions = bytes32(0)`. Sections 3.3,
9.5, and Appendix F rely on a terminal failed L1 lookup.

**Both implementations.**

- Neither pinned EEZ Core has a `crossProofSystemInteractions` field, so that requirement cannot be
  implemented. Both fold `customDataHashes` and a bound sender into the public input
  (`crates/eez-protocol/src/public_inputs.rs:34-49` in `eez-rollup0`, `:35-50` in `rollupX`;
  the function is identical).
- Both force `bindMsgSenderInPublicInput = false`. The specification does not mention this field.
- Neither pin has a failed-lookup object. Both use `ExecutionEntry.success` and read-only
  `StaticExecutionEntry` instead of `LookupCall`.
- Both pins scan forward and skip non-matching queue entries (`_findMatchingEntry`;
  `core@143d87e:src/EEZ.sol:930-946, 1273-1290`). Because each Rollup0 entry is chained by its
  `currentRoot` pin, this does not change the successful prefix, and `cursor = k - 1` still holds.

**Differences between the pins.** `84a5b52` is 20 commits after `143d87e`. The two pins have
identical contract sources: the later commits change only scripts, tests, documentation, the
trace decoder, CI, and Foundry read permissions, and no file under `src/` changes. The two
clients therefore use the same ABI and the same entry and public-input digests.

Both pins include the following changes made after `9735f53`. `855fe06` already has them:

- `StateUpdate{rollupId, currentState, newState, int256 etherDelta}` became
  `RollupUpdate{rollupId, int192 etherDelta, currentRoot, newRoot}`.
- `L2ExecutionPerformed` has an `etherBalance` field. `BatchPosted` and `RootUpdated` use their new
  forms.
- `EEZL2.executeIncomingCrossChainCall` takes `(ExecutionEntry[], StaticExecutionEntryL2[])`
  (selector `0xc3fb5f3d`). It has no `msg.value == value` check
  (`core@143d87e:src/L2/EEZL2.sol:296-316`).
- In the EEZ Core reference deployment, `EEZ`, the `Rollup` manager, and `EEZL2` are upgradeable
  proxies. `eez-rollup0` proxies only the manager. The reference manager accepts registration only
  from its owner.

In the protocol contracts, both pins differ from `855fe06` in one check: `EEZ` and `EEZL2` reject a
forwarded call that targets the manager itself (`EEZDestinationForbidden`). This check changes the
`EEZL2` bytecode, so a genesis built from `855fe06` does not match. The other changes under
`src/` are in `src/periphery/` and `src/TODO.md`.

`eez-rollup0`'s ABI mirror comments and test fixtures name its own pin, `143d87e`
(`crates/eez-protocol/src/abi.rs:283`). `rollupX`'s selector-lock comment still names `e84c2b6`
(`crates/eez-protocol/src/abi.rs:259`). Its rolling-hash fixtures name `6fcc90b`
(`crates/eez-protocol/tests/rolling_hash_vectors.rs:13`).

## A.3 Genesis, Addresses, and Hardforks

| Item | Specification | `eez-rollup0` | `rollupX` |
|---|---|---|---|
| Chain ID | Not yet fixed | `6290` | `696990` in `genesis.json`; the two running Chiado deployments use `699169` and `916969` |
| `EEZL2` | `0xee50…0000`, fixed bytecode | `0x4200…0007` (OP Stack namespace), immutable | `EEZProxy` at `0x4B27…402C`; ProxyAdmin owner in the root `genesis.json` is public Anvil key `0xf39F…2266`; the running Chiado deployments use other owners (`0x3ED3…f5E8` and `0x2eA2…1E52`) |
| `SYSTEM_ADDRESS` | `0xffff…fffe` (shared with EIP-2935) | ✓ | ✓ |
| `FEE_COLLECTOR` | Genesis parameter | ✓ `config.feeCollector` (`crates/eez-evm/src/lib.rs:39-47`); committed genesis uses Anvil key `0xf39F…2266`; base fees are burned if the field is absent | Required `config.rollupX.feeCollector`; committed genesis uses the `FeeVault` proxy at `0xeeee…0078`, a contract with an owner (`crates/eez-protocol/src/l2/derivation.rs:33-36`) |
| Ordinary balances | None | 20 Anvil keys, `0xdead…dead`, and one other | None in `genesis.json`; `genesis.dev.json` is funded |
| Extra predeploys | None | None ✓ | L1 history proxy at `0xeeee…0077` and `FeeVault` proxy at `0xeeee…0078`, with their implementations and ProxyAdmins; each ProxyAdmin owner in the root `genesis.json` is `0xf39F…2266`. The node validates only the L1 history proxy, its implementation, and its ProxyAdmin at genesis (`crates/eez-evm/src/profile.rs:135-150, 155-197`) |
| RANDAO reference | `P(Tgenesis)`: the latest L1 block strictly before genesis; it must be finalized | None; `mixHash = 0` | Authenticated reference at least one Sync interval before genesis (`crates/eez-protocol/src/l2/derivation.rs:98-109, 127-129`); the root `genesis.json` uses a placeholder (Ethereum block 0). Block 0 is treated as final without a finalized-head query and is checked against canonical block 0 (`crates/eez-node-common/src/lib.rs:202-208`, `crates/eez-l1/src/derivation.rs:85-94`). The running Chiado deployments use finalized Chiado references. |
| Initial EEZ commitment | Genesis block hash | ✓ (`scripts/deploy.sh:261-273`) | ✓ (`scripts/deploy.sh:382-404`) |
| Forks | Osaka at genesis; later forks at mainnet timestamps | Through Osaka at 0 in `genesis.json` and `scripts/deploy.sh`, not required by the node; `amsterdam_time` and `bogota_time` rejected (`crates/eez-primitives/src/lib.rs:21-28`) | Through Osaka at 0; `amsterdam_time` and `bogota_time` rejected (`crates/eez-evm/src/profile.rs:76-113`) |
| Rollup ID | Assigned at registration | Read from `EEZ_ROLLUP_ID`; `scripts/deploy.sh` requires `1` for a fresh registry | Read from `EEZ_ROLLUP_ID`; `scripts/deploy.sh` requires `1` for a fresh registry; the two running Chiado deployments use `2` and `4` |

Both clients reject `amsterdam_time` and `bogota_time`. Adopting a later fork therefore requires a
code change in both clients, not only a chain-specification entry.

`rollupX`'s upgradeable `EEZL2` contradicts Section 3.2: an ordinary L2 transaction from the proxy
owner can replace the implementation without a Rollup0 hardfork.

## A.4 Block Production and Headers

| Rule (Chapter 4) | `eez-rollup0` | `rollupX` |
|---|---|---|
| Sync positions at `n mod 6 = 0`; `timestamp = parent + 2` | Timing comes from environment variables (`crates/eez-timing/src/timing.rs:104-122`). Sync heights come from observed L1 heads. Import checks only that timestamps increase. | Enforced from genesis: (2 s, 6) for L1 chain 1 and (1 s, 5) for chain 10200 (`crates/eez-protocol/src/l2/derivation.rs:82-94, 150-166, 239-247`). |
| Genesis on the settlement slot grid | Depends on `scripts/deploy.sh` rewriting the timestamp. The committed `genesis.json` is off-grid. | Enforced relative to the L1 reference block timestamp (`crates/eez-protocol/src/l2/derivation.rs:98-109`). The root `genesis.json` passes this check, but its reference (Ethereum block 0) is not on the beacon slot grid, so its genesis is off the real Ethereum slot grid. |
| `prevRandao = P(T).prevRandao` for all six blocks after `T` | Always zero (`crates/eez-driver/src/block_builder.rs:88-92`, `crates/eez-deriver/src/deriver.rs:1095`). | `mix_hash` of the newest L1 block imported by the block's history transaction, at or before the Sync cutoff. The import runs at a fixed offset after each Sync position. A block without the import keeps the parent seed (`crates/eez-evm/src/lib.rs:265-290`, `crates/eez-protocol/src/l1_history.rs:425-438, 497-500`). |
| `parentBeaconBlockRoot = 0`, no EIP-4788 call | ✓ Block-level hooks are pinned to the Merge, and a non-zero root is rejected (`crates/eez-evm/src/block.rs:61-63, 159-171`). | ✓ Enforced (`crates/eez-protocol/src/l2.rs:44-48`); no EIP-4788 call (`crates/eez-evm/src/block.rs:215-250`). |
| No EL request processing; `requestsHash = sha256("")` | ✓ No request processing (Merge-pinned hooks). The empty hash relies on the stock header check. | ✓ Enforced (`crates/eez-protocol/src/l2.rs:49-51`). |
| Fixed `gasLimit` 30,000,000 and other fixed fields | Builder uses the right values. Import allows the stock ±1/1024 gas-limit drift. | ✓ Enforced on headers and Engine payloads (`crates/eez-protocol/src/l2.rs:31-64`, `crates/eez-evm/src/profile.rs:26-68`). |
| Beneficiary chosen per block and carried in the payload | ✓ Carried. Configurable via `EEZ_L2_FEE_RECIPIENT`; the default is the genesis `feeCollector`. | ✓ Configurable via `EEZ_L2_FEE_RECIPIENT`. |
| No L2 blob transactions | ✓ Pool, executor, builder, and composer. | ✓ Same, plus `blobGasUsed` and `excessBlobGas` enforced. |

`rollupX`'s seed rule does not depend on anchors, but it differs from Section 4. The source block
can be the Ethereum block at `T`, not only a block before `T`. The new seed first applies at a fixed
offset after `T` (`T + 6` with the committed `historyUpdateOffset = 2`), not at `T + 2`. The composer
can also select an older eligible block as the seed source, or skip the update. A block without the
update keeps the parent seed.

`rollupX` lets any other settlement chain pick its own whole-second schedule. `genesis.dev.json`
uses 1 s and 4 positions. The specification defines only Ethereum and Chiado.

Both drivers keep a local `Future` label for positions built ahead of time. In `rollupX` this is
scheduling metadata only. In `eez-rollup0`, the catch-up path can also label an on-grid Sync
position `Live`.

## A.5 Fee Market

**Specification.** Section 11.1 credits `baseFeePerGas * gasUsed` and any blob fee of every
ordinary transaction to `FEE_COLLECTOR`. Nothing is burned. EIP-1559 uses elasticity 2 and
denominator 50, with a genesis base fee of 1 gwei.

| Rule | `eez-rollup0` | `rollupX` |
|---|---|---|
| Base-fee routing | ✓ Credited to the genesis `feeCollector` (`crates/eez-evm/src/evm.rs:240-264`); burned if the field is absent | ✓ Credited to the genesis `feeCollector` (`crates/eez-evm/src/runtime.rs:42-66`) |
| EIP-1559 parameters | Stock 2 / 8 | ✓ 2 / 50 (`crates/eez-protocol/src/l2.rs:21`) |
| Genesis base fee | ✓ 1 gwei (reth default) | ✓ 1 gwei, enforced |

`eez-rollup0` uses the 2/8 parameters, so its base fee, and therefore its block headers, differ
from those of a conforming client from block 1 onward.

## A.6 Inbound Protocol Transactions

**Specification.** Section 3.3 and Appendix F define an unsigned type-`0x45` transaction with
payload `rlp([version, chainId, sourceHash, gasLimit, to, value, input])`, sent from
`SYSTEM_ADDRESS` to `EEZL2`. It has no nonce, no fee, and a `sourceHash` that binds the settlement
context and manifest index. A failed outer call invalidates the candidate. `EEZL2`'s balance must be
unchanged by each protocol transaction.

Both implementations replaced the signed development-key transaction described in Rollup0
Appendix E.3 with a native unsigned transaction (`docs/native-system-transactions.md` in
`eez-rollup0`). It differs from the specification as follows:

| Rule | `eez-rollup0` | `rollupX` |
|---|---|---|
| Envelope | Type `0x45`, `rlp([chainId, sourceHash, gasLimit, to, value, input])`; no `version` field (`crates/eez-primitives/src/lib.rs:35, 63-75`) | Same (`crates/eez-primitives/src/lib.rs:23, 63-74`) |
| `sourceHash` and origin binding | `keccak256(abi.encode("SOURCE_ENTRY_V1", rollup0ChainId, l1ParentHash, uint64 index))` (`crates/eez-protocol/src/native_source.rs:60-72`). It does not bind the settlement chain ID, L1 EEZ address, rollup ID, version, settlement timestamp, or call hash. The index also counts outbound `[load, user]` groups. | Same (`crates/eez-protocol/src/native_source.rs:59-71`) |
| Nonce | ✓ No nonce; the `SYSTEM_ADDRESS` nonce is not checked or incremented | ✓ Same |
| Gas limit | ✓ `min(remaining, 2^24)`, encoded and checked at its block position (`crates/eez-evm/src/block.rs:204-214`) | ✓ Same (`crates/eez-evm/src/block.rs:286-304`) |
| Fee | ✓ Zero gas price, no deduction | ✓ Same, plus the EVM rejects a non-empty access list, a nonce, or a gas price |
| Value credit | ✓ Mints exactly `value`; rolled back on failure | Mints the sum of every incoming call value in the table, including nested callbacks |
| Status-0 receipt | Block execution accepts it; the signer and composer reject it | Same |
| `EEZL2` balance neutrality | Not checked; `core@143d87e` treats `msg.value` as pooled funding | Same (`core@84a5b52`) |
| EIP-4788 call before execution | ✓ Skipped | ✓ Skipped |
| RPC object | No `version`; zero `nonce`, `gasPrice`, `v`, `r`, `s`, and `yParity` placeholders; `gas` = encoded `gasLimit` | Same |
| Pool and gossip | ✓ Type cannot enter the pool; the EVM also rejects an ordinary transaction whose sender is `SYSTEM_ADDRESS` | ✓ Same, plus rejected by the payload builder |

**`rollupX` balance clearing.** `rollupX` zeroes the balances of `EEZL2` and `SYSTEM_ADDRESS` after
each complete execution group and at block finalization (`crates/eez-evm/src/block.rs:321-328,
351-357, 384-388`). Rollup0 has no such rule. It changes the state root whenever either account
holds ether at those points, and it destroys L2 supply that is still backed on Ethereum,
contradicting the no-burn supply argument in Sections 5.5 and 11.1.

**Extra protocol-transaction kind.** Both clients also emit a `loadExecutionTable` system
transaction followed by a signed user transaction that consumes it. These `[load, user]` pairs
carry outbound Rollup0-to-Ethereum calls. Section 9.4 says Rollup0 V1 has no such path, and the
specification defines only `executeIncomingCrossChainCall`. In both clients the Sync block orders
all outbound pairs first, then inbound deliveries. `rollupX` also defines a second native type,
`0x46`. It imports L1 block hashes into a history predeploy at `0xeeee…0077` and is valid only as
the first transaction of a block (`crates/eez-primitives/src/history.rs:4-35`,
`crates/eez-evm/src/block.rs:265-271`).

**Entry shape.** `EEZL2` at both pins accepts several execution entries and static entries.
`executeIncomingCrossChainCall` runs only `entries[0]`; later entries stay in the table for
follow-up proxy calls. Both signers narrow this to one entry and no static entries
(`crates/eez-proof-signer/src/settlement/inbound.rs:82-91` in `eez-rollup0`, `:122-131` in
`rollupX`). `eez-rollup0` also requires a flat entry. `rollupX` allows nested
`expectedOutgoingCalls`, which are Ethereum-to-Rollup0-to-Ethereum callbacks beyond V1.

## A.7 Action Profile and Failed Actions

**Specification.** V1 candidates contain only Ethereum-to-Rollup0 actions. Each bracket has one
`Call`, with no `StaticCall`, `Snapshot`, `Revert`, or nested calls (Appendix D.4.1). A failed
action is an L1-only lookup that creates no L2 transaction, and it must be the final manifest
action. Each Ethereum trigger produces at most one action.

| Rule | `eez-rollup0` | `rollupX` |
|---|---|---|
| Directions | Anchor, outbound, inbound | Anchor, outbound, inbound effects and lookups |
| Nesting and static calls | Flat only | Nested and reentrant calls, top-level and recursive static calls, `Snapshot`/`Revert` regions (`crates/eez-proof-signer/SPEC.md:51-87`) |
| Failed actions | Not supported. The composer evicts reverting triggers and the protocol layer rejects `success = false`. | ✓ Lookup-only with no L2 transaction (`crates/eez-proof-signer/SPEC.md:67-72`, `crates/eez-protocol/src/entries/materialize.rs:125-138`) |
| Failure is terminal | n/a | Not required. A later success may follow a failure (`crates/eez-proof-signer/src/settlement/effect_binding.rs:371-387`). |
| Revert spans in inbound tables | n/a | Allowed; inner effects can roll back inside a committed delivery |
| One action per L1 transaction | Not enforced; one trigger can yield several inbound deliveries | Same; several outbound calls per transaction are also allowed |
| L1 per-transaction consumption guard | Absent from `core@143d87e` | Absent from `core@84a5b52` |
| Blob-carrying triggers | Rejected only by the cross-chain front (`crates/eez-node/src/ingress.rs:184-195`); no L1 guard | Rejected by the cross-chain front whenever the front keeps the transaction instead of forwarding it (`crates/eez-node/src/ingress.rs:96, 218-228`). A blob transaction that the trace classifies as ordinary is forwarded to the L1 mempool (`crates/eez-node/src/ingress.rs:935-944`). The composer still reserves blob capacity for blob-carrying L1 transactions in a bundle (`crates/eez-blob-codec/src/limits.rs:35-56`). No L1 guard. |
| EIP-7702 triggers | Rejected by the cross-chain front (`crates/eez-node/src/ingress.rs:184-195`) | The allowlist applies only when the front keeps the transaction (see the row above). The trace omits the authorization list, so a trigger that reaches a proxy only through code delegated by its own authorization list is likely forwarded to the L1 mempool. |
| `Call.gas` | Composer produces only zero. The blob decoder accepts any value; the protocol layer and the signer reject a non-zero value (`crates/eez-protocol/src/entries/mod.rs:760-764`) | Decoder rejects any non-zero value (`crates/eez-protocol/src/blob_semantics.rs:321-323`) |

## A.8 Data Availability and Wire Formats

**Carrier.** By default, `eez-rollup0` publishes the EEZ stream in `postAndVerifyBatch` calldata,
without a `CloseBlobStream` marker (`crates/eez-l1/src/config.rs:198-210`). EEZ Core accepts
this zero-blob stream, but Section 7.3 requires blobs and empty `callData`. With
`EEZ_SETTLEMENT_PROFILE=blob`, `eez-rollup0` sends a type-3 transaction with
`blobIndices = [0..m)`, empty `callData`, and a closed stream
(`crates/eez-composer/src/composer/post_batch.rs:352-370`). `rollupX` conforms: it sends a type-3
transaction with `blobIndices = [0..m)`, empty `callData`, and a `ChainOperation`, brackets, and
`CloseBlobStream` stream. Its field-element packing matches EEZ Core's `BlobPacking.sol` and c-kzg.
`eez-rollup0` uses the same packing. Both clients reject non-zero padding after the close marker.
The EEZ Core format text says that padding must be zeroed and that readers skip it. EEZ Core's
reference decoder (`script/blob/BlobCodec.sol`) also rejects non-zero padding.

**V0 payload.** `eez-rollup0` implements Appendix D.4.2 and D.4.3 exactly, and has tests for all
seven specification vectors (`crates/eez-payload-codec/src/lib.rs:793-908`). `rollupX` replaces the
`uvarint32` count column with run tokens (`crates/eez-payload-codec/src/v0/counts.rs`):

| Bytes | Meaning |
|---|---|
| `00` | One empty block |
| `01`–`7f` | 1–127 transactions |
| `80`–`bf` + 1 byte | 128–16,383 transactions |
| `c0`–`fe` | 2–64 empty blocks |
| `ff` + `uvarint` | 65 or more empty blocks |

`rollupX` rejects two adjacent empty tokens, so it rejects specification Vectors 1 and 2. It caps
each block at 16,383 transactions and drops the `block_count <= remaining` pre-check. Its
documentation describes this as a deliberate amendment (`docs/proposals/two-byte-da-v0.md`).
`eez-rollup0` uses payload version `0x00`. `rollupX` writes version `0x01` and accepts `0x00`
and `0x01` (`crates/eez-payload-codec/src/v0.rs:22-44`,
`crates/eez-driver/src/derivation/encoding.rs:89`). Appendix D.4.2 defines only `0x00`.
`eez-rollup0` cannot decode `rollupX`'s `0x01` payloads. `rollupX` rejects an `eez-rollup0` payload
that has two adjacent empty blocks. It misreads the count column of a block with 128 or more
transactions, so it cannot decode that payload correctly.

Both clients conform on `uvarint32` canonicality, maximal beneficiary and `extraData` runs, the
`T <= remaining / 2` check, exact body consumption, no compression, and the EEZ message field
encodings.

**Bracket profile.**

- `eez-rollup0` rejects non-empty `tx_data`
  (`crates/eez-payload-codec/src/container.rs:250-254`). It emits outbound brackets.
- `rollupX` admits the full EEZ grammar inside the frame. For Rollup0-origin actions,
  `Initiate.tx_data` holds the signed L2 user transaction, which is published nowhere else. For
  Ethereum-origin brackets it writes empty `tx_data`, and its signer rejects non-empty `tx_data`.
  Its decoder and follower do not check this field.
- Neither enforces "no bracket after `ReturnFail`".
- `eez-rollup0`'s deriver skips a payload whose `ChainOperation` names another chain instead of
  rejecting it.

**Other wire formats.**

- Neither client implements the Appendix D.6 unsafe-block announcement or its domain tag.
  `eez-rollup0` signs an EIP-712 `SignedHead` under the domain name `EEZ Sequencer` instead
  (`crates/eez-seq-sig/src/head.rs:4-33`).
- Both use a type-`0x45` envelope without the `version` field, as described in
  [A.6](#a6-inbound-protocol-transactions), instead of the Appendix D.5 envelope.

## A.9 Composer, Validation, and Settlement

**Settlement contracts.** Neither repository contains a Rollup0 manager, settlement wrapper,
candidate domain, transaction-scoped manager authorization, or `lastSettlementBlock` gate. Both
deploy the reference `Rollup.sol` from their EEZ Core pin. `eez-rollup0` calls
`postAndVerifyBatch` directly. `rollupX` does so by default, but can also post through an
optional forwarding contract (`EEZ_L1_POSTBATCH_TARGET`). The repository's fixture forwards the
batch and then checks the roots of the last immediate entry. The client checks only that the target
forwards to the registry. The forwarder is not a Rollup0 settlement wrapper. Both followers work
around several batches in one Ethereum block off-chain. Neither treats `BatchPosted` alone as
anchor acceptance, which matches Section 8.4.

| Rule | `eez-rollup0` | `rollupX` |
|---|---|---|
| `blockNumber` | `2^64 - 1` on posts that carry actions; `0` on anchor-only and historical posts, so those signatures commit no slot | `2^64 - 1`; the observed Ethereum head `B` for catch-up posts without actions |
| `customData` | `abi.encode(timestamp, parentHash)` on posts that carry actions, empty otherwise; no tag, chain IDs, or addresses | `abi.encode(timestamp, parentHash)`, or `abi.encode(0, blockhash(B))` for catch-up; no tag, chain IDs, or addresses |
| Transient prefix counts | `immediateEntryCount = 1 + outbound`; checked only by the signer and not in the digest | Same |
| Validators | Proofs from `threshold` distinct proof systems, read from the manager; a single configured attester skips the read; no `floor(2M / 3) + 1` check; the deploy script sets threshold 1 | Same, but the read is skipped only when `EEZ_PROVERS` is unset |
| Manager ownership | Deployer EOA; the manager is an upgradeable proxy, `EEZ` is not | Deployer EOA; `EEZ` and manager are upgradeable proxies |
| Parent binding | Posts that carry actions bind the Ethereum parent hash and timestamp. The validation backends are in the `provers` submodule. Per the signer specification (`crates/eez-proof-signer/SPEC.md:58-64`), the stateless backend does not bind the parent settlement. The stateful backend requires the session anchor to be its follower's L1-derived safe block. | The signer has no Ethereum provider. Live posts bind the Ethereum parent hash and timestamp; catch-up posts bind `blockhash(B)` only. For the parent settlement, the signer relies on EEZ's on-chain root checks |
| `H[0]` | Terminal block before any transaction. A Sync block that carries actions holds only protocol transactions and their outbound user transactions, so it has no pure-L2 prefix (`crates/eez-composer/src/composer/compose.rs:1009-1057`) | ✓ Includes the pure-L2 prefix |
| Intermediate `H[k]` | ✓ Checked through state checkpoints | ✓ Same |
| Trigger simulation | Not in the proof request | Not in the proof request |
| Prefix bundles | Full bundle only | Full bundle only |
| Public-mempool fallback | Sends only the `postBatch` through `send_raw_transaction`; triggers are not sent (`crates/eez-l1/src/submitter.rs:366-436`) | ✓ No fallback; fans out to several relays |
| Historical catch-up | Ends only at empty Sync blocks and is not bound to a slot | Bound to the observed Ethereum head `B`, not to the slot; the bundle still targets the child of `B` |
| Anchoring policy | ✓ Anchors on every head, one bundle in flight | ✓ Configurable; meets the 15-minute target only if configured to |
| Validator transport | No TLS or caller authentication | ✓ mTLS with a client allowlist for remote listeners; plaintext only on loopback |
| Dedicated validator key | Only checked against `SYSTEM_ADDRESS` | Same |
| Mock verifier | ✓ Test-only | ✓ Test-only |

Both clients ship a local `ECDSAProofSystem.sol` with the same verification logic, which conforms
to Appendix D.1.

An in-place upgrade of either client's proxied manager keeps its address. The Appendix D.2
candidate domain binds the manager by address, so it cannot detect such an upgrade. The `rollupX`
`EEZ` upgrade owner is a trust holder that Section 12.1 does not list.

## A.10 Derivation and Following

| Rule (Chapter 10) | `eez-rollup0` | `rollupX` |
|---|---|---|
| Data source | Calldata or blobs, whichever the post carries. Blob posts read beacon `blobs/{slot}` with a `blob_sidecars` fallback and recompute versioned hashes (`crates/eez-deriver/src/deriver.rs:1199-1211`, `crates/eez-l1/src/blob_source.rs:89-123`). Calldata is the default carrier (`crates/eez-l1/src/config.rs:198-210`). | ✓ Beacon `blobs/{slot}` with a `blob_sidecars` fallback; recomputes KZG commitments and versioned hashes |
| Only applicable candidates are derived | ✓ Settlement is checked before decoding | Skips a post whose `BatchPosted` does not list Rollup0 (`crates/eez-l1/src/scan.rs:585-591`). Fetches and decodes blobs for every other post, including one that applied no Rollup0 entry. Pruned sidecars stall the follower (`crates/eez-l1/src/blob_source.rs:228-240, 366-373`). |
| Wrapper-routed settlement | Traces the block and reads each committed `postAndVerifyBatch` call, so a wrapper call is accepted (`crates/eez-l1/src/scan/mod.rs:175-226`). Without a trace endpoint the node stops. | Decodes the transaction input as a `postAndVerifyBatch` call (`crates/eez-l1/src/scan.rs:592-593`). A forwarder that keeps that selector and calldata works; any other wrapper call is a hard error. |
| Deriving `k` | Reads `ExecutionConsumed`, `L2ExecutionPerformed`, and `EntryExecuted` in log order and maps each to its posted entry (`crates/eez-l1/src/scan/model.rs:634-700`). Replay checks the start root and the final root. | Ignores `ExecutionConsumed`; matches `newRoot` values against the claimed chain by position |
| Per-action cursor, call hash, and `H[k]` checks | Partly. Each consumption must restate its entry's call hash and roots, and queue slots must move forward. There is no exact `cursor = k - 1` check and no per-action `H[k]` check against replay. | No |
| Irreconcilable data | A replay that does not match L1 retries forever without halting. Missing blobs at a finalized slot stop the node (`crates/eez-deriver/src/error.rs:68-78`). | Logs `settlement_unmatched`, skips the batch, and retries; no halt |
| Finalized view on reorg | Clamped down to the new cursor; halts if the reorg goes below the boot seed (`crates/eez-l1/src/l1_canonical_head.rs:191-213`) | Same clamp; rejects a reorg that crosses the genesis L1 reference |
| Reorg depth | Halts beyond a local 62-block limit | Same |
| Several settlements in one L1 block | Accepted. A later batch can append to the Sync block that an earlier batch in the same L1 block settled. Safe moves only after the last batch in that L1 block (`crates/eez-deriver/src/deriver.rs:1537-1550`). | Accepted; anchor-only batches dropped in favor of richer siblings |
| Anchor endpoint | Any block in range whose hash matches | Same |
| L1 evidence | Logs from RPC, not checked against `receiptsRoot` | Same; recomputes header hashes for the seed source |
| Live versus catch-up classification | By `blockNumber` only. A `2^64 - 1` post is live and binds its L1 parent and timestamp; only a live post can carry actions (`crates/eez-l1/src/scan/mod.rs:229-266`, `crates/eez-deriver/src/deriver.rs:2029-2036`). No schedule check. | ✓ Mode from `blockNumber`, then checked against the schedule; catch-up candidates cannot carry actions |
| Bootstrap | By default, syncs from peers to the L1-finalized EEZ root, then derives from L1 (`crates/eez-node-common/src/boot.rs:33-41, 247-255`). `EEZ_SYNC_L1_ONLY` replays from the deployment block or a local checkpoint. | Replays from the deployment block or a local checkpoint. Because blobs are mandatory, a new follower cannot sync history older than the beacon blob retention window (about 18 days). |

Both clients conform on these points: they accept a batch only after observing `L2ExecutionPerformed`
for Rollup0, check that the first block extends the settled commitment, compare the replayed
endpoint hash, and advance safe only after replay.

## A.11 Ingress and Block Distribution

**Unsafe blocks.** The two clients differ. `eez-rollup0` gossips signed heads on the libp2p
topic `/eez/<chainId>/<rollupId>/heads/0` (`crates/eez-p2p/src/overlay.rs:85-87`). Each envelope
holds an EIP-712 `SignedHead` with the domain name `EEZ Sequencer`, its signature, and the block
(`crates/eez-seq-sig/src/head.rs:4-32`, `crates/eez-seq-sig/src/envelope.rs:12-16`). The follower
accepts heads only from the address in `EEZ_SEQUENCER_ADDRESS` and fetches missing ancestors from
peers (`crates/eez-follower/src/lib.rs:52-56, 111-117`, `crates/eez-seq-sig/src/envelope.rs:92-96`,
`crates/eez-follower/src/unsafe_head.rs:130`). This is not the Appendix D.6 announcement envelope.
Without `EEZ_P2P_LISTEN` and that address there is no unsafe view.

`rollupX` polls. With `EEZ_SEQUENCER_RPC` set, the follower polls one RPC once per block time,
trusts the reported hash, and fetches bodies through reth's normal sync
(`crates/eez-follower/src/unsafe_head.rs:94-156`). There is no gossip topic, no announcement
envelope, and no producer signature. Without that variable there is no unsafe view.

**Transaction ingress.** Both clients run private cross-chain fronts for Ethereum-originated and
Rollup0-originated synchronous transactions, so the outbound execution deferred to Rollup0.x is
already implemented. Pure-L2 transactions use reth's pool and devp2p gossip, as specified. Neither
rejects a pure-L2 transaction that reaches a proxy; such a transaction reverts at execution, which
the specification allows.

- `eez-rollup0` does not classify transactions. The endpoint chooses the direction, and a
  misdirected pure transaction is held and later evicted.
- `rollupX` classifies with a read-only trace, forwards ordinary transactions to the source chain's
  mempool, and fails closed when tracing is unavailable. It adds `eez_getCrossChainQueueStatus`,
  `eez_getCrossChainTransaction`, and L1-L2 correlation RPCs.

**Roles.** Both clients still call the block-production loop the sequencer and use the composer for
Sync-block contents and settlement. Implementers should follow the protocol roles in Section 2.1.

## A.12 Differences Between the Two Implementations

The two clients cannot interoperate. A chain produced by one cannot be derived or validated by
the other, for these reasons:

1. **`EEZL2`.** The address and upgradeability differ.
2. **DA carrier and payload.** Calldata by default versus blobs only, and different V0 count
   encodings. `rollupX` also writes payload version byte `0x01`.
3. **State transition.** `rollupX` executes a type-`0x46` L1 history transaction and has extra
   history and `FeeVault` predeploys. It zeroes the `EEZL2` and `SYSTEM_ADDRESS` balances at the end
   of each execution group and of each block, applies 2/50 fees, takes `prevRandao` from imported
   Ethereum headers, and uses a different inbound value credit.
4. **Settlement context.** `eez-rollup0` uses `2^64 - 1` for posts that carry actions and `0`
   for others. `rollupX` uses `2^64 - 1` or a concrete Ethereum block number.
5. **Action profile.** `rollupX` accepts nested, static, revert-span, failed-lookup, and
   L2-origin `tx_data` actions that `eez-rollup0` rejects.

Their unsafe-block distribution also differs (A.11).

They share the EEZ Core contract sources (`143d87e` and `84a5b52` are identical in `src/`), the
type-`0x45` envelope, `SYSTEM_ADDRESS`, the verification logic of their local
`contracts/src/ECDSAProofSystem.sol`, the absence of a wrapper, a base-fee collector set in
genesis (optional in `eez-rollup0`, required in `rollupX`), and the M-of-N validator path.

## A.13 Findings That Affect the Specification Text

The comparison also found places where the specification itself may need revision. They are listed
here, not changed in the normative chapters.

- **Skipped anchors.** Section 8.4, Section 12.1, and Rollup0 Appendix E.4 say that EEZ catches a
  stale immediate anchor, continues, and can still replace the action queues. Both pins revert the
  whole `postAndVerifyBatch` when every leading immediate entry fails (`AllImmediateL2TxsFailed`,
  `core@143d87e:src/EEZ.sol:436`). Both pins also reject an `immediateEntryCount` that leaves the
  leading entry in the queue (`ImmediateCountStrandsLeadingL2Tx`). For a V1 anchor-only leading run,
  a stale sibling therefore reverts and replaces no queue. The wrapper is still needed for the
  unsigned counts, V1 shape, blob binding, domain, and one-settlement-per-block rule.
- **EEZ protocol chapters.** The bundled [EEZ specification](../eez-protocol-spec/index.md) still
  describes `getTimestampAndBlockHash`, `crossProofSystemInteractions`, `LookupCall`, and
  `transientExecutionEntryCount`/`transientLookupCallCount`. Neither pinned EEZ Core has these.
- **Sequential consumption.** EEZ Core scans forward and skips non-matching entries. Rollup0's
  result is unchanged because entries are root-chained, but the bundled EEZ specification
  (Section 3.3 and invariant H.3) says the cursor advances only on a match and that there is no
  search.
- **Blob padding.** The EEZ Core format text says readers skip the padding after `CloseBlobStream`,
  but its reference decoder rejects non-zero padding. Both clients reject it. This affects consensus,
  so Rollup0 should pin one rule.
- **`bindMsgSenderInPublicInput`.** The specification does not pin this field. It should be
  `false` for permissionless relay, or `true` with the wrapper as the bound sender.

## A.14 Status of Rollup0 Appendix E

[Rollup0 Appendix E](../rollup0-spec/E-implementation-divergences.md) was checked against
`eez-rollup0` commit `a4b9b2f1`. Several of its statements no longer hold:

| Appendix E statement | `eez-rollup0` now | `rollupX` now |
|---|---|---|
| E.1: genesis EVM state root registered; state roots used in EEZ | Block hashes registered and compared | Same |
| E.1: follower uses development constants for beneficiary and `extraData` | Taken from the payload; `prevRandao` still zero | Taken from the payload; seed rule differs (A.4) |
| E.1: payload in calldata | Still true by default, but now a V0 span inside an EEZ stream; blobs are optional | Blobs |
| E.1: one configured remote proof signer | M-of-N quorum from the manager threshold; a single configured attester skips the threshold read; no `floor(2M / 3) + 1` check | M-of-N quorum from the manager threshold when `EEZ_PROVERS` is set; without `EEZ_PROVERS`, no threshold is read; no `floor(2M / 3) + 1` check |
| E.1: no encrypted transport or caller authentication | Still true | mTLS with a client allowlist; plaintext only on loopback |
| E.1, E.4: validator does not check every terminal variant | Every `H[k]` checked through checkpoints | Same |
| E.2: unsafe view by polling one endpoint | Signed-head gossip from one configured signer (A.11) | Still true |
| E.2: no bootstrap from a finalized EEZ block hash | Syncs from peers to the L1-finalized EEZ root by default (A.10) | Still true |
| E.3: signed legacy transaction from a development key, 1 gwei fee, no value credit | Unsigned type `0x45`, zero fee, exact value credit | Unsigned type `0x45`, zero fee; credits the sum of every incoming call value in the table (A.6) |
| E.3: no `sourceHash` or type-`0x45` envelope | Type `0x45` with `sourceHash`; no `version` field, and `sourceHash` does not follow Appendix F | Same |
| E.3: fixed 2,000,000 gas | `min(remaining, 16,777,216)` | Same |
| E.3: EIP-4788 call and Prague requests | Disabled | Disabled |
| E.3: no L2 blob ban | Ban enforced | Ban enforced |
| E.3: ABI pinned to `6fcc90b6` | Pinned to `143d87e` | Gitlink pinned to `84a5b52`; selector-lock comment still names `e84c2b6` (A.2) |
| E.3, E.4: only successful inbound actions | Still true | Failed lookups supported, not terminal (A.7) |
| E.4: scanner matches the root chain by position | Uses `ExecutionConsumed` queue slots | Still true |
| E.4: EEZ silently skips a failing immediate anchor | Partly stale (A.13) | Partly stale (A.13) |
| E.4: public-mempool fallback | Narrowed: only the settlement transaction is sent | Removed |
| E.5: `blockNumber = 0` | `2^64 - 1` with two-field `customData` for posts that carry actions; `0` for others | `2^64 - 1` with two-field `customData`, or a concrete Ethereum block number |
| E.5: validator does not bind the first parent to canonical settlement | Partly: posts that carry actions bind the Ethereum parent hash and timestamp. The stateless backend does not bind the parent settlement; the stateful backend checks it against its L1-derived safe block | Partly: binds the Ethereum parent hash and timestamp, or a historical block hash; the parent settlement is left to EEZ's on-chain root check |
| E.5: `prevRandao` zero | Still true | `mix_hash` of the newest L1 block imported by the latest history transaction; blocks without one keep the parent seed (A.4) |
| E.6: 2/8 fee parameters | Still true | 2/50 |
| E.6: base fee burned | Credited to the genesis `feeCollector`; burned if the field is absent | Credited to the required genesis `feeCollector` |

Other Appendix E statements still hold for `eez-rollup0`. For `rollupX`, Sections A.4 to A.11 give
the current status.

---

*This is the final appendix of the Implementations chapter.*
