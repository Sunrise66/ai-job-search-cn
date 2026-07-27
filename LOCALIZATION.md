# 本地化说明（中国版）

> 本文档记录 `ai-job-search-cn` 相对上游 `MadsLorentzen/ai-job-search` 的所有改造点，
> 以及后续维护、merge 上游、集成 boss-agent-cli 的路径。
>
> **创建时间**：2026-07-27
> **基于上游版本**：`82a6030`（master，2026-07-26）
> **本地化分支**：`cn-localization`

---

## 一、设计原则

1. **原版文件全部保留**，不修改、不删除。便于：
   - 后续 `git merge upstream/master` 时干净合并上游方法论迭代
   - 对照参考原版方法论（有些规则中国版简化了，需回查原版）
2. **本地化版本用 `-cn` 后缀**（文件名）或 `-cn.md`（方法论文件），与原版并存。
3. **编排入口优先指向 `-cn` 版本**：`SKILL-cn.md`、`AGENTS-cn.md`、`apply-cn.md` 是中国版主入口。
4. **方法论核心保留，维度/权重/场景本地化**：不做"纯翻译"，按中国求职市场重构规则。

---

## 二、改造清单

### 新增文件（11 个）

#### 方法论文件（`.claude/skills/job-application-assistant/`）

| 文件 | 对应原版 | 核心改动 |
|------|---------|---------|
| `01-candidate-profile-cn.md` | `01-candidate-profile.md` | 字段中文化；新增统招/社招校招/工作年限/出生年月/项目经历独立章节/证书章节 |
| `02-behavioral-profile-cn.md` | `02-behavioral-profile.md` | 新增"中国职场文化定位"（沟通风格、加班边界、向上管理、团队协作） |
| `03-writing-style-cn.md` | `03-writing-style.md` | 禁用词从英文陈词换成中文 AI 腔（赋能/抓手/底层逻辑/闭环/深度参与/作为一名…/综上所述）；新增中文表达规则 |
| `04-job-evaluation-cn.md` | `04-job-evaluation.md` | **资格硬门槛**：公民/PR → 学历/年限/年龄/薪资/户籍/统招；**6 维加权**：薪资从可选→20%，地域从 Pass/Fail→15%，行为匹配移到面试，新增公司质量 10%；新增 Boss 专属信号采集 |
| `05-cv-templates-cn.md` | `05-cv-templates.md` | 编译 lualatex → **xelatex + ctex**；新增求职意向字段、项目经历独立章节、证书章节；ATS 检查加中文招聘平台差异表；新增校招章节顺序 |
| `06-cover-letter-templates-cn.md` | `06-cover-letter-templates.md` | **双形态**：默认产 Boss 招呼语（形态 A，60-120 字三段式），仅明确需要时产正式自荐信（形态 B）；新增"打招呼→自荐信"递进策略 |
| `07-interview-prep-cn.md` | `07-interview-prep.md` | 新增中国高频难题：离职原因、期望薪资、加班接受度、职业规划、缺点、为什么选我们、手上有 offer 吗 |
| `08-application-forms-cn.md` | `08-application-forms.md` | 适配 Boss/智联/51job 在线填表；自我介绍中文模板；求职动机题 |

#### 编排入口

| 文件 | 对应原版 | 核心改动 |
|------|---------|---------|
| `SKILL-cn.md` | `SKILL.md` | 工作流指向 `-cn.md` 方法论文件；第 3 步改为"默认产招呼语"；新增 JD 来源说明（手动粘贴）；与原版差异表 |
| `AGENTS-cn.md` | `AGENTS.md` | 通用 AI CLI 入口（ZCode/GLM/Codex/OpenCode/Cursor/Cline）；自然语言触发表；冷启动引导；双栈兼容说明 |
| `apply-cn.md`（`.claude/commands/`） | `apply.md` | 完整 drafter-reviewer 编排本地化；编译改 xelatex+ctex；第 2 步默认产招呼语；第 3 步 reviewer 加中文 AI 腔检查；第 5 步加中文渲染验证 |

### 未修改的原版文件（保留）

- 所有原版 `.md`（无 `-cn` 后缀）—— 作为方法论参考和上游 merge 基准
- `CLAUDE.md`、`SETUP.md`、`README.md` —— 暂未本地化（见下方"待办"）
- `.claude/commands/` 下其它命令（`setup.md`、`interview.md`、`outcome.md` 等）—— 暂未本地化
- `.agents/skills/` 下丹麦门户 scraper —— 中国版未使用，保留以备参考

