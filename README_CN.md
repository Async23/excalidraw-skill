# Excalidraw Skill

[![License: MIT](https://img.shields.io/github/license/Async23/excalidraw-skill?style=flat-square)](LICENSE)
[![Format: .excalidraw & .excalidraw.md](https://img.shields.io/badge/Format-.excalidraw%20%7C%20.excalidraw.md-5B7F60?style=flat-square)](SKILL.md)

[English](README.md) · **简体中文**

一个同时处理标准 `.excalidraw` 和 Obsidian Excalidraw `.excalidraw.md` 的个人 agent skill。它把内容组织、按真实文字测量方框、预览、保存后回读与插件渲染检查放在同一个流程中，并记录了作者在 Obsidian 图中反复使用的视觉习惯。

## 渲染示例

以下示例采用直角工程变体（`roundness: null`、按内容实测留白、实心三角箭头、`fontFamily: 2` 与低饱和语义配色），保存为可继续编辑的原生 `.excalidraw` 场景并完成保存后回读与渲染核验；当前默认规范（含圆角矩形、非直角直连/平滑曲线箭头及明暗双模式色板）见 [风格参考](references/style.md)。

**事件驱动订单流水线架构（标准 `.excalidraw`）**

![事件驱动订单流水线架构示例](docs/assets/example-architecture.png)

> 源文件：[docs/assets/example-architecture.excalidraw](docs/assets/example-architecture.excalidraw)

**双格式绘图与校验流程（中英混排示例）**

![Excalidraw Skill 双格式绘图与校验流程](docs/assets/example-workflow.png)

> 源文件：[docs/assets/example-workflow.excalidraw](docs/assets/example-workflow.excalidraw)

## 定位与依赖

本仓库是 skill 文档，不捆绑绘图服务，也不要求同时安装其他 Excalidraw skill。标准画布可使用环境中已有的 Excalidraw MCP，或 [`mcp-excalidraw-server`](https://github.com/yctimlin/mcp_excalidraw) 的 `excalidraw-canvas` CLI。Obsidian 分支需要 [Obsidian Excalidraw 插件](https://github.com/zsviczian/obsidian-excalidraw-plugin)；可用时借助官方 Obsidian CLI 与插件的脚本 API。

## 安装

将本仓库克隆到本地，再让 agent 的 skill 目录只保留一个指向它的 `excalidraw-skill` 入口。例如：

```sh
git clone https://github.com/Async23/excalidraw-skill.git ~/skills/excalidraw-skill
ln -s ~/skills/excalidraw-skill ~/.agents/skills/excalidraw-skill
```

如果入口已经存在，先确认其内容和版本，再替换；不要直接运行上面的 `ln -s` 覆盖它。agent 需要重载 skill 目录时，重新启动会话。

## 使用

直接说“画一张标准 Excalidraw 的系统流程图”或“把这张图画到 Obsidian 的 `.excalidraw.md`”。也可以给定现有文件并要求修改。skill 会按目标格式读取对应参考文件；如果同一张图要两种格式，可以分别保存并分别验证。

默认视觉参数来自作者已完成的 Obsidian 图，见 [风格参考](references/style.md)。它们是缺少更近参照时的起点；已有图的结构和视觉语言优先。

## 来源

本 skill 的流程和风格总结自作者本机 Codex 画图记录。它未复制上游 skill 文档，也未收录私人笔记内容。上面的绘图服务与 Obsidian 插件各自属于其项目；本仓库只提供 agent 工作流程。

## 许可

MIT，见 [LICENSE](LICENSE)。
