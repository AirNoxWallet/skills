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
| `get_policy` | `account` or `wallet_id`, optional | `levels[]` (address, wallet, global): `tools`, `ask`, `ask_above_usd`, `recipients`, `assets`, the USD, unit and count caps with what is used and left (a unit cap with the asset's `decimals` and `symbol` when a balance the wallet holds of it says), `contracts`; `fee_bounds[]`: one row per fee bound the person set (`family` `ton` or `tron`, `cap` in smallest units, `decimals`, `symbol`); a family with no row has no bound, and MCP refuses its sends (`no_fee_bound`) until the person sets one in Limits > Fees |
| `estimate_fee` | `from`, `to`, `amount`; `asset` optional | `tiers[]`: `tier` (`slow`, `normal`, `fast` or `network`), `fee` (the most it may cost), `raw`, `expected`, `usd` |
| `list_transactions` | `account` or `wallet_id`, optional; `limit` 1-200 (50) | `transactions[]`, newest first, each with its `direction` (`sent`, `received`): the operations started through MCP among them, each with its `failure_reason` when it failed (an operation not yet broadcast is not in it); a received transfer with `amount_raw`, `state` `pending` (not landed, not paid) or `confirmed`, and `suspicious`, `unlisted`, `imitates` and `warning` when it is marked; a cancel reads `amount` 0 and names the send it cancels in `cancels`; a send that was sped up or cancelled names in `replaced_by` the transaction broadcast in its place, whatever it then became, and a speed-up names in `replaces` the send it replaces (one step each); a contract call MCP sent, while it is pending, confirmed or not yet known, names in `moved` the tokens it moves out of the account, as the limits counted them, each with `to`, who it pays, when the wallet read one payee from the call, and a speed-up's row carries its original's (a failed, dropped or replaced call moved none) |
| `get_transaction` | `handle`, or `chain` + `tx_hash` | `state`, `hash` once broadcast, `failure_reason` when it failed; no fee; by `chain` + `tx_hash`, a received transfer too; `cancels`, `replaced_by`, `replaces` and `moved` as in `list_transactions` |
| `call_contract_read` | `chain`, `contract`; `data`, or `signature` + `args`; `returns` to decode | `data`, `decoded`, `values`; EVM chains only |

`ask`: whether the person is asked in the wallet before a write at that level: `never`, `always`, or `above`, when it is
worth more than `ask_above_usd` dollars with its fee or has no price. The strictest level holds; absent, that level sets
nothing.

`recipients`: whom a send may pay at that level: `any`, or `saved_contacts`, the contacts the person saved for the
sending wallet, and never a contract; the person's own addresses in this wallet pass too. One level that says
`saved_contacts` is enough.

`assets`: what a write may spend at that level: `any`, or `listed`, only the assets in that level's `units`, none when
it has no `units`. Every level that says `listed` must list the asset. The network fee may be in another coin.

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
A handle answers only the client that got it, and is kept for 24 hours after its operation ends while the wallet stays
unlocked; a lock ends every handle but a send still being broadcast. Read the transaction by `chain` and `tx_hash`
after that. Speed-up and cancel apply to EVM and Bitcoin only.

## Limits

- Reads: 20 a second per client. Writes: one every 2 seconds per client. Up to 32 calls in flight per connection.
- Writes waiting for the person: three at once; another that has to wait is refused with `rate_limited`. For a minute
  after the person declines one of this client's, so is every write of its that has to wait.
- A write's amount is reserved against the person's caps before it is sent, counted once it is broadcast, and
  released if it fails before that; an `unknown` outcome keeps the whole reservation until the history settles it.
