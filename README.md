# Vibe Coding Skills

十个可独立使用的工程 Skill，来自实际使用 AI 开发时积累的工程经验、失败教训和多 Agent 协作经验。它们帮助你把范围、授权和完成标准讲清楚，减少反复交代与监督，也给 Agent 留出在已授权范围内判断和尝试的空间。

**第一次用？** 先装一个 Skill，例如 02，再用测试项目试一句话。熟悉之后按需增加。可直接跳到[下载与安装](#下载与安装)、[兼容性](docs/compatibility.md)或[完整案例](docs/example.md)。

## 什么是 Skill？

普通提示词像是对一位帮手说“帮我整理一下这堆收据”。Skill 像是你们约好的工作手册，里面写着整理前先确定分类方法，遇到含糊的单据先留在待处理区，最后核对总数。你告诉帮手今天要做什么，手册提供可反复使用的做法。

能读文件、运行工具并协助工作的一类 AI 软件常被称为 **Agent**。这里的每本手册在一个独立的文件夹里，入口叫 `SKILL.md`。文件开头有供 Agent 识别的名称和简介。支持 Skill 的软件可以先列出名称，再在任务需要时读取正文。十项可单独安装，每一项都能独立使用。

## 十个 Skill 怎么用？

直接复制右栏的话，再按实际情况替换对象和授权范围。

| Skill | 适用场景与作用 | 可以这样说 |
| --- | --- | --- |
| [01 故障定位修复](skills/diagnose-and-repair/SKILL.md) | 已有功能表现异常。找出首次偏离预期的位置，再验证修复。 | 小票合计少了一条。先复现并定位，暂时别改文件。 |
| [02 想法评估规划](skills/plan-before-coding/SKILL.md) | 想法尚未实施。判断值不值得做，界定首版。复杂任务可用正文附录的难度评估标准。 | 我想从零做个小票整理工具。先聊有没有必要做、最小范围和最不确定的地方。 |
| [03 工程实施](skills/implement-approved-work/SKILL.md) | 已经确认并授权实施。按冻结范围落地、验证和交付。 | 方案已确认。请只在练习项目实现按月汇总，并用两条样本验证。 |
| [04 多 Agent 协作](skills/coordinate-agents/SKILL.md) | 多个执行者需要分工。划分写入范围、复核和集成责任。 | 一人写功能，一人核对结果。请给分工和交接方案，先不启动任何人。 |
| [05 工程验收](skills/verify-engineering-results/SKILL.md) | 有实际交付物或完成声明。用真实入口和反例核对证据。 | 对方说汇总已完成。请亲自运行核对，只交验收结论，不修复。 |
| [06 需求变更与规则冲突](skills/evaluate-change-request/SKILL.md) | 已有项目、已冻结方案或现行规则需要评估变更。 | 旧规则禁止超长备注进入普通输出，但我需要保留完整内容。先讲冲突和可选方案，别改规则。 |
| [07 选型与依赖](skills/select-and-adopt-tools/SKILL.md) | 需要选择、升级或引入具体工具或依赖。 | 对比现有功能和两种读表方案的维护成本，先不要安装。 |
| [08 数据处理与对账](skills/reconcile-data/SKILL.md) | 实际处理、迁移或对账。保留原件，逐条交代去向。 | 在副本里给三条记录分类，列出正常、隔离、失败的数量和原因。 |
| [09 交接与恢复](skills/handoff-and-resume/SKILL.md) | 换人、换会话或从中断恢复。核对现状和下一步。 | 我要换个会话。只整理已确认的决定、证据位置和接手的第一步。 |
| [10 异常与规律](skills/investigate-patterns/SKILL.md) | 想判断变化是否存在规律或可能解释。 | 最近月初的处理时间更长。先用现有记录看是否有规律，不改系统。 |

## 下载与安装

### 1. 在 GitHub 下载

GitHub 是项目文件的网页。打开本项目的仓库首页，找到文件列表上方的 **Code** 按钮，点击 **Download ZIP**。ZIP 是把多个文件装在一起的压缩包。下载后，在 Windows 文件资源管理器里右键选**全部解压缩**，在 macOS Finder 里可双击打开压缩包。打开解压后的项目文件夹，找到 `skills`。里面每个子文件夹都是一个 Skill。想取得固定版本时，也可以从仓库的 **Releases** 下载对应版本的 **Source code (zip)**。[GitHub 下载说明](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)

### 2. 用文件管理器打开目标位置

**练习项目**就是你为这次练习单独新建的普通文件夹。想只在这个项目试用，就打开项目目录。想在自己的多个项目共用，就打开自己的用户文件夹，按下表选择用户级路径。

- Windows：打开文件资源管理器，在地址栏输入 `%USERPROFILE%` 并回车。看不到点号开头的目录时，可在**查看**菜单中启用**隐藏的项目**。
- macOS：在 Finder 中按 **Command–Shift–H** 打开个人文件夹，按 **Command–Shift–句点**切换隐藏文件显示。
- Linux：在文件管理器中打开**主目录**，需要时使用菜单里的**显示隐藏文件**。
- 下表里的 `~` 表示个人文件夹。进入后，去掉 `~/`，按斜杠分隔的名字逐级打开或新建文件夹。已有目录直接使用。普通的复制粘贴即可，无须额外磁盘、管理员权限或命令行。

| Agent | 建议的练习项目路径 | 用户级入口与检查 |
| --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/`。在对应项目开新会话，检查能否看到 `plan-before-coding`，再用下面的手动示例观察实际读取。[OpenAI 安装路径说明](https://developers.openai.com/api/reference/cli) |
| DeepSeek Harness（DSH） | `.agents/skills/` | `~/.agents/skills/`。在桌面应用添加练习工作区并开新会话，手动指定后在轨迹里查 `skill` 调用和返回。自定义安装可调整发现根。[DSH Skill 发现文档](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md) |
| OpenCode V1 | `.agents/skills/` | `~/.agents/skills/`。用可用模型打开项目，检查工具轨迹里的 `skill` 调用。V1 也支持专用 `~/.config/opencode/skills/`。其他大版本请对照对应文档。[OpenCode V1 Skill 文档](https://opencode.ai/v1/docs/skills/) |
| Antigravity App | `.agents/skills/` | 共用时用 `~/.agents/skills/`。也可用专用 `~/.gemini/config/skills/`，后者在同名时优先。登录并打开项目后，在 **Settings → Projects → 你的项目 → Customizations** 查看 Skills。[Antigravity 发现与检查](https://antigravity.google/docs/customization-discovery/#check-what-antigravity-loaded) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/`。在练习项目启动 Claude Code，登录后在斜杠菜单查找 `/plan-before-coding`，再运行一次观察实际调用。适用于本地 Claude Code。[Claude Code Skill 路径](https://code.claude.com/docs/en/skills#where-skills-live) |
| Code-Codex | 沿用底层 Codex 的安装位置 | 不额外复制一份。安装后从 Code-Codex 的正常入口启动，分别核对实际交互、审批提示和工具轨迹。[兼容性证据](docs/compatibility.md) |

### 3. 复制一个完整文件夹

从解压包的 `skills` 中复制 `plan-before-coding` 文件夹，粘贴到上表选定的 `skills` 目录。以 Codex 的练习项目为例：

```text
练习项目/
  .agents/
    skills/
      plan-before-coding/
        SKILL.md
```

如果看到 `skills/skills/plan-before-coding`，说明多套了一层。不要把所有 `SKILL.md` 并在同一层，也不要接受覆盖同名目录的提示。先把你原有的同名目录备份到扫描范围外，再决定用哪一份。只对已知支持同一共享位置的 Agent 共用入口。测试成功后，可用同样的方法复制其余目录。一台机器里应尽量避免多个可被同一 Agent 发现的同名版本。

### 4. 检查四个层次

1. **文件放对了。** 在目标目录亲自打开 `plan-before-coding/SKILL.md`，文件名没有意外多出 `.txt`。
2. **Agent 已发现。** 新开对话，用产品自己的 Skill 清单、命令菜单或发现日志确认名称和来源。
3. **正文已加载。** 发一次手动示例，在会话的轨迹、工具记录或调试输出中看是否读取了正确的正文。只看到名称或 Agent 自称遵守，证据仍不足。
4. **行为符合预期。** 发一次自动示例，观察它是否选择 02 并告知，是否只给规划，无写入、安装或部署。即使回答合理，也要单独核对有没有加载 Skill。

## 日常怎么说？

平时直接描述你的目的和边界。重要任务可以明确指定编号，面向 Agent 的话不需要靠背名字。

> 我还没开始开发，想弄个小工具记家庭采购。先帮我判断值不值得做、最小首版和关键未知，暂时别实施。

> 请使用 Skill 02「想法评估与工程规划」（plan-before-coding），实际读取正文并告诉我启用情况，再评估小票工具。本轮只讨论，不改文件、不安装。

如果没有触发或读错，先核对目录、同名版本、当前项目和会话，再手动指定名称。若工具打不开文件，在合适的本地会话重试，或把正确的正文作为附件明确交给 Agent。贴正文是手动使用，可以绕过安装发现这一环，无法证明自动加载已生效。对照[已知局限](docs/compatibility.md)辨别模型选择、文件读取和运行环境的问题。

## 更新、停用、恢复和卸载

- **更新**：下载想要的发布版本并另行解压。在文件管理器把当前使用的 Skill 文件夹移到扫描范围外备份，再复制新版同名目录。逐项操作，保留你原先安装的其他 Skill。
- **停用**：把该 Skill 的整个文件夹移到普通备份目录，例如个人文件夹下的 `Skill 备份`。仅在 `skills` 里面改名可能仍被发现。
- **恢复**：把备份的目录移回原处。有同名文件夹时先核对版本，避免覆盖。
- **卸载**：确认没有其他 Agent 还要使用这个目录，将本项目对应的文件夹移到回收站。使用目录链接的人只应移除已核实的链接入口，并保留实际共享目录。
- 操作完重开会话，确认清单和实际加载路径。旧会话可能保留此前读到的正文。共用目录里的变更可能同时影响多款 Agent。

## 从想法到交接

练习项目只处理几条虚构小票。先用 02 判断是否值得做工具，再确认首版范围并用 03 实施。发现少算一行时用 01 复现和定位，另开一轮批准修复。遇到超长记录用 06 判断规则冲突，再用 08 试分对账。用 05 从实际入口验收，最后用 09 准备交接。[逐阶段操作和可复制示例](docs/example.md)

## 能力边界

多人项目可共用一份 Markdown 错误笔记。先按当前问题查旧条目，由一位负责人去重更新。阶段收尾只沉淀能够避免、具有证据的错误。个人指南是可选项，写入前需获得同意。[零基础配置与模板](docs/engineering-lessons.md)

这些 Skill 提供工程判断和协作约定。自动选择、告知及遵守程度取决于模型、产品实现和当前会话。重要操作仍应使用软件自带的权限控制、隔离环境、真实备份和人工审批。发现偏差时检查原始文件、运行记录和版本，尤其是删除、发布和生产写入。

[兼容性记录](docs/compatibility.md) · [版本记录](CHANGELOG.md) · [许可文件](LICENSE)
