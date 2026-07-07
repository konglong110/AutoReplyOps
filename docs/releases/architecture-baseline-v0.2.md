# AI 客服邮件系统 - 项目架构设计文档（V0.2）

> 历史快照：该文档保留 `V0.2` 时点的里程碑内容，仅用于回溯。
>
> 当前主文档请阅读 [../architecture/overview.md](../architecture/overview.md) 及相关架构文档。

> 当前定位：AI Customer Service Workflow Engine（AI 客服工作流引擎）
>
> 当前阶段目标：先把项目骨架和 `data/` 资产边界定清楚，后续代码模块严格按这套边界落地。

## 一、设计目标

- 配置驱动，而非大量 `if/else`
- 高内聚、低耦合
- 支持快速扩展新业务
- 支持替换 LLM（OpenAI、DeepSeek、Claude、Gemini...）
- 支持替换 Prompt
- 支持新增 Tool
- 支持新增 Workflow
- 支持人工审核
- 支持评分与规则决策
- 代码层和数据层边界清晰

---

## 二、核心处理链路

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

---

## 三、项目分层

### 3.1 代码目录建议

```text
project/
├── app/          # 入口层：API、CLI、任务调度、消息消费
├── core/         # 通用基础设施：配置、日志、注册器、异常、schema
├── workflows/    # 业务工作流定义
├── states/       # FSM / 状态定义
├── intents/      # 意图识别策略
├── scoring/      # 评分器
├── rules/        # 规则引擎
├── decision/     # 决策引擎
├── commands/     # 命令对象和命令执行器
├── tools/        # Tool 注册与适配
├── prompts/      # Prompt 构建器
├── rag/          # 检索、召回、重排
├── llm/          # LLM 统一适配层
├── templates/    # 系统内置模板定义
├── configs/      # 代码侧默认配置
├── plugins/      # 扩展插件
├── models/       # 领域模型 / DTO / Pydantic schema
├── audit/        # 审计与观测
├── data/         # 数据资产层
├── docs/
└── tests/
```

### 3.2 data 目录建议

`data/` 不是临时素材堆，而是和系统架构一一对应的数据资产层。

```text
data/
├── configs/
│   ├── decision/
│   ├── intents/
│   ├── llm/
│   ├── prompts/
│   ├── rules/
│   ├── scoring/
│   ├── state_machines/
│   ├── tools/
│   └── workflows/
├── inputs/
│   ├── email/
│   │   ├── raw/
│   │   ├── parsed/
│   │   └── structured/
│   ├── live_chat/
│   ├── messenger/
│   ├── tickets/
│   └── whatsapp/
├── knowledge/
│   ├── playbooks/
│   │   └── customer_service/
│   │       ├── source/
│   │       │   └── ResponsePlaybook.xlsx
│   │       └── examples/
│   │           └── raw_screenshots/
│   ├── rag/
│   │   ├── faq/
│   │   ├── policies/
│   │   ├── products/
│   │   └── sop/
│   └── reply_templates/
│       └── customer_service/
│           ├── compiled/
│           └── overrides/
├── reference/
│   ├── crm/
│   │   ├── customers/
│   │   ├── orders/
│   │   ├── payments/
│   │   └── subscriptions/
│   ├── history/
│   └── taxonomies/
└── runtime/
    ├── audit/
    ├── command_pipeline/
    ├── decisions/
    ├── human_review/
    ├── replies/
    │   ├── drafts/
    │   └── final/
    ├── scoring/
    └── structured_output/
```

### 3.3 data 分层原则

#### `configs/`

放配置驱动资产，不放运行时数据。

例如：

- 意图树
- 评分权重
- 业务规则
- 工作流定义
- Tool 注册配置
- Prompt 路由配置
- LLM 供应商配置

#### `inputs/`

放渠道输入和解析中间态。

建议分 3 层：

