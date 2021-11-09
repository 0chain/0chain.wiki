[working progress]

a list of endpoint handlers that are not clear what they receive or return.

### Endpoint using `datastore.Entity` and return `interface{}`:

1 - `/v1/transaction/put` PR #643 [PutTransaction()](https://github.com/0chain/0chain/blob/staging/code/go/0chain.net/chaincore/chain/handler.go#L1205)

actually this returns  `Transaction` from pkg `"0chain.net/chaincore/transaction"`

2 - `/v1/client/put` PR #638 [PutClient()](https://github.com/0chain/0chain/blob/0fb488c2a7d7e72f70c505b1292f43256e30b41b/code/go/0chain.net/chaincore/client/handler.go#L18)

3 - `/v1/clinet/get` PR #642 [GetClientHandler()](https://github.com/0chain/0chain/blob/staging/code/go/0chain.net/chaincore/client/handler.go#L27)

### Endpoint return `HTML` body:

1 - `/_chain_stats` PR #648 [ChainStatsWriter()](https://github.com/0chain/0chain/blob/05ce50412c5259ef4927966f80cfa66686f269a5/code/go/0chain.net/miner/handler.go#L35)

2 - `/_diagnostics/wallet_stats` PR #649 [GetWalletStats()](https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/miner/handler.go#L133)
