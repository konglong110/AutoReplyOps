# System Architecture

- `Status`: Active
- `Purpose`: 说明代码分层、核心模块职责、协作边界与采用的设计模式。
- `Source of Truth`: 本文档是当前系统模块结构与职责分工的真相。
- `Related Docs`: [Overview](./overview.md), [System Flow](./system-flow.md), [Data Architecture](./data-architecture.md), [Workflow DSL](../specs/workflow-dsl.md), [Rule Schema](../specs/rule-schema.md)

## 代码目录建议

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

## 核心模块职责

### 输入与结构化

- `Input Adapter / Email Parser`：接入并解析原始输入
- `Structured Output`：输出统一字段结构，供判断链路复用

### 判断与决策

- `Intent Engine`：识别业务意图
- `Scoring Engine`：输出多维评分
- `Rule Engine`：解释业务规则
- `Decision Engine`：把上下文、规则和评分整合为工作流决策

### 编排与执行

- `Workflow Engine`：定义流程节点和执行顺序
- `Command Pipeline`：封装业务动作，承接流程执行
- `Tool Engine`：把命令映射到外部能力

### 回复生成支撑

- `Prompt Engine`：构造 prompt
- `RAG`：提供知识召回
- `LLM Adapter`：抽象模型供应商差异

### 横切能力

- `Audit`：提供可追溯性与运行记录
- `Core`：提供配置、注册器、异常与通用 schema

## 模块协作边界

1. `Workflow Engine` 只做编排，不直接操作外部系统。
2. `Command Pipeline` 只承接被定义好的业务动作，不承担业务判断。
3. `Rule Engine` 与 `Decision Engine` 决定流程去向，但不生成回复正文。
4. `Prompt Engine`、`RAG` 与 `LLM Adapter` 只服务于回复生成，不应单独决定业务动作。
5. `Tool Engine` 提供副作用能力，但只能通过命令管道被调用。

## 典型能力示例

### Command

- `QueryOrderCommand`
- `CancelSubscriptionCommand`
- `AddTagCommand`
- `GenerateReplyCommand`
- `SendEmailCommand`

### Tool

- `query_order`
- `query_subscription`
- `cancel_subscription`
- `add_tag`
- `send_email`

### Prompt 分类

- `cancel/`
- `refund/`
- `complaint/`
- `retention/`

## 设计模式

| 模式 | 用途 |
|------|------|
| 有限状态机（FSM） | 生命周期管理 |
| 策略模式 | Intent 处理 |
| 命令模式 | Workflow 执行 |
| 工厂模式 | Tool / LLM 创建 |
| 配置驱动 | YAML 业务配置 |
| 注册器模式 | Tool Registry |
| 适配器模式 | LLM 统一接口 |
