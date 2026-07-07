# Overview

- `Status`: Active
- `Purpose`: 说明 AutoReplyOps 的产品定位、设计目标与当前阶段边界。
- `Source of Truth`: 本文档是项目总体定位与目标的当前真相。
- `Related Docs`: [System Flow](./system-flow.md), [System Architecture](./system-architecture.md), [Data Architecture](./data-architecture.md), [Architecture Baseline v0.2](../releases/architecture-baseline-v0.2.md)

## 项目定位

AutoReplyOps 当前定位为：

> AI Customer Service Workflow Engine（AI 客服工作流引擎）

系统目标不是只做一个回复生成器，而是构建一套围绕真实客服业务运行的工作流底盘，能够承载意图识别、评分、规则决策、流程编排、工具执行、知识检索、模型调用和人工审核。

## 设计目标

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

## 当前阶段目标

当前阶段重点不是堆业务功能，而是先把项目骨架和数据资产边界定清楚，使后续实现可以沿着统一结构演进：

1. 固化主处理链路
2. 固化模块职责和协作边界
3. 固化 `data/` 分层与治理原则
4. 为后续 `specs/` 中的专题规范预留入口

## 当前范围边界

当前 `docs/` 仅承载正式设计文档：

- 架构设计
- 专题规范
- ADR
- 版本快照

不纳入：

- 临时学习笔记
- 讨论草稿
- 业务运营手册
- 客服执行 SOP 正文

## 后续演进方向

当前主架构已经确定的后续专题包括：

- Structured Output Schema
- Workflow DSL
- Rule Schema
- Tool Registry
- LLM Adapter Contract

这些专题将继续沉淀在 `specs/` 中，而不是回到单一大文档。
