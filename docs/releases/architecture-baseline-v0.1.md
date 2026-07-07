# AI 客服邮件系统 - 项目架构设计文档（V0.1）

> 历史快照：该文档保留 `V0.1` 时点的原始结构，仅用于回溯。
>
> 当前主文档请阅读 [../architecture/overview.md](../architecture/overview.md) 及相关架构文档。

> 当前定位：AI Customer Service Workflow Engine（AI 客服工作流引擎）

## 一、设计目标

- 配置驱动，而非大量 if/else
- 高内聚、低耦合
- 支持快速扩展新业务
- 支持替换 LLM（OpenAI、DeepSeek、Claude...）
- 支持替换 Prompt
- 支持新增 Tool
- 支持新增 Workflow
- 支持人工审核
- 支持评分与规则决策

---

# 二、总体架构

```text
Email
   │
   ▼
Email Parser
   │
   ▼
Structured Output
   │
   ▼
Intent Engine
   │
   ▼
Scoring Engine
   │
   ▼
Rule Engine
   │
   ▼
Decision Engine
   │
   ▼
Workflow Engine
   │
   ▼
Command Pipeline
   │
   ├── Tool Engine
   ├── Prompt Engine
   ├── RAG
   └── LLM Adapter
          │
          ▼
Reply Generator
          │
          ▼
Human Review（可选）
          │
          ▼
Send Email
```

---

# 三、建议目录

```text
project/
├── app/
├── core/
├── workflows/
├── states/
├── intents/
├── scoring/
├── rules/
├── decision/
├── commands/
├── tools/
├── prompts/
├── rag/
├── llm/
├── templates/
├── configs/
├── plugins/
├── models/
├── audit/
└── tests/
```

---

# 四、核心模块

## 1.Email Parser
负责解析主题、正文、历史邮件、附件、语言。

## 2.Structured Output
统一输出：

- intent
- reason
- sentiment
- language
- customer_stage
- confidence
- need_tools
- need_human

## 3.Intent Engine
识别业务意图。

例如：

- 取消订阅
- 重复扣费
- 找不到订单
- 退款
- 投诉
- 内容不足

## 4.Scoring Engine

负责多维评分：

- Intent Score
- Confidence
- Emotion
- Retention
- Fraud
- Human Review
- VIP

## 5.Rule Engine

配置业务规则：

例如：

- 三次退订直接取消
- VIP必须人工
- AI置信度<70转人工

建议 YAML 配置。

## 6.Decision Engine

综合：

- Intent
- Score
- Rule
- Context

决定下一步 Workflow。

## 7.Workflow Engine

负责整个业务流程。

例如：

取消订阅：

邮件
→ 查询订单
→ 判断状态
→ 挽留
→ 退订
→ 回复

## 8.Command Pipeline

Workflow 不直接写业务。

统一 Command：

- QueryOrderCommand
- CancelCommand
- AddTagCommand
- ReplyCommand
- SendEmailCommand

## 9.Tool Engine

统一注册：

- query_order
- query_subscription
- cancel_subscription
- add_tag
- send_email

## 10.Prompt Engine

Prompt 分类管理：

- cancel/
- refund/
- complaint/
- retention/

## 11.RAG

保存：

- FAQ
- SOP
- 退款政策
- 平台说明

## 12.LLM Adapter

统一接口：

- OpenAI
- DeepSeek
- Claude
- Gemini

方便切换。

---

# 五、设计模式

| 模式 | 用途 |
|------|------|
| 有限状态机(FSM) | 生命周期管理 |
| 策略模式 | Intent处理 |
| 命令模式 | Workflow执行 |
| 工厂模式 | Tool/LLM创建 |
| 配置驱动 | YAML业务配置 |
| 注册器模式 | Tool Registry |
| 适配器模式 | LLM统一接口 |

---

# 六、后续设计文档（规划）

1. Intent Tree
2. State Machine
3. Workflow 配置规范
4. Tool Registry
5. Prompt 规范
6. Rule 配置规范
7. Score 设计
8. 数据库设计
9. API 设计
10. 部署架构

---

# 七、当前学习路线

- ✅ Prompt Engineering
- ✅ Responses API
- ✅ Structured Output
- 🔄 Tool Calling
- ⏳ Workflow Engine
- ⏳ Rule Engine
- ⏳ Scoring Engine
- ⏳ LangGraph（可选）
- ⏳ RAG
- ⏳ AI客服项目落地

---

# 八、后续协作方式（重要）

希望 ChatGPT 扮演：
> AI 架构师 + 技术导师

职责：
- 根据真实业务持续优化 AutoReplyOps 架构。
- 每学习一个知识点，同步更新设计文档。
- 所有学习围绕 AutoReplyOps 展开，而不是单纯学习 OpenAI/LangChain API。
- 优先考虑项目的可扩展性、可维护性、插件化、配置化和企业级架构设计。
- 每次迭代都以最终可落地的 AutoReplyOps V1.0 为目标。

---

> 本文档为 V0.1，总体架构冻结前持续迭代。
