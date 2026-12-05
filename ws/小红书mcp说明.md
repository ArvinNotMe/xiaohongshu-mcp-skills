# 小红书 MCP 说明

## 背景

小红书 MCP（xpzouying/xiaohongshu-mcp）是一套基于 Model Context Protocol 的服务，让 AI 助手直接操作小红书平台。它通过内置浏览器自动化实现搜索、点赞、收藏、评论、发布和数据查看，本项目的两条需求（定期搜集高流量帖子并收藏、模拟人点赞评论）均基于它实现。服务端以 HTTP 方式运行在 `http://localhost:18060/mcp`。

## 一、按功能划分的 API 类型与函数使用方法

### （一）账号与登录

| 函数 | 作用 | 参数 |
|---|---|---|
| `check_login_status` | 检查登录状态 | 无 |
| `get_login_qrcode` | 获取登录二维码（Base64 图片 + 超时时间） | 无 |
| `delete_cookies` | 删除 cookie，重置登录状态 | 无 |

### （二）内容发现

| 函数 | 作用 | 必填参数 | 常用可选参数 |
|---|---|---|---|
| `search_feeds` | 关键词搜索 | `keyword` | `filters.sort_by`（综合/最新/最多点赞/最多评论/最多收藏）、`filters.note_type`（不限/视频/图文）、`filters.publish_time`（不限/一天内/一周内/半年内）、`filters.search_scope`、`filters.location` |
| `list_feeds` | 首页推荐列表 | 无 | — |
| `get_feed_detail` | 帖子详情（正文、图片、作者、互动数据、评论） | `feed_id`、`xsec_token` | `load_all_comments`（默认 false 仅前 10 条评论）、`limit`、`click_more_replies`、`reply_limit`、`scroll_speed` |
| `user_profile` | 指定用户主页 | `user_id`、`xsec_token` | `tab`（note/fav/liked） |
| `get_my_profile` | 自己主页 | 无 | `tab`（note/fav/liked，默认 note） |

### （三）互动操作

| 函数 | 作用 | 必填参数 | 其他参数 |
|---|---|---|---|
| `like_feed` | 点赞/取消点赞，自动判断状态避免重复 | `feed_id`、`xsec_token` | `unlike`（true 为取消） |
| `favorite_feed` | 收藏/取消收藏，自动判断状态避免重复 | `feed_id`、`xsec_token` | `unfavorite`（true 为取消） |
| `post_comment_to_feed` | 发表评论 | `feed_id`、`xsec_token`、`content` | — |
| `reply_comment_in_feed` | 回复帖内指定评论 | `feed_id`、`xsec_token`、`content` | `comment_id` 或 `user_id`（至少给一个） |
| `like_notification` | 给「评论和@」里的评论点赞 | `comment_id` | — |
| `reply_notification` | 回复收到的评论（无需先定位帖子） | `comment_id`、`content` | — |

### （四）内容发布

| 函数 | 作用 | 必填参数 | 常用可选参数 |
|---|---|---|---|
| `publish_content` | 发布图文 | `title`、`content`、`images` | `tags`、`at_users`、`schedule_at`、`is_original`、`is_ai_generated`、`visibility`、`products` |
| `publish_with_video` | 发布视频 | `title`、`content`、`video` | `tags`、`schedule_at`、`is_ai_generated`、`visibility`、`products` |

注意：标题最多 20 个中文字或英文单词；正文最多 1000 字；话题标签用 `tags` 参数传，不要写进正文；图片至少 1 张，支持 HTTP 链接或本地绝对路径（推荐本地）；视频仅支持本地单个文件绝对路径；`schedule_at` 为 ISO8601 格式，支持 1 小时至 14 天内定时发布。

### （五）数据与通知

| 函数 | 作用 | 参数 |
|---|---|---|
| `get_creator_stats` | 创作者中心整体数据（曝光、观看、涨粉、来源） | `days`（7 或 30，默认 7） |
| `get_note_stats` | 单篇笔记详细数据（完播率、观众画像等） | `note_id` |
| `get_unread_count` | 三类通知未读数（不清除未读标记） | 无 |
| `list_notifications` | 通知列表（会清除未读标记） | `tab`（mentions/likes/connections）、`limit` |

## 二、按返回类型划分

所有返回值都包在 MCP 响应的 `result.content[].text` 字段里。`text` 有两种形态：

### （一）纯文本

`text` 直接是文字，无需解析。包括 `check_login_status`、`delete_cookies`、`like_feed`、`favorite_feed`、`post_comment_to_feed`、`reply_comment_in_feed`、`like_notification`、`reply_notification`、`publish_content`、`publish_with_video`。

实际返回示例：
```
✅ 已登录
用户名: SEEING

收藏成功 - Feed ID: 6b1178a2000000001401b81e
```
判断成败靠文本中的"成功/失败"字样。失败示例：`获取Feed详情失败: 笔记不可访问: 当前笔记暂时无法浏览`。

### （二）JSON 字符串

`text` 是一段 JSON 字符串，需要 `JSON.parse` 二次解析。包括 `search_feeds`、`get_feed_detail`、`get_my_profile`、`user_profile`、`get_unread_count`、`list_notifications`、`get_creator_stats`、`get_note_stats`。

`search_feeds` 实际返回结构：
```json
{
  "feeds": [{
    "id": "6b1122f6000000000202d64d",
    "xsecToken": "ABQDRATBUlclRkF2XZ0S3Mk...",
    "noteCard": {
      "displayTitle": "笔记标题",
      "interactInfo": { "likedCount": "16", "commentCount": "0", "collectedCount": "0", "collected": false },
      "user": {}, "cover": {}
    }
  }],
  "count": 20
}
```

`get_feed_detail` 实际返回结构：
```json
{
  "feed_id": "6b1122f6...",
  "data": {
    "note": { "noteId", "title", "desc", "type", "time", "user", "interactInfo", "imageList" },
    "comments": { "list": [], "cursor": "...", "hasMore": false }
  }
}
```

`get_my_profile` 实际返回结构：
```json
{ "userBasicInfo": { "nickname", "redId", ... }, "interactions": [{ "type", "name", "count" }], "feeds": [] }
```

`get_unread_count` 实际返回结构：
```json
{ "mentions": 0, "likes": 0, "connections": 0, "unread": 0 }
```

注意：`likedCount`、`commentCount` 等是**字符串**，需自行转数字。

### （三）关键数据流

```
search_feeds(keyword)
  → 返回 feeds[].id + feeds[].xsecToken
  → 传给 favorite_feed / like_feed / get_feed_detail
  → 返回纯文本"成功"
  → 用 get_my_profile(tab=fav) 验证结果
```

`feed_id` 是笔记的唯一 ID（永久不变，前 8 位十六进制是发布时间），`xsec_token` 是平台动态签发的临时访问凭证（会过期，需从搜索结果里现取）。两者配对才能操作一篇笔记。
