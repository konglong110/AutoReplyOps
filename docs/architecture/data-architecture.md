# Data Architecture

- `Status`: Active
- `Purpose`: 说明 `data/` 的分层设计、治理约定以及模块与数据资产的读写关系。
- `Source of Truth`: 本文档是架构层面的数据分层真相；运行时目录说明见 [data/README.md](../../data/README.md)。
- `Related Docs`: [Overview](./overview.md), [System Architecture](./system-architecture.md), [Structured Output Schema](../specs/structured-output-schema.md), [Rule Schema](../specs/rule-schema.md), [data/README.md](../../data/README.md)

## `data/` 顶层结构

`data/` 不是素材堆放区，而是和系统能力边界一一对应的数据资产层。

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

## 数据分层原则

### `configs/`

放配置驱动资产，不放运行时数据。

例如：

- 意图树
- 评分权重
- 业务规则
- 工作流定义
- Tool 注册配置
- Prompt 路由配置
- LLM 供应商配置

### `inputs/`

放渠道输入和解析中间态。

- `raw/`：原始邮件或原始会话，不可覆盖
- `parsed/`：解析后的结构，如主题、正文、线程、附件元信息
- `structured/`：进入意图识别前的统一结构体

### `knowledge/`

放系统要消费的业务知识。

- `playbooks/`：人工维护的源资料，例如 Excel、案例、截图样本
- `reply_templates/`：可直接被系统消费的标准化模板
- `rag/`：检索增强所需的 FAQ、SOP、政策、产品说明

关键原则：

`ResponsePlaybook.xlsx` 属于知识源文件，不应直接作为线上运行时查表源。  
系统应优先消费从 Playbook 编译出来的 YAML / JSON 模板。

### `reference/`

放外部业务系统同步来的参考数据快照。

例如：

- CRM 客户信息
- 订单信息
- 支付记录
- 订阅状态
- 历史交互摘要
- 标签分类法

### `runtime/`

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

## 模块与数据的读写映射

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

## 配置与数据治理约定

### 1. 配置优先，源文件和运行文件分离

- 人工维护源文件放 `knowledge/playbooks/`
- 系统直接消费的模板放 `knowledge/reply_templates/`
- 业务规则放 `configs/`
- 运行结果放 `runtime/`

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

## 当前仓库已落地的知识资产

当前仓库已按上述边界收敛以下客服知识资产：

- `data/knowledge/playbooks/customer_service/source/ResponsePlaybook.xlsx`
- `data/knowledge/playbooks/customer_service/examples/raw_screenshots/`

这样做的目的：

1. 明确这些文件属于客服知识资产，而不是临时语料
2. 为后续 “Excel Playbook -> 标准模板” 的编译链路预留路径
3. 避免把运行时结果继续堆回语义模糊的目录
