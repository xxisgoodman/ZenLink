# 工具插件宿主规范（v1.3）

> 建立日期：2026-12-17　更新日期：2026-12-20　适用版本：0.23.67（versionCode 131）
> 状态：v1 宿主与首批 4 插件已真机走查（2026-12-17，vivo V2324A）；v1.1 加固 + 第二批 16 插件已编译/单测通过；**v1.2 落地 `.zltool` 安装路径、虚拟源加载、内置包全部转为 `.zltool`，并新增第三批 5 个插件**（共 25 个）。v1.2 新功能已在 vivo 真机走查工具页/导入卸载/BIRD-02/AST-02/VID-02，但未连相机、未逐项走查全部插件　证据等级：代码证据 + 648 项单测 + 部分真机走查
> 关联文档：[资料库总索引](../README.md)、[tool-plugin-catalog.md](tool-plugin-catalog.md)（插件清单与路线）、[plugin-development-guide.md](plugin-development-guide.md)（第三方/AI 独立开发规范）、[file-storage.md](file-storage.md)（ZenLink 目录规范）、[open-source-gap-analysis.md](open-source-gap-analysis.md)、[roadmap-wifi.md §24.90–§24.92、§24.102](../04-devlog/roadmap-wifi.md)
> 关联代码：`android/app/src/main/java/com/zenlink/app/tools/ToolPlugin.kt`、`ToolPolicy.kt`、`ToolPackagePolicy.kt`、`ToolInstaller.kt`、`PluginMarket.kt`、`ToolHostBridge.kt`、`core/ZenLinkFiles.kt`、`ui/ToolsPage.kt`、`ui/ToolPluginPage.kt`、`ui/MainScreen.kt`；单测 `app/src/test/java/com/zenlink/app/tools/ToolPluginPolicyTest.kt`；独立插件源与安装包 `D:\code\ZenLink Plugins\sources\`、`D:\code\ZenLink Plugins\*.zltool`、`index.json`（App 内不再内置任何插件包）
> 真机走查：2026-12-17 vivo V2324A（v1 首批 4 个插件页面与 `ZenLinkHost` 定位/存储桥通过）；2026-12-18 vivo 真机（不连相机）走查工具页 25 个内置包加载、BIRD-02 地图下钻/日历/统计/鸟种、AST-02、VID-02，以及 `.zltool` 导入→安装→卸载链路通过；插件宿主不涉及相机连接

---

## v1.3 变更（2026-12-19，0.23.67）

> 本节优先于后文历史描述；与旧版「内置包」相关的内容均已作废。

- App **不再内置任何插件包**：从 APK 移除 `assets/tools/` 与 `assets/zltool/`；插件源与 `.zltool` 独立存放在 `D:\code\ZenLink Plugins\`（0.23.69 新增 6 个后共 31 个）。
- 升级自旧版时 `ToolInstaller.cleanupLegacyBundled()` 清理 `filesDir/tool_plugins/` 下 `.origin=bundled` 的旧内置插件目录；App 首次打开插件页为空，由用户按需安装。
- 安装入口新增**在线安装**：`PluginMarket` 从 Gitee `plugins/index.json` 拉取列表（失败回退 GitHub），下载 `.zltool` 后校验 `size` 与 `sha256`，再走 `ToolInstaller.installBytes()` 的完整包校验与原子安装；同时保留本地文件导入。
- 所有已安装插件均可卸载；manifest 声明 `location`、`file_read`、`file_write` 或 `network` 时，安装/更新后弹窗逐项授权，插件卡片显示权限状态并提供「权限」入口查看与撤销；卸载清理全部授权。
- 宿主桥受控文件能力：`saveFile(name, base64)`、`listFiles()`、`readFile(name)`，统一限定在 `ZenLink/Plugins/` 目录（5 MB 写入上限 / 1 MB 读取上限 / 单层安全文件名）；`saveFile` 需 `file_write` 授权，`listFiles`/`readFile` 需 `file_read` 授权，且仍受 App 系统共享存储访问权限约束。
- 文件存储规范：共享存储只允许根目录 `ZenLink/`，固定子目录 `Photos/Videos/Exports/Recipes/Plugins/QRCode/Logs`，详见 [file-storage.md](file-storage.md)。
- 第三方/AI 独立开发规范见 [plugin-development-guide.md](plugin-development-guide.md)。

---

## 0. 结论速览

工具中心采用 **「manifest 驱动的 HTML/CSS/JS 工具包 + 原生 WebView 外壳 + 极窄 JS 桥」**：

| 做法 | 代价 | 结论 |
| --- | --- | --- |
| 每个工具写成原生 Compose 页面 | 每加一个工具都要改 Kotlin、重编译、改导航；与「将来安装插件」目标冲突 | 不作为插件形态 |
| HTML 工具包以 `.zltool`（zip）安装到私有目录，由 `manifest.json` 描述，宿主统一用 WebView 打开 | 需要定义 manifest 与宿主桥；WebView 外侧要自己做深色壳与安全边界 | **v1.3 采用（独立安装包 + 在线/本地安装）** |
| 远程 H5 / 在线加载 | 依赖网络与域名托管，无法保证离线；安全面更大 | 不做 |

核心约定（与 [tool-plugin-catalog.md](tool-plugin-catalog.md) 一致）：

- **v1 插件不访问 PTP、不读写相机参数、不依赖相机连接**，未连相机也能用。
- 宿主桥 `ZenLinkHost` 只暴露：上下文（时间 / 主题 / 插件 id / hostApi / 受控的当前定位快照）、插件独立键值存储（带配额与删除/清空）、打开 http/https 外链（限频）、`ZenLink/Plugins/` 下的受控文件保存/列表/读取（v1.3，v1.4 起按 `file_read`/`file_write` 授权隔离）；v1.5 起增加只读 `getCamera()`，v1.6 起增加文件选择/导出/分享/剪贴板/触感/前台计时，v1.7 起增加 `data_handoff` 单槽标准 JSON 交接。
- v1.1 加固：WebView 只允许加载本插件包资产（v1.4 起仅在声明并获 `network` 授权时放行外部 HTTPS 请求，其余仍 404）、禁止页面导航、关闭跨源文件访问与混合内容；manifest 校验 id/entry/folder/重复 id/hostApi/minHostVersion；存储限配额并改用哈希 prefs 文件名；渲染进程崩溃/加载失败/控制台日志/旋转状态均有兜底。
- v1.4（2026-12-20）：落地四类可选权限 `location`、`file_read`、`file_write`、`network`；`ToolInstallStore` 按插件 × 权限持久化授权，安装/更新弹窗可逐项勾选，插件卡片可查看/撤销；宿主桥按授权拒绝文件读写，WebView 仅在 `network` 授权下放行外部 HTTPS，虚拟源 `zenlink.local` 永不放行到外网。
- v1.5（2026-12-20）：新增可选权限 `camera_read` 与只读桥方法 `getCamera()`，返回当前连接状态、机型/镜头/焦距、曝光参数、电量与存储卡剩余快照（`PluginCameraStatus.toJson`）；由 MainScreen 的 `wifiState` / `exposure` / `movieMode` / 蓝牙链路快照组合，宿主不发送额外 PTP 命令、不提供任何写入接口。
- v1.6（2026-12-20）：新增系统能力桥：`pickFile`（系统文档选择器，异步事件 `zenlink:file-picked`）、`exportFile`（SAF 保存到用户指定位置，事件 `zenlink:file-exported`）、`shareText` / `shareFile`（FileProvider 缓存 `cache/exports/plugins/<id>/` 临时授权）、`copyText`（只写剪贴板）、`vibrate`（WebView 轻触感，无 VIBRATE 权限）、`startTimer` / `cancelTimer`（前台 Handler 计时器，事件 `zenlink:timer`，页面/桥销毁时自动清理）；文件传输上限 8 MB，全部无需额外 manifest 权限。
- v1.7（2026-12-20）：新增可选权限 `data_handoff` 与宿主单槽交接区：`handoffPublish` / `handoffPeek` / `handoffConsume` / `handoffClear`；只接受标准 JSON 对象（≤256 KB），宿主自动附加 `senderId` / `storedAt`，超过 7 天自动清理；全局单槽但仅存放用户主动交接的数据，不暴露其他插件私有存储/文件；配套官方 SDK `ZL.exchange`（`zenlink.exchange/1` 标准信封）与 `workflow` 工作流模板。
- v1.8（2026-12-20）：市场治理与生态：`manifest.json` 增加可选 `author` / `authorUrl` / `license` / `sourceUrl`；`zltool_pack.py` 输出格式 2 的 `index.json`（附带 `permissions` / `author` / `authorUrl` / `license` / `sourceUrl` / `files`）；[PluginMarket.kt] 解析治理字段并在列表展示权限标签，[ToolsPage.kt] 详情弹窗展示作者/许可证/权限说明/SHA-256 指纹，支持本机评分（`zenlink_plugin_ratings`）与 GitHub Issue 预填举报链接（`PluginGovernancePolicy`）；安装时在线包与本地包都在 `zenlink_tool_meta` 记录 SHA-256 与来源（`market`/`local`），卸载时清理。
- v1.9（2026-12-20）：发布前优化：在线安装 fail-closed（索引必须带合法 SHA-256 与正数大小，异常条目禁用安装并在详情提示）；索引缓存到 `filesDir/plugin_market/index.json`，Gitee/GitHub 均失败时回退离线缓存并显示索引更新时间，支持手动刷新；更新新增权限在弹窗单独标明，新 manifest 移除的旧授权自动清理；详情增加 `releaseNotes` 更新说明与 GitHub Issue 评价反馈入口；新增官方工作流插件 `shootcheck`（GEN-08）；SDK 新增 `preview.py --mock-host`、`validate.py`、`zenlink-sdk.d.ts` 与 `tools/verify_workspace.py`。
- v1.2：`.zltool` 安装路径已实施（zip 导入、大小/文件数/压缩比/路径白名单、原子替换、卸载清理存储、定位授权弹窗）；WebView 改用虚拟 https 源 `https://zenlink.local/tools/<folder>/...`，`allowFileAccess=false`。
- v1.3：**App 移除全部内置插件包**；`ToolInstaller.syncBundled` 删除，改为 `cleanupLegacyBundled` 清理旧内置目录；新增 `PluginMarket` 在线安装（Gitee 首选 / GitHub 备用、索引与 SHA-256/大小校验）与 `ZenLinkHost.saveFile/listFiles/readFile`（仅限 `ZenLink/Plugins/`）。
- 已落地 **25 个纯离线插件**：首批 4 个 + 第二批 16 个 + 第三批 5 个（AST-02、GEN-03、POR-02、VID-02、BIRD-02）。

