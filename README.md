# plans-wf

`plans-wf` 是给编程 Agent 使用的技能。每个开发事项在项目的 `plans/` 下有自己的目录，用 Markdown 保存需求、决定、当前进度和验收结果。隔天打开新会话，或把工作交给另一个 Agent 时，可以从这些文件里找到上次停在哪里、下一步做什么。[查看技能入口](SKILL.md)

## 什么时候适合用

- **一项需求要分几天完成。** 今天定下导出字段和验收条件，明天让新会话读取同一事项，直接从方案继续。
- **做到一半，早期需求变了。** 让 Agent 沿阶段依赖检查影响，说明哪些已有验收仍然有效，哪些阶段需要补验或重做。
- **希望另一位 Agent 独立审查。** 把方案或代码作为审查对象，各方在同一份记录里逐条提意见、修订和复核。

## 安装与验证

以本地 Codex 为例，在已安装 Git 的 macOS 或 Linux 终端，将仓库克隆到个人技能目录。

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/yellowb/plans-wf.git "$HOME/.agents/skills/plans-wf"
```

技能安装一次即可在本机的多个项目中使用。用 Codex 打开**你要开发的项目**，在新会话里用下面这句话验证安装。

```text
请使用 $plans-wf，告诉我你读取的 SKILL.md 的完整路径。
```

如果返回的是你主目录下的 `.agents/skills/plans-wf/SKILL.md`，就可以开始了。如果技能没有出现在列表里，重启 Codex 后再试。以后更新这份安装时，可运行 `git -C "$HOME/.agents/skills/plans-wf" pull --ff-only`。[Codex 官方技能指南](https://learn.chatgpt.com/docs/build-skills)

## 快速上手：从新建事项到验收

假设你的项目已有任务列表和筛选功能，现在要增加 CSV 导出。下面的提示词都在这个项目的会话里发送。

### 创建事项

```text
请用 $plans-wf 新建一个「任务列表导出 CSV」事项。先帮我整理需求和验收条件，等我确认后再实施。
```

Agent 会先检查项目根目录的 `plans/`。如果这是第一次使用，缺少规则文件，它会列出需要创建的路径并请你确认。在全新项目里，可以回复「同意创建 `plans/`、`plans/AGENTS.md` 和 `plans/README.md`，然后继续新建这个事项」。已有完整规则的项目会直接沿用本地规则。

创建完成后，你可以在 `plans/README.md` 的 `Items` 表找到事项入口。下文以 `plans/2026-11-26-task-list-csv/` 为例，实际目录名以你的项目为准。

### 定下验收条件，写 S01 方案

```text
导出当前筛选命中的全部任务，列顺序为 ID、标题、状态。没有匹配任务时只保留表头。
标题里的英文逗号和双引号，导出后都要能原样读回。请记录这些验收条件，先给我实施方案。
```

Agent 把确认的条件写入 `requirements/`，把实施步骤和检查方法写入 `plan/`。这个例子可以一次交付和验证，所以只设一个阶段 `S01`。如果想先请另一位 Agent 审方案，就在这一步转到下一节的交叉审查示例。

### 换一个会话接着做

```text
请用 $plans-wf 恢复「任务列表导出 CSV」事项。告诉我 S01 已经确定了什么、下一步是什么，然后等我指令。
```

新会话从事项的 `README.md` 和 `STATE.md` 找到当前进度，再读取相关需求、决定和方案。你可以根据它的回报决定是否开始实施。

### 实施与验收

```text
按已确认的 S01 方案实现 CSV 导出，逐项验证筛选范围、空结果和特殊标题，记录实际结果。
S01 通过后请做整体验收，全部通过再关闭事项。
```

例如，任务标题是 `修复 "登录", 超时` 时，用 CSV 解析器读回导出文件，标题应仍是一个字段，文字与原值完全一致。Agent 在 `result/` 记录实际检查结果和验收结论。检查失败时，`STATE.md` 会反映待处理的问题。整体验收通过并关闭后，事项状态为 `done`。

## 如何让另一个 Agent 交叉审查

要在编码前审查 S01 方案，先在写方案的会话里发起交审。

```text
请把「任务列表导出 CSV」的 S01 方案作为一个对象发起交叉审查。
```

首次交审时，Agent 在事项下创建 `review/`，把方案路径、交审版本和验收依据写入共享记录并署名。它会在回复末尾给出可直接复制的提示词。下面用示例项目的路径 `/work/taskboard` 展示一次交接。

```text
请读取 /work/taskboard/plans/2026-11-26-task-list-csv/review/s01-plan-review.md，
按记录链接的工作流和验收条件初审 S01 方案。核对方案版本，把每条发现的位置、依据和修订建议写回同一份记录，并给出本轮结论。
```

你自己选择审查者，在能读写同一工作区的另一个 Agent 会话里粘贴**当次回复生成的提示词**，其中已经填好实际路径。接手者可以从记录里的链接读取工作流。之后每次需要交接，当前 Agent 都会给出下一段提示词。

| 谁在做什么 | 共享记录如何变化 |
| --- | --- |
| 审查者初审方案 | 假设方案只检查普通标题。审查者新建 `R01`，指出遗漏了带逗号和双引号的标题，建议补上读回校验，标为「待处理」。 |
| 方案作者核实并修订 | 作者确认遗漏，在 S01 方案里补入上面的特殊标题样例。在 `R01` 下追加修改位置、方案版本和核实依据，标为「待复审」。 |
| 审查者复审新版方案 | 审查者对照修订后的方案，确认检查方法覆盖了验收条件，在 `R01` 下记录证据并关闭。没有其他未决项时，写下该版本「审查通过」的结论。随后可以按方案实施并实际验证导出文件。 |

如果复审发现 `R01` 还有遗漏，就继续写在原编号下。本例若另有独立的新问题，就在发现当轮取下一个编号 `R02`。修订超出授权范围时，Agent 会先请你决定。以后若要单独审查代码实现，就为代码另开一份记录。

每条交审说明、意见、修订说明和结论都署定稿者的 Agent 名称和模型。模型无法核实时写「模型：未确认」。接手者会按原署名向你报告上一手是谁。[共享审查记录模板](assets/templates/plans/README.md#共享审查记录模板)

## 常用工作流速查

用自己的话描述目标即可。下表的入口链接到技能随附的工作流说明。

| 我想做什么 | 可以这样说 | 工作流入口 |
| --- | --- | --- |
| 创建事项 | 为任务列表导出 CSV 新建一个事项。 | [Create New Item](assets/templates/plans/README.md#create-new-item) |
| 换会话恢复进度 | 恢复 CSV 导出事项，告诉我上次停在哪里。 | [Resume Item](assets/templates/plans/README.md#resume-item) |
| 记录决定或证据 | 把空结果只保留表头的决定和原因记到事项里。 | [Update Item](assets/templates/plans/README.md#update-item) |
| 规划、实施或重开阶段 | 导出的列顺序变了，请判断要重开哪些阶段、补验哪些结果。 | [Plan and Execute Stages](assets/templates/plans/README.md#plan-and-execute-stages) |
| 请另一位 Agent 复核 | 把 S01 的导出方案交给另一个 Agent 审查。 | [Cross-Agent Review](assets/templates/plans/README.md#cross-agent-review) |
| 给人工评审写导读 | 给第一次看这份 diff 的同事写一份导读，先让我看大纲。 | [Write Code Review Guide](assets/templates/plans/README.md#write-code-review-guide) |
| 精简事项记录 | 整理过长的状态快照，保留有效决定和证据链接。 | [Compact Item Memory](assets/templates/plans/README.md#compact-item-memory) |
| 转换事项状态 | 核对进入整体验收的条件，满足后更新事项状态。 | [Transition Status](assets/templates/plans/README.md#transition-status) |
| 关闭或归档 | 整体验收已通过，请记录结论并关闭事项。 | [Close Item](assets/templates/plans/README.md#close-item) |
| 核验合并结果 | 核对事项分支合入 main 后，CSV 导出的各项变更是否完整保留。 | [Verify Public Branch Integrity](assets/templates/plans/README.md#verify-public-branch-integrity) |

## 记录在哪里

下面是**使用技能的项目**里的目录。查当前进度打开 `STATE.md`，核对验收时对照 `requirements/` 和 `result/`，追溯审查意见则按编号查 `review/`。

```text
plans/
├── AGENTS.md                      工作区的事项规则
├── README.md                      工作流和事项总索引
└── 2026-11-26-task-list-csv/
    ├── README.md                  事项目标、范围和关键文件索引
    ├── STATE.md                   当前位置、下一步和阻塞
    ├── requirements/              需求与验收条件
    ├── context/                   已作出的决定和理由
    ├── research/                  调研材料
    ├── plan/                      S01 实施方案
    ├── result/                    实际验证结果与验收结论
    ├── assets/                    样例、日志等附件
    └── review/                    首次交审时创建
        └── s01-plan-review.md     S01 方案的初审、修订和历次复审
```

本项目采用 [MIT 许可证](LICENSE)。
