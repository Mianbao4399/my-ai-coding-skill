# Flutter 环境搭建与真机运行知识体系（新手友好版）

> 覆盖：Flutter SDK 安装、国内镜像配置、环境变量、编辑器扩展与 SDK 的关系、版本通道、Android 工具链与真机调试、iOS 工具链与真机调试、模拟器、编译报错排查、热重载。
> 阅读方式：先在第 0 章按你的电脑和手机选好路线，再沿对应小节走。每个概念先讲"是什么（带比喻）"，再讲"为什么需要它"，最后讲"怎么用/怎么排查"。关键词均标注中英文。
> 信息核验日期：2026-11-30，动态信息以官方页面为准（文末附链接）。

---

## 目录

- [0. 先选你的路线：电脑 × 手机](#0-先选你的路线电脑--手机)
- [一、Flutter 全家桶全景：你的厨房里都有谁](#一flutter-全家桶全景你的厨房里都有谁)
- [二、环境变量与国内镜像：让下载不再卡住](#二环境变量与国内镜像让下载不再卡住)
- [三、安装 Flutter：两种方式与体检命令](#三安装-flutter两种方式与体检命令)
- [四、配置平台工具链：Android 或 iOS](#四配置平台工具链android-或-ios)
- [五、设备运行：真机与模拟器](#五设备运行真机与模拟器)
- [六、实操全流程（SOP）：两条路线](#六实操全流程sop两条路线)
- [七、常见报错与排查](#七常见报错与排查)
- [八、高频速查表](#八高频速查表)
- [附录：实操入口地图](#附录实操入口地图去哪里动手)

---

## 0. 先选你的路线：电脑 × 手机

环境搭建是"电脑 + 手机"两个维度的组合。先在下面表里找到自己所在的行列，本文所有章节都按这张表分流，两条路线地位平等。

| 你的电脑 | 目标手机 | 路线 | 使用的章节 |
|---|---|---|---|
| Windows | Android | **A 线**（最常见组合） | 2.3 / 3.2 / 4A / 5.1~5.4 / 七章 7.1 |
| Mac | Android | A 线（安装方式用 mac 版） | 2.4 / 3.2 / 4A / 5.1~5.4 / 七章 7.1 |
| Mac | iOS | **B 线** | 2.4 / 3.2 / 4B / 5.5~5.7 / 七章 7.2 |
| Windows | iOS | ⛔ 不可行 | iOS 的编译只能发生在 macOS 上，Xcode 没有 Windows 版 |

无论哪条线，一、二、三章（SDK 本体、镜像、安装）都是必经之路。

### 0.1 比喻地图

| 技术概念 | 英文 | 比喻 | 一句话职责 |
|---|---|---|---|
| Flutter SDK | Flutter SDK | 一体化厨房 | 备一次料，炒出 Android、iOS、Web 多桌菜 |
| Dart | Dart | 菜谱语言 | 写 App 逻辑用的编程语言，Flutter 的官方语言 |
| Android Studio | Android Studio | Android 侧的调度大厅 | 官方 IDE，顺带负责安装管理 Android 工具 |
| Xcode | Xcode | iOS 侧的调度大厅 | Apple 官方 IDE，iOS 编译工具链的唯一入口 |
| Android SDK | Android SDK | Android 工具箱 | 编译、打包、安装 Android 应用所需的全套工具 |
| NDK | Native Development Kit | Android 侧的精细刀具 | 编译 C/C++ 原生代码，Flutter 引擎本身就需要它 |
| Gradle | Gradle | Android 侧的总包工头 | 读蓝图（build.gradle）调度所有工具完成编译 |
| JDK | Java Development Kit | 工头的发电机组 | Gradle 和 Android 工具链跑在 Java 上，没它全停 |
| CocoaPods | CocoaPods | iOS 侧的旧管家 | 传统 iOS 原生依赖管理器，已进入维护模式 |
| Swift Package Manager | SPM | iOS 侧的新管家 | Swift 官方依赖管理器，Flutter 3.44 起为默认选项 |
| 环境变量 | Environment Variable | 全城路牌 | 让任何终端窗口都能找到 `flutter`、`adb` 这些命令 |
| 镜像站 | Mirror Site | 附近分仓 | 国内网络下替代 Google 仓库的快速下载点 |
| ADB | Android Debug Bridge | Android 侧的传令兵 | 电脑与手机之间跑腿送命令、传文件、装应用 |
| USB 调试 | USB Debugging | 传令兵的通行证 | 手机授权电脑通过 USB 线指挥它 |
| 代码签名 | Code Signing | iOS 真机的门禁卡 | Apple 要求装入真机的 App 都有身份签名，个人免费证书即可调试 |
| 开发者模式 | Developer Mode | iOS 真机的总开关 | iOS 16+ 手机安装自签名 App 的前提开关 |
| flutter doctor | flutter doctor | 体检医生 | 一条命令检查全家桶健康状况，缺啥报啥 |
| 热重载 | Hot Reload | 不熄火换轮胎 | 保留页面当前状态，只替换改过的代码，秒级生效 |

两条主线：

- **A 线（Android）**：装好厨房（Flutter SDK）→ 配好工具箱（Android SDK + NDK）→ 办好通行证（USB 调试）→ 让传令兵（ADB）把做好的菜（APK）端上你的手机。
- **B 线（iOS）**：装好厨房（Flutter SDK）→ 配好调度厅（Xcode）→ 办好门禁卡（代码签名 + 开发者模式）→ 把菜端上 iPhone。

---

## 一、Flutter 全家桶全景：你的厨房里都有谁

### 1.1 是什么

Flutter 是 Google 出的**跨端框架（Cross-platform Framework）**——用一套 Dart 代码同时生成 Android、iOS、Web、桌面应用。它不只管代码，还自带一整套编译渲染引擎。

初学者最容易混淆的是"名字里带 Android/苹果的那一堆东西"。它们分工如下：

| 名字 | 谁装的 | 干什么用 |
|---|---|---|
| Android Studio | 你自己 | 写代码的 IDE + 管理 Android SDK 的工具入口 |
| Android SDK | Android Studio 安装向导自动装 | 编译安装 Android 应用 |
| NDK（Native Development Kit） | 需要单独确认安装 | 编译 C/C++ 代码；Flutter 引擎和带原生插件的 App 都依赖它 |
| JDK / JBR | Android Studio 自带（jbr 目录） | Java 运行环境，Gradle 的动力来源 |
| Gradle | 项目首次构建时自动下载 | Android 侧真正干活的编译指挥官 |
| Xcode | 你自己（仅 macOS） | iOS 侧唯一编译工具链，iOS App 没它编译不出来 |
| CocoaPods / SPM | 你自己装（macOS） | iOS 原生依赖管理，关系见 4B.2 节 |

> **新手常见疑问：装了编辑器的 Flutter 插件，是不是就等于装好了 Flutter？**
> 不是。装插件只是让 IDE 认识 Flutter 语法，Flutter SDK 本体必须单独安装，并把它的 `bin` 目录加进 PATH，`flutter` 命令才存在。

### 1.2 每条路各自的第一个坑

**A 线（Android）——NDK 版本坑**：普通 Android 应用只用到 Android SDK；但 Flutter 的底层引擎（Impeller 渲染后端等）是 C++ 写的，打包要用 NDK 编译。新版 Flutter 项目模板会在 `android/` 构建脚本里写死 `ndkVersion`（跟随 `flutter.ndkVersion`，**每个 Flutter 版本要求的 NDK 版本号不同**）。你电脑上没装这个精确版本，Gradle 就会直接报错——这是 A 线新手在"第一次编译"卡住的共同原因。怎么办见[七章 7.1 事故二](#事故二gradle-报错-sdkmanager-did-not-install-ndk)。

**B 线（iOS）——签名坑**：往 iPhone 装 App（哪怕只自己测试）必须代码签名，还要手机开开发者模式。Mac 上没配签名就 `flutter run`，立刻报 development team 错误。怎么办见[七章 7.2 事故A](#事故a报-signing-for-runner-requires-a-development-team)。

### 1.3 怎么运作（一次 flutter run 的旅程）

1. `flutter run` 读 `pubspec.yaml`，从镜像下载依赖包
2. 交给平台工具链：A 线是 Gradle 按蓝图检查 JDK、SDK、NDK、许可证；B 线是 Xcode 按工程检查签名与依赖
3. 缺什么下什么（所以首次编译特别慢）
4. 产物：A 线是一个 APK；B 线是一个签好名的 App
5. 装机：A 线由 ADB 推进手机；B 线由 Xcode 工具链推进 iPhone
6. 终端进入热重载会话：你改代码按 `r`，改动秒级上屏

### 1.4 实用命令

```powershell
flutter doctor          # 体检：列出所有已装/缺失的组件
flutter devices         # 列出当前连接的设备（手机、模拟器、浏览器）
flutter create my_app   # 新建 Flutter 项目
flutter run             # 编译并在设备上运行（进入热重载会话）
```

---

## 二、环境变量与国内镜像：让下载不再卡住

### 2.1 是什么

**环境变量（Environment Variable）**是操作系统层面的"全局路牌"，任何程序启动时都会读它。Flutter 相关常用的有 3 个：

| 变量名 | 作用 | 推荐值（国内） |
|---|---|---|
| `PATH` | 命令搜索路径 | 加上 Flutter 的 `bin` 目录 |
| `PUB_HOSTED_URL` | Dart 包（依赖库）的下载源 | `https://pub.flutter-io.cn` |
| `FLUTTER_STORAGE_BASE_URL` | Flutter SDK 与引擎产物的下载源 | `https://storage.flutter-io.cn` |

`flutter-io.cn` 是中国 Flutter 用户组（CFUG）维护的官方认可的镜像站；官方文档还列了上海交大、清华 TUNA 两个备选镜像。镜像不保证永久维护，以官方页面为准。

### 2.2 为什么需要

不设镜像：Flutter 下载 SDK 分片、Dart 包、引擎产物都直连 Google 服务器，国内网络下经常超时、卡在几十 KB/s。设了镜像后，这些请求全部改走国内分仓，速度提升一个数量级。

### 2.3 Windows 设置

**临时生效**（只对当前 PowerShell 窗口）：

```powershell
$env:PUB_HOSTED_URL = "https://pub.flutter-io.cn"
$env:FLUTTER_STORAGE_BASE_URL = "https://storage.flutter-io.cn"
```

**永久生效**（所有窗口）：

1. 按 `Win` 键搜索「编辑系统环境变量」→ 打开
2. 点「环境变量」按钮
3. 在「用户变量」区点「新建」→ 变量名 `PUB_HOSTED_URL`，变量值 `https://pub.flutter-io.cn`
4. 重复一次：`FLUTTER_STORAGE_BASE_URL` → `https://storage.flutter-io.cn`
5. 加 PATH：选中 `Path` → 「编辑」→「新建」→ 填 Flutter 的 bin 目录（如 `C:\Ruanjian\flutter\bin`）→ 一路确定
6. **关掉所有终端窗口重新打开**（老窗口读的还是旧路牌），运行 `flutter doctor` 验证

> **新手常见疑问：临时和永久设置了会冲突吗？**
> 临时变量优先。窗口里用 `$env:xxx=值` 设过的，以窗口里的为准；没设的走系统级。用完可以 `Remove-Item $env:xxx` 清掉。

### 2.4 macOS 设置

**临时生效**（只对当前终端）：

```bash
export PUB_HOSTED_URL="https://pub.flutter-io.cn"
export FLUTTER_STORAGE_BASE_URL="https://storage.flutter-io.cn"
```

**永久生效**：macOS 默认 shell 是 zsh，把上面两行追加进用户主目录的 `~/.zshrc` 文件（没有就新建），然后重开终端。追加方法：

```bash
echo 'export PUB_HOSTED_URL="https://pub.flutter-io.cn"' >> ~/.zshrc
echo 'export FLUTTER_STORAGE_BASE_URL="https://storage.flutter-io.cn"' >> ~/.zshrc
source ~/.zshrc   # 让当前窗口立即生效
```

---

## 三、安装 Flutter：两种方式与体检命令

### 3.1 官方推荐的两种安装方式

| 方式 | 适合谁 | 特点 |
|---|---|---|
| VS Code / Trae 安装法 | 完全零基础 | 编辑器里点几下，自动下载 SDK、配 PATH、验证环境 |
| 手动下载法 | 想理解过程的人 | 官网下压缩包 → 解压 → 加 PATH，每一步自己做 |

两种方式都能走通，选一种即可。

### 3.2 手动安装法（逐步）

1. **下载 SDK 压缩包**：打开 [SDK archive 官方页面](https://docs.flutter.dev/install/archive)（国内可先用镜像加速：把链接里的 `storage.googleapis.com` 换成 `storage.flutter-io.cn`），Windows 下 `flutter_windows_x.x.x-stable.zip`，macOS（Intel 芯片）`flutter_macos_x.x.x-stable.zip`、Apple Silicon（M 系列）`flutter_macos_arm64_x.x.x-stable.zip`
2. **解压到不含中文和空格的路径**：Windows 如 `C:\Ruanjian\flutter`（注意别放 `C:\Program Files`，权限受限）；macOS 惯例放 `~/dev/flutter` 或 `~/flutter`
3. **加 PATH**：Windows 按 2.3 节；macOS 把 `export PATH="$HOME/dev/flutter/bin:$PATH"` 追加进 `~/.zshrc`（照 2.4 节方法）
4. **重开终端验证**：

```powershell
flutter --version      # 能打印版本号说明 PATH 生效
flutter doctor         # 全面体检，见下
```

### 3.3 flutter doctor：读懂体检报告

```text
[√] Flutter (Channel stable, 3.50.1 ...)        # SDK 本体 OK
[√] Android toolchain - develop for Android ...  # A 线：Android 工具链 OK
[X] Xcode - develop for iOS and macOS ...        # B 线：Xcode 缺失或没配置
[√] Connected device (3 available)               # 已连接设备
```

- `[√]` 正常；`[!]` 能用但建议处理；`[X]` 缺失
- **只修和你路线相关的行**：A 线盯 `Android toolchain`，B 线盯 `Xcode`；`Visual Studio` 那行只影响 Windows 桌面应用，做手机 App 可以无视
- 有 `[X]` 时按报告末尾提示的命令修复，最常见的是下一步的许可证

### 3.4 接受许可证（两平台各有一次）

**A 线——Android 许可证（License，法律授权协议）**：

```powershell
flutter doctor --android-licenses
```

一路 `y`，最后出现 `All SDK package licenses accepted.` 即完成。

**B 线——Xcode 许可证**（装好 Xcode 后执行一次）：

```bash
sudo xcodebuild -license
```

读到底输入 `agree`。没做这一步，任何 iOS 编译都会被拒绝。

### 3.5 编辑器扩展与 SDK 的关系：别把扩展当 SDK

VS Code、Trae 这类编辑器（同为 Code OSS 基座，装同一套 Flutter/Dart 扩展）与 SDK 是分工关系：

| 谁 | 负责 |
|---|---|
| Flutter/Dart 扩展 | 代码补全、错误实时提示、运行/热重载按钮、断点调试器、DevTools |
| Flutter SDK | 真正的编译、打包、运行 |
| `dart.flutterSdkPath` 设置 | 扩展找 SDK 的路牌，应指向同一份 SDK |

装扩展只是让编辑器认识 Flutter，装 SDK 才能编译，两者缺一不可。但**全机只保留一份 SDK**——双份会让 PATH 与编辑器设置指向不同版本，出现"终端编译的和编辑器跑的不是同一个"这类诡异问题。

**自检是否装了双份**（Windows）：

```powershell
Get-Command flutter -All                # PATH 里解析出几个 flutter 就是几份入口
flutter doctor -v                       # 第一行 "at <路径>" 是当前生效的 SDK 位置
[Environment]::GetEnvironmentVariable("Path","User") -split ";" | Select-String flutter
```

发现两份：删掉不用的一份，把 PATH 和编辑器里的 `dart.flutterSdkPath` 统一指向剩下那份。

### 3.6 版本通道（Channel）：保持 stable 别乱动

Flutter 有两个面向用户的发布通道：

| 通道 | 定位 | 发布节奏 |
|---|---|---|
| stable | 最稳，新用户与生产发布的推荐通道 | 约每三个 beta 提升一个为 stable |
| beta | 最新但未充分稳定 | 每月第一个周三 |
| main（原名 master） | Flutter 框架贡献者用，官方明确不推荐普通用户 | 持续滚动 |

```powershell
flutter channel            # 查看当前通道
flutter channel stable     # 切换通道（新用户保持 stable 即可）
flutter upgrade            # 升级当前通道到最新
```

**升级的两个连锁反应**（新手最容易忽略）：

1. `flutter.ndkVersion` 可能变化 → 之前编译正常的项目突然报 NDK 缺失，按[七章 7.1 事故二](#事故二gradle-报错-sdkmanager-did-not-install-ndk)补装新版本号即可
2. 新版本引擎产物要重新下载 → 升级后首次编译变慢，属正常现象

---

## 四、配置平台工具链：Android 或 iOS

> 本章按第 0 章选的路线走：A 线看 4A，B 线看 4B。两条线地位平等，装哪个只取决于你的目标手机。

### 4A. Android 工具链：Android Studio 与 SDK Manager 六件套

#### 4A.1 装 Android Studio 并打开 SDK Manager

去 [developer.android.com/studio](https://developer.android.com/studio) 下载安装（国内网络下载慢时，用中国官方站点 [developer.android.google.cn/studio](https://developer.android.google.cn/studio)，安装包相同），首次启动的 Setup Wizard 会自动装好 Android SDK、Platform-Tools、Build-Tools——这一步要下载几个 GB，慢属正常，别中途取消。SDK Manager 的两个入口：

- 还没打开任何项目（欢迎界面）：点 **More Actions**（New Project 按钮旁的下拉）→ **SDK Manager**
- 已打开项目：菜单栏 **Tools → SDK Manager**

#### 4A.2 两个标签页各检查一次

**SDK Platforms 标签页**：确认 **Android API Level 36**（API Level——Android 系统版本的编号，36 对应 Android 16）状态为 Installed；不是就勾选 → **Apply** → **OK**。

**SDK Tools 标签页**：官方要求以下六项都已安装：

| 勾选项 | 白话解释 |
|---|---|
| Android SDK Build-Tools | 打包 APK 的基础工具 |
| Android SDK Command-line Tools | 提供命令行的 sdkmanager 等 |
| Android Emulator | 安卓模拟器 |
| Android SDK Platform-Tools | 含 ADB（传令兵本体） |
| CMake | C/C++ 构建工具 |
| **NDK (Side by side)** | 原生代码编译器，见 1.2 节 |

缺哪项勾哪项 → **Apply** → 等安装完成。NDK 一项默认装最新版本；如果项目要求特定版本（编译报错会写明），见[七章 7.1 事故二](#事故二gradle-报错-sdkmanager-did-not-install-ndk)。

#### 4A.3 知道东西都装在哪

Windows 默认路径 `%LOCALAPPDATA%\Android\Sdk`；macOS 默认 `~/Library/Android/sdk`，实际以 SDK Manager 顶部显示为准。关键子目录：

```
Sdk\
├─ platform-tools\    ← adb.exe 在这里
├─ platforms\         ← android-36 等 API 平台
├─ ndk\               ← NDK 各版本，一个版本一个文件夹
└─ cmdline-tools\     ← sdkmanager.bat 在这里
```

> **新手常见疑问：命令行敲 adb 提示"不是内部或外部命令"（macOS 是 command not found）怎么办？**
> `platform-tools` 默认不在 PATH 里。临时用就写完整路径；常用就照第二章把 `Sdk\platform-tools` 也加进 PATH。

### 4B. iOS 工具链：Xcode 与依赖管家

> **硬性前提**：iOS 的构建只能在 macOS 上完成——Xcode 是唯一的 iOS 编译工具，Windows 电脑连编译 iOS 版都做不到。

#### 4B.1 装 Xcode 与工具链（4 步）

1. **装 Xcode**：[developer.apple.com/xcode](https://developer.apple.com/xcode/) 或 Mac App Store（体积 10GB 级，留足磁盘空间）
2. **终端逐条执行**：

```bash
# 把命令行工具绑定到 Xcode 并完成首次启动配置
sudo sh -c 'xcode-select -s /Applications/Xcode.app/Contents/Developer && xcodebuild -runFirstLaunch'
# 同意 Xcode 许可证（对应 3.4 节 B 线）
sudo xcodebuild -license
# 下载 iOS 平台支持与最新模拟器运行时
xcodebuild -downloadPlatform iOS
```

> **新手提示**：`sudo` 命令执行时终端会要求输入你的 Mac 登录密码——**输入过程中屏幕上不显示任何字符**（连星号都没有），这是 macOS 的安全设计，照常输完回车即可。

3. **装 CocoaPods**（兜底用，原因见 4B.2）：

```bash
sudo gem install cocoapods    # 或用 Homebrew：brew install cocoapods
```

4. **体检**：`flutter doctor`，目标是 Xcode 一行变 `[√]`

#### 4B.2 CocoaPods 与 SPM：iOS 原生依赖谁说了算

这是 iOS 侧变化最快的知识点，按 2026-11-30 核验的官方文档：

| 问题 | 官方现状 |
|---|---|
| Flutter 默认用哪个？ | **SPM（Swift Package Manager，Swift 官方依赖管理器）**。Flutter 3.44 起默认开启，升级后首次运行自动把项目迁移到 SPM |
| CocoaPods 还能用吗？ | 能，但已进入**维护模式**；其中心仓库自 2026-12-02 起永久只读（以官方公告为准） |
| 什么时候还必须装 CocoaPods？ | **fallback 机制**：项目里只要有一个插件不支持 SPM，Flutter 自动回退用 CocoaPods 编译——没装就报错 |
| 全部插件支持 SPM 时呢？ | 完全不需要 CocoaPods，官方还提供移除 CocoaPods 集成的迁移步骤（见官方链接） |

**实操建议**：先照 4B.1 第 3 步装上 CocoaPods 兜底；新项目依赖较新插件时，大概率全程 SPM 就够。判断项目是否已用上 SPM：Xcode 打开 `ios/Runner.xcworkspace` → **Package Dependencies** 里能看到 `FlutterGeneratedPluginSwiftPackage` 即为在用。

---

## 五、设备运行：真机与模拟器

> A 线看 5.1~5.4，B 线看 5.5~5.7，两平台的运行与热重载命令完全一样（5.8 共用）。

### 5.1 Android 真机：开启开发者选项与 USB 调试

**开发者选项（Developer options）**是 Android 系统给开发者准备的高级设置页，默认隐藏。

1. **开启它**：设置 → 关于手机 → 连续点击「**版本号**」7 次，直到出现"您已处于开发者模式"。不同厂商入口不同（华为在"关于手机"，三星在"关于手机 → 软件信息"，官方文档明确注明部分机型位置和名称会不一样）
2. **打开 USB 调试**：设置 → 系统 → 开发者选项 → 打开「USB 调试」。它的作用是给 ADB 通行证，允许电脑通过 USB 指挥手机安装应用、传日志
3. **厂商额外开关**：小米/OPPO/荣耀等部分机型还需要打开「USB 调试（安全设置）」，否则只能看不能装

### 5.2 Android 真机：连接与授权

1. 数据线连接手机与电脑（尽量用原装线，部分线只能充电不能传数据）
2. 手机通知栏把 USB 用途从「仅充电」切到「**传输文件**」
3. 手机弹出「**允许 USB 调试吗？**」→ 勾选「一律允许」→ 确定。这个弹窗只在你点确定后出现；如果没弹，拔插一次数据线
4. 电脑侧验证：

```powershell
flutter devices
# 能看到类似：DCO AL00 (mobile) • GBJ02xxx • android-arm64 • Android 12
```

### 5.3 Android 模拟器：没有真机时的备选路径

1. **前提**：SDK Tools 里已装「Android Emulator」（4A.2 六件套之一）
2. **创建模拟器**：
   - 欢迎界面点 **More Actions** → **Virtual Device Manager**；或已开项目时 **Tools → Device Manager**
   - 点 **Create Virtual Device**（+ 图标）→ 类型选 **Phone** → 挑一个机型 → **Next**
   - 选系统镜像：名字左侧有下载箭头就先点下载，完成后选中它 → **Next**
   - 切到 **Additional settings** 标签 → **Graphics acceleration** 选带 **Hardware** 的选项（硬件加速，不选会卡成幻灯片）→ **Finish**
3. **启动**：Device Manager 里点该设备右侧的 **Run ▶**，弹出安卓虚拟机窗口
4. **跑 App**：`flutter devices` 会列出 `emulator-5554` 这样的设备，`flutter run -d emulator-5554` 即可
5. **边界提醒**：模拟器没有真实蓝牙、传感器、摄像头，测这些硬件相关功能还是得插真机

### 5.4 Android 无线调试：免数据线

Android 11 以上手机支持无线调试：开发者选项 → 无线调试 → 用配对码与电脑配对，之后手机和电脑在同一 WiFi 下即可直接 `flutter run`，不再需要插线。

### 5.5 iOS 真机准备：信任电脑 + 开发者模式

1. USB 连接 iPhone 到 Mac → 手机弹「**信任此电脑？**」→ 点**信任**
   - 手机一直没反应时，排查思路同 Android 侧：换一条确定能传数据的原装线、换 USB 口（见 7.1 事故一）
2. 开启**开发者模式**（iOS 16+ 必须）：设置 → 隐私与安全性（Privacy & Security）→ 开发者模式 → 打开 → 按提示重启手机确认
   - 看不到这一项时：先连 Mac、信任电脑，在 Mac 上跑一次 `flutter run`，选项就会出现
3. 验证：`flutter devices` 应列出你的 iPhone

### 5.6 iOS 真机：代码签名与首次装机全流程

往真机装任何 App（哪怕只自己测试）都必须签名。好消息是：**签名是一次性配置**，配好之后日常运行和 Android 一样简单。

**首次装机的完整顺序**（每台 iPhone 只做一次）：

1. **绑定签名身份**：分两小步——
   - **先在 Xcode 里登录 Apple ID**：Xcode → **Settings**（旧版叫 Preferences）→ **Accounts** → 左下角 **+** → 用你的 Apple ID 登录。没做这一步，下一步的 Team 下拉会是空的
   - **给项目选 Team**：Xcode 打开项目里的 `ios/Runner.xcworkspace`（注意是 `.xcworkspace` 不是 `.xcodeproj`）→ 左侧选 **Runner** → **Signing & Capabilities** → **Team** 下拉选你的 Apple ID
   - 免费个人账户够调试用；上架 App Store 才需要付费升级（每年 $99，以[官方页面](https://developer.apple.com/programs/)为准）。**注意免费账户的限制：签名 7 天过期**，过期后 App 在手机上打不开或消失——重新跑一次 `flutter run` 装一遍即可，付费账户无此限制
2. **确认设备**：`flutter devices`，能看到类似 `iPhone (mobile) • 00008101-xxxx • ios • iOS 18.x` 的条目（保持手机解锁、屏幕亮着）
3. **运行安装**：`flutter run -d <上一步的设备ID>`，首次会自动完成签名并安装
4. **信任证书**：装好后直接在手机上点开 App 会被「**不受信任的开发者**」拦住——这是正常的，不是失败。去手机 `设置 → 通用 → VPN与设备管理` → 「开发者 App」分组找到你的证书 → 点**信任**
5. **打开 App**：回桌面再点开就能正常运行了；终端里的 `flutter run` 会话继续有效，改代码按 `r` 照样热重载

> **找不到「VPN与设备管理」菜单**：先在 Mac 上跑一次 `flutter run`，再回手机上看。

**日常运行**（首次配置完成后）：

```powershell
flutter devices        # 确认 iPhone 在列
flutter run -d <设备ID>
# 改代码按 r 热重载，与 Android 完全一样（见 5.8）
```

绑定 Team、信任证书都是一次性动作，日常不需要重复。**另一种方式**：也可以直接在 Xcode 里选 Runner target → 顶部设备下拉选你的 iPhone → 点 ▶ Run，效果相同，适合需要看原生调试信息的时候。

### 5.7 iOS 模拟器

```bash
open -a Simulator      # Xcode 26 及更早
open -a DeviceHub      # Xcode 27 起，Simulator 更名为 Device Hub
```

窗口里选一台虚拟 iPhone 启动，之后 `flutter devices` / `flutter run` 用法与 Android 模拟器一致。

### 5.8 运行 App 与热重载（两平台共用）

```powershell
cd 项目目录
flutter run                          # 只有一台设备时直接跑
flutter run -d GBJ02xxxxxxx          # 多台设备时 -d 后接 flutter devices 列出的设备 ID
```

首次运行要下载依赖，几分钟到十几分钟都正常；第二次起增量编译只要十几秒。

`flutter run` 运行后终端变成交互会话：

| 按键 | 动作 | 效果 |
|---|---|---|
| `r` | 热重载 Hot Reload | 保留页面当前状态（填的表单、滚动位置都在），代码改动秒级上屏 |
| `R` | 热重启 Hot Restart | 重置整个 App 状态再应用代码，约几秒 |
| `q` | 退出并关闭手机上的 App | — |
| `d` | 断开连接但 App 继续跑 | 想继续用 App 又不想占用终端时用 |

在 Android Studio / VS Code / Trae 里跑的话，对应按钮是闪电⚡（热重载）和刷新🔄（热重启）。Xcode 里没有这个按钮，iOS 侧热重载同样靠终端按键或编辑器扩展。

---

## 六、实操全流程（SOP）：两条路线

> 本节是"执行线"：按第 0 章选好的路线从零走到底，每步都标了在哪操作。卡住就跳到第七章按报错找解法。

### 6.0 全景步骤总览（收藏这张）

```
共同起点（所有路线都要走）
第 0 步 [装平台 IDE：Android Studio 或 Xcode] → 第 1 步 [设镜像与 PATH 环境变量]
→ 第 2 步 [装 Flutter SDK] → 第 3 步 [flutter doctor 体检 + 许可证]

A 线追加（Android）
→ 第 4A 步 [SDK Manager 六件套补齐] → 第 5 步 [手机开 USB 调试并连接]
→ 第 6 步 [flutter devices 确认] → 第 7 步 [flutter run]

B 线追加（iOS）
→ 第 4B 步 [Xcode 工具链 + CocoaPods] → 第 5 步 [iPhone 信任电脑 + 开发者模式]
→ 第 6 步 [Xcode 绑定签名 Team] → 第 7 步 [flutter run]
```

### 6.1 A 线：Windows/Mac + Android

1. **第 0 步**：装 Android Studio（4A.1）
2. **第 1 步**：设环境变量——Windows 照 2.3 节，Mac 照 2.4 节
3. **第 2 步**：装 Flutter SDK（3.2 节）
4. **第 3 步**：`flutter doctor` + `flutter doctor --android-licenses`，目标 `Android toolchain` 变 `[√]`
5. **第 4A 步**：SDK Manager 补齐六件套（4A.2），重点是 NDK
6. **第 5~6 步**：手机开 USB 调试并连接（5.1、5.2），`flutter devices` 看到手机型号
7. **第 7 步**：`flutter run`（5.8），报错查七章 7.1

### 6.2 B 线：Mac + iOS

1. **第 0 步**：装 Xcode（4B.1）
2. **第 1 步**：设环境变量（2.4 节，写入 `~/.zshrc`）
3. **第 2 步**：装 Flutter SDK（3.2 节）
4. **第 3 步**：`flutter doctor` + `sudo xcodebuild -license`，目标 `Xcode` 行变 `[√]`
5. **第 4B 步**：Xcode 工具链四步 + CocoaPods 兜底（4B.1、4B.2）
6. **第 5 步**：iPhone 信任电脑 + 开发者模式（5.5）
7. **第 6 步**：Xcode 绑定签名 Team（5.6），免费个人账户即可
8. **第 7 步**：`flutter run`（5.8），报错查七章 7.2

---

## 七、常见报错与排查

> 共同规律：**报错读第一行原因 + 最后一段 FAILURE**。构建类错误先看缺什么组件，连接类错误先看设备有没有被识别。A 线事故在 7.1，B 线事故在 7.2。

### 7.1 Android 侧

#### 事故一：手机连了但 flutter devices 看不到

**现象**：

```text
Found 2 connected devices:
  Windows (desktop) ...
  Chrome (web) ...
```

列表里没有手机，或 `adb devices` 输出为空。

**原理（新手版）**：手机没给电脑"通行证"，传令兵（ADB）被挡在门外。可能是开关没开、授权弹窗没点、USB 线只能充电、或 USB 模式停在"仅充电"。

**怎么办**（按顺序检查）：

1. 开发者选项总开关 + 「USB 调试」都确认打开
2. 手机通知栏把 USB 用途切到「传输文件」
3. 拔插数据线，等「允许 USB 调试吗？」弹窗出现并点「一律允许」
4. 换一条确定能传数据的线、换电脑上的 USB 口
5. 部分品牌（华为/荣耀/小米）需要额外打开「USB 调试（安全设置）」
6. Windows 上仍不识别，按官方指引安装对应品牌的 OEM USB 驱动

**预防**：手机屏幕常亮（开发者选项里的「不锁定屏幕/Stay awake」）便于随时看授权弹窗。

#### 事故二：Gradle 报错 sdkmanager did not install NDK

**现象**：

```text
Package ndk not found.
Package 28.2.13676358 not found.

FAILURE: Build failed with an exception.
* What went wrong:
A problem occurred configuring project ':app'.
> Android sdkmanager did not install NDK 28.2.13676358 into C:\...\Android\Sdk.
```

**原理（新手版）**：Flutter 项目模板按 `flutter.ndkVersion` 指定了精确的 NDK 版本号（版本号随 Flutter 版本变化，以报错原文为准）。你电脑的 SDK 里没有这个版本，Gradle 尝试自动下载又失败（常见于网络或命令行工具配置问题）。

**怎么办**（按推荐顺序）：

1. **SDK Manager 图形界面装**（最稳）：Android Studio → Tools → SDK Manager → SDK Tools 标签页 → 右下角勾选「Show Package Details」→ 展开 **NDK (Side by side)** → 勾选报错里的精确版本号（如 28.2.13676358）→ Apply
2. **命令行装**：

```powershell
# 用 SDK 内的 sdkmanager，JAVA_HOME 指向 Android Studio 自带的 jbr
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
& "$env:LOCALAPPDATA\Android\Sdk\cmdline-tools\latest\bin\sdkmanager.bat" "ndk;28.2.13676358"
```

   注意：在 PowerShell 里这条命令有时会把分号 `;` 当参数分隔符拆开、报 `Package ndk not found`——此时改用 SDK Manager 图形界面（上面第 1 种），最省心。macOS 用户直接用终端命令无此坑。

3. **验证**：

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Android\Sdk\ndk"
# 应列出 28.2.13676358
```

**预防**：装好 NDK 后首次编译前先跑一遍 `flutter doctor`，`Android toolchain` 为 `[√]` 再开始。NDK 约 2GB，装一次对所有项目生效。电脑上装有多个 JDK 时，用 `flutter config --jdk-dir "C:\Program Files\Android\Android Studio\jbr"` 把 Gradle 用的 JDK 固定到 Android Studio 自带的这份（macOS 路径类似 `/Applications/Android Studio.app/Contents/jbr/Contents/Home`），一劳永逸。

#### 事故三：sdkmanager 报 Package ndk not found（明明版本号写对了）

**现象**：

```text
Package ndk not found.
Package 28.2.13676358 not found.
```

但用 `sdkmanager --list` 又能看到该版本存在。

**原理（新手版）**：PowerShell 调用 `.bat` 脚本时，参数里的分号会被 Windows 命令解释层当成"分隔符"，`"ndk;28.2.13676358"` 被拆成了 `ndk` 和 `28.2.13676358` 两个包名，自然都找不到。

**怎么办**：优先用 Android Studio SDK Manager 图形界面装（见事故二第 1 步）；坚持命令行的话，改用不经过 PowerShell 参数解析的方式调用。

**预防**：记住规律——**带分号、逗号、等号的参数传给 bat 脚本时，图形界面永远比命令行稳**。

#### 事故四：首次编译卡在 Running Gradle task 很久

**现象**：`Running Gradle task 'assembleDebug'...` 卡住十几分钟。

**原理（新手版）**：第一次构建 Gradle 要下载自身、依赖包、SDK 组件甚至 NDK，全是几百 MB 级别的下载。卡住 ≠ 挂死，看下载进度在动就是在干活。

**怎么办**：确认镜像环境变量已设置（第二章）；等待。首次成功后，增量编译通常十几秒。

**预防**：新项目拉下来先单独跑一次 `flutter run` 把依赖下全，别赶着演示。

#### 事故五：flutter doctor 报 Android licenses not accepted

**现象**：`[!] Android toolchain`，提示 `Android licenses not accepted. To resolve this, run: flutter doctor --android-licenses`。

**怎么办**：跑 `flutter doctor --android-licenses`，一路 `y`。若命令报 sdkmanager 找不到，先按 4A.2 把「Android SDK Command-line Tools」装上再重试。

#### 事故六：改了代码没生效

**现象**：保存了文件，手机上界面没变。

**原理**：只在终端跑过一次 `flutter run` 且改动发生在它退出之后，没有热重载会话在监听；或改动涉及 `main()` 里的初始化，热重载覆盖不到。

**怎么办**：

1. 保持 `flutter run` 会话运行，按 `r`
2. 仍不生效按 `R` 热重启
3. 还不行按 `q` 退出后重新 `flutter run`

### 7.2 iOS 侧

#### 事故A：报 Signing for "Runner" requires a development team

**现象**：`flutter run` 报 codesign / development team 相关错误，构建中断。

**原理（新手版）**：项目还没绑定签名身份，相当于没带门禁卡就刷卡进门。

**怎么办**：按 5.6 节首次装机第 1 步绑定 Team（Xcode → `ios/Runner.xcworkspace` → Runner → Signing & Capabilities → Team 选你的 Apple ID）→ 重新 `flutter run`。

**预防**：新项目第一次跑 iOS 前就先绑好 Team（5.6 节）。

#### 事故B：真机打开 App 提示"不受信任的开发者"

**现象**：App 已装到手机，点开弹窗拒绝运行。

**原理（新手版）**：签名证书还没在手机上登记为可信，门禁卡没激活。

**怎么办**：按 5.6 节流程，手机上 `设置 → 通用 → VPN与设备管理` → 信任证书。

#### 事故C：CocoaPods not installed / pod 相关报错

**现象**：构建报 CocoaPods 未安装，或 pod install 类错误。

**原理（新手版）**：Flutter 3.44 起默认用 SPM 管理原生依赖，但项目里只要有一个插件还不支持 SPM，Flutter 就自动**回退**用 CocoaPods 编译——没装就报这个错（4B.2 节）。

**怎么办**：装 CocoaPods（4B.1 第 3 步）重跑。若想彻底摆脱 CocoaPods：确认所有插件都支持 SPM 后，按官方迁移指引移除 CocoaPods 集成。

**预防**：macOS 上先装 CocoaPods 兜底，再做 iOS 开发。

---

## 八、高频速查表

### 8.1 命令速查

| 命令 | 用途 |
|---|---|
| `flutter doctor` | 环境体检 |
| `flutter doctor -v` | 体检 + 详细路径信息（看当前生效 SDK） |
| `flutter doctor --android-licenses` | 接受 Android 许可证（A 线） |
| `sudo xcodebuild -license` | 接受 Xcode 许可证（B 线，macOS） |
| `flutter devices` | 列出已连接设备 |
| `flutter emulators` | 列出可用模拟器 |
| `flutter run -d <设备ID>` | 指定设备运行 |
| `flutter clean` | 清空构建缓存（编译玄学问题第一步） |
| `flutter upgrade` | 升级 Flutter SDK |
| `flutter channel` | 查看当前版本通道 |
| `flutter channel stable` | 切换到 stable 通道 |
| `flutter config --jdk-dir <路径>` | 手动指定 JDK（如 Android Studio 自带的 jbr） |
| `open -a Simulator` / `open -a DeviceHub` | 打开 iOS 模拟器（Xcode 26 前后名称不同） |

### 8.2 flutter run 会话按键

| 键 | 功能 | 适用场景 |
|---|---|---|
| `r` | 热重载（保留状态） | 日常改 UI、改逻辑 |
| `R` | 热重启（重置状态） | 改了初始化代码 |
| `q` | 退出并杀掉 App | 结束调试 |
| `d` | 断开但保留 App | 只想继续用手机上的 App |
| `h` | 列出全部按键 | 忘了的时候 |

### 8.3 环境变量一览

| 变量 | 值 | Windows 设在哪 | macOS 设在哪 |
|---|---|---|---|
| `PATH` | 追加 `<Flutter目录>\bin` 与 `Sdk\platform-tools` | 用户变量 | `~/.zshrc` |
| `PUB_HOSTED_URL` | `https://pub.flutter-io.cn` | 用户变量 | `~/.zshrc` |
| `FLUTTER_STORAGE_BASE_URL` | `https://storage.flutter-io.cn` | 用户变量 | `~/.zshrc` |

### 8.4 两平台差异对照

| 环节 | Android（A 线） | iOS（B 线） |
|---|---|---|
| 编译机要求 | Windows / macOS 都行 | 仅 macOS |
| IDE | Android Studio（或任意编辑器） | Xcode 必装 |
| 工具链体检行 | `Android toolchain` | `Xcode` |
| 原生依赖管理 | Gradle 自动处理 | SPM 默认，CocoaPods 兜底 |
| 装机门槛 | 开 USB 调试 | 代码签名 + 开发者模式 + 信任证书 |
| 真机连接凭证 | 「允许 USB 调试」弹窗 | 「信任此电脑」+ 证书信任 |
| 常见首次编译报错 | NDK 缺失（7.1 事故二） | development team（7.2 事故A） |

---

## 附录：实操入口地图（去哪里动手）

| 要做的事 | 位置 | 操作说明 |
|---|---|---|
| 设置永久环境变量（Win） | `Win` 搜索「编辑系统环境变量」→ 环境变量 → 用户变量新建 | 新建后重开终端才生效 |
| 设置永久环境变量（Mac） | 终端 `echo 'export ...' >> ~/.zshrc` 后 `source ~/.zshrc` | 见 2.4 节 |
| 下载 Flutter SDK | [docs.flutter.dev/install/archive](https://docs.flutter.dev/install/archive)（镜像替换 `storage.googleapis.com` → `storage.flutter-io.cn`） | 按芯片选 Windows / macOS 包 |
| 打开 SDK Manager | 欢迎界面 More Actions 下拉 → SDK Manager；或 Tools → SDK Manager | Platforms 查 API 36，Tools 查六件套 |
| 装 NDK 特定版本 | SDK Manager → SDK Tools → 勾选 Show Package Details → NDK (Side by side) 展开 | 勾选编译报错里写的精确版本号 |
| 装 iOS 工具链 | Mac 终端：`xcode-select` → `xcodebuild -license` → `-downloadPlatform iOS`；再装 CocoaPods | 见 4B.1 节 |
| Android 开发者选项 | 手机：设置 → 关于手机 → 连点版本号 7 次 | 各品牌入口略异 |
| Android USB 调试 | 手机：设置 → 系统 → 开发者选项 | 小米等需另开「USB 调试（安全设置）」 |
| iPhone 开发者模式 | 手机：设置 → 隐私与安全性 → 开发者模式 | 看不到先连 Mac 跑一次 `flutter run` |
| iPhone 证书信任 | 手机：设置 → 通用 → VPN与设备管理 | 「开发者 App」分组内信任 |
| Xcode 签名绑定 | Xcode → `ios/Runner.xcworkspace` → Signing & Capabilities → Team | 免费个人账户可调试 |
| OEM USB 驱动 | [developer.android.com/studio/run/oem-usb](https://developer.android.com/studio/run/oem-usb) | Windows 上手机不识别时装 |
| 许可证 | 终端 `flutter doctor --android-licenses`（A 线）/ `sudo xcodebuild -license`（B 线） | 一路 y / agree |

**排障"动手顺序"速查**（收藏）：

```
① flutter doctor -v   —— 先看体检报告，哪个 [X] 修哪个
② flutter devices     —— 设备没列出 → 查手机端开关/授权/数据线（7.1 事故一 / 5.5 节）
③ 编译报错            —— 读 FAILURE 段缺什么装什么（A 线 7.1 事故二~五 / B 线 7.2 事故A~C）
④ 玄学缓存问题        —— flutter clean 后重跑
⑤ 还不行              —— 官方 troubleshooting 页面按报错关键词搜索
```

---

## 官方与参考链接

- Flutter 安装总入口：https://docs.flutter.dev/install （以官方为准）
- Windows / macOS 手动安装：https://docs.flutter.dev/install/manual
- PATH 环境变量设置：https://docs.flutter.dev/install/add-to-path
- Android 开发环境配置（含 SDK Manager 六件套）：https://docs.flutter.dev/platform-integration/android/setup
- iOS 开发环境配置（Xcode/签名/开发者模式）：https://docs.flutter.dev/platform-integration/ios/setup
- Swift Package Manager（CocoaPods 关系与迁移）：https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers
- Flutter 升级与版本通道：https://docs.flutter.dev/install/upgrade
- 中国镜像官方说明：https://docs.flutter.dev/community/china （flutter.cn 中文文档：https://docs.flutter.cn ）
- 手机开发者选项官方说明：https://developer.android.com/studio/debug/dev-options
- OEM USB 驱动：https://developer.android.com/studio/run/oem-usb
- Apple 开发者模式官方说明：https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device
- Apple Developer 计划（付费升级入口）：https://developer.apple.com/programs/
- 环境排障：https://docs.flutter.dev/install/troubleshoot