---

## 三、关键方法论决策（与原版的本质差异）

### 1. 评分维度重构（最重要）

| 维度 | 原版权重 | 中国版权重 | 理由 |
|------|---------|----------|------|
| 技术匹配 | 30% | 25% | 中国技术岗 JD 普遍宽泛，硬技能缺口可补 |
| 职业契合 | 30% | 10% | 中国求职者对长期目标的从容度低于欧洲 |
| 经验匹配 | 25% | 20% | 略降，给薪资/地域让位 |
| 薪资 | 可选 | **20%** | 中国版升为加权核心维度（中国求职者最敏感） |
| 地域 | Pass/Fail | **15%** | 升为加权（通勤/外派/搬家是高权重因素） |
| 行为匹配 | 15% | 移到 07 面试 | 评分阶段信息不足难以准确判断 |
| 公司质量 | — | **10%（新增）** | 中国市场风险信号需要专门维度（外包/皮包/仲裁/加班） |

### 2. 资格硬门槛替换

- **原版**：公民/PR/安全密级（欧洲移民语境）
- **中国版**：学历层次、工作年限、年龄（35 岁红线）、薪资交集、户籍/城市、统招/全日制

### 3. 投递前交互重构

- **原版**：建议打电话给雇主（欧洲邮件文化）
- **中国版**：在线打招呼（Boss 场景），先招呼语后简历的递进策略

### 4. 求职信形态分裂

- **原版**：单一正式 cover letter
- **中国版**：双形态——Boss 招呼语（默认，60-120 字）+ 正式自荐信（按需，1 页 PDF）

### 5. 编译工具链统一

- **原版**：CV 用 lualatex，自荐信用 xelatex
- **中国版**：两者统一用 **xelatex + ctex**（ctex 是中文排版事实标准）

---

## 四、环境依赖（Windows + MiKTeX）

中国版在 Windows 下的额外依赖：

### 必需

