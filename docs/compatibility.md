# Agent 兼容性

“发现”指运行时实际枚举目标名称。“加载”要求工具返回正文或实际读到文件。“行为”要求观察任务、工具记录和结果。下表是已有样本的证据范围，不能外推到每个模型、平台和版本。产品文档支持某条路径也不等同于已实际通过行为验收。

| Agent 与测试版本 | 发现 | 正文加载 | 实际行为、限制与安装 |
| --- | --- | --- | --- |
| Codex CLI 0.179.0-alpha.5.1 及观察到的桌面会话 | 已验证，目录返回正式来源路径 | 已对代表性 Skill 验证 | 部分验证。历史 02 有误选 06；收窄 06 后隐式 02 样本仍会跳过 Skill。显式对照曾因本地命令运行时不可用而无法读取正文。需要可靠规划流程时手动指定 02 并确认读取。长会话提醒已观察到注入，压缩后的提醒行为未验。使用用户级或项目级 `.agents/skills`。[OpenAI 路径说明](https://developers.openai.com/api/reference/cli) |
| DeepSeek Harness 0.3.0-rc.4，DeepSeek-V4.1-Flash 样本 | 已验证 | 已验证原生 `skill` 返回 | 部分验证。隔离案例完成 02→06→08→04、冲突披露和对账。主会话与子会话都出现提前告知缺失。隔离的顺序约束在 08 样本满足单独告知，04 只在最终答复开头告知，因此全局规则未调整。可在当前请求中明确要求先独立告知。安装用 `.agents/skills` 或 `~/.agents/skills`。[DSH 文档](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md) |
| Claude Code 2.1.353 | 已验证，隔离 Junction 枚举十项 | 模型调用未验证 | 部分验证。个人目录的逐项 Junction 已建立，真实会话需要登录。普通安装用 `.claude/skills` 或 `~/.claude/skills`。[Claude Code 文档](https://code.claude.com/docs/en/skills#where-skills-live) |
| OpenCode 1.3.3 | 历史原生发现已验证 | 历史目录探针确认原生可读，模型未实际调用 | 部分验证。模型连接或可用性阻塞。先选择一个能正常完成简单请求的模型。V1 可用 `.agents/skills` 或 `~/.agents/skills`，同名多入口可能影响取用。[OpenCode V1 文档](https://opencode.ai/v1/docs/skills/) |
| Antigravity App，EXE FileVersion 2.39.0 | 未验证 | 未验证 | 仅实测启动到登录界面。登录后在项目 Customizations 核对名称，再从实际对话验证。文档支持 `.agents/skills`、`~/.agents/skills` 和 `~/.gemini/config/skills`。[Antigravity 文档](https://antigravity.google/docs/customization-discovery/) |
| Code-Codex 0.7.26 | 独立 GUI 未验证 | 独立 GUI 未验证 | 沿用 Codex 的 Skill 配置，当前证据不足以确认前端的告知与审批体验。若本机存在启动冲突，保存工作并退出已有的 Codex／GPT 桌面进程后，再用其正常入口启动。 |
| OpenClaw | 未纳入本项目行为验收 | 未验证 | 不提供适配结论。若它也扫描个人共用目录，按自身配置决定是否允许发现这些 Skill。 |

按顺序留证时，建议记录版本、提示、发现路径、告知时间、实际读取、权限动作和结果。使用合成数据，公开反馈前清理日志中的账号、路径、凭据和业务内容。
