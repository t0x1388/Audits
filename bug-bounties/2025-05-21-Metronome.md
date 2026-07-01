## Rewards tokens can be fully drained across every distributor
- Protocol: Metronome
- Severity: Critical

## Target(s)
- https://etherscan.io/address/0x6e452fd473a0d79a1214511af0ddebdb3d00aade#code#F1#L105

## Impact(s)
- Direct theft of user funds

## Bug Description

Reward tokens can be fully drained across every distributor. The `updateRewardsBeforeMintOrBurn` modifier passes `syntheticToken` instead of the actual `debtToken` to the RewardsDistributor. This causes the distributor to skip the per-account index update, leaving the user's `accountIndex` at 0.

An attacker can mint debt, manually trigger `updateBeforeMintOrBurn()` with the correct token, claim all accumulated rewards, then repay in the same transaction at near-zero cost.
