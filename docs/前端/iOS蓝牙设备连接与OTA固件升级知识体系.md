# iOS 蓝牙设备连接与 OTA 固件升级知识体系（新手友好版）

> 覆盖：经典蓝牙与 BLE 的区别 / 描述文件（A2DP、HFP）/ 字节与十六进制 / 字节序（大端、小端）/ iOS 开放给 App 的通道与框架选型 / 后台模式与状态恢复 / GATT 四层与 UUID / 特征值的格式与查看 / identifier 与重连 / 蓝牙（BLE）连接后的工程实践 / 断开与重连状态机 / 指数退避 / 多设备并发 / 与 CarPlay 共存 / OTA 固件升级全流程 / 与硬件配合的协议约定、吞吐量与拆帧 / Nordic DFU 库集成 / 升级后连不上的四层排查 / 最小可跑 DFU 升级 SOP / 排障与速查 / 兼容性清单
> 阅读方式：每个概念先讲"是什么（带比喻）"，再讲"为什么需要它"，最后讲"怎么用 / 怎么排查"。专业名词首次出现均做中英对照，并给一句大白话。
> 信息核验日期：2026-12-06（GATT 结构、特征值、identifier 相关条目）；2026-12-05（蓝牙体系、描述文件、框架选型、后台模式、字节序条目）；其余条目核验于 2026-12-01。动态信息（库版本、工具下载入口）以官方页面为准，文末附链接。文中标【待实测】【待核验】的是尚未取得权威来源确认的经验性结论，动手前请自行验证。
> 姊妹篇：广播、扫描、系统唤醒与后台状态恢复，见《iOS 数字车钥匙与蓝牙远程唤醒知识体系》。

---

## 目录

