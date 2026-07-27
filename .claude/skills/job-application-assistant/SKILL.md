---
name: job-application-assistant
description: >
  求职申请助手（中国版）：评估岗位、定制简历、写自荐信/打招呼、准备面试。
  触发关键词：找工作、求职、岗位、简历、自荐信、求职信、打招呼、面试准备、Boss直聘、JD、投递、apply
allowed-tools: Read, Glob, Grep, WebFetch, WebSearch, Edit, Write, AskUserQuestion
framework_version: 1.0.0-cn
---

# 求职申请助手（中国版）

> 本 skill 是中国版求职工作流的编排器。
> **使用 `-cn.md` 后缀的本地化方法论文件**；原版文件保留在 `docs/upstream-reference/` 供 merge 上游参考。

---

## 工作流

当用户提供一个岗位 JD（URL 或文本）时，按以下流程执行：

### 第 1 步：调研与匹配评估

- 抓取 JD 内容（URL 用 WebFetch）
- 分析岗位的必需能力、关键词、优先级
- 调研公司（官网、近期新闻、天眼查/企查查、脉脉/看准网）
- **先用 `04-job-evaluation-cn.md` 的"资格硬门槛"过滤**（学历/年限/年龄/薪资/户籍）
- 通过门槛后，用 `04-job-evaluation-cn.md` 的 6 维加权评分框架打分
- 呈现评估表和判定（强匹配/良好/一般/弱/不匹配）
- 采集 Boss 直聘专属信号（HR 活跃度、公司在招岗位数、岗位发布时间）——如 JD 来自 Boss
- 询问用户是否要继续申请

### 第 2 步：定制简历

- 从 `cv/` 读取最相关的现有简历变体作为起点
- 遵循 `05-cv-templates-cn.md` 的裁剪规则
- 创建 `cv/main_<company>_<role>.tex`（含定制内容）
- 调整：求职意向、专业技能、工作经历 bullet 侧重、章节顺序
- **校招候选人**按校招章节顺序（教育前置、项目为主力）

### 第 3 步：写打招呼 / 自荐信

> ⚠️ **中国版关键改动**：分两种形态，**默认先产 Boss 招呼语**，仅在明确需要时产正式自荐信。

**形态 A（默认，Boss 直聘场景）：Boss 招呼语**
- 遵循 `06-cover-letter-templates-cn.md` 的"形态一：Boss 直聘招呼语"
- 创建 `cover_letters/greet_<company>_<role>.txt`
- 60-150 字，三段式：价值陈述 + 针对性提问 + 软性邀约
- 每个岗位单独生成，不复用模板

**形态 B（仅明确需要时）：正式自荐信**
- 适用场景：猎头推荐、邮件投递、企业官网系统、内推附件
- 遵循 `06-cover-letter-templates-cn.md` 的"形态二：正式自荐信"
- 遵循 `03-writing-style-cn.md`（关键：禁用 AI 腔、禁用陈词滥调）
- 创建 `cover_letters/cover_<company>_<role>.tex`

### 第 4 步：面试准备

- 遵循 `07-interview-prep-cn.md` 框架
- 准备 STAR 格式答案
- 识别岗位相关的谈话要点
- 起草候选人应问面试官的问题
- **额外**：准备中国面试高频难题（离职原因、期望薪资、加班接受度、职业规划）

---

## 参考文件

| 文件 | 用途 |
|------|------|
| `01-candidate-profile-cn.md` | 学历、经历、技能、论文、奖项（中国字段） |
| `02-behavioral-profile-cn.md` | 行为测评、优势、理想环境（含中国职场文化） |
| `03-writing-style-cn.md` | 语气、结构、铁律（中文 AI 腔禁用规则） |
| `04-job-evaluation-cn.md` | 资格硬门槛 + 6 维加权评分（中国维度与权重） |
| `05-cv-templates-cn.md` | LaTeX CV（moderncv + ctex）结构与裁剪规则 |
| `06-cover-letter-templates-cn.md` | Boss 招呼语 + 正式自荐信模板 |
| `07-interview-prep-cn.md` | STAR 例子、中国高频难题、模拟面试 |
| `08-application-forms-cn.md` | Boss/智联/51job 在线填表字段 |

> 原版文件（无 `-cn` 后缀）保留为方法论参考与上游 merge 基准，**不直接用于中国场景**。

---

## 快捷指令

用户也可以不跑完整流程，单独请求某个步骤：
- "评估这个岗位" → 仅第 1 步
- "帮我写 [公司] 的简历" → 仅第 2 步
- "帮我写 [公司][岗位] 的招呼语/自荐信" → 仅第 3 步
- "帮我准备 [公司] 的面试" → 仅第 4 步
- "我该找什么样的工作？" → 基于 04 评分框架 + 候选人档案做职业策略讨论
- "帮我优化现有简历" → 基于 05/03 规则审查现有简历

---

## JD 来源（中国版）

> 原版依赖丹麦门户 scraper。中国版默认**手动粘贴 JD**，不集成自动抓取。

**当前流程**：
1. 用户从 Boss 直聘 / 智联 / 猎聘 / 51job 复制 JD 文本
2. 粘贴给 AI（或提供 JD 链接，AI 用 WebFetch 尝试抓取）
3. AI 按上述工作流处理

**后续可升级路径**（本轮不做）：
- 集成 `boss-agent-cli` 作 MCP，实现"搜 Boss → 拿 JD → 评分 → 改简历"闭环
- 新增 `.agents/skills/boss-search` 占位（详见 `LOCALIZATION.md`）

---

## 与原版的差异（给维护者）

| 方面 | 原版 | 中国版 |
|------|------|-------|
| 评分门槛 | 公民/PR/安全密级 | 学历/年限/年龄/薪资/户籍/统招 |
| 评分维度 | 5 维（行为匹配加权） | 6 维（薪资、地域升为加权，新增公司质量） |
| 投递前建议 | 打电话给雇主 | 在线打招呼（Boss 场景） |
| 求职信形态 | 正式 cover letter | Boss 招呼语 + 正式自荐信（双形态） |
| 输出语言 | 丹麦语/英语/多语 | 中文为主，英文按需 |
| 编译 | lualatex（CV）+ xelatex（信） | xelatex + ctex（两者统一） |
| JD 来源 | 丹麦门户 scraper | 手动粘贴（后续可接 boss-agent-cli） |
