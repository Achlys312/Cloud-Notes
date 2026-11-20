---
title: Blockchain Week-wise Notes (Week 1 to Week 12)
tags: [blockchain, exam, weekwise]
aliases: [blockchain weekwise, blockchain week notes]
---
	
# Blockchain: Week-wise Notes

How these notes work:
- Weeks follow ma'am's notes (Week 1 to Week 12).
- When a topic comes in more than one week, the full notes are in the latest week where it comes. Earlier weeks only say "see Week X".
- Each topic has the definition first, then a "simple idea" so you can understand it without another resource, then the exam points.
- Marks: (Ma'am) means it comes from ma'am's notes. Everything else comes from the NPTEL lectures.

## Topic finder (where to find each topic)

- Blockchain definition, types, myths, decentralization: Week 1
- Digital cash history, role of a wallet, Bitcoin overview: Week 2
- Hash function, SHA-256, hash pointer, hash chain, Merkle tree, block structure: Week 3
- RSA, digital signature, UTXO, Bitcoin transaction, script: Week 3
- Mining, Proof of Work, forks, reward, attacks, PoS and other consensus: Week 6
- Ethereum, EVM, gas, Gwei, smart contract, Solidity, deployment: Week 8
- Ethereum accounts (EOA, contract), persistent storage, advantages and limits of smart contracts: Week 5
- Ethereum state and DApp: Week 4
- PBFT, Raft, Paxos, permissioned: Week 7
- Hyperledger Fabric, chaincode, Ethereum vs Fabric: Week 9
- DID, VC, SSI, digital wallet: Week 10
- Interoperability, bridges, relays, HTLC: Week 11
- Applications, challenges, mini projects: Week 12

---

## Week 1: Introduction to Blockchain

Definition: Blockchain is a decentralized, immutable, append-only, public ledger. It is a distributed digital ledger that records transactions securely, transparently and in a tamper-resistant way. Copies of the ledger are kept by many nodes instead of one central authority.

Simple idea: imagine one big notebook that everyone has an identical copy of. Anyone can add a new page, nobody can tear out or edit an old page, and everybody can check it.

Meaning of the words:
- Decentralized: no single owner or controller.
- Immutable: stored data cannot be changed easily.
- Append-only: only new data can be added.
- Public: everyone can see and verify (depends on blockchain type).

Key concepts:
- Block: a group of transactions with a timestamp and a hash.
- Chain: blocks joined using hashes (see Week 3).
- Distributed ledger: the same ledger is kept on many nodes.
- Transparency: transactions can be verified by nodes.
- Traceability and integrity of data.

Blockchain vs database: a database is controlled by one authority who can edit or delete data and is a single point of failure. A blockchain has no single controller, is copied on many nodes, and any change is detected.

Components: distributed ledger, peer-to-peer network, blocks, consensus mechanism, cryptography (hash and digital signature).

Types of blockchain:
- Public: open to anyone (Bitcoin, Ethereum).
- Private: only authorized participants.
- Consortium or federated: controlled by a group of organizations.
- Hybrid: mix of public and private.

Decentralization (NPTEL): a network of players who each have their own interest and do not trust each other but want a common goal. Example: oil companies in a supply chain are competitors but must share data, so no one company can run the database. Blockchain gives trustless decentralization.

Three myths: blockchain is not the same as Bitcoin, it does not solve every problem (no free lunch), and it is not just a distributed database.

Generations: 1.0 cryptocurrency (Bitcoin), 2.0 smart contracts (Ethereum), 3.0 enterprise and permissioned (Hyperledger).

Advantages: decentralization, data integrity, transparency, traceability, fewer intermediaries, resistance to unauthorized change.

Applications: cryptocurrency, supply chain, healthcare, education, voting, identity, finance, IoT (details in Week 12).

Hash: see Week 3.

---

## Week 2: Bitcoin and Blockchain Architecture

Definition: Bitcoin is a decentralized digital currency that uses blockchain to record transactions without a central bank. It was introduced in 2008 by Satoshi Nakamoto, and the first block (genesis block) was mined on 3 January 2009.

Simple idea: Bitcoin is the first and most famous application of blockchain. Blockchain is the technology, Bitcoin is one use of it.

Important components:
- Wallet: manages keys (see Week 10).
- Public key or address: used to receive funds.
- Private key: authorizes transactions, must be kept secret.
- Transaction: transfer of Bitcoin between users (see Week 3).
- Block: holds validated transactions (see Week 3).
- Miner: collects and verifies transactions, creates blocks (see Week 6).

Before Bitcoin (NPTEL):
- eCash (David Chaum, 1983): money signed by a bank using a blind signature. Failed because the bank was needed for every payment.
- b-money (Wei Dai) and Bit Gold (Nick Szabo): early ideas using puzzles, but verification still needed a central party.
- Blind signature: the signer verifies the person but never sees the content (like carbon paper).
- Double spending: using the same money more than once. Bitcoin solved it without a central bank.

Key takeaways: hashing gives integrity and links blocks, public/private keys give authentication and ownership, Merkle trees make verification efficient, and consensus makes everyone agree on one ledger.

For hash, Merkle tree and block structure: see Week 3.
For miners, mining steps and Proof of Work: see Week 6.

---

## Week 3: Hash, Block, Transactions and Digital Signature

### Cryptographic hash function
Definition: A cryptographic hash function takes input of any size and gives a fixed-size output called the message digest. SHA-256 gives 256 bits (64 hex digits).

Simple idea: a hash is like a fingerprint of data. Same data gives the same fingerprint. Change one letter and the fingerprint becomes completely different.

Properties:
- Deterministic: same input, same output.
- Pre-image resistance (one-way): from the hash you cannot find the input.
- Second pre-image resistance: given one input, you cannot find a different input with the same hash.
- Collision resistance: you cannot find two inputs with the same hash.
- Avalanche effect: a tiny change in input changes the whole hash.
- Puzzle friendly: finding a nonce to reach a target hash needs trial and error (used in mining).

Example: "Alice pays Bob Rs 500" and "Alice pays Bob Rs 500." (with a full stop) give completely different hashes. A toy hash H(x) = (3x + 7) mod 100 gives H(15) = 52, H(27) = 88, H(100) = 7, H(28) = 91.

Collision effort for an n-bit hash is about 2^(n/2), so for SHA-256 it is 2^128, which is practically impossible.

SHA-256 steps: pad the message so its length is 448 mod 512 (add a 1, then zeros), add the 64-bit length, split into 512-bit blocks, process each block with the compression function starting from a fixed initial value. The final value is the hash.

Uses: message digest (compare short hashes instead of long documents) and commitment (publish a hash now, reveal the data later).

### Hash pointer, nonce, hash chain
- Hash pointer: a pointer to the data plus the hash of that data. It lets you check that the data was not changed.
- Nonce: a number used once. A miner changes the nonce until the hash meets the target (for example, a required number of leading zeros).
- Hash chain: blocks linked by storing the hash of the previous block.

### Merkle tree
Definition: A Merkle tree is a binary tree of hashes. Leaves are hashes of transactions. Each parent is the hash of its two children. The top is the Merkle root, which is stored in the block header.

```
T1  T2  T3  T4
H(T1) H(T2) H(T3) H(T4)
H0 = H(H(T1) || H(T2))    H1 = H(H(T3) || H(T4))
Root = H(H0 || H1)
```

Use: a transaction can be verified quickly without the whole block, and any change in any transaction changes the root.

### Block structure
A block has two parts:
- Block header: version, previous block hash, Merkle root, timestamp, difficulty bits (target), nonce.
- Block body: list of transactions.

Block size is about 1 MB. The block hash is the hash of the header. The difficulty bits give the target: target = coefficient x 2^(8 x (index - 3)). To verify a block, recompute the header hash and compare with the target. Finding the nonce is hard, checking it is easy.

### Blockchain security (why tamper-resistant)
Block 1, Block 2, Block 3, Block 4 are linked by previous hashes. If a transaction in Block 2 is changed: the transaction changes, the Merkle root changes, the Block 2 hash changes, Block 3's stored previous hash no longer matches, and the chain after it becomes invalid. The attacker would have to redo the work for every later block while the honest network keeps adding blocks.

### RSA and digital signature
Symmetric cryptography uses one shared key. Asymmetric (public key) cryptography uses a key pair: public key for everyone, private key only for the owner.

RSA key generation:
1. Choose two large primes p and q.
2. n = p x q.
3. phi = (p - 1)(q - 1).
4. Choose e with gcd(e, phi) = 1.
5. Find d with d x e = 1 mod phi.
Public key (e, n). Private key (d, n). Encryption C = m^e mod n. Decryption m = C^d mod n.
Example: p = 17, q = 11, n = 187, phi = 160, e = 7, d = 23. For m = 88, C = 88^7 mod 187 = 11, and 11^23 mod 187 = 88.

Definition (digital signature): A digital signature is a code attached to a message that proves who sent it (authentication), that it was not changed (integrity), and that the sender cannot deny it (non-repudiation).

Signing: hash the message and encrypt the hash with the sender's private key. Send message and signature.
Verifying: decrypt the signature with the public key to get a digest, hash the received message, and compare. If equal, the signature is valid.
If the amount changes from Rs 10,000 to Rs 50,000 the hash changes, so verification fails.

Simple numerical: hash 23, private key 17, signature = 23 x 17 mod 100 = 91. Public key = inverse of 17 mod 100 = 53. Check: 91 x 53 mod 100 = 23, which matches the hash, so the signature is valid.

### Bitcoin transaction and UTXO
A transaction has inputs (references to earlier unspent outputs), outputs (amount and receiver) and a digital signature.

UTXO means Unspent Transaction Output. Bitcoin does not keep account balances. A transaction uses earlier UTXOs as inputs and creates new UTXOs as outputs. A UTXO can be spent only once.
Example: Alice has a 10 BTC UTXO and pays 6 BTC to Bob. The outputs are 6 BTC to Bob and 4 BTC back to Alice as change.

Transaction verification: nodes check the format, the signature, that the referenced UTXOs exist, that they are not already spent, and that protocol rules are followed.

### Bitcoin script
scriptPubKey (lock, in the output) and scriptSig (unlock, in the input) must run together to TRUE. The script is stack-based, simple and has no loops.

P2PKH (pay to public key hash): `<sig> <pubKey> OP_DUP OP_HASH160 <pubKeyHash> OP_EQUALVERIFY OP_CHECKSIG`
- OP_DUP copies the public key. OP_HASH160 hashes it.
- OP_EQUALVERIFY checks it equals the address hash, otherwise it fails.
- OP_CHECKSIG checks the signature is valid for that public key.

For mining and Proof of Work: see Week 6.

---

## Week 4: Ethereum and Smart Contracts (introduction)

For the full notes on Ethereum, smart contract, EVM, gas and Ether: see Week 8.
For Ethereum accounts and persistent storage: see Week 5.

What is only here:
Ethereum state: Ethereum keeps a global state (unlike Bitcoin's UTXO model). It includes account balances, contract code and contract storage. Contract storage is information that a smart contract saves permanently on the blockchain.

DApp: A decentralized application (DApp) is an application that uses a blockchain and smart contracts as its backend instead of one central server. Think: normal app + blockchain + smart contract.
- Normal app: You, app, bank's server, database (the bank controls everything).
- DApp: You, DApp, smart contract, Ethereum blockchain (rules run by the contract, state kept by the blockchain).
A DApp has two parts: the smart contract and the user interface. Application areas: finance, supply chain, identity, gaming, digital assets, exchanges.

Bitcoin vs Ethereum:
- Bitcoin is mainly digital money. Ethereum is a programmable blockchain.
- Bitcoin uses the UTXO model and a simple script. Ethereum uses accounts, global state and smart contracts.
- Bitcoin's currency is BTC. Ethereum's currency is ether (ETH), also used to pay gas.

---

## Week 5: Smart Contract Execution and Ethereum Accounts

For definitions of smart contract, Ethereum, EVM, gas, gas price, Solidity and deployment: see Week 8.

### Ethereum accounts
Ethereum has two types of accounts.
- Externally Owned Account (EOA): controlled by a user with a private key. It can start transactions, can hold ETH, and has no contract code. Example: the account you control with MetaMask. Think of it as your bank account plus password.
- Contract account: controlled by smart contract code. It holds code, state (storage) and ETH. It runs only when triggered by a transaction or another contract (like a vending machine: you send ETH, it checks and gives the item).

### Persistent storage
Definition: Persistent storage is data that survives beyond the current execution and is available for future transactions.
Example: a contract stores Student Name = "Rahul" and Marks = 85. These values remain on the blockchain even after the function ends. If balance = 100 is changed to 150, then 150 stays stored for the next transaction.

### Smart contract execution
User, then a transaction, then the smart contract, then the EVM executes the code, then the blockchain state is updated. Execution must be deterministic, so every node reaches the same result.

### Advantages of smart contracts
Automation, transparency, fewer intermediaries, tamper resistance, deterministic execution, programmability, auditability.

### Limitations of smart contracts
- Bugs in code can cause serious problems.
- Execution costs gas (computational cost).
- They cannot directly access outside (off-chain) information.
- Deployed contracts are hard to modify.
- Bad design creates security risks.

Quick chain to remember: Ethereum, then smart contract, then Solidity, then bytecode, then EVM, then gas, then state update.

---

## Week 6: Consensus I (Permissionless), Mining and Proof of Work

### Why consensus is needed
Definition: Consensus is the process by which all nodes agree on one version of the ledger without a central authority. It stops double spending and keeps all copies the same.

Simple idea: when many strangers keep copies of one ledger, they need a rule to decide whose new page is accepted.

Permissionless blockchain: anyone can join, send transactions and take part in consensus (Bitcoin, Ethereum). It assumes more than 50% of the power belongs to honest nodes, so the network must be large.

### Miners and mining
Definition: Miners are participants who collect pending transactions, verify them, build a candidate block, solve a cryptographic puzzle, broadcast the block, and earn the block reward plus transaction fees.

Mining step by step (Alice pays Bob):
1. Alice creates the transaction and signs it with her private key.
2. It is broadcast to the network.
3. Nodes verify it (valid signature, enough coins, not already spent).
4. Miners put valid transactions into a candidate block.
5. Proof of Work: the miner keeps changing the nonce and hashing the header until Hash(header) is less than the target.
6. The winner broadcasts the block.
7. Other nodes verify the transactions and the proof of work.
8. The block is added and miners start the next one.
Think of it as a lottery based on computing power.

### Proof of Work (PoW)
Definition: Proof of Work is a consensus method where miners compete to solve a hard computational puzzle. The first valid solution lets the miner propose the next block. The solution is the proof that work was done. Difficult to find, easy to verify.

Analogy: find a number between 0 and 1,000,000 whose hash starts with five zeros. Hard to find, but one hash check proves it.

Why it secures Bitcoin: to change an old block an attacker must redo the proof of work of that block and every later block while keeping up with the honest network.

Other points:
- Block time is about 10 minutes. Difficulty changes every 2016 blocks (about 2 weeks).
- Miners join mining pools (many miners share the reward) because special hardware (ASICs) and electricity are costly. Only the winner is paid, so other work is wasted.
- Reward halves every 210,000 blocks (about 4 years): 50, 25, 12.5, 6.25, 3.125 BTC. Total supply is just under 21 million.
- PoW prefers liveness over safety, so there is no immediate finality. Finality comes eventually.

### Forks and confirmations
Fork: two miners solve a block at almost the same time, so the chain splits. Nodes follow the longest chain and the other branch is dropped. Wait for 6 confirmations (6 blocks after yours) before trusting a transaction.

Double spending: spending the same coin twice. Prevented by validation by all nodes, the longest chain rule and waiting for confirmations.

### Limitations of PoW
Needs a very large network, low throughput (Bitcoin about 4.6 tps, Ethereum about 15 tps, Visa about 1,700 tps), wasted work, and very high energy use.

Bitcoin TPS: 1,048,576 bytes per block / 380 bytes per transaction gives about 2,759 transactions per block. 2,759 / 600 seconds gives about 4.6 tps.

### Proof of Stake (PoS)
Definition: In PoS, validators are chosen to create and validate blocks according to the coins they stake (lock). Honest validators earn rewards. Validators who cheat lose part of their stake (slashing).

Example: stakes of 50, 30 and 20 coins give selection chances of about 50%, 30% and 20%.
Advantages: low energy, no special hardware. Disadvantages: rich holders get more power, slashing risk. Ethereum moved from PoW to PoS in September 2022 (Ethereum launched with PoW).

PoW vs PoS: PoW needs computing power and a lot of energy. PoS needs coins and very little energy. PoW attack needs 51% of hash power. PoS attack needs 51% of the stake.

### Other permissionless methods
- Delegated Proof of Stake (DPoS): token holders vote for a few delegates who make blocks. Fast but less decentralized.
- Proof of Authority (PoA): a few known approved validators make blocks. Fast, used in test networks (Rinkeby, Goerli).
- Proof of History (PoH): a chain of hashes acts as a clock to order events (Solana).
- Proof of Burn (PoB): miners burn coins to earn the right to mine.
- Proof of Elapsed Time (PoET): each node waits a random time and the first to finish leads. Needs trusted hardware (Intel SGX). Used in Hyperledger Sawtooth.

### Attacks (NPTEL)
- 51% attack: an attacker with more than half the power builds a longer private chain and rewrites history.
- Sybil attack: many fake identities.
- Double spending attack: pay a vendor, then confirm a conflicting transaction through a colluding pool. Works if the vendor does not wait for confirmations.
- Selfish mining: a pool with less than 50% power hides blocks and releases them to waste honest work.
- Eclipse attack: the victim's peer connections are all controlled by the attacker, so the victim is isolated.
- Front running: the attacker sees a pending transaction and pays a higher gas price to go first.
- Private key theft or loss: coins are lost.

### Practical: hash-based mining in Python

```python
import hashlib

def proof_of_work(data, difficulty):
    nonce = 0
    target = "0" * difficulty
    while True:
        h = hashlib.sha256((data + str(nonce)).encode()).hexdigest()
        if h.startswith(target):
            print("Valid Block Found!")
            print("Nonce:", nonce)
            print("Hash:", h)
            return nonce, h
        nonce += 1

proof_of_work("Blockchain Transaction Data", 4)
```

It tries nonce values until the hash starts with four zeros. More zeros means more work.

---

## Week 7: Consensus II (Permissioned Models)

Definition: A permissioned blockchain has participants who are known and authorized beforehand. Because the network is closed, message passing is possible, no mining is needed, and it gives low latency and high throughput.

Need: businesses need speed, privacy, known identities and control, which an open PoW network cannot give.

Faults:
- Crash fault: a node stops working.
- Byzantine fault: a node sends wrong or different messages to different nodes.
Nodes needed: crash faults need 2f + 1 nodes, Byzantine faults need 3f + 1 nodes.

Safety means the output is correct. Liveness means the output arrives in finite time. FLP impossibility: in a fully asynchronous system, consensus cannot be guaranteed even with one crash fault.

### Byzantine generals (why 3f + 1)
Generals must attack together but some are traitors who send different messages. With 3f nodes the f faulty nodes can split the correct nodes into two groups so neither has a majority. One extra node breaks the tie, so we need 3f + 1.

### PBFT (Practical Byzantine Fault Tolerance)
Definition: PBFT is a consensus algorithm that tolerates Byzantine faults in asynchronous networks. It needs 3f + 1 nodes and gives safety first. One node is the primary (leader) and the rest are backups.

Phases:
1. Request: the client sends the request to the primary.
2. Pre-prepare: the primary gives a sequence number and sends it to all backups.
3. Prepare: backups send prepare messages to everyone (a vote). Prepared means pre-prepare plus 2f matching prepares.
4. Commit: replicas send commit messages. Committed with 2f + 1 commits, then the request is executed.
5. Reply: replicas send the result to the client.

Quorum is 2f + 1. Any two quorums share at least one correct node. f + 1 is not enough because all of them could be faulty.
If the primary fails, a timer expires and backups start a view change to choose a new primary.

### Raft
Definition: Raft is a consensus algorithm for crash faults. It is easier to understand than Paxos and is used by the Hyperledger Fabric ordering service. It does not handle Byzantine faults.

Nodes are in one of three states: leader, follower, candidate.
1. Leader election: if a follower gets no heartbeat before the election timeout, it becomes a candidate and asks for votes. A majority makes it the leader.
2. Log replication: the leader adds client requests to its log and copies them to followers.
3. Commit: once a majority has the entry, it is committed and applied.
Majority = floor(n/2) + 1. With 5 nodes the majority is 3, so 2 crashes are tolerated.

### PBFT vs Raft
- PBFT handles Byzantine faults (3f + 1 nodes). Raft handles only crash faults (2f + 1).
- PBFT has three message phases and more communication. Raft is simpler (leader and log).
- PBFT suits consortium networks with untrusted members. Raft suits trusted setups or ordering.

### Paxos (crash fault tolerant)
Roles: proposer, acceptor, learner. Steps: prepare, promise, accept request, accept. The value is decided when a majority accepts. Liveness is not guaranteed (two proposers can keep competing). It cannot handle Byzantine nodes.

### Permissionless vs permissioned
- Permissionless: open to anyone, anonymous, PoW or PoS, many nodes, low throughput, native coins.
- Permissioned: known members, Raft or PBFT, fewer nodes, high throughput, any kind of asset.

### Extra (NPTEL, learn the definition only)
- Bitcoin-NG: key blocks (made by PoW) elect a leader, and the leader makes many micro blocks. Gives higher throughput.
- ByzCoin: combines PoW with PBFT using collective signing (CoSi).
- Algorand: a random small committee is picked by cryptographic sortition (VRF) and agrees by Byzantine agreement. No mining.
- CoSi: many witnesses sign a message together using a tree and a Schnorr multi-signature.

---

## Week 8: Smart Contract Hands-On I (Ethereum and Solidity)

This week holds the full notes on Ethereum, smart contracts, EVM, gas and Solidity.

### Smart contract
Definition: A smart contract is a program deployed on a blockchain that automatically executes predefined rules when conditions are met, without a trusted intermediary.
Example: if payment is received, transfer the digital asset and record the transaction.
Why a blockchain and not a normal cloud server: on a cloud server you must trust the owner, inputs cannot be verified and a user can deny actions. On a blockchain the state of execution is stored on the chain so everyone can verify it.

### Ethereum
Definition: Ethereum is a blockchain platform that supports both cryptocurrency and programmable applications (smart contracts and DApps). It was launched in July 2015. Its currency is ether (ETH). Bitcoin is mostly money, Ethereum is a programmable blockchain.

Ether (ETH) is used for transaction fees, paying gas, transferring value and using smart contracts. 1 ether = 10^18 wei.

### EVM (Ethereum Virtual Machine)
Definition: The EVM is the environment in which Ethereum smart contracts run. It executes contract instructions, keeps execution deterministic across all nodes and updates the blockchain state.
Deterministic means the same input and the same state always give the same output on every node. Example: balance = 100, send 20, every node must get 80. If one node got 90, the blockchain would become inconsistent.

### Gas, gas price, Gwei and fee
Definition: Gas measures the computational effort needed to run a transaction or contract. Simple operations use less gas, complex operations use more. It pays the network participants and stops infinite or very expensive computation.

Transaction fee = gas used x gas price.

Gwei: a small unit of ETH used for gas prices. 1 ETH = 10^9 Gwei, so 1 Gwei = 10^-9 ETH.
Example: gas used = 50,000 and gas price = 20 Gwei. Fee = 50,000 x 20 = 1,000,000 Gwei = 1,000,000 / 10^9 = 0.001 ETH.

Reading data is free (a call). Changing data is a transaction and costs gas. Test networks give free test ether from a faucet.

### Solidity and contract flow
Definition: Solidity is a programming language for writing Ethereum smart contracts. It is compiled to bytecode which the EVM runs.

Flow: write Solidity code, compile, generate bytecode and ABI (ABI describes the functions), deploy to Ethereum (the contract gets an address), call functions through transactions or read-only calls, state changes are recorded on the blockchain.

Tools:
- Remix IDE: online editor to write, compile, deploy and test.
- MetaMask: wallet that connects to the blockchain and authorizes transactions.
- Ganache: local test blockchain (older tool, now Anvil or Hardhat are used).
- geth: Ethereum client. web3.js: JavaScript library to talk to Ethereum.
Remix VM (Cancun) is a test blockchain in the browser, so no real ether is needed.

### Solidity keywords
- `pragma solidity ^0.8.20;` sets the compiler version (0.8.20 or later compatible, below 0.9.0).
- `contract` is like a class. `constructor` runs once at deployment.
- `public` creates a free getter and lets anyone call it. `view` only reads. `pure` neither reads nor changes the state.
- `msg.sender` is the caller's address. `msg.value` is the ether sent (in wei). `payable` allows receiving ether.
- `require` checks a condition and stops if false. `modifier` adds a condition to a function.
- `memory` is temporary storage. `struct` groups data. `mapping` stores key-value data. `uint` is a non-negative whole number.

### Programs (learn to write these by hand)

HelloWorld:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract HelloWorld {
    string public message = "Hello, Blockchain!";
}
```

Message (set and read):

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Message {
    string public message;

    function setMessage(string memory newMessage) public {
        message = newMessage;
    }
}
```

Reading `message` first gives an empty string. After setMessage("Blockchain is Secure") it returns that text.

AgeCheck:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract AgeCheck {
    function checkAge(uint age) public pure returns (string memory) {
        if (age >= 18) {
            return "Eligible to vote";
        } else {
            return "Not eligible to vote";
        }
    }
}
```

Owner:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Owner {
    address public owner;

    constructor() {
        owner = msg.sender;
    }
}
```

Student record:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract StudentRecord {
    struct Student {
        uint256 rollNo;
        string name;
        uint256 marks;
    }

    mapping(uint256 => Student) public students;
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner allowed");
        _;
    }

    function addStudent(uint256 _rollNo, string memory _name, uint256 _marks) public onlyOwner {
        require(_marks <= 100, "Invalid marks");
        students[_rollNo] = Student(_rollNo, _name, _marks);
    }

    function getStudent(uint256 _rollNo) public view returns (uint256, string memory, uint256) {
        Student memory s = students[_rollNo];
        return (s.rollNo, s.name, s.marks);
    }
}
```

Simple bank:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleBank {
    mapping(address => uint256) public balances;

    function deposit() public payable {
        require(msg.value > 0, "Deposit must be positive");
        balances[msg.sender] += msg.value;
    }

    function withdraw(uint256 amount) public {
        require(balances[msg.sender] >= amount, "Insufficient balance");
        balances[msg.sender] -= amount;
        (bool success, ) = payable(msg.sender).call{value: amount}("");
        require(success, "Transfer failed");
    }

    function getBalance() public view returns (uint256) {
        return balances[msg.sender];
    }
}
```

This is a teaching example. Real contracts need protection against reentrancy and security audits.

Certificate registry:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract CertificateRegistry {
    struct Certificate {
        string studentName;
        bytes32 certificateHash;
        address issuer;
    }

    address public university;
    mapping(uint256 => Certificate) public certificates;

    constructor() {
        university = msg.sender;
    }

    modifier onlyUniversity() {
        require(msg.sender == university, "Only university allowed");
        _;
    }

    function storeCertificate(uint256 id, string memory name, bytes32 hash) public onlyUniversity {
        certificates[id] = Certificate(name, hash, msg.sender);
    }

    function updateCertificateHash(uint256 id, bytes32 newHash) public onlyUniversity {
        require(certificates[id].issuer != address(0), "Not found");
        certificates[id].certificateHash = newHash;
    }

    function verifyCertificate(uint256 id, bytes32 hash) public view returns (bool) {
        return certificates[id].certificateHash == hash;
    }
}
```

### Practical: deploy in Remix
1. Open Remix IDE and create a file, for example StudentRecord.sol.
2. Write the contract.
3. Open the Solidity Compiler tab, choose version 0.8.20 or later, and compile (green tick).
4. Open Deploy and Run Transactions, choose Remix VM, and click Deploy.
5. Expand the deployed contract.
6. Enter roll number, name and marks and run addStudent().
7. Run getStudent() to read the data.
Outcome: you see contract creation, compilation, deployment, transactions, function calls and state change.

---

## Week 9: Hyperledger Fabric (Permissioned Smart Contracts)

Definition: Hyperledger Fabric is an open-source, permissioned, modular enterprise blockchain platform from the Linux Foundation. It has no built-in cryptocurrency. Smart contracts are called chaincode and are written in Go, Java or Node.js.

Simple idea: Fabric is a blockchain for companies. Only known, approved members join, and different groups can have their own private ledgers.

Architecture:
- Organization: a member company.
- Peer: a node of an organization. It keeps the ledger and runs chaincode.
- Ordering service (orderer): orders transactions and makes blocks. Raft is the default (see Week 7).
- Chaincode: the smart contract.
- Certificate Authority (CA): issues certificates (identities).
- Membership Service Provider (MSP): manages identities and who is allowed in.
- Ledger: the blockchain plus the world state (current values).
- Channel: a private ledger shared by only some organizations.

Transaction flow (execute, order, validate):
1. The client sends a proposal to the endorsing peers.
2. The peers run (simulate) it and return endorsements.
3. The client sends the endorsed transaction to the ordering service.
4. The orderer orders transactions into a block and sends it to all peers.
5. Peers validate and commit the block, and the world state is updated.

Chaincode functions: `PutState(key, value)` writes to the world state and `GetState(key)` reads from it. `evaluateTransaction` is for queries and `submitTransaction` changes the ledger (used in applications).

Student record chaincode in Go (corrected):

```go
package main

import (
    "encoding/json"
    "fmt"
    "github.com/hyperledger/fabric-contract-api-go/contractapi"
)

type SmartContract struct {
    contractapi.Contract
}

type Student struct {
    RollNo string `json:"rollNo"`
    Name   string `json:"name"`
    Marks  int    `json:"marks"`
}

func (s *SmartContract) AddStudent(ctx contractapi.TransactionContextInterface,
    rollNo string, name string, marks int) error {
    if marks < 0 || marks > 100 {
        return fmt.Errorf("invalid marks")
    }
    student := Student{RollNo: rollNo, Name: name, Marks: marks}
    data, err := json.Marshal(student)
    if err != nil {
        return err
    }
    return ctx.GetStub().PutState(rollNo, data)
}

func (s *SmartContract) GetStudent(ctx contractapi.TransactionContextInterface,
    rollNo string) (*Student, error) {
    data, err := ctx.GetStub().GetState(rollNo)
    if err != nil {
        return nil, err
    }
    if data == nil {
        return nil, fmt.Errorf("student not found")
    }
    var student Student
    if err := json.Unmarshal(data, &student); err != nil {
        return nil, err
    }
    return &student, nil
}

func main() {
    chaincode, err := contractapi.NewChaincode(&SmartContract{})
    if err != nil {
        panic(err)
    }
    if err := chaincode.Start(); err != nil {
        panic(err)
    }
}
```

Ethereum vs Hyperledger Fabric:
- Ethereum is permissionless. Fabric is permissioned.
- Ethereum has ether and gas. Fabric has no native coin and no gas.
- Ethereum contracts use Solidity on the EVM. Fabric chaincode uses Go, Java or Node.js in containers.
- Ethereum uses PoW or PoS. Fabric uses pluggable consensus such as Raft.
- Ethereum is slower and public. Fabric is faster with private channels.

Other Hyperledger projects: Sawtooth (PoET), Indy (identity), Aries (credential exchange), Burrow (runs EVM contracts), Cello and Explorer (tools).

Applications: supply chain, healthcare records, banking and finance between known institutions.

---

## Week 10: Decentralized Identity Management

Definition: Digital identity is the set of attributes (name, ID, email, degree) that identify a person online. Decentralized identity management lets the user control and prove their identity without relying on one central authority.

Problem with centralized identity: one database holds everything, so one breach exposes many users. Single Sign-On (SSO) is convenient but still centralized.

### Key concepts
- Decentralized Identifier (DID): a unique identifier that needs no central registry. Format: did:method:identifier (for example did:example:123). It resolves to a DID document that has public keys and service endpoints.
- Verifiable Credential (VC): a digital credential (degree, licence) with claims and the issuer's signature that can be verified electronically.
- Self-Sovereign Identity (SSI): the user owns and controls their identity and decides what to share, when and with whom.
- Digital wallet: an app that stores keys and credentials and lets the user control and share them. (The same word is used for a Bitcoin or Ethereum wallet, which stores keys for signing transactions.)

Roles: issuer (creates the VC, for example a university), holder (keeps it, the student), verifier (checks it, the employer). A verifiable presentation is what the holder shows to the verifier, and can show only part of a credential.

### Role of blockchain
Blockchain gives tamper-resistant records, public-key registration and checking, decentralized trust, revocation references, verification of identity transactions and auditability. Sensitive personal data should not be stored on a public blockchain. The credential stays with the user, while hashes, public keys or references go on the chain.

### Cryptography in identity
The university creates the credential, hashes it, signs it with its private key and gives it to the student. The employer gets the university's public key, verifies the signature, and checks validity, issuer trust and revocation. If the credential is changed after signing, verification fails. For signatures see Week 3.

### Practical: sign a digital credential in Python

```python
import json
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

credential = {
    "student_name": "Rahul Sharma",
    "degree": "B.Tech CSE",
    "university": "ABC University",
    "year": 2026
}
message = json.dumps(credential, sort_keys=True).encode()

pss = padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=padding.PSS.MAX_LENGTH)
signature = private_key.sign(message, pss, hashes.SHA256())
print("Credential issued successfully")

