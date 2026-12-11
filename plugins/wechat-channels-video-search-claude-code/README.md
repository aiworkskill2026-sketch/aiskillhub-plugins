# 微信视频号视频搜索

本插件由 AISkillhub 生成，MCP endpoint：`https://skillbuddy.zhaopintong.com/mcp`。

- 插件版本：`0.3.0`
- 更新记录：见 `CHANGELOG.md`
- 文件校验：见 `CHECKSUMS.sha256`

## 安装

1. 用 `claude --plugin-dir <本目录>` 加载，或放入 marketplace。
2. 首次连接时按提示登录 AISkillhub 并授权。
3. 插件通过 `.mcp.json` 的 OAuth 连接 AISkillhub MCP server。

## 工具

- MCP tool：`plugin_wechat-channels-video-search`
- 异步任务查询：`plugin_get_run`

## 安全

包内不包含 API Key 或上游凭证。API Key 由宿主的安全凭证存储保存。
