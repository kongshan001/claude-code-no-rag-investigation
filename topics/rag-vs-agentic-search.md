# 🎯 RAG vs Agentic Search · Claude Code 决策逻辑

> **场景速选** —— 什么情况下用 RAG,什么情况下用 Agentic Search

---

## 🗂️ 一句话定位

> "**代码搜索用 grep,文档搜索用 RAG** —— 两者互补,不要混"

---

## 📊 速选表

| 你搜索什么 | 用什么 | 原因 |
|---|---|---|
| **代码标识符**(`auth.ts`,`getUserById`)| **Agentic Search / grep** | 标识符本身就是关键词 |
| **代码概念**("所有跟认证相关的逻辑")| **混合:grep + RAG** | grep 做精确,embedding 做模糊 |
| **函数调用链**(谁调用了 X)| **Agentic Search + grep** | 需要 ctags-like 工具 |
| **大型 monorepo**(10000+ 文件)| **混合:索引 + grep** | 纯 grep 太慢 |
| **小型项目**(< 1000 文件)| **Agentic Search** | grep 极快 |
| **文档 / 邮件 / 论文 / PDF**| **RAG** | 自然语言,语义检索有效 |
| **客服知识库 / FAQ**| **RAG** | 概念级别匹配 |
| **代码注释 / docstring**| **RAG** | 自然语言 |

---

## 🛠️ 5 大场景详解

### 场景 1:代码项目搜索 → **Agentic Search**

**典型情况**:
- Claude Code 默认行为
- grep + Glob + find + Read
- Paths: rules 触发

**理由**:
- 函数名/类名/变量名 是精确标识符
- 精确匹配天然优于语义匹配
- 代码快速变化,RAG 索引过时

**Claude Code 实测**:
```bash
# 在 Claude Code 里跑:
"找所有跟用户认证相关的代码"

# Claude 会:
# 1. Bash: grep -r "auth" --include="*.ts"
# 2. Bash: find . -name "*auth*"
# 3. Read: 看相关文件
# 4. 报告: "找到了 src/auth.ts, src/lib/session.ts"
```

---

### 场景 2:文档搜索 → **RAG**

**典型情况**:
- 知识库(Confluence / Notion)
- 邮件归档
- PDF / 论文库
- FAQ

**理由**:
- 自然语言 = 语义检索有效
- 用户查询"如何请假" → 文档"年假申请流程"
- 向量空间距离有意义

**实现**:
- Vector DB(Chroma / Qdrant / Weaviate)
- Embedding 模型(text-embedding-3 / bge-large)
- 切分 + rerank + LLM

---

### 场景 3:混合场景 → **grep + RAG 组合**

**典型情况**:
- 文档 + 代码混合项目
- 既有 API 文档又有代码
- 需要"看文档说明 + 看代码实现"

**实现**:
```python
def hybrid_search(query):
    # Layer 1: 精确 grep
    code_results = grep_search(query)
    
    # Layer 2: 概念 RAG
    doc_results = vector_db.search(query, top_k=5)
    
    # Layer 3: 综合
    return merge(code_results, doc_results)
```

**Claude Code 行为**:
- @ 引用文件 → Read tool
- 全局 Grep / Glob
- Read 文档目录
- Subagent 委托研究

---

### 场景 4:大型 monorepo → **混合 + 索引**

**典型情况**:
- 10000+ 文件
- 多语言(JS + Python + Go)
- 多团队

**为什么纯 grep 不够**:
- 全量 grep 太慢(10s+ 每次)
- 无意义的"哪几个文件跟 X 相关"

**解决方案**:
- **预建索引**(ctags / LSP / Sourcegraph)
- **缓存热点查询**
- **incremental index**

---

### 场景 5:代码注释 / docstring → **RAG**

**典型情况**:
- 搜索"什么是 X"
- 函数说明查询
- 设计决策查询

**理由**:
- 自然语言描述
- 语义检索有效
- 注释变化慢

---

## 🎯 决策树(30 秒判断)

```
我要搜索什么?

1. 是代码?
   ├─ 是 → 是标识符(精确)
   │       → Agentic Search / grep
   │       → 是概念("所有跟 X 相关")
   │       → 混合:grep + RAG
   │       → 大型 monorepo
   │       → 混合:ctags / LSP + grep
   │
   └─ 否(是文档 / FAQ / 邮件)
       → RAG
```

---

## 🏗️ Claude Code 真实架构

