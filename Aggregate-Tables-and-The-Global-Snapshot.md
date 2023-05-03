## Global Snapshot table
### Total Circulating ZCN Coin supply: `zcn_supply`
- Increased by `amount` on the event: TagAddMint where `amount = (event.Data as state.Mint).Amount`, which is emitted in the following situations
  - Minting service charge for a provider when a client claims their rewards: `amount = StakePool.Rewards`
    - Code Trace:
      - StorageSC transaction [collect_rewards](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/smartcontract/storagesc/sc.go#L264)
      - [StakePool.MintRewards](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/smartcontract/storagesc/collect_reward.go#L37)
      - [StakePool.MintServiceCharge](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/smartcontract/stakepool/stakepool.go#L253)
      - [SC.AddMint](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/smartcontract/stakepool/stakepool.go#L233)
  - Collecting Rewards on a MinerSC or StorageSC provider.
  - Creating a free allocation: `amount = lockedForWritePool + lockedForReadPool = marker.FreeTokens * (1 - conf.FreeAllocationSettings.ReadPoolFraction) + marker.FreeTokens *  conf.FreeAllocationSettings.ReadPoolFraction = marker.FreeTokens`
  - Transfer from a minter (smart contract) to a non-minter in the following situations
    - TxnTypeData and TxnTypeSend in https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/chaincore/chain/state.go#L390-L401
    - Pouring tokens using faucet
    - Unlocking stake pool in MinerSC (miner/sharder).
    - Unlocking stake pool in StorageSC (blobber)
    - Unlocking stake pool in ZCNSC (authorizer)
    - Unlocking Write pool
    - Unlocking read pool
- Decreased by `amount` on the event: TagBurn where `amount = (event.Data as state.Mint).Amount`, which is emitted in the following situations
    - Transfer from non-minter to a minter (smart contract), which happens in the following situations:
      - [TxnTypeData and TxnTypeSend](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/chaincore/chain/state.go#L390-L401)
      - [Burning Txn Fees](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/chaincore/chain/state.go#L407-L417)
      - Token Refill: [FaucetSC.refill()](https://github.com/0chain/0chain/blob/cfed60cab5fda011e0b72a02d035bcab585273b3/code/go/0chain.net/smartcontract/faucetsc/sc.go#L217-L220)
      - Lock stake for miner/sharder
      - Lock stake for blobber
      - Lock stake for ZCNSC (authorizers)
      - Lock read pool
      - Lock write pool
      - Creating new allocation with `--tokens` flag. The amount is the value of the flag.
      - Extending the allocation with `--tokens` flag. The amount is the value of the flag.
      - Reducing the allocation with `--tokens` flag. The amount is the value of the flag.

> Locked data are no more circulating, thus removed from "ZCN Supply" and will return back when unlocked.

### Providers' Count: `blobber_count`, `miner_count`, `sharder_count`, `validator_count`, `authorizer_count`
- Simply the count of **active** providers (i.e. not killed nor shutdown)
