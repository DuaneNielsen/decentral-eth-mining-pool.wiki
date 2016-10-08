#Decentralized Etherium Mining Pool

This is a proposal on how to build a decentralized etherium mining pool.  One controlled by an etherium smart contract rather than a person.

## Objectives/Benefits

* Low fees - The pool fees should be well below 1.5% of block rewards
* No 51% attack - Since the pool is not controlled by a person, but by the rules of the smart contract, mining power contributed to the pool cannot be misused

## Architecture

The pool will consist of

* Pool Contract - an etherium smart contract
* Clients - mining clients run on users machine

## Design

### Pool Contract

The pool contract will have the following functions

* submitShare (header, nonce) - creates a record of a share submitted by a miner, does not fully validate the share.  It may perform a check of the [intermediate nonce](https://github.com/ethereum/wiki/wiki/Ethash)

## Attacks

## References

https://github.com/ethereum/wiki/wiki/Ethash

