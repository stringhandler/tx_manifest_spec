# SimplicityCompose Specification

**Version:** 0.1.0  
**Status:** Draft  
**Chain:** Bitcoin / Liquid (Elements)

---

## 1. Introduction

SimplicityCompose is a machine-readable JSON format for describing UTXO-based smart-contract protocols. A compose file declares the on-chain states a protocol produces (UTXO types), the transitions between those states (actions), and the compile-time parameters that specialise a generic protocol for a concrete deployment.

Compose files are intended to sit above low-level transaction formats (PSETs, PSBTs) and below application business logic. They are analogous to an ABI for UTXO smart contracts: a wallet or signing device can load a compose file and, given a set of compile parameters, know exactly which UTXOs to look for, which transactions are valid, and which witnesses to produce.

The format is currently at version 0.1.0. All field names and semantics described in this document are normative for that version.

---

## 2. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119.

Formula expressions use dot-notation references described in Section 8. JSON field names are written in `monospace`. Examples are non-normative unless otherwise stated.

---

## 3. Layer Model

```
External service / front-end
(compose file authoring, offer discovery, indexing)
      │
Application logic
      │
SimplicityCompose (this spec)
      │
Transaction assembler (PSBT / PSET builder)
      │
Signing device / wallet
      │
Bitcoin / Liquid node
```

SimplicityCompose does not specify wire-format serialisation, fee calculation, or network broadcast. Those concerns belong to the transaction assembler layer.

**Compose file generation and UTXO discovery are out of scope.** The task of constructing compose files (compiling Simplicity programs, computing CMR hashes, encoding protocol parameters, and indexing on-chain state to discover available protocol UTXOs) is performed by an external service or front-end above the application logic layer. A wallet implementing this spec consumes compose files; it does not produce them. The `provided_inputs` field (Section 17) is the mechanism by which such an external service hands pre-resolved UTXO data to the wallet.

---

## 4. Top-Level Object

A compose file is a single JSON object with the following fields.

| Field | Type | Required | Description |
|---|---|---|---|
| `compose_version` | string | REQUIRED | Semver string. MUST be `"0.1.0"` for files conforming to this spec. |
| `protocol` | string | REQUIRED | Kebab-case identifier for the protocol (e.g. `"lightning-taproot-channel"`). |
| `description` | string | REQUIRED | Human-readable description of the protocol's purpose and scope. |
| `chain` | string | REQUIRED | Target chain: `"bitcoin"`, `"elements"`, or `"cross-chain"`. Use `"cross-chain"` when actions span chains; individual `utxo_types` MUST then carry their own `chain` field. |
| `confidential_outputs` | boolean | OPTIONAL | File-level default for output confidentiality (blinding). When absent, the chain default applies: `false` for `"bitcoin"` (not supported), `true` for `"elements"`. Individual outputs may override this with their own `confidential` field. See Section 7.3. |
| `params` | object | REQUIRED | See Section 5. |
| `utxo_types` | object | REQUIRED | Map of UTXO type identifiers to UTXO type descriptors. MAY be empty (`{}`). See Section 6. |
| `actions` | object | REQUIRED | Map of action identifiers to action descriptors. MUST contain at least one entry. See Section 7. |
| `lifecycle` | object | OPTIONAL | Named execution paths, entry actions, and cooperative/unilateral classification. See Section 14. |
| `extends` | string | OPTIONAL | Relative path to a base compose file. Merged using JSON Merge Patch (RFC 7396). See Section 15. |
| `profiles` | object | OPTIONAL | Named consumer-type projections over the document fields. See Section 16. |
| `provided_inputs` | object | OPTIONAL | Pre-filled UTXO, parameter, and witness data from a third party (e.g. a DEX front-end). See Section 17. |
| `signatures` | array | OPTIONAL | Attestations that the compiled script hashes have been reviewed and accepted. Present only in finalized documents. See Section 4.1. |

---

## 4.1 Document States

A compose file exists in one of two states: **draft** or **finalized**. The state is implicit — no separate status field is needed.

### Draft

A draft compose file is the human-authored, auditable form. It is the artifact that parties review before deployment.

- Simplicity script leaves carry a `simf` field pointing to the source program (e.g. `"./lending.simf"`).
- All `canonical_cmr` fields are set to the 32-byte zero placeholder: `"0000000000000000000000000000000000000000000000000000000000000000"`.
- No `signatures` field is present.

### Finalized

A finalized compose file is produced by a deterministic compilation tool that:

1. Compiles each `.simf` source (with the resolved `params` values) to obtain its Commitment Merkle Root (CMR).
2. Removes every `simf` field from the document.
3. Replaces every zero `canonical_cmr` with the computed CMR hex string.
4. Appends a `signatures` array containing one entry per attesting party.

Tooling MUST reject a finalized document if any `canonical_cmr` value is the zero placeholder.

### Signatures

Each entry in the `signatures` array:

| Field | Type | Required | Description |
|---|---|---|---|
| `role` | string | REQUIRED | Human-readable identifier for the signer (e.g. `"borrower"`, `"lender"`). |
| `pubkey` | string | REQUIRED | BIP340 Schnorr public key (hex, 32 bytes). |
| `signature` | string | REQUIRED | BIP340 Schnorr signature (hex, 64 bytes) over `SHA256(canonical_document_bytes)`. |

`canonical_document_bytes` is the UTF-8 encoding of the compose document serialized as canonical JSON (keys sorted lexicographically, no insignificant whitespace) with the `signatures` field omitted. This allows each signature to be verified independently of the others.

```json
"signatures": [
  {
    "role": "borrower",
    "pubkey": "...",
    "signature": "..."
  },
  {
    "role": "lender",
    "pubkey": "...",
    "signature": "..."
  }
]
```

---

## 5. Compile Parameters (`params`)

Compile parameters are values that are fixed for the lifetime of a protocol deployment. They are known before any transaction is constructed.

```json
"params": {
  "ALICE_PUBKEY":  { "type": "pubkey", "description": "..." },
  "SCRIPT_HASH":   { "type": "bytes32", "description": "...", "derived": true }
}
```

`params` is a flat map from parameter name to parameter descriptor. Parameters whose value is computed deterministically from other parameters carry `"derived": true`; all others are supplied by the deployer at deployment time.

Each entry:

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | REQUIRED | One of the scalar types listed in Section 5.3. |
| `description` | string | REQUIRED | Human-readable description of the parameter's role and, for derived parameters, how it is computed. |
| `derived` | boolean | OPTIONAL | `true` when the value is computed deterministically from other parameters or from protocol-specific cryptographic derivation. Omitting this field is equivalent to `false`. |
| `compute` | object | OPTIONAL | Auto-computation descriptor for derived params not loaded from an instance file. See Section 5.4. |

