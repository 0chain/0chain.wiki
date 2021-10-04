# DKG design

## Miner smart contract
The contract responsible for DKG is placed at code/go/0chain.net/smartcontract/minersc
### Data
Data created at MPT

**Phase funcs**
* `createDKGMinersForContribute` called on `Start`
* * Creates list of all miners in `all_miners`
* * DKG miner list `dkg_miners`
* * Empty sharders list `sharders_keep`
* `widdleDKGMinersForShare` called on `Contribute`
* * Filters DKG miners list `dkg_miners` with loaded miners MPK list `miners_mpk`
* `createMagicBlockForWait` called on `Publish`
* * Creates and stores MagicBlock with `sharders_keep`, `dkg_miners`, `group_share_or_signs`, `miners_mpk` and current `PhaseNode`
* * Sets miners MPK list `miners_mpk` with empty set
* * Sets group share or sign `group_share_or_signs` with empty set

**Endpoints**
* `contributeMpk`
* * Adds MPK to miners MPK list `miners_mpk`
* `shareSignsOrShares`
* * Adds group share or signs `group_share_or_signs`
* * Updates miners MPK list `miners_mpk` with revealed shares