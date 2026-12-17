# 播放异常排查手册（跨 DSH 版本 / 浏览器版 vs 桌面版）

> 用途：以后遇到「列表能显示，但点播放没反应」「能从头播，但不能断点续播 / 拖进度条」这类问题时，
> 按本文的顺序排查，不要重新从头猜。
> 最近更新：2026-12-14（DSH Desktop 升级到 0.3.0-rc.2，新增路由鉴权后修复）。

---

## 1. 先看现象，缩小范围

| 现象 | 最可能的方向 | 先确认什么 |
|---|---|---|
| 界面/列表都不显示 | 插件整体没加载、profile 未安装、客户端 bundle 出错 | 插件是否在 `~/.dsh/profiles/<profile>/package.json` 的 dependencies + `dsh.profile.bundles` 里；桌面版进程是否重启过 |
| **列表能显示，但点播放没反应** | **Host 请求被拒（401/403）或媒体地址不可用** | 当前 DSH 是 0.2.x 还是 0.3.x；DevTools 里 `audio.src` 是什么、网络请求状态码是什么 |
| 能从头播，但**断点续播 / 拖进度条没反应** | 媒体不可 seek（常见：桌面版 `dsh-app://` 转发丢了 `content-length`） | `audio.seekable.length` 是否为 0；`audio.src` 是相对路径还是绝对 HTTP 地址 |
| 只有本地音乐异常，电台/播客正常 | 本地媒体走了本机 Host 路由；外站媒体直连外站 | 看是不是只影响 `/dsh-music-plus/<id>` 和 `/dsh-music-plus/file` |
| 点 ▶ 没反应、点下一首正常 | 恢复态（刷新/重启后）的播放逻辑 | 暂停点是否 >0；是否走了同步 seek；见文末案例 1 |
| **点「列表」打不开 / 面板空白** | 面板渲染抛异常（常见：某个列表项被删除后仍被当作当前项渲染） | 是否刚退订/删除了正在查看的条目；DevTools Console 是否 `Cannot read properties of null (reading 'id')` |
| 重启后自动恢复成**已经退订的播客**而不是本地音乐 | 恢复逻辑没校验订阅是否仍存在；旧断点（podcast-play）没清 | 看 `podcast-play` 的 podId 是否还在 `podcasts` 列表里；见案例 D |

---

## 2. 架构速览（为什么会「换个 DSH 版本就不通用」）

### 浏览器版（`dsh web`）

- 页面、插件接口、媒体都在**同一个 HTTP origin**（如 `http://127.0.0.1:3080`）。
- 媒体用根相对地址 `/dsh-music-plus/<id>` 即可，同源、自动带 cookie、Range 正常。
- 没有额外的 Host/Origin 栅栏。

### 桌面版（DSH Desktop / Electron）

- 页面跑在自定义协议 **`dsh-app://app`** 下；不是 `http://127.0.0.1`。
- Electron 主进程 `protocol.handle('dsh-app', …)` 把非静态请求转发给本地 Host：
  `protocol.handle` → `forwardWebRequest(request, hostUrl, hostCookie)`。
  - 转发时：注入鉴权 cookie、删掉 `origin` / `cookie` / `sec-fetch-site`；
  - **响应里会剥掉 `content-length`**（以及其他逐跳头，在 `WITHHELD_RESPONSE_HEADERS` 里）。
- 因此：
  - 插件 JSON 接口（相对地址 `dsh-app://app/dsh-music-plus/...`）经代理走 → **带 cookie、能正常返回**，所以界面显示正常。
  - 媒体若也走代理 → 能有声，但**可能不可 seek**（`audio.seekable` 为空，因为长度信息被剥掉）。
  - 要 seek → 桌面 SDK 在 `globalThis.__DSH_TRANSPORT__.streamBaseUrl` 给出真实本地 HTTP origin
    （`http://127.0.0.1:<随机端口>`），媒体改走它直连 Host，Range/长度信息完整。
    这是**跨源**请求：`<audio crossorigin="anonymous">` + Host 媒体路由要回 `Access-Control-Allow-Origin`；
    而**电台/播客的外站地址绝不能加 crossOrigin**（没开 CORS 的源会直接放不出声）。

### DSH 0.2.x 与 0.3.x 的关键差异

