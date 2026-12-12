---
name: wechat-channels-video-search
description: 微信视频号视频搜索 — 按关键词搜索微信视频号视频，支持时长、排序与发布时间筛选。
---

# 微信视频号视频搜索

AISkillhub MCP server 暴露本插件的 operations。不同宿主可能给 MCP 工具加 `mcp__...` 前缀，以宿主实际发现的工具名为准。

## 可用操作

按用户任务选择对应工具；不要用搜索工具代替其它操作。

- **搜索视频** (`search-videos`)：`plugin_wechat-channels-video-search`；参数：keyword（必填）、duration（可选）、sort（可选）、publish_time（可选）
- **账号主页** (`user-profile`)：`plugin_wechat-channels-video-search-user-profile`；参数：username（必填）
- **账号作品** (`user-videos`)：`plugin_wechat-channels-video-search-user-videos`；参数：username（必填）
- **作品详情** (`video-detail`)：`plugin_wechat-channels-video-search-video-detail`；参数：object_id（可选）、export_id（可选）、object_nonce_id（可选）
- **作品评论** (`video-comments`)：`plugin_wechat-channels-video-search-video-comments`；参数：object_id（必填）
- **作品分享链接** (`video-share-url`)：`plugin_wechat-channels-video-search-video-share-url`；参数：object_id（必填）
- **视频号 ID 解析** (`channel-id-to-username`)：`plugin_wechat-channels-video-search-channel-id-to-username`；参数：channel_id（必填）
- **账号信息** (`channel-info`)：`plugin_wechat-channels-video-search-channel-info`；参数：username（必填）
- **合集内视频** (`collection-videos`)：`plugin_wechat-channels-video-search-collection-videos`；参数：topic_id（必填）
- **号内搜索** (`search-channel-videos`)：`plugin_wechat-channels-video-search-search-channel-videos`；参数：username（必填）、keyword（必填）
- **账号合集列表** (`user-collections`)：`plugin_wechat-channels-video-search-user-collections`；参数：username（必填）
- **直播回放列表** (`live-history`)：`plugin_wechat-channels-video-search-live-history`；参数：username（必填）

## 使用步骤

1. 先向用户确认输入；缺字段时不要猜。
2. 选择上方对应的 operation 工具（没有 operations 时使用 `plugin_wechat-channels-video-search`），参数按该工具的参数 Schema 传。
3. 如果工具返回 `status: running`：
   - **不要重新调用生成工具**，否则会创建新任务并重复扣费；
   - 记录返回的 `run_id`，用 `plugin_get_run` 每隔 3-5 秒查询同一个 `run_id`；
   - 最多等待约 3 分钟；成功后再处理 `output`。
4. 成功时把 `output` 整理给用户；失败时说明错误，不要伪造结果。

## 图片/文件产物

当工具返回 `output.images`、`output.video_url` 或其他文件 URL 时：

1. 先问用户保存目录；用户未指定时，默认保存到 `~/Downloads/aiskillhub/`（Windows 用 `%USERPROFILE%/Downloads/aiskillhub/`）。
2. 用宿主可用的 shell/文件工具下载，例如：
   `curl -L --fail --max-time 120 -o "<保存目录>/<安全文件名>.png" "<URL>"`
3. 文件名用 URL 最后一段或时间戳，避免覆盖；多张图按顺序命名。
4. 下载后检查文件存在且大小大于 0，回复**本地绝对路径 + 原 URL**；不要只给链接。
5. 下载失败或没有写权限时，明确说明原因并回退给 URL，不要伪造本地文件。
6. 不要删除用户文件，不要把文件写到项目源码目录之外，除非用户明确指定。

## 边界

- 不要在对话、文件或日志中写入 AISkillhub 凭证。
- 不要展示上游供应商、路由、内部端点和成本。
- 涉及付费调用时，先让用户确认再执行。
