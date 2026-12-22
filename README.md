# Worse Query Files

> 中文说明 · [English](README.en.md)

**WQ Files** 是一款适用于 iOS 15 及更高版本的文件浏览器、应用数据管理器与
缓存清理工具。在 iOS 26 和 27 上，它基于 worse_query 构建；在 iOS 15、16、
17、18 上，以及 iOS 27.3 beta 2 及更高版本上，则改用 **hotd0g**。两者都是
沙箱逃逸：无需越狱，也无需内核漏洞利用。参见[访问方式](#访问方式)。

> [!WARNING]
> **Apple 已在 iOS 27.3 beta 2（构建号 24C5049d）中修复 worse_query**。WQ
> Files 在这些系统、iOS 15 至 18，以及签名中不含 App Group 的情况下回退到
> hotd0g。hotd0g 无需特殊授权（entitlement）（已在 iOS 15.8.8、16、17、18
> 和 iPadOS 27.0.1 上用免费证书测试，并在 iPadOS 27.0.1 上用付费开发与分发
> 签名测试）；在 iOS 18 和 iOS 27 上，它需要一个 FileProvider 载体（iOS
> 15/16/17 不需要）。参见[签名：hotd0g](#signing-hotd0g-ios-161718)。

<p align="center"><img src="screenshots/ipad-home.webp" width="520" alt="iPad 上的 WQ Files 主页"></p>

**iOS 26（26.0 至 26.7.3）：** 自 0.7 起支持；已在 26.7.1 上测试。
worse_query 在那里可以访问应用、扩展、守护进程和 App Group 容器，但无法访
问系统数据或系统组，因此 WQ Files 隐藏了这两项，缓存清理也没有崩溃日志部分。
在 iOS 26 上完整扫描 inode 大约需要一小时，因此应用数据、扩展数据和应用组
改为从 LaunchServices 数据库读取（查找一次后即记住）。内部守护进程不在该数
据库中：首次扫描它们需要较长时间，之后的扫描只检查新文件。应用、备份、还原、
清除应用数据、缓存清理和文件浏览器的工作方式与 iOS 27 上相同。应用图标则不
然：iOS 26 只向 WQ Files 提供占位图标，也不允许它读取其他应用的应用包，因
此应用显示占位图标（见下文 App Store 图标）。

**iOS 16、17 和 18：** 通过 hotd0g 支持，它可以访问
`/private/var/mobile/Containers` 和 `/private/var/mobile/Media`。
`/private/var/mobile/Library` 下的文件夹在那里被拒绝：所有测试过的 iOS 15
至 18 设备上的 `Logs/CrashReporter`，以及 iOS 18.7.8 上的整个 Library
（[#98](https://github.com/kolbicz/WQFiles/issues/98)）。iOS 27 可以打开它们，
但 iOS 27.2.1 上部分除外（见下表）。hotd0g 授予这些容器父目录后，它们可以
直接列出，因此应用数据、扩展数据、内部守护进程和应用组无需经历耗时数小时的
“扫描所有文件？”过程即可出现。应用名称来自 LaunchServices 数据库，hotd0g 在
这些版本上可以读取它。此支持为实验性：在 iOS 18 上它需要一个 FileProvider
载体（iOS 15/16/17 无需载体即可访问这些文件夹）。已在 iOS 16、17 和 18 上
用免费证书测试；在 iOS 15、16 和 17 上，应用还会显示各自的图标。

**iOS 15：** 以同样方式支持；hotd0g 已在一台运行 iOS 15.8.8 的 iPad
（iPad5,3）上测试。那里的 lsd 将应用数据库保存在 `/private/var/containers`下，
超出 hotd0g 的访问范围，因此应用名称改为直接取自 LaunchServices。快捷指令
操作需要 iOS 16，因此在那里缺失；其余功能与 iOS 16 相同。在 iOS 15 上，编
辑器（文本、plist、十六进制、SQLite）会显示自己的返回按钮，以便询问未保存
的更改；侧滑返回则不会询问。那里无法读取崩溃日志：hotd0g 对
`Library/Logs/CrashReporter` 的授权被拒绝。不支持 iOS 14 及更早版本。

WQ Files 提供 44 种语言（见[翻译](#翻译)）。它跟随设备语言；WQ Files 设置
中的 **语言** 可选择其他语言，从下次启动起生效。

## 测试设备

维护者在以下设备上测试过：

| 设备 | iOS | 访问方式 |
|---|---|---|
| iPhone 17 Pro Max (iPhone18,2) | 27.0.1 | worse_query |
| iPad Air 5 (iPad13,17) | iPadOS 27.0.1 | worse_query 和 hotd0g |
| iPhone 16 Pro Max (iPhone17,2) | 27.2.1 | worse_query |
| iPhone 14 Pro (iPhone15,2) | 26.7.1 | worse_query 和 hotd0g |
| iPhone 16 Pro Max (iPhone17,2) | 18.5 | hotd0g |
| iPhone 11 (iPhone12,1) | 18.0.1 | hotd0g（已签名，以及 TrollStore Lite） |
| iPad Pro 10.5" (iPad7,3) | iPadOS 17.7.11 | hotd0g（TrollStore Lite） |
| iPhone 15 Pro Max (iPhone16,2) | 17.3.1 | hotd0g |
| iPhone 11 Pro (iPhone12,3) | 16.4.1 | hotd0g |
| iPad Air 2 (iPad5,3) | iPadOS 15.8.8 | hotd0g（已签名，以及 TrollStore） |

hotd0g 已用免费证书测试，并使用 TrollStore Lite 搭配
WQFiles-trollstore.tipa 测试（WQFiles.ipa 没有 application-identifier，而
hotd0g 至少在 iOS 16 和 17 上需要它）。用户也报告 WQ Files 可在 iOS 26.5、
26.7.3、27.2 和 27.3 beta 1 上运行，以及通过 hotd0g 可在 27.3（据 hotd0g 作
者）和 27.4 beta 1 上运行。在 iOS 27.3 beta 2 及更高版本以及 iOS 15 至 18
上使用 hotd0g；其签名要求见[访问方式](#访问方式)。

在未列出的设备或 iOS 版本上可以使用？请附上日志（设置 → 日志 → **分享**）
提交 issue。

**不支持：** iOS 14 及更早版本。那里既不使用 worse_query 也不使用 hotd0g，
WQ Files 会显示提示而不是扫描。

## 可访问的内容

- **应用数据**：每个应用的数据容器（`Containers/Data/Application`），以应
  用名称、bundle ID 和图标显示，而非 UUID。
- **应用组**：共享的组容器。
- **扩展数据** 和 **内部守护进程**。
- **应用包**：每个已安装应用的应用包容器
  （`/var/containers/Bundle/Application`）及其 `.app`，以应用名称标注；也可
  从应用页进入：长按应用 → **打开应用包**。仅在 iOS 允许 WQ Files 打开这些
  文件夹时显示（启动检查会尝试；iOS 26 和 27.0.1 不允许）。
- **系统数据**：`/var/containers/Data/System`（仅列出；其内容归 root 所有）。
- **系统组**：在 27.0.1 上无法列出其父目录，因此逐个尝试已知的容器名称；点
  **+** 尝试另一个名称。涵盖 MobileGestalt 缓存和配置描述文件（监督）文件
  夹。
- **前往路径**：可输入任意绝对路径。在那里打开过的路径列在其下方（最多 20
  条，最新的在前）：点一条可再次打开，点其 × 或侧滑可移除。它们下面是逃逸
  的根文件夹：`/private/var/mobile/Containers`、`Media` 和 `Library`
  （iOS 26 及更高版本）。
- **主页**：返回按钮旁的主页按钮，一点即可回到起始界面，适用于任何文件夹层
  级，也适用于应用、清理和备份标签页。

在 iOS 26/27 上使用 worse_query 时，容器父目录无法列出，因此应用数据、扩展
数据和应用组来自 LaunchServices 数据库，该数据库列出了每个已安装应用和扩展
的容器。它只需查找一次（在最新的文件中查找，通常几秒内完成）并被记住。内部
守护进程，以及在数据库无法读取时的应用文件夹，需要扫描每个文件 id
（`fsgetpath`，KAMUI 的做法）：在频繁使用的设备上首次需要数分钟，因此
WQ Files 会在开始前询问并显示扫描窗口；之后的扫描只检查新文件。

使用 hotd0g（iOS 15 至 18 以及修复后的 iOS 27.3+）时，一旦获得授权，父目录
就是普通文件夹，因此可直接列出，不会请求完整扫描。如果 hotd0g 无法访问它们
（例如缺少载体），WQ Files 会在日志和应用界面中说明原因，而不是启动一次无
法打开所发现内容的扫描。

## 访问方式

WQ Files 可以通过两种独立的沙箱逃逸访问其他应用的文件夹。
**设置 → 故障排查 → 访问方式** 决定使用哪一种；日志会显示该选择。

| 访问方式 | 适用系统 | 要求 |
|---|---|---|
| **worse_query**（在可用处为默认） | iOS 26.0–26.7.3、iOS 27.0–27.3 beta 1 | 一个 App Group 授权（entitlement） |
| **hotd0g** | iOS 15.0 及更高版本，包括 iOS 27.3 beta 2+（最高测试至 iPadOS 27.0.1） | 无需特殊授权。在 iOS 18 和 iOS 27 上需要一个 FileProvider 载体（iOS 15/16/17 不需要）；在 worse_query 可用处，载体是可选的，仅加快列出速度 |

**自动** 在 worse_query 可用处使用它，并回退到 hotd0g。**优先 hotd0g** 会
先尝试 hotd0g。**仅 worse_query** 会禁用 hotd0g。在 worse_query 不可用时
（iOS 15 至 18、无 App Group 或 iOS 27.3 beta 2+），hotd0g 是唯一的访问方式，
无论设置如何都会先尝试。在 iOS 15 至 18 上，**仅 worse_query** 选项被隐藏
并忽略（已保存的值会显示为自动）：那里不存在 worse_query，若遵循它，应用将
无法打开任何其他应用的文件夹。日志会在启动时说明一次。

hotd0g 通过连接 Siri 快捷指令的 XPC 服务工作，该服务解析书签时不会执行其同
类服务所具有的访问检查。该服务迄今接受了所有尝试过的签名：一个既无 Siri 授
权（entitlement）也无 App Group 的构建，在使用免费 Apple ID 证书签名时列出
了每个应用（iOS 15.8.8、16、17、18 和 iPadOS 27.0.1），使用付费开发描述文
件和 Ad Hoc 分发描述文件（iPadOS 27.0.1）时同样如此；添加
`com.apple.developer.siri` 没有任何变化；在 iOS 16.4.1 上，一个完全没有授
权（entitlement）的构建也能连接。

该服务本身可能停止工作：它未运行（错误 4097，见于 iOS 16.5），或在打开大量
文件夹后卡住，甚至拒绝 WQ Files 自己的文件夹（EPERM，见于 iOS 15.8.8 上多
次启动后）。此时日志会显示
`hotdog: the Siri Shortcuts service isn't working`，启动检查和容器列表会提
示重启设备，重启会重新启动该服务。

### hotd0g 可访问的范围

hotd0g 的两个原语（PhotosFileProvider 路径穿越和 LocalStorage `fid=<inode>`）
仅限于 mobile 用户的目录树：

| 路径 | 可达 | 内容 |
|---|---|---|
| `/private/var/mobile` | 是 | mobile 主目录本身；Documents、tmp 以及其他归 mobile 所有的内容 |
| `/private/var/mobile/Containers` | 是 | 应用数据、扩展数据、内部守护进程、应用组 |
| `/private/var/mobile/Media` | 是 | DCIM、PhotoData、Books、下载 |
| `/private/var/mobile/Library` | 仅 iOS 27（iOS 15 至 18 被拒绝）；自 iOS 27.2 起，`Caches` 和 `Preferences` 拒绝各自的授权，因此 WQ Files 使用 Library 的授权打开它们；那里少数文件仍为只读，例如 `com.apple.springboard.plist`（[#101](https://github.com/kolbicz/WQFiles/issues/101)） | Mail、Messages、Safari、Notes、Preferences、缓存、Mobile Documents |
| `/private/var/containers/Bundle/Application` | **否** | 应用包（`Info.plist`、`Assets.car`、图标 PNG） |
| `/private/var/containers/Data/System` | **否** | 系统数据 |
| `/private/var/containers/Shared/SystemGroup` | **否** | 系统组，包括 lsd 的图标缓存 |
| `/private/var/db`、`/private/var/root`、`/Applications` | **否** | 位于 mobile 目录树之外 / 归 root 所有 |

令牌不会绕过 Unix 权限：这些 mobile 根目录下归 root 所有的文件仍然不可读，
hotd0g 的 README 也排除了 Keychain、受 TCC 保护的数据和实时健康数据。
Photos 路径穿越可以到达 `Library`，因为它位于 mobile 主目录之下；但它无法
越过 `/private/var/mobile` 进入 `/private/var/containers`。

**因此这里无法从应用包获取应用图标。** WQ Files 会先尝试系统的图标 API 和
LaunchServices 的 `iconDataForVariant:`，然后才是应用包。在 iOS 15、16 和
17 上，系统会返回结果，因此应用显示各自的图标；在拒绝这些方式的版本上，
App Store 应用可使用 **App Store 图标**，其他应用可使用 **选择图标**（一个
App Store 应用，或来自照片或文件的图片）。
`/private/var/containers/Shared/SystemGroup/.../com.apple.IconsCache` 下的
系统图标缓存超出 hotd0g 的访问范围。

由于应用包和系统数据/系统组位于此范围之外，它们在 iOS 15 至 18 上被隐藏。

## 工具

| 工具 | 作用 |
|---|---|
| [应用](#应用) | 每个应用及其数据大小：备份、还原、导入、清除、分享 |
| [应用组](#应用组) | 备份和还原许多应用存放数据的共享文件夹 |
| [缓存清理](#缓存清理) | 每个应用的缓存、临时和崩溃日志大小，可一次性清理 |
| [文件](#文件) | 浏览、编辑、移动、压缩和分享任意应用数据中的文件 |
| [查看器与编辑器](#查看器与编辑器) | Plist、十六进制、SQLite、媒体、文本和图片 |
| [Wi-Fi 共享](#wi-fi-共享) | 将文件夹作为网页提供给同一 Wi-Fi 上的浏览器 |
| [日志](#日志) | WQ Files 所做的更改、错误和崩溃报告 |
| [设置](#设置) | 删除、快捷指令、大小、更新和设计的开关 |

### 应用

每个应用及其数据大小。可显示所有应用、仅 Apple 的应用、仅其他应用、仅有备
份的应用，或仅已安装或已卸载的应用（当几乎每个应用的状态都可读取时）。长按
应用可复制其 bundle ID 或容器路径。

- **备份**：复制应用的 **Documents** 和 **Library**。`tmp` 有意排除在外。
- **还原**：还原最新备份（也可在 **应用备份** 中：长按应用 → **还原备份**）。
  - 还原确认中的 **与当前数据比较…** 会列出相对备份发生变化、被删除或新增
    的内容，让你看到还原将替换、恢复和移除什么。比较不会做任何更改；日志会
    得到完整列表。
  - 还原前会先复制当前数据，以便之后可以恢复（见[设置](#设置)中的
    **还原前保留数据**）。它会保留当前的 `tmp` 不动。
  - 如果应用持续写入，三次尝试后仍无法得到干净的副本，则不会更改任何内容，
    WQ Files 会询问：关闭应用后重试，或使用按现状取得的副本 **仍然还原**。
    此时正在写入的文件可能不完整；该副本会被标注为“在应用写入期间取得”。
- **清除数据**：删除 Documents、Library 和 tmp。
- **分享**：最新备份；若有多个备份，也可分享其中任意一个，以 ZIP 形式通过
  隔空投送、文件、邮件等发送。
- **作为备份导入…**（点按应用，然后 **文件** 或 **文件夹**）：将包含
  `Documents`/`Library` 的文件夹或 ZIP 转换为该应用的一个正常且经过校验的
  备份，可直接还原。它可接受另一台设备分享的备份或另一工具的导出。
  - 若数据声明属于其他应用，会先询问。
  - Apps Manager 的备份（`.adbk`）同样可用：其应用数据文件夹会被导入；其
    App Group 数据和钥匙串项目（由 Apps Manager 加密）不会。
- **打开文件夹**：跳转到 [文件](#文件) 中该应用的数据。

#### 扫描

应用和缓存清理会保留上次的结果，跨启动也有效，并显示测量时间。下拉刷新可重
新测量；没有自动重新扫描。

- 切换标签页或离开界面时，扫描仍会继续。**暂停扫描** 会保留进度；
  **继续扫描** 会继续。
- 当 iOS 将 WQ Files 置于后台时，扫描会暂停，返回后继续。如果 iOS 终止了应
  用，再次打开界面会从上次检查点（约每秒保存一次）继续扫描，而不是从头开始。
  明确暂停的扫描会保持暂停。
- 大小可能包含较早的测量值：刷新可获得当前值。缓存清理在删除每一项前都会再
  次检查，恢复后的结果绝不会被预先选中。

<details>
<summary>扫描结果的存储与调度方式</summary>

已完成的 inode 区间和目录测量结果保存在应用私有的 Application Support 中
（不参与备份）。重启可能会重放当前目录以及自上次检查点以来的工作。只读扫描的
调度使用自己的队列；目录测量在目录之间让出串行变更队列，以便其他文件操作可
以运行。挂起或终止的应用何时可以执行，仍由 iOS 控制。

</details>

### 应用组

许多应用将大部分数据保存在 App Group 中，而不是自己的文件夹里；例如
WhatsApp 将聊天记录保存在 `group.net.whatsapp.WhatsApp.shared`。点按应用 →
**应用组… (n)** 可查看名称与之匹配的组及其大小。

- 备份每个组，或 **全部备份**；还原某个组的备份，或像应用备份一样分享它。
  组备份保存在 **应用备份** 中，位于组的标识符下。
- 组有自己的 **作为备份导入…**，它接受从 WQ Files 分享的组备份（其 ZIP 或
  解包后的文件夹），因此组也可以迁移到另一台设备。应用的导入会拒绝组备份并
  说明原因。
- iOS 不会说明组属于哪个应用，因此只能按名称匹配。同一开发者的其他应用可能
  共享一个组，还原该组会影响它们全部：WQ Files 会列出可能使用它的应用，并
  先询问。

### 缓存清理

每个应用的缓存和临时大小，以及崩溃日志。可搜索，并提供 **全选**、**反选**、
**全不选** 和 **大缓存**（50 MB 及以上）。长按应用可复制其 bundle ID，或跳
转到其 Caches、tmp 或数据文件夹。

**崩溃日志** 涵盖 iOS 保存它们的两个文件夹
（`/private/var/mobile/Library/Logs/CrashReporter` 和 osanalytics 系统组），
限于设备上可打开的范围；**删除崩溃日志** 会清空每一个。若某个文件夹被拒绝，
日志会说明（见[故障排查](#故障排查)）。

**你自己的文件夹和文件：** 在应用数据中长按其中一个（例如 Instagram 的
`Library/Application Support/Instagram/VideoUpload`，其中保存着上传的视频）
→ **添加到缓存清理**，然后选择：

- **始终选中**：每次扫描后以及与全选一起被选中，与缓存类似。
- **手动选中**：会被列出，但只有点按时才会被选中。

之后它会以“由你添加”显示：文件夹会被清空，文件会被删除。它按应用存储，因此
应用迁移到新容器后仍能继续工作。在缓存清理中长按它，可切换 **自动选择** 或
将其移除。

### 文件

浏览、读取和分享任意应用数据中的文件。每个文件会以合适的
[查看器或编辑器](#查看器与编辑器)打开；**打开方式** 可在它们之间切换。

- **基础操作**：创建文件夹，导入文件（可一次多个）或整个文件夹，重命名，删
  除（长按，或向左滑动一行；删除前总会询问）。长按文件夹可将其作为 ZIP 分
  享。
- 从 ••• 菜单按名称、修改日期、创建日期或大小 **排序**。按名称排序的长列表
  会显示 A–Z 侧边栏。
- **列表 / 图标**（••• 菜单）：列表显示每个文件的大小、类型（“JPEG 图像”）
  和日期；图标显示网格。**缩略图**（默认开启）在两者中以及搜索结果中都按内
  容显示图片和视频。超过 40 MB 的图片保留其图标。
- **选择**（右上角）多个项目，以便一起移动、压缩或删除。
- **移动** 和 **复制到文件夹…** 可跨应用工作：选择项目，在任意应用数据中打
  开目标文件夹，点按 **移动到这里**。已存在的项目绝不会被替换。
- **长按菜单**：**创建副本**、**复制到文件夹…** 和 **显示简介**（大小、日
  期、所有者、权限、inode 以及文件的 SHA-256；点按一行可复制它，或点按
  **权限** 进行更改）。
- **••• 菜单**：**在文件夹内搜索…**（在所有子文件夹中按名称搜索；在结果中
  点 **选择** 可一次移动或删除多个）、**最大文件**（文件夹下最大的 100 个
  文件）和 **添加到收藏**。收藏列在起始界面上，新安装时位于顶部；收藏标题
  的 ••• 菜单可将其移到工具下（经典设计：在工具下）。
- **ZIP**：**压缩** 会在项目旁边创建 ZIP。**解压**（长按 .zip，或点按它 →
  **解压并打开**）会将其解包到新文件夹。会落到该文件夹之外的条目、加密的
  ZIP 和符号链接会被拒绝或略过。
- **最近**：起始界面上的时钟按钮会列出你最近打开的文件夹和文件及其所属应用。
  **显示全部** 提供长按操作（添加到收藏、复制路径、移除）。
- 保存会在原位置写回：相同的 inode、所有者和属性。

### 查看器与编辑器

- **Plist 编辑器**：浏览字典和数组，按类型编辑值（布尔值开关、数字、文本、
  日期、以十六进制表示的数据），可添加、删除、重命名和重排。按文件自身格式
  保存（二进制或 XML）。
- **十六进制查看器与编辑器**：支持任意文件大小（分页读取）、跳转到偏移、查
  找十六进制字节或文本、在原位置覆写字节。更改的字节在保存前会高亮；文件大
  小永不改变。
- **SQLite 查看器与编辑器**：表和视图及其行数、行、完整显示的单行、SQL 查
  询和 CSV 导出。
  - 它在数据库及其 `-wal` 文件的副本上工作；请先关闭应用以获得最新的副本。
  - **编辑** 会更改该副本：点按值进行修改，滑动一行将其删除，或运行任意 SQL。
  - **保存** 会将副本写回应用。请先强制退出应用（WQ Files 无法判断它是否在
    运行）。WQ Files 会先运行 SQLite 的完整性检查，若应用在打开后更改了数
    据库则拒绝写入；之前的数据库会进入备份。写入是一个事务，因此即使
    WQ Files 被中断，应用也能恢复。
- **媒体播放器**：音频和视频（mp3、m4a、wav、mp4、mov…）在系统播放器中播放。
  WQ Files 会将文件流式传输给播放器，因此可立即开始播放；无法以此方式流式
  传输的格式会先复制到 WQ Files 的临时文件夹。
- **文本和图片**：文本可编辑，图片会渲染，plist 也可以作为 XML 文本编辑。
  语法着色（最大 1 MB）支持 XML/plist、JSON、YAML、INI/TOML、CSS、SQL、
  Markdown、C/Objective-C、Swift、JavaScript/TypeScript、Java/Kotlin、Go、
  Rust、Python、shell、Ruby 和 Lua。

### Wi-Fi 共享

文件夹的 ••• 菜单 → **在 Wi-Fi 上共享…** 会在同一 Wi-Fi 上的任意浏览器中为
该文件夹打开一个网页（地址和二维码显示在屏幕上）。

- 浏览、打开和下载文件，以及将文件夹以 ZIP 下载。开启 **允许上传** 后，可
  通过按钮或拖放添加文件。已占用的名称会保存为“名称 2”；开启
  **替换现有文件** 可改为替换该文件（旧文件保留在文件备份中）。文件夹永远
  不会被替换，也不会删除任何内容。
- 密码保护：用户名为 `wq`，每次使用新的随机密码，或在 **设置 → 共享密码** 中使用固定密码（保存在钥匙串中）。
- 关闭界面或离开 WQ Files 时它会停止。页面会跟随设计与主题。

> [!CAUTION]
> 连接**未加密**：同一网络中的其他人可以读取密码和文件。请只在信任的网络上
> 共享。

### 日志

应用处理的文件写入、备份、删除、还原和错误，以及它收到的 App Group。如果 WQ
Files 崩溃，下次启动会说明，并在日志中添加崩溃报告：异常或信号、堆栈，若为
异常还包括其之前的最后几行日志。不会向任何地方发送内容；若希望调查原因，请
在 issue 中分享日志。

### 设置

| 设置 | 默认 | 作用 |
|---|---|---|
| **允许删除** | 开 | 关闭：无法删除、清除或清理任何内容。保存、移动和还原仍然可用。 |
| **允许快捷指令读取文件** | 关 | 允许快捷指令列出文件夹和备份，并从任意应用数据中获取文件。复制和移动也需要它。见[快捷指令](#快捷指令)。 |
| **允许快捷指令更改文件** | 关 | 允许快捷指令复制、移动、重命名、保存和删除文件，清理缓存，以及备份和还原应用。见[快捷指令](#快捷指令)。 |
| **显示项目数** | 关 | 文件夹显示其包含的项目数。为此会列出每个子文件夹，因此会拖慢子文件夹很多的文件夹。 |
| **显示文件夹大小** | 关 | 文件夹（包括应用数据）显示其大小，在后台测量，界面上的行优先显示。结果保留十分钟；下拉可重新测量。按大小排序会在每个文件夹都测量完成后使用这些结果。 |
| **还原前保留数据** | 开 | 还原应用或文件备份前会先备份现有内容，因此还原失败可以撤销。关闭：还原成功后该备份会被删除。 |
| **重新打开上次的文件夹** | 关（0.9.72 之前的安装为开） | 启动检查通过后，WQ Files 会从你上次所在的文件夹开始。 |
| **检查更新** | 开 | 每天最多两次，下载此仓库的公开 `source.json`，并在有新版本时于起始界面显示提示。点按它会打开发布页面。在 TrollStore 安装中，它会改为提供该版本的 `WQFiles-trollstore.tipa`：**使用 TrollStore 安装**（需在 TrollStore 设置中开启 URL Scheme，否则 iOS 会打开放大器）或 **在浏览器中下载**（TrollStore Lite：始终为下载）。这是 WQ Files 自身唯一的联网行为（Wi-Fi 共享仅在其界面打开时监听）；不会发送任何关于设备或其数据的信息。关闭：WQ Files 保持完全离线。 |
| **新设计** | 开 | 带有容器卡片和主页、应用、清理、备份标签页的起始界面；设置从齿轮打开。关闭：经典设计，单个列表包含容器、工具和设置。立即生效。 |
| **App Store 图标** | 关 | 从 Apple 获取应用图标；见[应用名称与图标](#应用名称与图标)。 |

### 应用名称与图标

应用名称来自 LaunchServices 自己的数据库，从 lsd 的容器中读取
（LaunchServices API 本身在 27.x 上拒绝此应用）。只有本地化名称的 Apple 服务
使用内置表。没有图标的 Apple 服务会获得一个符号方块。

iOS 通常不允许 WQ Files 读取其他应用的图标（worse_query 和 hotd0g 都无法访
问应用包），因此它们显示中性占位图标。**设置 → App Store 图标** 改为从
Apple 公开的 App Store 查询接口获取：每 50 个应用一次请求，先在你所在区域
的商店，然后是美国商店。这会将你的应用的 bundle ID 和你的区域发送给 Apple。
图标以小 PNG 保存（每个几 KB），且不参与备份。侧载或已移除的应用保留占位图
标，并在一周后被再次请求。关闭该设置会删除已下载的图标。

**选择图标…**（在 **应用** 中按住应用）可手动设置应用图标：在 App Store 中
按名称搜索（输入名称，然后 **搜索 App Store**）并选择一个应用，或使用
**来自照片** 或 **来自文件** 使用你自己的图片。自己的图片会被裁剪为居中的
正方形，并作为 256 × 256 PNG 保存在设备上；不会为其发送任何内容。选择的图
标优先于其他所有来源，即使关闭 App Store 图标也会保留，**重置图标** 可将其
移除。

## 快捷指令

WQ Files 为快捷指令应用添加了十三个操作，可用于快捷指令和自动化。它们无需
打开 WQ Files 即可运行。需要 iOS 16 或更高版本。

**分步说明：** [使用快捷指令清理缓存](docs/clean-caches-with-shortcuts.md) 会构建一个快
  捷指令，通过点按或每晚清理你选择的应用。

| 操作 | 输入 | 输出 |
|---|---|---|
| 列出文件夹 | 文件夹路径 | 其中项目的路径 |
| 获取文件 | 文件路径 | 文件 |
| 保存文件 | 文件、文件夹路径、可选名称、替换现有 | 新路径 |
| 复制文件或文件夹 | 项目路径、文件夹路径 | 新路径 |
| 移动文件或文件夹 | 项目路径、文件夹路径 | 新路径 |
| 重命名文件或文件夹 | 项目路径、新名称 | 新路径 |
| 新建文件夹 | 名称、文件夹路径 | 新路径 |
| 删除文件或文件夹 | 项目路径 | 无 |
| 清理应用缓存 | 应用或扩展的 bundle ID | 释放的字节数 |
| 清除所有应用缓存 | 无（每个应用和扩展，除设置 → 排除的应用中的以外） | 释放的字节数 |
| 备份应用数据 | 应用的 bundle ID | 备份文件夹 |
| 备份 App Group | App Group 的标识符 | 备份文件夹 |
| 列出应用备份 | 应用的 bundle ID，或 App Group 的标识符 | 还原应用备份所接受的备份文件夹，最新的在前 |
| 还原应用备份 | 备份文件夹 | 数据文件夹 |

- **路径** 是完整路径，与文件浏览器中的 **复制路径** 提供的一致。
  **Bundle ID** 来自应用或缓存清理中的 **复制 Bundle ID**，组标识符来自 应
  用 → 应用组… 中的 **复制标识符**。
- **列出文件夹**、**获取文件** 和 **列出应用备份** 需要
  **设置 → 允许快捷指令读取文件**。其他所有操作需要
  **设置 → 允许快捷指令更改文件**；删除、清理应用缓存和清除所有应用缓存还
  需要 **允许删除**。**复制** 和 **移动** 需要两个开关，因为它们可能将文件带出应用数据。两个开关在开启前均为关闭。
- 更改类操作不能在 WQ Files 自己的容器内工作，除了其 Documents 文件夹（备
  份所在处）。
- 开关开启后，快捷指令或自动化无需打开 WQ Files 也无需询问即可读取或更改文
  件。能读取文件的快捷指令也能将它们发送到任何地方，例如将应用的登录数据发
  送到网站，因此只有在你运行信任的快捷指令时才开启这些开关。至 0.9.40，读
  取一直是被允许的（[#85](https://github.com/kolbicz/WQFiles/issues/85)）。
- 操作遵循应用的规则：删除的文件进入最近删除，被替换的文件保留在备份中，复
  制和保存文件对已占用的名称返回“名称 2”，而移动、重命名和新建文件夹会拒绝。
  容器根目录和 WQ Files 自己的备份存储不能被删除、移动或重命名。
- 因 WQ Files 忙碌（备份或还原）而等待超过 20 秒的操作不会执行；请再次运行
  快捷指令。
- **还原应用备份** 会在不询问的情况下替换应用或 App Group 的数据，因此请谨
  慎使用：当前数据会先被备份，若任何环节失败则恢复，与应用内行为相同。它接
  受来自 **列出应用备份** 或备份操作的备份文件夹，并拒绝未校验或在生成后被
  更改的备份；请在 WQ Files 中还原这些，它会先询问。
- 每个操作都会在 **日志** 中写入一行以 `shortcut:` 开头的记录。

## 自定义检查器

以你的方式显示文件内容的小型 JavaScript 程序
（[#45](https://github.com/kolbicz/WQFiles/issues/45)）。WQ Files 仅提供运行
时；检查器由你编写。长按文件 → **打开方式 → 自定义检查器…**。当某个检查器
匹配文件的扩展名时，它会直接打开，否则由你选择。

**安装：** 用 WQ Files 打开包含检查器的 `.zip`（分享表单、隔空投送或文件应
用 → 分享 → WQ Files）：它会被检查并安装，再次安装同名检查器会更新它。或者
自己将文件夹复制到 WQ Files 的 **检查器** 文件夹：**设置 → 检查器**（经典
设计中在工具下）可打开它，其 ⋯ 菜单中有导入文件夹 / 导入文件，文件应用会在
我的 iPhone → WQ Files 下显示它。每个检查器一个文件夹：

```
Inspectors/
  JSON Summary/
    manifest.json   { "name": "JSON Summary", "api": 1, "extensions": ["json"] }
    inspect.js
    data.json       optional reference data (lookup tables, schemas)
```

`manifest.json`：`name`（1–80 个字符）、`api`（必须为 `1`）、`extensions`
（例如 `["json", "plist"]`，或 `["*"]` 表示任意文件）。可选：`script`（默
认 `inspect.js`）、`data`（存在时默认 `data.json`）、`description`。

`inspect.js` 定义 `inspect(input, data)` 并返回要显示的内容：

```javascript
function inspect(input, data) {
  const record = JSON.parse(input.text);
  return {
    title: "My inspector",                       // optional
    sections: [
      { title: "Details", rows: [
          { label: "Name", value: record.name },
          { label: "Type", value: data.types[record.type] ?? "Unknown" } ] },
      { title: "Raw", text: input.text }           // monospaced text
    ]
  };
}
```

`input` 包含 `name`、`extension`、`size`、`truncated`、`bytes`（最多 8 MB
文件内容的 `Uint8Array`）、`text`（字节按 UTF-8 解码，或 `null`）和 `plist`
（文件解析为属性列表的结果，或 `null`；日期会变为 ISO 8601 字符串，数据变
为 base64）。行的值可以是任意 JSON 值；对象和数组以 JSON 显示。
`console.log(...)` 行会显示在结果下方。

点按值可复制它；分享会将整个结果作为文本发送。检查器是只读的：脚本在主线程
之外运行，限制为 2 秒，且无法访问文件、网络或应用。结果限制为 100 个分区、
5,000 行，每段文本 20,000 个字符。错误（含行号）会代替结果显示。两个示例位
于 [`examples/inspectors`](examples/inspectors)。

## 主题

**设置 → 主题 → 主页** 可选择起始界面的布局：**默认**（玻璃卡片）、
**流动**（带波浪线的实心卡片；新安装的默认值）或 **极简**。更新会保留正在
使用的布局。**设置 → 主题** 还会设置新设计的颜色：**默认**、**自定义颜色**
（选择一种颜色，WQ Files 推导其余颜色）或你导入的主题。**纯色背景** 适用于
所有选项，**彩色卡片**（默认开启）会将起始界面的卡片着色为各自图标的颜色。
主题也会为 Wi-Fi 共享页面着色。

主题是一个扩展名为 `.wqtheme` 的小型 JSON 文件。用 WQ Files 打开它（分享表
单或文件应用），或使用 **导入主题…**；**导出当前颜色…** 会将你当前使用的颜
色写为起点。WQ Files 内置 [`themes/`](themes) 中的两个主题（Midnight 和
Sunset）；同名导入的主题会替换内置主题。

```json
{
  "name": "Midnight",
  "author": "you",
  "dark": {
    "background": ["#05070F", "#0B1226"],
    "glows": ["#2F6BFF9E", "#00C2FF66", "#7A5CFF55", "#00E0B03A"],
    "accent": "#5AA9FF",
    "card": "#1A2A5C33",
    "plain": "#05070F"
  },
  "light": {
    "background": ["#EEF3FF", "#DCE6FF"],
    "glows": ["#7FA8FF80", "#7FE0FF60"],
    "accent": "#2F6BFF"
  }
}
```

| 键 | 含义 |
|---|---|
| `name` | 1–40 个字符，必填。同名主题会替换已安装的主题。 |
| `author` | 可选。 |
| `dark`、`light` | 每种外观的颜色。至少需要其中一个；缺失的一个会使用另一个。 |
| `background` | 一种颜色，或两种用于从上到下的渐变。必填。 |
| `glows` | 背景上最多四个柔和色斑，通常为半透明。 |
| `accent` | 按钮、标签页和链接。 |
| `card` | 覆盖在卡片模糊之上的着色。 |
| `plain` | 与纯色背景一起使用的实色（默认：第一种背景色）。 |
| `tiles` | 顶层，与 `name` 并列：按名称指定图标方块（以及彩色卡片）的颜色：`blue`、`sky`、`violet`、`indigo`、`mint`、`amber`、`orange`、`pink`、`gray`，或 `all` 表示所有未命名的方块。一种颜色或两种（渐变），例如 `"tiles": {"sky": ["#8AD9FF", "#2C94E8"], "all": "#5B3FE0"}`。 |

颜色为 `#RRGGBB` 或 `#RRGGBBAA`。未知键会被忽略，超过 64 KB 的文件会被拒绝，
文件无效时 WQ Files 会指出问题。主题只改变颜色，不改变布局。

## 安全

在常规文件被覆写或删除之前，其内容会复制到应用内的 **备份**（在文件应用中
也可访问）。长按备份可将其还原到原位置。**最近删除**（在备份标签页中，或经
典设计中的工具下）列出原始文件已不存在的已备份文件，最新的在前：将一个还原
到它原来所在的位置（缺失的文件夹会被创建），或将其从备份中永久删除。删除文
件夹会在说明包含多少文件后删除其中所有内容；每个文件会先复制到备份（整个文
件夹一个备份），因此可从最近删除中还原。应用和系统容器本身（以及其上方的文
件夹）不能被删除。符号链接会作为链接被移除。清除应用数据和清理缓存会删除而
不做逐文件备份；应用会先提示备份 Documents 和 Library，而 `tmp` 会被丢弃且
无法还原。在备份、还原或清除前关闭目标应用。应用副本会通过源稳定性摘要、目
标结构摘要和存储的分片内容哈希（在还原和回滚前重新检查）进行校验，清除的后
置条件也会重新检查，但如果目标应用持续运行，这些操作不是文件系统快照。目标
数据仅在响应明确操作时更改，或在 **允许快捷指令更改文件** 开启后由快捷指令
或自动化更改；被中断的安全事务可能在启动时恢复。

文件保存会保留原始 inode，并校验描述符身份和保存的内容。锁是建议性的：忽略
它们的其他应用仍可并发写入，原地写入不是崩溃原子的。请关闭目标应用并保留持
久备份。当所需的安全材料缺失时，恢复会失败关闭。对备份存储文件的通用覆写/
删除操作会被拒绝，以避免递归备份备份；有效备份仍可还原。应用备份保存在
**应用备份** 中（在文件应用中也有）；旧备份绝不会自动修剪。在 **备份** 或
**应用备份** 中点 **选择** 可选择一个或多个完整备份文件夹并一起删除；单个
文件夹仍可用 **删除备份** 移除。自动修剪有意省略，因此安全副本绝不会在没有
用户决定的情况下被丢弃。

编辑其他应用或系统的文件可能破坏功能。请保留备份，只更改你理解的内容。

## 故障排查

- **启动检查**：起始界面显示期间，WQ Files 会在后台检查 App Group、是否能
  找到其他应用的文件夹、其沙箱访问是否真的能打开其中一部分，以及应用数据库
  是否能识别它们。新的 iOS 版本可能破坏其中任何一项；此时 WQ Files 不会显
  示空列表或错误列表，而是用失败内容覆盖界面（重试、日志、仍然继续）。使其
  部分可用的问题（应用名称、未测试的 iOS 版本）会作为警告显示一次。结果在
  **日志** 中为 `health: …`。

- **iOS 27.3 beta 2 或更高版本**（包括 27.3 RC 和正式版）：Apple 在那里修
  复了 worse_query，因此 WQ Files 会根据构建号识别这些版本并自动使用 hotd0g，
  与 iOS 15 至 18 相同；无需更改设置。hotd0g 在 iOS 27 上需要 FileProvider
  载体（见[签名：hotd0g](#signing-hotd0g-ios-161718)）。hotd0g 作者报告它
  在 27.3 中未被修复，用户报告它在 27.4 beta 1 上可用：如果没有文件夹能打
  开，请重启设备；若仍失败，请附日志提交 issue。

- **LiveContainer**：在 LiveContainer 中，iOS 会将 WQ Files 的 App Group 报
  告为 LiveContainer 自己组中的一个替代文件夹，而访问令牌是为真实组文件夹
  签发的。WQ Files 使用真实的那个（日志：
  `App group: LiveContainer stand-in …; using the real group folder …`）。

- **选择文件夹没有反应**：**作为备份导入… → 文件夹** 或 **导入文件夹** 会
  打开文件表单，但点 **打开** 后没有任何反应（**日志** 中没有
  `import backup …` 行）。这已追溯到应用的安装方式：使用 `ios-deploy` 或
  `ideviceinstaller` 通过 USB 直接安装到设备时，iOS 不会将选中的文件夹交还
  给应用，而选择文件仍然可用。见于 iOS 27.2.1
  （[#72](https://github.com/kolbicz/WQFiles/issues/72)）。请改用 AltStore、
  SideStore 或其他来自[签名](#应用组签名)的工具安装，或将文件夹压缩后用
  **文件** 选择 ZIP。

- **所有文件夹都被拒绝（`token cache recovery failed`）**：WQ Files 会短暂
  替换其在 App Group 中的 `Library/Caches` 文件夹以获取每个访问令牌。如果
  某次替换被中断，或共享该 App Group 的其他应用更改了该文件夹，它会拒绝所
  有令牌，而不是冒险处理内容。日志行会说明它发现了什么（替换标记、保留的
  Caches、当前 Caches 的状态）。WQ Files 现在会自行修复（每分钟最多一次；
  日志：`grant: access cache repaired automatically`）。
  **设置 → 故障排查 → 重置访问缓存**（启动检查界面中也有）会还原该文件夹；
  不会删除任何内容。如果它反复出现，说明另一个使用同一 App Group 签名的应
  用正在更改它。

- **应用列表为空**：使用 worse_query 时，应用界面可能需要一次完整的
  `fsgetpath` 数据卷扫描。缺失/被拒绝的容器父目录、不可用的 inode 探测或耗
  尽的扫描上限会在 **日志** 中记录为 `enumerate: …` 和 `app scan: …`。当前
  构建仅将*缺失*的父目录视为失败；被拒绝的父目录和完成探测未命中仍会返回已
  扫描的子集，因此请刷新，而不要假设没有应用。使用 hotd0g（iOS 15 至 18、
  无 App Group 或修复后的 iOS 27.3+）时不会尝试扫描：日志会显示
  `enumerate …: worse_query is unavailable and hotd0g can't list it`，应用
  界面会指向 **hotd0g 本地设置**。
- **hotd0g 无法连接**（三次 `hotdog: VoiceShortcuts XPC interrupted`，然后
  `… 4097`）：Siri 快捷指令服务只会响应它能够匹配到已安装应用的请求。它通
  过签名中 `application-identifier`（`TEAMID.bundle.id`）里的 bundle ID 识
  别 WQ Files，若没有则通过签名标识符识别，并在 iOS 没有安装该 ID 对应的应
  用时切断连接。`com.apple.developer.siri` 与此无关。4097 之前的行会说明服
  务看到了什么：
  - `identifies WQ Files as "X" … installed as "Y"` 且 X ≠ Y（或 X = `*`）：
    签名工具写入 `application-identifier` 的 bundle ID（或通配符）与它安装
    WQ Files 所用的不同。请用能保持两者一致的工具重新签名。**Signulous** 默
    认如此（其 ID 形如 `app.black2545.jasper7513`）：开启
    **匹配描述文件标识符** 后重新签名。iOS 随后会将 WQ Files 作为新应用安
    装在旧应用旁边，因此请先导出你保留在其中的内容
    （[#95](https://github.com/kolbicz/WQFiles/issues/95)）。
  - `LaunchServices record: no`：iOS 尚未注册 WQ Files，例如刚完成
    TrollStore 安装或越狱后。请重启设备；在越狱设备上 `uicache` 也会注册它。
  - X = Y 且 `record: yes`：服务卡住了（在 iOS 15 上打开大量文件夹后表现为
    `NSPOSIXErrorDomain (1)`）。请重启设备；重新打开 WQ Files 没有帮助。在
    越狱设备上，终止 `siriactionsd`（例如使用 CocoaTop）也有效：launchd 会
    在下次连接时重新启动它。如果越狱后仍反复出现，注入到 `siriactionsd` 的
    插件可能是原因：用 [Choicy](https://github.com/opa334/Choicy)（守护进
    程 → siriactionsd）关闭对它的插件注入，然后再终止它一次。

如果仍然失败，请附上日志、iOS 版本和签名工具提交 issue。
- **崩溃日志只被部分删除**：iOS 将崩溃日志保存在
  `/private/var/mobile/Library/Logs/CrashReporter`（iOS 设置中 **分析数据**
  主要显示的内容）和 osanalytics 系统组中。自 0.9.62 起，缓存清理会删除两
  者，但只删除能打开的：通过 worse_query 在 iOS 27.0.1 和 27.2.1 上，前者被
  拒绝，日志会显示 `cache scan: Crash Logs can't be read at …`。
  **优先 hotd0g** 在 iPadOS 27.0.1 上打开了它。
- **hotd0g 提示缺少载体**：仅在 iOS 18 和 iOS 27 上需要载体；在
  iOS 15/16/17 上 hotd0g 无需载体即可访问这些文件夹。在需要且 iCloud 云盘开
  启时，hotd0g 会自动使用 `Mobile Documents` / `com~apple~CloudDocs`
  FileProvider 书签，因此不会出现选择器。关闭 iCloud 云盘时，在
  **设置 → 故障排查 → hotd0g 本地设置** 中选择 **我的 iPhone** 下的任意文
  件夹一次；所选文件夹会被添加书签而非读取，保存时会运行真实测试。在
  iOS 26/27 上，worse_query 已提供访问，因此缺少载体不是问题：
  **优先 hotd0g** 只会继续使用 worse_query，不会要求选择文件夹。仅为更快的
  直接列出而设置一个。
- **hotd0g 已就绪但文件夹仍为空**：打开 **日志** 查找
  `hotdog: grant failed …`（Photos/LocalStorage/普通尝试及其原因）。即使容
  器父目录已打开，iOS 18 也可能拒绝特定路径；请发送日志。
- **`NO TOKEN`**：容器路径可见，但 `wq_grant` 无法获得沙箱令牌。常见原因是
  签名工具丢弃了 App Group、app-group 缓存替换失败，或 app-group 查询拒绝
  的容器。见 **日志** 中的 `grant failed`/`enumerate` 行。
- **`(no label)`**：已获得令牌，但容器标识符
  （`com.apple.containermanager.identifier` xattr 或容器元数据 plist）无法读
  取。在 iOS 27.2 上该属性完全无法读取，因此 WQ Files 还会向容器管理器请求
  路径到标识符的映射，然后在 LaunchServices 数据库中查找该容器，该数据库列
  出了每个应用和大多数扩展的数据容器。如果标识符仍然缺失（例如没有标识符的
  系统/守护进程容器，或数据库未列出的扩展），文件夹仍可浏览，但在身份可用
  之前无法备份或清除。

## 使用 AltStore SideStore 或 FlekStore 安装

<h3 align="center">
<a href="https://altdirect.app/?url=https://raw.githubusercontent.com/kolbicz/WQFiles/main/source.json"><img src="https://altdirect.app/assets/png/AltSource_Blue.png" width="200"></a>
&nbsp;
<a href="https://github.com/kolbicz/WQFiles/releases/latest/download/WQFiles.ipa"><img src="https://altdirect.app/assets/png/Download_Blue.png" width="200"></a>
&nbsp;
<a href="https://flekstore.com/WQFiles"><img src="screenshots/flekstore-badge.png" width="200" alt="从 FlekSt0re 安装"></a>
</h3>

在 iPhone 上点按 **添加 AltSource** 可通过
[AltDirect](https://altdirect.app) 在 AltStore、SideStore、LiveContainer 等
中添加源，或手动添加：

```
https://raw.githubusercontent.com/kolbicz/WQFiles/main/source.json
```

或者从 [Releases](https://github.com/kolbicz/WQFiles/releases) 下载
`WQFiles.ipa` 并自行签名。使用 TrollStore 或 TrollStore Lite 时，请改为安
装 `WQFiles-trollstore.tipa`。

**[正确侧载 WQ Files](docs/sideloading.md)** 比较了这些工具（AltStore、
SideStore、Impactor、Sideloadly、LiveContainer、证书签名工具、Signulous、
TrollStore），并涵盖迄今报告的所有签名问题。

**从 FlekSt0re 安装** 会在 [FlekStore](https://flekstore.com/WQFiles) 上打
开 WQ Files。

## 应用组签名

在 iOS 26 和 27（27.3 beta 2 之前）上，WQ Files 使用 **App Group**：
worse_query 通过你应用的组容器请求访问。没有它时，WQ Files 回退到 hotd0g
（此时启动检查会将 App Group 显示为已跳过；见
[签名：hotd0g](#signing-hotd0g-ios-161718)）。worse_query 不需要 hotd0g 的
载体，且在可用处为默认，因此尽可能为 WQ Files 提供 App Group。应用会使用它
收到的任何组，因此组名无关紧要。**日志** 顶部会显示它获得的组，若没有则显
示 “No App Group”。

- **AltStore、SideStore 或 [Impactor](https://github.com/claration/impactor) 搭配你的 Apple ID**
  （免费或付费）：它们会自动创建 App Group。这是最简单的方式。Impactor 可
  在 macOS、Windows 和 Linux 上运行；已确认可与付费开发者账户配合使用。
  **Sideloadly** 可与付费开发者账户配合使用（已测试）。使用免费 Apple ID 时
  它可能不会添加 App Group；此时 WQ Files 会改用 hotd0g（已在 iPadOS 27.0.1
  上用免费证书测试），或使用上述工具之一以获得 worse_query。
- **Feather、ESign 及类似工具搭配证书（.p12）和描述文件：** 描述文件必须包
  含 App Group。大多数证书卖家提供的通配符描述文件（App ID `*`）无法包含它，
  因此签名会因授权（entitlement）错误而失败，或应用报告 “No App Group”。
- **你自己的开发者账户：** 在 Apple Developer 门户中创建 App Group
  （Identifiers → App Groups），创建一个启用 **App Groups** 能力并分配该组的
  显式 App ID，然后为该 App ID 创建描述文件。用该描述文件签名 IPA，并保留
  App Group 授权（entitlement）。

<a id="signing-hotd0g-ios-161718"></a>
### hotd0g 签名（iOS 15/16/17/18）

hotd0g 无需特殊授权（entitlement）。一个既无 `com.apple.developer.siri` 也
无 App Group 的构建，在以下每种情况下都能访问每个应用：

| 签名 | `get-task-allow` | Siri | 测试于 | 结果 |
|---|---|---|---|---|
| 免费 Apple ID 证书（AltStore、SideStore、Sideloadly） | 1 | 否 | iOS 15.8.8、16、17、18、iPadOS 27.0.1 | 可用 |
| 付费开发描述文件（Xcode） | 1 | 否 | iPadOS 27.0.1 | 可用 |
| Ad Hoc 分发描述文件（Feather、ESign 及类似工具以此方式签名） | 0 | 否 | iPadOS 27.0.1 | 可用 |
| Ad Hoc 分发描述文件 | 0 | 是 | iPadOS 27.0.1 | 可用 |

如果日志显示 `hotdog: VoiceShortcuts XPC … 4097`，则授权（entitlement）不
是原因：请按[故障排查](#故障排查)中的 **hotd0g 无法连接** 操作，这是当前唯
一有效的流程（签名工具必须保持 `application-identifier` 中的 bundle ID 与
安装 WQ Files 时使用的一致）。用证书签名时，具体做法见
[证书签名：对齐 Bundle ID](#signing-bundle-id)。

载体：iOS 18 和 iOS 27 上需要；iOS 15/16/17 无需载体即可访问这些文件夹。开
启 iCloud 云盘时，hotd0g 会自行找到书签。否则打开
**设置 → 故障排查 → hotd0g 本地设置**，在 **我的 iPhone** 下选择任意文件夹
一次。该文件夹会被添加书签，而非读取。在 iOS 26/27 上 worse_query 已可用，
因此那里这是可选的——仅用于 hotd0g 更快的直接列出。

本地构建：默认的 `entitlements.plist` 对 worse_query 和 hotd0g 都足够。
`WQ_ENTITLEMENTS=entitlements-hotd0g.plist ./build.sh` 还会添加 Siri 授权
（entitlement）（侧载工具随后必须保留它并使用授权它的描述文件）；迄今没有
测试需要它。

<a id="signing-bundle-id"></a>
### 证书签名：对齐 Bundle ID（爱思助手、Feather、ESign 等）

用证书（`.p12`）加描述文件签名时，签名工具会把描述文件里的 App ID 写进
`application-identifier`，却保留 IPA 自己的 `CFBundleIdentifier`。两者不一致
时，hotd0g 连不上 Siri 快捷指令服务：日志出现
`hotdog: VoiceShortcuts XPC … 4097`，健康检查中「其他 App 的文件夹」标红。

siriactionsd 只看 `application-identifier` 里团队前缀之后那一段，并拿它去
LaunchServices 查已安装的应用记录；查不到就断开连接。因此**安装时使用的
Bundle ID 必须等于证书的 App ID**。

#### 默认 Bundle ID

本仓库打包时使用的默认 Bundle ID：

```
app.pomelo3606.lightning9465
```

对应的 `application-identifier` 为 `5BD98GGGTC.app.pomelo3606.lightning9465`。
这是本项目验证用证书的具体 App ID（非通配符 `*`）。**换证书后必须替换为新
证书的值**，否则会回到 4097。

#### 判断是具体 ID 还是通配符

- **具体 ID**（如 `app.pomelo3606.lightning9465`）：签名标识与安装标识必然不
  一致，必须改 Bundle ID 或换签名工具。
- **通配符 `*`**（App ID 形如 `5BD98GGGTC.*`）：签名会自动采用应用自己的
  Bundle ID，天然一致，无需改动。

#### 换证书后如何提取新的 Bundle ID

**方法一：看应用日志（最直接）**

装好应用后打开 **设置 → 日志**，找这一行：

```
hotdog: the Siri Shortcuts service identifies WQ Files as "<签名侧 Bundle ID>"
        (from application-identifier <团队前缀>.<签名侧 Bundle ID>)
```

引号内即为签名侧 Bundle ID；`application-identifier` 去掉团队前缀与点号后的
部分与之相同。两者不一致就是需要对齐的信号。

**方法二：解出描述文件（推荐，装包前即可得到）**

把 `.mobileprovision` 交给下列任一方式，读取其中的
`Entitlements → application-identifier`，去掉团队前缀即为 Bundle ID。

macOS / Linux：

```bash
security cms -D -i profile.mobileprovision \
  | plutil -extract Entitlements.application-identifier raw -o - -
```

Windows（PowerShell，把路径换成你的描述文件；已实测）：

```powershell
$p = Get-Content .\profile.mobileprovision -Raw
if ($p -match '<key>application-identifier</key>\s*<string>([^<]+)</string>') {
  $matches[1]
}
```

输出形如 `5BD98GGGTC.app.pomelo3606.lightning9465`，点号后那段
（`app.pomelo3606.lightning9465`）就是 Bundle ID。

**方法三：从签名后的应用读取**

用签名工具查看已安装应用的签名信息，或查看应用详情中的「Bundle ID」；其值
应与方法一、方法二一致。

#### 使用 Actions 打包

工作流提供 `bundle_id` 输入项，填写后额外产出一个把 `CFBundleIdentifier` 改
为该值的 IPA：

| 输入项 | 值 |
|---|---|
| `runner` | `macos-15-intel`（arm64 池容量紧张，容易排队超时） |
| `bundle_id` | 你的证书 App ID，例如 `app.pomelo3606.lightning9465` |
| `publish` | 是否需要发布到 Releases |

产物中的 `WQFiles-<bundle_id>.ipa` 已清空授权（entitlement），因为证书的描
述文件通常不含 `group.cz.kolbi.wqfiles`，带着它签名会报授权错误；iOS 15 至 18
走 hotd0g，本就不需要 App Group。

**注意：** Bundle ID 变了，iOS 会视为全新应用，旧应用的数据不会迁移，请先
导出备份。签名对齐后，iOS 18 和 iOS 27 还需按上文设置一次 FileProvider 载体。

## 构建与签名

`./build.sh` 会编译一个 arm64 二进制文件，并用 App Group 授权（entitlement）
（`group.cz.kolbi.wqfiles`）进行 ad-hoc 签名。worse_query 需要 App Group，
因此请用保留 App Group 的工具重新签名（没有它时，WQ Files 会回退到 hotd0g）；
应用会使用它实际收到的组，并在 **日志** 顶部显示。若报告 “No App Group”，
说明签名工具丢弃了它。`WQ_ENTITLEMENTS=entitlements-hotd0g.plist` 会添加
Siri 授权（entitlement），hotd0g 迄今尚不需要它（见上文）。

快捷指令操作是 App Intents，仅存在于 Swift 中：`WQShortcuts.swift` 由
`swiftc` 编译，Xcode 的 `appintentsmetadataprocessor` 会写入快捷指令应用读
取的 `Metadata.appintents` 文件夹，因此构建需要完整的 Xcode，而不仅是命令
行工具。如果元数据中缺少某个操作，构建会失败。

iOS 27 依据二进制文件声明的 SDK 判断
（[#111](https://github.com/kolbicz/WQFiles/pull/111)）。在 iPhone Duo 的开
放屏幕上，使用 SDK 26 构建的应用会在手机尺寸的窗口中运行并带黑边，使用
SDK 27.0 构建的应用仍会在右侧留出状态栏的条带，只有 SDK 27.1 或更高版本才能
填满屏幕。因此使用较旧 Xcode 构建时，`build.sh` 会在链接后将 SDK 27.1 写入
二进制文件（`vtool -set-build-version`），同时保留 iOS 15.0 的最低版本；
iOS 15 至 18 不读取该标记。使用 Xcode 27.1 或更高版本时不会写入标记。如果最
终二进制文件声明了较旧的 SDK，构建会失败。

最低部署版本为 iOS 15.0。App Intents（iOS 16）为弱链接，Swift 对象会链接工
具链的 iOS 15 兼容库。构建会先运行主机回归测试，然后暂存并校验归档、元数据、
签名和 App Group，之后才替换项目目录中的 `WQFiles.ipa`。对于没有测试树的环
境构建，设置 `WQ_SKIP_PREFLIGHT=1`。若需要单独输出，将 `WQFILES_FINAL_IPA`
设置为现有目录中的绝对路径。源更新器会在原子替换 `source.json` 之前校验 IPA
的内嵌元数据；其版本/构建参数必须与产物匹配，且在没有提供新说明时保留现有
的发布说明。

## 回归测试

在 macOS 上使用 Xcode 和 Python 3 运行 `./tests/run_all_tests.sh`。它会运
行可移植的 Foundation 测试可执行文件、Python 发布测试、静态浏览器检查，以
及严格的 iOS arm64 编译/链接。日志和生成的文件保留在 `.work/tests/` 下；现
有的 IPA 不会被替换。若仅安装了命令行工具，设置 `WQ_SKIP_IOS_CHECK=1` 运行
主机测试。设置 `WQ_ASAN=1` 可使用 AddressSanitizer 编译主机测试。

对于在一次性已启动模拟器上的 UIKit 导航和恢复检查，运行
`WQ_SIMULATOR_UDID=<device-id> ./tests/run_scan_ui_tests.sh`。它会用测试任
务结果运行真实的 应用/清理 控制器，切换标签页，重建界面，通过设置将应用置
于后台，终止/重新启动它，并检查前台 I/O 能否在测量步骤之间运行。它不会打开
Simulator.app，也不会使用沙箱技术。截图和构建产物保留在 `.work/tests/` 下。

主机恢复测试还会在没有关闭回调的情况下终止扫描进程，并在新进程中验证恢复，
包括乱序的 inode 块、更改的根身份、失败的写入以及快速的暂停/继续竞争。

这些测试使用一次性文件和授权/访问替身。它们不会签发沙箱令牌，也不会更改已
安装的应用容器。真实的 iOS 签名、令牌签发、导航/生命周期时序、断电行为和客
户端并发写入仍需在受支持的设备上验证。

## 翻译

WQ Files 提供 44 种语言：英语、阿拉伯语、孟加拉语、保加利亚语、加泰罗尼亚
语、克罗地亚语、捷克语、丹麦语、荷兰语、爱沙尼亚语、菲律宾语、芬兰语、法语、
德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、
日语、韩语、拉脱维亚语、立陶宛语、马来语、挪威博克马尔语、波斯语、波兰语、
葡萄牙语（巴西）、罗马尼亚语、俄语、塞尔维亚语、简体中文、斯洛伐克语、斯洛
文尼亚语、西班牙语、瑞典语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语和
越南语。欢迎以 pull request 提交新语言和修正：

- **修正翻译：** 编辑 `<language>.lproj/Localizable.strings` 中的行（例如
  `it.lproj`）。左侧的英文文本是键；只更改右侧的文本。
- **添加语言：** 将 `en.lproj` 复制到以语言代码命名的文件夹（`fr.lproj`、
  `pt-PT.lproj`…），翻译右侧内容，并将代码添加到 `Info.plist` 的
  `CFBundleLocalizations` 和 `tests/test_localization.py` 的 `LANGUAGES` 中。
  之后该语言会自动出现在 WQ Files 的语言设置中。
- 保持每个占位符（`%@`、`%lu`、`%.1f`…）的顺序与英文文本一致，并保留路径、
  文件名和 `WQ Files` 不变。`python3 -m unittest tests.test_localization`
  会检查这一点。

德语、意大利语、西班牙语、葡萄牙语、波兰语、土耳其语和泰语，以及最新的中文、
阿拉伯语、韩语和日语字符串，目前为机器翻译：尤其欢迎母语者的修正。

## 致谢与许可

- 沙箱逃逸：[worse_query](https://github.com/forcequitOS/worse_query) 由
  forcequit（[@forcequitOS](https://x.com/forcequitOS)）开发，
  [hotd0g](https://github.com/lostfnm/hotd0g) 由 lost
  （[@lost_fnm](https://x.com/lost_fnm)）开发，均为 GPL-3.0-or-later；hotd0g
  参考了 [blobswap](https://github.com/rooootdev/blobswap) 和
  [M7C10](https://github.com/iOSVNNews/M7C10) 的思路。本应用重新实现了两者。
- 使用 `fsgetpath` 的容器枚举：来自 murk-sus 的
  [KAMUI](https://github.com/murk-sus/kamui-escape)。
- 简体中文翻译：[iosrxwy](https://github.com/iosrxwy)
  （[#38](https://github.com/kolbicz/WQFiles/pull/38)）。
- 阿拉伯语翻译：[hfip](https://github.com/hfip)
  （[#39](https://github.com/kolbicz/WQFiles/issues/39)）。
- 韩语翻译：[hooray804](https://github.com/hooray804)
- 俄语翻译：[Reinascape](https://github.com/Reinascape)
  （[#40](https://github.com/kolbicz/WQFiles/pull/40)）。
- 越南语翻译：[romlayvn-93](https://github.com/romlayvn-93)
  （[#62](https://github.com/kolbicz/WQFiles/pull/62)）。

WQ Files 采用 GPL-3.0-or-later（见 `LICENSE`）。
