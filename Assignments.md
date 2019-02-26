# Assignment 2

Released 25 February, due 11 March

## Overview

In this assignment we'll be exploring Ethereum, and in particular the DAO (Decentralized Autonomous Organization).
You'll be implementing portions of something like the DAO in Solidity. Phase 1 is notably longer than the other
phases. Read everything (including the written portion) before you start coding.

## Implementation

### Phase 1: There are many like it, but this one is DAOrs

First, in `dao.sol` implement a smart contract which has the following data and operations:

1. A constructor which saves the identity of the creator
2. An initial `totalBalance` of `0.0`
3. A `balances` mapping from addresses to amounts
4. A default `valuation` of `1.0`
5. A default `curator`, the creator
6. `delegateCurator` which the curator can call to change the curator to another address
  this cannot be called while an unsealed proposal exists
7. `deposit` which can be paid into to gain tokens (saved in `balances` and `totalBalance`) at a one-to-one exchange rate
8. `withdraw` which pays eth out at a rate of `valuation` for a specified number of tokens
  - this cannot be called on tokens which are in a proposal
  - this must fail if `balances` or  `totalBalance` are insufficient
9. A `getBalance` function for an address
10. `createProposal` which the curator can call to create a new proposal
   with only 1 unsealed proposal can exist at a given time
11. `vote` which commits a user's tokens to `yes` or `no` for a given proposal
12. Votes cannot be changed
13. A deposit made by someone who has voted also commits the new tokens to their vote
14. Once a proposal has more than `50%` of the tokens which existed *at the time of its creation* on `yes` or `no` it is sealed
15. A sealed proposal cannot be voted on
16. If the majority says `no` all tokens are released back for future votes and `valuation` is unchanged
17. If the majority says `yes` all tokens are released back for future votes and `valuation` is multiplied by a
random value from `0.0` to `10.0` (increments of `0.1`)
18. This random value must be selected from a *normal distribution* centered at `2.0`
19. If `valuation` hits `0.0` all tokens are invalidated (`totalBalance` and `balances` reset) and `valuation` goes to `1.0`

### Phase 2: The DAOrtoise vs the Hare

Copy `dao.sol` to `race.sol` and make your `withdraw` function vulnerable to a race-to-empty attack as described
in vessenes blog linked in the resources below, if it's not already (ignoring the `send` caveat). Fix your `dao.sol`
with remediation approach 1.

### Phase 3: Double DAOn

Copy `dao.sol` to `split.sol` and add a `split` function. This function:

