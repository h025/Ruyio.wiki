# SDK 与界面参考

插件通过 `RuyioPluginSDK`（Ruyio 源码 `Packages/RuyioKit`）编写。`import RuyioPluginSDK` 会同时引入 `RuyioCore` 和 `RuyioProtocol` 中的类型。SDK 版本目前标记为 `1.0.0-experimental`，接口可能随 Ruyio 更新调整。

入口只有一行：

```swift
PluginRuntime.run(MyPlugin.self)
```

`run` 会读取 App 内的 `manifest.json`，把标准输入输出改作与 Ruyio 通信的通道（`print` 不会显示），然后进入运行循环，Ruyio 关闭连接时退出。

## 插件协议 `RuyioPlugin`

| 方法 | 何时调用 | 默认实现 |
|---|---|---|
| `init(context:)` | 进程启动时 | 必须实现 |
| `start()` | 握手完成后（仅普通模式），在后台任务中调用 | 空 |
| `perform(_:execution:operation:)` | 执行动作 | 必须实现 |
| `openView(_:)` | 打开视图 | 抛出“未提供该视图” |
| `handleViewEvent(_:)` | 视图里的交互 | 返回不更新 |
| `closeView(_:)` | 视图关闭 | 空 |
| `dynamicItems(provider:)` | 请求 Finder 动态子项 | 空列表 |
| `localeChanged(_:)` | 界面语言切换 | 空 |
| `settingsChanged(_:)` | 宿主保存了插件设置 | 空 |
| `migrateData(_:)` / `checkHealth(_:)` | 数据格式升级时（见“数据迁移”） | 未变化或全新数据时通过，否则报错 |
| `shutdown()` | 退出前，应在 2 秒内完成 | 空 |

`perform` 抛出的错误会被转成失败结果：`RuyioError` 原样返回，其他错误变成 `action.failed`；任务被取消（超时或用户取消）时结果为“已取消”。

## 上下文 `PluginContext`

| 成员 | 说明 |
|---|---|
| `manifest`、`pluginID` | 清单和 ID |
| `locale`、`isChinese` | 当前界面语言（`zh-Hans` 或 `en`），切换时自动更新 |
| `localized(key, fallback)` | 从清单的 `localizations` 取文字 |
| `runtimeMode` | `normal`、`migration`、`health` |
| `settings` | 宿主推送的插件设置（初始为空，`settingsChanged` 时更新） |
| `storage` | 插件自己的存储，见“存储” |
| `capabilities` | 请 Ruyio 代办的系统能力，见“宿主能力” |
| `updateView(_:)` | 主动刷新当前打开的视图（`revision` 必须更大） |
| `publishStatus(_:)` | 发布状态，显示在菜单栏（每 0.25 秒最多一次） |
| `publishDynamicItems(_:)` | 发布 Finder 动态子项 |
| `reportProgress(_:execution:)` | 上报进度（当前界面还不显示） |

## 动作

`perform` 收到 `ActionInvocation`：

| 字段 | 说明 |
|---|---|
| `actionID` | 清单中的动作 `id` |
| `entry` | 从哪个入口触发：`commandPalette`、`globalHotkey`、`finderContextMenu`、`menuBar`（从视图触发时为空） |
| `parameters` | `requestInput` 表单提交的值 |
| `finder` | Finder 触发时：`targetDirectory`、`selection`（`FileRef` 数组）、`dynamicItemID` |
| `viewID`、`itemID` | 从视图触发时 |
| `locale` | 当前语言 |

返回 `ActionResult`：

```swift
return .succeeded()                                  // 什么都不显示
return .succeeded(.notice("已完成"))                  // 显示一条提示
return .succeeded(.openView("history"))              // 打开视图
return .succeeded(.revealFiles([path]))              // 在 Finder 中显示（仅限本插件通过 Ruyio 写入的文件，最多 64 个）
return .succeeded(.requestInput(FormSpec(...)))      // 先让用户填表，提交后带着 parameters 再次调用 perform
return .failed(RuyioError(.actionFailed, diagnostic: "…"))
```

- **超时**：普通动作 10 秒，`hasSideEffects` 的动作 120 秒。超时后 Ruyio 取消任务（`Task.isCancelled`），请及时结束。
- **文件引用 `FileRef`**：只是 Ruyio 发给本次动作的一次性凭证（600 秒、最多 64 次使用、绑定插件和本次执行），里面的 `path` 仅供显示，插件不能凭路径直接访问文件；要读写请用宿主能力。

