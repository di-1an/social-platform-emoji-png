# 四平台 PNG 表情目录

这份快照包含 953 条原生短码映射和 948 张去重 PNG。最近一次更新为 2026 年 12 月 23 日。

| 平台 | 条目数 | 来源 |
| --- | ---: | --- |
| 小红书 | 211 | [Redmoji 网页目录](https://edith.xiaohongshu.com/api/im/redmoji/detail)、Android 客户端资源与[创作中心表情映射](https://fe-static.xhscdn.com/formula-static/ugc/public/resource/js/project-publish-vue.f4600b47.js) |
| B 站 | 424 | [公开评论表情包明细](https://api.bilibili.com/x/emote/package?business=reply&ids=1,2,3,4,5,6,7,8,9,10,12,13) |
| 微博 | 104 | [历史短码映射](https://greasyfork.org/en/scripts/435299-v2ex-emoticon/code)与新浪 CDN 原图 |
| 抖音 | 214 | [网页评论表情目录](https://www.douyin.com/aweme/v1/web/emoji/list/?aid=6383&device_platform=webapp) |

小红书新增 27 个短码和 18 个别名。其中「小红薯表情」分组在 `[doge]` 后按手机表情面板的顺序收录 20 个新增表情，另有「小红薯补充」和「小红薯别名」分组。B 站与微博沿用 2026 年 12 月 2 日的快照。

B 站的 44 枚动图选用平台提供的 PNG 封面。抖音网页目录的 213 张静态 WebP 转为 PNG，1 张沿用原始 PNG。目录同时记录发布的 PNG 哈希和源文件哈希。

## 使用目录

[manifest.json](manifest.json) 中的每个条目包含平台、原生短码、分组、排序和 `assetSha256`。用该哈希查询 `assets` 字典即可获得 PNG 路径、字节数和尺寸。查找短码时带上平台，因为不同平台可能共用同一个短码。

私有 OSS 可使用 `emoji/sha256/<SHA-256>.png` 作为对象键和 `image/png` 作为 Content-Type。文件服务登记后，用返回的 `file_id` 建立表情引用。

图片和表情相关权利归相应权利人。目录记录了采集来源和快照范围。
