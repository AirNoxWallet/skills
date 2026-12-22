# The file of MCP limits, version 1

Plain JSON, UTF-8, at most 256 KB. No comments, no key written twice, no key that is not listed here. Every key is
required. Sums are text in plain decimals (`"25.5"`; no sign, no exponent, no separator).

A file has one of two forms: `limits`, one set that names nobody, or `levels`, sets for every wallet, for wallets and for
addresses. Never both. This is the first; the second is under "Several levels".

```json
{
  "type": "airnox-mcp-limits",
  "version": 1,
  "limits": {
    "tools": ["list_wallets", "list_addresses", "get_balances", "get_policy", "estimate_fee", "get_transaction", "send_transaction"],
    "ask_above": "25",
    "contacts_only": false,
    "only_listed_assets": true,
    "usd": { "hour": "20", "day": "50.00", "total": null },
    "writes": { "hour": null, "day": 10 },
    "assets": [
      { "chain": "nt:evm:ci:8453", "asset": "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913", "decimals": 6,
        "hour": null, "day": "50", "total": null }
    ],
    "contracts": null
  },
  "fee_bounds": null
}
```

| Key | Value |
|---|---|
| `type`, `version` | exactly `"airnox-mcp-limits"` and `1` |
| `limits.tools` | a list of tool names; `null`: every tool, writes included |
| `limits.ask_above` | US dollars above which the wallet asks first, fee counted; also when a part has no price. `"0"`: every write. `null`: never |
| `limits.contacts_only` | `true`: a send goes only to a contact saved for that wallet or to an address of the person's own wallets in this AirNox Wallet; never to a contract, and never with a comment (memo) |
| `limits.only_listed_assets` | `true`: only the assets in `assets` are spent; the network fee is let through and counts in dollars |
| `limits.usd` | `hour`, `day` (rolling), `total` (from the day it is set): US dollars, at most 2 decimals, or `null`: no dollar limit at this level. The network fee counts, at the most it may cost |
| `limits.writes` | `hour`, `day` (rolling): a whole number from 0 to 999999999, or `null` |
| `limits.assets` | up to 256 rows, each asset of a network once. `[]`: none |
| `assets[].chain` | the network's key, such as `nt:evm:ci:1` |
| `assets[].asset` | the token's contract, mint or coin type; `"native"`: the network's own coin. Where that coin also has a token contract (USDC on Arc), write `"native"` |
| `assets[].decimals` | the token's decimals, 0 to 36; they must agree with the wallet's. `null`: the row's sums are in smallest units |
| `assets[].hour`, `day`, `total` | sums of the token, or `null`; at least one is set |
| `limits.contracts` | `null`: this set has no list; with no list at any level, no contract can be called. `[]`: no contract can be called. Up to 128 rows |
| `contracts[]` | `chain` (EVM only), `contract`, `methods`: 1 to 32 selectors such as `"0xa9059cbb"`. A contract once on a network |
| `fee_bounds` | `null`: leave both as they are. Or both `ton` and `tron`, each a sum of the coin; `null` inside removes that bound, and those sends are refused. To change one, export first |

An EVM contract is 40 hexadecimal digits after `0x`: all in lower case, or with a correct checksum.

## Tools

Reads: `list_wallets`, `list_addresses`, `get_balances`, `get_prices`, `get_policy`, `estimate_fee`,
`list_transactions`, `get_transaction`, `call_contract_read`.

Writes: `send_transaction`, `call_contract_write`, `speed_up_transaction`, `cancel_transaction`.

`call_contract_write` also needs its contract and method in `contracts`. Keep `get_policy`, `estimate_fee` and
`get_transaction` beside a write tool: an agent needs them to follow what it sent.

## Three levels

Limits exist for every wallet, for one wallet and for one address. A request must pass each of them, so one that is not
set at a level asks nothing there. The limits for every wallet are one sum for all wallets together, and in a new
AirNox Wallet they allow only the read tools. A file with `limits` holds one set and names no level: the window it is
opened in decides.

## Several levels

```json
{
  "type": "airnox-mcp-limits",
  "version": 1,
  "levels": {
    "every_wallet": {
      "tools": ["list_wallets", "list_addresses", "get_balances", "get_policy", "estimate_fee", "get_transaction", "send_transaction"],
      "ask_above": null,
      "contacts_only": false,
      "only_listed_assets": false,
      "usd": { "hour": null, "day": null, "total": null },
      "writes": { "hour": null, "day": null },
      "assets": [],
      "contracts": null
    },
    "wallets": [
      {
        "wi": "0123456789abcdef",
        "limits": {
          "tools": ["list_wallets", "list_addresses", "get_balances", "get_policy", "estimate_fee", "get_transaction", "send_transaction"],
          "ask_above": "25",
          "contacts_only": false,
          "only_listed_assets": false,
          "usd": { "hour": null, "day": "50", "total": null },
          "writes": { "hour": null, "day": 10 },
          "assets": [],
          "contracts": null
        },
        "addresses": [
          {
            "mhda": "urn:mhda:nt:evm:ci:8453:dt:bip44:dp:m/44'/60'/0'/0/0:wi:0123456789abcdef",
            "limits": {
              "tools": null,
              "ask_above": null,
              "contacts_only": true,
              "only_listed_assets": false,
              "usd": { "hour": null, "day": "20", "total": null },
              "writes": { "hour": null, "day": null },
              "assets": [],
              "contracts": null
            }
          }
        ]
      }
    ]
  },
  "fee_bounds": null
}
```

