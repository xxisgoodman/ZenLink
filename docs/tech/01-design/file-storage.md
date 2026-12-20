# 文件存储与 ZenLink 目录规范

> 适用范围：ZenLink Android App、内置功能与所有第三方插件（`.zltool`）
> 状态：0.23.67 起执行（2026-12-19）

## 1. 总原则

1. **共享存储只允许存在一个根目录 `ZenLink/`**（位于手机存储根目录，例如 `/storage/emulated/0/ZenLink/`）。
2. App 与插件不得再在 `DCIM/`、`Pictures/`、`Movies/`、`Download/` 等系统目录下创建任何 ZenLink 专属文件夹或散落文件。
3. 对用户可见、需要长期保留的文件统一放入 `ZenLink/` 的固定子目录；运行期缓存、临时安装目录、内部数据库与偏好设置仍放在 `cacheDir` / `filesDir` 等应用私有目录，不进入共享存储。
4. 文件名由 App 统一生成，重名时使用 `name(1).ext` 递增，不覆盖用户已有文件；写入完成后通知媒体扫描，确保系统相册/文件管理器能及时看到。
5. 任何需要用户授予文件访问权限的动作，必须先检查权限再引导授权；未授权时明确提示，不静默失败。

## 2. 固定目录结构

```
ZenLink/
├── Photos/     相册回传的静帧原图（JPG / NEF / HEIF / DNG 等）
├── Videos/     相册回传的视频与 RAW 视频母版（MP4 / MOV / R3D / NEV）
├── Exports/    LUT / 优化校准 / 配方烘焙导出的 JPEG、MP4
├── Recipes/    导出与分享的尼康配方文件（NP3 / NCP）
├── Plugins/    插件安装包（.zltool）及插件运行期保存/导入的用户文件
├── QRCode/     保存的二维码图片（如微信交流群二维码）
└── Logs/       用户主动导出的运行日志
```

固定子目录由 `core/ZenLinkFiles.kt` 创建与访问：

| 目录 | 代码入口 | 写入内容 |
| --- | --- | --- |
| `ZenLink/Photos` | `ZenLinkFiles.photosDir()` | 相机相册回传的静帧；离线相册墙从这里扫描 |
| `ZenLink/Videos` | `ZenLinkFiles.videosDir()` | 回传视频与 R3D/NEV 母版；离线相册墙从这里扫描 |
| `ZenLink/Exports` | `ZenLinkFiles.exportsDir()` | 套 LUT / 优化校准 / 配方导出的 JPEG 或 MP4 |
| `ZenLink/Recipes` | `ZenLinkFiles.recipesDir()` | 配方导出（单条或全部） |
| `ZenLink/Plugins` | `ZenLinkFiles.pluginsDir()` | `.zltool` 安装包；插件如需保存或导入文件，默认落在这里 |
| `ZenLink/QRCode` | `ZenLinkFiles.qrDir()` | 保存的二维码 PNG |
| `ZenLink/Logs` | `ZenLinkFiles.logsDir()` | 运行日志导出文件 |

## 3. 权限模型

- Android 11（API 30）及以上：在 `AndroidManifest.xml` 声明 `MANAGE_EXTERNAL_STORAGE`，首次进入后由 App 弹窗引导到系统「所有文件访问权限」页面（`ZenLinkFiles.openAccessSettings`）。授权返回后自动创建 `ZenLink/` 及全部固定子目录。
- Android 10 及以下：声明 `WRITE_EXTERNAL_STORAGE`（`maxSdkVersion=29`）并启用 `requestLegacyExternalStorage="true"`，启动时随其他权限一并申请。
- 无权限时：`ZenLinkFiles.hasAccess(context)` 为 `false`，保存/导出操作返回明确失败提示；相册墙返回空列表；不会回退到系统相册目录。
- `file_paths.xml` 暴露 `external-path name="zenlink" path="ZenLink/"`，内部通过 `FileProvider.getUriForFile` 给系统查看器/分享目标临时读权限。

## 4. 实现约定

- 统一入口：`com.zenlink.app.core.ZenLinkFiles`（`root()`、`dir(name)`、`uniqueFile(dir, name)`、`scan(context, file)`、`uriFor(context, file)`、`relative(name)`）。
- 文件删除与扫描同样通过 `ZenLinkFiles` 的目录定位，不再查询 MediaStore 的旧 `DCIM/NikonRemote`、`Download/NikonRemote` 路径。
- 导出结果文案与帮助文档统一写 `ZenLink/Photos`、`ZenLink/Videos`、`ZenLink/Exports`、`ZenLink/Recipes`、`ZenLink/QRCode`、`ZenLink/Logs`、`ZenLink/Plugins`。
- 旧版本遗留的 `DCIM/NikonRemote`、`Download/NikonRemote`、`Pictures/ZenLink`、`Movies/ZenLink`、`Download/ZenLink/Recipes` 不再写入；新版本只读取新目录，避免与旧文件混淆。

## 5. 插件文件规则（必须遵守）

1. 插件包本身通过在线安装或本地文件导入进入 App 私有安装目录；用户若手动保存 `.zltool`，默认放在 `ZenLink/Plugins/`。
2. 插件运行期如需让用户**导入文件**或**保存/导出文件**，默认目录必须是 `ZenLink/Plugins/`（或由宿主统一分配的 `ZenLink/` 子目录），不得在 `DCIM`、`Pictures`、`Download` 等目录新建文件夹。
3. 插件不能直接访问任意文件系统；需要文件能力时必须通过宿主桥提供的受控接口，由宿主负责权限检查、路径白名单（仅限 `ZenLink/` 下）与重名处理。
4. 插件卸载时只清理自己的 App 私有数据；用户在 `ZenLink/` 下主动保存的文件默认保留，由用户自行管理。
5. 任何文档、示例与 manifest 不得鼓励插件在 `ZenLink/` 之外落盘。

## 6. 变更记录

- 2026-12-19（0.23.67）：建立规范；App 相册回传、离线相册、LUT/配方导出、日志导出、二维码保存全部收口到 `ZenLink/`；插件改为独立安装包并增加在线安装。
