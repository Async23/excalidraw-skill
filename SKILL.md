---
name: excalidraw-skill
description: 绘制、修改和校验 Excalidraw 图。用户要求 Excalidraw、标准 .excalidraw 文件、Obsidian 中的 Excalidraw 或 .excalidraw.md 图时使用；同一个 skill 按目标格式选择画布与保存流程。
---

# Excalidraw

交付物是可继续编辑、能正确渲染的图，而不只是一个 JSON 文件。先确认目标是标准 `.excalidraw`，还是 Obsidian Excalidraw 插件的 `.excalidraw.md`。用户没有指定格式时，依据目标文件或所在应用判断；仍无法判断时再询问。两个格式可以从同一份场景生成，但分别验证。

## 1. 读取目标与依据

1. 明确要解释的问题、读者、事实来源、目标文件和新建/修改范围。已有图先读取完整场景、文件元数据及当前工作区状态，再编辑。
2. 标准文件读取 [references/standard.md](references/standard.md)；Obsidian 文件读取 [references/obsidian.md](references/obsidian.md)。需要沿用用户习惯或没有明确视觉要求时，再读取 [references/style.md](references/style.md)。遵守宿主对 Vault、浏览器、文件编辑和 Git 的更具体规则。
3. 修改已有图时，找一张同一主题或同一 Vault 的相邻图作风格参照，记录要保留的元素 ID、链接、字体、颜色和布局。不要把参照图的内容照搬进目标图。

完成条件：知道图要回答什么、保存成哪一种格式，以及哪些已有元素或元数据必须保留。

## 2. 组织内容与布局

先列出读者读完图应能说出的关系：顺序、因果、分支、对比或边界。每个框和箭头都承担一个明确含义；事实和术语可追溯到用户材料或可信来源。复杂图先分区，再定主阅读路径和局部连接。远距离关系优先拆成局部子图、就近重复节点或边缘注释，避免箭头穿过其他知识块。

按最终文字测量方框：先决定换行，再按所用字体的实际文字尺寸加统一内边距，接着布置箭头。完成一批就预览一批；文字、关系或层级有问题时先修正，再继续堆元素。

完成条件：主阅读路径明确，所有要画的关系都有可解释的依据，文字尺寸与布局已按真实内容计算。

## 3. 绘制、保存、回读

- 标准 `.excalidraw`：在独立画布或场景中创建/修改元素，保存完整 Excalidraw 场景。优先使用可用的 Excalidraw 工具；本机常用 `excalidraw-canvas` CLI。命令、场景结构和保存步骤见标准格式参考。
- Obsidian `.excalidraw.md`：使用插件可识别的 Markdown 包装、Text Elements 和 Drawing 场景；已有文件做精确修改并保留 frontmatter、链接及其他非目标段落。插件的 `ExcalidrawLib` 可用于测量和预览，`ExcalidrawAutomate` 可压缩 Drawing；细节见 Obsidian 参考。

保存前检查：文字在框内四边均有合适留白；无裁切、遮挡、误穿框的箭头或含义不明的颜色；框与箭头的绑定、链接和 ID 一致。保存后重新读取磁盘文件，并在可用的实际渲染器中查看**保存后的版本**。有问题就修复并重新验证。

完成条件：目标文件可被对应应用重新打开，元素、文字、链接和实际渲染与预期一致；报告保存位置和完成的验证。
