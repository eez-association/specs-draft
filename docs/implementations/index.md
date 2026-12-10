# Implementations

This chapter is informative. It records how known client implementations relate to the
specifications on this site. It does not define protocol behavior. Where an implementation differs
from a specification, the specification takes precedence, and an independent implementation must
not copy the difference.

## Known Implementations

| Implementation | Checked commit | Pinned EEZ Core | Settlement networks | Scope |
|---|---|---|---|---|
| `eez-rollup0` | `ca459e6b` (2026-12-08) | `143d87e` (2026-10-13) | Chiado, Kurtosis devnet | Development client for Rollup0 |
| `rollupX` | `8ca0bf23` (2026-12-09) | `84a5b52` (2026-10-21) | Ethereum, Chiado, Kurtosis devnet | Later fork of `eez-rollup0` with native blob DA and a wider action profile |

Both clients are Rust programs built on reth. Each contains a sequencer (block-production loop),
a composer (Sync-block contents and settlement), a remote proof signer, a deriver, and a follower.
`rollupX` began as a fork of `eez-rollup0` and still shares much of its structure. Their EEZ Core
pins have identical contract sources, but the two use different Rollup0 payload encodings and state
transition rules. They cannot validate or derive each other's chains.

Neither implementation is a conforming Rollup0 client yet. The largest gaps common to both are the
inbound protocol-transaction envelope and `sourceHash`, the settlement wrapper and candidate
domain, the validator threshold, and the unsafe-block announcement. `rollupX` is closer to the
specification in block production, headers, fees, and data availability. However, it adds
consensus rules and actions that Rollup0 does not have.

## Appendices

- [Appendix A: Rollup0 Specification Differences](A-rollup0-differences.md) lists every material
  difference found between each implementation and the
  [Rollup0 specification](../rollup0-spec/index.md), and the differences between the two
  implementations.
