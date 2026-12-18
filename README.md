# AirNox Wallet agent skills

Agent skills for [AirNox Wallet](https://airnox.app), a non-custodial multi-chain wallet. A skill is a folder of
instructions in the open Agent Skills format (a `SKILL.md` with YAML frontmatter, plus reference files) that an AI
agent loads when a task calls for it.

| Skill | What it does |
|---|---|
| [`airnox-wallet`](plugins/airnox-wallet/skills/airnox-wallet/SKILL.md) | Uses the desktop wallet's local MCP server: reads what the person made available, requests transactions the wallet decides on, follows their states and reports refusals as the wallet gives them |

The skill holds instructions only: no scripts, no executables, nothing that runs on install. It never asks for a
seed, key or mnemonic, and it treats the wallet's own window or the person's paired device as the only approval.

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

Other agents that read the Agent Skills format can use the skill directory,
`plugins/airnox-wallet/skills/airnox-wallet/`, as it is.

The skill needs AirNox Wallet's desktop app running, with MCP switched on in its settings and your MCP client added
there. The skill's `references/connect.md` says how.

## Verify the files

`SHA256SUMS` lists the SHA-256 of every file of the skill, with paths from the repository root. From a clone:

```bash
sha256sum -c SHA256SUMS
```

Every line must end in `OK`. Read the files before you install them: a skill directs what an agent does.

## Layout

```
.claude-plugin/marketplace.json                   the marketplace "airnox"
plugins/airnox-wallet/.claude-plugin/plugin.json  the plugin "airnox-wallet"
plugins/airnox-wallet/.claude-plugin/icon.png     the plugin's icon: the AirNox logo
plugins/airnox-wallet/skills/airnox-wallet/       the skill: SKILL.md and references/
SHA256SUMS                                        checksums of the skill's files
```

## Security

Report a vulnerability as [SECURITY.md](SECURITY.md) says, never in a public issue.

## Licence

Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE). The AirNox name and logo are not licensed under it:
the logo is here only as the plugin's icon.