- `raw/`：原始邮件或原始会话，不可覆盖
- `parsed/`：解析后的结构，如主题、正文、线程、附件元信息
- `structured/`：进入意图识别前的统一结构体

#### `knowledge/`

放系统要消费的业务知识。

其中再分三类：

- `playbooks/`：人工维护的源资料，例如 Excel、人工整理案例、截图样本
- `reply_templates/`：可直接被系统读取的标准化模板
- `rag/`：检索增强所需的 FAQ、SOP、政策、产品说明

这里的关键原则是：

`ResponsePlaybook.xlsx` 属于知识源文件，不应该直接作为线上运行时查表源。  
线上应优先读取从 Playbook 编译出来的 YAML / JSON 模板。

#### `reference/`

放外部业务系统同步来的参考数据快照。

例如：

- CRM 客户信息
- 订单信息
- 支付记录
- 订阅状态
- 历史交互摘要
- 标签分类法

#### `runtime/`

放系统运行生成的产物。

例如：

- Structured Output
- 评分结果
- 决策结果
- 命令执行记录
- 回复草稿
- 最终回复
- 人工审核队列
- 审计日志

---

## 四、代码模块与 data 的映射关系

| 模块 | 主要职责 | 读取 | 写入 |
|------|------|------|------|
| Input Adapter / Email Parser | 渠道接入、邮件解析 | `data/inputs/*/raw` | `data/inputs/*/parsed` |
| Structured Output | 统一输入结构 | `data/inputs/*/parsed` | `data/inputs/*/structured`、`data/runtime/structured_output` |
| Intent Engine | 意图识别 | `data/inputs/*/structured`、`data/configs/intents` | `data/runtime/structured_output` |
| Scoring Engine | 多维评分 | `data/runtime/structured_output`、`data/configs/scoring`、`data/reference/*` | `data/runtime/scoring` |
| Rule Engine | 规则判断 | `data/configs/rules`、`data/runtime/scoring` | `data/runtime/decisions` |
| Decision Engine | 决策下一个工作流 | `data/configs/decision`、`data/runtime/scoring`、`data/reference/*` | `data/runtime/decisions` |
| Workflow Engine | 编排业务步骤 | `data/configs/workflows`、`data/runtime/decisions` | `data/runtime/command_pipeline` |
| Tool Engine | 执行外部动作 | `data/configs/tools`、`data/reference/crm/*` | `data/runtime/command_pipeline`、`data/runtime/audit` |
| Prompt Engine | 选择和拼装 Prompt | `data/configs/prompts`、`data/knowledge/reply_templates/*` | `data/runtime/replies/drafts` |
| RAG | 检索业务知识 | `data/knowledge/rag/*` | `data/runtime/replies/drafts` |
| LLM Adapter | 统一调用模型 | `data/configs/llm` | `data/runtime/replies/drafts`、`data/runtime/audit` |
| Human Review | 人工审核 | `data/runtime/replies/drafts` | `data/runtime/human_review`、`data/runtime/replies/final` |

---

## 五、核心模块设计

### 1. Email Parser

负责解析主题、正文、历史邮件、附件、语言，并把不同渠道输入统一成同一套字段结构。

### 2. Structured Output

建议统一输出字段：

- `intent`
- `reason`
- `sentiment`
- `language`
- `customer_stage`
- `confidence`
- `need_tools`
- `need_human`
- `matched_order_ids`
- `policy_flags`

### 3. Intent Engine

负责识别业务意图。

例如：

- 取消订阅
- 重复扣费
- 找不到订单
- 退款
- 投诉
- 内容不足

建议采用策略注册方式，而不是一个大分类器硬编码所有分支。

### 4. Scoring Engine

负责多维评分：

- Intent Score
- Confidence
- Emotion
- Retention
- Fraud
- Human Review
- VIP

评分结果建议结构化落盘到 `data/runtime/scoring/`。

### 5. Rule Engine

负责配置业务规则。

例如：

- 三次退订直接取消
- VIP 必须人工
- AI 置信度 `< 70` 转人工