- **MiKTeX**（[下载](https://miktex.org/download)）+ ctex 相关包：
  ```powershell
  mpm --install=ctex --install=xecjk --install=envbox --install=xltxtra --install=fontawesome5 --install=fontawesome6
  ```
- 设置 MiKTeX 自动安装缺失包（避免编译时弹窗阻塞）：
  ```powershell
  initexmf --set-config-value=[MPM]AutoInstall=1
  ```

### 可选（ATS 检查）

- **poppler**（提供 `pdftotext`）：`choco install poppler`
- 缺失时跳过 ATS 机械检查，降级为目视核对

### 字体（可选）

- 系统默认：微软雅黑（正文）、SimSun（备用）
- 推荐：思源黑体 / 思源宋体（开源跨平台，更现代）

---

## 五、使用方式

### 方式 A：Claude Code（完整斜杠命令）

```bash
cd D:\workspace\projects\ai-job-search-cn
claude
# 然后用 /setup-cn（待创建）或直接对话引导填充档案
# 用 /apply-cn <JD 链接或文本> 触发完整工作流
```

> 注意：`setup-cn.md`、`interview-cn.md` 等命令暂未创建，当前用 `AGENTS-cn.md` 的自然语言触发。

### 方式 B：其它 AI CLI（ZCode / GLM / Codex / OpenCode / Cursor / Cline）

```bash
cd D:\workspace\projects\ai-job-search-cn
<你的 AI CLI>
# AI 会自动读 AGENTS-cn.md（或 AGENTS.md）
# 用自然语言触发：
#   "评估这个岗位 [JD]"
#   "帮我写 XX 公司的简历"
#   "帮我写 XX 公司 XX 岗位的打招呼"
#   "冷启动这个求职系统"（填充档案）
```

### 方式 C：手动使用方法论文件

即使不用任何 AI CLI，`-cn.md` 方法论文件本身就是高质量的求职 SOP 文档，
可手动阅读参考，或复制到任意 AI 对话里当 prompt。

---

## 六、后续待办（按优先级）

### 高优先级

1. **首次冷启动**：用真实简历跑一遍 `/apply-cn` 或自然语言工作流，验证本地化效果，迭代规则
2. **本地化 `setup.md`**：创建 `setup-cn.md`，引导填充中国字段（学历层次、统招、求职类型等）
3. **本地化 `CLAUDE.md`**：候选人档案模板中文化（当前是英文占位）

### 中优先级

4. **本地化 `interview.md`、`outcome.md` 等命令**
5. **创建示例简历**：`cv/main_example.tex` 改为中文示例（含 ctex），便于冷启动参考
6. **测试编译**：在 Windows MiKTeX 下编译一份中文简历，验证 ctex 配置正确

### 低优先级（未来增强）

7. **集成 boss-agent-cli**（见下方第七节）
8. **本地化 README.md**：项目说明中文化
9. **薪资数据本地化**：`salary_lookup.py` 接入中国薪资数据源（如看准网/Levels.fyi 中国区）

---

## 七、后续集成 boss-agent-cli 的路径

> 本轮本地化**未集成** boss-agent-cli（用户决策：先手动粘贴 JD，方法论稳定后再集成）。
> 这里记录未来集成的路径，避免重复调研。

### 集成方案

**架构**：
```
boss-agent-cli（MCP Server）  →  本地化方法论（-cn.md 文件）
       ↓ JD JSON 信封              ↓ 评分 + 裁剪
"搜 Boss → 拿 JD"            "评估 → 改简历 → 写招呼语"
```

**两种集成模式**：

#### 模式 1：MCP 模式（推荐）

在 Claude Code / ZCode 配置中挂载 boss-agent-cli 为 MCP Server：

```json
{
  "mcpServers": {
    "boss": {
      "command": "boss-agent-cli",
      "args": ["mcp"]
    }
  }
}
```

然后在 `apply-cn.md` 第 0 步增加：
- 如用户提供的是 Boss 岗位链接，优先调用 `boss detail <jobId>` 获取结构化 JD
- 第 1 步评分时调用 `boss search` 补充同公司其它岗位（判断公司真实性）

#### 模式 2：JSON 管道模式

新增 `.agents/skills/boss-search/`（参考原版 `linkedin-search` 结构），
封装 boss-agent-cli 的 `search` 和 `detail` 命令，输出 JSON。

### 集成前提

1. **方法论已验证**：先用手动粘贴 JD 跑通完整流程，确认评分和裁剪规则符合预期
2. **boss-agent-cli 已安装**：`pip install boss-agent-cli`，完成 Boss 登录态配置
3. **风险评估**：boss-agent-cli 默认只读，集成到本框架不引入投递风险

### 集成工作量预估

- MCP 模式：修改 `apply-cn.md` 第 0/1 步 + 更新 `AGENTS-cn.md` 说明，约 2-3 小时
- JSON 管道模式：新增 `.agents/skills/boss-search/` + 修改编排，约半天

---

## 八、维护：如何 merge 上游更新

上游（`MadsLorentzen/ai-job-search`）很活跃（27k star，几乎每天提交）。
方法论迭代值得定期同步。流程：

```bash
cd D:\workspace\projects\ai-job-search-cn
git fetch upstream
python tools/check_upstream_updates.py   # 对比 framework_version，列出哪些方法论文件变了
git merge upstream/master                # 三方合并
```

### merge 策略

- **原版文件（无 `-cn`）**：直接接受上游更新（我们不修改它们）
- **`-cn` 文件**：手动对比上游原版的 `framework_version` 变化，把方法论迭代**翻译/移植**到 `-cn` 版
  - 如上游 `04-job-evaluation.md` 新增了一个评分维度 → 评估是否适用于中国，移植到 `04-job-evaluation-cn.md`
  - 如上游修了一个 LaTeX 编译 bug → 对应检查 `05-cv-templates-cn.md` 是否需要同步修复
- **冲突是特性不是失败**：`-cn` 文件与原版文件名不同，通常不直接冲突；
  但如果上游改了 `SKILL.md` 的编排逻辑，需要手动同步到 `SKILL-cn.md`

### release 节奏建议

- 优先 merge **tagged release**（如 `v1.1.0`），而非 raw master——release 是经过审查的检查点
- 每月或每季度同步一次，避免积累太多差异

---

## 九、与上游的关系（致维护者）

本项目是 `MadsLorentzen/ai-job-search` 的**中国本地化 fork**，遵循 MIT 协议。

- **方法论资产**（评分框架、CV 裁剪、PDF/ATS 验证、drafter-reviewer 编排）归属上游作者 MadsLorentzen
- **本地化改造**（中国维度、中文 AI 腔禁用、Boss 招呼语、双栈入口）为本 fork 新增
- 欢迎社区贡献：新增 `-cn` 文件、改进本地化规则、补充中国招聘平台适配
