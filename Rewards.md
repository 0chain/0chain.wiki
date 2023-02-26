# Miner rewards

# Sharder rewards

# Blobber rewards

## Block rewards

Every round generator adds `blobber_block_rewards` transaction to the block, the only input parameter is a round for what calculation is triggered _(can we take round from the block itself?)_. 

Amount to be rewarded is calculated by formula:
```go
	changeBalance := 1 - conf.block_reward_change_ratio
	changePeriods := currentRound / conf.block_reward_change_ratio

	factor := math.Pow(changeBalance, float64(changePeriods)) * conf.blobber_weight
	return currency.MultFloat64(br, factor)
```
current config values
```yaml
      block_reward:
      block_reward: 1
      block_reward_change_period: 10000
      block_reward_change_ratio: 0.1
```



## Challenge rewards

# Validator rewards

# Authorizer rewards