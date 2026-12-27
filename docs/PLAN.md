# YBH IME Tools（YBH 输入法小工具） · 项目规划

> 来源：《YBH 新项目规划（扩充版）》第 2 章（2026-12-27）。
> 本文件在本仓库内持续维护；总纲保留摘要。
> **当前阶段**：仓库骨架 / 规划阶段（尚未开始功能开发）。

---

## 2. 项目一：YBH IME Tools（YBH 输入法小工具）

### 2.1 需求原文与解读

1. **输入法和键盘管理**：参考 `D:\工作区\reference\TSFTool`，**需要囊括所有功能**（TSFTool 0.9.3.4 + 其前身 IMETool 的经典能力）。
2. **输入法状态指示**：参考 `HaujetZhao/IME-Indicator`（好看）与 `InputTip`（功能丰富），**兼采二者之长**。
3. **自动切换中英文键盘**：参考 IME-Indicator，在 PR、PS、AE 等软件里更快捷地用快捷键（进入输入框切中文/原生语言，离开切英文）。
4. **操作指示**：复制、粘贴等，参考 `DoYouNatureQ/WinTips`。
5. **轻量低占用**：合计占用不高于上述几个参考项目同时运行；**可编译 Windows 和 macOS 版本**。

**解读与边界**：
- Windows 是主战场（TSFTool、TSF/IMM、Win32 钩子均为 Windows 专属）；macOS 做「同理念的对应能力」，不追求与 Windows 功能逐项同名（macOS 没有 TSF/IMM/注册表这套输入法管理模型）。
- 「囊括所有功能」以 TSFTool `ReadMe.txt` 的功能与命令行参数为准（附录 B 全量列出），并补充 IMETool 的经典修复能力（注册表残留清理、键盘布局重定义等，作为可选危险操作）。
- 「状态指示兼采二者」= IME-Indicator 的光标/鼠标旁彩点、每语言配色、Caps 优先、简洁好看 + InputTip 的多种提示形态、规则驱动（窗口/热键/文本/空闲计时器）与自动切换。
- 低占用优先：**事件驱动、无高频轮询、单进程单 exe、不常驻 WebView/运行时**。

### 2.2 参考项目考察

| 项目 | 语言/栈 | 许可 | 平台 | 核心能力 | 可借鉴 | 边界 |
|---|---|---|---|---|---|---|
| TSFTool 0.9.3.4 | Win32 原生（无源码，Win32/Win64 两个 exe） | 免费软件，无开源许可 | Win10/11 32/64、Server 2019–2025 | 语言列表与输入法列表管理、TSF + 部分 IMM、启停/排序/默认/热键/通用切换键、键盘布局热键、Caps 关闭方式、每窗口独立输入法、语言栏、表情面板、配置导入导出、30+ 命令行参数、日志 | **功能清单与命令行契约**（必须 1:1 覆盖） | 不能复制代码/素材；无源码；Win7/8 不支持 |
| IMETool 2.8.3（前身） | Win32（无源码） | 免费软件 | Win98–2003/部分 Win7 | 顺序调整、指示器/高级文字服务、任意热键、注册表错误修复（Preload / Keyboard Layouts / Hot Keys）、键盘定义、安装/删除输入法 | 修复类功能清单、热键格式（`Ctrl+Shift_8_Left`）、FAQ 中的行为解释 | 太老（internat.exe 时代），仅作功能对照 |
| IME-Indicator 1.1.7 | Rust 2024 + `windows` crate 0.58 + 自研 `cpui` GUI；`payload_ime` 辅助 DLL | MIT | Windows 10/11 | 光标/鼠标旁彩点、按语言配色（ISO 639-1）、Caps 优先、每应用自动切换（进入输入框切原生语言/离开切英文，含排除规则）、TOML 配置、托盘 + 图形设置、单文件 exe、`--settings` IPC | **指示形态与配色**、配置结构、模块划分（`caret_detector`、`cursor_detector`、`ime_detector`、`ime_switcher`、`idle_wake`、`overlay`、`tray`、`config`）、自动切换语义 | MIT 可复用但需保留声明；其注入通道（`payload_ime`）有杀软/稳定性风险，应作为可选实验能力 |
| InputTip（abgox） | 原 AutoHotkey，官网预告 Rust 版 TypeTip | 未声明（GitHub 仓库当前不可访问） | Windows | 6 种输入状态（中/英/大写锁定/美式键盘/日文/韩文）、5 种提示（鼠标样式/悬浮小窗/光标符号/鼠标符号/窗口边框）、规则调度（窗口匹配、热键监控、文本监控、空闲计时器）、自动切换输入法状态/键盘布局/触发其他行为、VSCode 插件、黑白名单 | **规则引擎模型**、提示形态清单、状态识别模式（含"保持大写锁定"、导出状态） | 仅功能参考，无代码 |
| WinTips 0.82 | C# / .NET 10 / WPF，原生 Shell_NotifyIcon、无 WinForms | README 标 GPL-3.0 | Win10 1809+ x64 / Win11 | 锁键 Caps/Num/Scroll + Insert 单次事件、剪贴板 Ctrl+C/V/X 与 ×N 计数、输入法切换提示（默认关）、亚克力浮窗、主题/强调色/DPI、吸附/拖动/跟随焦点显示器、八语言、托盘无主窗、单文件自包含、免管理员、`--test` 预览 | **操作提示的交互与视觉**、`--test` 调试参数、OSD 位置/主题/多语言设计、`KeyboardHook` + `RawInputWatcher` + `LockState` + `ForegroundLevel` 等模块划分 | GPL-3.0 → 仅洁净室重写；已知提权窗口收不到钩子 |

