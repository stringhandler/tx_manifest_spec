# Transaction Manifest Specification

**Version:** 0.2.0  
**Status:** Draft  
**Chain:** Bitcoin / Liquid (Elements)

> This is the authoritative field reference for the transaction manifest format.
> See [README.md](README.md) for an overview and [WALLET.md](WALLET.md) for the
> wallet execution lifecycle. Worked examples live under `examples/`.

---

## Table of Contents

1. [Overview](#1-overview)
2. [File Layout](#2-file-layout)
3. [Top-Level Structure](#3-top-level-structure)
4. [Classes](#4-classes)
5. [UTXO Types](#5-utxo-types)
6. [Methods (Actions)](#6-methods-actions)
7. [Inputs](#7-inputs)
8. [Outputs](#8-outputs)
9. [Witnesses](#9-witnesses)
10. [Formula Language](#10-formula-language)
11. [Source Types](#11-source-types)
12. [Execution Model](#12-execution-model)
13. [Instance File](#13-instance-file)
14. [State File](#14-state-file)
15. [Behavioral Rules and Invariants](#15-behavioral-rules-and-invariants)

---

## 1. Overview

A **transaction manifest** is a JSON document that fully describes the lifecycle of a Simplicity-based smart contract on an Elements/Liquid chain. It defines:

- The **classes** (contract types) and their typed **fields**. A class's fields are the contract's **compile-time parameters** — the values baked into its covenant scripts at deploy time. Field *values* are fixed per instance and stored in the [instance file](#13-instance-file), not in the manifest itself.
- The **methods** (actions) that can be executed against a live contract instance
- The **inputs** consumed and **outputs** produced by each action
- The **witnesses** required to satisfy Simplicity covenants
- The **validation rules** enforced before a transaction is built

A **wallet** (or other conforming tool) reads the manifest together with an instance file and a state file to build, sign, and broadcast Elements transactions.

---

## 2. File Layout

Three companion files form a contract instance:

| File | Naming convention | Purpose |
|------|-------------------|---------|
| Manifest | `txmanifest.json` | Protocol definition (static; shared across all instances) |
| Instance file | `<name>.instance.json` | Per-instance compile parameters and class field values |
| State file | `<name>.state.json` | Live on-chain UTXO set for this instance |

Tools should auto-derive instance and state file paths from the manifest's location, alongside the `txmanifest.json`.

---

## 3. Top-Level Structure

```json
{
  "manifest_version": "0.1.0",
  "protocol": "simplicity-lending",
  "description": "...",
  "chain": "elements",
  "simplicity_hl_version": "0.8.0",
  "source": "path/to/contract.simf",
  "confidential_outputs": false,
  "utxo_types": { ... },
  "classes": { ... },
  "actions": { ... },
  "lifecycle": { ... }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `manifest_version` | string | YES | Semver. Current value: `"0.1.0"` |
| `protocol` | string | YES | Kebab-case protocol identifier (e.g. `"simplicity-lending"`) |
| `description` | string | YES | Human-readable protocol description |
| `chain` | string | NO | `"bitcoin"`, `"elements"`, `"liquid"`, or `"cross-chain"`. `"liquid"` and `"elements"` denote the same network. Default: `"elements"` |
| `simplicity_hl_version` | string | NO | SimplicityHL compiler version required (e.g. `"0.8.0"`) |
| `source` | string | NO | Relative path to the top-level `.simf` file |
| `confidential_outputs` | boolean | NO | File-level default for output blinding. See [§8](#8-outputs). |
| `utxo_types` | object | NO | Map of UTXO type name → [UTXO type definition](#5-utxo-types). The covenant scripts outputs lock to and inputs spend. |
| `classes` | object | NO | Map of class ID → [class definition](#4-classes) |
| `actions` | object | NO | Map of action ID → [method definition](#6-methods-actions) (standalone actions not inside a class) |
| `lifecycle` | object | NO | Documentation-only: named states, transitions, execution paths |

---

## 4. Classes

A **class** is a typed contract definition with named fields and methods. Classes correspond to a single deployable contract type. Each deployed instance has its own instance file that holds the class field values.

```json
{
  "classes": {
    "lending_contract": {
      "description": "Loan lifecycle contract",
      "fields": {
        "PRINCIPAL_ASSET_ID": {
          "type": "liquid.asset_id",
          "description": "Liquid asset used as loan principal"
        },
        "BORROWER_PUB_KEY": {
          "type": "pubkey",
          "description": "Borrower's 32-byte x-only BIP340 public key"
        }
      },
      "methods": {
        "LockCollateral": { ... },
        "SetupLending":   { ... }
      }
    }
  }
}
```

### 4.1 Class Fields

Fields declare the typed parameters of a class. Values are set by a constructor method and stored in the instance file.

| Sub-field | Type | Required | Description |
|-----------|------|----------|-------------|
| `type` | string | YES | SimplicityHL-compatible type. See §4.2. |
| `description` | string | NO | Human-readable purpose |

### 4.2 Field Types

| Type string | Rust equivalent | Description |
|-------------|-----------------|-------------|
| `u8` | u8 | 8-bit unsigned integer |
| `u16` | u16 | 16-bit unsigned integer |
| `u32` | u32 | 32-bit unsigned integer |
| `u64` | u64 | 64-bit unsigned integer |
| `bytes32` | [u8; 32] | 32-byte raw byte array |
| `pubkey` | [u8; 32] | 32-byte x-only BIP340 Schnorr public key |
| `liquid.asset_id` | [u8; 32] | Liquid asset ID (32 bytes) |

---

## 5. UTXO Types

A **UTXO type** names a covenant script that outputs lock to and inputs spend from. Each entry binds a human-readable name to a Simplicity program (`.simf`) and describes how that program's compile-time parameters are supplied.

Inputs reference a UTXO type via `utxo_source` ([§7.1](#71-utxo-source)); outputs lock to one via `destination` ([§8.1](#81-destination)); the [state file](#14-state-file) tracks live UTXOs by their type name.

```json
{
  "utxo_types": {
    "pre_lock": {
      "description": "Collateral held in the PreLockCovenant while the offer is open.",
      "script": {
        "type": "simplicity",
        "source": "./pre_lock.simf"
      },
      "asset": "COLLATERAL_ASSET_ID",
      "confidential": false
    },
    "p2pk": {
      "description": "Schnorr-signature covenant keyed to a public key.",
      "script": {
        "type": "simplicity",
        "source": "./p2pk.simf",
        "compile_params": {
          "PUB_KEY": "BORROWER_PUB_KEY"
        }
      },
      "confidential": false
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | string | NO | Human-readable purpose |
| `script` | object | YES | The covenant program. See §5.1. |
| `asset` | string | NO | Default asset locked in this UTXO type. Same syntax as the input `asset` field ([§7.2](#72-asset-field)); used as a selection/validation hint. |
| `confidential` | boolean | NO | Per-type blinding default. Covenant outputs are always unblinded regardless (see [§8.2](#82-confidentiality)). |

### 5.1 Script Definition

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | YES | Covenant program type. Currently only `"simplicity"`. |
| `source` | string | YES | Relative path to the `.simf` source file. |
| `compile_params` | object | NO | Wires the program's own `.simf` parameters to manifest values. See §5.2. |

### 5.2 Compile-Param Wiring

A `.simf` program declares its own compile-time parameters using the names that appear in the Simplicity source. The `compile_params` map wires each of those program parameters to a manifest value, resolved when the covenant address is computed. Each **key** is a `.simf` parameter name; each **value** is an expression evaluated in the surrounding context.

```json
{
  "compile_params": {
    "PUB_KEY": "BORROWER_PUB_KEY",
    "SCRIPT_HASH": "PRE_LOCK_COV_HASH",
    "ASSET_AMOUNT": "1",
    "WITH_ASSET_BURN": "true"
  }
}
```

On a UTXO type's own `script`, the available values are the class **`fields`** ([§4](#4-classes)) — a bare field name (e.g. `BORROWER_PUB_KEY`) resolves to that field's value from the instance file — and literals (e.g. `"1"`, `"true"`).

`compile_params` may also be supplied **inline** at a reference site — on an input's `utxo_source` or an output's `destination` — when the value is known only per-action rather than fixed on the type:

```json
{
  "destination": {
    "utxo_type": "p2pk_output",
    "compile_params": {
      "PUB_KEY": "params.pubkey"
    }
  }
}
```

Inline values are expressions in the action's context (`params.NAME`, `compile_params.NAME`, etc.; see [§10 Formula Language](#10-formula-language)). Inline `compile_params` supplement, and override, any declared on the UTXO type's own `script`.

---

## 6. Methods (Actions)

A **method** (or **action**) is a single transaction recipe. It describes what UTXOs to consume, what outputs to create, what witnesses to provide, and any validation constraints.

Methods appear either inside `classes.<id>.methods` or at the top level under `actions`. Structurally they are identical.

```json
{
  "LockCollateral": {
    "description": "Lock collateral into the pre_lock covenant",
    "is_constructor": false,
    "params": { ... },
    "inputs":  [ ... ],
    "outputs": [ ... ],
    "validations": [ ... ],
    "on_pre_broadcast": { "set": { ... } }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | string | NO | Human-readable action purpose |
| `is_constructor` | boolean | NO | If `true`, this action creates a new instance file. Default: `false` |
| `params` | object | NO | Runtime action parameters. Map of name → [ParamDef](#63-paramdef). |
| `inputs` | array | NO | Ordered list of [input descriptors](#7-inputs) |
| `outputs` | array | NO | Ordered list of [output descriptors](#8-outputs) |
| `validations` | array | NO | List of [validation rules](#62-validations) |
| `on_pre_broadcast` | object | NO | [Hook block](#61-hook-blocks) executed after inputs are resolved, before PSET construction |
| `on_post_broadcast` | object | NO | Hook block executed after broadcast (captures txids, etc.) |
| `create_instance` | object | NO | Constructor only: defines the new instance. See §6.4. |

### 6.1 Hook Blocks

A hook block executes a series of `set` assignments in declaration order.

```json
{
  "set": {
    "compile_params.DERIVED_VALUE": "params.X * params.Y",
    "compile_params.ASSET_ID":      "$inputs.issuance_in.asset"
  }
}
```

Assignments can target:
- `compile_params.NAME` — writes a compile parameter
- `params.NAME` — writes an action parameter
- `args.NAME` — writes an argument value

Expression syntax: see [§10 Formula Language](#10-formula-language).

### 6.2 Validations

```json
{
  "validations": [
    {
      "id": "expiry_reached",
      "description": "Current block height must be >= LOAN_EXPIRATION_TIME.",
      "rule": {
        "type": "arithmetic",
        "expr": "current_block_height >= compile_params.LOAN_EXPIRATION_TIME"
      },
      "error": {
        "code": "TIMELOCK_NOT_ELAPSED",
        "message": "Loan has not yet expired. Cannot liquidate before LOAN_EXPIRATION_TIME."
      }
    }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | YES | Unique identifier for this validation |
| `description` | string | NO | Human-readable purpose |
| `rule` | object | YES | The check to run. See below. |
| `error` | object | NO | Reported when the rule fails. `{ "code": string, "message": string }`. |

**`rule` object:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | YES | `"arithmetic"` (expression must be truthy) or `"utxo_exists"` (state file check) |
| `expr` | string | YES (arithmetic) | Formula expression that must evaluate to `true` |
| `utxo_type` | string | YES (utxo_exists) | Name of a UTXO type that must have at least one live entry |

`error.code` is a short symbolic identifier (e.g. `"AMOUNT_MISMATCH"`); `error.message` is the human-readable text shown to the user.

Validations run **before** PSET construction. A failing validation aborts the action.

### 6.3 ParamDef

Runtime action parameters are declared with:

```json
{
  "COLLATERAL_AMOUNT": {
    "type": "u64",
    "description": "Satoshi amount of collateral to lock",
    "source": { "type": "wallet_key" }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | YES | Same type strings as §4.2 |
| `description` | string | NO | Human-readable purpose |
| `source` | object | NO | Auto-fill source. See [§11 Source Types](#11-source-types). If absent, user is prompted. |

### 6.4 Constructor: `create_instance`

Present only on methods with `"is_constructor": true`.

```json
{
  "create_instance": {
    "class": "lending_contract",
    "fields": {
      "PRINCIPAL_ASSET_ID": "$params.PRINCIPAL_ASSET_ID",
      "PRE_LOCK_COV_HASH": {
        "lang": "tapleaf",
        "simf": "scripts/pre_lock.simf",
        "params": {
          "BORROWER_PUB_KEY": { "type": "pubkey", "value": "BORROWER_PUB_KEY" }
        }
      }
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `class` | string | YES | ID of the class to instantiate. Must exist in `classes`. |
| `fields` | object | YES | Map of class field name → value expression |

**Field value expressions:**
- `"$params.NAME"` — action param value
- `"$compile_params.NAME"` — compile param value
- `"$inputs.ID.asset"` — asset ID of a resolved input
- Inline tapleaf compute spec — see §6.5

### 6.5 Tapleaf Compute Spec

Computes the **covenant script hash** (SHA256 of the scriptPubKey) for a Simplicity covenant, given a `.simf` file and resolved params.

```json
{
  "lang": "tapleaf",
  "simf": "scripts/pre_lock.simf",
  "params": {
    "BORROWER_PUB_KEY": { "type": "pubkey", "value": "BORROWER_PUB_KEY" },
    "LENDING_COV_HASH": { "type": "bytes32", "value": "LENDING_COV_HASH" }
  },
  "depends_on": ["OTHER_FIELD"]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `lang` | string | YES | Must be `"tapleaf"` |
| `simf` | string | YES | Relative path to the `.simf` source file |
| `params` | object | YES | Map of `.simf` parameter name → value object. See below. |
| `depends_on` | array | NO | Other field names this computation depends on (for ordering) |

Each `params` entry is an object:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `value` | string | YES | A class field name (resolves to that field's value) or a string literal (e.g. `"1"`, `"true"`). |
| `type` | string | NO | Manifest type of the value (§4.2). If omitted, inferred from the class field of the same name. |

**Circular dependency resolution:** When tapleaf compute specs form a dependency cycle (common when each covenant checks the other's hash), the tool seeds circular params with 32 zero bytes and iterates until convergence.

---

## 7. Inputs

An **input descriptor** declares a UTXO to be consumed by the transaction.

```json
{
  "id": "principal_in",
  "description": "Lender's principal vault UTXO",
  "utxo_source": { "utxo_type": "lender_principal_vault" },
  "asset": "compile_params.PRINCIPAL_ASSET_ID",
  "amount_sat": { "min_amount": "compile_params.PRINCIPAL_AMOUNT" },
  "required_index": 0,
  "witnesses": {
    "SIGNATURE": {
      "type": "Signature",
      "sig_type": "sig_hash_all",
      "source": { "type": "wallet", "key": "$params.BORROWER_PUB_KEY" }
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | YES | Unique identifier within this action |
| `description` | string | NO | Human-readable purpose |
| `utxo_source` | string or object | YES | How to locate this UTXO. See §7.1. |
| `asset` | string | NO | Required asset ID. See §7.2. |
| `amount_sat` | number or object | NO | Required amount or constraint. See §7.3. |
| `required_index` | integer | NO | Required transaction input index. Positive = absolute (0-based); negative = relative from end (-1 = last). |
| `optional` | boolean | NO | If `true`, the transaction proceeds even if this UTXO is not found. Default: `false`. |
| `issuance` | object | NO | Asset issuance spec. See §7.4. |
| `on_resolved` | object | NO | Hook block executed after this input is resolved |
| `witnesses` | object | NO | Per-input witness map. See [§9 Witnesses](#9-witnesses). |

### 7.1 UTXO Source

| Value | Type | Description |
|-------|------|-------------|
| `"wallet"` | string | Any wallet-controlled UTXO (selected by asset + amount) |
| `{"utxo_type": "name"}` | object | Covenant UTXO looked up from the state file by type name |
| `{"utxo_type": "name", "compile_params": { ... }}` | object | As above, with inline compile-param values for the covenant. See [§5.2](#52-compile-param-wiring). |

When `utxo_source` is a covenant type, the input's script is derived from the named [UTXO type's](#5-utxo-types) script definition.

### 7.2 Asset Field

| Value | Description |
|-------|-------------|
| `"lbtc"` or `"bitcoin"` | Network policy asset (L-BTC on Liquid) |
| 64-char hex string | Direct Liquid asset ID |
| `"compile_params.NAME"` | Resolved from a compile parameter |
| `"$params.NAME"` | Resolved from an action parameter |

### 7.3 Amount Field

| Form | Description |
|------|-------------|
| `12345` | Exact satoshi value |
| `"formula_expression"` | Formula evaluated to a u64 |
| `{"min_amount": "expression"}` | Minimum acceptable amount (auto-selects a UTXO meeting this threshold) |

### 7.4 Issuance

Creates or reissues a Liquid asset as part of this input.

```json
{
  "issuance": {
    "kind": "new",
    "asset_amount_sat": "pow(10, 8)",
    "inflation_amount_sat": 0
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `kind` | string | YES | `"new"` (first issuance) or `"reissue"` |
| `asset_amount_sat` | number or string | YES | Number of asset tokens to issue (satoshi denomination) |
| `inflation_amount_sat` | number or string | NO | Inflation token amount. `0` disables reissuance. |

After resolution, the computed asset ID is accessible as `input_id.asset` in subsequent formulas and hook expressions.

---

## 8. Outputs

An **output descriptor** declares an output to be created by the transaction.

```json
{
  "id": "collateral_out",
  "description": "Collateral locked into the lending covenant",
  "destination": { "utxo_type": "lending_collateral" },
  "amount_sat": "params.COLLATERAL_AMOUNT",
  "asset": "compile_params.COLLATERAL_ASSET_ID",
  "required_index": 1,
  "confidential": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | YES | Unique identifier within this action |
| `description` | string | NO | Human-readable purpose |
| `destination` | string or object | YES | Where funds are sent. See §8.1. |
| `amount_sat` | number or string | YES | Output amount in satoshis. Formula or literal. |
| `asset` | string | YES | Asset ID. Same syntax as input `asset` field (§7.2). |
| `required_index` | integer | NO | Required transaction output index (same semantics as input `required_index`) |
| `optional` | boolean | NO | If `true`, output may be omitted. Default: `false`. |
| `confidential` | boolean | NO | Whether to blind this output. See §8.2. |
| `data` | string | NO | OP_RETURN payload. Formula using `concat(...)`. Only valid when `destination` is `{"type": "op_return"}`. |

### 8.1 Destination

| Value | Type | Description |
|-------|------|-------------|
| `"wallet"` | string | Primary wallet receive address |
| `"change"` | string | Wallet change address |
| `"args.NAME"` | string | Address supplied as an action argument |
| `{"utxo_type": "name"}` | object | Locks to the named [covenant's](#5-utxo-types) P2TR address |
| `{"utxo_type": "name", "compile_params": { ... }}` | object | As above, with inline compile-param values for the covenant. See [§5.2](#52-compile-param-wiring). |
| `{"script_hash": "compile_params.NAME"}` | object | Raw 32-byte script hash from a compile param |
| `{"type": "op_return"}` | object | OP_RETURN output (asset destroyed) |

### 8.2 Confidentiality

Output blinding is resolved in this precedence order:

1. Per-output `confidential` field, if present
2. Top-level `confidential_outputs` field, if present
3. Chain default: `false` for Bitcoin, `true` for Liquid (Elements)

**Exception:** Covenant outputs (`utxo_type` destination) and OP_RETURN outputs are always unblinded, regardless of this setting. Simplicity covenants must introspect exact amounts and asset IDs.

---

## 9. Witnesses

Witnesses appear in the `witnesses` field of an input descriptor. Each key is the SimplicityHL witness name as it appears in the `.simf` source; each value is a **witness spec** describing how to produce the witness value.

```json
{
  "witnesses": {
    "PATH": {
      "type": "simplicityhl",
      "simplicity_type": "Either<(), ()>",
      "value": "Left(())"
    },
    "SIGNATURE": {
      "type": "Signature",
      "sig_type": "sig_hash_all",
      "source": { "type": "wallet", "key": "compile_params.BORROWER_PUB_KEY" }
    }
  }
}
```

### 9.1 Common Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | YES | Witness type. See §9.2. |
| `description` | string | NO | Human-readable purpose |

### 9.2 Witness Types

#### `"simplicityhl"` — Static SimplicityHL value

Provides a fixed value parsed by the SimplicityHL type system.

```json
{
  "type": "simplicityhl",
  "simplicity_type": "Either<(), ()>",
  "value": "Left(())"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `simplicity_type` | string | NO | SimplicityHL type expression. Inferred from the compiled program's ABI if absent. |
| `value` | string | YES | SimplicityHL value expression. For byte arrays: `"0x<hex>"`. For sum types: `"Left(())"` / `"Right(())"`. |

Used for path selectors (`Left` / `Right` to choose a Simplicity case branch), static indices, and fixed byte values.

#### `"Signature"` — BIP340 Schnorr signature

The tool computes the specified sighash and signs it with the wallet key matching the given public key.

```json
{
  "type": "Signature",
  "sig_type": "sig_hash_all",
  "source": { "type": "wallet", "key": "compile_params.BORROWER_PUB_KEY" }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sig_type` | string | YES | Hash type to sign. Currently only `"sig_hash_all"` is defined. |
| `source` | object | YES | Identifies the signing key. `type` must be `"wallet"`. `key` is a compile param or param reference resolving to a 64-hex-char x-only public key. |

The resulting 64-byte signature is injected as a `"simplicityhl"` witness with `value: "0x<128 hex chars>"` before the covenant is satisfied.

`"sig_hash_all"` computes the Simplicity `sig_all_hash` via the Elements transaction environment (`CTxEnv::sighash_all()`). This is **not** the standard Bitcoin/Elements SIGHASH_ALL; it is Simplicity's own commitment hash over the full transaction.

**Key resolution:** The tool searches all known wallet derivation paths for a key matching the specified pubkey. Supported paths (BIP86 / taproot):

| Path (testnet) | Path (mainnet) | Role |
|----------------|----------------|------|
| `m/86h/1h/0h/0/0` | `m/86h/0h/0h/0/0` | Wallet signing key |
| `m/86h/1h/1h/0/0` | `m/86h/0h/1h/0/0` | Oracle key |

If the public key does not match any known path, the tool errors with the actual pubkeys at each checked path.

#### `"formula"` — Computed witness value

```json
{
  "type": "formula",
  "expr": "index_of(collateral_out)"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `expr` | string | YES | Formula expression evaluated to produce the witness value. See §10. |

---

## 10. Formula Language

Formulas are string expressions evaluated by the tool at transaction build time. They appear in:
- Output `amount_sat`
- Input `amount_sat`
- Validation `expr`
- Hook `set` values
- Witness `expr`

### 10.1 Operators

| Operator | Description |
|----------|-------------|
| `+`, `-`, `*`, `/` | Integer arithmetic (division truncates) |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | Comparison (returns boolean) |
| `&&`, `\|\|`, `!` | Boolean logic |
| `(`, `)` | Grouping |

### 10.2 References

| Syntax | Description |
|--------|-------------|
| `compile_params.NAME` | Compile parameter by name |
| `params.NAME` | Action parameter by name |
| `args.NAME` | Action argument by name |
| `input_id.amount_sat` | Satoshi amount of a resolved input |
| `input_id.asset` | Asset ID of a resolved input (hex string) |
| `input_id.present` | Boolean — whether an optional input was found |
| `output_id.amount_sat` | Satoshi amount of a constructed output (post-construction only) |

### 10.3 Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `pow(base, exp)` | (u64, u64) → u64 | Integer exponentiation |
| `index_of(id)` | (input_id or output_id) → u32 | Transaction index of a named input or output |
| `concat(a, b, ...)` | (bytes...) → bytes | Byte concatenation (OP_RETURN `data` only) |

---

## 11. Source Types

A `source` object on a `ParamDef` tells the tool how to auto-fill that parameter without user input.

```json
{
  "source": { "type": "wallet_key" }
}
```

| `type` | Resolves to | Derivation path |
|--------|-------------|-----------------|
| `"wallet_key"` | 32-byte x-only Schnorr pubkey (hex) | `m/86h/<coin>h/0h/0/0` |
| `"oracle_key"` | 32-byte x-only Schnorr pubkey (hex) | `m/86h/<coin>h/1h/0/0` |

`coin` = 0 for mainnet, 1 for testnet.

If no `source` is specified, the tool prompts the user for the value.

---

## 12. Execution Model

Tools execute a manifest action in the following sequence:

### Step 1 — Parameter Resolution

1. Load compile params from instance file (if it exists)
2. For params with `source.type: "wallet_key"` or `"oracle_key"`: auto-derive from wallet HD path
3. For params passed via `--params` flag: apply overrides
4. Evaluate arithmetic-derived params (formula expressions with no `.simf` dependency)

### Step 2 — Input Resolution

For each input in declaration order:

1. Check `provided_inputs` in instance file (manual override, highest priority)
2. Search state file by `utxo_type` and optional asset filter
3. Auto-select from wallet UTXOs (confidential or explicit) matching asset + amount
4. Interactive fallback (user selects manually)

After each input is resolved, execute its `on_resolved` hook block.

### Step 3 — Tapleaf-Derived Params

For each compile param whose value is a tapleaf compute spec:

1. Compile the `.simf` file with currently known params
2. Compute the Simplicity tapleaf hash (CMR → TapLeafHash)
3. Compute `SHA256(scriptPubKey)` of the P2TR address → covenant script hash
4. Store result as the param value

**Circular dependency:** When two tapleaf params each reference the other (e.g., `PRE_LOCK_HASH` references `LENDING_HASH` and vice versa), seed all circular params with 32 zero bytes and repeat until convergence (values stable between iterations). Converges in 2–3 rounds for typical protocols. The tool stops after 20 iterations and warns.

### Step 4 — Pre-broadcast Hook

Execute `on_pre_broadcast.set` assignments in declaration order. All inputs are now resolved; formulas can reference `input_id.asset`, `input_id.amount_sat`, etc.

### Step 5 — Validations

Evaluate all validation rules. Any failure aborts the action and surfaces the failing validation's `error.message`.

### Step 6 — Output Construction

For each output in declaration order:

1. Evaluate `amount_sat` and `asset` formulas
2. Resolve `destination`:
   - `"wallet"` / `"change"`: derive from wallet descriptor
   - `{"utxo_type": "name"}`: compute P2TR address from `.simf` + params
   - `{"script_hash": ...}`: embed raw 32-byte hash as P2TR
   - `{"type": "op_return"}`: evaluate `data` formula; emit OP_RETURN

### Step 7 — PSET Construction

Build an Elements PSET:
- Add all inputs with their scriptPubKeys and witness UTXOs
- Add all outputs with amounts, assets, and scriptPubKeys
- Add a fee output
- For wallet inputs and outputs: use the wallet library's PSET builder

### Step 8 — Signing

**For Simplicity covenant inputs:**

1. Compile `.simf` with final params
2. Resolve witnesses:
   - `"Signature"` type: compute `sig_all_hash` from the transaction environment; sign with the wallet key at the matching derivation path; inject result as a `"simplicityhl"` hex value
   - `"simplicityhl"` type: parse value directly
3. Call `satisfy_with_env(witness_values, env)` to produce the pruned program + witness bits
4. Set `final_script_witness = [witness_bits, program_bytes, cmr_script, control_block]`

**For wallet inputs:** Let the wallet library finalize (standard Schnorr/ECDSA signing).

**Dry-run (pre-signing verification):**  
Before final signing, the tool constructs a mock transaction and executes the Simplicity BitMachine to verify the program would succeed. This catches witness errors early. Signature witnesses require the wallet to be loaded; if a wallet is loaded, actual signatures are computed for the dry run.

### Step 9 — Broadcast and State Update

1. Finalize the PSET → signed `Transaction`
2. Broadcast to the network (or export to file if `--export-pset`)
3. Update the state file:
   - Remove UTXOs consumed as inputs
   - Add new covenant outputs with their `utxo_type` and `utxo_id`
4. If `is_constructor`: write the instance file with resolved class field values

---

## 13. Instance File

The instance file persists the compile-time parameters for a specific deployed contract instance. It is created by a constructor action and read by all subsequent actions.

```json
{
  "class": "lending_contract",
  "created_by": "IssueUtilityNFTs",
  "fields": {
    "PRINCIPAL_ASSET_ID": "a1b2c3...",
    "PRINCIPAL_AMOUNT": "100000000",
    "BORROWER_PUB_KEY": "1d4c35...",
    "PRE_LOCK_COV_HASH": "deadbeef..."
  },
  "provided_inputs": {
    "pre_lock_in": {
      "txid": "aabbcc...",
      "vout": 0,
      "amount_sat": 8000,
      "asset": "6f0279e9ed041c3d710a9f57d0c02928416460c4b722ae3457a11eec381c526d"
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `class` | string | YES | Class ID this instance belongs to |
| `created_by` | string | NO | Name of the constructor method that created this instance |
| `fields` | object | YES | Class field values. All values are strings (hex for byte types, decimal for integers). |
| `provided_inputs` | object | NO | Pre-filled UTXO overrides. Keys are input IDs; values are UTXO descriptors. |

### UTXO Descriptor (in `provided_inputs`)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `txid` | string | YES | Transaction ID (64 hex chars, natural byte order) |
| `vout` | integer | YES | Output index |
| `amount_sat` | integer | YES | Satoshi amount |
| `asset` | string | YES | Asset ID (64 hex chars) |
| `issuance_entropy` | string | NO | 32-byte issuance entropy (hex), for issuance inputs |

---

## 14. State File

The state file tracks the live on-chain UTXO set for a contract instance. It is updated after every successfully broadcast action.

```json
{
  "instance": "../v1/lending.instance.json",
  "last_action": "LockCollateral",
  "utxos": [
    {
      "utxo_type": "pre_lock",
      "utxo_id": "pre_lock_out",
      "txid": "aabbcc...",
      "vout": 0,
      "amount_sat": 8000,
      "asset": "6f0279e9..."
    }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `instance` | string | NO | Relative path to the companion instance file |
| `last_action` | string | YES | Name of the last action that produced this state |
| `utxos` | array | YES | All live covenant UTXOs for this instance |

### StateUtxo

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `utxo_type` | string | YES | The UTXO type name (matches `utxo_source.utxo_type` in action inputs) |
| `utxo_id` | string | NO | The `id` of the output that produced this UTXO. Omitted if not set. Disambiguates multiple UTXOs of the same type. |
| `txid` | string | YES | Transaction ID (64 hex chars) |
| `vout` | integer | YES | Output index |
| `amount_sat` | integer | YES | Satoshi amount |
| `asset` | string | YES | Asset ID (64 hex chars) |

---

## 15. Behavioral Rules and Invariants

### Ordering

- Input resolution precedes output construction: outputs may reference resolved input amounts/assets; inputs may not forward-reference outputs.
- Compile params must be fully materialized (including tapleaf-derived params) before outputs are evaluated.
- Validations run after all params are resolved and inputs are selected, but before PSET construction.
- Hook blocks (`on_pre_broadcast`) run in declaration order; later assignments may reference earlier ones.

### Covenant Address Determinism

A Simplicity covenant address is fully determined by its `.simf` source and compile parameters:

```
address = P2TR(internal_key=NUMS, merkle_root=tapbranch(cmr_leaf, extra_leaves...))
```

- Internal key: NUMS point `0x50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0`
- Extra leaves appended in declaration order via TapBranch
- Same inputs → same address, always. Tool implementations must be deterministic here.

### Tapleaf Independence

A `.simf` file's CMR (Commit Merkle Root) must not change if compile params are added to the context but not referenced in the program. This is guaranteed by SimplicityHL's parametric compilation model.

### Confidentiality Constraints

Covenant outputs must be explicit (unblinded). Simplicity programs use jets such as `current_amount` and `current_asset` that operate on explicit values; they cannot introspect confidential commitments.

### Witness Stack Format for Simplicity

The witness stack for a Simplicity tapscript input must be exactly 4 items, in this order:

```
[witness_bits_bytes, pruned_program_bytes, cmr_script_bytes, control_block_bytes]
```

- `cmr_script_bytes`: the CMR (32 bytes) as a bare script (no script opcodes)
- `control_block_bytes`: standard BIP341 control block with Simplicity leaf version

### Sighash for Signature Witnesses

The `"sig_hash_all"` sig type uses the Simplicity transaction environment hash, not the standard Elements SIGHASH_ALL. The hash is computed by `CTxEnv::sighash_all()` from the `simplicity-sys` crate and commits to the full transaction context as defined by the Simplicity specification.

### State Consistency

A tool must update the state file atomically with respect to broadcast:
- On successful broadcast: remove spent inputs, add new covenant outputs
- On failed broadcast: leave state file unchanged
- Stale UTXOs (spent on-chain but not removed from state) will cause subsequent actions to fail at input resolution; the tool should allow manual removal or resync.
