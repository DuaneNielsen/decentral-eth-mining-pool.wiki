#Decentralized Ethereum Mining Pool

This is a proposal on how to build a decentralized ethereum mining pool.  One controlled by an ethereum smart contract rather than a person.

## Objectives/Benefits

* Low fees - The pool fees should be well below 1.5% of block rewards
* No 51% attack - Since the pool is not controlled by a person, but by the rules of the smart contract, mining power contributed to the pool cannot be misused

## Architecture

The pool will consist of

* Pool Contract - an ethereum smart contract
* Clients - mining clients run on users machine

## Design

### Pool Contract

The pool contract will have the following functions

* submitShare (header, nonce) - creates a record of a share submitted by a miner, does not fully validate the share.  The header [coinbase address](https://github.com/ethereum/wiki/wiki/Block-Protocol-2.0) must be set to the Pool Contracts address. May perform a check of the [intermediate nonce](https://github.com/ethereum/wiki/wiki/Ethash)
* challengeShare (shareID) stake - challenges the validity of a submitted share, does not validate the share.  A stake equal to the validation gas cost + validation incentive must be provided.
* validateShare (shareID) - performs a light client validation of the share, if the share is valid, the stake is won by the function caller (not necessarily the share owner)
* distribute() - distr

## Game Theory and Attacks

## References

* https://github.com/ethereum/wiki/wiki/Ethash
* https://github.com/ethereum/wiki/wiki/Block-Protocol-2.0