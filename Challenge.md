## Challenge generation
### Trigger
Every block miner that produces block includes `generate_challenge` transaction into the block. Config `smart_contracts.storagesc.challenge_enabled` should be enabled.
### Partitions
There are 2 global partitions used during challenge generations
- **ALL_VALIDATORS_KEY** list of all validators
- **ALL_CHALLENGE_READY_BLOBBERS_KEY** list of partitions ready blobbers, blobbers are added to the partition when first wrie was executed to the first blobber's allocation

Also for every blobber corresponding partition of it's allocations is used. This partitions are updated on every new allocation creation.

### Generation process
1. Miner selects all the valid validators to validate the challenges from the partition. Number of validators is defined by ``validators_per_challenge`` config setting. Not active validators are filtered out.
2. Blobber is selected randomly (there are couple of modifications to rand there) from partition to be challenged
3. BlobberAllocation is selected randomly from the partition, at this step finalized allocations are cleaned out from partitions.






## Blobber
### Fetching
Blobber fetches open challenges in worker periodically, saving new challenges into the DB. 
__add db scheme__

### Workers
**loadTodoChallenges**
fetches challenges from db into the `toProcessChallenge` channel

**challengeProcessor**
processes challenges, runs in `num_workers` workers. Depending on challenge state it is processed differently,
`accepted` processed in validateOnValidators first, then `accepted` and `processed` both processed in commitOnChain


### validateOnValidators
In validate on validators several entities are loaded from db first, then challenge data is created and sent to the validators
```
	loads tickets
	locks allocation for data loading 
	loads tickets
	loads reference
	send challenge data to all validators
        get ValidationTicket in response
```

```go
type ValidationTicket struct {
	ChallengeID  string           `json:"challenge_id"`
	BlobberID    string           `json:"blobber_id"`
	ValidatorID  string           `json:"validator_id"`
	ValidatorKey string           `json:"validator_key"`
	Result       bool             `json:"success"`
	Message      string           `json:"message"`
	MessageCode  string           `json:"message_code"`
	Timestamp    common.Timestamp `json:"timestamp"`
	Signature    string           `json:"signature"`
}
```

### commitOnChain
Blobber submits transactions `challenge_response` to blockchain with following data

```go
type ChallengeResponse struct {
	ChallengeID       string              `json:"challenge_id"`
	ValidationTickets []*ValidationTicket `json:"validation_tickets"`
}
```
