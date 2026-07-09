# R-SCOPE-A 七步标准交付法 Skill

> **Result-to-Standardized Chain of Problems and Execution Automation**
> 从结果型需求,到标准化问题链,再到自动化交付

一个面向 AI 实际工作任务的方法论 skill:让 AI 不再直接回答模糊需求,而是先把需求拆成**可执行、可校验、可复用**的标准化问题链,再分任务执行、过程校验,最后沉淀为可复用的模板和工作流。

核心思想一句话:

> **先把简单需求复杂化,再把复杂问题结构化,最后把结构化问题自动化。**

## 七步法概览

| 步骤 | 名称 | 核心问题 |
|---|---|---|
| R | Result 识别结果 | 用户真正想要的交付物是什么? |
| S | Standard 定义标准 | 输入是什么?输出是什么? |
| C | Constraint 明确边界 | AI 做什么,不做什么,哪里必须人工确认? |
| O | Over-decompose 复杂化拆解 | 一句话里隐藏了哪些子问题? |
| P | Problem Chain 问题链 | 子问题如何组织成可执行链条? |
| E | Execution & Evaluation 执行校验 | 如何执行、检查、复核? |
| A | Automation 自动化沉淀 | 如何复用为模板、Skill、流程? |

内置**适用判断门**:高频重复 / 出错代价高 / 结果难验证,三条满足两条才走全流程,简单任务直接回答,避免流程税。

## 仓库结构

```
rscope-a-skill/
├── codex/rscope-a/        # Codex CLI 版本(也适用于 Claude Code)
│   ├── SKILL.md
│   └── references/
│       ├── task-template.md   # 任务启动模板(可直接填空)
│       └── examples.md        # 政策对比、客户画像两个完整拆解示例
└── openclaw/rscope-a/     # OpenClaw 版本(含 OpenClaw 生态展示字段)
    ├── SKILL.md
    └── references/
```

两个版本的方法论正文完全一致,区别仅在 frontmatter 元数据,按各平台生态惯例定制。

## 安装

先克隆仓库:

```bash
git clone https://github.com/calven-qi/rscope-a-skill.git
```

### Codex CLI

```bash
mkdir -p ~/.codex/skills
cp -r rscope-a-skill/codex/rscope-a ~/.codex/skills/
```

重启 codex 会话后自动加载。

### OpenClaw

```bash
mkdir -p ~/.openclaw/skills
cp -r rscope-a-skill/openclaw/rscope-a ~/.openclaw/skills/
```

新会话自动加载。

### Claude Code

Codex 版本同样遵循 Claude Code 的 Agent Skills 目录规范,可直接安装(以你当前 Claude Code 版本的实际加载结果为准):

```bash
mkdir -p ~/.claude/skills
cp -r rscope-a-skill/codex/rscope-a ~/.claude/skills/
```

### 验证安装

新会话中对 AI 说"用 R-SCOPE-A 拆解一个任务"。如果它先输出适用判断和任务拆解结果(而不是直接干活),说明 skill 已生效。

## 更新

安装的是复制品,不会自动同步——仓库每次更新后,每台机器都要重新拉取并覆盖。下面一条命令搞定,**更新后重开会话才生效**。

**OpenClaw(macOS / Linux):**

```bash
cd /tmp && rm -rf rscope-a-skill && git clone https://github.com/calven-qi/rscope-a-skill.git && rm -rf ~/.openclaw/skills/rscope-a && cp -r rscope-a-skill/openclaw/rscope-a ~/.openclaw/skills/
```

**OpenClaw(Windows PowerShell):**

```powershell
$t="$env:TEMP\rscope-a-skill"; Remove-Item $t -Recurse -Force -EA SilentlyContinue; git clone https://github.com/calven-qi/rscope-a-skill.git $t; Remove-Item "$HOME\.openclaw\skills\rscope-a" -Recurse -Force -EA SilentlyContinue; Copy-Item "$t\openclaw\rscope-a" "$HOME\.openclaw\skills\" -Recurse -Force
```

> 其他平台只需替换路径:Codex 用 `codex/rscope-a` → `~/.codex/skills`;Claude Code 用 `codex/rscope-a` → `~/.claude/skills`。

安装后无需任何配置,两种触发方式:

- **自动触发**:向 AI 提出结果型需求时自动介入,例如"帮我做政策对比""帮我分析这批数据""帮我整理客户资料""帮我写一份报告"
- **手动触发**:明确说"用 R-SCOPE-A 拆解这个任务"

走全流程时,AI 会先输出**任务拆解结果**(交付目标、输入/输出标准、边界约束、问题链、执行计划),经你确认后再执行;执行结果强制区分**事实 / 判断 / 建议 / 推测**,不确定事项必须标注。

## 适用场景

政策分析、客户画像、数据清洗、报告生成、PPT 大纲、经营分析、合规审查、市场分析、会议纪要、周报复盘等高频或高风险任务。

临时查个事实、改一句措辞这类一次性小任务**不会**触发全流程。

## License

本项目采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)(署名 4.0 国际)协议。

你可以自由地复制、分发、修改和商用本项目内容,但**必须署名**:注明原作者 [calven-qi](https://github.com/calven-qi),附上本仓库链接及协议链接,并说明是否对原内容做了修改。完整条款见 [LICENSE](LICENSE)。
