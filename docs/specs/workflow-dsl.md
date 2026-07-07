# Workflow DSL

- `Status`: Draft
- `Purpose`: 定义 Workflow Engine 如何声明流程节点、条件分支、命令绑定与人工审核挂点。
- `Source of Truth`: 本文档将成为工作流定义方式的真相；当前编排基线来自 [System Flow](../architecture/system-flow.md) 与 [System Architecture](../architecture/system-architecture.md)。
- `Related Docs`: [System Flow](../architecture/system-flow.md), [System Architecture](../architecture/system-architecture.md), [Rule Schema](./rule-schema.md), [Tool Registry](./tool-registry.md)

## 本规范覆盖范围

- Workflow 声明结构
- 节点类型
- 分支与条件
- Command 绑定
- Human Review 插入点

## 本规范后续需要定义的内容

1. Workflow 的最小描述单元
2. 节点状态与生命周期
3. 条件跳转表达方式
4. Workflow 与 Rule / Decision 的衔接方式
5. 错误处理与重试挂点

## 当前边界

在 DSL 正式确定前：

- 工作流只被视为“业务步骤编排层”
- 外部副作用仍必须通过 Command Pipeline 落地
- 规则判断与流程执行必须保持分层
