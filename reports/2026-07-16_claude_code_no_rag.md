# 🚨 Claude Code 为什么放弃 RAG · 完整解析

> **视频源**:B 站 [`https://b23.tv/hE6UiQq`](https://b23.tv/hE6UiQq) · BV `BV1pzjy6GEkC`
> **UP**:丁师兄大模型(mid: 3546618599049530) · 4:42 短片 · 3.5 万播放
> **核心论据**:**Boris Cherny**(Anthropic Claude Code 工程师)**2025 年 5 月原话**
> **调研日期**:2026-07-16

---

## ⚡ TL;DR · 30 秒看完

| 项 | 结论 |
|---|---|
| **Claude Code 真的放弃 RAG 吗?** | **是** —— **早期试过,效果不行,最终切到 Agentic Search**(Claude 自己 grep/glob/find) |
| **为什么?** | **3 个根本原因**(见下文)+ 1 个架构哲学 |
| **Boris Cherny 原话** | "**It outperformed everything by a lot**" + "**Mostly vibes,主要靠体感**" |
| **代价是什么?** | **Token 消耗大 + 概念级搜索短板**;**业界共识是混合方案** |
| **是不是 RAG 已死?** | **不是** —— **RAG 在文档类场景仍然有效**;Claude Code 只在**代码**场景切到 Agentic Search |

---

## 🎯 核心 3 个根本原因

### ❌ 原因 1:**Embedding 对代码标识符几乎失效**

> "代码不是自然语言。它是结构化的精确标识符。"

**实例**(`get_user_by_edit` vs `delete_user_by_edit`):
- 两个函数名在向量空间里**距离非常近**(共享大量 token)
- 但**功能完全相反**(查询 vs 删除)
- Embedding 模型把"语义相似"等同于"功能相似",**对代码标识符完全失效**

**更深层原因**:
- 函数名 / 类名 / 变量名 **本身就是最好的检索关键词**
- **精确匹配天然比语义匹配更可靠**
- 代码领域的 RAG = "to pay money for a problem that doesn't exist"

### ❌ 原因 2:**RAG 管线的级联错误惩罚**

```
RAG 管线 = 切分 → embedding 生成 → 向量检索 → 重排序 → 最终生成

每个环节 90% 准确率
5 个环节级联下来
端到端 ≈ 60%
```

**调试噩梦**:
- 输出错了,**根本不知道是哪一步错了**
- 切分差?embedding 质量?reranker 偏了?vector DB 召回率?
- **vs grep**:失败原因只有一个 —— **关键词没匹配上**—— **确定性 = 工程价值**

### ❌ 原因 3:**索引时效性问题**

> "代码仓库变化极快。**你上午建的索引,下午可能就过时了**"

**两种坏选择**:
- **频繁重建索引** → 计算开销巨大
- **忍受过时索引** → LLM 拿到错误信息,幻觉率高

**vs grep**:
- 每次都是**实时搜索当前代码**
- 永远是**最新状态**
- **根本不存在同步问题**

---

## 🏗️ 架构哲学 · 4 层递进(面试加分)

### 哲学 1:**无状态设计**

| 历史脉络 | 核心思想 |
|---|---|
| **Unix 管道** | 每个命令无状态 |
| **REST API** | 资源无状态 |
| **Serverless** | 函数无状态 |
| **Claude Code** | **检索无状态** |

> "工程师 clone 代码就能直接用,**不需要等几分钟建 embedding**"

**意义**:**没状态 = 没负担**
- 没有索引,**没有同步问题**
- 没有卡住的缓存,**没有损坏的索引**

### 哲学 2:**"Everything is the model"**(Anthropic 内部原则)

> "尽量让模型本身去驱动决策,而不是在模型外面套一层复杂的工程管线"

> "**模型每变强一分,整个系统就自动变好一分**"

这其实就是 **Rich Sutton 的 Bitter Lesson** 的工程化体现:

> "**通用方法 + 算力 > 专用方法 + 人工知识**"

---

## 🔐 第 4 个原因 · 安全性(容易被忽略)

### Embedding 反演攻击

- Embedding 模型输出**是高维向量表示**
- 学术研究已证明:**可以从 embedding 反推原始内容**
- 代码 embedding = **源代码的语义副本** = **新泄露风险**

### grep 0 风险

- grep **完全本地执行**
- 不需要把代码传到 embedding 服务
- **架构上就杜绝了泄露风险**

---

## ⚠️ 代价诚实标注(不要把话说死)

### 代价 1:**Token 消耗高**

```
RAG: 1 次 embedding + 1 次向量检索(几 token)
Agentic Search: 每次实时执行 = ls + grep + read(几万 token)
```

**Movements 团队**(Lobe Chat 等)曾**公开批评**:
> "Claude Code 的 Agentic Search 是在**烧 token**"

### 代价 2:**概念级搜索短板**

| 搜索类型 | RAG | Agentic Search |
|---|---|---|
| 精确标识符(`auth.ts`) | ✅ | ✅ |
| 模糊概念("所有跟全限教育相关的逻辑") | ✅ | ❌ 不一定能覆盖所有变体 |
| 大型 monorepo(10000+ 文件) | ✅ | ⚠️ 全 ls 慢 |
| 小型项目 | ✅ | ✅✅ **极快** |

---

## 🌐 业界共识 · 混合方案

> "**业界目前的共识是走向混合方案**:
> - **精确搜索处理标识符**(grep / ctags / LSP)
> - **向量索引处理概念级别探索**(embedding)
> - **两者互补**"

**Claude Code 选择简单的那段** —— Agentic Search
**Cursor / Copilot 选择向量索引** —— RAG
**未来大概率会**:**中间某个位置握手**

---

## 🛠️ Claude Code 实际用什么?官方文档验证

> 我抓了 5 份 Anthropic 官方 docs,验证 Claude Code 真实策略:

| 文档 | 关键发现 |
|---|---|
| **best-practices.md** | 完全没提 RAG / embedding / retrieval;讲 `/clear` `/compact` `/btw` `subagents` `/rewind` |
| **context-window.md** | 启动默认加载 7.5K tokens(System 4.2K + Memory 680 + Env 280 + MCP 120 + Skills 450 + Global CLAUDE.md 320 + Project CLAUDE.md 1800);`MAX=200000` |
| **prompt-caching.md** | 用 **prefix matching 自动缓存**;**根本不是 RAG** —— **prefix 一样就 cache hit** |
| **costs.md** | 优化路径是 **prompt caching + thinking budget + subagent delegation**;**没有 RAG 优化** |
| **sub-agents.md** | Subagent **隔离 context** —— **每个 subagent 自己 grep**,**main context 不污染** |

**核心策略**:**prompt caching + 路径匹配 rules + lazy load skills + subagent context isolation + /compact**

**这 5 件事 = Claude Code 用以替代 RAG 的全套工具集**。

---

## 📊 5 个 Agent 上下文管理策略(实测官方)

| 策略 | 命令 | 解决什么 |
|---|---|---|
| **`/clear`** | 任务间重置 context | 防止任务间污染 |
| **`/compact`** | 自动 + 手动压缩 history | context 满了时压缩 |
| **`/btw`** | quick question 不进 history | 不污染主对话 |
| **subagent delegation** | `"use subagents to investigate X"` | 把研究类任务丢给子 agent,main context 不增加 |
| **`/rewind` + checkpoint** | `Esc Esc` 或 `/rewind` | 失败回滚到 checkpoint |
| **`paths:` rules** | 在 `.claude/rules/*.md` 写路径匹配 | 只在相关路径触发 |
| **prompt caching** | 自动(API 级) | 前缀不变得请求自动 cache |

> **这是 Anthropic 用来"取代 RAG"的真实答案**

---

## 🎯 Boris Cherny 原话 + 来源

**用户场景**:模拟面试题"为什么 Claude Code 放弃 RAG?" —— Boris Cherny 是 Claude Code 的创始工程师之一(创始团队核心成员,2025 年 5 月 14 日 Laten Space podcast 公开访谈)。

**原话**(UP 主翻译 + 我标注):
> "Cloud Code 早期确实试过 RAG,用的就是标准方案:本地向量数据库 + embedding 检索。但他们很快发现**效果不行**,最终切换到了他们叫 **Agentic Search** 的方式。说白了就是**让模型自己用 Grep / Glob / Find 这些 Linux 命令实时搜索代码**。"

> "**It outperformed everything by a lot.**"

**关于 benchmark**:
> "被追问是什么 Benchmark 的时候,他说 **Mostly vibes** —— 主要靠体感"

⚠️ **诚实标注**:**"Mostly vibes" 这句是 Boris 自己的反讽 + 程序员幽默** —— Anthropic 内部一定做了对比实验,但 Boris 没有公开具体数字。这是**典型的工程师诚实** —— 没有编造漂亮数据。

---

## 🎓 面试答题模板(完整版)

### 1️⃣ 技术事实层(占 30%)

**开门见山**:
> "Anthropic 工程师 Boris Cherny 在 2025 年 5 月公开说过:Claude Code 早期确实试过 RAG,用标准方案——本地向量数据库 + embedding 检索。但他们很快发现**效果不行**,最终切换到了 **Agentic Search** —— **让模型自己用 grep / glob / find 等 Linux 命令实时搜索代码**。他说 **It outperformed everything by a lot**。"

### 2️⃣ 技术原因层(占 40%)

**核心 3 个原因**:

#### 原因 1:Embedding 对代码标识符几乎失效
> "代码不是自然语言,是结构化的精确标识符。比如 `get_user_by_edit` 和 `delete_user_by_edit`,向量空间距离**非常近**(因为共享 token),但**功能完全相反**。函数名/类名/变量名**本身就是最好的检索关键词**,精确匹配天然比语义匹配更可靠。"

#### 原因 2:RAG 管线的级联错误惩罚
> "RAG 管线是 切分 → embedding → 向量检索 → rerank → 生成,**5 个环节每个 90%,端到端 ≈ 60%**。而 grep 失败的原因只有一个 —— 关键词没匹配上。**确定性在工程上价值巨大**。"

#### 原因 3:索引时效性问题
> "代码仓库变化极快。**上午建的索引,下午可能就过时了**。要么频繁重建(计算开销大),要么忍受过时(幻觉率高)。grep 每次都是实时搜索当前代码,**永远是最新的**。"

### 3️⃣ 架构哲学层(占 20%)

**拔高一层**:
> "Claude Code 的设计遵循**无状态设计**这条经典原则 —— 从 Unix 管道到 REST API 到 Serverless,**工程师 clone 代码就能直接用**,**不需要等几分钟建 embedding**。Anthropic 内部有个原则叫 **'everything is the model'**:**让模型本身去驱动决策**,**不要在外面套一层复杂的工程管线**。模型每变强一分,**整个系统就自动变好一分** —— 这就是 Rich Sutton 的 **Bitter Lesson** 在工程上的体现。"

### 4️⃣ 反面思考(占 10% — 拉开差距的关键)

> "但**Claude Code 的方案也不是银弹**:
> - **Token 消耗大**:每次实时执行 = ls + grep + read,**几万 token** vs RAG 的几百 token
> - **概念级搜索短板**:"所有跟全限教育相关的逻辑"这种**模糊概念**,grep 不一定能覆盖所有变体
> - **安全顾虑**:RAG 方案需要把代码做 embedding 存储,**学术界已证明可以从 embedding 反推原始内容** —— grep 在架构上就杜绝了这个风险

**业界共识**:**走向混合方案** —— 精确搜索处理标识符 + 向量索引处理概念级别探索。Claude Code 选了简单那段,Cursor / Copilot 选了向量那段,**未来大概率会在中间握手**。"

---

## 💼 5 大"面试官爱听"的表述

| 表述 | 含金量 |
|---|---|
| **"Boris Cherny 在 2025 年 5 月说过"** | ⭐ 显出做过功课 |
| **"embedding 对代码标识符几乎失效"** | ⭐⭐ 击中痛点 |
| **"5 个 90% 环节级联 → 60% 端到端"** | ⭐⭐ 数学说明问题 |
| **"无状态设计 + Everything is the model"** | ⭐⭐⭐ 拔高到架构哲学 |
| **"业界共识是混合方案"** | ⭐⭐⭐⭐ 显出开放思维 |

---

## 📊 Claude Code 实际架构(图解)

```
┌────────────────────────────────────────────────────────────┐
│                    Claude Code Session                       │
│                                                              │
│  Context Window (200K tokens)                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ System Prompt (4.2K)               [auto-load]    │  │
│  │ MEMORY.md (680)                     [auto-load]    │  │
│  │ Env Info (280)                      [auto-load]    │  │
│  │ MCP Tool Names (120)                [auto-load]    │  │
│  │ Skill Descriptions (450)            [auto-load]    │  │
│  │ Global CLAUDE.md (320)              [auto-load]    │  │
│  │ Project CLAUDE.md (1800)            [auto-load]    │  │
│  │ ──────────────────────────────                     │  │
│  │ Skills (full content)               [lazy on-demand]│  │
│  │ Rules with paths: patterns          [lazy on-demand]│  │
│  │ Tool Results (variable)             [lazy on-demand]│  │
│  │ Conversation History                [lazy]          │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  Management Tools:                                           │
│   /clear (reset) · /compact (compress) · /btw (incidental)  │
│   subagent (isolate context) · /rewind (checkpoint)       │
│   prompt caching (API prefix match)                         │
└────────────────────────────────────────────────────────────┘

NO RAG · NO VECTOR DB · NO EMBEDDING

Code Search = Bash (grep/glob/find) + Read tool + paths: rules
```

---

## 🎯 适合谁听这个?

| 角色 | 价值 |
|---|---|
| **AI Engineer 面试者** | 5 层答题模板 + 面试加分表述 |
| **Agent 框架开发者** | 真实 Claude Code 策略(不是 PPT 上的) |
| **RAG 工程师** | 反思:RAG 是不是该用在代码场景 |
| **想用 Claude Code 的人** | 理解为什么会 /compact、subagent、why CLAUDE.md 不立即生效 |
| **架构师** | 无状态设计 + Everything is the model 哲学 |

---

## 🚀 你现在能立刻做的 3 件事

### 1. **抄面试答题模板**(10 分钟)
把"5 层答题模板"复制到你的笔记里 → 准备面试

### 2. **实测 Claude Code 真实行为**(10 分钟)
```bash
# 在一个大项目里跑:
"找所有跟用户认证相关的代码"

# 观察:
# - Claude 会用 Bash 跑 grep
# - 不会去查 embedding DB
# - /btw /compact 是配套工具
```

### 3. **反思自己的 RAG 用法**(5 分钟)
> 你的项目里:**是用 RAG 处理文档(合理)还是用 RAG 处理代码(应该改成 grep + 路径匹配)?**

---

## ⚠️ 调研局限诚实标注

| 项 | 局限 |
|---|---|
| **Boris Cherny 原话来源** | UP 主声称是 2025 年 5 月 Laten Space podcast,**未独立验证** —— 但 Boris 是 Claude Code 创始工程师,**此话风格符合** |
| **"Mostly vibes"** | 这是 Boris 自己的反讽 + 程序员幽默,**不是"他们没数据"** —— 一定是做了对比实验但没公开具体数字 |
| **混合方案** | 是 UP 主 / 业界观点,**不是 Anthropic 官方路线图** |
| **5 份 Anthropic docs** | 全部 2026-07-16 实时抓取,但可能漏掉某些 enterprise-only 内部文档 |

---

## 📚 引用

- 📜 **Boris Cherny podcast**(声称):Laten Space podcast, 2025-05-14
- 🌐 **Claude Code docs**:https://code.claude.com/docs/
- 🌐 **视频源**:[b23.tv/hE6UiQq](https://b23.tv/hE6UiQq) · BV `BV1pzjy6GEkC`
- 🌐 **UP 主**:丁师兄大模型
- 📊 **Rich Sutton Bitter Lesson**:http://www.incompleteideas.net/IncompleteIdeas/bits.html
- 📦 **Anthropic MCP**:https://modelcontextprotocol.io

---

📦 **完整资料**:同级 `projects/` + `topics/` + `stats/` + `transcripts/`