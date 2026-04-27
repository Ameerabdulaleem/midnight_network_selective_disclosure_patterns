# Midnight Selective Disclosure Patterns

Implementation of all 4 selective disclosure patterns from the Midnight Network technical bounty challenge.

---

## Project Structure

```
midnight_selective_disclosure/
├── 01_direct_disclosure.compact    # Pattern 1: Simple public disclosure
├── 02_conditional_disclosure.compact  # Pattern 2: Disclose after validation
├── 03_derived_values.compact       # Pattern 3: Disclose computed results
├── 04_commit_reveal.compact        # Pattern 4: Two-phase commitment
├── 05_domain_separation.compact   # Cross-DApp unlinkability
├── 06_complete_example.compact    # Full age verification demo
├── selective_disclosure.main.compact  # Combined main contract
└── README.md                       # This file
```

---

## Pattern Overview

| Pattern | File | Use Case |
|---------|------|----------|
| Direct Disclosure | `01_direct_disclosure.compact` | Make private data public |
| Conditional Disclosure | `02_conditional_disclosure.compact` | Validate before disclosing |
| Derived Values | `03_derived_values.compact` | Compute and disclose results |
| Commit-Reveal | `04_commit_reveal.compact` | Sealed bids, auctions |

---

## Compiling the Contracts

### Prerequisites

- **Linux or Mac** - Windows not currently supported
- [Install Compact toolchain](https://docs.midnight.network/getting-started/installation)

### Compile Individual Pattern

```bash
# From the contracts directory
cd contracts

# Compile a single pattern
compact compile 01_direct_disclosure.compact managed/01_direct_disclosure.compact
```

### Compile Main Contract

```bash
# Compile the combined contract
compact compile selective_disclosure.main.compact managed/selective_disclosure.main.compact
```

### Expected Output

```
Compiling 1 circuits:
circuit "increment" (k=6, rows=26)
circuit "submitAmount" (k=6, rows=28)
...
```

---

## Testing on Local Devnet

### 1. Start the proof server

```bash
docker run -p 6300:6300 midnightntwrk/proof-server:8.0.3 midnight-proof-server -v
```

### 2. Deploy and test

```bash
# Using the example-hello-world template
git clone https://github.com/midnightntwrk/example-hello-world.git
cd example-hello-world
yarn install

# Replace contract with your compiled artifacts
cp -r ../midnight_selective_disclosure/managed/ contracts/

# Run tests
yarn test:local
```

---

## Key Concepts

### `disclose()` Function

The only mechanism for moving data from private (Opaque) to public (ledger):

```compact
let publicValue = disclose(privateValue);
```

### Opaque Types

Circuit parameters are private by default:

```compact
circuit foo(amount: Opaque<Uint<32>>): [] {
    // amount is private here
    let publicAmount = disclose(amount);
    // now it's public
}
```

### Domain Separation

Use namespace strings to prevent cross-DApp tracking:

```compact
persistentHash<Vector<2, Bytes<32>>>([
    pad(32, "your-app:namespace:"),
    privateKey
]);
```

---

## Files Explained

### Individual Pattern Files

Each `##_*.compact` file contains ONE pattern with:
- Clear comments explaining the pattern
- Minimal state dependencies
- Standalone compilation capability

### Main Contract

`selective_disclosure.main.compact` combines all patterns into:
- Single deployable contract
- All circuits in one place
- Easier to audit as a whole

### When to Use Which

| Scenario | Recommended File |
|----------|------------------|
| Learning/understanding | Individual files |
| Production deployment | Main contract |
| Custom combination | Mix and match |

---

## Technical Notes

- **Language Version**: `0.22`
- **Import**: `CompactStandardLibrary`
- **State Visibility**: All ledgers are public on-chain
- **Privacy Model**: Opt-in via `Opaque<T>` + `disclose()`

---

## References

- [Midnight Documentation](https://docs.midnight.network/)
- [Compact Language Reference](https://docs.midnight.network/compact)
- [Hello World Tutorial](https://docs.midnight.network/getting-started/hello-world)