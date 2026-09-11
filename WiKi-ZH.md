# ☁️ CF-KVR2-NetworkCloud 完整文档

> 一个文件，一个 Worker，一个属于你自己的云。

本手册涵盖从部署、使用、WebDAV 挂载、API 调用到二次开发的完整内容。基于 Cloudflare Workers + R2 + KV 的个人网盘，单文件约 3400 行，零构建零服务器。

**在线体验** → [cloud.bjhr.space](https://cloud.bjhr.space) ｜ **源码** → [GitHub](https://github.com/BlueDriftHK/CF-KVR2-NetworkCloud) ｜ **许可** AGPL-3.0

---

## 目录

- [一、项目简介](#一项目简介)
- [二、快速部署](#二快速部署)
- [三、功能使用指南](#三功能使用指南)
- [四、WebDAV 挂载](#四webdav-挂载)
- [五、API 参考](#五api-参考)
- [六、常见问题](#六常见问题)
- [七、开发指南](#七开发指南)
- [八、更新日志](#八更新日志)

---

## 一、项目简介

### 为什么做这个

市面上的网盘要么贵（iCloud 200GB 要 ¥21/月），要么慢（国内某盘限速到 KB/s），要么不放心（你的照片别人也能看）。

Cloudflare 免费层给你：

| 资源 | 免费额度 |
|------|----------|
| Worker 请求 | 10 万次/天 |
| R2 存储 | 10 GB |
| R2 写入操作 | 100 万/月 |
| R2 读取操作 | 1000 万/月 |
| 出口流量 | **$0**（R2 无出口费） |
| KV 读取 | 10 万/天 |

个人使用绑绑有余。全球 300+ 边缘节点，从东京到纽约都是毫秒级响应。数据完全在你手里——没人审查、没人限速、没人删你文件。

**适合场景：** 个人文件备份、跨设备同步、给家人分享照片、WebDAV 挂载当本地盘、代码项目存档、临时文件交换。

### 核心特性

- 📁 完整文件管理：上传、下载、预览、编辑、版本控制
- 🔗 灵活分享：链接分享、上传链接、文件夹加密、访问令牌
- 🎵 媒体增强：音乐播放、图片幻灯片、视频截图、PDF/Markdown 预览
- 🛡️ 客户端加密：AES-256-GCM，服务端零知识
- 🔌 WebDAV 协议：挂载为本地磁盘
- 🎨 Apple 风格 UI：深色/浅色主题、中英双语、移动端适配
- ⚡ 性能优化：图片压缩、上传去重、并行读取、DO 缓存

### 技术栈

| 层级 | 技术 |
|------|------|
| 运行时 | Cloudflare Workers (V8 isolates) |
| 存储 | R2（文件）+ KV（元数据）+ Durable Objects（可选缓存） |
| 前端 | 原生 HTML/CSS/JS，内联在 Worker 里 |
| CDN 库 | marked / highlight.js / PDF.js / Chart.js / ExifReader / QRCode.js |

---

## 二、快速部署

全程在 Cloudflare 网页控制台完成，约 5 分钟，不需要本地环境。

### 前提条件

- 一个 [Cloudflare 账号](https://dash.cloudflare.com/sign-up)（免费注册）
- 可选：一个托管在 Cloudflare DNS 的域名（没有也能用 Workers 子域）

### Step 1 — 创建 R2 存储桶

R2 用来存放实际的文件。

1. 登录 Cloudflare Dashboard
2. 左侧菜单点 **R2 Object Storage**
3. 点 **Create Bucket**
4. 名称填 `drive`，点创建

### Step 2 — 创建 KV 命名空间

KV 用来存元数据（目录索引、会话、标签等）。

1. 左侧菜单点 **Workers & Pages** → 顶部切到 **KV** 标签
2. 点 **Create namespace**
3. 命名空间名填 `STORE`，点创建

### Step 3 — 创建 Durable Object（可选）

DO 用来加速目录操作和原子用量统计。**不配也能正常跑**，系统会自动降级到纯 KV 模式。

如果要配，需要用 `wrangler` CLI：

```toml
# wrangler.toml
[durable_objects]
bindings = [{ name = "DIR", class_name = "DirStore" }]

[[migrations]]
tag = "v1"
new_classes = ["DirStore"]
```

### Step 4 — 创建 Worker 并粘贴代码

1. 左侧菜单点 **Workers & Pages**
2. 点 **Create application** → **Create Worker**
3. Worker 名字填 `cloud`，点创建
4. 点 **Edit Code**，删除编辑器里所有默认代码
5. 把 `_workers.js` 的完整内容粘贴进去
6. 点右上角 **Deploy**

### Step 5 — 配置 Bindings

Worker 详情页 → **Settings** → **Bindings** → **Add**：

| 类型 | 变量名 | 绑定到 |
|------|--------|--------|
| R2 Bucket | `DRIVE` | Step 1 创建的 bucket |
| KV Namespace | `STORE` | Step 2 创建的 namespace |
| Durable Object | `DIR` | Step 3 的 DO（可选） |

> ⚠️ 变量名必须完全一致（区分大小写）：`DRIVE`、`STORE`、`DIR`。每次添加 binding 后都要点 Deploy 才生效。

### Step 6 — 设置环境变量

**Settings** → **Variables and Secrets** → **Add**：

| 变量名 | 类型 | 值 | 说明 |
|--------|------|----|------|
| `DRIVE_PASSWORD` | Secret | 你的密码 | **必须设置**，登录用 |
| `DRIVE_TITLE` | Variable | 我的网盘 | 可选，页面标题 |
| `DRIVE_LOGO` | Variable | ☁️ | 可选，左上角图标 |

### Step 7 — 绑定域名（可选）

默认部署后会给你一个 `xxx.workers.dev` 子域。想用自己的域名：

1. **Settings** → **Domains & Routes** → **Add** → **Custom Domain**
2. 填 `drive.yourdomain.com`，Cloudflare 自动配好 DNS 和 SSL

### Step 8 — 定时清理（推荐）

**Settings** → **Triggers** → **Cron Schedules** → 添加 `0 3 * * *`（每天 UTC 3 点清理超期回收站文件）。

### ✅ 完成并验证

打开域名，输入密码登录，测试：

1. 上传一个文件 → 成功说明 R2 + KV 绑定正常
2. 刷新看文件还在 → 目录索引正常
3. 看右下角用量条 → 显示已用空间说明统计正常

### Wrangler CLI 部署（进阶）

```bash
npm install -g wrangler
wrangler login
wrangler r2 bucket create drive
wrangler kv:namespace create STORE   # 记下返回的 id
# 配置 wrangler.toml（补上 kv id）
wrangler secret put DRIVE_PASSWORD
npx wrangler deploy
```

```toml
[[kv_namespaces]]
binding = "STORE"
id = "你的-kv-id"
```

---

## 三、功能使用指南

工具栏分三组：**浏览**、**操作**、**管理**。

### 上传文件

四种方式：

1. **点击上传** — 点「上传文件」按钮选文件
2. **拖拽上传** — 把文件或文件夹拖到虚线框
3. **粘贴上传** — 截图后直接 `Ctrl+V`，自动命名 `paste-时间戳.png`
4. **大文件** — 超过 5MB 自动走分片上传，无需干预

上传时自动生成缩略图、压缩超大图片（若开启压缩）、跳过同名同大小重复文件。

### 预览文件

点文件名打开预览弹窗：

| 类型 | 效果 |
|------|------|
| 图片 | 直接显示，可左右切换浏览同目录图片 |
| 视频 | 内置播放器，右下角可截图 |
| 音频 | 进入播放列表模式，自动连播 |
| 文本/代码 | 语法高亮显示 |
| Markdown | 点「渲染」切换成排版视图 |
| PDF | 在线渲染（最多 50 页） |

预览时快捷键：`←` `→` 切换文件，`Esc` 关闭。

### 编辑文本文件

文本文件预览时点「编辑」，改完点「保存」。每次保存自动保留旧版本，点「历史」可查看和回滚（最多 5 个版本）。

### 目录管理

- **新建文件夹** — 顶部输入框填名字，点 `＋`
- **进入文件夹** — 点文件夹名，或用面包屑/侧栏树导航
- **重命名** — 点行内「改名」按钮，或选中后按 `F2`
- **移动** — 点「移动」选目标，或直接拖文件到侧栏目录树
- **删除** — 点「删除」（进回收站），或选中后按 `Delete`

### 批量操作

勾选多个文件（或 `Ctrl+A` 全选），顶部出现批量工具栏：批量删除、批量下载、批量重命名（`{n}` 序号、`{d}` 日期，如 `{n}_{d}` → `1_2026-09-11.jpg`）。

### 搜索

顶部搜索框输入关键词回车，全局搜索所有目录。`Ctrl+F` 快速聚焦。

### 收藏与最近

点文件行星星图标收藏，工具栏「收藏」看收藏列表；「最近」自动记录最近打开的文件。

### 标签系统

点文件行 🏷 按钮（或右键「标签」）打标签，支持自定义颜色。侧栏「标签」区点某标签可筛选。工具栏「标签」打开标签管理面板。

### 打包下载 / 解压

- **📦 打包** — 把当前文件夹打包成 ZIP 下载（并行读取，最多 200 文件 / 50MB）
- **解压** — ZIP 文件行出现「解压」按钮，点一下解压到当前目录

### 分享链接

点文件行「分享」：设有效天数 + 最大访问次数（0=不限）+ 可选密码。生成后自动复制链接并显示二维码。

### 上传链接（传链）

点工具栏「🔗 传链」，生成上传页面链接。别人打开即可往你的当前文件夹上传，**不需要登录**。可设有效期和最大上传数。

### 文件夹加密

进入要加密的文件夹，点「🔒 密码」设密码。之后访问该文件夹都要先解锁。留空则移除。

### 客户端加密

点工具栏「🔐 加密」或右键文件选「加密」：输入密码 → 浏览器内 AES-256-GCM 加密 → 上传为 `原名.enc`。解密同理。

> ⚠️ 密码丢了无法恢复，服务端也解不开（零知识设计）。

### 文件备注

点文件行 📝 按钮给文件写文字说明，存在 KV 里。

### 图片压缩开关

点工具栏「🗜 压缩」切换。开启后上传超过 2048px 的图片在浏览器自动缩放压缩。

### 管理面板（⚙ 展开）

点工具栏「⚙ 管理」展开第二行：📊 统计（用量环形图）、📋 日志（最近 200 条操作）、📋 重复（按 hash 查重复）、🔑 令牌（创建访问令牌）、🌐 WebDAV（端点信息）。

### 回收站

点「🗑 回收站」，删除的文件都在这里，可恢复或彻底删除。默认 30 天后自动清理（需配定时任务）。

### 视图与主题

右上角：「网格」切换布局、🌗 循环深色/浅色/跟随系统、EN/中文切换语言。偏好存 localStorage。

### 右键菜单

文件上点右键：下载 / 分享 / 标签 / 备注 / 加密 / 历史 / 重命名 / 移动 / 删除。

---

## 四、WebDAV 挂载

把网盘挂载成本地磁盘，像访问 U 盘一样访问云端文件。

### 第一步：创建访问令牌

1. 登录网盘 → 点「⚙ 管理」→ 点「🔑 令牌」
2. 输入名字，选权限（Read 只读 / Read+Write 读写）
3. 点 `＋` 创建，**复制生成的 Token**（只显示一次）

### 第二步：配置客户端

| 参数 | 值 |
|------|----|
| URL | `https://你的域名/dav/` |
| 认证方式 | **Bearer Token** |
| Token | 第一步复制的那个 |

> ⚠️ 认证方式是 Bearer Token，不是用户名密码。

**Raidrive（推荐，跨平台）：** Add Connection → WebDAV → URL 填 `https://你的域名/dav/` → 在 Headers 加 `Authorization: Bearer 你的Token` → 挂载。

**macOS Finder：** 前往 → 连接服务器（`⌘K`）→ `https://你的域名/dav/`（原生不支持 Bearer，需第三方）。

**Cyberduck：** 打开连接 → WebDAV → 服务器填域名，路径填 `/dav/`。

### 支持的操作

| 操作 | 方法 | 支持 |
|------|------|------|
| 浏览目录 | PROPFIND | ✅ |
| 下载文件 | GET | ✅ |
| 上传文件 | PUT | ✅ |
| 创建文件夹 | MKCOL | ✅ |
| 删除 | DELETE | ✅ |
| 重命名/移动 | MOVE | ⬜ 未实现 |

### 安全说明

Token 泄露 = 别人能访问你的文件，随时可在「🔑 令牌」面板删除撤销。建议不同设备用不同 Token，只读场景用 Read 权限。所有 WebDAV 操作都记入活动日志。

---

## 五、API 参考

### 认证

**方式一：Session Token**

```bash
curl -X POST https://你的域名/api/login -F "password=你的密码"
# 返回 {"token":"xxxxx","ok":true}
curl "https://你的域名/api/list?path=/&token=xxxxx"
```

**方式二：Access Token** — 在令牌面板创建，同样通过 `?token=` 传递。

### 通用状态码

| 码 | 含义 |
|----|------|
| 200 | 成功 |
| 401 | 未认证 |
| 404 | 不存在 |
| 409 | 冲突 |
| 413 | 超大小限制 |
| 423 | 文件夹锁定 |
| 500 | 内部错误 |

### 端点总览

| Method | Endpoint | 说明 |
|--------|----------|------|
| POST | `/api/login` | 登录（multipart，字段 password） |
| GET | `/api/list?path=&size=1` | 列目录 |
| POST | `/api/upload?path=` | 上传（multipart：file/thumb/relPath） |
| GET | `/api/download?path=` | 下载 |
| GET | `/api/preview?path=` | 预览（inline） |
| GET | `/api/thumb?path=` | 缩略图 |
| POST | `/api/save?path=` | 保存文本（body 纯文本） |
| DELETE | `/api/delete?path=` | 删除（进回收站） |
| PUT | `/api/rename` | 重命名 `{path,newName}` |
| PUT | `/api/move` | 移动 `{path,target}` |
| POST | `/api/batch-delete` | 批量删 `{paths:[]}` |
| POST | `/api/batch-rename` | 批量重命名 `{paths,pattern}` |
| POST | `/api/mkdir?path=` | 建目录 `{name}` |
| GET | `/api/tree` | 目录树 |
| GET | `/api/search?q=&path=` | 搜索 |
| GET | `/api/usage` | 用量 |
| POST | `/api/recalc-usage` | 重算用量 |
| GET | `/api/stats` | 综合统计 |
| GET | `/api/duplicates` | 重复检测 |
| POST | `/api/share` | 创建分享 `{path,days,max,password}` |
| POST | `/api/upload-link-create` | 上传链接 `{path,days,max}` |
| POST | `/api/folder-pass` | 设/移除密码 `{path,password}` |
| POST | `/api/unlock` | 解锁 `{path,password}` |
| GET | `/api/versions?path=` | 历史版本 |
| POST | `/api/versions/restore` | 恢复版本 `{path,ts}` |
| POST | `/api/tag` | 设标签 `{path,tags:[{name,color}]}` |
| GET | `/api/tags[?filter=名]` | 标签列表/筛选 |
| GET/POST | `/api/note` | 文件备注 |
| GET/POST | `/api/recent` | 最近文件 |
| GET/POST | `/api/favs` `/api/fav` | 收藏 |
| GET | `/api/trash` | 回收站列表 |
| POST | `/api/restore?name=` | 恢复 |
| DELETE | `/api/purge?name=` | 彻底删除（ALL=清空） |
| POST | `/api/chunk-init` | 分片初始化 `{fileName,totalSize,hash,path}` |
| POST | `/api/chunk-upload/{id}/{idx}` | 上传分片 |
| POST | `/api/chunk-complete` | 完成组装 `{uploadId}` |
| GET/POST/DELETE | `/api/tokens` | 令牌管理 |
| GET | `/api/log` | 活动日志 |

分享访问端点（无需认证）：`/s/<token>/`、`/s/<token>/data`、`/s/<token>/dl`、`/s/<token>/pv`。

### 完整示例：curl 上传并分享

```bash
DOMAIN="https://cloud.bjhr.space"
TOKEN=$(curl -s -X POST $DOMAIN/api/login -F "password=mypass" | jq -r .token)
curl -X POST "$DOMAIN/api/upload?path=/&token=$TOKEN" -F "file=@report.pdf"
curl -s -X POST "$DOMAIN/api/share?token=$TOKEN" -H "Content-Type: application/json" \
  -d '{"path":"/report.pdf","days":7,"max":0,"password":""}' | jq -r .url
```

---

## 六、常见问题

### 部署报错

**Error 1101 / Worker threw exception** — 打开 Dashboard → Workers → Observability → Logs 看具体异常。常见原因：Binding 名字不对（必须 `DRIVE`/`STORE`/`DIR`）、没设 `DRIVE_PASSWORD`、R2/KV 没绑定。

**登录后一直转圈 / 界面空白** — 按 `F12` 看控制台红色错误。多半是某个 CDN 库加载失败，但代码有防护一般不会崩。

**上传报错 423 Locked** — 目标文件夹设了密码，先解锁或传到没加密的目录。

### 存储与配额

**免费版够用吗？** 10GB + 10万请求/天，日常存文档照片够用。

**用量显示不准？** KV 索引和 R2 实际对象可能漂移，点用量条右边 **↻** 重新统计。

**R2 真的没出口费？** 对，这是它比 S3 便宜的核心。只按存储和读写次数计费。

### 功能问题

**忘记登录密码？** 去 Dashboard 改 `DRIVE_PASSWORD` 值重新部署，旧 session 失效。

**忘记文件夹密码？** 去 KV → STORE → 搜 `dirpass:` 删掉对应项。

**加密文件忘记密码？** 无法恢复，零知识设计。

**分享链接打不开？** 检查是否过期或超次数（访问计数在打开页面就 +1，不只是下载）。

**打包报 Empty folder？** 目录里只有被过滤的文件，或 KV 索引漂移，先点 ↻ 重算。

**WebDAV 挂载后上传的文件界面看不到？** 刷新页面，正常应立即出现。

### 数据与安全

**怎么备份？** R2 控制台直接下载，或 WebDAV 挂载后 rsync，或 API 批量下载。

**数据在哪个国家？** R2 bucket 创建时选区域，存储固定在 bucket 所在区域。

**别人能看我文件吗？** 不能，所有操作都要 token 认证，加密文件连服务端都解不开。

### 开发相关

**支持多用户吗？** 当前单密码模式，共享同一空间。可用只读令牌实现「分享访问」，但无独立用户隔离。

**为什么用 AGPL？** fork 后部署给别人用必须开源修改版，纯自用不受限。

---

## 七、开发指南

### 代码结构

单文件 `_workers.js`（约 3400 行）按顺序组织：

```
├── 常量定义              SESSION_TTL / THUMB_PREFIX / VERSIONS_PREFIX
├── Helpers               json() html() randToken() normPath() sanitizeName() escHtml()
├── Durable Object        class DirStore —— 目录缓存 + 用量原子计数
├── Dir 访问层            getDir/putDir/upsert/rename/find/destroy/getUsage/addUsage
│                         （DO 优先，3s 超时降级 KV）
├── Auth / Lock           checkAuth makeSession isPathLocked guard
├── API Handlers          handleLogin/List/Upload/Download/Delete/Rename/Move/Share/Zip...
├── Tag / Note / Log      标签、备注、活动日志、令牌
├── Chunked Upload        handleChunkInit/Upload/Complete/Status
├── ZIP / Unzip           crc32 buildZip parseZip handleZip handleUnzip
├── WebDAV                handleWebDAV —— PROPFIND/GET/PUT/DELETE/MKCOL
├── Frontend              function page(env) —— 返回整个 HTML 模板（内联 CSS+JS）
└── Router                export default { fetch(), scheduled() }
```

### 关键设计模式

**1. 存储三层抽象** — 目录读写走 `getDir()`/`putDir()`，内部先试 Durable Object，超时或没配则降级 KV。DO 是可选加速层。

**2. KV 作为 JSON 数据库** — 元数据全用 KV 存 JSON，key 用前缀区分：`dir:`（目录索引）、`session:`、`share:`、`tags:`、`note:`、`dirpass:`、`meta:`（全局元数据）。

**3. 前端是模板字符串** — `page(env)` 返回巨大模板字符串（反引号），内含完整 HTML+CSS+JS。**注意**：模板里的 `${}` 插值只能用服务端变量（如 `brand.title`），绝不能用客户端变量（如 `lang`），否则 ReferenceError 崩 Worker。客户端动态内容一律在 `<script>` 里用 `getElementById` 更新。

**4. 认证走 URL token** — 客户端 JS 无法设服务端可读的 HttpOnly Cookie，所以：服务端生成 token → JSON 返回 → 客户端存 sessionStorage → 每次请求带 `?token=` → 服务端 `url.searchParams.get('token')` 验证。

### 如何加新功能（示例：文件下载计数）

```js
// 1. 后端 handleDownload 里加
const cnt = parseInt(await env.STORE.get('dlcount:' + path) || '0') + 1;
await env.STORE.put('dlcount:' + path, String(cnt));

// 2. 加查询端点
async function handleDownloadCount(env, path) {
  return json({ count: parseInt(await env.STORE.get('dlcount:' + path) || '0') });
}

// 3. Router 注册
if (p === '/api/dlcount') return handleDownloadCount(env, url.searchParams.get('path'));

// 4. 前端调用 api('/api/dlcount?path='+...) 塞进 DOM
```

### 本地开发

```bash
npx wrangler dev    # 起本地模拟环境，访问 localhost:8787，支持热重载
npx wrangler deploy # 测试通过后部署
```

### 代码规范

- 单引号字符串（JS），HTML 属性双引号
- 前端 HTML 拼接用字符串 `+`，不用模板字面量（避免嵌套反引号）
- 所有用户输入拼入 innerHTML 前必须 `esc()`/`escHtml()` 转义（防 XSS）
- 路径操作前必须 `normPath()`（防 `..` 穿越）
- 文件名必须 `sanitizeName()`（过滤非法字符）
- 新增 API 端点记得两端字段名一致

### 常见坑

| 坑 | 说明 |
|----|------|
| 模板插值客户端变量 | 崩 Worker，只能用服务端变量 |
| 内联 onclick 引号 | 单引号包裹属性值时 JS 内部单引号会截断，用 addEventListener + 事件委托 |
| R2 list() 返回对象 | 是 R2ObjectSummary，没有 arrayBuffer()，读内容必须再 DRIVE.get(key) |
| KV 大 value | 单 value 上限 25MB，目录索引过大要分片或走 R2 |
| CDN 脚本阻塞 | 所有 `<script src>` 必须加 defer，否则国内加载慢卡白屏 |
| 变量作用域 | 往已有函数插代码，确认变量在该函数 scope 内 |

### 贡献

欢迎 PR！fork 后修改，提 PR 前：遵循现有代码风格、本地 `wrangler dev` 测试通过、更新更新日志、大改动先开 Issue 讨论。

### 延伸阅读

- [Cloudflare Workers 文档](https://developers.cloudflare.com/workers/)
- [R2 文档](https://developers.cloudflare.com/r2/)
- [KV 文档](https://developers.cloudflare.com/kv/)
- [Durable Objects 文档](https://developers.cloudflare.com/durable-objects/)

---

## 八、更新日志

### v5.1 — 2026-09-11

**新增：** WebDAV 协议、多令牌管理、音乐播放列表、图片幻灯片+EXIF、视频帧截图、PDF 在线预览、上传前图片压缩、上传去重、批量重命名 UI、活动日志面板、存储统计图表、树目录拖拽、PWA 支持。

**优化：** 工具栏分组排版、ZIP 并行读取、去重改用轻量列表比对、移除死代码。

**修复：** ZIP 下载崩溃、删除日志变量错误、uploadFiles 括号不匹配、压缩按钮模板插值、日志月份显示 bug。

### v5.0 — 2026-09-11

**新增：** 标签系统完整 UI、Markdown 渲染、代码语法高亮、粘贴上传、键盘快捷键、右键菜单增强、客户端 AES-256-GCM 加密、文件备注、重复文件检测 UI。

**修复：** `fileInput` 元素缺失。

### v4.4

**修复：** 分享链接访问计数覆盖打开页面。**优化：** 工具栏布局精修。

### 核心基线（更早）

R2+KV+DO 三层存储、文件上传下载预览编辑、版本控制、批量操作、搜索/收藏/最近/树、用量统计、分享链接、上传链接、文件夹锁、回收站、ZIP 打包解压、缩略图、Apple 风格 UI、深色/浅色主题、中英双语、移动端适配、定时清理。

### Roadmap

- [ ] 多用户空间（独立文件夹 + 配额）
- [ ] 文件版本 diff 对比
- [ ] 全局内容搜索（搜索文件正文）
- [ ] 移动端手势操作
- [ ] 跨目录批量下载 ZIP
- [ ] 回收站文件预览
- [ ] 分享页自定义样式
- [ ] 国际化扩展（日/韩）

---

<div align="center">

**Made with ☁️ by BlueDriftHK**

[GitHub](https://github.com/BlueDriftHK/CF-KVR2-NetworkCloud) · [X @BlueDriftHK](https://x.com/BlueDriftHK) · [Telegram @BlueDriftHK](https://t.me/BlueDriftHK)

AGPL-3.0 Licensed

</div>