> **Derived parameters — Status: Provisional.** Derived parameters (e.g. CMR hashes compiled from `.simf` sources) require a Simplicity compiler to independently verify. A wallet that does not embed a compiler MUST trust the `canonical_cmr` values attested in a finalized, signed document rather than recomputing them. The process by which a trusted external service compiles and signs a finalized document is outside the scope of this specification. Wallets SHOULD surface the attesting signers (from the `signatures` array) to the user so that trust decisions are explicit.

### 5.3 Scalar Types

| Type token | Description |
|---|---|
| `pubkey` | 33-byte compressed SEC-encoded public key. |
| `address` | Chain-appropriate address string (bech32 / bech32m / Liquid confidential address). |
| `u8` | Unsigned 8-bit integer. |
| `u32` | Unsigned 32-bit integer. |
| `u64` | Unsigned 64-bit integer (satoshi amounts MUST use this type). |
| `bytes32` | 32-byte hex-encoded value. |
| `hash160` | 20-byte HASH160 value. |
| `hash256` | 32-byte SHA256 or double-SHA256 value. |

### 5.4 Derived Param Auto-Computation (`compute`)

A derived param whose value can be expressed as a deterministic function of other compile params MAY include a `compute` object. Tooling evaluates `compute.expr` automatically for any derived param that is not already set from an instance file.

