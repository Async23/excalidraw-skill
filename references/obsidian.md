# Obsidian Excalidraw `.excalidraw.md`

这是 Obsidian Excalidraw 插件的 Markdown 文件，不是把标准 `.excalidraw` JSON 改扩展名。它通常包含 frontmatter、`# Excalidraw Data`、`## Text Elements`、可选的元素链接段落，以及 `## Drawing` 中的 `json` 或 `compressed-json` 代码块。插件保存的文件常用压缩 Drawing。先读取目标文件的实际结构，以它为准。

## 定位与读取

在提供官方 Obsidian CLI 的环境中，明确指定 Vault 和相对路径，例如：

```sh
obsidian vault=Tech read path='Excalidraw/example.excalidraw.md'
```

通用写法为 `obsidian vault=<Vault名> read path=<Vault内相对路径>`；宿主的 Vault 映射与编辑规则优先。编辑已有图时，同时读取磁盘文件和插件当前打开的场景（如果有）；写入前重新读取磁盘，确认其未被插件或其他代理改动。对尚未保存的插件画布改动，应先处理其保存状态，避免磁盘写入随后被覆盖。

`obsidian vault=<Vault名> eval code='<JavaScript>'` 可在插件上下文做只读检查和计算。先探测 `ExcalidrawLib`、`ExcalidrawAutomate` 及所需方法是否存在。当前插件通常提供：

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

现有笔记若用 `compressed-json`，可从 Drawing 代码块取出内容，先移除其中的空白，再交给插件现成的 `ExcalidrawAutomate.decompressFromBase64(packed.replace(/\s/g, ""))`。为查看参照图的样式，只返回少量元素的字体、颜色和尺寸统计即可。使用插件或现成的 Excalidraw 导入器解压；无需研究或重写压缩算法。

## 修改插件文件

1. 从现有 Drawing 解出场景；按同一文件的元素结构创建或修改元素。新 ID 唯一，保留已有元素 ID、`boundElements`、`containerId`、箭头绑定、图片 `files`、链接和非目标字段。复制元素时也更新版本/随机标识，避免与原元素碰撞。
2. 对新文字同时维护 `text`、`originalText`、`rawText`（如有）、绑定关系和 `## Text Elements` 中的块引用。新增文本 ID 选用不超过 8 位的字母、数字或连字符；`^块引用` 必须与该文字元素 ID 对应。已有块 ID 原样保留，避免破坏其他笔记对它的引用。
3. 保留原有 frontmatter、`## Element Links` 等可选段落及插件配置；只更新本次修改对应的 Text Elements 和 Drawing。需要生成压缩块时，调用插件现成的 `ExcalidrawAutomate.compressToBase64(JSON.stringify(scene))`。
4. 用宿主允许的原生文件编辑方式写入 Markdown。写前再次比较原文件，防止覆盖并发修改；不要用通用导出器整体覆盖已有笔记。新建双格式图时，可通过 `excalidraw-canvas export --out draft.excalidraw.md` 生成包装草稿，再按宿主规则把内容写入 Vault；这个导出器通常生成 `json` Drawing。**导出后比较 Drawing 场景与标准源文件**：实测该 CLI 可能把 `appState.viewBackgroundColor` 从暖白改成白色，并把矩形 `roundness` 从直角改成圆角。若要两份图外观一致，在草稿中恢复源场景的视觉字段或以源场景替换 Drawing JSON，同时核对 Text Elements 的块 ID 是否仍与源场景一致。已有文件仍以原件为准。

新文件的 `json` Drawing 已足够让插件正常加载。已有压缩文件沿用其原格式；生成压缩块时直接调用插件 API。不要通过手工转录大段 Base64 来换取格式表面一致，除非宿主工具确实只能这样写入，且写后逐项核对解压结果。

Obsidian 中的可点击元素既可能使用元素的 `link` 字段，也可能依赖 Text Elements / Element Links 中的插件语法。复用现有图的链接表达，新增后检查目标路径与点击行为。只验证“文字看起来像链接”不够。

## 两轮验证

保存前，用 `ExcalidrawLib.exportToBlob({elements, appState, files, mimeType: "image/png", exportPadding: 35})` 或等价渲染器预览候选场景。检查文字四边留白、框间距、箭头是否经过无关框、主题色是否一致；可再检查元素数量和绑定引用是否指向存在的 ID。

保存后按精确路径用 Obsidian CLI `read` 回读，确认 frontmatter、Text Elements、Drawing、链接和其他原有段落仍在。再让插件打开**保存后的文件**，从它实际加载的 `excalidrawAPI.getSceneElements()` 核对元素与文字，导出或截图检查真实画面。若插件重写了块 ID、自动布局或覆盖了修改，以插件加载结果为准继续修正，直到文件与画面一致。
