# Changelog

## wechat-channels-video-search 0.9.0

- Add live-history operation (TikHub + Apify clover channelLives backup).
- Package SKILL/README now list twelve operations.
- Refresh both packages and CHECKSUMS.

## wechat-channels-video-search 0.8.0

- Add user-collections operation (TikHub + Apify profile-derived backup).
- Package SKILL/README now list eleven operations.
- Refresh both packages and CHECKSUMS.

## wechat-channels-video-search 0.7.0

- Complete Batch A: channel-id-to-username, channel-info,
  collection-videos, search-channel-videos.
- Package SKILL/README now list ten operations.
- Refresh both packages and CHECKSUMS.

## wechat-channels-video-search 0.6.0

- Add video-detail, video-comments, video-share-url operations.
- Package SKILL/README now list six operations.
- Refresh both packages and CHECKSUMS.

## wechat-channels-video-search 0.5.0

- Package SKILL/README now list three operations:
  - search-videos
  - user-profile
  - user-videos
- Refresh both packages and CHECKSUMS.

## gpt-image-2-image 0.4.1

- Remove the top-level `metadata` object from the Claude Code manifest for compatibility with Claude Code 2.1.126 (`Unrecognized key: "metadata"`).
- OpenAI manifest keeps `extensions.com.aiskillhub`; both payloads keep `CHECKSUMS.sha256`.

## gpt-image-2-image 0.4.0

- Add the public GitHub marketplace layout for Claude Code and OpenAI/Codex.
- Publish `gpt-image-2-image` 0.4.0 with:
  - MCP `plugin_gpt-image-2-image` + `plugin_get_run`
  - OAuth 2.1/DCR
  - asynchronous task polling guidance
  - local image download guidance
  - `CHECKSUMS.sha256`

## wechat-channels-video-search 0.4.0

- Add TikHub primary + Apify Zen `videoSearch` backup route.
- Cap results at 10 (`maxItems=10`, `limit=10`).
- Price ¥0.40/call.
- Refresh Claude/OpenAI packages and CHECKSUMS.

## wechat-channels-video-search 0.3.0

- Add `wechat-channels-video-search` 0.3.0: WeChat Channels video search
  (keyword / duration / sort / publish time), ¥0.10/call.
- Claude and OpenAI packages keep `CHECKSUMS.sha256`; Claude manifest stays on
  the standard top-level field set.
