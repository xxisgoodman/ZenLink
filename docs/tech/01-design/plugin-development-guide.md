# ZenLink 插件开发规范（第三方 / AI 独立开发版）

> 版本：v1.10（2026-12-20）
> 适用宿主：ZenLink Android 0.23.67 及以上，宿主桥 `hostApi = 1`；使用页面弹窗 / 系统通知 / 跨页面事件能力需 0.23.75 及以上
> 目标读者：没有任何 App 源码的第三方开发者或 AI 编程工具。本文包含开发一个可安装 `.zltool` 插件所需的全部信息。
> 默认技术选型：图表使用 [Apache ECharts](https://github.com/apache/echarts)，字体使用 [Maple Font](https://github.com/subframe7536/maple-font)，均需随插件包本地打包。

---

## 1. 插件是什么

ZenLink 插件是一个离线运行的单页 Web 应用，打包成 `.zltool`（实质是 zip 压缩包）。用户可以在 App 的「插件」页右上角通过两种方式安装：

1. **在线安装**：从 ZenLink 的 Gitee 仓库 `plugins/index.json` 读取列表并下载 `.zltool`（Gitee 不可用时 App 自动回退 GitHub 镜像）。
2. **从文件安装**：用户选择手机里的 `.zltool` 文件安装。

安装后的插件由 App 内置的 WebView 外壳全屏打开，通过唯一桥对象 `window.ZenLinkHost` 获取时间、主题、独立存储与文件能力，并可使用系统文件选择/导出/分享、剪贴板复制、轻触感与前台计时器等宿主系统能力；定位、读取文件、保存文件、网络请求、**只读相机状态**、**页面弹窗**、**系统通知**、**跨页面事件**和**插件数据交接**属于**按需申请的可选权限**，必须在 `manifest.json` 中声明，并由宿主在安装/更新时向用户提示、经用户同意后才可用。插件**不写入任何相机参数、不执行 PTP 控制、不访问任意文件系统**；未声明或未获授权的能力保持禁用。

---

## 2. 兼容性与硬性边界

| 项目 | 规则 |
| --- | --- |
| 宿主 API | `hostApi: 1`（不填默认 1；填其他值会被拒绝） |
| 最低宿主版本 | `minHostVersion`，例如 `"0.23.67"`；宿主版本低于它时插件不加载 |
| 权限提示 | `manifest.json` 的 `permissions` 会在安装/更新时以中文清单弹窗提示，用户同意后对应能力才开放；未获同意的能力必须降级可用 |
| 网络 | 默认关闭。声明 `"permissions": ["network"]` 并经用户同意后，才可发起外部 HTTPS 数据请求；未声明/未授权时，除本包虚拟源 `https://zenlink.local/tools/<folder>/...` 外的请求一律被拦截（404）。核心页面、脚本、字体与图表库仍必须打进包内，禁止用 CDN 作为运行依赖 |
| 页面导航 | 禁止。页面内链接点击不会跳转；外链只能调用 `ZenLinkHost.openExternal(url)` |
| 相机 | 不可写入。声明 `"permissions": ["camera_read"]` 并经用户同意后，可通过 `getCamera()` 读取连接状态与当前拍摄参数（只读快照）；不能触发快门、对焦、录像或修改任何相机设置。未连接相机时插件也必须完整可用 |
| 定位 | 默认无。声明 `"permissions": ["location"]`，用户同意后才可获得只读定位快照 |
| 文件 | 只能通过宿主桥访问 `ZenLink/Plugins/`，不能直接访问任意路径；列出/读取需声明 `file_read`，保存需声明 `file_write`，并经用户同意 |
| 原生代码 | 不允许。只接受静态网页资源（HTML/CSS/JS/JSON/图片/字体/CSV/TXT/MD/SVG） |
| 外部依赖 | 不允许 CDN、在线字体、在线脚本作为运行依赖；ECharts、Maple Font 等第三方资源必须打进包里并保留许可证 |

---

## 3. 包结构与打包规则

### 3.1 目录结构

本地开发目录：

```
myplugin/
├── manifest.json      # 必须，UTF-8 JSON
├── index.html         # 必须（或由 entry 指定的单层文件名）
├── app.js             # 可选，静态资源
├── style.css          # 可选
├── data/
│   └── lookup.json    # 可选，最多 3 层路径
├── vendor/
│   └── echarts.min.js # 可选，图表插件本地打包的 ECharts
└── assets/
    ├── icon.png       # 可选
    └── fonts/
        └── maple-subset.woff2  # 可选，Maple Font 本地子集
```

zip 包内可以把 `manifest.json` 与入口文件直接放在 zip 根目录，也可以整体放在**同一个顶层文件夹**里（例如 `myplugin/manifest.json` + `myplugin/index.html`）。两种形式 App 都接受；不能混合。

### 3.2 文件与大小限制

| 限制 | 普通插件（默认） | 大资源插件（`"sizeTier": "large"`） |
| --- | --- | --- |
| zip 压缩包大小 | ≤ 16 MB | ≤ 64 MB |
| 解压后总大小 | ≤ 32 MB | ≤ 256 MB |
| 单个文件大小 | ≤ 16 MB | ≤ 32 MB |
| 文件数量 | ≤ 160 个 | ≤ 1000 个 |
| 压缩比 | 解压总大小 ≤ 压缩大小 × 200 | 解压总大小 ≤ 压缩大小 × 200 |
| 路径深度 | 最多 3 层（例如 `data/sub/a.json`） | 同左 |
| 允许的扩展名 | `html htm css js json txt csv md svg png jpg jpeg webp gif ico woff woff2 ttf otf` | 同左 |
| 文件名/目录名 | 每段匹配 `^[A-Za-z0-9_][A-Za-z0-9._-]{0,63}$`，不能以 `.` 开头、不能含 `..`、不能有空格或中文 | 同左 |

含大量图片或数据的插件可在 manifest 声明 `"sizeTier": "large"` 使用大资源上限；安装器会流式下载与解压、继续校验 SHA-256 和压缩比，并在在线安装前提示「安装包约 XX MB / 安装后占用约 XX MB」由用户确认。图片建议使用 96×96 图标、WebP 压缩图与独立 `assets/img/` 文件，避免 base64 内嵌。打包时 `zltool_pack.py` 会输出体积报告并提示接近上限、未使用 WebP 的大图或 base64 图片。

入口 `entry` 规则：默认 `index.html`，只允许**包内单层文件名**（例如 `main.html`），不能带子目录、斜杠、`..`、空格。

---

## 4. manifest.json 完整说明

```json
{
  "id": "com.zenlink.tool.myplugin",
  "code": "GEN-99",
  "name": "我的拍摄计算器",
  "category": "风光与通用计算",
  "tagline": "一句话说清插件能帮摄影师做什么",
  "description": "更完整的说明文字，会显示在安装页/索引中。",
  "version": "1.0.0",
  "order": 300,
  "iconKey": "tool",
  "offline": true,
  "entry": "index.html",
  "hostApi": 1,
  "minHostVersion": "0.23.67",
  "author": "你的名字",
  "authorUrl": "https://example.com/about",
  "license": "MIT",
  "sourceUrl": "https://example.com/myplugin",
  "releaseNotes": "首个版本发布",
  "permissions": []
}
```

| 字段 | 类型 | 必填 | 默认 | 约束与说明 |
| --- | --- | --- | --- | --- |
| `id` | string | 是 | — | 必须匹配 `^com\.zenlink\.tool\.[a-z0-9_]+$`；全局唯一；`com.zenlink.tool.` 后的 slug 也是安装目录名 |
| `name` | string | 建议 | 目录名 | 插件显示名称，建议 2–14 个汉字 |
| `version` | string | 建议 | `1.0.0` | 数字点分版本，如 `1.0.0` / `1.2`；更新插件时必须递增，用户重新安装同 id 即覆盖更新 |
| `code` | string | 建议 | 空 | 清单编号，如 `GEN-99`（分类前缀 + 两位序号），卡片显示在名称下方 |
| `category` | string | 建议 | `工具` | 分类中文名；推荐复用：`天文与星空` / `人像` / `视频` / `风光与通用计算` / `观鸟与自然`，也可新分类 |
| `tagline` | string | 建议 | 空 | 卡片一句话简介，建议 ≤ 36 个汉字 |
| `description` | string | 可选 | 空 | 更长介绍，用于在线索引与详情 |
| `order` | int | 可选 | `100` | 排序权重，越小越靠前；同权重按 `code` 排序 |
| `iconKey` | string | 可选 | `tool` | 图标键：推荐填写插件目录名（如 `ndcalc` / `moonphase` / `birdwatch` / `timelapse`）；宿主会按插件编号或图标键匹配，兼容旧值 `moon` / `exposure` / `portrait` / `video` / `tool`，未知值回退 `tool` |
| `icon` | string | 可选 | 空 | 插件包内自带图标路径，如 `assets/icon.png`；仅支持 PNG / WebP / JPEG，建议 96×96 透明底、≤512 KB；SVG 请在打包前转成 PNG。提供且可解码时优先显示插件自带图标，否则回退 `iconKey` 图标 |
| `sizeTier` | string | 可选 | `normal` | 体积档位：`normal`（默认普通上限）或 `large`（大资源上限，压缩包 ≤64 MB、解压后 ≤256 MB、单文件 ≤32 MB、最多 1000 个文件）；`large` 插件在线安装前会提示下载与安装后占用大小并需单独确认 |
| `dashboard` | string[] | 可选 | 空 | 允许发布摘要卡片的页面：`workbench`（工作台，拍摄流程/计划）与/或 `board`（看板，数据可视化）；未声明时 `publishCard` 会被拒绝，详见 §6.9 |
| `offline` | boolean | 可选 | `true` | 插件为纯离线时保持 `true`，顶栏显示「离线」 |
| `entry` | string | 可选 | `index.html` | 入口文件名，规则见 §3.2 |
| `hostApi` | int | 可选 | `1` | 必须为 `1` |
| `minHostVersion` | string | 建议 | 空 | 例 `"0.23.67"`；宿主版本低于此值时不加载 |
| `permissions` | string[] | 可选 | `[]` | 可选权限列表，支持 `location`、`file_read`、`file_write`、`network`、`camera_read`、`data_handoff`、`dialog`、`notification`、`events`；按最小必要原则声明，声明后安装/更新时会弹窗提示用户确认 |
| `author` | string | 可选 | 空 | 作者/发布者名称（≤48 字符），用于在线市场与已安装插件详情；缺失时显示「未提供作者」 |
| `authorUrl` | string | 可选 | 空 | 作者主页，仅接受外部 `https://` 链接，否则忽略 |
| `license` | string | 可选 | 空 | 许可证名称（≤32 字符），如 `MIT`、`Apache-2.0`；缺失时显示「未声明」 |
| `sourceUrl` | string | 可选 | 空 | 项目/源码主页，仅接受外部 `https://` 链接，否则忽略 |
| `releaseNotes` | string | 可选 | 空 | 当前版本更新说明（≤800 字符），展示在在线市场与已安装插件详情中 |

### 4.1 可选权限与提示要求

| 权限值 | 开放的能力 | 用户提示要点 |
| --- | --- | --- |
| `location` | 通过 `getContext().location` 读取当前定位快照（只读） | 说明用途（如计算日出方位、潮汐或星空可见性），拒绝后提供手动输入经纬度/城市回退 |
| `file_read` | `listFiles()`、`readFile(name)` 读取 `ZenLink/Plugins/` | 说明会列出/读取该目录下用户放入的数据文件；未授权时返回 `[]` / `null` |
| `file_write` | `saveFile(name, base64Data)` 保存到 `ZenLink/Plugins/` | 说明导出文件名与用途；未授权时返回 `null` |
| `network` | 通过 `fetch` / `XMLHttpRequest` 发起外部 HTTPS 数据请求 | 说明访问目的、数据用途与是否上传内容；仅 HTTPS，提供离线/手动回退 |
| `camera_read` | 通过 `getCamera()` 读取相机连接状态、当前曝光参数、镜头、电量与存储卡剩余信息（只读） | 说明仅用于显示/计算，不会控制或修改相机；未连接相机或未授权时显示「未连接/请到插件卡片开启权限」并允许手动输入参数 |
| `data_handoff` | 通过宿主单槽交接区 `handoffPublish/Peek/Consume/Clear` 交接用户主动导出的标准 JSON（单条 ≤256 KB，7 天过期） | 说明只在用户点击发布/读取时暂存或读取标准 JSON，不会读取其他插件私有数据；未授权或失败时提示到插件卡片「权限」开启，并保留导出/导入文件回退 |
| `dialog` | 通过宿主原生弹窗 `showDialog()` 或页面 `alert()/confirm()/prompt()` 显示提示、确认与输入框（由宿主原生绘制，不执行页面 HTML） | 仅用于确认/输入等必要交互，不反复弹窗骚扰；未授权时返回 `permission_denied`，可改用页内提示或表单 |
| `notification` | 通过 `notify(title, body)` 由宿主发送系统通知（需系统允许 ZenLink 发送通知且未关闭通知，限频 500 ms） | 仅在用户设置的提醒或合适时机发送，不刷屏；未授权或系统关闭通知时给出页内提示 |
| `events` | 通过 `publishEvent()` / `recentEvents()` 经宿主轻量事件通道发送与补领事件（最多保留 32 条、24 小时、单条 payload ≤8 KB） | 仅传递用户触发或必要的轻量数据，不传大文件与隐私；未授权时返回 `permission_denied`，可回退为手动导出/导入 |

权限提示硬性要求：

- **最小声明**：只声明实际使用的权限，不需要的权限不要写入 `permissions`；纯离线工具保持 `[]`。
- **安装/更新提示**：宿主会在安装或更新时弹窗列出所申请的权限清单，用户同意后才开放对应能力；用户拒绝时插件仍可安装，但相关能力不可用。
- **页面内提示**：插件首次使用定位、文件读取/保存、网络请求、只读相机状态或数据交接前，必须在界面中明确提示用途（例如按钮旁的状态说明或确认区域），不得静默调用或反复骚扰式弹窗。
- **降级可用**：任何权限被拒绝、宿主版本未开放该权限或系统不可用时，插件都必须给出可见提示并保留手动输入、本地计算或离线数据回退方案。
- **独立与清理**：权限按插件 id 独立记录，其他插件无法共享宿主授权（`data_handoff` 也只开放用户主动交接的单槽数据，不暴露其他插件的私有存储与文件）；卸载插件时宿主会清除该插件的授权与本地存储。
- **数据交接**：`data_handoff` 仅用于用户明确发起的标准 JSON 交接，禁止静默发布或后台轮询；读取到其他插件的数据后仅在界面展示或经用户确认后填入表单。

> 注意：`name`/`tagline` 中不要使用生僻 emoji 或特殊符号；默认字体使用随包打包的 Maple Font 子集（见 §7.2），中文与数字都能覆盖。

---

## 5. 页面与交互规范

### 5.1 基本要求

- 单页/多页均可，但**所有 HTML/CSS/JS/数据与第三方库都在包内**；默认离线运行，只有声明并获得 `network` 权限后才可请求外部 HTTPS 数据接口（见 §6.5），不得远程加载核心脚本、样式、字体或图表库。
- 图表默认使用本地打包的 ECharts（见 §7.3）；正文字体与 App 的 Mochi 规范一致（系统 Noto Sans），数值等宽仍用本地打包的 Maple Font 子集（见 §7.2）。
- 必须包含 `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`。
- 适配竖屏手机（约 320–430dp 宽）与横屏；避免固定像素宽度导致横向滚动。
- 背景与组件统一使用 `assets/zenlink-sdk.css` 的 Mochi v2 设计 Token：
  - 背景 `#0B100E` / 卡片 `#161D1A` / 次级面板 `#1C2421` / 高层面板 `#242D29`
  - 主文字 `#E4ECE8` / 次级文字 `#BFC9C4` / 弱文字 `#8B9792`
  - 主强调色（青绿，seed #2B6A5A）`#8BD5C2` / 强调色上的深色文字 `#06231E`
  - 危险色 `#FF9E9E` / 成功色 `#9BE3B0` / 警告色 `#F4C97A` / 信息色 `#8FB8FF`
  - 圆角：小 12px / 中 18px / 分组卡片 26px
- 所有可点击控件触控区域 ≥ 44×44 px；输入框使用 `font-size: 16px` 以上避免 iOS/Android 自动缩放。
- 需要确认/输入时，可声明 `dialog` 权限并使用 `ZL.dialog()` 或页面 `alert()/confirm()/prompt()`（由宿主原生弹窗统一呈现）；未声明 `dialog` 时不要依赖弹窗做关键交互，改用页内提示或状态条。
- 不要依赖 `history.pushState` 或页面跳转；导航由 App 顶栏返回键负责。
- 所有计算逻辑放在本地 JS，纯函数优先，便于自己写 Node 测试。

#### 5.1.1 面向用户的文案规范（必须遵守）

插件是给普通拍摄用户直接使用的，不是给开发者看的。`manifest.json` 的 `name`、`tagline`、`description`、`releaseNotes`，以及页面里的标题、说明、按钮、空状态、结果提示、错误提醒，都要按下面的要求写：

- **用日常语言，不用开发术语**：不要出现 JSON、SDK、API、宿主、桥、WebView、DOM、SVG、ECharts、schema、权限标识（如 `data_handoff`、`camera_read`、`network`）、文件格式缩写（如 CSV）等实现细节；需要提到交换文件时写「计划文件」「可导入的文件」，需要提到导出表格时写「导出表格」。
- **不解释插件如何工作**：只告诉用户「能做什么、填什么、结果怎么用、下一步点哪里」，不要说明数据怎么存储、图表由什么库绘制、如何读取相机或如何与宿主通信。
- **简洁易懂**：提醒文字控制在一两句话内，直接说明当前状态、影响和下一步操作；不要堆叠参数、协议名、权限名或技术原因。
- **权限与失败提示仍要真实有用**：说清用户能理解的影响与解决办法（例如「需要允许访问相机状态，才能显示当前参数；也可以手动填写」），不要暴露内部权限字符串或错误码。
- **按钮用明确动词**：如「开始检查」「读取计划」「保存结果」「导出文件」，不要用「执行」「提交数据」「调用接口」这类开发式措辞。

正反示例：

| 不推荐（开发视角） | 推荐（用户视角） |
| --- | --- |
| 通过 `data_handoff` 权限读取 `zenlink.exchange/1` 标准 JSON 信封 | 读取其他插件交接的拍摄计划（只在你点击时读取） |
| 图表由本地 ECharts 绘制，使用 Maple Font；断网仍可显示 | 拍摄计划概览 |
| 把参数写入本地存储 key `chart-form-v1` | 已保存到本机 |
| 未获得 `camera_read` 授权，`getCamera()` 返回 `granted=false` | 还没允许查看相机状态，可在插件卡片「权限」中开启，或手动填写 |

### 5.2 最小可用模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>我的插件</title>
<style>
  :root { color-scheme: dark; }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    margin: 0; padding: 18px 16px 32px;
    background: #08090A; color: #F4F4F5;
    font-family: "Maple Mono NF CN", "Maple Mono CN", ui-monospace, "Noto Sans CJK SC", system-ui, sans-serif;
  }
  .card {
    background: #18191C; border: 1px solid rgba(255,255,255,.10);
    border-radius: 16px; padding: 16px; margin-bottom: 12px;
  }
  h1 { font-size: 20px; margin: 0 0 6px; }
  .muted { color: #8A8A8E; font-size: 12.5px; line-height: 1.6; }
  input, select, button {
    font: inherit; font-size: 16px; border-radius: 12px;
    border: 1px solid rgba(255,255,255,.12);
    background: #1B1C1F; color: #F4F4F5; padding: 10px 12px;
  }
  button.primary { background: #FFE100; color: #141005; border: 0; font-weight: 700; }
  .row { display: flex; gap: 10px; flex-wrap: wrap; }
  .row > * { flex: 1 1 120px; }
</style>
</head>
<body>
  <h1>我的拍摄计算器</h1>
  <p class="muted">离线可用 · 不连接相机 · 按需申请权限</p>
  <div class="card">
    <div class="row">
      <label>数值 <input id="v" type="number" inputmode="decimal" value="10"></label>
      <button class="primary" id="go">计算</button>
    </div>
    <p id="out" class="muted" style="margin-top:12px"></p>
  </div>

<script>
(function () {
  const host = window.ZenLinkHost || null;

  // 防御式读取宿主上下文：插件被单独在浏览器里打开也不报错
  let ctx = { now: Date.now(), theme: 'dark', hostApi: 1, location: null };
  if (host) {
    try { ctx = JSON.parse(host.getContext()); } catch (e) {}
  }

  // 存储：优先宿主桥，单独预览时回退 localStorage
  function load(key, fallback) {
    if (host) { const v = host.storageGet(key); return v == null ? fallback : v; }
    try { return localStorage.getItem(key) ?? fallback; } catch (e) { return fallback; }
  }
  function save(key, value) {
    if (host) return host.storageSet(key, String(value));
    try { localStorage.setItem(key, String(value)); return true; } catch (e) { return false; }
  }

  const input = document.getElementById('v');
  const out = document.getElementById('out');
  input.value = load('lastValue', '10');

  document.getElementById('go').addEventListener('click', function () {
    const v = parseFloat(input.value);
    if (!isFinite(v)) { out.textContent = '请输入有效数字'; return; }
    save('lastValue', v);
    out.textContent = '结果：' + (v * 2);
  });
})();
</script>
</body>
</html>
```

---

## 6. 宿主桥 `window.ZenLinkHost` API（hostApi 1）

所有方法都是同步调用；WebView 在后台 JavaBridge 线程执行。插件代码必须对 `window.ZenLinkHost` 缺失（例如在电脑浏览器里调试）做降级处理。

### 6.1 `getContext(): string`

返回 JSON 字符串：

```json
{
  "now": 1766100000000,
  "theme": "dark",
  "hostApi": 1,
  "pluginId": "com.zenlink.tool.myplugin",
  "location": null
}
```

当插件声明了 `permissions: ["location"]` 且用户在安装后允许、且手机/相机当前有定位时：

```json
"location": {
  "lat": 30.2741,
  "lon": 120.1551,
  "alt": 12.5,
  "accuracy": 3.0,
  "provider": "gps",
  "timeMs": 1766100000000
}
```

- `theme` 当前固定为 `"dark"`。
- 定位只读、只代表当前快照；不可用时 `location` 为 `null`，插件必须提供手动输入经纬度/选择城市的回退方案。
- 不要轮询 `getContext()` 过频；点击计算或定时（≥ 1 秒）读取即可。

### 6.2 键值存储

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `storageGet(key)` | `string \| null` | 读取当前插件独立存储；key 非法返回 `null` |
| `storageSet(key, value)` | `boolean` | 写入；成功 `true`，超限/非法 `false` |
| `storageRemove(key)` | `boolean` | 删除单键，存在并删除返回 `true` |
| `storageClear()` | 无 | 清空当前插件全部键值 |

配额与校验（超出即拒绝，不会崩溃）：

- key 长度 1–64 字符（建议只用 `[A-Za-z0-9_]`）。
- 单个 value 的 UTF-8 字节数 ≤ 4096。
- 最多 64 个 key，总大小 ≤ 64 KB。
- 存储属于当前插件 id，其他插件无法读取；卸载插件时 App 会清除这些键值，请引导用户提前用「导出文件」保存重要数据。

推荐把所有设置合并成一个 JSON 字符串存到少量 key 里，避免键数量超限。

### 6.3 外链

```js
host.openExternal('https://example.com/help'); // 返回 boolean
```

- 只接受 `http://` 或 `https://` 且带 host 的地址。
- 800ms 内最多打开一次，防止误触刷屏；只能由用户点击触发。
- 其他 scheme（`javascript:`、`file:`、`intent:` 等）全部拒绝。
- 插件页面内 `<a href>` 点击不会跳转，必须调用此方法。

### 6.4 文件能力（统一落盘到 `ZenLink/Plugins/`，需 `file_read` / `file_write` 权限）

插件不能直接访问文件系统；需要保存或导入文件时，**必须**在 `manifest.json` 中声明对应权限，并通过以下宿主方法操作。所有文件统一放在共享存储的 `ZenLink/Plugins/` 目录，不得在 `DCIM`、`Pictures`、`Download` 等系统目录创建文件：

- 读取/列出文件：声明 `"file_read"`，用户同意后才可调用 `listFiles()` / `readFile()`。
- 保存文件：声明 `"file_write"`，用户同意后才可调用 `saveFile()`。
- 插件必须在首次导入/导出前于界面说明用途；被用户拒绝或系统未授权时显示明确提示，不得静默失败。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `saveFile(name, base64Data)` | `string \| null` | 把字节保存到 `ZenLink/Plugins/<name>`（重名自动加 `(1)`）。成功返回相对路径 `ZenLink/Plugins/<实际文件名>`；失败返回 `null` |
| `listFiles()` | JSON 数组字符串 | 列出 `ZenLink/Plugins/` 下全部文件名，例如 `["a.csv","data.json"]` |
| `readFile(name)` | `string \| null` | 读取 `ZenLink/Plugins/` 下指定文件的 Base64；文件不存在或超过 1 MB 返回 `null` |

限制与约定：

- `name` 必须是单个文件名：长度 ≤ 120，不能包含 `/`、`\`、`..`，允许字母、数字、点、下划线、连字符、空格与常用汉字。
- `saveFile` 单次写入内容 ≤ 5 MB；空内容或超限返回 `null`。
- 除插件权限外，还需要宿主已获得系统「所有文件访问权限」；未获插件权限或系统未授权时，`saveFile` 返回 `null`，`listFiles` 返回 `[]`，`readFile` 返回 `null`。插件应在 UI 中提示用户检查权限并向用户说明是「插件权限被拒绝」还是「系统文件访问未开启」，同时允许重试。
- `readFile` 用于导入：用户可把 `.csv` / `.json` 等文件放到 `ZenLink/Plugins/`，插件调用 `listFiles()` 展示可选文件，再 `readFile()` 解码。
- 中文内容先 `TextEncoder` 转 UTF-8 再 Base64；浏览器环境用 `btoa` 时要先处理二进制字符串。

导出 CSV 示例：

```js
function saveTextFile(name, text) {
  const host = window.ZenLinkHost;
  if (!host || !host.saveFile) return null;
  const bytes = new TextEncoder().encode(text);
  let bin = '';
  for (let i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
  const b64 = btoa(bin);
  return host.saveFile(name, b64);
}

// 点击「导出 CSV」时：
const savedPath = saveTextFile('场记_' + Date.now() + '.csv', csvText);
if (savedPath) {
  status.textContent = '已保存到 ' + savedPath;
} else {
  status.textContent = '保存失败：请确认已允许本插件的「保存文件」权限并开启系统文件访问权限，且文件不超过 5 MB';
}
```

导入文本文件示例：

```js
function readTextFile(name) {
  const host = window.ZenLinkHost;
  if (!host || !host.readFile) return null;
  const b64 = host.readFile(name);
  if (b64 == null) return null;
  const bin = atob(b64);
  const bytes = new Uint8Array(bin.length);
  for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
  return new TextDecoder().decode(bytes);
}
```

### 6.5 网络请求（需声明 `network` 权限）

插件默认完全离线。只有在 `manifest.json` 声明 `"permissions": ["network"]` 且用户在安装/更新时同意后，才可通过标准 Web API 发起外部 HTTPS 数据请求；未声明或未获授权时，外部请求会被 WebView 拦截并返回 404。

```js
async function fetchJson(url) {
  status.textContent = '正在获取在线数据（用于实时天气/天文数据），请稍候…';
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), 8000);
  try {
    const res = await fetch(url, { signal: controller.signal, headers: { Accept: 'application/json' } });
    if (!res.ok) throw new Error('HTTP ' + res.status);
    return await res.json();
  } catch (err) {
    status.textContent = '在线数据获取失败，已保留离线估算结果';
    return null;
  } finally {
    clearTimeout(timer);
  }
}
```

限制与约定：

- **只允许 HTTPS**：外部请求仅支持 `https://`；`http://`、`file://`、`content://`、`intent:` 等一律拒绝。页面虚拟源为 `https://zenlink.local`，目标接口需允许跨域（CORS），否则会被 WebView 拦截。
- **提示与告知**：首次发起网络请求前，必须在页面内明确提示用途与数据流向（如“用于查询实时天气/天文数据”），不得静默联网；涉及用户位置、设备信息或用户输入内容上传时，必须说明上传内容与目标服务，并提供取消选项。
- **只取数据，不取代码**：禁止通过外网加载核心 JS/CSS/字体/图表库、远端 HTML 页面或可执行脚本；ECharts、Maple Font 等依赖必须本地打包。
- **必须支持离线回退**：网络超时、失败、被拒绝授权或宿主版本不支持时，插件必须给出可见提示并保留本地计算、内置数据或手动输入方案；不要让页面依赖网络才能打开。
- **控制频率与范围**：设置超时（建议 8–15 秒）、避免轮询过频；不请求与功能无关的接口，不收集或上传相机内容、照片、精确位置等隐私数据。

### 6.6 只读相机状态（需声明 `camera_read` 权限）

在 `manifest.json` 声明 `"permissions": ["camera_read"]` 并经用户同意后，可调用 `ZenLinkHost.getCamera()` 获取当前相机状态快照；返回值为 JSON 字符串，始终包含 `granted` 与 `connected`，便于页面判断授权与连接状态。

```js
const camera = JSON.parse(ZenLinkHost.getCamera());
if (!camera.granted) {
  status.textContent = '未获得读取相机状态权限：请在插件卡片的「权限」中允许';
} else if (!camera.connected) {
  status.textContent = '未连接相机：可手动输入当前光圈/快门/ISO 进行计算';
} else {
  status.textContent = `${camera.cameraName ?? '相机'} · ISO ${camera.isoLabel ?? '—'}`;
}
```

返回字段（无数据时为 `null`）：

| 字段 | 说明 |
| --- | --- |
| `granted` | 是否已获得 `camera_read` 授权；未授权时其他字段为空或 `false` |
| `connected` / `wifiConnected` / `bleConnected` | 是否已连接；`wifiConnected` 表示可读取完整 PTP 参数，`bleConnected` 表示蓝牙链路已连接 |
| `cameraName` / `manufacturer` / `model` / `firmware` | 相机名称（WiFi 机型或蓝牙名称）、厂商、机型、固件版本 |
| `batteryPercent` | 相机电量百分比（0–100，未回报时为 `null`） |
| `lensModel` / `lensSpec` / `focalLengthMm` | 镜头产品名（来自最近照片 EXIF，可能为空）、机身镜头规格、当前焦距（mm） |
| `movieMode` | 当前是否为录像模式 |
| `shootingMode` | 拍摄模式：`M` / `P` / `A` / `S` / `U1` / `U2` |
| `aperture` / `apertureLabel` | 当前光圈数值（如 `2.8`）与标签（如 `f/2.8`） |
| `shutterSeconds` / `shutterLabel` | 当前快门秒数与标签（如 `0.004` / `1/250`）；`BULB`/`TIME` 时 `shutterSeconds` 为 `null` |
| `iso` / `isoLabel` | 当前 ISO 数值与标签；`AUTO` 时 `iso` 为 `null`，录像扩展 ISO 以 `isoLabel` 为准 |
| `exposureCompensationEV` / `exposureCompensationLabel` | 曝光补偿 EV 数值（如 `0.7`）与标签（如 `+0.7`） |
| `storageFreeShots` / `storageFreeBytes` / `storageCapacityBytes` | 所有存储卡合计的剩余可拍张数、剩余字节、总容量字节 |
| `storages` | 每张存储卡的数组：`{ name, freeShots, freeBytes, capacityBytes }` |

使用约定：

- 这是宿主**当前已有状态**的只读快照，不会向相机发送额外 PTP 命令；页面打开时或用户点击刷新时读取一次即可，不要高频轮询。
- `connected=true` 且 `wifiConnected=false` 时通常只能拿到蓝牙侧 `cameraName`，曝光与存储字段为 `null`，插件必须允许手动输入。
- `null` / 空字符串表示该字段未知、当前模式不回报或未连接；不要臆造数值，也不要依赖所有字段同时存在。
- 接口完全只读：不能触发快门/对焦/录像、不能修改曝光或相机设置，也不能读取相机内的照片文件。

### 6.7 系统能力：文件选择、导出、分享、剪贴板、触感与前台计时器

以下能力由系统界面或宿主提供，均**不需要额外声明权限**（文件由用户在系统选择器中明确选择，不授予插件任意文件访问权）。

#### 6.7.1 统一文件选择 `pickFile(optionsJson?)`

```js
ZenLinkHost.pickFile(JSON.stringify({ accept: ['application/json', 'text/csv'], maxBytes: 2 * 1024 * 1024 }));

window.addEventListener('zenlink:file-picked', (event) => {
  const file = event.detail;
  if (file.cancelled) return;
  if (file.error) {
    status.textContent = file.error === 'too_large' ? '文件超过大小上限' : '读取文件失败';
    return;
  }
  const text = atob(file.base64); // 或自行解码 UTF-8
  status.textContent = `已选择 ${file.name}（${file.size} 字节）`;
});
```

- 返回请求 id 字符串；参数非法、已有选择器打开或页面已关闭时返回 `null`。
- `options` 可选：`accept` 为 MIME 数组（最多 5 个，如 `image/*`、`application/json`，缺省 `*/*`）；`maxBytes` 为单文件字节上限，默认 8 MB，可设 1 KB–8 MB。
- 结果通过 `window` 的 `zenlink:file-picked` 事件返回：`{ requestId, cancelled, name, mime, size, base64?, error? }`。
- `error` 可能为 `too_large`、`read_failed`、`unavailable`、`busy`；用户取消时 `cancelled: true`。
- 选择器由系统文档界面完成，插件只获得用户选中的那一个文件内容；读取后立即释放，不持久化文件 URI，也不能借此浏览其他文件。

#### 6.7.2 导出到用户指定位置 `exportFile(name, base64, mime?)`

```js
const id = ZenLinkHost.exportFile('拍摄计划.json', base64Data, 'application/json');
window.addEventListener('zenlink:file-exported', (event) => {
  const result = event.detail;
  if (result.cancelled) return;
  status.textContent = result.saved ? `已保存 ${result.name}` : '保存失败';
});
```

- 打开系统「保存到」界面（SAF），由用户选择目标位置和文件名；返回请求 id 或 `null`。
- `base64` 为文件内容，建议不超过 8 MB；`mime` 缺省 `application/octet-stream`；`name` 为建议文件名。
- 结果事件 `zenlink:file-exported`：`{ requestId, name, saved, cancelled, size?, error? }`；`error` 可能为 `write_failed` 或 `unavailable`；已有导出进行中或参数非法时直接返回 `null`。
- 导出成功后插件不应假设自己仍能读取该 URI；如需再次导出请重新调用 `exportFile`。

#### 6.7.3 分享与剪贴板

- `ZenLinkHost.shareText(text, title?)`：打开系统分享面板分享纯文本（`text` 非空，最长 200,000 字符）；返回 `true` 表示已发起分享。
- `ZenLinkHost.shareFile(name, base64, mime?, title?)`：把文件写入 App 缓存并通过 FileProvider 临时授权，打开系统分享面板分享文件（≤8 MB）；返回 `true` 表示已发起分享。
- `ZenLinkHost.copyText(text)`：写入系统剪贴板（≤200,000 字符），Android 13+ 会显示系统复制提示；**只写不读**，宿主不提供读取剪贴板能力。
- 分享面板是否完成由用户决定，接口返回 `true` 仅代表已成功拉起系统界面，不代表用户已选择目标应用。

#### 6.7.4 轻触感反馈 `vibrate(kind?)`

- `ZenLinkHost.vibrate('light')` / `'medium'` / `'strong'`：请求系统轻触感反馈，遵循用户系统触感开关，不需要 `VIBRATE` 权限。
- 仅用于按钮点击、计算完成等关键反馈，不要连续高频调用；非法 kind 返回 `false`。

#### 6.7.5 前台计时器 `startTimer(id, durationMs)` / `cancelTimer(id)`

```js
ZenLinkHost.startTimer('interval', 30_000);
window.addEventListener('zenlink:timer', (event) => {
  if (event.detail.id === 'interval') status.textContent = '30 秒已到';
});
// 页面内取消：ZenLinkHost.cancelTimer('interval');
```

- `id` 为 1–64 位字母、数字、`_-.`；同一 id 再次启动会覆盖旧计时器；`durationMs` 范围 100 ms–24 小时。
- 到点派发 `zenlink:timer` 事件：`{ id, durationMs, firedAt }`（`firedAt` 为毫秒时间戳）；返回 `true` 表示已启动，`cancelTimer` 返回是否存在并取消。
- 这是**前台计时器**：仅在插件页面打开期间有效，页面关闭、重载或宿主重建桥时自动清理；不提供后台唤醒、通知或精确闹钟，切到后台后不保证按时回调。

#### 6.7.6 页面弹窗（需声明 `dialog` 权限）

```js
const answer = await ZL.dialog({ kind: 'prompt', title: '机位名称', placeholder: '例如：太湖观景台' });
if (answer.ok && answer.accepted) status.textContent = answer.value;
```

- 宿主桥 `ZenLinkHost.showDialog(optionsJson)` 与页面 `alert()/confirm()/prompt()` 都由 App 原生弹窗呈现；未声明 `dialog` 权限时返回 `permission_denied`（页面原生弹窗亦不展示）。
- `options`：`kind` 为 `alert` / `confirm` / `prompt`（默认 `confirm`）；`title` ≤80 字符、`message` ≤600 字符、`confirmText` / `cancelText` ≤16 字符、`placeholder` ≤60 字符、`defaultValue` ≤200 字符、`maxLength` 1–500（默认 200）。
- `showDialog` 返回 `{ ok, requestId }` 或 `{ ok: false, error }`；`error` 可能为 `permission_denied`、`busy`（已有弹窗打开）、`unavailable`。结果通过 `zenlink:dialog` 事件返回：`{ requestId, accepted, value }`。
- `ZL.dialog()` 返回 Promise：`{ ok, accepted, value, error? }`；超时（默认 300 秒，可用 `timeoutMs` 调整）返回 `{ ok: true, accepted: false, value: '', error: 'timeout' }`。弹窗一次只显示一个，页面关闭时未完成的弹窗自动按取消处理。
- 弹窗只显示纯文本，不解析 HTML、不执行页面脚本；用户拒绝授权或宿主不可用时请保留页内提示/表单方案。

#### 6.7.7 系统通知（需声明 `notification` 权限）

```js
const res = ZL.notify('定时提醒', '30 秒倒计时已结束');
if (!res.ok) status.textContent = res.error === 'notifications_disabled' ? '请在系统设置中允许 ZenLink 通知' : '发送通知失败';
```

- 宿主桥 `ZenLinkHost.notify(title, body)`：`title` ≤80 字符、`body` ≤300 字符；发送到「插件通知」系统通知渠道，点击通知回到 ZenLink。
- 返回 `{ ok: true }` 或 `{ ok: false, error }`：`permission_denied`（未授予插件权限）、`notifications_disabled`（系统未允许 ZenLink 通知或关闭通知）、`too_frequent`（500 ms 内重复发送）、`invalid_title` / `empty`、`post_failed`、`unavailable`。
- 通知是即时提醒，不提供后台任务调度或定时唤醒；Android 13+ 用户需在系统权限中允许 ZenLink 发送通知。未授权时插件应给出页内提示并继续可用。

#### 6.7.8 跨页面事件（需声明 `events` 权限）

```js
// 页面 A：发布事件
const r = ZL.events.emit('shotspot:spot-saved', { id: 'spot-1', name: '太湖观景台' });
// 页面 B：监听实时事件并补领最近事件
const off = ZL.events.on('shotspot:spot-saved', (e) => render(e.payload));
const recent = ZL.events.recent({ sinceSeq: 0, name: 'shotspot:spot-saved' });
```

- 宿主桥 `publishEvent(name, payloadJson)`：事件名 1–64 位字母/数字/`_-. :`，不能以 `zenlink:` 开头；`payloadJson` 须为合法 JSON 且 ≤8 KB（按字符数）。返回 `{ ok, seq, at }` 或 `{ ok: false, error }`（`invalid_name` / `payload_too_large` / `invalid_payload`）。
- 宿主桥 `recentEvents(sinceSeq, name?)`：返回 `{ ok, latestSeq, events: [{ seq, from, name, payload, at }] }`，只保留最近 32 条且 24 小时内的记录；`name` 为空表示全部事件，`sinceSeq` 用于增量补领。
- 事件到达时宿主向**当前打开的插件页面**派发 `zenlink:event` 事件（`detail` 为 `{ seq, from, name, payload, at }`）；`ZL.events.on(name, handler)` 返回取消监听函数，也支持 `ZL.events.emit(name, payload)` 与 `ZL.events.recent({ sinceSeq, name })`。
- 事件通道仅用于跨页面/插件协作的轻量通知，不读取插件私有存储、不保证后台送达；接收方仍应自行校验 `payload` 内容；未授权时返回 `permission_denied`，插件需能独立使用。

### 6.8 插件数据交接与标准 JSON（需声明 `data_handoff` 权限）

用于把用户主动产生的数据（拍摄计划、检查清单、机位列表、器材清单、场记摘要等）交给另一个插件，推荐配合官方 SDK 的 `ZL.exchange` 使用。

#### 宿主桥方法

- `ZenLinkHost.handoffPublish(payloadJson)`：把一个**标准 JSON 信封对象**写入宿主单槽交接区，返回 `true/false`。需 `data_handoff` 授权；`payloadJson` 必须是 JSON 对象字符串且不超过 256 KB（按字符数）；宿主自动包装为 `{ senderId, storedAt, payload }`，覆盖交接区旧内容。
- `ZenLinkHost.handoffPeek()`：返回交接区当前包装 JSON 字符串（不清空）；未授权、为空或已过期（超过 7 天）返回 `null`。
- `ZenLinkHost.handoffConsume()`：返回并清空交接区当前内容；未授权或为空返回 `null`。
- `ZenLinkHost.handoffClear()`：清空交接区，返回 `true/false`；需 `data_handoff` 授权。
- 交接区只有一个槽位、全局共享但只包含专门的交接数据，**不提供**读取其他插件私有存储、文件或未消费的草稿；所有方法同步返回，发布/读取应由用户点击触发。

#### 标准 JSON 信封 `zenlink.exchange/1`

```json
{
  "schema": "zenlink.exchange/1",
  "type": "shoot-plan",
  "version": 1,
  "title": "山脊银河拱桥",
  "createdAt": "2026-12-20T10:00:00.000Z",
  "source": { "pluginId": "com.zenlink.tool.startrail", "hostApi": 1 },
  "payload": {
    "subject": "山脊银河拱桥",
    "frames": 120,
    "exposure": 15,
    "gap": 1,
    "sizeMB": 45
  }
}
```

- 必需字段：`schema`（必须以 `zenlink.exchange/` 开头，当前为 `zenlink.exchange/1`）、`type`（非空字符串）、`payload`（对象或数组）；推荐附带 `version`、`title`、`createdAt`、`source`。
- 推荐 `type` 约定：`shoot-plan`（拍摄计划）、`shoot-check`（拍摄前检查）、`gear-list`（器材清单）、`location-set`（机位/地点集合）、`session-log`（场记/拍摄记录）；自定义类型请使用小写短横线命名。
- 接收方必须验证 `schema`、`type` 与 `payload` 结构，不能直接信任任意字段；未知 `type` 时保留原数据或提示不支持，不做破坏性合并。
- 文件交换（`exportFile`/`pickFile` 或 `saveFile`/`listFiles`/`readFile`）不需要 `data_handoff`；只有宿主交接区需要。接收方读取后应尽快消费，过期数据宿主会清理。

#### 官方 SDK `ZL.exchange`

```js
const doc = ZL.exchange.create('shoot-plan', { subject: '银河拱桥', frames: 120 }, { title: '拍摄计划' });

ZL.exchange.valid(doc);                 // 布尔值
await ZL.exchange.toFile(doc, '拍摄计划.json'); // { saved, cancelled, ... }
const imported = await ZL.exchange.fromFile();  // { ok, document } 或 { ok:false, error, cancelled? }

if (!ZL.exchange.publish(doc)) {
  ZL.renderPermissionNotice('#handoffNotice', 'data_handoff', { ok: false });
}
const entry = ZL.exchange.consume();    // { senderId, storedAt, document, payload } 或 null
ZL.exchange.peek();                     // 查看但不消费
ZL.exchange.clear();                    // 清空交接区
```

- `ZL.exchange.create(type, payload, meta)` 生成标准信封；`valid(doc)` 校验基本结构。
- `fromFile()` 接受 JSON/文本文件并校验信封，错误码：`invalid_json`、`invalid_schema`、`decode_failed`、`file.error`；用户取消时 `{ ok:false, cancelled:true }`。
- 浏览器预览无宿主时 `publish/peek/consume/clear` 返回 `false/null`，导出/导入文件自动降级，页面不报错。
- 官方工作流模板见 `D:\code\ZenLink Plugins\sdk\templates\workflow`（`create_plugin.py --template workflow`），演示分步流程、检查清单、标准 JSON 导出/导入与宿主交接区。

### 6.9 工作台与看板摘要卡片（可选）

插件可把当前计算结果整理成只读摘要卡片，展示在 App 的「工作台」（拍摄流程：计划、清单、状态）或「看板」（数据可视化：指标、柱状图、时间线）。卡片由 App 统一绘制，不能上传 HTML 或脚本，也不会在看板里嵌入插件页面。

- 在 manifest 声明 `"dashboard": ["workbench"]` 或 `["board"]`（可同时声明两个）；未声明时发布会被拒绝。
- 推荐使用 SDK：`ZL.cards.publish({ id, surface, kind, title, ... })`，返回 `{ ok, error? }`；浏览器预览时写入 `localStorage`，便于检查内容。底层宿主桥方法为 `ZenLinkHost.publishCard(payloadJson)`。
- 字段：`id`（插件内唯一，1–40 字符）、`surface`（`workbench` / `board`）、`kind`（`metric` / `plan` / `checklist` / `timeline` / `list` / `bars`）、`title`（必填，≤40 字）、`value`、`unit`、`subtitle`、`note`、`status`（`ok` / `warn` / `alert` / `info`）、`items`（最多 8 项 `{label, value, note}`）、`bars`（最多 8 项 `{label, value}`，值为非负数）、`actionLabel`。
- 相同 `id` 再次发布会覆盖更新；每个插件最多 8 张卡片；卸载插件或清除插件数据时同步清理其卡片；用户可在工作台 / 看板的「编辑」中隐藏、排序或恢复默认。
- 在结果渲染完成后调用发布，计算变化时随之更新；不要把卡片当作持久化存储（业务数据仍用 `ZL.storage`）。面向用户的文案保持简短，不出现开发术语；旧版宿主或未声明 `dashboard` 时会忽略发布，插件应继续正常工作。
- **看板图形小组件（`ZL.widgets.publish` / `surface: "board"`）**：额外传 `size` 与 `viz`，由宿主按 4 列网格绘制，插件只提供图形数据，不传长段文字。可用组合：
  - `1x1` + `icon`：图标 + 一个短数值；`icon` 可选 `moon / sun / wave / bird / star / bulb / timer / camera / chart`，顶层 `value` 为短字符串或数字。
  - `2x1 / 2x2 / 4x1` + `stat`：数值卡；顶层 `value`、`unit`，可选 `subtitle`。
  - `2x2` + `ring`：环形进度；顶层 `value`、`min`、`max`、`unit`。
  - `4x1 / 4x2` + `scale`：分段刻度条；顶层 `value`、`min`、`max`、`unit`，可选 `subtitle`。
  - `4x1 / 4x2` + `bars`：柱状图；`data: { labels: [...], values: [...] }`（最多 12 根，标签 ≤8 字），可选 `unit`、`subtitle`。
  - `4x1 / 4x2` + `line`：折线图；`data: { values: [...] }`（2–64 个点），可选 `unit`。
  - `4x2` + `timeline`：时间线；`data: { events: [{ date, label, tone }] }`（最多 4 条，`tone` 为 `ok / warn / alert / info`）。
  - `4x4` + `calendar`：日历/热力图；`data: { month: "2026-12", days: [0..4] }`（按天强度）或 `data: { months: [0..4 × 12] }`（12 个月热度）。
  - 尺寸与图形不匹配或数据缺失的卡片会被拒绝；每次发布约 1–12 个数据点即可，保持图形优先、文字精简。

### 6.10 明确没有的能力

- 没有相机写入控制：不能触发快门 / 对焦 / 录像，也不能修改任何曝光、白平衡、画质等相机参数；`getCamera()` 仅为只读状态快照。
- 没有取景、相机内相册/照片回传接口。
- 没有后台运行、后台计时器、系统通知、设备标识、通讯录、相册权限；没有剪贴板读取接口。
- 未声明或未获授权 `network` 时没有网络请求能力；即使获得网络权限，也不能下载并执行远端脚本/原生代码，不能绕过 WebView 沙箱或访问任意文件系统。
- 定位不能写入，只能读取当前快照；文件只能访问 `ZenLink/Plugins/` 且受 `file_read` / `file_write` 权限约束；`pickFile` / `exportFile` 只能访问用户在系统界面明确选择的单个文件。
- 没有跨插件自动调用、后台同步或直接读取其他插件私有存储/文件的接口；`data_handoff` 仅提供用户主动触发的单槽标准 JSON 交接。

---

## 7. 视觉、字体与图表规范

### 7.1 视觉与体验

- 与 App 的 Mochi 设计系统一致：深色分组底、26px 大圆角卡片、青绿色强调色 `#8BD5C2`、Noto Sans 正文（15px / 1.55）与数字等宽 Maple Font；不使用旧版黄色 HUD 皮肤。
- 组件统一走 SDK 类名（`.card` / `.chips` / `.chip` / `.btn` / `.field` / `.kv` / `.pill` / `.fold` / `.table-wrap` / `.zl-steps` / `.zl-check` / `.zl-toast`），不要在插件里自造一套按钮或卡片风格。
- 顶部不要自造假标题栏（App 已有 MochiTitleBar：返回键 + 插件名 + `code · category` + 离线标签）；页面从内容开始即可。
- 卡片间距 14px，页面左右留白 16px，底部留 32px 安全区。
- 数值输入使用 `inputmode="decimal"` 或 `"numeric"`，方便手机数字键盘。
- 结果区域保持稳定高度，避免每次输入导致页面跳动。
- 重要结果/表格较长时可横向滚动容器 `overflow-x:auto`，不要让整个页面横向滚动。
- 文案面向普通拍摄用户：简洁、易懂、少用开发术语，不解释插件如何工作（详见 §5.1.1）；不使用营销夸张词；数据口径不确定时在页面底部标注「估算/仅供参考」。
- 需要打印的刻度条可加 `@media print` 样式，但默认按手机屏幕优化。

### 7.2 字体规范（Mochi 正文 + Maple 数字）

正文与标题跟随 App 的 Mochi 规范使用系统 Noto Sans（`font-family: "Noto Sans SC", "Noto Sans CJK SC", system-ui, sans-serif`）；数值、参数表、时间码等需要等宽对齐的文本使用随包打包的 [Maple Font](https://github.com/subframe7536/maple-font) 子集（`--zl-mono`，推荐 `Maple Mono NF CN` 或 `Maple Mono CN`）。

- **随包本地化**：把字体子集文件放在包内（如 `assets/fonts/maple-subset.woff2`），用 `@font-face` 引入；禁止使用在线字体 CDN 或 Google Fonts。
- **按需子集化**：完整 Maple Font 体积较大，需按插件实际用到的汉字、数字、符号生成子集（建议 `woff2`），避免触及单文件 16 MB / 总大小 32 MB / 160 个文件的上限。
- **许可证**：Maple Font 使用 SIL OFL 1.1，再分发字体子集时请保留其许可证说明（可放在包内文本文件或页面「关于」中）。
- **字体回退**：始终保留等宽与系统中文字体回退，字体加载失败时页面仍可读。

```css
@font-face {
  font-family: "Maple Mono NF CN";
  src: url("assets/fonts/maple-subset.woff2") format("woff2");
  font-style: normal;
  font-display: swap;
}

:root {
  --zl-font: "Noto Sans SC", "Noto Sans CJK SC", "Noto Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
  --zl-mono: "Maple Mono NF CN", "Maple Mono CN", ui-monospace, "Noto Sans CJK SC", monospace;
  font-family: var(--zl-font);
  font-variant-numeric: tabular-nums;
}
```

### 7.3 图表规范（Apache ECharts）

插件需要折线图、柱状图、饼图、仪表盘、热力图等图表时，默认使用 [Apache ECharts](https://github.com/apache/echarts)（Apache-2.0），并**本地打包**后加载，禁止使用在线 CDN。

- 将 `echarts.min.js` 放到包内（如 `vendor/echarts.min.js`），通过 `<script src="vendor/echarts.min.js"></script>` 引入；体积紧张时可用 ECharts 官方在线定制构建，只包含所需图表与组件。
- 页面无图表需求时不要打包 ECharts；不要为了一个小进度条引入整套图表库。
- 使用 App 深色 Mochi 配色：坐标轴 `#3A4540` / 网格 `rgba(255,255,255,.08)`，次要文字 `#8B9792`，主数据 `#8BD5C2`，危险/异常 `#FF9E9E`，正常/成功 `#9BE3B0`，警告 `#F4C97A`；图表文字用 Noto Sans，数值刻度可用 Maple Font。
- 移动端优先：容器给定明确高度，监听容器尺寸变化调用 `chart.resize()`；图表外提供关键数值或可展开的数据表，避免只能靠触摸提示读数。
- 地图类图表不要请求在线 GeoJSON，所需地图数据必须本地打包；数据为空或网络失败时显示空状态/离线提示，不要显示破损画布。
- 页面关闭或切换时调用 `chart.dispose()`，移除 resize 监听，避免内存泄漏。

```js
const el = document.getElementById('chart');
const chart = echarts.init(el, null, { renderer: 'svg' });
chart.setOption({
  backgroundColor: 'transparent',
  textStyle: {
    fontFamily: '"Maple Mono NF CN", "Maple Mono CN", ui-monospace, monospace',
    color: '#8A8A8E'
  },
  grid: { left: 44, right: 16, top: 24, bottom: 32 },
  xAxis: {
    type: 'category',
    data: ['20:00', '21:00', '22:00'],
    axisLine: { lineStyle: { color: '#2A2B30' } },
    axisLabel: { color: '#8A8A8E' }
  },
  yAxis: {
    type: 'value',
    splitLine: { lineStyle: { color: 'rgba(255,255,255,.08)' } },
    axisLabel: { color: '#8A8A8E' }
  },
  series: [{
    type: 'line',
    smooth: true,
    data: [12, 18, 9],
    lineStyle: { color: '#FFE100' },
    itemStyle: { color: '#FFE100' }
  }]
});

const resizeObserver = new ResizeObserver(() => chart.resize());
resizeObserver.observe(el);
window.addEventListener('pagehide', () => {
  resizeObserver.disconnect();
  chart.dispose();
});
```

---

## 8. 本地开发、打包与提交

### 8.1 打包成 `.zltool`

`.zltool` 就是 zip，必须满足 §3.2。用 Python 打包示例（推荐固定时间戳保证可复现）：

```python
import os, zipfile

src = "myplugin"          # 包含 manifest.json 与 index.html 的目录
out = "myplugin.zltool"
with zipfile.ZipFile(out, "w", zipfile.ZIP_DEFLATED, compresslevel=9) as zf:
    for base, _, names in os.walk(src):
        for name in sorted(names):
            full = os.path.join(base, name)
            rel = os.path.relpath(full, src).replace(os.sep, "/")
            info = zipfile.ZipInfo(rel, date_time=(2026, 1, 1, 0, 0, 0))
            info.compress_type = zipfile.ZIP_DEFLATED
            info.external_attr = 0o644 << 16
            zf.write(full, rel)
```

也可以直接右键把 `manifest.json` 和网页文件压缩为 zip，再把扩展名改为 `.zltool`（注意不要多包一层无关目录）。

### 8.2 本地安装测试

1. 把 `.zltool` 放到手机 `ZenLink/Plugins/` 或任意可访问位置。
2. 打开 ZenLink →「插件」Tab → 右上角安装入口 →「从文件安装 .zltool 插件包」→ 选择文件。
3. 安装成功后插件出现在插件列表，点开验证：
   - 首次打开是否无白屏、无横向滚动、横竖屏正常；
   - 存储是否跨重开保留；
   - 声明了 `location` / `file_read` / `file_write` / `network` / `camera_read` / `data_handoff` / `dialog` / `notification` / `events` 时，安装或更新是否弹出权限清单提示；拒绝授权时是否给出明确提示并仍可降级使用；
   - 定位不可用时是否有手动输入经纬度/城市回退；
   - 导出/导入文件是否默认写入并读取 `ZenLink/Plugins/`，权限被拒时是否有提示；
   - 声明 `network` 且同意后，外部 HTTPS 请求是否可用；拒绝授权或断网时是否保留离线/手动方案；
   - 未声明 `network` 时外部网络请求应被拦截；页面内 `<a href>` 外链点击应被拦截，只能走 `openExternal`；
   - ECharts 与 Maple Font 是否从包内加载（断网/飞行模式仍正常显示与绘制）；
   - `pickFile` 选择文件、取消、超过 `maxBytes`、`exportFile` 选择保存位置/取消、分享文本/文件、复制到剪贴板、`vibrate` 与 `startTimer`/`cancelTimer` 是否均有正确的事件回调和页面提示；
   - 声明 `dialog` 时 `ZL.dialog` 与 `alert/confirm/prompt` 是否由宿主原生弹窗正常显示、确认/取消/输入返回值正确；未授权或重复打开时是否正确返回错误并保留页内提示；
   - 声明 `notification` 时 `ZL.notify` 是否在系统通知栏出现、点击回到 ZenLink，且系统关闭通知/未授权/频繁调用时返回对应错误并有页内提示；
   - 声明 `events` 时 `ZL.events.emit` / `on` / `recent` 能否收到实时事件、按 `sinceSeq`/`name` 补领，未授权与超长/非法事件名是否正确返回错误；
   - 页面关闭后重新打开，旧计时器不再派发；连续点击不会重复打开多个文件选择器；
   - 控制台是否无报错（错误会写入 App 运行日志，可在「设置 → 关于 → 运行日志」查看，tag 前缀 `ToolWeb`）。

### 8.3 常见安装失败原因

| 提示 | 原因 |
| --- | --- |
| 不是有效的 .zltool（zip）文件 | 不是有效 zip 或文件损坏 |
| 插件包缺少 manifest.json，或目录结构不符合 .zltool 规范 | manifest 不在根目录/单一顶层目录，或混放 |
| manifest.json 校验失败 | id 不符合 `com.zenlink.tool.<slug>`、entry 非法、hostApi≠1、minHostVersion 高于宿主、缺入口文件 |
| 插件包包含不允许的文件 | 出现非白名单扩展名，或路径以 `.` 开头、含空格/中文/双斜杠/`..` |
| 插件包过大 / 解压后超过上限 / 文件数量超过上限 | 超过 §3.2 限制 |
| 插件包压缩比或体积异常 | 疑似 zip 炸弹，重新压缩即可 |

### 8.4 发布到在线插件索引

在线安装依赖仓库中的 `plugins/index.json` 与同目录 `.zltool` 文件：

1. 仓库路径：Gitee `zenlink/zenlink` 与 GitHub `xxisgoodman/ZenLink` 的 `plugins/` 目录（两处内容保持一致）。
2. 把 `.zltool` 放到 `plugins/<slug>.zltool`。
3. `plugins/index.json` 格式 2（`file` 为相对 `plugins/` 的文件名；`sha256` 与 `size` 必须与实际文件一致且**缺失/非法时 App 会拒绝在线安装**；`permissions`、`author`、`authorUrl`、`license`、`sourceUrl`、`releaseNotes`、`files` 为市场治理元数据，App 会在列表与详情展示权限标签、作者/许可证、SHA-256 指纹与更新说明）：

```json
{
  "format": 2,
  "project": "ZenLink",
  "updated": "2026-12-20",
  "count": 1,
  "plugins": [
    {
      "id": "com.zenlink.tool.myplugin",
      "name": "我的拍摄计算器",
      "version": "1.0.0",
      "code": "GEN-99",
      "category": "风光与通用计算",
      "tagline": "一句话说明",
      "description": "更完整的说明",
      "order": 300,
      "iconKey": "tool",
      "offline": true,
      "permissions": ["camera_read"],
      "author": "你的名字",
      "authorUrl": "https://example.com/about",
      "license": "MIT",
      "sourceUrl": "",
      "releaseNotes": "首个版本发布",
      "files": 6,
      "file": "myplugin.zltool",
      "size": 12345,
      "sha256": "64位小写sha256十六进制"
    }
  ]
}
```

4. 生成方式：在本机 `tools/zltool_pack.py` 读取 `ZenLink Plugins/sources/<slug>/` 并输出 `.zltool` 与格式 2 的 `index.json`（自动附带包内权限、`author`（缺省 `ZenLink`）、`license`（缺省 `MIT`）、文件数与哈希）；发布时同步上传到两个仓库的 `plugins/` 目录。
5. 更新插件：递增 `version`，替换 `.zltool` 并更新 `index.json` 的 `sha256`/`size`；用户在插件安装页点「更新」即可覆盖安装，插件存储保留。
6. 市场治理：App 会校验下载包大小与 SHA-256（索引缺少合法 SHA-256 或大小异常时按钮禁用并拒绝安装），支持索引本地缓存与断网离线回退；安装后记录来源（在线市场/本地文件）与包 SHA-256 指纹；更新时单独标明新增权限并清理已移除的旧授权；详情支持查看作者/许可证/权限说明/指纹/更新说明，保存本机评分（仅本机），并可打开带插件身份/评分/哈希的 GitHub Issue 评价反馈或举报页面。旧版格式索引仍可解析，但权限标签会提示「安装时校验」。
7. 官方工作流插件：`sources/shootcheck`（编号 GEN-08，`com.zenlink.tool.shootcheck`）由 `workflow` 模板生成，演示三步拍摄前检查、标准 JSON 导入导出与 `data_handoff` 交接区；与其他插件联动时须显式点击导出/发布并遵循用户授权。

---

## 9. 开发检查清单（提交前逐项确认）

- [ ] `manifest.json` 是合法 JSON，`id` 唯一且符合 `com.zenlink.tool.<slug>`，`version` 已递增；建议填写 `author`、`license`、`releaseNotes`（以及可选的 HTTPS `authorUrl` / `sourceUrl`）
- [ ] `manifest.json` 与页面所有介绍/提醒文字面向普通用户：无开发术语、不说明插件如何工作、简洁易懂（§5.1.1）
- [ ] `entry` 指向真实存在的单层 HTML 文件，`minHostVersion` 不高于当前宿主
- [ ] zip 根目录或单一顶层目录包含 `manifest.json`；路径深度 ≤3、无非法字符、扩展名在白名单内
- [ ] 所有页面、脚本、数据、字体与图表库均随包本地打包；无 CDN、无在线字体、无远程核心脚本
- [ ] 使用了图表时默认采用 ECharts 并本地引入；使用了自定义字体时采用 Maple Font 本地子集并保留许可证说明
- [ ] `permissions` 按最小必要声明；首次使用定位/文件/网络/相机状态/数据交接/弹窗/通知/事件前页面内有明确用途提示，拒绝授权时有回退方案
- [ ] 声明 `network` 时只发起 HTTPS 请求，不加载远端代码，不静默上传用户输入/定位/照片等隐私数据，并支持断网降级
- [ ] 页面在 320px 宽与横屏下无横向滚动、无内容被遮挡
- [ ] `ZenLinkHost` 缺失时可降级运行（浏览器预览不报错）
- [ ] 存储读写带配额意识，异常返回 `false` 时有界面提示
- [ ] 声明 `location` 的插件在无定位/拒绝授权时有手动输入回退
- [ ] 声明 `camera_read` 的插件能处理 `granted=false`、未连接、仅蓝牙连接和字段为 `null` 的情况，并提供手动输入回退
- [ ] 导出/导入文件只用 `saveFile` / `listFiles` / `readFile`，按需声明 `file_write` / `file_read`，默认目录为 `ZenLink/Plugins/`
- [ ] 外链只通过 `openExternal` 且由用户点击触发
- [ ] 文件选择/导出使用 `pickFile` / `exportFile` 并处理取消与错误事件；不假设拥有任意文件路径访问权
- [ ] 剪贴板仅调用 `copyText`（不读取）；分享、触感和前台计时器有清晰反馈，计时器在页面关闭后不残留
- [ ] 所有异步结果监听 `zenlink:file-picked` / `zenlink:file-exported` / `zenlink:timer`，不使用已过时的请求 id
- [ ] 声明 `data_handoff` 时只在用户点击后发布/读取标准 JSON，校验 `zenlink.exchange/1` 的 `schema`/`type`/`payload`，未授权时给出提示并可回退到导出/导入文件
- [ ] 声明 `dialog` / `notification` / `events` 时处理未授权、系统关闭通知、弹窗占用、限频与非法事件名/payload，不把弹窗、通知或事件当作唯一交互路径，也不传输隐私或大文件
- [ ] 不包含任何试图写入相机、绕过 WebView 权限拦截、执行原生代码或访问其他插件私有数据的逻辑
- [ ] 安装到真机实测：权限提示、打开、刷新、旋转、返回、重开、卸载重装均正常

## 10. 官方 SDK 与模板（推荐）

`D:\code\ZenLink Plugins\sdk\` 提供可直接复用的官方 SDK、模板与脚本，详见 `sdk/README.md`：

- **统一资源**：`assets/zenlink-sdk.css`（设计 Token、卡片/表单/结果/权限提示/Toast）、`assets/zenlink-sdk.js`（`window.ZL` / `ZenLinkSDK` 封装，含浏览器预览降级）、`assets/zenlink-echarts-theme.js`（ECharts 暗色主题与 `mount`/`dispose`）。
- **四套模板**：`templates/basic`（基础表单 + 存储 + 导出/分享 + 前台计时器）、`templates/chart`（本地 ECharts + 暗色主题 + CSV 导出）、`templates/camera`（`camera_read` 只读相机状态 + 权限提示组件）、`templates/workflow`（分步拍摄前检查工作流 + 标准 JSON 导出/导入 + `data_handoff` 交接区）。
- **脚手架**：`py -3.10 sdk/tools/create_plugin.py <slug> [--template basic|chart|camera|workflow] [--author 名称] [--license MIT] [--author-url https://…] [--source-url https://…] [--release-notes 说明]`，自动复制最新 SDK、生成带治理字段的 manifest、替换页面占位符并尝试生成字体子集。
- **工具链**：`subset_font.py`（按插件文案生成 Maple Font WOFF2 子集，完整 Maple 源字体随 SDK 放在 `tools/fonts/`）、`preview.py`（本地浏览器预览，支持 `--mock-host` 注入 Mock 宿主与权限面板）、`validate.py`（单插件 manifest/资源/占位符/JS/字体校验，可 `--pack`）、`assets/zenlink-sdk.d.ts`（TypeScript 类型声明）、`build_echarts.mjs`（用 esbuild 按需打包 ECharts，默认 line/bar/pie，仅含所需图表与组件）。
- **总校验**：`py -3.10 D:\code\ZenLink\tools\verify_workspace.py [--gradle]` 一次检查索引哈希、插件源码、模板与 SDK 脚本、文档副本同步；`--gradle` 会额外运行 Android 单测与 Release 构建。

推荐新插件直接通过脚手架创建，避免重复实现宿主桥回退、Toast、权限提示与字体子集流程。`ZL` 的 `context()`、`camera()`、`storage`、`pickFile`、`exportFile`、`shareText`、`shareFile`、`copyText`、`vibrate`、`startTimer()`、`on()`、`exchange`、`dialog()`、`notify()`、`events`、`renderPermissionNotice()` 等方法签名与本章前文宿主 API 一致。