**关键观察**：
- IME-Indicator 的源码模块（`ime_comp.rs`、`payload_ime/`、`caret_detector.rs`、`cursor_detector.rs`、`idle_wake.rs`、`ime_switcher.rs`）说明：**准确判断「当前是中文还是英文输入状态」是行业难点**——键盘布局（HKL）只能告诉你语言，不告诉你 TSF 输入法的中英转换模式；参考实现分别用了辅助 DLL 注入共享内存、光标/鼠标形态推断、空闲唤醒等技巧。我们的规划必须把「状态识别」列为 M0 第一验证项。
- WinTips 用 `.NET 10 + WPF` 仍做到单文件免管理员；但对我们而言 Rust 在「单 exe、低内存、跨 macOS」上更有优势（macOS 端 .NET 无 WPF，需 Avalonia 等额外栈）。

### 2.3 功能范围

#### A. 输入法与键盘管理（TSFTool 全量等价，Windows）

| 模块 | 功能点（必须覆盖） | 行为/备注（来自 TSFTool ReadMe） |
|---|---|---|
| 语言与输入法列表 | 读取系统语言列表、每种语言的输入法/键盘列表、已安装语言切换、当前默认输入法标记（粗体） | 修改立即生效，无「确定/应用」；列表偶尔与实际不一致，可刷新纠正 |
| 添加/启用 | 按序号或名称把输入法/键盘加入列表（`/add_num`、`/add_name`） | 每种语言至少保留一个输入法/键盘；语言本身的增删引导到系统设置（不直接删语言） |
| 禁用/删除 | 按序号或名称从列表禁用（`/del_num`、`/del_name`）；从注册表删除无用输入法项（需确认+备份） | 旧 IMM 输入法在列表中显示为绿色；可清除小狼毫等卸载后的注册表残留（0.9.2.1 起） |
| 排序 | 上移/下移/按序号移动（`/move_num`、`/move_name`）；第一位即默认输入法 | 名称含空格时命令行需引号 |
| 默认输入法 | 按序号/名称设为默认（`/default_num`、`/default_name`）；支持「语言列表」替代默认（`/langlist`） | 默认美式键盘 0409 的识别 |
| 输入法热键 | 按序号/名称设置/删除热键（`/hotkey_num`、`/hotkey_name`）；重码检查（当前语言内）；打开属性/热键设置 | TSF 输入法控制键不分左右、不能用 Win/Apps 键；IMM 仅 `ctrl`/`shift`/`ctrl+shift`（可区分左右） |
| 通用切换热键 | 打开/关闭输入法、全角/半角、中英标点三组（`/switchkey:<a/b/c> <hotkey>`） | 允许不同语言重码；Win10 后系统默认不再定义全半角/标点切换，但保留兼容 |
| 键盘布局/语言切换热键 | `/layout:0..3`（禁用 / Ctrl+Alt / Alt+Shift / `` ` ``）、`/lang:0..3` 同 | 修改只对新窗口生效；左右键区分重启后会失效，可「刷新/重载键盘布局」恢复 |
| 重载与修复 | `/r`、`/refresh` 重载键盘布局；`/remove_eng` 删除顽固英语美式键盘（不删注册表项） | Win10 1903+ 默认隐藏中文简体-美式键盘，工具按 0409 特殊处理（蓝色显示）；仅支持 0409 英文布局 |
| 大写关闭方式 | `/caps`（Caps Lock 关闭大写）、`/shift`（Shift 关闭大写） | 立即生效 |
| 每窗口独立输入法 | `/alone:0`（相同）/`/alone:1`（独立） | 生效速度优化 |
| 语言栏与表情面板 | `/bar:0/1` 桌面语言栏；`/emoji:0/1` 表情符号面板自动关闭 | 旧 Win10 不支持表情面板需容错 |
| 配置导入导出 | `/savecfg`、`/loadcfg`；`/export_enabled_list`、`/export_disabled_list` | 0.9.2.7 起格式避免冲突；导入需校验 schema 与版本 |
| 日志与权限 | `/log`、`/log:<路径>`；管理员权限；32/64 位 | 写操作需要管理员；失败要有可读错误与日志 |
| 注册表修复（IMETool 经典） | 清理 `HKCU\Keyboard Layout\Preload` 中不存在的项；检查/删除 `HKLM\SYSTEM\CurrentControlSet\Control\Keyboard Layouts` 下文件不存在的分支；清理 `HKCU\Control Panel\Input Method\Hot Keys` 残留 | **高风险**：必须先导出备份、dry-run 预览、逐项确认；默认不自动执行 |
| 属性/其它 | 打开输入法属性对话框、输入法状态条开关（能可靠实现的部分） | 现代 Windows 上部分 API 已退化，需实测后决定保留/说明 |

> 完整命令行参数见**附录 B**；实现时以「同一参数、同一语义、兼容 `/` 前缀」为契约，额外提供 `--json` 输出与稳定退出码。

#### B. 输入法状态指示

| 维度 | 规划内容 |
|---|---|
| 状态模型 | 语言/输入源（中/英/日/韩/任意 ISO 639-1 语言码）、中文输入法内部状态（中文/英文模式）、Caps Lock、全半角、中英标点（能取则取）、键盘布局（如美式键盘 0409） |
| 检测通道（分层，M0 逐项验证） | ① `GetKeyboardLayout(threadId)` + `GetLocaleInfo` → HKL/语言/布局；② 焦点窗口/光标：`GetForegroundWindow`、`GetGUIThreadInfo`、`GetCaretPos`、`GetCursorInfo`（I-beam/自绘光标）；③ TSF：`ITfInputProcessorProfileMgr`（枚举/激活配置）、`ITfThreadMgr` / `ITfCompartmentMgr` 的 `GUID_COMPARTMENT_KEYBOARD_OPENCLOSE` / `GUID_COMPARTMENT_KEYBOARD_INPUTMODE_CONVERSION`（跨进程读取受限，需实测）；④ IMM 兼容：`ImmGetDefaultIMEWnd` + `SendMessageTimeout(WM_IME_CONTROL, IMC_GETOPENSTATUS / IMC_GETCONVERSIONMODE)`（对旧 IMM 与部分 TSF 有效，逐个 IME 实测）；⑤ 低层键盘钩子跟踪切换键（Shift/Ctrl+Space/Win+Space/输入法自定义热键）+ `VK_PROCESSKEY` 观察；⑥ 可选实验：辅助 DLL 注入（IME-Indicator 的 `payload_ime` 思路）或只读进程内存（InputTip 思路）——默认关闭，明确告知安全与兼容风险 |
| 指示形态（兼采两家） | ① **光标旁彩点**（IME-Indicator 风格，默认）：跟随文本光标下方/旁，按语言配色，Caps 时用高优警示色；② **鼠标旁彩点**（IME-Indicator）：跟随鼠标，支持 I-beam 与自绘光标场景；③ **悬浮小窗**（InputTip）：显示当前输入法/状态文字与图标；④ **光标样式**（InputTip）：切换 I-beam/箭头等系统光标；⑤ **鼠标符号**（InputTip）：鼠标旁小图标；⑥ **窗口边框**（InputTip）：当前窗口边框高亮表示状态；⑦ **托盘图标/提示**（兜底）；⑧ 可选 **操作 OSD**（见 D） |
| 外观 | 每语言颜色（ISO 639-1 → 颜色，`off` 隐藏）、Caps 警示色、大小/透明度/偏移/圆角/描边、DPI 感知（Per-Monitor V2）、多显示器、全屏/游戏排除（可配） |
| 配置 | `config.toml`（人类可读，缺项自动补全，非法值回退默认）+ 图形设置页实时预览 + 拖动准星拾取程序名/窗口类；配置 schema 版本号与迁移 |
| 性能 | 叠加层用 `WS_EX_LAYERED` + `WS_EX_TRANSPARENT` + `WS_EX_NOACTIVATE` + `WS_EX_TOOLWINDOW` 的置顶无激活窗口，`UpdateLayeredWindow`/Direct2D 绘制；无焦点事件时零绘制；光标/焦点变化用 `SetWinEventHook`（`EVENT_OBJECT_FOCUS`、`EVENT_OBJECT_CARET`、`EVENT_OBJECT_LOCATIONCHANGE`、`EVENT_SYSTEM_FOREGROUND` 等）而非定时轮询 |

#### C. 自动切换中英文键盘 / 输入法

**规则模型**（借鉴 IME-Indicator 的每应用规则 + InputTip 的调度器）：

- **匹配条件**（可组合，AND）：进程名（`chrome.exe`、`Photoshop.exe`、`Premiere Pro.exe`、`AfterFX.exe`…）、窗口类名、窗口标题（正则/包含）、路径、焦点控件类型（UIA：`Edit`/`Document`/`ComboBox`/`Text` 等）、是否检测到文本光标/I-beam、前台是否全屏、时间/空闲时长。
- **触发时机**：前台窗口切换、焦点进入/离开可编辑控件（caret/UIA/TSF 焦点变化）、热键、文本输入模式（InputTip 的 text monitor）、空闲计时器。
- **动作**：切换到指定输入法/键盘布局（如中文输入法 / 英文美式键盘）、设置中英模式、显示/隐藏指示器、发送 OSD 提示、执行自定义命令（可选）。
- **规则顺序**：优先级 + 首个命中生效；全局默认规则（进入可编辑控件 → 原生语言；离开 → 英文）；每应用排除/白名单；「保持大写锁定」等特殊状态（InputTip 能力）。
- **典型场景**：PR/PS/AE 中默认英文（快捷键不触发中文输入法），点进文字工具/输入框自动切中文，离开切回英文；浏览器地址栏/搜索框切中文；终端保持英文。
- **切换实现（M0 验证）**：`ActivateKeyboardLayout` / `PostMessage(WM_INPUTLANGCHANGEREQUEST)` / TSF `ITfInputProcessorProfileMgr::ActivateProfile`（需 AttachThreadInput 或目标线程上下文）/ 模拟切换键；不同输入法（微软拼音、搜狗、微信、小狼毫）响应差异需矩阵测试；切换失败要有回退与日志。
- **可编辑焦点判断（M0 验证）**：`GetGUIThreadInfo` 的 `hwndCaret` + `rcCaret`、`GetCursorInfo` 的 `CURSOR_SHOWING` + `hCursor == LoadCursor(NULL, IDC_IBEAM)`、UIA `IUIAutomationElement`（`ControlType`、`IsTextPatternAvailable`）、TSF 焦点、常见控件类名兜底。

#### D. 操作提示（WinTips 类）

| 功能 | 说明 |
|---|---|
| 锁键状态 | Caps Lock / Num Lock / Scroll Lock 的 开/关 提示；Insert 为单次事件（Windows 不跟踪其状态） |
| 剪贴板操作 | Ctrl+C / Ctrl+V / Ctrl+X 提示，带 `×N` 连续计数徽章；用 `GetClipboardSequenceNumber` 确认实际写入 |
| 输入法切换提示 | 可开关（默认关或跟随 B 的指示设置） |
| 浮窗（OSD） | 从屏幕边缘滑入/淡出、亚克力/主题跟随系统、强调色、DPI 感知、大小/透明度/动画速度/停留时长可调、两轴吸附或自由拖动、默认跟随焦点显示器 |
| 多语言 | 简体中文/English（可扩展 8 语言，参考 WinTips） |
| 调试 | `--test <key> [on/off] [seconds]` 预览（借鉴 WinTips） |
| 局限声明 | 前台为管理员提权窗口时低层钩子收不到按键（WinTips 同样受限）；可通过 RawInput/更高完整性进程缓解，但需签名/UIAccess，v1 明确说明不做 |

#### E. 设置界面、托盘与命令行

- 托盘菜单：显示设置、暂停/恢复规则、切换指示开关、打开配置目录、查看日志、退出。
- 设置窗口（轻量）：状态预览（实时）、外观、规则（应用/热键/文本/空闲）、操作提示、热键、启动项、语言（中/英）、关于/更新（默认不自动联网）。
- 命令行：`ybh-ime` 主程序兼容 TSFTool 全部参数（附录 B）；`--json`、`--dry-run`（写操作）、`--version`、`--log`；Windows 同时接受 `/param` 与 `--param`。
- 配置：`%APPDATA%\YBH\IME Tools\config.toml`（或便携模式 `config.toml` 同目录）；macOS `~/Library/Application Support/YBH/IMETools/`；日志轮转（≤ 5 个文件 × 1 MB）。
- 权限：日常运行 `asInvoker`（免管理员）；写 HKLM/系统级注册表时按需提示 UAC（或提供单独提权助手）。

#### F. macOS 版本（对应能力，不逐项照搬）

| 能力 | macOS 对应实现（M0 验证细节） |
|---|---|
| 输入源列表/启用/禁用/切换 | TIS（Text Input Sources）API：`TISCreateInputSourceList`、`TISEnableInputSource`、`TISDisableInputSource`、`TISSelectInputSource`、`TISCopyCurrentKeyboardInputSource`；读取输入源属性（ID、本地化名称、语言） |
| 输入法状态指示 | 当前输入源（中/英/日/韩/任意语言）+ Caps Lock（`CGEventSourceFlagsState(.maskAlphaShift)`）；指示窗用 `NSPanel`（非激活、`ignoresMouseEvents`、置顶）或 `CALayer` 叠加；光标位置可用 `NSTextView`/AX `AXBoundsForRange`（对多数 App 可用性有限，需实测）或退化为鼠标旁 |
| 自动切换 | `NSWorkspace.shared.frontmostApplication` + `AXUIElement`（`AXFocusedUIElement`/`AXRole` 判断文本控件）+ `CGEventTap` 热键；每应用规则（bundle id / 应用名）；切输入源用 `TISSelectInputSource` |
| 操作提示 | Caps Lock 用 `CGEventSourceFlagsState`；复制/粘贴用 `NSPasteboard.general.changeCount` + `CGEventTap` 组合键检测；`NSPanel`/`NSTextField` OSD；菜单栏 `NSStatusItem` |
| 登录启动与权限 | `SMAppService.mainApp.register()`（macOS 13+）；需要「辅助功能（Accessibility）」与「输入监控（Input Monitoring）」权限，首次引导授权 |
| 管理功能差异 | macOS 不允许像 Windows 那样任意重排系统输入法/改注册表热键；提供输入源启用/禁用、全局切换热键（自建 `CGEventTap`，不改系统配置）、每应用默认输入源；文档明确能力差异 |
| 分发 | Universal Binary（arm64 + x86_64），`.app` + `.dmg`，可选 Homebrew Cask；非 App Store（需 Accessibility 权限，沙盒受限） |

### 2.4 技术选型

| 方案 | 优点 | 缺点 | 结论 |
|---|---|---|---|
| **A. Rust（推荐）**：共享核心 crate + Windows（`windows`/`windows-rs`、TSF/IMM/Win32）+ macOS（`objc2`/`core-foundation`/TIS/CGEventTap/AX）+ 轻量 GUI（原生 Win32 或 egui/Slint，M0 定） | 单 exe、内存小（目标 ≤ 25 MB）、无运行时、跨平台共享规则/配置/状态机；IME-Indicator 已验证 Rust 可行；本地有 rustup（修好即可） | 本地 Rust 工具链需修复；GUI 生态不如 WPF 现成；TSF COM 样板多 | ✅ **推荐** |
| B. C# .NET 10 WPF（Windows）+ 另做 macOS | WinTips 验证 WPF 可做单文件；Office/COM 生态好；开发快 | 内存通常 60–120 MB（WPF），难达「比参考项目合计更低」的激进目标；macOS 需另一套（Avalonia/AppKit），共享逻辑有限；本机缺 .NET 10 SDK | 备选（若团队 C# 更强或需快速出 Windows 版） |
| C. C++ Win32（+ AppKit for macOS） | 极致小体积/低内存；Win32/TSF 控制力最强 | 开发慢、内存安全与维护成本高；跨平台共享弱 | 备选（只做 Windows 极简版时） |
| D. Tauri（Rust + WebView2/WKWebView） | 设置界面用 Web 技术快 | 常驻 WebView 内存高（几十 MB 起），与轻量目标冲突 | ❌ 不推荐 |

**推荐 A 的落地建议**：
- 语言/版本：Rust 2024 edition（与 IME-Indicator 一致；M0 确认本机修复后可用版本）。
- Windows 指示层：优先 `UpdateLayeredWindow` + GDI+/Direct2D；不引入 WebView。
- 设置 GUI：先做原生 Win32 对话框/属性页（最小依赖、最小体积），或评估 `egui`/`slf4d` 等轻量 GUI（M0 测内存增量后定）；GUI 只在打开设置时创建，关闭即释放。
- 共享 crate：`core`（状态模型、规则引擎、配置、热键解析、i18n）与平台 crate 分离，便于单测与 macOS 复用。
- 参考 IME-Indicator 的 MIT 代码时保留版权声明；不引入其私有路径依赖（其 `Cargo.toml` 里 `cpui` 指向本机 `E:/repos-ref/cpui`，不可直接照搬构建）。

### 2.5 架构与仓库结构

```text
ybh-ime-tools/
├── Cargo.toml                     # workspace
├── crates/
│   ├── ybh-ime-core/              # 无平台依赖：状态模型、规则引擎、配置 schema/迁移、热键解析、i18n
│   │   ├── src/{state.rs, rules.rs, config.rs, hotkey.rs, i18n.rs, ...}
│   │   └── tests/                 # 规则/配置/热键单测
│   ├── ybh-ime-win/               # Windows 后端：TSF/IMM/键盘布局/注册表/钩子/指示窗/托盘/CLI
│   ├── ybh-ime-macos/             # macOS 后端：TIS/AX/CGEventTap/NSPanel/NSStatusItem
│   └── ybh-ime-cli/               # 兼容 TSFTool 参数的 CLI（也可合并进主程序子命令）
├── app/                           # 主程序入口（按平台 feature 编译）
├── docs/{PLAN.md, BASELINE.md, COMPAT-TSFTool.md, TEST-MATRIX.md, DECISIONS.md}
├── assets/（图标，注意字体/图标许可）
└── .github/workflows/{ci.yml, release.yml}
```

**线程/事件模型**：
- 主线程：消息循环（窗口/托盘/钩子回调投递）。
- 事件源：`SetWinEventHook`（前台/焦点/光标/位置）、低层键盘钩子（仅操作提示与切换键跟踪）、`WM_INPUTLANGCHANGE`/`WM_SETTINGCHANGE`、托盘、IPC（`--settings` 唤起）。
- 规则求值：去抖（如焦点变化 30–80 ms 合并）后同步求值（纯函数，可单测）；切换动作异步执行并记录结果。
- 指示窗：仅在状态/位置变化时重绘；无变化不占 CPU；最小化/全屏排除时隐藏。

**配置示例（TOML，草案）**：

```toml
schema = 1

