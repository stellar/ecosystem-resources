# Soroban Smart Contract Development

This guide covers the fundamentals of developing smart contracts on Stellar using Soroban and the Rust SDK.

## Overview

Soroban is Stellar's smart contract platform. Contracts are written in Rust and compile to WebAssembly (WASM).

## Getting Started

### Prerequisites

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Add WASM target (Rust 1.91+ for soroban-sdk 30; the target itself needs 1.84+)
rustup target add wasm32v1-none

# Install Stellar CLI
cargo install --locked stellar-cli
```

### Create a New Project

```bash
stellar contract init my-contract
cd my-contract
```

### Project Structure

```
my-contract/
├── Cargo.toml          # workspace manifest (no top-level src/)
├── Cargo.lock
├── README.md
└── contracts/
    └── hello_world/
        ├── Cargo.toml
        ├── Makefile
        └── src/
            ├── lib.rs
            └── test.rs
```

## Basic Contract

```rust
#![no_std]
use soroban_sdk::{contract, contractimpl, symbol_short, Env, Symbol};

#[contract]
pub struct HelloContract;

#[contractimpl]
impl HelloContract {
    pub fn hello(env: Env, to: Symbol) -> Symbol {
        symbol_short!("Hello")
    }
}
```

## Storage Types

Soroban has three storage types with different characteristics:

| Type | Duration | Cost | Use Case |
|------|----------|------|----------|
| **Temporary** | Until TTL expires (then deleted permanently, unrestorable) | Cheapest | Cache, sessions |
| **Persistent** | Until TTL expires (archived, restorable) | Highest | User data, balances |
| **Instance** | Tied to the contract instance's TTL | Highest (same tier as persistent) | Config, admin settings |

TTLs are network parameters and can be extended with `extend_ttl` — there is no fixed duration. The minimum TTLs differ between Mainnet and Testnet:

| New entry | Mainnet minimum | Testnet minimum |
|-----------|-----------------|-----------------|
| **Temporary** | 17,280 ledgers (about 1 day) | 720 ledgers (about 1 hour) |
| **Persistent** or **Instance** (also when restored) | 2,073,600 ledgers (about 120 days) | 120,960 ledgers (about 7 days) |

The maximum TTL of any entry is 3,110,400 ledgers (about 180 days) on both networks. Validators can vote to change these values. See [Resource Limits & Fees](https://developers.stellar.org/docs/networks/resource-limits-fees#lifetimes) for the current values and how to read them.

### Temporary Storage

```rust
// Temporary: Cheapest. A new entry lives at least about 1 day on Mainnet, about 1 hour on Testnet
e.storage().temporary().set(&key, &value);
let val: i128 = e.storage().temporary().get(&key).unwrap_or(0);
```

### Persistent Storage

```rust
// Persistent: Main storage for user data
e.storage().persistent().set(&key, &value);
let val: i128 = e.storage().persistent().get(&key).unwrap_or(0);

// Extend TTL to prevent archival
e.storage().persistent().extend_ttl(&key, 100, 1000);
```

### Instance Storage

```rust
// Instance: Stored with the contract instance
e.storage().instance().set(&key, &value);
let admin: Address = e.storage().instance().get(&symbol_short!("admin")).unwrap();
```

## Data Types

### Common Types

```rust
use soroban_sdk::{
    Address,    // Stellar addresses (G... or C...)
    Bytes,      // Raw bytes
    BytesN,     // Fixed-length bytes
    Map,        // Key-value map
    String,     // UTF-8 string
    Symbol,     // Short identifier (max 32 chars)
    Vec,        // Dynamic array
    Val,        // Generic value
};
```

### Custom Types

```rust
use soroban_sdk::contracttype;

#[contracttype]
#[derive(Clone)]
pub struct TokenMetadata {
    pub name: String,
    pub symbol: Symbol,
    pub decimals: u32,
}

#[contracttype]
pub enum DataKey {
    Balance(Address),
    Allowance(Address, Address),
    Admin,
}
```

## Authorization

### Requiring Auth

```rust
pub fn transfer(e: &Env, from: Address, to: Address, amount: i128) {
    // Verify the caller is authorized to act as 'from'
    from.require_auth();

    // ... transfer logic
}
```

### Auth with Arguments

```rust
pub fn transfer(e: &Env, from: Address, to: Address, amount: i128) {
    // Verify auth with specific arguments
    from.require_auth_for_args((&to, amount).into_val(e));

    // ... transfer logic
}
```

## Events

Define each event as a struct with `#[contractevent]`, then call `.publish(&env)` on it. Without a `topics` list, the first topic is the struct name. Fields marked `#[topic]` follow it as more topics.

```rust
use soroban_sdk::{contractevent, Address, Env};

#[contractevent(data_format = "single-value")]
pub struct Transfer {
    #[topic]
    from: Address,
    #[topic]
    to: Address,
    amount: i128,
}

pub fn transfer(env: Env, from: Address, to: Address, amount: i128) {
    // transfer logic omitted here
    Transfer { from, to, amount }.publish(&env);
}
```

