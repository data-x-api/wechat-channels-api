# 视频号数据接口（WeChat Channels API）：账号搜索、作品、评论、互动数据、直播回放

**视频号数据 API · 视频号账号搜索 · 视频号作品列表 · 视频号评论采集 · 视频号点赞和转发数 · 视频号直播回放**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-wechat-channels-api) 的视频号接口说明和能直接跑的脚本：17 个接口，一把 Key，按次付费，$0.015 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-wechat-channels-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-wechat-channels-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 最常用的接口

DataXAPI 的客户近 30 天里调用最多的几个，从多到少：

| 接口 | 拿到什么 | 价格 |
|---|---|---|
| [微信搜一搜视频号视频搜索](https://dataxapi.com/zh/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | 按搜索词在微信搜一搜里取一页视频号视频，可按相关、最新或最热排、按发布时间筛：文案、发布账号的名称和头像、发布时间、点赞和收藏数、时长、封面。搜一搜不给账号编号，作品编号是 export/ 开头的加密编号：传给 wechat_channels.videos.get 的 export_id 可换出数字编号、视频文件地址和解密密钥，会过期，要尽快用。 | $0.02 一次 |
| [微信视频号作品详情](https://dataxapi.com/zh/apis/wechat_channels/videos/get/?ref=gh-wechat-channels-api) | 按作品编号、搜索结果的 export/ 编号或分享链接取一条视频号作品：文案、作者、发布时间、点赞、评论、转发、收藏数，以及视频文件地址和解密密钥。 | $0.02 一次 |
| [微信视频号用户作品](https://dataxapi.com/zh/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取一页它发布的视频，从新到旧：文案、发布时间、点赞、评论、转发、收藏数、视频时长。 | $0.02 一次 |
| [微信视频号账号搜索](https://dataxapi.com/zh/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | 按名称找视频号账号：名称要一字不差，同名的都返回。给账号编号、名称、简介、头像、是否认证和认证信息；账号编号可以传给视频号的资料、作品列表、直播回放等接口。 | $0.06 一次 |
| [微信视频号作品评论](https://dataxapi.com/zh/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | 按作品编号取一页视频号作品的一级评论：正文、评论者、点赞数、发布时间、IP 属地。 | $0.02 一次 |
| [微信视频号作品分享链接](https://dataxapi.com/zh/apis/wechat_channels/videos/share_link/get/?ref=gh-wechat-channels-api) | 按作品编号生成一条能在微信里打开的分享链接（weixin.qq.com/sph/ 开头）。同一作品每次生成的链接不同，旧链接仍然指向这个作品；链接不能用编号拼出来。 | $0.02 一次 |
| [微信视频号账号资料](https://dataxapi.com/zh/apis/wechat_channels/users/get/?ref=gh-wechat-channels-api) | 按视频号账号编号取资料：名称、简介、头像、IP 属地、作品数。 | $0.02 一次 |

## 全部 17 个接口

### 视频

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微信搜一搜视频号视频搜索](https://dataxapi.com/zh/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | 按搜索词在微信搜一搜里取一页视频号视频，可按相关、最新或最热排、按发布时间筛：文案、发布账号的名称和头像、发布时间、点赞和收藏数、时长、封面。搜一搜不给账号编号，作品编号是 export/ 开头的加密编号：传给 wechat_channels.videos.get 的 export_id 可换出数字编号、视频文件地址和解密密钥，会过期，要尽快用。 | $0.02 一次 | `wechat_channels.videos.search` |
| [微信视频号作品详情](https://dataxapi.com/zh/apis/wechat_channels/videos/get/?ref=gh-wechat-channels-api) | 按作品编号、搜索结果的 export/ 编号或分享链接取一条视频号作品：文案、作者、发布时间、点赞、评论、转发、收藏数，以及视频文件地址和解密密钥。 | $0.02 一次 | `wechat_channels.videos.get` |
| [微信视频号作品评论](https://dataxapi.com/zh/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | 按作品编号取一页视频号作品的一级评论：正文、评论者、点赞数、发布时间、IP 属地。 | $0.02 一次 | `wechat_channels.videos.comments.list` |
| [微信视频号作品分享链接](https://dataxapi.com/zh/apis/wechat_channels/videos/share_link/get/?ref=gh-wechat-channels-api) | 按作品编号生成一条能在微信里打开的分享链接（weixin.qq.com/sph/ 开头）。同一作品每次生成的链接不同，旧链接仍然指向这个作品；链接不能用编号拼出来。 | $0.02 一次 | `wechat_channels.videos.share_link.get` |
| [微信视频号作品互动数据](https://dataxapi.com/zh/apis/wechat_channels/videos/metrics/?ref=gh-wechat-channels-api) | 按作品编号取视频号作品最近的数字：点赞、评论、转发、收藏，带作品文案和发布账号。数字不是调用这一刻的，可能是几个小时前的，返回里写明是什么时候取的。比取整个作品详情便宜。 | $0.015 一次 | `wechat_channels.videos.metrics` |
| [视频号视频下载（文件地址和解密）](https://dataxapi.com/zh/apis/wechat_channels/videos/media/get/?ref=gh-wechat-channels-api) | 给一条视频号作品的编号、分享链接或搜索结果的 export/ 编号，返回视频文件地址（带宽高、大小、时长）、封面，以及解密方法和密钥：视频号的文件只有开头 131072 字节加了密，按 decrypt 给的方法解开就是能播放的 MP4。地址和密钥要用同一次返回的那一对，不用带请求头；地址失效了再调一次即可。 | $0.02 一次 | `wechat_channels.videos.media.get` |
| [视频号视频转文字（逐字稿）](https://dataxapi.com/zh/apis/wechat_channels/videos/transcript/get/?ref=gh-wechat-channels-api) | 给一条视频号作品的分享链接、编号或搜索结果的 export/ 编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同文案、作者和时长；可以区分说话人。视频号文件的解密由我们完成，不用自己处理。每次收费，识别语音的另按视频分钟数收，没人说话不收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.02 一次，另按视频每分钟 $0.0038 | `wechat_channels.videos.transcript.get` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微信视频号用户作品](https://dataxapi.com/zh/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取一页它发布的视频，从新到旧：文案、发布时间、点赞、评论、转发、收藏数、视频时长。 | $0.02 一次 | `wechat_channels.users.videos.list` |
| [微信视频号账号搜索](https://dataxapi.com/zh/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | 按名称找视频号账号：名称要一字不差，同名的都返回。给账号编号、名称、简介、头像、是否认证和认证信息；账号编号可以传给视频号的资料、作品列表、直播回放等接口。 | $0.06 一次 | `wechat_channels.users.search` |
| [微信视频号账号资料](https://dataxapi.com/zh/apis/wechat_channels/users/get/?ref=gh-wechat-channels-api) | 按视频号账号编号取资料：名称、简介、头像、IP 属地、作品数。 | $0.02 一次 | `wechat_channels.users.get` |
| [微信视频号账号的合集](https://dataxapi.com/zh/apis/wechat_channels/users/collections/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取这个账号公开的全部合集：名称、简介、封面、视频数、最近更新时间。合集编号可以传给取合集里视频的接口。 | $0.02 一次 | `wechat_channels.users.collections.list` |
| [微信视频号直播回放](https://dataxapi.com/zh/apis/wechat_channels/users/live_replays/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取它的直播回放，从新到旧，只给第一页（实测一页最多 59 条）：标题、开播时间、时长、封面，以及回放视频的点赞、评论、转发、收藏数（是回放这条视频的数，不是直播间的观看、在线或点赞人数）。 | $0.02 一次 | `wechat_channels.users.live_replays.list` |

### collections

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微信视频号合集里的视频](https://dataxapi.com/zh/apis/wechat_channels/collections/videos/list/?ref=gh-wechat-channels-api) | 按合集编号取一页视频号合集里的视频，按合集自己的顺序（从最早的开始），每页 20 条：文案、作者、发布时间、点赞、评论、转发、收藏数。 | $0.02 一次 | `wechat_channels.collections.videos.list` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微信视频号评论回复](https://dataxapi.com/zh/apis/wechat_channels/comments/replies/list/?ref=gh-wechat-channels-api) | 按评论编号和作品编号取一页视频号评论下面的回复（二级评论）：正文、回复者、点赞数、发布时间、IP 属地、回复的是哪一条。一页约 10 条，可翻页。 | $0.015 一次 | `wechat_channels.comments.replies.list` |

### 备用版：原接口取不到时改调

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微信视频号账号资料（备用版）](https://dataxapi.com/zh/apis/wechat_channels/backup/users/get/?ref=gh-wechat-channels-api) | wechat_channels.users.get 的备用版：参数和返回相同，另一来源，单独计价。不给作品数。 | $0.03 一次 | `wechat_channels.backup.users.get` |
| [微信视频号用户作品（备用版）](https://dataxapi.com/zh/apis/wechat_channels/backup/users/videos/list/?ref=gh-wechat-channels-api) | wechat_channels.users.videos.list 的备用版：参数和返回相同，另一来源，单独计价。 | $0.06 一次 | `wechat_channels.backup.users.videos.list` |
| [微信搜一搜视频号视频搜索（备用版）](https://dataxapi.com/zh/apis/wechat_channels/backup/videos/search/?ref=gh-wechat-channels-api) | wechat_channels.videos.search 的备用版：参数和返回相同，另一来源，单独计价。不带收藏数。 | $0.1 一次 | `wechat_channels.backup.videos.search` |

## 真实返回长什么样

**微信视频号账号搜索**（`wechat_channels.users.search`，参数 `{"query":"央视新闻"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "name": "…",
        "bio": "…",
        "avatar_url": "https://example.com/…",
        "verified": false
      }
    ]
  },
  "page": {
    "next_cursor": null,
    "cursor_expires_at": null,
    "has_more": false,
    "returned": 2
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-wechat-channels-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/wechat_channels/users/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=央视新闻'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 央视新闻` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯视频号账号、关键词和作品，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [data-x-api/bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把视频号视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表

## 接进 AI（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The WeChat Channels (视频号) API from DataXAPI finds accounts and videos by keyword and reads an account's videos, video details, comments, stats, transcripts and live replays as JSON. There are 17 endpoints from $0.015 a call, and you need no WeChat account or QR login. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-wechat-channels-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-wechat-channels-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-wechat-channels-api)

### All 17 endpoints

#### Videos

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [WeChat Channels video search](https://dataxapi.com/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | Get a page of WeChat Channels videos for search terms through WeChat Search, by relevance, newest or hottest, filtered by time posted: description, the account's name and avatar, time published, likes and saves, length, cover. WeChat Search gives no account ID, and a video's ID is an encrypted one starting with export/: given as export_id to wechat_channels.videos.get it yields the numeric ID, the video file's address and the key that decrypts it; it expires, so use it soon. | $0.02 a call | `wechat_channels.videos.search` |
| [WeChat Channels video detail](https://dataxapi.com/apis/wechat_channels/videos/get/?ref=gh-wechat-channels-api) | Get one WeChat Channels video by its ID, a search result's export/ ID or its share link: description, author, time published, likes, comments, forwards, saves, and the video file's address with the key that decrypts it. | $0.02 a call | `wechat_channels.videos.get` |
| [WeChat Channels video comments](https://dataxapi.com/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | Get a page of top-level comments on a WeChat Channels video by its ID: text, commenter, likes, time posted, IP location. | $0.02 a call | `wechat_channels.videos.comments.list` |
| [WeChat Channels video share link](https://dataxapi.com/apis/wechat_channels/videos/share_link/get/?ref=gh-wechat-channels-api) | Make a link that opens a WeChat Channels video in WeChat, by the video's ID (it starts with weixin.qq.com/sph/). Each call makes a different link for the same video, and an older one still leads to it; a link cannot be built from the ID. | $0.02 a call | `wechat_channels.videos.share_link.get` |
| [WeChat Channels video stats](https://dataxapi.com/apis/wechat_channels/videos/metrics/?ref=gh-wechat-channels-api) | Get the latest counts of a WeChat Channels video by its ID: likes, comments, shares, saves, with its description and account. They are not read at the moment of the call and may be a few hours old; the answer says when they were taken. Cheaper than the whole video. | $0.015 a call | `wechat_channels.videos.metrics` |
| [WeChat Channels video download](https://dataxapi.com/apis/wechat_channels/videos/media/get/?ref=gh-wechat-channels-api) | Give a WeChat Channels video by its ID, share link or a search result's export/ ID and get the video file's address (with width, height, size and length), the cover, and the method and key that decrypt it: only the first 131072 bytes of a Channels file are encrypted, and once decrypted as decrypt says, it is a playable MP4. Use the address and key of one answer together; no headers are needed. Once the address stops working, another call gives a new pair. | $0.02 a call | `wechat_channels.videos.media.get` |
| [WeChat Channels video transcript](https://dataxapi.com/apis/wechat_channels/videos/transcript/get/?ref=gh-wechat-channels-api) | Give a WeChat Channels video's share link, ID or a search result's export/ ID and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the caption, author and length; speakers can be told apart. The Channels file is decrypted for you. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.02 a call, plus $0.0038 a minute of video | `wechat_channels.videos.transcript.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [WeChat Channels account videos](https://dataxapi.com/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | Get a page of the videos a WeChat Channels account published, newest first, by the account's ID: description, time published, likes, comments, forwards, saves, length. | $0.02 a call | `wechat_channels.users.videos.list` |
| [WeChat Channels account search](https://dataxapi.com/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | Find WeChat Channels accounts by name: the name has to match exactly, and every account of that name is returned, with its ID, name, signature, avatar, whether it is verified and what the verification says. The ID can be passed to the Channels profile, video list, live replay and other endpoints. | $0.06 a call | `wechat_channels.users.search` |
| [WeChat Channels account profile](https://dataxapi.com/apis/wechat_channels/users/get/?ref=gh-wechat-channels-api) | Get a WeChat Channels account by its ID: name, signature, avatar, IP location, number of videos. | $0.02 a call | `wechat_channels.users.get` |
| [WeChat Channels account collections](https://dataxapi.com/apis/wechat_channels/users/collections/list/?ref=gh-wechat-channels-api) | Get every public collection of a WeChat Channels account by the account's ID: name, description, cover, number of videos, when it was last updated. A collection's ID is what the endpoint that lists its videos takes. | $0.02 a call | `wechat_channels.users.collections.list` |
| [WeChat Channels live replays](https://dataxapi.com/apis/wechat_channels/users/live_replays/list/?ref=gh-wechat-channels-api) | Get the replays of a WeChat Channels account's live streams by the account's ID, newest first, the first page only (up to 59 seen on one): title, time, length, cover, and the replay video's likes, comments, forwards and saves (the counts of the replay as a video, not the stream's viewers or the likes in its room). | $0.02 a call | `wechat_channels.users.live_replays.list` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [WeChat Channels comment replies](https://dataxapi.com/apis/wechat_channels/comments/replies/list/?ref=gh-wechat-channels-api) | Get a page of the replies under a comment on a WeChat Channels video, by the comment's and the video's IDs: text, replier, likes, time posted, IP location, which reply each answers. About 10 a page, with further pages. | $0.015 a call | `wechat_channels.comments.replies.list` |

#### Collections

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [WeChat Channels collection videos](https://dataxapi.com/apis/wechat_channels/collections/videos/list/?ref=gh-wechat-channels-api) | Get a page of the videos in a WeChat Channels collection by the collection's ID, in the collection's own order (oldest first), 20 a page: description, author, time published, likes, comments, forwards, saves. | $0.02 a call | `wechat_channels.collections.videos.list` |

#### Backup versions of the endpoints above

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [WeChat Channels account profile (backup)](https://dataxapi.com/apis/wechat_channels/backup/users/get/?ref=gh-wechat-channels-api) | The backup of wechat_channels.users.get: the same parameters and result, priced on its own. No number of videos. | $0.03 a call | `wechat_channels.backup.users.get` |
| [WeChat Channels account videos (backup)](https://dataxapi.com/apis/wechat_channels/backup/users/videos/list/?ref=gh-wechat-channels-api) | The backup of wechat_channels.users.videos.list: the same parameters and result, priced on its own. | $0.06 a call | `wechat_channels.backup.users.videos.list` |
| [WeChat Channels video search (backup)](https://dataxapi.com/apis/wechat_channels/backup/videos/search/?ref=gh-wechat-channels-api) | The backup of wechat_channels.videos.search: the same parameters and result, priced on its own. No saves. | $0.1 a call | `wechat_channels.backup.videos.search` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-wechat-channels-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/wechat_channels/users/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=央视新闻'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.wechat_channels.users.search(query="央视新闻")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch accounts, keywords and videos on WeChat Channels every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "Find the WeChat Channels account 央视新闻 and list its latest videos with likes and comments." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a WeChat account or a QR login?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 30b184ddb847bd12、价格版本 150；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-wechat-channels-api) 为准。</sub>