## 宿主能力 `context.capabilities`

| 方法 | 需要权限 | 说明 |
|---|---|---|
| `writeClipboard(ClipboardWriteRequest)` | `clipboard.write` | 1–1000 个条目，每个条目若干表示（`type` + `text` 或 `blobID`）。类型须以 `public.`、`com.apple.`、`org.nspasteboard.`、`app.ruyio.`、`Apple `、`NeXT ` 开头；`public.file-url` 必须指向存在的本地文件。返回新的 `changeCount`。`originToken` 是你自定义的标记，可用来识别自己写入的内容 |
| `openWebLink(_ url:)` | `apps.open` | 只允许 `http`/`https`，不含用户名密码，最长 4096 字符 |
| `openTerminal(directories:)` | `apps.open` | 参数是 `FileRef`；文件会换成所在文件夹；一次打开多个窗口前 Ruyio 会请用户确认 |
| `openInConfiguredApplication(role:targets:)` | `apps.open` | `role` 目前只有 `"editor"`；第一次使用时由用户选择 App |
| `writeFiles(_:operation:)` | `files.write` | 见下文；`operation` 用动作收到的 `operation`（保证重试不会重复写入），超时 120 秒 |
| `reveal(paths:)` | `apps.open` | 在 Finder 中显示本插件通过 Ruyio 写入过的文件 |
| `captureScreen(execution:)` | `screen.capture` | 让用户用系统界面框选截图；只能在本插件正在执行的动作中调用（传入 `perform` 收到的 `execution`），动作应标 `hasSideEffects`。用户按 Esc 时抛出 `action.cancelled`。返回 `ScreenCaptureReply`：PNG 已存入本插件存储的 `blobID`、像素宽高、`scale`（每点像素数） |
| `pinImage(blobID:scale:)` | `windows.pin` | 把本插件存储中的图片钉在屏幕上；`scale` 为 1–4，图片不超过 16 MiB。图片在独立的沙盒进程中解码。钉的是刚用 `captureScreen` 截的图时，出现在截图的原位置，否则在鼠标附近 |
| `toggleHiddenFiles()` | `apps.open` | 目前只提示用户用 ⇧⌘. 切换 |

在 `migration`、`health` 模式下所有能力都不可用。

### 写文件 `FileWriteRequest`

```swift
FileWriteRequest(
    directory: fileRef,                 // 必须是 Ruyio 发来的文件夹引用，如 invocation.finder?.targetDirectory
    items: [FileWriteItem(fileName: "Note.txt", source: .text("内容"))],
    conflictPolicy: .ask,               // ask / keepBoth / replace / skip / fail
    revealAfterWrite: true)
```

`source` 可以是 `.text(String)`、`.blob(blobID)`（本插件存储中的 blob）、`.copyOf(FileRef)` 或 `.empty`。写入是原子的；`ask` 时由 Ruyio 询问用户如何处理重名。每个文件的结果在 `FileWriteReply.outcomes` 中（`written`、`skipped`、`failed`、`conflict`、`cancelled`），写成功的文件可以用 `reveal` 显示。在桌面空白处右键触发时，新文件会被放到点击位置。

## 存储 `context.storage`

每个插件有自己的数据库（SQLite），按插件身份隔离；开发者插件的数据单独存放。

### 文档

```swift
try await context.storage.put(StoredDocument(
    collection: "notes", id: "n1",
    body: ["text": "你好", "pinned": true],     // 任意 JSON
    fields: ["kind": "text"],                   // 可筛选的字段（标量）
    searchText: "你好",                          // 参与全文搜索的文字
    sortKey: Date().timeIntervalSince1970,      // 排序键
    blobIDs: [blobID]))                         // 引用的 blob，有引用才不会被清理
let doc = try await context.storage.get(collection: "notes", id: "n1")
try await context.storage.delete(collection: "notes", id: "n1")
try await context.storage.batch([.put(doc), .delete(StorageKey(collection: "notes", id: "old"))])  // 一个事务
```

### 查询

```swift
let page = try await context.storage.query(StorageQuery(
    collection: "notes",
    filters: [StorageFilter(field: "kind", value: "text")],   // 多个条件为“且”
    search: "关键词",
    limit: 50,                 // 1–200
    cursor: previous?.nextCursor,
    ascending: false))         // 默认按 sortKey、id 降序
```

