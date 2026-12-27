# YBH IME Tools（YBH 输入法小工具）

[![License](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Skeleton%20%2F%20Planning-lightgrey.svg)](#当前状态)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%2F%20macOS-informational.svg)](#目标平台)

> 轻量、跨 Windows / macOS 的输入法与键盘管理、状态指示、自动切换与操作提示工具。

## 当前状态

**仓库骨架 / 规划阶段（尚未开始功能开发）**。

本仓库目前只包含规划文档、许可、贡献指南与工程配置；不包含业务代码、构建产物或第三方二进制。下一步按 [`docs/PLAN.md`](docs/PLAN.md) 的 M0 任务推进（详见各阶段里程碑）。

## 目标平台

Windows / macOS

## 技术栈（拟定）

Rust（共享核心 + Windows Win32/TSF/IMM + macOS TIS/CGEventTap）+ 轻量原生 GUI（拟定，见 [docs/DECISIONS.md](docs/DECISIONS.md)）

## 功能规划摘要

- **输入法与键盘管理**：覆盖 TSFTool 全部功能与命令行参数（语言/输入法列表、启停/排序/默认、热键、键盘布局、Caps 设置、每窗口独立输入法、语言栏、表情面板、配置导入导出、日志、注册表修复）。
- **输入法状态指示**：光标/鼠标彩点、悬浮小窗、光标样式、鼠标符号、窗口边框、托盘；按语言配色、Caps 优先；兼采 IME-Indicator 与 InputTip 之长。
- **自动切换中英文键盘**：按应用/焦点/热键/文本/空闲计时器规则，进入输入框切原生语言、离开切英文，适配 PR/PS/AE 等快捷键场景。
- **操作提示**：Caps/Num/Scroll/Insert、复制/粘贴/剪切 ×N、OSD 主题与位置、多语言。
- **轻量低占用**：单 exe、事件驱动、无高频轮询；Windows 与 macOS 双版本。

## 界面与体验要求

用户明确要求**界面美观**。本项目须遵循总纲 §1.10 与 [`docs/UI-DESIGN.md`](docs/UI-DESIGN.md)：

指示器（彩点/悬浮窗/OSD）精致、克制、不挡视线；每语言配色协调；设置页现代清晰、实时预览、支持明暗主题；托盘菜单简洁。

## 文档索引

- [项目规划 docs/PLAN.md](docs/PLAN.md)
- [界面设计 docs/UI-DESIGN.md](docs/UI-DESIGN.md)
- [决策记录 docs/DECISIONS.md](docs/DECISIONS.md)
- [验收清单 docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)
- [贡献指南 CONTRIBUTING.md](CONTRIBUTING.md) · [更新日志 CHANGELOG.md](CHANGELOG.md) · [安全 SECURITY.md](SECURITY.md)
- [第三方组件与致谢 THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

## 贡献与致谢

本项目的功能设计参考了以下项目/资料，在此致谢（仅功能与交互参考，未复制其代码，除非另有说明）：

- TSFTool 0.9.3.4 / IMETool 2.8.3（Silence，mympc.org） — 免费软件（无源码），功能与命令行参数 1:1 对照；不复制界面素材与帮助原文
- HaujetZhao/IME-Indicator — MIT，指示形态、配色、自动切换语义与模块划分参考；可保留声明复用
- InputTip（inputtip.abgox.com） — 未声明（仓库暂不可访问），规则调度与 5 种提示形态的功能对照
- DoYouNatureQ/WinTips — GPL-3.0（README），锁键/剪贴板/OSD 交互参考；仅功能对照，洁净室重写

第三方组件、字体与许可证详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## AI 开发说明

本项目由 YBH（义编会）发起与维护。开发过程使用 AI 编程助手参与（包括 Trae CN / DeepSeek 等，具体以提交记录与 CHANGELOG 为准），用于代码起草、文档整理、测试辅助与审查建议；所有提交均经人工审阅、实机测试与发布前检查。

AI 生成内容不替代第三方版权；参考项目与第三方组件的版权归各自作者所有，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## 许可证

本项目以 **MITNC-1.0（MIT + NO CLAUDE）** 开源，详见 [LICENSE](LICENSE)。
SPDX-License-Identifier: `LicenseRef-MITNC-1.0`。