| 版本 | webServer 路由鉴权 | 请求栅栏 |
|---|---|---|
| **0.2.0-rc.2**（2026-09） | 无（插件路由可匿名访问） | 无 |
| **0.3.0-rc.2+**（2026-12 起） | 路由默认 `auth: 'required'`；注册时可传 `auth: 'anonymous' \| 'required' \| 'deny'` 或选择器函数 | 所有请求先过 Host/Origin 栅栏：`Origin` 必须是同源 **http(s) authority**；带 `dsh-app://app` 直接 **403** |

---

## 3. 已发生的案例记录

### 案例 A（通用）— 恢复态点 ▶ 不播放 + 长歌名被频谱遮挡（`1c7f86f`，2026-09-30）

- **现象**：打开应用后，之前暂停的曲目在播放条上显示，但点 ▶ 没反应；点下一首才正常。
- **根因 1**：恢复态的 `<audio>` 没有 `src`（恢复时刻意不碰媒体元素）。旧代码把「设置 src」放在
  `restoredMusicPos > 0` 的分支里：
  - 暂停点为 0 → 永远不设 src，`play()` 在无源元素上被拒绝且被静默吞掉；
  - 另外 `audio.load()` 之后**同一轮同步**设置 `currentTime` 会作废这次资源加载（Chromium），
    `play()` 的 promise 一直挂起。
- **修复**：播放前**无条件**确保 `src` 已设置；断点 seek 延后到 `loadedmetadata` / `canplay`
  （`pendingResumeSeek`）。见 `lib/client.js` 的 `togglePlay` / `applyPendingResumeSeek`。
- **根因 2（布局）**：歌名被 `max-width:36%` 卡死；且 `inline-flex` 容器上的 `text-overflow: ellipsis`
  对匿名 flex 子项不生效，长名字被硬切，切口紧挨频谱，看起来像「被频谱挡住」。
- **修复**：频谱画布移进右侧控制组紧贴时长；歌名 `flex:1` 吃满剩余宽度，新增
  `.dsh-music-bar-name-text` 承载真正的省略号。
- **教训**：这跟 DSH 版本无关，但只要怀疑「点 ▶ 不播」，就同时查：① `audio.src` 是否为空；
  ② 是否在 `load()` 同一轮 seek；③ 控制台报的到底是 `NotSupportedError` 还是自动播放拦截。

### 案例 B（桌面版）— 能从头播，但断点续播 / 拖进度条静默失效（`5b7ae22`，2026-09-30）

- **现象**：浏览器版正常；换 Electron 桌面版后能播，但总是从 0 开始，断点续播无效。
- **根因**：桌面版页面在 `dsh-app://app`，插件请求经 `forwardWebRequest` 转发；该转发剥掉
  **`content-length`**。Chromium 拿不到媒体总长度 → `audio.seekable` 为空 → 设置 `currentTime`
  **静默失效**（不抛错、不报错）。（Host 自己的 Range 实现没问题：实测 `bytes=0-`、闭合区间、
  开放式区间都规范返回 206 + `Content-Range`。）
- **修复**：
  - `lib/client.js`：`streamBase()` / `mediaUrl()` / `setMediaSrc()`——桌面版把根相对媒体地址改写为
    `__DSH_TRANSPORT__.streamBaseUrl` 直连 Host；浏览器无此全局，行为保持原样；
  - 本机媒体跨源：`crossOrigin="anonymous"`；Host 媒体路由回 `ACAO`（`MEDIA_CORS_HEADERS`）；
  - CORS 失败时允许不带 `crossOrigin` 降级重试一次；
  - 电台/播客的外站地址**不加** `crossOrigin`。
- **教训**：区分「不能播」和「能播但不能 seek」。后者重点查 `content-length` / `audio.seekable`，
  而不是 Range 处理代码。

### 案例 C（桌面版 + DSH 升级）— DSH 0.3.0-rc.2 后列表正常、点播放没反应（`2db3f86`，2026-12-14）

