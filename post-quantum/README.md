# Post-Quantum Accounts on Stellar

This guide covers ML-DSA signatures in Soroban contracts and the ML-DSA Account example, a contract account secured by a post-quantum key.

## Overview

ML-DSA is the post-quantum signature scheme that NIST standardized in [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf). From Protocol 30 ([CAP-87](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md)), a contract can verify ML-DSA signatures. A contract account can call the verification in `__check_auth` to accept a post-quantum signer.

| | |
|---|---|
| **Needs** | Protocol 30, soroban-sdk `30.0.0` or later, Stellar CLI 30 or later |
| **Status** | Live on Mainnet (Protocol 30) |
| **Scope** | Contract-level only. A transaction's source account and fee payer still sign with Ed25519. |

> **Warning:** Protocol 30 does not change the signatures that the network checks on a transaction envelope. Only the contract account's own authorization is post-quantum.

---

## ML-DSA Host Functions

The host has one function for each ML-DSA parameter set:

| Parameter set | Host function | Rust SDK | NIST security category | Public key | Signature |
|---------------|---------------|----------|------------------------|------------|-----------|
| ML-DSA-44 | `verify_sig_ml_dsa_44` | `env.crypto().ml_dsa_44_verify()` | 2 | 1312 bytes | 2420 bytes |
| ML-DSA-65 | `verify_sig_ml_dsa_65` | `env.crypto().ml_dsa_65_verify()` | 3 | 1952 bytes | 3309 bytes |
| ML-DSA-87 | `verify_sig_ml_dsa_87` | `env.crypto().ml_dsa_87_verify()` | 5 | 2592 bytes | 4627 bytes |

- Each function takes a public key, a message, a signature, and a **context**.
- The context is a domain separation string of 0 to 255 bytes that the signer chose. Pass empty bytes if the signer used no context.
- The call panics on a signature that is not valid, like `ed25519_verify()`.

---

## ML-DSA Account Example

A minimal contract account secured by a single ML-DSA-65 public key. It is the [Simple Account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/simple-account) with Ed25519 swapped for ML-DSA-65.

> **Warning:** This is _not_ a full account contract. It has no key rotation, recovery, or policy. Use it as an API reference only.

| Resource | Link |
|----------|------|
| **Docs** | [ML-DSA Account](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/ml-dsa-account) |
| **Code** | [`ml_dsa_account` in stellar/soroban-examples](https://github.com/stellar/soroban-examples) |
| **Codespaces** | [Open in GitHub Codespaces](https://github.com/codespaces/new?repo=stellar/soroban-examples&editor=web) |

### Run the Tests

```bash
git clone -b main https://github.com/stellar/soroban-examples
cd soroban-examples/ml_dsa_account
cargo test
```

### Build and Deploy

```bash
stellar contract build
# add --package soroban-ml-dsa-account-contract inside the soroban-examples workspace

stellar contract deploy \
  --wasm target/wasm32v1-none/release/soroban_ml_dsa_account_contract.wasm \
  --source-account alice \
  --network testnet \
  -- \
  --public_key <PUBLIC_KEY_HEX>
```

The constructor takes the owner's 1952-byte ML-DSA-65 public key as hex. The docs page shows how to generate a keypair in JavaScript, Python, Go, Java, and Rust.

### How It Works

- The contract stores one ML-DSA-65 public key.
- `__check_auth` verifies the signature over the 32-byte `signature_payload` with `ml_dsa_65_verify`.
- The signature is pure ML-DSA, not the pre-hashed HashML-DSA variant.
- The contract uses an empty context. The signer and the contract must agree on the context, or verification fails.
- A failed check surfaces as the host error `Error(Crypto, InvalidInput)`.

---

## Signing Libraries

The Stellar SDKs, the Stellar CLI, and most wallets do not create ML-DSA keys or signatures yet. Bring your own signing library. Each of these signs with an empty context by default:

| Language | Library |
|----------|---------|
| JavaScript | [`@noble/post-quantum`](https://www.npmjs.com/package/@noble/post-quantum) (`ml_dsa65`), runs in Node.js and the browser |
| Python | [`cryptography`](https://cryptography.io/) `48.0.0` or later (`MLDSA65PrivateKey`) |
| Go | [`github.com/cloudflare/circl`](https://pkg.go.dev/github.com/cloudflare/circl/sign/mldsa/mldsa65) (`sign/mldsa/mldsa65`) |
| Java | [Bouncy Castle](https://www.bouncycastle.org/) (`org.bouncycastle:bcprov-jdk18on`), or Java 24+ with no extra dependency ([JEP 497](https://openjdk.org/jeps/497)) |
| Rust | [`ml-dsa`](https://crates.io/crates/ml-dsa) (`MlDsa65`) |

To authorize from the account, sign the `signature_payload` and set the auth entry's signature to the 3309 signature bytes as an `ScVal` of type `Bytes`. In JavaScript, `authorizeEntry` from `@stellar/stellar-sdk` takes a callback that does this.

---

## Community Demos

These projects use their own signing context, so their signatures do not verify against the ML-DSA Account example.

| Project | What it shows |
|---------|---------------|
| [Post-quantum Stellar tour](https://github.com/kalepail/pq-wallet-tour) | Browser demo: deploys ML-DSA-65 accounts to testnet, signs a payment with `@noble/post-quantum`, compares cost with an Ed25519 account |
| [ML-DSA smart account demo](https://github.com/brunomlr/mldsa-smart-account-demo) | An ML-DSA-65 signer on an unmodified [OpenZeppelin smart account](https://github.com/OpenZeppelin/stellar-contracts) through a small verifier contract, with a TypeScript library and web demo |
| [Manatee Wallet](https://github.com/lightsail-network/manatee-wallet) | Passkey smart-account wallet (beta, not yet audited) that uses ML-DSA as a recovery code, a second signer, and native ML-DSA passkeys |

---

## Resources

- [ML-DSA and post-quantum signatures](https://developers.stellar.org/docs/learn/fundamentals/contract-development/authorization#ml-dsa)
- [ML-DSA Account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/ml-dsa-account)
- [Smart wallets: ML-DSA on Stellar](https://developers.stellar.org/docs/build/guides/contract-accounts/smart-wallets#ml-dsa-on-stellar)
- [CAP-87](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md)
- [Software Versions](https://developers.stellar.org/docs/networks/software-versions)
- [Smart Account Kit](../wallet-integration/smart-account-kit.md) (passkey smart accounts)
