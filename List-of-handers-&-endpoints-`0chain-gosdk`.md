List of endpoints that makes requests from `0chain/gosdk` to Miners, Sharders, Chain.

### Miners
| endpoint              | method | Client(s) name/url     | Handler name/url |
| ------------------    | ------ |------------- | -------------------- |
| `/v1/client/put`      |  POST  |[RegisterToMiners()](https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L453) | -
| `/v1/client/get`      |  GET   |[GetClientDetails()](https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L509) | -
| `/v1/transaction/put` |  POST  |[submitTxn()](https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L212) | -

| endpoint              | method | Client(s) name/url     | Handler name/url |
| ------------------    | ------ |------------- | ------- |
| `/v1/screst/`      |  GET  | Multiple. Defined Below.| [HandleSCRest()](https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/chaincore/chain/state_handler.go#L27)

### Sharders


### Chain