---

## 1. 术语与工具包形状

- **工具包**（`.zltool`）：一个 zip，根目录（或单层包裹目录）包含 `manifest.json` 与自包含的 `index.html`（可带同目录静态 css/js/数据脚本/图片/字体）。不依赖任何网络资源。
- **独立工具包**：源码放在 `D:\code\ZenLink Plugins\sources\<folder>\`，由 `tools/zltool_pack.py` 打成 `D:\code\ZenLink Plugins\<slug>.zltool` 并生成 `index.json`；App 内不再携带任何插件包，旧版内置目录由 `ToolInstaller.cleanupLegacyBundled()` 清理。
- **在线安装**：`PluginMarket.fetchIndex()` 读取 Gitee `plugins/index.json`（失败回退 GitHub），`PluginMarket.install()` 下载 `.zltool` 并校验大小/SHA-256 后调用 `ToolInstaller.installBytes()`；安装到 `filesDir/tool_plugins/<folder>/`。
- **本地文件安装**：用户在插件页右上角安装入口选择 `.zltool`（建议放在 `ZenLink/Plugins/`），由 `ToolInstaller.install` 校验并安装到同一目录。
- **宿主编译产物**：`ToolPlugin`（`tools/ToolPlugin.kt`）；`ToolRepository.loadAll(context, hostVersion)` 先清理旧版内置目录，再扫描 `filesDir/tool_plugins/`，解析并校验后按 `order`、`code` 排序；非法/重复/不兼容的包记录 AppLog 警告并忽略；不再回退任何内置资产；**不在 Kotlin 里硬编码插件列表**。

目录形状（安装后 / 源目录一致）：

```
filesDir/tool_plugins/<folder>/
├── manifest.json
├── index.html          ← 默认入口，可由 manifest 的 entry 指定（v1 仅允许包内单层文件名）
├── .origin             ← user（安装器写入；旧版 bundled 目录会被自动清理）
└── （可选）同目录或最多 3 层静态资源，路径必须位于本包文件夹内
```

WebView 加载地址改为虚拟源 `https://zenlink.local/tools/<folder>/<entry>`（`ToolPlugin.pageUrl()` / `ToolPackagePolicy.urlFor`），由 `shouldInterceptRequest` 从安装目录读取；不再使用 `file:///android_asset`。

---

## 2. manifest.json 字段

