## Consensus implementation

# Consensus implementation


## Data structures
### Round
Round is the main structure that holds all related to consensus protocol data.

```go
type Round struct {
	datastore.NOIDField
	Number        int64 `json:"number"`
	RandomSeed    int64 `json:"round_random_seed"`

	// For generator, this is the block the miner is generating till a
	// notarization is received. For a verifier, this is the block that is
	// currently the best block received for verification. Once a round is
	// finalized, this is the finalized block of the given round.
	Block     *block.Block `json:"-"`
	VRFOutput string       `json:"vrf_output"`

	minerPerm       []int
	state           int32
	proposedBlocks  []*block.Block
	notarizedBlocks []*block.Block
	shares          map[string]*VRFShare

	softTimeoutCount int32
	vrfStartTime     atomic.Value

	delta                 time.Duration
	verificationTickets   map[string]*block.BlockVerificationTicket
	vrfShare              *round.VRFShare

	timeoutCounter
}

type timeoutCounter struct {
	prrs int64    // previous round random seed
	perm []string // miners of this (not previous) round sorted by the seed

	count int // current round timeout

	votes map[string]int // voted miner_id -> timeout
}
```