1. Can only be called by someone who has voted on a proposal which is not yet sealed
2. Once the proposal is sealed, if a voter has `split`, their tokens can be withdrawn at the previous `valuation`
  unless the valuation has become `0.0` (then there's no `totalBalance` to withdraw)
3. A voter who has `split` cannot `deposit` until the proposal is sealed
4. Additionally make the `split` withdrawal vulnerable to the race-to-empty attack

## Written portion

Submit 1-2 paragraph answers to the following questions/prompts:

1. Describe your experience writing Solidity code. What was easy, what was hard, what surprised you?
2. Describe the `gas` costs for the operation of `dao.sol`
3. What types of attack would the contract `dao.sol` need to consider and defend against?
4. Does your implementation in `dao.sol` defend against these attacks?
5. Describe the attack which exploits `race.sol` and how someone can steal from `totalBalance`
6. These attacks are similar to what happened to the actual DAO, but not exactly the same. What happened in the
actual DAO?
7. Read about and describe the stalking attack which the DAO enabled, and the DAO rebuttal

## Resources

1. https://remix.ethereum.org/#optimize=false&version=soljson-v0.5.1+commit.c8a2cb62.js
2. https://solidity.readthedocs.io/en/v0.5.4/introduction-to-smart-contracts.html
3. https://solidity.readthedocs.io/en/v0.5.4/solidity-by-example.html
4. https://solidity.readthedocs.io/en/v0.5.4/solidity-in-depth.html
5. http://hackingdistributed.com/2016/06/18/analysis-of-the-dao-exploit/
6. https://vessenes.com/more-ethereum-attacks-race-to-empty-is-the-real-deal/

## Submission

Submit the written portion and code separately via Gradescope. Anything aside from typed PDFs for the written
portion will receive zero credit. Document code thoroughly!


# Assignment 1

due 15 February

Written Portion
---------------

**Questions**

1. Hash functions

Suppose Mallory is launching a new 'secure' messaging app. When Alice installs
the app, it creates an account for her on the server using a hash of her phone
number. The app then queries the server by sending a hash of each phone number
in Alice's contacts to learn which of Alice's friends are already on the platform.
The goal is that users can discover their friends without the server learning the
contents of every user's address book.

Assuming phone numbers are 10 digits, explain why this does not achieve the
intended security goal. How can Mallory act maliciously to determine the phone
numbers of every one of Alice's contacts?

2. Signatures

Signature schemes allow for public-key message authentication, meaning that both
the integrity and provenance of a message can be checked. However, they are often
computationally expensive to compute, especially over large messages.

Given a secure signature scheme and a collision-resistant hash function, explain
how you could construct a new secure signature scheme wherein the signature scheme
can operate over a smaller input, and informally justify the security of this new
scheme. Include an overview of the `Sign` and `Verify` operations.

3. Proof-of-Work

Suppose instead of the existing proof-of-work, Bitcoin required `n` sequential
hashes of a block to prove that `n` iterations of `sha256` had been computed.

Explain why this construction is infeasible.

4. Bitcoin

Explain qualitatively why the verification of a transaction in the most recently
broadcast block is less reliable than one in a block a few prior to the most
recent block.

Programming Portion
-------------------

**Specification**

For this program you will write a simulation of a "Minimum Viable Blockchain" (MVB), a simplified version of the
technology underlying Bitcoin. You will have nodes which validate transactions, perform proofs of work, and communicate
in order to process transactions. This will emulate the mining and transaction verification process of Bitcoin.

Your MVB will implement the following:
* Authentic transactions that are resistant to theft
* Open competition amongst nodes to validate transactions
* Detection of double spending
* Use of proof-of-work to raise the cost of running attacks against the network
* Detection of and reaction to forks in the chain

Rather than communicating over a network, your simulated nodes will run in threads. Transactions, either valid or
intentionally invalid, will be defined in a file which is read by the simulation and provided to the nodes. Your
threading should be non-cooperative, which is to say that there should be no synchronization primitives such as locks.
This simulates nodes running independent of one another.

You may work with a partner on this program.

**Formats**

A transaction file will be text/plain JSON data containing a single list as follows:
```
[{"number": <hash of input, output, and signature fields>,
  "input": [{"number": <transaction number>, "output": {"value": <value>, "pubkey": <sender public key>}}, ...],
  "output": [{"value": <value>, "pubkey": <receiver public key>}, ...],
  "sig": <signature of input and output fields using sender private key>
 }, ...]
```
where `...` implies that there could be an arbitrary number of similar elements in the list. The exception is the
first transaction in the file, which will have an empty `input` list.

A block will be structured as:
```
{"tx": <a single transaction>,
 "prev": <hash of the previous block>,
 "nonce": <the nonce value, used for proof-of-work>,
 "pow": <the proof-of-work, a hash of the tx, prev, and nonce fields>
}
```

Hashes should be written as hexadecimal values with no prefix. An example:
```
# python3
>>> from hashlib import sha256 as H
>>> computed_hash = H(b'hello') # note that the b makes the string a bytes literal
>>> computed_hash.hexdigest()
'2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824'
```

Similarly, nonces, signatures, and keys should be formatted as hex. See
https://pynacl.readthedocs.io/en/stable/signing/ for an example.

**Genesis Block**

The first transaction in the transaction file is special:
* it does not need to have a valid signature
* it will have an empty `input` list

The first block must contain the first transaction. This block, known as the "Genesis" block, has the following
properties:
* The `prev` hash is a hash of arbitrary data
* The `nonce` is an arbitrary value
* The `pow` hash is a hash of arbitrary data

**Node behavior**

Each node will receive the global Genesis block, and then begin processing transactions from the global
unverified transaction pool. Each node should have its own representation of the blockchain at any given time. In
order to process a transaction, a node will have to perform the following steps:
1. Ensure the transaction is not already on the blockchain (included in an existing valid block)
2. Ensure the transaction is validly structured
  * `number` hash is correct
  * each `input` is correct
    * each `number` in the `input` exists as a transaction already on the blockchain
    * each `output` in the `input` actually exists in the named transaction
    * each `output` in the `input` has the same public key, and that key can verify the signature on this transaction
    * that public key is the most recent recipient of that output (i.e. not a double-spend)
  * the sum of the input and output values are equal
3. Construct a block containing this transaction, setting `prev` to the hash of the most recent block
4. Create a valid proof-of-work for this block by setting `nonce` and `pow`

Additionally, each node must periodically check for and react to the broadcast of blocks from other nodes:
1. Verify the proof-of-work
2. Verify the `prev` hash
3. Validate the transaction in the block
3. If all three checks pass, append this block to the node's instance of the blockchain, and continue work

**Proof-of-Work**

In order to be a valid block, the `pow` value must be less than or equal to
the hexadecimal value `0x07FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF`.

**Forking**

In the operation of your nodes, forks may occur in your blockchain:
* The longest chain is the only valid blockchain
* Thus, at any point, any blocks can be invalidated, no block is ever "final"
* Each node should work off of the longest chain it is aware of
* The contained transaction in an invalidated block become unverified and must be re-added to the global unverified
pool by the nodes, if not already there

Forking example (numbers represent blocks in order they are broadcast, and lines represent `prev` links):
```
      G
      |
      1
     / \
    2   3
    |   |
    4   5
        |
        6
```
After 2 and 3 are broadcast (likely at roughly the same time), some nodes might be working off of 2 and some off of 3.
Once 4 is broadcast, the transaction in 3 is no longer verified. It is possible (but unlikely) that blocks 5 and 6
might build off of 3 rather than 4, at which point the transactions in both 2 and 4 would be unverified - once that
chain no longer represents the longest path back the Genesis block G.

**Driver Program**

Finally, you are required to write a driver program which, after starting at least 8 nodes, will begin reading the
transaction file and populating the global unverified transaction pool. The driver should also create the Genesis block
and make it available to the nodes. Nodes should continue processing until all valid transactions in the transaction
file are verified. You may implement this by having the driver terminate the node threads. The driver should sleep for
a random (changing) time up to 1 second between placing each transaction into the global unverified pool.

Upon termination, each node should write its blockchain to a file. If all has gone well, these files will all be
identical, and contain every valid transaction in the transaction file. In the very rare case that two equal-length
chains exist when all valid transactions are verified, re-run the entire program.

**Output**

The blockchain output of each node must be JSON, a list of the described `block` structures.

**Testing**

You must generate a transaction file with at least 15 non-Genesis transactions amongst at least 8 different ECDSA
keypairs. Use `pynacl` for ECDSA. Additionally, test with transactions which are invalid for a variety of reasons
(double spend, bad structure, missing fields, etc) and ensure these transactions are not accepted by the nodes.
Finally, test with some nodes which broadcast invalid blocks to ensure other nodes do not accept these blocks. Again,
make these blocks invalid for a variety of reasons.

**Notes**

It is *strongly* preferred and recommended that you use Python3 for this project. That said, speak with the TA if you
would like to make a case for using another language, but note that likely no debugging/library questions will be
considered if you do.

You may wish to implement broadcast as each thread having a thread-safe queue which any node writes to but only it
reads from. To broadcast, a node would write to each other node's queue.

Running your program should require no external dependencies or packages, but installation of Python3 packages via
`pip`/`pip3` is acceptable. Include a `requirements.txt` (generated via `pip list > requirements.txt`).

**Resources**
* https://www.igvita.com/2014/05/05/minimum-viable-block-chain/
* https://docs.python.org/3.5/library/venv.html
* https://docs.python.org/3.7/library/threading.html
* https://en.wikibooks.org/wiki/Python_Programming/Threading
* https://docs.python.org/3.7/library/json.html
* https://docs.python.org/3/library/hashlib.html
* https://pynacl.readthedocs.io/en/stable/

This project was adapted from one developed by Professor [Zachary Peterson](znjp.com).

**Submission**

Provide all code, `requirements.txt`, and instructions for running your driver program, via gradescope.