# 🐝 Swarmit

[简体中文](#简体中文) · [English](#english) · [SKILL.md](skills/swarmit/SKILL.md)

**hap1bech** · Codex Skill · [MIT License](LICENSE)

让多个智能体分头查资料、交叉核对，再把结果交给负责创作的智能体。

Split research across agents, check the findings, then hand the verified material to the agents building the final deliverables.

## 简体中文

Swarmit 按任务之间的依赖关系划分阶段。同一阶段里，独立任务可以并行。主智能体（主机）核对结果后，再启动依赖这些结果的工作。所有子智能体沿用主模型，各自按任务类型分配推理强度。

### 安装

1. 下载并解压本仓库，或用 Git 克隆到本地。
2. 复制整个 [`skills/swarmit`](skills/swarmit/) 文件夹，放到下列位置之一。保留其中的 `agents` 子目录。
   - 个人使用放到 `~/.agents/skills/swarmit/`。Windows 用户可在资源管理器中打开 `%USERPROFILE%` 找到主目录。
   - 仅当前项目使用放到项目根目录下的 `.agents/skills/swarmit/`。
3. 确认目标目录里直接包含 `SKILL.md`。在 Codex 中输入 `$swarmit` 选择技能。若列表未更新，重启 Codex。详见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

### 先试一次

下面的虚构数据足够完成一次小测试，无需联网或安装办公软件。

```text
$swarmit 只用以下资料，不联网。请让两个智能体各核对一块开发板，
再合并成 Markdown 对比表，最后回答哪块板的 SRAM 更大。缺失项不要猜。

A 板：Flash 128 KB，SRAM 32 KB。
B 板：Flash 256 KB，未列出 SRAM。
```

**检查结果**　B 板的 Flash 更大，但资料不足以比较 SRAM。表中 B 板的 SRAM 应标为「未提供」。

### 推理强度

在任务开头写 `swarm`、`swarm+` 或 `swarm++`。也可写成 `swarmit`、`swarmit+`、`swarmit++`。每个 `+` 将子任务的推理强度提高一档，主机沿用会话设置。

| 子任务 | `swarm` | `swarm+` | `swarm++` |
| --- | --- | --- | --- |
| 搜索和资料查证 | low | medium | high |
| Markdown、TXT、Word 文档 | medium | high | xhigh |
| PPT、前端和后端编程 | high | xhigh | max |
| PCB 布局布线、SolidWorks 装配等专业操作 | xhigh | max | ultra |

表中是目标档位，实际以模型支持的范围为限。你可以覆盖某一项，例如「`swarm++` 做一份产品对比 PPT，搜索仍用 `low`」。

### 一次任务如何协作

> swarm+ 查 RP2040 和 RP2350A 的官方手册，做一份 Excel 参数对比表和五页选型 PPT。每个关键参数都要注明手册页码。

1. **并行查证**　「搜索1」和「搜索2」各查一款芯片。单次查找无效就尝试换站。同一问题最多查五次，仍无结果就报告已知事实和缺口。
2. **核对后制作**　主机核对型号、单位和测试条件。「EXCEL」和「PPT」分别制作表格和演示文稿。创作智能体只用指定软件和已有资料，缺信息时可以直接联系原搜索智能体。
3. **统一交付**　主机检查两份文件中的数字和出处是否一致，标出仍未核实的项目。只要当前会话仍保留连接，就可以唤回原智能体返工。

**通信规则**　同伴可以简短交流进度、事实和需求。默认按推理档位区分等级，低级智能体不能指挥高级智能体。意外发现的建议可以单独报主机审阅，由主机决定是否告诉用户。转发给其他高级智能体仍需主机明确授权。

**使用边界**　并行、通信和调档能力取决于运行环境。上面的规则由提示词引导，无法提供强制权限隔离。使用专业软件需要另行具备相应工具和访问权限。更多智能体或更高档位可能增加用量，简单任务未必更快。

## English

Swarmit groups tasks into stages based on what each task needs. Independent tasks run in parallel. The lead agent checks their results before starting work that depends on them. Subagents inherit the lead’s model and use a reasoning effort suited to each task.

### Install

1. Download and extract this repository, or clone it with Git.
2. Copy the entire [`skills/swarmit`](skills/swarmit/) folder to **one** of the locations below. Keep its `agents` subfolder.
   - For all your projects, use `~/.agents/skills/swarmit/`. On Windows, open `%USERPROFILE%` in File Explorer to find your home directory.
   - For one project, use `.agents/skills/swarmit/` in the project root.
3. Check that `SKILL.md` sits directly inside the destination folder. Type `$swarmit` in Codex to select the skill. If it does not appear, restart Codex. See the [Codex skills guide](https://developers.openai.com/codex/skills/).

### Try it offline

This example uses fictional data. You can run it without web access or office software.

```text
$swarmit Use only the notes below. Stay offline. Have two agents each check
one board, then combine the results into a Markdown table. Which board has
more SRAM? Leave missing values unknown.

Board A — 128 KB flash, 32 KB SRAM.
Board B — 256 KB flash, SRAM not listed.
```

**Expected result.** Board B has more flash. Its SRAM should be marked “not provided,” so there is no way to tell which board has more SRAM.

### Reasoning effort

Start your request with `swarm`, `swarm+`, or `swarm++`. The longer forms `swarmit`, `swarmit+`, and `swarmit++` work the same way. Each `+` raises the target effort for every subtask by one level. The lead keeps its session settings.

| Subtask | `swarm` | `swarm+` | `swarm++` |
| --- | --- | --- | --- |
| Search and source checks | low | medium | high |
| Markdown, TXT, Word documents | medium | high | xhigh |
| Slide decks, frontend and backend development | high | xhigh | max |
| PCB layout, SolidWorks assembly and similar work | xhigh | max | ultra |

The model’s supported levels determine the actual effort. You can override individual assignments, for example, “`swarm++` Build a product comparison deck. Keep research at `low`.”

### How a task runs

> swarm+ Find the official datasheets for the RP2040 and RP2350A. Create an Excel comparison sheet and a five-slide selection guide. Cite a datasheet page for every key specification.

1. **Research in parallel.** Two search agents each check one chip. When a search fails, the agent tries another site. After five attempts on the same question, it reports the facts it could verify and the remaining gaps.
2. **Create from checked material.** The lead checks part numbers, units, and test conditions. The EXCEL and PPT agents work on separate files. Each uses only its assigned application and supplied material. Either can ask the original search agent for missing data.
3. **Deliver together.** The lead checks both files for consistent numbers and citations and flags anything still unverified. It can recall the original agents for revisions while their connections remain available in the session.

**Communication rules.** Peers can briefly share progress, facts, and requests for information. By default, reasoning effort determines rank. Lower-ranked agents cannot direct higher-ranked agents. They can send an unexpected recommendation separately to the lead, who decides whether to tell the user. Forwarding it to another higher-ranked agent still requires explicit approval from the lead.

**Limits.** Parallel execution, messaging, and effort controls depend on the host. These instructions guide behavior and cannot enforce access controls. Specialized applications require separate tools and permissions. More agents or higher effort can increase usage and may slow down simple tasks.
