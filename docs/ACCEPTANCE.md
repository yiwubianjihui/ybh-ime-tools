# 验收清单（ACCEPTANCE）· YBH IME Tools（YBH 输入法小工具）

> 状态标记：`[ ]` 未开始 / 进行中；`[x]` 本地通过；`[!]` 未测/待实机；`[~]` 不适用。
> 纪律：**本地通过 ≠ 上线/发布**；未测项必须保留并注明原因；证据（命令输出/截图/JSON）随任务记录。
> 当前阶段：仓库骨架，以下条目均未开始。

## 功能验收（按 docs/PLAN.md）
- [ ] M1 TSFTool 全量功能与附录 B 全部命令行参数对照通过
- [ ] M2 状态指示（光标/鼠标彩点、每语言配色、Caps、托盘、设置页）
- [ ] M3 规则引擎与自动切换（窗口/热键/文本/空闲计时器）
- [ ] M4 操作提示（锁键、剪贴板 ×N、OSD、`--test`）
- [ ] M5 macOS（TIS 输入源、指示、自动切换、操作提示、菜单栏、登录启动）
- [ ] M6 性能、打包、签名、文档与发布

## 平台与输入法矩阵
- [ ] Windows 10 22H2 / Windows 11；Windows Server 2019/2025（至少其一）
- [ ] macOS 13/14/15（Apple Silicon + Intel）
- [ ] 微软拼音、微软五笔、小狼毫、搜狗/微信输入法（至少 3 个）
- [ ] 记事本、VS Code、Chrome/Edge、Windows Terminal、Office、微信等主流应用

## 性能（目标，待实测）
- [ ] 空闲工作集 ≤ 25 MB、私有 ≤ 15 MB、CPU ≤ 0.05%
- [ ] 单 exe ≤ 8 MB、冷启动到托盘 ≤ 300 ms、指示出现 ≤ 30 ms
- [ ] 不超过参考项目（IME-Indicator + InputTip + WinTips）同时运行合计占用

## 界面与无障碍
- [ ] 明暗主题、100%–200% DPI、多显示器
- [ ] 对比度 WCAG AA、键盘可达、焦点可见
- [ ] UI 走查截图与结论记入本文件

## 发布前检查
- [ ] README / CONTRIBUTING / CHANGELOG / SECURITY / THIRD-PARTY-NOTICES 更新
- [ ] 版本号、tag、CI 产物、`SHA256SUMS` 一致
- [ ] 无凭据、Cookie、学生名单、私信、部署包进入仓库或 Release
- [ ] 贡献致谢与 AI 开发披露已更新
- [ ] UI 走查通过并记录截图