```json
{
  "compute": {
    "lang": "<language>",
    "expr": "<expression>"
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `lang` | string | REQUIRED | Expression language. See supported values below. |
| `expr` | string | REQUIRED | The expression to evaluate. |

**Supported `lang` values:**

**`"expr"`** — Arithmetic expression language. Variable references are bare compile param names (e.g. `PRINCIPAL_INTEREST_RATE`) or `compile_params.KEY`-prefixed forms. Supports `+`, `-`, `*`, `/` (integer division), and `pow(base, exp)` for integer exponentiation. Evaluated before PSET construction; the result is stored as the param's value and available to all subsequent formula expressions, issuance `asset_amount_sat` fields, and output `amount_sat` fields.

Example — bit-packing loan parameters into a u64 issuance amount:
```json
"compute": {
  "lang": "expr",
  "expr": "PRINCIPAL_INTEREST_RATE + LOAN_EXPIRATION_TIME * 65536 + COLLATERAL_DECIMALS_MANTISSA * 8796093022208 + PRINCIPAL_DECIMALS_MANTISSA * 140737488355328"
}
```

**`"simplicityhl"` (planned)** — SimplicityHL expression. The `expr` field calls a named function from the file referenced by `source`. All compile params are bound as typed SimplicityHL values (using the `type` field of each param's `ParamDef`). The result is returned as a hex string for `bytes32`/asset-ID types, or as a decimal string for integer types.

```json
"compute": {
  "lang": "simplicityhl",
  "source": "./lending_compute.simf",
  "expr": "pack_second_parameters(COLLATERAL_AMOUNT, COLLATERAL_DECIMALS_MANTISSA, PRINCIPAL_AMOUNT, PRINCIPAL_DECIMALS_MANTISSA)"
}
```

> **Status: `"simplicityhl"` compute is not yet implemented.** Tooling MUST emit an error if it encounters `lang: "simplicityhl"` in a `compute` field. Use `lang: "expr"` for all current arithmetic packing needs.

---

## 6. UTXO Types (`utxo_types`)

A UTXO type describes a class of on-chain outputs produced by this protocol. It is the equivalent of a state in the protocol state machine.

| Field | Type | Required | Description |
|---|---|---|---|
| `description` | string | REQUIRED | Human-readable description of what this output represents. |
| `chain` | string | CONDITIONAL | REQUIRED when the top-level `chain` is `"cross-chain"`. One of `"bitcoin"` or `"elements"`. |
| `script` | object | REQUIRED | Script descriptor. See Section 6.1. |
| `asset` | string | REQUIRED | `"bitcoin"` for BTC/L-BTC, or a Liquid asset identifier. |

### 6.1 Script Descriptors

#### 6.1.1 `miniscript`

```json
{ "type": "miniscript", "policy": "<policy string>" }
```

The `policy` string uses standard miniscript policy language. Identifiers in the policy string are resolved against `params` at deployment time.

#### 6.1.2 `taproot`

```json
{
  "type": "taproot",
  "internal_key": "<params reference>",
  "leaves": [
    {
      "id": "<leaf identifier>",
      "type": "miniscript",
      "policy": "<policy string>",
      "description": "<optional human-readable description>"
    }
  ]
}
```

`leaves` is OPTIONAL. A taproot output with no leaves is a keypath-only output; spending it via a script path is impossible. The `internal_key` MUST be a reference to a `pubkey`-typed compile parameter.

Leaf identifiers are referenced in `taproot_leaf` witnesses (see Section 9.7).

#### 6.1.3 Taproot tree construction

When a `utxo_type` uses `"type": "taproot"`, tooling constructs the P2TR scriptPubKey as follows:

1. **Compile each leaf.** For each entry in `leaves`, compile the declared script (miniscript policy or SimplicityHL program, with `params` resolved) to produce the leaf script bytes. Compute the leaf hash using the BIP-341 `TapLeaf` tagged hash.
2. **Build the merkle tree.** Combine leaf hashes into a binary merkle tree. When only one leaf is present the merkle root equals the leaf hash directly.
3. **Tweak the internal key.** Let `P` be the point corresponding to `internal_key`. Compute `t = tagged_hash("TapTweak", bytes(P) || merkle_root)`. The tweaked key is `Q = P + t·G`.
4. **Encode the scriptPubKey.** The output is `OP_1 <32-byte x-only Q>` (segwit version 1, P2TR).

**NUMS key.** When `"internal_key"` is the string `"NUMS"`, tooling MUST substitute a canonical Nothing-Up-My-Sleeve (NUMS) point — a curve point with no known discrete logarithm, making the keypath spend provably unspendable. The SimplicityCompose canonical NUMS point is `lift_x(SHA256("SimplicityCompose/NUMS"))`. All compliant tooling MUST use this exact value.

**Spending a leaf.** To spend via the script path the witness stack contains (bottom to top): the script arguments, the leaf script itself, and a control block encoding the internal key, the leaf version byte, and the merkle inclusion path to the root.

#### 6.1.3b `simplicity` (Liquid / Elements only)

```json
{
  "type": "simplicity",
  "source": "./covenant.simf",
  "extra_leaves": [
    { "type": "tapdata", "payload": ["0x01", {"state_var": "slot"}] }
  ]
}
```

A Simplicity covenant script. The compiled program is the first (and primary) taproot leaf. `extra_leaves` declares any additional taproot leaves appended to the tree.

| Sub-field | Type | Required | Description |
|---|---|---|---|
| `source` | string | REQUIRED (draft) | Relative path to the `.simf` SimplicityHL source file. Removed in finalized documents. |
| `extra_leaves` | array | OPTIONAL | Additional taproot leaves beyond the Simplicity program leaf. Appended via successive `TapBranch` operations in declaration order. |

Each entry in `extra_leaves`:

| Sub-field | Type | Required | Description |
|---|---|---|---|
| `type` | string | REQUIRED | Leaf construction method. Currently only `"tapdata"` is supported. |
| `payload` | array | REQUIRED | Ordered list of byte items concatenated to form the leaf's tagged-hash input. Each item is either a hex-literal string (`"0x01"`) or a state_var reference (`{"state_var": "<name>"}` — resolved to the `u8` `default_value` of the named entry in this utxo_type's `state_vars`). |

**`tapdata` leaf hash.** The leaf hash is `SHA256_tagged("TapData/elements", concat(payload_items))`. This matches the `jet::tapdata_init` / `sha_256_ctx_8_add_1` / `sha_256_ctx_8_finalize` pattern used inside Simplicity programs to verify which UTXO slot they are operating on.

**Address construction.** Tooling builds the P2TR output key as follows:

1. Compile the `.simf` program (with `params` resolved) → leaf script bytes. Compute the Simplicity tapleaf hash using leaf version `0xbe`.
2. For each entry in `extra_leaves`, compute its leaf hash from the resolved payload.
3. Fold the extra leaf hashes into the merkle root via `TapBranch` in declaration order, starting from the Simplicity leaf hash.
4. Tweak the canonical NUMS internal key (see Section 6.1.3) with the resulting merkle root.

**`state_vars`.** Utxo types using `simplicity` scripts MAY carry a `state_vars` object declaring named per-utxo-type values referenced in `extra_leaves` payloads:

```json
"state_vars": {
  "slot": { "type": "u8", "default_value": "0" }
}
```

Each entry has a `type` (currently `"u8"`) and a `default_value` string used for payload resolution.

#### 6.1.4 TaprootStorage (Liquid / Elements only)

Elements Simplicity programs may read and write *TaprootStorage* — a vector of 32-byte slots committed to a UTXO at creation time and readable by the spending program. This mechanism is specific to Elements/Liquid; Bitcoin tooling MUST ignore it.

A `utxo_type` descriptor MAY carry a `storage` field declaring a slot written into newly created UTXOs of that type:

```json
"storage": {
  "index": 1,
  "value": "params.BORROWER_PUB_KEY",
  "description": "Slot 1 holds the current NFT owner pubkey. Updated on ownership transfer."
}
```

| Sub-field | Type | Required | Description |
|---|---|---|---|
| `index` | integer | REQUIRED | Zero-based storage slot index. |
| `value` | formula string | REQUIRED | Expression evaluated at UTXO creation time whose 32-byte result is written into this slot. |
| `description` | string | OPTIONAL | Human-readable purpose. |

**Formula access.** A storage slot on a named input is accessible in formulas as `<input_id>.storage[<index>]` (e.g., `borrower_nft_in.storage[1]`). This resolves to the 32-byte value in the given slot of that input's TaprootStorage at spending time.

**Signing key from storage.** A `wallet`-type witness source MAY specify `"key": "storage[<index>]"` instead of a `params` reference. The wallet reads the pubkey at the specified storage slot of the input being signed for and produces the witness signature with the corresponding private key.

**Compatibility.** Bitcoin-only tooling encountering a `storage` field on a `utxo_type` or a `storage[i]` reference in a formula MUST NOT fail; it SHOULD treat these as unknown and skip them, following the extension rule in Section 12.2.

---

## 7. Actions (`actions`)

An action describes a single valid transaction shape in the protocol — a transition from one set of UTXO states to another.

| Field | Type | Required | Description |
|---|---|---|---|
| `description` | string | REQUIRED | Human-readable description of when and why this action is used. |
| `args` | object | OPTIONAL | Runtime arguments supplied at signing time. Each entry follows the arg descriptor schema (Section 7.1). |
| `inputs` | array | REQUIRED | Ordered list of input descriptors. See Section 7.2. |
| `outputs` | array | REQUIRED | Ordered list of output descriptors. See Section 7.3. |
| `witnesses` | object | OPTIONAL | Map of witness identifiers to witness descriptors. See Section 9. |
| `validations` | array | OPTIONAL | List of pre-flight validation rules. See Section 10. |

### 7.1 Action Arguments (`args`)

Runtime arguments are values provided by the signer at signing time (e.g. a return address, a destination chosen by the user). Each entry:

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | REQUIRED | One of the scalar types in Section 5.3, or `"preimage"` for 32-byte hash preimage values. |
| `description` | string | REQUIRED | Human-readable description. |
| `multiplicity` | string or number | OPTIONAL | Number of instances. See Section 8 (Cardinality). |

### 7.2 Input Descriptors

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | REQUIRED | Identifier used to reference this input in formulas (e.g. `vault_input.amount_sat`). |
| `description` | string | REQUIRED | Human-readable description of what UTXO is expected here. |
| `utxo_source` | string or object | REQUIRED | `"wallet"` for any wallet-controlled UTXO, or `{ "utxo_type": "<id>" }` to require a specific protocol UTXO type. |
| `asset` | string | REQUIRED | Expected asset (`"bitcoin"` or Liquid asset id). |
| `amount_sat` | string or object | OPTIONAL | Expected amount. A formula string or `{ "min": "<formula>" }` for a minimum constraint. |
| `required_index` | number | OPTIONAL | The transaction input index this UTXO MUST occupy. Non-negative values are absolute (`0` = first). Negative values are relative to the end of the input list: `-1` = last, `-2` = second-to-last, etc. Tooling MUST resolve the final index at transaction-build time (once the total input count is known) and MUST reject any transaction that violates the constraint. When absent, any index is valid. Used when a covenant enforces a specific input position. |
| `optional` | boolean | OPTIONAL | When `true`, the input MAY be absent. Adds a `.present` boolean property accessible in formula expressions. Default: `false`. |
| `multiplicity` | string or number | OPTIONAL | Number of instances. See Section 8. |
| `on_resolved` | object | OPTIONAL | Inline hook evaluated after this input's UTXO is selected and its issuance attributes are computed. See Section 7.2.1. |

**Input properties accessible in formulas:**

| Property | Type | Description |
|---|---|---|
| `<id>.amount_sat` | u64 | The satoshi value of the UTXO. |
| `<id>.asset` | string | The asset identifier of the UTXO. For new-issuance inputs, resolves to the computed issuance asset ID rather than the funding UTXO's native asset. |
| `<id>.confirmations` | u32 | Number of confirmations at the time of signing. Used for CSV validation. |
| `<id>.present` | bool | Only available when `optional: true`. True if the input was provided. |

### 7.2.1 Inline Input Hook (`on_resolved`)

The `on_resolved` hook fires after a UTXO has been selected for the input and — for inputs carrying an `issuance` — after the resulting asset ID has been derived from the input's outpoint. It is evaluated before PSET construction, so values it sets are available to output descriptors and subsequent hooks in the same action.

```json
{
  "id": "borrower_nft_issuance_input",
  "on_resolved": {
    "set": {
      "compile_params.BORROWER_NFT_ASSET_ID": "asset"
    }
  },
  "issuance": { "kind": "new", "asset_amount_sat": 1, "inflation_amount_sat": 0 }
}
```

`on_resolved` has one required sub-field:

| Sub-field | Type | Required | Description |
|---|---|---|---|
| `set` | object | REQUIRED | Map of target paths to formula expressions. Evaluated in declaration order. |

**Target path prefixes.** Each key in `set` MUST use one of the following namespaces:

| Prefix | Effect |
|---|---|
| `compile_params.NAME` | Sets (or overwrites) the named compile parameter in the current context. |
| `params.NAME` | Sets the named action parameter. |
| `args.NAME` | Sets the named action argument. |

**Self-referential keywords.** Within an input's own `on_resolved.set`, two bare keywords are evaluated relative to the input itself rather than the global formula context:

| Keyword | Resolves to |
|---|---|
| `"asset"` | The computed issuance asset ID for new-issuance inputs; the UTXO's native asset for non-issuance inputs. |
| `"reissuance_token"` | The computed reissuance token asset ID (only meaningful for new-issuance inputs with a non-zero `inflation_amount_sat`). |

Any other expression in `set` is evaluated using the standard formula language (Section 11) with the full context at that point, including compile params set by earlier inputs' `on_resolved` hooks.

**Evaluation order.** All inputs are selected first; then `on_resolved` hooks fire in input declaration order, after issuance attrs for all inputs have been computed.

### 7.3 Output Descriptors

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | REQUIRED | Identifier. |
| `description` | string | REQUIRED | Human-readable description. |
| `destination` | string or object | REQUIRED | Where the output is sent. See destination forms below. |
| `amount_sat` | string | REQUIRED | Formula expression for the output value. |
| `asset` | string | REQUIRED | Asset identifier. |
| `required_index` | number | OPTIONAL | The transaction output index this output MUST occupy. Non-negative values are absolute (`0` = first). Negative values are relative to the end of the output list: `-1` = last, `-2` = second-to-last, etc. Tooling MUST resolve the final index at transaction-build time (once the total output count is known) and MUST reject any transaction that violates the constraint. When absent, any index is valid. Used when a covenant enforces a specific output position. |
| `optional` | boolean | OPTIONAL | When `true`, this output is omitted from the transaction when `amount_sat` evaluates to `0`. Prevents dust outputs on full-withdrawal patterns. Default: `false`. |
| `confidential` | boolean | OPTIONAL | Whether this output is blinded (confidential amount and asset). Overrides the file-level `confidential_outputs` default and the chain default. See resolution rules below. |
| `multiplicity` | string or number | OPTIONAL | Number of instances. See Section 8. |
| `data` | string | OPTIONAL | Formula expression whose evaluated result is embedded as the payload bytes of an `op_return` destination. Only valid when `destination` is `{ "type": "op_return" }`. See Section 7.4. |

**Confidentiality resolution.** The effective confidentiality of an output is determined by the first rule that matches:

1. Per-output `confidential` field, if present.
2. Top-level `confidential_outputs` field, if present.
3. Chain default: `false` for `"bitcoin"` (confidential outputs are not supported on Bitcoin); `true` for `"elements"` (Liquid outputs are confidential by default).

`utxo_type` outputs are not affected by this resolution — their confidentiality is governed by the `confidential` flag on the `utxo_type` definition (Section 6). `op_return` and `change` outputs are always unblinded and ignore this field.

#### Destination forms

| Form | Description |
|---|---|
| `"wallet"` | A primary receive address controlled by the coordinating wallet (e.g. HD external chain, BIP44 `m/.../0/...`). Used for meaningful protocol outputs such as collateral return or principal delivery. |
| `"change"` | A change address from the wallet's internal derivation path (e.g. BIP44 `m/.../1/...`). Used for fee change outputs and other residual amounts that are not protocol-significant. Tooling MUST route this to the wallet's change path rather than a receive address. |
| `"args.<id>"` | An `address`-typed action argument supplied at signing time. |
| `{ "utxo_type": "<id>" }` | Locks the output to the script of a protocol UTXO type. |
| `{ "script_hash": "<params reference>" }` | Locks the output to a raw script hash (e.g. a derived `bytes32` compile param). Used when the destination script is computed rather than declared as a `utxo_type`. |
| `{ "type": "op_return" }` | Burns the output via OP_RETURN. The output carries no spendable value; it is used to permanently destroy assets or record data on-chain. When a `data` field is present the evaluated expression is embedded as the OP_RETURN payload. See Section 7.4. |

### 7.4 OP_RETURN `data` field

> **Status: Provisional.** The `data` field uses the same pseudocode formula syntax as the rest of the formula language (Section 11). The serialisation format for each param/arg type into bytes is not yet formally specified; implementations should treat it as natural-language description for now. The intended direction is to use Luau or Simplicity expressions here as well.

When an output's `destination` is `{ "type": "op_return" }` and a `data` field is present, the wallet MUST evaluate the formula expression and embed the resulting bytes as the OP_RETURN script payload (i.e., `OP_RETURN <data>`).

**Encoding.** Each type serialises as its natural byte representation:

| Type | Byte encoding |
|---|---|
| `pubkey` | 32-byte x-only Schnorr public key |
| `liquid.asset_id` | 32-byte asset ID, as-is |
| `bytes32` | 32 bytes, as-is |
| `u32`, `u64` | Little-endian unsigned integer |

**Functions.** The `concat(a, b, ...)` function concatenates the byte representations of its arguments. It is only valid inside a `data` expression.

**Example.**

```json
{
  "destination": { "type": "op_return" },
  "data": "concat(params.BORROWER_PUB_KEY, params.PRINCIPAL_ASSET_ID)"
}
```

This produces an OP_RETURN carrying the 32-byte borrower pubkey followed by the 32-byte asset ID (64 bytes total).

---

## 8. Cardinality

Cardinality controls how many instances of a param, input, output, or witness appear in a transaction. Two mechanisms are provided.

### 8.1 `optional`

`"optional": true` is syntactic sugar for `"multiplicity": { "min": 0, "max": 1 }`.

On **inputs**: the input MAY be absent. A `.present` boolean property is added to the input's formula namespace. Tooling MUST expose this property and MUST NOT error if the input is absent when `optional` is true.

On **outputs**: the output is omitted from the constructed transaction when its `amount_sat` formula evaluates to `0`. This prevents dust outputs in full-withdrawal patterns (e.g. a change output that would be zero when the full vault balance is spent).

### 8.2 `multiplicity`

`multiplicity` on a param, input, output, or witness specifies that the element appears N times, where N is either a literal integer or a formula referencing a `params` value.

```json
"multiplicity": "params.PARTICIPANT_COUNT"
```

**Element-wise pairing:** When a `multiplicity`-N output's `destination` references a `multiplicity`-N param array, instances are paired by index: `output[i]` uses `param[i]`. Tooling MUST enforce this pairing.

**Array indexing in formulas:** Elements of a multiplicity array are referenced as `id[i]` (e.g. `equal_output[0].amount_sat`). The wildcard `id[*]` refers to all instances collectively and is only valid inside aggregate functions.

**Aggregate functions:**

| Function | Description |
|---|---|
| `all(expr)` | True if `expr` holds for every element matched by `[*]`. |
| `distinct(expr)` | True if all values matched by `[*]` are distinct. |

**Example (CoinJoin equal-output invariant):**
```json
{ "type": "arithmetic", "expr": "all(equal_output[*].amount_sat == params.DENOMINATION)" }
```

### 8.3 Constraint Summary

| Cardinality | Min instances | Max instances | `.present` property |
|---|---|---|---|
| (none) | 1 | 1 | N/A |
| `optional: true` | 0 | 1 | Available on inputs |
| `multiplicity: N` | N | N | N/A |
| `multiplicity: { min: M, max: N }` | M | N | N/A |

---

## 9. Witnesses (`witnesses`)

> **Status: Provisional.** The witness descriptor schema and structure described here are not yet fully reconciled with the format used in the reference examples. The examples use a two-level map keyed first by input ID then by witness variable name — this per-input grouping is the intended model and will be formalised in a future revision. The `taproot_leaf` and `path_selector` witness variants are also subject to revision. Treat this section as advisory until that revision.

Witnesses declare the data required to satisfy the spending condition of each input. The witness map key is an identifier used in documentation and tooling; the value is a witness descriptor.

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | REQUIRED | Witness data type. One of: `"Signature"`, `"Preimage"`, `"taproot_leaf"`. |
| `source` | object | REQUIRED | How the witness value is produced. See Section 9.1–9.9. |
| `description` | string | REQUIRED | Human-readable description. |
| `multiplicity` | string or number | OPTIONAL | Number of instances. See Section 8. |

### 9.1 `wallet`

Signature produced by a key under wallet control.

```json
{ "type": "wallet", "key": "<params reference>" }
```

### 9.2 `musig2`

MuSig2 (BIP-327) aggregate Schnorr signature. Requires QUORUM of the listed signers to complete a two-round nonce exchange.

```json
{
  "type": "musig2",
  "signers": ["params.SIGNER_1_PUBKEY", "params.SIGNER_2_PUBKEY", ...],
  "quorum": "<integer or params reference>",
  "description": "<optional coordination notes>"
}
```

### 9.3 `params`

Witness value taken directly from a runtime action param.

```json
{ "type": "params", "ref": "params.<param_id>" }
```

### 9.4 `formula`

Witness value computed by the formula engine.

```json
{ "type": "formula", "expr": "<formula expression>" }
```

Used for selecting taproot script leaves by leaf identifier.

### 9.5 `adaptor_sig`

Adaptor (point-locked) signature. The combined signature is invalid until the completion scalar is revealed by an oracle or counterparty. Used in DLC contracts.

```json
{
  "type": "adaptor_sig",
  "base_sigs": ["<pubkey ref>", "<pubkey ref>"],
  "adaptor_point": "<params reference to nonce/event point>",
  "completion_scalar": "<witness identifier providing the scalar>"
}
```

The `completion_scalar` field references another witness in the same action by name.

### 9.6 `ctv`

OP_CHECKTEMPLATEVERIFY (BIP-119) commitment. No signature is required; the transaction structure itself is the authorisation.

```json
{ "type": "ctv", "hash": "<params reference to CTV hash>" }
```

The referenced compile param MUST be a `bytes32`-typed derived parameter containing the precomputed CTV hash.

### 9.7 `taproot_leaf`

Identifies which leaf of a taproot script tree is being spent. The wallet includes the control block and leaf script in the witness stack.

```json
{ "type": "formula", "expr": "<leaf id>" }
```

Where `<leaf id>` matches the `id` field of a leaf in the relevant `utxo_type`'s taproot script descriptor.

### 9.8 `user_input`

Witness value that cannot be derived from compile params or the wallet — it must be supplied by the user at signing time (e.g. a revocation private key derived from an exposed per-commitment secret).

```json
{
  "type": "user_input",
  "description": "<description of how the value is obtained>"
}
```

### 9.9 `oracle`

Witness value supplied by an external oracle (e.g. a signed attestation for a DLC outcome).

```json
{
  "type": "oracle",
  "description": "<description of the oracle and its data format>"
}
```

### 9.10 `simplicityhl`

A literal value expressed in SimplicityHL syntax, used for typed witness variables in SimplicityHL programs. The value is known statically and embedded directly into the transaction witness at spend time.

```json
{
  "type": "simplicityhl",
  "simplicity_type": "<SimplicityHL type expression>",
  "value": "<SimplicityHL value expression>"
}
```

`simplicity_type` is the SimplicityHL type of the witness variable (e.g. `"Either<()>"` for a two-path selector). `value` is the SimplicityHL value expression (e.g. `"Left(())"` or `"Right(())"`) that is encoded into the witness stack.

This type is used whenever a SimplicityHL program exposes a typed witness variable that must be set to a specific static value to select a spending path or supply a fixed argument.

---

## 10. Validations (`validations`)

Validations are pre-flight checks run before a transaction is constructed. Failing a validation MUST prevent the transaction from being assembled.

Each validation is an object:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | REQUIRED | Unique identifier within the action. |
| `description` | string | REQUIRED | Human-readable description of what is being checked. |
| `rule` | object | REQUIRED | The rule to evaluate. See Section 10.1. |
| `error` | object | REQUIRED | Error to surface if the rule fails. MUST contain `code` (string) and `message` (string). |

### 10.1 Validation Rule Types

| `type` | Description |
|---|---|
| `arithmetic` | Evaluates a formula expression (see Section 11). The rule passes if the expression is truthy. |
| `utxo_exists` | Checks that at least one unspent UTXO of the named type exists. `{ "type": "utxo_exists", "utxo_type": "<id>" }` |
| `simplicity_hl` | Evaluates a high-level Simplicity expression. Reserved for complex predicates not expressible in the arithmetic sublanguage. |

---

## 11. Formula Language

> **Status: Provisional.** The formula syntax described in this section is pseudocode. Implementations should treat formula expressions as a human-readable approximation of the intended computation rather than a formally specified language. The intended direction is to replace this syntax with either **Luau** (the Lua 5.1 subset used by Roblox, offering deterministic sandboxed evaluation) or a **Simplicity-based** expression language. Protocol-specific helper functions referenced in compose files (e.g., `lender_portion()`, `protocol_portion()`) may be defined in natural language in the compose file's `description` fields or as derived parameters until a formal extension mechanism is adopted. Built-in formula functions listed here (Section 11.4) are normative; protocol-specific functions are not.

Formulas are string expressions used in `amount_sat` fields, validation `expr` fields, and `formula`-typed witnesses.

### 11.1 Literals

Integer literals and boolean literals (`true`, `false`) are supported.

### 11.2 References

| Reference form | Resolves to |
|---|---|
| `params.<id>` | A compile parameter value. |
| `args.<id>` | A runtime action argument value. |
| `<input_id>.amount_sat` | The satoshi value of a named input. |
| `<input_id>.confirmations` | Confirmation depth of a named input. |
| `<input_id>.present` | Boolean: whether an optional input was provided. |
| `<output_id>.amount_sat` | The satoshi value of a named output (post-construction). |
| `<array_id>[i]` | The i-th element of a multiplicity array. |
| `<array_id>[*]` | All elements of a multiplicity array (aggregate context only). |

### 11.3 Operators

Standard arithmetic operators: `+`, `-`, `*`, `/`.  
Comparison operators: `==`, `!=`, `<`, `<=`, `>`, `>=`.  
Logical operators: `&&`, `||`, `!`.  
Grouping: `(`, `)`.

### 11.4 Functions

| Function | Description |
|---|---|
| `sha256(x)` | SHA-256 hash of `x`. |
| `hash160(x)` | HASH160 (SHA-256 then RIPEMD-160) of `x`. |
| `all(predicate)` | True if `predicate` holds for all elements of the array referenced inside it via `[*]`. |
| `distinct(array[*])` | True if all elements in the referenced array are distinct. |

### 11.5 Constraint

Formula expressions MUST be deterministically evaluable at signing time from the inputs listed. Forward references (to outputs not yet constructed) are only valid in post-construction validation rules, not in `amount_sat` fields.

---

## 12. Chain Field

| Value | Description |
|---|---|
| `"bitcoin"` | Bitcoin mainnet (or signet/testnet for testing). All amounts in BTC satoshis. |
| `"elements"` | Liquid / Elements sidechain. Supports confidential assets and multi-asset transactions. |
| `"cross-chain"` | Protocol spans multiple chains (e.g. atomic swaps). Individual `utxo_types` MUST each carry a `chain` field. |

When `chain` is `"cross-chain"` at the top level, actions describe the full cross-chain protocol; input and output descriptors implicitly belong to the chain of their referenced `utxo_type`.

### 12.1 Well-known asset identifiers

The `asset` field on inputs, outputs, and `utxo_types` accepts either a well-known shorthand string or a chain-specific asset identifier. The following shorthands are reserved and MUST be interpreted as shown:

| Shorthand | Chain | Meaning |
|---|---|---|
| `"bitcoin"` | Bitcoin | Native BTC. |
| `"bitcoin"` | Elements / Liquid | L-BTC (the Liquid peg of Bitcoin). |
| `"lbtc"` | Elements / Liquid | Explicit alias for L-BTC. Equivalent to `"bitcoin"` in a Liquid context. Preferred in compose files targeting Liquid to avoid ambiguity with the Bitcoin chain. |

Any other value is treated as a chain-specific raw asset identifier (e.g. a 32-byte hex Liquid asset ID).

---

## 12.2 Liquid-specific Field Namespace

Fields and type tokens that are exclusive to the Liquid/Elements network MUST be written with a `liquid.` prefix — as a JSON key name (e.g. `"liquid.asset"`) or as a type-token value (e.g. `"liquid.asset_id"`). Bitcoin-only tooling encountering an unrecognised `liquid.*` key or type token MUST NOT fail; it SHOULD skip the containing field or treat it as unknown.

This convention follows the standard JSON extension pattern of using a vendor/platform namespace as a key prefix. Because JSON keys are arbitrary strings, no schema changes or escape mechanisms are required.

### Prefixed field names

| Field | Applicable on | Description |
|---|---|---|
| `liquid.asset` | `inputs`, `outputs`, `utxo_types` | Liquid asset identifier. Used in place of the plain `asset` field in Liquid and `cross-chain` compose files. |
| `liquid.issuance` | `inputs` | Asset issuance descriptor attached to an input. The input's outpoint (txid:vout) is used to derive the resulting asset ID. Fields: `asset_amount` (formula or integer — number of new asset tokens to create) and `reissuable` (boolean — `true` to issue a reissuance token alongside the asset, `false` for a one-time non-reissuable issuance). |

### Prefixed type tokens

The following type tokens extend the scalar type table in Section 5.3 for Liquid-specific values:

| Type token | Description |
|---|---|
| `liquid.asset_id` | 32-byte hex-encoded Liquid asset identifier. |
| `liquid.u4` | Unsigned 4-bit integer (values 0–15). Used for asset decimal exponents. |
| `liquid.u16` | Unsigned 16-bit integer (values 0–65535). |

---

## 13. Protocol State Machine

A compose file implicitly describes a state machine:

- **States** are `utxo_types`.
- **Transitions** are `actions`.
- An action consumes one or more input UTXOs (identified by `utxo_type`) and produces one or more output UTXOs (identified by `utxo_type` or external address).
- Wallet-sourced inputs (`"utxo_source": "wallet"`) are not protocol states; they represent external funds entering the protocol.
- External-address outputs exit the protocol state machine entirely.

Tooling MAY render the state machine as a directed graph for documentation purposes.

---

---

## 14. Lifecycle (`lifecycle`)

The `lifecycle` field is **documentation-only**. It captures human intent — named states, entry points, and cooperative/unilateral classification — that is not mechanically derivable from the action definitions alone. Wallets and tooling MAY use it for display purposes; they MUST NOT require it to be present or treat it as authoritative over the `actions` map.

| Field | Type | Required | Description |
|---|---|---|---|
| `states` | array of string | OPTIONAL | Named logical states the protocol can be in (e.g. `"offer_open"`, `"loan_active"`). Used in `transitions` and for documentation/diagrams. |
| `entry_actions` | array of string | RECOMMENDED | Action IDs that begin the protocol — those with no protocol UTXO inputs. Tooling SHOULD validate these have only `"utxo_source": "wallet"` inputs. |
| `transitions` | object | OPTIONAL | Per-action transition descriptors. Each key is an action ID; the value describes the state transition it represents. See below. |
| `paths` | object | OPTIONAL | Named sequences of action IDs for common execution flows. Keys are path names (e.g. `"happy"`, `"recovery"`); values are ordered arrays of action IDs. |

### Transition descriptor

Each entry in `transitions` is an object with the following optional fields:

| Field | Type | Description |
|---|---|---|
| `from` | string or array | State name(s) this action transitions from. Omit for entry actions. |
| `to` | string | State name this action transitions to. |
| `cooperative` | boolean | `true` if all parties must be online to execute this action. |
| `unilateral` | boolean | `true` if this action can be executed by a single party without counterparty cooperation. |

**Example (lending protocol):**

```json
"lifecycle": {
  "states": ["offer_open", "loan_active", "repaid", "liquidated", "cancelled"],
  "entry_actions": ["CreateAndLockCollateral"],
  "transitions": {
    "CreateAndLockCollateral": { "to": "offer_open" },
    "CancelOffer":             { "from": "offer_open",  "to": "cancelled",   "unilateral": true },
    "SetupLending":            { "from": "offer_open",  "to": "loan_active" },
    "RepayLoan":               { "from": "loan_active", "to": "repaid",      "cooperative": true },
    "LiquidateAfterExpiry":    { "from": "loan_active", "to": "liquidated",  "unilateral": true }
  }
}
```

Tooling MAY render `states` and `transitions` as an annotated state diagram. Tooling SHOULD validate that every action ID referenced in `lifecycle` exists in the `actions` map.

---

## 15. Protocol Inheritance (`extends`)

A compose file MAY inherit from a base compose file using the `extends` field. The extending file is merged over the base using **JSON Merge Patch semantics (RFC 7396)**:

- Fields present in the extending file override the corresponding fields in the base.
- Setting a field to `null` removes it from the merged result.
- Object fields are deep-merged; array fields are replaced in full, not appended.

**Example (taproot channel variant over a legacy base):**

```json
{
  "extends": "./lightning_channel.compose.json",
  "protocol": "lightning-taproot-channel",
  "description": "Simple Taproot Channel variant...",
  "params": {
    "derived": {
      "AGGREGATE_KEY": { "type": "pubkey", "description": "MuSig2 aggregate key." }
    }
  },
  "utxo_types": {
    "funding_output": {
      "script": { "type": "taproot", "internal_key": "params.AGGREGATE_KEY" }
    }
  }
}
```

**Rules:**

| Rule | Description |
|---|---|
| `protocol` MUST be overridden | The extending file MUST supply its own `protocol` identifier distinct from the base. |
| `compose_version` MUST match | The extending file and its base MUST declare the same `compose_version`. |
| Chain MUST be resolved first | Tooling MUST fully resolve the `extends` chain into a single merged document before applying any other processing. Circular references MUST be rejected. |
| `extends` is not present in output | The resolved compose document does not carry an `extends` field. |

The `extends` value is a relative file path from the extending file's location. Remote URLs are not supported in version 0.1.0.

---

## 16. Consumer Profiles (`profiles`)

The `profiles` field declares named subsets of the compose document intended for specific consumer types. Profiles allow tooling to generate a projected view containing only the fields a given consumer needs.

```json
"profiles": {
  "signing_device": ["params", "actions.*.witnesses"],
  "validator":      ["params", "utxo_types", "actions.*.validations"],
  "explorer":       ["protocol", "description", "utxo_types", "lifecycle"],
  "full":           "*"
}
```

Each profile value is either `"*"` (all fields) or an array of field-path selectors.

**Path selector syntax:**

| Syntax | Meaning |
|---|---|
| `"field"` | The named top-level field. |
| `"field.subfield"` | A nested field within an object. |
| `"field.*.subfield"` | The named subfield across all values in a map (e.g. `"actions.*.witnesses"` selects `witnesses` from every action). |
| `"*"` | All fields — the full document. |

Profiles are OPTIONAL and advisory. A consumer MAY ignore unknown fields regardless of whether `profiles` is present. Tooling MAY use `profiles` to generate projected views on demand. A `"full"` profile with value `"*"` is RECOMMENDED as a convention for explicitly naming the complete document.

---

## 17. Pre-filled Instance Data (`provided_inputs`)

The `provided_inputs` field allows a third party — such as a DEX front-end presenting limit orders, a payment request generator, or a co-signer pre-committing to a transaction — to embed specific UTXO data, fixed parameter values, and pre-computed witness material into a compose file before handing it to a wallet. The wallet uses this to identify what is already determined and prompts the user only for what remains.

### Motivation

A decentralised exchange lists a limit order. The order is backed by a maker's UTXO. When a taker clicks "Take order", the web page generates a compose file containing:

- The maker's UTXO (txid, vout, amount, asset, scriptPubKey)
- The fixed exchange-rate params (the amount the taker pays and receives)
- Any pre-computed maker witness data (e.g. a `SIGHASH_SINGLE|ANYONECANPAY` signature)

The taker's wallet receives this file, sees that some inputs are already determined, and prompts the taker only for their own funding input. Once the taker selects their input and approves, the wallet builds the PSET and proceeds.

### Top-level fields

| Field | Type | Required | Description |
|---|---|---|---|
| `action` | string | REQUIRED | The action ID this data targets. MUST match a key in `actions`. |
| `inputs` | object | REQUIRED | Map of input ID → UTXO descriptor. Each entry fully describes a pre-filled input. |
| `params` | object | OPTIONAL | Pre-filled action parameter values. The wallet MUST NOT prompt the user for these. |
| `witnesses` | object | OPTIONAL | Pre-computed witness values. Map of witness ID → hex string. These are actual serialised witness bytes, not witness descriptors. |

### Input descriptor fields

Each entry under `inputs` is keyed by the `id` of the corresponding input in the target action and MUST contain:

| Field | Type | Required | Description |
|---|---|---|---|
| `txid` | string | REQUIRED | Transaction ID of the UTXO (hex, 32 bytes). |
| `vout` | number | REQUIRED | Output index within the transaction. |
| `amount_sat` | number | REQUIRED | Value of the UTXO in satoshis (or equivalent asset units). |
| `asset` | string | REQUIRED | Asset identifier — `"bitcoin"` or a Liquid asset ID hex string. |
| `script_pubkey` | string | REQUIRED | Hex-encoded scriptPubKey of the output. Used by the PSBT/PSET builder to populate `witness_utxo`. |

### Wallet behaviour

The wallet MUST:

1. Treat all entries in `provided_inputs.inputs` as fixed — do not ask the user to select these UTXOs.
2. Treat all entries in `provided_inputs.params` as fixed — do not ask the user for these parameter values.
3. Use pre-computed `provided_inputs.witnesses` values verbatim — do not re-derive or overwrite them.
4. Validate each provided UTXO against chain state before proceeding: confirm it is unspent and its `script_pubkey` matches the utxo_type's script compiled with the current `params`.
5. Use `amount_sat` from provided inputs when evaluating formula expressions for that input.
6. Validate that all provided `input_id`, `param_id`, and witness key values exist in the target action's definition. MUST surface an error if any provided key is not recognised.

### Example — DEX limit order

```json
"provided_inputs": {
  "action": "TakeOrder",
  "inputs": {
    "maker_input": {
      "txid": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
      "vout": 0,
      "amount_sat": 1000000,
      "asset": "6f0279e9ed041c3d710a9f57d0c02928416460c4b722ae3457a11eec381c526d",
      "script_pubkey": "5120abcdef1234567890abcdef1234567890abcdef1234567890abcdef12345678"
    }
  },
  "params": {
    "btc_amount": 50000
  },
  "witnesses": {
    "MAKER_SIG": "304402200d7a3c8f2e1b4a5d6c7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0102"
  }
}
```

### Security considerations

`provided_inputs` data arrives from an untrusted source (a web page, a QR code, a deep link). The wallet MUST:

- **Verify UTXO existence and scriptPubKey on chain.** A spoofed `script_pubkey` could cause the wallet to sign a transaction spending a different output than intended.
- **Verify `amount_sat` against on-chain data.** A spoofed amount could cause the taker to over-pay fees or under-receive funds without realising. If on-chain verification is unavailable, the wallet SHOULD display the provided amounts prominently and require explicit user confirmation.
- **Validate pre-computed witnesses cryptographically** before including them. An invalid pre-computed signature should be surfaced as an error, not silently included in the transaction.
- **Not execute `provided_inputs.params` as code.** Parameter values are scalars; the wallet MUST treat them as data, not evaluate them as expressions.

## 18. Reference: Witness Source Types

| `source.type` | Signature required | Notes |
|---|---|---|
| `wallet` | Yes — from wallet holding `key` | Schnorr (taproot keypath) or ECDSA depending on output type |
| `musig2` | Yes — aggregate of QUORUM signers | Two-round BIP-327 protocol required off-chain |
| `adaptor_sig` | Yes — point-locked until scalar revealed | Used with DLC oracle attestations |
| `ctv` | No | Transaction structure is the authorisation |
| `taproot_leaf` | No | Control block + leaf script in witness stack |
| `params` | No | Raw value from action params |
| `formula` | No | Computed by formula engine |
| `user_input` | Depends | Value supplied externally at signing time |
| `oracle` | Depends | Value supplied by external oracle service |
| `simplicityhl` | No | Static SimplicityHL-typed value embedded verbatim in the witness stack |

---

## 19. Reference: Validation Rule Types

| `rule.type` | Additional fields | Passes when |
|---|---|---|
| `arithmetic` | `expr` (string) | Formula evaluates to `true` |
| `utxo_exists` | `utxo_type` (string) | At least one unspent UTXO of that type exists |
| `simplicity_hl` | `expr` (string) | Simplicity expression evaluates to `1` |

---

## 20. Example Protocols

The following compose files are provided as reference implementations in this repository:

| File | Protocol | Key features demonstrated |
|---|---|---|
| `prediction_market.compose.json` | Deadcat binary prediction market (Liquid) | Multi-asset reissuance, oracle resolution, expiry |
| `atomic_swap_htlc.compose.json` | Cross-chain HTLC atomic swap (Bitcoin ↔ Liquid) | `cross-chain`, PREIMAGE witness, `sha256()` formula |
| `musig2_custody.compose.json` | MuSig2 collaborative custody | `musig2` witness source, optional change output |
| `dlc_binary.compose.json` | Binary outcome DLC | `adaptor_sig` witness, oracle attestation scalar |
| `coinjoin.compose.json` | Equal-output CoinJoin | `multiplicity`, `all()`, `distinct()` aggregates |
| `lightning_channel.compose.json` | Lightning Simple Taproot Channel | `optional` input, derived `CURRENT_REVOCATION_KEY`, `user_input` witness |
| `ctv_vault.compose.json` | OP_CTV unvaulting vault | `ctv` witness source, derived CTV hashes |
| `taproot_inheritance.compose.json` | Taproot inheritance wallet | Multi-leaf taproot, `taproot_leaf` witness, timelock ordering |
| `zeroconf_payment.compose.json` | Zero-confirmation cosigned payment | Kickoff/connector UTXO pattern, SIGHASH_NONE pre-signature, `lifecycle`, `extends` candidate |

---

## 21. Future Work

The following items are identified as potential extensions to a future version of this spec. They are NOT normative in version 0.1.0.

### 17.1 Multi-file composition

Protocols that span multiple compose files (e.g. prediction market + atomic swap for cross-chain settlement) currently have no formal import or composition mechanism. A future `imports` field at the top level could allow one compose file to reference `utxo_types` defined in another.

### 17.2 Off-chain state

The current spec has no representation for off-chain state (channel balances, HTLC in-flight amounts, revocation secrets). A future `off_chain_state` section could document the data a protocol participant must persist between on-chain transactions.

### 17.3 FROST threshold signatures

FROST (Flexible Round-Optimised Schnorr Threshold) enables true N-of-M threshold Schnorr signatures without on-chain size overhead. A `frost` witness source type (analogous to `musig2`) would allow compose files to model FROST-based custody without falling back to script-path multisig.

### 17.4 Simplicity native scripts

The `simplicity_hl` validation rule type is a placeholder. A future version could allow direct Simplicity expression inlining, enabling protocols that require predicates not expressible in standard miniscript policy.

### 17.5 Confidential assets (Liquid)

The current spec does not formally model Liquid confidential asset blinding, range proofs, or surjection proofs. These are required for full Liquid protocol support and would need new witness source types and output descriptor fields.

### 17.6 Multi-asset transactions

Liquid supports multiple asset types in a single transaction. The current `asset` field on inputs and outputs handles single-asset flows; multi-asset transactions (e.g. atomic asset swaps on Liquid) would require array-typed `asset` fields or a separate asset-flow model.

### 17.7 Fee outputs

Explicit fee modelling (miner fee outputs, coordinator fee outputs) is currently ad-hoc (see CoinJoin `coordinator_fee_output`). A standardised `fee` output type or a `fee` top-level field would make fee logic unambiguous across protocols.

### 17.8 Covenant primitives beyond CTV

BIP-118 (ANYPREVOUT), BIP-345 (OP_VAULT), and various `OP_CAT`-based covenant constructions are not currently modelled. New witness source types and validation rule types would be needed for each.