- 筛选运算：`equals`、`notEquals`（也匹配没有该字段的文档）、`lessThan`、`greaterThan`、`isNull`（字段缺失或为 null）、`isNotNull`；`equals null` 永远不匹配，请用 `isNull`。
- 全文搜索：3 个字符及以上用三元组索引（中文可用），1–2 个字符时逐条扫描；不区分大小写和全半角。
- `count(_:)` 返回匹配数量；`usage()` 返回文档数、占用字节和配额。

### Blob（二进制数据）

```swift
let blobID = try await context.storage.putBlob(pngData)     // 自动分块上传
let data = try await context.storage.getBlob(blobID)        // 默认最多读 64 MiB
```

没有被任何文档的 `blobIDs` 引用、且创建超过 600 秒的 blob 会被自动清理。要保留 blob，就把它的 ID 写进某个文档的 `blobIDs`。

### 限制

| 项目 | 上限 |
|---|---|
| 单个文档（编码后） | 512 KiB |
| 每个文档的 `fields` | 32 个；字段名 ≤128 字节；字符串值 ≤4096 字节；只能是字符串、数字、布尔或 null |
| `collection` | ≤64 字符 |
| 文档 `id` | ≤256 字符 |
| `body` 嵌套深度 | ≤32 |
| 每次查询返回 | ≤200 条且 ≤768 KiB |
| 每个插件的文档数 | 100,000 |
| 每个插件的总配额（文档 + blob） | 1.25 GiB |
| 单个 blob | ≤128 MiB |

在 `health` 模式下存储只读。

## 界面描述

视图由插件返回的 `ViewDocument` 描述，Ruyio 用原生控件绘制：

```swift
ViewDocument(viewID: "history", revision: n, title: "标题", root: node)
```

`revision` 每次都要增大；比当前显示的更旧的文档会被丢弃。

### 节点 `UINode`

| 节点 | 内容 |
|---|---|
| `.stack(StackSpec)` | 竖排（默认）或横排的子节点 |
| `.text(TextSpec)` | 文字，样式 `title`、`headline`、`body`、`secondary`、`caption`、`monospaced` |
| `.markdown(String)` | 行内 Markdown（链接不可点击） |
| `.code(String)` | 等宽代码文字 |
| `.json(String)` | JSON 文本，由 Ruyio 显示成可折叠的层级视图并着色，保留键顺序，自带查找（⌘F）、拷贝值 / 路径；被截断的 JSON 也能显示，不是 JSON 的文本按缩进文本显示 |
| `.image(ImageSpec)` | 本插件存储中的图片（内嵌显示用 `blobID`，≤8 MiB；PNG/JPEG/TIFF/HEIC），需提供 `accessibilityLabel`；0.0.8 新增可选 `originalBlobID`，见下文 |
| `.keyValue([KeyValueRow])` | 键值对列表 |
| `.form(FormSpec)` | 表单，见下文 |
| `.list(ListSpec)` | 列表 |
| `.collection(CollectionSpec)` | 搜索框 + 筛选 + 列表 + 预览 + 底部按钮 + 横幅 + 撤销提示 |
| `.empty(EmptySpec)` | 空状态（标题、说明、可选按钮） |
| `.error(ErrorSpec)` | 错误状态 |
| `.progress(ProgressSpec)` | 进度（`fraction` 为空时不确定进度；`cancellable` 时用户可取消，收到 `.cancel` 事件） |
| `.loading` | 加载中 |

### 放大预览与原图引用（0.0.8 起）

本节能力从 **Ruyio 0.0.8** 开始提供，需要使用包含下列字段的新版 SDK 编译。插件若依赖放大入口，请将 `minimumHostVersion` 设为 `0.0.8` 或更高；0.0.7 及更早版本仍仅提供内嵌显示。

在 `placement: "overlay"` 的浮动面板中，宿主为 `.json` 添加双向外箭头，为 `.image` 添加可点击的整张预览图和右上角双向外箭头。JSON 的缩进文本回退视图也保留入口。插件不需要为此声明 `ItemAction`、全局快捷键或额外权限；打开、缩放、查找和关闭由宿主处理，不产生额外的插件 `ViewEvent`。设置页或其他展示位置不保证提供此入口。

```swift
let previewNode: UINode = .image(ImageSpec(
    blobID: thumbnailBlobID,
    pixelWidth: 4000,
    pixelHeight: 3000,
    accessibilityLabel: "Screenshot",
    originalBlobID: originalBlobID))
```

