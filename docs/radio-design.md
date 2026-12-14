# 网络电台功能 · 设计定稿（as-built）

> 目标：在 dsh-music-plus 之上新增「网络电台」——内置一份 CC0 电台库，可按风格浏览/收听，
> 也可自己添加单台电台或整批导入外部电台源（兼容主流清单格式）。**全部界面统一放在
> 播放面板新增的「网络电台」页签里**，与 本地音乐 / 播客 / 系统配置 同一处，操作集中。
>
> 状态：已实现。单测见 `test/radio.test.js`（解析器 + Host 库）与 `test/client.test.js`
> （面板页签渲染/交互回归）。

---

## 1. 已确认决策

| 项 | 决定 |
|---|---|
| 界面位置 | **播放面板新增「网络电台」页签**（与 本地音乐 / 播客 / 系统配置 并列），切到该页签才挂载。**不注册到 DSH 设置页**（原先那版已按用户要求移除，避免同一功能两处入口） |
| 内置内容 | 内置 **conafun/recommended-radio-streams** 的快照（**CC0 1.0**，可自由内置、无署名义务）：16 个风格、432 台 |
| 分类 | 直接沿用上游的 16 个风格分类（数据里保留英文 slug，UI 显示中文名），另支持自定义风格与给单台打标签 |
| 自己添加 | ① 手填单台（名称/流地址/主页/风格/标签）② 整批导入外部源（M3U/M3U8、PLS、XSPF、ASX、radio-browser JSON） |
| 持久化 | Host 端 `~/.dsh/dsh-music-plus-radio.json`（沿用 `dsh-music-plus-*.json` 模式） |
| 播放 | 复用现有 `<audio>` 引擎与播放条；电台是直播流：**没有进度、不能快进**，断流自动重连 |
| agent | `music_play_plus` 增加 `radio` / `radioCategory` 参数（「放个爵士电台」） |

## 2. 界面为什么放在插件面板里

一开始实现成 DSH 设置页的一个 section（`settings.section`），但用户的实际使用习惯是
「打开播放面板 → 切页签」，插件的音乐目录、歌单、频谱开关都在那里；电台再单独占一个
系统设置入口会让操作分裂成两处。因此改为**播放面板的第四个页签**，并把 DSH 设置页那
一份移除。

顺带的好处：▶ 就在台列表里，点完不必切界面；电台与「在放什么」的播放条天然在一起。

播放条本身仍然一行未改：点电台的 ▶ 之后，播放条照旧显示当前名称（这里是台名），
进度细线因为没有 duration 自然停在 0——这不影响任何既有行为。

## 3. UI 结构（播放面板 → 网络电台页签）

```
共 432 台 / 16 个风格（显示 432 台）   🟢 12 · 🔴 3 · ⚪ 417   内置库 ee4dc39   [刷新]
[搜索电台名/风格/主页………]  [检测当前列表] [检测全部] [停止]
(全部 432) (★收藏 5) (电子 48) (爵士 · 布鲁斯 33) … (已隐藏 2)
┌ 电子 · 48 台 ─────────────────────────────────────────────┐
│ ● ▶ NTS - Channel 1  · UK   [MP3]           主页 ☆ ✎ ✕ │
│ ● ▶ HLS Only         [需 HLS]               主页 ☆ ✎ ✕ │
├ 爵士 · 布鲁斯 · 33 台 ────────────────────────────────────┤
│ ● ▶ Jazz24 · US  [MP3 · 256kbps]            主页 ★ ✎ ✕ │
└───────────────────────────────────────────────────────────┘
▸ ＋ 添加 / 编辑电台
▸ 电台源（内置库 / 外部源）
▸ 风格管理（16）
```

- **状态点**：🟢 在线（含延迟）／🔴 离线（含原因）／⚪ 未检测；hover 显示「多久之前检测的」。
- **探活**：分批（每批 12 个并发）请求，界面显示 `已检测/总数` 与在线数，随时可停。
- **HLS(.m3u8)**：标「需 HLS」并置灰不可播（浏览器原生 `<audio>` 播不了，本版不引入 hls.js）。
- **清单型(.pls/.m3u)**：标「清单」，点播时由 Host 解析出真实流地址并按台缓存。
- **删除语义**：手填电台真删；内置/外部源电台只**隐藏**（否则刷新又回来，用户会以为没生效），
  隐藏的台在「已隐藏」里可恢复。
- **风格管理**：显示/隐藏、改名、↑↓ 排序、删除自定义风格（台会回到「未分类」，不删台）。

## 4. Host 端

### 4.1 两层状态模型

```
内容层（可再生成）             用户层（不可丢）
├ 内置快照 lib/radio-data.json  ├ favorites[]      收藏
├ 外部源 sources[].stations     ├ overrides{id:{}} 改名/改分类/标签/隐藏/探活结果/已解析地址
└ 手填电台 custom[]             └ categories[]     自定义风格与对内置风格的覆盖
```

