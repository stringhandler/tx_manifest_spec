# Transaction Manifest — Wallet Integration Guide

**Audience:** Wallet implementors consuming transaction manifests to build and sign transactions.

This document describes the execution lifecycle a wallet follows when executing an action from a manifest. Field definitions are not duplicated here; refer to `Spec.md` for the authoritative field reference.

---

## Lifecycle

The following steps are executed in order for each action execution.

### 1. Parse

Read `compile_params.user_provided` and the target action's `params` and `args`. Determine which values the user must supply upfront. Values already fixed by `provided_inputs.params` are excluded from user prompting.

### 2. User inputs args and params

Prompt the user for all required `args` and `params` values not already covered by `provided_inputs`. Present `description` fields as guidance text.

### 3. Input selection

For each input in the action's `inputs` array, attempt to auto-select a UTXO satisfying the input's `utxo_source`, `asset`, and `amount_sat` constraints. Inputs already fixed by `provided_inputs.inputs` are used verbatim — do not prompt for these.

- For ambiguous cases (multiple candidates) or when auto-select is disabled by wallet policy, prompt the user to choose.
- User may opt into auto-select depending on wallet implementation.
- Validate each `provided_inputs` UTXO against chain state: confirm it is unspent and its `script_pubkey` matches the expected script.

### 4. Hooks run (input `on_resolved`, then method `on_pre_broadcast`)

After each input is resolved, execute that input's `on_resolved` hook (if present). Once all inputs are resolved, execute the action's method-level `on_pre_broadcast` hook. Hooks run in declaration order — the order they appear in the file.

Each hook is a `set` block: a map of target → expression in the formula language (not SimplicityHL). Targets are typically `compile_params.NAME` (write a compile parameter), `params.NAME`, or `args.NAME`. The execution context available to each hook:

- Resolved input outpoints (txid, vout), amounts, and assets for all inputs resolved so far. Inside an input's own `on_resolved`, the bare keyword `asset` resolves to that input's (possibly newly issued) asset ID.
- All `compile_params` set so far, including values set by earlier hooks in the same pass.

All hooks must complete before any validation runs. Subsequent validations and output formulas may depend on the values set here.

**On-chain context jets** (`current_index`, `input_script_hash`, etc.) are **not** available at build time. Those jets execute only during on-chain script evaluation, not during transaction construction.

### 5. Outputs constructed

Build the transaction outputs from the action's `outputs` array. Evaluate each `amount_sat` formula using the now-complete `compile_params` context (user-provided plus all hook-derived values), resolved input amounts, and action `args`/`params`. Resolve output `destination` fields to concrete scriptPubKeys.

### 6. Fee rate chosen and applied

Estimate the transaction fee or prompt the user for a fee rate. Apply the fee to the transaction, adjusting any `"change"` output accordingly.

### 7. Validations run

Execute each entry in the action's `validations` array, in declaration order. Each validation evaluates its `rule` against the current transaction state.

- An `arithmetic` rule fails when its `expr` does not evaluate to `true`.
- A `utxo_exists` rule fails when the named `utxo_type` has no live entry in the state file.

A failing validation aborts the action and reports the entry's `error` (see [Error Reporting](#error-reporting)).

### 8. On any validation error

Surface the failing validation's `error.message` to the user. The user adjusts their inputs or params and flow returns to step 3.

### 9. Fee review / adjustment → PSET created

Present the user with the final fee amount. If the user adjusts the fee rate, rerun from step 6. Signatures are not yet present at this point, so there is no witness-invalidation problem.

Once the user confirms, construct the PSET. **This is the boundary between manifest-level reasoning and standard Elements/Bitcoin wallet machinery.** A wallet that does not implement the transaction manifest format can receive the PSET from this point onwards and handle signing and broadcast normally.

### 10. Wallet signs

Populate witnesses into the PSET per each input's `witnesses` map. For each witness descriptor, produce the required data (signatures, preimages, SimplicityHL-typed values, etc.) as specified by the `source` type. Pre-computed witnesses from `provided_inputs.witnesses` are included verbatim.

### 11. Simplicity dry-run

Execute the covenant scripts on all inputs against the signed PSET. This is a local simulation of on-chain script execution; it does not broadcast.

A dry-run failure indicates a bug in the manifest or wallet implementation, **not a user error**. Surface it as an internal error with the relevant input index and script. Do not ask the user to retry.

This step is distinct from the manifest validations in step 7. Manifest validations are pre-flight business-logic checks expressible without a full Simplicity interpreter. The dry-run is the final cryptographic and covenantal correctness check, confirming that the on-chain scripts will accept the constructed transaction.

### 12. Broadcast

Finalise and extract the transaction from the PSET. Broadcast to the network, or hand off to an external broadcast service.

---

## Execution Context for Build-Time Expressions

The following are available to all build-time expressions (hook `set` values and validation rules):

| Available | Description |
|---|---|
| Resolved input outpoints | txid and vout for each resolved input |
| Resolved input amounts and assets | `amount_sat` and `asset` for each resolved input |
| `compile_params` | All user-provided values plus any values set by hooks that have already run |
| Action `args` and `params` | Runtime values supplied by the user |

The following are **not** available at build time:

| Not available | Reason |
|---|---|
| `current_index`, `input_script_hash`, and other introspection jets | These are on-chain execution context — they only exist when a Simplicity program runs inside the node during transaction validation, not during wallet-side transaction construction. |

---

## Error Reporting

A failing validation (step 7) reports its `error` object:

```json
"error": {
  "code": "TIMELOCK_NOT_ELAPSED",
  "message": "Loan has not yet expired; liquidation is not permitted."
}
```

`code` is a short symbolic identifier for programmatic handling; `message` is the human-readable text the wallet surfaces to the user. Both are optional — when `error` is omitted, the wallet falls back to a generic message naming the failed validation's `id`.

---

## Notes on `provided_inputs`

When a manifest arrives with a `provided_inputs` section (e.g. from a DEX front-end or counterparty):

- Treat every entry in `provided_inputs.inputs` as fixed — do not prompt the user to select these UTXOs.
- Treat every entry in `provided_inputs.params` as fixed — do not prompt the user for these values.
- Include every entry in `provided_inputs.witnesses` verbatim in the PSET — do not re-derive or overwrite.
- Validate all provided UTXOs against chain state before proceeding (step 3).
- Validate pre-computed witnesses cryptographically before including them (step 10).

`provided_inputs` data arrives from an untrusted source. See `Spec.md` §13 (Instance File) for the `provided_inputs` structure and validation requirements.