```
用户查询: "找所有跟认证相关的代码"

Claude Code:
1. [自动] 加载系统 prompt + CLAUDE.md + skills (450 token desc)
2. [推理] 用户要"代码" 不是 "概念"
3. [执行] Bash tool:
     grep -r "auth" --include="*.ts"  (关键词)
     find . -name "*auth*"           (路径)
4. [执行] Read tool: 看候选文件
5. [输出] 报告

NOT: load embedding model + search vector DB
NOT: load RAG pipeline
```

---

## 📊 RAG vs Agentic Search 横向对比

| 维度 | RAG | Agentic Search |
|---|---|---|
| **精确标识符** | ❌ 距离近 ≠ 功能同 | ✅ 完美 |
| **模糊概念** | ✅ 语义匹配 | ⚠️ 不一定覆盖 |
| **新鲜度** | ❌ 索引可能过时 | ✅ 永远最新 |
| **Token 消耗** | ✅ 几百 token | ❌ 几万 token |
| **延迟** | ✅ 100ms | ⚠️ 几秒 |
| **调试难度** | ❌ 5 个环节级联 | ✅ 失败原因明确 |
| **实现成本** | ❌ 切分 + embedding + vector DB + rerank | ✅ grep 命令 |
| **安全风险** | ❌ embedding 反演攻击 | ✅ 完全本地 |
| **代码变化响应** | ❌ 需重建 | ✅ 实时 |
| **大型 monorepo** | ✅ 适合(预建索引)| ⚠️ 全 ls 慢 |

---

## 🚨 5 个"别 RAG"信号

如果你的场景有这些,**强烈建议改用 Agentic Search**:

1. **代码搜索** —— 几乎总是
2. **精确标识符查询**(`auth.ts`, `getUser`)
3. **快速变化的代码库** —— RAG 索引永远过时
4. **小型项目**(< 1000 文件) —— grep 够快
5. **隐私敏感** —— 不能把代码传到 embedding 服务

---

## 🚨 5 个"用 RAG"信号

如果你的场景有这些,**RAG 是对的**:

1. **自然语言文档**(邮件、论文、博客)
2. **概念级别查询**("如何请假")
3. **客服知识库 / FAQ**
4. **大型文档库**(Wikipedia / 内部 wiki)
5. **静态不变的内容**(法律文档 / 论文)

---

## 💡 实战建议

### 个人开发者
- **代码搜索** → Claude Code 默认(grep)
- **文档搜索** → 简易 RAG(Chroma + text-embedding-3)
- **混合** → Claude Code @-引用文件 + 自建 RAG

### 公司
- **代码搜索** → Claude Code + Sourcegraph(企业版)
- **文档搜索** → 专业 RAG(Glean / Hebbia)
- **混合** → 内部平台 + Claude Code

### 学术 / 研究
- **代码搜索** → Claude Code + ctags
- **论文搜索** → RAG(embedding + vector DB)
- **混合** → Research Rabbit / Connected Papers

---

## 🎯 给"道途"产品用户的具体建议

你的"道途" v0.3.0 是**单机产品**(GitHub Pages 静态前端 + localStorage):
- **不需要 RAG** —— 你没有"大量历史数据"要检索
- **Agentic Search 足够** —— Claude Code 帮你写代码就行
- **如果用户量增长** → 再考虑 RAG 文档检索("修炼日志全文搜索")

---

## 🚀 立刻能做的 3 件事

```bash
# 1. 在 Claude Code 里实测
"在我的项目里找 X"
# 观察 Claude 用什么工具(grep / Read / Glob)

# 2. 如果你有文档,试试 RAG
pip install chromadb  # 简易 RAG

# 3. 混用
# Claude Code 搜代码 + RAG 搜文档
```

---

## 📚 必读资源

- 🌐 完整调研:[reports/2026-07-16_claude_code_no_rag.md](../reports/2026-07-16_claude_code_no_rag.md)
- 📊 数据快照:[stats/2026-07-16_stars.json](../stats/2026-07-16_stars.json)
- 📜 视频转写:[../transcripts/BV1pzjy6GEkC_full.txt](../transcripts/BV1pzjy6GEkC_full.txt)
- 📦 官方 docs:[../transcripts/best-practices.txt](../transcripts/best-practices.txt)

---

## ⚠️ 调研局限诚实标注

- **Boris Cherny 原话**:UP 主声称是 2025 年 5 月 Laten Space podcast,**未独立验证**
- **业界"共识"**:UP 主观点 + 我对 5 份 Anthropic docs 的解读
- **混合方案**:不是 Anthropic 官方路线图