| 字段 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | string | **是** | — | 全局唯一，必须匹配 `^com\.zenlink\.tool\.[a-z0-9_]+$`；也是独立存储的隔离键。非法或缺失则整个包被忽略 |
| `code` | string | 否 | `""` | 清单编号，如 `AST-01`；卡片与插件页顶栏副标题显示 |
| `name` | string | 否 | 目录名 | 显示名称 |
| `category` | string | 否 | `工具` | 分类中文名 |
| `tagline` | string | 否 | `""` | 卡片一句话简介 |
| `description` | string | 否 | `""` | 更长的说明（预留给详情/安装页） |
| `version` | string | 否 | `1.0.0` | 插件版本，卡片显示 `v…` |
| `order` | int | 否 | `100` | 排序权重，升序；同权重按 `code` |
| `iconKey` | string | 否 | `tool` | 卡片图标键：`moon` / `exposure` / `portrait` / `video` / `tool` |
| `offline` | boolean | 否 | `true` | 是否离线可用；插件页顶栏显示「离线 / 在线」标签 |
| `entry` | string | 否 | `index.html` | 入口文件相对名；必须匹配 `^[A-Za-z0-9_][A-Za-z0-9._-]{0,127}$` 且不含 `..`、`/`、`\`、绝对路径 |
| `hostApi` | int | 否 | `1` | 插件期望的宿主桥 API 版本；当前仅支持 `1`，其它值拒绝加载 |
| `minHostVersion` | string | 否 | `""` | 最低宿主版本（如 `0.23.66`）；按数字段比较，高于当前 `BuildConfig.VERSION_NAME` 或格式非法则拒绝加载并记日志 |
| `permissions` | string[] | 否 | `[]` | 权限声明；支持 `location`（只读定位快照）、`file_read`（列出/读取 `ZenLink/Plugins/`）、`file_write`（保存到 `ZenLink/Plugins/`）、`network`（外部 HTTPS 数据请求）、`camera_read`（只读相机状态快照）、`data_handoff`（用户主动触发的单槽标准 JSON 交接）；侧载包需声明并获用户授权，授权状态存 `zenlink_tool_grants`（按 `permission:pluginId` 键） |
| `author` | string | 否 | `""` | 作者/发布者名称（≤48 字符），显示在插件详情；在线索引缺省为 `ZenLink` |
| `authorUrl` | string | 否 | `""` | 作者主页，仅接受外部 HTTPS，否则忽略 |
| `license` | string | 否 | `""` | 许可证名称（≤32 字符），如 `MIT`；在线索引缺省为 `MIT` |
| `sourceUrl` | string | 否 | `""` | 项目/源码主页，仅接受外部 HTTPS，否则忽略 |
| `releaseNotes` | string | 否 | `""` | 当前版本更新说明（≤800 字符），展示在插件详情弹窗；打包时写入在线索引 |

校验规则（`ToolManifestPolicy`，纯 Kotlin 可单测）：

- 文件夹名：`^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$`，拒绝 `..`/斜杠/反斜杠/绝对路径。
- 重复 `id`：文件夹按名称排序后**先到先得**，后续重复 id 记日志并忽略，结果确定可复现（未来内置包优先于侧载包）。
- 只扫描含 `manifest.json` 的目录；解析失败或缺字段不崩溃，只跳过。
- 现有 4 个首批 manifest 未写 `hostApi/minHostVersion/permissions`，按默认值兼容；第二批 16 个已显式写 `hostApi: 1`、`minHostVersion: "0.23.66"`，AST-05 声明 `permissions: ["location"]`。

---

## 3. 宿主壳与导航

### 3.1 底部 Tab

- `MainScreen.kt` 新增 `TAB_TOOLS = 2`，底部栏视觉顺序为 **拍摄 / 定位 / 工具 / 设置**——「工具」紧挨「定位」右侧。
- 顶栏标题切到「工具」；`tab == TAB_TOOLS` 时隐藏顶栏与拍摄通道相关的「加相机 / 相册」动作。
- `ToolsPage`（`ui/ToolsPage.kt`）：`LazyColumn`，`ToolsHero` + 插件卡片（横屏 `columns = 2`、竖屏 `1`）+ `ToolsFootnote` 说明；卡片全部字段来自 manifest，图标由 `iconKey` 映射。
- 点击卡片进入全屏 `ToolPluginPage`（非 Dialog），关闭返回工具页。

### 3.2 ToolPluginPage（v1.1 加固）

`ui/ToolPluginPage.kt`：

- 强制 `ForceDarkTheme` + `FullScreenPage(onBack, background = Ink, insets = pageInsets())`；顶栏为返回键、插件名、`code · category`、离线标签；内容区 `Box(Modifier.weight(1f))` 承载 WebView 或错误页。
- 用 `rememberUpdatedState(gps)` 把最新 `GpsStatus` 交给 `ToolHostBridge` 的定位回调；桥按 `plugin.id` remember，每个插件独立；定位是否可见由 `plugin.allowsLocation` 决定。
- WebView 安全边界（v1.2 虚拟源）：
  - `shouldInterceptRequest`：只处理 `https://zenlink.local/tools/<folder>/<path>` 且路径通过 `ToolPackagePolicy.isSafePackagePath`（1–3 层、静态后缀白名单、无 `..`/反斜杠/双斜杠）的请求，由 `ToolInstaller.openPackageAsset` 从当前包目录（内置缺失时回退 `assets/tools/<folder>/`）返回流并设置 MIME/UTF-8；其它（外网、兄弟插件目录、越界路径、file/content/data 等）统一返回空体 `404 Not Found`。**WebView 不能出网、不能读其它插件资产。**
  - `shouldOverrideUrlLoading`：恒返回 `true` 阻止页面内导航（不再自动拉起浏览器）；外链只能由插件显式调用 `ZenLinkHost.openExternal`。
  - `allowFileAccess = false`、`allowContentAccess = false`、`allowFileAccessFromFileURLs = false`、`allowUniversalAccessFromFileURLs = false`、`mixedContentMode = MIXED_CONTENT_NEVER_ALLOW`（不再需要 `file://` 与 `WebViewAssetLoader` 依赖，虚拟源由自定义拦截器提供）。
  - `javaScriptEnabled = true`、`domStorageEnabled = true`、关闭缩放控件；`addJavascriptInterface(bridge, "ZenLinkHost")`。
