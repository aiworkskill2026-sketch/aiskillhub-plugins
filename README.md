# AISkillhub Plugin Marketplace

Public GitHub marketplace for AISkillhub MCP plugins.

This repository is **not** the OpenAI Plugins Directory or Anthropic's official marketplace. It is a public/self-hosted marketplace for installing AISkillhub plugins in Claude Code and OpenAI/Codex.

## Plugins

| Plugin | Version | Targets | Capability |
|---|---|---|---|
| `gpt-image-2-image` | `0.4.1` | Claude Code / OpenAI Codex | GPT Image 2 文生图 |
| `wechat-channels-video-search` | `0.9.0` | Claude Code / OpenAI Codex | 微信视频号 12 个 operation：搜索、账号、作品、评论、合集、直播回放等 |

Each plugin is a thin MCP package. Actual execution stays on the AISkillhub gateway:

- MCP endpoint: `https://skillbuddy.zhaopintong.com/mcp`
- Auth: OAuth 2.1 + PKCE (DCR), login with your AISkillhub portal account
- No API Key, OAuth token, client secret, or upstream credential is stored in this repository

## Claude Code

```bash
claude plugin marketplace add aiworkskill2026-sketch/aiskillhub-plugins
claude plugin install gpt-image-2-image@aiskillhub
```

微信视频号：

```bash
claude plugin install wechat-channels-video-search@aiskillhub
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

微信视频号：

```bash
codex plugin add wechat-channels-video-search@aiskillhub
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

A real call consumes paid upstream capacity: GPT Image 2 is about ¥0.20/image; WeChat Channels video search is ¥0.40/call (max 10 results). Do not retry on timeout; for async image tasks use `plugin_get_run` with the returned `run_id`.

## Versioning and checksums

- `gpt-image-2-image`: `0.4.1`
  - Claude Code: `ad412300f978d501de0c0850354211ebb8456abd6b4abad43be2e324160a0785`
  - OpenAI: `b82b45d754abc0d156e66d3bbbe7ebde30fe2c933f2cd16247db817536a5060d`
- `wechat-channels-video-search`: `0.9.0`
  - Claude Code: `8982b7d66ae4e3784d7c695e4d347bce7ce9438e3d088c2dfe3c23ced32cbe0e`
  - OpenAI: `28e0389a70014c2e7496377f405f43bd335a68fa7bf36bde906e880ea0841db5`
- Each plugin directory contains `CHECKSUMS.sha256` for its payload files. The OpenAI manifest references it; the Claude Code manifest omits the vendor metadata block for compatibility with Claude Code 2.1.126.

Verify locally:

```bash
cd plugins/gpt-image-2-image-claude-code
sha256sum -c CHECKSUMS.sha256
```

## 微信视频号覆盖（0.9.0）

已覆盖 12 个 operation：

- 视频搜索、账号主页、账号作品
- 作品详情、作品评论、分享链接
- 视频号 ID 解析、账号信息
- 合集内视频、号内搜索、账号合集列表
- 直播回放列表

**明确不覆盖**：直播间详情。当前没有同契约备源，不提供单源假稳定能力。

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
├── plugins/gpt-image-2-image-openai/
├── plugins/wechat-channels-video-search-claude-code/
└── plugins/wechat-channels-video-search-openai/
```

The two marketplace files intentionally point at separate plugin directories so each payload keeps its own valid `CHECKSUMS.sha256` and target-specific README.

The Claude Code manifest intentionally omits the top-level `metadata` object because Claude Code 2.1.126 rejects it as an unrecognized key. The plugin version remains in the required top-level `version` field; payload checksums are unchanged because the manifest is not part of `CHECKSUMS.sha256`.
