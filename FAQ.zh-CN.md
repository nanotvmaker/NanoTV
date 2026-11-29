# ❓ 常见问题

关于 nanoTV 功能使用的常见问题解答。

> 🇺🇸 [English Version](FAQ.md) · 📖 各平台使用指南：[nanotv.app/support.html](https://nanotv.app/support.html)

<!-- 由网站仓库的 tools/build-faq-md.mjs 从 nanoTV App 的 FAQ 单一数据源生成，请勿手工编辑。 -->

---

## 目录

- **📥 订阅与入门**
  - [怎么添加订阅？](#add-subscription)
  - [怎么从 Telegram、网页或 HTTPS 链接导入订阅？](#external-subscription-import)
  - [订阅怎么自动刷新？](#subscription-refresh)
  - [不建订阅能直接播一个地址吗？](#quick-play)
  - [能不能从别的 App、网页或 Finder 直接用 nanoTV 播放？](#external-playback)
- **📺 频道与整理**
  - [在 App 里怎么快速找到某个频道或节目？](#app-search)
  - [收藏是怎么工作的？](#favorites)
  - [频道标签有什么用？](#channel-tags)
- **📋 节目单**
  - [节目单（EPG）怎么配置？](#epg-setup)
  - [为什么有的频道没有节目单？](#epg-missing)
  - [节目提醒怎么用？](#epg-reminders)
- **💬 字幕与翻译**
  - [实时字幕（实时转录）怎么开？](#transcription)
  - [字幕翻译怎么开？](#translation)
  - [DeepL 翻译怎么配？](#translation-deepl)
  - [怎么接自建的翻译接口？](#translation-custom-api)
  - [有没有不用自己部署的公益翻译服务？](#free-translation)
- **🎞 播放与画质**
  - [频道播不出来怎么办？](#playback-failed)
  - [直播老卡顿怎么调？](#live-stutter)
  - [1080i 50p 反交错要开吗？](#deinterlace)
  - [Apple TV 上的沉浸式频道预览怎么用？](#tv-preview)
- **☁️ 专业版、同步与支持**
  - [专业版（Pro）和免费版有什么区别？怎么买？](#pro-version)
  - [iCloud 同步同步哪些东西？](#icloud-sync)
  - [怎么联系开发者、反馈问题？](#contact)

---

## 📥 订阅与入门

<a id="add-subscription"></a>

### 怎么添加订阅？

nanoTV 支持四种订阅：M3U 播放列表、Xtream Codes、Stalker Portal（MAG）、TVHeadend。

- macOS：侧栏「订阅」页右上角的「+」，或按 ⇧⌘N。
- iOS：首页的添加按钮。

地址必填，订阅名称可留空（留空时用服务器主机名或「新订阅」加日期）；Xtream / Stalker 还要填账号信息。
添加后 nanoTV 会自动下载并解析频道列表。

<a id="external-subscription-import"></a>

### 怎么从 Telegram、网页或 HTTPS 链接导入订阅？

iPhone、iPad 和 Mac 支持从 Telegram、网页、邮件或二维码打开 HTTPS 链接导入订阅，
类型支持 M3U、Xtream Codes 和 Stalker Portal。

推荐的链接格式是：
`https://nanotv.app/add#v=1&type=<m3u|xtream|stalker>&url=<编码后的订阅地址>&…`

`v`、`type`、`url` 是基本项；Xtream 可带用户名和密码，Stalker 需要 MAC 地址，
还可按需带订阅名称、EPG、User-Agent 或 Referer。每个参数值都要单独做百分号编码，
参数必须放在 `#` 后，不能改成 `?`。完整格式和示例见：

```text
https://nanotv.app/nanotv-web-open.html#part-import
```

用户点击链接后，nanoTV 只会先显示订阅摘要；必须本人点「确认并导入」，
App 才会连接服务器并保存订阅。链接本身不会静默添加任何内容。

<a id="subscription-refresh"></a>

### 订阅怎么自动刷新？

每条订阅可以单独设置自动刷新间隔（1 小时到 5 天），也可以设成「每次打开 App 时刷新」。
在订阅的编辑界面里设置。手动刷新：macOS 按 ⇧⌘R，或用订阅卡片上的刷新按钮。
刷新只更新频道列表，不会动你的收藏和标签。

<a id="quick-play"></a>

### 不建订阅能直接播一个地址吗？

可以，用「快捷播放」：

- macOS：侧栏的「快捷播放」，或按 ⌘N；
- iOS：首页左上角「…」菜单里的「快捷播放」。

粘贴流地址即可播放，还能单独填 User-Agent 和 Referer。
也支持本地文件和 WebDAV。快捷播放的记录单独存，不进「最近播放」；
历史里的任意一条都能一键存成订阅。
要一次加**多个**裸链接：添加订阅时选「文本导入」，一行一个地址粘进去。

<a id="external-playback"></a>

### 能不能从别的 App、网页或 Finder 直接用 nanoTV 播放？

可以，有三条路（iOS 与 macOS 都支持前两条，第三条是 macOS 独有）：

1. HTTPS 链接，适合对外分享：

```text
https://nanotv.app/play?url=<百分号编码的媒体地址>&title=<可选>&user-agent=<可选>&referer=<可选>
```

   它就是一个普通网址，Telegram、微信、X、邮件、二维码都不会把它过滤或改写；
   打开后会直接把这个媒体交给 nanoTV 播放。

2. 自定义协议，适合本机调用：

```text
nanotv://play?url=<百分号编码的媒体地址>&title=<可选>&user-agent=<可选>&referer=<可选>
```

   不经过任何网页，直接唤起本机 App —— 适合自己网站上的按钮、脚本和快捷指令。
   多数聊天软件会过滤这种链接，不要用它分享。

3. macOS 的 Finder：右键媒体文件 →「打开方式」→ nanoTV。
   想双击就打开，在「显示简介 → 打开方式 → 全部更改」里把 nanoTV 设为该后缀的默认应用。
   当前支持 mp4、mkv、mov、ts、m2ts、avi、mpeg、mpg、webm。

两点注意：每个参数值都要单独做百分号编码（网页里用 encodeURIComponent），
不要手工拼接未编码的 & 或 %；参数名只认完整写法 url、title、user-agent、referer，
写成 ua、ref 一律无效。

---

## 📺 频道与整理

<a id="app-search"></a><a id="search-tips"></a>

### 在 App 里怎么快速找到某个频道或节目？

用全局搜索：一次跨所有订阅搜频道和节目单，不用挨个订阅翻。macOS 快捷键 ⇧⌘F。

- 默认是模糊搜索，输入名字的一部分就行；
- 想精确匹配就用英文双引号包起来，例如 "CCTV5" —— 短名字命中太多时特别有用；
- 点搜索框会显示最近的搜索记录，可以一键重来；
- 结果是自适应网格，每行显示几张卡片可以自己调。

<a id="favorites"></a>

### 收藏是怎么工作的？

在频道上点收藏（书签）图标即可。收藏是跨订阅的独立列表。
从收藏页开始播放时，播放器的频道面板和左右换台都会跟着走收藏列表，而不是原订阅的列表。
开了 iCloud 同步的话，收藏会在你的 iOS / tvOS / macOS 设备之间同步。

<a id="channel-tags"></a>

### 频道标签有什么用？

标签是跨订阅的自定义分组，和源自带的 group-title 分开。
用它把散落在不同订阅里的频道归到一处（比如「孩子看的」「体育」）。
标签的归属绑定在稳定的频道标识上，订阅刷新后不会丢。

---

## 📋 节目单

<a id="epg-setup"></a><a id="multiple-epg"></a>

### 节目单（EPG）怎么配置？

EPG 有两个来源，按顺序尝试：

1. 订阅自带的 EPG 地址（M3U 的 url-tvg / Xtream 自动提供），或你在订阅编辑页手填的地址；
2. 设置 →「节目单」里配置的全局 EPG 地址。

EPG 是 XMLTV 格式。下载后按频道的 tvg-id / 频道名匹配，两者都匹配不上就没有节目单。
刷新间隔也在设置 →「节目单」里调。
一个输入框里可以填**多个** EPG 地址，用英文逗号分隔（不要用中文逗号，前后别留空格）：

```text
https://a.example.com/g.xml,https://b.example.com/epg.xml
```

其中一个源挂了，其它源照样加载。开「刷新订阅时更新 EPG」可以让节目单跟频道列表同步。

在 macOS 上，节目单网格支持自由缩放，可以一次看到更长的时间范围或更多频道。

<a id="epg-missing"></a>

### 为什么有的频道没有节目单？

最常见的原因是频道的 tvg-id 与 EPG 文件里的 channel id 对不上。可以试试：

- 在订阅编辑页补一个更匹配的 EPG 地址；
- 确认设置 →「节目单」里的全局 EPG 已启用；
- 手动刷新一次该订阅的 EPG（订阅卡片的右键 / 长按菜单里有「刷新 EPG」）。

如果源本身就没有提供这个频道的节目数据，那是没有办法补出来的。

<a id="epg-reminders"></a>

### 节目提醒怎么用？

> ℹ️ 适用于 macOS 与 iOS 18+

节目提醒仅支持 iOS 18 及以上和 macOS，tvOS 不支持。

- 开启：设置 →「节目单设置」→「开启节目提醒」。首次开启会弹出系统通知授权，必须点「允许」才会生效；若曾拒绝，请按页面提示到系统通知设置重新允许。
- 添加：在主窗口打开节目单，对尚未开始的节目，iOS 长按、macOS 右击节目单元格，再选「添加提醒」。
- 通知：默认在开播前 5 分钟提醒；提前通知时间可在同一设置页修改。收到通知后点通知栏，nanoTV 会打开并播放对应频道。
- 取消：到设置 →「节目单设置」→「管理节目提醒」移除已有提醒，也可在节目单元格菜单中选「移除提醒」。

---

## 💬 字幕与翻译

<a id="transcription"></a><a id="real-time-subtitles"></a>

### 实时字幕（实时转录）怎么开？

设置 →「字幕 / 转录」里先选语言模型（英语、普通话、日语）。
英语模型内置；普通话和日语模型需要联网下载一次，之后离线可用。
模型就绪后，在播放界面点底部的「实时字幕」按钮开启（macOS 快捷键 ⌃T）。
转录在本机完成，音频不会上传。

各平台呼出控制菜单的方式不同：tvOS 向下滑动，iOS 和 macOS 点菜单按钮。

<a id="translation"></a><a id="subtitle-translation"></a>

### 字幕翻译怎么开？

设置 →「翻译服务配置」里先选一个翻译服务，验证通过后显示「服务可用」。可选：
Google、Microsoft、DeepL、腾讯、百度、自建的定制接口，
以及 Apple 原生本地翻译（只有 macOS 和 iOS/iPadOS 有，tvOS 没有）。
首次启用会有一次免责声明，确认后才能配置。
播放时点底部的「字幕」按钮设置源语言和目标语言。
DeepL 怎么填看「DeepL 翻译怎么配？」，自建接口看「怎么接自建的翻译接口？」。
两条链路各自独立：「实时字幕」翻的是转录结果，「字幕轨道」翻的是片源自带的字幕轨。
源语言要和实际语言一致，否则翻出来是乱的。

<a id="translation-deepl"></a><a id="deepl-llm"></a><a id="translation-deepl-llm"></a>

### DeepL 翻译怎么配？

在设置 →「翻译服务配置」里选 DeepL，填完点「验证」，显示「服务可用」才算配好。

- 填自己的 API Key 和接口地址（免费版与 Pro 版的地址不同，按 Key 的类型填）。
- 也支持 DeepLX 这类兼容 DeepL 的接口。

Key 是用户自己的，nanoTV 不提供也不共享；凭据存在本机钥匙串，不参与 iCloud 同步。
怎么选：DeepL 在质量与速度之间比较均衡；要最低延迟就用 Apple 原生本地翻译（macOS / iOS），
或在局域网里自建接口。

<a id="translation-custom-api"></a><a id="custom-translation"></a>

### 怎么接自建的翻译接口？

nanoTV 支持兼容 Google Translate API 格式的自托管翻译服务（例如 MTranServer），
部署在局域网里延迟最低。

1. 用 Docker 起服务：镜像 xxnuo/mtranserver:latest，映射 8989 端口，挂一个 models 目录；
   要鉴权就设环境变量 CORE_API_TOKEN。
2. 设置 →「翻译服务配置」→「定制接口」，填三项（假设服务器是 192.168.1.100）：
   - Base URL：http://192.168.1.100:8989
   - Path URL：/google/language/translate/v2
   - 认证令牌：与 CORE_API_TOKEN 一致，没设就留空。

3. 点「验证」，通过后播放时的字幕菜单里就能选目标语言。

验证不过一般是 IP / 端口填错、容器没起来，或者设备和服务器不在同一个网段。

MTranServer 的部署说明与镜像见 https://github.com/xxnuo/MTranServer

<a id="free-translation"></a>

### 有没有不用自己部署的公益翻译服务？

有。感谢 Linxudo Jacopo 提供的公益翻译服务，不用自己部署任何东西就能用。
接入方法：设置 →「翻译服务配置」→「定制接口」，填写：

- Base URL：`https://translate.houlang.cloud`
- Path URL：保持默认值不变
- 认证令牌：留空

点「验证」，显示服务可用就配好了。
来源：https://linux.do/t/topic/1616910 。这是第三方公益服务，可用性可能随时变化；要长期稳定请参考「怎么接自建的翻译接口？」自建一个。

---

## 🎞 播放与画质

<a id="playback-failed"></a>

### 频道播不出来怎么办？

按可能性排序：

1. 源本身挂了或该频道已下线 —— 先试同订阅里的别的频道；
2. 源要求特定的 User-Agent 或 Referer —— 在订阅编辑页填上；
3. 订阅过期（Xtream / Stalker 账号到期）—— 看订阅卡片上的到期时间；
4. 网络受限 —— 设置 →「网络」里可以配代理或开启网络优化。

播放失败时播放器会就地提示，不会退出，可以直接换台再试。

<a id="live-stutter"></a><a id="live-buffer"></a>

### 直播老卡顿怎么调？

先调缓冲：设置 →「播放设置」里可以自定义直播缓冲时间。缓冲越大越能吸收网络抖动、卡顿越少；
缓冲越小越接近实时。按自己的网络挑一个平衡点。
还可以试：

- HLS 频道启播慢：打开「HLS 视频流快速启动」；
- 源在当前网络下很慢或连不上：设置 →「网络」里配 SOCKS5 / HTTP 代理，或开启网络优化；
- 有些源要特定的 User-Agent 才正常：在订阅编辑页按订阅单独填；
- 体育、新闻这类 1080i 源画面发抖：开「1080i 50p 反交错」；
- 某个源音画不同步：先升到最新版本，特殊源的音视频 PTS 不一致已经修过。

如果是**完全播不出来**（黑屏、报错）而不是卡顿，看「频道播不出来怎么办？」那一条。

<a id="deinterlace"></a>

### 1080i 50p 反交错要开吗？

很多直播频道（尤其欧洲的体育和新闻）按 1080i 25fps 隔行播出，实际每秒有 50 场画面。
开启后 nanoTV 用 YADIF 2x 还原成完整的 50p 双倍帧率，运动画面明显更流畅，也没有梳状锯齿。
开启方式：设置 →「播放设置」→「1080i 50p 反交错」。
建议看体育和新闻直播时开。它会多花一些处理开销，老设备上如果因此卡顿就关掉。
逐行片源（1080p、4K）不受影响。

<a id="tv-preview"></a>

### Apple TV 上的沉浸式频道预览怎么用？

在 Apple TV 上，nanoTV 会为光标所指的频道播放实时预览 —— 首页 Hero 区域和 TV Guide 里都有。
你可以一边找下一个节目，一边继续看当前画面，不用真的切台。
预览默认静音，浏览时不会被声音打扰；上滑进入全屏播放后声音会自动恢复。
开关在设置 →「播放设置」，三项可以分别控制：

- 首页频道预览
- TV Guide 频道预览
- 预览声音

预览会真实建立一条播放连接。如果服务商限制并发连接数，或者带宽有限，关掉预览可以减轻负担。

---

## ☁️ 专业版、同步与支持

<a id="pro-version"></a>

### 专业版（Pro）和免费版有什么区别？怎么买？

专业版与免费版只有三项差别，其余功能两版完全一样：

- 订阅数量：免费版最多 1 条订阅，专业版不限；
- iCloud 同步：只有专业版能同步订阅和设置，免费版不支持；
- 实时字幕（实时转录）：免费版单次最长 3 分钟，专业版不限时长。

购买方式与有效期：

- 一次性内购，**不是订阅制**；买过之后，对当前产品永久有效，不会到期。
- 入口在 设置 →「专业版」，付款与退款都由 App Store 管理。
- 美区 App Store 售价 7.99 美元；其它国家和地区按汇率折算，以 App Store 显示的价格为准。
- App Store 账户里没有余额、也没绑定支付方式时，可以先买一张 Apple 礼品卡充值，再来购买。

购买专业版是对作者最大的认可和支持，非常感谢。

一次购买，三端通用：iOS、macOS、tvOS 只要登录**同一个 Apple 账号**即可。
在另一台设备上进入 设置 →「专业版」，点「恢复购买」就能恢复。
如果那台设备上装的是 TestFlight 版本，要先把 TestFlight 版本删掉、
从 App Store 重新下载，再点「恢复购买」。

<a id="icloud-sync"></a>

### iCloud 同步同步哪些东西？

设置 →「iCloud」里打开开关。会同步订阅、收藏和常用设置。
所有设备必须登录同一个 Apple 账号；tvOS 上要求「默认用户」是同一个账号。
API Key 一类的凭据存在各设备本机的钥匙串里，**不参与**同步。

<a id="contact"></a>

### 怎么联系开发者、反馈问题？

三个渠道，反馈问题**优先用 Telegram**（新版本在那里发布，作者也在那里回复，效率最高）：

- Telegram：https://t.me/nanotvinfo
- 官网：https://nanotv.app（产品介绍与常见问题）
- 邮箱：nanotv.apps@gmail.com

反馈播放问题时，请一并说明订阅类型（M3U / Xtream / Stalker）、频道名和具体现象；
附上 App 的版本号与 build 号，定位会快很多。

---

仍未解决？请访问 [nanotv.app](https://nanotv.app) 或加入 [Telegram 社区](https://t.me/nanotvinfo)。
