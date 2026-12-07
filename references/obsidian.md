# Obsidian Excalidraw `.excalidraw.md`

这是 Obsidian Excalidraw 插件的 Markdown 文件，不是把标准 `.excalidraw` JSON 改扩展名。它通常包含 frontmatter、`# Excalidraw Data`、`## Text Elements`、可选的元素链接段落，以及 `## Drawing` 中的 `json` 或 `compressed-json` 代码块。插件保存的文件常用压缩 Drawing。先读取目标文件的实际结构，以它为准。

## 定位与读取

在提供官方 Obsidian CLI 的环境中，明确指定 Vault 和相对路径（遵循宿主的 Vault 映射与单库约定，不擅自枚举或拉起无关 Vault）：

```sh
obsidian vault=<Vault名> read path='Excalidraw/example.excalidraw.md'
```

编辑已有图时，同时确认磁盘文件与插件当前打开视图的状态（`leaf.view.dirty`）；写入前确认未被插件或用户未保存改动冲突。对尚未保存的插件画布改动，先处理其保存状态，避免磁盘写入被内存视图反覆盖。

`obsidian vault=<Vault名> eval code='<JavaScript>'` 可在插件上下文调用 `ExcalidrawLib`、`ExcalidrawAutomate` 与当前视图 API（做文字测量、解压检查、链接校验以及对已打开画布的原子更新）。调用前先探测所需对象与方法是否存在。当前插件通常提供：

```js
const measured = ExcalidrawLib.measureText(
  label,
  ExcalidrawLib.getFontString(textElement),
  textElement.lineHeight
);
const width = Math.ceil(measured.width) + 44;  // 左右各 22
const height = Math.ceil(measured.height) + 24; // 上下各 12
```

先给长文字合理换行，再测量换行后的文字。默认将文字放在 `rect.x + 22`、`rect.y + 12`；检查右、下两侧也留足相同内边距。若宿主没有这些 API，使用实际字体渲染测量并在预览中校正，不靠字符数估算最终框宽。

现有笔记若用 `compressed-json`，**严禁将整段 Base64 原文读入模型上下文或由模型逐字转录**。可经脚本或 Obsidian `eval` 从 Drawing 代码块取出内容，移除空白后交给插件现成的 `ExcalidrawAutomate.decompressFromBase64(packed.replace(/\s/g, ""))`，只向模型返回结构化元素摘要、头尾段落或样式统计；无需研究或重写压缩算法。

## 修改插件文件

1. **场景构造与保留**：从现有 Drawing 或实时视图解出场景；按同一文件的元素结构创建或修改元素。新 ID 唯一，保留已有合法元素 ID、`boundElements`、`containerId`、箭头绑定、图片 `files`、链接和非目标字段。复制元素时同步更新 `version` / `versionNonce` / `updated`，避免与原元素碰撞。
2. **元素 ID 必须恰好 8 位（硬契约）**：Obsidian Excalidraw 插件解析 `## Text Elements`（正则 `/\s\^(.{8})[\n]+/g`）与 `## Element Links`（正则 `/^(.{8}):\s*(.*)$/gm`）时**强制匹配恰好 8 个字符**。所有新增文本元素与带链接元素的 ID **必须为恰好 8 位**的字母、数字或连字符（推荐全部新建元素统一 8 位，如 `^[A-Za-z0-9_-]{8}$`）；短于 8 位的 ID 会被解析器跳过，一旦文件后续出现 8 位 ID 会把前面全部文本吞并进单个方框造成画布错乱。对新文字同时维护 `text`、`originalText`、`rawText`（如有）、绑定关系与 `## Text Elements` 中一一对应的 `^<8位ID>`。已有合法 8 位块 ID 原样保留，避免破坏外部引用；修复含非法短 ID 的旧图时须同步更新场景内所有引用、Text Elements 与 Element Links。
3. **保留非目标段落**：保留原有 frontmatter、`## Element Links` 等可选段落及插件配置；只更新本次修改对应的 Text Elements、Element Links 和 Drawing。
4. **安全读写路径（按画布打开状态选择，禁止模型转录 Base64）**：
   - **画布已在 Obsidian 打开（优先）**：确认 `leaf.view.dirty === false` 后，通过 `excalidrawAPI.updateScene(...)` 更新场景，**同步更新 `leaf.view.excalidrawData.textElements`（`Map<id, { raw, parsed }>`）与 `elementLinks` 并清理已删元素的孤立键**，最后调用 `await leaf.view.forceSave(true)` 由插件原子完成压缩与落盘（避免 Text Elements 失步或手拼 Base64）。
   - **新建或文件未打开**：新建文件可直接用宿主原生文件编辑工具写入未压缩 `json` Drawing（插件打开后可正常加载并按配置自动接管）；编辑已有 `compressed-json` 文件时，通过插件 `ExcalidrawAutomate.compressToBase64(JSON.stringify(scene))` 配合 `app.vault.modify` 或本地脚本原子写入，避免将几万字符 Base64 灌入上下文或手工转录。配套的纯文本 Markdown 释义笔记仍严格用宿主原生文件编辑工具修改。
   - **双格式导出校验**：新建双格式图时，可通过 `excalidraw-canvas export --out draft.excalidraw.md` 生成包装草稿再写入 Vault（通常生成 `json` Drawing）。**导出后必须比对 Drawing 场景与标准源文件**：实测该 CLI 可能改写 `appState.viewBackgroundColor`（例如改成 `#ffffff`）和矩形 `roundness`，需按目标视觉契约恢复预期背景色（Obsidian 明暗自适应图保持 `"transparent"`，单浅色图按源场景）与 `roundness`，并核对 Text Elements 的 8 位块 ID 与源场景一致。已有文件仍以原件为准。

