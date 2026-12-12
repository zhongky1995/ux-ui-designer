# UX/UI 界面设计师

一个可以独立使用的中文 Codex 技能。它从用户要完成的任务出发，帮助设计页面、调整信息层级、补齐交互反馈，并把关键设计决定交给前端实现。

## 使用示例

在 Codex 中使用 `$ux-ui-designer`，带上需要处理的页面、原型或设计目标。

> $ux-ui-designer 请看看现有的预约表单。用户选好时间后，如果提交失败，怎样让他知道预约是否成功，保留已经填好的信息，并安全地重试？沿用现有组件，在手机窄屏上检查主按钮和错误提示。

也可以只处理一个具体问题，例如弹窗关闭后键盘焦点应该回到哪里，或窄屏列表如何保留最重要的信息。

## 安装

将仓库克隆到 Codex 的技能目录。以下命令适用于 macOS 和 Linux，目标目录应为空或尚未创建。

```sh
git clone https://github.com/zhongky1995/ux-ui-designer.git ~/.codex/skills/ux-ui-designer
```

也可以下载 ZIP，解压后把目录命名为 `ux-ui-designer`，放入技能目录。确认 `SKILL.md` 直接位于该目录下，再打开新会话调用。技能本身无需安装组件库、其他技能或额外服务。

## 设计参考

[技能说明](SKILL.md) 介绍了如何沿用已有设计、判断界面问题和检查实际体验。根据当前任务选读以下资料。

| 想解决的问题 | 参考资料 |
| --- | --- |
| 页面主次、视觉风格和组件选择 | [视觉方向](references/visual-direction-lens.md) · [设计基线](references/design-baseline-presets.md) · [组件策略](references/component-strategy-map.md) |
| 如何处理窄屏、加载失败和操作恢复 | [布局与显示](references/layout-safety-guardrails.md) · [界面状态](references/ui-state-checklist.md) |
| 键盘能否完成任务，长文本是否可读 | [可访问性](references/accessibility-review-checklist.md) · [内容与本地化](references/content-localization-checklist.md) |
| 如何让实现保留已采用的设计 | [设计系统](references/design-system-governance.md) · [页面说明](references/screen-spec-template.md) · [前端交接](references/frontend-handoff-contract.md) |

## 仓库检查

向 `main` 提交代码或发起合并请求时，GitHub Actions 会检查技能元数据、调用名称、仓库内的链接和常见敏感信息。检查结果仅覆盖仓库内容，实际使用体验仍需在界面中验证。

本地复现时，在装有 PyYAML 的 Python 环境中，从仓库根目录运行 `python .github/check_skills.py`。检查读取 Git 已跟踪的文件。技能本身无需安装 PyYAML。
