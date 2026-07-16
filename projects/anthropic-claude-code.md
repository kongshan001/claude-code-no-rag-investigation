# Anthropic Claude Code(产品)

> 🏷️ **AI 编码 CLI 工具** —— 采用 prompt caching + paths: rules + subagent context isolation,**故意不采用 RAG**

---

## 一句话定位

**Claude Code 是 Anthropic 官方 CLI,完全放弃 RAG,用 prompt caching + Agentic Search 实现 200K context window 内的代码搜索。**

---

## 核心事实

| 项 | 值 |
|---|---|
| **提供方** | Anthropic |
| **类型** | CLI 工具 |
| **官方文档** | [code.claude.com/docs](https://code.claude.com/docs/) |
| **License** | Proprietary |
| **Context Window** | 200K tokens(默认)/ 1M(Sonnet 5) |
| **代码搜索方式** | **Agentic Search**(grep/glob/find) |
| **RAG** | **不使用**(有意放弃)|

---

## ✅ 5 大设计亮点

1. **★ 放弃 RAG**:3 个根本原因 — embedding 对代码失效 / 管线级联错误 / 索引时效性
2. **★ Prompt caching 自动**:API 级 prefix matching,无需用户配置
3. **★ Paths: rules**:只在相关路径触发的规则,避免 context 膨胀
4. **★ Subagent context isolation**:研究类任务丢给子 agent,main context 不增加
5. **★ /compact 自动压缩**:context 满了时自动 + 手动压缩 history

## ❌ 5 大代价

1. **★ Token 消耗大**(几万/次实时执行)
2. **★ 概念级搜索短板**(模糊概念不一定覆盖)
3. **★ 大型 monorepo 慢**(全 ls + grep 慢)
4. **★ Movements 团队曾公开批评"烧 token"**
5. **★ 混合方案仍是趋势**(未来握手预期)

---

## 5 分钟上手

```bash
# 安装
npm install -g @anthropic-ai/claude-code
# 或
brew install claude-code

# 启动
claude

# 实战
"在我的项目找所有跟认证相关的代码"
# Claude 自动:
#   Bash: grep -r "auth" --include="*.ts"
#   Bash: find . -name "*auth*"
#   Read: 看候选文件
```

---

## 核心 5 个上下文管理工具

| 工具 | 作用 |
|---|---|
| `/clear` | 任务间重置 context |
| `/compact` | 自动 + 手动压缩 history |
| `/btw` | 快捷问不污染主对话 |
| subagent delegation | 把研究类任务丢给子 agent |
| `/rewind` | 失败回滚到 checkpoint |

---

## 适用 vs 不适用

### ✅ 适合
- 大型代码库编辑(200K context 够用)
- 单 Agent 编程工作流
- 与 Claude 订阅服务集成
- 想要替代 Cursor / Copilot

### ❌ 不适合
- 概念级代码搜索(用 RAG 更优)
- 极小项目(可能 overkill)
- 完全离线场景(需 Sonnet 4.5+ 在线)

---

## 引用

- **Boris Cherny**(Claude Code 创始工程师,2025-05 Laten Space podcast 原话)
- 5 份 Anthropic 官方 docs(best-practices / context-window / prompt-caching / costs / sub-agents)
- 视频源:B 站 BV1pzjy6GEkC(丁师兄大模型)

---

🌐 [完整调研](../reports/2026-07-16_claude_code_no_rag.md) · 🎯 [场景索引](../topics/rag-vs-agentic-search.md) · 📊 [数据快照](../stats/2026-07-16_stars.json)