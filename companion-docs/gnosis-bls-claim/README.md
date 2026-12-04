# Gnosis BLS claim contract

At the Gnosis Chain EEZ fork every validator is exited. A validator with `0x01` or `0x02`
withdrawal credentials is paid to the address in its credentials. A validator with `0x00` (BLS)
credentials has no address, so its balance is paid to this contract and recorded here.

The owner releases the balance with the message the beacon chain would have accepted to set a
withdrawal address: a `BLSToExecutionChange` signed with the BLS withdrawal key. Anyone may submit
it. The funds go to the address the owner signed for, never to the submitter.

The contract is written in EVM assembly for the [geas](https://github.com/fjl/geas) assembler.

| File | Content |
|---|---|
| `claim.eas` | Runtime code. |
| `ctor.eas` | Deployment code: returns the runtime, sets no storage. |

**Status:** draft, not audited. The address of the contract and the rule that makes the fork call
its system entry are not specified yet.

## Calls

The contract has no ABI function selectors. It has two entries, selected by the caller. Every
field is a big-endian 32-byte word unless stated otherwise. Both entries reject native value,
return no data, and revert with empty data on any failure.

### System entry

Used when the caller is the system address `0xfffffffffffffffffffffffffffffffffffffffe`. The
calldata is a list of 96-byte records:

| Offset | Size | Field |
|---|---|---|
| 0 | 32 | Validator index |
| 32 | 32 | Withdrawal credentials: `0x00 ‖ sha256(compressed pubkey)[1:]` |
| 64 | 32 | Amount, in base units of the token |

For each record the credentials are stored, replacing any earlier value, and the amount is added
to the amount already owed for that index.

- Empty calldata succeeds and does nothing.
- Calldata whose length is not a multiple of 96 reverts.
- The fields are not validated. The validator index must be below 2^64.

### Claim entry

Used for any other caller. The calldata is exactly 448 bytes:

| Offset | Size | Field |
|---|---|---|
| 0 | 32 | Validator index, below 2^64 |
| 32 | 32 | Recipient address (`to_execution_address`), upper 12 bytes zero |
| 64 | 128 | BLS withdrawal public key: G1 point, `x ‖ y` |
| 192 | 256 | Signature: G2 point, `x.c0 ‖ x.c1 ‖ y.c0 ‖ y.c1` |

Points use the [EIP-2537](https://eips.ethereum.org/EIPS/eip-2537) encoding: uncompressed, each
coordinate a 64-byte big-endian field element.

The call succeeds only if all of the following hold:

1. An amount is owed for the validator index.
2. The public key is not the point at infinity, and `0x00 ‖ sha256(compressed pubkey)[1:]` equals
   the recorded credentials.
3. The signature verifies for `BLSToExecutionChange(validator_index, pubkey, recipient)` under the
   domain below. The public key and the signature must be on their curve and in the correct
   subgroup.
4. The token transfer succeeds.

On success the contract:

- clears the record;
- calls `transfer(recipient, amount)` on the token, accepting either no return data or a 32-byte
  `true`;
- logs `Claim(uint64 indexed validatorIndex, address indexed recipient, uint256 amount)`.

A failed claim changes nothing and can be retried, for example once the contract holds enough
tokens. A failed claim can consume nearly all the gas supplied, because a failing precompile call
does. A valid claim used about 230,000 gas in tests.

### Signed message

The message is the Capella `BLSToExecutionChange` container, signed as on the beacon chain:

- `domain = compute_domain(DOMAIN_BLS_TO_EXECUTION_CHANGE, GENESIS_FORK_VERSION, genesis_validators_root)`,
  with `DOMAIN_BLS_TO_EXECUTION_CHANGE = 0x0A000000`;
- `signing_root = hash_tree_root(SigningData(hash_tree_root(change), domain))`;
- BLS signature with the ciphersuite `BLS_SIG_BLS12381G2_XMD:SHA-256_SSWU_RO_POP_`.

Staking tools already produce it. The output of
`ethstaker-deposit-cli generate-bls-to-execution-change --chain gnosis` was accepted by the
contract after conversion.

The tools output a 48-byte compressed public key and a 96-byte compressed signature. The contract
takes uncompressed points, because the EVM has no decompression precompile. The submitter must
decompress both. In the compressed signature the `x` coordinate is stored as `c1 ‖ c0`; the
contract takes `c0 ‖ c1`.

A signature names one validator index and one recipient. It cannot be used for another index, and
it cannot redirect the funds. If the system entry credits the same index again after a claim, the
same signature can be submitted again and pays the same recipient.

### Storage

| Slot | Content |
|---|---|
| `2 × index` | Withdrawal credentials |
| `2 × index + 1` | Amount still owed; zero when there is no record or it was claimed |

### Funding

The contract only moves tokens it already holds. The system entry records what is owed; it does
not move tokens. Funding the contract is a separate, permissionless step that the fork rules must
define.

There is no recovery path. If the owner has lost the withdrawal key, the balance stays in the
contract.

## Parameters

The parameters are constants at the top of `claim.eas`. They are set for Gnosis Chain mainnet.

| Constant | Value | Meaning |
|---|---|---|
| `SYSTEM_ADDR` | `0xfffffffffffffffffffffffffffffffffffffffe` | Caller of the system entry |
| `TOKEN` | `0x9C58BAcC331c9aa871AFD802DB6379a98e80CEdb` | GNO on Gnosis Chain |
| `DOMAIN` | `0x0a000000bc9a6864061a36279ebe161b8b7a57068b17d09da25617d87cbfd3cf` | Signing domain of the Gnosis Beacon Chain |

`DOMAIN` is derived from the genesis fork version `0x00000064` and the genesis validators root
`0xf5dcb5564e829aab27264b9becd5dfaa017085611224cb3036f573368dbb9d47`. Another network, such as
Chiado, needs its own `TOKEN` and `DOMAIN`.

The contract needs the Prague EVM: it uses the BLS12-381 precompiles of EIP-2537, `MCOPY` and
`PUSH0`.

## Build

Install geas (needs Go):

```sh
go install github.com/fjl/geas/cmd/geas@v0.3.3
```

Assemble, from this directory:

```sh
geas -a claim.eas > claim.hex   # runtime code
geas -a ctor.eas > ctor.hex     # deployment code, embeds claim.eas
```

Each file holds the bytecode as hex, without a `0x` prefix. With geas v0.3.3 the result is:

| Output | Size | keccak256 |
|---|---|---|
| `claim.hex` | 1220 bytes | `0x0e2bdaa6c62f6ac595ee848631362299abc99cc2885df282ea588eed395ad46a` |
| `ctor.hex` | 1230 bytes | `0x7cbb219b8ebbc25f6595ee3ced7297f9fc45e7d656660b2b5a12b8ea81353f06` |

To check a build with Foundry:

```sh
cast keccak "0x$(cat claim.hex)"
```
