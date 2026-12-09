---
title: Blockchain and its Applications - Final Written Exam
aliases:
  - Blockchain Final Exam
  - Blockchain Master Revision
tags:
  - blockchain
  - mtech
  - exam
  - revision
---

# Blockchain and its Applications - Final Written Exam

> [!info] How to study this note
> - **First pass:** read the definition, simple idea and working of each topic.
> - **Second pass:** close the note and recall the steps, draw the diagrams and reproduce the comparison tables.
> - **Final pass:** jump to [[#Rapid revision - formulas and numbers]] and [[#Written exam question bank]].
> - The main chapters cover the teacher-aligned syllabus. The advanced NPTEL material and practical programs are kept separately so you can revise theory first.

> [!tip] How to write for marks
> **2 marks:** definition + one example or key point.  
> **5 marks:** definition + working (4–5 points) + diagram/example.  
> **10 marks:** definition + architecture/working + diagram + advantages, limitations and example.  
> This is a suggested answer-writing structure, not an official marking scheme.

## Study map - Week 1 to Week 12

| Teacher's week | Topics | Read |
|---|---|---|
| 1 | Introduction, types, decentralization | [[#1. Blockchain foundations]] |
| 2 | Bitcoin architecture, digital cash, wallet | [[#3. Bitcoin and mining]] |
| 3 | Hash, Merkle tree, RSA, transaction | [[#2. Cryptography]] and [[#3. Bitcoin and mining]] |
| 4 | Ethereum, DApps | [[#6. Ethereum and smart contracts]] |
| 5 | EOA, contract accounts, storage | [[#6. Ethereum and smart contracts]] |
| 6 | PoW, PoS, mining, attacks | Chapters 3, 4 and 7 |
| 7 | PBFT, Raft, Paxos | [[#5. Permissioned consensus]] |
| 8 | Solidity and deployment | [[#6. Ethereum and smart contracts]], [[#Appendix A - Practical programs]] |
| 9 | Fabric and chaincode | [[#8. Hyperledger Fabric]] |
| 10 | Identity, DID, VC | [[#9. Decentralized identity]] |
| 11 | Interoperability, HTLC | [[#10. Interoperability]] |
| 12 | Applications and challenges | [[#11. Applications and challenges]] |

---

## 1. Blockchain foundations

> **Exam definition:** Blockchain is a decentralized, immutable, append-only, public ledger. It is a distributed digital ledger that records transactions securely, transparently and in a tamper-resistant way. Copies of the ledger are kept by many nodes instead of one central authority.

**Understand it:** imagine one big notebook that everyone has an identical copy of. Anyone can add a new page, nobody can tear out or edit an old page, and everybody can check it.

**Meaning of the words:**
- Decentralized: no single owner or controller.
- Immutable: stored data cannot be changed easily.
- Append-only: only new data can be added.
- Public: everyone can see and verify (depends on blockchain type).

**Key concepts:**
- Block: a group of transactions with a timestamp and a hash.
- Chain: blocks joined using hashes.
- Distributed ledger: the same ledger is kept on many nodes.
- Transparency and traceability: transactions can be verified by nodes.

### Blockchain vs conventional centralized database

| Basis | Blockchain | Centralized database |
|---|---|---|
| Control | Shared among participants | Central authority |
| Updates | Append-only transaction history | Authorized updates and deletes |
| Trust | Consensus and cryptography | Trust in administrator |
| Performance | Consensus and replication overhead | Usually simpler and faster |
| Best use | Multiple parties need shared verifiable history | A trusted authority already exists |

### Components and generations

Components: distributed ledger, peer-to-peer network, blocks, consensus mechanism, cryptography (hash and digital signature).

Consensus: the process by which all nodes agree on one version of the ledger without a central authority. It keeps all copies the same and stops double spending (spending the same coin twice).

**Types of blockchain:**
- Public: open to anyone (Bitcoin, Ethereum).
- Private: only authorized participants.
- Consortium or federated: controlled by a group of organizations.
- Hybrid: mix of public and private.
Another way to say it: permissionless (anyone can join) and permissioned (only known, approved members can join).

Decentralization (NPTEL): a network of players who each have their own interest and do not trust each other but want a common goal. Example: oil companies in a supply chain are competitors but must share data, so no one company can run the database. Blockchain gives trustless decentralization.

Three myths: blockchain is not the same as Bitcoin (Bitcoin is one application), it does not solve every problem (no free lunch, always compare pros and cons), and it is not just a distributed database.

Generations: 1.0 cryptocurrency (Bitcoin), 2.0 smart contracts (Ethereum), 3.0 enterprise and permissioned (Hyperledger).

Advantages: decentralization, data integrity, transparency, traceability, fewer intermediaries, resistance to unauthorized change.

**Three pillars (NPTEL):** distributed systems (consensus), cryptography (hashes and signatures), economic model (incentives).

**Petroleum supply chain example:** upstream producers and downstream refiners compete but need to coordinate. A shared append-only signed ledger makes records auditable without appointing one competitor as the central operator.

> [!summary] Recall trigger
> Blockchain ≠ Bitcoin. Shared ledger + cryptography + consensus. Ask who needs to trust whom.

---

## 2. Cryptography

### Cryptographic hash function
> **Exam definition:** A cryptographic hash function takes input of any size and gives a fixed-size output called the message digest. SHA-256 gives 256 bits (64 hex digits).

**Understand it:** a hash is like a fingerprint of data. The same data gives the same fingerprint. Change one letter and the fingerprint becomes completely different.

**Properties:**
- Deterministic: same input, same output.
- Pre-image resistance (one-way): given a hash, finding an input that produces it is computationally infeasible.
- Second pre-image resistance: given one input, finding a different input with the same hash is computationally infeasible.
- Collision resistance: finding any two different inputs with the same hash is computationally infeasible (collisions can exist).
- Avalanche effect: a tiny change in input changes the whole hash.
- Puzzle friendly: finding a nonce to reach a target hash needs trial and error (this is the base of mining).

Example: "Alice pays Bob Rs 500" and "Alice pays Bob Rs 500." (with a full stop) give completely different hashes. A toy hash H(x) = (3x + 7) mod 100 gives H(15) = 52, H(27) = 88, H(100) = 7, H(28) = 91.

Collision effort for an n-bit hash is about 2^(n/2), so for SHA-256 it is 2^128, which is practically impossible.

### SHA-256 working (write in steps)

1. If the original message has length $l$ bits, append `1` followed by $k$ zeros such that $l+1+k \equiv 448 \pmod{512}$.
2. Append the 64-bit representation of the original length.
3. Divide the padded message into 512-bit blocks; each contains sixteen 32-bit words.
4. Starting from fixed $H_0$, process each block: $H_i=C(M_i,H_{i-1})+H_{i-1}$ (word addition modulo $2^{32}$).
5. The final $H_n$ is the 256-bit digest.

| Hashing pattern | Expression |
|---|---|
| Independent | `H(a), H(b)` |
| Repeated | `H(H(a))` |
| Combined | `H(a ∥ b)` |
| Sequential | `H(H(a) ∥ b)` |
| Hierarchical | `H(H(a) ∥ H(b))` |

Hierarchical hashing is the basis of Merkle trees.

Uses: message digest (compare short hashes instead of long documents) and commitment (publish a hash now, reveal the data later).

### Hash pointer, nonce, hash chain
- Hash pointer: a pointer to the data plus the hash of that data. It lets you check that the data was not changed.
- Nonce: a number used once. A miner changes the nonce until the hash meets the target (for example, a required number of leading zeros).
- Hash chain: blocks linked by storing the hash of the previous block.

### Merkle tree
> **Exam definition:** A Merkle tree is a binary tree of hashes. Leaves are hashes of transactions. Each parent is the hash of its two children. The top is the Merkle root, which is stored in the block header.

```
                 Root = H(A || B)
                  /             \
         A = H(h1 || h2)    B = H(h3 || h4)
            /      \           /      \
          h1        h2       h3        h4
        H(T1)     H(T2)    H(T3)     H(T4)
```

Use: a transaction can be verified quickly without the whole block, and any change in any transaction changes the root.

### RSA and public key cryptography
Symmetric cryptography uses one shared key. Asymmetric (public key) cryptography uses a key pair: the public key is for everyone and the private key is only for the owner. For confidentiality, encrypt using the receiver’s public key and decrypt using the receiver’s private key.

**RSA key generation:**
1. Choose two large primes p and q.
2. n = p x q.
3. phi = (p - 1)(q - 1).
4. Choose e with gcd(e, phi) = 1.
5. Find d with d x e = 1 mod phi.
Public key (e, n). Private key (d, n). Encryption C = m^e mod n. Decryption m = C^d mod n.
**Worked numerical (from the notes):**
- $p=17, q=11$; $n=17\times11=187$.
- $\phi(n)=16\times10=160$.
- Choose $e=7$ because $\gcd(7,160)=1$.
- Find $d=23$ since $7\times23=161\equiv1\pmod{160}$.
- Public key $(7,187)$; private key $(23,187)$.
- Encrypt $m=88$: $C=88^7\bmod187=11$.
- Decrypt: $m=11^{23}\bmod187=88$.

### Digital signature
> **Exam definition:** A digital signature is a code attached to a message that proves who sent it (authentication), that it was not changed (integrity), and that the sender cannot deny it (non-repudiation).

**Working (lecture's simplified RSA-style explanation):**
1. Sender calculates the digest `H(M)`.
2. Sender signs the digest using their private key, producing signature `S`.
3. Sender sends the message and signature `(M, S)`.
4. Receiver uses the sender's public key to verify the signature against the digest of the received message.
5. If verification succeeds, the message is authentic and has not been modified.

```text
Sender:   Message → Hash → Sign with private key → Signature
Receiver: Message → Hash ─┐
          Signature ──────┴→ Verify with sender's public key
```

If the amount changes from Rs 10,000 to Rs 50,000, the hash changes, so verification fails.

**Toy arithmetic illustration (not real RSA or ECDSA):** hash = 23, private key = 17, signature = 23 x 17 mod 100 = 91. In this toy scheme, the verification multiplier is the inverse of 17 mod 100, which is 53. Check: 91 x 53 mod 100 = 23, which matches the hash, so the signature is valid.

Bitcoin uses ECDSA (elliptic curve signatures).

> [!summary] Recall trigger
> Hash = integrity; signature = authentication + integrity + non-repudiation; Merkle root = commitment to transactions.

---

## 3. Bitcoin and mining

> **Exam definition:** Bitcoin is a decentralized digital currency that uses blockchain to record transactions without a central bank. It was introduced in 2008 by Satoshi Nakamoto, and the first block (genesis block) was mined on 3 January 2009.

**Understand it:** Bitcoin is the first and most famous application of blockchain. Blockchain is the technology, Bitcoin is one use of it.

### Before Bitcoin (NPTEL)
- eCash (David Chaum, 1983): money signed by a bank using a blind signature. Failed because the bank was needed for every payment.
- b-money (Wei Dai) and Bit Gold (Nick Szabo): early ideas using puzzles, but verification still needed a central party.
- Blind signature: the signer verifies the person but never sees the content (like carbon paper).
- Bitcoin solved double spending without a central bank.

### Wallet, keys and address
- Wallet: software or hardware that stores your keys (not the coins themselves) and lets you sign and send transactions. Examples: Bitcoin wallets, MetaMask. The same idea is used for identity wallets that hold credentials.
- Private key: authorizes transactions and must be kept secret. Owning a bitcoin means holding the private key. If the key is lost, the coins are lost.
- Public key and address: used to receive funds. In the P2PKH example, an address is derived from a public-key hash. People use a new key pair for each payment, so Bitcoin is pseudo-anonymous.

### Block structure
A block has two parts:
- Block header: version, previous block hash, Merkle root, timestamp, difficulty bits (target), nonce.
- Block body: list of transactions.

The lecture uses a 1 MB block-size model for its calculations. The block hash is the hash of the header. The difficulty bits give the target: target = coefficient x 2^(8 x (index - 3)). To verify a block, recompute the header hash and compare it with the target. Finding the nonce is hard, checking it is easy.

### Why the blockchain is tamper-resistant
```text
Block 1  ←  Block 2  ←  Block 3  ←  Block 4
             prev H1     prev H2     prev H3
```
Each arrow represents a previous-block hash reference. If a transaction in Block 2 is changed: the transaction changes, the Merkle root changes, the Block 2 hash changes, Block 3's stored previous hash no longer matches, and everything after it becomes invalid. The attacker would have to redo the work for every later block while the honest network keeps adding blocks.

### Transaction and UTXO
A transaction has inputs (references to earlier unspent outputs), outputs (amount and receiver) and a digital signature.

UTXO means Unspent Transaction Output. Bitcoin does not keep account balances. A transaction uses earlier UTXOs as inputs and creates new UTXOs as outputs. A UTXO can be spent only once.
Example (ignoring fees):

```text
Input: Alice's 10 BTC UTXO
            |
        Transaction
        /         \
  Bob: 6 BTC     Alice: 4 BTC (change)
```
Both outputs become new UTXOs. The original 10 BTC UTXO is spent.

Transaction verification: nodes check the format, the signature, that the referenced UTXOs exist, that they are not already spent, and that protocol rules are followed.

### Bitcoin script
scriptPubKey (the lock, in the output) and scriptSig (the unlock, in the input) must run together to TRUE. The script is stack-based, simple and has no loops.

P2PKH (pay to public key hash): `<sig> <pubKey> OP_DUP OP_HASH160 <pubKeyHash> OP_EQUALVERIFY OP_CHECKSIG`
- OP_DUP copies the public key. OP_HASH160 hashes it.
- OP_EQUALVERIFY checks that it equals the address hash, otherwise the script fails.
- OP_CHECKSIG checks that the signature is valid for that public key.

### Miners and mining
> **Exam definition:** Miners are participants who collect pending transactions, verify them, build a candidate block, solve a cryptographic puzzle, broadcast the block, and earn the block reward plus transaction fees.

**Mining step by step (Alice pays Bob):**
1. Alice creates the transaction and signs it with her private key.
2. It is broadcast to the network.
3. Nodes verify it (valid signature, enough coins, not already spent).
4. Miners put valid transactions into a candidate block.
5. Proof of Work: the miner keeps changing the nonce and hashing the header until Hash(header) is less than or equal to the target.
6. The winner broadcasts the block.
7. Other nodes verify the transactions and the proof of work.
8. The block is added and miners start the next one.
Think of it as a lottery based on computing power.

### Proof of Work (PoW)
> **Exam definition:** Proof of Work is a consensus method where miners compete to solve a hard computational puzzle. The first valid solution lets the miner propose the next block. The solution is the proof that work was done. It is difficult to find and easy to verify. It is also called Nakamoto consensus.

Analogy: find a number between 0 and 1,000,000 whose hash starts with five zeros. It is hard to find, but one hash check proves it.

Why it secures Bitcoin: to change an old block, an attacker must redo the proof of work of that block and every later block while keeping up with the honest network.

Safety and liveness: safety means the output is correct, liveness means the output arrives in finite time. PoW prefers liveness over safety, so there is no immediate finality. Finality comes eventually.

### Network, forks and confirmations
- Bitcoin nodes form a peer-to-peer network. A new transaction or block is passed from node to node (flooding). A new node asks a seed node for addresses to connect to.
- Fork: two miners solve a block at almost the same time, so the chain splits. Nodes follow the valid chain with the most cumulative proof of work (called the longest-chain rule in the lectures); the losing branch is discarded.
- Confirmation: the lecture recommends waiting for six confirmations; this reduces the risk of reversal but is not absolute finality.
- Double spending is prevented by validation by all nodes, the longest chain rule and waiting for confirmations.

### Key numbers
- Block time is about 10 minutes. Difficulty changes every 2016 blocks (about 2 weeks).
- Reward halves every 210,000 blocks (about 4 years): 50, 25, 12.5, 6.25, 3.125 BTC. Total supply is just under 21 million. The last coin is mined around 2140, after which miners earn only fees.
- Miners join mining pools (many miners share the reward), because special hardware (ASICs) and electricity are costly. Only the winner is paid, so the other miners' work is wasted.

### Limitations of PoW
It needs a very large network, has low throughput, wastes work, and uses a lot of energy.
Bitcoin TPS: 1,048,576 bytes per block / 380 bytes per transaction gives about 2,759 transactions per block. 2,759 / 600 seconds gives about 4.6 tps. Ethereum is about 15 tps and Visa about 1,700 tps.

**Difficulty-bits numerical (NPTEL):** `0x170e2632` → index `0x17 = 23`, coefficient `0x0e2632 = 927282`. Substitute into `target = 927282 × 2^(8 × (23 − 3)) = 927282 × 2^160`.

**Safety distinction (lecture):** PoW maintains validity of accepted blocks (Safety 1) and progress (liveness), but not immediate agreement on a single block (Safety 2). Competing valid blocks may coexist temporarily.

> [!summary] Recall trigger
> UTXO → sign → validate → mine → broadcast → confirmations. Remember six header fields.

---

## 4. Permissionless consensus

A permissionless blockchain is one where anyone can join, send transactions and take part in consensus (Bitcoin, Ethereum). It assumes more than 50% of the power belongs to honest nodes, so the network must be large.

### Proof of Stake (PoS)
> **Exam definition:** In PoS, validators are chosen to create and validate blocks according to the coins they stake (lock). Honest validators earn rewards. Validators who cheat lose part of their stake (slashing).

Illustrative proportional-selection example: stakes of 50, 30 and 20 coins give chances of 50%, 30% and 20%. Actual validator selection depends on the protocol.
Advantages: low energy, no special hardware. Disadvantages: rich holders get more power, slashing risk.
Ethereum launched with PoW and moved to PoS in September 2022.

PoW vs PoS: PoW needs computing power and a lot of energy. PoS needs coins and very little energy. A PoW attack needs 51% of the hash power. PoS attacks depend on control of stake; the exact threshold depends on the protocol (see source cautions).

### Other methods
- Delegated Proof of Stake (DPoS): token holders vote for a few delegates who make blocks. Fast but less decentralized.
- Proof of Authority (PoA): a few known, approved validators make blocks. Fast, used in test networks (Rinkeby, Goerli).
- Proof of History (PoH): a chain of hashes acts as a clock to order events (Solana).
- Proof of Burn (PoB): miners burn coins to earn the right to mine.
- Proof of Elapsed Time (PoET): each node waits a random time and the first to finish leads. It needs trusted hardware (Intel SGX). Used in Hyperledger Sawtooth.

| Comparison | PoW | PoS |
|---|---|---|
| Selection resource | Computing power | Staked coins |
| Participant | Miner | Validator |
| Energy use | High | Lower |
| Incentive | Block reward and fees | Rewards; penalties for misconduct |
| Main concern | Mining concentration | Stake concentration |

> [!summary] Recall trigger
> PoW = work; PoS = stake; PoB = burn; PoET = wait; DPoS = delegates; PoA = authority.

---

## 5. Permissioned consensus

> **Exam definition:** A permissioned blockchain has participants who are known and authorized beforehand. Because the network is closed, message passing is possible, no mining is needed, and it gives low latency and high throughput.

Need: businesses want speed, privacy, known identities and control, which an open PoW network cannot give.

Comparison with open networks:
- Permissionless: open to anyone, anonymous, PoW or PoS, many nodes, low throughput, native coins.
- Permissioned: known members, Raft or PBFT, fewer nodes, high throughput, any kind of asset.

### Faults
- Crash fault: a node stops working.
- Byzantine fault: a node sends wrong or different messages to different nodes.
Minimum nodes under the fault models used in this course: crash faults require 2f + 1 nodes; Byzantine faults require 3f + 1 nodes.

### Distributed consensus, safety, liveness and FLP
| Term | Meaning |
|---|---|
| Synchronous | Message delivery has a known time bound |
| Asynchronous | No known bound on message delay |
| Validity | If every correct node proposes v, the decision is v |
| Agreement | No two correct nodes decide differently |
| Termination | Every correct node eventually decides |
| Safety | Nothing incorrect is decided |
| Liveness | Progress is eventually made |

**FLP impossibility:** a deterministic consensus algorithm cannot guarantee both safety and termination in a fully asynchronous system even with one crash fault.

**State machine replication (SMR):** each replica executes the same deterministic operations in the same agreed order, so correct replicas reach the same state.

Example: all replicas process T1 then T2 and reach S2. A faulty replica reports S3, but the correct replicas agree on S2.

### Byzantine generals (why 3f + 1)
Generals must attack together but some are traitors who send different messages. With 3f nodes the f faulty nodes can split the correct nodes into two groups, so neither has a majority. One extra node breaks the tie, so we need 3f + 1.

### PBFT (Practical Byzantine Fault Tolerance)
> **Exam definition:** PBFT is a consensus algorithm that tolerates Byzantine faults in asynchronous networks. It needs 3f + 1 nodes and gives safety first. One node is the primary (leader) and the rest are backups.

**Phases:**
1. Request: the client sends the request to the primary.
2. Pre-prepare: the primary gives a sequence number and sends it to all backups.
3. Prepare: backups send prepare messages to everyone (a vote). Prepared means pre-prepare plus 2f matching prepares.
4. Commit: replicas send commit messages. Committed with 2f + 1 commits, then the request is executed.
5. Reply: replicas send the result to the client.

The quorum is 2f + 1. Any two quorums share at least one correct node. A quorum of only f + 1 may contain f faulty nodes and just one honest node, so it cannot provide the required honest quorum intersection.
If the primary fails, a timer expires and backups start a view change to choose a new primary.

### Raft
> **Exam definition:** Raft is a consensus algorithm for crash faults. It is easier to understand than Paxos and is used by the Hyperledger Fabric ordering service. It does not handle Byzantine faults.

Nodes are in one of three states: leader, follower or candidate.
1. Leader election: if a follower gets no heartbeat before the election timeout, it becomes a candidate and asks for votes. A majority makes it the leader.
2. Log replication: the leader adds client requests to its log and copies them to followers.
3. Commit: once a majority has the entry, it is committed and applied.
Majority = floor(n/2) + 1. With 5 nodes the majority is 3, so 2 crashes are tolerated.

### Paxos
**Definition:** Paxos is a crash fault tolerant consensus algorithm that uses overlapping majorities to agree on a value.

Roles: proposer (suggests a value), acceptor (votes), learner (learns the chosen value).

1. **Prepare:** proposer sends a unique increasing proposal ID to acceptors.
2. **Promise:** acceptors promise to reject lower IDs and return any previously accepted ID and value.
3. **Accept request:** after a majority promises, propose the value with the highest previously accepted ID, or a new value if none exists.
4. **Accept:** acceptors accept unless they promised a higher ID. A majority accepting means the value is chosen.
5. Learners discover the chosen value.

**Safety:** overlapping majorities preserve an already chosen value. **Liveness:** competing proposers may repeatedly interrupt each other. Multi-Paxos repeats the protocol for a sequence of decisions. It does not tolerate Byzantine faults.

### PBFT vs Raft
- PBFT handles Byzantine faults (3f + 1 nodes). Raft handles only crash faults (2f + 1).
- PBFT has three message phases and more communication. Raft is simpler (leader and log).
- PBFT suits consortium networks with untrusted members. Raft suits trusted setups and ordering.

### Consensus comparison (written answer)

| Basis | Paxos | Raft | PBFT |
|---|---|---|---|
| Fault model | Crash | Crash | Byzantine |
| Minimum nodes | 2f + 1 | 2f + 1 | 3f + 1 |
| Quorum (minimum-size network) | f + 1 | f + 1 | 2f + 1 |
| Main mechanism | Prepare / accept | Leader election + replicated log | Pre-prepare / prepare / commit |
| Faulty leader | Competing proposals | Elect new leader | View change |
| Example | Replicated services | Fabric ordering | Consortium BFT |

**Numerical:** for 2 faulty nodes, CFT requires 5 nodes and a majority of 3; BFT requires 7 nodes and a PBFT quorum of 5. For n = 10 PBFT replicas, f = floor((10 − 1)/3) = 3; quorum = 7.

> [!summary] Recall trigger
> CFT = 2f + 1; BFT = 3f + 1; PBFT votes = 2f + 1. Paxos promises, Raft replicates, PBFT commits.

---

## 6. Ethereum and smart contracts

### Smart contract
> **Exam definition:** A smart contract is a program deployed on a blockchain that automatically executes predefined rules when conditions are met, without a trusted intermediary.

Example: if payment is received, transfer the digital asset and record the transaction.

Why a blockchain and not a normal cloud server: on a cloud server you must trust the owner, inputs cannot be verified, and a user can deny actions. On a blockchain the state of execution is stored on the chain, so everyone can verify it.

### Ethereum
> **Exam definition:** Ethereum is a blockchain platform that supports both cryptocurrency and programmable applications (smart contracts and DApps). It was launched in July 2015. Its currency is ether (ETH).

Ether (ETH) is used for transaction fees, paying gas, transferring value and using smart contracts. 1 ether = 10^18 wei.

Bitcoin vs Ethereum:
- Bitcoin is mainly digital money. Ethereum is a programmable blockchain.
- Bitcoin uses the UTXO model and a simple script. Ethereum uses accounts, global state and smart contracts.
- Bitcoin's currency is BTC. Ethereum's currency is ETH, which is also used to pay gas.

### EVM (Ethereum Virtual Machine)
> **Exam definition:** The EVM is the environment in which Ethereum smart contracts run. It executes contract instructions, keeps execution deterministic across all nodes, and updates the blockchain state.

Deterministic means the same input and the same state always give the same output on every node. Example: balance = 100, send 20, every node must get 80. If one node got 90, the blockchain would become inconsistent.

### Accounts
Ethereum has two types of accounts.
- Externally Owned Account (EOA): controlled by a user with a private key. It can start transactions and hold ETH, and it has no contract code. Example: the account you control with MetaMask. Think of it as your bank account plus password.
- Contract account: controlled by smart contract code. It holds code, state (storage) and ETH. It runs only when triggered by a transaction or another contract (like a vending machine: you send ETH, it checks and gives the item).

### State and persistent storage
Ethereum keeps a global state (unlike Bitcoin's UTXO model). It includes account balances, contract code and contract storage.

Persistent storage is data that survives beyond the current execution and is available for future transactions.
Example: a contract stores Student Name = "Rahul" and Marks = 85. These values stay on the blockchain after the function ends. If balance = 100 is changed to 150, then 150 stays stored for the next transaction.

### Gas, gas price, Gwei and fee
> **Exam definition:** Gas measures the computational effort needed to run a transaction or contract. Simple operations use less gas, complex operations use more. It pays the network participants and stops infinite or very expensive computation.

**Transaction fee = gas used × gas price** (use the effective gas price if one is specified).

Gwei is a small unit of ETH used for gas prices. 1 ETH = 10^9 Gwei, so 1 Gwei = 10^-9 ETH.
Example: gas used = 50,000 and gas price = 20 Gwei. Fee = 50,000 x 20 = 1,000,000 Gwei = 1,000,000 / 10^9 = 0.001 ETH.

Reading data is free (a call). Changing data is a transaction and costs gas. Test networks give free test ether from a faucet.

### Solidity and the contract flow
> **Exam definition:** Solidity is a programming language for writing Ethereum smart contracts. It is compiled to bytecode which the EVM runs.

Flow: write Solidity code, compile, generate bytecode and ABI (the ABI describes the functions), deploy to Ethereum (the contract gets an address), call functions through transactions or read-only calls, and the state changes are recorded on the blockchain.

In short: Ethereum, then smart contract, then Solidity, then bytecode, then EVM, then gas, then state update.

When a user sends a transaction to a contract: user, then transaction, then the smart contract, then the EVM executes the code, then the blockchain state is updated.

### DApp
> **Exam definition:** A decentralized application (DApp) is an application that uses a blockchain and smart contracts as its backend instead of one central server. Think: normal app + blockchain + smart contract.
- Normal app: you, the app, the bank's server, the database. The bank controls everything.
- DApp: you, the DApp, the smart contract, the Ethereum blockchain. The rules run in the contract and the state is kept by the blockchain.
In the course model, a DApp has two parts: the smart contract and the user interface. Areas: finance, supply chain, identity, gaming, digital assets, exchanges.

### Advantages and limitations of smart contracts
Advantages: automation, transparency, fewer intermediaries, tamper resistance, deterministic execution, programmability, auditability.
**Limitations:**
- Bugs in code can cause serious problems.
- Execution costs gas.
- They cannot directly access outside (off-chain) information.
- Deployed contracts are hard to modify.
- Bad design creates security risks.

### Tools
- Remix IDE: online editor to write, compile, deploy and test.
- MetaMask: wallet that connects to the blockchain and authorizes transactions.
- Ganache: local test blockchain (older tool, now Anvil or Hardhat are used).
- geth: Ethereum client. web3.js: JavaScript library to talk to Ethereum.
Remix VM (Cancun) is a test blockchain in the browser, so no real ether is needed.

### Bitcoin vs Ethereum

| Basis | Bitcoin | Ethereum |
|---|---|---|
| Main purpose | Digital currency | Programmable blockchain |
| State model | UTXO | Accounts + global state |
| Programs | Restricted stack-based Script | Smart contracts on EVM |
| Currency | BTC | ETH |
| Consensus | PoW | PoS since 2022; older lecture describes PoW |

```text
Solidity → Compiler → Bytecode + ABI → Deploy → Contract address
User → Wallet signs transaction → EVM runs contract → State updated
```

**Exam distinction:** gas measures effort; gas price is the cost per unit. A read-only local call does not incur an on-chain transaction fee.

> [!summary] Recall trigger
> Solidity → bytecode/ABI → deploy → EVM → gas → state. EOA signs; contract executes.

---

## 7. Blockchain security

### Security threats (compare in written exam)

| Threat | Meaning and effect | Defence / limitation |
|---|---|---|
| 51% attack | Majority hash power can reorganize recent history and reverse its own payments | Large diverse mining network; confirmations reduce risk |
| Double spending | Conflicting transactions attempt to spend the same UTXO | Validate UTXOs; wait for confirmations |
| Sybil | Many fake identities disrupt peer communication | Peer diversity and connection controls |
| DoS | Floods a node with invalid requests | Rate-limit and disconnect abusive peers |
| Selfish mining | Pool withholds blocks to disadvantage honest miners | Incentive and protocol design |
| Eclipse | Victim isolated by malicious peers and given a distorted network view | Diverse peer connections and hardened peer selection |
| Front running | Transaction ordering is exploited using knowledge of pending transactions | Ordering-aware application design |
| Key theft or loss | Attacker can sign as owner, or owner loses access | Secure key storage and backups |
| Privacy leakage | Public transaction graph can reveal relationships | Minimize sensitive on-chain data |
| Contract bugs / underpriced operations | Incorrect code or computational abuse | Review, test and optimize contracts |

**Selfish mining:** a pool can withhold valid blocks and strategically release them; honest miners' blocks may be discarded. It differs from a 51% attack because a pool with less than 50% can attempt it.

**Eclipse attack:** unlike a network-wide majority attack, the adversary isolates a particular node, controlling what that node receives.

**Front-running types:** displacement (victim's call becomes irrelevant), insertion (victim executes against modified state), suppression (victim is delayed). A higher gas price is one lecture example of obtaining priority.

> [!important] Exam point
> A valid digital signature proves authorization by the key holder; it does not establish whether the key was stolen or whether a transaction's real-world claim is true.

---

## 8. Hyperledger Fabric

> **Exam definition:** Hyperledger Fabric is an open-source, permissioned, modular enterprise blockchain platform from the Linux Foundation. It has no built-in cryptocurrency. Its smart contracts are called chaincode and are written in Go, Java or Node.js.

**Understand it:** Fabric is a blockchain for companies. Only known, approved members join, and different groups can have their own private ledgers.

**Architecture:**
- Organization: a member company.
- Peer: a node of an organization. It keeps the ledger and runs chaincode.
- Ordering service (orderer): orders transactions and makes blocks. Raft is the default.
- Chaincode: the smart contract.
- Certificate Authority (CA): issues certificates (identities).
- Membership Service Provider (MSP): manages identities and who is allowed in.
- Ledger: the blockchain plus the world state (the current values).
- Channel: a private ledger shared by only some organizations.

**Transaction flow (execute, order, validate):**
1. The client sends a proposal to the endorsing peers.
2. The peers run (simulate) it and return endorsements.
3. The client sends the endorsed transaction to the ordering service.
4. The orderer orders the transactions into a block and sends it to all peers.
5. Peers validate endorsement policies and transactions, commit the block and update the world state for valid transactions.

Chaincode functions: `PutState(key, value)` writes to the world state and `GetState(key)` reads from it. In applications, `evaluateTransaction` is for queries and `submitTransaction` changes the ledger.

See [[#Appendix A - Practical programs]] for the Go student-record chaincode.

Ethereum vs Hyperledger Fabric:
- Ethereum is permissionless. Fabric is permissioned.
- Ethereum has ether and gas. Fabric has no native coin and no gas.
- Ethereum contracts use Solidity on the EVM. Fabric chaincode uses Go, Java or Node.js in containers.
- Ethereum mainnet uses PoS (historical lecture: PoW). Fabric has pluggable ordering/consensus, such as Raft.
- Ethereum is slower and public. Fabric is faster with private channels.

Other Hyperledger projects: Sawtooth (PoET), Indy (identity), Aries (credential exchange), Burrow (runs EVM contracts), Cello and Explorer (tools).

```text
Client → Endorsing peers (simulate + sign)
       ← Endorsements
Client → Orderer (sequence + batch)
       → All peers (validate + commit)
       → Blockchain history + world state
```

**Four enterprise blockchain pillars:** shared ledger, smart contracts, security/privacy and consensus.

**Hyperledger distinction:** Fabric = enterprise transactions; Indy = identity registry; Aries = peer-to-peer credential exchange.

> [!summary] Recall trigger
> Fabric: execute → order → validate. Ledger = blockchain + world state. CA issues identities, MSP manages membership.

---

## 9. Decentralized identity

> **Exam definition:** Digital identity is the set of attributes (name, ID, email, degree) that identify a person online. Decentralized identity management lets the user control and prove their identity without relying on one central authority.

Problem with centralized identity: one database holds everything, so one breach exposes many users. Single Sign-On (SSO) is convenient but still centralized.

### Key concepts
- Decentralized Identifier (DID): a unique identifier that needs no central registry. Format: did:method:identifier (for example did:example:123). It resolves to a DID document that has public keys and service endpoints.
- Verifiable Credential (VC): a digital credential (degree, licence) with claims and the issuer's signature that can be verified electronically.
- Self-Sovereign Identity (SSI): the user owns and controls their identity and decides what to share, when and with whom.

Roles: issuer (creates the VC, for example a university), holder (keeps it in a wallet, the student), verifier (checks it, the employer). A verifiable presentation is what the holder shows to the verifier, and it can show only part of a credential.

### Role of blockchain
Blockchain gives tamper-resistant records, public-key registration and checking, decentralized trust, revocation references, verification of identity transactions and auditability. Sensitive personal data should not be stored on a public blockchain. The credential stays with the user, while hashes, public keys or references go on the chain.

### Cryptography in identity
The university creates the credential, hashes it, signs it with its private key and gives it to the student. The employer gets the university's public key, verifies the signature, and checks validity, issuer trust and revocation. If the credential is changed after signing, verification fails.



Applications: student degrees, driving licence, healthcare records, employee verification, KYC.
Advantages: user-controlled identity, less dependence on central databases, easier verification, portable credentials.
Challenges: key loss and recovery, different DID methods, privacy and regulation, revocation, adoption, easy-to-use wallets.

Hyperledger Indy is a ledger built for identity. Hyperledger Aries lets agents exchange credentials peer to peer.

### DID document and credential flow
- DID subject: entity identified; DID controller: entity that can manage the DID document.
- DID document: ID, controller, verification methods/public keys, service endpoints.
- VC = metadata + claims + issuer proof; a VP can combine or present selected credentials, depending on the credential mechanism.
- Registry contains public verification information, schemas and revocation references rather than private credential contents.

```text
University (issuer) → signed VC → Student (holder / wallet)
Student → signed presentation → Employer (verifier)
Employer ↔ registry (DIDs, keys, schema, revocation information)
```

**DID vs VC:** a DID proves control of an identifier; a VC carries a third party's signed claim about the subject.

> [!summary] Recall trigger
> DID = identifier; VC = signed claims; VP = presentation. Issuer → holder → verifier.

---

## 10. Interoperability

> **Exam definition:** Interoperability is the ability of different blockchains to exchange assets or data and work together without changing their own protocols.

**Understand it:** each blockchain is like an island. Interoperability builds bridges between the islands.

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
If the secret is never revealed, both contracts can time out and be refunded. If it is revealed, the counterparty must claim before its deadline.
Why Bob's timeout is shorter: if Alice's expired first, she could take her BTC back and still use x to claim Bob's ETH.

Platforms: Polkadot (relay chain with parachains), Cosmos (hub and zones, IBC protocol), Chainlink CCIP (cross-chain messaging).

Advantages: data exchange between networks, asset mobility, less isolation, better enterprise integration, cross-chain apps.
Challenges: different consensus and transaction formats, security weaknesses in bridges, trust, regulation, finality across chains, delays.

```text
Alice (BTC) ── HTLC: h, long timeout ──→ Bob
Alice       ←─ HTLC: h, short timeout ── Bob (ETH)

Alice claims ETH → secret x revealed → Bob claims BTC
```

### Permissioned interoperability (lecture example)
A bill of lading (B/L) from a logistics network must reach a trade-finance network to release payment under a letter of credit (LC). The destination sends a proof request via relays. The source checks its access/exposure policies, returns data plus endorsements, and the destination verifies the endorsements against its acceptance policy before executing the next action. The data must represent the source network's consensus view, not just one member's claim.

> [!summary] Recall trigger
> HTLC = hash lock + time lock. Same secret, shorter second timeout. Relay = verifiable cross-network data.

---

## 11. Applications and challenges

### Applications
- Supply chain: track goods from source to customer, detect fakes. IoT sensors can trigger contracts.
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

### Good blockchain use-case checklist
1. Is there a real business problem?
2. Are there multiple identifiable participants, assets and transactions?
3. Do the participants need a shared trust mechanism rather than a trusted central authority?

**Land registry (devil's advocate):** land ownership still requires government authority. Replicating all citizens' records creates privacy, storage and key-recovery challenges. A secure government database may be preferable for record maintenance; shared trading workflows may offer different trade-offs.

> [!summary] Recall trigger
> Business problem + participants + need for shared trust. Hash on-chain, private data off-chain.

---

## 12. Advanced NPTEL topics

> [!note] Second-pass material
> Read after the main chapters; these topics appear in the lecture notes but are less prominent in the teacher-aligned week-wise notes. This is a study-order choice, not an exam prediction.

### Scalability: why increasing block size is not enough

In the lecture's model, a larger block increases propagation and verification time, while shorter mining intervals increase competing blocks. PoW scales to many nodes but offers low throughput and probabilistic finality. BFT has finality and high throughput but all-to-all voting creates roughly O(n²) communication.

| Protocol | Key idea | Main trade-off |
|---|---|---|
| Bitcoin-NG | PoW key blocks elect a leader; signed microblocks carry transactions | Leader misbehavior / microblock forks |
| CoSi | Tree aggregation of witness signatures | Collective signing infrastructure |
| ByzCoin | PoW-selected rotating group + PBFT-style agreement + CoSi | Committee membership and fault assumptions |
| Algorand | Stake-weighted VRF sortition selects a small random committee | Assumes sufficiently honest stake and network conditions |

**Blockchain performance triangle:** security, scalability, decentralization.

### Bitcoin-NG
Separate leader election from transaction serialization. Key blocks contain PoW, nonce and target; microblocks contain transactions and the elected leader's signature. This improves latency and throughput without performing PoW for every microblock. New leaders may miss recent microblocks, creating forks.

### CoSi (collective signing)
Many witnesses sign the same message using a tree: announcement down → commitments up → challenge down → responses up. The lecture uses a Schnorr multisignature.

- Private key $x_i$, public key $g^{x_i}$; combined key $Y=\prod g^{x_i}$.
- Each signer chooses random $v_i$, sends $V_i=g^{v_i}$.
- Leader computes $V=\prod V_i$, challenge $c=H(V\parallel S)$.
- Signer computes $r_i=v_i-cx_i$; leader aggregates $r=\sum r_i$.
- Signature $(c,r)$ is verified using $V'=g^rY^c$ and $H(V'\parallel S)=c$.

### ByzCoin
A sliding window of recent PoW key blocks determines trustees and their voting shares. They collectively sign microblocks using CoSi. This avoids a fixed committee and reduces the communication depth and verification overhead compared with unaggregated PBFT votes.

### Algorand
A verifiable random function (VRF) privately selects a proposer and stake-weighted committee (cryptographic sortition). Members prove selection; the committee uses binary Byzantine agreement (BA*) and gossips the block. The lecture distinguishes final and tentative outcomes; a new random committee can resolve tentative outcomes.

### Hyperledger Indy and Aries
Indy is a public-permissioned identity ledger using RBFT (Indy Plenum). Stewards register DIDs; trust anchors issue credentials. A NYM transaction registers a DID. A credential schema defines attributes; a credential definition specifies the signing material. The issuer sends an offer, holder requests the credential using a master secret, stores it in a wallet, and later responds to a verifier's proof request. The verifier checks the schema, definition and revocation.

Aries provides interoperable credential exchange. An Aries agent uses DIDComm for peer-to-peer communication; ACA-Py provides a REST interface, wallet and ledger functions. A controller supplies business logic and receives webhooks.

### Financial and government applications
| Topic | Exam points from the NPTEL notes |
|---|---|
| Stellar | Federated Byzantine Agreement (SCP); own trust quorums; vote → accept → confirm |
| Ripple | XRP Ledger; bank-oriented payments; lecture contrasts centralized governance with Stellar |
| RTGS | Central bank debits and credits reserve accounts to settle payments |
| Project Ubin | Tokenized SGD → RTGS/net settlement → delivery vs payment → cross-border payment vs payment → multi-currency ecosystem |
| GST | Smart contracts calculate invoice-related tax, pay authority and support refunds/auditing |
| Public sector | Store access logs or hashes on-chain; keep sensitive data off-chain |

### CollabFed: decentralized marketplace (L59–60)
Consumers use a public chain; competing providers form a private consortium. A unified contract receives consumer requests. Providers must agree on requests and their order (consensus on consensus); the consortium returns a verifiable response using aggregated signatures and encrypts the response to the consumer. Goals: interface safety, interface liveness, confidentiality and fair coordination. Trade-offs: latency, governance, identity and dispute resolution.

> [!note] Source coverage
> The supplied exam notes explicitly say that lecture 60 is missing from the full lecture-note file. This summary follows the supplied exam-note version; verify against original slides if available.

---

## Appendix A - Practical programs

The following programs are retained from the supplied notes for handwritten code questions and lab revision. They are teaching examples, not production-ready implementations.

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

### Solidity keywords
- `pragma solidity ^0.8.20;` sets the compiler version (0.8.20 or later compatible, below 0.9.0).
- `contract` is like a class. `constructor` runs once at deployment.
- `public` on a state variable creates an automatic getter; on a function it permits external and internal calls. `view` only reads. `pure` neither reads nor changes the state.
- `msg.sender` is the caller's address. `msg.value` is the ether sent (in wei). `payable` allows receiving ether.
- `require` checks a condition and stops if it is false. `modifier` adds a condition to a function.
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
6. Enter the roll number, name and marks and run addStudent().
7. Run getStudent() to read the data.
Outcome: you see contract creation, compilation, deployment, transactions, function calls and state change.

### Fabric chaincode - Student record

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

---

## Rapid revision - formulas and numbers

| Concept | Remember |
|---|---|
| SHA-256 | 256 bits = 64 hex digits |
| Birthday bound | n-bit hash: about 2^(n/2) attempts for collision |
| SHA-256 padding | l + 1 + k ≡ 448 (mod 512); append 64-bit length |
| RSA | n = pq; φ = (p−1)(q−1); gcd(e,φ)=1; de ≡ 1 mod φ |
| RSA encryption/decryption | C = m^e mod n; m = C^d mod n |
| Bitcoin PoW | Hash(header) ≤ target |
| Bitcoin target | coefficient × 2^(8 × (index−3)) |
| Block interval / difficulty | ~10 min / 2016 blocks |
| Halving / total supply | 210,000 blocks / just under 21 million BTC |
| Confirmations | 6 (lecture rule of thumb) |
| Crash / Byzantine faults | 2f+1 / 3f+1 minimum nodes |
| PBFT quorum | 2f+1 in a 3f+1 network |
| Raft majority | floor(n/2)+1 |
| Bitcoin TPS (lecture model) | (1,048,576 / 380.04) / 600 ≈ 4.6 |
| Ether units | 1 ETH = 10^9 Gwei = 10^18 wei |
| Fee | gas used × gas price |
| HTLC | h=H(x); same hash, longer first timeout |

### Numerical practice (cover answers before attempting)

> [!question]- Q1. RSA: p=17, q=11, e=7, m=88. Calculate n, φ, d, C.
> n=187; φ=160; d=23 because 7×23=161; C=88^7 mod 187=11.

> [!question]- Q2. Gas used is 50,000 and gas price is 20 Gwei. Calculate the fee in ETH.
> 50,000 × 20 = 1,000,000 Gwei. Divide by 10^9 = **0.001 ETH**.

> [!question]- Q3. How many nodes are required to tolerate 3 crash faults and 3 Byzantine faults? What is the PBFT quorum?
> CFT: 2×3+1=7; BFT: 3×3+1=10; PBFT quorum: 2×3+1=7.

> [!question]- Q4. Calculate TPS using a 1,048,576-byte block, average transaction size 380.04 bytes, and a block time of 600 seconds.
> Transactions per block ≈ 2759; TPS ≈ 2759/600 = **4.6 transactions/s**.

> [!question]- Q5. Calculate the toy hash H(27) = (3×27+7) mod 100.
> 88. This is an arithmetic example, not a cryptographically secure hash.

---

## Written exam question bank

These are practice questions derived from the uploaded notes, not confirmed questions from the final paper.

### Short questions (2–3 marks)

- [ ] Define blockchain and its four properties.
- [ ] Define nonce, genesis block, UTXO, hash pointer and Merkle root.
- [ ] Differentiate pre-image, second pre-image and collision resistance.
- [ ] What is double spending? What is a wallet?
- [ ] Define safety, liveness, FLP, CFT and BFT.
- [ ] Define gas, Gwei, ABI, EVM, EOA and DApp.
- [ ] What are chaincode, channel, MSP and world state?
- [ ] Define DID, VC, SSI, VP and HTLC.

### Descriptive questions (5–10 marks)

| Practice question | Answer outline |
|---|---|
| Explain blockchain architecture and its types. | Definition, components, diagram, types, advantages |
| Explain SHA-256 and the Merkle tree. | Properties, padding, processing, 4-transaction tree, application |
| Explain RSA and digital signatures. | Key-generation steps, formula, numerical, signing diagram |
| Explain Bitcoin transaction and mining. | UTXO, validation, six header fields, nonce puzzle, confirmation |
| Explain PoW and PoS. | Mechanism, resource, incentives, advantages, limitations |
| Explain PBFT and Byzantine fault tolerance. | Generals, 3f+1, 2f+1, three phases, view change |
| Compare Paxos and Raft with PBFT. | Fault model, election/proposal, quorum, safety |
| Explain Ethereum and smart-contract execution. | Accounts, state, Solidity, ABI, EVM, gas, diagram |
| Describe Fabric architecture and transaction flow. | CA/MSP, peers, orderer, channels, chaincode, execute-order-validate |
| Explain decentralized identity. | Centralized issue, DID document, VC roles, verification, privacy |
| Explain atomic swaps using HTLC. | Hash lock, time lock, steps, asymmetric timeout |
| Explain blockchain attacks. | 51%, double spend, Sybil, selfish mining, eclipse, front running |
| Evaluate a blockchain use case. | Business need, participants, trust, on/off-chain data, trade-offs |
| Discuss scalability approaches. | PoW vs BFT, Bitcoin-NG, CoSi, ByzCoin, Algorand |

---

## Source cautions and coverage

The four uploaded Markdown files are the basis of this guide; no external verification or official exam paper was provided.

- **Ethereum:** old lecture descriptions use PoW, whereas the teacher-aligned notes say Ethereum changed to PoS in September 2022. For a historical question state both; for the current design use PoS. Old testnets and client commands in the lecture are historical.
- **PBFT:** source exam notes flag a discrepancy: lecture expects 2f+1 client replies, whereas the original-paper description quoted in the notes uses f+1. Do not confuse the client-reply threshold with the 2f+1 replica commit quorum.
- **Bitcoin:** 1 MB, 4.6 TPS and Ethereum/Visa throughput figures are lecture calculation assumptions/illustrations, not claims about live networks. The supplied notes also use 3.3 TPS as an estimate. The longest-chain and confirmation wording has been clarified as cumulative work and probabilistic finality.
- **Cryptography:** source shorthand “collision-free,” “encrypt with private key,” and absolute immutability have been qualified in the main text. The toy signature numerical illustrates arithmetic only.
- **PoS thresholds:** the teacher-aligned note uses 51% as a simplified example; actual thresholds depend on the protocol. The lecture’s <25% PoW bound refers to selfish-mining discussion, not the same condition as majority-hash-power attacks.
- **Coverage:** the guide consolidates repeated explanations, retains the teacher-aligned practical programs and summarizes advanced NPTEL concepts. Long installation tutorials, historical command sequences, exact research benchmark figures and some detailed protocol derivations are intentionally omitted from the main written-exam guide.

Source files:
1. `blockchain-weekwise-notes.md` — teacher-week ordering and revision coverage.
2. `blockchain-topicwise-notes.md` — teacher-aligned explanations and practical programs.
3. `blockchain-exam-notes.md` — expanded lecture theory, formulas and advanced topics.
4. `blockchain-notes.md` — detailed NPTEL lecture notes.