- 异常与生命周期：
  - `WebChromeClient.onConsoleMessage` 写入 AppLog（`ToolWeb`，按 error/warn/debug 分级，消息截断 300 字符）。
  - `onRenderProcessGone` 返回 `true`（不闪退），显示降级错误页并可“重新加载”；加载替换时先释放旧 WebView。
  - `onReceivedError` 主框架失败（含入口缺失）显示降级错误页与重试按钮。
  - `LifecycleEventObserver` 在 `ON_PAUSE/ON_RESUME` 调用 `webView.onPause()/onResume()`。
  - 旋转/进程重建：`rememberSaveable` + 自定义 `Saver<Bundle, Bundle>` 在系统保存状态时调用 `WebView.saveState`，恢复时 `restoreState`，恢复失败再 `loadUrl`，保留未持久化的表单输入。
  - `DisposableEffect` 离开页面时 `stopLoading → removeJavascriptInterface("ZenLinkHost") → destroy`。

---

## 4. `ZenLinkHost` 宿主桥 API（v1.1）

所有方法由 WebView 在 JavaBridge 后台线程调用；实现均线程安全（SharedPreferences 本身线程安全，存储写检查用锁串行化，UI Intent 投递到主线程 Looper）。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `getContext(): string` | JSON 字符串 | `{"now": 毫秒时间戳, "theme": "dark", "hostApi": 1, "pluginId": "...", "location": null \| {lat, lon, alt, accuracy, provider, timeMs}}`；仅当插件允许定位（内置/内置包，或侧载包声明 `permissions:["location"]` 且安装时用户授权）且 `GpsStatus.hasFix` 时返回定位对象，只读 |
| `getCamera(): string` | JSON 字符串 | 需 `camera_read` 授权；返回 `PluginCameraStatus.toJson()`：`granted/connected/wifiConnected/bleConnected/cameraName/manufacturer/model/firmware/batteryPercent/lensModel/lensSpec/focalLengthMm/movieMode/shootingMode/aperture/apertureLabel/shutterSeconds/shutterLabel/iso/isoLabel/exposureCompensationEV/exposureCompensationLabel/storageFreeShots/storageFreeBytes/storageCapacityBytes/storages`；未授权返回 `{"granted":false,"connected":false,...}`，只读快照 |
| `storageGet(key): string \| null` | 字符串或 `null` | 读取插件独立键值；非法 key 返回 `null` |
| `storageSet(key, value): boolean` | 是否接受 | 校验 key ≤64 字符、value UTF-8 ≤4KB、总键数 ≤64、总大小 ≤64KB；超限/非法忽略并记 AppLog，返回 `false`；`apply()` 异步落盘 |
| `storageRemove(key): boolean` | 是否存在并删除 | 删除单键；非法 key 或不存在返回 `false` |
| `storageClear()` | 无 | 清空当前插件全部键值 |
| `openExternal(url): boolean` | 是否接受 | 仅接受带 host 的 `http`/`https`；其它 scheme/空 host 忽略；800ms 内最多触发一次（防刷 Intent）；通过主线程 `ACTION_VIEW` 打开系统浏览器 |
| `saveFile(name, base64): string \| null` | 相对路径或 `null` | 需 `file_write` 授权；写入 `ZenLink/Plugins/<name>`（重名自动编号），单次 ≤5 MB；未授权/非法文件名/超限返回 `null` |
| `listFiles(): string` | JSON 数组 | 需 `file_read` 授权；列出 `ZenLink/Plugins/` 下文件名，未授权返回 `[]` |
| `readFile(name): string \| null` | Base64 或 `null` | 需 `file_read` 授权；读取 `ZenLink/Plugins/<name>`，单文件 ≤1 MB，未授权返回 `null` |
| `pickFile(optionsJson?): string \| null` | 请求 id 或 `null` | 打开系统文档选择器；`options` 支持 `accept`（最多 5 个 MIME）与 `maxBytes`（默认/上限 8 MB）；选中后 `window` 收到自定义事件 `zenlink:file-picked`，detail 为 `{requestId, cancelled, name, mime, size, base64?, error?}`；无需 `file_read` |
| `exportFile(name, base64, mime?): string \| null` | 请求 id 或 `null` | 打开 SAF「保存到」界面（`ACTION_CREATE_DOCUMENT`），写入后派发 `zenlink:file-exported`：`{requestId, name, saved, cancelled, size?, error?}`；内容 ≤8 MB |
| `shareText(text, title?): boolean` | 是否已拉起 | 非空文本 ≤200,000 字符，打开系统分享面板 |
| `shareFile(name, base64, mime?, title?): boolean` | 是否已拉起 | 文件 ≤8 MB，写入 `cacheDir/exports/plugins/<pluginId>/` 并通过 FileProvider 临时授权，打开系统分享面板 |
| `copyText(text): boolean` | 是否已发起 | 写入系统剪贴板（≤200,000 字符）；只写不读 |
| `vibrate(kind?): boolean` | 是否已请求 | `light`/`medium`/`strong` 轻触感反馈，经 WebView `performHapticFeedback`，无 VIBRATE 权限 |
| `startTimer(id, durationMs): boolean` | 是否已启动 | 前台计时器；`id` 1–64 位字母数字 `_-.`，`durationMs` 100 ms–24 h；同 id 覆盖；到点派发 `zenlink:timer`：`{id, durationMs, firedAt}` |
| `cancelTimer(id): boolean` | 是否存在并取消 | 取消指定前台计时器；`dispose()` 时清理全部计时器 |
| `handoffPublish(payloadJson): boolean` | 是否已写入 | 需 `data_handoff` 授权；只接受 JSON 对象字符串且 ≤256 KB（262,144 字符）；宿主包成 `{senderId, storedAt, payload}` 写入全局单槽 prefs `zenlink_tool_handoff` |
| `handoffPeek(): string \| null` | 包装 JSON 或 `null` | 需 `data_handoff` 授权；返回当前交接数据但不消费；为空、格式非法或超过 7 天返回 `null`（过期项自动清理） |
| `handoffConsume(): string \| null` | 包装 JSON 或 `null` | 需 `data_handoff` 授权；返回并清空当前交接数据 |
| `handoffClear(): boolean` | 是否已清空 | 需 `data_handoff` 授权；清空交接区 |

存储隔离与迁移：`ToolHostBridge` 为每个插件建独立 SharedPreferences 文件 `zenlink_tool_<sha256(id) 前 16 字节 hex>`（避免旧方案 `replace('.', '_')` 让 `a.b` 与 `a_b` 冲突）。首次打开若新文件为空，会把旧文件名 `zenlink_tool_<id 点换下划线>` 中的合法键值按配额一次性迁移并清空旧文件，保留首批插件既有设置。

存储配额常量（`ToolStoragePolicy`）：`MAX_KEY_LENGTH=64`、`MAX_VALUE_BYTES=4096`、`MAX_KEYS=64`、`MAX_TOTAL_BYTES=65536`。

### 4.1 明确不提供的能力（v1 边界）

