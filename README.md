# AirNox Wallet agent skills

Agent skills for [AirNox Wallet](https://airnox.app), a non-custodial multi-chain wallet. A skill is a folder of
instructions in the open Agent Skills format (a `SKILL.md` with YAML frontmatter, plus reference files) that an AI
agent loads when a task calls for it.

| Skill | What it does |
|---|---|
| [`airnox-wallet`](plugins/airnox-wallet/skills/airnox-wallet/SKILL.md) | Uses the desktop wallet's local MCP server: reads what the person made available, requests transactions the wallet decides on, follows their states and reports refusals as the wallet gives them |
| [`airnox-mcp-limits`](plugins/airnox-wallet/skills/airnox-mcp-limits/SKILL.md) | Writes a file of MCP limits from what the person says in plain words; the person imports it in the wallet, reads the list of changes and decides. Needs AirNox Wallet 0.9.4 or later |

The skills hold instructions, and `airnox-mcp-limits` JSON templates and a schema: no scripts, no executables, nothing
that runs on install. Neither asks for a seed, key or mnemonic, and neither can change the wallet's limits: only the
person does, in the wallet's window. `airnox-wallet` treats the wallet's own window or the person's paired device as the
only approval.

## Install

Claude Code, from this repository as a plugin marketplace:

```bash
claude plugin marketplace add AirNoxWallet/skills
claude plugin install airnox-wallet@airnox
```

To stay on a commit you have read, add the marketplace at that commit (a commit SHA needs Claude Code 2.1.324 or
later):

```bash
claude plugin marketplace add AirNoxWallet/skills#<full-commit-sha>
```

Other agents that read the Agent Skills format can use a skill directory under `plugins/airnox-wallet/skills/` as it is.

`airnox-wallet` needs AirNox Wallet's desktop app running, with MCP switched on in its settings and your MCP client added
there. Its `references/connect.md` says how. `airnox-mcp-limits` needs no connection to the wallet.

## Verify the files

`SHA256SUMS` lists the SHA-256 of every file of the skills, with paths from the repository root. From a clone:

```bash
sha256sum -c SHA256SUMS
```

Every line must end in `OK`. Read the files before you install them: a skill directs what an agent does.

## Layout

```
.claude-plugin/marketplace.json                   the marketplace "airnox"
plugins/airnox-wallet/.claude-plugin/plugin.json  the plugin "airnox-wallet"
plugins/airnox-wallet/.claude-plugin/icon.png     the plugin's icon: the AirNox logo
plugins/airnox-wallet/skills/airnox-wallet/       the wallet skill: SKILL.md and references/
plugins/airnox-wallet/skills/airnox-mcp-limits/   the limits skill: SKILL.md, references/ and templates/
SHA256SUMS                                        checksums of the skills' files
```

## Security

Report a vulnerability as [SECURITY.md](SECURITY.md) says, never in a public issue.

## Licence

Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE). The AirNox name and logo are not licensed under it:
the logo is here only as the plugin's icon.