See [Publish events from a Rust contract](https://developers.stellar.org/docs/build/guides/events/publish) for more event shapes.

## Cross-Contract Calls

```rust
use soroban_sdk::{contract, contractimpl, Address, Env};

mod token {
    soroban_sdk::contractimport!(
        file = "../token/target/wasm32v1-none/release/token.wasm"
    );
}

#[contract]
pub struct MyContract;

#[contractimpl]
impl MyContract {
    pub fn transfer_token(
        e: Env,
        token_address: Address,
        from: Address,
        to: Address,
        amount: i128
    ) {
        let client = token::Client::new(&e, &token_address);
        client.transfer(&from, &to, &amount);
    }
}
```

## Testing

### Unit Tests

```rust
#![cfg(test)]
use super::*;
use soroban_sdk::Env;

#[test]
fn test_hello() {
    let env = Env::default();
    let contract_id = env.register(HelloContract, ());
    let client = HelloContractClient::new(&env, &contract_id);

    let result = client.hello(&symbol_short!("World"));
    assert_eq!(result, symbol_short!("Hello"));
}
```

### Running Tests

```bash
# Run tests (test utilities are enabled automatically for tests)
cargo test

# Build the deployable WASM
stellar contract build
```

### Integration Tests

```rust
#![cfg(test)]
use soroban_sdk::{testutils::Address as _, Address, Env};

#[test]
fn test_with_auth() {
    let env = Env::default();
    env.mock_all_auths();  // Auto-approve all auth requests

    let admin = Address::generate(&env);
    let user = Address::generate(&env);

    // ... test logic
}
```

## Building & Deploying

### Build

```bash
stellar contract build
```

Use a `stellar-cli` whose major version is the same as or newer than the `soroban-sdk` major version. With `soroban-sdk` 30, running `cargo build --target wasm32v1-none --release` directly, or building with an older `stellar-cli`, fails with the error `soroban-sdk requires stellar-cli v30.0.0+ to build a contract`.

### Deploy to Testnet

```bash
# Configure identity
stellar keys generate alice --network testnet
stellar keys fund alice --network testnet

# Deploy
stellar contract deploy \
  --wasm target/wasm32v1-none/release/my_contract.wasm \
  --source alice \
  --network testnet
```

### Invoke

```bash
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source alice \
  --network testnet \
  -- \
  hello \
  --to World
```

## Common Pitfalls

### 1. Panic Handling

```rust
// Bad: Panics with unhelpful message
let value = storage.get(&key).unwrap();

// Good: Explicit error handling
let value = storage.get(&key).unwrap_or_else(|| panic!("Key not found"));

// Better: Return Result type
pub fn get_value(e: &Env, key: Symbol) -> Result<i128, Error> {
    e.storage().persistent().get(&key).ok_or(Error::NotFound)
}
```

### 2. Integer Overflow

```rust
// Bad: Can panic on overflow
let total = a + b;

// Good: Checked arithmetic
let total = a.checked_add(b).expect("overflow");
```

### 3. Missing Authorization

```rust
// Bad: Anyone can call this!
pub fn set_admin(e: Env, new_admin: Address) {
    e.storage().instance().set(&symbol_short!("admin"), &new_admin);
}

// Good: Require current admin auth
pub fn set_admin(e: Env, new_admin: Address) {
    let current_admin: Address = e.storage().instance().get(&symbol_short!("admin")).unwrap();
    current_admin.require_auth();
    e.storage().instance().set(&symbol_short!("admin"), &new_admin);
}
```

### 4. Storage TTL

```rust
// Remember to extend TTL for persistent storage
pub fn deposit(e: &Env, user: Address, amount: i128) {
    let key = DataKey::Balance(user.clone());
    let balance: i128 = e.storage().persistent().get(&key).unwrap_or(0);
    e.storage().persistent().set(&key, &(balance + amount));

    // Extend TTL to prevent archival
    e.storage().persistent().extend_ttl(&key, 100, 1000);
}
```

Reads, writes, and automatic restoration do not extend a TTL. A TTL is extended only when a contract calls `extend_ttl()`, `extend_ttl_with_limits()`, or one of the matching `env.deployer()` functions, or when someone submits an `ExtendFootprintTTLOp`. Restored entries, whether restored automatically or with a `RestoreFootprintOp`, start at the minimum TTL, so extend them if they need to stay live longer. See [State archival](https://developers.stellar.org/docs/learn/fundamentals/contract-development/storage/state-archival).

### 5. SDK Newer Than the Network

The network rejects the upload of a contract built for a newer protocol with the error `contract protocol number is newer than host`. Testnet upgrades to a new protocol before Mainnet. A contract built with a newer SDK can upload on Testnet and fail on Mainnet. Use the `soroban-sdk` version that [Software Versions](https://developers.stellar.org/docs/networks/software-versions) lists for the protocol your target network runs.

## Resources

- [Stellar Developer Docs - Smart Contracts](https://developers.stellar.org/docs/build/smart-contracts)
- [Soroban Examples](https://github.com/stellar/soroban-examples)
- [Soroban SDK Docs](https://docs.rs/soroban-sdk/latest/soroban_sdk/)
- [OpenZeppelin Stellar Contracts](https://github.com/OpenZeppelin/stellar-contracts)
- [Testing Guide](https://stellar.org/blog/developers/the-definitive-guide-to-testing-smart-contracts-on-stellar)
