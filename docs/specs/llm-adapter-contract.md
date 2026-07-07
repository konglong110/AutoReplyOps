# LLM Adapter Contract

- `Status`: Draft
- `Purpose`: 定义 OpenAI、DeepSeek、Claude、Gemini 等模型供应商的统一适配接口。
- `Source of Truth`: 本文档将成为 LLM 适配层接口真相；当前供应商抽象基线来自 [System Architecture](../architecture/system-architecture.md)。
- `Related Docs`: [System Architecture](../architecture/system-architecture.md), [Tool Registry](./tool-registry.md)

## 当前支持目标

- OpenAI
- DeepSeek
- Claude
- Gemini

## 本规范后续需要定义的内容

1. 统一请求结构
2. 统一响应结构
3. 模型能力差异的适配边界
4. 错误处理与降级策略
5. Prompt / Tool / Structured Output 的接入接口

## 当前边界

在 Contract 正式确定前：

- `LLM Adapter` 只负责供应商差异屏蔽
- 业务决策逻辑不应下沉到适配层
- 新增模型供应商前，应先更新本文档
