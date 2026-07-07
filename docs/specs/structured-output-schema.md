# Structured Output Schema

- `Status`: Draft
- `Purpose`: 定义从输入解析进入认知链路时的统一结构化输出字段。
- `Source of Truth`: 本文档将成为 Structured Output 的字段与约束真相；当前字段基线来自 [Data Architecture](../architecture/data-architecture.md) 与 [System Architecture](../architecture/system-architecture.md)。
- `Related Docs`: [System Flow](../architecture/system-flow.md), [Data Architecture](../architecture/data-architecture.md)

## 当前基线字段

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

## 本规范后续需要定义的内容

1. 每个字段的类型、是否必填、默认值
2. Parser 阶段与 Structured Output 阶段的字段边界
3. 字段版本演进策略
4. 下游模块的消费约束

## 当前边界

在本规范正式补齐前：

- 字段名以上述列表为基线
- 具体类型和校验策略不在实现层自行发散定义
- 新字段增加前，应先更新本文档