- 任何 PTP / 相机控制 / 相机属性写入（包括曝光、快门、取景、快门释放）；`getCamera()` 仅提供只读状态快照。
- 定位写入或后台定位；只给 `getContext()` 里受控的当前快照。
- 除 `ZenLink/Plugins/` 受控保存/列表/读取与用户经 `pickFile` / `exportFile` 明确选择的单文件外，不能访问任意文件系统；不提供相册直写、通知、剪贴板读取、设备标识。
- 后台计时器/精确闹钟/后台唤醒：`startTimer` 仅在插件页打开期间有效，页面销毁自动清理。
- 未声明或未授权 `network` 时的任何外部网络请求；即使授权也仅允许外部 HTTPS，不提供宿主代理或域名白名单（CORS 仍由目标服务决定），虚拟源 `zenlink.local` 永不放行到网络。
- 没有跨插件自动调用、后台同步或读取其他插件私有存储/文件的接口；`data_handoff` 仅开放用户主动发布/消费的单槽标准 JSON 数据，未授权时返回 `false`/`null`。

### 4.2 页面内调用示例

```js
const host = window.ZenLinkHost;
const ctx = host ? JSON.parse(host.getContext()) : { now: Date.now(), hostApi: 1, location: null };
const savedNd = host ? host.storageGet('lastNd') : null;
host && host.storageSet('lastNd', String(ndValue));
host && host.storageRemove('oldKey');
// 外链只能在点击动作里交给系统浏览器（http/https，限频）
host && host.openExternal('https://example.com');
```

定位可能为 `null`（未授权、未定位、插件未声明权限或未连相机 GPS），插件必须提供手动输入回退（AST-01/AST-05 已内置手动经纬度或日期输入）。

---

## 5. 已落地插件（2026-12-17）

所有插件均为自包含 `index.html`（内联 CSS/JS、无外部依赖、固定深色 HUD 风格、无网络请求），防御式读取 `window.ZenLinkHost`（缺失时回退 `localStorage`/默认值），不访问 PTP/相机。第二批 16 个共新增约 5,000 行自包含页面，manifest 均写 `hostApi: 1` 与 `minHostVersion: "0.23.66"`。

### 5.1 首批（4 个，已真机走查 vivo V2324A）

| 目录 | id | 编号 | 名称 | order | 主要功能 |
| --- | --- | --- | --- | --- | --- |
| `moonphase/` | `com.zenlink.tool.moonphase` | AST-01 | 月相与银河窗口 | 10 | 月相/照明度/月龄、月出月落、银河核心窗口与无月窗口、方位提示 |
| `ndcalc/` | `com.zenlink.tool.ndcalc` | GEN-01 | 曝光与 ND 长曝光计算器 | 20 | 基准快门 + ND2…ND100000 换算、全 ND 对照表、长曝光警示 |
| `portrait/` | `com.zenlink.tool.portrait` | POR-01 | 人像焦段与机位指南 | 30 | FX/DX × 35–200mm × 景别算拍摄距离、透视与沟通距离、反查焦段 |
| `shutterangle/` | `com.zenlink.tool.shutterangle` | VID-01 | 快门角度与防频闪计算器 | 40 | 帧率 ↔ 角度 → 快门速度、50/60Hz 安全快门表、反查角度 |

### 5.2 第二批（16 个，v1.1 同步落地，尚未真机走查）

| 目录 | id | 编号 | 名称 | order | 主要功能 | 存储键（示例） |
| --- | --- | --- | --- | --- | --- | --- |
| `astrostack/` | `com.zenlink.tool.astrostack` | AST-03 | 星空曝光与堆栈计算器 | 50 | NPF / 500 / 300 规则；星轨单张/张数/轨迹角；Looney 11 月亮曝光表；地景合成建议 | `astro_*`、`crop`、`phaseEv` |
| `skyevent/` | `com.zenlink.tool.skyevent` | AST-04 | 天象日历 | 60 | 2026–2027 流星雨极大、日月食、满月/新月、近地点满月；低精度行星合月；年份/类型筛选与收藏 | `skyevent_year/type/favs` |
| `lightpollution/` | `com.zenlink.tool.lightpollution` | AST-05 | 光污染与暗空查询 | 70 | Bortle 1–9 滑块/按钮、SQM 匹配、SQM↔Bortle 表、银河可见度与拍摄建议、当前定位/手动经纬度、国内暗空目的地参考 | `lp_level`、`lp_lat/lon` |
| `dofcalc/` | `com.zenlink.tool.dofcalc` | GEN-02 | 景深 / 超焦距 / 对焦堆栈 | 80 | FX/DX 景深远近界/总景深/超焦距、各光圈超焦距表、微距/风光堆栈步进与张数 | `dof_*`、`dof_format` |
| `wbguide/` | `com.zenlink.tool.wbguide` | GEN-04 | 白平衡与色温速查 | 90 | 15 类光源色温、尼康白平衡预设表、推荐 WB/氛围 WB、偏色诊断、黄金/蓝调/钨丝混光 | `wb_source`、`wb_cast` |
| `tides/` | `com.zenlink.tool.tides` | BIRD-01 | 潮汐与滩涂窗口 | 100 | 8 个沿海站点 M2/S2/K1/O1 近似调和模型、日期/天数范围、高低潮表、低潮窗口、潮汐曲线 SVG、月相大潮/小潮关系 | `tides_station`、`tides_days` |
| `flashcalc/` | `com.zenlink.tool.flashcalc` | POR-03 | 闪光灯 / 补光功率计算器 | 110 | GN/距离/ISO/光圈 + ND/HSS 衰减换算输出比例、整档功率、最远距离与全功率适用光圈；主辅光比与输出 | `flash_*`、`flash_ratio` |
| `lighting/` | `com.zenlink.tool.lighting` | POR-04 | 人像布光图解 | 120 | 10 种经典布光（伦勃朗/蝴蝶/环形/分割/宽/窄/轮廓/高调/低调/环形灯）SVG 灯位示意、光比与要点 | `lighting_mode` |
| `skinwb/` | `com.zenlink.tool.skinwb` | POR-05 | 肤色与白平衡速查 | 130 | 12 类光线场景建议 WB/肤色风险/补光提示、6 类偏色诊断修正、场景速查表 | `skinwb_scene`、`skinwb_cast` |
| `posing/` | `com.zenlink.tool.posing` | POR-06 | 人像摆姿与引导口令卡 | 140 | 单人/双人情侣/儿童/团体 23 张姿态卡（身体/手部/视线/口令）、随机姿态、破冰口令、手眼速查 | `posing_cat`、`posing_quote` |
| `idspec/` | `com.zenlink.tool.idspec` | POR-07 | 证件照 / 形象照规格助手 | 150 | 11 种证件/签证/简历规格的 mm/px、头身比、背景色；5/6 寸/A4 排版张数与间距 | `idspec_spec/paper/gap` |
| `focusmarks/` | `com.zenlink.tool.focusmarks` | VID-03 | 跟焦标记与视频景深 | 160 | FX/DX 景深/超焦距、景别距离、A/B 落焦判断与相对跟焦行程、屈光度线性刻度条 SVG 与打印样式 | `fm_*` |
| `slate/` | `com.zenlink.tool.slate` | VID-04 | 场记板与场记本 | 170 | 场次/镜号/条数/机身/镜头/帧率/备注；全屏电子场记板拍板动画与条数 +1；本机场记（≤24 条）与可复制 CSV | `slate_*`、`slate_log` |
| `videocodec/` | `com.zenlink.tool.videocodec` | VID-05 | 尼康 Z 视频规格与编码速查 | 180 | ZR/Z9/Z8/Z6III/Zf/Z6II/Z7II/Z50II 内录编码、裁切、存储卡；N-RAW/ProRes RAW/R3D NE/ProRes/H.265/H.264 对照与提示 | `videocodec_cat` |
| `shotlistvideo/` | `com.zenlink.tool.shotlistvideo` | VID-06 | 分镜 / B-roll / 采访清单 | 190 | 8 拍分镜模板、15 项 B-roll 必拍勾选（持久化）、12 条采访问题、9:16 安全区 SVG 与交付规格 | `shotlistvideo_tab/checks` |
| `timelapse/` | `com.zenlink.tool.timelapse` | VID-07 | 延时与移动延时计算器 | 200 | 间隔/时长/帧率/单张大小 → 成片时长、张数、存储、压缩倍率；移动延时单步距离、成片时长、速度与警示 | `tl_*` |

