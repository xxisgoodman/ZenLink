# ZenLink 插件开发规范（第三方 / AI 独立开发版）

> 版本：v1.3（2026-12-19）
> 适用宿主：ZenLink Android 0.23.67 及以上，宿主桥 `hostApi = 1`
> 目标读者：没有任何 App 源码的第三方开发者或 AI 编程工具。本文包含开发一个可安装 `.zltool` 插件所需的全部信息。

---

## 1. 插件是什么

ZenLink 插件是一个离线运行的单页 Web 应用，打包成 `.zltool`（实质是 zip 压缩包）。用户可以在 App 的「插件」页右上角通过两种方式安装：

1. **在线安装**：从 ZenLink 的 Gitee 仓库 `plugins/index.json` 读取列表并下载 `.zltool`（Gitee 不可用时 App 自动回退 GitHub 镜像）。
2. **从文件安装**：用户选择手机里的 `.zltool` 文件安装。

安装后的插件由 App 内置的 WebView 外壳全屏打开，通过唯一桥对象 `window.ZenLinkHost` 获取时间、主题、定位、独立存储与文件能力。插件**不接触相机、不读写相机参数、不联网、不访问任意文件系统**。

---

## 2. 兼容性与硬性边界

| 项目 | 规则 |
| --- | --- |
| 宿主 API | `hostApi: 1`（不填默认 1；填其他值会被拒绝） |
| 最低宿主版本 | `minHostVersion`，例如 `"0.23.67"`；宿主版本低于它时插件不加载 |
| 网络 | 禁止。WebView 只提供 `https://zenlink.local/tools/<folder>/...` 本包虚拟源，任何外部 HTTP/HTTPS/`file://`/`data:` 请求都会得到 404 |
| 页面导航 | 禁止。页面内链接点击不会跳转；外链只能调用 `ZenLinkHost.openExternal(url)` |
| 相机 | 完全不可用。插件在未连接相机时也必须完整可用 |
| 定位 | 默认无。manifest 声明 `"permissions": ["location"]`，用户安装后弹窗允许才可获得只读定位快照 |
| 文件 | 只能通过宿主桥读写 `ZenLink/Plugins/`，不能直接访问任意路径 |
| 原生代码 | 不允许。只接受静态网页资源（HTML/CSS/JS/JSON/图片/字体/CSV/TXT/MD/SVG） |
| 外部依赖 | 不允许 CDN、在线字体、在线脚本；所有资源必须打进包里 |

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
└── assets/
    └── icon.png       # 可选
```

zip 包内可以把 `manifest.json` 与入口文件直接放在 zip 根目录，也可以整体放在**同一个顶层文件夹**里（例如 `myplugin/manifest.json` + `myplugin/index.html`）。两种形式 App 都接受；不能混合。

### 3.2 文件与大小限制

| 限制 | 数值 |
| --- | --- |
| zip 压缩包大小 | ≤ 16 MB |
| 解压后总大小 | ≤ 32 MB |
| 单个文件大小 | ≤ 16 MB |
| 文件数量 | ≤ 160 个 |
| 压缩比 | 解压总大小 ≤ 压缩大小 × 200 |
| 路径深度 | 最多 3 层（例如 `data/sub/a.json`） |
| 允许的扩展名 | `html htm css js json txt csv md svg png jpg jpeg webp gif ico woff woff2 ttf otf` |
| 文件名/目录名 | 每段匹配 `^[A-Za-z0-9_][A-Za-z0-9._-]{0,63}$`，不能以 `.` 开头、不能含 `..`、不能有空格或中文 |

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
| `iconKey` | string | 可选 | `tool` | 图标键：`moon` / `exposure` / `portrait` / `video` / `tool`（其他值会回退 `tool`） |
| `offline` | boolean | 可选 | `true` | 插件为纯离线时保持 `true`，顶栏显示「离线」 |
| `entry` | string | 可选 | `index.html` | 入口文件名，规则见 §3.2 |
| `hostApi` | int | 可选 | `1` | 必须为 `1` |
| `minHostVersion` | string | 建议 | 空 | 例 `"0.23.67"`；宿主版本低于此值时不加载 |
| `permissions` | string[] | 可选 | `[]` | 目前仅支持 `location`；声明后才能申请定位快照 |

> 注意：`name`/`tagline` 中不要使用生僻 emoji 或特殊符号；宿主字体为系统默认字体，中文和常规 ASCII 最稳。

---

## 5. 页面与交互规范

### 5.1 基本要求

- 单页/多页均可，但**所有 HTML/CSS/JS/数据都在包内**，不能请求外网。
- 必须包含 `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`。
- 适配竖屏手机（约 320–430dp 宽）与横屏；避免固定像素宽度导致横向滚动。
- 背景建议使用 App 同款深色配色：
  - 背景 `#08090A` / 面板 `#18191C` / 卡片 `#1B1C1F`
  - 主文字 `#F4F4F5` / 次文字 `#8A8A8E`
  - 主强调色（黄）`#FFE100` / 强调色上的深色文字 `#141005`
  - 危险色 `#F04E52` / 成功色 `#2EC76B`
- 所有可点击控件触控区域 ≥ 44×44 px；输入框使用 `font-size: 16px` 以上避免 iOS/Android 自动缩放。
- 不要使用 `alert()` / `confirm()` 做关键交互（WebView 可能不展示）；用页内提示或状态条。
- 不要依赖 `history.pushState` 或页面跳转；导航由 App 顶栏返回键负责。
- 所有计算逻辑放在本地 JS，纯函数优先，便于自己写 Node 测试。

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
    font-family: -apple-system, "Noto Sans CJK SC", "PingFang SC", system-ui, sans-serif;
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
  <p class="muted">离线可用 · 不连接相机 · 不访问网络</p>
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

