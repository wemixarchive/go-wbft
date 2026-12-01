# Croissant Hard Fork

Croissant brings the EVM-level part of Ethereum's Shanghai upgrade to WEMIX.
go-wemix runs it before the chain switches to WBFT, and go-wbft must produce the
same results when it imports those blocks. This document describes what
changes at the fork block, how the fork is ordered with Dalgona, and where
go-wbft differs from go-ethereum.

Fork names are desserts in alphabetical order of activation: Applepie,
Brioche, Croissant, Dalgona. The WBFT consensus switch was planned as
Croissant. It now comes after this fork and is called Dalgona.

## Scope

Ethereum's Shanghai bundles five EIPs. Croissant adopts the three that change
EVM execution and leaves out the two that do not apply to WEMIX.

| EIP | Title | Status |
|-----|-------|--------|
| [EIP-3855](https://eips.ethereum.org/EIPS/eip-3855) | PUSH0 instruction | Adopted |
| [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860) | Limit and meter initcode | Adopted |
| [EIP-3651](https://eips.ethereum.org/EIPS/eip-3651) | Warm COINBASE | Adopted |
| [EIP-4895](https://eips.ethereum.org/EIPS/eip-4895) | Beacon chain push withdrawals | Not adopted |
| [EIP-6049](https://eips.ethereum.org/EIPS/eip-6049) | Deprecate SELFDESTRUCT | No change needed |

Why only part of Shanghai:

- **EIP-4895** pushes withdrawals from the beacon chain into the execution
  layer. WEMIX has no beacon chain, so there is nothing to withdraw.
- **EIP-6049** only announces that SELFDESTRUCT will change later. It does not
  change any behaviour.
- The three adopted EIPs are what Solidity 0.8.20 and later target by default
  (`evmVersion: shanghai`).

## Activation

Croissant is gated by block number, like the other WEMIX forks. Ethereum
activates Shanghai by timestamp instead.

The fork block is `ChainConfig.CroissantBlock`, `croissantBlock` in a genesis
`config`:

- `nil` (absent): the fork never activates.
- `0`: the chain starts on Croissant.
- `N`: blocks `N` and later run the Croissant rules.

| Network | `croissantBlock` | Expected time (KST) |
|---------|------------------|---------------------|
| Mainnet | 134,004,000 | 2027-01-18 11:00:42 |
| Testnet | 138,903,600 | 2026-12-11 11:00:13 |

The expected times assume one block per second. go-wemix sets the same
Croissant blocks, because go-wbft re-executes the blocks go-wemix produced.
`dalgonaBlock` keeps the placeholder `1,000,000,000`: go-wbft selects the WEMIX
consensus engine only when Dalgona is configured, so it cannot be unset. go-wemix
leaves Dalgona unset.

### Order with Dalgona

Croissant and Dalgona are required forks in go-wbft. `CheckConfigForkOrder`
lists both without `optional`, so a config is rejected when:

- `dalgonaBlock` is set and `croissantBlock` is not;
- `croissantBlock` is later than `dalgonaBlock`;
- a later fork (`mergeNetsplitBlock`, `shanghaiTime`, `cancunTime`, ...) is set
  while either of them is unset.

Croissant may be at the same block as Dalgona, as in the genesis generator and
the dev and WBFT test configs. `IsCroissant` reads only `croissantBlock`; the
order check is what keeps Croissant active from the Dalgona block on.

The Ethereum network configs (`--goerli`, `--sepolia`, `--holesky` and the
Ethereum mainnet config) set Shanghai without Croissant and Dalgona, so a node
started with them stops at genesis setup with `unsupported fork ordering`.

A private network whose genesis sets `dalgonaBlock` without `croissantBlock`
no longer starts with this version. Once the chain is past Dalgona, adding
`croissantBlock` (which must be at or before `dalgonaBlock`) is an incompatible
config change: the node rewinds its chain to the block before the Croissant
block, and the later blocks are imported again under the Croissant rules. Any
of those blocks whose result changes under those rules, such as one with a
contract creation or a coinbase access, no longer validates. Plan the upgrade
with every node of the network, or restart the network from a new genesis.

### Renamed genesis keys

The WBFT switch used the keys `croissantBlock` and `croissant`. They are now
`dalgonaBlock` and `dalgona`, and `croissantBlock` schedules this fork. Unknown
keys in a genesis `config` are ignored, so rename them in genesis files written
for the old meaning.

The governance contract `GovImp.sol` hardcodes the WBFT switch block for member
removal. Its constant is now `DALGONA_BLOCK` and holds the Dalgona placeholder.
It must be changed with `dalgonaBlock` when the fork is scheduled.

## Changes at the fork block

### EIP-3855: PUSH0

The opcode `0x5f` pushes the constant zero onto the stack for 2 gas. Before the
fork it is an invalid opcode.

### EIP-3860: Limit and meter initcode

The initcode limit is twice the maximum contract size, as in the EIP. WEMIX
raises `MaxCodeSize` to 253,952 bytes, so the limit is larger than on Ethereum:

| | Ethereum | WEMIX |
|-|----------|-------|
| `MaxCodeSize` | 24,576 | 253,952 |
| `MaxInitCodeSize` (`2 * MaxCodeSize`) | 49,152 | 507,904 |

go-wemix uses the same value. A different limit would split the chain on a
`CREATE` whose initcode falls between the two values.

From the fork block on:

- A creation transaction pays 2 gas per 32-byte word of initcode on top of its
  intrinsic gas.
- A creation transaction whose initcode exceeds `MaxInitCodeSize` is invalid
  and is rejected with `max initcode size exceeded`.
- `CREATE` and `CREATE2` pay 2 gas per initcode word and fail when the initcode
  exceeds `MaxInitCodeSize`.

A creation transaction is still bounded by the pool's transaction size limit
(256 KiB). With the 2x limit it can carry a contract of the maximum size
together with its constructor.

### EIP-3651: Warm COINBASE

The block's coinbase is added to the access list at the start of every
transaction. The first access to the coinbase then costs the warm price
(100 gas) instead of the cold price (2,600 gas).

## Code paths

Every change is selected by `Rules.IsCroissant`, or by `Rules.IsShanghai` as in
go-ethereum.

| EIP | Where | From the fork block on |
|-----|-------|------------------------|
| EIP-3855, EIP-3860 | `core/vm/interpreter.go` | `croissantInstructionSet`: london plus `PUSH0` and the EIP-3860 `CREATE` gas functions |
| EIP-3860 | `StateTransition.TransitionDb` | initcode word gas and `ErrMaxInitCodeSizeExceeded` |
| EIP-3860 | `txpool.ValidateTransaction` | initcode size check and initcode word gas |
| EIP-3651 | `StateDB.Prepare` | coinbase added to the access list |

The Dalgona instruction set is built on the Croissant set, so it carries `PUSH0`
and the EIP-3860 gas functions, and adds `PREVRANDAO`, the cancun instructions
Dalgona supports and EIP-7702. `newDalgonaInstructionSet` calls
`newCroissantInstructionSet` rather than copying `croissantInstructionSet`,
because EIP-7702 changes `CALL`, `CALLCODE`, `STATICCALL` and `DELEGATECALL` in
place and a copy would share them with the Croissant set.

## Differences from go-ethereum

**Instruction set base.** go-ethereum builds the Shanghai set on the merge set,
where `0x44` is `PREVRANDAO`. go-wemix never went through the merge and its
PoA headers carry difficulty 1. The Croissant set is built on the london set so
that `0x44` stays `DIFFICULTY` and both clients return the same value. From
Dalgona on, the Dalgona set provides `PREVRANDAO`.

**Block-number gating.** Shanghai is gated by timestamp and only after the
merge. Croissant is gated by block number and does not depend on the merge.

## Testing

| Package | What is checked |
|---------|-----------------|
| `params` | block-number gating, `IsCroissant` independent of Dalgona, `Rules` propagation, compatibility check, Croissant/Dalgona order enforced, mainnet and testnet order, `MaxInitCodeSize` derivation |
| `core/vm` | PUSH0 and the initcode gas functions in the Croissant set, `0x44` staying `DIFFICULTY`, the Dalgona set leaving the Croissant set unchanged |
| `core/vm/runtime` | PUSH0 execution, `CREATE`/`CREATE2` size limit, `DIFFICULTY` execution |
| `core/txpool` | oversized creation transaction rejected from Croissant on |
| `core/state` | coinbase warmed under Croissant and Shanghai |
| `core` | initcode word gas, rejection of oversized creation transactions, 2,500 gas saved on a coinbase `BALANCE` |

Run them with:

```sh
go test -run 'Croissant|Dalgona|EIP3855|EIP3860|EIP3651|MaxInitCode|InitCodeLimit|WarmCoinbase' \
  ./params/ ./core/ ./core/state/ ./core/txpool/ ./core/vm/...
```
