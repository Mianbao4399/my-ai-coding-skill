# iOS 应用沙箱与跨 App 数据共享知识体系（新手友好版）

> 覆盖：iOS 应用沙箱是什么、App 之间拿数据的全部通道、App Group 怎么配怎么写、粘贴板和文件选择器怎么用、出问题怎么查
> 阅读方式：每个概念先讲"是什么（带比喻）"，再讲"为什么需要它"，最后讲"怎么用/怎么排查"。关键词均标注中英文。
> 信息核验日期：2026-11-30，动态信息以官方页面为准（文末附链接）。

---

## 目录

- [0. 先用一组比喻建立全局](#0-先用一组比喻建立全局)
- [一、iOS 应用沙箱是什么](#一ios-应用沙箱是什么)
- [二、跨 App 拿数据的通道总览](#二跨-app-拿数据的通道总览)
- [三、App Group：自家 App 之间的共享储物柜](#三app-group自家-app-之间的共享储物柜)
- [四、用户亲自经手的通道](#四用户亲自经手的通道)
- [五、选型与落地全流程（SOP）](#五选型与落地全流程sop)
- [六、常见报错与排查](#六常见报错与排查)
- [七、高频速查表](#七高频速查表)
- [附录：实操入口地图](#附录实操入口地图)

---

## 0. 先用一组比喻建立全局

把 iPhone 想象成一栋公寓，每个 App 住一间屋，系统是房东。

| 技术概念 | 英文 | 比喻 | 一句话职责 |
|---|---|---|---|
| 应用沙箱 | App Sandbox | 每间屋自带门锁，别人进不来 | 限定每个 App 只能读写自己的目录 |
| 容器 | Container | 屋子里属于你的柜子 | 系统分给每个 App 的专属文件夹 |
| 授权文件 | Entitlement | 入住时登记的能力清单 | 声明这个 App 被允许使用哪些系统能力 |
| 描述文件 | Provisioning Profile | 房东签字认可的登记副本 | 签名时装进 App，证明清单被认可 |
| App Group | App Group | 两间屋之间打通的带锁储物柜 | 同一开发者的多个 App 共用一个目录 |
| 钥匙串 | Keychain | 只放小件贵重物品的保险箱 | 存密码、token 等敏感数据 |
| 剪贴板 | Pasteboard | 公寓门口的公告栏 | 复制粘贴的中转站 |
| 文件选择器 | Document Picker | 用户亲手签收的快递 | 用户点选哪个文件就放行哪个 |
| 扩展 | App Extension | 寄住在别人屋里、但代表你干活的人 | Widget、分享扩展等独立模块 |

一句话主线：**沙箱把每个 App 关进自己的屋子；想拿别家的东西，要么两家共用一个储物柜（App Group），要么让用户亲手递一下。**

---

## 一、iOS 应用沙箱是什么

### 1.1 每个 App 一间屋

iOS 上每个 App 安装后，系统给它分配一个独立的文件夹，这个文件夹叫容器（Container）。App 只能在这个容器里读写，碰不到别的 App 的容器，也碰不到系统的大部分目录。

容器里面大致是这样：

| 位置 | 能不能写 | 放什么 |
|---|---|---|
| `xxx.app`（Bundle，安装包本身） | 只读 | 可执行文件、图片、Storyboard 等随包发布的资源 |
| `Documents/` | 可写 | 用户产生或需要备份的文档 |
| `Library/Application Support/` | 可写 | App 自己的数据文件 |
| `Library/Caches/` | 可写，系统可能清理 | 可以重新生成的缓存 |
| `tmp/` | 可写，系统随时清理 | 临时文件 |

App 的代码里通常用 `FileManager` 的 `urls(for:in:)` 拿到这些目录的位置，不要自己拼路径。

### 1.2 为什么需要沙箱

三个原因：

1. **保护隐私**。相册、聊天记录、密码都在各个 App 的容器里，没有沙箱的话任何一个 App 都能把整个手机翻一遍。
2. **安全**。一个 App 出问题或者带恶意代码，损坏的范围只限于它自己的屋子。
3. **可预测**。删除 App 就是删掉它的容器，不会留下一堆散落的文件。

### 1.3 系统靠什么来拦

沙箱的规则不是写在代码里的，而是三份文件配合的结果：

- **授权文件（Entitlement）**：一个属性列表，声明这个 App 要用哪些能力，比如 App Group、钥匙串、推送。在 Xcode 的 Signing & Capabilities 页面勾选能力时自动生成。
- **代码签名（Code Signing）**：打包时把授权文件和 App 绑在一起，改不了。
- **描述文件（Provisioning Profile）**：苹果后台签发的文件，里面列出了允许这个 App 携带的授权。App 想带的授权如果不在描述文件的名单里，系统就不认。

所以"勾了能力却用不了"的问题，根源往往在描述文件没有同步更新。

> **新手常见疑问：能不能直接拼路径去读微信的文件夹？**
> 不能。你连它的真实路径都拿不到，就算拿到了，系统也会返回权限错误。这不是技术难度问题，是系统层面关死的门。

---

## 二、跨 App 拿数据的通道总览

没有任何通道能让一个 App 直接翻另一个 App 的文件夹。所有合法的办法分两类：

| 通道 | 要求同一开发者 | 用户参与 | 适合传什么 |
|---|---|---|---|
| App Group 共享容器 | 是 | 否 | 文件、配置、数据库 |
| 钥匙串访问组 | 是 | 否 | 密码、token 等小件敏感数据 |
| 自定义命名剪贴板 | 是 | 否 | 同团队 App 之间的临时数据 |
| 通用剪贴板 | 否 | 是（系统会提示） | 文字、图片等复制粘贴内容 |
| 文件选择器 | 否 | 是（用户点选） | 单个或多个文件 |
| 分享扩展 | 否 | 是（用户点分享） | 从 A 分享到 B 的内容 |
| URL Scheme / Universal Link | 否 | 间接（用户点了链接） | 带参数跳转，不传大文件 |
| 系统权限数据（相册、通讯录等） | 否 | 是（授权一次） | 用户自己的数据 |

一句话选择：**自家 App 用 App Group，别家 App 让用户经手。**

---

## 三、App Group：自家 App 之间的共享储物柜

### 3.1 是什么

App Group 是苹果提供的共享容器机制。同一个开发团队（Team）的多个 App，或者一个 App 和它的扩展（Widget、通知扩展等），声明加入同一个组之后，就能读写同一个共享目录。开发团队由 Team ID（Team Identifier，苹果发给每个开发者账号的唯一编号）来识别，同一个账号下的 App Team ID 相同。

它还能顺带做两件事：让组内 App 之间进行进程间通信（IPC，Inter-Process Communication，两个正在运行的程序之间互相发消息），以及把组名当钥匙串访问组来用。

最常见的使用场景是主 App 和 Widget：Widget 是独立的进程，有自己的沙箱，想显示主 App 的数据只能靠 App Group。

### 3.2 在 Xcode 里配置

**第 1 步：给每个 target 添加能力**

打开项目 → 选中 target → Signing & Capabilities → 点 `+ Capability` → 选 App Groups。

主 App 和 Widget（或其他扩展）是两个 target，**每一个都要单独添加**。

**第 2 步：创建组**

在 App Groups 区域点 `+` → 输入组名 → OK。

组名必须以 `group.` 开头，后面接自定义字符串，比如 `group.com.example.myapp`。Xcode 会自动在开发者后台注册这个组，并把它加进 App ID 和授权文件里。每个开发者账号最多注册 1,000 个组。

**第 3 步：确认勾选**

在列表里勾上这个组，表示当前 target 是它的成员。每个参与的 target 都要勾。

**第 4 步：重新签名运行**

描述文件需要更新才能包含新的授权。让 Xcode 自动签名重新跑一遍，把所有参与的 target 都装到设备或模拟器上。

### 3.3 读写共享数据的三种方式

**方式一：共享配置（UserDefaults）**，适合小体积的键值数据：

```swift
let defaults = UserDefaults(suiteName: "group.com.example.myapp")
defaults.set("hello", forKey: "greeting")   // 写
let value = defaults.string(forKey: "greeting")  // 读
```

**方式二：共享目录**，适合文件和数据库：

```swift
guard let containerURL = FileManager.default.containerURL(
    forSecurityApplicationGroupIdentifier: "group.com.example.myapp") else {
    return  // 组名写错或没开能力时这里是 nil
}
let fileURL = containerURL.appendingPathComponent("shared.json")
try Data("hello".utf8).write(to: fileURL)
```

**方式三：后台下载直接落盘**。给后台 `URLSession` 配置的 `sharedContainerIdentifier` 属性设成组名，下载的文件就直接存进共享容器。

### 3.4 顺带共享钥匙串

App Group 的组名可以直接当钥匙串访问组（Keychain Access Group）用，不需要再额外添加 Keychain Sharing 能力。两个 App 都在同一个 App Group 里，就能互相读写以这个组名存储的钥匙串条目。

一个钥匙串条目永远只属于一个访问组，而一个 App 可以同时属于多个组。

### 3.5 Widget 改了数据不刷新

主 App 往共享容器写了新数据，Widget 不会自动知道。写完之后调用一下：

```swift
import WidgetKit
WidgetCenter.shared.reloadAllTimelines()   // 告诉系统：Widget 该刷新了
```

具体什么时候真的刷新由系统决定，App 不能强制立刻刷。

---

## 四、用户亲自经手的通道

不同公司的 App 之间，或者你根本不知道对方是谁，就只能让用户来递东西。

### 4.1 剪贴板

剪贴板（Pasteboard）是系统级的复制粘贴中转站。A 里复制，B 里读取，通过 `UIPasteboard.general` 访问。

因为它谁都能读，苹果加了两道提醒：

- **iOS 14 起**：App 在用户没有明确操作的情况下读取别的 App 写入的内容，屏幕顶部会出现提示横幅
- **iOS 16 起**：同样情况下系统会直接弹出"允许粘贴"的确认框，用户点了允许才能读

有三种做法不会触发这些提醒：用户从编辑菜单里点"粘贴"、用户按键盘快捷键 Command-V、或者你使用系统提供的粘贴按钮控件 `UIPasteControl`。

另外，只是检查剪贴板里有没有某种类型的内容，不会触发提示：

```swift
if UIPasteboard.general.hasStrings {   // 只判断有没有，不读内容
    // 可以决定要不要显示"粘贴"按钮
}
```

同一团队的 App 之间可以用自定义命名剪贴板（通过 `UIPasteboard(name:create:)` 创建），只有相同 Team ID 的 App 能访问。

### 4.2 文件选择器

文件选择器（Document Picker）是系统弹出的文件挑选界面，用 `UIDocumentPickerViewController` 展示。用户在里面选中某个文件，系统就只放行这一个文件的访问权限。

适合的场景：让用户从"文件"App、iCloud 云盘或者别的 App 共享出来的目录里挑一个文件进来。

### 4.3 分享扩展

分享扩展（Share Extension）是一个独立的小模块，挂在系统的分享菜单里。用户在 A App 里点"分享"，选你的扩展，内容就交给了你。

扩展收到数据后，通常通过 App Group 转交给主 App 处理。所以分享扩展几乎总是和 App Group 搭配使用。

### 4.4 URL Scheme 和 Universal Link

URL Scheme（自定义协议头，比如 `myapp://detail?id=1`）和通用链接（Universal Link，普通 https 链接直接打开 App）做的是"带着参数跳转"。

它们不能读对方的数据，也不能传大文件，只能把一小段参数交给对方，由对方决定怎么处理。

### 4.5 系统权限数据

相册、通讯录、日历、定位、健康数据这些属于用户本人，由系统统一看管。App 在 `Info.plist` 里声明用途，第一次访问时系统弹授权框，用户同意后才能读。

这些数据的所有者是用户，不是某个 App，所以不受 App 之间沙箱的限制。

---

## 五、选型与落地全流程（SOP）

> 这一节是执行线，前面几节是知识点。

### 5.0 全景步骤总览（收藏这张）

```
第 0 步 [确认两个 App 是不是同一个开发者账号] → 第 1 步 [自家 App：配置 App Group]
→ 第 2 步 [选择共享方式：配置 / 文件 / 钥匙串] → 第 3 步 [别家 App：选用户经手的通道]
→ 第 4 步 [实现并处理系统提示] → 第 5 步 [两个 App 都装上真机验证]
```

### 5.1 第 0 步：确认是不是同一个开发者账号

前提是有一个 Apple 开发者账号：App Group 需要在账号下注册，免费账号可以在本机调试，上架需要付费账号（价格以[官方页面](https://developer.apple.com/programs/)为准）。

问自己：这两个 App 的 Team ID 一样吗？

- 一样（自家的多个 App，或者主 App 和 Widget、扩展）：走第 1、2 步
- 不一样，或者根本不认识对方：直接跳到第 3 步

### 5.2 第 1 步：配置 App Group

按 3.2 的四步操作。入口是 Xcode → target → Signing & Capabilities → `+ Capability` → App Groups。

完成后能在 target 的授权文件里看到 `com.apple.security.application-groups` 这一项，值是你填的组名。

### 5.3 第 2 步：选择共享方式

| 要共享的东西 | 用哪个 |
|---|---|
| 少量设置项、标志位 | `UserDefaults(suiteName:)` |
| 文件、图片、SQLite 数据库 | `containerURL(forSecurityApplicationGroupIdentifier:)` |
| 登录 token、密码 | 钥匙串，访问组用 App Group 的组名 |
| 后台下载的文件 | `URLSessionConfiguration.sharedContainerIdentifier` |

### 5.4 第 3 步：别家 App，选用户经手的通道

| 场景 | 用哪个 |
|---|---|
| 用户从别的 App 复制了一段内容 | 通用剪贴板，优先用 `UIPasteControl` 避免弹窗 |
| 用户要导入一个文件 | `UIDocumentPickerViewController` |
| 希望用户在别的 App 里点"分享"发给你 | 分享扩展 |
| 只是需要跳转并带少量参数 | URL Scheme 或 Universal Link |

### 5.5 第 4 步：实现并处理系统提示

用到剪贴板就换成 `UIPasteControl`；用到相册等系统数据就在 `Info.plist` 里补上用途说明，否则会直接闪退。

### 5.6 第 5 步：两个 App 都装上真机验证

主 App 写入 → 另一个 App 或 Widget 读取。两边都要用更新后的描述文件重新签名安装，只装一边会读不到。

---

## 六、常见报错与排查

> 共同规律：App Group 的问题九成出在"配置没同步到签名"，剪贴板的问题九成是"系统提示没处理"。

### 6.1 事故一：拿到的共享目录是 nil

现象是 `containerURL(forSecurityApplicationGroupIdentifier:)` 返回 `nil`，或者 `UserDefaults(suiteName:)` 读出来全是空。

**原理（新手版）**：系统不认识你传的这个组名。要么是字符串拼错了，要么是这个 target 根本没添加 App Groups 能力，要么是添加了但没勾选这个组。

**怎么办**（按推荐顺序）：
1. 对照 Xcode 里 App Groups 列表中的名字，逐字符检查代码里的组名
2. 确认**当前这个 target**（不只是主 App）已经添加了能力并勾选了组
3. 删除设备上的 App，重新签名安装

**预防**：把组名定义成一个常量，所有 target 共用，不要各写各的。

### 6.2 事故二：读写共享文件时报没有权限

现象是读写共享目录下的文件失败，错误信息类似 `The file "xxx" couldn't be opened because you don't have permission to view it. Error Code: 257`。

**原理（新手版）**：App Group 的授权是写在签名里的，签名又必须和描述文件对得上。描述文件是在添加能力之前生成的，里面没有这个组，系统就不放行。

**怎么办**（按推荐顺序）：
1. Xcode → target → Signing & Capabilities，关掉再打开 Automatically manage signing，让描述文件重新生成
2. 把所有相关的 target 全部删除重装
3. 前两步都无效时，可以重启设备再试：开发者论坛上有开发者反馈，线上用户遇到同样报错后，重启设备问题就消失（属于个人经验，苹果未给出官方结论）

**预防**：每次增删能力之后，都让所有 target 重新签名安装一遍。

### 6.3 事故三：一读剪贴板就弹"允许粘贴"

现象是 App 启动或进入某个页面时，系统弹出粘贴确认框，用户没点任何粘贴操作。

**原理（新手版）**：iOS 16 起，读取别的 App 写入的剪贴板内容需要用户确认。代码在后台偷偷读了，系统就拦下来问用户。

**怎么办**（按推荐顺序）：
1. 把读取逻辑挪到用户主动触发的时候，比如点击"粘贴"按钮
2. 把自定义的粘贴按钮换成 `UIPasteControl`，系统确认按钮可见且被点击后才放行
3. 只需要判断有没有内容时，用 `hasStrings` 这类属性，不读具体值

**预防**：不要在 `viewDidLoad`、`applicationDidBecomeActive` 这类生命周期里读剪贴板。

### 6.4 事故四：Widget 显示的数据一直是旧的

现象是主 App 已经更新了共享数据，Widget 上还是老内容。

**原理（新手版）**：Widget 是独立进程，它只在自己被系统要求刷新的时候才去读数据。主 App 写了数据但没通知，系统不知道该刷新。

**怎么办**：
1. 确认主 App 写完之后调用了 `WidgetCenter.shared.reloadAllTimelines()`
2. 确认 Widget 的 target 勾选了同一个 App Group
3. 确认两边用的组名字符串完全一致

**预防**：把"写数据"和"通知刷新"封装在同一个方法里，避免漏调。

### 6.5 事故五：直接拼路径读别的 App 的目录

现象是自己拼接了一个看起来像别的 App 容器的路径去读，返回权限错误。

**原理（新手版）**：沙箱在系统内核层面生效，路径对了也没用。

**怎么办**：放弃这条路。按第五章的 SOP 重新选一个合法通道。

**预防**：设计功能时先确认数据归属，别家的数据只能通过用户经手。

---

## 七、高频速查表

**通道选择**

```
① 两个 App 是同一个 Team ID 吗？
   是   → App Group（文件/配置）或钥匙串（敏感小数据）
   否   → 往下
② 数据量小且用户愿意复制？      → 剪贴板 + UIPasteControl
③ 是文件？                      → UIDocumentPickerViewController
④ 希望从对方 App 里主动发出来？ → 分享扩展
⑤ 只是跳转带参数？              → URL Scheme / Universal Link
```

**App Group 相关 API 对照**

| 需求 | API |
|---|---|
| 读写共享配置 | `UserDefaults(suiteName:)` |
| 拿到共享目录 | `FileManager.default.containerURL(forSecurityApplicationGroupIdentifier:)` |
| 后台下载存进共享目录 | `URLSessionConfiguration.sharedContainerIdentifier` |
| 通知 Widget 刷新 | `WidgetCenter.shared.reloadAllTimelines()` |
| 共享钥匙串条目 | 以 App Group 组名作为访问组名 |

**授权文件里的关键字段**：`com.apple.security.application-groups`，值是一个组名数组。

---

## 附录：实操入口地图

| 要做的事 | 位置 | 操作说明 |
|---|---|---|
| 添加 App Groups 能力 | Xcode → target → Signing & Capabilities → `+ Capability` → App Groups | 每个参与的 target 都要加 |
| 新建或勾选组 | App Groups 区域的 `+` 和复选框 | 组名以 `group.` 开头 |
| 查看授权文件 | 项目导航器 → `xxx.entitlements` | 确认组名已写入 |
| 重新生成描述文件 | Signing & Capabilities → 切换 Automatically manage signing | 增删能力后都要做 |
| 注册 App Group（手动） | 开发者后台 → Identifiers → App Groups | 通常 Xcode 自动完成 |
| 配置用途说明 | target → Info → Custom iOS Target Properties | 访问相册等系统数据前必填 |

**排障"动手顺序"速查**（收藏）：

```
① 组名逐字符对一遍：代码、授权文件、Xcode 列表三处一致
② 每个参与 target 都勾选了组？
③ 描述文件重新生成、所有 target 删除重装
④ 还不行 → 重启设备再试
```

---

## 官方与参考链接

- [Configuring app groups - Apple 官方](https://developer.apple.com/documentation/xcode/configuring-app-groups)（以官方为准）
- [Sharing access to keychain items among a collection of apps - Apple 官方](https://developer.apple.com/documentation/security/sharing-access-to-keychain-items-among-a-collection-of-apps)
- [UIPasteboard - Apple 官方](https://developer.apple.com/documentation/uikit/uipasteboard)
- [What's new in privacy (WWDC22) - Apple 官方](https://developer.apple.com/videos/play/wwdc2022/10096/)
- [Sharing UserDefaults with widgets - Apple 开发者论坛](https://developer.apple.com/forums/thread/651799)
- [AppGroup intermittent permission errors - Apple 开发者论坛](https://developer.apple.com/forums/thread/771067)
