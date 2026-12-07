# AISkillhub Plugin Marketplace

Public GitHub marketplace for AISkillhub MCP plugins.

This repository is **not** the OpenAI Plugins Directory or Anthropic's official marketplace. It is a public/self-hosted marketplace for installing AISkillhub plugins in Claude Code and OpenAI/Codex.

## Plugins

| Plugin | Version | Targets | Capability |
|---|---|---|---|
| `gpt-image-2-image` | `0.4.0` | Claude Code / OpenAI Codex | GPT Image 2 文生图 |

The plugin is a thin MCP package. Actual execution stays on the AISkillhub gateway:

- MCP endpoint: `https://skillbuddy.zhaopintong.com/mcp`
- Auth: OAuth 2.1 + PKCE (DCR), login with your AISkillhub portal account
- No API Key, OAuth token, client secret, or upstream credential is stored in this repository

## Claude Code

```bash
claude plugin marketplace add aiworkskill2026-sketch/aiskillhub-plugins
claude plugin install gpt-image-2-image@aiskillhub
```

Verify:

```bash
claude plugin list
claude plugin details gpt-image-2-image
```

Update:

```bash
claude plugin marketplace update aiskillhub
claude plugin update gpt-image-2-image@aiskillhub
```

The plugin directory is `plugins/gpt-image-2-image-claude-code/`; its `.claude-plugin/plugin.json` and `.mcp.json` define the package.

## OpenAI / Codex

```bash
codex plugin marketplace add aiworkskill2026-sketch/aiskillhub-plugins
codex plugin add gpt-image-2-image@aiskillhub
```

Verify:

```bash
codex plugin list
```

Update:

```bash
codex plugin marketplace upgrade aiskillhub
```

The plugin directory is `plugins/gpt-image-2-image-openai/`; its root `plugin.json` and `mcp.json` define the portable package.

## First use

On first MCP connection the host opens an OAuth flow:

1. Log in to the AISkillhub portal.
2. Approve the `mcp:tools` scope.
3. Return to Claude Code/Codex and use the `plugin_gpt-image-2-image` tool.

A real GPT Image 2 call consumes paid upstream capacity (about ¥0.20 per image at the current production price). Do not retry on timeout; use `plugin_get_run` with the returned `run_id`.

## Versioning and checksums

- Plugin version: `0.4.0`
- Claude Code archive sha256: `1bcddf542a8a828104e1f45fde991af839a8ff9c1396ebc2babb35bc23791621`
- OpenAI archive sha256: `ddc7840ab70884b6de0b2fe71420e413b5599a63c4975d29992b060a97796991`
- Each plugin directory contains `CHECKSUMS.sha256` for its payload files. The OpenAI manifest references it; the Claude Code manifest omits the vendor metadata block for compatibility with Claude Code 2.1.126.

Verify locally:

```bash
cd plugins/gpt-image-2-image-claude-code
sha256sum -c CHECKSUMS.sha256
```

## Publishing a new plugin version

1. Export the new Claude Code and OpenAI packages from the AISkillhub admin UI.
2. Replace the matching `plugins/gpt-image-2-image-*` directory contents.
3. Update `plugin.json`/`.claude-plugin/plugin.json` version and the `plugins` table above.
4. Verify:
   ```bash
   claude plugin validate .
   sha256sum -c plugins/gpt-image-2-image-claude-code/CHECKSUMS.sha256
   sha256sum -c plugins/gpt-image-2-image-openai/CHECKSUMS.sha256
   ```
5. Commit and push. Users get the update through `marketplace update` + `plugin update`.
6. Do not put ZIPs, `.env`, database files, API keys, or tokens in this repository.

## Repository layout

```text
.
├── .claude-plugin/marketplace.json
├── .agents/plugins/marketplace.json
├── plugins/gpt-image-2-image-claude-code/
└── plugins/gpt-image-2-image-openai/
```

The two marketplace files intentionally point at separate plugin directories so each payload keeps its own valid `CHECKSUMS.sha256` and target-specific README.

The Claude Code manifest intentionally omits the top-level `metadata` object because Claude Code 2.1.126 rejects it as an unrecognized key. The plugin version remains in the required top-level `version` field; payload checksums are unchanged because the manifest is not part of `CHECKSUMS.sha256`.