try:
    public_key.verify(signature, message, pss, hashes.SHA256())
    print("Credential is authentic")
except Exception:
    print("Credential is NOT authentic")
```

Install first with `pip install cryptography`. This is a simple demo, not a full W3C credential system.

Applications: student degrees, driving licence, healthcare records, employee verification, KYC.
Advantages: user-controlled identity, less dependence on central databases, easier verification, portable credentials.
Challenges: key loss and recovery, different DID methods, privacy and regulation, revocation, adoption, easy-to-use wallets.

Hyperledger Indy is a ledger built for identity. Hyperledger Aries lets agents exchange credentials peer to peer.

---

## Week 11: Blockchain Interoperability

Definition: Interoperability is the ability of different blockchains to exchange assets or data and work together without changing their own protocols.

Simple idea: each blockchain is like an island. Interoperability builds bridges between the islands.

Need: share information between networks, move assets across chains, help organizations collaborate, avoid isolated ecosystems, support enterprise integration and cross-chain apps.

Types:
1. Cross-chain communication (messages between chains).
2. Cross-chain asset transfer (moving tokens).
3. Cross-chain data sharing (sharing verified data).
4. Hybrid interoperability (a mix).

Techniques:
- Blockchain bridges: lock the asset on one chain and issue (mint) an equivalent token on the other (lock and mint).
- Notary schemes: a trusted group confirms events on one chain for another.
- Relays: pass block or proof information between chains.
- Hashed Time-Locked Contracts (HTLC): atomic exchange without a trusted third party.

### HTLC and atomic swap
Atomicity means all steps happen or none do.
- Hash lock: funds are locked with h = H(x) and released only when the secret x is revealed.
- Time lock: if the secret is not shown before the timeout, the funds go back.
- HTLC = hash lock + time lock.

Swap (Alice has BTC, Bob has ETH):
1. Alice picks a secret x and computes h = H(x).
2. Alice locks BTC for Bob with hash h and a long timeout (4 delta).
3. Bob locks ETH for Alice with the same hash h and a shorter timeout (2 delta).
4. Alice reveals x to take the ETH. Now x is public.
5. Bob uses x to take the BTC.
If something goes wrong, both contracts time out and each person gets their own funds back.
Why Bob's timeout is shorter: if Alice's expired first she could take her BTC back and still use x to claim Bob's ETH.

Platforms: Polkadot (relay chain with parachains), Cosmos (hub and zones, IBC protocol), Chainlink CCIP (cross-chain messaging).

Advantages: data exchange between networks, asset mobility, less isolation, better enterprise integration, cross-chain apps.
Challenges: different consensus and transaction formats, security weaknesses in bridges, trust, regulation, finality across chains, delays.

---

## Week 12: Blockchain Applications

### Applications
- Supply chain: track goods from source to customer, detect fakes, IoT sensors can trigger contracts.
- Healthcare: share patient records safely between hospitals with an access log (data off-chain, hash on-chain).
- Banking and finance: faster cross-border payments, trade finance, KYC, fewer intermediaries.
- Education: tamper-proof degrees and certificates.
- E-governance: land records, certificates, tax (GST), transparent services.
- Voting: transparent, tamper-resistant vote records with verified voters.
- IoT: secure device identity and data logging.
- Cybersecurity: secure identity management, data integrity, access control, audit logs, software and document verification.
- Real estate: property records, fractional ownership and faster trading.

### Certificate verification system (assignment topic)
- On-chain: certificate hash, ID, issuer address, revocation status.
- Off-chain: the certificate file and personal data.
- The employer hashes the certificate received and compares it with the hash on the chain. If they match, the certificate was not changed.
- If a student edits the certificate, the hash will not match.
- Limitations: personal data on a public chain cannot be deleted (privacy), cost, and key management.

### When not to use blockchain (NPTEL)
Use blockchain only when there is a real business problem, a network of participants and a need for trust. If a trusted central authority exists, a normal database is usually better. Example: land records, where the government must control ownership anyway.

### Challenges of adoption
1. Scalability: limited transactions per second.
2. Energy consumption: PoW uses a lot of power.
3. Privacy: public chains expose transaction data.
4. Regulation: laws must be followed.
5. Storage: the ledger keeps growing.
6. Interoperability: platforms may not talk to each other.
7. Security: contract bugs, stolen keys, bridge attacks.
8. Adoption: technical, operational and cost barriers.

### Mini project ideas
Certificate verification, medicine tracking, voting system, healthcare record management, decentralized identity system, file integrity verification.

---

## Last-minute numbers

- SHA-256 output 256 bits. Collision effort 2^128.
- Block time 10 minutes. Difficulty changes every 2016 blocks. Halving every 210,000 blocks. Supply under 21 million. 6 confirmations.
- Crash faults 2f + 1 nodes. Byzantine faults 3f + 1 nodes. PBFT quorum 2f + 1. Raft majority floor(n/2) + 1.
- Bitcoin about 4.6 tps, Ethereum about 15 tps, Visa about 1,700 tps.
- 1 ETH = 10^9 Gwei = 10^18 wei. Fee = gas used x gas price.