- **现象**：界面/列表显示正常，按播放键不能播放选中的音乐。
- **根因**：桌面版升级到 **0.3.0-rc.2**（应用 44.11.5）。0.3.0 给 `webServer` 路由加了**默认
  `auth: 'required'`**，且所有请求先过 **Host/Origin 栅栏**（`isTrustedApiRequest`）：
  - 媒体按案例 B 走直连 `http://127.0.0.1:<port>`（为了 seek），属于跨源请求；
  - `crossOrigin="anonymous"` **不带 cookie** → Host 返回 **401**；
  - 带 `Origin: dsh-app://app` 还会被栅栏判 **403**（栅栏只接受同源 http(s) authority）；
  - 于是音频加载失败，表现为「点播放没反应」。而 JSON 走 `dsh-app://app` 代理带 cookie → 界面正常。
- **修复**（`lib/index.js`）：
  - 新增 `webserver/request` 中间件（它早于路由匹配与鉴权运行）：**只对**「媒体 GET/HEAD
    （`/dsh-music-plus/<数字>` 或 `/dsh-music-plus/file`）+ `Origin: dsh-app://app`」的请求，
    清掉 `origin` / `sec-fetch-site`，并在同一个 headers 对象上打一个进程内 **Symbol 标记**
    （网络请求无法伪造）；
  - `ctx.webServer.register({…, auth: routeAuth })`：只对带该标记的媒体请求返回 `anonymous`；
    **其余接口（配置、歌单、电台管理…）、其它来源、非 GET/HEAD 一律保持 `required`**；
  - 浏览器版（无 `__DSH_TRANSPORT__`）与 0.2.x 行为不变（`ctx.on` 有 typeof 保护）。
- **教训**：DSH 升级后先查「路由鉴权 / 请求栅栏」这类新规则；`webserver/request` 是早于鉴权的
  中间件入口，`webServer.register` 的 `auth` 是每路由策略。不要把整条前缀路由直接放开 anonymous。

### 案例 D（面板崩溃 / 误恢复）— 退订播客后控制面板打不开，重启后恢复成已退订的播客

- **现象 1**：在播客页打开某个订阅的详情（`activeId` 指向它），点该订阅的「退订」后，整个控制
  面板再也打不开（列表按钮点了没反应）。
- **根因 1**：`PodcastPanel` 渲染时判断的是 `activeId === null ? 聚合视图 : 详情视图`，但退订成功后
  `podcasts` 已移除该订阅，`activePod` 变成 `null`、`activeId` 还是旧 id，渲染进入详情分支读取
  `activePod.id` 直接抛 `TypeError: Cannot read properties of null (reading 'id')`。React 子树崩溃，
  面板失效。`useEffect` 里重置 `activeId` 的代码发生在渲染之后，救不了这次渲染。
- **现象 2**：重启 Harness 后，明明之前是本地音乐，却被恢复成一个已经退订的播客（「网络电台」）；
  退订后若还播放该播客的旧队列，播放条还会显示已退订的内容。
- **根因 2**：两处都没有校验订阅是否仍存在：
  1. `lib/index.js` 的 `/podcasts/remove` 只删了订阅列表，没有清 `dsh-music-plus-podcast-play.json`
     里该播客的断点；
  2. `lib/client.js` 的 `restorePodcastPlayback` 只看保存下来的 `queue`（即使播客已退订也能恢复），
     `loadTracks` 用 `playTs >= locTs` 直接把它当作恢复成功，于是本地音乐断点也被跳过。
  另外退订当前正在播放的播客时，客户端没有停止播放 / 清理 `podcastQueue`、`scope`。
- **修复**：
  - `PodcastPanel`：渲染判断改为 `activePod === null`（无当前订阅时回退「全部」聚合视图）；退订时先
    `setActiveId(null)`；
  - `apiPodcastRemove`：退订成功后清理属于该播客的 `podcastQueue` / `podcastQueueSource` / `scope`，
    若正在播放则 `stop()`，并清掉 `PREF_PLAYBACK` 中指向它的记录；
  - `restorePodcastPlayback`：先确认该 `podId` 仍在 `/dsh-music-plus/podcasts` 订阅列表中，否则返回
    `false`（`loadTracks` 改 `await`，失败就继续走本地音乐的 `restoreLatest`）；
  - Host `/podcasts/remove`：同步清掉 `podcast-play` 中该播客的断点。
