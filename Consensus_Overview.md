# 0Chain consensus protocol

0chain [1](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature) introduces synchronous consensus protocol from the family of Dfinity-like protocols [2](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature). 

## Key terms 
A round is the process of producing a single block, divided into one or more subrounds. In general, a block is produced in a single subround for all of the miners. However, if the process times out for a miner, the process restarts and a new subround begins.
The two major entities involved are the miners and the sharders; the miners are responsible for the production and verification of blocks, whereas the sharders store the blocks.
Generators (Leaders) are the miners that are currently taking part in block production are referred to as being in the active set. Other miners (Replicas) that have been selected to start at the next view change are referred to as the incoming miners or as the DKG miners.

Every round, certain miners are selected as the generators responsible for creating the block. There is a priority to the generators, so that the second generator’s block is only used if the first generator fails to produce a block. All miners serve as verifiers (notary), who replay the generators’ blocks to ensure they are valid and then produce signed verification tickets as their guarantee that the block is valid. The miners then tally the votes from all verifiers; once the block has received sufficient votes, the miners send out a notarization including the verification tickets received from other miners.

Miners are expected to store the state of the blockchain and a few recent blocks, but are not expected to store the full blockchain history. The state of the blockchain is stored as a Merkle-Patricia Trie (MPT).
In contrast to miners, sharders do not participate in producing or voting for blocks, but are tasked with long-term storage of the blocks. Note that an individual sharder does not need to store all blocks, but only the subset of blocks assigned to them.

![consensus messages](https://github.com/0chain/0chain/blob/staging/docs/0chain_consensus_messages.png)

## Guarantees
As any BFT consensus protocol 0chain consensus protocol holds two main properties under defined threat model:
1) Liveness. Blockchain makes progress sequentially generating blocks and incrementing round.
2) Safety. Eventually every honest node will have the same correct state.
And additional finalization property
3) Finalization. Eventually every honest node will agree on blockchain starting at genesis block upto last finalized block, which can’t be forked and every block generated in the future will extend this blockchain.

### Threat model
Consensus protocol is stable under less than one third participants which can act as adaptive adversarials. It means that these participants can act as one whole, coordinating their actions just in time with zero delay. It is as far as I know the strongest assumption.

### Invariants:
Dfinity protocol [3](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature) ensures three invariants. 
1. An honest leader’s block will be uniquely certified in an iteration. 
2. In each iteration, at least one block, but possibly many, will be notarized. 
3. At the end of round k, if all round-(k − 1) blocks extend the same Bk−2, then Bk−2 is uniquely extendable. i.e., no other iteration-(k − 2) block can be extended from then on.
 
We slightly improved the III invariant by adding Probabilistic Finality 

## Synchrony
We have synchronous protocol, but what does it mean in practice? In theory, it means that every node has bounded network latency and guaranteed to send or receive a message in this interval,  in different papers this interval is called Delta. 

### Why does it matter? 
It matters, because global network failure is not an option for us and normally can’t happen. 

Note that [4](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature): 
- partial-synchrony protocols where this case is exceptional, but should be handled on protocol level protocol has global synchronization time (GST) to recover
- asynchronous protocols where this case is normal
We use synchrony assumption to guard I invariant and to prove protocol liveness, more detailed look lemma1 [3]. 
Briefly speaking we need messages to reach every node in delta when notarization is achieved, it guarantees that in delta all honest nodes will stop voting for proposal and never go to the next rank proposal. Only one block will be notarized and it will be finalized eventually.

### Delayed nodes
What if node is delayed, how can it get to the same round as the majority of nodes?
Generally speaking there are two approaches used for synchronous protocols. First approach is connected to common timescale. The idea of a common synchronized clock is commonly used for wide variety distributed systems. Every node delayed for some reason can use some sort of clocks to compute its current round. 

We use another approach. Like DiemBFT [5](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature) and several other BFT protocols we use special synchronization event to find what round do network has at the moment, and get up to it if miner is delayed. Since notarization is a common agreement that more than 2/3 of participants know and trust current proposal and message is broadcasted in delta to every miner in the network, we use it as such a synchronization event. For a delayed miner it is guaranteed that not more than delta ago majority of network participants was synchronized on current round and more importantly current proposer is not too late to propose block since every honest participant will wait at least delta for our proposal before they switch to the next rank.

## Optimistic responsiveness 
0chain consensus protocol is optimistic responsive [6](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature). In general it means that honest miner can transit to the next round or sub-round without waiting for timeout to happen. 

In practice, honest node do not need to wait Delta time to transit to the next round. As soon as they receive enough verifications for proposal, they create notarization and moves to the next round. As we told before, synchrony of network is achieved by protocol synchronization event, not by timescale, and network will eventually reach next round.

Optimistic responsiveness hugely increase blockchain progress speed in case of honest leader, letting it move at a speed of network latency without any delays. When leader is byzantine honest replicas rely on timeout to switch to the next ranked leader, this switch significantly slows blockchain down, but insures its safety. We assume that byzantine cases are rare and participants will be incentivize to behave accordingly, so byzantine cases won't occur often enough to significantly slow progress. 

### Protocol complexity
In best case protocol uses O(n * n) messages at a speed of network latency. At worst case, protocol with a small improvement uses O(n^2) messages with O(f * Delta) latency. Look attack section for more details on worst cases [2](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature),[3](https://github.com/0chain/0chain/wiki/Consensus_Overview#literature). 

## Round restart

## Probabilistic finality

## Known attacks

## Literature

1. [The 0Chain Consensus Protocol](https://drive.google.com/file/d/1KcfkQ1HmtGXvXzZtalNkVHMmIcwOiA7k/view)
2. [DFINITY Technology Overview SeriesConsensus System](https://dfinity.org/pdf-viewer/pdfs/viewer?file=../library/dfinity-consensus.pdf)
3. [Dfinity Consensus, Explored](https://eprint.iacr.org/2018/1153)
4. [Synchrony, Asynchrony and Partial synchrony](https://decentralizedthoughts.github.io/2019-06-01-2019-5-31-models/)
5. [DiemBFT v4: State Machine Replication in the Diem Blockchain](https://developers.diem.com/papers/diem-consensus-state-machine-replication-in-the-diem-blockchain/2021-08-17.pdf)
6. [On the Optimality of Optimistic Responsiveness](https://decentralizedthoughts.github.io/2020-06-12-optimal-optimistic-responsiveness/)