| 字段 / 路径 | 行为 |
|---|---|
| `blobID` | 必填，本插件存储里的预览图；内嵌显示仍只读取它，最多 8 MiB，解码长边最多 1024 像素 |
| `originalBlobID` | 可选，本插件存储里的原图；放大时优先读取它，未提供时读取 `blobID`。不能填远程 URL 或其他插件的 blob ID |
| `pixelWidth` / `pixelHeight` | 可选，建议提供原图像素尺寸，用于计算 100% 显示大小；宿主保持解码后的宽高比和 EXIF 方向，按当前屏幕缩放换算显示尺寸。缺失或非正数时使用解码结果尺寸 |
| 放大图片读取 | 每次最多 16 MiB，源图最多 4000 万像素，解码长边最多 4096 像素；显示 100% 或更大倍率不表示恢复了超过此分辨率的细节。大图不写入内嵌缩略图缓存 |
| 原图读取失败 | 若 `originalBlobID` 与 `blobID` 不同，尝试读取 `blobID`；成功时提示“原图不可用，正在显示预览图”，两者都失败则显示“无法加载图片” |

`originalBlobID` 的默认值是 `nil`，旧插件未包含这个字段的 payload 仍可解码并使用 `blobID`。旧宿主会忽略未知字段，继续显示 `blobID`，因此必须保留能独立显示的预览图；新增字段本身不会让旧宿主获得放大功能。

预览图和原图都需要写进持久化文档的 `blobIDs`。仅在 `ImageSpec` 中传递 ID、或打开了放大窗口，不会自动创建存储引用，也不会阻止未被文档引用的 blob 被清理。

窗口行为由宿主统一提供：

- 只保留一个伴随当前浮动面板的放大窗口。打开时保存 JSON 文本或 `ImageSpec` 的快照，不跟随后续 `ViewDocument` 或列表选择变化；再次点击放大入口会替换这个窗口的内容。原面板保留，原粘贴目标不变。
- 图片默认适合窗口且不超过 100%；按钮、滑块和捏合支持 5%–400% 的手动缩放，另有“适合窗口”和“100%”，支持横纵滚动。
- JSON 复用内嵌渲染器和现有数据截断 / 层级限制，层级视图使用独立的搜索状态，缩进文本回退视图可选择和复制文字。⌘F 聚焦层级视图的搜索框；搜索框有焦点且非空时 Esc 先清空，再按关闭；其他情况下 Esc 直接关闭。⌘W 或标题栏关闭按钮直接关闭并将焦点还给原面板。输入法正在组字时，相关按键优先交给输入法。
- 两个窗口之间切换焦点不会关闭；焦点移到两者之外会一起关闭，宿主确认对话框或系统模态窗口期间例外。关闭源面板也会关闭放大窗口。

### 列表与集合

- `ListItem`：`id`、`title`、`subtitle`、`detail`、`symbol`、`thumbnailBlobID`、`isDisabled`、`isFavorite`、`accessibilityLabel`、`actions`
- `ItemAction`：`id`、`title`、`shortcut`、`symbol`、`isDestructive`、`isDefault`。快捷键与清单格式相同，如 `"return"`、`"option+return"`、`"command+d"`、`"command+delete"`；除 `return` 外必须带修饰键。默认操作（`isDefault`）也响应双击
  - `id` 以 `host.` 开头的操作由 Ruyio 自己处理，不发给插件：`host.open-plugin-settings` 关闭面板并打开本插件的“插件设置…”（需要声明 `settings` 视图）；`host.open-privacy-settings` 打开“系统设置”里允许读取剪贴板的隐私页。
- `ListSpec`：`items`、`selection`、`nextCursor`（有值时滚动到底部会发送 `loadNextPage`）、`empty`
- 文字优先：面板里有选中的文字（预览或搜索框）时，⌘C / ⌘X / ⌘V / ⌘A 先作用于文字，没有可作用的文字时才触发同样快捷键的条目操作。
- `CollectionSpec`：`searchText`、`searchPlaceholder`、`filters`（分段控件）、`selectedFilter`、`list`、`preview`（选中条目的预览节点）、`footerActions`、`banner`（`info`/`warning`/`critical` 横幅，可带按钮）、`undo`（撤销提示，⌘Z 触发，到 `expiresAt` 为止）

### 表单

`FormSpec(fields:submitTitle:footnote:)`；`FieldSpec` 的 `kind`：

