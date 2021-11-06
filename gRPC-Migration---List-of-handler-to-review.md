[working progress]

a list of endpoint handlers that are not clear what they receive or return.

- `/v1/transaction/put` PR #643 

function: [PutTransaction()](https://github.com/0chain/0chain/blob/staging/code/go/0chain.net/chaincore/chain/handler.go#L1205)
```go
http.HandleFunc("/v1/transaction/put", common.UserRateLimit(
	datastore.ToJSONEntityReqResponse(
		datastore.DoAsyncEntityJSONHandler(
			memorystore.WithConnectionEntityJSONHandler(PutTransaction, transactionEntityMetadata),
			transaction.TransactionEntityChannel,
		),
		transactionEntityMetadata),
))
```
**issue**: this func take as arg an entity typeof `datastore.Entity` and return interface{}.

=== === ===

-  `/v1/client/put` PR #638 

function: [PutClient()](https://github.com/0chain/0chain/blob/0fb488c2a7d7e72f70c505b1292f43256e30b41b/code/go/0chain.net/chaincore/client/handler.go#L18)
```go
common.UserRateLimit(
	datastore.ToJSONEntityReqResponse(
		memorystore.WithConnectionEntityJSONHandler(PutClient, clientEntityMetadata),
		clientEntityMetadata,
	),
))
```
**issue**: this func take as arg an entity typeof `datastore.Entity` and return interface{}.

=== === ===

- `/_chain_stats` PR #648 

function: [ChainStatsWriter()](https://github.com/0chain/0chain/blob/05ce50412c5259ef4927966f80cfa66686f269a5/code/go/0chain.net/miner/handler.go#L35)

```go
	chain.PrintCSS(w)
	diagnostics.WriteStatisticsCSS(w)
	diagnostics.WriteConfiguration(w, c)
	diagnostics.WriteCurrentStatus(w, c)
        diagnostics.WriteTimerStatistics()
        diagnostics.WriteHistogramStatistics(w, c, chain.FinalizationLagMetric)
        diagnostics.WritePruneStats(w, c.GetPruneStats())
```

**issue**: this func uses helper function to generate a long HTML page. 