第二批全部为 `order 50–200` 唯一权重；新增插件无需改 Kotlin，`ToolRepository` 自动扫描显示。数据口径说明：AST-04 行星合月为低精度轨道根数估算，流星雨/日月食/超级月亮为离线年历并标注“以权威年历为准”；BIRD-01 为近似调和模型估算，明确标注“不可作为航海/作业依据”；VID-05 规格为人工整理，提示固件/官方规格书复核；AST-05 不内置在线光污染底图，只做离线 Bortle/SQM 参考与目的地清单。

### 5.3 第三批（5 个，2026-12-18 落地，随 `.zltool` 安装包统一加载）

| 目录 | id | 编号 | 名称 | order | 主要功能 |
| --- | --- | --- | --- | --- | --- |
| `sunrise/` | `com.zenlink.tool.sunrise` | AST-02 | 日出日落与黄金时刻 | 210 | NOAA 算法算日出/日落/正午/昼长、黄金/蓝调时刻、民用/航海/天文晨昏、方位罗盘与影长表；定位/手动经纬度/城市预设 |
| `framing/` | `com.zenlink.tool.framing` | GEN-03 | 构图视野计算器 | 220 | 画幅/焦距/距离算主体占比、视角与像素；满月/太阳、鸟体等预设；反算拍满焦距与距离 |
| `bokeh/` | `com.zenlink.tool.bokeh` | POR-02 | 人像景深与背景虚化 | 230 | 景深/超焦距/CoC、背景弥散圆与无穷远弥散圆、虚化程度所需背景距离、全身/半身/特写速查 |
| `videobitrate/` | `com.zenlink.tool.videobitrate` | VID-02 | 视频码率/时长/存储 | 240 | 常见编码档/自定义码率算体积、剩余存储可录时长与段数、写入速度与 V30/V60/V90/CFexpress 建议 |
| `birdwatch/` | `com.zenlink.tool.birdwatch` | BIRD-02 | 鸟况与迁徙日历 | 250 | birdreport.cn 离线快照：可下钻到区县的全国鸟况地图（鸟种数/报告/记录）、地区记录统计表、迁徙日历、鸟种查询地图（60 种分布热区 + 1668 种搜索） |

第三批说明：所有 manifest 写 `hostApi: 1`、`minHostVersion: "0.23.66"`；BIRD-02 额外带同目录数据文件 `mapdata.js`（约 1.59 MB）、`birdlist.js`、`species.js`（由 `.tmp/bird` 抓取脚本生成的离线快照），全部随 `.zltool` 打包并由虚拟源按包内路径放行；BIRD-02 明确标注数据为 2026-12 快照、部分区县统计名不匹配时显示暂无统计、非内置鸟种提供 birdreport.cn 外链。其余 4 个均为单文件内联页面。

---

## 6. `.zltool` 安装路径（v1.2 已实施）

评估结论（2026-12-18）：v1.1 已有 manifest/路径/版本/重复 id/定位策略基础，但缺 zip 安全校验、原子安装、侧载注册、统一加载、卸载清理与权限弹窗；本轮全部补齐，**已具备并落地**。

1. **导入**：插件页顶栏右上角入口（`Icons.Outlined.AddBox`）打开全屏次级页 `PluginInstallPage`「安装与关于」→ 页内「导入 .zltool 插件包」→ `ActivityResultContracts.OpenDocument`（`*/*`，按内容识别 zip）→ `ToolInstaller.install(context, uri, hostVersion)` 流式读取并限制 16 MB；页内显示安装中/成功/失败状态条与定位授权弹窗，安装说明与关于插件文案也收纳在该页，安装完成通过 `onPluginsChanged` 刷新插件列表。已实施（2026-12-18 由插件页正文移入右上角，Tab 更名「插件」；目录页顶部提供搜索与分类导航）。
2. **包策略与校验**（`ToolPackagePolicy.kt`，纯策略、可单测）：
   - 限制：zip ≤16 MB、解压总量 ≤32 MB、单文件 ≤16 MB、条目数 ≤160、单文件压缩比 ≤200；拒绝目录穿越、绝对路径、反斜杠、双斜杠、超出 3 层的路径；仅允许 `html/htm/css/js/json/txt/csv/md/svg/png/jpg/jpeg/webp/gif/ico/woff/woff2/ttf/otf`。
   - zip 根目录或单层顶层文件夹（所有条目同前缀）均可；安装目录由 manifest `id` 派生为 `folderForId(id)`；`entry`/`folder`/`id`/`hostApi`/`minHostVersion`/`permissions` 沿用 `ToolManifestPolicy` 校验；重复 id 拒绝侧载覆盖内置包。