## 悬停释义卡与元素链接（短词画布模式）

框内保持极简短词、把详细解释外挂到配套笔记时，使用 Obsidian 原生的 **Element Links + `^block-id` 块引用** 组合：

- 在画布 frontmatter 设置 `excalidraw-link-prefix: ""` 与 `excalidraw-link-brackets: false`（覆写插件默认的前缀图标与 `[[...]]`，避免弄脏短词框）。
- 在目标图形元素上设置 `link: "[[<相对路径无后缀>#^<block-id>]]"`，并在 `## Element Links` 登记 `<8位元素ID>: [[<相对路径无后缀>#^<block-id>]]`；配套笔记用 `^block-id` 标注对应段落或 callout（如 `> [!info]`）。
- 若复用已有图中的内链表达（Text Elements 文本内链或 Element Links），沿用其方式。新增或修改链接后，须用 `app.metadataCache.getFirstLinkpathDest` 与 `app.metadataCache.getFileCache(file).blocks` 实测目标笔记与 `^block-id` 均可解析，不只验证“文字看起来像链接”。

## 两轮验证

保存前，用 `ExcalidrawLib.exportToBlob({elements, appState, files, mimeType: "image/png", exportPadding: 35})` 或等价渲染器预览候选场景；遵循宿主明暗自适应（如 `viewBackgroundColor: "transparent"`）的图同时检查浅色与深色渲染（`appState` 中分别传 `exportWithDarkMode: false` 与 `true`，并将透明底图叠加宿主实际浅色与深色背景合成核验文字对比度、无白底反色黑块）。检查文字四边留白、框间距、无重叠或误穿无关框的箭头、主题色与语义一致，并校验全部绑定引用指向存在且为 8 位的 ID。

保存后做两步收口核验：

1. **磁盘结构化回读**：通过只读命令或脚本核对 frontmatter、`## Text Elements`、`## Element Links` 完整、无空值或旧稿残留且 `## Drawing` 代码块闭合（不要把整段 `compressed-json` Base64 打印到上下文）。
2. **插件实景核验**：让插件打开或重载**保存后的文件**（确认 `dirty: false`，必要时自适应缩放居中方便查看），从 `excalidrawAPI.getSceneElements()` 核对元素数、ID 长度（全部为合法 8 位）、绑定关系与 `metadataCache` 链接解析，并导出保存后的渲染图目检真实画面。若插件重写了块 ID、自动布局或覆盖了修改，以插件加载结果为准继续修正，直到文件与画面一致。
