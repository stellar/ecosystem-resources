# Quantum Readiness on Stellar

This guide covers post-quantum ML-DSA signatures on Stellar: what works today, who can use them, and how to add an ML-DSA signer to a contract account.

## Overview

Ed25519, the signature scheme Stellar accounts use today, isn't broken. No quantum computer that exists today can forge it. In theory, a large enough one could, and moving a network to new signatures takes years. SDF's [Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan) moves the network to post-quantum signatures in stages. The first stage is live: since Protocol 30 ([CAP-87](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md)), contracts can verify ML-DSA signatures. ML-DSA is the post-quantum scheme that NIST standardized in [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf).

> **Latest status:** [Quantum Readiness on Stellar](https://stellar.org/quantum-readiness) is SDF's hub for where each stage stands, updates, an FAQ, and network status. If anything here disagrees with it, trust that page.

| Stage | What it covers | Status |
|-------|----------------|--------|
| Stage 1 | ML-DSA verification in smart contracts, for contract accounts (`C...` addresses). ML-DSA-44, ML-DSA-65, and ML-DSA-87. | Live on Mainnet since Protocol 30 |
| Stage 2 | Post-quantum signers on `G...` addresses, without changing the public key or moving balances | Planned for Q1 2027 |
| Stage 3 | Deprecating Ed25519 signatures for new transaction authorization | Preparation planned by Q2 2027. Activation depends on quantum computing progress and ecosystem readiness. |

Network consensus moves separately, through a future upgrade to the Stellar Consensus Protocol. Stages 2 and 3 are plans, and their timing can change. The [Quantum Readiness on Stellar](https://stellar.org/quantum-readiness) page has the latest status.

### Who Can Use It Today

| If you build... | Can you use it now? | What to do |
|-----------------|---------------------|------------|
| Contract account wallets (`C...`): smart, passkey, and embedded wallets | Yes | Add an ML-DSA signer to the account |
| Contracts that use `require_auth` (DeFi, SEP-41 tokens) | Already compatible, in most cases | Usually nothing. Review contracts that verify signatures themselves or assume every user has a `G...` address |
| `G...` wallets, exchanges, custodians, anchors, asset issuers | Not yet | Plan for Stage 2 |
| Relayers and fee payers | Not yet | Keep signing with Ed25519 |

### What an ML-DSA Signer Protects

An ML-DSA signer protects what the contract account authorizes through `__check_auth`: moving funds, changing signers, upgrading code. It does not change the signatures the network checks on the transaction. The source account and fee payer are `G...` addresses and still sign with Ed25519.

> **Note:** An existing passkey does not become an ML-DSA key. Wallets add the ML-DSA key as its own signer, alongside the passkey or Ed25519 key.

> **Hackathon tip:** The Stellar SDKs, the Stellar CLI, and most wallets do not create ML-DSA keys or signatures yet. Bring your own signing library (see [below](#signing-libraries)). The community verifiers and demos are unaudited or in beta. Demo on testnet.

---

## ML-DSA Host Functions

| Parameter set | Host function | Rust SDK | NIST category | Public key | Signature |
|---------------|---------------|----------|---------------|------------|-----------|
| ML-DSA-44 | `verify_sig_ml_dsa_44` | `env.crypto().ml_dsa_44_verify()` | 2 | 1312 bytes | 2420 bytes |
| ML-DSA-65 | `verify_sig_ml_dsa_65` | `env.crypto().ml_dsa_65_verify()` | 3 | 1952 bytes | 3309 bytes |
| ML-DSA-87 | `verify_sig_ml_dsa_87` | `env.crypto().ml_dsa_87_verify()` | 5 | 2592 bytes | 4627 bytes |

- Each function takes a public key, a message, a signature, and a FIPS 204 context (0 to 255 bytes).
- They panic on a signature that is not valid, like `ed25519_verify()`.
- You need soroban-sdk `30.0.0` or later, and Stellar CLI 30 or later to build.

### Signing Libraries

Each one signs with an empty context by default.

| Language | Library |
|----------|---------|
| JavaScript | [`@noble/post-quantum`](https://www.npmjs.com/package/@noble/post-quantum) (`ml_dsa65`) |
| Python | [`cryptography`](https://cryptography.io/) `48.0.0` or later (`MLDSA65PrivateKey`) |
| Go | [`github.com/cloudflare/circl`](https://pkg.go.dev/github.com/cloudflare/circl/sign/mldsa/mldsa65) (`sign/mldsa/mldsa65`) |
| Java | [Bouncy Castle](https://www.bouncycastle.org/), or Java 24+ with no extra dependency ([JEP 497](https://openjdk.org/jeps/497)) |
| Rust | [`ml-dsa`](https://crates.io/crates/ml-dsa) (`MlDsa65`) |

---

## Choosing a Setup

Settle these before your users hold keys. Full guide: [Choosing an ML-DSA Setup](https://developers.stellar.org/docs/build/quantum-readiness/choosing-a-setup).

- **Parameter set.** ML-DSA-65 is a common default. ML-DSA-87 has the largest margin and costs more. ML-DSA-44 is the cheapest. Record which parameter set each key uses, so you can move up later.
- **When ML-DSA is required.** If the account accepts Ed25519 _or_ ML-DSA for the same action, a quantum attacker skips ML-DSA. Require both signatures, or require ML-DSA for sensitive actions only, or use ML-DSA alone.
- **Context string.** The signer and the verifying contract must use the same bytes. There is no Stellar-wide standard yet. Document yours.
- **Key custody and recovery.** A 32-byte seed recreates the key. Make keys replaceable, and protect the recovery path as strongly as the actions it unlocks.

---

## Adding ML-DSA to an Existing Account

A contract account can add an ML-DSA signer and keep its `C...` address, balances, and existing signers. Full guide: [Adding ML-DSA to an Existing Account](https://developers.stellar.org/docs/build/quantum-readiness/upgrade-existing-accounts).

**Before you start:**
- Add the signer first, test it, then remove old signers. Never do both in one transaction.
- Close every bypass: any rule that still accepts a passkey alone is a way around ML-DSA.
- Budget for size. An ML-DSA-65 public key is 1952 bytes.

### OpenZeppelin Smart Accounts

[OpenZeppelin smart accounts](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts) (`v0.8.0` or later) hold an ML-DSA signer as an `External` signer that points to a verifier contract. OpenZeppelin does not ship an ML-DSA verifier yet ([feature request #1014](https://github.com/OpenZeppelin/stellar-contracts/issues/1014)), so use a community verifier.

| | ML-DSA smart account demo | Manatee Wallet |
|---|---|---|
| **Verifier** | [contracts/mldsa-verifier](https://github.com/brunomlr/mldsa-smart-account-demo/tree/main/contracts/mldsa-verifier) | [contracts/mldsa-verifier](https://github.com/lightsail-network/manatee-wallet/tree/main/contracts/mldsa-verifier) |
| **Parameter sets** | ML-DSA-65 | ML-DSA-44, ML-DSA-65, ML-DSA-87 |
| **Context string** | `nido-mldsa-v1` | `manatee-wallet/v1` |
| **Status** | Testnet demo, no license | Beta, MIT, deployed on Mainnet and testnet |

> **Warning:** These verifiers are community-maintained and, as far as the docs know, unaudited. Check the audit status and read the code before you rely on them.

Steps: deploy or reuse a verifier, generate the user's key, call `add_context_rule` with both the existing signer and the ML-DSA signer, test, then remove passkey-only rules with `remove_context_rule`. Keep a rule with the ML-DSA signer that can still manage the account.

### Custom Accounts

Your own `__check_auth` calls the host function (for example, `env.crypto().ml_dsa_65_verify()`). A deployed account gets the new check through a contract upgrade with `update_current_contract`, if it has an upgrade function. See [Upgrading Wasm bytecode](https://developers.stellar.org/docs/build/guides/conventions/upgrading-contracts) and [Migrate contract storage](https://developers.stellar.org/docs/build/guides/storage/migrate-contract-storage).

---

## Examples and Ecosystem Projects

Projects use different parameter sets and context strings, so signatures for one will not always verify against another. See [Post-Quantum Projects on Stellar](https://developers.stellar.org/docs/build/quantum-readiness/ecosystem).

| Project | What it is | Parameter sets | Context string |
|---------|-----------|----------------|----------------|
| [ML-DSA Account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/ml-dsa-account) | Minimal contract account with one ML-DSA-65 key, in [soroban-examples](https://github.com/stellar/soroban-examples). API reference only. | ML-DSA-65 | Empty |
| [Post-quantum Stellar tour](https://github.com/kalepail/pq-wallet-tour) | Browser tour: creates two ML-DSA-65 accounts on testnet and sends XLM between them | ML-DSA-65 | `stellar-pq-account:v1` |
| [Nido](https://nido.fyi) | Passkey smart account wallet ([source](https://github.com/nidohq/nido)) built on [Perch](https://github.com/stellar-registry/perch), a policy-driven smart account framework. Every rule requires both the passkey and an ML-DSA-65 signature. The ML-DSA key is derived from the passkey (WebAuthn PRF), so there is no seed phrase. Live on [testnet](https://test.nido.fyi), Mainnet planned. Not yet audited. | ML-DSA-65 | `nido-mldsa-v1` |
| [ML-DSA smart account demo](https://github.com/brunomlr/mldsa-smart-account-demo) | ML-DSA-65 signer on an OpenZeppelin smart account, with a TypeScript library and testnet scripts | ML-DSA-65 | `nido-mldsa-v1` |
| [Manatee Wallet](https://github.com/lightsail-network/manatee-wallet) | Passkey-only smart account wallet with ML-DSA by default. Beta, not yet audited. | ML-DSA-44, 65, 87 | `manatee-wallet/v1` (raw ML-DSA signers) |
| [Crossmint smart account](https://github.com/crossmint/stellar-smart-account) | Adds ML-DSA signers in v3. Not released yet, audit in progress. | ML-DSA-65, ML-DSA-87 | Empty |

---

## Resources

**Stellar docs:**
- [Quantum Readiness](https://developers.stellar.org/docs/build/quantum-readiness)
- [Choosing an ML-DSA Setup](https://developers.stellar.org/docs/build/quantum-readiness/choosing-a-setup)
- [Adding ML-DSA to an Existing Account](https://developers.stellar.org/docs/build/quantum-readiness/upgrade-existing-accounts)
- [Post-Quantum Projects on Stellar](https://developers.stellar.org/docs/build/quantum-readiness/ecosystem)
- [ML-DSA and post-quantum signatures](https://developers.stellar.org/docs/learn/fundamentals/contract-development/authorization#ml-dsa)
- [ML-DSA Account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/ml-dsa-account)

**Background:**
- [Quantum Readiness on Stellar](https://stellar.org/quantum-readiness): SDF's hub for status, updates, an FAQ, and network status
- [Introducing the Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan)
- [Stellar's Quantum Preparedness Update](https://stellar.org/blog/foundation-news/stellars-quantum-preparedness-update)
- [CAP-87](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md)
- [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf)

---

*Last updated: December 2026*