3. **原子安装与同步**（`ToolInstaller.kt`）：
   - 两遍 `ZipInputStream`：第一遍只列条目做路径/数量/根前缀校验，第二遍解压到 `tool_plugins/.staging-<uuid>` 并逐文件复核单文件/总量/压缩比/规范路径；校验 manifest 与入口文件存在后写入 `.origin`（`user`）。
   - 替换：已有目录先 `rename` 为备份，再 `staging` → 目标目录，失败则回滚；成功后删除备份。
   - 旧内置清理：`cleanupLegacyBundled(context)` 删除 `.origin=bundled` 的旧内置目录；`ToolInstaller` 不再读取任何 `assets/zltool/`。
   - 在线安装：`PluginMarket` 读取仓库 `plugins/index.json`，下载 `.zltool` 校验大小/SHA-256 后调用 `ToolInstaller.installBytes` 走同一安装管线。
   - 打包脚本：`tools/zltool_pack.py` 读取 `D:\code\ZenLink Plugins\sources\` 并输出 `.zltool` 与 `index.json`。
4. **注册与加载**：`ToolRepository.loadAll(context, hostVersion)` 先清理旧内置目录，再只扫描 `filesDir/tool_plugins/`（全部视为用户安装包），不再回退 `assets/tools`；`ToolPlugin.pageUrl()` 返回虚拟源 `https://zenlink.local/tools/<folder>/<entry>`；`ToolPluginPage` 用 `shouldInterceptRequest` + `ToolInstaller.openPackageAsset` 提供包内资源（仅放行本包安全路径，内置缺失时回退资产），WebView `allowFileAccess=false`、继续禁导航/禁跨源/禁混合内容/禁外联。已实施。
5. **卸载/更新**：工具卡片显示「已安装」标签并统一提供「卸载」按钮 → `ToolInstaller.uninstall` 删除安装目录、清空 `zenlink_tool_<hash>` 插件存储 prefs、清除定位授权并刷新列表。更新插件 = 在线点「更新」或重新导入覆盖（原子替换，保留本地存储）。已实施。
6. **权限与网络**：`ToolInstallStore` 用 prefs `zenlink_tool_grants` 存 `location:<id>`；侧载包 manifest 声明 `permissions:["location"]` 时安装后弹 ThemedAlertDialog 询问定位授权（允许/暂不允许，可稍后重启应用仍生效），未授权则 `getContext().location=null`；旧内置默认允许逻辑仅保留兼容；新安装包一律需 `permissions` 声明且用户授权；`ToolPolicy.allowsLocation(builtIn, permissions, locationGranted)`；桥仍不预留 PTP 方法，WebView 虚拟源拦截一切外部请求。

发布者签名（P32）：包根可选 `signature.json`（`algorithm=SHA256withECDSA`、`keyId`、`signatureBase64`），载荷为除 `signature.json` 外全部条目按名排序的 `name/size/sha256` 规范串摘要 + 解压总字节 + `manifest.version`（`PluginSignaturePolicy.contentDigest`/`signedPayload`）；`ToolInstaller` 用 `assets/plugin_publisher_keys.json` 的公钥验签，未签名旧包按 `unsigned_legacy` 兼容，篡改/未知密钥/算法不支持在替换旧版本前拒绝。`tools/plugin_sign.py` 负责生成密钥（私钥 gitignored）、签名并刷新 `index.json`。

已知限制：`.zltool` 仅支持静态工具包，不含原生代码；插件文件能力仅限 `ZenLink/Plugins/`，无系统文件选择器。

---

## 7. 未决事项与已知分歧

- **真机 WebView 走查**：v1 首批 4 个插件已于 2026-12-17 在 vivo V2324A 通过；v1.2（2026-12-18，vivo 真机、不连相机）已走查工具页 25 个内置包加载与标签、BIRD-02（地图下钻/日历/地区统计/鸟种地图）、AST-02、VID-02 渲染、`.zltool` 导入→安装→卸载链路；仍待补测：v1.1 请求拦截/外链限频/存储配额/渲染崩溃错误页/旋转恢复、第二批 16 个与第三批 framing/bokeh/videobitrate 等页面逐项交互与横竖屏布局、打印刻度条、CSV 复制。
- **虚拟源替代 WebViewAssetLoader**：v1.2 已不再用 `file:///android_asset`，统一改 `https://zenlink.local/tools/<folder>/...` + `shouldInterceptRequest` 白名单，`allowFileAccess=false`；无需引入 `WebViewAssetLoader`。
- **主题固定深色**：`ToolPluginPage` 传 `darkTheme = true` 且外壳固定 `ForceDarkTheme`；`getContext().theme` 仍恒为 `"dark"`；若支持浅色需外壳与 25 个插件 CSS 一起改。
- **侧载权限弹窗已做**：安装/更新时对声明 `location`、`file_read`、`file_write`、`network`、`camera_read`、`data_handoff` 的插件弹出勾选清单，`ToolInstallStore` 按插件 × 权限持久化，插件卡片显示状态并可点「权限」管理/撤销，卸载清除；未授权时定位返回 null、文件桥返回 `null`/`[]`、外部请求被拦截、`getCamera()` 返回 `granted:false`、交接区方法返回 `false`/`null`。
- **内容时效与估算口径**：AST-04 年历包固定覆盖 2026–2027；BIRD-02 为 2026-12 数据快照，离线分布仅 60 种常见鸟、部分区县统计名不匹配显示暂无统计；AST-04 行星合月与 BIRD-01 潮汐为估算级；VID-05 规格随固件/新机型人工维护；POR-07 证件规格以受理机构最新要求为准。
- **`.zltool` 限制**：发布者签名为可选（签名为内容摘要 v1，未签名旧包按 `unsigned_legacy` 兼容）；侧载不可覆盖内置 id；内置包不可卸载；包大小/文件数/压缩比/路径白名单由 `ToolPackagePolicy` 强校验。
- **其他机型/内核覆盖不足**：除 vivo V2324A 外需补测 API 26 低端机与不同 Android System WebView 版本，验证输入法遮挡、长按选择、返回手势与打印。

### 7.1 优化项评审（2026-12-17，v1.1 实施状态）