建议以 YAML 为主，不把规则写死在 Workflow 中。

### 6. Decision Engine

综合：

- Intent
- Score
- Rule
- Context

决定下一步 Workflow。

### 7. Workflow Engine

负责整个业务流程编排。

例如取消订阅：

```text
客户来信
→ 查询订单
→ 判断订阅状态
→ 判断是否需要挽留
→ 执行退订或继续保留
→ 生成回复
```

Workflow 不直接操作第三方系统，而是编排 Command。

### 8. Command Pipeline

Workflow 不直接写业务细节，统一通过 Command 执行。

例如：

- `QueryOrderCommand`
- `CancelSubscriptionCommand`
- `AddTagCommand`
- `GenerateReplyCommand`
- `SendEmailCommand`

### 9. Tool Engine

统一注册外部能力：

- `query_order`
- `query_subscription`
- `cancel_subscription`
- `add_tag`
- `send_email`

### 10. Prompt Engine

Prompt 分类管理建议和业务场景对齐：

- `cancel/`
- `refund/`
- `complaint/`
- `retention/`

Prompt 不直接散落在代码里，应由配置和模板共同驱动。

### 11. RAG

保存并检索：

- FAQ
- SOP
- 退款政策
- 平台说明
- 订阅和计费规则

### 12. LLM Adapter

统一接口，方便切换模型供应商：

- OpenAI
- DeepSeek
- Claude
- Gemini

---

## 六、配置与数据治理约定

### 1. 配置优先，源文件和运行文件分离

- 人工维护源文件放 `knowledge/playbooks/`
- 系统直接消费的模板放 `knowledge/reply_templates/`
- 业务规则放 `configs/`
- 运行结果放 `runtime/`

不要把 Excel、截图、规则 YAML、运行结果混在同一目录。

### 2. 原始输入不可变

`inputs/*/raw/` 一旦入库，不做覆盖修改。  
后续解析和结构化应写入 `parsed/` 与 `structured/`。

### 3. 参考数据按同步边界管理

`reference/` 中的数据建议按同步批次、日期或站点做子目录分层，避免不同时间点数据相互污染。

### 4. 运行时目录允许按日期继续分区

例如：

```text
data/runtime/replies/drafts/2026-07-07/
data/runtime/decisions/2026-07-07/
```

### 5. 推荐文件格式

- `configs/`：`yaml`
- `reference/`：`json` / `csv` / `parquet`
- `runtime/`：`jsonl`
- `knowledge/reply_templates/`：`yaml` / `json`

---

## 七、设计模式

| 模式 | 用途 |
|------|------|
| 有限状态机（FSM） | 生命周期管理 |
| 策略模式 | Intent 处理 |
| 命令模式 | Workflow 执行 |
| 工厂模式 | Tool / LLM 创建 |
| 配置驱动 | YAML 业务配置 |
| 注册器模式 | Tool Registry |
| 适配器模式 | LLM 统一接口 |

---

## 八、当前仓库落地说明

本次已先把 `data/` 的知识资产按架构边界收敛：

- 原 `data/corpus/templates/ResponsePlaybook.xlsx`
  → `data/knowledge/playbooks/customer_service/source/ResponsePlaybook.xlsx`
- 原 `data/corpus/raw/*.png`
  → `data/knowledge/playbooks/customer_service/examples/raw_screenshots/`

这样做的目的：

1. 明确这批文件属于客服知识资产，不是临时语料。
2. 为后续“Excel Playbook 编译成标准模板”预留清晰路径。
3. 避免后续把运行时结果继续堆回 `corpus/` 这种语义模糊的目录。

---

## 九、后续设计文档（规划）

1. Intent Taxonomy / Intent Tree
2. Workflow DSL 设计
3. Rule Schema 设计
4. Playbook 编译规范（Excel -> YAML / JSON）
5. Structured Output Schema
6. Tool Registry 设计
7. Human Review 队列设计
