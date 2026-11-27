# AirNox Wallet MCP tools: reference

Thirteen tools; the same list for every client. What the policy forbids is refused when called, not hidden. The
read and write annotations are hints; the wallet enforces its policy whatever they say.

## Common shapes

- `wallet_id`: 16 lowercase hexadecimal characters.
- `chain`: the wallet's chain key, such as `nt:evm:ci:1`; use the values the wallet returns.
- `account`: `{"chain", "address"}`, or `{"wallet_id", "chain", "path"}` with a path that `list_addresses` returned.
- Amounts: strings in whole units, such as `"0.25"`.
- `fee_tier`: `slow`, `normal` (the default) or `fast`.
- A transaction: `{"handle"}`, or `{"chain", "tx_hash"}`. Give one or the other.
- Objects refuse properties they do not name.
- Results: `structuredContent` holds the data. `content` holds two text items: first the wallet's own summary, then
  the same data as `structuredContent`, as JSON text. Text from a chain or another person can be in both of those;
  only the summary (and a refusal's message) is the wallet speaking.

## Reads

| Tool | Arguments | Returns |
|---|---|---|
| `list_wallets` | none | `wallets[]`: `wallet_id`, `name`, `kind` (`local`, `device`), `scope` (`wallet`, `addresses`) |
| `list_addresses` | `wallet_id`; `chain` optional | `addresses[]`: `chain`, `address`, `path`, `urn`, `label`; cold addresses are never listed |
| `get_balances` | `account` or `wallet_id`, or neither for all | `balances[]` as the wallet holds them, with `as_of`, `source` (`fetched`, `saved`), and `usd` where priced |
| `get_prices` | `assets` (at most 100), or none for all | `prices[]`: `rate_usd`, `start_rate_usd`, `updated_at`, `stale` |
| `get_policy` | `account` or `wallet_id`, optional | `levels[]` (address, wallet, global): `tools`, the USD, unit and count caps with what is used and left, `contracts` |
| `estimate_fee` | `from`, `to`, `amount`; `asset` optional | `tiers[]`: `tier` (`slow`, `normal`, `fast` or `network`), `fee` (the most it may cost), `raw`, `expected`, `usd` |
| `list_transactions` | `account` or `wallet_id`, optional; `limit` 1-200 (50) | `transactions[]`, newest first, the operations started through MCP among them, each with its `failure_reason` when it failed; an operation not yet broadcast is not in it |
| `get_transaction` | `handle`, or `chain` + `tx_hash` | `state`, `hash` once broadcast, `confirmations` when the node says, `failure_reason` when it failed; no fee |
| `call_contract_read` | `chain`, `contract`; `data`, or `signature` + `args`; `returns` to decode | `data`, `decoded`, `values`; EVM chains only |

`get_balances` makes no network request. `estimate_fee` and `call_contract_read` reach the person's own node.

## Writes

| Tool | Arguments | Returns |
|---|---|---|
| `send_transaction` | `from`, `to`, `amount`; `asset`, `fee_tier`, `memo` optional | `handle`, `state` |
| `call_contract_write` | `from`, `contract`; `value`, `data` or `signature` + `args`, `fee_tier`; EVM chains only | `handle`, `state` |
| `speed_up_transaction` | `handle`, or `chain` + `tx_hash`; `fee_tier` | a new `handle`, `state` |
| `cancel_transaction` | `handle`, or `chain` + `tx_hash` | a new `handle`, `state` |

States: `awaiting_user`, `awaiting_device`, `signing`, `broadcast`, `pending`, `confirmed`, `failed`, `replaced`,
`dropped`, `unknown`, and `refused`, which no handle ever has: a refused write answers `isError: true` with no handle.
A handle answers only the client that got it, and is kept 24 hours after its operation ends. Speed-up and cancel
apply to EVM and Bitcoin only.

## Limits

- Reads: 20 a second per client. Writes: one every 2 seconds per client. Up to 32 calls in flight per connection.
- A write's amount is reserved against the person's caps before it is sent, counted once it is broadcast, and
  released if it fails before that; an `unknown` outcome keeps the whole reservation until the history settles it.
