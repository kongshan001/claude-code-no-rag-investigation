# 📦 Claude Code 为什么放弃 RAG · 调研(2026-07-16)

> **视频源**:B 站 [`https://b23.tv/hE6UiQq`](https://b23.tv/hE6UiQq) · BV `BV1pzjy6GEkC`
> **UP**:丁师兄大模型 · **4:42** 短片 · **3.5 万播放**

## ⚡ 一句话结论

> **Claude Code 早期试过 RAG,效果不行,最终切到 "Agentic Search"(Claude 自己 grep/glob/find)。**
> **Boris Cherny 原话:"It outperformed everything by a lot" + "Mostly vibes"(没有漂亮 benchmark,主要靠体感)**

## 📂 目录结构

```
claude-code-rag-investigation/
├── README.md                                          (本文)
├── reports/
│   └── 2026-07-16_claude_code_no_rag.md               (15 KB · 主报告)
├── projects/                                          (1 张项目卡)
│   └── anthropic-claude-code.md
├── topics/
│   └── rag-vs-agentic-search.md                       (对比速选)
├── stats/
│   └── 2026-07-16_stars.json                          (3.6 KB · 数据快照)
└── transcripts/                                       (5 份原文)
    ├── BV1pzjy6GEkC_full.txt                          (Whisper 转写)
    ├── best-practices.txt                             (Anthropic 官方)
    ├── prompt-caching.txt
    ├── context-window.txt
    └── llm-gateway-protocol.txt
```

## 🔑 3 大根本原因(面试必背)

| # | 原因 | 实例 |
|---|---|---|
| 1 | **Embedding 对代码标识符失效** | `get_user_by_edit` vs `delete_user_by_edit`(向量近 + 功能反) |
| 2 | **RAG 管线级联错误** | 5 个 90% 环节 = 60% 端到端 |
| 3 | **索引时效性** | 上午 index 下午过时;grep 永远最新 |

## 🏗️ 架构哲学(拔高用)

- **无状态设计**:Unix 管道 → REST → Serverless → Claude Code(检索无状态)
- **Everything is the model**:Anthropic 内部原则
- **Bitter Lesson**:通用方法 + 算力 > 专用方法 + 人工知识

## 🛠️ Claude Code 实际替代 RAG 的工具集

1. **Prompt caching**(API 前缀匹配,自动 cache)
2. **Paths: rules**(路径匹配规则)
3. **Lazy load skills**(只 450 token 描述,full content 按需)
4. **Subagent context isolation**(每个 subagent 自己 grep)
5. **/compact**(自动压缩 history)

## 🎯 面试答题 5 层模板

1. **技术事实层**(30%):Boris Cherny 原话 + 事件时间线
2. **技术原因层**(40%):3 个核心原因
3. **架构哲学层**(20%):无状态 + Everything is the model
4. **反面思考层**(10%):代价 + 混合方案共识
5. **面试表达金句**(贯穿):含金量分级

## ⚠️ 调研局限诚实标注

- **Boris Cherny 原话来源**:UP 主声称是 2025 年 5 月 Laten Space podcast,**未独立验证**
- **"Mostly vibes"**:Boris 自己的反讽 + 程序员幽默,不是"他们没数据"
- **混合方案**:业界观点,不是 Anthropic 官方路线图

---

📦 **完整报告**:[reports/2026-07-16_claude_code_no_rag.md](reports/2026-07-16_claude_code_no_rag.md)
🌐 **视频**:https://b23.tv/hE6UiQq