| 优先级 | 现状问题 | 建议改动 | 状态 |
| --- | --- | --- | --- |
| 高 | **WebView 联网/导航未硬拦截** | `shouldInterceptRequest` 只放行本包资源，其余返回空 404；`shouldOverrideUrlLoading` 恒拦截；`allowFileAccessFromFileURLs=false`、`allowUniversalAccessFromFileURLs=false`、`mixedContentMode=NEVER_ALLOW`；桥侧 `openExternal` 仅 http/https 并 800ms 限频 | **已实施（v1.1；v1.2 改为虚拟 https 源 + `allowFileAccess=false`，已在真机走查内置包加载）** |
| 高 | **`.zltool` 导入只有方向、缺安全细则** | 校验 `id` 正则、`entry`/`folder` 拒绝 `..`/绝对路径/反斜杠；重复 id 确定性策略；zip 条目数/解压大小/压缩比/后缀白名单/原子安装/来源标记 | **已实施（v1.2）**：`ToolPackagePolicy` + `ToolInstaller` + 导入 UI + 内置 25 包 + 卸载清理；签名校验未做（列为限制） |
| 中 | **桥能力/隐私未按插件分级** | `getContext()` 增 `hostApi`（v1=1）；非内置插件 `location` 需 `permissions:["location"]` 且用户授权，否则 `location=null`；manifest 补 `minHostVersion`，版本过低拒绝加载并记日志 | **已实施（v1.2 含侧载授权弹窗与 `ToolInstallStore` 持久化/卸载清理）** |
| 中 | **存储无配额、键名隔离有碰撞风险** | `storageSet` 限 key ≤64 字符、value ≤4KB、总键数 ≤64/总体积 ≤64KB，超限忽略并记日志；新增 `storageRemove/storageClear`；prefs 文件名改 SHA-256 哈希前缀并一次性迁移旧文件 | **已实施（v1.1 配额/哈希；v1.2 卸载清理）** |
| 中 | **WebView 异常与生命周期未兜底** | `onRenderProcessGone` 返回 true 并提示重开；`onReceivedError` 主框架失败降级错误页；`onConsoleMessage` 进 AppLog；`onPause/onResume` 对齐；`saveState/restoreState` 保留旋转前输入 | **已实施（v1.1，待真机走查）** |
| 低 | **内置 manifest 校验不足** | 校验 id/entry/folder、重复 id 去重、只扫描含 `manifest.json` 的目录；补纯逻辑单测（非法 manifest/缺字段/重复/排序/超长 entry/版本/请求白名单/存储配额） | **已实施**：`ToolPluginPolicyTest` 11 项单测（非法 id/entry/folder、版本比较、hostApi、定位权限、请求白名单、存储键值/总量/覆盖、哈希 prefs 名） |
| 低 | **真机/内核覆盖不足** | 除 vivo V2324A 外补测 API 26 低端机与不同 Android System WebView 版本；验证外链拦截、断网、旋转恢复、长按选择/输入法遮挡 | **未实施**（本轮无 adb/真机条件；v1.1 新增项与 16 个新插件待走查） |

---

## 8. 参考与变更记录

- 规划清单：[tool-plugin-catalog.md](tool-plugin-catalog.md)（§7 要求在实施时另写 manifest 与宿主桥接口设计文档，即本文）。
- 差距背景：[open-source-gap-analysis.md](open-source-gap-analysis.md)、[roadmap-wifi.md §24.89–§24.92](../04-devlog/roadmap-wifi.md)。
- 关联实现：`tools/ToolPlugin.kt`、`tools/ToolPolicy.kt`、`tools/ToolPackagePolicy.kt`、`tools/ToolInstaller.kt`、`tools/ToolHostBridge.kt`、`ui/ToolsPage.kt`（插件列表搜索/分类 + `PluginInstallPage` 安装与关于）、`ui/ToolPluginPage.kt`、`assets/tools/`（25 个内置工具包源）、`assets/zltool/`（25 个内置安装包）、`dist/zltool/`（分发副本）、`tools/zltool_pack.py`、`app/src/test/java/com/zenlink/app/tools/ToolPluginPolicyTest.kt`。

| 日期 | 变更 |
| --- | --- |
| 2026-12-17 | 首版：v1 宿主壳、manifest 字段、`ZenLinkHost` API、安全边界、首批 4 插件清单与 `.zltool` 安装路径草案（对应 §24.90） |
| 2026-12-17 | 补记真机走查通过：vivo V2324A 上 4 个插件与 ZenLinkHost 定位/存储桥、横竖屏宿主均验证（对应 §24.91） |
| 2026-12-17 | 评审补充 §7.1 优化项；同步表头真机环境与 AST-01 存储说明 |
| 2026-12-17 | **v1.1 实施**：WebView 请求/导航硬隔离与设置加固；manifest id/entry/folder/重复 id/hostApi/minHostVersion/permissions 校验；桥 `hostApi`/定位分级/存储配额与 `storageRemove/storageClear`/哈希 prefs 迁移/`openExternal` 限频；console→AppLog、渲染崩溃与加载失败错误页、onPause/onResume、旋转状态保存；新增 `ToolPolicy.kt` 与 11 项单测；第二批 16 个离线插件落地（§5.2），`tool-plugin-catalog.md` 同步标注；单测 621 全过，不动版本号/不发版（对应 §24.92） |
| 2026-12-18 | **v1.2 实施**：`.zltool` 安装路径全量落地（`ToolPackagePolicy` 包大小/文件数/压缩比/路径白名单/虚拟源解析、`ToolInstaller` 原子安装/卸载清理/定位授权/内置包 SHA-256 同步、`ToolsPage` 导入/标签/卸载/授权弹窗、`ToolRepository.loadAll` 统一扫描安装目录、`ToolPluginPage` 虚拟 https 源 + `allowFileAccess=false`）；`tools/zltool_pack.py` 生成 25 个内置 `.zltool`（`assets/zltool/` + `dist/zltool/`）；新增第三批 5 插件（§5.3：AST-02/GEN-03/POR-02/VID-02/BIRD-02）；`ToolPluginPolicyTest` 扩到 648 项全过；真机不连相机走查 BIRD-02/导入卸载；APK 13,068,499 B（对应 §24.102） |
| 2026-12-18 | **UI 调整 + loadAll 修复**：底栏/顶栏「工具」更名「插件」；插件页顶部新增搜索与分类胶囊（全部+5 类，按分类分组），安装入口与安装说明/关于插件移到右上角全屏页 `PluginInstallPage`；修复 `ToolRepository.loadAll` 只扫描 `filesDir/tool_plugins`（不再被 `assets/tools` 遮蔽，空目录才回退）；648 单测通过、APK 13,090,563 B，仅编译/单测待用户真机复测（对应 §24.103） |

---

> 登记检查：① 已加进 `docs/tech/README.md` 第 2 节快速查找；② 已补进目录树；③ v1.2 已在真机部分走查（内置包加载/导入卸载/BIRD-02 等），未逐项走查全部插件与不连相机（未新增 `03-pitfalls` 条目）；④ 版本进度已写进 `04-devlog/roadmap-wifi.md §24.90–§24.92、§24.102`；⑤ `MEMORY.md` 指针已刷新。