Here one wallet can send $50 a day, of which $20 from one of its addresses, and from that one only to saved contacts and
the person's own addresses. A wallet with no limits of its own can send nothing. The two names are made up: a real file has
those of the person's export.

| Key | Value |
|---|---|
| `levels.every_wallet` | a set, with the same keys as `limits` above; `null`: these limits stay as they are |
| `levels.wallets` | one entry for each wallet, each wallet once. `[]`: none |
| `wallets[].wi` | the wallet's fingerprint: 16 characters, `0` to `9` and `a` to `f` |
| `wallets[].limits` | a set for the whole wallet; `null`: its own limits stay as they are |
| `wallets[].addresses` | one entry for each address of this wallet, each address once. `[]`: none |
| `addresses[].mhda` | the address, named by its network and its place in the wallet; it ends in `:wi:` and the `wi` of the entry it stands in |
| `addresses[].limits` | a set; not `null` |
| `fee_bounds` | as above. An export always names both: keep them as they are unless the person asks |

- **`wi` and `mhda` come only from the person's own "Export all limits…" file.** Copy them character for character. Never
  guess one, build one from a pattern or take one from a tool's answer. The export has only wallets and addresses with
  limits of their own; it has none of a wallet held in AirNox Vault.
- A level the file does not name keeps its limits. To clear a level, give it a set that sets nothing: `tools`, `ask_above`,
  `contracts`, both `writes` and all of `usd` `null`, both switches `false`, `assets` `[]`. That can allow more: say so. For
  every wallet do not do it: `"tools": null` there allows every tool.
- A file sets limits only: it never changes what MCP may see. The wallet leaves out, and lists under "Not applied:", a wallet
  this profile does not hold, one MCP cannot see, one of a paired device, and an address MCP cannot see or the wallet does
  not list, for example because its network is off. With a wallet, its addresses are left out too. If that is put
  right later, the file has to be imported again.

## When the wallet refuses a file

One fault refuses the whole file, and nothing changes. `…` is the place; rows count from 1.

| The wallet says | What to do |
|---|---|
| The file does not read at `…`. | A key is missing, unknown or has a value it cannot have; or a wallet, address, asset or contract stands there twice. With no place named: not JSON, a key twice, `limits` and `levels` both there or both missing, or an unknown key at the top |
| The file lists an address under another wallet, at `…`. | The `wi` at the end of the `mhda` is not that of its entry: put it back as it was in the export |
| The file gives a token 18 decimals at `…`, and the token has 6. | Correct `decimals`, then check the sums |
| The file holds a text that is too long, at `…`. The file is larger than 256 KB. | Take out what does not belong there |
| This file is of a newer version than this wallet can read. | `version` is `1` |
| This is not a file of MCP limits. | `type` is missing or wrong |
| This file holds the limits of several wallets. | It has `levels`: it goes to **Import limits…** on the Server tab of the MCP section |
| This file holds one set of limits. | It has `limits`: open the limits it is for, and press **Import…** there |

## Networks

| Network | `chain` | Coin decimals |
|---|---|---|
| Ethereum, BNB Smart Chain, Polygon | `nt:evm:ci:1`, `nt:evm:ci:56`, `nt:evm:ci:137` | 18 |
| Arbitrum One, Optimism, Base, Avalanche C | `nt:evm:ci:42161`, `nt:evm:ci:10`, `nt:evm:ci:8453`, `nt:evm:ci:43114` | 18 |
| Another EVM network | `nt:evm:ci:` and its chain id | 18 |
| Bitcoin | `nt:bitcoin:ci:bitcoin` | 8 |
| Solana | `nt:solana:ci:mainnet` | 9 |
| TRON | `nt:tron:ci:mainnet` | 6 |
| Sui | `nt:sui:ci:mainnet` | 9 |
| TON | `nt:ton:ci:mainnet` | 9 |
| Test networks: Ethereum Sepolia, Base Sepolia, Arbitrum Sepolia | `nt:evm:ci:11155111`, `nt:evm:ci:84532`, `nt:evm:ci:421614` | 18 |
| Test networks: Optimism Sepolia, BSC Testnet | `nt:evm:ci:11155420`, `nt:evm:ci:97` | 18 |
| Test networks: Bitcoin Testnet4, Solana Devnet, Sui Testnet | `nt:bitcoin:ci:bitcoin_testnet`, `nt:solana:ci:devnet`, `nt:sui:ci:testnet` | 8, 9, 9 |