- [0. 先用一组比喻建立全局](#0-先用一组比喻建立全局)
- [一、背景：连接之后才是主战场](#一背景连接之后才是主战场)
- [二、断开与重连：用状态机管住意外](#二断开与重连用状态机管住意外)
- [三、OTA 固件升级是什么](#三ota-固件升级是什么)
- [四、与硬件配合：约定与时序](#四与硬件配合约定与时序)
- [五、现成方案：Nordic DFU 库](#五现成方案nordic-dfu-库)
- [六、实操：最小可跑 DFU 升级（SOP）](#六实操最小可跑-dfu-升级sop)
- [七、常见报错与排查](#七常见报错与排查)
- [八、高频速查表](#八高频速查表)
- [九、踩坑清单](#九踩坑清单)
- [十、兼容性清单](#十兼容性清单)
- [附录：实操入口地图](#附录实操入口地图)
- [官方与参考链接](#官方与参考链接)

---

## 0. 先用一组比喻建立全局

| 技术概念 | 英文 | 比喻 | 一句话职责 |
|---|---|---|---|
| 固件 | Firmware | 设备大脑里装的程序 | OTA 要更新的对象 |
| 空中升级 | OTA（Over-The-Air） | 给设备寄"系统更新包裹" | 不接线，无线更新固件 |
| 升级模式 | DFU（Device Firmware Update） | 设备的"装修模式" | 只收固件、不干业务的状态 |
| 引导程序 | Bootloader | 出厂预装的"BIOS" | 决定从哪个分区启动；独立于应用固件，应用刷失败不会动到它 |
| 设备会话 | Session | 一间客房一本登记簿 | 每台设备自己的状态机、计数和缓冲，多设备互不干扰 |
| 吞吐量 | Throughput | 一趟车能拉多少货 × 一天跑几趟 | 由单包大小和连接间隔共同决定 |
| 拆帧 | Framing | 按快递单上的长度切包裹 | 从字节流里切出完整的一帧帧 |
| 能力协商 | Capability Negotiation | 点菜前先问"今天有什么菜" | 连上先问对端支持什么，再决定发什么指令 |
| A/B 双分区 | A/B Partition | 新旧两套装修方案 | 新固件刷进 B 区，失败回退 A 区 |
| 数据包 / 帧 | Packet / Frame | 快递一件一件送 | 数据按小包收发、逐包确认 |
| 校验 | CRC（Cyclic Redundancy Check） | 收货前核对装箱单 | 验证数据在传输中有没有出错 |
| 确认 | ACK（Acknowledgement） | 签收回执 | 设备确认收到一包数据 |
| 单包上限 | MTU（Maximum Transmission Unit） | 一辆车一趟能装多少货 | 决定单个包最多带多少字节 |
| 断连重连 | Reconnection | 快递员跑单后重新接单 | 按策略恢复连接，而不是重头再来 |
| 指数退避 | Exponential Backoff | 失败后翻倍等一会儿再试 | 防止重连风暴拖垮电量和链路 |
| 连接状态机 | State Machine | 交通信号灯 | 让连接流程只走合法的几条路 |
| 服务缓存 | Service Cache | 快递员的旧地址本 | iOS 记着设备的服务表，固件变了要对账 |
| 服务与特征 | Service / Characteristic | 设备的"服务项目表"和每个项目下的"数据项" | BLE 数据读写的组织方式 |
| 初始化包 | Init Packet | 固件的"身份证" | 写明适配的型号、版本、签名与校验值 |
| 协议栈 | SoftDevice | Nordic 芯片出厂自带的蓝牙底座 | 芯片里负责蓝牙底层通信的固件 |
| 无按钮升级 | Buttonless DFU | 没有按键也能被 App 指挥进"装修模式" | 设备在应用运行时远程触发升级模式 |
| 连接间隔 | Connection Interval | 连上后双方多久聊一次天 | 间隔越大越省电，但数据来得越慢 |
| CarPlay 车载 | CarPlay | 蓝牙负责"接头认人"，Wi-Fi 或数据线负责"运货" | 把手机的音乐、导航、通话投到车机上 |
| 频段共存 | Coexistence | 一条路上汽车和自行车分时通行 | 2.4GHz 上 Wi-Fi 与蓝牙轮流用天线，互相拖慢 |
| 中心管理器 | CBCentralManager | 快递站站长 | 手机侧扫描、连接的总调度，被释放则连接全断 |
| 就绪状态 | Powered-On | 站长到岗开门 | 只有到这个状态才允许发扫描、连接命令 |
| 经典蓝牙 | BR/EDR（Basic Rate / Enhanced Data Rate） | 货运专线：运量大、车一直开着 | 耳机、车机这类音频设备的通道 |
| 低功耗蓝牙 | BLE（Bluetooth Low Energy） | 骑车送小件：每趟带得少，但随叫随到、省电 | 智能硬件和 App 之间的主通道，本文代码都基于它 |
| 描述文件 | Profile | 岗位职责说明书：规定一类设备之间怎么配合 | A2DP、HFP、SPP 各管一摊 |
| 双模设备 | Dual-mode Device | 一台设备装了两条线路 | 音频走经典蓝牙，数据走 BLE |
| 后台模式 | Background Mode（`bluetooth-central`） | 给 App 办的夜间通行证 | 没有它，锁屏后收不到蓝牙事件 |
| 状态恢复 | State Restoration | 保安代收快递，货到了再叫你 | App 被系统杀掉后，仍能被蓝牙事件重新拉起 |
| 字节 | Byte | 一个只能装 0–255 的小格子 | 8 个二进制位，写成两位十六进制；蓝牙收发数据的基本单位 |
| 十六进制 | Hexadecimal | 逢十六进一的记数法 | 用 0–9、A–F 写字节，`0x12` 就是一个字节 |
| 高字节 / 低字节 | Most / Least Significant Byte | 十进制里的千位 / 个位 | 多字节的数里权重大 / 小的那个字节 |
| 字节序 | Endianness | 排队上车：谁先发 | 大端高字节先发，小端低字节先发 |
| 特征值 | Characteristic Value | 房间里此刻装的东西 | 一个字节数组，每次读写都可能不同 |
| 识别码 | UUID（Universally Unique Identifier） | 门牌号 | 标识某个服务或特征，说明"这是哪个数据项" |
| 设备标识 | identifier | 系统发给每台外设的编号 | App 凭它在本机重连，不是 MAC 地址 |
| MAC 地址 | MAC Address | 设备的身份证号 | 设备的硬件地址；iOS 不开放给 App |

串起来就是一句话：**连上设备只是开始——数据按包确认、断开按状态机重连、固件靠 OTA 更新，三件事全靠"约定、校验、确认"三个词撑起来。**

---

## 一、背景：连接之后才是主战场

### 1.1 从扫描到能干活，中间有五步

以 OBD 诊断 App 为例：手机连接诊断盒子、读出故障码，完整链路是五步。

| 步骤 | App 侧动作 | 用到的 API |
|---|---|---|
| ① 扫描 | 按服务 UUID / 广播名过滤，发现设备 | `scanForPeripherals(withServices:)` |
| ② 连接 | 发起连接，等待回调 | `connect(_:options:)` |
| ③ 发现服务 | 列出设备提供的服务和特征 | `discoverServices` / `discoverCharacteristics` |
| ④ 订阅与读写 | 订阅 notify（设备有新数据时主动推给 App 的机制）、发诊断指令 | `setNotifyValue` / `writeValue` |
| ⑤ 业务交互 | 解析数据帧、更新界面、跑状态机 | 自研协议层 |

广播和唤醒链路的细节（判据、后台限制、系统状态恢复）不在本文展开，见姊妹篇。

### 1.2 一条总根源事实：断开后，一切失效

苹果官方文档对断开回调的描述里有一句容易被忽略的话：连接断开后，设备的所有服务、特征、描述符都会失效（invalidated）。翻译成大白话：**每次断连，快递员的地址本就作废了**。重连成功不代表一切照旧——服务要重新发现、通知要重新订阅，这决定了后面所有重连代码的写法。

### 1.3 蓝牙其实有两套：经典蓝牙与 BLE

**是什么**："蓝牙"这个名字底下装着两套互不兼容的无线电和协议。一套叫经典蓝牙 Classic Bluetooth，规范里写作 BR/EDR（Basic Rate / Enhanced Data Rate，基本速率/增强数据速率），从蓝牙 1.0 就有，带宽大、连接持续、耗电也大，天生适合传音频；另一套叫低功耗蓝牙 BLE（Bluetooth Low Energy），蓝牙 4.0 起加入，每次只发很小的数据包、发完就歇，省电但带宽低。拿送货打比方：经典蓝牙是货运专线，运量大、车一直开着；BLE 是骑车送小件，每趟带得少，但随叫随到、便宜。

**为什么需要**：两套互不兼容，意味着设备选哪一套，直接决定了 App 这边能做什么、要写多少代码。iPhone 两套都支持；第三方 App 能碰到哪一套，见 1.5。

| | 经典蓝牙 BR/EDR | BLE |
|---|---|---|
| 出现于 | 蓝牙 1.0 | 蓝牙 4.0 |
| 擅长 | 持续的数据流，主要是音频 | 小数据包、间歇发送 |
| 带宽与功耗 | 带宽高、耗电大 | 带宽低（估算见 4.4）、耗电小 |
| 数据怎么组织 | 按描述文件的规定走：A2DP、HFP、SPP（见 1.4） | 统一按 GATT：服务、特征（见 1.1 第 ③ 步） |
| 连接怎么建立 | 用户在"设置 → 蓝牙"里配对 | App 用 CoreBluetooth 扫描、连接 |
| 典型设备 | 耳机、音箱、车机、老式串口模块 | 手环、传感器、OBD 盒、各类智能硬件 |
| iOS 侧谁在管 | 系统接管 | App 自己写代码 |

**双模设备**（Dual-mode Device）同时装了两套：不少耳机、车机的音频走经典蓝牙，App 的配置和固件升级走 BLE。OBD 盒这类要和 App 交换数据的设备，绝大多数是 BLE 设备。

音频也有走低功耗蓝牙的方案：LE Audio（低功耗音频）是蓝牙 5.2 起的标准，使用 LC3 编码，不在本文范围。

### 1.4 描述文件 Profile：A2DP、HFP 是什么

**是什么**：描述文件 Profile（Apple 中文文档的译法，不少资料也叫"配置文件"）相当于"岗位职责说明书"——规定某一类设备之间怎么配合，比如"手机放音乐、耳机收"要遵守什么。经典蓝牙的功能几乎都以描述文件的形式定义。拿到硬件规格书，看到 A2DP、HFP 这些缩写，指的都是它。

| 描述文件 | 全称 | 管什么 | 特点 |
|---|---|---|---|
| **A2DP** | Advanced Audio Distribution Profile，高级音频分发描述文件 | 单向传输高品质立体声音乐（手机 → 耳机） | 带宽高、音质好；只有去路没有回程，不能用来通话 |
| **HFP** | Hands-Free Profile，免提描述文件 | 通话：双向传语音，附带接听、挂断、调音量等控制 | 带宽低（窄带 8 kHz、宽带 16 kHz 采样），音质明显不如 A2DP |
| **AVRCP** | Audio/Video Remote Control Profile，音视频遥控描述文件 | 用耳机按键控制手机：播放、暂停、切歌、显示曲目信息 | 几乎总是和 A2DP 搭配出现 |
| **SPP** | Serial Port Profile，串口描述文件 | 把蓝牙当成一根串口线收发字节，底层走 RFCOMM（Radio Frequency Communication，经典蓝牙上模拟串口的协议层） | 安卓设备的常见做法；iOS 不向第三方 App 开放（见 1.5） |
| **HID** | Human Interface Device，人机接口设备 | 键盘、游戏手柄 | 由系统接管 |
| **GATT** | Generic Attribute Profile，通用属性描述文件 | BLE 的数据组织方式：服务、特征 | 属于 BLE 这一套，也可以跑在经典链路上（见 1.5） |

**为什么需要**：打电话时耳机音质会突然变差，就是因为链路从 A2DP 切到了 HFP——通话需要麦克风这条回传通道，只有 HFP 提供。

**怎么用**：这一节的用处是读规格书时分清"哪些归系统管、哪些归我写"。A2DP、HFP、AVRCP 在 iPhone 上由系统实现，App 不写任何蓝牙代码；iPhone 支持的描述文件清单见文末的 Apple 支持页面，清单里没有 SPP。唯一沾边的情况是 App 自己要播音频：用 MediaPlayer 框架的 `MPNowPlayingInfoCenter`（把曲目信息提供给锁屏和耳机显示）和 `MPRemoteCommandCenter`（接收耳机按键），它们属于播放器逻辑，不属于蓝牙逻辑。

### 1.5 iOS 给 App 开了哪几扇门：框架选型

**是什么**：两套蓝牙、一堆描述文件，到了 iOS 上并不是想用哪个就写哪个。苹果把它们分成三类：系统自己管的、开放给所有 App 的、只给认证配件的。

| 设备的能力 | iOS 上谁来做 | 框架 / 入口 | 你要写什么 |
|---|---|---|---|
| BLE（GATT） | App | CoreBluetooth | 扫描、连接、发现服务、读写、订阅——本文的全部内容 |
| 经典蓝牙设备，固件带 GATT 服务 | App（iOS 13 起） | 同一个 CoreBluetooth | API 和 BLE 完全一样，连接入口不同，见下文 |
| 音频：A2DP、HFP、AVRCP | 系统 | 用户在"设置 → 蓝牙"里配对 | 不写蓝牙代码；App 播放音频时按普通音频 App 处理 |
| 串口：SPP / RFCOMM | 不开放 | 无 | 写不了；设备需要另加 BLE（见 7.16） |
| MFi 认证配件（iAP2 协议） | App | ExternalAccessory | 按配件厂商的协议文档收发数据；配件须加入 MFi 计划 |

**结论**：要做的是和设备交换数据——读故障码、发指令、OTA——写 CoreBluetooth 就够了，绝大多数情况下设备走的是 BLE。这条结论有三处边界要知道。

1. **经典蓝牙能碰到的只有一条窄路。** iOS 13 起 Core Bluetooth 支持"跑在经典链路上的 GATT"（GATT over BR/EDR）：设备固件把 GATT 服务表放在经典蓝牙这一侧，App 就能用和 BLE 一模一样的 `CBPeripheral` API 发现服务、读写特征。SPP 那种不经过 GATT 的串口仍然不开放。实际产品里走这条路的设备很少，规格书写着"经典蓝牙"时，先问硬件一句"固件有没有 GATT 服务"。
2. **A2DP、HFP 这类功能 App 写不了，也不用写。** 配对、连接、音频切换全由系统完成，App 没有让某台耳机连上或断开的接口。
3. **MFi 配件走另一套框架。** ExternalAccessory 用来和 MFi（Made for iPhone）认证配件通信，配件通过闪电接口或蓝牙连接。只使用 iOS 支持的标准描述文件、或只使用 BLE 的配件不属于 MFi 计划，普通 BLE 设备不需要认证。

**经典链路上的 GATT 怎么连**：经典设备的发现和配对由用户在"设置 → 蓝牙"里完成，App 不经手扫描，改用连接事件接上。

```swift
// 登记：系统连上的设备带着这个服务 UUID 时，通知我
central.registerForConnectionEvents(options: [.serviceUUIDs: [dfuServiceUUID]])

func centralManager(_ central: CBCentralManager,
                    connectionEventDidOccur event: CBConnectionEvent,
                    for peripheral: CBPeripheral) {
    if event == .peerConnected { central.connect(peripheral) }   // 之后和 BLE 完全一样
}
```

已经配过对的设备，App 在前台时也可以直接对它 `connect`。

**双模设备的一个便利**：iOS 13 起采用 CTKD（Cross-Transport Key Derivation，跨传输密钥派生——配对一次，两种链路共用密钥），支持它的双模设备在"设置 → 蓝牙"里只显示一个条目，App 看到的也是一个 `CBPeripheral`。`connect` 时传 `CBConnectPeripheralOptionEnableTransportBridgingKey: true`，系统会在 BLE 连上后顺带把这台设备的 A2DP、HFP、AVRCP 也连起来，做音箱类 App 时省很多事。

### 1.6 后台模式与状态恢复：锁屏之后还能不能收数据

**是什么**：后台模式 Background Mode 是向系统申请的"夜间通行证"。没申请的 App 一退到后台很快就被挂起（Suspended，冻结起来不执行代码），蓝牙事件统统收不到；申请了 `bluetooth-central`，系统会在蓝牙事件到来时把 App 叫醒。状态恢复 State Restoration 再往前走一步：App 已经被系统杀掉，只要蓝牙事件发生，系统还能把它重新拉起来。

**为什么需要**：车内场景手机几乎永远锁屏放在口袋里。2.10 第 3 点说的"一上车就断"，根因多半是没开后台模式；而 App 在后台待久了被系统回收，没有状态恢复的话扫描和连接全部丢失，回到前台才发现早就断线了。

**怎么做**：

1. **开后台模式**：Xcode → 左侧项目导航器点蓝色工程图标 → TARGETS 下选中 App → Signing & Capabilities → 左上角 + Capability → 搜索 Background Modes 并双击 → 勾选 **Uses Bluetooth LE accessories**。勾完后 `Info.plist` 里自动多出 `UIBackgroundModes` 数组，值为 `bluetooth-central`（想看原始键名，在 Info.plist 编辑器里右键任一键 → Show Raw Keys/Values）。同一面板里的 **Acts as a Bluetooth LE accessory**（`bluetooth-peripheral`）是 App 自己扮演外设时才用的，别两个都勾。
2. **它给了什么**：后台仍能发现、连接、读写设备；`CBCentralManagerDelegate` 和 `CBPeripheralDelegate` 的任何回调触发时，系统都会把 App 叫醒。
3. **它收走了什么**：后台扫描时允许重复广播的选项被忽略，同一台设备的多次广播合并成一次回调；所有正在扫描的 App 都在后台时，扫描间隔会被拉长，发现设备更慢。每次被叫醒只有约 10 秒处理事件，干完就停，不要借机做无关的活。
4. **配状态恢复**：① 给每个 `CBCentralManager` 生成一个固定的字符串标识，存进 `UserDefaults`；② 每次启动创建 `CBCentralManager` 时，通过 `CBCentralManagerOptionRestoreIdentifierKey` 把标识传进去；③ 实现 `centralManager(_:willRestoreState:)`，从回调参数的字典里取回断开前在线的设备和进行中的扫描；④ 回到前台后照常从 `discoverServices` 开始走 7.14 的四步链。

```swift
func makeCentralManager(delegate: CBCentralManagerDelegate) -> CBCentralManager {
    let key = "MyCentralManagerUID"
    let uid = UserDefaults.standard.string(forKey: key) ?? UUID().uuidString
    UserDefaults.standard.set(uid, forKey: key)     // 每次启动都传同一个标识
    return CBCentralManager(delegate: delegate, queue: nil,
                            options: [CBCentralManagerOptionRestoreIdentifierKey: uid])
}
```

标识必须自己持久化，不能指望启动参数：采用 `UISceneDelegate` 的 App 启动时 `launchOptions` 恒为 `nil`。状态恢复的完整流程（恢复时序、重新订阅、哪些状态不会被保留）见姊妹篇。

**两个补充**：

- 确实不需要后台常驻的 App，可以在 `connect` 时传 `CBConnectPeripheralOptionNotifyOnDisconnectionKey: true`：App 被挂起期间设备断开，系统会弹一条提示，用户点开 App 再处理。
- iOS 26 起，App 在进入后台前启动了 Live Activity（实时活动，显示在锁屏和灵动岛上的持续更新内容），并且已经创建过 `CBManager`，Core Bluetooth 在后台可以拥有和前台相同的权限，比如不指定服务 UUID 的扫描。升级中锁屏要不要依赖它，以官方文档和真机耗电表现为准。

### 1.7 设备、服务、特征、特征值：GATT 的四层

**是什么**：App 连上设备后读写的数据，在 GATT（Generic Attribute Profile，通用属性描述文件，BLE 统一的数据组织方式）里按四层组织。服务 Service 是功能，特征 Characteristic 是功能下的一个数据项，特征值 Characteristic Value 是这个数据项里装的内容。

| 层 | 属于什么维度 | 比喻 | 用什么标识 | 会不会变 |
|---|---|---|---|---|
| 设备 | 硬件 | 一栋楼 | MAC 地址（iOS 不开放给 App）和 `identifier`（见 2.11） | 固件不改，标识不变 |
| 服务 Service | 功能 | 楼里的一个部门 | UUID | 固件不改就不变 |
| 特征 Characteristic | 数据项 | 部门里的一个房间 | UUID，另带读、写、订阅几种属性 | 固件不改就不变 |
| 特征值 Value | 数据 | 房间里此刻装的东西 | 没有标识，它本身就是内容 | 每次读写都可能不同 |

**为什么需要**：分清层次，才知道哪个不变、哪个会变、用什么去找。服务和特征是固件定义的骨架；特征值是骨架上流动的数据。同一个 UUID 出现在两台设备上，各自的值互不相干，所以读写之前先明确是哪台设备的哪个特征。数据经常变时用订阅让设备主动推送，而不是反复读取（见 1.1 第 ④ 步）。

**UUID 是什么**：UUID 是给服务或特征起的名字，相当于门牌号；特征值是房间里的内容。以电池电量为例，特征的 UUID 是 `0x2A19`，读到的特征值 `0x5A` 表示 90%。UUID 常见两种长度：16 位的如 `0x2A19`，是蓝牙标准给通用数据项规定的编号；128 位的如 `8D53DC1D-1DB7-4CD3-868B-8A527460AA84`，写成 8-4-4-4-12 五段，厂商自定义的服务和特征用这种，避免和别人重名。

**怎么用**：代码里先用 UUID 找到特征，再从特征上读值，两步不能颠倒。完整代码见 1.8。

### 1.8 特征值：格式与查看方法

**是什么**：特征值没有固定格式，本质上是一个字节数组，ATT 规范规定最长 512 字节。里面装什么、怎么解释，由定义这个特征的规范决定。读到两个字节的 `12 34` 时，它有三种看法，App 拿到的永远是第一种，后两种要你按规范解析：

| 看法 | 结果 | 说明 |
|---|---|---|
| 原始字节（十六进制） | `12 34` | 最原始的形式，工具默认这样显示 |
| 当成数字 | `0x1234` = 4660 | 按大端解释；按小端则是 `0x3412` = 13330（见 4.7） |
| 当成文本 | 乱码 | 这两个字节不是可读字符 |

**格式由谁定**：看特征属于哪个服务。

- **蓝牙标准服务**：格式由蓝牙技术联盟的规范写死。数值类如电池电量（`0x2A19`），1 字节的 0–100；字符串类如设备名称（`0x2A00`），UTF-8 编码的文本；结构化类如心率测量（`0x2A37`），第 1 个字节是标志位，后面才是心率值。
- **厂商自定义服务**：格式由固件文档定义。多字节字段要问清字节序（见 4.7），多个字段的帧要问清每个字段的顺序和宽度（见 4.5）。接手设备时先向硬件同事要这份文档。

**怎么查看（方法一：nRF Connect，不写代码）**：

1. App Store 安装 nRF Connect，打开 iPhone 的蓝牙。
2. 底部进入 Scanner → 等列表出现设备 → 点设备名右侧的 CONNECT。
3. 切到 Services 标签，这里列出设备的服务表。
4. 点一个服务展开，下面是它的特征，名称是 UUID，旁边标着 READ、WRITE、NOTIFY 这类权限。
5. 点特征右侧的向下箭头读取一次，值显示在特征下方，同时写进 Log 标签，形如 `Value read: 12 34`。
6. 只能订阅的特征（标 NOTIFY、没有 READ）读会报 `Read Not Permitted`，改点订阅图标（几个向下的箭头），之后每次推送都记在 Log 里。

不同版本的按钮图标略有差别，读、写、订阅三个操作都在同一行。

**怎么查看（方法二：自己的 App）**：读取是异步的，分"发起读取"和"收到结果"两步，并且必须先走完 7.14 的发现流程。

```swift
// ① 发起读取：characteristic 是 didDiscoverCharacteristicsFor 回调里拿到的
peripheral.readValue(for: characteristic)

// ② 结果在回调里
func peripheral(_ peripheral: CBPeripheral,
                didUpdateValueFor characteristic: CBCharacteristic,
                error: Error?) {
    if let error = error { print("读取失败: \(error)"); return }
    let bytes = characteristic.value ?? Data()
    // 打印成两位一组的十六进制，例如 "12 34"
    let hex = bytes.map { String(format: "%02X", $0) }.joined(separator: " ")
    print("特征 \(characteristic.uuid): \(hex)")
}

// 不支持读取的特征改成订阅，推送同样走 didUpdateValueFor
peripheral.setNotifyValue(true, for: characteristic)
```

**常见卡点**：

- **Services 列表是空的**：链路通了但服务还没发现出来，等几秒或断开重连。
- **读取报 `readNotPermitted`**：特征不支持读取，看权限标注，改用订阅。
- **读出来是空的**：设备此刻还没填值，等它推送或稍后再读。

### 1.9 本文范围

动手之前先把 1.3–1.8 读一遍：确认设备走哪条通道、哪些功能归系统管、后台要不要开，以及数据是怎么组织和读取的。

本文只讲连接建立之后的工程实践：链路断了怎么办（第二章）、设备固件怎么升级（第三、四、五章）、怎么动手跑通一次（第六章）、出问题怎么排查（第七章）。示例语境是 OBD 诊断盒，机制对智能硬件、物联网设备通用。多台设备同时在线（2.9）、手机连着 CarPlay 时的影响（2.10）、协议怎么设计（4.4–4.7）、连接管理器的生命周期与时序这类疑难问题（7.8–7.15）、不同手机和不同固件之间的差异（第十章）也在本文范围。

---

## 二、断开与重连：用状态机管住意外

### 2.1 断开是常态，不是异常

设备会断电、车主会走远、手机系统会因为内存压力回收资源。诊断设备插在车上，车辆熄火休眠时蓝牙链路就会断。把断连当成 bug 修，代码里很快会长出一堆互相打架的布尔标志；当成常态设计，才是正确的起点。

### 2.2 分清两种断开：主动和意外

断开回调是 `centralManager(_:didDisconnectPeripheral:error:)`。`error` 参数的官方语义：

- **`error == nil`**：断开是 App 自己调 `cancelPeripheralConnection(_:)` 主动发起的，不需要重连。
- **`error != nil`**：意外断开（设备关机、超出范围、链路丢失），按重连策略处理。

这一行判断是整个重连逻辑的第一道岔路口。它有一个已知的风险点，见 2.8。

### 2.3 断开后要做的四件事

无论哪种断开，都要按顺序收尾：

1. **切状态**：状态机从 `connected` 切到 `reconnecting` 或 `disconnected`，UI 同步提示（比如顶部横幅"连接已断开"）。
2. **清现场**：停掉轮询任务、取消实时数据订阅、清空数据拼装缓冲区。残留的半包数据会让重连后的每一帧都校验失败。
3. **决定是否重连**：主动断开不重连；意外断开按 2.5 的退避策略重试。
4. **UI 回到安全态**：数据页显示"最后值 + 时间"，别让旧数据假装还在实时更新。

### 2.4 重连三招与"重新开始"

苹果的重连最佳实践给了三条路径，按成本从低到高：

1. `retrieveConnectedPeripherals(withServices:)`——设备可能还连在系统上，先查这个再连；
2. `retrievePeripherals(withIdentifiers:)`——用登记过的设备标识直接找，省去扫描；
3. 重新扫描广播。

重连成功之后，还有两件事必须做：**重新发现服务**（`discoverServices`）、**重新订阅通知**（`setNotifyValue`）。这正是 1.2 那条事实的直接推论——重连后不重新订阅，是"收不到数据却以为设备坏了"的第一大原因。

### 2.5 指数退避与最大次数

意外断开后立刻重连、失败了立刻再连，就是重连风暴：设备真掉线时 App 耗电刷屏，链路里塞满注定失败的重试。指数退避的思路是每次失败后把等待时间翻倍。

```swift
func centralManager(_ central: CBCentralManager,
                    didDisconnectPeripheral peripheral: CBPeripheral,
                    error: Error?) {
    tearDownSession(peripheral)                 // 无论哪种断开，先清现场（见 2.3）
    guard error != nil else {                   // 主动断开，不重连
        state = .disconnected
        return
    }
    state = .reconnecting                        // 状态机切换，UI 同步
    retryCount += 1
    guard retryCount <= maxRetry else {          // 次数用完，终止并上报
        state = .error
        return
    }
    let delay = min(Double(1 << (retryCount - 1)), 32)   // 1s、2s、4s、8s……封顶 32s
    DispatchQueue.main.asyncAfter(deadline: .now() + delay) {
        // iOS 会缓存 CBPeripheral 对象，直接 connect，不必重新扫描
        central.connect(peripheral)
    }
}
```

### 2.6 连接等待要自己计时

`connect` 发出后，等待时长由系统掌控：设备不在广播时，这个请求可能长时间挂着，不保证及时回调。虽然系统侧存在连接超时的错误码（见 8.1），但工程上不能赌它必然触发——**自己起一个计时器（比如 10 秒），超时后调 `cancelPeripheralConnection` 并转入失败态**，才是可控的做法。

### 2.7 连接状态机速查

| 状态 | 含义 | 允许迁移到 |
|---|---|---|
| `disconnected` | 待机，没有待处理的连接请求 | `connecting` |
| `connecting` | `connect` 已发出，等待回调 | `connected` / `disconnected`（超时或失败） |
| `connected` | 链路在、服务已发现、订阅已生效 | `reconnecting` / `disconnected` |
| `reconnecting` | 意外断开，退避重试中 | `connected` / `error` |
| `error` | 重试超限、权限异常等不可用态 | `disconnected`（用户手动重试） |

纪律：状态变化收敛到一个入口函数，非法迁移直接断言并打日志。散落在各处的 `isConnected` 布尔标志，是这类模块腐化的开端。

### 2.8 设备主动断开，error 可能也是 nil【待实测】

按 2.2 的官方语义，error 为 nil 就是 App 自己断的。但不少开发者反馈：设备端主动断开时（重启、进升级模式、自己挂断链路），回调里的 error 同样可能是 nil。这条没有权威来源确认，属于经验性结论。如果成立，只看 error 会把"设备重启"误判成"App 主动断开"，于是不重连——OTA 结束后设备重启正是这种情况，会直接卡住 4.2 的第 ⑥ 步。

稳妥做法是不依赖 error 的取值：App 自己记一个"是我主动断的"标记，调 `cancelPeripheralConnection` 前置 true，回调里看到标记才跳过重连，看完立刻复位。

每接入一款设备，建议让设备端主动断开一次、把回调里的 error 打印出来，结果记进项目的设备适配表（见第十章）。

### 2.9 多设备并发：按设备拆 session

**是什么**：一台手机同时连着多台设备，比如 OBD 盒、胎压传感器、车载终端各一台。Session（会话）是"一台设备一本登记簿"——这台设备的状态机、重试计数、拼帧缓冲、待发队列都放在它自己的对象里。

**为什么需要**：2.5 的示例只有一份 `state` 和 `retryCount`，两台设备同时在线时会互相覆盖——A 断开把状态改成 `reconnecting`，B 明明连着却被当成断线。并发问题的根源几乎都是"全局只有一份状态"。

**怎么做**：

1. 一个 App 只建一个 `CBCentralManager`，它的回调按 `peripheral.identifier` 分流到各自的 session；
2. 用 `[UUID: DeviceSession]` 字典管理所有在线设备；
3. 断连、重连、清现场这些逻辑全部写进 session 内部，回调里只做一件事：找到对应的 session 再转交。

```swift
final class DeviceSession {                 // 每台设备一份，互不干扰
    let peripheral: CBPeripheral
    var state: ConnectionState = .disconnected
    var retryCount = 0
    var frameBuffer: [UInt8] = []           // 拼帧缓冲（见 4.5）

    init(peripheral: CBPeripheral) { self.peripheral = peripheral }
}

// centralManager(_:didDisconnectPeripheral:error:) 回调里，第一件事是找 session
guard let session = sessions[peripheral.identifier] else { return }
session.handleDisconnect(error: error)      // 后面的逻辑全在 session 内部
```

**边界**：

- **连接数上限**：iPhone 同时连接的 BLE 外设数量有上限，超了会报 `connectionLimitReached`。官方没有公布具体数字，论坛里旧机型实测 6~7 台、新机型更多【待核验，以真机实测为准】。超过上限要在 App 层排队连接。
- **OTA 一次只做一台**：升级期间链路基本被占满，多台同时升级只会一起变慢、一起超时。
- **优先级**：车辆场景里和安全相关的连接优先，资源紧张时主动断开低优先级设备。
- **后台**：App 进后台后系统对扫描和连接的限制更严，多设备后台保活见姊妹篇。

### 2.10 手机连着 CarPlay 播放音乐，OBD 盒的连接会受影响吗

**是什么**：CarPlay 是把 iPhone 的音乐、导航、通话投到车机屏幕上的功能；OBD（On-Board Diagnostics，车载诊断系统）盒插在方向盘下方的诊断接口取电，用 BLE 和 App 通信。车主上车后的常态是两件事同时发生：手机连着 CarPlay 放音乐，App 同时连着 OBD 盒读数据。

**结论先说**：两条链路互相独立，CarPlay 不会把 App 的 BLE 连接挤掉，正常情况下 OBD 盒照常连、照常收数据。但"不断"不等于"不受影响"，要先分清 CarPlay 的形态，再看四个方面。

**CarPlay 用的是哪条线**（Apple WWDC17 的说法）：

| 形态 | 蓝牙的角色 | 音乐走哪条线 |
|---|---|---|
| 有线 CarPlay | 不参与传输 | USB 数据线 |
| 无线 CarPlay，车机热点 5GHz | 只负责发现、配对和回连，走 iAP2 协议（苹果配件与 iOS 之间的私有通信协议） | Wi-Fi |
| 无线 CarPlay，车机热点 2.4GHz | 同上，但会话建立后 iPhone 会通知车机断开与这台手机的蓝牙连接 | Wi-Fi |

音乐的数据流走数据线或 Wi-Fi，从不上蓝牙；OBD 盒走的是 BLE。顺带一提，iPhone 上的 OBD 盒只能是 BLE：iOS 不向第三方 App 开放经典蓝牙的串口协议 SPP（Serial Port Profile，安卓 OBD 盒常用的那种），只有 MFi（Made for iPhone）认证配件例外（各条通道的边界见 1.5）。所以 OBD 连接和车机与手机之间的经典蓝牙连接不是同一类链路，Apple 的 CoreBluetooth 文档里也没有"连接 CarPlay 会影响外设连接"的规定。

**要考虑的四个方面**：

1. **频段共存（Coexistence，一条路上汽车和自行车分时通行）**。BLE、经典蓝牙和 2.4GHz Wi-Fi 都挤在 2.4GHz ISM 频段（Industrial, Scientific, Medical，免许可的公共频段），手机里它们共用同一套天线和射频，靠分时轮流发言。无线 CarPlay 的热点如果是 2.4GHz，音乐就是一股持续的 Wi-Fi 数据流，BLE 的连接事件被挤到夹缝里，表现为延迟抖动变大、吞吐下降、重传变多。Apple 因此要求：车机热点跑在 5GHz 才允许在 CarPlay 会话期间连接额外的蓝牙协议；跑在 2.4GHz 时，会话期间要关掉蓝牙以免干扰。这条规定管的是车机和手机之间那条蓝牙链路，手机自身的 BLE 会不会因此降速，官方没有写【待实测】。5GHz 与 BLE 频段不重叠，干扰基本可以排除。车机频段用 Wi-Fi 分析类 App 看车机热点即可；后装的无线 CarPlay 盒子不少只支持 2.4GHz，是重点测试对象。
2. **连接数占用**。无线 CarPlay 的车机和手机之间有一条经典蓝牙配对关系，再加上 OBD 盒、耳机、胎压传感器，总数逼近 2.9 说的上限时会报 `connectionLimitReached`。经典蓝牙连接和 BLE 连接是否共用同一个上限，官方没有说明【待核验】，稳妥做法是按 2.9 在 App 层排队。
3. **后台与锁屏，最容易踩的一个**。连着 CarPlay 时手机多半锁屏放在口袋或包里，App 处于后台。已建立的 BLE 连接不会因为进后台而断开，但 App 要收 notify、要在断线后重连，前提是 `Info.plist` 里声明了 `bluetooth-central` 后台模式（配置步骤见 1.6）：声明了，系统会在特征值更新、连接建立或断开时把 App 叫醒；没声明，App 被挂起后既收不到数据也没法重连，看上去就是"一上车就断"。后台状态下扫描还会变慢，重复广播被合并、扫描间隔被拉长，重连时更容易表现为"扫不到设备"，这也是 2.4 让你先用 `retrieveConnectedPeripherals` 再扫描的原因。后台细节见姊妹篇。
4. **OTA 的时机**。App 在后台能跑的时间有限，几 MB 的固件在后台传输很容易被挂起而超时；再叠加第 1 点的频段争用，速度会进一步打折。OTA 一律在前台做，界面上提示用户停车后升级，行驶中不发起。

**测试矩阵**：每种形态都要在真车上跑一遍，结果记进第十章的设备适配表。

| 场景 | 怎么造 | 观察指标 |
|---|---|---|
| 有线 CarPlay + 音乐 | 数据线连车机，播放音乐 | 30 分钟内断连次数；notify 间隔是否稳定 |
| 无线 CarPlay（5GHz）+ 音乐 | 车机热点 5GHz | 同上；OTA 吞吐对比未连 CarPlay 时 |
| 无线 CarPlay（2.4GHz）+ 音乐 | 车机或后装盒子热点 2.4GHz | 重传次数、延迟抖动、OTA 吞吐 |
| 锁屏放口袋 | 连上后锁屏 30 分钟 | 后台是否持续收数；熄火再点火后能否自动重连 |
| 音乐中来电话 | CarPlay 通话中 | 通话期间 BLE 是否保持；挂断后是否需要重新订阅 |
| 行驶中发起 OTA | CarPlay 播放中点升级 | 只验证"是否被正确拦截"，不在行驶中真做 |

**工程上怎么做**：

- 声明 `bluetooth-central` 后台模式；重连按 2.4 的三招和 2.5 的退避来写，不要为 CarPlay 场景另写一套逻辑。
- 给每次断连打上环境标签：是否在后台、音频是否走车机。App 层没有直接查询"是否连着 CarPlay"的 API，可以通过 `AVAudioSession` 的输出线路变化通知（`routeChangeNotification`）间接推断【待核验】。
- 车机 Wi-Fi 频段写进适配表；2.4GHz 的车型把窗口确认参数调小（见 7.6），用更多回执换稳定性。

### 2.11 重连靠的是 identifier，不是特征值

**是什么**：`identifier` 是 iOS 给每台外设生成的编号，`CBPeripheral` 对象上的只读属性，类型是 UUID。系统在发现设备时就把它填好，App 不用也不能自己生成，直接读。

**为什么需要**：特征值会变，而且断开就失效（见 1.2）。重连要回答的是"这台设备是谁"，用的是另一套数据：

| 数据 | 谁保存 | 断开后还在吗 | 用途 |
|---|---|---|---|
| `identifier` | App 自己存，比如存进 `UserDefaults` | 在，只要存过 | 重连时的钥匙 |
| 设备档案（地址、配对信息等） | iOS 系统 | 在 | 系统据此找到设备本体 |
| 服务、特征、订阅 | iOS 缓存 | 对象失效，要重新发现 | 重连后重建（见 2.4） |
| 特征值 | 读的时候才有 | 不在 | 重连后重新读 |

**identifier 从哪里拿**：拿到 `CBPeripheral` 对象就能读。第一次连接时在扫描回调里把它存下来：

```swift
func centralManager(_ central: CBCentralManager,
                    didDiscover peripheral: CBPeripheral,
                    advertisementData: [String: Any], rssi RSSI: NSNumber) {
    // uuidString 把 UUID 转成可以存成字符串的形式
    UserDefaults.standard.set(peripheral.identifier.uuidString, forKey: "obdBox")
    sessions[peripheral.identifier] = DeviceSession(peripheral: peripheral)   // 持有对象（见 7.9）
}

// 重连时按存下的 identifier 取回对象，直接连接，不必重新扫描
let id = UUID(uuidString: UserDefaults.standard.string(forKey: "obdBox")!)!
if let p = central.retrievePeripherals(withIdentifiers: [id]).first {
    central.connect(p)        // 连上后照常走发现服务、订阅通知
}
```

拿到对象的三种方式：

| 方式 | 场景 | 入口 |
|---|---|---|
| 扫描发现的回调 | 第一次连接，设备在广播 | `didDiscover` 回调的参数 |
| 按 identifier 取回 | 重连，之前存过 | `retrievePeripherals(withIdentifiers:)` |
| 按服务取回 | 重连，设备可能还连在系统上 | `retrieveConnectedPeripherals(withServices:)` |

**三个边界**：

- **它不是 MAC 地址**。MAC 地址是设备的硬件地址，6 个字节，写成 `0C:53:B7:5E:5D:3F` 这种形式。iOS 不把外设的 MAC 开放给 App，用 `identifier` 代替，也从它推不出 MAC。
- **换一台手机就不一样**。同一台设备在同一台手机上，扫到两次得到的是同一个 `identifier`，可以用来给设备去重（见 2.9）；所以它只能用于本机重连。跨手机识别设备靠设备上报的序列号或广播里的厂商数据（见第十章）。
- **取回对象不等于连得上**。`retrievePeripherals` 只是把对象还给 App，设备没在广播时 `connect` 会一直等，要自己加超时计时器（见 2.6）。

---

## 三、OTA 固件升级是什么

### 3.1 是什么

OTA（Over-The-Air，空中升级）指不插数据线，通过无线链路把新固件传给设备，设备自己完成刷写。你的 iPhone 有"系统更新"按钮；诊断盒没有屏幕也没有应用商店，**App 就兼任它的"应用商店 + 快递员"**：从云端下载新固件，用 BLE 一包一包喂给设备，设备进入升级模式自己刷写重启。

### 3.2 为什么需要

硬件卖出去就收不回来了。诊断盒每年要支持新车型、新协议，只能靠 OTA 让用户手里的存量设备"永葆青春"。对厂商是修复成本最低的手段，对用户是"设备越用越新"的体验来源。

### 3.3 升级五步流程

| 步骤 | 谁负责 | 做什么 |
|---|---|---|
| ① 版本检查 | App | 读设备的版本号特征值，与云端最新版本比对，有新版提示用户 |
| ② 下载固件包 | App | 从后端下载固件文件（zip / bin），校验完整性（MD5——给文件算的"指纹"，两边指纹一致说明文件没坏） |
| ③ 分包传输 | App ↔ 设备 | 固件切成小包逐包发送，设备逐包 ACK，App 显示进度条 |
| ④ 刷写 | 设备 | 进入 bootloader 自刷固件，断连重启——硬件自主，App 只等待 |
| ⑤ 重启验证 | App | 重连后读新版本号比对，确认升级成功 |

### 3.4 帧与包：分包传输的基础

固件是几 MB 的文件，BLE 单次只能写很小的数据块。传输前要切包，切多大由 MTU 决定：BLE 规范里 ATT 层默认 MTU 是 23 字节，iOS 连接时会自动协商更大的值；**实际单包上限以 `peripheral.maximumWriteValueLength(for:)` 的返回为准**，别硬编码。

一帧升级数据通常长这样（具体以硬件协议文档为准）：

```
| 帧头 | 长度 | 序号 | 数据 …… | CRC |
```

- **序号**：设备用它确认"收到的是第几包"，是断点续传的依据；
- **CRC**：设备用它确认"这包没传坏"，传坏了回 NACK（Negative Acknowledgement，否认回执），App 重发同一包。

发送侧还有一个选择：`writeValue(_:for:type:)` 的 type 用 `.withResponse`（每包等回执，可靠但慢）还是 `.withoutResponse`（不等回执，快但要有序号和重传机制兜底）。OTA 传输量大的场景通常是"连续写多包 + 窗口式确认"。

---

## 四、与硬件配合：约定与时序

### 4.1 升级前，双方要约定什么

OTA 不是 App 单方面发数据，而是 App 和设备按一份事先约定好的剧本一问一答。硬件厂商会把这份剧本写成升级协议文档，拿到文档后先确认五件事都在：

| 约定项 | 内容 |
|---|---|
| 通道 | 用哪个服务 / 特征收发升级数据（通常是一个专用 DFU 服务） |
| 包结构 | 序号 + 长度 + 数据 + CRC 的帧格式 |
| 确认机制 | 逐包 ACK 还是攒一批窗口确认；NACK 表示这包错了要重发 |
| 头信息 | 开传前先报总包数、总大小、固件版本、MD5，设备预留存储 |
| 状态指令 | "进入升级模式"、"传输完成"、"重启刷写"这些指令的格式 |

### 4.2 七步对答时序

App 指挥节奏，设备只做应答；到了刷写阶段反过来，设备自主干活，App 只等待。

```
iOS App                    设备（固件）
   |                           |
   |-- ① 进入升级模式 --------->|
   |<-- 回 ready --------------|
   |-- ② 固件头信息 ----------->|   总包数 · 总大小 · MD5
   |<-- 回 OK，预留存储 --------|
   |-- ③ 数据包 #1 ----------->|
   |<-- ACK #1 ----------------|
   |      ……循环到 #N……        |   NACK / 超时则重发同一包
   |-- ④ 传输完成 ------------->|   设备做全量 CRC 校验
   |<-- 回校验通过 -------------|
   |-- ⑤ 重启刷写指令 --------->|
   |                           |   设备切 bootloader，自刷，断连重启
   |-- ⑥ 轮询重连 ------------->|
   |<-- 新版本号 --------------|   ⑦ 比对验证升级成功
```

对新手最重要的一句：**每包数据都要有"签收回执"（ACK）**。发送进度用"已 ACK 包数 / 总包数"计算——发出去不等于收到了。

### 4.3 iOS 侧的工程细节

- **状态机驱动**：`待机 → 校验版本 → 传输中 → 校验中 → 等待重启 → 重连验证 → 完成/失败`，每个阶段对应不同 UI，进度条文案跟着变。
- **每包超时重传**：ACK 等待一般 300ms–1s；超时重发同一包，连续失败 3 次就终止流程，别无限重试。
- **断点续传**：记住设备最后 ACK 的序号，断线重连后从下一包继续，不必从头传。
- **防呆**：传输中锁住页面操作，退出弹确认框。开传前过一遍检查清单：手机电量充足、蓝牙开启；**设备电量低于硬件协议规定的阈值就拒绝发起**（刷写中途掉电是最常见的升级失败诱因）；固件包 MD5 校验通过（失败先重新下载，仍失败查分发缓存是不是发了旧包）；确认设备存储空间足够——设备侧空间不足会以 DFU 层的 `remoteExtendedErrorInsufficientSpace` 上报（见 7.6）。
- **提速**：协商大 MTU、`.withoutResponse` 连续写多包（带序号）+ 窗口确认，而不是每包都等回执。

### 4.4 吞吐量估算与连接参数

**是什么**：连接间隔 Connection Interval 是连上之后手机和设备每隔多久碰一次头，每次碰头叫一个连接事件，能发几个包。吞吐量 Throughput 由两个数相乘得出：一次能装多少 × 一秒碰几次头。

**估算公式**（理想值，实际受重传和回执影响会更低）：

```
吞吐量 ≈ (MTU − 3) × 每个连接事件的包数 ÷ 连接间隔
```

减 3 是 ATT 头的开销。举例：MTU 协商到 185，单包有效 182 字节，连接间隔 30ms、每次碰头 4 个包，吞吐量约 182 × 4 ÷ 0.03 ≈ 24KB/s，500KB 的固件理想情况 20 多秒传完；用 `.withResponse` 每包等回执，时间明显拉长。拿到这个数就能判断"OTA 慢"是正常的链路上限，还是哪里出了问题。

**连接间隔不由 App 决定**：iOS 没有让 App 设置连接间隔的 API，间隔由设备固件向 iOS 发请求、双方协商。Apple 对固件请求的参数有明确要求，不满足就会被拒绝、维持原间隔：

- Interval Max × (Slave Latency + 1) ≤ 2 秒
- Interval Max × (Slave Latency + 1) × 3 < 连接监督超时（Connection Supervision Timeout，多久没收到对方消息算断线）
- Slave Latency ≤ 30
- 2 秒 ≤ 连接监督超时 ≤ 6 秒
- Interval Min ≥ 15ms 且是 15ms 的整数倍，Interval Max 比 Interval Min 大至少 15ms【待核验：此条来自 Apple 开发者论坛，未在前四条的官方文档里找到】

所以 OTA 慢如果是间隔拖的，要请硬件同事改固件里的连接参数请求，App 侧无能为力。想再提速，L2CAP 专用通道（`connectL2CAPChannel`）是另一条路，需要固件配合，本文不展开。

### 4.5 拆帧：粘包和半包

**是什么**：一次 notify 回调拿到的只是一段字节，不保证刚好是一帧。两帧粘在一起叫粘包，一帧被切成两段叫半包。拆帧 Framing 就是"按快递单上的长度切包裹"：帧头找起点 → 读长度字段 → 攒够一整帧 → CRC 校验 → 不对就丢掉重来。

```swift
var buffer: [UInt8] = []                    // 每台设备一份，放在 session 里（见 2.9）

func feed(_ chunk: Data) -> [Frame] {       // 每次 notify 调一次
    buffer.append(contentsOf: chunk)
    var frames: [Frame] = []
    while let (frame, used) = tryParse(buffer) {   // 解出一帧就切掉，接着解下一帧
        frames.append(frame)
        buffer.removeFirst(used)
    }
    return frames                           // 粘包：一次返回多帧；半包：这次返回空，等下一包
}

func tryParse(_ b: [UInt8]) -> (Frame, Int)? {
    guard let start = b.firstIndex(of: 0xAA) else { return (Frame.invalid, b.count) }  // 1 没有帧头，全丢
    guard b.count - start >= 5 else {       // 2 帧头之后的"头"还没收全
        return start == 0 ? nil : (Frame.invalid, start)   // 先清掉帧头前的垃圾，再等下一包
    }
    let length = Int(b[start + 4])          // 3 长度字段（示例：第 5 个字节），按你的协议文档改
    let total = 5 + length + 2              // 头 5 字节 + 数据 + CRC 2 字节
    guard b.count - start >= total else { return nil }     // 4 数据没攒够，等
    let body = Array(b[start..<(start + total)])
    guard crc16(Array(body.dropLast(2))) == Array(body.suffix(2)) else {
        return (Frame.invalid, start + 1)   // 5 校验失败：丢掉帧头后 1 字节，重新找下一个帧头
    }
    return (Frame(body), start + total)
}
```

`Frame` 是自定义结构体，`.invalid` 表示这一段丢弃、不计入业务。断连时记得把 buffer 清空，否则重连后第一帧一定校验失败（见 2.3）。

**字节序** Endianness 是另一个高频坑：长度、序号、CRC 这些占多个字节的字段，高字节在前（大端 Big-Endian）还是低字节在前（小端 Little-Endian），必须和固件文档逐字段对齐。两边字节序不一致时，表现为"长度永远大得离谱"或"CRC 永远不对"（原理、读写代码和定位方法见 4.7）。

### 4.6 协议版本与能力协商

**是什么**：App 更新得快、存量设备固件五花八门，App 发一条旧固件不认识的指令，设备要么不回、要么回错误码。能力协商 Capability Negotiation 是"点菜前先问今天有什么菜"：连上先问对端支持哪些功能、协议第几版，再决定发哪套指令。

**怎么做**：

1. 连接流程里固定加一步"读版本"：协议版本、固件版本各读一次，存进 session；
2. App 内按版本分支，新指令下发前先确认对端版本不低于要求；
3. 遇到不认识的版本，按最低能力集工作，不要猜。

**固件侧的配合约定**：新增字段只能追加在帧尾，已有字段的位置和长度不能动；这样旧 App 遇到新固件至少还能解出前面一段。

### 4.7 字节、十六进制与字节序：读对多字节的数

**是什么**：拆帧之后，帧里的每个字段都是若干个字节，要先把字节还原成数才能用。四个词要分清。

| 词 | 英文 | 比喻 | 一句话说明 |
|---|---|---|---|
| 字节 | Byte | 一个只能装 0–255 的小格子 | 8 个二进制位；蓝牙收发的 `Data` 就是一个接一个的字节 |
| 十六进制 | Hexadecimal | 逢十六进一的记数法 | 用 0–9、A–F 书写；一位十六进制对应 4 个二进制位，所以一个字节正好写成两位，范围 `00`–`FF` |
| 高字节 / 低字节 | Most / Least Significant Byte（MSB / LSB） | 十进制里的千位 / 个位 | 多字节的数里权重最大 / 最小的那个字节 |
| 字节序 | Endianness | 排队上车：谁先发 | 大端 Big-Endian 高字节先发，小端 Little-Endian 低字节先发 |

三处容易读错的地方：

- `0x12` 是两位十六进制，也就是一个字节，值是 1×16 + 2 = 18，不是十二。前缀 `0x` 只是"这是十六进制"的标记。
- 一个数占几个字节由数值大小决定：一个字节最多表示 255，更大的数就要多个字节。`0x12345678` 是 8 位十六进制，两位一组切成 4 个字节：`12 | 34 | 56 | 78`。字节序只对两个及以上字节的数才有意义。
- "位序"和"字节序"不是一回事。位序 Bit Order 是一个字节内部 8 个位的先后，由蓝牙硬件处理，App 接触不到；字节序是字节和字节之间的先后，才是 App 要处理的。

**为什么需要**：蓝牙只能一个字节一个字节地发，一个占两个字节的数没有天然的先后顺序，发送方和接收方必须约定。约定不一致时，`0x1234` 会被读成 `0x3412`。

| 发送方怎么发 | 第 1 个到达 | 第 2 个到达 | 接收方按小端读（先到的是低字节） |
|---|---|---|---|
| 大端：高字节先发 | 12 | 34 | `0x3412`，读反了 |
| 小端：低字节先发 | 34 | 12 | `0x1234`，正确 |

读反的结果有固定的样子：两位两位对调，数字都还在。看到这种数，直接去查两端的字节序约定，不用怀疑链路丢包。

**怎么读、怎么写**：按固件文档里该字段的顺序逐字节显式拼接，不依赖任何默认值。

```swift
let data: Data = [0x12, 0x34]                          // 按到达顺序排列的两个字节

let big = UInt16(data[0]) << 8 | UInt16(data[1])      // 先到的是高字节 → 0x1234
let little = UInt16(data[0]) | UInt16(data[1]) << 8   // 先到的是低字节 → 0x3412

var out = Data()
out.append(UInt8(value >> 8))                         // 按大端写：高字节在前
out.append(UInt8(value & 0xFF))
```

**排查三步**：

1. **看原始字节**：nRF Connect 连上设备，读一次特征值，界面显示的就是按到达顺序排列的字节。记下前两个，和固件文档里该字段的顺序对照。
2. **用 `0x0001` 当测试值**：大端发是 `00 01`，小端发是 `01 00`，顺序一眼可见。不要用 `0x1111` 这种两个字节相同的值，读反了也看不出来。
3. **核对两端的约定**：固件文档写的是什么顺序，App 解析代码按什么顺序。逐字段核对，不要假设整份协议是统一的。

**三个提醒**：

- **iPhone 是小端**。用 `withUnsafeBytes(of:)` 这类直接拷贝内存的办法发多字节的数，发出去的是 iPhone 的内存字节，也就是小端；对方按大端读就反了。发送时按协议顺序逐字节写。
- **原始字节和预期相反，不一定是 bug**。工具按到达顺序原样显示，小端的 `0x1234` 显示成 `34 12` 是正常的。判断标准只有一个：读的一方拼出来的数值对不对。
- **字段的字节数由协议文档规定**，和 BLE 单包上限（MTU，见 3.4）是两回事：MTU 限制一趟能装多少字节，字段宽度规定一个数占多少字节。字段是 2 字节，值再小也要发满 2 字节，不足补 0。

**蓝牙规范里的默认值**：GATT 规范规定，除特征值以外的多字节字段都按小端传输；特征值默认也是小端，除非定义该特征的规范另有规定。厂商自定义的协议不一定遵守这个默认，仍以固件文档为准。

---

## 五、现成方案：Nordic DFU 库

### 5.1 什么时候用它

如果设备用的是 Nordic 芯片方案（nRF51 / nRF52 系列，带 SoftDevice 和 DFU Bootloader），不必手写第四章的整套协议，直接用官方库 NordicDFU。注意边界：**它是为 nRF5 SDK 设备设计的，不支持 nRF Connect SDK（NCS）/ MCUboot 方案**——那类设备要用 nRF Connect Device Manager 库。接手项目时先问清设备用哪套 SDK，再选库。

怎么分辨是哪套方案：用 nRF Connect 看服务表（方法见 1.8）。里面出现名为 **SMP Service** 的服务（UUID `8D53DC1D-1DB7-4CD3-868B-8A527460AA84`，下面只有一个特征），说明设备是 MCUboot 方案，升级就走这个服务。SMP 是 Simple Management Protocol（简单管理协议），App 发请求用不带回执的写入，设备的响应通过通知返回。蓝牙规范里 SMP 另有一个意思，Security Manager Protocol（安全管理协议），负责配对和加密，它不是 GATT 服务，不会出现在服务表里。

### 5.2 两个官方要求，提前知道少踩坑

- **设备必须实现 Service Changed 特征**（Generic Attribute 服务里，带 Indicate 属性）。没有它，iOS 会认为这台设备的服务永远不会变，切换到升级模式后不刷新服务缓存，升级后经常"连上了却找不到特征"。接硬件时先核对固件有没有配这个。
- **升级模式的广播会变样**：部分 Secure DFU 方案里，bootloader 会用"MAC 地址 +1"对外广播，手机看到的是一台"新设备"。所以扫描过滤要放宽，别死守原设备名。

### 5.3 集成与最小代码

三步集成：Podfile 写 `pod 'NordicDFU'` → 执行 `pod install` → 代码里 `import NordicDFU`。库也支持 SPM 和 Carthage。

```swift
import NordicDFU
import CoreBluetooth

final class OtaManager: NSObject, DFUServiceDelegate, DFUProgressDelegate, DFULoggerDelegate {
    private var controller: DFUServiceController?

    /// target 是已连接的 CBPeripheral，zipURL 是固件包的本地路径
    func startUpgrade(peripheral: CBPeripheral, zipURL: URL) throws {
        let firmware = try DFUFirmware(urlToZipFile: zipURL)
        let initiator = DFUServiceInitiator()
        initiator.logger = self             // 日志：联调时与硬件对账
        initiator.delegate = self           // 状态与错误
        initiator.progressDelegate = self   // 进度
        controller = initiator.with(firmware: firmware).start(target: peripheral)
    }

    func dfuStateDidChange(to state: DFUState) {
        // 完整流转见 7.6；每次跳变都打日志，联调时按时间戳和设备日志对账
    }

    func dfuError(_ error: DFUError, didOccurWithMessage message: String?) {
        // 转入失败态并上报；对照 7.6 的 DFUError 速查表
    }

    // 进度回调：percent 是 0~100 的百分比，直接绑进度条
    func dfuProgressDidChange(for currentPart: Int, outOf totalParts: Int,
                              bytesSent: Int, bytesDelivered: Int,
                              totalBytesToDeliver: Int, timestamp: Date) {}

    func logWith(_ level: LogLevel, message: String) { print("[DFU] \(message)") }
}
```

`DFUServiceController` 还提供暂停、恢复、中止三个操作。进度回调的参数列表以所装库版本的文档为准【待核验】。库默认用窗口确认（每 12 包回执一次），这正是 4.3 说的提速机制，参数可通过 `packetReceiptNotificationParameter` 调整。

---

## 六、实操：最小可跑 DFU 升级（SOP）

> 这一节是执行线，前面章节是知识点。照着做，可以跑通"手机给 Nordic 设备无线升级固件"。

### 6.0 全景步骤总览

```
第 0 步 前置准备（Mac / 真机 / Nordic 开发板 / 固件 zip 包）
  → 第 1 步 不写代码，用 nRF Connect 手动升级一遍
  → 第 2 步 集成 NordicDFU
  → 第 3 步 写最小 DFU 代码
  → 第 4 步 边界场景测试
  → 第 5 步 重启验证与验收
```

### 6.1 第 0 步：前置准备

| 准备项 | 要求 | 说明 |
|---|---|---|
| Mac | 能装当前 Xcode | Xcode 从 App Store 装 |
| iPhone | 真机，支持 BLE | 验收一律用真机。Xcode 15 起模拟器可以在两台模拟器之间跑 CoreBluetooth，但这条未在官方文档核实【待核验】，且模拟器复现不了信号干扰、机型差异等真实链路问题 |
| BLE 设备 | Nordic 开发板（nRF52 DK 等）或量产设备 | 固件须带 DFU Bootloader，见 5.1 |
| 固件包 | 硬件同事提供的 `.zip` DFU 包 | 内含新固件 + init packet 校验信息 |
| 工具 | nRF Connect（App Store） | Nordic 官方 App，自带 DFU 与日志 |
| 工程配置 | Info.plist 声明蓝牙权限 | 加 `NSBluetoothAlwaysUsageDescription` 写真实用途，否则一调蓝牙 API 直接崩（文末附官方链接） |
| 测试条件 | 无硬件条件时先向硬件同事要 | 开发板烧录 DFU Bootloader 由硬件侧完成，参考 Nordic 官方文档站（文末链接） |

### 6.2 第 1 步：不写代码，先手动升级一遍

先证明设备端没问题，再写 App 代码。先把固件 zip 传到手机（AirDrop 或"文件"App 都行）。打开 nRF Connect → **Scanner** 找到设备并连接 → 进入已连接界面 → 点顶部工具栏的 **DFU** 图标 → 选择固件 zip → **Upload** → 等待进度走完、设备重启。

这一步通过了，说明设备的 bootloader、固件包、升级服务都是好的；失败了先找硬件同事，别急着怀疑自己的代码。

### 6.3 第 2 步：集成 NordicDFU

Podfile 里加一行 `pod 'NordicDFU'` → 终端执行 `pod install` → 之后代码用 `import NordicDFU` 引入。见 5.3。

### 6.4 第 3 步：写最小 DFU 代码

如果工程里还没有"扫描并连接"这一段，先按 1.1 的五步链路把它补齐——本文档聚焦连接之后的升级环节。把 5.3 的 `OtaManager` 贴进工程，在设备连接成功后调用 `startUpgrade`。日志回调（`DFULoggerDelegate`）务必接上——联调时 App 日志和设备日志对时间戳，是定位丢包最有效的手段。

### 6.5 第 4 步：边界场景测试

每个场景都要造出来跑一遍：

| 场景 | 怎么造 | 预期 |
|---|---|---|
| 传输中断蓝牙 | 手机设置里关蓝牙再开 | 库进入错误态，App 可重试 |
| 设备中途断电 | 传输到 50% 拔掉设备 | App 报断连；设备重启后停在应用模式，可重新升级 |
| 升级中杀 App | 传输中上划强杀 | 设备留在 bootloader 等待一段时间，超时后回到旧应用（时限取决于 bootloader 配置【待核验】）；重开 App 扫 DFU 广播恢复 |
| 升级中来电 | 打电话打断 | App 保持失败态，不展示错误的新版本 |

### 6.6 第 5 步：重启验证与验收

设备重启后重连，读版本号特征值，与升级目标版本比对。**验收标准不是"进度条走完"，而是"新版本号读出来了 + 业务指令正常"**。把这条用例放进回归组，固件每次改版全量跑一遍。

---

## 七、常见报错与排查

> 共同规律：连接类问题看回调链，传输类问题看确认回执，升级类问题看广播名和版本号，启动类问题看 state 和对象引用。

### 7.1 connect 发出去，一直没回调

**现象**：`connect` 调了，`didConnect` / `didFail` 都迟迟不来，界面停在"连接中"。

**原理（新手版）**：连接请求由系统代管，设备不在广播时请求会长时间挂着；系统侧虽有连接超时错误码，但不能赌它必然触发。

**怎么办**：
1. 发起连接的同时自己起计时器（10 秒左右）。
2. 超时后调 `cancelPeripheralConnection(_:)`，转入失败态并允许重试。
3. 看设备是不是连在别的手机上：多数外设固件同一时刻只接一个连接，被占用时通常停止可连接广播，在 App 这边表现为请求一直挂着。断开另一台手机再试，或换台手机交叉测试。

**预防**：把"连接超时计时器"做进连接管理器，所有连接都走它。

### 7.2 写数据丢包或失败

**现象**：诊断指令时灵时不灵；批量写入时设备收到的数据缺斤少两。

**原理（新手版）**：单包超过了设备实际支持的大小（MTU 协商结果比预期小），或 `.withoutResponse` 写太快，设备的接收缓冲跟不上。

**怎么办**：
1. 写之前用 `maximumWriteValueLength(for:)` 确认单包上限，按它切包。
2. `.withoutResponse` 模式下加序号，配合 `peripheralIsReady(toSendWriteWithoutResponse:)` 回调节流发送。
3. 还失败就把 type 换成 `.withResponse` 验证，再逐步提速。

**预防**：把切包逻辑收进一个传输模块，别在业务代码里到处拼字节。

### 7.3 订阅了 notify，却收不到数据

**现象**：连接正常，写指令有反应，但实时数据一条都收不到。

**原理（新手版）**：要么订阅本身没成功就发了指令，要么这是重连之后——断开后所有订阅失效（见 1.2），重连不重新订阅自然没数据。

**怎么办**：
1. 确认 `peripheral(_:didUpdateNotificationStateFor:error:)` 回调无错误后，再发业务指令。
2. 重连流程里固定包含：`discoverServices` → `discoverCharacteristics` → `setNotifyValue`，一步不省。
3. 检查特征是否真的支持 notify 属性。

**预防**：把"发现服务 + 订阅"封装成一个 `setupSession` 流程，首次连接和重连都调它。

### 7.4 升级后连不上（重点）

**现象**：OTA 进度走完、设备重启，之后 App 扫不到设备，或连上了找不到服务。

**原理（新手版）**：升级改变了设备的"运行形态"——它可能停在 bootloader 升级模式，广播名变成 DFU 前缀甚至换了地址（MAC +1）；也可能设备固件的服务表变了，而 iOS 还拿着旧的服务缓存对不上账。

**怎么办**：
1. **先交叉验证，分清是谁的问题**：用 nRF Connect 或 LightBlue 直接扫设备。第三方工具能看到设备 → 查 App 代码；看不到 → 查设备与固件。
2. **按四层排查**（见 8.3 的表）：广播层查广播名是否变了，放宽过滤条件，试试搜 DFU 前缀；连接层确认有超时兜底；服务层把 `didDiscoverServices` 打印的服务表与新固件协议文档逐条对照；数据层读版本号判断固件状态。
3. **确认固件包与设备匹配**：bootloader 拒刷最常见的原因是"包不对"。init packet 里的 device type、device revision、application version 和兼容 SoftDevice 版本必须与目标设备硬件一一对应（SDK 7+ 强制要求）；给 A 型号设备刷了 B 型号的包、或刷了被版本回退保护拦截的旧包，设备都会在校验阶段拒绝。把包的参数与设备型号逐项核对，拒刷错误对照 7.6 的速查表（remoteExtendedError 系列）。
4. **核对 Service Changed 特征**：设备没实现它（见 5.2）时，配对过的设备升级后 iOS 不会自动刷新服务缓存，表现为"连上了、服务是旧的"。让硬件同事在固件里补上，或引导用户删除配对后重连。
5. **走恢复流程**：设备停在 bootloader 时，App 扫描 DFU 广播、重新走一遍 DFU 把可用固件刷回去。产品上要留这个入口，并配"设备正在恢复模式"的明确提示。
6. **疑难杂症抓底层**：用 PacketLogger（Apple 官方蓝牙抓包工具，随 Additional Tools for Xcode 分发）看 HCI 层的连接失败原因码——很多 App 层看不到的错误在底层一目了然。

**预防**：升级前后都读版本号留档；升级日志全量记录并支持线上上报；扫描过滤同时匹配"应用模式名"和"升级模式名"；固件包按设备型号归档，包名带型号与版本标识。

### 7.5 升级中断，会不会把设备刷成砖

**现象**：传输到一半断电、断蓝牙，担心设备废了。

**原理（新手版）**：好的升级机制本身防砖——bootloader 是独立在应用固件之外的一层，应用刷坏了它还在，由它决定下次从哪个分区启动；很多方案还有 A/B 双分区，新固件刷进 B 区，校验通过才切换启动，失败仍从 A 区启动旧版本。bootloader 自己也可以升级：Nordic 官方文档写明 Secure DFU Bootloader 接受包含新 bootloader 的固件包，只是升级它的风险比升级应用高，要更谨慎。

**怎么办**：设备真停在 bootloader（表现为只广播 DFU 名）时，用 7.4 的恢复流程重新刷固件即可，这不算砖。

**预防**：选型时把"bootloader 独立 + 失败回退"列为硬件方案的硬性要求；无按钮设备确认固件带 buttonless DFU 服务（SDK 13/14 起正式支持；SDK 12 的实验版本默认关闭且不安全，别用）。

### 7.6 升级中途失败：按 DFU 状态机定位（重点）

**现象**：进度条卡在某个百分比不动，或中途报错退出，不知道从哪查起。

**原理（新手版）**：DFU 库自己就是一台状态机，失败时先看"停在哪一态"，每个状态对应一类凶手。NordicDFU 的完整状态流转是 `.connecting → .connected → .starting → .enablingDfuMode → .uploading → .disconnecting → .completed`，每次跳变都会进 `dfuStateDidChange(to:)` 回调（见 5.3）。官方文档特别注明：`.validating`（设备校验固件）只在 Legacy DFU 出现，Secure DFU 的校验由 bootloader 在收尾时完成。

**怎么办**（按卡住的态对号入座）：

| 卡在哪一态 | 这一步在干什么 | 最可能的凶手 | 手段 |
|---|---|---|---|
| `.connecting` | 连接 DFU 目标 | 广播过滤没匹配升级模式名；设备被占用 | 见 8.3 广播层、连接层 |
| `.starting` | 初始化 DFU 操作：发现服务、读版本、订阅控制点 | 设备没实现 DFU 服务；服务缓存是旧的（缺 Service Changed，见 5.2） | 打印服务表对照；删配对重连；确认固件带 DFU Bootloader |
| `.enablingDfuMode` | 切入 bootloader 升级模式 | buttonless 前置条件不满足（未配对、固件没实现）；设备拒切 | 核对 7.5 的 buttonless 要求；抓设备侧 RTT 日志对账 |
| `.uploading` | 逐包上传固件 | 链路差丢包、重传循环；窗口确认参数过大 | 靠近设备；调小 `packetReceiptNotificationParameter`（默认 12） |
| `.validating`（仅 Legacy DFU） | 设备校验固件 | 包 CRC 不对；init packet 与设备不匹配（见 7.4 第 3 条） | 核对包的型号与版本；重新下载 |

**进度卡在固定百分比不动**：多半是确认回执丢了——App 等不到窗口确认，或固件把连接间隔设得过大。先靠近设备排除链路问题，再让硬件核对连接间隔参数，最后调小窗口确认包数。

**DFU 层常见错误速查**（NordicDFU 的 `DFUError`，经 `dfuError(_:didOccurWithMessage:)` 回调上报；注意与 8.1 的系统层 CBError 是两套，别混）：

| 错误码 | 官方含义 | 常见场景 |
|---|---|---|
| `bluetoothDisabled` | 蓝牙适配器未开启 | 手机蓝牙被关了 |
| `failedToConnect` / `deviceDisconnected` | 连不上 DFU 目标 / 目标意外断开 | 传输中途走出范围、设备掉电 |
| `deviceNotSupported` | 设备不支持 Legacy / Secure DFU 或 Buttonless 服务 | 固件没带 DFU Bootloader，或选错了库（见 5.1） |
| `readingVersionFailed` | 读 DFU 版本特征失败 | DFU 服务结构异常 |
| `enablingControlPointFailed` | 订阅控制点通知失败 | 服务缓存旧或特征权限不符 |
| `remoteButtonlessDFUNotBonded` | Buttonless 服务要求设备已配对 | 未配对就发起无按钮升级 |
| `remoteButtonlessDFUOperationFailed` | 跳转 bootloader 失败 | 设备拒绝切升级模式，查固件配置 |
| `bytesLost` | 已发送字节数与确认回执不一致 | 传输丢包，链路质量问题 |
| `crcError` | 设备回报 CRC 不匹配，重试 3 次仍失败 | 干扰严重，靠近设备再试 |
| `initPacketRequired` / `extendedInitPacketRequired` | 缺少 init packet | 固件包不完整（SDK 7+ 必需） |
| `remoteExtendedErrorHwVersionFailure` | 硬件版本与升级要求不匹配 | **包刷错型号了** |
| `remoteExtendedErrorFwVersionFailure` | 固件版本过低 | 回退保护生效，旧版本包被拒 |
| `remoteExtendedErrorSdVersionFailure` | 兼容的 SoftDevice 列表不含当前设备 | 包与设备底层软件不兼容 |
| `remoteExtendedErrorInsufficientSpace` | 设备空间不足 | 固件超过设备为升级预留的分包空间 |
| `remoteExtendedErrorVerificationFailed` | 收到的固件哈希与 init packet 不符 | 传输损坏或包被改过，重新下载 |
| `fileInvalid` | 固件文件不受支持 | 拿错文件或格式用错入口 |

"拒刷"类错误的最终原因只有设备侧知道。让硬件同事用 J-Link RTT（Real Time Transfer，SEGGER 调试器往电脑实时输出设备日志的通道，见 8.4）抓 bootloader 日志，与 App 日志按时间戳对账：App 记"发了哪包、停在哪个态"，设备记"收到哪包、拒在哪一步"，两边一对，丢包和拒刷立刻现形。

**预防**：升级失败上报必须带上"DFU 状态 + DFUError + 卡住时的进度"，只报一句"升级失败"没法排查；升级前的电量、存储、包完整性检查按 4.3 的清单执行。

### 7.7 一上车（连上 CarPlay）OBD 盒就断

**现象**：App 在车下连得好好的，手机一连上 CarPlay 放音乐，要么很快断连，要么不报错但数据不再更新；手机锁屏后尤其明显。

**原理（新手版）**：更常见的原因不是 CarPlay 抢了蓝牙，而是手机锁屏进了口袋、App 退到后台被挂起（见 2.10 第 3 点）。另一类是车机无线 CarPlay 的热点跑在 2.4GHz，和 BLE 抢同一个频段，链路质量变差直到超时断开（见 2.10 第 1 点）。两者在日志里长得不一样：前者 App 根本没收到断连回调，因为被挂起了；后者回调里带着超时或链路错误。

**怎么办**：
1. 查 `Info.plist` 有没有 `bluetooth-central`。没有就加上（配置步骤见 1.6），多数情况到这一步就解决了。
2. 有后台模式仍然断，把手机放在车机上别锁屏再试：不锁屏正常，继续查后台（见姊妹篇）；不锁屏也断，转向查频段，看车机热点是不是 2.4GHz。
3. 用 PacketLogger（见 8.4）抓一段 HCI 日志，看断开是谁发起的、原因码是什么，和 2.8 的"设备主动断开 error 为 nil"区分开。
4. 确认没有同时连太多设备触发 `connectionLimitReached`（见 2.9）。

**预防**：把 2.10 的测试矩阵纳入车型适配流程；`bluetooth-central` 后台模式作为工程配置检查项，和蓝牙权限声明一起核对。

### 7.8 蓝牙还没就绪就发命令：控制台报 API MISUSE

**现象**：App 一启动就调 `scanForPeripherals` 或 `connect`，设备永远扫不到；Xcode 控制台打出 `API MISUSE: can only accept this command while in the powered-on state`。

**原理（新手版）**：`CBCentralManager`（中心管理器，手机这边负责扫描和连接的总调度）创建出来的那一刻还没"上班"，它要先去问系统蓝牙的状态，结果通过 `centralManagerDidUpdateState(_:)` 回调告知。只有 `state == .poweredOn` 才能发命令，之前的调用一律被丢弃——没有报错弹窗，只有控制台一行警告，所以很容易漏看。

**怎么办**：所有扫描、连接、取回设备的调用前先看 `central.state`；没就绪就把请求记下来，在 `centralManagerDidUpdateState` 里补发。各状态值的含义见 8.6。

```swift
final class BleCenter: NSObject, CBCentralManagerDelegate {
    private var central: CBCentralManager!      // 必须是属性，不能是局部变量（见 7.9）
    private var pendingScan = false

    override init() {
        super.init()
        central = CBCentralManager(delegate: self, queue: nil)  // 此时 state 还没就绪
    }

    func scan() {
        guard central.state == .poweredOn else { pendingScan = true; return }  // 没就绪先记账
        startScan()
    }

    func centralManagerDidUpdateState(_ central: CBCentralManager) {
        guard central.state == .poweredOn else { return }
        if pendingScan { pendingScan = false; startScan() }     // 就绪后补发
    }
}
```

**预防**：把 `central` 和"状态门禁"收进一个连接管理器，业务代码只调它的方法，不直接碰 `CBCentralManager`。

### 7.9 CBCentralManager 被释放：连着的设备全部断开

**现象**：连接建立后过一会儿，所有设备同时断开，而 App 这边一个断连回调都收不到；或者把连接代码搬进一个函数之后就再也没连上过。

**原理（新手版）**：`CBCentralManager` 是个普通对象，没人引用它时就会被内存管理回收（ARC，自动引用计数，没人用的对象自动销毁）。它一走，由它发起的连接全部作废。Apple 的文档也写明：`CBPeripheral` 对象被释放时，会隐式调用 `cancelPeripheralConnection(_:)`。最常踩的写法是在函数里写 `let central = CBCentralManager(...)`，函数一返回，对象就没了。

**怎么办**：`CBCentralManager` 和所有在用的 `CBPeripheral` 都交给长生命周期的对象持有（2.9 的 session 字典就是现成的容器）；全局只建一个 `central`，不要每次扫描都新建。

**预防**：连接管理器做成单例或由 App 生命周期对象持有；代码评审时搜一遍 `CBCentralManager(` ，出现两次以上就要问为什么。

### 7.10 后台线程刷 UI：偶现崩溃或界面不刷新

**现象**：日志里出现 `This application is modifying the autolayout engine from a background thread` 一类的崩溃；或者数据到了、界面偶尔不更新。

**原理（新手版）**：回调在哪个线程上跑，取决于创建 `CBCentralManager` 时传的 `queue` 参数。传 `nil` 走主队列，这时回调里刷 UI 没问题；一旦为了"不卡界面"传了后台队列，回调就在后台线程执行，而 UI 只能在主线程改。

**怎么办**：两条路选一条，别混着来。要么 `queue` 传 `nil`，回调都在主线程，重活（拼帧、写库）自己切到后台；要么 `queue` 传后台队列，所有状态机逻辑都在这同一个队列上跑，只有改 UI 的那几行切回主线程。第二条路更好，串行队列天然保证状态机不会被两个回调同时改。

**预防**：session 里的状态变量只在一条队列上读写，规则写在连接管理器的注释第一行。

### 7.11 蓝牙权限被拒：state 是 unauthorized

**现象**：`state == .unauthorized`，扫描和连接都静默无效；用户第一次打开 App 时点了"不允许"。

**原理（新手版）**：iOS 13 起，App 第一次创建 `CBCentralManager` 时系统会弹窗问用户是否允许使用蓝牙，依据就是 `Info.plist` 里的 `NSBluetoothAlwaysUsageDescription`。用户拒绝后，所有蓝牙 API 都能调用但什么都不发生。

**怎么办**：在 `centralManagerDidUpdateState` 里对 `.unauthorized` 单独分支，界面提示用户去 iPhone 设置 → 隐私与安全性 → 蓝牙 里打开；用户改完权限回到 App 时系统可能已经把 App 重启过了【待核验】，所以启动流程要能在任何状态下重新走一遍。

**预防**：权限用途文案写清楚具体场景（"连接 OBD 盒读取车辆数据"），拒绝率会低很多；`unauthorized` 当成一等公民的 UI 状态来设计，别只处理成功路径。

### 7.12 明明在广播却扫不到：过滤的服务 UUID 不在广播里

**现象**：用 nRF Connect 能看到设备，自己的 App 用 `scanForPeripherals(withServices:)` 扫不到。

**原理（新手版）**：`withServices:` 的过滤规则是"广播包里的服务列表包含这个 UUID"。设备广播包只有 31 字节，空间不够时固件会不把服务 UUID 放进去，或者只放一部分；这时按服务过滤就匹配不上。能扫到的前提是 UUID 出现在广播里，而不是设备连接后有没有这个服务。

**怎么办**：先传 `nil` 不过滤扫一遍，确认设备能出现；再看它的广播数据（nRF Connect 里能看）有没有目标服务 UUID。没有的话，要么请硬件把 UUID 加进广播，要么改成按广播名（`kCBAdvDataLocalName`）或厂商数据（`kCBAdvDataManufacturerData`，广播包里留给厂商自定义的字段）过滤。扫描相关的更多限制见姊妹篇。

**预防**：扫描过滤条件写进设备适配表，和硬件约定哪些字段必须出现在广播里。

### 7.13 peripheral.name 是空的，或者还是旧名字

**现象**：`peripheral.name` 返回 `nil`；或者设备改了名字，App 里显示的还是旧的。

**原理（新手版）**：设备有两个名字：广播名（写在广播包里的 Local Name）和 GAP 名（连上后从设备信息表里读出来的名字）。`peripheral.name` 优先返回 GAP 名，而且 iOS 会缓存它；设备没连过时可能两边都拿不到，于是是 `nil`。设备改名后，缓存里的旧名字还会留一阵子。

**怎么办**：要"实时"的广播名，从 `didDiscover` 回调的 `advertisementData` 里取 `kCBAdvDataLocalName`，并且要容忍它是 `nil`（名字放在扫描响应包里时，第一次回调可能不带）；要 GAP 名，连接后读 Device Information 服务里的名字特征。两边都取不到就显示"`identifier` 的前几位"这类兜底文案。

**预防**：界面显示名统一走一个 `displayName(for:)` 函数，按"广播名 → GAP 名 → 兜底"的顺序取，不要在业务代码里直接读 `.name`。

### 7.14 刚连上就写数据：服务还没发现就读写

**现象**：`didConnect` 回调里直接 `writeValue`，报 "Characteristic not found" 或者写入没反应；有时好有时坏，取决于手机快慢。

**原理（新手版）**：`didConnect` 只代表链路通了，这时候 `peripheral.services` 还是空的，服务和特征要一层层"发现"出来；订阅通知又要在特征发现之后、并且要等订阅成功的回调才算数。四步之间每一步都是异步的，上一步的回调没回来就走下一步，就是时序竞态（Race Condition，两个异步事件谁先到不确定导致的错误）。手机快的时候碰巧对，慢的时候就错，所以表现为"偶现"。

**怎么办**：把连接后的流程写成一条固定的回调链，每一步只在上一步的回调里发起下一步：

```swift
func centralManager(_ central: CBCentralManager, didConnect peripheral: CBPeripheral) {
    peripheral.delegate = self
    state = .connected                                  // 链路通了，但还不能读写
    peripheral.discoverServices([serviceUUID])          // 传 nil 会发现全部服务，明显更慢
}

func peripheral(_ peripheral: CBPeripheral, didDiscoverServices error: Error?) {
    guard let service = peripheral.services?.first else { return }
    peripheral.discoverCharacteristics([txUUID, rxUUID], for: service)
}

func peripheral(_ peripheral: CBPeripheral, didDiscoverCharacteristicsFor service: CBService, error: Error?) {
    guard let rx = service.characteristics?.first(where: { $0.uuid == rxUUID }) else { return }
    peripheral.setNotifyValue(true, for: rx)            // 订阅也是异步的
}

func peripheral(_ peripheral: CBPeripheral,
                didUpdateNotificationStateFor characteristic: CBCharacteristic, error: Error?) {
    guard error == nil, characteristic.isNotifying else { return }
    session.markReady()                                 // 到这里业务层才允许发第一条指令
}
```

Xcode 自带的 Thread Sanitizer（检查线程问题的工具，Product → Scheme → Edit Scheme → Diagnostics 里勾选）能抓到一部分竞态。iOS 15 起 CoreBluetooth 提供了 async/await 版本的接口，可以把这条回调链写成顺序代码【待核验：各方法的可用版本以官方文档为准】。

**预防**：这条链封装成 7.3 说的 `setupSession`，首次连接和每次重连都走它；业务层只认 `markReady` 之后的 `ready` 状态，不认 `connected`。

### 7.15 状态显示已连接，却很久收不到数据：假连接与心跳

**现象**：界面还是"已连接"，但数据已经几分钟没更新；车辆熄火、设备掉电时最常见。

**原理（新手版）**：链路断了，手机侧要等到底层超时才会知道并回调断开，这段时间里 App 看到的 `state` 仍是 `.connected`。如果设备平时就很久才推一条数据，App 就分不清"设备没话说"和"设备已经走了"。

**怎么办**：App 层加心跳（Heartbeat，定时发一条"还在吗"、等对方回"在"的小消息）：每 10–30 秒发一次，连续 2–3 次没回复就主动 `cancelPeripheralConnection`，按 2.3 的意外断开流程处理。心跳间隔要大于设备的连接间隔，否则只会增加链路负担。

**预防**：心跳逻辑放进 session，和重连退避共用同一套状态机；"最后一条数据的时间戳"在界面上显示出来，用户比日志更早发现问题。

### 7.16 设备只带经典蓝牙 SPP：iOS 怎么都扫不到、连不上

**现象**：硬件给的是一块经典蓝牙串口模块（HC-05、HC-06 这一类，规格书写着"SPP"或"RFCOMM"）。安卓手机用串口 App 能连，iPhone 上自己的 App 用 `scanForPeripherals` 扫不到，nRF Connect、LightBlue 也扫不到，只有在"设置 → 蓝牙"里能看到它。

**原理（新手版）**：这类设备只在经典蓝牙上提供 SPP，也就是"把蓝牙当串口线"的描述文件（见 1.4）。iOS 的扫描接口只发现 BLE 广播，第三方 App 又不允许使用 SPP，两头都堵着，所以不是代码问题，换什么写法都连不上。"设置 → 蓝牙"里能配对，是系统替用户配对了，数据通道并没有开放给 App。

**怎么办**：
1. 先确认设备形态：nRF Connect 扫不到、"设置 → 蓝牙"里能看到的，基本就是纯经典设备。
2. 请硬件确认固件有没有 GATT 服务，经典链路上的（见 1.5）或 BLE 的都行。有，按 1.5 的入口写；没有，让硬件加 BLE：像 ESP32 这类同时支持两种蓝牙的芯片改固件即可，HC-05 所用的那类纯经典模块只能换硬件。
3. 硬件确实改不了（比如用户手里已经有安卓专用的旧设备），iOS 端只能在设备列表和商店说明里明示"不支持该设备"，不要花时间找绕过的办法。

**预防**：选型阶段把"设备提供 BLE GATT 服务，服务和特征的 UUID 有文档"列为硬件准入条件；把 1.5 的框架选型表带进和硬件的第一次需求评审。

---

## 八、高频速查表

### 8.1 CBError.Code 常见错误码

系统侧错误在 `CBError` 域；设备侧返回的 ATT 层错误在 `CBATTError` 域，两者别混。

| 错误码 | 官方含义 | 常见场景 |
|---|---|---|
| `peripheralDisconnected` | 外设已断开 | 断连回调里最常见 |
| `notConnected` | 设备当前未连接 | 断开后仍去读写 |
| `connectionTimeout` | 连接超时 | 系统侧连接尝试超时 |
| `connectionFailed` | 连接失败 | 设备不在广播或被占用 |
| `connectionLimitReached` | 手机本机的连接数已达上限 | 同时连的外设太多，在 App 层排队（见 2.9） |
| `outOfSpace` | 系统侧空间不足 | 罕见；设备 flash 不够不走这个码，看 7.6 的 DFU 错误 |
| `operationCancelled` | 操作被取消 | 自己调用 cancel 后收到 |
| `invalidHandle` | 属性句柄无效 | 拿着断连前的旧特征引用操作 |
| `invalidParameters` | 参数无效 | UUID 或参数配置有问题 |
| `peerRemovedPairingInformation` | 对端删除了配对信息 | 设备清掉了配对记录 |

CBError 整个域描述的都是 iOS 系统侧的状态，不是外设的状态。`connectionLimitReached` 的"设备"指 iPhone 本机；`outOfSpace` 的官方原文只写"设备空间不足"，指的是哪一侧没有在官方页面逐字确认【待核验】，但不应把它当作外设 flash 不足的依据。

### 8.2 断连处理四件事

```
① 切状态：connected → reconnecting / disconnected，UI 同步提示
② 清现场：停任务、取消订阅、清拼帧缓冲区
③ 定策略：主动断开不重连；意外断开指数退避，封顶 32s，最多 N 次
④ 回安全态：数据页展示"最后值 + 时间"，不冒充实时
```

### 8.3 升级后连不上的四层排查

| 层 | 现象 | 凶手 | 手段 |
|---|---|---|---|
| 广播层 | 扫不到设备 | 固件停在 DFU 模式：广播名变 DFU 前缀或 MAC +1；过滤条件太死 | 放宽过滤搜 DFU 名；nRF Connect 交叉验证 |
| 连接层 | 有广播，connect 没回调 | 请求挂着等；设备被占用 | 自己计时，超时 cancel 重扫 |
| 服务层 | 连上了，找不到服务 | iOS 服务缓存未失效（缺 Service Changed 特征）；服务表变了 | 打印服务表对照新固件协议；删配对重连 |
| 数据层 | 数据不对、版本读不出 | 升级只成功一半，停在 bootloader | 读版本号判断；走恢复流程重新 DFU |

### 8.4 工具速查

| 工具 | 来源 | 用途 |
|---|---|---|
| nRF Connect | Nordic 官方，App Store | 手动 DFU、扫广播、看服务表，含日志 |
| LightBlue | Punch Through，App Store | 交叉验证广播与服务结构 |
| PacketLogger | Apple 官网，Additional Tools for Xcode（Hardware 目录） | HCI 层抓包，看 App 层看不到的失败原因码 |
| J-Link RTT Viewer | SEGGER 官网，随 J-Link 软件包分发 | 看设备侧日志（bootloader / 固件的 RTT 输出），与 App 日志对账 |
| Console.app | macOS 自带 | 看系统蓝牙守护进程日志 |

### 8.5 CBATTError：设备侧拒绝读写的原因码

8.1 的 CBError 是系统侧的错，这一张是设备侧的错——读写请求发到了设备，设备拒绝并在回调里回一个 `CBATTError`。两张表别混用。下表含义按蓝牙规范的 ATT 错误码解释，Apple 的措辞以文末链接为准。

| 错误码 | 含义 | 常见场景与处理 |
|---|---|---|
| `readNotPermitted` / `writeNotPermitted` | 不允许读 / 写 | 特征没开对应属性，或需要先加密；核对服务表 |
| `insufficientAuthentication` | 加密等级不够，要求配对 | App 读写需要加密的特征时系统会自动弹配对框【经验做法】，重新配对 |
| `insufficientEncryption` | 链路未加密 | 配对信息两边不一致（常伴随 `peerRemovedPairingInformation`），忽略设备后重新配对 |
| `insufficientEncryptionKeySize` | 密钥长度不够 | 设备要求更强的加密，核对固件配置 |
| `requestNotSupported` | 不支持这类请求 | 订阅了不支持 notify 的特征，或对短特征发"长读/长写" |
| `invalidOffset` | 偏移越界 | 读长值 Blob Read 时 offset 超过长度 |
| `invalidAttributeValueLength` | 写入长度不合法 | 单包超过设备允许的长度，MTU 没对上（见 3.4） |
| `attributeNotFound` | 找不到这个属性 | iOS 服务缓存是旧的（见 5.2） |
| `insufficientResources` | 设备资源不足 | 设备缓冲满了，降速重试 |

出现 `insufficientAuthentication` 或 `insufficientEncryption` 时的通用处理：把"忽略此设备"再重新配对做成用户可点的引导，比让用户自己摸索设置页有效得多。

### 8.6 CBCentralManager.state 状态表

创建 `CBCentralManager` 之后先等 `centralManagerDidUpdateState`，再按 `state` 分支；只有 `.poweredOn` 时才允许发扫描、连接命令（见 7.8）。

| 状态 | 含义 | App 该做什么 |
|---|---|---|
| `.unknown` | 刚创建，状态还没确定 | 什么都不做，等下一次回调 |
| `.resetting` | 与系统蓝牙服务的连接瞬间中断，状态马上会更新 | 什么都不做，等下一次回调 |
| `.unsupported` | 这台设备不支持 BLE（如老机型） | 界面提示不支持，不再初始化蓝牙 |
| `.unauthorized` | 用户拒绝了蓝牙权限 | 引导去设置打开（见 7.11） |
| `.poweredOff` | 蓝牙开关是关的 | 提示打开蓝牙；用户打开后会再收到 `.poweredOn` |
| `.poweredOn` | 就绪 | 补发等就绪期间记下的请求（见 7.8） |

### 8.7 连接后四步链：每一步只在上一步的回调里发起

```
didConnect → discoverServices → didDiscoverServices
          → discoverCharacteristics → didDiscoverCharacteristics
          → setNotifyValue → didUpdateNotificationState(isNotifying == true)
          → markReady，业务层才能发第一条指令（见 7.14）
```

### 8.8 设备规格书关键词 → iOS 侧做法

| 规格书上的写法 | iOS 侧做法 | 详见 |
|---|---|---|
| BLE 5.x、GATT、服务 UUID | CoreBluetooth，本文全部适用 | 1.1 |
| 经典蓝牙，且固件带 GATT 服务 | 还是 CoreBluetooth，改用连接事件入口 | 1.5 |
| A2DP、HFP、AVRCP | 系统接管，App 不写蓝牙代码 | 1.4 |
| SPP、RFCOMM | 不开放，设备需要加 BLE | 7.16 |
| iAP2、MFi | ExternalAccessory | 1.5 |
| 服务表里有 SMP Service（UUID `8D53DC1D-…`） | MCUboot 方案，升级用 nRF Connect Device Manager 库，不能用 NordicDFU | 5.1 |

### 8.9 字节数与数值范围

| 字节数 | 十六进制位数 | 固件文档里的常见写法 | 无符号范围 |
|---|---|---|---|
| 1 | 2 | uint8、u8 | 0–255 |
| 2 | 4 | uint16、u16 | 0–65535 |
| 4 | 8 | uint32、u32 | 0–4,294,967,295 |

一位十六进制等于 4 个二进制位，一个字节等于两位十六进制。多字节的字段先问清顺序再读（见 4.7）。

### 8.10 MAC 地址、identifier、UUID 的区别

| 名称 | 标识什么 | 长什么样 | App 能不能拿到 |
|---|---|---|---|
| MAC 地址 | 一台设备 | 6 个字节，如 `0C:53:B7:5E:5D:3F` | iOS 不开放；设备把它放进广播数据时才能读到 |
| identifier | iOS 眼里的一台外设 | 系统生成的 UUID | 能，`peripheral.identifier`；换手机会变（见 2.11） |
| UUID | 一个服务或一个特征 | 16 位如 `0x2A19`；128 位如 `8D53DC1D-…` | 能，`service.uuid`、`characteristic.uuid`（见 1.7） |

---

## 九、踩坑清单

1. 把断连当 bug 修，用一堆布尔标志代替状态机——标志迟早互相打架。
2. 断连后不清现场：旧的轮询任务还挂着，重连后回调错乱。
3. 重连成功后不重新发现服务、不重新订阅 notify——收不到数据还以为设备坏了。
4. 赌系统会给 connect 超时回调——请求可能无限期挂着，必须自己计时。
5. 意外断开后无限重连——没有指数退避和次数上限，设备不在时 App 耗电刷屏。
6. 进度条按"已发送包数"算——发出去不等于收到，要按已 ACK 的包数。
7. 升级中允许用户跳页、杀 App——升级断在半路，返工的是自己。
8. 设备固件没实现 Service Changed 特征——升级后 iOS 还用旧服务缓存，连上找不到特征。
9. 下载的固件包不校验 MD5 就开传——传坏了设备自校验失败，白等一轮。
10. 只在模拟器上测蓝牙——模拟器复现不了信号、机型、系统版本的差异，BLE 功能验收一律真机。
11. 扫描过滤死守旧设备名——升级模式下广播名和地址都可能变，永远扫不到"新"设备。
12. 拿 CBError 的码去解释设备侧的 ATT 错误——两个域的错误码含义不同（见 8.1、8.5）。
13. 设备电量不足也发起升级——刷写中途掉电触发回退保护，又得从头来一遍（见 4.3）。
14. 固件包与设备型号不匹配也硬刷——init packet 的硬件版本对不上，bootloader 直接拒刷（见 7.6）。
15. 多设备共用一份状态和重试计数——A 断连把 B 的状态改掉，并发问题几乎都出在这（见 2.9）。
16. 把 MTU、连接间隔写死在代码里——换台手机或升级系统就变，一律运行时读取（见 3.4、4.4）。
17. 只靠 error 是不是 nil 判断断开是谁发起的——设备主动断开可能也报 nil，自己记标记（见 2.8）。
18. 没声明 `bluetooth-central` 后台模式就上车测——手机锁屏后 App 被挂起，误以为是 CarPlay 抢了蓝牙（见 2.10、7.7）。
19. 只在"没连 CarPlay、手机亮屏"的条件下测 BLE——上车后最真实的场景反而没测到，2.4GHz 热点的车型问题最多（见 2.10）。
20. 创建 `CBCentralManager` 后不等 `poweredOn` 就扫描——调用被静默丢弃，只有控制台一行 API MISUSE（见 7.8）。
21. 把 `CBCentralManager` 写成函数里的局部变量——函数一返回对象被回收，所有连接作废（见 7.9）。
22. `didConnect` 里直接读写特征——服务还没发现，时序竞态导致偶现失败（见 7.14）。
23. 只凭 `state == .connected` 就显示"已连接"——设备掉电后链路超时前的空窗期，界面在骗人；加心跳（见 7.15）。
24. 按服务 UUID 过滤扫描，却没确认设备把它放进广播包——设备在广播，App 永远扫不到（见 7.12）。
25. 接到设备不问"BLE 还是经典蓝牙"就排期——只带 SPP 的经典设备在 iOS 上连不上，代码写多少都没用（见 1.5、7.16）。
26. 把规格书里的 A2DP、HFP 当成要自己开发的功能——它们由系统接管，App 一行蓝牙代码都不用写（见 1.4）。
27. 开了后台模式却不配状态恢复——App 被系统回收后扫描和连接全丢，回到前台才发现早就断线（见 1.6）。
28. 测试字节序用 `0x1111` 这类两个字节相同的值——读反了也看不出来，用 `0x0001`（见 4.7）。
29. 把 `0x3412` 这种两位两位对调的数当成链路丢包去查——它是字节序读反的特征，查两端的约定（见 4.7）。
30. 用拷贝内存的方式（`withUnsafeBytes(of:)`）直接发多字节的数——发出去的是 iPhone 的小端字节，对方按大端读就反了；按协议顺序逐字节写（见 4.7）。
31. 把特征值当重连的依据——断开后服务和特征全部失效，值也没了；重连靠 `identifier`（见 2.11）。
32. 不看特征权限就直接读——只支持订阅的特征读会报 `readNotPermitted`，改成订阅（见 1.8）。

---

## 十、兼容性清单

同一份 App，换一台手机、升一次系统、换一版固件，表现就可能不同。下面是常见的差异来源和对策。涉及具体数值的条目都是经验值，以真机实测为准。

| 差异来源 | 表现 | 对策 |
|---|---|---|
| 机型不同，协商出的 MTU 不同 | 同样的代码，不同 iPhone 上 `maximumWriteValueLength(for:)` 返回值不一样；论坛实测常见 185，新机型到 247 甚至更高【经验值】 | 运行时读取，不写死（见 3.4） |
| 系统版本变化 | 有开发者反馈系统大版本升级后协商出的 MTU 变小、连接表现变化【待核验】 | 回归测试覆盖主力机型 + 最新两个大版本 |
| iOS 看不到 MAC 地址 | `identifier` 是 iOS 自己生成的 UUID，换一台手机就不一样 | 设备身份靠广播里的厂商数据或"设备序列号"特征；`identifier` 只用于本机缓存重连（见 2.4） |
| 配对状态不一致 | 设备清了配对、或手机"忽略此设备"后，两边信息对不上，读写报加密类错误 | 统一处理 `insufficientEncryption` / `peerRemovedPairingInformation`，引导重新配对（见 8.5） |
| iOS 服务缓存 | 固件服务表变了，iOS 还拿旧的 | 固件实现 Service Changed 特征（见 5.2） |
| 固件版本参差 | 存量设备的固件版本五花八门，新指令旧固件不认 | 能力协商，按版本分支（见 4.6） |
| 设备端连接参数不合规 | 固件请求的连接间隔不满足 Apple 规则，被拒绝后维持原间隔，OTA 慢 | 请硬件按 QA1931 调整参数（见 4.4） |
| 2.4GHz 干扰 | 车内 Wi-Fi、热点和 BLE 同频，丢包、CRC 错增多 | 协议层靠重传和 CRC 兜底；OTA 时让设备尽量靠近手机 |
| 手机同时连着 CarPlay | 无线 CarPlay 热点为 2.4GHz 时 BLE 延迟、重传增加；手机锁屏后 App 进后台收不到数据 | 声明 `bluetooth-central`；按 2.10 的矩阵在目标车型实测；OTA 只在前台做 |
| 后台与状态恢复 | 进后台后扫描和连接被限制，App 被杀后连接丢失 | 见姊妹篇的后台与状态恢复章节 |
| 设备只有经典蓝牙 SPP | iOS 上 App 扫不到也连不上 | 选型阶段卡住；让硬件提供 BLE 或经典链路上的 GATT（见 1.5、7.16） |
| 双模设备的配对次数 | 固件不支持 CTKD 时，经典和 BLE 要各配对一次 | 让固件支持 CTKD，配对一次两种链路通用（见 1.5） |
| 系统版本 | 经典链路上的 GATT、连接事件、CTKD 均为 iOS 13 起；Live Activity 带来的后台权限为 iOS 26 起 | 把最低支持版本写进需求，低版本走 1.6 的常规后台模式 |

**建议维护一张设备适配表**：每接入一款设备、每换一台测试手机，记下设备是 BLE、经典还是双模（1.3）、协商出的 MTU、连接间隔、设备主动断开时 error 的取值（2.8）、是否实现 Service Changed、车机 CarPlay 类型与热点频段（2.10）。排查兼容性问题时，这张表比任何文档都快。

---

## 附录：实操入口地图

| 要做的事 | 位置（界面 / 命令） | 操作说明 |
|---|---|---|
| 手动验证设备 DFU | nRF Connect → Scanner → 连接设备 → DFU 图标 → 选 zip → Upload | 先证明设备端没问题，再写 App |
| 集成 DFU 库 | Podfile 加 `pod 'NordicDFU'` → 终端 `pod install` | 代码里 `import NordicDFU` |
| 抓蓝牙底层包 | Apple 官网下载 Additional Tools for Xcode → Hardware 目录 → PacketLogger | iOS 设备与 Mac 用数据线连，Live Capture |
| 看设备服务表 | LightBlue / nRF Connect → 连接设备 → Services | 对照新固件协议文档逐条核对 |
| 看系统蓝牙日志 | Console.app → 左侧选 iPhone → 过滤 `bluetoothd` | 连接失败原因、链路线索 |
| 模拟意外断连 | 设备断电 / 走出范围 / 设置里关蓝牙 | 分层复现，别用 Xcode 调试器连着测 |
| 模拟升级中断 | 传输 50% 时拔设备 / 强杀 App | 验证恢复流程是否走通 |
| 检查蓝牙权限 | iPhone 设置 → 隐私与安全性 → 蓝牙 → 找到 App | 拒绝过的话在这里重新打开（见 7.11） |
| 看扫描过滤为什么没匹配 | nRF Connect → 设备详情 → Advertisement data | 看服务 UUID 是否在广播包里（见 7.12） |
| 查时序竞态 | Xcode → Product → Scheme → Edit Scheme → Diagnostics → 勾选 Thread Sanitizer | 真机跑一遍连接流程（见 7.14） |
| 开后台模式 | Xcode → 选中 App Target → Signing & Capabilities → + Capability → Background Modes → 勾选 Uses Bluetooth LE accessories | `Info.plist` 自动生成 `UIBackgroundModes: bluetooth-central`（见 1.6） |
| 判断设备走哪条通道 | 看规格书关键词（8.8）；nRF Connect 扫一遍，再看 iPhone 设置 → 蓝牙 | BLE 设备两处都见得到；纯经典设备只在"设置"里见得到（见 1.5、7.16） |
| 看特征值的原始字节 | nRF Connect → 连接设备 → 点开特征 → 读 Value | 显示的就是按到达顺序排列的字节，用来核对字节序（见 4.7） |
| 读某个特征的值 | nRF Connect → Scanner → CONNECT → Services → 展开服务 → 点特征右侧的向下箭头或订阅图标 | 值显示在特征下方，也写进 Log（见 1.8） |
| 查看 identifier | Xcode 断点停在拿到 `CBPeripheral` 的回调里 → 控制台输入 `po peripheral.identifier` | 把 `uuidString` 存下来用于重连（见 2.11） |

**排障"动手顺序"速查**：

```
① 先分清是谁的问题：nRF Connect / LightBlue 直接扫设备
② 广播层：搜得到吗？广播名 / 地址变了吗（DFU 前缀、MAC+1）
③ 连接层：connect 有回调吗？自己的超时计时器在跑吗？
④ 服务层：服务表打出来对过新固件协议吗？Service Changed 有没有？
⑤ 数据层：版本号读出来是多少？停在 bootloader 就走恢复流程
```

---

## 官方与参考链接

- [centralManager(_:didDisconnectPeripheral:error:)](https://developer.apple.com/documentation/corebluetooth/cbcentralmanagerdelegate/centralmanager(_:diddisconnectperipheral:error:))（error 的两种取值；断开后服务与特征失效）
- [CBError.Code](https://developer.apple.com/documentation/corebluetooth/cberror-swift.struct/code)（错误码表）
- [CBError.connectionLimitReached](https://developer.apple.com/documentation/corebluetooth/cberror-swift.struct/connectionlimitreached)（官方原文"已达到最大连接数"，指手机本机）
- [CBATTError.Code](https://developer.apple.com/documentation/corebluetooth/cbatterror-swift.struct/code)（设备侧 ATT 错误码，见 8.5）
- [QA1931: Using the correct Bluetooth LE Advertising and Connection Parameters](https://developer.apple.com/library/archive/qa/qa1931/_index.html)（Apple 对连接参数的要求，已归档但规则仍适用；见 4.4）
- [Best Practices for Interacting with a Remote Peripheral Device](https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/BestPracticesForInteractingWithARemotePeripheralDevice/BestPracticesForInteractingWithARemotePeripheralDevice.html)（重连三招）
- [Core Bluetooth Background Processing for iOS Apps](https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/CoreBluetoothBackgroundProcessingForIOSApps/PerformingTasksWhileYourAppIsInTheBackground.html)（恢复后从 discoverServices 重新开始）
- [Apple Bluetooth 工具页](https://developer.apple.com/bluetooth/)（PacketLogger 随 Additional Tools for Xcode 分发）
- [WWDC17：开发无线 CarPlay 车载系统](https://developer.apple.com/cn/videos/play/wwdc2017/717/)（蓝牙只负责发现与重连；音频视频走 Wi-Fi；热点 5GHz 才允许会话期间连接额外蓝牙协议；见 2.10）
- [Apple 支持：如果你的 iPhone 无法连接到 CarPlay 车载](https://support.apple.com/zh-cn/105109)（无线 CarPlay 需同时打开蓝牙与无线局域网；动态内容以此为准）
- [Apple 开发者论坛：Is SPP supported on iOS](https://developer.apple.com/forums/thread/95083)（第三方 App 不能用经典蓝牙 SPP，只能用 BLE 或 MFi；见 2.10）
- [CBCentralManager init(delegate:queue:options:)](https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/init(delegate:queue:options:))（queue 传 nil 回调走主队列；见 7.10）
- [connect(_:options:)](https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/connect(_:options:))（连接请求不会超时；释放 CBPeripheral 等同取消连接；见 2.6、7.9）
- [discoverServices(_:)](https://developer.apple.com/documentation/corebluetooth/cbperipheral/discoverservices(_:))（传 nil 发现全部服务明显更慢；见 7.14）
- [CBPeripheral.name](https://developer.apple.com/documentation/corebluetooth/cbperipheral/name)（广播名与 GAP 名的区别；见 7.13）
- [Apple 开发者论坛：peripheral.name vs advertisementData](https://developer.apple.com/forums/thread/72343)（name 属性的缓存行为；见 7.13）
- [Punch Through：iOS BLE Scanning Guide](https://punchthrough.com/ios-ble-scanning-guide/)（按服务 UUID 过滤要求 UUID 出现在广播里；见 7.12）
- [Nordic IOS-DFU-Library（GitHub）](https://github.com/NordicSemiconductor/IOS-DFU-Library)（pod 'NordicDFU'；nRF51/52 兼容范围；Service Changed 要求；MAC +1 行为）
- [NordicDFU 官方文档](https://nordicsemi.github.io/IOS-DFU-Library/documentation/nordicdfu)（DFUFirmware / DFUServiceInitiator / 三个 delegate 的用法）
- [nRF Connect Device Manager（GitHub）](https://github.com/nordicsemi/IOS-nRF-Connect-Device-Manager/)（NCS / MCUboot 设备的升级库，与 NordicDFU 适用范围不同）
- [NSBluetoothAlwaysUsageDescription](https://developer.apple.com/documentation/BundleResources/Information-Property-List/NSBluetoothAlwaysUsageDescription)（蓝牙权限键，不声明则调用即崩）
- [Nordic 官方文档站](https://docs.nordicsemi.com/)（nRF5 SDK、bootloader 与 DFU 示例，动态内容以此为准）
- [Core Bluetooth（框架页）](https://developer.apple.com/cn/documentation/corebluetooth)（与低能耗和 BR/EDR 设备通信；iOS 26 起配合 Live Activity 的后台权限；见 1.5、1.6）
- [WWDC19 901：Core Bluetooth 新功能](https://developer.apple.com/cn/videos/play/wwdc2019/901/)（经典链路上的 GATT、连接事件、CTKD 与描述文件桥接；见 1.5）
- [Using Core Bluetooth Classic（示例工程）](https://developer.apple.com/documentation/corebluetooth/using-core-bluetooth-classic)（可下载的官方示例）
- [registerForConnectionEvents(options:)](https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/registerforconnectionevents(options:))（登记连接事件，iOS 13 起；见 1.5）
- [CBConnectPeripheralOptionEnableTransportBridgingKey](https://developer.apple.com/documentation/corebluetooth/cbconnectperipheraloptionenabletransportbridgingkey)（BLE 连上后顺带连接经典蓝牙描述文件；见 1.5）
- [Apple 支持：iOS 和 iPadOS 支持的蓝牙描述文件](https://support.apple.com/zh-cn/102842)（A2DP、HFP、AVRCP 等描述文件清单，清单里没有 SPP；动态内容以此为准）
- [蓝牙技术联盟：Hands-Free Profile 1.8](https://www.bluetooth.com/specifications/specs/hands-free-profile-1-8/)（HFP 规范原文）
- [External Accessory](https://developer.apple.com/documentation/externalaccessory/)（MFi 认证配件的通信框架；见 1.5）
- [MFi Program FAQs](https://mfi.apple.com/en/faqs.html)（哪些配件不需要加入 MFi 计划；见 1.5）
- [Central Manager State Restoration Options](https://developer.apple.com/documentation/corebluetooth/central-manager-state-restoration-options)（持久化恢复标识的做法；见 1.6）
- [蓝牙技术联盟：Generic Attribute Profile（GATT）规范](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-62/out/en/host/generic-attribute-profile--gatt-.html)（多字节字段与特征值的字节序规定；见 4.7）
- [Nordic 文档：SMP Transport Specification](https://docs.nordicsemi.com/bundle/ncs-2.6.5/page/zephyr/services/device_mgmt/smp_transport.html)（SMP 服务的 UUID 与收发方式；见 5.1）
