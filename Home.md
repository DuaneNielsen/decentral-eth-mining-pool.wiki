#Decentralized Ethereum Mining Pool

This is a proposal on how to build a decentralized ethereum mining pool.  One controlled by an ethereum smart contract rather than a person.

## Objectives/Benefits

* Low fees - The pool fees should be well below 1.5% of block rewards
* No 51% attack - Since the pool is not controlled by a person, but by the rules of the smart contract, mining power contributed to the pool cannot be misused

## Architecture

The pool will consist of

* Pool Contract - an ethereum smart contract
* Mining Clients - mining clients run on users machine

## Design

### Pool Contract

The pool contract will have the following functions

####submitShare (header, nonce)
Creates a record of a share submitted by a miner, does not fully validate the share.  
The header [coinbase address](https://github.com/ethereum/wiki/wiki/Block-Protocol-2.0) must be set to the Pool Contracts address.  
May perform a check of the [intermediate nonce](https://github.com/ethereum/wiki/wiki/Ethash)
####registerChallengerStake() stake  
Returns a challenge staking token  
A stake equal to the VALIDATION_GAS_COST + VALIDATION_INCENTIVE must be provided.  
A single challenge token entitles the user to make unlimited challenges, as long as it's held. 
####challengeShare (shareID)
Challenges the validity of a submitted share, does not validate the share.  
Challenges are considered answerable for VALIDATION_WINDOW_BLOCK_LIMIT.  
The caller must hold at least one Challenge Token.  
Multiple challengers are allowed on to challenge a single share.  
####validateShare (shareID)
Performs a light client validation of the share on a share that has been challenged, if the share is valid, the stake is won by the function caller (not necessarily the share owner), the challengers staking token is deleted and the share is marked valid.  No further challenges can be posted to this share.
####distribute()
Checks outstanding challenges.  Challenges that have not been validated after VALIDATION_WINDOW_BLOCK_LIMIT, and are backed by staking tokens are considered correct challenges and stakes are returned.  
All shares submitted by an account that has a correct challenge against it are considered invalid.
Shares submitted for greater than VALIDATION_WINDOW_BLOCK_LIMIT with no challenge are considered valid.  Shares submitted less than or equal to the VALIDATION_WINDOWS_BLOCK_LIMIT are not considered valid yet.  
Then distributes block rewards according to pool rules, based upon valid shares.  
May return a fee to the caller to compensate for the gas cost of running the distribute function.

### Mining Clients

Mining clients perform the following functions

#### Mining and Shares

Mining proceeds as usual, but the miner must mine with the [coinbase address](https://github.com/ethereum/wiki/wiki/Block-Protocol-2.0) set to the Pool Contract address.  When a miner mines a block, he submits it to the network as usual for solo mining.

Shares are (header, nonce) tuples that are valid for a lower difficulty target than that required to win the block reward.

#### Share Validation

Miners that participate in the network, must validate other miners submitted shares as part of their mining process.  The exact strategy need not be specified, as there is obviously incentive for miners to ensure pool participants do not cheat.

## Game Theory and Attacks

Let Marvin be an honest miner.  
Let Alfred by a malicious miner, submitting invalid shares.  
Let Chiara be a honest validator.  
Let John be a malicious validator, using's challenges to block valid shares.

The algorithms outlined in the design setup the following scenarios for pool participants.

| Scenarios                    | Valid Share            | Invalid Share  |
| -------------                | -------------          | ------------  |
| Do Not Challenge             | **Marvin is paid**     | Alfred is paid for invalid shares, Marvin and Chiara's splits are reduced  |
| Challenge - Do Not Validate  | John incurs Challenge cost.  Marvin is punished     | **Chiara incurs Challenge cost, all Alfred's shares are invalidated** |
| Challenge - Validate         | John loses Challenge Stake, Chiara gains VALIDATION_INCENTIVE     | Alfred loses gas cost of validation and all shares, Chiara incurs challenge cost  |

The idea is to create incentives that avoid the Challenge - Validate scenario, as this scenario requires light client validation, which will be extremely expensive in terms of gas cost.

It is cheap to challenge invalid shares, but extremely expensive to challenge valid shares.

It is somewhat profitable to validate a challenged share that is valid, but extremely expensive, and completely non-productive, to run validation on an invalid share.

The overall effect is that invalid shares can be removed from the pool, without the need to run a light client validation on the Ethereum Virtual Machine.  Chiara simply reserves the gas required to run the validation, if the share is invalid, there is no upside to any party to actually validate it.

####Cost-benefit of challenging invalid shares

When an invalid share is submitted, Miners should discover this by running the validation locally.  A miner may perform cost-benefit analysis before challenging the share.  
* Challenge stake = VALIDATION_GAS_COST + VALIDATION_INCENTIVE
* Challenge cost is the cost of deploying VALIDATION_GAS_COST + VALIDATION_INCENTIVE capital for VALIDATION_WINDOW_BLOCK_LIMIT + the gas costs of the challenge transaction itself.
* Challenge Benefit = the value of all shares submitted Alfred * (total value of pool * % of pool owed to Chiara)

### Sybil attacks

In this attack, the attacker Sienna, creates hundreds of accounts, and submits invalid shares for all of them.  The idea of the attack, is simply to tie up the capital of the validators.

This attack is thwarted by the use of the challenge staking token to decrease the validators capital requirement.

Unfortunately, the challenge staking token also decreases the capital requirement for John to make malicious challenges.  In order to counter this, a single incorrect challenge is all that is required to remove John's staking token.  

Multiple challenges from different parties per share are allowed.

An alternative would be to require Sienna to register and place a deposit to start mining.  However this is not desirable, as it would create a barrier to entry into the pool.  In the future, this might be a solution if registered mining clients can act as "pool proxies" for newcomers.  A pool proxy would validate and submit shares on behalf of newcomers, effectively "buying" the newcomers shares at a discount, and forwarding them on to the pool for a profit.  Once a newcomer has sold enough discounted shares, they can earn a deposit token.

### Front running

No analysis on front running yet.  Please feel free to contribute thoughts on this.

## Feasibility

There are a number of questions the need to be evaluated in a proof of concept to determine if the above proposal is feasible.

1. Can a [light client validation](https://github.com/ethereum/wiki/wiki/Ethash) be run on an ethereum smart contract?  If so, what is the gas cost.
2. Is it possible to mine to an ethereum smart contract address.
3. What is the gas cost to submit a share, vs the value of the share.  This should be kept much lower than 1%.

## References

* <https://github.com/ethereum/wiki/wiki/Ethash>
* <https://github.com/ethereum/wiki/wiki/Block-Protocol-2.0>