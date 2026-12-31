# 视频号数据 API · 视频号数据采集接口（WeChat Channels API）：账号、作品、评论、点赞转发、直播回放

简体中文 | [English](README.en.md)

用代码或 AI 取微信视频号的公开数据：按名字找账号，取账号全部作品，查作品的点赞、转发、收藏和评论，导出评论，列出直播回放，把视频转成文字。17 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-wechat-channels-api) Key 都能调，按次付费，$0.015 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 6 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-wechat-channels-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-wechat-channels-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按名字或关键词找视频号 | [`wechat_channels.users.search`](https://dataxapi.com/zh/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | $0.06 一次 |  |
| 取一个视频号的全部作品 | [`wechat_channels.users.videos.list`](https://dataxapi.com/zh/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/wechat-channels-user-videos.md) |
| 按关键词搜视频号作品 | [`wechat_channels.videos.search`](https://dataxapi.com/zh/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/wechat-channels-api-python.md) |
| 查一条作品的点赞、转发、收藏、评论数 | [`wechat_channels.videos.metrics`](https://dataxapi.com/zh/apis/wechat_channels/videos/metrics/?ref=gh-wechat-channels-api) | $0.015 一次 |  |
| 导出一条作品的评论 | [`wechat_channels.videos.comments.list`](https://dataxapi.com/zh/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/wechat-channels-video-comments.md) |
| 看一个号开过哪些直播 | [`wechat_channels.users.live_replays.list`](https://dataxapi.com/zh/apis/wechat_channels/users/live_replays/list/?ref=gh-wechat-channels-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/wechat-channels-live-replays.md) |
| 视频号视频转文字 | [`wechat_channels.videos.transcript.get`](https://dataxapi.com/zh/apis/wechat_channels/videos/transcript/get/?ref=gh-wechat-channels-api) | $0.02 一次，另按视频每分钟 $0.0038 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/video-to-text-xiaohongshu-bilibili-douyin.md) |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-wechat-channels-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 找到视频号“央视新闻”，列出最近一页作品的点赞和转发，说说哪类内容转得最多

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [视频号评论导出](https://dataxapi.com/zh/tools/wechat-channels-comment-export/?ref=gh-wechat-channels-api)：前 30 条
- [视频号作品导出](https://dataxapi.com/zh/tools/wechat-channels-creator-videos-export/?ref=gh-wechat-channels-api)：最新 15 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-wechat-channels-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-wechat-channels-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# 微信视频号账号搜索：$0.06 一次
curl -G "https://api.dataxapi.com/v1/wechat_channels/users/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=央视新闻'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.wechat_channels.users.search(query="央视新闻")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 央视新闻` |

## 真实返回长什么样

2026-12-25 真跑的一次微信视频号用户作品（`wechat_channels.users.videos.list`，`id=v2_060000231003b20faec8c7e78d10cad5c60ce835b07750c30d46f2375d2e2b76d9fd609427c4@finder`），返回 15 条，花了 $0.02。其中几条：

| 内容 | 发布 | 点赞 | 评论 | 收藏 | 分享 |
|---|---|---:|---:|---:|---:|
| 12月25日，星期五。旧年将合，新岁在望。一周后即将迎来崭新的2027，… | 2026-12-24 | 1115 | 118 | 1394 | 14,734 |
| “我记得她在哪里下车，会多留意一下。”公交车里的暖心一幕❤️ | 2026-12-24 | 10,302 | 167 | 17,602 | 1548 |
| 2027年去哪追火箭？这份攻略先收好～神舟飞天、“天舟”送货、“梦舟”首… | 2026-12-24 | 916 | 35 | 1347 | 573 |
| 当前中国经济向新向优向好发展，正在为世界提供越来越多投资机遇、市场机遇、… | 2026-12-24 | 592 | 36 | 679 | 2923 |
| 从囤年货储鲜，到一桌团圆美食，再到一身洁净衣裳……一起打卡海尔智家大白电… | 2026-12-24 | 1179 | 55 | 1254 | 1655 |

每条带的字段：`id`、`type`、`text`、`published_at`、`author.id`、`author.name`、`metrics.likes`、`metrics.comments`、`metrics.shares`、`metrics.favorites`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 17 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 视频 | [微信搜一搜视频号视频搜索](https://dataxapi.com/zh/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | 按搜索词在微信搜一搜里取一页视频号视频，可按相关、最新或最热排、按发布时间筛：文案、发布账号的名称和头像、发布时间、点赞和收藏数、时长、封面。搜一搜不给账号编号，作品编号是 export/ 开头的加密编号：传给 wechat_channels.videos.get 的 export_id 可换出数字编号、视频文件地址和解密密钥，会过期，要尽快用。 | $0.02 一次 | `wechat_channels.videos.search` |
| 视频 | [微信视频号作品详情](https://dataxapi.com/zh/apis/wechat_channels/videos/get/?ref=gh-wechat-channels-api) | 按作品编号、搜索结果的 export/ 编号或分享链接取一条视频号作品：文案、作者、发布时间、点赞、评论、转发、收藏数，以及视频文件地址和解密密钥。 | $0.02 一次 | `wechat_channels.videos.get` |
| 视频 | [微信视频号作品评论](https://dataxapi.com/zh/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | 按作品编号取一页视频号作品的一级评论：正文、评论者、点赞数、发布时间、IP 属地。 | $0.02 一次 | `wechat_channels.videos.comments.list` |
| 视频 | [微信视频号作品分享链接](https://dataxapi.com/zh/apis/wechat_channels/videos/share_link/get/?ref=gh-wechat-channels-api) | 按作品编号生成一条能在微信里打开的分享链接（weixin.qq.com/sph/ 开头）。同一作品每次生成的链接不同，旧链接仍然指向这个作品；链接不能用编号拼出来。 | $0.02 一次 | `wechat_channels.videos.share_link.get` |
| 视频 | [微信视频号作品互动数据](https://dataxapi.com/zh/apis/wechat_channels/videos/metrics/?ref=gh-wechat-channels-api) | 按作品编号取视频号作品最近的数字：点赞、评论、转发、收藏，带作品文案和发布账号。数字不是调用这一刻的，可能是几个小时前的，返回里写明是什么时候取的。比取整个作品详情便宜。 | $0.015 一次 | `wechat_channels.videos.metrics` |
| 视频 | [视频号视频转文字（逐字稿）](https://dataxapi.com/zh/apis/wechat_channels/videos/transcript/get/?ref=gh-wechat-channels-api) | 给一条视频号作品的分享链接、编号或搜索结果的 export/ 编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同文案、作者和时长；可以区分说话人。视频号文件的解密由我们完成，不用自己处理。每次收费，识别语音的另按视频分钟数收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.02 一次，另按视频每分钟 $0.0038 | `wechat_channels.videos.transcript.get` |
| 视频 | [视频号视频下载（文件地址和解密）](https://dataxapi.com/zh/apis/wechat_channels/videos/media/get/?ref=gh-wechat-channels-api) | 给一条视频号作品的编号、分享链接或搜索结果的 export/ 编号，返回视频文件地址（带宽高、大小、时长）、封面，以及解密方法和密钥：视频号的文件只有开头 131072 字节加了密，按 decrypt 给的方法解开就是能播放的 MP4。地址和密钥要用同一次返回的那一对，不用带请求头；地址失效了再调一次即可。 | $0.02 一次 | `wechat_channels.videos.media.get` |
| 账号 | [微信视频号用户作品](https://dataxapi.com/zh/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取一页它发布的视频，从新到旧：文案、发布时间、点赞、评论、转发、收藏数、视频时长。 | $0.02 一次 | `wechat_channels.users.videos.list` |
| 账号 | [微信视频号账号搜索](https://dataxapi.com/zh/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | 按名称找视频号账号：名称要一字不差，同名的都返回。给账号编号、名称、简介、头像、是否认证和认证信息；账号编号可以传给视频号的资料、作品列表、直播回放等接口。 | $0.06 一次 | `wechat_channels.users.search` |
| 账号 | [微信视频号账号资料](https://dataxapi.com/zh/apis/wechat_channels/users/get/?ref=gh-wechat-channels-api) | 按视频号账号编号取资料：名称、简介、头像、IP 属地、作品数。 | $0.02 一次 | `wechat_channels.users.get` |
| 账号 | [微信视频号直播回放](https://dataxapi.com/zh/apis/wechat_channels/users/live_replays/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取它的直播回放，从新到旧，只给第一页（实测一页最多 59 条）：标题、开播时间、时长、封面，以及回放视频的点赞、评论、转发、收藏数（是回放这条视频的数，不是直播间的观看、在线或点赞人数）。 | $0.02 一次 | `wechat_channels.users.live_replays.list` |
| 账号 | [微信视频号账号的合集](https://dataxapi.com/zh/apis/wechat_channels/users/collections/list/?ref=gh-wechat-channels-api) | 按视频号账号编号取这个账号公开的全部合集：名称、简介、封面、视频数、最近更新时间。合集编号可以传给取合集里视频的接口。 | $0.02 一次 | `wechat_channels.users.collections.list` |
| 合集 | [微信视频号合集里的视频](https://dataxapi.com/zh/apis/wechat_channels/collections/videos/list/?ref=gh-wechat-channels-api) | 按合集编号取一页视频号合集里的视频，按合集自己的顺序（从最早的开始），每页 20 条：文案、作者、发布时间、点赞、评论、转发、收藏数。 | $0.02 一次 | `wechat_channels.collections.videos.list` |
| 评论 | [微信视频号评论回复](https://dataxapi.com/zh/apis/wechat_channels/comments/replies/list/?ref=gh-wechat-channels-api) | 按评论编号和作品编号取一页视频号评论下面的回复（二级评论）：正文、回复者、点赞数、发布时间、IP 属地、回复的是哪一条。一页约 10 条，可翻页。 | $0.015 一次 | `wechat_channels.comments.replies.list` |
| 备用版：原接口取不到时改调 | [微信视频号账号资料（备用版）](https://dataxapi.com/zh/apis/wechat_channels/backup/users/get/?ref=gh-wechat-channels-api) | wechat_channels.users.get 的备用版：参数和返回相同，另一来源，单独计价。不给作品数。 | $0.03 一次 | `wechat_channels.backup.users.get` |
| 备用版：原接口取不到时改调 | [微信视频号用户作品（备用版）](https://dataxapi.com/zh/apis/wechat_channels/backup/users/videos/list/?ref=gh-wechat-channels-api) | wechat_channels.users.videos.list 的备用版：参数和返回相同，另一来源，单独计价。 | $0.06 一次 | `wechat_channels.backup.users.videos.list` |
| 备用版：原接口取不到时改调 | [微信搜一搜视频号视频搜索（备用版）](https://dataxapi.com/zh/apis/wechat_channels/backup/videos/search/?ref=gh-wechat-channels-api) | wechat_channels.videos.search 的备用版：参数和返回相同，另一来源，单独计价。不带收藏数。 | $0.1 一次 | `wechat_channels.backup.videos.search` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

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

接上以后直接用中文问，比如：找到视频号“央视新闻”，列出最近一页作品的点赞和转发，说说哪类内容转得最多。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### 视频号数据怎么采集？视频号助手、搜一搜、数据接口怎么选

4 种办法：自己账号的数据在视频号助手看；别人的作品在微信里手动看、在搜一搜里搜；自己做抓取要模拟微信客户端，门槛很高；要批量、定期取，就用数据接口。用 DataXAPI，一个账号的作品一页约 15 条 $0.02，一条作品的点赞、评论、转发、收藏 $0.015，不用你的微信。DataXAPI 有十几个微信视频号接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/how-to-collect-wechat-channels-data/?ref=gh-wechat-channels-api

### 视频号账号全部作品怎么导出

先找到账号编号，再一页页调 wechat_channels.users.videos.list。每页约 15 条、$0.02，300 条 $0.4，加上按名字找账号的 $0.06，共 $0.46。每条带文案、发布时间、点赞、评论、转发、收藏。不用你的微信号。DataXAPI 有十几个微信视频号接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/export-wechat-channels-account-videos/?ref=gh-wechat-channels-api

### 微信视频号评论可以导出吗

可以：10 条作品各取 3 页评论约 $0.68，约 720 条，用 wechat_channels.videos.comments.list，每页 $0.02。每条带正文、评论者昵称、点赞、时间和 IP 属地。视频号助手自己的介绍里，我们没有看到导出评论。DataXAPI 有十几个微信视频号接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/export-wechat-channels-comments/?ref=gh-wechat-channels-api

### 视频号播放量在哪看？别人的视频号作品能查到哪些数据

4 个数能取，播放量取不到：视频号前台不显示播放量，作者只能在视频号助手里看自己作品的数据；别人的作品，wechat_channels.videos.metrics 按作品编号取点赞、评论、转发、收藏，$0.015 一次，作品列表和详情还带发布时间和视频时长。DataXAPI 有十几个微信视频号接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/wechat-channels-play-count/?ref=gh-wechat-channels-api

### 视频号的 …@finder 账号编号和 export 编号是什么？

视频号账号有一个 v2_ 开头、@finder 结尾的编号，DataXAPI 的账号接口要的就是它，不是 App 里显示的 sph 开头的视频号 ID。export 编号（export/…）是微信搜一搜给视频的加密编号，过期前可用作作品详情的 export_id。DataXAPI 有十几个微信视频号接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/wechat-channels-finder-id/?ref=gh-wechat-channels-api

### 公众号关联的视频号怎么查？同一家的公众号和视频号一起盯

1 次调用：wechat_mp.accounts.get 传公众号原始编号，$0.02，完整档的 ext.channels_id 就是它关联的视频号账号编号，直接传给视频号资料和作品列表，就能把同一家的公众号文章和视频号作品放在一起看。DataXAPI 有十几个微信公众号接口，一次 $0.012 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/wechat-official-account-linked-channels/?ref=gh-wechat-channels-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯视频号账号、关键词和作品，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把视频号视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login)：不用扫码的公众号 MCP
- [wechat-article-export](https://github.com/data-x-api/wechat-article-export)：公众号历史文章批量导出成 Markdown 和 CSV
- [wechat-rss](https://github.com/data-x-api/wechat-rss)：把公众号变成 RSS 订阅
- [wechat-channels-videos-export](https://github.com/data-x-api/wechat-channels-videos-export)：给名字或一条作品链接，导出一个视频号的全部作品，可补逐字稿、存视频
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 d47997e3f68b38b0、价格版本 197；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-wechat-channels-api) 为准。</sub>
