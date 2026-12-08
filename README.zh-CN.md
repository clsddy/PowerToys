# Microsoft PowerToys

> 译自 [clsddy/PowerToys](https://github.com/clsddy/PowerToys) 的 `README.md`（该仓库 fork 自 [microsoft/PowerToys](https://github.com/microsoft/PowerToys)）。
> 术语规则：产品名与各工具名保留英文，不翻译。

Microsoft PowerToys 是一组帮助你自定义 Windows、简化日常任务的实用工具。

### [安装](#-安装) · [文档](https://aka.ms/powertoys-docs) · [博客](https://aka.ms/powertoys-releaseblog) · [新功能](#-whats-new)

---

## 🔨 实用工具

PowerToys 包含 **30 多个实用工具**，帮助你自定义和优化 Windows 使用体验：

| | | |
| --- | --- | --- |
| [Advanced Paste](https://aka.ms/PowerToysOverview_AdvancedPaste) | [Always on Top](https://aka.ms/PowerToysOverview_AoT) | [Awake](https://aka.ms/PowerToysOverview_Awake) |
| [Color Picker](https://aka.ms/PowerToysOverview_ColorPicker) | [Command Not Found](https://aka.ms/PowerToysOverview_CmdNotFound) | [Command Palette](https://aka.ms/PowerToysOverview_CmdPal) |
| [Crop And Lock](https://aka.ms/PowerToysOverview_CropAndLock) | [Environment Variables](https://aka.ms/PowerToysOverview_EnvironmentVariables) | [FancyZones](https://aka.ms/PowerToysOverview_FancyZones) |
| [File Explorer Add-ons](https://aka.ms/PowerToysOverview_FileExplorerAddOns) | [File Locksmith](https://aka.ms/PowerToysOverview_FileLocksmith) | [Grab And Move](https://aka.ms/PowerToysOverview_GrabAndMove) |
| [Hosts File Editor](https://aka.ms/PowerToysOverview_HostsFileEditor) | [Image Resizer](https://aka.ms/PowerToysOverview_ImageResizer) | [Keyboard Manager](https://aka.ms/PowerToysOverview_KeyboardManager) |
| [Light Switch](https://aka.ms/PowerToysOverview_LightSwitch) | [Mouse Utilities](https://aka.ms/PowerToysOverview_MouseUtilities) | [Mouse Without Borders](https://aka.ms/PowerToysOverview_MouseWithoutBorders) |
| [New+](https://aka.ms/PowerToysOverview_NewPlus) | [Peek](https://aka.ms/PowerToysOverview_Peek) | [PowerDisplay](https://aka.ms/PowerToysOverview_PowerDisplay) |
| [PowerRename](https://aka.ms/PowerToysOverview_PowerRename) | [PowerToys Run](https://aka.ms/PowerToysOverview_PowerToysRun) | [Quick Accent](https://aka.ms/PowerToysOverview_QuickAccent) |
| [Registry Preview](https://aka.ms/PowerToysOverview_RegistryPreview) | [Screen Ruler](https://aka.ms/PowerToysOverview_ScreenRuler) | [Shortcut Guide](https://aka.ms/PowerToysOverview_ShortcutGuide) |
| [Text Extractor](https://aka.ms/PowerToysOverview_TextExtractor) | [Window Hopper](https://aka.ms/PowerToysOverview_WindowHopper) | [Workspaces](https://aka.ms/PowerToysOverview_Workspaces) |
| [ZoomIt](https://aka.ms/PowerToysOverview_ZoomIt) | | |

---

## 📦 安装

详细的安装说明和系统要求，请参阅[安装文档](https://learn.microsoft.com/windows/powertoys/install)。

如果想快速上手，可以选择以下任一安装方式：

### 从 GitHub 下载 .exe 安装程序

前往 [PowerToys GitHub Releases](https://aka.ms/installPowerToys)，向下滚动并展开 **Assets** 查看安装文件，选择与你的体系结构和安装范围相匹配的版本。对大多数设备而言，应选 *x64 per-user*（x64、每用户安装）。

### Microsoft Store

也可以直接从 Microsoft Store 安装 PowerToys。

### WinGet

通过 WinGet 安装 PowerToys。用 winget 更新 PowerToys 时会遵循当前的 PowerToys 安装范围。在命令行 / PowerShell 中运行以下命令即可安装：

```powershell
winget install Microsoft.PowerToys
```

> 译注：原文该命令块在抓取时缺失，按 WinGet 标准用法补全。

### 其他方式

还有[社区提供的安装方式](https://github.com/microsoft/PowerToys)，例如 Chocolatey 和 Scoop。如果你习惯用这些方式安装，可到相应渠道查看安装说明。

> 译注：原文此处链接文本为空，按上下文补全为官方仓库链接。

---

## ✨ 新功能

查看[版本说明](https://github.com/microsoft/PowerToys/releases/)了解最新变化。

## 🛣️ 路线图

在 [v0.103](https://github.com/microsoft/PowerToys/milestone/47) 中，我们正在开发新的 Awake 浮出控件、改进 Screen Ruler，并继续用 WinUI 3 对更多实用工具进行现代化改造。

## ❤️ PowerToys 社区

PowerToys 团队非常感谢[活跃而出色的社区](https://github.com/clsddy/PowerToys/blob/main/COMMUNITY.md)支持。大家的工作非常重要——无论是提交 bug、更新文档、参与设计指导，还是编写功能，正是你们的帮助让 PowerToys 走到今天。在此向各位致谢并认可你们的贡献。你们的反馈与贡献让 PowerToys 每个月都变得更好！

---

## 贡献

本项目欢迎各种形式的贡献。除了编写功能 / 修复 bug，还可以通过撰写规范、参与设计、完善文档、报告 bug 等方式协助。我们很期待与高级用户社区一起打造一套工具，帮助大家更充分地利用 Windows。

**在开始着手某个你想贡献的功能之前**，请先阅读我们的[参与者指南](https://github.com/clsddy/PowerToys/blob/main/CONTRIBUTING.md)。我们很乐意与你一起确定最佳方案，在整个功能开发过程中提供指导和帮助，避免任何重复或无效的工作。大多数贡献需要你同意[贡献者许可协议（CLA）](https://cla.opensource.microsoft.com)，声明你授予我们使用你的贡献的权利，且你有权这样做。有关 PowerToys 开发的指导，请阅读[开发者文档](https://github.com/clsddy/PowerToys/blob/main/doc/devdocs)了解详细分解，包括如何配置计算机以进行编译。

## 行为准则

本项目采用[Microsoft 开源行为准则](https://github.com/clsddy/PowerToys/blob/main/CODE_OF_CONDUCT.md)。

## 隐私声明

本应用会记录基础诊断数据（遥测）。更多隐私信息及我们收集的内容，请参阅 [PowerToys 数据与隐私文档](https://aka.ms/powertoys-data-and-privacy-documentation)。

---

**仓库简介（About）原文**：*Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows*
**译文**：Microsoft PowerToys 是一组实用工具，可大幅提升 Windows 上的生产力与自定义能力。
