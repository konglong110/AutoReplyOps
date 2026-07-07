# System Flow

- `Status`: Active
- `Purpose`: 说明 AutoReplyOps 的端到端处理主链路，以及 Human Review 在流程中的位置。
- `Source of Truth`: 本文档是处理链路和高层流程编排的当前真相。
- `Related Docs`: [Overview](./overview.md), [System Architecture](./system-architecture.md), [Data Architecture](./data-architecture.md), [Structured Output Schema](../specs/structured-output-schema.md)

## 核心处理链路

```text
Email / Ticket / Chat
        │
        ▼
Input Adapter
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
   │       │       │       │
   │       │       │       └── LLM Adapter
   │       │       └────────── RAG
   │       └────────────────── Prompt Engine
   └────────────────────────── Tool Engine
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

## 流程分段说明

### 1. 输入接入层

- `Input Adapter`：接入不同渠道的原始输入
- `Email Parser`：解析主题、正文、线程、语言、附件元数据

### 2. 认知判断层

- `Structured Output`：把输入统一成后续模块可消费的结构
- `Intent Engine`：识别业务意图
- `Scoring Engine`：输出置信度、情绪、风险、VIP 等评分
- `Rule Engine`：应用业务规则
- `Decision Engine`：决定下一步工作流

### 3. 执行编排层

- `Workflow Engine`：负责编排业务步骤
- `Command Pipeline`：承接所有业务动作，不允许工作流直接写外部副作用

### 4. 能力支撑层

- `Tool Engine`：提供订单、订阅、标签、发送等外部动作
- `Prompt Engine`：管理回复生成时的 prompt 选择与拼装
- `RAG`：提供 FAQ、政策、SOP 等知识召回
- `LLM Adapter`：统一模型供应商接口

### 5. 回复输出层

- `Reply Generator`：整合上下文生成草稿
- `Human Review`：按需人工介入
- `Send Email`：最终发送

## Human Review 的位置

Human Review 位于：

`Reply Generator` 与 `Send Email` 之间。

它不是默认必经步骤，而是可选关口。是否进入人工审核，取决于上游结构化判断、评分、规则和决策结果。

典型触发来源包括：

- `need_human = true`
- 低置信度
- 高风险或高价值客户
- 规则要求必须人工处理

## 边界约定

1. 判断类模块只做判断，不直接产生外部副作用。
2. 外部动作统一通过 `Workflow Engine -> Command Pipeline -> Tool Engine` 落地。
3. Human Review 是主链路中的条件节点，不应散落在各个模块里单独处理。
