# zk-Database

A database that proves its own answers. When you store data on a server you don't control (a cloud provider or a node in a decentralized network), you normally have to trust that it saved what you sent and that query results are correct. zk-Database removes that trust with zero-knowledge proofs (ZKPs) and an on-chain commitment.

## How it works

- **Commit.** The database keeps a Merkle-tree vector commitment over its records. The current commitment (the root) is stored on a blockchain, so anyone can read it.
- **Write with a receipt.** Every write produces a new commitment and a proof that the update was applied correctly. The blockchain accepts the new commitment only if the proof verifies.
- **Read with a proof.** Every query returns the result plus a proof that it was computed correctly over the committed data. The user checks the proof against the on-chain commitment.
- **Privacy.** Stored values stay hidden from the verifier (hiding), and the server can't later return a different value for a committed position (binding).

Proof generation can be spread across several untrusted machines to share the load.

## What we measured

The database was built on MongoDB and tested on an AMD Ryzen 5 3600 with 64 GB RAM, using 10,000 records. We compared three proof systems:

| Proof system | Store (write) | Query |
|---|---|---|
| Halo2 | 632 ms | 11.52 ms |
| RISC Zero | ~13.4 s | 17.56 ms |
| Lasso & Jolt | ~2.2 s | 158 ms |

Halo2 is the fastest. RISC Zero and Lasso & Jolt are zkVMs that compile the program to RISC-V. That adds overhead, but complex queries are much easier to express with them. Times stayed about the same when the database grew to 100,000 records.

We also compared commitment schemes: Merkle tree, Pedersen, and an improved updatable vector commitment.

## Where it was used

zk-Database was built as a module for the blockchain storage nodes of PlayFi's decentralized gaming network. That implementation belongs to the client and is not published here.

## Paper

G. Ramezan, E. Robles Casas, B. Beath, J. Godfrey. *zk-Database: Privacy-enabled databases using zero-knowledge proof.* ACM ICBTA 2024.

## Author

[Reza Ramezan](https://thearchitect2000.github.io/)
