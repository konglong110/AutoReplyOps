# Tool Registry

- `Status`: Draft
- `Purpose`: 定义 Tool Engine 的工具注册描述、能力边界与调用约束。
- `Source of Truth`: 本文档将成为 Tool Registry 的真相；当前工具基线来自 [System Architecture](../architecture/system-architecture.md)。
- `Related Docs`: [System Architecture](../architecture/system-architecture.md), [Workflow DSL](./workflow-dsl.md), [LLM Adapter Contract](./llm-adapter-contract.md)

## 当前工具基线

- `query_order`
- `query_subscription`
- `cancel_subscription`
- `add_tag`
- `send_email`

## 本规范后续需要定义的内容

1. 工具标识与命名规则
2. 输入输出描述结构
3. 权限与副作用标注
4. 超时、重试、失败返回结构
5. 工具与 Command 的映射关系

## 当前边界

在 Registry 正式收敛前：

- Tool 只提供能力，不承担业务编排
- 外部副作用能力必须通过 Command Pipeline 调用
- 新增 Tool 前，应先登记到本文档
