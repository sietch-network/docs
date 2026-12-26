# Sietch: A Privacy-First Payment Network

> **Version:** 0.6.3
> **Date:** December 2026
> **Status:** Devnet operational; Testnet in active development

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Problem and Scope](#2-problem-and-scope)
- [3. System Overview](#3-system-overview)
- [4. Architecture](#4-architecture)
- [5. Threat Model and Security](#5-threat-model-and-security)
  - [5.1 Post-Quantum Cryptography](#51-post-quantum-cryptography)
- [6. Tokenomics](#6-tokenomics)
- [7. Governance and Upgrades](#7-governance-and-upgrades)
- [8. Roadmap](#8-roadmap)
- [9. Risks and Limitations](#9-risks-and-limitations)
- [10. References, Audits, and Reproducibility](#10-references-audits-and-reproducibility)
- [Glossary](#glossary)
- [Disclaimer](#disclaimer)
- [Changes](#changes)

---

## 1. Executive Summary

Sietch is a privacy-preserving payment network designed to shield transactions across multiple public blockchains. A typical use case for users:

1. Deposit an asset into the bridge contract on Ethereum.
2. Receive a shielded representation of that asset inside the Sietch network (e.g., `pETH`).
3. Transfer privately.
4. Withdraw to any address on the source chain.

Inside Sietch, zero-knowledge proofs hide the sender, the receiver and the amount of a payment. Deposits and withdrawals are public on Ethereum. Today the asset of each payment is public too. Similar amounts and times can link a deposit to a withdrawal.

The network operates as an independent Layer 1 with its own BFT consensus, providing sub-second finality for shielded transfers without source-chain gas costs. The bridge pays only if it gets a valid proof **and** the validators' signature on the state root. A dishonest supermajority of validators could sign a false root and take funds. The current devnet must not be used for real money. The ZK circuits use the Hermez Perpetual Powers of Tau structured reference string -- a widely audited multi-party computation ceremony where soundness holds if at least one of the hundreds of independent contributors was honest.

The first assets are **ETH and USDT, both on Ethereum**. On the devnet, USDT is only a stand-in for tests. Each note carries an `asset_id`, so all assets share the same ZK circuits, pool and wallet.

Today Sietch checks neither addresses nor the history of money. Deposits and withdrawals are public on Ethereum. **Planned for after mainnet, not built yet:** if the user agrees, a wallet can show whoever asks, such as an exchange, which deposits a payout came from, and whoever asks then sees their amounts, times and addresses.

**Planned, not built yet:** Ethereum addresses on the official US sanctions list (OFAC) can't deposit and can't receive a payout. This also holds for forced withdrawals, refunds and the emergency exit. A refused deposit never leaves the sender. A refused payout stays locked in the vault for as long as the address is on the list. Nobody can change the list alone, and a vote can take a mistake off it. If updates of the list stop, listed addresses stay blocked and everyone else is still paid.

The network's own token is `SIETCH` (570,000,000 total supply). On the devnet it is only a test asset. There is no staking. Pay for operators and advisory votes are planned, not built yet. Users do not need SIETCH to send, receive or withdraw.

The devnet runs real proofs and a real bridge contract on a test Ethereum chain. It uses public test keys and has known weaknesses. Its proof system and its bridge will be replaced before the public testnet. An outside audit is planned before mainnet. No date is set.

> **Note on trusted setup alternatives:** The team is actively evaluating STARK-based proof systems as a path to eliminating the trusted setup requirement entirely. A STARK-based proving backend would be adopted if and only if the resulting EVM verifier gas cost is competitive with the current KZG/BN254 approach. Until that bar is met, the Hermez Perpetual Powers of Tau SRS remains the production configuration.

---

## 2. Problem and Scope

### The problem

Transactions on public blockchains expose the sender address, receiver address, and amount to anyone with access to a block explorer. This is true across Ethereum, Bitcoin, BNB Chain, Solana, and every other major public ledger. For individuals and businesses that require basic financial privacy, this transparency is a structural barrier to using cryptocurrency for everyday payments.

The demand for privacy in crypto transactions is substantial and growing. As of early 2026, privacy-focused crypto assets represent an estimated $24-34 billion in market capitalization, with annual transaction volumes exceeding $250 billion and their share of total crypto transactions rising from 9.7% in 2024 to 11.4% [CIT-01].

Existing solutions leave gaps:

| Approach | Gap |
| --- | --- |
| On-chain privacy contracts (e.g. RAILGUN) | Subject to source-chain gas costs; single-chain only; no independent chain economics |
| Compliance-mandatory pools (e.g. 0xbow) | Require identity disclosure through Association Set Providers; privacy is conditional |
| General-purpose private VMs (e.g. Aztec) | Broad scope targeting all of DeFi; not optimized for the payment use case |
| Privacy coins (Monero, Zcash) | Separate asset class; not anchored to existing ecosystems; regulatory friction for exchange listings |
| Single-chain solutions | Privacy limited to one ecosystem; users holding assets across chains need multiple privacy solutions |

### What Sietch does

Sietch provides one shielded pool where assets can be deposited, transferred privately and withdrawn. The privacy set grows with every deposit and internal transfer across all supported assets, making the system more private as it grows. Each shielded asset, such as pETH, is a claim on the asset locked in the bridge contract.

The initial implementation supports ETH on Ethereum. The architecture is designed from day one to extend to additional assets and chains without modifying the core ZK circuits or shielded pool mechanics.

### Non-goals

Sietch does not attempt to be:

- A DeFi protocol (no swaps, no lending, no yield farming)
- A general-purpose smart contract platform
- A mixer or tumbler
- A new unbacked cryptocurrency (shielded assets are always 1:1 backed by locked source-chain assets)
- A cross-chain swap or bridge protocol (each asset remains pegged to its own source chain)

---

## 3. System Overview

### Component diagram

The diagram below shows the architecture for a single supported source chain.

```mermaid
flowchart LR
    subgraph SourceChain["Source Chain (e.g. Ethereum)"]
        direction TB
        Wallet["User Wallet"]
        Bridge["Bridge Contract<br/>(locks assets,<br/>verifies ZK proofs)"]
        Check["Address check (planned)"]
        style Check stroke-dasharray: 5 5
        Wallet -->|"1. Deposit"| Bridge
        Check -.->|"Deposit"| Bridge
        Check -.->|"Payout"| Bridge
    end

    subgraph SietchNet["Sietch Network"]
        direction TB
        Consensus["BFT Consensus<br/>(sub-second finality)"]
        SM["State Machine<br/>(verify, nullify, append)"]
        Pool[("Unified Shielded Pool<br/>(ZK Merkle tree)<br/>All assets, all chains")]
        Consensus --> SM
        SM --> Pool
        Pool -->|"3. Shielded<br/>transfer"| Pool
    end

    subgraph ExtServices["External Services"]
        direction TB
        Sponsors["Withdrawal<br/>Sponsors"]
    end

    Bridge -->|"2. Deposit event"| SM
    Pool -->|"4. Withdrawal proof"| Sponsors
    Sponsors -->|"5. withdraw(proof)"| Bridge
    Bridge -->|"6. Released asset"| Wallet
```

### Supported assets

The protocol is designed to support multiple assets, each with a dedicated bridge contract on its source chain. All shielded assets share the same Sietch network, ZK circuits, and privacy set.

| Asset | Shielded form | Source chain | Bridge type | Status |
| --- | --- | --- | --- | --- |
| ETH | pETH | Ethereum | Solidity (UUPS proxy) | Devnet live; <br> Testnet in development |
| USDT | pUSDT | Ethereum | Solidity | Stand-in for tests on the devnet |

The `asset_id` field in every shielded note distinguishes assets within the unified pool. The ZK circuits enforce value conservation per asset type, so assets cannot be mixed or converted within the privacy layer. **Cross-asset conversion** is not a protocol function.

### Trust boundaries

| Actor | What they must trust | What is trustless |
| --- | --- | --- |
| **User** | Their own device, the validators' signature on the state root, and the bridge's owner key, which can change the contract today | Whoever sends the withdrawal: the bridge checks the proof itself |
| **Validator** | Consensus liveness of the validator set | The bridge does not trust any single validator. A dishonest supermajority could sign a false root and take funds. |
| **Bridge contract** | Source-chain security and liveness | Does not trust any single validator or relayer |

### How a transaction flows (happy path)

The following describes the flow for the current Ethereum implementation; the pattern generalizes to other supported chains with chain-specific bridge and watcher components.

The bridge pays only if it gets a valid proof **and** the validators' signature on the state root. A dishonest supermajority of validators could sign a false root and take funds. The current devnet must not be used for real money.

1. **Deposit (Ethereum).** Alice sends ETH to the bridge contract. The bridge deducts a small protocol fee and exit reserve (15bps), locks the remaining principal, and emits a deposit event that includes Alice's Sietch **owner** key (not derivable from her Ethereum address). **Ownership:** The ETH is locked in the bridge contract. The contract pays it out for a valid proof with the validators' signature, or through the emergency exit described in section 4. Today one owner key can change these rules by upgrading the contract.
2. **Mint (Sietch).** A watcher observes the deposit event, builds a ZK mint proof, and submits a mint transaction. Validators verify the proof and append a commitment to the Merkle tree. **Ownership:** The new pETH note is spendable only with Alice's Sietch **nullifier** key; validators append state but cannot spend her note.
3. **Shielded transfer (Sietch).** Alice generates a transfer proof on her device (value conservation, Merkle membership) and submits it. Validators record Alice's nullifier and append Bob's new commitment. **Ownership:** The note value now corresponds to Bob's commitment; Alice's nullifier cannot be reused.
4. **Withdrawal (Ethereum).** Bob's wallet builds a ZK withdrawal proof binding the note to his chosen recipient address on Ethereum. A sponsor may submit the transaction; the bridge is the only release path. The bridge verifies the proof, checks that the nullifier has not been used on the bridge before, checks the validators' signature on the state root, and sends ETH to Bob's address. Withdrawal gas is reimbursed from the pooled exit reserve. **Ownership:** Bob receives ETH from the contract; the payout doesn't name Alice, but similar amounts and times can still link it to her deposit.

---

## 4. Architecture

### Data model

The core data structures are:

**Shielded note (commitment):** Each note is a ZK-friendly hash of four fields: an asset identifier, an owner public key, the note value, and a blinding factor. The blinding factor ensures that identical amounts produce distinct commitments. The owner field is derived from the user's spending key via a one-way function, so commitments reveal nothing about the underlying key material.

**Nullifier:** Deterministic per note, derived from the owner's secret key and the commitment. Published when a note is spent. The nullifier set is an append-only store that prevents double-spending.

**Commitment tree:** An append-only Merkle tree using a ZK-optimized hash function. New commitments are appended as leaves. Commitments from all supported assets share the same tree, growing a single unified privacy set. Validators sign state roots. A withdrawal shows the bridge that signature. No root is sent to Ethereum after each block.

### State transitions

The state machine recognizes four transaction types:

| Transaction | Inputs (public) | Proven in ZK | State change |
| --- | --- | --- | --- |
| **Mint** | Commitment | Deposit event matches note construction | Append commitment to tree |
| **BatchMint** | Multiple commitments | Same as Mint, batched | Append all commitments |
| **Transfer** | Nullifier, output commitment(s) | Prover owns input note; value conservation; Merkle membership | Record nullifier; append output commitment(s) |
| **Burn** | Nullifier, amount, recipient address, asset_id | Prover owns input note; amount, recipient, and asset bound in proof | Record nullifier; proof relayed to the corresponding source-chain bridge for asset release |

### Consensus

The Sietch network uses a BFT consensus protocol built on Commonware primitives:

| Property | Value |
| --- | --- |
| Finality | Sub-second |
| Validator set (launch) | Curated set, scaling toward permissionless entry via SIETCH staking |
| Validator set (mature) | Permissionless with SIETCH staking requirements |
| Implementation | Rust-native |

Validators order transactions, verify ZK proofs, maintain the commitment tree and nullifier set, and produce state roots. Validators sign state roots. A withdrawal shows the bridge that signature. No root is sent to Ethereum after each block.

The bridge pays only if it gets a valid proof **and** the validators' signature on the state root. A dishonest supermajority of validators could sign a false root and take funds. The current devnet must not be used for real money.

### Upgrade path

The bridge contract uses the UUPS (Universal Upgradeable Proxy Standard) proxy pattern:

- The proxy contract is immutable and holds all locked assets
- The implementation contract is upgradeable via the contract owner
- Today one owner key can upgrade the contract at once, without a delay. Planned, not built yet: contracts that nobody can upgrade.

If no withdrawal with a new root has succeeded for 7 days, the original depositor can take back an ETH deposit. It doesn't cover tokens or money received from others. Planned, not built yet: an exit for whoever owns the money.

### External integrations

| Dependency | Trust model |
| --- | --- |
| **Source-chain L1s** | Settlement and bridge security inherited from each source chain's consensus. Currently: Ethereum. |
| **Withdrawal sponsor network** | Submits withdrawal proofs on behalf of users. If sponsors are unavailable, users can submit proofs directly. |

### ZK proof system

The proving system uses Halo2 with KZG commitments over the BN254 curve:

| Property | Choice | Rationale |
| --- | --- | --- |
| Proof system | Halo2 (KZG/SHPLONK) | Universal trusted setup (Hermez Perpetual Powers of Tau ceremony); circuit-specific trusted setup is not required; security holds if at least one ceremony participant was honest |
| Curve | BN254 | Native EVM precompile support for pairing checks (EIP-196/197); non-EVM chains will use off-chain or native verification |
| Hash (in-circuit) | Poseidon | ZK-friendly; significantly fewer constraints than general-purpose hashes inside circuits |
| Hash (non-ZK) | Keccak256 | EVM standard; used for Ethereum bridge interactions |
| On-chain verification | SHPLONK verifier | Generated deterministically from the circuit; deployed as immutable bytecode |

Proof generation runs entirely on the user's device (client-side). Private inputs (keys, note values, blinding factors) never leave the user's wallet.

### Key management

Key derivation produces two keys from the mnemonic seed using a deterministic one-way derivation scheme:

- **Nullifier key (nk):** spending authority. Authorizes consuming shielded notes.
- **Owner:** public identifier included in note commitments. Derived from the nullifier key.

The derivation chain is one-way at every step: the owner cannot be reversed to recover the nullifier key, and the nullifier key cannot be reversed to recover the seed.

The Sietch identity has no cryptographic link to any source-chain address. The deposit flow uses two separate identities: a source-chain wallet (e.g. MetaMask for Ethereum) signs the deposit transaction, and the Sietch wallet provides the `owner` key for the bridge calldata. The two identities are architecturally decoupled. There is no wallet app for users yet.

The current command-line wallet stores the seed unencrypted on disk. It is a test tool. A wallet for real money must encrypt the seed, and that is planned.

> **Note:** The architecture described above reflects the current Ethereum implementation. As additional assets are integrated, sponsored withdrawal mechanisms and escape hatch designs will be extended to accommodate each source chain's native primitives. The Ethereum flow is considered stable; all future changes to shared architecture will be backward-compatible or additive. Asset-specific details will be documented in per-asset integration appendices.

---

## 5. Threat Model and Security

### Adversary classes

| Adversary | Capability | Goal |
| --- | --- | --- |
| **Rational economic** | Controls one or more validator nodes; may collude | Abuse transaction ordering; censor transactions; front-run |
| **Byzantine validator subset** | Up to f < n/3 validators behave arbitrarily | Disrupt consensus; fork the chain; halt liveness |
| **Bridge attacker** | Exploits smart contract bugs or upgrade mechanism | Drain locked assets from a bridge |
| **Privacy attacker** | Observes public source-chain transactions and Sietch chain state | De-anonymize users by linking deposits to withdrawals |
| **Governance attacker** | Accumulates sufficient SIETCH to control votes | Upgrade bridge maliciously; change fee parameters; misappropriate funds under governance control |

### Security assumptions

| Assumption | Basis |
| --- | --- |
| Honest majority: at least 2/3 of validators follow the protocol | BFT consensus requires n >= 3f+1 |
| Source chains remain live and censorship-resistant | Bridge settlement on each chain depends on that chain's finality (currently Ethereum; extends to each additional supported chain) |
| Halo2 proof system is sound | Based on the polynomial IOP + KZG commitment scheme; no known attacks on the construction |
| Poseidon hash is collision-resistant in the BN254 field | Widely used in production ZK systems; algebraic cryptanalysis bounds are well-studied |
| User devices are not compromised | Client-side proof generation requires the nullifier key to remain secret |

### Attack surface and mitigations

| Attack vector | Risk | Mitigation |
| --- | --- | --- |
| Bridge contract bugs | High impact | The bridge contract has unit tests. Fuzz and invariant tests are planned for the new contracts. An outside audit is planned before mainnet. No date is set. |
| ZK circuit soundness failure | High impact, low probability | Halo2 is a mature proving system; circuits are compact; SHPLONK verifier generated deterministically |
| Validator collusion (censorship) | Medium | Growing validator set. Planned, not built yet: forced withdrawals through Ethereum. |
| Validator collusion (fork) | Low (BFT threshold) | Requires >1/3 Byzantine validators; the bridge checks the validators' signature on the state root |
| Merkle root relay manipulation | Medium | The bridge accepts a state root only with the validators' signature |
| Deposit/withdrawal linkability | Privacy concern | Unified pool across all assets; internal transfers break amount links; configurable time delay; sponsored withdrawals hide sender address |
| Front-running shielded transfers | Not applicable | Transfer amounts are hidden; validators see only ZK proofs, not plaintext values |
| Upgrade key compromise | High impact (pre-multisig) | Today one owner key can upgrade the contract at once, without a delay. Planned, not built yet: contracts that nobody can upgrade. |

### Audit status

No third-party security audit has been completed as of this writing. An outside audit is planned before mainnet. No date is set.

The bridge contract has unit tests. Fuzz and invariant tests are planned for the new contracts. The ZK circuits are tested with native Rust test suites.

### 5.1 Post-Quantum Cryptography

#### Context

Quantum computers running Shor's algorithm can solve the Elliptic Curve Discrete Logarithm Problem (ECDLP) in polynomial time, breaking the cryptographic assumption behind ECDSA, BLS, KZG, and all pairing-based proof systems on curves like BN254 and BLS12-381. Recent resource estimates from Babbush et al. ([arXiv:2603.28846](https://arxiv.org/abs/2603.28846); [DOI 10.48550/arXiv.2603.28846](https://doi.org/10.48550/arXiv.2603.28846)) demonstrate that breaking 256-bit ECDLP requires fewer than 1,200 logical qubits and 90 million Toffoli gates, executable on a superconducting architecture with fewer than 500,000 physical qubits in minutes. This represents a roughly 20x reduction over prior estimates and places the threat within the engineering trajectory of current hardware programs. Google has stated a 2029 target for migrating its own enterprise cryptography to post-quantum algorithms ([Google cryptography migration timeline](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/)).

Three classes of quantum attack are relevant to Sietch:

| Attack class | Mechanism | Timing constraint |
| --- | --- | --- |
| **On-spend** | Derive a private key from a public key exposed in a pending transaction before settlement | Must complete within block time (seconds to minutes) |
| **At-rest** | Derive a private key from a public key permanently exposed on-chain | Unbounded; any CRQC suffices |
| **On-setup** | Recover the toxic waste scalar from a trusted setup SRS, producing a persistent classical exploit | One-time computation; the resulting exploit is reusable without a quantum computer |

#### Sietch vulnerability surface

Sietch has several cryptographic surfaces relevant to quantum attack. The hash-based ones are already resistant. The others must change.

| # | Surface | Current primitive | Quantum status | Impact of break |
| --- | --- | --- | --- | --- |
| 1 | **KZG trusted setup** | Hermez Perpetual Powers of Tau SRS (BN254) | Vulnerable (on-setup) | Attacker recovers the toxic waste scalar, then forges SHPLONK proofs classically and indefinitely: mint fake notes, forge burn proofs, drain every bridge |
| 2 | **Proof system soundness** | Halo2 with KZG/SHPLONK commitments over BN254 | Vulnerable (at-rest) | Attacker breaks the binding property of KZG commitments; SNARK soundness collapses; verifier can no longer distinguish valid proofs from forgeries |
| 3 | **Bridge admin authentication** | Ethereum ECDSA (secp256k1) | Vulnerable (at-rest) | Attacker derives the bridge owner private key from its on-chain public key; can upgrade the bridge contract or pause withdrawals |
| 4 | **Validator signatures and node identities** | BLS12-381 and Ed25519 | Vulnerable (at-rest) | An attacker derives validators' private keys, signs a false state root and finalizes false blocks |
| 5-6 | **Key derivation, note commitments, nullifiers, Merkle tree, stealth owners** | Poseidon hash over BN254 scalar field | **Quantum-resistant** | Shor's algorithm does not apply to hash functions; Grover's quadratic speedup is consumed by error correction overhead |

These surfaces use no elliptic curve operations. The full key derivation chain is:

```text
nk    = Poseidon(seed, 0)
owner = Poseidon(nk, 0)
nullifier = Poseidon(nk, commitment)
commitment = Poseidon(asset_id, owner, value, blinding)
```

Every step is a Poseidon hash over the BN254 scalar field. No scalar multiplication, no ECDLP assumption.

#### Migration plan

Surfaces 1 and 2 share a single solution. Surface 3 has a separate path. Both phases have zero dependency on Ethereum's own PQC timeline.

##### Phase A: Replace KZG with FRI (addresses Surfaces 1 and 2)

Replace KZG/SHPLONK with FRI (Fast Reed-Solomon Interactive Oracle Proof of Proximity) -- a hash-based polynomial commitment scheme whose soundness depends only on collision-resistant hashing. No trusted setup is required.

| Step | Description | Ethereum dependency |
| --- | --- | --- |
| Recompile circuits to a FRI-backed prover | Migrate circuit definitions to a STARK-compatible framework (e.g., Plonky3, Stwo). Circuit logic is unchanged; only the commitment backend changes. | None |
| Deploy a STARK/FRI verifier contract on Ethereum | FRI verification in EVM is feasible today (StarkWare's SHARP verifier is on mainnet). Gas cost is higher than BN254 precompile verification. | None |
| Transitional option: STARK-to-Groth16 wrapping | Wrap a FRI/STARK proof in a Groth16 proof for lower-gas EVM verification. The inner proof is quantum-safe; the outer wrapper remains quantum-vulnerable but can be swapped out later. This is the approach used by SP1 and Risc Zero. | None |

After Phase A, proofs no longer depend on elliptic curves or a trusted setup. Validator votes, bridge signatures and node links need their own change.

##### Phase B: Post-quantum bridge admin authentication (addresses Surface 3)

The bridge owner key inherits Ethereum's account vulnerability: any EOA that has sent a transaction exposes its public key permanently. A CRQC derives the private key.

| Step | Description |
| --- | --- |
| Migrate bridge ownership to a smart contract wallet with PQC verification | Account Abstraction (ERC-4337) with a validation module verifying a post-quantum signature scheme (e.g., ML-DSA / Dilithium). |
| Enforce key rotation policy | Admin keys rotated on a governance-defined schedule; no key reused for critical operations. |
| Adopt Ethereum-native PQC when available | Migrate to native precompile verification (e.g., EIP-7932) for lower gas cost. |

Users' Ethereum EOAs remain quantum-vulnerable, but Sietch's architecture isolates the shielded identity from the source-chain identity. A compromised Ethereum key cannot spend or view existing shielded assets; it only affects the ability to initiate new deposits from that address.

#### PQC completion criteria

The protocol is considered post-quantum when all of the following hold:

1. The polynomial commitment scheme is hash-based (FRI or equivalent). No KZG, no BN254 pairings, no trusted setup.
2. Bridge verifier contracts accept only hash-based proofs (or a STARK-to-PQC-SNARK wrapper where the outer layer is also post-quantum).
3. Bridge administrative keys, validator signatures and node identities use post-quantum schemes.
4. No ECDLP assumption appears anywhere in the protocol's security model.

Key derivation, note commitments, nullifiers and Merkle paths already meet criterion 4. The proof system, the bridge owner's key, validator signatures and node identities do not. Seeds are not encrypted at rest today.

#### Retroactive privacy

Quantum computers do not threaten the confidentiality of past Sietch transactions. Commitments and nullifiers are Poseidon hashes; recovering a preimage requires inverting the hash, not solving a discrete log. Grover's quadratic speedup for hash preimage search is consumed by error correction overhead and is not a practical threat. Unlike protocols that use ECDH for note encryption (e.g., Zcash Sapling, Monero), Sietch's note layer has no ECDH-based confidentiality to retroactively break.

#### Timeline and prioritization

| Priority | Action | Target phase |
| --- | --- | --- |
| Critical | Evaluate FRI-backed proving frameworks; select compilation target | Testnet |
| Critical | Prototype STARK/FRI verifier contract; benchmark EVM gas cost | Testnet |
| High | Implement STARK-to-Groth16 wrapping as transitional verifier path | Testnet / pre-mainnet |
| High | Migrate bridge admin to smart contract wallet with PQC signature verification | Pre-mainnet |
| Medium | Full FRI-native verifier deployment (no Groth16 wrapper) | Post-mainnet upgrade |
| Medium | Adopt Ethereum-native PQC precompiles when available | Ethereum-dependent |

---

## 6. Tokenomics

> [!IMPORTANT]
> SIETCH is a functional protocol component. This section describes the token's operational role in the network. Nothing in this section should be interpreted as a promise of financial return, and no projection of future token price or protocol fee volume is made.

### Multi-token model

| Token type | Examples | Function | Backing |
| --- | --- | --- | --- |
| **Shielded assets** | pETH, pUSDT | Private representation of a deposited source-chain asset | Always 1:1 backed by the corresponding asset locked in its source-chain bridge contract. Not separate assets: cryptographic commitments representing claims on deposited funds. |
| **SIETCH** | N/A | Planned, not built yet: pay for operators and advisory votes | Functional protocol component. No fixed backing. |

Users interact with shielded assets (such as pETH) for payments. They do not need to acquire or hold SIETCH to send, receive, or withdraw. Currently, only pETH is operational; additional shielded assets will be activated as their source-chain bridges are deployed.

### SIETCH token

**Total supply:** 570,000,000 SIETCH (fixed cap; no inflation mechanism).

**Functional roles:**

| Function | Detail |
| --- | --- |
| Governance | Planned, not built yet: advisory votes. No contract reads them |
| Pay for operators | Planned, not built yet |

### Genesis allocation

| Bucket | % of supply | SIETCH | Vesting |
| --- | ---: | ---: | --- |
| Team and Advisors | 25.00% | 142,500,000 | 0% at TGE; founders and employees 12-month cliff then 36-month linear; advisors 6-month cliff then 18-month linear |
| Strategic Backer Pool | 19.00% | 108,300,000 | 0% at TGE; 12-month cliff then 24-month linear. No public token sale. |
| Treasury / DAO | 21.00% | 119,700,000 | Linear from TGE over 60 months; held behind a Foundation timelock |
| Community / Ecosystem | 30.00% | 171,000,000 | Per-program schedules (validator delegation, ecosystem grants, liquidity bootstrapping) and a community reserve with no release schedule |
| Public Liquidity / Launch | 5.00% | 28,500,000 | Set aside for public liquidity |
| **Total** | **100.00%** | **570,000,000** | |

Figures are the source-of-truth allocation from the Tokenomics document. Insider buckets (Team, Advisors, Strategic Backers, Treasury) receive 0% at TGE. See [Tokenomics](/tokenomics) for per-cohort cliffs, lockups, and the full unlock schedule.

### Fee model

Each bridge contract charges a flat deposit fee, hardcoded at the contract level. There is no percentage-based withdrawal fee. The fee rate is consistent across all supported assets; governance can adjust it per bridge.

```mermaid
flowchart LR
    Deposit["User deposits asset"] --> Bridge["Source-chain bridge"]
    Bridge --> Fee["Protocol fee"]
    Bridge --> Reserve["Exit reserve"]
    Bridge --> Principal["Principal (locked 1:1 as shielded asset)"]
    Fee --> Treasury["Treasury address"]
    Reserve --> ExitPool["Exit reserve pool"]
```

**Use of protocol fees** (governance-configurable after mainnet):

| Destination | Purpose |
| --- | --- |
| Protocol development | Engineering, audits, infrastructure |
| Validator compensation | Ongoing compensation for computational work performed |
| Gas and sponsor operations | Cover source-chain gas for sponsored withdrawals |

Specific ratios among these destinations are governance-configurable and will be published before mainnet.

**Exit reserve:** Each deposit contributes a fixed absolute amount to a pooled gas reserve (denominated in the source-chain's native unit). This reserve reimburses third-party sponsors who submit withdrawal transactions on behalf of users. The per-deposit reserve rate is governance-settable per bridge. This design means users can withdraw assets without holding a separate gas token or paying a withdrawal fee.

### Progressive decentralization

Over time, the share of supply held by the founding team is expected to fall relative to validator compensation, community programs, and ecosystem grants as those schedules run. The aim is that no single party remains indispensable to operating the network.

---

## 7. Governance and Upgrades

### Current state (devnet)

| Component | Current controller | Target (mainnet) |
| --- | --- | --- |
| Bridge contract upgrade | Single owner key | Planned: no upgrades |
| State root | Validators sign state roots. A withdrawal shows the bridge that signature. No root is sent to Ethereum after each block. | Same |
| Treasury address | Contract owner | DAO governance vote |
| Fee parameters | Contract owner | DAO governance vote |
| Exit reserve rate | Contract owner | DAO governance vote |
| Emergency pause | Contract owner | 3-of-5 DAO multisig |

### Centralization disclosure

At the current devnet stage, a single key controls bridge upgrades and parameter changes. This is an explicit centralization risk and is documented as such. The migration to multisig and timelock governance is a prerequisite for mainnet launch.

The initial validator set is curated. Permissionless validator entry via SIETCH staking is a later-phase feature (see Roadmap). Until that transition is complete, the validator set is not permissionless.

### Governance mechanism (planned)

SIETCH holders will vote on:

- Protocol parameter changes (fee rate, exit reserve rate, time delay)
- Protocol treasury spending decisions
- Validator staking requirements

Specific thresholds (quorum, supermajority requirements, proposal lifecycle, veto mechanisms) are not finalized and will be published in a dedicated governance specification before mainnet.

### Emergency layers

| Layer | Trigger | Action | Who controls it |
| --- | --- | --- | --- |
| Pause | Critical bug discovered | Bridge pauses withdrawals; deposits remain open | Contract owner today. Planned: DAO multisig (3-of-5) |
| Upgrade | Bug fix ready | Planned: no upgrades | Planned: no upgrades |
| Escape hatch | No withdrawal with a new root has succeeded for 7 days | The original depositor can take back an ETH deposit. It doesn't cover tokens or money received from others. | The contract's code, which one owner key can upgrade today |

If no withdrawal with a new root has succeeded for 7 days, the original depositor can take back an ETH deposit. It doesn't cover tokens or money received from others. Planned, not built yet: an exit for whoever owns the money.

---

## 8. Roadmap

### Phase 0: Proof of concept (completed -- devnet live)

The devnet runs real proofs and a real bridge contract on a test Ethereum chain. It uses public test keys and has known weaknesses. Its proof system and its bridge will be replaced before the public testnet.

- ZK circuits (mint, transfer, burn) implemented and tested with real cryptographic proofs
- Bridge contract on a test Ethereum chain, with on-chain ZK verification
- On-chain SHPLONK/BN254 verifier operational
- Watcher batch proving pipeline (parallel proof generation with persistence)
- CLI wallet with full deposit/transfer/withdraw flow
- JSON-RPC node API (v1, frozen for PoC)
- End-to-end transaction lifecycle validated on devnet
- Deposit service fee parameters operational (per contract configuration)

### Phase 1: Testnet (in active development)

**Depends on:** Phase 0 completion (done)

- Validator set expansion to a curated multi-node set
- Web application (deposit, send, withdraw)
- Address format standardization and coin type registration

### Phase 2: Security and audit

**Depends on:** Phase 1 feature-complete; multisig deployed

- An outside audit (bridge contract, ZK circuits, state machine) is planned before mainnet. No date is set.
- Bug bounty program launch
- Formal invariant specification for bridge contract
- Testnet stress testing (sustained high-throughput minting, concurrent withdrawals)

### Phase 3: Mainnet

**Depends on:** Audit completion; multisig and timelock deployed; governance framework published

- Ethereum mainnet bridge deployment
- SIETCH token genesis distribution
- DAO governance activation
- Public validator set with SIETCH stake requirements
- Planned: the check of addresses works before the first real deposit.

### Phase 4: Ecosystem expansion

**Depends on:** Mainnet stability; anonymity set growth

- Wallet integrations (MetaMask Snap for Ethereum; chain-native wallet support for other ecosystems)
- Dandelion++ network-layer privacy

### What is not on the roadmap

- Using locked bridge collateral in external protocols (adds smart contract dependency risk on the bridge invariant)
- Fixed-denomination withdrawals (no evidence of need; arbitrary amounts are sufficient)
- Cross-chain bridges for SIETCH token (deferred until counterparty integration requirements are concrete)

---

## 9. Risks and Limitations

### Technical risks

| Risk | Severity | Detail |
| --- | --- | --- |
| Unaudited code | High | No third-party audit has been completed. The codebase is tested but not independently reviewed. Timeline for audit engagement is not finalized. |
| Novel circuit design | Medium | The ZK circuits use established primitives (Poseidon, Halo2, BN254) but the specific circuit composition has not been formally verified. |
| Proving key integrity | Medium | Users must download proving keys on first use. Integrity is checked cryptographically, but a compromised CDN could serve malicious keys. Content-addressed fallback reduces this exposure. |
| Client-side proof generation performance | Medium | Proof generation time varies by device capability. Mobile devices may experience longer generation times. |
| Commonware consensus maturity | Medium | The consensus layer uses Commonware primitives that are newer than established BFT implementations. |
| Multi-chain bridge surface area | Medium | Each additional source chain introduces a new bridge contract with its own security profile, verification model, and trust assumptions. Non-EVM chains require novel bridge designs that have not been specified or audited. |

### Operational risks

| Risk | Severity | Detail |
| --- | --- | --- |
| Key-person dependency | High | The protocol is currently developed by a small team. Bus factor is low. |
| Validator set centralization at launch | High | The initial validator set is curated, not permissionless. Censorship resistance is limited until the set grows and transitions to permissionless entry. |
| Single upgrade key (testnet) | High | Bridge upgrades are currently controlled by a single key. This is a known centralization vector being addressed before mainnet. |
| Proving key distribution | Medium | The CDN and IPFS hosting are not yet operational for production. |

### Regulatory risks

| Risk | Detail |
| --- | --- |
| Token classification uncertainty | SIETCH is described in this document as a functional protocol component for network operations and governance. Regulators may still apply securities or other frameworks depending on facts and jurisdiction. A newly launched network with concentrated token distribution can present a different factual posture than an established, broadly distributed network. Broader participation in validation and governance over time is the primary mitigation this document describes for that uncertainty. |
| Privacy protocol scrutiny | Privacy-preserving protocols face ongoing regulatory attention. Recent U.S. Treasury reporting on digital assets and illicit finance (including materials published in March 2026) and related DOJ enforcement guidance discuss legitimate uses of privacy tools alongside other enforcement priorities; that does not guarantee future treatment, and policy can change. |
| Developer liability | The question of whether software developers face money transmitter obligations is legally unresolved in some jurisdictions. |
| International variance | Regulatory frameworks differ by jurisdiction. Users are responsible for compliance with their local laws. |

### Dependency risks

| Dependency | Risk |
| --- | --- |
| Source-chain L1s | Bridge security is inherited from each source chain. A consensus failure on any supported chain would affect that chain's bridge. Currently: Ethereum. Each additional chain introduces its own dependency risk profile. |
| Withdrawal sponsor infrastructure | If sponsors are unavailable on a given chain, sponsored withdrawals fail for that chain. Users can still submit proofs directly at higher gas cost. |
| List of blocked addresses (planned) | If its updates stop, new listings don't count. Listed addresses stay blocked, and everyone else is still paid. |

### Open problems

- Governance mechanism design is incomplete: quorum thresholds, proposal lifecycle, and veto mechanisms are not specified.
- Slashing conditions for validators are not defined.
- Non-EVM bridge designs have not been specified beyond the data model and `asset_id` integration point.
- Network-layer privacy (Dandelion++) is deferred to V2; Tor-compatible nodes are the V1 mitigation.

---

## 10. References, Audits, and Reproducibility

### Academic references

| Reference | Relevance |
| --- | --- |
| Ben-Sasson et al., "Zerocash: Decentralized Anonymous Payment" (2014) | Shielded pools and nullifier-based spending |
| Bünz et al., "Bulletproofs: Short Proofs for Confidential Transactions" (2018) | Range proofs and value-hiding commitments |
| Grassi et al., "Poseidon: A New Hash Function for Zero-Knowledge Proof Systems" (2021) | Poseidon as used in Sietch ZK circuits |
| Zcash Orchard Protocol Specification | Note layout, nullifiers, Merkle tree design |
| [The Halo2 Book](https://zcash.github.io/halo2/) | Halo2 proving system |
| Babbush et al., "Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations" (2026), [arXiv:2603.28846](https://arxiv.org/abs/2603.28846) [quant-ph], [DOI 10.48550/arXiv.2603.28846](https://doi.org/10.48550/arXiv.2603.28846) | Quantum cost estimates for 256-bit ECDLP; attack taxonomy (on-spend, at-rest, on-setup); PQC migration notes |
| Ben-Sasson et al., "Fast Reed-Solomon Interactive Oracle Proofs of Proximity" (STOC 2018) | FRI; hash-based polynomial commitments in STARK-style systems |

### Tooling and dependencies

| Component | Stack |
| --- | --- |
| ZK circuits | Rust; Halo2 proving with Poseidon primitives |
| On-chain verifier | SHPLONK/BN254 verifier bytecode from circuit definitions |
| Bridge contract | Solidity (current stable); OpenZeppelin upgradeable patterns; Foundry tests |
| Consensus | Commonware (Rust) |
| Client-side wallet | Rust to WASM (browser); native desktop/CLI |

The Halo2 fork referenced by the implementation has been audited by Trail of Bits and Spearbit. Poseidon code follows an independently audited lineage.

### Deployed contracts

The bridge contracts run on our own test Ethereum chain.

Mainnet addresses will be published after the security audit completes and the governance multisig is live. Additional chains will be listed as each deployment reaches readiness.

### Audit reports

None as of this version. An outside audit is planned before mainnet. No date is set.

### Testnet access

The devnet runs real proofs and a real bridge contract on a test Ethereum chain. It uses public test keys and has known weaknesses. Its proof system and its bridge will be replaced before the public testnet. The node RPC surface (JSON-RPC v1) is documented and frozen for this phase. Testnet access details will be published through official channels.

---

## Glossary

| Term | Definition |
| --- | --- |
| **Shielded asset (such as pETH)** | Privacy-preserving representation of a deposited source-chain asset in Sietch. Backed 1:1 by the asset locked in that chain's bridge contract. pETH is the first shielded asset (Ethereum/ETH). |
| **SIETCH** | The network's own token. Fixed total supply: 570,000,000. There is no staking. Pay for operators and advisory votes are planned, not built yet. Users don't need it. |
| **Shielded note** | Commitment to ownership of an amount of a shielded asset (e.g. pETH). Stored as a leaf in the commitment Merkle tree. |
| **Commitment** | ZK-friendly hash of note fields (asset id, owner, value, blinding). On-chain publication hides note contents. |
| **Nullifier** | Value derived from the note and nullifier key; published on spend to prevent double-spending. |
| **Commitment tree** | Append-only Merkle tree (ZK-oriented hash) of all note commitments. |
| **Nullifier key (nk)** | Secret key that authorizes spending a note; derived from the wallet seed. |
| **Owner** | Public Sietch identifier from the nullifier key (one-way); included in commitments. |
| **Bridge contract** | Source-chain contract or program that locks deposits and releases funds after a valid ZK withdrawal proof. Ethereum is the first deployment. |
| **Exit reserve** | Pooled gas reserve from per-deposit contributions; reimburses sponsors who broadcast user withdrawals. |
| **State root** | Commitment tree root. Validators sign state roots. A withdrawal shows the bridge that signature. No root is sent to Ethereum after each block. |
| **Escape hatch** | Lets the original depositor take back an ETH deposit if no withdrawal with a new root has succeeded for 7 days. It doesn't cover tokens or money received from others. Today one owner key can change this by upgrading the contract. |
| **UUPS** | Universal Upgradeable Proxy Standard: upgrade logic in the implementation; proxy bytecode is fixed. |
| **Halo2** | Sietch's proof system: polynomial IOPs with KZG over BN254. Universal setup (Hermez Perpetual Powers of Tau); no per-circuit trusted setup. |
| **BN254** | Curve for proof verification. EVM precompiles (EIP-196/197) on Ethereum; other chains use their own verifier paths. |
| **Poseidon** | Circuit-efficient hash for commitments, nullifiers, keys, and the Merkle tree. |
| **BFT** | Byzantine fault tolerance: Sietch tolerates fewer than one-third dishonest validators. |
| **Source chain** | Public chain where the original asset lives (e.g. Ethereum for ETH); each has its own bridge. |
| **asset_id** | Field identifying asset type and source chain; enforces conservation per asset in the unified pool. |
| **BSL** | Business Source License: source is public and auditable; commercial use is restricted for a defined period, after which the license converts to an approved open-source license. |

---

## Disclaimer

This document describes the design, architecture, and intended operation of the Sietch protocol. It is provided for informational purposes only.

**No financial advice.** Nothing here is financial, legal, or tax advice. This document does not forecast token price, fee parameters, or other economic outcomes.

**No guarantee of completeness.** The protocol is under active development. Features, parameters, and timelines in this document may change. The roadmap states current intent and is not a commitment.

**Software, not a service.** The contracts and these documents are public on GitHub. Use is at your own risk.

**Audit status.** The protocol has not been independently audited as of this version. Review Section 9 before relying on this design.

**Regulatory status.** SIETCH is a functional protocol token. Treatment under law varies by jurisdiction. You are responsible for compliance where you operate.

**No warranty.** The software is provided "as is," without warranty of any kind, express or implied.

---

## Citation Log

| Claim | Source |
| --- | --- |
| [CIT-01] Privacy coin market cap $24-34B, $250B+ annual volume, 11.4% share | Primary: [CoinLaw](https://coinlaw.io/privacy-coins-vs-regulatory-compliance-statistics/). Additional: [Chainalysis 2026 Crypto Crime Report](https://www.chainalysis.com/reports/crypto-crime-2026/) (crime/compliance context for privacy-related flows); [Blockworks Research, Programmable Privacy Landscape](https://app.blockworksresearch.com/unlocked/programmable-privacy-landscape) (Oct 2025 overview) |
| Halo2-axiom audited by Trail of Bits and Spearbit | Axiom audit reports (linked from crates.io) |
| Poseidon-primitives audited (Scroll fork) | Scroll audit reports |
| RAILGUN ~$94M TVL | Public dashboards and RAILGUN documentation |
| EIP-196/197 BN254 precompiles | Ethereum Yellow Paper; EIP-196/197 |
| BFT requires n >= 3f+1 | Standard BFT references (PBFT, Tendermint) |

---

## Changes

- **0.6.3 (December 2026):** The genesis allocation table no longer mentions exchange listings for the Public Liquidity bucket, in line with the tokenomics document. No number changed.
- **0.6.2 (December 2026):** Removed a wrong condition in three places: the emergency exit doesn't need an earlier withdrawal to have succeeded.
- **0.6.1 (December 2026):** Corrected seven lines about today's bridge: who can take or release funds, how a withdrawal is checked, who can pause the bridge, and when a depositor can take back ETH.
- **0.6.0 (December 2026):** Corrected what this document says about today's devnet: privacy, what the bridge trusts, wallet storage, upgrades, tests, audits and supported assets. Removed features that don't exist. What is planned is now marked as planned.
