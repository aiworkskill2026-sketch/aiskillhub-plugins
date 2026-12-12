# 微信视频号视频搜索

本插件由 AISkillhub 生成，MCP endpoint：`https://skillbuddy.zhaopintong.com/mcp`。

- 插件版本：`0.9.0`
- 更新记录：见 `CHANGELOG.md`
- 文件校验：见 `CHECKSUMS.sha256`

## 安装

1. 用 `claude --plugin-dir <本目录>` 加载，或放入 marketplace。
2. 首次连接时按提示登录 AISkillhub 并授权。
3. 插件通过 `.mcp.json` 的 OAuth 连接 AISkillhub MCP server。

## 工具

- 搜索视频：`plugin_wechat-channels-video-search`（keyword（必填）、duration（可选）、sort（可选）、publish_time（可选））
- 账号主页：`plugin_wechat-channels-video-search-user-profile`（username（必填））
- 账号作品：`plugin_wechat-channels-video-search-user-videos`（username（必填））
- 作品详情：`plugin_wechat-channels-video-search-video-detail`（object_id（可选）、export_id（可选）、object_nonce_id（可选））
- 作品评论：`plugin_wechat-channels-video-search-video-comments`（object_id（必填））
- 作品分享链接：`plugin_wechat-channels-video-search-video-share-url`（object_id（必填））
- 视频号 ID 解析：`plugin_wechat-channels-video-search-channel-id-to-username`（channel_id（必填））
- 账号信息：`plugin_wechat-channels-video-search-channel-info`（username（必填））
- 合集内视频：`plugin_wechat-channels-video-search-collection-videos`（topic_id（必填））
- 号内搜索：`plugin_wechat-channels-video-search-search-channel-videos`（username（必填）、keyword（必填））
- 账号合集列表：`plugin_wechat-channels-video-search-user-collections`（username（必填））
- 直播回放列表：`plugin_wechat-channels-video-search-live-history`（username（必填））

- 异步任务查询：`plugin_get_run`

## 安全

包内不包含 API Key 或上游凭证。API Key 由宿主的安全凭证存储保存。