### 6.4 文件能力（统一落盘到 `ZenLink/Plugins/`）

插件不能直接访问文件系统；需要保存或导入文件时，**必须**通过以下宿主方法，所有文件统一放在共享存储的 `ZenLink/Plugins/` 目录，不得在 `DCIM`、`Pictures`、`Download` 等系统目录创建文件：

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `saveFile(name, base64Data)` | `string \| null` | 把字节保存到 `ZenLink/Plugins/<name>`（重名自动加 `(1)`）。成功返回相对路径 `ZenLink/Plugins/<实际文件名>`；失败返回 `null` |
| `listFiles()` | JSON 数组字符串 | 列出 `ZenLink/Plugins/` 下全部文件名，例如 `["a.csv","data.json"]` |
| `readFile(name)` | `string \| null` | 读取 `ZenLink/Plugins/` 下指定文件的 Base64；文件不存在或超过 1 MB 返回 `null` |

限制与约定：

- `name` 必须是单个文件名：长度 ≤ 120，不能包含 `/`、`\`、`..`，允许字母、数字、点、下划线、连字符、空格与常用汉字。
- `saveFile` 单次写入内容 ≤ 5 MB；空内容或超限返回 `null`。
- 需要宿主已获得「所有文件访问权限」；未授权时 `saveFile` 返回 `null`，`listFiles` 返回 `[]`，`readFile` 返回 `null`。插件应在 UI 中提示用户到「设置 → 关于 → 权限」或首次启动弹窗授权，并允许重试。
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
  status.textContent = '保存失败：请确认已授予文件访问权限，且文件不超过 5 MB';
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

### 6.5 明确没有的能力

- 没有任何相机 / PTP / 取景 / 快门 / 曝光 / 文件回传接口。
- 没有后台运行、通知、剪贴板、设备标识、通讯录、相册权限。
- 没有网络请求接口；WebView 拦截一切外部请求。
- 定位不能写入，只能读取当前快照。

---

## 7. 视觉与体验建议

- 与 App 一致的深色 HUD 风格：深底、细描边圆角卡片（12–18px）、黄色 `#FFE100` 只用于主按钮与关键数字、正文灰白分级。
- 顶部不要自造假标题栏（App 已有返回键 + 插件名 + `code · category` + 离线标签）；页面从内容开始即可。
- 卡片间距 10–12px，页面左右留白 16–18px，底部留 28–32px 安全区。
- 数值输入使用 `inputmode="decimal"` 或 `"numeric"`，方便手机数字键盘。
- 结果区域保持稳定高度，避免每次输入导致页面跳动。
- 重要结果/表格较长时可横向滚动容器 `overflow-x:auto`，不要让整个页面横向滚动。
- 文案简洁、专业，不使用营销夸张词；数据口径不确定时在页面底部标注「估算/仅供参考」。
- 需要打印的刻度条可加 `@media print` 样式，但默认按手机屏幕优化。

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
   - 定位声明后是否弹授权；拒绝授权时是否有手动输入回退；
   - 导出/导入文件是否默认写入并读取 `ZenLink/Plugins/`；
   - 页面内是否有任何外链点击 / 网络请求（应被拦截）；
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
3. `plugins/index.json` 格式（`file` 为相对 `plugins/` 的文件名，`sha256` 与 `size` 必须与实际文件一致，App 下载后会校验）：

```json
{
  "format": 1,
  "project": "ZenLink",
  "updated": "2026-12-19",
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
      "file": "myplugin.zltool",
      "size": 12345,
      "sha256": "64位小写sha256十六进制"
    }
  ]
}
```

4. 生成方式：在本机 `tools/zltool_pack.py` 读取 `ZenLink Plugins/sources/<slug>/` 并输出 `.zltool` 与 `index.json`；发布时同步上传到两个仓库的 `plugins/` 目录。
5. 更新插件：递增 `version`，替换 `.zltool` 并更新 `index.json` 的 `sha256`/`size`；用户在插件安装页点「更新」即可覆盖安装，插件存储保留。

---

## 9. 开发检查清单（提交前逐项确认）

- [ ] `manifest.json` 是合法 JSON，`id` 唯一且符合 `com.zenlink.tool.<slug>`，`version` 已递增
- [ ] `entry` 指向真实存在的单层 HTML 文件，`minHostVersion` 不高于当前宿主
- [ ] zip 根目录或单一顶层目录包含 `manifest.json`；路径深度 ≤3、无非法字符、扩展名在白名单内
- [ ] 所有资源离线自包含，无 CDN、无在线字体、无网络请求
- [ ] 页面在 320px 宽与横屏下无横向滚动、无内容被遮挡
- [ ] `ZenLinkHost` 缺失时可降级运行（浏览器预览不报错）
- [ ] 存储读写带配额意识，异常返回 `false` 时有界面提示
- [ ] 声明 `location` 的插件在无定位/拒绝授权时有手动输入回退
- [ ] 导出/导入文件只用 `saveFile` / `listFiles` / `readFile`，默认目录为 `ZenLink/Plugins/`
- [ ] 外链只通过 `openExternal` 且由用户点击触发
- [ ] 不包含任何试图读写相机、绕过 WebView 拦截、执行原生代码或访问其他插件数据的逻辑
- [ ] 安装到真机实测：打开、刷新、旋转、返回、重开、卸载重装均正常