- **教训**：
  - 「当前选中项」是组件状态，但列表数据会异步变化——渲染时必须对 `activeX === null` 做兜底，
    不能只依赖 `useEffect` 事后重置；
  - 任何「恢复上次状态」功能，都要校验它引用的对象仍然存在（订阅/歌单/曲目都是如此），
    否则旧状态会盖过新状态；
  - 删除动作要级联清理关联的断点记录。
- **回归测试**：`test/client.test.js` 新增「退订当前查看的播客不会让播放面板崩溃」「已退订播客的旧断点
  不再恢复，继续恢复本地音乐」；`test/index.test.js` 新增「退订播客会一并清掉续播断点」。

---

## 4. 排查步骤（照着做）

### 第 0 步：确认形态与版本

- **浏览器版**：地址是 `http://127.0.0.1:3080` 之类（`dsh web`），没有 `dsh-app://`。
- **桌面版**：Electron 应用；DSH 版本看：

  ```powershell
  $root = Join-Path $env:LOCALAPPDATA 'Programs\DeepSeek Harness'
  $env:ELECTRON_RUN_AS_NODE = '1'
  & "$root\DeepSeek Harness.exe" -e "console.log(JSON.parse(require('fs').readFileSync(process.argv[1],'utf8')).version)" "$root\resources\app.asar\dsh\package.json"
  ```

  0.3.0-rc.2 会打印 `0.3.0-rc.2`；0.2.x 打印 `0.2.0-rc.2`。
- 确认当前使用的 profile：桌面版是 `~/.dsh/profiles/desktop`；浏览器版通常是 `web`。
  桌面版 profile 由 Electron 独占，**必须用桌面版自带的 CLI 安装/卸载**（见 README 的「2b」）。

### 第 1 步：界面是否正常，缩小到 API/媒体

- 菜单、播放条、曲库列表能显示 → 客户端 bundle 加载成功、JSON 接口通（走 dsh-app 代理自带 cookie）。
- 问题集中在「播放」：重点看媒体请求和 `<audio>` 元素（第 3 步）。

### 第 2 步：直连 Host 端口探状态码

从当前 DSH Web GUI 地址取端口（桌面版每次启动端口随机；用当前 URL 的端口）：

```powershell
node -e "const b='http://127.0.0.1:<当前端口>'; (async()=>{for(const p of ['/dsh-music-plus/manifest','/dsh-music-plus/0']){for(const [l,h] of [['无头',{}],['Origin dsh-app',{Origin:'dsh-app://app'}]]){const r=await fetch(b+p,{headers:h});console.log(p,l,r.status)}}})()"
```

- 无 cookie 得 **401**、带 `Origin: dsh-app://app` 得 **403** → **0.3.0 鉴权/栅栏生效**，且当前媒体是
  直连 127.0.0.1；需要本插件的 `webserver/request` 中间件 + `auth` 选择器（案例 C 的修复）。
- 都是 **200** → 旧版（0.2.x）或路由公开；排查方向转到媒体地址/seek。
- 注意：从命令行直接探测本来就没有 cookie，**401 不等于插件坏了**；它是判断「是否被路由鉴权拦住」的方法。

### 第 3 步：在桌面版 DevTools 里看 `<audio>`（最直接）

桌面版按 `Ctrl+Shift+I` 打开开发者工具 Console，执行：

```js
const a = document.querySelector('audio')
({
  src: a.src,
  crossOrigin: a.crossOrigin,
  readyState: a.readyState,
  networkState: a.networkState,
  error: a.error && a.error.code,
  seekable: a.seekable.length ? a.seekable.end(0) : 0,
  duration: a.duration,
  currentTime: a.currentTime
})
```

判断：

- `src` 是 `http://127.0.0.1:<port>/dsh-music-plus/...` → 走了 streamBaseUrl 直连（桌面预期路径）；
  若是相对地址 / `dsh-app://app/...` → 走了桌面代理（可能不可 seek）。
- `error.code === 4`（MEDIA_ERR_SRC_NOT_SUPPORTED）且 Network 里对应请求 401/403 → 鉴权/栅栏问题。
- `seekable === 0` → 媒体不可 seek（案例 B 的方向：长度信息丢失）。

### 第 4 步：验证 Host 的 Range 本身是否正常

