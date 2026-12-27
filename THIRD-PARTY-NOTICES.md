# 第三方组件与致谢（THIRD-PARTY-NOTICES）

> 当前仓库仅含文档与骨架，**尚未打包任何第三方代码或二进制**。以下为规划中的参考项目与拟用依赖；实际引入时更新本文件并附许可证全文（必要时放 `licenses/` 目录）。

## 一、参考项目与致谢（仅功能/设计参考，除非注明）

| 项目/来源 | 许可证 | 关系与边界 |
|---|---|---|
| TSFTool 0.9.3.4 / IMETool 2.8.3（Silence，mympc.org） | 免费软件（无源码） | 功能与命令行参数 1:1 对照；不复制界面素材与帮助原文 |
| HaujetZhao/IME-Indicator | MIT | 指示形态、配色、自动切换语义与模块划分参考；可保留声明复用 |
| InputTip（inputtip.abgox.com） | 未声明（仓库暂不可访问） | 规则调度与 5 种提示形态的功能对照 |
| DoYouNatureQ/WinTips | GPL-3.0（README） | 锁键/剪贴板/OSD 交互参考；仅功能对照，洁净室重写 |

## 二、拟使用的第三方组件（尚未引入）

| 组件 | 许可证 | 用途 |
|---|---|---|
| Rust 工具链（rustc / cargo） | MIT / Apache-2.0 | 开发与构建 |
| windows（windows-rs） | MIT / Apache-2.0 | Windows API / TSF / Win32 绑定 |
| objc2 / core-foundation（macOS） | MIT / Apache-2.0 | TIS / CGEventTap / AppKit 绑定 |
| serde / toml | MIT / Apache-2.0 | 配置读写 |

## 三、字体与图标

- 优先使用各平台系统字体；如内置字体或图标，必须确认许可允许再分发并在此登记。
- 当前未内置任何字体、图标或图片素材。

## 四、许可证合规说明

- 本项目以 **MITNC-1.0** 发布，详见 [LICENSE](LICENSE)。
- 若引入 GPL 代码/库导致许可冲突，将按总纲 §1.2 的规则处理（整项目改用 GPL-3.0，或替换为宽松/LGPL 依赖），并在 `docs/DECISIONS.md` 记录。
