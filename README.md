# ZenLink · 尼康相机遥控

把手机变成尼康 Z 系列相机的无线手柄：**蓝牙把 GPS 与海拔写进相机**，**Wi-Fi 控制拍摄与传图**。极简，只做三件事——控制拍摄、传图、GPS 标记。

> 非官方项目。与尼康株式会社没有任何隶属、授权或背书关系。Nikon、NIKKOR 等商标归其权利人所有，此处仅用于说明兼容性。
>
> 全部协议知识来自逆向与真机实测，不是官方文档。相机控制有风险，连接与写入的后果由使用者承担。

**快速导航**：[功能](#功能) · [已验证机型](#已验证机型) · [下载与安装](#下载与安装) · [使用](#使用) · [构建](#构建) · [更新日志与发布](#更新日志与发布) · [项目结构](#项目结构) · [文档](#文档) · [已知限制](#已知限制)

---

## 它做什么

国内销售的相机因法规要求禁用了内置 GPS，官方 SnapBridge 在部分安卓机型上又不稳。这个项目用两条独立通道把「定位」和「控制」分开做：

| 通道 | 链路 | 干什么 | 断一个会怎样 |
| --- | --- | --- | --- |
| **定位通道** | 蓝牙（尼康 smart-device 协议） | 经纬度、海拔、卫星数、UTC 时间写进机身 | Wi-Fi 照常用，只是照片没有坐标 |
| **传输通道** | Wi-Fi（PTP/IP，TCP 15740） | 实时取景、曝光控制、触控对焦、拍照录像、相册回传 | 蓝牙继续注入 GPS |

两条链路互不依赖，这也决定了调试顺序：**先用蓝牙把坐标写对（机身 LCD 会显示 GPS 图标，拍一张看 EXIF 就能验证），再碰 Wi-Fi。**

## 功能

### 定位通道（蓝牙）

- 扫描附近处于「连接至智能设备」状态的机身，自动完成四阶段蓝牙握手
- 经纬度 / 海拔 / 卫星数 / UTC 时间写入机身，打开即连、断线自愈、后台常驻、开机自动重连
- 精确定位 / 省电定位两档可选（省电档约 60 秒更新；相机未接入时精确档也会自动降频）
- 智能节流：移动超过阈值才推送；静止时按保活间隔补发，避免相机休眠
- 一台手机可同时喂多台机身（例如 Z8 + ZR 双机位），每台独立握手与重连
- 相机曾与 SnapBridge 配对过时，自动推算并复用其设备标识，两个 App 可来回切换
- 蓝牙配对页按卡片展示已配对相机、状态与最近 2 小时连接健康摘要（在线率 / 掉线次数 / 定位推送 / 四级状态）

### 拍摄控制（Wi-Fi）

#### 配对与连接

- **WiFi 配对三模式**（拍摄页右上角「WiFi配对」→ 选择模式 → 开始配对）：
  - **智能设备 Wi-Fi（STA mode，首选）**：相机加入手机热点，PIN 配对，能力最完整
  - **连接到计算机（次选）**：沿用机身的「连接到计算机」网络配置，同样走 PIN 配对
  - **智能设备 Wi-Fi（AP mode，不推荐）**：相机开热点、无需配对码，未发现主机时回退 `192.168.1.1`
- **PIN 配对**：取得机身屏幕上的配对码，两边核对确认；配对后机身从受限的 9 个操作变为完整能力，取景、曝光控制、传图与相册全开
- 已配对列表显示对应模式胶囊，已连接时可直接断开；相机地址会被记住，改完 IP 可「保存并重连」；地址编辑支持剪贴板一键粘贴、自动规整 `http://…:端口/路径`、内联格式校验，地址无效时禁用连接与保存；成功连接过的地址会自动记入最近列表（最多 4 个），编辑地址时以胶囊芯片一键切换
- **连接保活与自动重连**：空闲时每 15 秒探测一次，约 120 秒没有任何相机响应才判定断线；断线后按 1.5 → 3 → 6 → 12 → 20 秒退避自动重连 5 次，成功且断线前在取景会自动恢复取景
- 页面显示机身型号、镜头型号、电量、存储卡、快门数、固件与序列号；连接时自动检查机身时间；连接失败时可在失败提示下方一键「复制诊断信息」（版本、时间、地址、失败原因与发现状态）

#### 取景与监看

- **实时取景**：全屏监看，显示规格、焦段、整数帧率与累计帧数；横竖屏就地重组
- **横屏监视器布局**：黑色外壳；左栏锁定 / 手机与相机电量 / 存储卡 / 工具 / 过热提示，顶栏拍摄状态、时间码与帧率，右栏菜单、拍摄模式、相册、拍照/录像切换、快门·录制与 DISP 三态切换；底部参数条与辅助条
- **竖屏布局**：顶部信息栏（规格 / 焦段 ┆ 连接信号与帧率）与锁定/退出，中间画面，底部参数条、辅助条与 dock（切换显示 / 相册 / 快门 / 拍照·录像 / 菜单）；从取景进入相册返回后保留原显示状态
- **DISP 三态**：画面 + 示波、干净画面、参数仪表盘。仪表盘可直接点开调整拍摄模式、ISO、快门角度、光圈、曝光补偿、白平衡、录像规格与编码、优化校准、防抖、音频等；读不到的项显示「—」，拍照/录像专属项会自动灰显
- **「菜单」只列当前没有直接入口的功能**：按横竖屏与 DISP 状态自动去重，不重复堆入口
- **取景辅助**：直方图 / 波形图 / 矢量示波器 / Parade、峰值对焦（三档灵敏度）、伪色、斑马纹（70/80/90/95% 四档）、安全框（90% 标题 / 90%+80% 动作）、画幅标记与参考线、画面放大一键 4× 最高 8×、机身过热提醒
- 波形图、直方图与音频电平表可拖动位置、缩放大小（含四档预设与「仪表归位」）
- **LUT 预览**：内置 7 个常用 LUT（N-Log / RED / RWG 等），也可导入 `.cube` 文件或一次选中整个文件夹，实时套色并可调强度
- 取景画质三档（流畅 / 标准 / 高画质），横竖屏通用
- 退出取景会完整收尾，机身不会停在黑屏的应用模式

#### 曝光与拍摄

- **曝光控制**：拍摄模式、ISO、快门、光圈、曝光补偿、白平衡（含 2500–10000 K 色温）、测光、释放模式可直接调节；档位优先采用机身上报的合法值，写入后读回校验并给出结果提示
- **ZR 录像 ISO**：支持双原生电路，ISO 200–25600 共 22 档，调节时自动切换电路
- **录像规格与编码**：合并为一个弹窗，规格与编码都可调整，机身自动改写另一项时同步刷新
- **拍摄画质**：JPEG / NEF / 双格式与基本 / 标准 / 精细共 13 档，可直接在取景页调整
- **B 门定时曝光**：预设 10 秒到 10 分钟，由 App 控制开始与结束；最长 15 分钟自动收门，退出取景或断连也会收门
- **快门角度**：按当前视频帧率把 360° / 180° / 90° 等角度换算为等效快门速度写入机身
- **录像自动对焦**：AF 速度（-5 慢 到 +5 快）、跟踪灵敏度（1 高 到 7 低）与应用时机（始终 / 仅录制时）
- **触控对焦**：点画面任意位置即对焦
- **拍照与录像**：圆形快门键短按单张、**长按连拍**（按住持续拍，键内显示张数，Z8 实测约 10 fps）；录像由机身写卡，取景不断流
- **间隔拍摄**：预设间隔 1–60 秒与总张数 3–200 张，自动倒计时逐张释放并显示进度，可随时停止；期间不自动下载，结束后在相册批量回传

#### 相册与回传

- **在线相册**：网格浏览存储卡，缩略图懒加载；顶部文件名搜索与类型筛选（全部 / 照片 / 视频 / RAW），在线另有全部 / 今天 / 已下载分类；支持按时间 / 类型 / 大小排序与正逆序切换，按时间分组可一键全选
- 网格支持双指缩放（0.5×–1.8×）与**滑动多选**（长按缩略图后划过连续勾选）
- **RAW 与代理合并**：同一张照片同时有 RAW 和 JPG 时合并为一行（优先 JPG 预览）；R3D / NEV 母版与其 MP4 / MOV 代理合并为一行，下载格式可选代理 / RAW / 两者
- **下载格式**：JPG / RAW / JPG+RAW 可选择并记住；下载支持断点续传、运行中取消（保留已下部分可续传）与进度显示
- **下载去向**：所有 App 文件统一放在手机根目录 `ZenLink/`：JPG / NEF 等静帧保存到 `ZenLink/Photos`；MP4 / MOV 与 R3D / NEV 保存到 `ZenLink/Videos`（保留原文件名）。不再向 DCIM / Pictures / Movies / Download 等目录散落文件
- **机身快门自动导入**（默认关闭）：保持 Wi-Fi 连接并监听相机新拍对象，自动导入新拍照片与配对 RAW/代理；打开相册停留时，相机新拍内容也会自动刷新到墙首
- **拍摄自动下载**：用 App 按下快门后自动把这张传回手机
- **下载补写**：可为没有定位的照片补写手机定位（设置「定位」可关闭，机身已有定位不覆盖）；可为 JPEG 写入作者、署名、版权、说明、城市、国家、关键词（EXIF + IPTC，内置 5 套模板）
- **删除规则**：相册删相机文件只删存储卡上的对象（含 RAW+JPG 行的另一半），不动手机副本；离线已下载墙删除只删手机副本，不动相机卡；「已下载」分类删除默认只删手机下载副本，可勾选「同时删除相机上的源文件」

#### 预览、分享与导出

- **相册预览**：竖屏底部三栏（小直方图 + 拍摄参数 / 位置地名卡 / 下载或打开栏），顶栏为信息、分享、删除；横屏为「上信息栏 + 媒体 + 下信息栏」，底栏最多 8 格参数可自选（ISO / 快门 / 光圈 / 焦距 / 白平衡 / 时间 / 曝光补偿 / 位置），小直方图可点开大图
- **查看原图**：双指缩放 0.5×–6×、放大后单指平移、双击 2.5× / 还原；右上角「i」打开完整 EXIF 信息，可一键复制全部 EXIF
- **离线预览**：未连接相机时也能浏览已下载照片与视频，显示尺寸、大小、拍摄参数、定位地名与版权；手机无法解码的单个 MOV（如 ProRes RAW）会提取机身内嵌 JPEG 作为缩略图与封面
- **App 内视频播放**：本地已下载与未下载的相机 MP4 / MOV 都可直接播放（未下载时经 Wi-Fi 分段流式读取，不占手机相册、不改相机），支持进度拖动、0.5× / 1× / 1.5× / 2× 倍速与静音切换；R3D / NEV 使用配对代理预览
- **分享与原图导出**：离线与已下载预览右上角分享，照片提供「原图分享 / 优化校准 / 配方库」，视频提供「原图分享 / 套 LUT」，选择效果时即时并排显示「原图 | 效果预览」对比
  - 优化校准提供 30 个尼康风格近似滤镜；配方库解析内置 186 条 NP3 / NCP 参数套用近似效果；两者都支持普通照片与 NEF 内嵌预览，导出保持原分辨率的 JPEG 到 `ZenLink/Exports`
  - 视频「套 LUT」支持内置或导入的 `.cube` 与 MP4 / MOV，硬件解码 → 3D LUT → H.264 编码并保留原音轨与旋转信息，输出到 `ZenLink/Exports`
  - 效果导出为近似结果，不能完全还原机内重拍或 RAW 显影；原始文件不会被改写
- 离线多选支持批量分享、批量套 LUT（顺序导出并显示进度、失败数，可停止）与批量删除

#### 尼康配方库

- 设置 → 相册 进入内置 186 条 Z 系列 `.NP3 / .NCP` 配方库，可按名称、作者、格式搜索与分类筛选
- 单条或全部导出到 `ZenLink/Recipes/`，附存储卡 `/NIKON/CUSTOMPC/` 机内加载步骤与 LUT 对照说明
- 支持导入自定义 `.NP3 / .NCP`（校验扩展名与 1 MB 限制，保存在 App 私有目录），可查看、导出、删除；列表支持星标收藏与「收藏 / 最近使用」筛选

### 插件中心

- App **不再内置插件包**；32 个离线拍摄辅助插件（天文与星空、人像、视频、风光与通用计算、观鸟与自然五类）全部独立打包为 `.zltool` 安装包，由用户按需安装；0.23.69 新增星轨拍摄计算器、像素与打印尺寸、曝光等效换算、存储卡可拍张数、色温校正与滤镜换算、时间码与帧数换算 6 个插件
- 插件页右上角安装入口以 **从文件安装** 置顶，**在线安装** 默认折叠（插件空态的「在线安装 / 导入插件」主按钮会直达安装页并自动展开在线市场）（从 Gitee 仓库 `plugins/index.json` 读取列表并下载 `.zltool`，Gitee 不可用时自动回退 GitHub），展开后才加载在线列表；两种方式均带版本/大小/SHA-256 校验与定位授权弹窗
- 所有已安装插件都可以卸载并清理本地存储；插件需要保存或导入文件时统一使用 `ZenLink/Plugins/` 目录
- 插件运行在隔离 WebView 中：只加载本插件包资产、禁止页面导航与外联、按权限提供定位并带存储配额，不读写相机参数，未连接相机也能用
- 第三方插件开发规范见 [插件开发规范](docs/tech/01-design/plugin-development-guide.md)；文件存储规范见 [文件存储与 ZenLink 目录规范](docs/tech/01-design/file-storage.md)

### 设置与其他

- **设置**采用「设置 → 二级分类 → 具体设置项」三级结构：首页顶部固定「搜索设置」实时匹配，7 个分类（外观 / 相册 / 定位 / 元数据 / 连接 / 授权 / 关于）展示当前值或项数；点击搜索结果可直接进入目标项
- **外观**：主题（默认深色 / 浅色 / 深色，取景页始终深色）、强调色（经典黄 / 星蓝 / 珊瑚橙 / 森绿 / 紫罗兰）、字体大小（标准 / 稍大 / 大号）、列表密度（标准 / 紧凑）与高对比度文字，全部即时生效并持久保存；自适应布局与统一动效
- **定位**：精确定位 / 省电定位、高德地名解析 API Key（用户自填，不内置）、只用 GPS 定位、下载时补写定位
- **元数据**：写入作者与版权（5 套预设）
- **连接**：Wi-Fi / 蓝牙配对入口、相机固件版本与官方更新引导、校准相机时间（偏差超过 1 分钟自动校准）、拍摄自动下载、连接诊断（Wi-Fi / 蓝牙状态、已保存相机数、自动重连与最近 8 条连接日志）
- **关于**：
  - 检查更新：Gitee Releases（首选更新渠道）、GitHub Releases（备用更新渠道）、蒲公英下载通道（直接下载安装包）；不再显示当前版本号；点击检查无更新时按钮文字变为「已是最新版本」；每天第一次启动自动检查一次；更新弹窗为深色卡片式，包含版本标签与更新内容，下载时按钮内显示流光填充进度与实时百分比
  - 用户协议、隐私条款、帮助文档（使用教程 13 章 + 常见问题 29 条合并，与首次必读同款卡片式展开，带搜索与 15 个机型官方说明书）
  - 联系作者：B 站 / 小红书（`https://xhslink.com/o/5bVvcCw4Fqu`）/ GitHub / 微信扫码加入交流群（二维码可一键保存到 `ZenLink/QRCode/`），不再保留 GitHub Issues 栏
  - 报告问题：App 内填写并直接提交到反馈收集表，字段含问题类型、问题描述、联系方式、诊断信息（自动填入、默认折叠展示）与可选上传使用日志；问题类型按钮每行三个紧凑排布，并提示「反馈问题一经核实和采纳，将根据重要性获得不同时长的软件激活码」；不再跳转浏览器表单
  - 运行日志：导出到 `ZenLink/Logs/`
- 首次启动显示「使用前必读」页面：标题「使用前必读」居中显示并突出，两张卡片全部默认折叠，右下角「同意并开始使用」按钮的倒计时进度让整个按钮逐渐变黄
- **日志**：完整记录每一步并可一键导出，同时落盘，进程被杀也不丢；App 内保留最近 2000 条

## 已验证机型

| 机身 | 固件 | 蓝牙定位 | Wi-Fi 取景 | PIN 配对（STA） |
| --- | --- | --- | --- | --- |
| Nikon Z8 | V3.11 | ✅ | ✅ 21–23 fps | ✅ 148 ops |
| Nikon ZR | V2.00 | ✅ | ✅ 20.7 fps（相机 AP）/ 25.4 fps（手机热点） | ✅ 128 ops |

理论覆盖任何带「连接至智能设备」与「连接至计算机」菜单的 Z 卡口机身（Z6III / Z7II / Z9 / Zf / Z50II 等），但**没测过的机型就是没测过**。协议细节见 [protocol-ptpip.md](docs/tech/02-protocol/protocol-ptpip.md) 与 [protocol-ble.md](docs/tech/02-protocol/protocol-ble.md)。

## 下载与安装

- **推荐渠道（Gitee，首选）**：[`zenlink/zenlink` Releases](https://gitee.com/zenlink/zenlink/releases/latest)
- **备用渠道（GitHub）**：[`xxisgoodman/ZenLink` Releases](https://github.com/xxisgoodman/ZenLink/releases/latest)
- **蒲公英下载通道**：[直接下载安装包](https://www.pgyer.com/ZenLink)
- App 内「设置 → 关于 → 检查更新」也会按 **Gitee 首选 → GitHub 备用** 自动检查并提示下载

系统要求 Android 8.0（API 26）及以上。安装包使用同一张正式证书签名，可直接覆盖旧版本升级；若曾装过不同签名的包，需卸载重装。部分国产系统（如 vivo）安装时会弹出备案/安全提示，勾选确认项后选择「继续安装」即可。

## 使用

### 定位通道

1. 相机菜单进入「连接至智能设备」→「配对」，停在等待连接页面
2. 打开 App，点定位页右上角配对图标进入「蓝牙配对」页，再点底部「开始配对」
3. 首次配对时系统弹蓝牙配对框，相机屏幕同时显示验证码，两边确认
4. 状态变成「已连接」后，相机 LCD 出现 GPS 图标即表示定位已生效

相机休眠会关掉蓝牙（固件省电行为，拦不住）。App 会在后台持续监听广播，相机唤醒并进入「连接至智能设备」后自动重连。

### 传输通道

**方式一：智能设备 Wi-Fi（STA mode，首选，需要 PIN 配对）**

1. 手机打开热点（名称不含中文、关闭 WiFi 6 技术标准）
2. 相机「连接至智能设备 → Wi-Fi 连接（STA mode）→ 网络配置 → 创建配置文件」，加入手机热点
3. App 拍摄页右上角「WiFi配对」→ 选择「智能设备Wi-Fi（STA mode）」→「开始配对」→ 扫描到相机后点击「开始配对」；**不要在配对前先点连接**（机身收到 `CloseSession` 会退出该配置文件）
4. 机身屏幕显示一串数字，与 App 上的一致就在机身上按 OK
5. 配对成功后机身会重启一次 Wi-Fi，约 8 秒后才能连上。App 会自动重试，失败时点「连接相机」即可，**不需要重新配对**

**方式二：连接到计算机（次选，使用机身「连接到计算机」网络配置文件，同样 PIN 配对）**

1. 相机「连接到计算机 → 网络设定 → 创建配置文件」：输入网络配置文件名称（默认或修改为手机热点名称）→「搜索Wi-Fi网络」或「直接连接到计算机」→ 按提示连接 → 自动获得 IP → 点下一步 → 操作手机配对
2. App 拍摄页右上角「WiFi配对」→ 选择「连接到计算机」→「开始配对」→ 扫描到相机后点击「开始配对」
3. 核对 App 与机身屏幕上的配对码并确认，机身上按 OK 接受；成功后回拍摄页点「连接相机」

**方式三：智能设备 Wi-Fi（AP mode，不推荐，无需配对码）**

1. 相机「连接至智能设备 → Wi-Fi 连接（AP mode）」，记下 SSID 与密码
2. 手机连上该热点（**尼康的热点可能是 WPA3**，见 [pitfalls.md](docs/tech/03-pitfalls/pitfalls.md#21-连尼康-ap-要用-wpa3)）
3. App 拍摄页右上角「WiFi配对」→ 选择「智能设备Wi-Fi（AP mode）」→「开始配对」→ 扫描到相机后点「连接相机」（未扫描到可点「连接 192.168.1.1」）

> 配对是按**网络配置文件**算的：换一个热点、或在机身上新建一个配置文件，都要重配一次。
>
> 四条真机铁律（`0x952B` 必须是 `OpenSession` 后第一个操作 / 不能先连再配 / 收尾不能发 `CloseSession` / 配对后这两个命令会消失）写在 [protocol-ptpip.md §4.3](docs/tech/02-protocol/protocol-ptpip.md#43-pin-配对把主机登记进配置文件)。

### 取景页速览

- **横屏**：左栏锁定 / 双电量 / 存储卡 / 工具，顶栏拍摄状态、时间码与帧率，右栏菜单、拍摄模式、相册、拍照录像切换、快门·录制与 DISP 三态，底部参数条六格与辅助条
- **竖屏**：顶部状态信息栏，底部参数条与 dock（切换显示 / 相册 / 快门 / 拍照·录像 / 菜单）
- **DISP 三态**：画面 + 示波、干净画面、参数仪表盘；参数格点一下弹出档位卡，选定后写入一次相机
- 点画面任意位置对焦；相册入口在右栏 / 底部 dock

## 构建

需要 **JDK 17** 与 **Android SDK 36**。

```bash
cd android
./gradlew assembleDebug          # 产物：app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest      # 协议与换算等纯逻辑单测
```

也可以直接用 Android Studio 打开 `android/`。`local.properties` 里的 `sdk.dir` 指向本机 SDK，Android Studio 会自动生成。

- **最低系统版本**：Android 8.0（API 26）；compileSdk 36 / targetSdk 35（界面组件与 Mochi Compose 0.6.6 对齐，使用其 demo 的外观、字阶与底部标签栏交互）
- **单元测试**：724 项，覆盖 PTP 编解码、曝光换算、配对码解码、网段与发现候选探测、自动校时阈值、MP4 定位原子格式、文件头尺寸解析、间隔拍摄策略、取景画质档位、对象新增事件解析、Nikon EXIF/MakerNote、R3D/NEV 与代理配对、NEF 内嵌预览、LUT 烘焙、配方过滤、定位省电策略、蓝牙健康统计、配对模式、工具插件包与虚拟源白名单/存储配额、更新源回退等纯逻辑部分
- 表格与状态机之外的东西（取景、对焦、传输）只能在真机上验证，没有模拟器方案
- release 构建需配置 `android/keystore.properties`（正式签名证书，见发版手册），缺失时会回退 debug 签名，仅适合自测

## 更新日志与发布

### 更新渠道（默认双源）

App 内置更新检测：每天第一次启动时自动检查一次更新清单，比较版本号，发现更高版本会弹出更新提示并可在「设置 → 关于 → 检查更新」查看。检查顺序为 **Gitee 首选**（`gitee.com/zenlink/zenlink/raw/main/update.json`），失败再依次回退 GitHub 静态清单、jsDelivr CDN 与 GitHub REST `/releases/latest`。

更新发布渠道有两个独立仓库：首选 **[`zenlink/zenlink`](https://gitee.com/zenlink/zenlink)**（Gitee），备用 **[`xxisgoodman/ZenLink`](https://github.com/xxisgoodman/ZenLink)**（GitHub）。它们只放 `CHANGELOG.md`、`update.json`（双源清单，`urls[0]` 为 Gitee、`urls[1]` 为 GitHub）和每个 Release 里的签名 `.apk`；源码不在这里。蒲公英作为网页下载备份通道写入清单 `backupUrl`。

### 更新日志规范

更新日志的唯一来源是 [`ui/Sheets.kt`](android/app/src/main/java/com/zenlink/app/ui/Sheets.kt) 的 `Releases` 列表，App 内「更新日志」页、公开仓库的 `CHANGELOG.md`、Release 说明与 `update.json.notes` 都由它生成。写作约束：

- 只写**面向用户、对用户有价值**的改动：新功能、体验改进、重要修复
- 不写废话、小改动、无意义内容和内部实现细节（协议属性码、类名、文件名、根因、单测数量等），不带 AI 腔和营销空话
- 每条用平实的话说明用户能感知到的变化；工程细节写进 [`docs/tech/04-devlog/roadmap-wifi.md`](docs/tech/04-devlog/roadmap-wifi.md)
- **每次发包默认双源同步**：Gitee 首选与 GitHub 备用同时提交 `CHANGELOG.md`、创建 Release 并写入同一份双源 `update.json`

### 发版

细节、PAT 申请、排查表见 [`docs/tech/05-tooling/release-github.md`](docs/tech/05-tooling/release-github.md)。改完 `versionCode` / `versionName` 并在 `Sheets.kt` 顶部补一条日志后：

```bash
py -3.10 tools/release/ship.py
```

脚本会构建 release 并跑单测、核对 APK 内版本号、比对签名证书与发码器的 `certHash8`、生成并提交 `CHANGELOG.md`、在 Gitee 与 GitHub 分别建 tag `vX.Y.Z` 并上传同一份 `.apk`、同步写入双源 `update.json`，最后按 App 的读法匿名复查。只重传现成的包时用 `publish.py --version ... --apk ...`。硬性约定：**tag 必须是 `v` + 三段数字**、**Release 必须有 `.apk` 资产**、**两个仓库都必须公开**（App 用匿名 `HttpURLConnection` 请求，私有仓库会 404）。

> 公开分发前必须配好 `android/keystore.properties`（私有 keystore）。缺失时 release 回退 debug 签名，而 debug keystore 的密码是公开的，那种包只能自测，不能对外发。

### 本地局域网测试（无需远程仓库）

在换源或调试更新链路时，可以用一台电脑跑本地服务模拟 release feed，验证「检查 → 下载 → 安装」整条链路：

1. 起服务：`python tools/update/update_server.py --version v0.23.33 --apk /path/to/zen.apk`，会打印一个 `http://<电脑IP>:8080/releases/latest` 地址，JSON 结构与线上清单一致
2. 手机与电脑连同一 Wi-Fi，在 **debug 构建**的设置页「关于」区找到「更新源（调试）」，填入上面的地址（release 构建该入口自动隐藏）
3. 在设置页点「检查更新」，App 即用这个地址检查更新；有新版本会弹窗，点下载走本地 `.apk`

更新源地址存在 SharedPreferences 的 `update_source_url`，留空即回到内置更新源（Gitee `zenlink/zenlink` 首选，GitHub `xxisgoodman/ZenLink` 备用）；App 每次检查时现读，改完不用重启。明文 HTTP 只在私有网段（192.168/16、10/8、172.16/12、localhost）放行，公网仍强制 TLS。

## 项目结构

**仓库顶层**

```
ZenLink/
├─ android/                     Android App 工程（Kotlin + Compose，源码结构见下）
├─ assets-src/                  用户提供的原始素材（只读）：应用图标包 / 徽章原图与样稿 / 相机配对实机步骤图
│   ├─ app-icons/{android,svg}/ 图标包 zip（01–73）
│   ├─ badges/                  寻章摘影徽章原图 323 枚 z001–z323（zXXX_徽章名.png）
│   └─ camera-steps/{bluetooth,wifi-sta}/  相机配对实机步骤截图
├─ design/                      设计稿与产出：界面原型 HTML、取景对标稿、宣传册（素材去向见 assets-src/README.md）
├─ docs/                        技术资料库（docs/tech/README.md 为总索引）
├─ tools/                       校验、打包、发布、字体子集、图标资源生成等脚本
├─ dist/ · github/ · cloudflare/  发布包、更新源仓库镜像与许可服务
├─ ref/                         第三方参考源码（不入库）
└─ scratch/                     各轮真机截图与临时验证产物
```

**App 源码**

```
android/app/src/main/java/com/zenlink/app/
├── ble/                    蓝牙通道
│   ├── NikonBle.kt         GATT 服务与特征值 UUID
│   ├── CameraBleManager.kt GATT 封装（串行写队列、分阶段释放）
│   ├── NikonPairingSession.kt  单台相机的握手 / 绑定 / 重连状态机
│   ├── CameraHub.kt        多相机中枢，统一发现与 GPS 广播
│   ├── SharedScanner.kt    全 App 共用一个 BLE 扫描（避开系统限流）
│   ├── ReconnectPolicy.kt  重连节奏：扫到相机才连，失败冷却后重扫
│   ├── ClassicBonding.kt   经典蓝牙发现与配对
│   ├── GeoPayload.kt       41 字节 GEO 载荷
│   └── protocol/           Blowfish 哈希、配对消息、SnapBridge 标识反解
├── ptpip/                  Wi-Fi 通道（PTP/IP）
│   ├── PtpIpCodec.kt       包头、Init 载荷、命令与数据阶段（纯 JVM）
│   ├── PtpDataset.kt       数据集读取器：DeviceInfo / StorageInfo / ObjectInfo / PropDesc
│   ├── PtpIpClient.kt      TCP、握手、事件通道、事务串行化、取景、快门、分段下载
│   ├── PairingCode.kt      配对码解码（两种载荷形状）
│   ├── WifiController.kt   状态机：设备 / 取景 / 参数 / 配对 / 相册快照 / 自动重连与心跳 / 间隔拍摄
│   ├── IntervalShootingPolicy.kt 间隔拍摄选项、时长与进度文案（纯逻辑）
│   ├── WifiNetwork.kt      按网段选网卡并绑定源地址
│   ├── LiveViewFrame.kt    取景帧头解析（JPEG 定位与去重）
│   ├── ExposureSettings.kt 曝光换算、档位表、属性描述解析
│   ├── TouchFocus.kt       点击坐标 ↔ 传感器像素
│   └── MovieSpec.kt        录像规格 int64 解码
├── tools/                  工具中心：插件目录加载与 WebView 宿主桥
├── location/               定位采集（GPS + 网络 + 卫星数）
├── service/                前台服务、GPS 推送调度、通知
├── data/                   相机、设置、相册、LUT、配方与传输记录持久化
├── core/                   日志总线与字节工具
└── ui/                     Compose 界面（取景、相册、面板、主题、插件页）
```

App 不再内置任何插件包。插件源码与独立安装包放在仓库外的 `D:\code\ZenLink Plugins\`（`sources/<目录>/` 与 `<slug>.zltool`），由 `tools/zltool_pack.py` 重新打包并生成在线索引 `index.json`；在线安装从 Gitee/GitHub 仓库的 `plugins/` 目录读取索引与 `.zltool`，本地导入或在线安装后都解包到 `filesDir/tool_plugins/<目录>/`。宿主通过虚拟源 `https://zenlink.local/tools/<folder>/...` 加载并按包白名单拦截请求，文件读写统一落在 `ZenLink/Plugins/`。

## 文档

**全部技术资料统一放在 [`docs/tech/`](docs/tech/README.md)（技术资料库）**：按「方案设计 / 协议逆向 / 踩坑与解法 / 开发日志 / 工具链」分类，索引与写作规范见 [docs/tech/README.md](docs/tech/README.md)。

| 文档 | 内容 |
| --- | --- |
| [docs/tech/README.md](docs/tech/README.md) | **技术资料库总索引**：分类规范、快速查找、旧路径映射、新增文档规范 |
| [gps-transport-options.md](docs/tech/01-design/gps-transport-options.md) | **GPS 位置传输方案全分析**：理论约束、误差模型与决策建议 |
| [tool-plugin-catalog.md](docs/tech/01-design/tool-plugin-catalog.md) | **拍摄工具插件清单**：插件规划、分类与落地状态（已落地 32 个） |
| [tool-plugin-host.md](docs/tech/01-design/tool-plugin-host.md) | **插件宿主规范 v1.3**：独立 `.zltool` 安装包、在线/本地安装、虚拟源与桥 API/配额、文件默认 `ZenLink/Plugins/`、WebView 安全边界 |
| [plugin-development-guide.md](docs/tech/01-design/plugin-development-guide.md) | **ZenLink 插件开发规范（第三方/AI 独立开发版）**：manifest、宿主桥 API、文件规范、模板、打包、测试与在线索引 |
| [file-storage.md](docs/tech/01-design/file-storage.md) | **文件存储与 ZenLink 目录规范**：根目录 `ZenLink/`、固定子目录、权限模型与插件文件默认目录 |
| [settings-page-design.md](docs/tech/01-design/settings-page-design.md) | **设置页设计规范**：分组、顶部搜索、二级分类导航与交互约定 |
| [ui-adaptive-motion-design.md](docs/tech/01-design/ui-adaptive-motion-design.md) | **界面自适应与动效统一设计规范**：断点、字体缩放、弹窗尺寸、动效令牌与验收清单 |
| [openzcine-benchmark.md](docs/tech/01-design/openzcine-benchmark.md) | **取景监看界面对标记录**：OpenZCine 复刻稿、参数仪表盘与交互设计 |
| [update-delivery-resilience.md](docs/tech/01-design/update-delivery-resilience.md) | **更新投递韧性方案**：多源回退、断点续传、哈希校验与双源清单 |
| [wifi-pairing-modes.md](docs/tech/01-design/wifi-pairing-modes.md) | **Wi-Fi 配对三模式设计**：STA / 连接到计算机 / AP 的差异与流程 |
| [protocol-ptpip.md](docs/tech/02-protocol/protocol-ptpip.md) | **Wi-Fi / PTP/IP 协议**：传输层、握手、配对、取景、曝光、录像、对象传输、错误码 |
| [protocol-ble.md](docs/tech/02-protocol/protocol-ble.md) | **蓝牙协议**：GATT 结构、四阶段握手、Blowfish 哈希、GEO 载荷、SnapBridge 标识反推 |
| [camera-properties.md](docs/tech/02-protocol/camera-properties.md) | 扫出来的 236 个可读属性（标准 18 / 厂商 218），含类型与取值范围 |
| [pitfalls.md](docs/tech/03-pitfalls/pitfalls.md) | **真机踩坑手册**：按症状索引，含网络、机身模式、协议、安卓开发四类 |
| [roadmap-wifi.md](docs/tech/04-devlog/roadmap-wifi.md) | 开发日志：每个版本做了什么、错在哪、怎么改的（含已作废结论，引用前看清日期） |
| [release-github.md](docs/tech/05-tooling/release-github.md) | 发版手册：Gitee 首选 / GitHub 备用更新源、PAT、验签、失败排查与回滚 |

## 已知限制

- **没测过的机身就是没测过。** 协议靠逆向，固件升级可能失效
- 相机休眠必然断开蓝牙，这是固件行为；休眠期间无法推送 GPS
- 取景流按机身 `0xD1AC` 描述符选最大档（Z8 / ZR 为 1024×680）；取景画质三档已接入取景「菜单」，ZR V2.00 实测，其他机型未复测（写入被拒时沿用机身档位）
- 「机身快门自动导入」默认关闭，需保持 Wi-Fi 连接；断线期间机身拍的照片请到相册手动保存。App 自己按的快门仍走「拍摄自动下载」；ZR V2.00 实测通过
- R3D / NEV（N-RAW）原始视频保存到 `ZenLink/Videos` 并保留原名；手机端没有 R3D/NEV 播放器，请在电脑上用剪辑软件打开或使用配对代理
- 相册「删相机文件 / 从相机删除这张」只删除存储卡上的对象（含 RAW+JPEG 行的另一半），不影响手机里已下载的副本与传输记录；受保护文件的删除提示语义尚未真机验证
- Wi-Fi 自动重连 5 次仍失败会停在「连接失败」，需要手动点「连接相机」；ZR 停止取景约 2 分钟后会随休眠关闭连接，相机休眠或退出「连接至计算机」菜单时需唤醒机身并重新连接
- STA 模式下已支持按网段 TCP 扫描发现相机，但尚无 mDNS / DHCP 网关探测；换网段后仍可手动填写地址
- 「间隔拍摄」是客户端定时循环，期间不自动下载照片，结束后回相册批量保存；相机休眠或 Wi-Fi 断开时会自动停止
- 插件运行在宿主 WebView 外壳内，只提供受控能力，不读写相机参数；在线安装会校验索引中的大小与 SHA-256，`.zltool` 未做证书签名（依赖包体积/文件数/压缩比/路径白名单限制）；`BIRD-02` 数据为 birdreport.cn 2026-12 离线快照，不能联网刷新
- 相机 LCD 的坐标显示有固件级小数 bug（`51.002'` 显示成 `51.2'`），写进 EXIF 的值是对的
- 若相机里的蓝牙配对记录来自 SnapBridge、而本机从没装过 SnapBridge，标识推算不出来，需要在相机菜单里删掉该记录
- 国产 ROM 后台限制激进，建议把 App 加入电池白名单与自启动白名单
- 优化校准 / 配方库导出为近似滤镜，不能还原机内重拍或 RAW 显影；R3D / NEV 母版不能直接套 LUT 转码，需使用配对代理

## 参考项目

蓝牙部分建立在以下开源成果上：

- [hurui200320/nsg](https://github.com/hurui200320/nsg) — 尼康 smart-device 蓝牙协议的安卓完整实现
- [gkoh/furble](https://github.com/gkoh/furble) — 原始逆向成果，盐值表与哈希构造的来源
- [4647luo/lianjing](https://github.com/4647luo/lianjing) — Wi-Fi / PTP 相机控制
- [Wan-1230/N-link](https://github.com/Wan-1230/N-link) — 三通道架构与稳定性设计
- [lejlm233/NicoLink](https://github.com/lejlm233/NicoLink) — 取景入口序列与 AP / STA 双模式实测记录
- [libgphoto2](https://github.com/gphoto/libgphoto2) — `ptp.h` / `ptpip.c`，几乎所有操作码的出处

第三方代码只作参考，**不随本仓库分发**（见 `.gitignore` 的 `ref/`）。

字体使用 [Maple Mono NF CN](https://github.com/subframe7536/maple-font)（数值与等宽 HUD）与 [Noto Sans / Noto Serif](https://fonts.google.com/noto)（Mochi 风格界面正文与标题），按 OFL-1.1 分发，许可证见 `tools/fonts/LICENSE.txt` 与 `tools/fonts/noto/`。

界面组件使用 [Mochi Compose](https://github.com/feice11/mochi-compose) 0.6.6（Apache-2.0）及其 `mochi-icons`（Lucide，ISC）；主题色板、Noto 字阶、底部标签栏与设置页分组样式按该项目 demo app 复刻。

## 许可证

代码以 [MIT](LICENSE) 发布。第三方参考实现不随仓库分发；字体另有许可证，见上。

## 声明

本软件按「现状」提供，不附带任何明示或暗示的保证。相机控制依赖厂商未公开的协议，不保证兼容所有机型或后续固件。连接、控制相机及写入数据的风险由使用者自行承担，建议先在非重要拍摄场景验证。

本 App 不主动收集或上传位置、照片或相机信息；所有拍摄数据只在本机与相机之间流动。仅当用户主动点击「提交反馈」时，才会把填写的反馈内容、自动诊断信息与可选使用日志提交到作者的反馈收集表。
