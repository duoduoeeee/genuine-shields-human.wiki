`https://your-server/bilibili/$restype/$resid/$action`

where `$restype` should be "video" and `$resid` be av number.

Actions shouid be one of the following, and let's take [av7248433](https://acg.tv/7248433) as an example.

- **avail** ![](https://badges.duoee.cn/bilibili/video/7248433/avail)
- **coins** ![](https://badges.duoee.cn/bilibili/video/7248433/coins)
- **danmaku count** ![](https://badges.duoee.cn/bilibili/video/7248433/danmaku)
- **shares count** ![](https://badges.duoee.cn/bilibili/video/7248433/shares)

If you don't have mod_rewrite enabled on your server you may have

`https://your-server/call.php?service=bilibili&restype=video&resid=7248433&action=avail`.