| kind | 值类型 |
|---|---|
| `textField` | 字符串（只有它的 `isRequired` 会阻止提交；`selectsBaseName` 预选文件名主体部分） |
| `textEditor` | 字符串（等宽、多行） |
| `toggle` | 布尔 |
| `picker` | 选项 `id`（`options`） |
| `slider` | 数字（`minimum`/`maximum`，默认 0–1） |
| `stepper` | 整数（默认 0–1,000,000，步长 1） |
| `fileChooser`、`directoryChooser` | 路径字符串 |
| `applicationChooser` | Bundle ID |

`error` 显示字段旁的错误提示，`help` 显示说明。提交时发送 `.submit(值字典)`。

### 事件 `ViewEvent`

`searchChanged(text)`（输入停顿 150 毫秒后发送）、`filterChanged(id)`、`selectionChanged(itemID)`、`invoke(actionID, itemID)`（条目操作或底部按钮）、`submit(values)`、`loadNextPage(cursor)`、`undo(token)`、`cancel`。

### 回应 `ViewEventReply`

`ViewEventReply(document: 新文档或 nil, effect: …)`，`effect`：

| effect | 作用 |
|---|---|
| `.none` | 无 |
| `.close` | 关闭视图 |
| `.notice(text)` | 显示提示 |
| `.confirm(ConfirmSpec)` | 由 Ruyio 弹出确认框（会注明来自哪个插件），用户确认后发送 `invoke(confirmActionID, nil)` |
| `.closeAndPaste(plainText:autoPaste:)` | 关闭视图并把剪贴板内容粘贴回原 App（需要 `paste.automatic` 和用户授予的辅助功能权限，否则只复制） |

### 限制

单个文档最多 500 个节点、嵌套 12 层（列表条目、表单字段、键值行都计入）；列表首屏建议 50 条，更多用 `nextCursor` 分页。超出限制的文档会被拒绝。

## 设置

声明一个 `placement` 为 `settings` 的视图，它会出现在插件详情页的“插件设置…”里（插件启用时）。通常返回一个 `.form`，在 `handleViewEvent` 的 `.submit` 中保存（例如存进自己的存储），返回 `.notice("设置已保存")`。

## 状态与 Finder 动态子项

```swift
context.publishStatus(PluginStatusReport(captureState: .recording, statusText: "正在记录"))
context.publishDynamicItems(DynamicItemsReport(provider: "recentItems",
    items: [.init(id: "r1", title: "文本 · 10:32", kind: "text")], clipboardKinds: ["text"]))
```

- 状态的 `statusText` 显示在菜单栏插件分组中；`captureState` 为 `userPaused` 时图标带暂停标记，`blockedBySystem`/`failed` 时带警告标记。
- 动态子项最多 5 项，标题最长 60 字符；只发布清单中声明过的 `childrenProvider`。

## 数据迁移

`storageSchemaVersion` 表示插件数据格式。更新插件时如果它变了：

1. Ruyio 停止插件，准备一份新的数据代：复制当前数据（`sourceSchemaVersion` 为旧版本号），或全新空数据（`sourceSchemaVersion` 为 0）；
2. 以 `migration` 模式启动新版本，调用 `migrateData(DataPreparationRequest)`，你在这里转换数据（可以读写存储，但不能调用宿主能力），限时 60 秒；
3. 以 `health` 模式启动，调用 `checkHealth(_:)`，存储只读，你检查转换结果，出错就抛出；
4. 任一步失败，Ruyio 回滚到旧版本和旧数据。

默认实现只接受“格式没变”或“全新数据”。改变了数据格式就必须同时实现 `migrateData` 和 `checkHealth`。

## 运行环境与限制

- **进程**：按需启动，空闲 30 秒后退出（打开的视图和执行中的动作会让它保持运行）；声明 `background` 的插件常驻。退出时先收到 `shutdown()`，2 秒后强制结束。插件崩溃不会被反复重启。
- **握手**：启动后 3 秒内要完成（本次 Ruyio 运行中首次启动该插件时为 15 秒）；`PluginRuntime.run` 会自动处理，`init` 里不要做耗时操作，放到 `start()`。
- **环境**：只有 `PATH=/usr/bin:/bin`、`LANG` 和 `RUYIO_PLUGIN=1`；标准错误被丢弃。
- **沙盒**：插件运行在 App 沙盒里，不能访问用户文件、不能启动其他程序。只有声明了 `network.client` 并带对应签名权限才能联网。
- **消息**：单条消息最大 1 MiB；同一方向最多 16 个并发请求。
- 插件**不应**自己打开窗口或菜单栏图标；需要的界面都通过界面描述交给 Ruyio。