两层用**电台 id** 连接。电台 id = **流地址的 hash**（`st-xxxxxxxx`，见 `lib/radio.js`
的 `stationId`），所以：

- 「从 GitHub 更新内置库」「刷新外部源」只是替换内容层，用户的收藏/隐藏/改名**按 id 全部保留**；
- 上游改版、分类重排、台名微调都不会丢用户数据；
- 手填电台与内置电台重复（同流地址）时按地址去重，**手填优先**。

### 4.2 路由（都挂在既有的 `/dsh-music-plus` 前缀分发器下）

| 路由 | 方法 | 说明 |
|---|---|---|
| `/radio` | GET | 设置页快照（分类 + 电台 + 源 + 统计） |
| `/radio/station/add` | POST | 手填单台 `{name,url,homepage?,categoryId?,tags?}` |
| `/radio/station/update` | POST | `{id,name?,homepage?,categoryId?,tags?,hidden?}`（内置台写进 overrides） |
| `/radio/station/remove` | POST | 手填台真删；内置/外部源台隐藏 |
| `/radio/favorite` | POST | `{id,fav}` |
| `/radio/category/add｜update｜remove` | POST | 新建自定义风格 / 改名·隐藏·排序 / 删除自定义风格 |
| `/radio/source/add｜remove｜refresh｜reset` | POST | 加外部源 / 删源 / 刷新（内置库=重拉上游 README）/ 恢复插件内置快照 |
| `/radio/probe` | POST | `{ids?}` 批量探活（并发 6、单台 6s 超时），结果写回 overrides |
| `/radio/prefs` | POST | `{prefs:{lastStationId,hideDead}}` |
| `/radio/resolve` | GET | `?url=` 把 .pls/.m3u 清单解析成真实流地址（按台缓存 7 天） |

**写操作一律回传整份快照**，所以设置页每次操作只需要一次往返就能整体刷新。

### 4.3 解析器（lib/radio.js，零依赖）

| 格式 | 说明 |
|---|---|
| M3U / M3U8 | `#EXTM3U` / `#EXTINF`，兼容上游的 `# Group:` + 每台 `# Homepage:`，也兼容 IPTV 的 `group-title=` |
| PLS | `FileN=` / `TitleN=` |
| XSPF | `<track><title>/<location>/<annotation>` |
| ASX / WAX | `<entry><title>/<ref href>` |
| README 清单 | 上游仓库的 `- [台名](主页): [Stream](流地址)` 格式（2~4 级标题=分类，多路流自动拼频道名，识别 `*(down …)*`） |
| radio-browser JSON | `url_resolved` / `tags` / `codec` / `bitrate` / `country` |

解析不出格式时**回退成单条直链电台**——用户直接粘一条 mp3/aac 流地址也能加。
`detectFormat()` 同时看后缀、Content-Type 与正文特征。

## 5. Web 端（lib/client.js）

- **引擎**：`scope` 增加 `{ kind: 'radio', id }`（id = `'all' | 'fav' | 分类 id`），
  接入点与播客同构——`resolvePlayable()` / `activeIds()` / `scopeKey()` / `startPlay()`；
  列表顺序与面板里的台列表**完全一致**（分类顺序 → 台名），保证 next/prev 和眼睛看到的一致。
- **直播语义**：`onended` / `onerror` 在电台范围下走 `radioReconnect()`
  （1/2/4/8/12 秒退避，5 次失败自动切下一台）；`savePlayback()` 对电台直接返回，
  绝不覆盖本地音乐/播客的断点续播；`stop()` 会掐掉重连计时器。
- **页签**：`PlayerPanel` 的页签栏增加第 4 项「网络电台」，内容懒挂载（只在
  `tab === 'radio'` 时渲染 RadioSettings），避免面板 `display:none` 常驻渲染下白算
  几百行台列表；电台库快照缓存在模块级 `radioSnap`，来回切页签不重新拉取也不闪空。
  播放条一行未改，仍复用既有播放条显示台名。

## 6. 边界情况