[general]
language = "zh-CN"
autostart = false
log_level = "info"

[indicator]
mode = "caret_dot"            # caret_dot | mouse_dot | floating | cursor | mouse_symbol | window_border
size = 10
opacity = 0.95
offset = [6, 10]
exclude_fullscreen = true

[indicator.colors]
zh = "#e5484d"
en = "#2f6fed"
ja = "#8e4ec6"
ko = "#0f8a6a"
caps = "#f5a524"

[[rules]]
name = "Adobe 系列默认英文，输入框切中文"
match = { process = ["Photoshop.exe", "Premiere Pro.exe", "AfterFX.exe"] }
when = "focus_enter_editable"
action = { select_ime = "zh-CN" }

[[rules]]
name = "Adobe 系列离开输入框切英文"
match = { process = ["Photoshop.exe", "Premiere Pro.exe", "AfterFX.exe"] }
when = "focus_leave_editable"
action = { select_layout = "en-US" }

[osd]
enabled = true
duration_ms = 900
position = "follow_focus"
theme = "system"
```

### 2.6 关键实现要点与风险

1. **状态识别（最高风险）**：先实现「语言 + 键盘布局 + Caps」这类可靠信号（覆盖大部分指示需求），再按 M0 矩阵逐个 IME 攻克「中/英模式」。若某 IME 无法用文档化 API 读取，优先用「切换键跟踪 + 用户校准」；注入/内存读取只作为显式开启的实验功能，并在 README 声明可能触发安全软件告警。
2. **切换可靠性**：TSF 输入法（微软拼音等）与旧 IMM 输入法的切换方式不同；需 `AttachThreadInput` 到前台线程后调用 TSF/Imm 接口或投递 `WM_INPUTLANGCHANGEREQUEST`；每次切换后校验实际状态，失败重试一次并记录日志（不要死循环）。
3. **提权窗口**：低层键盘钩子对管理员窗口无效（WinTips 已知限制）；文档明确；可后续通过「以管理员身份运行」或签名 UIAccess 缓解。
4. **TSFTool 行为怪癖要保留或明确说明**：启用/禁用输入法后系统可能延迟 3–4 秒（TSFTool 强制延时 4 秒）；左右控制键热键重启后失效需 `/r`；美式键盘 0409 的显示与启停延迟；列表与实际短暂不一致；「至少保留一个输入法」。
5. **注册表修复安全**：任何 `HKLM` 删除前导出 `.reg` 备份到用户目录、展示 diff、要求显式确认；默认不自动修复。
6. **多显示器/DPI/全屏**：Per-Monitor V2；光标坐标转换；全屏独占游戏/视频默认隐藏指示；RDP/多会话下不崩。
7. **杀软误报**：不做全局注入/键盘记录式行为；钩子只处理必要按键且不上传；代码签名（后续）可降低误报。
8. **macOS 权限与沙盒**：Accessibility/Input Monitoring 需用户授权；不追求 App Store；TIS 启停个别输入源可能需要管理员（M0 验证）。
9. **配置兼容**：未来字段只增不删，带 schema 版本与迁移；导出配置不包含机器相关路径/密钥。

### 2.7 性能预算与测量（初稿）

- 基线：M0 在同一台机器上测 IME-Indicator + InputTip + WinTips 同时运行的总工作集/私有字节/CPU（写入 `docs/BASELINE.md`），我们的目标 ≤ 合计，并争取 ≤ 一半。
- 目标（Windows）：空闲工作集 ≤ 25 MB、私有 ≤ 15 MB、CPU ≤ 0.05%、单 exe ≤ 8 MB、冷启动 ≤ 300 ms、指示出现 ≤ 30 ms、句柄 ≤ 200。
- 目标（macOS）：RSS ≤ 40 MB、.app ≤ 15 MB、CPU ≤ 0.05%。
- 测量脚本纳入 `tools/measure.ps1`（Windows）与 `tools/measure.sh`（macOS），CI 不做性能门禁，发布前人工跑并记录。

### 2.8 里程碑

| 阶段 | 目标 | 主要产出 | 退出条件 |
|---|---|---|---|
| **M0 验证与基线** | 修 Rust；装第三方输入法；写探针验证状态识别/切换/可编辑焦点；测参考项目基线 | `docs/BASELINE.md`、`docs/SPIKE-IME.md`（各 IME 可用通道矩阵）、探针代码 | 能稳定读出「语言/布局/Caps」；至少对微软拼音+1 个第三方输入法读出中英模式；切换成功率可量化 |
| **M1 TSFTool 等价** | Windows 输入法/键盘管理全功能 + CLI 兼容 + 配置导入导出 + 日志 + 注册表修复（备份/dry-run） | 管理 GUI/CLI、`docs/COMPAT-TSFTool.md` 逐项对照表、单测 | 附录 B 全部参数有对应实现与测试；与 TSFTool 行为对照通过 |
| **M2 状态指示** | 光标点/鼠标点 + 每语言配色 + Caps + 托盘 + 设置页 + TOML 配置 | 指示模块、设置 GUI、配置迁移 | 主流应用（记事本/VS Code/Chrome/Terminal/Office/微信）位置正确；多屏/DPI 正确；内存达标 |
| **M3 规则与自动切换** | 规则引擎（窗口/热键/文本/空闲计时器）+ 自动切换 + InputTip 其余形态（悬浮窗/光标样式/窗口边框/鼠标符号） | 规则 UI、调度器、切换器 | PR/PS/AE 场景演示通过；排除规则生效；切换失败可回退 |
| **M4 操作提示** | Caps/Num/Scroll/Insert、复制/粘贴/剪切 ×N、OSD 外观/位置/多语言、`--test` | OSD 模块 | 与 WinTips 行为对照；提权窗口局限写入文档 |
| **M5 macOS** | TIS 输入源管理、指示、自动切换、操作提示、菜单栏、登录启动 | macOS 后端 + 打包 | Apple Silicon/Intel 构建通过；权限引导完整；RSS 达标 |
| **M6 打磨发布** | 性能优化、安装包/便携版、签名、文档、CHANGELOG、Release + SHA256SUMS | 发布包 | 验收矩阵全绿或未测项明示；AI/贡献披露齐全 |

### 2.9 验收矩阵（要点）

- **系统**：Windows 10 22H2、Windows 11 23H2/25H2、Windows Server 2019/2025（至少一个 Server 版本）；macOS 13/14/15（至少两个版本，Apple Silicon + Intel）。
- **输入法**：微软拼音、微软五笔、小狼毫（Rime）、搜狗输入法、微信输入法（至少 3 个）；旧 IMM 输入法（如有）；英文 0409、日文 0411、韩文。
- **应用**：记事本、VS Code、Chrome/Edge、Windows Terminal、Office（Word/PPT）、微信、Photoshop/Premiere（若本机可装，或用替代应用验证焦点规则）、资源管理器地址栏、UWP 应用。
- **功能对照**：附录 B 参数逐条；TSFTool 功能表逐项；IME-Indicator 指示/自动切换场景；InputTip 5 种提示形态 + 规则触发；WinTips 锁键/剪贴板/OSD。
- **性能**：§2.7 全项。
- **兼容/异常**：多显示器不同 DPI、全屏游戏、提权窗口、快速切换应用、输入法崩溃后恢复、配置文件损坏回退。

### 2.10 风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| 中英状态识别跨 IME 不稳定 | 指示错误、自动切换误判 | M0 先做矩阵；优先可靠信号 + 切换键跟踪；注入/内存读取仅实验开关；给用户手动校准 |
| 自动切换失败/循环切换 | 体验差、干扰输入 | 去抖 + 单次重试 + 状态校验 + 每应用开关 + 紧急暂停热键 |
| 提权窗口收不到事件 | 部分场景指示/提示缺失 | 文档说明；可选提权运行；不做无提示的静默失败 |
| 杀软误报（钩子/注入） | 用户无法运行 | 默认不注入；不记录按键内容；代码签名；开源可审计 |
| 注册表修复误删 | 系统输入法异常 | 备份 + dry-run + 逐项确认 + 回滚脚本；默认关闭 |
| Rust 工具链/依赖环境 | 无法开工 | 开工第一件事修复并验证；准备 GitHub Actions windows-latest 作为备用构建 |
| macOS API 权限/差异 | 功能受限 | 明确能力边界；权限引导；先做核心指示 + 自动切换 |
| 范围膨胀（想 1:1 复刻 InputTip 全部） | 延期 | 以 MVP 表格为界，InputTip 规则类型分阶段（窗口/热键 → 文本/空闲计时器） |

### 2.11 待确认问题

1. macOS 首版范围：只做「指示 + 自动切换 + 操作提示 + 输入源启停」，还是也要管理类功能（重排输入源/全局热键编辑）？
2. 是否接受「实验性注入/内存读取」作为可选高级功能（默认关闭）？
3. 设置界面偏好：原生 Win32 极简（体积最小）还是 egui/Slint 现代界面（稍大）？
4. 是否需要在 Windows 上保留 32 位构建（TSFTool 有 Win32）？现代设备建议仅 x64 + ARM64。
5. 自动切换的默认策略：全局默认「进输入框切原生语言/离开切英文」是否默认开启，还是默认关闭由用户按应用启用？
6. 是否需要开机自启、自动更新（默认不联网）？
7. 产品名/命令名：`ybh-ime` / `YBH IME Tools`，是否保留 `imetool`/`tsftool` 兼容别名？
