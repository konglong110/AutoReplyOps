# Rule Schema

- `Status`: Draft
- `Purpose`: 定义 Rule Engine 的规则配置结构、条件表达方式和动作语义。
- `Source of Truth`: 本文档将成为规则配置真相；当前规则基线来自 [Data Architecture](../architecture/data-architecture.md) 与 [System Architecture](../architecture/system-architecture.md)。
- `Related Docs`: [System Architecture](../architecture/system-architecture.md), [Workflow DSL](./workflow-dsl.md)

## 当前规则基线示例

- 三次退订直接取消
- VIP 必须人工
- AI 置信度 `< 70` 转人工

## 本规范后续需要定义的内容

1. 规则唯一标识与命名规范
2. 条件表达格式
3. 优先级与冲突处理方式
4. 动作类型与动作载荷
5. 规则版本与灰度策略

## 当前边界

在规则结构正式收敛前：

- 规则应优先采用 YAML 或等价可配置格式
- 规则不应硬编码在 Workflow 实现中
- 新增规则前，应先在本文档补齐结构约束