1. **断流**：自动重连；仍失败切下一台（电台没有「播完」这回事）。
2. **HLS 台**：置灰 + 提示，不静默失败（要支持需引入约 1MB 的 hls.js，见下）。
3. **上游大改**（README 结构变了）：解析出 0 个分类时**拒绝覆盖**并保留原内置库。
4. **重复台**：按流地址去重，手填 > 内置 > 外部源。
5. **状态文件损坏/不可写**：退化成空用户层，内置库照常可用（持久化尽力而为）。
6. **CORS**：电台流直连播放不需要 CORS；只有频谱（captureStream tap）在未开 CORS 的源上可能不显示，**播放不受影响**（与播客一致）。
7. **HTTP 源**：DSH GUI 在 `http://127.0.0.1` 下，所以 http 流不会被混合内容拦截；若将来用 https 提供服务，http 流会被浏览器拦掉。
8. **桌面版（Electron）的媒体链路 —— 与浏览器版不同，改这块前务必先读这一条**：
   桌面版把页面放在 `dsh-app://` 自定义协议下，插件的所有 HTTP 请求都由 Electron 主进程的
   `protocol.handle` → `forwardWebRequest` 转发到本地 Host。**该转发会剥掉 `content-length`**
   （`WITHHELD_RESPONSE_HEADERS`），Chromium 因而无法确定媒体总长度 → `audio.seekable` 为空 →
   设置 `currentTime` **静默失效**。表现：**从头播放正常，但断点续播 / 拖动进度条毫无反应**。
   - Host 自己的 Range 实现没问题（实测 `bytes=0-`、闭合区间、开放式区间都规范返回 206 + `Content-Range`），
     问题只出在转发链路，所以**别去 Host 的 Range 逻辑里找 bug**。
   - 正解：桌面 SDK 把真实本地 HTTP origin 挂在 `globalThis.__DSH_TRANSPORT__.streamBaseUrl` 上，
     媒体地址必须改写成它、直连 Host（Range 与长度信息完整）。见 `lib/client.js` 的
     `streamBase()` / `mediaUrl()` / `setMediaSrc()`；浏览器里没有这个全局，行为保持原样。
   - 本机媒体此时是**跨源**：`<audio>` 要带 `crossOrigin="anonymous"`，且 Host 的媒体路由要回
     `Access-Control-Allow-Origin`（见 `lib/index.js` 的 `MEDIA_CORS_HEADERS`），否则
     `captureStream` 的频谱会被判为 tainted 而静音。
   - **电台 / 播客的外站地址绝不能加 `crossOrigin`** —— 没开 CORS 的源会直接放不出声。所以
     `setMediaSrc` 只对本机 Host 媒体开启，并在 CORS 失败时允许不带 `crossOrigin` 降级重试一次。
   - 副作用：Host 半的 CORS 头只在应用**启动时**加载，因此「只刷新页面」时续播可用、但本地音乐频谱
     可能静止；**完整重启桌面应用**后两者都正常。
   - **DSH 0.3.0+ 鉴权变化（2026-12 实测）**：`webServer` 路由默认 `auth: 'required'`，且所有请求先过
     Host/Origin 栅栏（Origin 必须是同源 http(s) authority，`dsh-app://app` 直接 403）。桌面版页面源是
     `dsh-app://app`，直连 `http://127.0.0.1:<port>` 的媒体请求不带鉴权 cookie 且 Origin 会触发栅栏，
     表现为「**列表能显示、点播放没反应**」——看起来像播放逻辑坏了，其实是 401/403。
     解决：`lib/index.js` 用 `webserver/request` 中间件（早于路由/鉴权）只对「媒体 GET/HEAD +
     Origin 是 `dsh-app://app`」的请求清掉 `origin`/`sec-fetch-site` 并打一个进程内 Symbol 标记，
     路由 `auth` 选择器只对带标记的媒体请求返回 `anonymous`；其余接口/来源/方法保持 `required`。
     **不要**直接把整条路由放开 `anonymous`，也不要为此依赖 cookie（跨源 `crossOrigin="anonymous"`
     本来就不带 cookie）。

## 7. 测试

- `test/radio.test.js`：解析器 6 类格式 + README 多路流/down 标记 + 格式探测 + id 稳定性；
  Host 模块的内置库（16 风格 / 432 台）、增删改查、分类管理、收藏、隐藏语义、重启恢复、搜索、探活失败路径。
- `test/client.test.js`：面板页签栏是 本地音乐/播客/网络电台/系统配置、电台**不再占用
  DSH 设置页**、切到页签才挂载、渲染（统计/chips/分组/HLS 置灰）、搜索过滤、
  切风格、点 ▶ 真的驱动同一个 `<audio>`、收藏写回宿主。
- 交叉校验：用本插件自己的解析器跑上游 README，与上游 CI 生成的 16 份 m3u 逐类台数比对，
  **全部一致（合计 432 台）**。
- 真机验证：SomaFM / WFMU 的 `.pls` 能解析出真实流地址；随机抽台探活 4/4 在线（~1s 延迟）。

## 8. 明确不做（本版）

| 项 | 原因 |
|---|---|
| HLS(.m3u8) 播放 | 需要 hls.js（约 1MB）或自建分片播放器；12/432 台受影响，先置灰标记 |
| ICY「正在播放曲名」 | 需要 Host 保持长连接读 `icy-metaint` 元数据块；探活通道已具备类似能力，留作后续 |
| 录音 / 定时关闭 / 电台均衡器 | 与「先把电台放出来」无关，避免一次改太多 |
| 拖拽排序 | 与自建歌单一致：用 ↑↓ 按钮，不做拖拽 |
