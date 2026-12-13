# clone-lin-lfj-u256x256

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `Uint256x256Math`
(uint64-scale leftover of `mulShiftRoundDown`/`Up` as Q16 `floor`/`ceil(x*y/2^16)`,
`shiftDivRoundDown`/`Up` as `floor`/`ceil(x*2^16/d)`, and integer `sqrt`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_u256x256/`, `make lfj-u256x256-proof`).

## What this is

Original LIN (`src/lin_lfj_u256x256.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Operands are function arguments.

## What this is not

- Not mainnet uint256 / uint8 offset / unchecked / Yul / mulmod / `not(0)` / 512-bit CRT / BitMath msb / offset 128 parity
- Host 256-by-256 CRT reconstruction and Yul `mulmod` are **not executed**
- Uniswap v4 FullMath leftover, UnsafeMath leftover, Uint128x128Math leftover and PriceHelper leftover are cloned separately
- Negatives, `d<=0`, WAD-scale operands, `2^32*2^32` and `x>2^24` fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `mulShift(SCALE, SCALE) = SCALE`; `mulShift(2.0, 0.5) = 1.0`; identity `mulShift(x, SCALE) = x`
- dust `65535*1` floors to `0` ceils to `1` rem `65535`
- `1000*1000/Q16 = 15` rem `16960` ceils `16`
- `shiftDiv(1, 1) = SCALE`; identity `shiftDiv(x, SCALE) = x`
- `shiftDiv(1, 10000)` floors `6` ceils `7` rem `5536`
- `shiftDiv(9999, 10000) = 65529` rem `4464`
- `sqrt(0)=0`; `sqrt(Q16)=256`; `sqrt(65535)=255`; `sqrt(2^24)=4096`
- reconstruction identities hold on specified vectors
- WAD / negatives / `d=0` / host offset 128 / `2^32*2^32` fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/Uint256x256Math.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `8c7d6e58aea0586dd23f2d0fc9bbce7ba17dd336` SHA-256 `aca625e3691d01fd8f56362fdd23b45c4b3242dfda3a78aebc0e2543c5aea1c6`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
