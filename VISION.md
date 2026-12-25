# Sietch Vision

> **Version:** 1.3.1
> **Date:** December 2026
> **Status:** Public summary. Subject to refinement as the protocol matures.

> Sietch is a privacy-first payment network. This document explains what it does and why it exists. It is not investment advice. It does not promise any financial return, and it says nothing about token prices or fee volume. You do not need to hold SIETCH to deposit, send, or withdraw money on the network.

## Table of Contents

- [1. The Problem](#1-the-problem)
- [2. The Solution](#2-the-solution)
- [3. Who Sietch Is For](#3-who-sietch-is-for)
- [4. Core Principles](#4-core-principles)
- [5. What Sietch Is Not](#5-what-sietch-is-not)
- [6. What Sietch Checks, and What It Does Not](#6-what-sietch-checks-and-what-it-does-not)
- [7. Two Tokens, Two Jobs](#7-two-tokens-two-jobs)
- [8. The Name](#8-the-name)
- [9. Path Forward](#9-path-forward)
- [Changes](#changes)

## 1. The Problem

When you pay someone on most blockchains, the whole world can watch. Your address, their address, and the exact amount are written into a public record that never gets erased. Anyone can read it: your employer, the person you bought a coffee from, a company that sells your spending history, or someone who simply wants to know how much money you have.

Imagine if every time you paid for groceries, the receipt was pinned to a public noticeboard with your name on it forever. That is roughly how today's blockchains work.

People expect their money to be private. Cash is private. A bank transfer is private from the public, even if the bank can see it. Public blockchains are not. That gap is the main reason normal people use crypto to gamble on prices instead of to actually pay for things.

This is not about hiding wrongdoing. It is about a default that was wrong from the very first block: everything visible to everyone, all the time.

## 2. The Solution

Sietch is a separate payment network that connects to the public blockchains people already use. It does one thing, and it tries to do it well: let you move money privately. There are only three steps.

- **Deposit.** You send your coins into a Sietch contract on whatever network they live on.
- **Send.** Inside Sietch, you send a private version of those coins to anyone. The sender, the receiver, and the amount are all hidden.
- **Withdraw.** You take your coins back out to any address on the network you started from.

Behind the scenes, everyone's funds sit together in one shared, hidden pool. When you send money, the network can prove the payment is valid without ever revealing who sent what to whom. That proof is what cryptographers call a **zero-knowledge proof**: a way to prove something is true while keeping the details secret. The classic example is proving you know a password without ever typing it out. Sietch uses the same idea to prove a payment is legitimate without showing the payment.

The private coins inside Sietch are not new assets to speculate on. Each one is backed one-for-one by the real coins locked in the contract you deposited into. Think of it as your money wearing an invisibility cloak while it is inside the network. When you withdraw, the cloak comes off and you get your ordinary coins back.

The first network Sietch supports is Ethereum, where you deposit ETH and it becomes pETH ("private ETH") inside the pool. USDT on Ethereum is planned, shielded the same way (pUSDT).

There is a small flat fee when you deposit, and no percentage fee when you withdraw. Part of that deposit fee is set aside so that withdrawals can be paid for on your behalf, which means you do not need to keep spare coins around just to get your money out.

## 3. Who Sietch Is For

**Alice** does freelance work and pays **Bob**. She does not want her employer scrolling through a public ledger the next morning and seeing exactly who she paid and how much.

**Bob** receives the payment. He does not want his entire financial life on display to anyone who happens to know his wallet address.

Neither of them is doing anything wrong. They just want the everyday privacy they already get from a bank transfer or a handful of cash. That is the whole point of Sietch.

The same need shows up everywhere:

- A small business paying its suppliers without showing competitors what its costs are.
- Someone donating to a cause without broadcasting that support to the entire internet.
- A company making payroll or vendor payments without leaking its strategy through what flows in and out.
- A shop accepting crypto without publishing its daily sales figures to the world.

Sietch is built for ordinary, legitimate payments. It is not built to help anyone dodge the law.

## 4. Core Principles

| Principle | What it means |
|---|---|
| **Private by default** | Every payment inside Sietch is hidden. There is no privacy setting to switch on and no way to accidentally leave it off. |
| **No ID required** | The network never asks for your name, your documents, or any personal information. It does not have any to leak. |
| **Built with the rules in mind** | The new contracts are planned so that nobody can change them. Addresses on the official US sanctions list will be refused (planned, not built yet). |
| **Payments only** | Sietch is a way to pay people. It is not a trading platform, a lending app, or a place to chase returns. |
| **Checked on Ethereum** | Ethereum pays a withdrawal only if it gets a valid proof and the signature of Sietch's validators. So you also rely on the validators. Today's network is a test, not a place for real money. |
| **Open to read** | The contracts and these documents are public. Anyone can read them. |

## 5. What Sietch Is Not

- **Not a trading or lending platform.** No swaps, no loans, no yield, no liquidations.
- **Not a general blockchain.** It does not run arbitrary apps. Other networks already do that well.
- **Not a mixer.** Sietch is a payment network: you can pay, get paid and keep money in it.
- **Not a new asset to bet on.** The private coins inside Sietch are always just your deposited coins in disguise, backed one-for-one. SIETCH is a separate token used to run the network, not to pay people.

## 6. What Sietch Checks, and What It Does Not

Today Sietch checks neither addresses nor where money comes from. It does not ask who you are. Deposits and withdrawals are visible to everyone on Ethereum, so an exchange may ask you about them.

**Planned for after mainnet, not built yet:** if you agree, your wallet can show whoever asks which deposits a payout came from, and they then see the amounts, times and addresses.

**Planned, not built yet:** whoever is on the official US sanctions list can't deposit and can't receive a payout, not even through the emergency exit. A refused payout stays locked for as long as the address is on the list. Nobody can change the list alone, and a vote can take a mistake off it.

## 7. Two Tokens, Two Jobs

Sietch uses two separate tokens so that paying and running the network never get tangled up.

- **Shielded coins** (such as pETH) are the money you actually spend. Each is your deposited asset made private, always backed one-for-one by the real coins in the contract. You use them to send and receive payments. That is their only job. They do not earn anything and they are not used for voting.
- **SIETCH** is the network's own token. Today it is only a test asset. There is no staking, and nobody is paid in it. Planned, not built yet: pay for the operators, and advisory votes. SIETCH is not money for payments, and you never need it to use Sietch.

Keeping these two apart is deliberate. Mixing "the money I spend" with "the token that governs the system" muddles incentives and creates legal grey areas. Sietch refuses to blur that line.

For details on SIETCH supply, distribution, vesting, governance, and how operators are compensated, see the [Tokenomics](/tokenomics) document.

## 8. The Name

**Sietch** (`SIETCH`) comes from Frank Herbert's novel *Dune*.

In the book, a sietch is a hidden desert community: invisible to outsiders, fiercely guarded by the people who live there, and somehow the foundation of an entire civilization in the harshest place imaginable. Outsiders never stumble onto one. You only find a sietch if someone who belongs there shows you the way.

The network works on the same idea. It is a private place to move money, unseen by outside observers, protected by cryptographic proof instead of desert rock. The open public blockchains are the exposed sand all around it. Sietch is the sheltered space inside, where the things that should stay private actually do.

We are not affiliated with the *Dune* franchise or its owners. The reference is cultural, not commercial.

## 9. Path Forward

Right now Sietch is running on a development network. It is a test, and its proof system and bridge will be replaced before the public test network. A public test network is in active development. Ethereum is the first network Sietch connects to, so the first real launch will be there, but the privacy layer in the middle is built to plug into other blockchains afterward without being rebuilt. The launch will only happen after the system has passed outside security audits, survived serious attempts to break it, and proven it can run reliably under real load.

The order of priorities does not change:

1. **Keep funds safe.** Solid cryptography, audited code, and a design where nobody can seize your money. This is the goal and not today's state: today one owner key can change the contract.
2. **Stay on the right side of the law.** Planned, not built yet: addresses on the official US sanctions list will be refused.
3. **Make it fast and cheap.** Proofs that generate quickly enough that paying with Sietch feels normal.
4. **Spread out control.** More independent operators over time, open onboarding, and no single point of failure.
5. **Reach more networks.** Add support for additional blockchains and assets once the core is proven, so privacy is not tied to any single chain.

For the architecture, the threat model, the details of the proof system, and the roadmap, see the [Whitepaper](/whitepaper). For supply and distribution, see the [Tokenomics](/tokenomics).

## Changes

- **1.3.1 (December 2026):** Section 9 now says that one owner key can change the contract today. One principle in section 4 has a new name.
- **1.3.0 (December 2026):** Corrected what this document says about today's network: supported assets, withdrawals, the role of SIETCH, and what Sietch checks. What is planned is now marked as planned.
