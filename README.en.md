# WeChat Channels (视频号) API: accounts, videos, comments, likes and shares, live replays, transcripts

English | [简体中文](README.md)

The WeChat Channels (视频号) API from DataXAPI finds accounts and videos by keyword and reads an account's videos, video details, comments, stats, transcripts and live replays as JSON. There are 17 endpoints from $0.015 a call, and you need no WeChat account or QR login. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-wechat-channels-api) ($0.10 of free trial credit, up to 6 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-wechat-channels-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-wechat-channels-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Find a Channels account by name | [`wechat_channels.users.search`](https://dataxapi.com/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | $0.06 a call |  |
| Every video of an account | [`wechat_channels.users.videos.list`](https://dataxapi.com/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | $0.02 a call | [Read](https://dataxapi.com/guides/wechat-channels-user-videos/) |
| Search videos by keyword | [`wechat_channels.videos.search`](https://dataxapi.com/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | $0.02 a call | [Read](https://dataxapi.com/guides/wechat-channels-api-python/) |
| Likes, shares and comments of a video | [`wechat_channels.videos.metrics`](https://dataxapi.com/apis/wechat_channels/videos/metrics/?ref=gh-wechat-channels-api) | $0.015 a call |  |
| Export the comments under a video | [`wechat_channels.videos.comments.list`](https://dataxapi.com/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | $0.02 a call | [Read](https://dataxapi.com/guides/wechat-channels-video-comments/) |
| Live replays of an account | [`wechat_channels.users.live_replays.list`](https://dataxapi.com/apis/wechat_channels/users/live_replays/list/?ref=gh-wechat-channels-api) | $0.02 a call |  |
| What is said in a video | [`wechat_channels.videos.transcript.get`](https://dataxapi.com/apis/wechat_channels/videos/transcript/get/?ref=gh-wechat-channels-api) | $0.02 a call, plus $0.0038 a minute of video |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-wechat-channels-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> Find the WeChat Channels account 央视新闻 and list its latest videos with likes and comments.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [WeChat Channels comment export](https://dataxapi.com/tools/wechat-channels-comment-export/?ref=gh-wechat-channels-api): the first 30

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-wechat-channels-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-wechat-channels-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# WeChat Channels account search: $0.06 a call
curl -G "https://api.dataxapi.com/v1/wechat_channels/users/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=央视新闻'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.wechat_channels.users.search(query="央视新闻")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

To watch accounts, keywords and videos on WeChat Channels every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `wechat_channels.users.videos.list` with `id=v2_060000231003b20faec8c7e78d10cad5c60ce835b07750c30d46f2375d2e2b76d9fd609427c4@finder`: 15 items for $0.02. Some of them:

| Content | Published | Likes | Comments | Saves | Shares |
|---|---|---:|---:|---:|---:|
| 12月25日，星期五。旧年将合，新岁在望。一周后即将迎来崭新的2027，… | 2026-12-24 | 1115 | 118 | 1394 | 14,734 |
| “我记得她在哪里下车，会多留意一下。”公交车里的暖心一幕❤️ | 2026-12-24 | 10,302 | 167 | 17,602 | 1548 |
| 2027年去哪追火箭？这份攻略先收好～神舟飞天、“天舟”送货、“梦舟”首… | 2026-12-24 | 916 | 35 | 1347 | 573 |
| 当前中国经济向新向优向好发展，正在为世界提供越来越多投资机遇、市场机遇、… | 2026-12-24 | 592 | 36 | 679 | 2923 |
| 从囤年货储鲜，到一桌团圆美食，再到一身洁净衣裳……一起打卡海尔智家大白电… | 2026-12-24 | 1179 | 55 | 1254 | 1655 |

Fields of each item: `id`, `type`, `text`, `published_at`, `author.id`, `author.name`, `metrics.likes`, `metrics.comments`, `metrics.shares`, `metrics.favorites`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 17 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Videos | [WeChat Channels video search](https://dataxapi.com/apis/wechat_channels/videos/search/?ref=gh-wechat-channels-api) | Get a page of WeChat Channels videos for search terms through WeChat Search, by relevance, newest or hottest, filtered by time posted: description, the account's name and avatar, time published, likes and saves, length, cover. WeChat Search gives no account ID, and a video's ID is an encrypted one starting with export/: given as export_id to wechat_channels.videos.get it yields the numeric ID, the video file's address and the key that decrypts it; it expires, so use it soon. | $0.02 a call | `wechat_channels.videos.search` |
| Videos | [WeChat Channels video detail](https://dataxapi.com/apis/wechat_channels/videos/get/?ref=gh-wechat-channels-api) | Get one WeChat Channels video by its ID, a search result's export/ ID or its share link: description, author, time published, likes, comments, forwards, saves, and the video file's address with the key that decrypts it. | $0.02 a call | `wechat_channels.videos.get` |
| Videos | [WeChat Channels video comments](https://dataxapi.com/apis/wechat_channels/videos/comments/list/?ref=gh-wechat-channels-api) | Get a page of top-level comments on a WeChat Channels video by its ID: text, commenter, likes, time posted, IP location. | $0.02 a call | `wechat_channels.videos.comments.list` |
| Videos | [WeChat Channels video share link](https://dataxapi.com/apis/wechat_channels/videos/share_link/get/?ref=gh-wechat-channels-api) | Make a link that opens a WeChat Channels video in WeChat, by the video's ID (it starts with weixin.qq.com/sph/). Each call makes a different link for the same video, and an older one still leads to it; a link cannot be built from the ID. | $0.02 a call | `wechat_channels.videos.share_link.get` |
| Videos | [WeChat Channels video stats](https://dataxapi.com/apis/wechat_channels/videos/metrics/?ref=gh-wechat-channels-api) | Get the latest counts of a WeChat Channels video by its ID: likes, comments, shares, saves, with its description and account. They are not read at the moment of the call and may be a few hours old; the answer says when they were taken. Cheaper than the whole video. | $0.015 a call | `wechat_channels.videos.metrics` |
| Videos | [WeChat Channels video transcript](https://dataxapi.com/apis/wechat_channels/videos/transcript/get/?ref=gh-wechat-channels-api) | Give a WeChat Channels video's share link, ID or a search result's export/ ID and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the caption, author and length; speakers can be told apart. The Channels file is decrypted for you. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.02 a call, plus $0.0038 a minute of video | `wechat_channels.videos.transcript.get` |
| Videos | [WeChat Channels video download](https://dataxapi.com/apis/wechat_channels/videos/media/get/?ref=gh-wechat-channels-api) | Give a WeChat Channels video by its ID, share link or a search result's export/ ID and get the video file's address (with width, height, size and length), the cover, and the method and key that decrypt it: only the first 131072 bytes of a Channels file are encrypted, and once decrypted as decrypt says, it is a playable MP4. Use the address and key of one answer together; no headers are needed. Once the address stops working, another call gives a new pair. | $0.02 a call | `wechat_channels.videos.media.get` |
| Accounts | [WeChat Channels account videos](https://dataxapi.com/apis/wechat_channels/users/videos/list/?ref=gh-wechat-channels-api) | Get a page of the videos a WeChat Channels account published, newest first, by the account's ID: description, time published, likes, comments, forwards, saves, length. | $0.02 a call | `wechat_channels.users.videos.list` |
| Accounts | [WeChat Channels account search](https://dataxapi.com/apis/wechat_channels/users/search/?ref=gh-wechat-channels-api) | Find WeChat Channels accounts by name: the name has to match exactly, and every account of that name is returned, with its ID, name, signature, avatar, whether it is verified and what the verification says. The ID can be passed to the Channels profile, video list, live replay and other endpoints. | $0.06 a call | `wechat_channels.users.search` |
| Accounts | [WeChat Channels account profile](https://dataxapi.com/apis/wechat_channels/users/get/?ref=gh-wechat-channels-api) | Get a WeChat Channels account by its ID: name, signature, avatar, IP location, number of videos. | $0.02 a call | `wechat_channels.users.get` |
| Accounts | [WeChat Channels live replays](https://dataxapi.com/apis/wechat_channels/users/live_replays/list/?ref=gh-wechat-channels-api) | Get the replays of a WeChat Channels account's live streams by the account's ID, newest first, the first page only (up to 59 seen on one): title, time, length, cover, and the replay video's likes, comments, forwards and saves (the counts of the replay as a video, not the stream's viewers or the likes in its room). | $0.02 a call | `wechat_channels.users.live_replays.list` |
| Accounts | [WeChat Channels account collections](https://dataxapi.com/apis/wechat_channels/users/collections/list/?ref=gh-wechat-channels-api) | Get every public collection of a WeChat Channels account by the account's ID: name, description, cover, number of videos, when it was last updated. A collection's ID is what the endpoint that lists its videos takes. | $0.02 a call | `wechat_channels.users.collections.list` |
| Comments | [WeChat Channels comment replies](https://dataxapi.com/apis/wechat_channels/comments/replies/list/?ref=gh-wechat-channels-api) | Get a page of the replies under a comment on a WeChat Channels video, by the comment's and the video's IDs: text, replier, likes, time posted, IP location, which reply each answers. About 10 a page, with further pages. | $0.015 a call | `wechat_channels.comments.replies.list` |
| Collections | [WeChat Channels collection videos](https://dataxapi.com/apis/wechat_channels/collections/videos/list/?ref=gh-wechat-channels-api) | Get a page of the videos in a WeChat Channels collection by the collection's ID, in the collection's own order (oldest first), 20 a page: description, author, time published, likes, comments, forwards, saves. | $0.02 a call | `wechat_channels.collections.videos.list` |
| Backup versions of the endpoints above | [WeChat Channels account profile (backup)](https://dataxapi.com/apis/wechat_channels/backup/users/get/?ref=gh-wechat-channels-api) | The backup of wechat_channels.users.get: the same parameters and result, priced on its own. No number of videos. | $0.03 a call | `wechat_channels.backup.users.get` |
| Backup versions of the endpoints above | [WeChat Channels account videos (backup)](https://dataxapi.com/apis/wechat_channels/backup/users/videos/list/?ref=gh-wechat-channels-api) | The backup of wechat_channels.users.videos.list: the same parameters and result, priced on its own. | $0.06 a call | `wechat_channels.backup.users.videos.list` |
| Backup versions of the endpoints above | [WeChat Channels video search (backup)](https://dataxapi.com/apis/wechat_channels/backup/videos/search/?ref=gh-wechat-channels-api) | The backup of wechat_channels.videos.search: the same parameters and result, priced on its own. No saves. | $0.1 a call | `wechat_channels.backup.videos.search` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need a WeChat account or a QR login?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### Is there an API that gets a video's file address? Douyin, Xiaohongshu and WeChat Channels

1 call on each of 3 platforms: Douyin's douyin.videos.get gives ext.video_url ($0.002), a Xiaohongshu video note's xiaohongshu.videos.get gives ext.video_url and the platform's Chinese subtitles ($0.02), WeChat Channels' wechat_channels.videos.get gives ext.video_url with ext.decode_key to decrypt it ($0.02); the addresses expire, so use them straight away. DataXAPI reads Douyin with 50+ endpoints, from $0.0015 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/video-file-url-api-china/?ref=gh-wechat-channels-api

### China social media data API: one key for Xiaohongshu, Douyin, WeChat

Four things decide an aggregated API: whether it covers the platforms, whether its responses share one shape, how it charges, and whether an AI can use it. DataXAPI puts Xiaohongshu, Douyin, WeChat Official Accounts, Channels and Search, Bilibili, Kuaishou, Weibo, Zhihu and global platforms on one key, 500+ endpoints in one response shape, paid per call, usable from Claude, Cursor and ChatGPT. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/one-key-china-social-data-api/?ref=gh-wechat-channels-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): transcripts of YouTube, TikTok and Chinese videos in bulk
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login): a WeChat Official Accounts MCP server that needs no login
- [wechat-article-export](https://github.com/data-x-api/wechat-article-export): export WeChat Official Account articles to Markdown and CSV
- [wechat-rss](https://github.com/data-x-api/wechat-rss): WeChat Official Accounts as RSS feeds
- [wechat-channels-videos-export](https://github.com/data-x-api/wechat-channels-videos-export): every video of a WeChat Channels account to CSV, with transcripts and video files
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog 25282316053e765a, price book 196; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-wechat-channels-api) has the current ones.</sub>