```powershell
node -e "const u='http://127.0.0.1:<当前端口>/dsh-music-plus/0'; (async()=>{for(const [l,rng] of [['无 Range',null],['bytes=0-','bytes=0-'],['bytes=100000-100100','bytes=100000-100100']]){const h=rng?{Range:rng}:{};const r=await fetch(u,{headers:h});const b=await r.arrayBuffer();console.log(l,r.status,'CR='+r.headers.get('content-range'),'CL='+r.headers.get('content-length'),'got='+b.byteLength)}})()"
```

- 期望 `bytes=0-` 返回 **206** + `Content-Range: bytes 0-…/总长`，闭合区间返回 206 + 正确长度。
- 如果这里都正常，但页面上仍不能 seek → 问题在「页面发出的媒体请求是否被代理/鉴权影响」，而不是 Range 实现。

### 第 5 步：读桌面版/宿主源码确认机制（不要猜）

桌面版 asar 里可直接用 Electron 当 Node 读文件（`ELECTRON_RUN_AS_NODE=1`）。相关位置：

| 文件 | 内容 |
|---|---|
| `resources/app.asar/lib/main.js` | `protocol.handle` / `forwardWebRequest` / `WITHHELD_RESPONSE_HEADERS` / `registerSchemesAsPrivileged`（`stream: true`）/ `streamBaseUrl` 的 boot IPC |
| `.../dsh/node_modules/@deepseek-ai/dsh-web-frontend/dist/assets/index-*.js` | 注入 `globalThis.__DSH_TRANSPORT__ = { ownsHost: true, streamBaseUrl }` |
| `.../dsh/node_modules/@deepseek-ai/dsh-host-webserver/lib/index.js` | `register(route)`、`authPolicy`、`authorize`、`webserver/request` 的顺序（中间件早于路由与鉴权） |
| `.../dsh/node_modules/@deepseek-ai/dsh-client-connection/lib/index.js` | `webserver/authorize` 监听 + `isTrustedApiRequest`（Host/Origin 栅栏：Origin 必须是同源 http(s) authority，`sec-fetch-site: cross-site` 拒绝） |

排查思路固定为：**先确认页面源（浏览器 http://127.0.0.1 vs 桌面 dsh-app://app）→ 再确认请求是
经代理还是直连 → 再看该版本对路由鉴权/请求栅栏的规则 → 最后才怀疑插件自身逻辑。**

### 第 6 步：修复原则 / 不要做什么

- 不要把整个 `/dsh-music-plus` 前缀直接改成 anonymous；只对受信任桌面页面源的**媒体 GET/HEAD**放行。
- 不要给外站媒体（电台 / 播客）设置 `crossOrigin`；没开 CORS 的源会直接放不出声。
- 不要依赖跨源媒体带 cookie（`crossOrigin="anonymous"` 本来就不带 cookie）。
- 任何 **Host** 改动要**完整重启桌面应用**才生效（Host 进程启动时加载）；纯客户端改动可刷新页面/HMR。
- 修复后补回归测试：
  - Host：用 fake ctx 捕获 `webserver/request` 中间件和 `route.auth`，覆盖「媒体放行 / 其它接口 required /
    外来源 required / Origin 不被改写」；
  - Client：jsdom 下检查 `audio.src` 是否是 `streamBaseUrl` 绝对地址、`crossOrigin` 是否只在本机媒体上开启。
- 版本再次升级后先重新跑第 0～5 步：如果 DSH 改了栅栏规则、允许 `dsh-app://app`、或桌面版不再剥
  `content-length`，上面的适配可能需要调整。

---

## 5. 版本 / 提交对照

| 插件提交 | 日期 | 适配的 DSH | 要点 |
|---|---|---|---|
| `1c7f86f` | 2026-09-30 | 通用 | 恢复态先确保 src；断点 seek 延后到元数据就绪；长歌名布局修复 |
| `5b7ae22` | 2026-09-30 | 桌面版 0.2.x | 媒体直连 `__DSH_TRANSPORT__.streamBaseUrl`（否则不可 seek）；`crossOrigin` + ACAO；外站不加 crossOrigin |
| `2db3f86` | 2026-12-14 | 桌面版 0.3.0+（兼容 0.2.x/浏览器） | `webserver/request` 中间件仅对桌面源媒体 GET/HEAD 放行匿名；路由 `auth` 选择器只认进程内标记；其余保持 required |
